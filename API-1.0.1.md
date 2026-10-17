# Specyfikacja API — 1.0.1

[Spis dokumentacji](https://github.com/kamilsulkowski-code/DietSupportApp/wiki)
· [Architektura](https://github.com/kamilsulkowski-code/DietSupportApp/wiki/Architektura-1.0.1)
· [Sekwencje](https://github.com/kamilsulkowski-code/DietSupportApp/wiki/Sekwencje-1.0.1)

Kontrakt opisuje kod tagu `v1.0.1`. Aplikacja nie ma własnego CRUD `/api/users`
ani `/api/plans`. Używa jednej funkcji Edge oraz zarządzanych SDK/Data API Supabase.
Poniższe przykłady zawierają wyłącznie symbole zastępcze, nie prawdziwe klucze.

## 1. Generowanie planu

**POST** `https://ulaluorcrvwnnylqbngg.supabase.co/functions/v1/generate-plan`

Nagłówki klienta: `Authorization: Bearer <USER_ACCESS_TOKEN>`,
`apikey: <SUPABASE_PUBLIC_KEY>`, `Content-Type: application/json`.
Publiczny klucz identyfikuje projekt; do autoryzacji konieczny jest JWT zalogowanego
użytkownika. Nie wolno używać ani umieszczać w przeglądarce `service_role`.

```javascript
// db = istniejący klient Supabase z aktualną sesją.
const { data, error } = await db.functions.invoke('generate-plan', { body: {} });
```

**Żądanie:** zalecane `{}`. Handler nie odczytuje body; nie przyjmuje w nim
parametrów diety, `user_id`, celu kalorii ani dat. Ustawienia pobiera z
`profiles.settings` według ID zweryfikowanej sesji. Najpierw należy je zapisać.

**Skutki:** jedno żądanie AI, potem insert planu i oddzielny insert cyklu zakupów.
To operacja płatna po stronie skonfigurowanego dostawcy, nie idempotentny odczyt.
Nie ma obsługi `Idempotency-Key`, kolejki, automatycznych retry ani własnego limitu
żądań per użytkownik w funkcji. Blokada wielokrotnego kliknięcia jest tylko w UI.

## 2. Ustawienia wejściowe w profilu

| Pole | Znaczenie i zakres w UI | Kontrola w funkcji Edge |
| --- | --- | --- |
| `goal` | `cut`, `gain`, `keep` | gain→34, cut→28, inne wartości trafiają do domyślnego 31; brak pełnej walidacji enum |
| `weight` | kg, 35–250 | konwersja `Number`; bez osobnej pełnej walidacji wagi |
| `height` | cm, 120–230 | zapis w JSONB, nieużywany we wzorze kalorii |
| `trainingsPerWeek` | 0–14, krok 0,5, wymagane pole | liczba lub legacy string; brak/null→0; odrzuca nieprawidłowe wartości |
| `calories` | opcjonalne, minimum 1200 w formularzu | jeśli wartość jest truthy: `Number(value)` i pierwszeństwo nad heurystyką |
| `protein` | g/kg, 1–3, krok 0,1 | `round(Number(weight) × Number(protein))` |
| `mealCount` | 3, 4 lub 5 | liczba całkowita 1–6 |
| `shopDays` | 2, 3, 5 lub 7 | liczba całkowita 1–14 |

Przykładowy `settings` (dane demonstracyjne):

```json
{"goal":"keep","weight":70,"height":175,"trainingsPerWeek":3,"calories":"","protein":2,"mealCount":4,"shopDays":3}
```

Wynik celu: 2245 kcal i 140 g białka. Wartości JSONB z formularza mogą być
stringami; nie ma ścisłego schematu JSONB wymuszającego kompletny profil.
Nie należy traktować ograniczeń HTML jako zabezpieczenia serwera.

## 3. Odpowiedź 200

`application/json`: obiekt `{"plan": <MealPlan>}`. Jest to zapisany rekord
`meal_plans`, nie osobne pola `shopping_items` i `promotions`.

| Obiekt | Pola |
| --- | --- |
| `MealPlan` | `id`, `user_id`, `cycle_start`, `cycle_end`, `target_kcal`, `target_protein_g`, `content`, `model`, `created_at` |
| `content` | `schema_version:3`, `days:PlanDay[]` |
| `PlanDay` | `date`, `meals`, `total_kcal`, `total_protein_g`, `total_fat_g`, `total_carbs_g` |
| `Meal` | `name`, `time`, `kcal`, `protein_g`, `fat_g`, `carbs_g`, `ingredients`, `preparation` |
| `Ingredient` | `name`, `category`, `amount`, `unit`, `biedronka:true` |

Przykładowy **fragment** `plan.content.days[0].meals[0]` (nie cały plan):

```json
{"name":"Kurczak z ryżem","time":"12:00","kcal":700,"protein_g":40,"fat_g":20,"carbs_g":90,"ingredients":[{"name":"Filet z piersi kurczaka","category":"Mięso i ryby","amount":220,"unit":"g","biedronka":true}],"preparation":"Ugotuj ryż i podaj z przygotowanym kurczakiem."}
```

Fragment pokazuje strukturę, nie kompletną recepturę ani zweryfikowane makro.
Serwer wymaga dat kolejnych dni od dzisiejszej daty UTC, liczby dni i posiłków
zgodnej z profilem. Nazwy, czas, kategorie i przygotowanie są niepustymi stringami
do 500 znaków; `time` nie ma walidacji formatu zegarowego. Kalorie są dodatnie,
makro nieujemne; ilości składników dodatnie i normalizowane do 3 miejsc dziesiętnych.
Przyjmowane jednostki: g/kg/ml/l/szt/szt.; wynik: g/ml/szt.

Sumy dni i zakupów liczy serwer. Nie weryfikuje jednak wartości makro na bazie
niezależnego katalogu produktów ani odchylenia od docelowych kalorii/białka.

## 4. Błędy i kolejność kontroli

Obsłużony błąd ma postać `{"error":"komunikat"}`. Klient odczytuje ten tekst
z odpowiedzi błędu funkcji. Brak stabilnego pola kodu maszynowego.

| HTTP | Warunek obsługiwany przez handler |
| --- | --- |
| 200 | sukces; `OPTIONS` zwraca tekst `ok`, nie JSON |
| 400 | brak dostępnego profilu; nieprawidłowa liczba dni/posiłków lub treningów |
| 401 | brak Authorization albo nieprawidłowa sesja według `auth.getUser()` |
| 405 | metoda inna niż POST/OPTIONS; `error: Method not allowed` |
| 429 | odpowiedź 429 od AI: rozróżnienie braku środków/limitu rozliczeniowego od chwilowego limitu |
| 500 | nieudany insert planu albo insert zakupów |
| 502 | inny błąd HTTP dostawcy AI, nieukończona odpowiedź, błędny JSON/plan lub powielone dni |
| 503 | brak `OPENAI_API_KEY` w środowisku funkcji |

Kontrole: metoda → sekret AI → JWT → profil → dni/posiłki/treningi → AI → walidacja
→ zapis. Dlatego np. brak sekretu może dać 503 jeszcze przed sprawdzeniem JWT.
Gateway Supabase może odrzucić żądanie wcześniej i zwrócić własny format błędu.
Błędy sieci `fetch`, odczytu JSON upstream i inne nieoczekiwane wyjątki nie mają
w kodzie wspólnego zewnętrznego `try/catch`; nie gwarantujemy dla nich tego samego JSON.

**Częściowy zapis:** komunikat 500 „Jadłospis zapisano, ale nie listę zakupów.”
oznacza, że plan już istnieje. Nie wysyłaj automatycznie kolejnej płatnej próby.
Najpierw odczytaj najnowszy plan i powiązany cykl; API nie ma endpointu naprawy
brakujących zakupów. Klient przy takim błędzie nie kończy pełnej ścieżki sukcesu.

CORS w kodzie: origin `*`, dozwolone nagłówki `authorization, x-client-info,
apikey, content-type`. Brak jawnego `Access-Control-Allow-Methods`; nie rozszerzamy
opisu na metody, których handler nie implementuje.

## 5. Data API i Auth — użycie przez aplikację

To interfejsy Supabase, nie endpointy własnego serwera aplikacji.
Prefiks Data API: `https://ulaluorcrvwnnylqbngg.supabase.co/rest/v1`.

| SDK / tabela | Operacja rzeczywiście używana | Zakres dostępu |
| --- | --- | --- |
| `auth.signInWithOtp` | adres + `emailRedirectTo`, `shouldCreateUser:true` | aktywne linki e-mail |
| `auth.getSession`, `auth.onAuthStateChange` | wykrywanie/odtwarzanie sesji | bieżący klient |
| `auth.signOut({scope:'local'})` | koniec sesji | bez wylogowania innych urządzeń |
| `profiles` | upsert własnego `id`, `settings`, `shopping_state`, `updated_at`; select własnego profilu | RLS: własny rekord |
| `meal_plans` | select, `cycle_end >= todayUTC`, `created_at desc`, limit 1 | RLS: `user_id = auth.uid()` |
| `shopping_cycles` | select po `plan_id` | RLS: własny użytkownik |

Ustawienia zapisuje się przez SDK, np.:

```javascript
// user = użytkownik aktualnej sesji; settings po walidacji formularza.
const { error } = await db.from('profiles').upsert({
  id: user.id, settings, shopping_state: {}, updated_at: new Date().toISOString()
});
```

Uwaga: `shopping_state:{}` w przykładzie czyści zaznaczenia — w aplikacji przy
zwykłym zapisie przekazuje się bieżącą mapę, a nie bezwarunkowo pustą.
Zapis/odczyt innych profili oraz zapisy planów z klienta nie mają polityk RLS.
Nie ma klientowego usuwania konta, planu ani profilu w UI.

Cykl zakupów zwracany przez Data API zawiera `items`, `promotions`,
`promotion_source_url`, `starts_on`, `ends_on`. Oferta ma:
`ingredient_name`, `product`, `offer`, `verified`, `source_url`, `valid_from`, `valid_to`.
Zachowywane są tylko pasujące oferty żywności, z oficjalnego odwiedzonego URL
`https://zakupy.biedronka.pl`, ważne w dniu zakupów. Brak ofert → pusta tablica.

## 6. OpenAPI 3.1 — funkcja aplikacji

Poniższy kontrakt dokumentacyjny nie dodaje walidacji runtime ani nowych endpointów.
Operacje Auth/Data API pozostają osobnym kontraktem dostawcy. Pusta schema body
odzwierciedla ignorowanie body; klient aplikacji wysyła `{}`.

```yaml
openapi: 3.1.0
info:
  title: DietSupportApp Edge API
  version: 1.0.1
servers:
  - url: https://ulaluorcrvwnnylqbngg.supabase.co/functions/v1
paths:
  /generate-plan:
    post:
      operationId: generatePlan
      summary: Generate and persist a meal plan and shopping cycle
      description: Uses settings from the authenticated user's profile. Not idempotent.
      security:
        - publicKey: []
          userJWT: []
      requestBody:
        required: false
        content:
          application/json:
            schema: {}
            example: {}
      responses:
        '200':
          description: Both records persisted successfully
          content:
            application/json:
              schema:
                type: object
                required: [plan]
                properties:
                  plan:
                    $ref: '#/components/schemas/MealPlan'
        '400':
          $ref: '#/components/responses/HandlerError'
        '401':
          $ref: '#/components/responses/HandlerError'
        '429':
          $ref: '#/components/responses/HandlerError'
        '500':
          $ref: '#/components/responses/HandlerError'
        '502':
          $ref: '#/components/responses/HandlerError'
        '503':
          $ref: '#/components/responses/HandlerError'
    options:
      operationId: preflight
      responses:
        '200':
          description: CORS preflight
          content:
            text/plain:
              schema: {type: string, const: ok}
components:
  securitySchemes:
    publicKey:
      type: apiKey
      in: header
      name: apikey
    userJWT:
      type: http
      scheme: bearer
      bearerFormat: JWT
  responses:
    HandlerError:
      description: Handler error; see HTTP status table for conditions and partial writes
      content:
        application/json:
          schema:
            type: object
            required: [error]
            properties:
              error: {type: string}
  schemas:
    Ingredient:
      type: object
      required: [name, category, amount, unit, biedronka]
      properties:
        name: {type: string, minLength: 1, maxLength: 500}
        category: {type: string, minLength: 1, maxLength: 500}
        amount: {type: number, exclusiveMinimum: 0}
        unit: {type: string, enum: [g, ml, szt]}
        biedronka: {type: boolean, const: true}
    Meal:
      type: object
      required: [name, time, kcal, protein_g, fat_g, carbs_g, ingredients, preparation]
      properties:
        name: {type: string, minLength: 1, maxLength: 500}
        time: {type: string, minLength: 1, maxLength: 500}
        kcal: {type: number, exclusiveMinimum: 0}
        protein_g: {type: number, minimum: 0}
        fat_g: {type: number, minimum: 0}
        carbs_g: {type: number, minimum: 0}
        ingredients:
          type: array
          minItems: 1
          items: {$ref: '#/components/schemas/Ingredient'}
        preparation: {type: string, minLength: 1, maxLength: 500}
    PlanDay:
      type: object
      required: [date, meals, total_kcal, total_protein_g, total_fat_g, total_carbs_g]
      properties:
        date: {type: string, format: date}
        meals:
          type: array
          minItems: 1
          maxItems: 6
          items: {$ref: '#/components/schemas/Meal'}
        total_kcal: {type: number, exclusiveMinimum: 0}
        total_protein_g: {type: number, minimum: 0}
        total_fat_g: {type: number, minimum: 0}
        total_carbs_g: {type: number, minimum: 0}
    MealPlan:
      type: object
      required: [id, user_id, cycle_start, cycle_end, target_kcal, target_protein_g, content, model, created_at]
      properties:
        id: {type: string, format: uuid}
        user_id: {type: string, format: uuid}
        cycle_start: {type: string, format: date}
        cycle_end: {type: string, format: date}
        target_kcal: {type: integer, minimum: 1200}
        target_protein_g: {type: integer, minimum: 1}
        model: {type: string, const: gpt-5-mini}
        created_at: {type: string, format: date-time}
        content:
          type: object
          required: [schema_version, days]
          properties:
            schema_version: {type: integer, const: 3}
            days:
              type: array
              minItems: 1
              maxItems: 14
              items: {$ref: '#/components/schemas/PlanDay'}
```

Źródła: [handler i typy](https://github.com/kamilsulkowski-code/DietSupportApp/blob/v1.0.1/supabase/functions/generate-plan/index.ts),
[wywołania klienta](https://github.com/kamilsulkowski-code/DietSupportApp/blob/v1.0.1/dist/index.html),
[SQL i RLS](https://github.com/kamilsulkowski-code/DietSupportApp/blob/v1.0.1/supabase/migrations/20261001_ai_meal_plans.sql).

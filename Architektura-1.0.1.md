# Architektura — 1.0.1

[Spis dokumentacji](https://github.com/kamilsulkowski-code/DietSupportApp/wiki)
· [Sekwencje](https://github.com/kamilsulkowski-code/DietSupportApp/wiki/Sekwencje-1.0.1)
· [API](https://github.com/kamilsulkowski-code/DietSupportApp/wiki/API-1.0.1)

## Komponenty i wdrożenie

```mermaid
flowchart LR
  U[Użytkownik] --> UI
  subgraph B[Przeglądarka]
    UI[HTML CSS JavaScript]
    LS[(localStorage)]
    UI <--> LS
  end
  P[GitHub Pages - dist] -->|pliki statyczne| UI
  CDN[Supabase JS CDN i Google Fonts] --> UI
  subgraph S[Supabase - DietApp]
    AU[Auth - link e-mail]
    REST[Data API - RLS]
    EF[Edge Function generate-plan]
    DB[(Postgres)]
    REST <--> DB
    EF -->|sprawdzenie użytkownika| AU
    EF -->|odczyt profilu i zapis po autoryzacji| DB
  end
  UI <-->|sesja| AU
  AU --> MAIL[Dostawca e-mail]
  MAIL -->|link jednorazowy| U
  UI <-->|JWT i publiczny klucz| REST
  UI <-->|POST z JWT| EF
  EF <-->|API - klucz tylko po stronie serwera| AI[OpenAI Responses API]
  AI -->|wyszukiwanie ofert| SHOP[zakupy.biedronka.pl]
```

Nie ma własnego serwera aplikacyjnego ani procesu budowania frontendu.
Główny kod UI, widoków i obliczeń znajduje się w `dist/index.html`.
`dist/supabase-config.js` zawiera URL projektu i publiczny klucz klienta.
Przeglądarka nie komunikuje się bezpośrednio z API AI.

GitHub Actions sprawdza kod i publikuje `dist` na Pages po pushu do `main`.
Funkcja Edge jest wdrażana **osobno**. Aktualny pipeline Pages nie wdraża Supabase.
CDN biblioteki Supabase używa linii `@2`, nie sztywnej wersji patch; tag aplikacji
nie zamraża odpowiedzi CDN, fontów ani usług zewnętrznych.

## Model danych

```mermaid
erDiagram
  AUTH_USERS ||--o| PROFILES : owns
  AUTH_USERS ||--o{ MEAL_PLANS : owns
  AUTH_USERS ||--o{ SHOPPING_CYCLES : owns
  MEAL_PLANS ||--o| SHOPPING_CYCLES : has
  AUTH_USERS {
    uuid id PK
  }
  PROFILES {
    uuid id PK,FK
    jsonb settings
    jsonb shopping_state
    timestamptz updated_at
  }
  MEAL_PLANS {
    uuid id PK
    uuid user_id FK
    date cycle_start
    date cycle_end
    integer target_kcal
    integer target_protein_g
    jsonb content
    text model
    timestamptz created_at
  }
  SHOPPING_CYCLES {
    uuid id PK
    uuid plan_id FK,UK
    uuid user_id FK
    date starts_on
    date ends_on
    jsonb items
    jsonb promotions
    text promotion_source_url
    timestamptz created_at
  }
```

Relacja plan → zakupy to **0 lub 1**, nie bezwarunkowe 1:1: zapis zakupów
może się nie udać po zapisaniu planu. `plan_id` jest unikalne; oba inserty
nie tworzą jednej transakcji.

`profiles.settings` przechowuje cel, wagę, wzrost, treningi, ręczne kalorie,
g/kg białka, liczbę posiłków i dni zakupów; klient może zapisać także stan UI.
Nie ma osobnych kolumn SQL dla tych ustawień. `shopping_state` to mapa
`nazwa produktu → boolean`; nie jest osobną historią zakupów dla każdego cyklu.

`meal_plans.content` ma `schema_version: 3` i `days[]`; dzień zawiera posiłki,
składniki oraz sumy makro. Starsze formaty pozostają odczytywalne, ale nie są
automatycznie migrowane. `shopping_cycles.items` zawiera zsumowane ilości do
zużycia, **nie liczbę opakowań sklepowych**.

Ograniczenia SQL: kalorie planu ≥1200, białko ≥1, koniec cyklu ≥ początek.
Automatyczny kalkulator 1.0.1 ma osobny próg 1500. Ręczny cel omija próg
kalkulatora, ale nie ograniczenie tabeli.

## Granice zaufania i bezpieczeństwo

| Obszar | Odpowiedzialność |
| --- | --- |
| Klient | Prezentacja, walidacja formularza, lokalny zapis, synchronizacja |
| Auth | Weryfikacja linku i sesji użytkownika |
| RLS | Profil: odczyt/insert/update własnego rekordu; plany i cykle: odczyt własnych |
| Edge | Weryfikacja JWT przez `auth.getUser()`, odczyt profilu po ID sesji, walidacja wyniku i zapis |
| AI | Generowanie propozycji dań i szacunkowego makro; nie jest źródłem praw dostępu |

Przeglądarka nie ma polityk zapisu planów/cykli. Edge zapisuje je z użyciem
`service_role` **po** sprawdzeniu użytkownika. `OPENAI_API_KEY` i `service_role`
nie mogą trafić do frontendu, Wiki ani przykładowych wywołań.
Publiczny klucz Supabase nie zastępuje JWT użytkownika.

Kod Edge ustawia CORS `Access-Control-Allow-Origin: *`. Nie jest to mechanizm
autoryzacji. Dostęp jest oparty na JWT i RLS; nie należy osłabiać ich na czas testów.

## Reguły kalkulacji i generatora

```text
baza = masa × (cut: 28, keep: 31, gain: 34)
dodatek = masa × 2,5 × trainingsPerWeek / 7
automatyczne kcal = max(1500, round(baza + dodatek))
białko = round(masa × protein)
```

Ręczne kalorie mają pierwszeństwo. Treningi: 0–14 co 0,5; brak pola lub null = 0.
Założenie produktu: 60 minut sesji siłowej 3,5 MET, dodatek ponad spoczynek.
To heurystyka MVP, nie pełny model BMR/TDEE. Wzrost nie uczestniczy we wzorze.

Model AI: `gpt-5-mini`; serwer żąda JSON w instrukcji i potem go parsuje oraz
waliduje. Nie należy mylić tego z walidacją odpowiedzi przez ścisły schemat API.
Serwer sumuje składniki, normalizuje kg→g i l→ml, odrzuca całe powielone dni
oraz filtruje promocje według składników, źródeł i dat.

Nie ma niezależnego audytu cen/dostępności, semantycznej walidacji wszystkich
przepisów ani kontroli odchylenia makro/kalorii od celu. Dostępność `biedronka:true`
i wartości odżywcze nadal deklaruje model.

## Odczyt i czas

UI pobiera najnowszy utworzony plan z `cycle_end >= dzisiejsza data UTC`, nie
udostępnia archiwum. Generator wyznacza start i koniec cyklu w UTC; nagłówek
„Dzisiaj” i wybór dnia korzystają również z lokalnej daty przeglądarki. W pobliżu
północy granice stref mogą się różnić.

Źródła wersji: [UI](https://github.com/kamilsulkowski-code/DietSupportApp/blob/v1.0.1/dist/index.html),
[Edge](https://github.com/kamilsulkowski-code/DietSupportApp/blob/v1.0.1/supabase/functions/generate-plan/index.ts),
[profil i RLS](https://github.com/kamilsulkowski-code/DietSupportApp/blob/v1.0.1/docs/supabase-schema.sql),
[plany i cykle](https://github.com/kamilsulkowski-code/DietSupportApp/blob/v1.0.1/supabase/migrations/20261001_ai_meal_plans.sql).

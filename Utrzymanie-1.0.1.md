# Utrzymanie, wymagania i weryfikacja — 1.0.1

[Spis dokumentacji](https://github.com/kamilsulkowski-code/DietSupportApp/wiki)
· [API](https://github.com/kamilsulkowski-code/DietSupportApp/wiki/API-1.0.1)

## Zidentyfikowany stan wydania

- Tag: `v1.0.1`; commit: `f22b0e9a1e2a436fe9133e8b3429c8c8ef139436`.
- Zmiana funkcjonalna: [#5](https://github.com/kamilsulkowski-code/DietSupportApp/issues/5).
  Kod i dokumentacja: [PR #6](https://github.com/kamilsulkowski-code/DietSupportApp/pull/6).
- [Milestone 1.0.1](https://github.com/kamilsulkowski-code/DietSupportApp/milestone/2),
  etykieta zadania `v1.0.1`, [Release](https://github.com/kamilsulkowski-code/DietSupportApp/releases/tag/v1.0.1).
- Frontend: [GitHub Pages](https://kamilsulkowski-code.github.io/DietSupportApp/),
  publiczny manifest `/DietSupportApp/version.json`.
- Supabase DietApp: projekt `ulaluorcrvwnnylqbngg`, funkcja `generate-plan`.
  Git blob wdrożonego źródła: `7ab1271d11d46a098b049388731b3aecc791e8ab`.

Wiki ma własną historię commitów; nie należy przesuwać tagu aplikacji, aby
dopisać dokumentację. Strony Wiki tej wersji zachowują sufiks `1.0.1`.

## Macierz wymagań zadania #5

| Kryterium | Kod z tagu | Testy |
| --- | --- | --- |
| #5.1 — wybór treningów | `dist/index.html`: `trainingsPerWeek`, `renderSettings`, `updateCalorieEstimate` | K1 oraz test reakcji podglądu |
| #5.2 — zapis | submit, `syncToCloud`, `restoreFromCloud`; JSONB `profiles.settings` | K2: zapis/reload lokalny, zapis/odczyt chmurowy na atrapach, nieudana synchronizacja |
| #5.3 — wpływ na kalorie | UI `calorieTarget`; Edge `targetKcal`; parametr instrukcji AI i kolumna `target_kcal` | K3, 1305 kombinacji UI/Edge, test endpointu i blokowania błędnych treningów |

Źródło macierzy: [dokument wydania](https://github.com/kamilsulkowski-code/DietSupportApp/blob/v1.0.1/docs/releases/v1.0.1.md).
Źródłowych wymagań nie zastępujemy rozszerzeniami przyszłych wersji.

## Testy

W repozytorium, Node.js 24 i Python 3:

```bash
node --test scripts/training_settings.test.mjs scripts/generate_plan.test.mjs scripts/task3_acceptance.test.mjs scripts/auth_otp.test.mjs
python3 scripts/validate_site.py
```

| Zestaw | Liczba | Zakres |
| --- | --- | --- |
| `training_settings.test.mjs` | 13 | Treningi, zapis, zgodność kalkulacji i endpoint |
| `generate_plan.test.mjs` | 17 | Parser, walidacja, zakupy, promocje, duplikaty i zapis |
| `task3_acceptance.test.mjs` | 16 | Dni, daty, makro, ilustracje i starsze plany |
| `auth_otp.test.mjs` | 10 | Przygotowany, nieaktywny formularz kodów |
| Razem | 56 | Usługi zewnętrzne w testach zastąpione atrapami |

Przeglądarka przed wdrożeniem: zapis po przeładowaniu, ręczny cel, brak
poziomego przewijania przy 320/390/1440 px. Test izolowany UI:
`node scripts/serve_training_tests.mjs`, adres `http://127.0.0.1:4175/`.

Dowody wydania: [CI finalnego PR](https://github.com/kamilsulkowski-code/DietSupportApp/actions/runs/39018605191),
[CI main](https://github.com/kamilsulkowski-code/DietSupportApp/actions/runs/39018749787),
[Pages](https://github.com/kamilsulkowski-code/DietSupportApp/actions/runs/39018749785).
Przy wydaniu 1.0.1 porównano kod Edge po ponownym otwarciu edytora oraz
produkcyjne pliki `index.html`/`version.json` — zgodne z repozytorium.

**Nie wykonano:** pełnego nowego testu po rzeczywistym zalogowaniu z chmurą
i płatnym AI. Jest odłożony na prośbę właściciela, nie zaliczony na podstawie CI.
Test formularza OTP nie oznacza włączenia kodów ani skutecznej wysyłki poczty.

## Konfiguracja i sekrety

- Publiczne: URL i publishable/anon key w `dist/supabase-config.js`.
- Supabase Edge: `OPENAI_API_KEY`; zmienne serwera Supabase URL/anon/service role.
- Opcjonalny workflow AI review: osobny sekret `OPENAI_API_KEY` w GitHub Actions.
- Nigdy nie umieszczaj sekretów, tokenów użytkowników ani linków logowania w Wiki.
- Nie wyłączaj RLS/JWT ani potwierdzania adresu dla ułatwienia testów.
- Ustawienia SMTP, limity, dozwolone przekierowania i Auth są konfiguracją
  środowiska, nie kompletnym snapshotem tagu Git.

## Procedura wdrożenia

1. Powiąż zadanie, kryteria, PR i testy. Ustal finalny commit; sprawdź CI.
2. Zapisz możliwość cofnięcia: poprzedni tag i odpowiadające źródło Edge.
3. Wdróż `supabase/functions/generate-plan/index.ts` z zatwierdzonego kodu
   do właściwego projektu. Nie nadpisuj nowszych zmian bez porównania.
4. Przeładuj edytor i porównaj pełne zapisane źródło. Nie zmieniaj sekretów/JWT
   bez odrębnej potrzeby. W 1.0.1 brak migracji SQL.
5. Scal PR. Osobno sprawdź wynik CI i workflow publikacji Pages — obecny
   workflow wdrożenia nie ma zależności gwarantującej wcześniejszy sukces CI.
6. Sprawdź HTTP aplikacji/manifestu, zgodność plików i formularz bez naruszania
   profilu. Testy rzeczywistej sesji wykonuj zgodnie z uzgodnionym zakresem.
7. Opublikuj tag/Release na dokładnym commicie. Dodaj dowody do zadania i PR.

## Cofnięcie do 1.0.0

Tag `v1.0.0` wskazuje `e52c9dbf9999b2efe1273a349a15c3b55e841670`.
Tag jest punktem odniesienia, nie przyciskiem wycofania całego środowiska.

1. W nowej gałęzi/PR odtwórz frontend z tagu albo odwróć konkretne zmiany.
   Zachowaj historię, nie wykonuj force-push i nie przesuwaj tagów.
2. Osobno wdróż źródło `generate-plan` z `v1.0.0` do Supabase.
3. Po scaleniu sprawdź Pages, kod Edge i wersję/treść frontendu.
4. Nie cofaj danych użytkowników ani migracji przez przypadkowe uruchomienie
   starego SQL. W 1.0.1 nowego schematu SQL nie było.

Wersja 1.0.0 nie miała `version.json`, więc jego brak po pełnym odtworzeniu
nie jest sam w sobie dowodem awarii. Sprawdzaj również kod i commit wdrożenia.

## Diagnostyka i znane luki operacyjne

- Błąd 429 poczty i 429 generatora to różne usługi; odczytaj komunikat.
- 500 po zapisaniu planu może oznaczać brak cyklu zakupów. Sprawdź rekordy
  bez automatycznego ponawiania płatnej generacji.
- W kodzie nie ma wspólnej transakcji plan/zakupy, idempotencji, własnego
  rate limitera Edge ani pełnej walidacji wszystkich pól profilu.
- Nie ma dedykowanego monitoringu/SLO, automatycznej polityki retencji ani
  opisanego zweryfikowanego backupu/PITR w wydaniu. Nie zakładaj ich istnienia
  bez sprawdzenia rzeczywistej konfiguracji projektu i planu usługi.
- Makro i promocje są szacunkami/ustaleniami AI; filtry nie zastępują audytu.
- Wylogowanie nie czyści całego localStorage ani wszystkich danych wyświetlanych.

Źródła: [utrzymanie](https://github.com/kamilsulkowski-code/DietSupportApp/blob/v1.0.1/docs/operations.md),
[pipeline](https://github.com/kamilsulkowski-code/DietSupportApp/blob/v1.0.1/.github/workflows/deploy-pages.yml),
[schemat bazy](https://github.com/kamilsulkowski-code/DietSupportApp/blob/v1.0.1/docs/supabase-schema.sql).

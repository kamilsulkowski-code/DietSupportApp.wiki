# Przypadki użycia — 1.0.1

[Spis dokumentacji](https://github.com/kamilsulkowski-code/DietSupportApp/wiki)
· [Instrukcja](https://github.com/kamilsulkowski-code/DietSupportApp/wiki/Instrukcja-uzytkownika-1.0.1)

## Aktorzy i zakres

- **Gość:** ustawienia i przykładowy plan lokalny na swoim urządzeniu.
- **Zalogowany trenujący:** synchronizacja profilu, generowanie AI, odczyt planu i zakupy.
- **Opiekun projektu:** konfiguracja usług, wdrożenie, diagnostyka i przywrócenie wersji.
- **Usługi wspierające:** Supabase Auth/DB, dostawca e-mail i API AI.

Diagram funkcjonalny (Mermaid flowchart, nie formalny diagram UML use-case):

```mermaid
flowchart LR
  G[Gość] --> S[UC-01 Ustawienia]
  G --> D[UC-03 Plan lokalny]
  G --> L[UC-02 Logowanie]
  U[Zalogowany użytkownik] --> S
  U --> A[UC-04 Generowanie AI]
  U --> V[UC-05 Jadłospis dnia]
  U --> C[UC-06 Zakupy]
  U --> R[UC-07 Odtworzenie na urządzeniu]
  U --> O[UC-08 Wylogowanie]
  M[Opiekun projektu] --> P[UC-09 Wdrożenie i rollback]
```

## UC-01 — Zapis założeń i treningów

**Cel:** zdefiniować cel planu; wymagania #2 i #5. Warunek: otwarta strona.

1. Użytkownik otwiera „Ustawienia planu”/„Ustawienia”.
2. Wybiera cel i wpisuje wagę, wzrost, średnie treningi, opcjonalne kalorie,
   białko g/kg, liczbę posiłków i długość cyklu.
3. Podgląd pokazuje nowy cel; ręczne kalorie mają pierwszeństwo.
4. „Zapisz założenia” zapisuje dane lokalnie; przy sesji wykonuje upsert profilu.

**Wynik:** zapisane ustawienia; niezmieniony historyczny plan AI.
**Alternatywy:** nieprawidłowe treningi blokują zapis; błąd chmury pozostawia
zapis lokalny i komunikat o nieudanej synchronizacji.

## UC-02 — Logowanie linkiem e-mail

Warunki: konfiguracja Supabase i dostęp do skrzynki.

1. „Zaloguj się” → adres e-mail → „Wyślij link”.
2. Supabase/dostawca wysyła wiadomość; użytkownik otwiera najnowszy link.
3. Po powrocie do aplikacji klient wykrywa sesję i odczytuje własny profil,
   najnowszy niewygasły plan i przypisany cykl zakupów.

**Wynik:** sesja bieżącej przeglądarki. Nowy adres może utworzyć konto
(`shouldCreateUser:true`). Limit e-mail lub wygasły link nie ustanawia sesji.
Otworzenie linku w innej przeglądarce może ustanowić sesję właśnie tam.
Wersja 1.0.1 nie aktywuje formularza kodu OTP.

## UC-03 — Przykładowy plan bez logowania

Gość zapisuje założenia i ogląda lokalny jadłospis z przykładowej bazy dań
oraz listę zakupów. Nie wykonuje się płatne generowanie AI. To tryb demonstracyjny;
nie należy traktować przeskalowanych makro jako zweryfikowanych analiz receptur.

## UC-04 — Nowy plan AI

**Wymaganie #4.** Warunki: poprawna sesja, profil i dostępna usługa AI.

1. Użytkownik zapisuje założenia i wybiera „Wygeneruj plan”.
2. Klient synchronizuje profil; niepowodzenie blokuje wywołanie Edge.
3. Edge sprawdza użytkownika, odczytuje profil i wylicza cele.
4. AI proponuje dni/posiłki i pasujące oferty; serwer waliduje dane, liczy zakupy.
5. Serwer zapisuje plan, następnie zakupy, i zwraca plan.
6. Klient odczytuje wynik, czyści zaznaczenia zakupów i otwiera „Plan dnia”.

**Alternatywy:** 401 — brak sesji; 400 — profil/treningi/dni/posiłki;
429 — limit lub środki API; 502 — błąd AI/plan nieprawidłowy/powielone dni;
500 — błąd zapisu. Przy błędzie zapisu zakupów plan może już istnieć.
Nie ma idempotency key ani automatycznego ponawiania płatnego wywołania.

## UC-05 — Odczyt dnia i przepisu

**Wymaganie #3.** Wybrany plan zawiera dni. Użytkownik wybiera datę, widzi listę
posiłków, sumę makro i rozwija posiłek, aby zobaczyć składniki i przygotowanie.
Brak dzisiejszej daty w cyklu powoduje komunikat na dashboardzie, nie podmianę
na inny dzień. Stary plan bez tłuszczów/węglowodanów pokazuje brak danych.
Bez planu AI wybór daty jest niedostępny — prezentowany jest plan lokalny.

## UC-06 — Realizacja zakupów

**Wymaganie #1.** Użytkownik ogląda zakres dat, produkty pogrupowane w kategorie,
ilości i ewentualne promocje. Zaznacza produkty w koszyku lub wybiera „Oznacz
jako kupione”. Oznaczenia są zapisywane lokalnie i przy sesji synchronizowane.
Nie powstaje osobne zamówienie w Biedronce ani transakcja finansowa.
Puste promocje nie oznaczają błędu listy produktów.

## UC-07 — Odtworzenie na innym urządzeniu

Użytkownik loguje się tym samym adresem. Aplikacja pobiera profil i ostatni
plan spełniający filtr daty. Nie ma scalania konfliktów ani synchronizacji
real-time pomiędzy otwartymi urządzeniami; równoległy zapis może nadpisać dane.
Bez internetu nie ma gwarancji pełnego trybu offline ani synchronizacji później.

## UC-08 — Wylogowanie

Przycisk z adresem użytkownika kończy sesję przez `signOut({scope:'local'})`.
Nie wylogowuje innych urządzeń, nie usuwa konta i nie czyści wszystkich lokalnych
danych ani od razu wszystkich wyświetlonych widoków. Na wspólnym urządzeniu
należy dodatkowo zadbać o usunięcie danych witryny w przeglądarce.

## UC-09 — Publikacja wersji

Opiekun wiąże wymagania z PR, testami, tagiem i Release; wdraża źródło Edge,
potem frontend, i weryfikuje oba. Wycofanie frontendu nie cofa bazy, sekretów
ani konfiguracji Auth. Szczegóły: [utrzymanie](https://github.com/kamilsulkowski-code/DietSupportApp/wiki/Utrzymanie-1.0.1).

## Traceability

| Zadanie | Przypadki | Weryfikacja kodowa |
| --- | --- | --- |
| #1 | UC-06 | Widok zakupów; zakres MVP zaakceptowany w 1.0.0 |
| #2 | UC-01 | Formularz, lokalny/chmurowy profil |
| #3 | UC-05 | `task3_acceptance.test.mjs` — 16 testów |
| #4 | UC-04 | `generate_plan.test.mjs` — 17 testów |
| #5.1, #5.2, #5.3 | UC-01 i UC-04 | `training_settings.test.mjs` — 13 testów |

`auth_otp.test.mjs` ma 10 testów przygotowanego formularza OTP; nie dowodzi
aktywacji OTP ani dostarczania e-maili w produkcji. Pełny zalogowany test
chmury/AI pozostaje odłożony.

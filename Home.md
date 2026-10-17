# DietSupportApp — dokumentacja projektu 1.0.1

Stan dokumentacji: **17 października 2026**, wersja **1.0.1**.
Opis dotyczy kodu z tagu `v1.0.1`, nie przyszłych funkcji ani dowolnego stanu `main`.

| Punkt odniesienia | Wartość |
| --- | --- |
| Aplikacja | [Forma / DietSupportApp](https://kamilsulkowski-code.github.io/DietSupportApp/) |
| Wydanie | [Release 1.0.1](https://github.com/kamilsulkowski-code/DietSupportApp/releases/tag/v1.0.1) |
| Commit wydania | [f22b0e9a1e2a436fe9133e8b3429c8c8ef139436](https://github.com/kamilsulkowski-code/DietSupportApp/commit/f22b0e9a1e2a436fe9133e8b3429c8c8ef139436) |
| Manifest produkcyjny | [version.json](https://kamilsulkowski-code.github.io/DietSupportApp/version.json) |
| Nowa funkcja 1.0.1 | [Zadanie #5](https://github.com/kamilsulkowski-code/DietSupportApp/issues/5), [PR #6](https://github.com/kamilsulkowski-code/DietSupportApp/pull/6) |

## Spis dokumentacji

1. [Architektura i model danych](https://github.com/kamilsulkowski-code/DietSupportApp/wiki/Architektura-1.0.1) — komponenty, granice zaufania, ERD i reguły obliczeń.
2. [Przypadki użycia](https://github.com/kamilsulkowski-code/DietSupportApp/wiki/Przypadki-uzycia-1.0.1) — aktorzy, warunki, scenariusze i błędy.
3. [Diagramy sekwencji](https://github.com/kamilsulkowski-code/DietSupportApp/wiki/Sekwencje-1.0.1) — logowanie, synchronizacja i generowanie.
4. [Specyfikacja API](https://github.com/kamilsulkowski-code/DietSupportApp/wiki/API-1.0.1) — endpoint, schematy, błędy, OpenAPI i interfejsy Supabase.
5. [Instrukcja użytkownika](https://github.com/kamilsulkowski-code/DietSupportApp/wiki/Instrukcja-uzytkownika-1.0.1) — ustawienia, logowanie, jadłospis, zakupy i rozwiązywanie problemów.
6. [Utrzymanie i weryfikacja](https://github.com/kamilsulkowski-code/DietSupportApp/wiki/Utrzymanie-1.0.1) — testy, wdrożenie, rollback i śledzenie wymagań.

## Czym jest aplikacja

Responsywna aplikacja jednostronicowa pomaga zapisać założenia diety, oszacować
kalorie i białko, wygenerować wielodniowy plan AI i wyliczyć zakupy ze składników.
Frontend jest hostowany na GitHub Pages. Supabase zapewnia logowanie e-mail,
przechowywanie danych oraz funkcję serwerową `generate-plan`.

Bez logowania dostępne są lokalne ustawienia i przykładowy plan. Generowanie
AI i synchronizacja między urządzeniami wymagają konta/sesji Supabase.

## Co jest aktywne, a co nie

- Produkcyjne logowanie w 1.0.1 używa **linku w e-mailu**, nie kodu wpisywanego w aplikacji.
- Formularz kodu OTP istnieje w kodzie, lecz flaga `emailOtpEnabled` nie jest aktywna w konfiguracji tego tagu.
- Wartości odżywcze i kalorie są orientacyjne. Nie jest to narzędzie medyczne ani kalkulator gwarantujący indywidualne zapotrzebowanie.
- Brak obsługi alergii/wykluczeń w formularzu. Nie należy zakładać, że AI ochroni użytkownika przed alergenami.
- Zmiana ustawień nie przepisuje zapisanych planów. Należy wygenerować nowy plan.
- Zaliczone: 56 testów automatycznych oraz opisane w wydaniu kontrole przeglądarki i wdrożenia.
- **Odłożone:** pełny test po rzeczywistym zalogowaniu z chmurą i płatnym generowaniem. Nie oznaczamy go jako zaliczonego.

## Wersjonowanie dokumentacji

Strony z sufiksem `1.0.1` stanowią opis tej wersji. Wiki ma własną historię Git,
nie jest częścią tagu kodu aplikacji. Odnośniki do źródeł wskazują tag `v1.0.1`.
Aktualizacja Wiki nie zmienia wdrożenia ani istniejących tagów.

Źródła: [wymagania](https://github.com/kamilsulkowski-code/DietSupportApp/blob/v1.0.1/docs/requirements.md),
[opis wydania i traceability](https://github.com/kamilsulkowski-code/DietSupportApp/blob/v1.0.1/docs/releases/v1.0.1.md).

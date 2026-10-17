# Diagramy sekwencji — 1.0.1

[Spis dokumentacji](https://github.com/kamilsulkowski-code/DietSupportApp/wiki)
· [Architektura](https://github.com/kamilsulkowski-code/DietSupportApp/wiki/Architektura-1.0.1)

Diagramy przedstawiają przepływy zaimplementowane w kodzie. Nie są deklaracją
wykonania odłożonych testów po rzeczywistym zalogowaniu.

## 1. Logowanie linkiem i odtworzenie danych

```mermaid
sequenceDiagram
  actor U as Użytkownik
  participant UI as Przeglądarka
  participant A as Supabase Auth
  participant M as E-mail
  participant DB as Data API z RLS
  U->>UI: Adres e-mail i Wyślij link
  UI->>A: signInWithOtp - redirect do aplikacji
  alt Wysłanie przyjęte
    A->>M: Wiadomość z linkiem
    M-->>U: Link jednorazowy
    U->>A: Otwarcie linku
    A-->>UI: Powrót do aplikacji i sesja
    UI->>A: getSession / onAuthStateChange
    UI->>DB: SELECT profiles dla auth.uid
    alt Profil istnieje
      DB-->>UI: settings i shopping_state
      UI->>DB: Najnowszy plan z cycle_end >= dzisiaj UTC
      DB-->>UI: meal_plan lub brak
      opt Plan istnieje
        UI->>DB: shopping_cycles po plan_id
        DB-->>UI: Zakupy i snapshot promocji
      end
      UI-->>U: Odtworzone widoki
    else Brak profilu
      UI->>DB: UPSERT lokalnych ustawień jako własny profil
    end
  else Limit lub błąd wysyłki
    A-->>UI: Błąd
    UI-->>U: Komunikat - brak nowej sesji
  end
```

RLS filtruje rekordy niezależnie od parametrów klienta. Link otwarty w innym
profilu przeglądarki nie loguje automatycznie pierwotnego profilu.

## 2. Zmiana średniej liczby treningów

```mermaid
sequenceDiagram
  actor U as Użytkownik
  participant UI as Formularz
  participant LS as localStorage
  participant DB as profiles przez Data API
  U->>UI: Zmiana treningów, wagi lub kalorii
  UI->>UI: trainingCount + calorieTarget
  UI-->>U: Podgląd - ręczny cel ma pierwszeństwo
  U->>UI: Zapisz założenia
  UI->>UI: Walidacja treningów
  UI->>LS: Zapis forma-settings
  alt Jest sesja
    UI->>DB: UPSERT settings i shopping_state
    alt Zapis chmurowy udany
      DB-->>UI: Sukces
      UI-->>U: Zapisano i zsynchronizowano
    else Błąd chmury
      DB-->>UI: Błąd
      UI-->>U: Zapisano lokalnie - synchronizacja nieudana
    end
  else Gość
    UI-->>U: Zapisano na tym urządzeniu
  end
  Note over UI,DB: Nie zmieniamy historycznych planów AI
```

## 3. Generowanie i zapis cyklu

```mermaid
sequenceDiagram
  actor U as Użytkownik
  participant UI as Przeglądarka
  participant E as Edge generate-plan
  participant A as Supabase Auth
  participant DB as Postgres
  participant AI as API AI
  participant B as Biedronka - źródło ofert
  U->>UI: Wygeneruj plan
  UI->>DB: Synchronizacja profilu przez RLS
  alt Synchronizacja nieudana
    DB-->>UI: Błąd
    UI-->>U: Zatrzymanie przed wywołaniem AI
  else Synchronizacja udana
    UI->>E: POST {} i JWT użytkownika
    E->>A: auth.getUser z JWT
    A-->>E: Użytkownik lub błąd
    E->>DB: Odczyt settings dla ID użytkownika
    DB-->>E: Ustawienia
    E->>E: Walidacja i wyliczenie celów
    E->>AI: Cele, dni, posiłki, instrukcja i web_search
    AI->>B: Wyszukanie aktualnych ofert
    B-->>AI: Źródła ofert
    AI-->>E: Odpowiedź i źródła
    alt Limit lub błędna odpowiedź
      E-->>UI: 429 lub 502
      UI-->>U: Komunikat - brak automatycznej płatnej próby
    else Odpowiedź do przetworzenia
      E->>E: Parse JSON, daty, składniki, makro, duplikaty
      E->>E: Sumowanie zakupów i filtrowanie promocji
      E->>DB: INSERT meal_plans
      alt Zapis planu nieudany
        E-->>UI: 500 - nie zapisano planu
      else Plan zapisany
        E->>DB: INSERT shopping_cycles
        alt Zapis zakupów nieudany
          Note over E,DB: Plan pozostaje - brak wspólnej transakcji
          E-->>UI: 500 - plan zapisano, zakupów nie
        else Oba zapisy udane
          E-->>UI: 200 z plan
          UI->>DB: Odczyt najnowszego planu i zakupów
          UI->>UI: Reset zaznaczeń i render
          UI-->>U: Plan dnia
        end
      end
    end
  end
```

Diagram generowania skraca ścieżki 401/400/503: przy braku sesji, profilu,
poprawnych ustawień lub sekretu serwer kończy obsługę wcześniej. Szczegóły
i kolejność kontroli: [API](https://github.com/kamilsulkowski-code/DietSupportApp/wiki/API-1.0.1).

Źródło wszystkich sekwencji: [UI](https://github.com/kamilsulkowski-code/DietSupportApp/blob/v1.0.1/dist/index.html)
i [Edge](https://github.com/kamilsulkowski-code/DietSupportApp/blob/v1.0.1/supabase/functions/generate-plan/index.ts).

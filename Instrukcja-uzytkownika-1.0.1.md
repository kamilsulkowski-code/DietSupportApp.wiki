# Instrukcja użytkownika — 1.0.1

[Spis dokumentacji](https://github.com/kamilsulkowski-code/DietSupportApp/wiki)
· [Przypadki użycia](https://github.com/kamilsulkowski-code/DietSupportApp/wiki/Przypadki-uzycia-1.0.1)

## Szybki start

1. Otwórz [aplikację Forma](https://kamilsulkowski-code.github.io/DietSupportApp/).
2. Przejdź do „Ustawienia planu” na komputerze lub „Ustawienia” na telefonie.
3. Uzupełnij założenia i wybierz „Zapisz założenia”.
4. Aby zapisać plan AI i odtworzyć go na innym urządzeniu, zaloguj się.
5. Po zalogowaniu sprawdź odtworzone ustawienia, zapisz ewentualne zmiany,
   a następnie wybierz „Wygeneruj plan”.
6. Oglądaj posiłki w „Planie dnia” i produkty w „Liście zakupów”.

Bez logowania widoczny jest przykładowy plan lokalny. Kliknięcie generowania
bez sesji wyświetla prośbę o zalogowanie — nie tworzy planu AI.

## Ustawienia planu

| Pole | Jak używać |
| --- | --- |
| Cel diety | Redukcja, Budowa mięśni lub Utrzymanie |
| Aktualna waga | Masa w kg, 35–250 |
| Wzrost | 120–230 cm; zapisywany, lecz nie uczestniczy obecnie w kalkulacji kalorii |
| Średnia liczba treningów | 0–14 co 0,5; np. 3,5 jako średnia z kilku tygodni |
| Kaloryczność dzienna | Zostaw puste dla oszacowania lub wpisz własny cel, minimum formularza 1200 |
| Białko | 1–3 g na kg masy ciała, krok 0,1 |
| Posiłki dziennie | 3, 4 lub 5 |
| Zakupy co ile dni? | 2, 3, 5 lub 7 |

Podgląd reaguje na zmianę założeń, ale **do zapisu trzeba nacisnąć przycisk**.
Ręczne kalorie mają pierwszeństwo, więc przy wypełnionym polu kalorii zmiana
treningów nie zwiększy celu. Żeby treningi wpływały na automatyczny cel, usuń
ręczną wartość i zapisz ustawienia.

Przykład orientacyjny: 70 kg, utrzymanie, bez ręcznych kalorii:
0 treningów → 2170 kcal; 3 → 2245 kcal; 7 → 2345 kcal.
Z ręcznym celem 2000 kcal wszystkie te ustawienia zachowają 2000 kcal.
Białko zmienia się od wagi i g/kg, nie od samej liczby treningów.

Szacunek treningowy zakłada 60 min umiarkowanej sesji siłowej; nie zna Twojego
faktycznego czasu i intensywności. Automatyczne minimum to 1500 kcal, co przy
niskiej masie może zamaskować zmianę między małymi liczbami treningów.
Nie jest to uniwersalna porada dietetyczna.

Po zapisie przeczytaj komunikat: „Zapisano na tym urządzeniu”, „Zapisano
i zsynchronizowano” albo informacja o nieudanej synchronizacji. Zapis lokalny
nie oznacza zapisu na koncie. Nowe założenia nie zmieniają starego planu AI.

## Logowanie w wersji 1.0.1

1. Wybierz „Zaloguj się”.
2. Wpisz adres e-mail i wybierz „Wyślij link”.
3. Sprawdź skrzynkę i folder spam. Otwórz najnowszy link w przeglądarce,
   w której chcesz używać aplikacji.
4. Po powrocie aplikacja odtworzy profil i najnowszy niewygasły plan konta.

To **logowanie linkiem**, nie kodem wpisywanym w aplikacji. Nowy adres może
utworzyć konto. Nie publikuj linku w zgłoszeniach — jest jednorazowym
poświadczeniem logowania. Nie przesyłaj też kodów, JWT ani kluczy API.

Link otwarty w innej przeglądarce może zalogować tamtą przeglądarkę, nie tę
pierwotną. Nie klikaj wielokrotnie starego linku. Przy limicie poczty odczekaj
zgodnie z komunikatem; ponawianie nie omija limitu dostawcy.

## Generowanie nowego planu

1. Po zalogowaniu sprawdź założenia z konta. Odtworzenie chmury może zastąpić
   wcześniejsze lokalne ustawienia — nie ma automatycznego scalania konfliktów.
2. Zapisz ustawienia i upewnij się, że synchronizacja się powiodła.
3. Wybierz „Wygeneruj plan” i poczekaj; przycisk pokazuje „Tworzenie planu AI…”.
4. Po sukcesie otworzy się „Plan dnia”. Nowy cykl ma tyle dni, ile ustawiono
   przy częstotliwości zakupów; dotychczasowe zaznaczenia zakupów są zerowane.

Nie zamykaj ani nie ponawiaj żądania pochopnie — generowanie może obciążać
środki skonfigurowanego konta API. Nie ma gwarancji, że przerwanie przeglądarki
zatrzyma już uruchomione przetwarzanie serwera.

## Plan dnia

- Wybierz datę w selektorze. Data, posiłki i sumy dotyczą wybranego dnia.
- Rozwiń posiłek, aby zobaczyć ilości składników i krótkie przygotowanie.
- Ilustracja przedstawia kategorię produktu/dania, nie zdjęcie konkretnej porcji.
- Pełne makro jest dostępne w nowych planach; przy historycznych brakach
  aplikacja pokazuje brak danych, nie wymyślone zera.
- „Twój plan” pokazuje dzisiejsze posiłki. Jeśli dzisiaj nie należy do cyklu,
  wybierz inną datę lub wygeneruj nowy plan.

UI nie udostępnia pełnego archiwum i ręcznej edycji zapisanych receptur.
Bez planu AI selektor dat jest wyłączony.

## Lista zakupów

Sprawdź daty cyklu. Ilości są zsumowane z posiłków wszystkich dni. Zaznacz
produkt w koszyku lub wybierz „Oznacz jako kupione”, aby zaznaczyć wszystkie.
To zapis stanu listy, nie zakup w sklepie.

Ilości są do zużycia: samodzielnie dobierz opakowania. Wagi ryżu/makaronu
dotyczą produktu przed gotowaniem, konserw — po odsączeniu, zgodnie z instrukcją
generatora. Sprawdź treść receptury i rzeczywiste etykiety produktów.

Promocje mogą być puste. Oznacza to brak potwierdzonych pasujących ofert,
nie brak listy zakupów. Oferty to zapisany snapshot dnia generowania — cena
i dostępność w konkretnym sklepie mogą się różnić. Link „Zobacz oferty Biedronki”
prowadzi do zewnętrznej strony.

## Drugie urządzenie i wylogowanie

Zaloguj się tym samym e-mailem. Odtwarzane są ustawienia, stan zakupów i najnowszy
plan spełniający warunek daty. Nie edytuj równocześnie na wielu urządzeniach,
jeśli nie chcesz ryzykować nadpisania nowszych ustawień.

Przycisk „Wyloguj” kończy sesję bieżącej przeglądarki, nie usuwa konta, historii
w bazie ani wszystkich lokalnych danych. Na współdzielonym urządzeniu nie
traktuj wylogowania jako wyczyszczenia danych witryny i wszystkich widoków.
Usunięcie danych witryny z przeglądarki usunie lokalne niezsynchronizowane zmiany.

## Rozwiązywanie problemów

| Objaw | Co zrobić |
| --- | --- |
| Treningi nie zmieniają kalorii | Sprawdź ręczną kaloryczność; usuń ją dla automatycznego celu. Zapisz założenia. Możliwe też działanie progu minimum |
| Po zmianie założeń stare posiłki pozostają | To oczekiwane; wygeneruj nowy plan |
| Brak dat do wyboru | Widoczny jest plan lokalny, nie wielodniowy plan AI |
| Limit e-mail/Supabase | Nie klikaj wielokrotnie; odczekaj, sprawdź najnowszą wiadomość i zgłoś opiekunowi |
| Błąd/wygaśnięcie linku | Poproś o nowy link po upływie ograniczenia; otwórz najnowszy |
| Nieudana synchronizacja | Dane są lokalne; sprawdź połączenie i ponów zapis. Generator blokuje użycie starych założeń |
| Limit lub środki API AI | Zgłoś opiekunowi aplikacji; to inny limit niż poczta logowania |
| Powielony/nieprawidłowy plan | Walidator odrzucił wynik; stary plan nie jest automatycznie naprawiony. Nie ponawiaj płatnych prób seryjnie |
| Plan zapisano, ale nie listę zakupów | Zgłoś częściowy zapis. Opiekun powinien sprawdzić dane; odświeżenie może pokazać niepełny cykl |

Przy zgłoszeniu podaj wersję z [manifestu](https://kamilsulkowski-code.github.io/DietSupportApp/version.json),
widok, czas zdarzenia, kroki i komunikat. Nie dołączaj linku logowania, tokenów,
kluczy, haseł ani pełnych prywatnych danych żywieniowych. Formularz nie obsługuje
alergii i wykluczeń — zawsze weryfikuj skład posiłków samodzielnie.

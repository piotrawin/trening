# Iron Log – dashboard treningowy na GitHub Pages

Dashboard działa jako strona internetowa i jako aplikacja na telefonie (ikona na ekranie głównym, działa też offline).

## Co jest w paczce

| Plik / folder | Do czego służy |
|---|---|
| `index.html` | Dashboard z wbudowaną historią (treningi do 11 grudnia 2026, zegarek, waga) |
| `manifest.webmanifest`, `sw.js`, `icons/` | Instalacja na telefonie, ikona z sylwetką i działanie offline |
| `GIF/` | Animacje ćwiczeń. Są tu tylko nowe pliki 19, 20, 22 i 23 |
| `data/workout_data.csv` | Eksport z Hevy. Dashboard wczytuje go sam przy każdym otwarciu |
| `.nojekyll` | Wyłącza przetwarzanie plików przez GitHub Pages |

## Ważne: kto zobaczy dane

Na darmowym koncie GitHub Pages działa tylko dla **publicznych** repozytoriów. Każdy, kto zna adres strony, zobaczy Twoje treningi, wagę i skład ciała. Nawet przy płatnym planie i prywatnym repozytorium sama strona Pages pozostaje publiczna (wyjątek: GitHub Enterprise). Zdjęcia sylwetki **nie** trafiają do repozytorium: zostają w pamięci przeglądarki na danym urządzeniu.

## Pierwsze wgranie (z komputera, ok. 10 minut)

1. Załóż konto na github.com i kliknij **New repository**. Nazwa np. `iron-log`, widoczność **Public**, utwórz.
2. W nowym repozytorium kliknij **uploading an existing file** i przeciągnij **całą zawartość** tego folderu (razem z folderami `icons`, `GIF`, `data` i plikiem `.nojekyll`).
3. Dograj swoje animacje `1.gif`–`18.gif` z `G:\Mój dysk\PRYWATNE\SIŁOWNIA\GIF\` do folderu `GIF` w repozytorium.
4. Kliknij **Commit changes**.
5. Wejdź w **Settings → Pages**. W „Build and deployment” wybierz **Deploy from a branch**, gałąź `main`, folder `/ (root)`, **Save**.
6. Po 1–2 minutach strona będzie pod adresem `https://TWOJA-NAZWA.github.io/iron-log/`.

## Instalacja na telefonie

- **iPhone (Safari):** otwórz adres, stuknij **Udostępnij → Do ekranu początkowego**.
- **Android (Chrome):** otwórz adres, menu ⋮ → **Zainstaluj aplikację** (lub „Dodaj do ekranu głównego”).

## Nowe treningi z Hevy

1. Hevy: **Profil → Ustawienia → Eksportuj i importuj dane → Eksportuj treningi**.
2. W repozytorium wejdź do folderu `data`, **Add file → Upload files** i wgraj plik `workout_data.csv` (zastąp stary). Da się to zrobić z telefonu w przeglądarce.
3. Otwórz dashboard. Nowe treningi wczytają się same i pojawi się krótki komunikat.

Zawsze możesz wgrywać pełny eksport: treningi już wczytane są pomijane, a poprawione w Hevy podmieniane. Opcjonalnie w `data/` możesz też trzymać `zegarek_treningi.csv`, `pomiary_wagi_pelne.csv` i `pomiary_obwodow.csv`.

## Dane z zegarka (kalorie, czas, tętno)

Wpisujesz je ręcznie w dashboardzie:

- **Dziennik:** przy treningu kliknij **Dodaj z zegarka**. Data, godzina i czas trwania (z Hevy) są już wpisane, uzupełniasz kalorie i tętno.
- **Dane i import → Dodaj trening z zegarka ręcznie:** dla dowolnego dnia, także bez ćwiczeń w Hevy (np. cardio).

Wpisy zapisują się w przeglądarce, na której je dodałeś. Żeby były widoczne na każdym urządzeniu, kliknij w zakładce Dane i import **Pobierz CSV zegarka** i wgraj plik `zegarek_treningi.csv` do folderu `data` w repozytorium. Dashboard wczyta go sam, tak jak eksport z Hevy.

## GIF-y nowych ćwiczeń

W **Dane i import → GIF-y ćwiczeń** ćwiczenia bez animacji są na początku listy.

- **Wgraj GIF** zapisuje animację w tej przeglądarce (na tym urządzeniu).
- Żeby animacja była widoczna wszędzie, wgraj plik do folderu `GIF` w repozytorium pod nazwą podaną przy ćwiczeniu (np. `GIF/squat-barbell.gif`).

## Dane zapisane w przeglądarce

Ręczne zmiany (pomiary obwodów, notatki dnia, ustawienia ćwiczeń, zdjęcia, wgrane GIF-y) zapisują się osobno w każdej przeglądarce. Telefon i komputer ich nie współdzielą. Do przenoszenia służy **Pełny backup (JSON)** w zakładce Dane i import.

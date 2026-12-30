# EUROPEAN PROFESSIONAL TRUCKER — Site Changelog

Oficjalny dziennik zmian strony statusowej i devloga dla projektu **European Professional Trucker** (wersja gry **0.15 Early Dev**).

## 📜 Changelog strony

### 2026-12-30 — Odliczanie do V0.35 Early Dev 
* **Dodano:** kartę z odliczaniem na żywo (dni, godziny, minuty, sekundy) do wersji **V0.35 Early Dev** w sekcji **Przegląd**, z godziną premiery ustawioną na **15:00 (30 grudnia 2026)**
* **Zaktualizowano:** tłumaczenia etykiet odliczania oraz komunikatu premiery we wszystkich 7 językach (`pl`, `en`, `es`, `be`, `ru`, `uk`, `de`).

### 2026-12-30 — Violet Prism Dock na mobile i usunięcie minimapy
* **Dodano:** dolny dok nawigacyjny **Violet Prism Dock** (szklany efekt z fioletowym połyskiem, podświetleniem aktywnej sekcji i animacją refleksu, widoczny na telefonie oraz z obsługą bezpiecznych marginesów ekranu) oparty na 4 ikonach: `overviewicon.png`, `mapicon.png`, `changelogicon.png` oraz `allicon.png`.
* **Zmieniono:** usunięto sekcję minimapy ze strony; zakładka lokacji prezentuje galerię zdjęć w lightboxie.
* **Zaktualizowano:** tłumaczenia nazw przycisków doku we wszystkich 7 językach (`pl`, `en`, `es`, `be`, `ru`, `uk`, `de`).

### 2026-12-30 — Wsparcie Mobilne
* **Dodano:** pasek zakładek/kategorii w `index.html` (**Przegląd**, **Lokacje**, **UI i Changelog**, **Wszystko**) oraz synchronizację przełączania sekcji w jednym pliku, aby skrócić scrollowanie na telefonie bez rozbijania projektu na osobne podstrony.
* **Zaktualizowano:** tłumaczenia nazw zakładek we wszystkich 7 językach.

### 2026-12-30 — Rozmiar mapy, najdłuższa droga i skalowanie
* **Zmieniono:** rozdzielono statystyki trasy na **Najdłuższą drogę** (`210 m` / `748,8 studów`) oraz **Łączny rozmiar mapy** (`~0,039 km²`, czyli `183,8 × 209,7 m` przy `Size = 656.6, 1, 748.8` i skali `1 stud = 0,28 m`).
* **Zaktualizowano:** wpisy w sekcji changelog oraz opisy w 7 językach.

### 2026-12-30 — Galeria, minimapa i animacje
* **Dodano:** galerię lokacji (**Zajazd Schabowy** oraz stacja paliw **PolTank**) z podglądem pełnoekranowym w lightboxie.
* **Dodano:** interaktywną minimapę z przybliżaniem, przesuwaniem i przełącznikiem znaczników (później usuniętą w aktualizacji z tego samego dnia).
* **Dodano:** animowane gradienty typograficzne w tonacji jasny fiolet → ciemny fiolet na nagłówkach, statystykach, odznace i wyróżnieniach (z poszanowaniem `prefers-reduced-motion`).
* **Poprawiono:** pozycję znacznika **PolTank**, aby celował bezpośrednio w teren stacji zamiast w jezdnię, ścieżki do grafik w `index.html` pod układ plików w głównym katalogu repozytorium oraz ujednolicono skrypty i tłumaczenia.

### 2026-12-29 — Start strony devlog (v0.15)
* **Dodano:** strukturę bazową strony w jednym pliku `index.html` utrzymaną w ciemnej stylistyce z fioletowymi akcentami, kartami o zaokrąglonych krawędziach, poświatą i responsywnym układem siatki.
* **Dodano:** sekcję nagłówkową z odznaką wersji **WERSJA 0.15 EARLY DEV**, tytułem **European Professional Trucker** oraz podtytułem informującym o statusie prac i dzienniku zmian.
* **Dodano:** karty statystyk projektu obejmujące szacowany postęp całej gry do wersji 1.0 (`~8%` z paskiem postępu), długość zbudowanej drogi (`210 m` / `748,8 studów` w skali Roblox `1 stud = 0,28 m`) oraz podsumowanie pojazdów i lokacji (`1 + 1`: ciężarówka **Sania**, przyczepa oraz 2 lokalizacje).
* **Dodano:** sekcję postępu projektowania interfejsu (UI) z paskami wypełnienia dla **Menu ciężarówki** (`70%`), **Menu startowego** (`30%`) oraz **Interfejsu użytkownika (HUD)** (`10%`).
* **Dodano:** sekcję dziennika zmian (Changelog) dla wersji **0.15** (czas tworzenia: 4 dni, start prac: 25 grudnia 2026) z tagami kategorii (**Pojazdy**, **Fizyka**, **Efekty**, **Mapa**, **Lokacje**, **UI**) i opisem dodanych funkcji, fizyki jazdy, efektów kurzu i brudzenia, drogi oraz lokacji.
* **Dodano:** wielojęzyczny przełącznik języków z zapisem wyboru w `localStorage`, obsługujący 7 wersji językowych: polski (`pl`), angielski (`en`), hiszpański (`es`), białoruski (`be`), rosyjski (`ru`), ukraiński (`uk`) oraz niemiecki (`de`).
* **Dodano:** stopkę z informacją o dacie aktualizacji oraz nazwą projektu.

## 📁 Pliki w repozytorium
* `index.html` — główna strona devloga i statusu
* `README.md` — changelog strony i opis plików
* `overviewicon.png` — ikona kategorii Przegląd
* `mapicon.png` — ikona kategorii Lokacje
* `changelogicon.png` — ikona kategorii Changelog
* `allicon.png` — ikona kategorii Wszystko
* `zdjeciazajazdschabowy.png` — ujęcie lokacji Zajazd Schabowy
* `zdjeciapoltank.png` — ujęcie lokacji PolTank

---
*Ostatnia aktualizacja: 30 grudnia 2026*

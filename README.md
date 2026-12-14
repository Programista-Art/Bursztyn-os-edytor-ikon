# Wizualny edytor ikon dla Bursztyn OS

Jednoplikowy, polski edytor pixel-artu działający w przeglądarce. Pozwala narysować ikonę na warstwach, dodać etykietę tekstową i wygenerować gotowy kod C++ dla Bursztyn GUI — domyślnie ikonę pulpitu **44×44 px**.

![Edytor ikon Bursztyn OS](image/1.png)
![Edytor ikon Bursztyn OS — generowanie kodu](image/2.png)

## Co potrafi

- **Płótno i rozmiar** — domyślnie 44×44 px, presety od 16×16 do 128×128 (ikona jest kwadratowa, zakres 8–128), zoom 8×–24×, siatka, szachownica przezroczystości, podgląd 1:1 i podgląd ikony z etykietą.
- **Narzędzia rysowania** — ołówek, gumka, wiadro (wypełnienie), prostokąt, kwadrat, elipsa, koło, trójkąt, linia i pipeta; kształty wypełnione lub tylko obrys (grubość 1–10 px), symetria X/Y.
- **Warstwy** — dodawanie, duplikowanie, scalanie w dół, ukrywanie, blokowanie, zmiana kolejności, krycie 0–100% i tryby mieszania; transformacja warstwy (Ctrl+T).
- **Efekty warstwy** — m.in. negatyw, szarość, sepia, jasność/kontrast, rozmycie, wyostrzenie, wykrywanie krawędzi, posteryzacja, odbicia i obrót o 90°.
- **Kolor** — paleta Bursztyn OS (32 kolory w formacie `0x00RRGGBB`), własny kolor z pola hex `0xAARRGGBB` i przezroczystość. Domyślny kolor to bursztynowy `#FFBF00`.
- **Etykieta pod ikoną** — jedna lub więcej linii tekstu z pozycją, skalą i kolorem.
- **Cofanie i ponawianie** — Ctrl+Z / Ctrl+Y, historia do 60 stanów.
- **Przykłady** — gotowe ikony Notatnika i Kalkulatora jako punkt startu.

## Import i eksport

- **Import projektu** z pliku JSON (warstwy, teksty, nazwa ikony) oraz wczytanie obrazu (PNG i inne formaty graficzne) na aktywną warstwę.
- **Eksport projektu** do JSON (`ikona.json`) — warto zapisywać projekt, bo edytor nie ma autozapisu i odświeżenie strony gubi niezapisane zmiany.
- **Eksport PNG** kompozytu warstw (`ikona_44x44.png`).
- **Generowanie kodu C++** — kopiowanie do schowka albo pobranie jako `.cpp` / `.txt`.

## Jak wygenerować kod dla Bursztyn OS

1. Narysuj ikonę i ustaw etykietę.
2. W panelu „Generowanie” podaj nazwę ikony, pozycję `BAZA_X` / `BAZA_Y` i liczbę kolorów kwantyzacji (domyślnie 48 — ikony pulpitu). Opcja „RLE + scalanie” optymalizuje dane.
3. Skopiuj sekcję **„Dane globalne C++ (.data)”** i wklej ją nad `RysujPulpit()` w `menedzer_okien.cpp`. Zawiera tablicę palety `IKONA_<NAZWA>_PALETA[]` i tablicę fragmentów `IKONA_<NAZWA>_FRAGMENTY[]` (prostokąty `{x, y, szer, wys, idx_koloru}`).
4. Skopiuj sekcję **„Kod do RysujPulpit()”**, wklej ją do `RysujPulpit()` i odkomentuj wywołania `rysuj_ikone_paleta()` oraz `rysuj_tekst_wysrodkowany()`.

Generator pokazuje statystyki (liczba fragmentów, pikseli i kolorów, szacowany rozmiar `.data`) i waliduje dane przed eksportem. Wygenerowany kod zakłada, że w projekcie Bursztyn OS istnieją już typ `FragmentIkonyPulpitu`, funkcje `rysuj_ikone_paleta()` i `rysuj_tekst_wysrodkowany()` oraz stała `IKONA_W`.

## Jak uruchomić

Wystarczy otworzyć `index.html` w przeglądarce albo wystawić go jako statyczną stronę — HTML, CSS i JavaScript są w jednym pliku, bez kroku budowania i bez instalacji zależności.

## Uwagi

- Ikona jest kwadratowa; przy zmianie rozmiaru warstwy są przeskalowywane metodą nearest-neighbor.
- Półprzezroczystość pikseli nie jest zachowywana w generowanym kodzie — piksel jest kryjący albo przezroczysty.
- Edytor jest częścią ekosystemu narzędzi Bursztyn OS, obok Bursztyn Builder RAD: w edytorze rysujesz ikonę, w Builderze układasz interfejs aplikacji.



<!-- TODO: dopisz licencję projektu -->


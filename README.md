# Albania: mapa turystyczna (prototyp)

Interaktywna mapa Albanii po polsku: miejsca, gotowe trasy z kosztami, pogoda, loty i ceny. Pomaga wybrać, dokąd i kiedy pojechać oraz ile to może kosztować.

## Jak wygląda i działa

- **Mapa** z 24 miejscami i 11 trasami. Kolor znacznika oznacza cenę wejścia, a kolor linii koszt trasy na miejscu.
- **Panel** po lewej (na telefonie pod ☰): budżet, czas zwiedzania, lista tras, kategorie i regiony.
- **Karta trasy** po kliknięciu trasy: plan dni, dojazd, koszty na osobę, najlepsze miesiące i wskazówki.
- **Wyszukiwarka** miejsc i tras.
- **Pasek nad mapą**: pogoda w wybranym regionie i najtańszy miesiąc lotu.
- **📅 Kiedy jechać**: porównanie miesięcy według pogody i ceny lotu, z wagą do ustawienia, oraz pogoda dla wybranego terminu.
- **💶 Ceny**:
  - poziom cen w Albanii, Czarnogórze, Chorwacji i Grecji na tle średniej UE,
  - koszyk turysty (kawa, obiad, leżak, nocleg, wynajem auta) według miejscowości i miesiąca. Ceny wpisujesz samodzielnie, a przy każdej średniej widać liczbę wpisów.

Strona dostosowuje się do telefonu i do ciemnego motywu.

## Jak uruchomić

Otwórz `index.html` w przeglądarce albo uruchom lokalny serwer:

```
python3 -m http.server 8000
```

i wejdź na `http://localhost:8000`. Niczego nie trzeba instalować ani budować, ale potrzebny jest internet: biblioteka mapy (Leaflet 1.9.4), podkład i pogoda są pobierane na bieżąco.

Ceny lotów z API wymagają własnego tokenu Travelpayouts, który wpisuje się w oknie 📅. Token zostaje w przeglądarce i jest wysyłany tylko do Travelpayouts. Bez niego widać ceny przykładowe.

## Budowa

Cały projekt to jeden plik `index.html` (HTML, CSS i JavaScript). Nie ma serwera ani bazy danych. Lotnisko wylotu, token, własne ceny lotów, wpisy do koszyka i pobrane dane są zapisywane w `localStorage`, czyli tylko w przeglądarce danej osoby.

## Dane

Pogoda: Open-Meteo. Podkład: OpenStreetMap. Poziom cen: Eurostat. Loty: Travelpayouts. Miejsca, trasy i ich koszty są wpisane w kodzie jako wartości orientacyjne. Szczegóły, daty i sposób odświeżania: [ZRODLA.md](ZRODLA.md).

## Co jest gotowe, a co nie

Gotowe:

- mapa, filtry, wyszukiwarka i karty tras,
- pogoda i porównanie miesięcy,
- porównanie poziomu cen krajów,
- koszyk turysty zapisywany w przeglądarce.

Niegotowe:

- wpisy do koszyka **nie są wspólne**: każdy widzi tylko swoje, bo nie ma ich gdzie zapisać,
- koszyk jest na początku pusty i pokazuje „brak danych”,
- ceny lotów bez tokenu są przykładowe, a zapytania z tokenem przeglądarka może zablokować (CORS); wtedy potrzebne jest własne proxy,
- ceny wejść, czasy i część współrzędnych są przybliżone i wymagają sprawdzenia,
- linie tras łączą punkty prosto, nie pokazują dróg,
- kurs leka jest wpisany na stałe.

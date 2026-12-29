# Źródła danych

| Dane | Skąd | Stan |
|---|---|---|
| Pogoda: prognoza i dane z poprzednich lat | [Open-Meteo](https://open-meteo.com/), CC BY 4.0 | na bieżąco, w przeglądarce |
| Ceny lotów | Travelpayouts (Aviasales), po wpisaniu własnego tokenu | na bieżąco, w przeglądarce |
| Ceny lotów bez tokenu | przykładowe, wpisane w kodzie (`SAMPLE_FLIGHTS`) | – |
| Podkład mapy | [OpenStreetMap](https://www.openstreetmap.org/copyright), ODbL | na bieżąco, w przeglądarce |
| Miejsca: opisy, ceny wejścia, czas, współrzędne | wpisane w kodzie (`PLACES`). Ceny i czasy są orientacyjne, a część współrzędnych przybliżona. Źródła nie zapisano | – |
| Trasy, transport, jedzenie, noclegi, kurs leka | szacunki wpisane w kodzie; źródła nie zapisano | – |
| Obrys kraju (`COUNTRY_OUTLINE`) | wpisany w kodzie; źródła nie zapisano | – |

## Podgląd w chmurze

W sesji chmurowej Claude Code te domeny muszą być na liście dozwolonych w środowisku:
`tile.openstreetmap.org`, `api.open-meteo.com`, `archive-api.open-meteo.com`.
W zwykłej przeglądarce strona działa bez tego.

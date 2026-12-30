# Źródła danych

| Dane | Skąd | Stan |
|---|---|---|
| Pogoda: prognoza i dane z poprzednich lat | [Open-Meteo](https://open-meteo.com/), CC BY 4.0 | na bieżąco, w przeglądarce |
| Ceny lotów | Travelpayouts (Aviasales), po wpisaniu własnego tokenu | na bieżąco, w przeglądarce |
| Ceny lotów bez tokenu | przykładowe, wpisane w kodzie (`SAMPLE_FLIGHTS`) | – |
| Podkład mapy | [OpenStreetMap](https://www.openstreetmap.org/copyright), ODbL | na bieżąco, w przeglądarce |
| Miejsca: opisy, ceny wejścia, czas, współrzędne | wpisane w kodzie (`PLACES`). Ceny i czasy są orientacyjne, a część współrzędnych przybliżona. Źródła nie zapisano | – |
| Trasy, transport, jedzenie, noclegi, kurs leka | szacunki wpisane w kodzie; źródła nie zapisano | – |
| Poziom cen w krajach, UE = 100 (`PLI`) | [Eurostat, `prc_ppp_ind_1`](https://ec.europa.eu/eurostat/databrowser/view/prc_ppp_ind_1/default/table?lang=en), wskaźnik `PLI_EU27_2020` | dane za 2025 r., aktualizacja Eurostatu 17.12.2026, pobrane 30.12.2026, wpisane w kodzie |
| Koszyk turysty: kawa, obiad, leżak, nocleg, auto | wpisuje użytkownik, zapis tylko w jego przeglądarce (`localStorage`, klucz `basket`) | w kodzie nie ma żadnych cen |
| Obrys kraju (`COUNTRY_OUTLINE`) | wpisany w kodzie; źródła nie zapisano | – |

## Odświeżenie danych Eurostatu

Wymaga domeny `ec.europa.eu`, bez klucza. Zbiór `prc_ppp_ind_1` (COICOP 2018) zastąpił `prc_ppp_ind`, który kończy się na 2024 r.

```
https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/prc_ppp_ind_1?format=JSON&indic_ppp=PLI_EU27_2020&geo=AL&geo=ME&geo=HR&geo=EL&ppp_cat18=A010101&ppp_cat18=A0111&ppp_cat18=A0102&ppp_cat18=A0107&ppp_cat18=A010702&ppp_cat18=E011&sinceTimePeriod=2022
```

Nowe wartości wpisz w `index.html` do stałej `PLI` (także `year`, `updated` i `foodAL`), a lata w zdaniu na początku okna „Ceny” popraw w `initPrices`.

Media podawały dla jedzenia w 2025 r. 102,9 (Albania) i 84,6 (Czarnogóra). W Eurostacie 30.12.2026 jest 102,7 i 84,2 (`A010101`, samo jedzenie) albo 103,6 i 86,1 (`A0101`, jedzenie z napojami bezalkoholowymi). Mapa pokazuje wartości z Eurostatu dla samego jedzenia.

## Środowisko w chmurze

Projekt ma w Claude Code osobne środowisko „albania-map”. Dozwolone domeny:

- `cdnjs.cloudflare.com`: biblioteka Leaflet
- `tile.openstreetmap.org`: podkład mapy
- `api.open-meteo.com`, `archive-api.open-meteo.com`: pogoda
- `ec.europa.eu`: odświeżenie danych Eurostatu

Ceny lotów z API wymagałyby jeszcze `api.travelpayouts.com`. Open-Meteo może w chmurze zwracać błąd 429 (limit zapytań).
W zwykłej przeglądarce strona działa bez tego.

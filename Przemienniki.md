# Przemienniki

Panel **Przemienniki** (menu *Narzędzia*) – baza przemienników z mapą, strojeniem radia przez CAT i zapisem
łączności „via przemiennik”.

## Źródła danych
| Źródło | Zasięg | Jak |
|---|---|---|
| **przemienniki.net** | Polska | eksport RXF – za zgodą administratora (SQ5LWN) |
| **HearHam** (hearham.com) | cały świat (najwięcej USA, część Europy) | darmowe JSON API |
| **Plik** | dowolny | import CHIRP CSV, KML, GPX |

Bazy pobierają się przy pierwszym otwarciu panelu i odświeżają co tydzień (przycisk ⟳ – od razu); są zapisane na
dysku, więc lista i mapa działają bez internetu. Menu **Źródła** włącza i wyłącza źródła oraz pokazuje, ile
przemienników ma każde.

**Import pliku** – *Importuj…*:
- **CHIRP CSV** – np. eksport z RepeaterBook (strona → eksport CHIRP), przemienniki.net albo plik z CHIRP. CHIRP nie
  zapisuje położenia, więc takie przemienniki są na liście, a na mapie tylko wtedy, gdy w komentarzu jest lokator.
- **KML / GPX** – punkty z map; częstotliwość, przesunięcie i ton są brane z nazwy lub opisu punktu
  (np. „SR5W 145.650 -0.6 88.5”).

RepeaterBook nie jest pobierany automatycznie – od 2026 r. jego API wymaga zgody i tokena; dane z RepeaterBook
można wczytać jako plik CHIRP CSV.

## Lista i mapa
- Filtry: pasmo (2 m, 70 cm, inne), emisja (FM, DMR, C4FM, D-STAR, EchoLink), **promień** od Twojego lokatora
  (25–500 km albo wszystkie), *Tylko działające*, *Ulubione* (gwiazdka) i wyszukiwanie po znaku, QTH albo
  częstotliwości (wyszukiwanie działa bez limitu promienia).
- Lista jest posortowana wg odległości; w wierszu: znak, emisja, QTH, wyjście, przesunięcie, ton i odległość.
- Mapa grupuje bliskie punkty (liczba w kółku – kliknij, żeby przybliżyć); 2 m – niebieskie, 70 cm – pomarańczowe,
  Twoja stacja – zielony domek. Kliknięcie punktu wybiera przemiennik na liście.

## Strojenie radia
- **Słuchaj** – radio na wyjście przemiennika, FM, simpleks, bez tonu.
- **Ustaw do pracy** – tak, jak ustawia się przemiennik w radiu: odbiór na wyjściu, **duplex DUP− / DUP+**
  z przesunięciem przemiennika i ton z blokadą szumów **FM-TSQ** (radio nadaje ton i otwiera blokadę szumów tylko
  na ten ton). Przemiennik międzypasmowy (przesunięcie ponad 20 MHz) – split VFO A/B.
- **Koniec** – simpleks bez tonu.

| Radio | Duplex | Przesunięcie | Ton |
|---|---|---|---|
| Icom (CI-V) | 0F 11 / 0F 12 | 0D | 1B 00 / 1B 01, TSQL 16 43 01 |
| Yaesu (FT-991A, FT-710…) | OS0 | z ustawień radia (ARS / menu pasma) | CN, CT01 (TSQL) |
| Kenwood | OS | OF | CN, CT1 (TSQL) |
| FT-817 / 857 / 897 | 09 | F9 | 0B, 0A 2A (TSQL) |
| Hamlib / rigctld (CAT2RIG) | R | O | ctcss_sql, TSQL |

Przemienniki cyfrowe (DMR, C4FM, D-STAR) – przez CAT tylko nasłuch na wyjściu w FM; tryb cyfrowy ustaw w radiu.

## Dziennik
*Łączności z formularza przez ten przemiennik* – zapisane łączności dostają **PROP_MODE=RPT** i „via ZNAK”
w uwagach.

**Dwuklik** w przemiennik na liście albo w jego pinezkę na mapie ustawia go od razu w radiu (jak *Ustaw do pracy*); prawy klik na liście – menu.

Przy kilku radiach przemiennik trafia do radia z tym pasmem (np. 70 cm – IC-706, nie FT-710), tak jak przy strojeniu.

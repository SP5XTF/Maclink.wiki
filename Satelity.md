# Satelity

Panel **Narzędzia → Satelity** (na dole okna albo w osobnym oknie). Do obliczeń potrzebny jest **lokator stacji**
(Konfiguracja → Stacja).

## Dane
- **Orbity** – CelesTrak, grupa satelitów amatorskich; pobierane przy pierwszym otwarciu i potem raz na dobę
  (przycisk ↻ – od razu). Bez internetu program korzysta z ostatnio pobranych.
- **Nadajniki, przemienniki i transpondery** – SatNOGS DB (dane CC BY-SA).
- Obliczenia: SGP4 dla orbit niskich (wszystkie satelity amatorskie LEO). Satelity na orbitach dalekich
  (np. geostacjonarny QO-100) nie są liczone.

## Panel
- **Przeloty** – ulubione satelity w najbliższej dobie: początek, czas trwania, kierunek (wschód → zachód…),
  najwyższa elewacja (zielona od 45°, żółta od 20°) i odliczanie. Filtr najniższej elewacji przelotu.
- **Satelity** – wszystkie satelity z wyszukiwaniem; gwiazdka dodaje do ulubionych (lista przelotów),
  zielona liczba – satelita jest teraz nad horyzontem, ⇅ – ma przemiennik lub transponder.
- **Mapa** – ślad satelity (45 min wstecz, 100 min naprzód), koło zasięgu (stamtąd satelita jest nad horyzontem) i wewnętrzny, przerywany okrąg – satelita co najmniej 10° nad horyzontem (praktyczny zasięg łączności),
  położenie na żywo, Twoja stacja, Słońce i noc. Dwa widoki:
  - **Mapa świata** (domyślnie) – cała Ziemia naraz, podkład powtarzany w poziomie, ślad przechodzi przez
    południk 180° bez przerw. Przybliżanie: + / − / ⟲ (cała Ziemia), kółko myszy, szczypanie; przesuwanie –
    przeciąganie albo dwa palce na gładziku.
  - **Globus** – kula ziemska MapKit z rzeźbą terenu; przesuwanie nie zmienia przybliżenia.
  - Po wybraniu innego satelity z listy mapa przesuwa się na niego (przybliżenie zostaje).
- **Na żywo** – azymut, elewacja, odległość, prędkość radialna.
- **Bieżący / następny przelot** – godziny, kierunki AOS → LOS i wykres biegunowy (środek – nad głową,
  okrąg – horyzont, północ u góry; żółta kropka – teraz).
- **Częstotliwości i efekt Dopplera** – dla wybranego nadajnika: odbiór i nadawanie nominalnie i z poprawką na
  efekt Dopplera (na 70 cm do ok. ±10 kHz).

## Śledzenie radiem (CAT)
Pole **Radio** w panelu: przełącznik **Śledź Dopplera radiem** co sekundę ustawia w radiu częstotliwości wybranego
nadajnika z poprawką Dopplera. W trakcie śledzenia można przeglądać listę satelitów – radio zostaje na
śledzonym satelicie (napis *Radio śledzi …*). Na liście satelitów i przelotów: **klik** – podgląd na mapie,
**dwuklik** – śledzenie radiem od razu (albo przestawienie śledzenia). Śledzony satelita ma mocne niebieskie tło,
podglądany – jasne.

**Radio do satelitów** (przy kilku radiach): pole *Radio* w panelu – wybrane radio staje się aktywnym przy włączaniu
śledzenia. *Aktywne* – obecne radio, a gdy nie ma pasma satelity, pierwsze, które je ma. Śledzenie nie włączy się
w radiu bez pasma satelity (np. FT-710 i 2 m / 70 cm), a zmiana aktywnego radia w trakcie je wyłącza.

**Odsłuch z IC-9700:** przez USB radio daje stereo – lewy kanał MAIN, prawy SUB. W trybie satelitarnym odbiór jest
na SUB, więc ustawienie **Kanał z radia** (Audio) na *Auto* przełącza odsłuch, widmo i dekodery na SUB na czas
śledzenia. Można też wybrać na stałe lewy, prawy albo oba.

Układy:

| Układ | Jak działa | Radia |
|---|---|---|
| **Tylko odbiór** | poprawka tylko na odbiorze (np. nasłuch ISS, satelitów z telemetrią, SSTV) | każde radio z CAT |
| **Half-duplex: split VFO A/B** | odbiór na VFO A, nadawanie na VFO B; split włączany przez CAT – także między pasmami (2 m ⇄ 70 cm) | IC-706MKIIG, IC-7100, IC-705, FT-817/857/897, FT-991A, TS-2000, radia przez Hamlib |
| **Full duplex: tryb satelitarny MAIN/SUB** | tryb satelitarny radia, MAIN nadaje, SUB odbiera – słyszysz swój sygnał z satelity | IC-9700, IC-910H, IC-9100 (CI-V albo Hamlib) |
| **Dwa radia** | aktywne radio odbiera, drugie (połączone w tle) nadaje | dowolne dwa radia; włącz *kilka radiostacji naraz* w Radiostacjach |

- **IC-9700, IC-910H, IC-9100**: wybór *half-duplex (split)* działa przez tryb satelitarny radia – MAIN nadaje,
  SUB odbiera (zwykły split VFO A/B w tych radiach działa tylko w jednym paśmie).
- **FM (SO-50, AO-91, PO-101, ISS)** – radio przestraja się co **krok FM** (domyślnie 1 kHz), a nie co sekundę.
  **CTCSS** – ton nadawania przemiennika (SO-50 i AO-91 – 67 Hz, PO-101 – 141,3 Hz); program podpowiada znany ton,
  a wybrany zapamiętuje dla satelity. Ton idzie na VFO / odbiornik nadawczy.
- **Transpondery liniowe (RS-44, AO-7, FO-29…)** – poprawka co 10 Hz. Przy włączonym *Gałka odbioru przesuwa
  nadawanie* stroisz się gałką na odbiorze, a program przesuwa nadawanie w to samo miejsce transpondera
  (w odwracającym – w przeciwną stronę); *Środek transpondera* wraca do środka pasma.
- **IC-706MKIIG, starsze Icomy, FT-817/857/897** nie mają komendy ustawiającej VFO nadawcze bez przełączania – żeby
  ustawić nadawanie, radio na chwilę przechodzi na VFO B. Dlatego odbiór jest poprawiany co 10 Hz (bez
  przełączania), a nadawanie dopiero po zmianie o **krok nadawania** (domyślnie 250 Hz; 50 Hz – 1 kHz). IC-7300,
  IC-705, IC-9700, Yaesu FT-991A i Kenwood ustawiają VFO B bezpośrednio (nadawanie co 20 Hz).
- Tryby: FM – FM; transponder odwracający – odbiór USB, nadawanie LSB; nieodwracający – USB/USB.
- Dziennik przy włączonym śledzeniu zapisuje częstotliwości nominalne (w satelicie), także po strojeniu gałką.
- Komendy: Icom – 0F (split), 25 (VFO nadawcze w nowszych radiach) albo przełączanie VFO (starsze, np. IC-706MKIIG),
  16 5A (tryb satelitarny), 1B 00 / 16 42 (CTCSS); Yaesu – FB, ST, CN/CT; FT-817/857/897 – 02/82, 81, 0A/0B;
  Kenwood – FB, FR/FT, TN/TO; Hamlib – split, SATMODE, ctcss_tone.
- Po wyłączeniu śledzenia program wyłącza split / tryb satelitarny i ton CTCSS.
- **rigctld / CAT2RIG**: gdy serwer nie zna komend splitu (S, I, X) albo tonu (C, U TONE) i odpowiada RPRT -11,
  program przestawia się na przełączanie VFO (V VFOB → częstotliwość → V VFOA) – wtedy **SPLIT** i ton CTCSS włącz
  w radiu. Pełny split przez CAT daje Hamlib wbudowany albo serwer obsługujący te komendy.
- To pierwsza wersja sterowania – zgłaszaj, jak zachowuje się Twoje radio (zwłaszcza tony CTCSS w Yaesu i Kenwood
  oraz tryb satelitarny w IC-910H).

## Alerty
Przed przelotem ulubionego satelity program może dać alert (dźwięk i powiadomienie) – **Spoty → Alerty →
ustawienia**: *Przelot satelity*, ile minut przed i od jakiej elewacji.

## Dziennik
W polu **Dziennik** panelu: **Ten satelita** wpisuje nazwę (SAT_NAME, np. SO-50), tryb (SAT_MODE, np. V/U)
i częstotliwości wybranego nadajnika, a przełącznik **Łączności z formularza przez satelitę** sprawia, że
łączności zapisywane w formularzu dostają PROP_MODE=SAT, SAT_NAME, SAT_MODE, FREQ (nadawanie do satelity)
oraz FREQ_RX / BAND_RX (odbiór) – tak jak wymaga LoTW. Po zakończeniu pracy przez satelitę wyłącz przełącznik.

# Emisje cyfrowe i CW

Wszystkie emisje używają dźwięku z kodeka USB radia (albo interfejsu audio) i PTT przez CAT. Nadawanie
działa tylko po zaznaczeniu **Odblokuj TX** – patrz [[Nadawanie i bezpieczeństwo]].

## Audio
Menu **Radio → Audio** albo Konfiguracja → *Audio*.
- **Z radia (RX)** – kodek USB radia (np. *USB Audio CODEC*). Bez tego dekodery i wodospady stoją.
- **Kanał z radia** – radia z dwoma odbiornikami (IC-9700) dają przez USB stereo: lewy kanał MAIN, prawy SUB. *Auto*: MAIN, a podczas śledzenia satelity w trybie satelitarnym – SUB.
- **Głośniki / słuchawki** – odsłuch na Macu, z redukcją szumu (w tym RNNoise), ANF, NB, korektorem i APF dla CW.
- **Do radia (TX)** i **Nadawaj audio z Maca przez USB** – nadawanie fonii z mikrofonu Maca.
- **Zapisz ustawienia** – program będzie startował z tymi urządzeniami.
- **Menu ze słuchawkami na pasku narzędzi** (obok głośności) – szybka zmiana wyjścia odsłuchu bez zatrzymywania odsłuchu; niżej w tym menu wejście i wyjście radia (zapamiętywane dla każdego radia).

W radiu ustaw źródło modulacji dla trybów DATA na **USB** (Yaesu: DATA MOD SOURCE = REAR/USB, Icom: DATA MOD = USB).

**Widmo audio** (menu Radio) pokazuje pasmo audio odbiornika z wodospadem. Wygląd wodospadów: Konfiguracja →
*Widmo i wodospad*.

## FT8 / FT4
- Zaznacz **Dekodowanie**, wybierz głębokość (Szybka / Normalna / Głęboka).
- Po otwarciu panelu FT8 **dziennik na środku okna zastępuje duży wodospad** (jak w FT710Control); dziennik wraca
  po wybraniu innego panelu albo przyciskiem *Dziennik*. Przełącznik *Wodospad* w panelu: *Na środku*, *W panelu*
  (nad listami, wysokość zmieniana uchwytem), *Ukryty*. Łączności FT8 zapisują się do dziennika same.
- Wodospad: **lewy przycisk** – częstotliwość odbioru, **prawy przycisk** albo **Shift+klik** – nadawania.
- Kolumna aktywności pasma i kolumna częstotliwości odbioru, wyróżnianie komunikatów jak w WSJT-X
  (nowy kraj, już w dzienniku na tym paśmie…), *Tylko CQ i do mnie*.
- Nadawanie: Tx1–Tx6, *Generuj*, auto-sekwencja, *Poziom TX* (ustaw tak, żeby ALC prawie nie wychylało).
  Obok suwaka **wskaźnik ALC** radia (odczyt przez CAT w trakcie nadawania: Yaesu, Icom, Hamlib, Kenwood) –
  zielony poniżej kreski to dobre wysterowanie, żółty/czerwony: zmniejsz *Poziom TX*. Po nadawaniu zostaje
  ostatnia wartość (przygaszona) – przydatne przy pracy zdalnej.
- **Zegar** musi być dokładny (±1 s) – przycisk *Sprawdź zegar*.
- Raportowanie do **PSKReporter** (Konfiguracja → *FT8/FT4*).
- Częstotliwości wybierania: KF, 6 m, 4 m, 2 m (144,174), 70 cm (432,174), 23 cm (1296,174).

**Stacje już zrobione** – dekod stacji, z którą masz łączność w głównym dzienniku **na tym paśmie i w tej samej
emisji** (FT8 osobno od FT4), jest szary, a jej CQ nie dostaje zielonego tła (jak w JTDX). Ta sama stacja na innym
paśmie albo w drugiej emisji nie jest szara. Podpowiedź po najechaniu: „Już w dzienniku na tym paśmie w FT8/FT4”.

**Tune** – jak w WSJT-X: ciągły ton na częstotliwości nadawania z ustawionym *Poziomem TX* – do strojenia tunera
lub anteny i ustawienia ALC (suwak poziomu działa na żywo). Wyłącza się ponownym kliknięciem, sam po 2 minutach,
przy nadawaniu komunikatu albo cofnięciu *Odblokuj TX*.

**Start nadawania w trakcie cyklu** – jak w WSJT-X: włączenie nadawania w „swoim” cyklu nadaje od razu
(FT8 do 7 s po początku cyklu, FT4 do 2,5 s), z obciętym początkiem komunikatu – reszta jest na właściwym miejscu,
więc odbiorca ma szansę go zdekodować (im później, tym mniejszą). Status pokazuje, o ile start był spóźniony.

**Własny sygnał na wodospadzie** – w trakcie nadawania radio oddaje przez USB sygnał TX (albo ciszę zamiast szumu),
więc własny sygnał jest dużo jaśniejszy i szerszy niż cudze. Na wodospadzie to normalne; na antenie liczy się
ALC: przy nadawaniu FT8 wskaźnik ALC powinien stać na zero – jeśli się rusza, zmniejsz *Poziom TX* (albo poziom
USB w menu radia), bo przesterowanie poszerza sygnał w eterze.

**Poziom TX i ALC w RTTY, PSK i SSTV** – w panelu nadawania każdej z tych emisji jest ten sam suwak *Poziom TX*
w dB (0 … -20 dB, kółko myszy co 0,5 dB) i wskaźnik ALC radia. Zasada jak przy FT8: ALC ma prawie nie wychylać.

**CW: moc i ALC** – CW kluczuje radio, więc zamiast poziomu dźwięku panel nadawania CW ma suwak **Moc** (W, ustawiana
przez CAT) i wskaźnik ALC.

Jeśli wolisz WSJT-X, QSO Studio odbiera z niego łączności przez UDP (port 2237) – patrz [[Dziennik i serwisy]].

## CW
Konfiguracja → *CW – kluczowanie*:
- **Linia DTR/RTS portu szeregowego** – działa z każdym radiem, najdokładniejsze tempo. Port klucza musi być innym
  portem niż CAT (np. drugi port Yaesu; Icom IC-7300MK2 / IC-705 / IC-9700 – port **B**, zwykle `cu.usbmodem…3`,
  przy CAT na `…1`). W radiu: tryb CW, BK-IN, kluczowanie z portu USB (DTR albo RTS; Icom: *USB Keying (CW) = USB (B) DTR*).
- **Podsłuch w Macu** – ton własnego kluczowania w głośnikach / słuchawkach Maca (radio przez USB w czasie
  nadawania nie podaje dźwięku); wysokość tonu i głośność w panelu CW.
- **Klucz radia przez CAT** – FT-710 (pamięć KM), Kenwood/Elecraft (`KY`), Icom (`17`), Hamlib (`send_morse`).

Panel CW ma dekoder z widmem (automatyczne wykrywanie tonu, opcjonalnie – domyślnie wyłączony – model językowy
rozstrzygający niejednoznaczne znaki), APF, makra i prędkość. Dla FT-710 przyciski *Sprawdź radio* i *Popraw ustawienia*
ustawiają menu radia. W Iconach *Sprawdź radio* odczytuje BK-IN (semi / full), a *Popraw ustawienia* włącza semi BK-IN.

## RTTY, PSK31/63
Dekodowanie i nadawanie z dźwięku USB: RTTY 45,45 / 50 / 75 Bd, PSK31 i PSK63. Makra, wpis łączności
z panelu emisji.

## SSTV
Odbiór i nadawanie obrazów w trybach Martin, Scottie, Robot 36 i PD. Odebrane obrazy zapisują się w
*Obrazy / QSO Studio SSTV*.

## Klucznik głosowy (DVK)
Panel **Klucznik głosowy** (grupa *Emisje*): sześć pamięci z komunikatami głosowymi (CQ, raport, TU/QRZ…).
- Nagrywanie (●) z mikrofonu wybranego w zakładce AUDIO (*Mikrofon (TX)*), do 60 s; ▶ w Macu – odsłuch bez nadawania.
- **Nadaj** (⌥1…⌥6): PTT przez CAT i dźwięk do *Do radia (TX)*; ↻ – powtarzanie (CQ) z ustawioną przerwą;
  **Stop** albo Esc kończy. Wymaga zgody TX na pasku radia.
- *Poziom TX* w dB i wskaźnik ALC – ALC przy szczytach mowy ma tylko lekko wychylać. *Podsłuch* – komunikat słychać też w Macu.
- W radiu źródłem modulacji SSB musi być wejście USB / tylne (np. Yaesu `SSB MOD SOURCE = REAR`, Icom `DATA OFF MOD = USB`).
- Nazwę pamięci zmienia dwuklik; pliki są w `~/Library/Application Support/QSO Studio/DVK`.

## GridTracker i JTAlert
QSO Studio może udawać dla innych programów WSJT-X – wysyła komunikaty UDP w jego formacie.

1. **Konfiguracja → FT8/FT4** → zaznacz *Wysyłaj dekody i łączności do GridTracker / JTAlert*. Adres `127.0.0.1`,
   port **2238** (domyślnie).
2. **GridTracker** → Settings → *General* (WSJT-X/JTDX) → **UDP Port: 2238** (ten sam co w QSO Studio).
   Port 2237 zostaw dla odbioru łączności z WSJT-X/JTDX w QSO Studio, jeśli go używasz.
3. Włącz dekodowanie FT8/FT4 w QSO Studio – po pierwszym cyklu GridTracker pokaże instancję „QSO Studio”,
   częstotliwość radia i stacje na mapie.

Co przechodzi: status (częstotliwość, tryb, DX, nadawanie), każdy dekod FT8/FT4, zapisane łączności
(QSO Logged i Logged ADIF – GridTracker oznacza je jako zrobione i może przekazać do LoTW, QRZ, Club Log, jeśli to
w nim ustawisz). W drugą stronę: **podwójne kliknięcie stacji w GridTracker** wywołuje ją w QSO Studio (jak
podwójne kliknięcie dekodu), *Halt Tx* zatrzymuje nadawanie.

Uwaga: jeśli łączności wysyła do serwisów QSO Studio, nie włączaj tego samego w GridTracker – byłyby wysłane dwa razy.

# Narzędzia

## Skop RF (wodospad radia)
Menu **Narzędzia → Skop RF (wodospad radia)** – panel na dole okna albo w osobnym oknie. Pokazuje widmo i wodospad
z samego radia (szerokość jak na ekranie radia), z czerwoną linią VFO, osią w MHz, planem pasma i znakami
z DX Cluster i POTA. **Kliknięcie** stroi radio, **kółko** stroi krokiem (wybór kroku na pasku skopu),
**przeciągnięcie** albo przewinięcie gładzikiem w bok przesuwa widmo. Span i tryb (środek / stały) ustawia się w radiu.

Źródło wybiera się samo według aktywnego radia (Konfiguracja → Widmo i wodospad → *Źródło danych*):

| Radio | Jak | Wymagania |
|---|---|---|
| **Icom IC-7300, IC-7300MK2** (też IC-705, IC-9700, IC-7610, IC-905) | dane widma przez CI-V (komenda 27) na porcie CAT | profil z protokołem **Icom CI-V** (nie Hamlib), najlepiej **115200 Bd** w profilu i w menu radia *CI-V USB Baud Rate* |
| **Yaesu FT-710** | wbudowany układ USB FT4222 – obraz i ustawienia jak w FT710Control | kabel USB, w radiu **SCU-LAN10 = ON**; sterowniki FTDI są w aplikacji (nic nie trzeba instalować) |

FT-710 i Icom mają osobne ustawienia wyglądu (Tło, Kontrast, Gamma, Wygładzanie); FT-710 domyślnie jak
w FT710Control – wiersz waterfalla na każdą ramkę z radia. Sterowniki FTDI (D2XX, LibFT4222) są wbudowane
w aplikację z .dmg (licencja FTDI w obrazie .dmg i w aplikacji); zainstalowane osobno w /usr/local/lib
też zadziałają.

**Wygląd skopu** (pasek nad skopem): *Tło* (Auto albo ręcznie - poziom czerni), *Kontrast* (zakres dB od tła do
bieli), *Gamma* (w lewo - słabe sygnały jaśniejsze, w prawo - ciemniejszy szum), *Wygładzanie* (uśrednianie
w czasie - spokojniejsza linia i mniej ziarnisty waterfall), *Waterfall* - prędkość przesuwu jak w radiu
(szybko 2,5 s / średnio 5 s / wolno 10 s / bardzo wolno 20 s na całą wysokość). Obraz odświeża się z częstotliwością ekranu, płynnie między ramkami
z radia. Zmiany działają od razu na cały obraz i są zapamiętywane.

**Icom – prędkość skopu** (pasek skopu albo Konfiguracja → Widmo i wodospad): *szybko* daje najpłynniejszy obraz,
ale zapycha łącze CI-V i radio wolniej reaguje na strojenie; *średnio* (domyślnie) to zwykle najlepszy kompromis.
Przy dużym opóźnieniu ustaw *wolno* i sprawdź, czy port ma 115200 Bd.

Radio wysyła widmo tylko wtedy, gdy panel skopu jest otwarty – zamknięcie panelu zwalnia port CI-V.
Przy kilku radiach naraz skop pokazuje aktywne radio i przełącza się razem z nim. Wygląd (paleta, 2D/3D,
prędkość, linia widma, spoty na skopie): **Konfiguracja → Widmo i wodospad**.
W widoku 2D linię między widmem a waterfallem można **przeciągnąć** (kursor ↕) – dwuklik przywraca 30%. W widoku 3D
przy przestrajaniu historia przesuwa się razem z pasmem, więc sygnały biegną prosto w głąb.
Przycisk **Styl Yaesu** ustawia paletę *Yaesu* i jasnoniebieską linię widma – wygląd jak w FT-710 i FTDX10.

Tabliczki ze znakami (DX Cluster, POTA) nad widmem: najechanie zmienia kursor na łapkę i podświetla tabliczkę,
kliknięcie w dowolnym miejscu tabliczki stroi na spot. Kliknięcie w widmo poza tabliczką stroi na częstotliwość pod
kursorem.

## Pomiar SWR anteny
Menu **Narzędzia → Pomiar SWR anteny…** (⌥⌘S). Program przestraja radio po paśmie i nadaje krótką nośną
przy małej mocy, odczytując SWR w każdym punkcie. Nośna:
- **FM (bez dźwięku)** – domyślnie; nośna z samego PTT, bez żadnych ustawień audio w radiu.
- **DATA + ton** – ton 1500 Hz przez USB w DATA-U (jak *Tune* w WSJT-X); wymaga w radiu źródła modulacji DATA = USB,
  inaczej radio nadaje z mocą 0 W.

- Pasma 160 m – 23 cm (w zakresie radia), moc 1–10 W, opcjonalnie wyłączony tuner (mierzy się samą antenę).
- Wynik: krzywa SWR, najniższe SWR i jego częstotliwość; pomiary są zapisywane do porównania.
- **Test nośnej** – 3 s nadawania z odczytem na żywo, do sprawdzenia ustawień przed pomiarem.
- Ochrona: wymaga *Odblokuj TX*, przerywa przy SWR > 5, braku mocy, cofnięciu zgody albo rozłączeniu radia.
- Po pomiarze program przywraca częstotliwość, tryb, moc i tuner.

Wymagania: urządzenie **Do radia (TX)** w ustawieniach Audio, w radiu źródło modulacji DATA = USB.
W Kenwood wybierz w radiu miernik SWR.

## Propagacja
Menu **Narzędzia → Propagacja**:
- indeksy słoneczne i geomagnetyczne (SFI, plamy, A, K, rozbłyski, wiatr słoneczny, Bz, protony) z opisami,
- dzień/noc i linia szarości w Twoim QTH (z lokatora),
- mapy NOAA z powiększaniem,
- raporty PSKReporter – gdzie słychać stacje z Twojej okolicy i Ciebie,
- aktywność pasm z DX Cluster.

Źródła: N0NBH (hamqsl.com), NOAA SWPC, PSKReporter, DX Cluster.

### Prognoza do stacji
Pod *Twoje QTH* jest **Prognoza do stacji**: siatka godzin UTC × pasm (80–6 m) z niezawodnością łączności –
od ciemnego (trasa zamknięta) przez niebieski i zielony do żółtego (prawie pewna). Wiersz *MUF* pokazuje
najwyższą użyteczną częstotliwość trasy w każdej godzinie, ramka – bieżącą godzinę.
- Stacja: znak wpisany w formularzu dziennika (pozycja z QRZ / lokatora), albo wpisany tu znak lub lokator
  (dla samego znaku – środek kraju z cty.dat).
- Ustawienia: krótka / długa droga, dziś / jutro, emisja (SSB, CW, FT8), moc, zysk anteny, szum przy odbiorniku.
  SFI bierze się z danych słonecznych (HamQSL).
- Najechanie na komórkę: niezawodność, SNR, siła sygnału w S i MUF; obok – „teraz najlepiej” i przyciski rotora SP/LP.

To model uproszczony (warstwy F2 i E, tłumienie w D, szum ITU-R P.372, rozrzut dzień do dnia) – dobry do wyboru pasma
i godziny, nie do dokładnych poziomów sygnału. Dokładną prognozę daje VOACAP Online (link w panelu).

## Jak mnie słychać
Menu **Narzędzia → Jak mnie słychać…** (⌥⌘H). Stacje, które odebrały Twój znak – z **PSKReporter** (FT8, FT4,
inne emisje cyfrowe) i **Reverse Beacon Network** (CW, RTTY) – na mapie z linią szarości, z pasmem, SNR i czasem.
Filtr pasma. Działa bez radia (potrzebny znak i lokator z Profilu stacji).
RBN działa na żywo (telnet.reversebeacon.net), póki okno jest otwarte – przełącznik *RBN na żywo*; położenie skimmera
to środek jego kraju (RBN nie podaje lokatora).

Przełączniki **PSKReporter** i **RBN** (z liczbą odbiorców) wybierają, które źródła są na mapie i liście – można
oglądać je osobno; na liście znacznik **P** (PSKReporter) albo **R** (RBN).
Na mapie *Satelita* domyślnie widać tylko nazwy dużych miast (przełącznik *Tylko duże miasta*).
Przełącznik **Znaki na mapie** dodaje przy kropkach tabliczki ze znakiem odbiorcy (z opcją *z raportem dB*).
Tabliczki nie nachodzą na siebie: gdy brakuje miejsca, zostaje ta z silniejszym sygnałem, a po przybliżeniu mapy
pojawiają się kolejne. Kropki odbiorców widać zawsze; kliknięcie kropki albo tabliczki pokazuje pasmo, emisję i SNR.

## Rotor anteny
**Konfiguracja → Rotor**: dwa sposoby połączenia.
- **rotctld (sieć)** – Hamlib `rotctld` (domyślnie 127.0.0.1:4533), np. `rotctld -m 603 -r /dev/cu.usbserial-XXXX -s 9600`,
  także na innym komputerze lub Raspberry Pi.
- **Bezpośrednio** – wbudowany Hamlib steruje rotorem przez port szeregowy Maca, bez rotctld: Yaesu GS-232A/B,
  SPID Rot2Prog / Rot1Prog / MD-01, EasyComm I–III, Hy-Gain DCU-1, Green Heron RT-21, ERC, RotorCard, SARtek,
  M2 RC2800, HD-1780, Prosistel. Port rotora musi być inny niż port CAT radia.
- *Poprawka kierunku* – gdy „0°” rotora nie wskazuje północy; *Zakres obrotu* 360° albo 450° (z nakładką – wybór krótszej drogi).

Obrót: przyciski **SP** / **LP** przy azymucie w formularzu dziennika i w karcie stacji, panel **Rotor** (grupa *Narzędzia*)
z różą kierunków – kliknięcie w różę obraca antenę (co 5°), pole kierunku, przyciski 0–315°, krótka / długa droga do
stacji z formularza, *Stop* (⌘.) i *Parkuj*. W czacie ON4KST – obrót na azymut stacji z listy.


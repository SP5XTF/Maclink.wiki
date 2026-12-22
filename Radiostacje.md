# Radiostacje

Okno **Radiostacje** (⌥⌘R, menu Radio albo przycisk ⚙ na pasku radia). Można zapisać kilka radiostacji
(np. KF i UKF) i przełączać je listą na pasku radia. Nazwa aktywnego radia trafia do pola ADIF `MY_RIG`.

## Dodanie radia
1. **Dodaj radio** → wybierz model z listy. Program ustawia protokół, prędkość, adres CI-V, zakres pasm i moc.
2. Wybierz **port** (przycisk *Odśwież*, jeśli radio podłączono po otwarciu okna).
3. **Zapisz i połącz**.

Przy włączonym automatycznym łączeniu program łączy się z aktywnym radiem po starcie i ponawia próbę co 5 s,
gdy radio jest wyłączone.

## Obsługiwane radia

| Protokół | Modele z gotowymi ustawieniami |
|---|---|
| **Yaesu** (CAT tekstowy) | FT-710 ✓, FTX-1 (Field i Optima – SPA-1 rozpoznawany samoczynnie), FTDX10, FTDX101D/MP, FT-991/991A, FT-891, FTDX3000/5000, FTDX1200, FT-2000, FT-950, FT-450D |
| **Yaesu** (CAT binarny) | FT-817/818, FT-857/857D, FT-897/897D |
| **Kenwood** | TS-590S/SG, TS-890S, TS-990S, TS-480, TS-2000; emulacja TS-480: QRP Labs QDX/QCX/QMX, (tr)uSDX |
| **Elecraft** | K2, K3/K3S, K4, KX3/KX2 |
| **Icom CI-V** | IC-7300, IC-7300MK2, IC-7610, IC-705, IC-9700 ✓, IC-905, IC-7100, IC-9100, IC-7851, IC-7600, IC-7410, IC-7200, IC-910H, IC-7000, IC-756PROIII, IC-746PRO, IC-718, IC-706MKIIG ✓ |
| **Xiegu** (CI-V) | G90, X6100, X5105, X108G |
| **Hamlib wbudowany** | ponad 300 radiostacji Hamlib bez osobnego programu (FT-847, TS-850, IC-7851, SDR…) |
| **Hamlib rigctld / CAT2RIG** | radio udostępnione przez sieć (np. wspólne z WSJT-X) |

✓ – sprawdzone przy prawdziwym radiu. Pozostałe modele mają ustawienia z dokumentacji producenta, Hamlib i projektu
[CAT2RIG](https://github.com/SP5XTF/CAT2RIG). Radio spoza listy, ale z tym samym protokołem, zwykle działa
z ustawieniami podobnego modelu.

## Ustawienia profilu
| Pole | Opis |
|---|---|
| Port, prędkość | jak w menu radia (CAT RATE, CI-V USB Baud Rate, COM/USB baud) |
| Bity stopu | Yaesu: 2 (działa też, gdy radio używa 1), pozostałe: 1 |
| RTS/CTS | włącz dla Yaesu z włączonym w menu **CAT RTS** – inaczej radio nie odpowiada |
| Cyfry częstotliwości (Yaesu) | 9 – FT-710, FTX-1, FT-991, FTDX10/101, FT-891; 8 – FTDX5000/3000/1200, FT-2000, FT-950, FT-450 |
| PTT przez CI-V, miernik mocy (Icom) | IC-706, IC-718, IC-746PRO, IC-756PROIII i X108G nie mają PTT przez CI-V; miernik mocy 15 11 mają nowsze modele |
| Linie DTR i RTS | domyślnie **wyłączone** – w wielu radiach kluczują nadajnik. Włącz tylko dla interfejsów CI-V zasilanych z portu |
| PTT przez | **komendę CAT** (domyślnie) albo **linię DTR / RTS** – osobny port interfejsu (Digirig, SignaLink z portem COM, kabel z kluczowaniem PTT) albo port CAT radia (wbudowane sterowniki, np. Icom z „USB SEND” = DTR). Dla radiów bez PTT w CAT (IC-706, IC-718) i interfejsów bez CAT |
| Adres CI-V (Icom) | ten sam co w radiu: SET → Connectors → CI-V Address. Włącz też *CI-V Transceive* |
| Tryby DATA | Icom `1A 06`, Kenwood `DA` (wyłącz dla TS-480/TS-2000, gdy radio odpowiada `?`) |
| Moc maksymalna | do przeliczania miernika mocy i ustawiania mocy |
| Dwa odbiorniki | przyciski MAIN/SUB i ⇅ (IC-9700, IC-9100, IC-910H, IC-7610, IC-7851, FTDX101, FTX-1, TS-990) |
| Zakres pasm | pasma spoza zakresu są wyłączone na pasku radia, a spoty z nich nie przestrajają radia |

## Porty
- **Yaesu** tworzy dwa porty (Enhanced i Standard). CAT to zwykle pierwszy z pary; drugi może służyć do
  kluczowania CW linią DTR/RTS.
- **Icom** z USB: port `usbserial` albo `usbmodem` radia.
- **Elecraft**: port kabla USB (KXUSB / FTDI).

## Adresy CI-V popularnych radiostacji Icom
| Radio | Adres | Radio | Adres |
|---|---|---|---|
| IC-7300 | 94 | IC-7300MK2 | **B6** |
| IC-705 | A4 | IC-9700 | A2 |
| IC-7610 | 98 | IC-905 | AC |
| IC-7100 | 88 | IC-9100 | 7C |

Jeśli radio odpowiada z innego adresu niż w profilu, **Dziennik CAT** pokaże komunikat z właściwym adresem.

## Hamlib wbudowany
Dla radia spoza listy wybierz *Dodaj radio → Dowolne radio przez wbudowany Hamlib*:
1. Wpisz w wyszukiwarkę nazwę albo numer modelu (np. `IC-7851`, `FT-847`, `TS-850`) i zaznacz go na liście.
   Status Hamlib (*Stable*, *Beta*, *Untested*…) mówi, jak dobrze model jest sprawdzony w samym Hamlib.
2. Wskaż port i prędkość jak w menu radia. Dla Icom/Xiegu podaj adres CI-V.
3. *Zapisz i połącz*.

Bibliotekę `libhamlib` dołącza do aplikacji `./build_app.sh` – nie trzeba uruchamiać `rigctld`. Bity stopu i RTS/CTS
zostają takie, jakie Hamlib ma dla modelu, dopóki nie zmienisz ich w profilu. Działa to, co radio podaje przez Hamlib:
częstotliwość, tryb, PTT, S-metr, moc i SWR, moc nadajnika, tuner, VFO, MAIN/SUB, klucz CW. Komunikaty Hamlib są w
`~/Library/Logs/QSO Studio/hamlib.log`.

Radio z listy (np. IC-7300) też można przełączyć na Hamlib: w profilu zmień *Protokół* na *Hamlib wbudowany* –
numer modelu ustawi się sam.

## Jedno radio dla QSO Studio i WSJT-X – CAT2RIG
Port szeregowy radia może mieć otwarty tylko jeden program. Żeby QSO Studio i WSJT-X/JTDX sterowały radiem
równocześnie, użyj [CAT2RIG](https://github.com/SP5XTF/CAT2RIG) – natywnego mostu CAT dla macOS (z wbudowanym Hamlib):
1. W CAT2RIG wybierz radio i port, uruchom serwer (port TCP domyślnie `4532`).
2. W QSO Studio dodaj *Inne radio przez Hamlib (rigctld)*: adres `127.0.0.1`, port `4532`. Ustaw zakres pasm i moc.
3. W WSJT-X: Rig *Hamlib NET rigctl*, Network Server `127.0.0.1:4532`.

Przez CAT2RIG działają częstotliwość, tryb, PTT, S-metr i moc. SWR, tuner, VFO A/B, MAIN/SUB i klucz CW są dostępne
tylko przy bezpośrednim połączeniu z radiem albo przez Hamlib `rigctld`.

## Hamlib rigctld (sieć)
Gdy radio ma być udostępnione przez sieć (np. z innego komputera), wybierz *Inne radio przez Hamlib (rigctld)*
i uruchom serwer:
```sh
brew install hamlib
rigctld -l                                                      # lista modeli i ich numerów
rigctld -m <numer> -r /dev/cu.usbserial-XXXX -s 38400 -t 4532
```
W profilu: adres `127.0.0.1`, port `4532`. Ten sam `rigctld` może jednocześnie obsługiwać WSJT-X
(Rig: *Hamlib NET rigctl*). `rigctld` musi działać przed kliknięciem *Połącz*.

## Co program odczytuje i ustawia
| | Yaesu | Kenwood | Elecraft | Icom | Hamlib |
|---|---|---|---|---|---|
| Częstotliwość, tryb | FA, MD0 | FA, MD, DA | FA, MD | 07, 05, 03, 04, 1A 06 | f, m |
| S-metr | SM0 | SM0 | SM | 15 02 | STRENGTH |
| Moc / SWR (TX) | RM5 / RM6 | SM0 / RM | – / SW | 15 11 / 15 12 | RFPOWER_METER_WATTS / SWR |
| PTT | TX1/TX0 | TX1/RX (TS-480, TS-2000, emulatory: TX/RX) | TX/RX | 1C 00 | T |
| VFO A/B | VS | FR/FT | FR/FT | 07 00/01 | V |
| MAIN/SUB, zamiana | VS, SV | CB | –, SWT11 | 07 D0/D1, 07 B0 | V Main/Sub, XCHG |
| Tuner, strojenie | AC | AC | – | 1C 01 | TUNER, TUNE |

Yaesu FT-817/857/897 (CAT binarny): częstotliwość i tryb (`03`), S-metr (`E7`), moc (`F7`), PTT (`08`/`88`);
bez tunera, VFO i klucza CW. W trybach cyfrowych program ustawia DIG – w menu radia ustaw DIG MODE na USB.

Kalibracje S-metra i mocy Icom pochodzą z Hamlib (IC-7300). Przeliczenia dla Kenwood i Elecraft to przybliżenia ze
skal producentów; Yaesu inne niż FT-710 używają tabel FT-710. Jeśli wskazania różnią się od radia, zgłoś kilka par odczytów.

## Kilka radiostacji naraz
Np. **FT-710** na KF (160 m – 4 m) i **IC-706MKIIG** na 2 m / 70 cm – oba radia połączone jednocześnie.

1. W oknie **Radiostacje** dodaj oba radia, każde z **własnym portem**.
2. W ustawieniach każdego radia, w sekcji **Pasma tego radia**, zaznacz jego pasma (przyciski *KF 160 m – 4 m*
   i *UKF 2 m / 70 cm / 23 cm* zaznaczają je jednym kliknięciem). Bez zaznaczenia radio obsługuje cały swój zakres.
3. Zaznacz **Kilka radiostacji naraz** (pod listą radiostacji) i połącz radio.

Jak to działa:
- **Aktywne** jest jedno radio – ono ma S-metr, PTT, tryb, VFO i przełączony dźwięk (urządzenia audio zapisane
  dla radia). Pozostałe są **połączone w tle**: odpytywane co sekundę, a pasek radia pokazuje je pod listą radiostacji
  z aktualną częstotliwością (kliknięcie – przełączenie na to radio).
- **Przycisk pasma**, **spot** z klastra/POTA/bandmapy albo **wpisana częstotliwość** na pasmo innego radia
  przełącza aktywne radio samo, bez rozłączania – np. kliknięcie spotu na 2 m przy pracy na FT-710 przełącza na IC-706
  i stroi je na spot.
- *Rozłącz* rozłącza wszystkie radia; *Połącz* łączy aktywne, a pozostałe dołączają w tle po kilku sekundach.
- Przy kilku radiach na jednym porcie (dwa profile tego samego radia) połączone jest tylko aktywne.

## CAT Share (WSJT-X, JTDX, logi)
Konfiguracja → **CAT Share** – jak w FT710Control: serwer zgodny z Hamlib rigctld na 127.0.0.1:4532. Inne programy
sterują **aktywnym radiem** QSO Studio (dowolny model), a port szeregowy trzyma tylko QSO Studio.

- WSJT-X → Settings → Radio: Rig **Hamlib NET rigctl**, Network Server **127.0.0.1:4532**, PTT Method: CAT,
  Mode: Data/Pkt, Split Operation: **Fake It** (split radia nie jest udostępniany).
- PTT działa tylko z włączonym **„Pozwól na PTT”**; rozłączenie programu zawsze wysyła TX0.
- Nie uruchamiaj jednocześnie rigctld ani CAT Share w FT710Control na tym samym porcie.

### Yaesu FTX-1
Jeden model dla obu wersji: **Field** (sama głowica, do 10 W) i **Optima** (głowica + wzmacniacz SPA-1: 100 W
i skrzynka antenowa). Program rozpoznaje SPA-1 po odpowiedzi radia i dopiero wtedy obsługuje tuner i *Strój*.
Radio daje przez USB dwa porty: **CAT-1 (Enhanced COM)** – wybierz go jako port CAT (38400 bps, menu *CAT-1 RATE*),
oraz CAT-2 (Standard COM) – do PTT / klucza CW linią DTR / RTS (*PTT przez* → osobny port). CAT działa od firmware
MAIN 1.08. Dźwięk: kodek USB radia (w macOS zwykle „USB Audio Device”) jako *Z radia* i *Do radia*; przy ciszy
sprawdź zgodę na mikrofon dla QSO Studio i poziom wyjścia USB w menu radia.

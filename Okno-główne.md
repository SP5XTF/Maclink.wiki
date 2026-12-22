# Okno główne

```
┌──────────┬────────────────────────────────────────────────────────┬─────────┐
│          │ Pasek radia: radio, tryb, VFO │ częstotliwość │ S-metr │ TX      │
│  Menu    ├──────────────────────────────────────────┬─────────────┴─────────┤
│ (pasek   │ Formularz nowej łączności │ Info stacji  │                       │
│ boczny)  ├──────────────────────────────────────────┤  Karta stacji z mapą  │
│          │ Dziennik (tabela)                        │                       │
│          ├──────────────────────────────────────────┴───────────────────────┤
│          │ Panel funkcji: DX Cluster, POTA, FT8, CW…                         │
└──────────┴──────────────────────────────────────────────────────────────────┘
```

## Menu (pasek boczny)
| Sekcja | Pozycje |
|---|---|
| Dziennik | Dziennik, Dodaj QSO, Zawody, Statystyki, Mapa łączności, Dyplomy, Potwierdzenia QSL, Usługi online |
| Plik | Import / eksport ADIF, kopia teraz, przywracanie z kopii |
| Spoty | DX Cluster, POTA, Alerty |
| Emisje | FT8/FT4, CW, RTTY, PSK31/63, SSTV |
| Narzędzia | Skop RF (wodospad radia), Satelity, Propagacja, Jak mnie słychać, Pomiar SWR anteny, Widmo audio |
| Radio | Radiostacje, Audio, Widmo audio, Dziennik CAT |
| Ustawienia | Profil stacji, Konfiguracja |

Pozycje działają na trzy sposoby: **panel** otwiera się na dole okna (np. DX Cluster, FT8), **polecenie
dziennika** otwiera arkusz (np. Statystyki, Import ADIF), **okno** otwiera się osobno (np. Radiostacje, Pomiar SWR).
Kliknięcie **Dziennik** chowa dolny panel. Na dole paska jest aktywne radio, częstotliwość i zegar UTC.

## Pasek radia
- **Lewa część**: wybór radia, *Połącz/Rozłącz*, ustawienia, pasmo, tryb, **VFO A/B**, **MAIN/SUB** i **⇅**
  (zamiana odbiorników), stan połączenia. Kropka: zielona – połączone, pomarańczowa – czeka na odczyt, szara – brak.
- **Środek**: częstotliwość. Kółko myszy nad cyfrą stroi o wartość tej cyfry. Pod spodem pole wpisu:
  `7.074`, `144.300`, `1296.200` (MHz z kropką), `14074` (kHz), `7074000` (Hz).
- **Prawa część**: miernik – S-metr przy odbiorze, moc (W) i SWR przy nadawaniu. Przerywana wskazówka pokazuje
  szczyt sygnału; czas przytrzymania ustawisz **prawym przyciskiem** na mierniku (1–5 s albo do naciśnięcia PTT).
- **Przyciski pasm** 160 m – 23 cm pamiętają ostatnią częstotliwość i tryb na każdym paśmie.
- Obok: **panel TX** – patrz [[Nadawanie i bezpieczeństwo]].

Bez radia (*Bez radia (ręcznie)*) częstotliwość i tryb z paska trafiają do dziennika tak samo jak z radia.

## Formularz nowej łączności
1. Emisja, pasmo/częstotliwość, **znak**, RST nadany i odebrany.
2. Imię, QTH, lokator.
3. Początek (UTC) z ▶ „teraz”, czas trwania z ■ (zatrzymanie końca QSO), *Zapisz*, *Wyczyść*, *Web* (QRZ.com),
   *Dodaj ręcznie…* (łączność z inną datą, z innego radia).
4. Uwagi.

Ramka **informacji o stacji** obok: flaga i kraj, kontynent, strefy CQ/ITU, odległość, azymut (krótka i długa
droga), czas lokalny stacji, „Nowa stacja” albo liczba wcześniejszych łączności. Po wpisaniu trzech znaków tabela
dziennika filtruje się do tego znaku.

## Dziennik
Wyszukiwanie (znak, kraj, imię), filtry pasma, emisji i okresu, potwierdzone/niepotwierdzone. Dwuklik edytuje,
menu prawego przycisku daje m.in. przygotowanie spotu na DX Cluster. Ścieżka pliku dziennika: podpowiedź licznika QSO.

## Karta stacji
Dane z QRZ/HamQTH, zdjęcie (najechanie – powiększenie), mapa trasy. Szerokość zmienisz **uchwytem po lewej**
(dwuklik – domyślna), kartę schowasz przyciskiem na pasku narzędzi.
Kartę można odpiąć do **osobnego okna** (np. duża mapa na drugim monitorze): przycisk odpięcia w nagłówku karty albo
*Narzędzia → Karta stacji w osobnym oknie*. Zamknięcie tego okna albo *Do okna głównego* przywraca kartę do okna
głównego; przycisk *Karta stacji* na pasku narzędzi otwiera odpięte okno. To samo dotyczy Dziennika w osobnym oknie.

## Panel funkcji
Wysokość zmienia **uchwyt nad panelem**, dwuklik albo ⌄ chowa panel. Panel zajmuje najwyżej 40 % wysokości okna;
przy małym ekranie najpierw kurczy się dziennik. Przycisk *Panel* na pasku narzędzi pokazuje i chowa panel.

## Wygląd
Ciemny motyw. Na macOS 26 (kompilacja w Xcode 26) karty używają systemowego szkła, na starszych – rozmytego tła.
Dziennik można też otworzyć w osobnym oknie (⌥⌘L), np. na drugim monitorze.

## Panele w osobnych oknach
Spoty (DX Cluster, POTA), Bandmapa, Alerty, Propagacja i Widmo audio otwierają się domyślnie jako **osobne okna** –
można je ustawić obok okna głównego albo na drugim monitorze. Pozostałe panele (FT8, CW, RTTY, PSK, SSTV, Zawody,
Audio) pokazują się na dole okna głównego.

- **Odpięcie**: przycisk z okienkiem w nagłówku panelu albo prawy przycisk na pozycji w pasku bocznym →
  *Otwieraj w osobnym oknie*.
- **Przypięcie**: w oknie panelu przycisk *Do okna głównego* albo prawy przycisk → *Pokazuj na dole okna głównego*.
- Wszystkie ustawienia naraz: **Konfiguracja → Program → Panele w osobnych oknach**.
- FT8 w osobnym oknie pokazuje wodospad nad listami (okno główne zostaje z dziennikiem).

## Dziennik i karta stacji w osobnych oknach
W prawym górnym rogu dziennika i w prawym dolnym rogu karty stacji (QRZ, mapa) jest mały przycisk ⧉ – przenosi
je do osobnego okna (dziennik także przyciskiem *Dziennik w osobnym oknie* na pasku narzędzi). W oknie głównym
zostaje radio i formularz, a dziennik, mapę i panele (FT8, CW, Satelity…) ustawiasz, gdzie chcesz – np. na drugim
monitorze. Odpięte okna otwierają się razem z programem; przycisk **Do okna głównego** (w oknie dziennika / karty
albo w pasku w miejscu dziennika) przywraca je do okna głównego. Zaznaczona łączność w odpiętym dzienniku pokazuje
się w karcie stacji.

## Karty i układy okien
Okna paneli i narzędzi (FT8, DX Cluster, skop RF, Satelity, Dziennik, Karta stacji, Jak mnie słychać, Pomiar SWR,
Dziennik CAT…) można **grupować w karty** – jak karty w Finderze czy Safari:

- **Przeciągnij** okno za jego kartę (pasek pod tytułem) na pasek kart innego okna – powstaje jedno okno z kartami.
  Kartę wyciągniętą poza okno program zamienia z powrotem w osobne okno.
- Menu kart (ikona ⧉ w nagłówku okna): *Dołącz jako kartę do…*, *Odłącz tę kartę*, *Zgrupuj wszystkie okna w karty*,
  *Rozdziel wszystkie karty*, pokaż / ukryj pasek kart.
- **Okno → Zgrupuj wszystkie okna w karty** (⌥⌘G), **Rozdziel wszystkie karty**.
- **Okno → Pasek kart w oknach paneli** – pasek kart widoczny także przy jednym oknie (potrzebny do przeciągania);
  wyłączony – okna łączysz z menu kart. Okno główne nie łączy się w karty.

**Układy okien** (*Okno → Układy okien*) zapamiętują cały pulpit pod nazwą, np. *FT8*, *Zawody CW*, *Satelity*:

- *Zapisz bieżący układ…* – które panele są w osobnych oknach, które okna są otwarte, ich położenie i wielkość
  (także na drugim monitorze), grupy kart (kolejność i wybrana karta) oraz okno główne: położenie, panel na dole,
  jego wysokość i karta stacji. Ta sama nazwa zastępuje zapisany układ.
- Przełączenie: wybór z menu albo **⌥⌘1 … ⌥⌘9** (kolejność na liście). Okna spoza układu się zamykają, brakujące
  otwierają, potem rozstawienie i karty.
- *Zastąp bieżącym układem*, *Usuń układ*.
- *Przy starcie przywracaj ostatni układ* – układ zapisany przy zamknięciu programu wraca po uruchomieniu (z kartami).

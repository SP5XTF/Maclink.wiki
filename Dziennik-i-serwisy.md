# Dziennik i serwisy

## Zapis łączności
- **Enter** w dowolnym polu formularza albo **⌘↩** zapisuje łączność, **Esc** czyści formularz.
- Częstotliwość i emisja pochodzą z paska radia (z radia albo wpisane ręcznie).
- **Dodaj ręcznie…** – łączność z inną datą lub z innego radia (np. z wyjazdu, z 2 m / 70 cm / 23 cm).
- Spot POTA dopisuje numer parku (pola `SIG=POTA`, `SIG_INFO`, `POTA_REF`).
- Łączności z **WSJT-X / JTDX** trafiają do dziennika same – w WSJT-X: *Settings → Reporting → UDP Server*
  `127.0.0.1`, port `2237`, zaznaczone *Accept UDP requests*.

## Siatka DX Stats
Pod formularzem, obok listy poprzednich łączności, jest siatka **pasmo × emisja** (CW, fonia, cyfrowe) dla kraju
DXCC wpisanego znaku i osobny wiersz dla samej stacji. Pomarańczowa kratka – zrobione, zielona – potwierdzone
(LoTW, a eQSL i QRZ według ustawień w oknie potwierdzeń). Kolumna bieżącego pasma i wiersz bieżącej emisji są
obramowane, a nagłówek podpowiada **nowy kraj**, **nowe pasmo** albo **nową emisję**. Kraj rozpoznaje plik
`cty.dat`. Siatkę wyłącza się w **Konfiguracja → Program**.

## Profile stacji i aktywności
Przycisk z profilem na pasku narzędzi przełącza **profile stacji** – np. *Dom*, *Działka*, */P*, znak
okolicznościowy. Profil ma znak, lokator, QTH, kraj, strefy i pola zapisywane w każdej łączności:
`MY_POTA_REF` (z `MY_SIG=POTA`, `MY_SIG_INFO`), `MY_SOTA_REF`, `MY_WWFF_REF`, `MY_IOTA`, `MY_RIG`, `MY_ANTENNA`.
Dane aktywnego profilu edytuje okno **Profil stacji** (⇧⌘,); nowy profil jest kopią aktywnego.
Pierwszy profil (*Dom*) powstaje sam z dotychczasowych danych.

**Aktywność** (*Profile i aktywności…*) przełącza jednym kliknięciem profil stacji, radio (z połączeniem) i panel
na dole okna. Przykład: *POTA SP-0123* – profil parku, IC-705, panel POTA; *Zawody* – profil Dom, FTDX101, panel Zawody.

## Zapisane filtry
Menu **Filtry** w oknie dziennika zapisuje bieżące ustawienia (wyszukiwanie, pasmo, emisja, okres, QSL) pod nazwą
i pozwala dodać warunki: kraj, mój znak (`STATION_CALLSIGN`), komentarz, numer POTA/SOTA/WWFF/IOTA (własny albo
korespondenta). Filtr o tej samej nazwie jest zastępowany. *Wyczyść filtry* wraca do całego dziennika.

## Dane stacji
QRZ.com (pełne dane i zdjęcie wymagają abonamentu XML) i HamQTH (bezpłatnie). Konta ustawia się w Profilu stacji.

## Serwisy
Menu **Dziennik → Usługi online…**. Każdy serwis ma przycisk **Test** (sprawdza logowanie bez wysyłania),
**Wyślij zaległe** i **Oznacz wszystkie jako wysłane** (gdy dziennik był już wysłany innym programem).
Nowe łączności są wysyłane automatycznie; wynik widać pod formularzem.

| Serwis | Czego potrzeba |
|---|---|
| **LoTW** | zainstalowany **TQSL** (`/Applications/TrustedQSL/tqsl.app`) z certyfikatem i lokalizacją stacji (*Z TQSL*); opcjonalnie folder danych TQSL (`.tqsl`); do pobierania potwierdzeń – login i hasło strony LoTW |
| **eQSL** | login i hasło jak na eqsl.cc, opcjonalnie QTH Nickname |
| **QRZ Logbook** | klucz API (QRZ: Logbook → Settings → API); wysyłka wymaga subskrypcji QRZ |
| **Club Log** | e-mail, hasło aplikacji, klucz API (clublog.org/requestapikey.php) |
| **HRDLog.net** | znak i Upload Code z profilu |
| **Cloudlog / Wavelog** | adres serwera, klucz API (odczyt i zapis), ID profilu stacji |
| **World Radio League** | klucz API (Integrations → Developer API), opcjonalnie ID dziennika |

Hasła są w pęku kluczy macOS.

## Potwierdzenia QSL
**Dziennik → Potwierdzenia QSL…** pobiera potwierdzenia LoTW, eQSL i QRZ. Można włączyć automatyczne pobieranie
raz dziennie z powiadomieniem o nowych potwierdzeniach. Potwierdzenia zapisują się w polach ADIF łączności.

## Druk QSL i etykiet
Papierowe QSL: w dzienniku zaznacz łączności i z menu (prawy przycisk) wybierz **Do kolejki QSL (papier)**
(`QSL_SENT=R`). Panel **Druk QSL** (grupa *Dziennik*) pokazuje kolejkę (albo niewysłane od wybranej daty) i podgląd PDF.
- Formaty: etykiety Avery A4 (L7160, L7159, L7161, L7163, L7165), Avery 5160 (Letter), rolka Brother DK-11208,
  karta QSL 14 × 9 cm (jedna na stronę albo 3 na A4 do przycięcia).
- Łączności z tą samą stacją (i tym samym managerem `QSL_VIA`) trafiają na jedną kartę / etykietę – do ustawionej liczby.
- *Start od pozycji* – druk od pierwszej wolnej etykiety na zaczętym arkuszu.
- „PSE QSL” albo „TNX QSL” (gdy karta od stacji już przyszła), komunikat (np. TNX QSO 73), na karcie dane stacji
  z profilu, tabela łączności i opcjonalnie obraz w tle.
- *Drukuj…* (skala 100%), *Zapisz PDF…*, a po udanym druku **Oznacz jako wysłane** – `QSL_SENT=Y`, `QSLSDATE`,
  `QSL_SENT_VIA` (biuro, direct, manager).

## Dyplomy, statystyki, mapa
- **Dyplomy**: DXCC, WAZ, WPX, VUCC, IOTA, POTA, SOTA, WWFF, PGA, z eksportem CSV.
  POTA, SOTA, WWFF i PGA liczone są z dziennika, pozostałe z potwierdzeniami.
- **Statystyki**: liczba łączności, stacji i krajów, najlepszy dzień, łączności w latach, pasma, emisje,
  kontynenty i godziny UTC; filtr okresu i **emisji** (fonia, CW, wszystkie cyfrowe albo FT8 / FT4 / RTTY / inne).
- **Mapa łączności**: kula ziemska z punktami w kolorach pasm. Obracanie kuli (lewo-prawo i góra-dół) nie zmienia
  przybliżenia – przybliża się tylko kółkiem myszy, szczypaniem, dwuklikiem albo przyciskami + / −.

## ADIF, kopie
- **Import ADIF…** pokazuje podgląd (nowe łączności, duplikaty) i pomija duplikaty.
- **Eksport ADIF** – tylko wybrane łączności: zaznacz wiersze (⌘-klik, ⇧-klik, ⌘A) i kliknij **Eksportuj…** obok
  *Edytuj… / Usuń…* albo prawym przyciskiem **Eksportuj do ADIF…**. W menu *Plik i kopie*: **cały dziennik**,
  **zaznaczone** albo **widoczne wg filtra** (np. jedno pasmo, okres, niepotwierdzone). *Eksportuj ADIF…* na pasku
  bocznym zapisuje zaznaczenie, a bez zaznaczenia – cały dziennik.
- **Kopia w iCloud Drive** (folder *QSO Studio / Kopie dziennika*): automatycznie po zmianach i ręcznie
  (*Zrób kopię teraz*). **Przywróć z kopii…** wczytuje kopię dziennika.
- Plik dziennika: `~/Library/Application Support/QSO Studio/logbook.json`.

Pola `APP_FT710CONTROL_*` w ADIF przechowują stan wysyłki do Cloudlog, WRL i Club Log – nazwa została dla
zgodności z dziennikami z FT710Control.

## Osobne logi (Generic logbooks)
**Dziennik → Osobne logi…** – oddzielne pliki łączności, np. na wtorkowe łączności RGR, aktywację albo próby,
których nie chcesz w głównym dzienniku ani w QRZ / LoTW / eQSL / Club Log.

1. **Nowy log** – nazwa (domyślnie „Log RRRR-MM-DD”) do zmiany w polu u góry.
2. Włącz **Zapisuj tu łączności z okna głównego** – od teraz formularz, FT8, CW, zawody i WSJT-X zapisują do tego
   logu. Dane stacji (imię, QTH, lokator) pobierają się z QRZ / HamQTH jak zawsze i można je poprawić przed
   zapisem. W oknie głównym nad formularzem jest pomarańczowy pasek z nazwą logu.
3. Opcjonalnie **Dopisz do uwag każdej łączności**, np. „Sesja nr 12” – trafia do uwag każdego QSO (przycisk
   *Dopisz do zapisanych* – także do już zapisanych).
4. Po sesji **Eksportuj ADIF…** (cały log albo zaznaczone) i **Wróć do dziennika** na pasku w oknie głównym.

Łączności w osobnym logu można edytować (dwuklik) i usuwać. Nic z osobnego logu nie jest wysyłane do serwisów
i nie trafia do głównego dziennika ani statystyk. Usunięty log trafia do Kosza.

# Nadawanie i bezpieczeństwo

QSO Studio nadaje tylko wtedy, gdy na to pozwolisz.

## Odblokuj TX
Panel TX obok miernika. Po starcie programu zgoda jest zawsze **wyłączona**. Bez niej nie działa PTT,
nadawanie FT8/FT4, CW, RTTY, PSK, SSTV ani pomiar SWR.

## Zawsze kończy nadawanie
- cofnięcie *Odblokuj TX*,
- rozłączenie radia albo utrata połączenia,
- zamknięcie programu (także Ctrl+C w Terminalu) – przy porcie szeregowym program wysyła na koniec komendę odbioru
  (Yaesu `TX0`, Kenwood/Elecraft `RX`, Icom `1C 00 00`),
- **limit czasu nadawania** (1, 3 lub 5 min) – po nim program sam zwalnia PTT; PTT jest zablokowane do puszczenia
  przycisku lub klawisza.

## PTT
- Przycisk **PTT** w panelu TX – przytrzymanie nadaje.
- **Klawisz PTT** (Konfiguracja → *Program* → *Skróty klawiszowe*): spacja, ` albo F1–F12, przytrzymanie albo
  przełączanie. Spacja i ` w polach tekstowych piszą normalnie; klawisze F działają zawsze.
- Fonia idzie z mikrofonu radia. Opcja *Nadawaj audio z Maca przez USB* (Audio) wysyła mikrofon Maca do radia –
  wtedy PTT działa dopiero, gdy audio jest gotowe.
- Wskaźnik **RX/TX** pokazuje stan nadawania (Yaesu, Icom i Hamlib podają go same, także przy PTT z mikrofonu radia).

## Linie DTR i RTS
W wielu radiach i interfejsach RTS albo DTR kluczuje nadajnik. Dlatego program domyślnie je **wyłącza** po otwarciu
portu. Włącz je w profilu radia tylko dla interfejsów CI-V zasilanych z portu.

## Panel TX
Moc ustawiona i maksymalna, tuner (włącz/wyłącz, **Strój** – radio nadaje krótko nośną), SWR z bieżącego lub
ostatniego nadawania (pomarańczowy od 2,0, czerwony od 3,0).

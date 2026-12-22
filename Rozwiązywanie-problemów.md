# Rozwiązywanie problemów

Przy każdym problemie z radiem zacznij od **Radio → Dziennik CAT**: po połączeniu widać tam wysłane komendy
i pierwsze 30 odpowiedzi radia.

## Jak zgłosić problem (raport dla testerów)
**Pomoc → Raport dla testerów…** tworzy jedną paczkę ZIP do wysłania autorowi (e-mail, WhatsApp albo zgłoszenie
w [Issues](https://github.com/SP5XTF/QSOStudio/issues)):
1. Wpisz w *Co się stało?*, co robiłeś, czego się spodziewałeś i co się stało zamiast tego – najlepiej z przybliżoną godziną.
2. Zostaw zaznaczone *Raporty awarii* (przy zamknięciu się programu) i *Zrzut okna*.
3. **Zapisz raport…** – plik trafi domyślnie na Biurko.

W paczce są: opis, dane środowiska (wersja programu, macOS, model Maca, radiostacje i porty, urządzenia audio,
stan modułów), dziennik programu, dziennik CAT, komunikaty Hamlib i raporty awarii macOS z ostatnich 7 dni.
Lista plików jest widoczna przed zapisem. **Hasła, tokeny i klucze są maskowane**, a dziennik łączności nie jest dołączany.

Dzienniki są w `~/Library/Logs/QSO Studio` (*Pomoc → Pokaż dzienniki programu*): `qsostudio.log` – zdarzenia
programu (radio, PTT, audio, emisje, klaster, czat, rotor, QO-100, wysyłka do serwisów), `cat.log` – komunikacja
z radiem, `hamlib.log` – komunikaty wbudowanego Hamlib. Starsze wpisy są usuwane same (kilka MB łącznie).

## Radio się nie łączy
| Objaw | Co sprawdzić |
|---|---|
| „Wybierz port szeregowy radia” | port w profilu radia (okno Radiostacje, *Odśwież*) |
| „Czekam na radio … (port …)” | radio wyłączone albo kabel USB odłączony – program ponawia co 5 s |
| „port zajęty przez inny program” | WSJT-X, FT710Control, flrig albo rigctld ma otwarty ten sam port – zamknij go albo użyj [CAT2RIG](Radiostacje#jedno-radio-dla-qso-studio-i-wsjt-x--cat2rig) dla obu programów |
| „rigctld zamknął połączenie” / „rigctld niedostępny” | `rigctld` nie działa – uruchom go przed *Połącz* ([[Radiostacje]]) |

## „Biblioteka Hamlib nie jest dostępna”
Aplikacja została zbudowana bez Hamlib (`SKIP_HAMLIB=1` albo nieudane pobieranie). Zbuduj ponownie
`./build_app.sh --install` z dostępem do internetu albo zainstaluj `brew install hamlib`. Błędy samego Hamlib
(np. „Communication timed out”) są w `~/Library/Logs/QSO Studio/hamlib.log` i w Dzienniku CAT.

## Połączone, ale „Czekam na odczyt z radia…”
Pomarańczowa kropka: port jest otwarty, ale radio nie odpowiada.
- **Prędkość** w profilu taka jak w menu radia.
- **Icom**: adres CI-V (IC-7300: 94, IC-7300MK2: **B6**, IC-9700: A2). Dziennik CAT pokaże „Radio odpowiada z adresu
  CI-V …”, jeśli adres jest inny. Włącz w radiu *CI-V Transceive*.
- **Yaesu**: właściwy port z pary (zwykle pierwszy, Enhanced). Jeśli w menu radia jest włączone **CAT RTS**,
  zaznacz w profilu *Kontrola przepływu RTS/CTS* (albo wyłącz CAT RTS w radiu).
- **Yaesu FTDX5000/3000/1200, FT-2000, FT-950, FT-450**: *Cyfry częstotliwości* = 8 (ustawiane samo dla tych modeli).
- **FT-817/857/897**: prędkość jak CAT RATE w menu radia (zwykle 4800), 2 bity stopu.
- **Kenwood TS-480/TS-2000**: wyłącz *Tryby DATA* w profilu, jeśli radio odpowiada `?`.

## Tryb w programie inny niż w radiu
Częstotliwość i tryb pochodzą z odczytu radia. Jeśli program pokazuje np. DATA-U, a radio USB, sprawdź Dziennik CAT –
radio mogło przestać odpowiadać (wtedy widać ostatni ustawiony tryb). Icom i Kenwood: tryb DATA jest odczytywany
osobną komendą (`1A 06`, `DA`) – wyłącz *Tryby DATA* w profilu, jeśli radio jej nie obsługuje.

## PTT nie działa w starszym Icom
IC-706, IC-718, IC-746PRO, IC-756PROIII i Xiegu X108G nie mają PTT przez CI-V – nadawaj PTT z mikrofonu albo linią
RTS/DTR interfejsu (np. w WSJT-X).

## Nie widać SWR albo mocy
- Mierniki są odczytywane tylko podczas nadawania (S-metr – przy odbiorze).
- **Kenwood**: wybierz w radiu miernik SWR. **Elecraft** nie podaje mocy wyjściowej – widać moc ustawioną.
- Jeśli wskazania różnią się od radia, zgłoś kilka par odczytów (radio / program) – dopasujemy tabelę.

## „Brak bazy krajów (cty.dat)”
Program pobiera bazę sam (wymaga internetu). Kliknij *Pobierz bazę krajów* w ramce stacji albo
*Aktualizuj bazę krajów* w panelu Zawody.

## Wodospad FT8 / CW stoi
- Audio: urządzenie **Z radia (RX)** = kodek USB radia, zaznaczone *Dekodowanie*.
- macOS: Ustawienia systemowe → Prywatność → **Mikrofon** – zezwól QSO Studio.

## Radio nie nadaje
- Zaznaczone **Odblokuj TX**?
- Emisje cyfrowe: w radiu źródło modulacji DATA = USB, poziom wejścia USB, w programie *Poziom TX*.
- PTT klawiszem: spacja nie działa w polu tekstowym – kliknij tabelę dziennika albo użyj klawisza F.

## Okno nie mieści się na ekranie
Schowaj dolny panel (dwuklik na uchwycie albo *Panel* na pasku narzędzi) albo kartę stacji. Panel zajmuje
najwyżej 40 % wysokości okna.

## Zgłaszanie błędów
[Nowe zgłoszenie](../issues/new/choose) z wersją programu (Konfiguracja → Program), modelem radia, sposobem
połączenia i zawartością Dziennika CAT. Na zrzutach zakryj dane osobowe innych stacji.

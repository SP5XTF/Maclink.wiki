# Instalacja

## Wymagania
- macOS 13 Ventura lub nowszy, Mac z **Apple Silicon** (M1 i nowsze) – program budujemy tylko dla arm64.
- Kompilator Swift: Xcode 15+ albo Command Line Tools:
  ```sh
  xcode-select --install
  ```
- Na macOS 26 systemowe „szkło” (Liquid Glass) pojawia się przy kompilacji w Xcode 26. Starszy Xcode buduje
  wersję z rozmytym tłem.

## Gotowa aplikacja (DMG)
1. Pobierz `QSO-Studio-<wersja>.dmg` z [Releases](https://github.com/SP5XTF/QSOStudio/releases) (sekcja *Assets*).
2. Otwórz obraz i przeciągnij **QSO Studio** do *Aplikacji*.
3. Aplikacja nie jest notaryzowana przez Apple: przy pierwszym uruchomieniu kliknij ją prawym przyciskiem → **Otwórz**
   albo w Terminalu:
   ```sh
   xattr -dr com.apple.quarantine "/Applications/QSO Studio.app"
   ```
4. Opcjonalnie sprawdź sumę kontrolną (w folderze z pobranymi plikami):
   ```sh
   shasum -a 256 -c QSO-Studio-<wersja>.dmg.sha256
   ```

### Aktualizacje
Program sam sprawdza (po starcie, raz na dobę), czy na GitHubie jest nowsze wydanie, i proponuje pobranie DMG.
Ręcznie: menu *QSO Studio → Sprawdź aktualizacje…*. Aktualizacja = przeciągnięcie nowej wersji do *Aplikacji*
z zastąpieniem starej; dziennik i ustawienia zostają.

## Budowanie i instalacja
```sh
git clone https://github.com/SP5XTF/QSOStudio.git
cd QSOStudio
./build_app.sh --install
```

| Polecenie | Wynik |
|---|---|
| `./build_app.sh` | `build/QSO Studio.app` dla procesora tego Maca |
| `./build_app.sh --install` | to samo i kopia do `/Applications` |
| `./build_app.sh --dmg` | dodatkowo obraz `build/QSO-Studio-<wersja>.dmg` (z sumą `.sha256`) |
| `swift run` | uruchomienie bez budowania `.app` |
| `open Package.swift` | projekt w Xcode |

Pierwsza kompilacja trwa kilka minut: `build_app.sh` pobiera i buduje bibliotekę **Hamlib 4.7.2** (wbudowany sterownik
ponad 300 radiostacji, potrzebny internet), a RNNoise i ft8_lib kompilują się razem z programem. Kolejne budowania
używają gotowej biblioteki z `vendor/hamlib`. Bez Hamlib: `SKIP_HAMLIB=1 ./build_app.sh`.

**Sterowniki FTDI (skop FT-710):** `build_app.sh` dołącza do aplikacji biblioteki `libft4222` i `libftd2xx` zainstalowane
na Macu, na którym budujesz (domyślnie `/usr/local/lib`, inny katalog: `FTDI_LIB_DIR=...`), razem z pełnym tekstem
licencji FTDI (`Design/FTDI/FTDI-Driver-Licence.txt`). Użytkownik aplikacji niczego nie instaluje. Bez bibliotek:
`SKIP_FTDI=1 ./build_app.sh`.

## Obraz DMG
`--dmg` tworzy obraz z aplikacją, skrótem do *Aplikacje* (przeciągnij i upuść), licencją i instrukcją pierwszego
uruchomienia. Bez konta Apple Developer aplikacja ma podpis ad-hoc – na innym Macu otwiera się prawym przyciskiem
→ **Otwórz** (albo `xattr -dr com.apple.quarantine "/Applications/QSO Studio.app"`).

Z kontem Apple Developer (podpis i notaryzacja – bez ostrzeżeń Gatekeepera):
```sh
xcrun notarytool store-credentials qsostudio --apple-id <e-mail> --team-id <TEAMID>   # raz
SIGN_ID="Developer ID Application: Imię Nazwisko (TEAMID)" NOTARY_PROFILE=qsostudio ./build_app.sh --dmg
```

Na GitHubie DMG buduje się sam (Actions → *DMG*) po wypchnięciu znacznika, np. `git tag v1.0.1 && git push --tags`,
i trafia jako plik do szkicu wydania w *Releases*.

Przy `swift run` i w Xcode program szuka Hamlib w `vendor/hamlib` (najpierw `bash scripts/build_hamlib.sh`)
albo w Homebrew (`brew install hamlib`).

## Pierwsze otwarcie
Aplikacja jest podpisana lokalnie (ad-hoc). Zbudowana na własnym Macu otwiera się normalnie. Kopia przeniesiona
z innego komputera albo pobrana z internetu wymaga jednorazowo:
- prawy przycisk na aplikacji → **Otwórz** → **Otwórz**, albo
- ```sh
  xattr -dr com.apple.quarantine "/Applications/QSO Studio.app"
  ```

## Uprawnienia
macOS zapyta o:
- **Mikrofon** – odczyt dźwięku z radia przez USB (odsłuch, widmo, FT8, CW, RTTY, PSK, SSTV).
- **Sieć lokalną** – Hamlib `rigctld` i odbiór łączności z WSJT-X/JTDX.
- **Powiadomienia** – alerty DX Cluster i POTA (opcjonalnie).
- **Pęk kluczy** – przy pierwszym odczycie haseł przeniesionych z MacLoggera/FT710Control.

## Aktualizacja
```sh
git pull
./build_app.sh --install
```
Dziennik i ustawienia są poza aplikacją, więc aktualizacja ich nie zmienia. Jeśli Dock pokazuje starą ikonę:
`killall Dock`.

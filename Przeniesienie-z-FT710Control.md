# Przeniesienie z FT710Control

QSO Studio powstał z programu FT710Control (sterowanie Yaesu FT-710); wersja robocza nazywała się MacLogger.

## Co dzieje się przy pierwszym uruchomieniu
- **Dane** – katalog `~/Library/Application Support/MacLogger`, a gdy go nie ma – `FT710Control`, jest kopiowany do
  `~/Library/Application Support/QSO Studio`: dziennik, zawody, pomiary SWR, baza krajów.
- **Ustawienia** – znak, lokator, profil stacji, klaster, alerty, serwisy, radiostacje (z MacLoggera).
- **Hasła** – szukane przy pierwszym użyciu pod starą nazwą w pęku kluczy i przenoszone. macOS może raz zapytać
  o zgodę.

Stare katalogi zostają nietknięte. Od tej chwili każdy program ma **osobny dziennik** – łączność zapisana w jednym
nie pojawi się w drugim. Łączności z obu programów trafiają jednak do serwisów (LoTW, QRZ…).

## Czego nie ma w QSO Studio
Panel ustawień FT-710 (DSP, filtry, AGC) i praca zdalna przez przeglądarkę. CAT Share jest w QSO Studio od 0.9.9
(Konfiguracja → CAT Share) i działa z każdym radiem. Skop RF FT-710 (FT4222)
jest w QSO Studio od wersji 0.9.5 – [[Narzędzia]] → Skop RF.
Do tych funkcji używaj FT710Control.

## Zgodność dziennika
Pola ADIF `APP_FT710CONTROL_*` (stan wysyłki do Cloudlog, WRL, Club Log) mają starą nazwę – dzięki temu
skopiowane łączności nie są wysyłane ponownie.


# StacjaPogodowa – panel pogodowy dla czytników PocketBook

Aplikacja zamienia czytnik e-papieru PocketBook w stacjonarny panel pogodowy: duży zegar, aktualna pogoda, wykres trendu ciśnienia i prognoza na 24 godziny lub 5 dni. Dane pochodzą z [OpenWeatherMap](https://openweathermap.org/) (darmowy plan wystarcza). Ekran jest czarno-biały, czytelny w świetle dziennym i prawie nie pobiera prądu, gdy nic się na nim nie zmienia.

![Stacja pogodowa PocketBook 626](IMG_20261224_190117.jpg)

![Stacja pogodowa PocketBook 626](IMG_20261224_120315.jpg)

> **Status:** aplikacja została napisana i sprawdzona na **PocketBook 626** (oprogramowanie 5.x). Na innych modelach nie była testowana. Jeśli sprawdzisz ją na innym czytniku, daj znać w zgłoszeniu (Issue).

## Funkcje

- układ poziomy na całym ekranie,
- duży zegar z datą po polsku (według czasu ustawionego w czytniku),
- aktualna temperatura, maksimum i minimum z najbliższych 24 godzin oraz opis pogody,
- ikony pogody (słońce, księżyc, zachmurzenie, deszcz, burza, śnieg, mgła) w wersji dzień/noc,
- wilgotność, wiatr i ciśnienie z informacją o zmianie w ciągu ostatnich 3 godzin (np. „+3 / 3 h” = wzrost o 3 hPa w ciągu 3 godzin, strzałka pokazuje kierunek),
- **wykres ciśnienia z 24 godzin** (zbierany przez czytnik – patrz uwagi niżej),
- **prognoza na 24 godziny** (wykres temperatury, ikony, słupki opadów) oraz **prognoza na 5 dni**, przełączane przyciskami „24 h” / „5 dni”,
- odświeżanie zegara co minutę, aktualnej pogody co 10 minut (tak często aktualizuje dane OpenWeatherMap), prognozy co 30 minut,
- ikona baterii z błyskawicą podczas ładowania,
- ustawienia (miejscowość i klucz API) wpisywane na ekranie czytnika z klawiatury ekranowej, bez edytowania plików na komputerze.

## Wymagania

- czytnik PocketBook z oprogramowaniem serii 5.x (testowano: PocketBook 626),
- połączenie Wi-Fi,
- darmowy klucz API z OpenWeatherMap (opis poniżej).

## Instalacja

1. Pobierz plik **`StacjaPogodowa.pbi`** z zakładki [Releases](../../releases).
2. Podłącz czytnik kablem USB i skopiuj plik do pamięci czytnika (katalog z książkami).
3. Odłącz czytnik, wejdź do **Biblioteki** i dotknij pliku `StacjaPogodowa.pbi`. Zatwierdź instalację.
4. Po instalacji plik `.pbi` możesz usunąć z pamięci czytnika.
5. Uruchom aplikację z menu **Aplikacje → StacjaPogodowa**.

Jeśli instalacja z pliku `.pbi` się nie powiedzie, możesz skopiować plik `StacjaPogodowa.app` ręcznie do folderu `applications` w pamięci czytnika (utwórz go, jeśli nie istnieje) i zrestartować czytnik.

## Pierwsze uruchomienie

Przy pierwszym starcie aplikacja pokaże ekran **Ustawienia pogody**:

1. Dotknij pola **Miejscowość** i wpisz nazwę z kodem kraju po przecinku, np. `Warszawa,PL`.
2. Dotknij pola **Klucz API** i wpisz swój klucz z OpenWeatherMap.
3. Dotknij **Zapisz i pokaż pogodę**. Przy pierwszym połączeniu czytnik może poprosić o wybór sieci Wi-Fi.

### Jak zdobyć darmowy klucz API

1. Wejdź na stronę [openweathermap.org](https://openweathermap.org/) i załóż darmowe konto (**Sign Up**), potwierdź adres e-mail.
2. Po zalogowaniu wybierz z menu profilu **My API keys** (adres: <https://home.openweathermap.org/api_keys>).
3. Skopiuj klucz (32 znaki) i wpisz go w aplikacji.

Nowy klucz zaczyna działać zwykle po 1–2 godzinach. Wcześniej aplikacja może pokazywać komunikat o błędnym lub nieaktywnym kluczu.

## Obsługa

| Akcja | Efekt |
|---|---|
| Zębatka obok nazwy miejscowości | otwiera ustawienia (zmiana miejscowości lub klucza) |
| Przyciski „24 h” / „5 dni” | przełączają widok prognozy |
| Dotknięcie ekranu w innym miejscu lub klawisz OK | natychmiastowe odświeżenie danych |
| Klawisze lewo / prawo | obrót ekranu o 180° |
| Wstecz | wyjście z aplikacji (w ustawieniach: powrót) |

## Gdzie zapisywane są dane

Aplikacja nie zostawia plików w katalogu z książkami. Wszystko trafia do pamięci systemowej czytnika:

- `system/config/pogoda.cfg` – miejscowość, klucz API i opcje,
- `system/pogoda.hist` – historia pomiarów ciśnienia z ostatnich 24 godzin.

### Opcje zaawansowane

Plik `pogoda.cfg` ma prosty format `klucz=wartość`. Poza `apikey` i `miasto` można ustawić:

| Opcja | Znaczenie |
|---|---|
| `odswiez_min=N` | co ile minut pobierać aktualną pogodę (domyślnie 10; OpenWeatherMap aktualizuje dane co 10 minut, więc rzadziej nie ma sensu pytać częściej) |
| `obrot=1` lub `2` | kierunek obrotu ekranu poziomego |
| `przesun_x`, `przesun_y` | korekta przesunięcia obrazu w pikselach (z zawijaniem), jeśli na danym modelu obraz jest przesunięty |
| `diag=1` | ramka na brzegach ekranu i linia z parametrami – pomocne przy zgłaszaniu problemów |

Na części czytników folder `system` nie jest widoczny po podłączeniu USB. Do zwykłej pracy aplikacji nie jest to potrzebne.

## Uwagi

- **Wykres ciśnienia** budowany jest z własnych pomiarów czytnika (co ok. 10 minut), bo darmowe API nie udostępnia historii. Pierwsza linia pojawi się po ok. 30 minutach, a pełne 24 godziny po dobie.
- **Bateria:** zegar odświeża się co minutę, a na czas działania aplikacja wyłącza automatyczne usypianie czytnika, więc zużycie jest większe niż przy zwykłym czytaniu. Dane z internetu są pobierane rzadko (co 10 minut), a Wi-Fi pozostaje włączone, dzięki czemu połączenie nie jest wznawiane przy każdym pobraniu (oszczędność z wyłączania sieci między pobraniami jest niewielka). Do pracy ciągłej najlepiej zostawić czytnik na ładowarce (ikona baterii pokazuje wtedy błyskawicę). Po wyjściu z aplikacji usypianie wraca do normy.
- Dane są pobierane przez HTTP, a gdy to się nie uda, przez HTTPS (starsze oprogramowanie czytników może mieć problemy z nowoczesnym TLS).
- Darmowy plan OpenWeatherMap ma limit zapytań. Odświeżanie co 10 minut mieści się w nim z ogromnym zapasem.

## Rozwiązywanie problemów

| Objaw | Co zrobić |
|---|---|
| „Błędny lub jeszcze nieaktywny klucz API” | poczekaj 1–2 godziny po utworzeniu klucza, sprawdź jego poprawność w ustawieniach (zębatka lub przycisk „Ustawienia”) |
| „Nie znaleziono miejscowości” | wpisz nazwę z kodem kraju, np. `Gdansk,PL` (bez polskich znaków też zadziała) |
| „Brak połączenia Wi-Fi” / „Nie udało się pobrać danych” | sprawdź, czy czytnik ma zapisaną sieć Wi-Fi w zasięgu; aplikacja ponawia próbę po kilku minutach lub po dotknięciu ekranu |
| Brak wykresu ciśnienia | to normalne przez pierwsze ok. 30 minut po instalacji |
| Obraz przesunięty lub do góry nogami | klawisze lewo/prawo obracają ekran; przesunięcie można skorygować opcjami `przesun_x` / `przesun_y` |

## Odinstalowanie

Usuń plik `StacjaPogodowa.app` z folderu `applications` w pamięci czytnika. Opcjonalnie usuń też `system/config/pogoda.cfg` i `system/pogoda.hist`.

## Budowanie ze źródeł

Aplikacja jest napisana w C z użyciem biblioteki InkView z oficjalnego SDK PocketBooka.

```bash
git clone --depth 1 https://github.com/pocketbook-free/SDK_481
export SDK=$PWD/SDK_481
export PATH=$SDK/bin:$PATH

arm-obreey-linux-gnueabi-gcc -std=gnu99 -O2 -Wall -Wextra StacjaPogodowa.c \
  -o StacjaPogodowa.app \
  -I$SDK/arm-obreey-linux-gnueabi/sysroot/usr/local/include \
  -L$SDK/arm-obreey-linux-gnueabi/sysroot/usr/local/lib \
  -linkview -lpthread -lm -ldl
arm-obreey-linux-gnueabi-strip StacjaPogodowa.app
```

### Pakiet `.pbi`

Plik `.pbi` to zaszyfrowane archiwum ZIP (znane z forów społeczności hasło instalatora PocketBooka), zawierające skrypt instalacyjny i aplikację:

```bash
mkdir -p pkg/sinstall
cp StacjaPogodowa.app pkg/sinstall/
cat > pkg/_scriptInstall <<'EOF'
packageName=StacjaPogodowa
packageVersion=1.0.0
destDir=/mnt/ext1/applications
destAction=install
EOF
cd pkg
zip -r -P '>nD4Ar0CNc(#Gl/87A8q' ../StacjaPogodowa.pbi _scriptInstall sinstall
```

## Zastrzeżenia

Projekt jest niezależny i nie jest powiązany z firmami PocketBook (Obreey) ani OpenWeatherMap. Korzystanie z danych pogodowych podlega [warunkom OpenWeatherMap](https://openweathermap.org/terms). Aplikacja jest udostępniana bez żadnej gwarancji; instalujesz ją na własną odpowiedzialność.




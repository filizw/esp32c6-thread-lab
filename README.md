# Konfiguracja i badanie sieci Thread – ESP32-C6

## 1. Cel ćwiczenia

Utworzenie sieci Thread i sprawdzenie jej działania w czterech sytuacjach: dołączanie nowego urządzenia, odczyt danych z czujnika, utrata bezpośredniego łącza oraz utrata lidera sieci.

Grupy B i C obsługują po jednej płytce ESP32-C6. Płytka A, obsługiwana przez prowadzącego, jest dodatkowym węzłem sieci. Wszystkie zadania wykonywane są za pomocą OpenThread CLI, bez modyfikowania kodu programu.

## 2. Przygotowanie stanowiska

### 2.1. Uruchomienie ESP-IDF

**B i C:** otworzyć w VS Code otrzymany katalog projektu, zawierający `CMakeLists.txt` i `sdkconfig`. W palecie poleceń (`Ctrl+Shift+P`) wybrać `ESP-IDF: Open ESP-IDF Terminal`.

W zwykłym terminalu PowerShell można załadować środowisko poleceniem (dostosować ścieżkę do lokalnej instalacji):

```powershell
& "C:\esp\v6.1.1\esp-idf\export.ps1"
```

Sprawdzić wersję ESP-IDF:

```powershell
python "$env:IDF_PATH/tools/idf.py" --version
```

Projekt skonfigurowano dla ESP32-C6 i ESP-IDF 6.1.1. Nie wykonywać `idf.py set-target` ani nie zmieniać ustawień w `menuconfig`. Po otwarciu nowego terminala PowerShell ponownie załadować środowisko.

### 2.2. Wgranie programu

**B i C:** podłączyć płytki przewodami USB z transmisją danych. Ustalić numer portu COM:

```powershell
python -m serial.tools.list_ports -v
```

W poniższych poleceniach zastąpić `COMx` numerem portu własnej płytki, np. `COM6`. Wybrać jeden sposób wgrania programu, zgodnie z udostępnionymi plikami.

**Kompilacja projektu:** w katalogu projektu wykonać:

```powershell
idf.py -p COMx flash monitor
```

Polecenie kompiluje projekt, wgrywa program i uruchamia monitor. Pierwsza kompilacja może pobrać dodatkowe zależności.

Monitor zamyka się skrótem `Ctrl+]`. Aby później otworzyć sam monitor, bez ponownego wgrywania i restartowania płytki, wykonać:

```powershell
idf.py -p COMx monitor --no-reset
```

**Gotowy firmware (jeżeli udostępniono pakiet binarny):** w terminalu ESP-IDF przejść do katalogu pakietu zawierającego `flash_args` oraz wskazane w nim pliki binarne:

```powershell
python -m esptool --chip esp32c6 -p COMx -b 460800 --before default-reset --after hard-reset write-flash '@flash_args'
python -m serial.tools.miniterm COMx 115200 --eol CR
```

Terminal zamyka się skrótem `Ctrl+]`. Przy kolejnym połączeniu wystarczy drugie polecenie.

Jeżeli port jest zajęty, zamknąć inne monitory lub terminale korzystające z tego samego portu.

### 2.3. Przygotowanie OpenThread

**B i C:** w konsoli płytki usunąć ustawienia sieciowe pozostałe po poprzednich ćwiczeniach:

```text
ot factoryreset
```

Polecenie usuwa konfigurację OpenThread i restartuje urządzenie, ale nie usuwa programu. Po restarcie i pojawieniu się konsoli `esp32c6>` wykonać:

```text
ot state
ot mode
ot routereligible
ot routerselectionjitter 5
ot networkidtimeout 120
```

Pierwsze trzy polecenia powinny zwrócić odpowiednio `disabled`, `rdn` i `Enabled`. Skrócony `routerselectionjitter` przyspiesza automatyczny awans do roli routera. Jest to ustawienie demonstracyjne, nieprzeznaczone do normalnej eksploatacji sieci Thread.

**A (prowadzący):** przygotować płytkę z tym samym programem, wykonać `ot factoryreset`, a po restarcie ustawić `ot routerselectionjitter 5` oraz `ot networkidtimeout 120`.

> Polecenia `ot ...` wpisywać pojedynczo w konsoli płytki, nie w PowerShellu. Przed kolejnym poleceniem poczekać na zakończenie poprzedniego, w tym na wynik operacji asynchronicznej (np. `Join success`). Argumenty w nawiasach ostrych, np. `<IP_C>`, zastąpić odczytanymi wartościami, bez nawiasów. Jeżeli konsola nie jest widoczna, po zakończeniu rozruchu nacisnąć Enter. W razie `Unrecognized command` bezpośrednio po restarcie ponowić polecenie po uzyskaniu gotowości konsoli.

## 3. Zadania podstawowe

### Zadanie 1. Bezpieczne dołączanie urządzeń do sieci

B tworzy sieć, a C uzyskuje do niej dostęp przez commissioning, bez ręcznego przekazywania klucza sieciowego. Sprawdzić, czy urządzenie może dołączyć, znając jedynie nazwę sieci i niepoprawne hasło dołączania.

**Krok 1 — utworzenie sieci**

**B:** utworzyć Operational Dataset (zestaw parametrów sieci) i uruchomić Thread:

```text
ot dataset init new
ot dataset networkname ThreadLab
ot dataset channel 15
ot dataset commit active
ot ifconfig up
ot thread start
ot state
```

Powtarzać `ot state` do uzyskania roli `leader`.

**C, równolegle:** odczytać identyfikator fabryczny EUI-64, przekazać go grupie B i podnieść interfejs. Nie uruchamiać jeszcze Thread.

```text
ot eui64
ot ifconfig up
```

**A:** przekazać grupie B własny identyfikator EUI-64 (`ot eui64`).

**Krok 2 — autoryzacja urządzeń**

**B:** uruchomić Commissionera:

```text
ot commissioner start
ot commissioner state
```

Po uzyskaniu stanu `active` zarejestrować płytki C i A:

```text
ot commissioner joiner add <EUI64_C> LAB123 300
ot commissioner joiner add <EUI64_A> LAB456 300
```

Ostatni argument określa ważność wpisu w sekundach. W razie wygaśnięcia ponownie wykonać odpowiednie polecenie.

**C:** przeprowadzić próbę z błędnym hasłem:

```text
ot joiner start BAD123
```

Po `Join failed [Security]` sprawdzić, czy Joiner wrócił do stanu `Idle`:

```text
ot joiner state
```

Następnie użyć właściwego hasła:

```text
ot joiner start LAB123
```

Dopiero po `Join success` uruchomić Thread:

```text
ot thread start
ot state
```

C może początkowo uzyskać rolę `child`, a następnie `router`. Obie wystarczają do komunikacji aplikacyjnej.

**A, równolegle:** dołączyć do sieci:

```text
ot ifconfig up
ot joiner start LAB456
```

Po `Join success` wykonać:

```text
ot thread start
ot state
ot partitionid
ot rloc16
```

Przekazać grupom aktualny Partition ID i RLOC16. Pozostawić płytkę aktywną.

**Krok 3 — sprawdzenie łączności**

**B i C:** porównać identyfikatory partycji obu płytek oraz A:

```text
ot partitionid
```

Wszystkie powinny być jednakowe. Po zakończeniu dołączania C i A grupa **B** zatrzymuje Commissionera:

```text
ot commissioner stop
```

**B i C:** odczytać adresy ML-EID i wymienić je między grupami. Sprawdzić również identyfikatory RLOC16 i sąsiadów:

```text
ot ipaddr mleid
ot rloc16
ot neighbor table
```

ML-EID służy do komunikacji z urządzeniem w sieci Thread, natomiast RLOC16 zależy od jego położenia w topologii. Jeżeli C jest nadal w roli `child`, informacje o rodzicu uzyskać przez `ot parent`.

**B:**

```text
ot ping <IP_C> 32 3 0.5
```

**C, równolegle:**

```text
ot ping <IP_B> 32 3 0.5
```

Sprawdzić, czy obie płytki otrzymują po trzy odpowiedzi mimo zatrzymania Commissionera.

> W razie nieudanej próby z poprawnym hasłem sprawdzić EUI-64, stan Commissionera (`active`), stan Joinera (`Idle` przed ponowieniem) i ważność wpisu. Przy braku odpowiedzi na ping sprawdzić role, Partition ID i użyte adresy ML-EID.

### Zadanie 2. Czujnik temperatury – CoAP

B symuluje czujnik temperatury, a C jego odbiornik. Sprawdzić, czy odbiornik może otrzymywać nowe wartości bez ciągłego wysyłania zapytań.

**Krok 1 — odczyt zasobu**

**B:** uruchomić serwer i udostępnić zasób `temperature`:

```text
ot coap start
ot coap resource temperature
ot coap set 23.5
```

**C:** uruchomić klienta i odczytać zasób:

```text
ot coap start
ot coap get <IP_B> temperature con
```

Odpowiedź zawiera ładunek w formacie HEX: `32332e35` oznacza `23.5`. Argument `con` oznacza wiadomość typu Confirmable, wymagającą potwierdzenia.

**Krok 2 — automatyczne powiadomienia**

**C:** zasubskrybować zmiany temperatury:

```text
ot coap observe <IP_B> temperature con
```

**B:** po zarejestrowaniu subskrypcji zmienić temperaturę:

```text
ot coap set 24.0
```

**C:** sprawdzić odbiór powiadomienia (`OBS=`, ładunek `32342e30`). Po potwierdzeniu przez C grupa **B** zmienia wartość ponownie:

```text
ot coap set 25.2
```

**C:** sprawdzić kolejną aktualizację (`32352e32`). Nie wykonywać dodatkowych żądań GET.

**Krok 3 — zakończenie subskrypcji**

**C:**

```text
ot coap cancel
```

**B:** po komunikacie `Removed subscriber` ustawić nową temperaturę:

```text
ot coap set 26.1
```

**C:** sprawdzić, czy automatyczne powiadomienia ustały, a następnie samodzielnie odczytać aktualną wartość:

```text
ot coap get <IP_B> temperature con
```

Oczekiwany ładunek: `32362e31` (26.1). Brak powiadomienia po anulowaniu subskrypcji i poprawny GET potwierdzają różnicę między odczytem a obserwowaniem zasobu.

**B i C:**

```text
ot coap stop
```

### Zadanie 3. Routing wieloskokowy – utrata bezpośredniego łącza

Sprawdzić, czy B i C mogą nadal wymieniać pakiety, gdy ich bezpośrednie łącze zostanie zablokowane. Płytka A pełni funkcję routera pośredniczącego.

```text
Przed zmianą        Po zablokowaniu łącza

 B ------- C           B ---x--- C
  \       /             \       /
   \     /               \     /
      A                     A
```

**Krok 1 — sprawdzenie topologii**

**B i C:**

```text
ot state
ot partitionid
ot extaddr
ot rloc16
ot router table
```

Wymienić adresy `extaddr`. W tablicy routerów odnaleźć A na podstawie jej aktualnego RLOC16 i odczytać jej Router ID (kolumna `ID`). W razie potrzeby poprosić A o ponowny odczyt RLOC16 i roli.

Przed włączeniem filtrów wszystkie trzy płytki muszą należeć do jednej partycji i pełnić role `leader` lub `router`. Tablice B i C powinny pokazywać `Link = 1` dla pozostałych routerów. Jeżeli C lub A nadal jest w roli `child`, zaczekać na awans. W razie potrzeby można na tym urządzeniu wykonać `ot state router` i sprawdzić wynik (wymuszenie roli na potrzeby demonstracji).

**B i C:** wykonać ping do partnera:

```text
ot ping <IP_PARTNERA> 32 3 0.5
```

**Krok 2 — zablokowanie bezpośredniego łącza B–C**

**B:** zablokować ramki odbierane bezpośrednio od C:

```text
ot macfilter addr add <EXTADDR_C>
ot macfilter addr denylist
```

**C:** wykonać analogiczną operację dla B:

```text
ot macfilter addr add <EXTADDR_B>
ot macfilter addr denylist
```

Używać adresów z `ot extaddr`, nie identyfikatorów `eui64`. Na A nie włączać filtrów.

**Krok 3 — sprawdzenie nowej trasy**

**B i C:** odczytać i obserwować tablicę routingu:

```text
ot router table
```

Dla wpisu dotyczącego partnera oczekiwać `Link = 0` i `Next Hop` wskazującego Router ID płytki A. Aktualizacja tablic może nastąpić z opóźnieniem. Po zmianie trasy ponownie wykonać ping w obu kierunkach:

```text
ot ping <IP_PARTNERA> 32 3 0.5
```

Odpowiedzi na ping i następny skok przez A potwierdzają routing wieloskokowy mimo zablokowania bezpośredniego łącza.

**Krok 4 — przywrócenie pierwotnej topologii**

**B i C:** niezależnie od wyniku wyłączyć i wyczyścić filtry:

```text
ot macfilter addr disable
ot macfilter addr clear
ot router table
```

Po odtworzeniu bezpośredniego łącza B–C ponownie sprawdzić ping do partnera.

> Jeżeli początkowa topologia nie spełnia warunków, nie włączać filtrów. Jeżeli po ich włączeniu tablice nie wskazują trasy przez A, zgłosić problem prowadzącemu, usunąć filtry i przejść do zadania 4 po przywróceniu komunikacji B–C. Sam brak odpowiedzi na ping nie potwierdza routingu wieloskokowego.

### Zadanie 4. Samoorganizacja sieci – utrata lidera

Sprawdzić, czy sieć Thread potrafi samodzielnie wybrać nowego lidera, zachować lub odzyskać łączność z urządzeniem końcowym A, a następnie przyjąć poprzedniego lidera bez ponownego commissioningu.

**Krok 1 — przygotowanie topologii**

**A:** po zdjęciu filtrów w zadaniu 3 wyłączyć możliwość pełnienia roli routera:

```text
ot routereligible disable
ot routereligible
ot state
```

Poczekać na rolę `child`. Nie zmieniać trybu `rdn`. Odczytać adres ML-EID, partycję i rodzica; przekazać adres grupom B i C:

```text
ot ipaddr mleid
ot partitionid
ot parent
```

**B i C:** ustalić, która płytka jest liderem, a która routerem:

```text
ot state
ot partitionid
ot leaderdata
```

Wszystkie trzy płytki muszą należeć do jednej partycji. Jeżeli B lub C nadal jest w roli `child`, zaczekać na awans lub wykonać `ot state router` przed rozpoczęciem próby. Sprawdzić łączność z A:

```text
ot ping <IP_A> 32 3 0.5
```

Dalsze polecenia wykonać zgodnie z aktualnymi rolami, niezależnie od oznaczeń B i C.

**Krok 2 — zatrzymanie lidera**

**Router, który pozostanie aktywny:** skrócić lokalny czas wykrywania utraty lidera na potrzeby demonstracji:

```text
ot networkidtimeout 15
```

**Lider:** zatrzymać Thread, pozostawiając płytkę podłączoną do USB:

```text
ot thread stop
ot ifconfig down
```

A pozostaje aktywna jako urządzenie końcowe.

**Krok 3 — automatyczny wybór nowego lidera**

**Pozostały router:** powtarzać odczyt roli:

```text
ot state
```

Po uzyskaniu `leader` wykonać:

```text
ot partitionid
ot leaderdata
ot networkidtimeout 120
```

Porównać Partition ID oraz Leader Router ID z wartościami sprzed zatrzymania. Oczekiwana jest automatyczna zmiana lidera i utworzenie nowej partycji. Nie wymuszać roli lidera poleceniem `ot state leader`.

**A:** sprawdzić stan, partycję i rodzica:

```text
ot state
ot partitionid
ot parent
```

**Nowy lider:** jeszcze przed powrotem poprzedniego lidera sprawdzić łączność z A:

```text
ot ping <IP_A> 32 3 0.5
```

Jeżeli A była dzieckiem zatrzymanej płytki, może potrzebować czasu na znalezienie nowego rodzica. W razie braku odpowiedzi ponowić próbę po uzyskaniu przez A wspólnego Partition ID. Jeżeli łączność nie wróci, sprawdzić ją ponownie po powrocie poprzedniego lidera.

**Krok 4 — powrót poprzedniego lidera**

**Zatrzymana płytka:** uruchomić Thread z zapisaną konfiguracją:

```text
ot ifconfig up
ot thread start
ot state
ot partitionid
ot ipaddr mleid
```

**B i C:** po uzyskaniu wspólnego Partition ID ponownie odczytać i wymienić adresy ML-EID. Sprawdzić łączność z partnerem i A:

```text
ot ping <IP_PARTNERA> 32 3 0.5
ot ping <IP_A> 32 3 0.5
```

Sprawdzić, czy sieć odzyskała łączność bez tworzenia nowego datasetu i ponownego uwierzytelniania urządzeń.

**Krok 5 — przywrócenie ustawień**

**B i C:**

```text
ot networkidtimeout 120
ot routerselectionjitter 120
```

**A:**

```text
ot networkidtimeout 120
ot routerselectionjitter 120
ot routereligible enable
```

W przypadku przerwania próby również przywrócić timery i uruchomić zatrzymany węzeł.

## 4. Zadania dodatkowe

Zadania można wykonywać niezależnie po ukończeniu części podstawowej. B i C powinny pracować w jednej partycji, bez aktywnych filtrów MAC. Po restarcie lub zmianie topologii sprawdzić bieżące adresy ML-EID.

### 4.1. UDP unicast i multicast – wiadomości grupowe

**B i C:** otworzyć gniazda UDP i rozpocząć nasłuch:

```text
ot udp open
ot udp bind :: 1234
```

**B:** wysłać wiadomość do C oraz do grupy wszystkich węzłów o zasięgu mesh-local:

```text
ot udp send <IP_C> 1234 Unicast
ot udp send ff03::1 1234 Multicast
```

**C:** sprawdzić odbiór obu wiadomości i zasubskrybować własny adres grupowy:

```text
ot ipmaddr add ff13::1234
ot ipmaddr
```

**B:** wysłać wiadomość do tej grupy:

```text
ot udp send ff13::1234 1234 Do-grupy
```

**C:** po otrzymaniu wiadomości usunąć subskrypcję:

```text
ot ipmaddr del ff13::1234
```

**B:** ponownie wysłać wiadomość grupową oraz kontrolny unicast:

```text
ot udp send ff13::1234 1234 Bez-subskrypcji
ot udp send <IP_C> 1234 Kontrola-unicast
```

**C:** sprawdzić, czy po wypisaniu z grupy dostarczono wyłącznie `Kontrola-unicast`. **B i C:** zamknąć gniazda:

```text
ot udp close
```

### 4.2. Zdalna diagnostyka

**B i C:** odczytać przez sieć rozszerzony MAC, RLOC16, tryb pracy i liczniki MAC partnera:

```text
ot networkdiagnostic get <IP_PARTNERA> 0 1 2 9
```

Poczekać na `Done`. Porównać otrzymane identyfikatory z wartościami odczytanymi lokalnie na płytce partnera:

```text
ot extaddr
ot rloc16
```

### 4.3. Fragmentacja 6LoWPAN

**B:** porównać transmisję małych i dużych pakietów do C. **C:** może następnie powtórzyć próbę w przeciwnym kierunku.

```text
ot counters mac reset
ot ping <IP_PARTNERA> 32 10 1
ot counters mac
ot counters mac reset
ot ping <IP_PARTNERA> 1024 10 1
ot counters mac
```

Porównać liczbę odpowiedzi, średni RTT i `TxData`. Większe pakiety wymagają większej liczby ramek IEEE 802.15.4 (maksymalny rozmiar standardowej ramki to 127 bajtów). `TxData` obejmuje także ruch utrzymaniowy i nie podaje dokładnej liczby fragmentów jednego pakietu.

### 4.4. CoAP PUT i POST – zachowanie serwera demonstracyjnego

**B:**

```text
ot coap start
ot coap resource status
ot coap set OFF
```

**C:** kolejno wysłać żądania, oczekując na odpowiedź po każdym:

```text
ot coap start
ot coap get <IP_B> status con
ot coap put <IP_B> status con ON
ot coap get <IP_B> status con
ot coap post <IP_B> status con ON
ot coap get <IP_B> status con
```

Czy potwierdzenie PUT lub POST oznacza, że wartość zasobu rzeczywiście się zmieniła? W demonstracyjnym serwerze CLI oba żądania są odbierane i potwierdzane, ale GET nadal zwraca `4f4646` (OFF).

**B:** zmienić wartość lokalnie:

```text
ot coap set ON
```

**C:** ponowić GET i sprawdzić odczyt `4f4e` (ON). **B i C:**

```text
ot coap stop
```

## 5. Dokumentacja

- [OpenThread CLI – polecenia](https://openthread.io/reference/cli/commands)
- [OpenThread CLI – CoAP](https://openthread.io/reference/cli/concepts/coap)
- [ESP-IDF – uruchamianie projektu na ESP32-C6 w systemie Windows](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c6/get-started/windows-start-project.html)

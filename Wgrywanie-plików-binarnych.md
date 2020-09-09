1. Pobierz paczkę zip [microradio-binaries-1.0.0.zip](https://github.com/jaenek/microradio/releases/download/1.0.0/microradio-binaries-1.0.0.zip).
2. Rozpakuj zip.
3. Jeśli nie posiadasz Pythona to zainstaluj go z instalatora `python-3.8.5-webinstall.exe`.
>***WAŻNE*** Przy instalacji zaznacz, że chcesz wprowadzić zmienną środowiskową.
4. Przejdź do folderu, w którym znajdują się rozpakowane pliki i trzymając lewy shift kliknij prawy przycisk myszki.
5. Wybierz `Otwórz linie komend tutaj`.
6. Sprawdź pod jakim portem znajduje się esp.
6. Wpisz w linię komend:
 - `pip install esptool`
 - `esptool.py --chip esp8266 --port <port> --baud 115200 write_flash 0x000000 program.bin`
 - `esptool.py --chip esp8266 --port <port> --baud 115200 write_flash 0x200000 data.bin`
7. Po chwili powinna pojawić się sieć `Microradio`.
8. Połącz się z nią używając hasła `microradio123`.
9. Po połączeniu i wpisaniu SSID i Hasła twojego WiFi **zrestartuj urządzenie**.
10. Tym razem powinna pojawić się sieć `Microradio - <adres ip>`. Możesz wpisać ten adres w przeglądarkę i zarządzać radiem.

Miłego słuchania!
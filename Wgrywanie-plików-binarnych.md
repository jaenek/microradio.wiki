1. Pobierz paczkę zip [microradio-binaries-1.0.0.zip](https://github.com/jaenek/microradio/releases/download/1.0.0/microradio-binaries-1.0.0.zip).
2. Rozpakuj zip.
3. Jeśli nie posiadasz Pythona to zainstaluj go z instalatora `python-3.8.5-webinstall.exe`.
>***WAŻNE*** Przy instalacji zaznacz, że chcesz wprowadzić zmienną środowiskową.
4. Przejdź do folderu, w którym znajdują się rozpakowane pliki i trzymając lewy shift kliknij prawy przycisk myszki.
5. Wybierz `Otwórz linie komend tutaj`.
6. Sprawdź pod jakim portem znajduje się esp w menedżerze urządzeń.
7. Wpisz w linię komend zastępując `<port>` portem twojego esp:
 - `pip install esptool`
 - `esptool.py --chip esp8266 --port <port> --baud 115200 write_flash 0x000000 program.bin`
 - `esptool.py --chip esp8266 --port <port> --baud 115200 write_flash 0x200000 data.bin`
8. Po chwili powinna pojawić się sieć `Microradio`.
9. Połącz się z nią używając hasła `microradio123`.
10. Po połączeniu i wpisaniu SSID i Hasła twojego WiFi **zrestartuj urządzenie**.
> Kroki 9. i 10. trzeba wykonać gdy chcesz zmienić sieć WiFi.
11. Tym razem powinna pojawić się sieć `Microradio - <adres ip>`. Możesz wpisać ten adres w przeglądarkę aby zarządzać radiem.

Miłego słuchania!
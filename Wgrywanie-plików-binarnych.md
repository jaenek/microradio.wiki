1. Pobierz paczkę zip [microradio-binaries-1.1.0.zip](https://github.com/jaenek/microradio/releases/download/1.1.0/microradio-binaries-1.1.0.zip).
2. Rozpakuj zip.
3. Jeśli nie posiadasz Pythona to zainstaluj go z instalatora `python-3.8.6rc1-webinstall.exe` załączonego w paczce.
>***WAŻNE*** Przy instalacji zaznacz `Add python-3.8 to PATH`.
4. Przejdź do folderu, w którym znajdują się rozpakowane pliki i trzymając lewy shift kliknij prawy przycisk myszki.
5. Wybierz `Otwórz tutaj okno programu PowerShell` lub `Otwórz okno polecenia tutaj`.
6. Podłącz esp i sprawdź pod jakim portem się znajduje w menedżerze urządzeń.
7. Wpisz w linię komend zastępując `<port>` portem twojego esp:
 - `pip install esptool`
 - `esptool.py --chip esp8266 --port <port> --baud 115200 write_flash 0x000000 program.bin`
 - `esptool.py --chip esp8266 --port <port> --baud 115200 write_flash 0x200000 data.bin`
8. Po chwili powinna pojawić się sieć `Microradio`.
9. Połącz się z nią używając hasła `microradio123`.
10. Po połączeniu z siecią wpisz w przeglądarkę adres ip `192.168.4.1` i wprowadź SSID i Hasło twojego WiFi, a następnie **zrestartuj urządzenie**.
> Kroki 9. i 10. trzeba wykonać gdy chcesz zmienić sieć WiFi.
11. Tym razem powinna pojawić się sieć `Microradio - <adres ip>`. Możesz wpisać ten adres w przeglądarkę aby zarządzać radiem.

Miłego słuchania!
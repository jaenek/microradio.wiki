1. Pobierz paczkę zip [microradio-binaries-1.0.0.zip](https://github.com/jaenek/microradio/releases/download/1.0.0/microradio-binaries-1.0.0.zip).
2. Rozpakuj zip.
3. Jeśli nie posiadasz Pythona to zainstaluj go z instalatora `python-3.8.5-webinstall.exe`.
4. Przejdź do folderu, w którym znajdują się rozpakowane pliki i trzymając lewy shift kliknij prawy przycisk myszki.
5. Wybierz `Otwórz linie komend tutaj`.
6. Wpisz w linię komend 
```
esptool.py --chip esp8266 --port /dev/ttyUSB0 --baud 115200 write_flash 0x200000 program.bin
```
a następnie
```
esptool.py --chip esp8266 --port /dev/ttyUSB0 --baud 115200 write_flash 0x200000 image.bin
```
.
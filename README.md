# kW panel with ESP8266, MAX7219 LED matrix and Home Assistant

[![kW panel with ESP8266, MAX7219 LED matrix and Home Assistant](images/cover.png)](https://www.emgi.it/en/2027/01/01/kw-panel-esp8266-max7219-led-matrix-home-assistant/)

A wall or table panel that shows the power your home is using, in watts, on an 8×32 LED matrix, read live from **Home Assistant** over MQTT. A blinking **arrow** and then a **buzzer** warn you before the meter trips. Thresholds, brightness and night hours are set from its own **web page**, with MQTT Discovery and OTA updates.

## 📖 [Read the full article on eMGi.it](https://www.emgi.it/en/2027/01/01/kw-panel-esp8266-max7219-led-matrix-home-assistant/)

Parts list, costs, 3D printed case, assembly guide and settings are all there, in one complete download.

## 📦 Download the electronics

**[kw-panel-max7219-electronics.zip](https://github.com/snckwf/kw-panel-esp8266-max7219-home-assistant/raw/main/kw-panel-max7219-electronics.zip)** (0.9 MB): the Arduino sketch, the Home Assistant automation, the diagrams, the wiring guide and the small board guide (PDF).

**Hardware:** Wemos D1 mini (ESP8266), 8×32 LED matrix with 4 MAX7219, 74AHCT125N, passive buzzer, BC337, 1N4148, 1 kΩ resistor, 470 µF capacitor, panel DC jack (8 mm hole), 5 V 2 A power supply.

⚠️ Never connect the D1 mini to the PC while the 5 V supply is plugged in. Only use a 5 V supply: 9 or 12 V ones can have the same plug and will burn the board.

Last modified: 02/01/2027

## License

Code: [MIT](LICENSE) · guides, diagrams and images: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

[eMGi.it](https://www.emgi.it/en/)
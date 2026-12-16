# ESP32 Web Tool (أداة ESP32 من المتصفح)

Static page: connect to an ESP32 over USB from Chrome/Edge (Web Serial), read and type in the serial console, run chip id / flash id / MAC / erase, and flash a .bin. Everything runs in your browser; nothing is sent to a server. Uses [esptool-js](https://github.com/espressif/esptool-js) (Apache-2.0, bundled as `esptool.js`).

Needs Chrome or Edge on a computer. Web Serial does not work on phones, Safari or Firefox.

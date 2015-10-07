### Systems
foneOS was originally developed for Intel Edison, but, with the right compiler, should run on most things (C++11 support is required). If you're using actual hardware (anything but the SDL simulator) you will probably want to use something supported by the [MRAA library](http://iotdk.intel.com/docs/master/mraa/index.html) (see that link, scroll down to "Supported hardware"). 

Note that foneOS hasn't (yet) been tested on any platforms apart from the Edison, Windows, Ubuntu, and Mac OS X.

### Displays
| Name | Manufacturer | On computer | On device | Part of core? | Breakout used
|---|---|---|---|---|---|
| SDL-powered display | N/A | Yes| No | Yes | N/A
| ST7781R | Sitronix | No | Yes | Yes | [SeeedStudio 2.8" TFT Touch Display v1](http://www.seeedstudio.com/depot/28-TFT-Touch-Shield-p-864.html) |
| ILI9341 | ILITEK | No | Yes | Yes | [2.8" TFT Touch Shield for Arduino w/Capacitive Touch](https://www.adafruit.com/products/1947) |

### Touch inputs
| Name | Manufacturer | On computer | On device | Part of core? | Breakout used
|---|---|---|---|---|---|
| SDL-powered display | N/A | Yes| No | Yes | N/A
| Generic 4-wire resistive | N/A | No | Yes | Yes | [SeeedStudio 2.8" TFT Touch Display v1](http://www.seeedstudio.com/depot/28-TFT-Touch-Shield-p-864.html) |
| FT6206 | FocalTech | No | Yes | Yes | [2.8" TFT Touch Shield for Arduino w/Capacitive Touch](https://www.adafruit.com/products/1947) |

### Modems
| Name | Manufacturer | On computer | On device | Part of core? | Breakout used
|---|---|---|---|---|---|
| Fake modem | N/A | Yes | Yes | Yes | N/A |
| SIM800 | SIMCom | No | Yes | Yes | [Adafruit FONA 800 uFL v1](http://www.adafruit.com/product/1946) |
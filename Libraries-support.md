# Background
Due to different timings and features, not all hardware related libraries work out-of-the-box.

Some already got fixes, which need to get their way into release versions. Some don't ;)

If you want to get a library listed, know the working state, or even already submitted PRs and have a working version, please open an issue and we'll update the page.

# Libraries

| Name            | Device | Interface | Known working         | Alternative     | Description/Information |
| --------------- | ---------------   | ---------------   | ---------------       | --------------- | --------------- |
| [Adafruit GFX](https://github.com/adafruit/Adafruit-GFX-Library) | ST7735 LCD | SPI | ⭕ : 1.9.0 | ✅ https://github.com/jayzakk/Adafruit-GFX-Library/tree/lgt8-support | [PR submitted](https://github.com/adafruit/Adafruit-GFX-Library/pull/313) |
| ADAFRUIT SSD1306 | OLED displays| I2C | ✅ 2.2.1 | | just works |
| Ethernet | W5500/W5100 | SPI | ❔ 2.0.0 | | checking soon |
| Ethernet2 | W5500 | SPI | ❔ 1.0.4 | | checking soon |
| [FastLED](https://github.com/FastLED/FastLED) | LED Stripes | Bit-Bang | ⭕ : 3.3.3 | ✅ https://github.com/jayzakk/FastLED/tree/lgt8f-support | [PR submitted](https://github.com/FastLED/FastLED/pull/1063) |
| [Light_WS2812](https://github.com/cpldcpu/light_ws2812) | LED Stripes<br/>ws2812 only | Bit-Bang | ✅ > 2.4 | | [PR by jg1uaa](https://github.com/cpldcpu/light_ws2812/pull/81) |
| TFT | ST7735 LCD | SPI | ✅ <br/>TFT 1.0.6<br/>GFX 1.5.18 | | TFT.h uses older Adafruit GFX code, with compatible SPIcode |





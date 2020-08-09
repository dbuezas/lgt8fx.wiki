# Background
Due to different timings and features, not all hardware related libraries work out-of-the-box.

Some already got fixes, which need to get their way into release versions. Some don't ;)

If you want to get a library listed, know the working state, or even already submitted PRs and have a working version, please open an issue and we'll update the page.

# Libraries

| Name            | Known working         | Alternative     | Description/Information |
| --------------- | ---------------       | --------------- | --------------- |
| [Adafruit GFX](https://github.com/adafruit/Adafruit-GFX-Library)<br/> SPI with ST7735 LCD| ⭕ : 1.9.0 | ✅ https://github.com/jayzakk/Adafruit-GFX-Library/tree/lgt8-support | [PR submitted](https://github.com/adafruit/Adafruit-GFX-Library/pull/313) |
| ADAFRUIT SSD1306<br/>I2C with OLED displays| ✅ 2.2.1 | | just works |
| Ethernet<br/>SPI with W5500/W5100 | ❔ 2.0.0 | | checking soon |
| Ethernet2<br/>SPI with W5500 | ❔ 1.0.4 | | checking soon |
| [FastLED](https://github.com/FastLED/FastLED) | ⭕ : 3.3.3 | ✅ https://github.com/jayzakk/FastLED/tree/lgt8f-support | [PR submitted](https://github.com/FastLED/FastLED/pull/1063) |
| TFT<br/> SPI with ST7735 LCD<br/>using TFT.h| ✅ <br/>TFT 1.0.6<br/>GFX 1.5.18 | | TFT.h uses older Adafruit GFX code, with compatible SPIcode |



# ESP32-MP3-Player
This is a MP3 Player made with ESP32.This has a 3.5mm jack and a decent sound quality.I think you should like this.This is v1.v2 is comming.It will add a 0.96 inch screen and push buttons.
# ESP32 MP3 Player

## Hardware Requirements

- ESP32 Development Board
- PCM5102 I2S DAC Module (with onboard 3.5mm jack)
- MicroSD Card Module
- MicroSD Card (formatted to FAT32 with `music.mp3` in root directory)

## Pin Mapping

### PCM5102 DAC Module to ESP32
| PCM5102 Pin | ESP32 Pin | Notes |
| :--- | :--- | :--- |
| **VCC / VIN** | 5V (or 3.3V) | Power Supply |
| **GND** | GND | Common Ground |
| **LCK / WS** | GPIO 25 | Word Select (LRCK) |
| **BCK** | GPIO 26 | Bit Clock |
| **DIN** | GPIO 22 | Data Input |
| **SCK** | GND | System Clock (Tie to GND if unused) |

*Note: Plug your headphones or AUX cable directly into the 3.5mm audio jack built onto the PCM5102 board.*

### MicroSD Card Module to ESP32 (SPI)
| SD Module Pin | ESP32 Pin |
| :--- | :--- |
| **VCC** | 5V / 3.3V |
| **GND** | GND |
| **CS** | GPIO 5 |
| **MOSI** | GPIO 23 |
| **SCK** | GPIO 18 |
| **MISO** | GPIO 19 |

## Required Libraries

- `ESP32-audioI2S`
- `SD`
- `FS`

## Code

```cpp
#include "Arduino.h"
#include "Audio.h"
#include "SD.h"
#include "FS.h"

#define SD_CS       5
#define I2S_LRC     25
#define I2S_BCLK    26
#define I2S_DOUT    22

Audio audio;

void setup() {
    Serial.begin(115200);

    if (!SD.begin(SD_CS)) {
        Serial.println("SD Card mount failed!");
        while (true);
    }

    audio.setPinout(I2S_BCLK, I2S_LRC, I2S_DOUT);
    audio.setVolume(15); // Volume level (0 to 21)
    audio.connecttoFS(SD, "/music.mp3");
}

void loop() {
    audio.loop();
}

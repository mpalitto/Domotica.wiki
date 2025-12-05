![ESP-WROOM-32 PINOUT](https://github.com/user-attachments/assets/c8d4466b-a302-4a3e-a62e-0d6b0280e1d4)
<!--img width="1665" height="800" alt="image" src="https://github.com/user-attachments/assets/c8d4466b-a302-4a3e-a62e-0d6b0280e1d4" /-->
<img width="220" height="220" alt="image" src="https://github.com/user-attachments/assets/a47171ca-e84a-4cf0-8ce1-b3920d1d8de0" />

```
CC1101          ESP32
──────          ─────
GND    ──────── GND
VCC    ──────── 3.3V
GDO0   ──────── GPIO 2   (or any free GPIO)
CSN    ──────── GPIO 5   ( SPI SS ) .............. Chip Select (active LOW) - enables SPI communication
SCK    ──────── GPIO 18  ( SPI SCK ) ............. SPI Clock - synchronizes data transfer
MOSI   ──────── GPIO 23  ( SPI MOSI ) ............ Master Out Slave In - data from ESP32 to CC1101
MISO   ──────── GPIO 19  ( SPI MISO ) ............ Master In Slave Out - data from CC1101 to ESP32
GDO2   ──────── GPIO 4   (or any free GPIO)
```

## Important Notes
**Voltage**: CC1101 is 3.3V only — never connect to 5V!

**GDO0/GDO2**: Optional but useful for:

Packet received interrupts

Carrier sense detection

Sync word detection

**Decoupling**: Add a 100nF capacitor between VCC and GND if your module lacks one
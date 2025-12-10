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

```
Double the data rate to reduce noise/jitter (they went from 1.66 to 3.32 kbps)
AGCTEST register (0x2A) allows reading AND writing the actual gain values
AGC_FREEZE = "10b" or "11b" to lock gain manually
Optimal settings for OOK: AGCCTRL2,1,0 = 0x04, 0x00, 0x92
FOC_LIMIT should be 0 for OOK
```
To look into: 
* [Cracking the Code of Kinetic RF Switches](https://oliver-hihn.de/blog/1743491646169-kinetic-switch-hack/)
* [brave search: cc1101 self powerd kinetc button](https://search.brave.com/search?q=cc1101+self+powerd+kinetc+button&summary=1&conversation=6613ca2e59a1e4ad339a67)
* [Universal Radio Hacker - YouTube video](https://youtu.be/kuubkTDAxwA?si=0J9csAm_uQS-lRsh) Using RTL-SDR for signal visualization and decoding
* [Docker official URH image](https://hub.docker.com/r/jopohl/urh/)
```
short pulse = [H]33us + [L]99us
long  pulse = [H]99us + [L]33us
bit lenght  = 133 us
frame start: [H]33us + [L]1.03ms

Considering:
short pulse = logic 1
long  pulse = logic 0

Button 1
1010 1011 0110 1110 1101 1110

Button 2
1100 1100 1111 1111 0000 1110
```

From the 
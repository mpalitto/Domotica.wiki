

### RF Universal Transeceive Module Serial Protocol
![image](https://github.com/mpalitto/Domotica/assets/7433768/3ffc4973-b531-4b4c-85fc-a2762973984b)

### Ricezione di codici 433 MHz

Ricevendo e decodificando correttamente il codice da parte di EFM8 invia il seguente comando a ESP8285

0xAA 0xA4 Tsync Tlow Thigh 24bit data 0x55

e viene segnalato all'utente da un breve lampeggio del LED rosso.

L'ESP dovrebbe rispondere con un comando che conferma la ricezione dell'informazione

0xAA 0xA0 0x55

### Trasmissione di codici 433 MHz

Le richieste ESP inviano il codice 433 MHz con il comando

0xAA 0xA5 Tsync Tlow Thigh 24bit data 0x55

EFM8 dovrebbe confermare la ricezione e l'esecuzione del comando

0xAA 0xA0 0x55

#### reference [sONOFF FR Bridge - EFM8](http://100-x-arduino.blogspot.com/2018/03/sonoff-rf-bridge-powraca-test-stress.html)
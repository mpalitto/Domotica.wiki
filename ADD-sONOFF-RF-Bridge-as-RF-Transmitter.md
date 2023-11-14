# TRASFORMAZIONE del sONOFF Bridge in un RF-Gateway
L'idea e' quella di riprogrammare l'ESP8285 per creare un ponte tra WiFi e RF

WiFi --> sONOFF-RF-Bridge --> RF

che piu' in dettaglio

WiFi --> | ESP8285 --> UART --> EFM8 | --> RF

## OPEN BOX
![image](https://github.com/mpalitto/Domotica/assets/7433768/6519cc2b-84bf-4940-abf1-9a93a55413bd)

## Diagram
![image](https://github.com/mpalitto/Domotica/assets/7433768/a24a77d6-09f9-49ee-91bb-de9723d131b8)

NOTA: La comunicazione tra ESP8285 e EFM8 Avviene mediante porta UART @ 19200 bit/s 8-N-1

Vedi sotto per i codici che vengono trasmessi e ricevuti

Reference: [sONOFF RF Bridge WIKI](https://wiki.iteadstudio.com/Sonoff_RF_Bridge_433)

## How it works
![image](https://github.com/mpalitto/Domotica/assets/7433768/bb37a57e-bc4c-48ff-8fb9-b91988b8be05)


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
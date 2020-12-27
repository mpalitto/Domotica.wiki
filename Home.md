# DOMOTICA Release 2
This is a TRANSFORMATION project as VERSION 1 has been running for about 2 years now....
This will be Release 2.

The Objectives for this release are stated in the README file.

Here I want to cover the strategy.

## Replace sONOFF cloud server with local one.
This will allow to send commands to relays from the Linux Server through WIFI, thus we won't need the SONOFF special edition(RF) and all the circuitry for transmitting the RF signal:
* Arduino UNO + RF-Tx + RF Amplifier

## Replace Arduino YUN with nodeMCU
nodeMCU is about 1/20 the cost of a YUN. By replacing I can cheaply have multiple RF-Rx which will allow me to receive LF Mood Switches more reliably.

`questo e' una linea di codice`
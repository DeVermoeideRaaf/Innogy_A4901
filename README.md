# Innogy_A4901
Hardware inside the so called iONA Box.

![opened box](https://github.com/DeVermoeideRaaf/Innogy_A4901/blob/main/resources/innogyA4901-offen.jpg "opened box")<br>
This is the opened box. There is one screw behind the sticker on the bottom of the box. After removing this screw four snap-in latches will hold the housing closed.

![PCB top side](https://github.com/DeVermoeideRaaf/Innogy_A4901/blob/main/resources/innogyA4901-PCB-BS_small.jpg "PCB top side")<br>
This is the top side of the PCB. A photo with high resolution can be found [here](https://github.com/DeVermoeideRaaf/Innogy_A4901/blob/main/resources/innogyA4901-PCB-BS.jpg).

![PCB bottom side](https://github.com/DeVermoeideRaaf/Innogy_A4901/blob/main/resources/innogyA4901-PCB-LS_small.jpg "PCB bottom side")<br>
This is the bottom side of the PCB. A photo with high resolution can be found [here](https://github.com/DeVermoeideRaaf/Innogy_A4901/blob/main/resources/innogyA4901-PCB-LS.jpg).

# Chips

* ESP-WROOM-32 - the brain
* SX1272 - Long Range, Low Power RF Transceiver with LoRa® Technology made by Semtech
* SMSC8720A - Full-Featured 10/100 Ethernet Transceiver by Microchip Technology


# Connections

needs to be confirmed and to be completed!

|SMSC8720A   | ESP32|
|------------|-----:|
|VDD2A       |   3V3|
|RXD1/MODE1  |    11|
|RXD0/MODE0  |    10|
|VDDIO       |   3V3|
|RXER/PHYAD0 |   3V3|
|CRS_DV      |    12|
|MDIO        |    30|
|MDC         |    37|
|TXen        |     ?|
|TXD0        |     ?|
|TXD1        |     ?|
|nRST        |     ?|


|SX1272 | ESP32|
|-------|-----:|
|NSS    |    28|
|MOSI   |    29|
|MISO   |    26|
|SCK    |    27|
|DIO0   |     6|
|DIO1   |     7|
|DIO2   |     4|
|DIO3   |     5|
|DIO4   |     ?|
|DIO5   |     ?|
|Reset  |     9|
|VBAT1  |   3V3|
|VBAT2  |   3V3|


ESP-WROOM-32
|Pin| Signal               |
|---|:---------------------|
|1  | GND |
|2  | 3V3 |
|3  |     |
|4  | SX_DIO4 |
|5  | SX_DIO3 |
|6  | SX_DIO0 |
|7  | SX_DIO1 |
|8  |     |
|9  | SX_Reset |
|10 | SMSC_RXD0/MODE0 |
|11 | SMSC_RXD1/MODE1 |
|12 | SMSC_CRS_DV |
|13 | (blue Status-LED via driver?) |
|14 |                               |
|15 |                               |
|16 |                               |
|17 |                               |
|18 |                               |
|19 |                               |
|20 |                               |
|21 |                               |
|22 |                               |
|23 | (red Status-LED via driver?)  |
|24 |                               |
|25 |                               |
|26 | SX_MISO |
|27 | SX_SCK |
|28 | SX_NSS |
|29 | SX_MOSI |
|30 | SMSC_MDIO |
|31 |                               |
|32 |                               |
|33 |                               |
|34 |                               |
|35 |                               |
|36 |                               |
|37 | SMSC_MDC                      |
|38 |                               |

Pinheader 2,54mm
```
[] SX_DIO0  () SX_Reset
() SX_DIO3  () SX_DIO1
() SX_DIO4  () SX_DIO2
() GND      () SX_DIO5
() 3V3      () SX_SCK
() GND      () SX_MISO
() SX_NSS   () SX_MOSI
```

 Pinheader 1,27mm ESP-32
```
[] 3V3      () ESP32_13 (blaue Status-LED?)
() GND      () ESP32_16
() GND      () ESP32_23 (rote Status-LED?)
() ?        () ESP32_14
() GND      () ESP32_3
```

Pinheader 1,27mm SMSC
```
[] 3V3      () ESP32_2
() ESP32_35 () ?
() ?        () ?
() ESP32_34 () ?
() ESP32_38 () ESP32_38
```

# Links

* [Markdown cheatsheet](https://github.com/adam-p/markdown-here/wiki/markdown-cheatsheet)

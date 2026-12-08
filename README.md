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
* SX1272 - Long Range, Low Power RF Transceiver with LoRa® Technology made by Semtech, 868 MHz as stated by the user guide
* SMSC8720A - Full-Featured 10/100 Ethernet Transceiver by Microchip Technology


# Connections

need to be confirmed and to be completed!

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
|Pin| Function | connected to |
|---|:---------|:-------|
|1  | GND | GND |
|2  | 3V3 |3V3 |
|3  | EN |     |
|4  | SENSOR_VP | SX_DIO2 |
|5  | SENSOR_VN | SX_DIO3 |
|6  | IO34 | SX_DIO0 |
|7  | IO35 | SX_DIO1 |
|8  | IO32 |     |
|9  | IO33 | SX_Reset |
|10 | IO25 | SMSC_RXD0/MODE0 |
|11 | IO26 | SMSC_RXD1/MODE1 |
|12 | IO27 | SMSC_CRS_DV |
|13 | IO14 | (blue Status-LED via driver?) |
|14 | IO12 |    |
|15 | GND |    |
|16 | IO13 |    |
|17 | SHD/SD2 |    |
|18 | SWP/SD3 |    |
|19 | SCS/CMD |    |
|20 | SCK/CLK |    |
|21 | SDO/SD0 |    |
|22 | SDI/SD1 |    |
|23 | IO15 | (red Status-LED via driver?)  |
|24 | IO2 |    |
|25 | IO0 |    |
|26 | IO4 | SX_MISO |
|27 | IO16 | SX_SCK |
|28 | IO17 | SX_NSS |
|29 | IO5 | SX_MOSI |
|30 | IO18 | SMSC_MDIO |
|31 | IO19 |    |
|32 | NC |    |
|33 | IO21 |    |
|34 | RXD0 |    |
|35 | TXD0 |    |
|36 | IO22 |    |
|37 | IO23 | SMSC_MDC |
|38 | GND |    |

Pinheader 2,54mm
```
[1] SX_DIO0  (2) SX_Reset
(3) SX_DIO3  (4) SX_DIO1
(5) SX_DIO4  (6) SX_DIO2
(7) GND      (8) SX_DIO5
(9) 3V3      (10) SX_SCK
(11) GND     (12) SX_MISO
(13) SX_NSS  (14) SX_MOSI
```

 Pinheader 1,27mm next to ESP-WROOM-32
```
[1] 3V3      (2) ESP32_13 (blue Status-LED via driver?)
(3) GND      (4) ESP32_16
(5) GND      (6) ESP32_23 (red Status-LED via driver?)
(7) ?        (8) ESP32_14
(9) GND      (10) ESP32_3
```

Pinheader 1,27mm next to SMSC8720A (ESP32 programming port)
```
[1] 3V3           (2) 3V3
(3) ESP32_35_TXD0 (4) connect to 3V3 for 'Download Boot' mode
(5) nc            (6) nc
(7) ESP32_34_RXD0 (8) connect to GND for 'Download Boot' mode
(9) GND           (10) GND
```
Next to this pinheader is an SOT363. This seems to be an onsemi MBT3904DW1T1.
A sketch of what I could find out:
![ESP32_programming_pinheader_sketch](https://github.com/DeVermoeideRaaf/Innogy_A4901/blob/main/resources/innogyA4901_Boot-EN_Signalerzeugung.jpg "ESP32 Boot and EN signal generation")<br>


# Firmware

Yes, there is firmware ;-) 
After the first start my box loaded a firmware file via ethernet. A wireshark log exists. The network address for the firmware file can be extracted. But for legal reasons I will not provide the wireshark log file nor the firmware file.

For the firmware file I have binwalk gives me:
```
$ binwalk iONAboxFirmwareFile.bin 

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             ESP Image (ESP32): segment count: 7, flash mode: DIO, flash speed: 40MHz, flash size: 4MB, entry address: 0x40081138, hash: sha256
18528         0x4860          PEM certificate
20432         0x4FD0          PEM certificate
22371         0x5763          PEM certificate
23161         0x5A79          PEM certificate
46226         0xB492          AU audio data, 22304 sample rate, 673539113 channels
62198         0xF2F6          Unix path: /home/svc_jenkins/jenkins-node/workspace/Embedded/LowCostEmbeddedGateway/Samba_Deliverables/lemonbeat_v2/lb_sambagw/src/esp32/gp
65503         0xFFDF          Unix path: /home/svc_jenkins/jenkins-node/workspace/Embedded/LowCostEmbeddedGateway/Samba_Deliverables/lemonbeat_v2/lb_lemonbeat/src/lb_cry
66146         0x10262         Ubiquiti partition header, header size: 56 bytes, name: "PARTNER_INF", base address: 0x00005449, data size: 0 bytes
66700         0x1048C         Ubiquiti partition header, header size: 56 bytes, name: "PARTNER_INFO", base address: 0x00005449, data size: 0 bytes
69665         0x11021         Unix path: /home/svc_jenkins/jenkins-node/workspace/Embedded/LowCostEmbeddedGateway/Samba_Deliverables/lemonbeat_v2/lb_lemonbeat/src/lb_dev
70415         0x1130F         Unix path: /home/svc_jenkins/jenkins-node/workspace/Embedded/LowCostEmbeddedGateway/Samba_Deliverables/lemonbeat_v2/lb_lemonbeat/src/lb_not
71716         0x11824         Unix path: /home/svc_jenkins/jenkins-node/workspace/Embedded/LowCostEmbeddedGateway/Samba_Deliverables/lemonbeat_v2/lb_radio/src/lb_device_
73096         0x11D88         Unix path: /home/svc_jenkins/jenkins-node/workspace/Embedded/LowCostEmbeddedGateway/Samba_Deliverables/lemonbeat_v2/lb_persist/src/lb_persi
74444         0x122CC         Unix path: /home/svc_jenkins/jenkins-node/workspace/Embedded/LowCostEmbeddedGateway/Samba_Deliverables/lemonbeat_v2/lb_syslayer/freertos/cr
76523         0x12AEB         Unix path: /home/svc_jenkins/jenkins-node/workspace/Embedded/LowCostEmbeddedGateway/Samba_Deliverables/lemonbeat_v2/lb_lemonbeat/src/lb_wor
76834         0x12C22         Unix path: /home/svc_jenkins/jenkins-node/workspace/Embedded/LowCostEmbeddedGateway/Samba_Deliverables/lemonbeat_v2/lb_lemonbeat/src/worker
93244         0x16C3C         Unix path: /home/svc_jenkins/jenkins-node/workspace/Embedded/LowCostEmbeddedGateway/Samba_Deliverables/lemonbeat_v2/lb_radio/src/esp32/lb_p
97104         0x17B50         Unix path: /home/svc_jenkins/jenkins-node/workspace/Embedded/LowCostEmbeddedGateway/Samba_Deliverables/lemonbeat_v2/lb_radio/src/mac/lb_rad
101547        0x18CAB         Unix path: /home/svc_jenkins/jenkins-node/workspace/Embedded/LowCostEmbeddedGateway/Samba_Deliverables/lemonbeat_v2/lb_radio/src/mac/lb_rad
118425        0x1CE99         PEM certificate
120810        0x1D7EA         PEM RSA private key
120871        0x1D827         PEM EC private key
120928        0x1D860         PEM PKCS#8 private key
124336        0x1E5B0         SHA256 hash constants, little endian
141436        0x2287C         AES Inverse S-Box
```
Nothing unexpected.


# Links

* [Markdown cheatsheet](https://github.com/adam-p/markdown-here/wiki/markdown-cheatsheet)

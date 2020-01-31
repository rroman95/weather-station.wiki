# Raspberry PI – Idöjárás Állomás
Az idöjárás állomás egy Raspberry Pi B+ modell segítségével valósult meg.  
**Specifikációk:**  
..* Broadcom BCM2837B0, Cortex-A53 (ARMv8) 64-bit SoC @ 1.4GHz  
..* 1GB LPDDR2 SDRAM  
..* 2.4GHz and 5GHz IEEE 802.11.b/g/n/ac wireless LAN, Bluetooth 4.2, BLE  
..* Gigabit Ethernet over USB 2.0 (maximum throughput 300 Mbps)  
..* Extended 40-pin GPIO header  
..* Full-size HDMI  
..* 4 USB 2.0 ports  
..* CSI camera port for connecting a Raspberry Pi camera  
..* DSI display port for connecting a Raspberry Pi touchscreen display  
..* 4-pole stereo output and composite video port  
..* Micro SD port for loading your operating system and storing data  
..* 5V/2.5A DC power input  
..* Power-over-Ethernet (PoE) support (requires separate PoE HAT)  
![](https://github.com/rroman95/weather-station/blob/master/raspberry%20wiring.png)  

**Operációs Rendszer:**  Egy új Raspberry Pi-re kétféle képpen telepíthetünk Operációs Rendszert.
Új felhasználóknak ajánlott az ún. **NOOBS** (New-Out-Of-The-Box) használni.  Maga a NOOBS nem egy operációs rendszer, hanem egy OS telepítö. Maga a NOOBS tartalmazza a **Raspbian** és a **LibreELEC** (Libre Embedded Linux Entertainment Center) operációs rendszereket. A NOOBS jelenlegi legfrissebb verziója (2020.januárja szerint) segítségével nem tudjuk a Raspbiant egy 8GB-os SD kártyára telepíteni, ugyanis a NOOBS és a Raspbian együtt több helyet foglal, mint amennyi a rendelkezésünkre áll. Ezen esetben ajánlott egy minimum 16GB-os SD kártya használata, vagy telepíthessük csak a Raspbiant is a NOOBS nélkül.  
Jelenlegi Raspbian verzió: https://www.raspberrypi.org/downloads/raspbian/  
A projekt keretein belül a **Raspbian Buster with Desktop 4.19** (megjelent: 2019.9.26.) verziót használtuk, ugyanis ez biztosítja  a grafikus felületet, viszont nem tartalmazza az ajánlott szoftvereket, így tovább növelve a kártyán maradt szabad területet. Az általunk szükségésnek vélt szoftvereket külön telepítjük majd rá.  

A projekt célja egy önállóan működő, az adatokat vizualizálni képes és ezekről értesítéseket küldő állomás megépítése volt a cél.  
Az adatok küldése az Android készülékre a PushBullet applikáció ingyenes verziójának segítségével történik. PushBullet: https://www.pushbullet.com/  
**Egy nap mérési adatai - Perbete, 2020.1.29 Szerda - (Szlovákia, Nyitrai kerület)**  
![](https://github.com/rroman95/weather-station/blob/master/Figure_1.png)  
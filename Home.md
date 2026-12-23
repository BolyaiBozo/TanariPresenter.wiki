# Tanári prezenter ESP32-S3-mal

Bluetooth-os diavetítő-távirányító tanároknak. Billentyűzetként és egérként jelentkezik be a számítógépre, ezért **nem kell hozzá program**, csak párosítani kell. PowerPointtal, Google Diákkal és PDF-fel is használható.

![A prezenter összerakva](images/prezenter-osszerakva.png)

*Összerakva: Voronoi-hálós, hatszögletű külső, felül a három gomb.*

![A prezenter kihúzott belső vázzal](images/prezenter-kihuzva.png)

*Elemcseréhez a belső váz elöl kicsúszik.*

## Tartalom

- [Állapot](#állapot)
- [Mit tud](#mit-tud)
- [Alkatrészek](#alkatrészek)
- [Bekötés](#bekötés)
- [Program feltöltése](#program-feltöltése)
- [Párosítás](#párosítás)
- [3D-nyomtatás](#3d-nyomtatás)
- [Összeszerelés](#összeszerelés)
- [Hibaelhárítás](#hibaelhárítás)

## Állapot

| Rész | Állapot |
|---|---|
| Bluetooth, párosítás, újracsatlakozás | ✅ valódi lapon kipróbálva |
| Lapozás, fekete képernyő, F5, kattintás | ✅ valódi lapon kipróbálva |
| Görgetés | 🟡 lefordul, lapon még nincs kipróbálva |
| Gyrós mutató | 🟡 megírva, gyro híján még nincs kipróbálva |
| Elemes táplálás | 🟡 megtervezve, még nincs megépítve |
| 3D-nyomtatott ház | 🟡 megtervezve, még nincs kinyomtatva |

## Mit tud

| Művelet | Mi történik |
|---|---|
| **Előre** | következő dia vagy oldal |
| **Vissza** | előző dia vagy oldal |
| **Fekete**, röviden | fekete képernyő (PowerPoint) |
| **Fekete**, hosszan (0,6 mp) | vetítés indítása (F5) |
| **Mutató** nyomva tartva | a kéz mozgása viszi az egérmutatót |
| **Mutató** kétszer gyorsan | kattintás |
| **Mutató** nyomva + **Előre** / **Vissza** | görgetés le / fel |

30 perc tétlenség után elalszik. Az Előre, a Vissza vagy a Fekete gomb ébreszti; az ébresztő nyomás még nem lapoz.

> **Tipp PDF-hez:** Adobe Readerben a Ctrl+L ad teljes képernyőt. Böngészőben ne tartsd hosszan nyomva a Fekete gombot, mert az F5 újratölti az oldalt.

## Alkatrészek

| Alkatrész | Megjegyzés |
|---|---|
| ESP32-S3 N16R8 fejlesztőlap, 2 × 20 tüske | 57 × 28 mm, kamera- és microSD-foglalattal |
| MPU-6050 modul (GY-521) | 21 × 16 mm, utángyártott chippel is jó |
| 3 db Cherry MX kompatibilis kapcsoló, sapkával | tanterembe csendes típus ajánlott |
| 12 × 12 × 8,5 mm-es nyomógomb, kerek sapkával | ez a Mutató gomb |
| KCD11 főkapcsoló | kivágás: 13,5 × 8,5 mm |
| 2 × AA elemtartó, egymás melletti, vezetékes | a terv 58 × 31 × 16 mm-rel számol |
| Fix 5 V-os feszültségnövelő | 2 V-ról is induljon, ne kapcsoljon le kis terhelésnél |
| 470 µF-os kondenzátor, legalább 10 V-os | az 5 V és a GND közé |
| M3 × 10 recés fejű csavar és anya | ez fogja össze a házat |
| 2 db M2,5 × 10 süllyesztett önmetsző csavar | az elülső kupakhoz |

Ceruzaelem és tölthető (NiMH) AA akku is jó bele. A becsült üzemidő 8–10 óra, ezt még nem mértük ki.

## Bekötés

| Honnan | Hová |
|---|---|
| Előre gomb | GPIO1 és GND |
| Vissza gomb | GPIO14 és GND |
| Fekete gomb | GPIO21 és GND |
| Mutató gomb | GPIO47 és GND |
| Gyro VCC | **3V3** (ne 5 V) |
| Gyro GND | GND |
| Gyro SDA | GPIO41 |
| Gyro SCL | GPIO42 |

Külön ellenállás nem kell. Ezeket a lábakat a kamera és az SD-kártya nem használja.

```mermaid
flowchart LR
  E["2 × AA elem"] --> K["Főkapcsoló"]
  K --> N["Feszültségnövelő, 5 V"]
  N --> L["ESP32-S3, 5V és GND láb"]
  C["470 µF kondenzátor"] --- L
  L -- "3V3, GND, GPIO41, GPIO42" --- G["MPU-6050 gyro"]
  B["4 nyomógomb"] -- "GPIO1, 14, 21, 47" --- L
```

> ⚠️ **Fontos**
> - A lap USB-jét csak kikapcsolt főkapcsolónál, kivett elemekkel dugd be.
> - Mielőtt a lapra kötöd, mérd meg, hogy a feszültségnövelő tényleg kb. 5 V-ot ad-e, és jó-e a polaritás.
> - Bekapcsolás előtt ellenőrizd, hogy nincs-e zárlat a 3V3 és a GND, illetve az 5V és a GND között.
> - A tüskéknél mindig a lapra nyomtatott feliratot nézd.
> - Az elemeket ne a házban töltsd.

## Program feltöltése

A program: `s3_prezenter_v5.ino`. Külön könyvtár nem kell hozzá.

1. Az Arduino IDE Boards Managerében telepítsd az **esp32 (Espressif Systems) 3.3.12** csomagot. A 4.x változattal ez a kód nem fordul le.
2. A **Tools** menüben állítsd be:

   | Beállítás | Érték |
   |---|---|
   | Board | ESP32S3 Dev Module |
   | Flash Size | 16MB (128Mb) |
   | Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) |
   | PSRAM | Disabled |
   | USB CDC On Boot | Disabled a UART/COM feliratú USB-hez, Enabled a másikhoz |

3. Töltsd fel a programot. Ha „Connecting…” után megáll, tartsd nyomva a BOOT gombot, nyomd meg röviden az RST-t, és próbáld újra.
4. Nyisd meg a Serial Monitort 115200 baudon, és nyomj egy RST-t. A `Párosítható: Tanari prezenter` sornak kell megjelennie.

### Finomhangolás

Ezek az értékek a program elején vannak:

| Név | Mire való |
|---|---|
| `ERZEKENYSEG` | a mutató sebessége, a nagyobb a gyorsabb |
| `VIZSZINTES_ELOJEL`, `FUGGOLEGES_ELOJEL` | ha fordítva mozog a mutató, írd át az előjelét |
| `VIZSZINTES_TENGELY`, `FUGGOLEGES_TENGELY` | melyik gyro-tengely mozgassa a mutatót |
| `GORGETES_MS` | a görgetés üteme, a nagyobb a lassabb |
| `ALVAS_MS` | ennyi tétlenség után alszik el |

Ha a gyro fejjel lefelé kerül a lap alá, a két előjelet valószínűleg át kell írni.

## Párosítás

1. Windowson: **Beállítások → Bluetooth és eszközök → Eszköz hozzáadása → Bluetooth**.
2. Válaszd ki a **Tanari prezenter** eszközt.
3. Nyisd meg a vetítést, és nyomd meg az Előre gombot.

A párosítást megjegyzi, legközelebb magától csatlakozik.

## 3D-nyomtatás

A kész ház kb. **168 × 46 × 34 mm**, billentyűsapkákkal kb. 46 mm magas. A nyomtatási fájl: `hatszog_prezenter.3mf`, a belső váz külön: `belso_vaz.stl`.

| Beállítás | Érték |
|---|---|
| Anyag | PETG vagy PLA+; próbának PLA is jó |
| Réteg | 0,2 mm |
| Külső háló | **állítva**, 5 fal, 100% kitöltés, peremmel (brim) |
| Támasz | nem kell |
| Anyagszükséglet | kb. 100 g |

Számítás szerint a 3,2 mm-es háló PETG-ből becsülten megfelel a leejtésnél várt hajlításnak. Ez a rétegek jó tapadásán múlik, valódi ejtéspróba még nem volt. A sima PLA ridegebb, erre a becslés nem érvényes.

**Nyomtatás előtt mérd le:**

- a tüskék hosszát a panel aljától (a terv 8 mm-rel számol),
- az elemtartót és a feszültségnövelőt,
- hogy a lap alján, középen van-e 21 mm szabad hely a gyrónak az SD-foglalat és a táp között.

## Összeszerelés

1. Töltsd fel a programot, és próbáld ki a gombokat még ház nélkül.
2. Forraszd be a gyrót rövid vezetékekkel. A lap és a gyro közé tegyél szigetelőszalagot.
3. Próbáld ki, és csak utána ragaszd a lap aljára. A melegedő táp-alkatrészekre ne kerüljön ragasztó.
4. Pattintsd a három kapcsolót a gombsorba, és kösd be őket. Hagyj pár centi tartalékot a vezetékeken.
5. Tedd a vázba a lapot, a Mutató gombot, a főkapcsolót, a feszültségnövelőt és az elemtartót.
6. Csavarozd fel az elülső kupakot.
7. Csúsztasd a vázat a külső hálóba, és hátul húzd meg a recés fejű csavart.

**Elemcsere:** kapcsold ki, tekerd ki a hátsó csavart, húzd ki elöl a vázat, cseréld ki a két elemet, majd told vissza és csavard be.

## Hibaelhárítás

| Jelenség | Megoldás |
|---|---|
| Nem látszik a Bluetooth-listában | Nézd meg a Serial Monitort: ha nincs ott a `Párosítható` sor, a program nem indult el |
| `Gyro: NEM válaszol` | Ellenőrizd a 3V3, GND, SDA és SCL vezetéket. A gombok gyro nélkül is működnek |
| A monitor kiírja, hogy `Elküldve`, de a dia nem lapoz | Kattints bele egyszer a vetítésbe |
| Kettőt lapoz egy nyomásra | Pergő érintkező; ellenőrizd a forrasztást |
| Elemről újraindul | Gyenge elem, vagy hiányzik a 470 µF-os kondenzátor |
| Nem fordul le | Ellenőrizd, hogy az esp32 csomag 3.3.x-es-e |

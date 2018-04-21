## Ultrasonic principle
[basic](http://www.societyofrobots.com/sensors_sonar.shtml)

Várható költségek: 1 db-ra, bruttó


* [Prowave IC](http://www.farnell.com/datasheets/1714673.pdf) application circuit-tel

* a fentiből egy [ajánlott](http://hu.farnell.com/1007356) adó/vevő
* Sok-sok prowave cucc [összegyűjtve](http://www.unitronic.de/tl_files/unitronic/upload/newsletter/2016-1/Ultraschallwandler/Prowave-Produktuebersicht2016.pdf)

***

NXP, Murata, stb. AN-ek:

* Kiváló [Murata AN](http://www.ee.columbia.edu/~kinget/EE6350_S14/DM6350_web/files/murata.pdf)
*  [https://www.nxp.com/docs/en/application-note/AN4841.pdf](Nxp)
*  Az itt tesztelt [Murata cucc](http://hu.farnell.com/1777668)
*  Az [RS-nél](https://hu.rs-online.com/web/p/ultrahangos-kozelites-erzekelo/2370783/) baromi olcsók a Murata adók

***
Texasos AN:

*  ['83-ból ultrasonic ranging](http://www.datasheets360.com/pdf/7838364533499334183)
*  [TL852](http://www.ti.com/product/TL852)

***

Ultrasonicos [prezi](http://slideplayer.com/slide/8957219/) egy cuki FPGA-s kóddal 
***

Hasznosnak tűnő források

http://shura.shu.ac.uk/12088/1/UJEEE2-14901653.pdf

## Infrared szenzorhoz

### [VSLB3940](http://www.vishay.com/ppg?81931&documents)
### [TSSP4P38](http://www.vishay.com/ppg?82474&documents)



***

1. Alapok

    Fogalmak: [sugárerősség](https://hu.wikipedia.org/wiki/Sug%C3%A1rer%C5%91ss%C3%A9g), [u.e. angolul](https://en.wikipedia.org/wiki/Radiant_intensity), fénymérés [módja](http://www.vishay.com/docs/80096/measurem.pdf) 

    Ahhoz, hogy a megfelelő teljesítményű infra emitting diode-ot válasszuk, a fentieknek világosnak kell lennie.

2. Appnote-ok:

*  Vishay azt írja hogy range is mérhető: [ezekkel a receiverekkel](http://www.vishay.com/company/press/releases/2010/100628irsensors/)
* Ezek a szenzorok, pl. a [farnell](http://hu.farnell.com/vishay/tssp4p38/ir-sensor-small-for-proximity/dp/2251442)nél
* Nagyon fontos [Vishay app note](https://www.vishay.com/docs/80067/appoverview.pdf) hogy mire kell figyelni.
* A Vishaytól egy komplett [kód](https://pdfs.semanticscholar.org/b33d/0a973e715ca6b67689cb69ef4e8b62826f7b.pdf) Arduino Nano-ra, timer konfigurációval, stb., a fenti szenzorral, ill. ennek a note-nak a [folytatása](https://www.vishay.com/docs/82741/tssp4056sensor.pdf).

3. jelenleg rendelkezésre áll:

[TSAL6200](http://www.farnell.com/datasheets/2049868.pdf), elég szar iránykarakterisztikával de bika intenzitással.

[Vishay 150°-es emitter](http://hu.farnell.com/2504159) - ez sajnos nem főként erre való. [ld itt](http://www.vishay.com/docs/49976/49976_pt0405.pdf) 

Egyik se ajánlott ilyen feladatokra. Pontosabban: utána kell számolni hogy mi van.

Viszont ez jó lehet, irányban és teljesítményben jó kompromisszum, venni lehetne talán [ilyet](http://www.farnell.com/datasheets/2245175.pdf), nagy teljesítményű.

4. Reflexió

**Vishay:** az [összes](https://www.vishay.com/docs/80107/80107.pdf) dolog ami csak lehet, itt van.


[magyar nyelven](https://www.muszeroldal.hu/measurenotes/infraglobal.pdf)

[elte forras](http://elte.prompt.hu/sites/default/files/tananyagok/InfraredAstronomy/ch04.html)

[Angol wiki](https://en.wikipedia.org/wiki/Thermal_radiation)

5. Szabványok
Lehet hogy érdemes az [RC-5](https://en.wikipedia.org/wiki/RC-5)-öt átfutni.

6. Kapcsolás
[Si2302DDS](http://www.farnell.com/datasheets/2049391.pdf?_ga=2.159892925.142447262.1524147173-1364375693.1524147173) Vishay

***
Egyéb: szivattyúmeghajtáshoz kellene valami ([ez](http://hu.farnell.com/stmicroelectronics/x-nucleo-ihm07m1/3ph-brushless-dc-motor-driver/dp/2818310) nem biztos h jo)

***
## Tanulság

*  [Sharpról](http://www.societyofrobots.com/sensors_sharpirrange.shtml), sunlight [response](http://www.societyofrobots.com/robotforum/index.php?topic=5812.0)
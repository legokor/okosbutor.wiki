## Arduino pinout

### bal oldala: _A_ pinek (PORTC)

*  D13: boardon bekötött LED, a panelen található LED-del közös lenne. (led1)
*  A0: led2
*  A1: trig
*  A2..5: **D16-19**: echo

>csak analógként használható pinek:
>
> * A6:  gomb bemenet, kell külső pullup (a többinél akár pinMode(A0..5, INPUT_PULLUP); useful)
>
> * A7:  feszosztó 12V-->5V szintekre, kár hogy nem tudjuk a FS-t kihasználni.

Ebből A2..5 megy egy molexbe, a szenzoroknak. (4 analóg vagy digitális bemenet)
A gomb, a ledek és a TRIG jel megy a másik kábelen.

### jobb oldala: _D_ pinek (PORTD)

*  3,5,6: _PWM_ pinek: ledek FET-jeinek meghajtása
*  SoftwareSerial: maybe works on different pins: 4 TX, 7 RX
*  D10 - Echo1
*  spot led FET-je: 11-es, a fényerőszabályzáshoz
 
Ugyanis a 3 és 11-es PWM lábak tartoznak a Timer2-höz, így magasabb frekis PWM lehetséges. Valószínűleg elég a `OCR2A` regiszterbe írni.

[![Nano pinout](http://www.pighixxx.com/test/wp-content/uploads/2014/11/nano.png)](http://www.pighixxx.com/test/wp-content/uploads/2014/11/nano.png)

### szenzor csatik:

* molex.

Candidates:
* [Molex Micro-Lock Plus](https://www.mouser.com/pdfdocs/987651-8111.pdf)

### szenzor kábel
[HELUKABEL 18035](https://www.tme.eu/hu/details/liyy8x0.25/tobberes-nem-arnyekolt-vezetekek/helukabel/18035/) - 24AWG 8 eres
Maybe 12 eres:
[Lapp](https://www.tme.eu/hu/details/liyy-12x0.25/tobberes-nem-arnyekolt-vezetekek/lapp-kabel/0028312/)

Aranybánya: JST [PH](https://www.jst.co.uk/downloads/series/TSSC017.01(PH).pdf) connectors

> fordított polaritás ellen az 5V-os stab, a 7805 nem védett. (tested...) Nem éri meg a faxnit, fentről kell hozni az 5V-t.

![pcb](https://raw.githubusercontent.com/legokor/okosbutor/handout_v3_spot_pwm/pcb_v3.jpg)

## Remarks on PCB:

* digital pin `D11` must be used instead of `D2`. (pwm capability)
* easier to provide 5V supply for the sensors from here


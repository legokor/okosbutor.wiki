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
*  SoftwareSerial: maybe works on different pins.

### szenzor csatik:

* molex.
# Hardware architecture

The following picture shows a block diagramm of the hardware in the box:
<br>
<br>
<img src="https://github.com/MSandro93/pumpe_ard/blob/master/doc/pics/hw_architecture.svg" alt="front panel" width="800"/>


## AC/DC PSU
MeanWell RS-15-5

## olimex ESP32-EVB
ESP32 devboard olimex ESP32-EVB. ESP32 module was replaced with ESP32-WROOM-32U to connect probe antenna.

## ATmega8
AVR ATmega8 contoller running on 8 Mhy from internal oscillator. At everz rising edge at INT0 it increamnts a timer. Every 0.5 s a timer overflows and stores the counter value. After that it resets teh counter. If a 'a' is received via UART, the stored value is returned.

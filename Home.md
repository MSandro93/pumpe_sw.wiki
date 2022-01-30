# Purpose
The project "pump_ard" is a garden watering system based on a ESP32. For Rev.A the [ESP32-EVB from Olimex](https://github.com/OLIMEX/ESP32-EVB/tree/master/HARDWARE/REV-H) is used. The Arduino framework as well as platformio libraries were used for the firmware. The system provides a webserver for setting presets like times for watering. Two watering periodes are implemented. The system pulls the weather forecast for the upcoming day at 00:01. For this service openweathermaps is used. Depending on the sum of predicted rain of the day and a user defined treshold in mm/m^2 the system disables or enabled the watering periodes. If the predicted rain exceeds the defined threshold the watering periodes get disabled and not water will be deployed that day.
Connection to the internet and a potential client a wifi AP must be provided to the system.
An intact connection to the AP a red indicator LED is provided.
A green LED show the systems heartbeat.
An electrical water pump can be plugged into a plug socket whose neutral conductor and phase are switched by internal relay.
For monitoring the pumps activity a flow control sensor can be attached to the system. It has to provide a TTL pluse signal with one pulse per rotaion of the inner fan.
Refere further paragraphs for detailed information.

# **System overview**
<img src="https://github.com/MSandro93/pumpe_ard/blob/master/doc/pics/Zeichnung.svg" alt="front panel" width="1000"/>

The picture above shows the front panel of the device. In normal operation it is the bottom side of the box to protect it from rain.

## Interface components
### A: 
Power connector. A fixed cable to connect to 230V AC for supply.

### B:
A three pole socket for a motorized valve.<br />
Connector: GX20
| pin | signal                                 |
|-----|----------------------------------------|
| 1   | neutral conductor                      |
| 2   | phase if valve has to open. Else n.c.  |
| 3   | phase if valve has to close. Else n.c. | 

### C:
Green heart beat LED. It toggles every secound if the system runs normally.

### D:
<del>Amnesia button. If it is held down for 3 secounds, the stored wifi credentials and all user's presets are resetted.</del>\
Reset button. Resets ESP32 as well as Attiny MCU.

### E:
Red wifi status LED. On if connection to wifi accesspoint is established. Otherwise off.

### F:
Wifi probe antenna

### G:
4 pole socket for USB. It is used for firmware upload and debugging.
Connector: GX12<br />
| pin | signal                      |
|-----|-----------------------------|
| 1   | GND                         |
| 2   | D-                          |
| 3   | D+                          |
| 4   | VBUS                          |

### H:
4 pole socket for the flow sensor:
Connector: GX12<br />
| pin | signal                      | color wire to sensor
|-----|-----------------------------|-----------------------------|
| 1   | GND                         | brown                       |
| 2   | n.c.                        |                             |
| 3   | +5 V supply for flow sensor | green                       |
| 4   | TTL signal from flow sensor | white                       |

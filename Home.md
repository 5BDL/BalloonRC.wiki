Welcome to the BalloonRC wiki!

## Design Session
[Design Whiteboard v1](https://github.com/5BDL/BalloonRC/blob/master/JotNot_11-09-2019%20(3).pdf)

[Helium Chart](https://github.com/5BDL/BalloonRC/blob/master/HeliumWeightChart.pdf)

## Next Steps
* 11/9: Assembled solution is 41g - which is far from what can be lifted by the balloon test.  18" balloon test only carried 7g.  Will need review balloon & helium options.
* 11/10: Built smaller solution @ 12-13g which was supported by 18" balloon.  Line of sight & stability is a challenge.  Forward motion needs larger, slower action.

## Research
https://learn.adafruit.com/bluefruit-le-connect
https://github.com/adafruit/Adafruit_CircuitPython_BLE/releases/tag/2.0.1-alpha.2
https://circuitpython.readthedocs.io/projects/circuitplayground/en/latest/_modules/adafruit_circuitplayground/express.html
https://www.instructables.com/id/Nano-Air-Swimmer/
https://learn.adafruit.com/circuspython-jump-through-hoops-with-bluetooth-le/circuitpython-code

### Joystick
https://www.focusattack.com/5-pin-wiring-harness/
https://cdn2.bigcommerce.com/server500/d90a4/products/601/images/5120/q4raf_wiring__33503.1413851084.1280.1280.jpg?c=2

5-wire* Ground
* Each Switch

Joystick switches need to be debounced.  
https://learn.adafruit.com/debouncer-library-python-circuitpython-buttons-sensors/basic-debouncing


IR Remote
https://www.hackster.io/BlitzCityDIY/circuit-python-ir-remote-for-apple-tv-e97ea0

## Reference
https://learn.adafruit.com/adafruit-circuit-playground-express/pinouts
https://www.focusattack.com/5-pin-wiring-harness/

## NOTES & LEARNINGS
* Helium quality in off the shelf tanks are of lower quality (i.e. helium/air ratio) which negates some of the charts & tables for lift capacity of balloons.
* Circuit Playground Express - A1 to A7 pins are dual purpose analog & digital.  You will have to use the reference above to explicitly assign above (A3 vs D10)
* IR bulb setting 1.5V drop voltage 220 Ohm resistance.  Short Leg to ground, Long Leg to 220 > digital port
* Joystick 5-wire configuration is facing input out ground is on the first on left
* DigitalIO Pull is UP & need to check for NOT value
* IR Line of Sight & distance is a challenge
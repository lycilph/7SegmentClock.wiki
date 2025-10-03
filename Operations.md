This section details the operations of the clock. This covers how LEDs, buttons and switches work.

## Master Module
* Power LED
  * On: power is on
  * Off: power if off
* Green - front LED
  * Solid: Digits are homing
  * Fast blink (2Hz): Getting time (from internet)
* Yellow - front LED
  * Fast blink (2Hz): Initializing/connecting to modules
  * Slow blink (0.5Hz): Error state (I2C communication issues)

## Digit Module
* Red - front LED
  * On: Homing sequence active
  * Off: Normal operation/homing complete
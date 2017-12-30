# Shift Register with 8 LED

## Components
* [74HC595](https://www.perkin.org.uk/files/images/nodejs-cpu-74hc595-pinout.jpg): 8-bit serial-to-parallel shift register
* LED x 8
* 1K Ohm x 6

## Connections [(Circuit Diagram)](https://circuitdigest.com/sites/default/files/circuitdiagram_mic/Raspberry-Pi-with-Shift-Register-circuit-diagram.png)
### [74HC595](https://www.perkin.org.uk/files/images/nodejs-cpu-74hc595-pinout.jpg)
* Q0(15), Q1(1) ~ Q7(7) - LED(+)
* GND(8) - Ground
* VCC(16) - 3.3V
* DS(14) 
  * - GPIO 17(11)
  * - 1K Ohm - Ground
* OE(13) - 1K Ohm - Ground
* STCP(12) 
  * - GPIO 27(13)
  * - 1K Ohm - Ground
* SHCP(11) 
  * - GPIO 22(15)
  * - 1K Ohm - Ground
* MR(10) - 1K Ohm - 3.3V
* Q7S(9) - Not connected
### LED x 8
* (+) - Q0 ~ Q7 (74HC595)
* (-) - 1K Ohm - Ground

## Breadboard
![74hc595-shiftregister](https://user-images.githubusercontent.com/12992884/34454056-d85c6d1e-ed90-11e7-80f3-10df6e2e866d.png)

## Example source
[Example source (Node.js)](https://github.com/oberak/home-automation/blob/master/pilots/shift.js)

## Desc
* Data Pin (DS): First data is sent bit by bit to this pin. To send 1, we pull-up the DATA pin high and to send 0 we will pull down DATA pin.
* Clock Pin (SHCP): Every pulse at this pin forces the registers to take in one bit of data from DATA pin and store it.
* Shift Output (STCP): After receiving 8 bits, we provide pulse this pin to see the output.



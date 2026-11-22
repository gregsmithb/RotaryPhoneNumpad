# RotaryPhoneNumpad

In this project we will use an Arduino pro micro to turn a rotary phone into a keyboard numpad.
The pro micro is perfect for this because it already does keyboard emulation very easily.

There are two contacts on the phone that need to be monitored to determine what number was dialed. 
The first contact is normally closed, and opens for the entire process of dialing a number.
The second contact is normally open, and closes as the dial passes each number on the return rotation.
We simply wait for the first contact to open, then count the number of pulses before it closes, then type the number.

Here is a schematic of the connections to the Arduino Pro Micro:

<img src="https://github.com/gregsmithb/RotaryPhoneNumpad/blob/b7dd2723a5871173d04520ed14a6de4518434bb7/images/rotary_phone_schematic.png">

Here is a shot of the arduino inside the phone. I just soldered the wires directly to the Arduino. The Arduino is just sort of floating in there, although I zip tied the usb cord to a fixed point inside the phone so pulling on the cord can't affect the Arduino.

<img src="https://github.com/gregsmithb/RotaryPhoneNumpad/blob/a618c0bb393091a7a8111be1308f95730658f977/images/rotary_phone_wiring.png">

Here's a photo of the phone I used:

<img src="https://github.com/gregsmithb/ArduinoRotaryPhoneNumpad/blob/3b8f82001e6f66eed3fa9c39e1ace6e5555561ce/images/rotary_phone.png">

Here's the full schematic of the phone:

<img src="https://github.com/gregsmithb/ArduinoRotaryPhoneNumpad/blob/a49bbdb6d6e3c120f7e94b2100d99499c5dd3d49/images/wd_we500a-b-j-k_big.jpg">

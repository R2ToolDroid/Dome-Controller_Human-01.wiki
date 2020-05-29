Welcome to the Dome-Controller_Human-01 wiki!

The Controller works fine with following Serial Command. You can send this direct to Main Serial or Soft Serial input PIN and also via Arduino Serial Monitor at 9600 Baud.
 
For that you can use as example the Marcduino R2Touch App or all other R2 Controllers with a custom command.
Just send the command below with a /r on the end to Serial.

It can also use as a Standalone Solution with one Triggerswitch attached to Status PIN.
Every Trigger Signal will response with a Flash from the top LED and shift up the Mode from 0 to 2 and again. 


* debug on
* debug off
_Enable/disable the debug Information_

* stop
_Will reset system and stop all animations_

* hi-r2
_Do a small test_

* vers
_Print the fimware Info an all Commands to Serial_

* find
_Check the Rotation Time and will be enable the Position by Time Function_

 * mode0
_Random Move the Dome_

* mode1
_Move the Dome by RC signal to RC IN PIN_

* mode2
_Human detect Mode. Check if a Human goes near to Sensor and will lock an following the Human move with_
_the Dome_

* mode3
_For Service_

* usb 
_Turn the Dome to Panel 1_

* p1
 _Turn the Dome to Panel 1_

* p2
 _Turn the Dome to Panel 2_

* p3
 _Turn the Dome to Panel 3_

* p4
 _Turn the Dome to Panel 4_

* tool1
_Turn the Dome to Tool-panel1_

* tool2
_Turn the Dome to Tool-panel2_

* tool3
_Turn the Dome to Tool-panel3_

* nono
_shake Dome left-right-left_

* yea
_make a full fast turn_

* dance
_make a couple of Dance Moves with the Dome_

* center
_put the Dome to Center Position_




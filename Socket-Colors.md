# Socket Colors
Each socket, be it input, control or output, has a certain color.

It is important to note that these colors do not indicate in which way sockets can or can not be linked up - they are mere hints towards what kind of values the socket usually expects or outputs.

All sockets operate with decimal values so it is encouraged to experiment with unconventional connections between modules.

## Value Socket
![](https://github.com/JanMalitschek/ParkerSynth/blob/master/Wiki/Images/Socket_Value.png)

Turquoise sockets are very general. They're commonly used by math modules which can operate on any kind of value.

## Audio Signal Socket
![](https://github.com/JanMalitschek/ParkerSynth/blob/master/Wiki/Images/Socket_Signal.png)

Audio Signal sockets are the most common kind of socket. Modules like the Simple Generator output a signal.

## Frequency Socket
![](https://github.com/JanMalitschek/ParkerSynth/blob/master/Wiki/Images/Socket_Frequency.png)

This type of socket expects or outputs a frequency value in Hertz. Can be found as an input socket to the Simple Generator.

## MIDI Socket
![](https://github.com/JanMalitschek/ParkerSynth/blob/master/Wiki/Images/Socket_MIDI.png)

The MIDI Socket transmits MIDI note numbers. Usually only output by the MIDI input module.

## Velocity Socket
![](https://github.com/JanMalitschek/ParkerSynth/blob/master/Wiki/Images/Socket_Velocity.png)

Next to the MIDI note number its velocity is equally as important. The ADSR module for example takes in a velocity, transforms it, and outputs a new one.
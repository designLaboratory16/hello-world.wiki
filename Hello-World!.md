## Used modules: 
- platform = Arduino Leonardo
- RGBW led

___
## Project description:
The aim of the project is to connect the LED to the processor and then to program it so that it flash.

___
## Function 1:
### input arguments:
- pointer to LED
- frequency of blinking (1Hz - 10kHz)

### output arguments:
- none

### purpose:
- the task of a function is to modify the registry responsible for counter overflow from which interruption controls the turning on and off of LED

___
## Function 2:
### input arguments:
- pointer to LED
- color (R, G, B)

### output arguments:
- none

### purpose:
- modify register to change color of LED

___
## Deadlines:
- 13.11  -  design assumptions
- 20.11  -  launch uP platform
- 27.11  -  blinking led
- 11.12  -  fun1 & fun2
- 22.01  -  final deadline

___
### Diagram:
![Blink](https://github.com/designLaboratory/hello-world/blob/master/doc/helloworld_bb.png)

IDEA 01
# OBJECTIVE:
 Main objective of this project is to increase spring 
production. Manual wire bending has a huge tendency to 
create errors, thus affecting the efficiency of the wire for the 
specified treatment, in parallel with the elongation of the 
treatment time. 
## MECHANISM:
 It is a typical mechatronics system. This system involves series rollers or 
straighteners, stepper motor and a wire which is to be bent. Firstly the wire goes
through series rollers or straighteners.  Using a stepper motor the wire is precisely
 fed to the wire bending mechanism which also uses a stepper motor as well as a small
 servo for the bending process.
### LINK
https://youtu.be/HPQbKTJPsU4

IDEA 02
# **BENDING MACHINE**
## Mechanism :The wire goes through a series of rollers, or straighteners. Using a synchronous belt the wire is precisely placed in the wire bending mechanism. It uses a stepper motor as well as a small servo for the bending process. There’s also another stepper motor, called the Z-axis, which actually enables the machine to create three dimensional forms. The brain of the machine is an Arduino board on a custom designed PCB.

## Main parts :
* 1.straightner
* 2.Aurdino
* 3.Feeder
* 4.Z-axis
* 5.Bender

![](https://howtomechatronics.com/wp-content/uploads/2018/10/Arduino-3D-Wire-Bending-Machine-Working-Principle.jpg-1024x513.jpg?ezimgfmt=ng:webp/ngcb2)

### LINK
https://youtu.be/HPQbKTJPsU4

IDEA 3
## COMPONENT REQUIRED
The followings are the major components required to build DIY Arduino based 2D wire bending machine
* 1.[Arduino nano](https://amzn.to/2YFF7wf) — (1)
* 2.[NEMA](https://amzn.to/2YKJh66) —(2)
* 3.A4988 stepper driver module —(2)
* 4.[Filament feeder](https://amzn.to/2LYkPfH) -(1)
* 5.[3D printed parts](https://www.thingiverse.com/thing:3789571)
* 6.[1 Sqmm brass wire](https://amzn.to/2YqZFO6)
* 7.[3mm bearing 693ZZ](https://amzn.to/2M3WWn0)(5)
* 8.M4 nuts and bolts for mounting
## INSTRUCTIONS
* 1. Use 12V 2A external power supply to power Arduino and stepper motor.
* The A4988 driver module is used to operate the Nema17 stepper motor, if your stepper motor gets unstable or moves some random steps during start-up so you can connect the step pin and GND pin with 1K ohm resistor
* 2.A multipurpose PCB which I have ordered from JLCPCB.
* So I use this PCB and solder the required components, some of the components on this PCB are not at all used in this project so please ignore them.  One can make your own PCB or can use Breadboard, I prefer to use PCB for good looks and malfunction-free work.
* 3. Buy and mount the parts on an 8MM MDF board using M4 bolts and nuts. After that assemble the wire straightener system, a 3mm bore diameter bearing 693ZZ.
* 4. Next mount both stepper motors and used a 3D printer filament feeder to feed brass wire in a machine. Now mount the bending arm on the shaft of the stepper motor, and next I mount the wire guider on the feeder stepper motor mount.
* 5. At last mount a roller bearing to hold the roll of wire, then PCB is mounted on MDF Board and stepper motion is connected to their terminal.

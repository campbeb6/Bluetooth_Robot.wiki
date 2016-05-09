Links to buy all of these parts can be found here: [LINK](https://github.com/campbeb6/Bluetooth_Robot/wiki/References)

The circuit diagram can be found here: [LINK](https://github.com/campbeb6/Bluetooth_Robot/wiki/Circuit-Diagram)
### Robot kit
![robot](http://ecx.images-amazon.com/images/I/51Bz41bRg1L.jpg)
Includes:
* Acrylic body
* 2-DC motors with gearboxes
* Rear caster wheel
* 2-6.5cm wheels
* AA battery pack (4 in series ~ 6V)

The two DC motors are connected to the two ports on either side of the motor driver. The wheel encoder disks are on the interior axles of each wheel/motor/gearbox, as the wheels turn, the holes in the disks allow the infared beam to pass through.
***
###L298n Motor Driver
![motor driver](https://github.com/campbeb6/Bluetooth_Robot/blob/master/wiki_images/motor_driver.jpg?raw=true)
The motor driver has 7 inputs:
* 4- directional inputs (2 for each motor, pins 6-7 and pins 10-11 on Arduino) 
* 2- speed inputs (1 for each motor, pins 5 and 12 on Arduino)
* 1- 6V input from 4AA in series battery pack

The 6 directional and speed pins on the motor driver can be seen in bottom right corner of the image above (yellow,blue,green, and purple wires). The yellow wire to the far left is the speed control for the right wheel, and the purple wire is the speed control for the left wheel. The speed pins on the motor driver accept an analog voltage between 0-5v. A higher voltage applies causes the wheel to spin faster, and a lower voltage slows it down. These wires are connected to PWM pins on the Arduino to simulate this analog voltage. The four wires in the middle of this cluster are connected to the two directional control pins for each motor. These pins are set (LOW,HIGH) or (HIGH,LOW) to allow the wheel to spin forward or backwards, if they are set to the same value(HIGH,HIGH) (LOW,LOW), the wheel will not move.
The 3-screw port in the bottom left of the image is the main power port. In this port, the screw on the far left is the 0-32V input. The screw in the middle is the ground connection, and the screw on the far right is the 5V in/out. If the input voltage to the driver exceeds 12V, the jumper above the three-screw port has to be removed and the logic on the chip has to be powered externally from the 5v in/out port. This is to prevent the input voltage from frying the internal regulator within the chip. Since our input voltage is ~6V, the jumper is left in place, and the 5V in/out port becomes a 5V output that is used to power the bluetooth module. The two-screw ports to either side of the driver are the DC motor connections.
***
### Wheel Encoders
![encoder](https://github.com/campbeb6/Bluetooth_Robot/blob/master/wiki_images/encoder1.jpg?raw=true)
The wheel encoders used for this project are infared break beam sensors connected to a breadboard. It has a 5V input(green), ground(blue), and output(purple). The output is a digital HIGH when the beam is not broken, and a digital LOW, when the beam is broken by the encoder disks. The encoder sensors are connected to the 5V and Vin pins of the arduino for power. The output pins are connected to interrupts 2 and 3 on the Arduino(pins 21 and 20 respectively). They are connected to the interrupt pins so the distance each wheel has travelled can be tracked while the program is still running. The view of the encoder disks and breakbeam sensors can be seen in the image below.
![encoder2](https://github.com/campbeb6/Bluetooth_Robot/blob/master/wiki_images/encoder2.jpg?raw=true)
***
### HC-05 Serial Bluetooth module
![bluetooth](https://github.com/campbeb6/Bluetooth_Robot/blob/master/wiki_images/bluetooth.jpg?raw=true)
The inputs and outputs of the bluetooth serial chip can easily be seen in the image above. The VCC pin on the chip is connected to the 5V out pin on the motor driver because the power pins on the arduino were used by the wheel encoder chips. The bluetooth chip is set at a default baud rate of 9600. The Tx and Rx pins on the chip are connected to the Rx0 and Tx0 pins on the Arduino respectively.  The bluetooth module recieves serial data from the PC and immediately relays it to the Arduino. 
*** 
### Arduino Mega
![arduino](https://github.com/campbeb6/Bluetooth_Robot/blob/master/wiki_images/arduino2.jpg?raw=true)
The arduino mega is the main controller of the robot. It recieves the data from the bluetooth module and wheel encoders, and processes that data to know what signals to send to the motor driver. It is powered by a 4AA in series through the barrel plug. The data IO pins can easily be seen in the image above. 

From left to right:
* grey wire: (left wheel encoder, interrupt2, pin 21)
* purple: (right wheel encoder, interrupt3, pin 20)
* white: (bluetooth Tx, arduino Rx0, pin 0)
* white: (bluetooth Rx, arduino Tx0, pin 1)
* yellow: (right wheel speed, pin 5, PWM capable)
* yellow and blue: (right wheel directional, pins6-7, PWM capable but not necessary)
* green: (left wheel directional, pins10-11, PWM capable but not necessary)
* purple: (left wheel speed, pin 12, PWM capable)

Not shown are the power and ground pins

Arduino code breakdown can be found here: [LINK](https://github.com/campbeb6/Bluetooth_Robot/wiki/Software:-Robot)
***
###PC 
The PC takes user input via the GUI and sends the appropriate instructions to the robot, the PC determines when the instructions are executed, and the robot executes the instructions as soon as it receives them. 

PC code breakdown can be found here: [LINK](https://github.com/campbeb6/Bluetooth_Robot/wiki/Software:-PC)


  
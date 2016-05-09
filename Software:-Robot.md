Full Arduino Code can be found here: [LINK](https://github.com/campbeb6/Bluetooth_Robot/tree/master/Added_Value/final_arduino)
### How It Works
The Arduino is the brain of the robot. It has to coordinate its own movement by sending signals to the motor driver based on the data it is receiving from the wheel encoders and the bluetooth module. 

The Arduino code is designed so that it executes the instructions received through the bluetooth module as soon as it receives them, unless another instruction is currently being executed. 
***
### Motor Driver methods
The motor driver code I used for this project was taken straight from my Midterm project. In order to simplify the motor driver controls, I created some helper methods. Here is the initialization. The numbers for the pins are described in the arduino section of the hardware page: [LINK](https://github.com/campbeb6/Bluetooth_Robot/wiki/Hardware-Parts)
```c
int pin1 = 10;
int pin2 = 11;
int pin3 = 6;
int pin4 = 7;
int pwmL = 12;
int pwmR = 5;

void mSetup() {
  pinMode(pin1, OUTPUT);
  pinMode(pin2, OUTPUT);
  pinMode(pin3, OUTPUT);
  pinMode(pin4, OUTPUT);
  pinMode(pwmR, OUTPUT);
  pinMode(pwmL, OUTPUT);
}
```
Here is what the helper functions look like:
```c
void stopR(){
 digitalWrite(pin1, LOW);
 digitalWrite(pin2, LOW); 
}

void stopA(){
 stopL();
 stopR(); 
}

void forwardR(int spd){
  digitalWrite(pin1, LOW);
  digitalWrite(pin2, HIGH);
  analogWrite(pwmR, spd); 
}
```

These functions really simplify the motor driver controls
***
###Recieving Serial data
The robot only has to perform 4 different instructions: move forward, move back, turn left, turn right. This really simplifies data transfer. Each instruction has its own corresponding number:  1-forward, 2-back, 3-left, 4-right. The PC will send data one byte at a time. It sends a value 1-4, or a character 'f'. If the received data is 1-4, the robot executes the instruction and sends back a 7 to the PC once the instruction is complete. This is an arbitrary number and could be any byte. If the received data is not 1-4, the arduino simply sends back a 7 to the PC. This value, (7) is sent to the PC to let it know that the robot is ready to receive an instruction. Every time the interface is booted up, it connects with the bluetooth module and sends an 'f'  to the Arduino. This arbitrary charachter is designed to get a responsive (7) back from the arduino so it can start sending instructions. Here is the code that handles the input serial data from the PC and bluetooth module.
```c
void loop()
{
  if(Serial.available()){
   operation = Serial.read();
   canMove = true; 
  } 
  if(canMove){
     pulses = 0;
     pulses2 = 0;
     if(operation == 1){
       goForward();
     } else if(operation == 2){
        goBackward();
     }
       else if(operation == 3){
       turnLeft();
     } else if(operation == 4){
        turnRight(); 
     }
     Serial.write(7);
     canMove = false;
  }
}
```

As you can see, the Arduino is constantly looping, waiting to hear from the PC. Also, helper methods have been created to execute each different instruction. (`turnLeft()` , `goForward()`)
***
### Executing the Instructions
Here is where the wheel encoders and interrupts come in handy. To execute a turn instruction, we simply set the opposite wheel to go forward, while the wheel is turning, the interrupt functions are being called, which increment the count of the number of pulses counted by the wheel encoders. Every time the wheel encoder interrupt pin goes high, the function is called. 
```c
   attachInterrupt(3, counter, RISING);
```

3 corresponds to the interrupt number (pin 20), ```counter``` is the method called, and RISING means that ```counter``` is called every time the interrupt pin goes high.
```c
void counter()
 {
      pulses++;    
 }
```

the counter method increments the global variable ```pulses```.
By checking the value of ```pulses``` in our instruction helper methods, we can determine how far the wheel has traveled
```c
void goForward(){
   stopA();
   while(pulses < 100){
       if(pulses > pulses2){
          stopA();
          forwardL(lSpeed);
          delay(10);
       } else if (pulses2 > pulses) {
          stopA();
          forwardR(rSpeed);
          delay(10);
       }  else {
         forwardR(rSpeed);
         forwardL(lSpeed);
       }
   }
   stopR();
   stopL(); 
   //Serial.println(pulses);  
   pulses = 0;
   pulses2 = 0;
}

void turnRight(){
  forwardL(lSpeed);
  while(pulses2 < 55){};
  stopA();
  pulses2 = 0;
}
```

here we also see the use of the motor driver helper methods. For moving forward and backwards, we alternate between sending power to the right and left wheels. This creates a "walking" type action, but i have discovered it to be the most effective way to make the robot go straight. ```lSpeed``` and ```rSpeed``` are constant values for the speed of each motor. 

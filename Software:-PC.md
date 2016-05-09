All of the Processing code can be found here: [LINK](https://github.com/campbeb6/Bluetooth_Robot/tree/master/Added_Value/final_processing)
***
### How It Works
The main job of the processing program is to create the user interface. The processing code creates the GUI, and also controls when instructions are executed by the robot. The code draws the interface based on global variables that change based on the state of the GUI, and the users selections. I would recommend looking up the interface before trying to understand this code. For more information on the interface and its functionality, go here: [LINK](https://github.com/campbeb6/Bluetooth_Robot/wiki/Interface)
***
### Serial Data
The processing sketch connects to the bluetooth module via the serial COM ports on the PC, processing has a very easy way to access these ports.
```processing
printArray(Serial.list());
myPort = new Serial(this, "COM15", 9600); 
```

```Serial.list()``` shows all of the serial ports currently available

"COM15" is the name of the port where the bluetooth module is

now, we can easily send serial data to the bluetooth module in a way very similar to the arduino language

```processing
myPort.write('f');
```

we send a character to the arduino when the interface is booted up in order to make sure that it is ready to receive instructions. The arduino will send a byte of data, more specifically, a 7, to notify that it is prepared to execute instructions. The interface will not send values if a 7 is not read from the serial buffer.

```processing
void sendValue(){
  if(myPort.available() > 0 && operations.size() > 0){ //if there is serial data available and there is data to send
    if(myPort.read() == 7){
      delay(1000);
      myPort.write(operations.get(0)); //send value
      operations.remove(0);
      delay(20);
      drawOpList();
    }
  }
}
```

above is the method that sends the instructions to the arduino, notice the conditional that will not send data unless a 7 is detected.
***
### Drawing the interface
Helper methods found [here](https://github.com/campbeb6/Bluetooth_Robot/blob/master/Added_Value/final_processing/drawFunctions.pde) employ the use of basic methods from the processing [reference](https://processing.org/reference/) to draw the interface. The interface changes based on global variables that store the current state of the interface, the current program created by the user, as well as the current operations that are left to execute.

```processing
void drawButtons(){
```

draws the "buttons" that the user uses to control the interface. These bounds of theses buttons are represented by a white rectangle. The buttons' shapes are drawn on top of their buttons, the shapes are stored as .svg files in the [data](https://github.com/campbeb6/Bluetooth_Robot/tree/master/Added_Value/final_processing/data) folder, and are loaded into PShape objects when the GUI starts up:

```processing
PShape play;
play = loadShape("play.svg");
```

The current "program" and "operations" global ArrayLists are drawn using:

```processing
void drawProgram(){
void drawOpList(){
```
***
 




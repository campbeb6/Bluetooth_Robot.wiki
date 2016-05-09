### Robot
***
I added wheel encoders which gives the robot the ability to control its motion much better by being able to track how far the wheels travel. I separated the two battery banks, so the motor driver and Arduino now have their own individual power sources.  
***
### Arduino Code
***
Had to add the use of interrupts from my midterm. I borrowed the interrupts code from this [tutorial](https://sites.google.com/site/myscratchbooks/home/projects/project-11-infrared-speed-sensing-module), which ended up being about ten lines of code since I didn't use any of their "rpm" code. I used the same motorDriver helper methods. I remade the serial protocol. Before, I would have to reset the arduino ever time I restarted the processing sketch, now I can restart the processing sketch after making an edit without having to retrieve the robot to reset the arduino. The Serial data transfer was actually slightly simpler due to the fact that data is only sent one byte at at time. I had to create the methods ```goForward()``` and ```turnRight()``` etc. which is where the bulk of the new Arduino code came from. Despite the fact that the Arduino code required a lot of troubleshooting, it actually turned out quite simple and elegant in the end.
***
### Processing Sketch
***
This is where the bulk of the work for this project was at for me. Besides the Serial data transfer from the midterm, all of this code was written from scratch only using only the Processing reference page. 
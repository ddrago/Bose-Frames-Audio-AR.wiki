This section is intended to act as a journal of my progress during the project. It contains both problems encountered, solutions found and general thoughts. 

### 10/10/21
Until now and still I can't get to have the Unity Bose Frames SDK work, so instead I am using the source code of this guy online that open sourced his stuff. Now I can access motion sensor data and gesture data. 

### 17/10/21
Attempting to simulate gaze-tracking-controlled mouse cursor. In so far, with 2 hours in, we have a bit of progress. I realized thanks to a paper that we don't need to use the variable "roll" and that there is a handy function to replicate gaze tracking from head tracking. I still have to test it though. 
Furthermore, I am now testing just normal head tracking, in particular with just yaw, and I am using various formulas: 

* gazeX = yaw  //each drastic head movement produces an obviously small change in the cursor position
* gazeX = (yaw + PI)*(windowWidth/(2*PI))  //the 360 degrees head movement is transformed into a movement from the start to the end of the screen width
* gazeX = (yaw + leftViewAngle)*(windowWidth/(rightViewAngle - leftViewAngle)) //A smaller angle view is mapped into a movement from the two extremes of the screen width. 

However, here I encountered a problem! Where the Frames place the 0 degree of yaw does not seem to be consistent! 
More experimenting needs to be conducted to understand if there is a criteria and whether I can somehow manually adjust it just like in the Unity Demo. 
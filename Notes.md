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

Extra problem. Apparently at least the yaw continuously increases over time despite the device not moving at all. 

A new question came to my mind: throughout this time I assumed the ui to be egocentric. But how do we make the UI be smart and know where the body of the user is oriented towards? Because if we do not keep track of that, the egocentric display will either be arbitrarily placed at a random angle from the user's orientation or be surrounding the user, "wrapping" around them. Either option would be rather problematic were the user to use the UI while walking somewhere! How do we solve such an issue? TODO: check whether there are solutions to smartly re-orient the device as the user moves. TODO2: develop a conversational interface in the meanwhile, since this would not rely on user movement/orientation at all. 

### 22/10/21
Meeting with Steve was really helpful. He made me notice how the current prototype and idea I was working on wasn't at all a failure! I assumed that, because you move around the city, having an exocentric/egocentric menu that the user can navigate through with via head-tracking (where the menu is at a fixed distance from the user but at a variable angle) would be useless, as, moving around the city, you also change the direction of your head, making head-tracking inconsistent. However, he argued that the interface might be recalibrated via a gesture, and that the interface might communicate its position to the user via the use of a 3D positioned-sound. If the menu is positioned in a 180 deg range quadrant of the user's 360 space, then the user might hear the menu-locator noise behind them if they were to head in the opposite direction the menu is currently orientate towards. Then, if the user were to act a particular gesture, the menu might reposition itself in front of the user. 
This is a great idea, and it may be realized using Google's [Resonance SDK](https://gamefromscratch.com/hands-on-with-google-resonance-audio/ ). Though I still need to test the latter to see if it works. 

Furthermore, he approved my idea to focus my project on a particular goal: **Develop 3 possible UIs: A Head-tracking-based one, a Conversational Interface-based one and a Gesture-based one. Then, test them and compare them, to highlight the possible advantages of each.**

Finally, he recommended me to focus on both literature review *and* prototype development at the same time, rather than just doing the prototype as I have been. 

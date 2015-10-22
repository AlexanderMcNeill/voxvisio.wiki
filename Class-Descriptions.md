# Class descriptions
Here is a basic overview of the operation and functionality of the custom classes within the project

### ControlState
![](http://i.imgur.com/bErmZfF.png) 
The ControlState class provides the abstract framework for both of the state classes (Dictation and command).
It allows the MainEngine to pass in all of the data is receives from voice and eye events and have them processed according to which state the system is in.
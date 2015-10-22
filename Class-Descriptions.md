# Class descriptions
Here is a basic overview of the operation and functionality of the custom classes within the project

### ControlState
<img align="right" src="http://i.imgur.com/bErmZfF.png">


The ControlState class provides the abstract framework for both of the state classes (Dictation and Command).
It allows the MainEngine to pass in all of the data is receives from voice and eye events and have them processed according to which state the system is in.

### DictationState

The DictationState takes the voice and eye input and types any spoken words out on the keyboard simulator.

### CommandState

The CommandState listens for spoken words, and when it hears one it refrences the word against a list of commands. If any of those commands have that word as their command word, the CommandState will call that command's RunCommand method.
_Utilities Classes - These classes are ones that are imported from places like NuGet_   


# InputSimulator
The Input simulator takes in a `VirtualKeyCode` and the sends to the system a simulated key press of that keyboard or mouse key.   
NB: The system provides keys from keypress events as `Keys`, the `KeysConverter` class can be used to convert between the two.   

# Json
For Json we use the Json.NET libraries.    
The syntax for it is simple enough, and documentation for it can be found on their [webpage here](http://www.newtonsoft.com/json).

# Windows Speech Recognition
Windows speech recognition is used to process our sound data into text and commands. To use the speech library you will need to add it to your projects references, you will find it as system.speech in the framework tab.

For information for on how to work with the speech recogniser see Microsofts documentation on it [here](https://msdn.microsoft.com/en-us/library/hh378426(v=office.14).aspx)
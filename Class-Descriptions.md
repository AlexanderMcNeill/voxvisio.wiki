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




***

<img align="right" src="http://i.imgur.com/3txo3fH.png">


### EventSingleton

The EventSingleton class contains two timers that can be registered to for different uses.

The first timer is the update timer, which should be used for any methods that you need to run repeatidly to update or check the state of something.

The second timer is the draw timer, which is used for drawing objects to the form. If you don't want to specifically write all of your own draw methods, I'd recommend that you implement the Overlay interface and register your item's draw to the OverlayForm's list of overlays which will draw it to the screen and make sure the graphics remain on top.

It also provides the events for the Eyex eye fixation data events and the windows voice events.
***
### SharedObjectSimulator <img align="right" src="http://i.imgur.com/OAmtmN4.png">

The SharedObjectSimulator holds the keyboard simulator instance, so that the same simulator is used for all interaction processes to avoid any possible issues that could arise from multiple of them working at the same time.
<br/>
<br/>
<br/>``
***
### SettingsSingleton <img align="right" src="http://i.imgur.com/C9Tx1PA.png">
The SettingsSingleton holds all of the shared data settings for use throughout the program.
This class is responsable for the loading, saving, and holding of all of the available commands that the system uses. It keeps a list (using the command interface) of all commands that are currently loaded into the system.

The class loads all of the of the commands from a json file ,which a default version is stored in the programs resources, and a working version is created in the same directory as the program's .exe after the first time the program is run.

It also contains an onChange event that triggers when the list of commands are changed, so that any relevant elements (like the settings gui's list of commands) can be changed if required.

***
<img src="https://i.imgur.com/9PPDXnl.png">
### iFixation Interface 
The fixation interface provides 3 methods:
* GetFixationLocation - This should provide the location on the screen where the user has clicked.
* GetFixationPhase    - This provides the phase of the fixation (  fixation in progress, or finished )
* SetFixationFinished - Used to change a fixation in progress to a finished one.

### Fixation class
The fixation class implements the iFixation interface, it stores the fixation's location and the phase of the fixation, and provides methods for getting and manipulating data that needs to be changed.

***
<img align="right" src="https://i.imgur.com/228AobD.png">

### Command Interface
The Command Interface provides a standard access method to all of the different command types. Each command type requires a name which differentiates it from all of the others which is provided by the  eCommandType enum. It requires the class to provide a method to save and load from json. It also provides a run method that all commands that will be run when the command's command word is spoken.

### Voice Command
The voice command is the base command. 
When the user speaks the command word associated with the word, the command will run the keycombo associated with it which will press all of the keys that it holds, this can be things like a mouse click or a keyboard shortcut.
   
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

### Key Press Command <img align="right" src="https://i.imgur.com/AYaUW96.png">

The key press command is a more specilized command.
It is aimed mainly towards people who may not be able to use a keyboard and mouse, so would benefit from the use of the system, but are able to press a single key that they have access to. This allows them to tie this key to a command, like for example clicking the mouse.
<br/>
<br/>
### Open Program Command

The open program command holds an address to an exe on the computer.    
When the command is triggered via a voice keyword the command will launch the .exe file that it is pointed at.
<br/>
<br/>
### eCommandType
The eCommandType enum is used to indicate the phase that the fixation is currently in.
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
### KeyCombo <img align="right" src="https://i.imgur.com/R7EaPdy.png">
The KeyCombo class is the way that the commands store their key combination.
It holds a list of VirtualKeyCode objects, and an inputsimulator that is used to run the actual keypresses.
It will press down every key held inside of it's list and then release them all, which means that any keys in the list will be pressed in combination, with the exception of mouse clicks, which will happen as the other keys are pressed down.
<br/>
<br/>
<br/>
<br/>
***
### EventList<T> <img align="right" src="https://i.imgur.com/rRneIEl.png">
The event list is a child of the List class that provides an onchange method that is fired whenever it's Add, Remove, or RemoveAt methods are used.

<br/>
<br/>
<br/>
***
### KeyTranslator <img align="right" src="https://i.imgur.com/SDgJ0lw.png">

The KeyTranslator class is a simple utility class for converting a VirtualKeyCode to and from it's string representation.

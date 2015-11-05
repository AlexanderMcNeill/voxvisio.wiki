*This page takes you through the steps of extending current features and adding them to the current architecture of the system.*

# Adding a new State
The current states in the system are dictation mode and command mode. If you are wanting to add another state that ensures that its logic it completely isolated from the other states follow these steps.

First add a new class for your state to the states folder, this should automatically make sure it is in the correct namespace. If you do not want to create the class in the states folder make sure you import the states namespace.

Next extend the ControlState interface to ensure you have all the needed methods to interact with our system. Visual studio should add all of the necessary method stubs for you.

Now add all the needed logic and objects for you state. Things you should note while doing this are:
* The states are created once and enabled and disabled as the system switches between the states. The system does this by calling each state's start and stop methods as needed.
* The VoiceInput and EyeInput methods are called through an event firing in the MainEngine class

# Adding a new Command

# Adding a new Complex Command

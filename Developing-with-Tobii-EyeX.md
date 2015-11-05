Tobii provides a relatively simple interface to access its fixation data.   
The main class you require will be the EyeXHost, which has a standard initialization.   
Once you have set that up, you can register the fixation data stream events to a method like this:   
`eyex = new EyeXHost();`           
`eyex.CreateFixationDataStream(FixationDataMode.Sensitive).Next += (s, e) => fixationEvent(CreateFixation(e.EventType, (int)e.X, (int)e.Y));`

This will provide the x and Y of the fixation events when they occur, and the fixation event type which are 
FixationDataEventType.Begin, FixationDataEventType.End , FixationDataEventType.Data.

You then start reading events with `eyex.Start();`, and you're ready to go!     

For more information, their .Net developer guide can be found [here](http://developer-files.tobii.com/wp-content/uploads/2015/08/Developers-Guide-DotNet.pdf)


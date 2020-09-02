The Invisible Connections/Cable Normalling module shows you how to pick up values from Jacks on the IO panel if you don't have a jack connected to one of your module's inputs.
This simplifies the use of your module for users - particularly if you are developing instruments. 

![An image of the Invisible Connections Cable Normalling Module](images/Invisible Connections Cable Normalling/Invisible Connections Cable Normalling.jpg)

## Functionality

The module shows the following functionality:
- How to pick up "IO Panel" jack values if a jack is not connected
- How to change the UI, depending on whether or not a jack is connected.
    - (I'd suggest this, given it may not be clear where control signals are coming from if a jack is not connected) 
    
The values that update in the light blue counter labels are there to show state change only and, for the midi and poly controls, don't necessarily reflect useful information. 

Note that in the VMD Debugger, IOPanel_Velocity seems to be non functional. Publishing the module gets this to work.

### Picking up MIDI IO Panel jack values

Where the module's input midi jack is not connected, the (VoltageModule)GetIOPanelMIDIMessages function should be called to get Midi messages on the IO Panel:

```java
	ArrayList<ShortMessage> midiMessages = 
             midiInputJack1.IsConnected() ? 
                midiInputJack1.GetMessages() :
                GetIOPanelMIDIMessages();
```

### Picking up Mono IO Panel jack values

Where the module's input jack is not connected for Pitch, Gate, Trig etc, the (VoltageModule)GetIOPanelValue(IOPanelValues type) function  should be called to get the current value of the jack from the IO Panel.
The type parameter refers to the IOPanelValues enum. The values can be viewed in the Source Code -> Library -> Enumerations -> IOPanelValues list.

The following example code gets the Pitch value of the IO Panel input jack.

```java
      double pitch = pitchInputJack.IsConnected() ?
         pitchInputJack.GetValue() :
         GetIOPanelValue(IOPanelValues.IOPanel_Pitch);
```


#### Picking up Poly IO Panel jack values

The module's input poly jacks are managed in a similar manner to the mono jacks, but noting that the (VoltageModule)GetIOPanelPolyValue(IOPanelPolyValues type, channel) function should be called.

The type parameter is a poly enum variant of the mono enum - IOPanelPolyValues. The values can be viewed in the Source Code -> Library -> Enumerations -> IOPanelPolyValues list.

The following example code gets iterates the Pitch value of the IO Panel poly input jack.

```java
    for (int channel = 0; channel < GetNumberOfPolyVoices(); channel++) {
      
         // Poly Pitch received from connected jack otherwise IO Panel
         double channelPitch =
            (polyPitchInputJack.IsConnected() ?
               polyPitchInputJack.GetPolyValue(channel) :
               GetIOPanelPolyValue(IOPanelPolyValues.IOPanel_PolyPitch, channel));
               
```

### Changing rectangle borders to a different colour when jack's connections change.

I coded the module to indicate whether or not the jack was connected by updating the border of the jack's label to gray (jack is connected) or blue (jack is not connected, so therefore coming from IO).
A smarter designer, would also change the arrow, but I ran out of time :).

```java
    // disconnectedColor is blue to indicate that the IO Panel is connected
    final Color disconnectedColor = new Color( 0, 32, 167, 255 );
    
    // connected color is grey to indicate that the IO panel is not connected
    final Color connectedColor = new Color( 167, 167, 167, 255 );
    
    ...

    fromHostRectangle.SetBorderColor(midiInputJack1.IsConnected() ? connectedColor : disconnectedColor);
```
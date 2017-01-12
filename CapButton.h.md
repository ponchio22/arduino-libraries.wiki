The **CapButton.h** class is an extencion from CapSense.h and Button.h to use a capacitive sensor as a button.

This class uses two pins to send a recive capacitive signal.

You can use all button.h functions to handle sensor as a button.

> It includes the same features of Button.h such as antibounce time, handle multiple clicks, on releasae events, etc.

##Inheritance Hierarchy
CapButton > [Button.h](https://github.com/ponchio22/arduino-libraries/tree/master/Button)  
CapButton > [CapSense.h](https://github.com/ponchio22/arduino-libraries/tree/master/CapSense)

##Methods:

void **setEnabled**(boolean enabled)
> Enable or disable the events triggered on the action detection

void **setLongPressTime**(long time);
> Set the long press time, the parameter should be entered in seconds

boolean **getEnabled**();
> Gets the current enabled status

long **getLongPressTime**();
> Get the currently set long press time

##Events:

void **onClick**(handler);

void **onPress**(handler);

void **onDoubleClick**(handler);

void **onLongPress**(handler);

void **onMultipleClick**(handler);

void **onRelease**(handler);

##Usage:

Just create the object with the number of pins you want to use as arguments.
now you can handle the actions of the CapButton when is clicked, released, has a long press or multiple clicks.

eg.
``` c++
int SendSignalPin = 4;
int ReciveSignalPin = 5;

CapButton capbutton1 = CapButton(SendSignalPin, ReciveSignalPin);

void setup() {
     capbutton1.onClick(handleClick);
}

void loop() {
     capbutton1.monitor();
}

void handleClick() {
    //Action to do on click here
}

```

The **Button.h** class is used to control the actions of a button connected to a digital input.

> The features include antibounce code, handles multiple click, on release events, etc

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

Just create the object with the number of pin you want to use as an argument.
now you can handle the actions of the button when is clicked, released, has a long press or multiple clicks.

eg.
``` c++
int buttonPin = 4

Button button1 = Button(buttonPin)

void setup() {
     button1.onClick(handleClick);
}

void loop() {
     button1.monitor();
}

void handleClick() {
    //Action to do on click here
}

```
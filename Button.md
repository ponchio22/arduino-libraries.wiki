The **Button** class is used to control the actions of a button connected to a digital input.
> The features include antibounce code, handles multiple click, on release events, long press, etc.


##Inheritance Hierarchy
None

##Constructors

**Button**(int pinNumber);
> Creates a new button instance using the pin given as a parameter

##Methods

**monitor**() 
> Check for the changes on the digital input, this method should be in the main loop of the arduino code.

**setEnabled**(boolean enabled)        
> Enable or disable the events triggered on the action detection    

**setLongPressTime**(long time)        
> Set the long press time, the parameter should be entered in seconds 

boolean **getEnabled**()               
> Gets the current enabled status

long **getLongPressTime**()            
> Get the currently set long press time

##Events

void **onClick**(handler)
> Calls the handler function passed every time the button has been clicked (press and release)

void **onPress**(handler)
> Calls the handler function passed every time the button is pressed

void **onDoubleClick**(handler)
> Calls the handler function passed every time a double click is detected

void **onLongPress**(handler)
> Calls the handler function passed every time a button long press is detected, the time can be modified with the method **setLongPressTime**

void **onMultipleClick**(handler)
> Calls the handler function passed every time a multiple button click is detected, the quantity of clicks is returned as the first parameter of the handler function

void **onRelease**(handler)
> Calls the handler function passed every time the button has been released

##Examples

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
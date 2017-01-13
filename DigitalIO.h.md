**DigitalIO** class is used to handle a digital input or output.  
it needs the number of pin that will be used as an argument.

>The features include onOnstate, onOffState and onToggle handlers also monitor, getCurrentState and getIsOn Methods.

##Inheritance Hierarchy
DigitalIO > [IO](https://github.com/ponchio22/arduino-libraries/tree/master/IO)

##Constructors

**DigitalIO**(int pinNumber);
> Creates a new DigitalIO instance using pin number that will be used as an argument.

##Methods

**monitor**() 
> Check for the changes on DigitalIO instance, this method should be in the main loop of the arduino code.

**getIsOn**()        
> Returns a boolean value that indicate if output is HIGH or LOW (true for HIGH).  

##Events

void **onOnState**(handler)
> Calls the handler function passed every time the DigitalIO detects a HIGH value.

void **onOffState**(handler)
> Calls the handler function passed every time the DigitalIO detects a LOW value.

void **onToggle**(handler)
> Calls the handler function passed every time the DigitalIO detects a change on it's value.

##Examples

Just create the object with the number of pin you want to use as an argument.
now you can handle the actions of the DigitalIO when a change is detected or request it's value.

eg.
``` c++

DigitalIO DOutput = DigitalIO(5);

void setup() {
     Serial.begin(9600);
     DOutput.onOnState(handleOnState);
}

void loop() {
     DOutput.monitor();
     if(DOutput.getIsOn()){
        Serial.println("pin is HIGH");
     }
}

void handleOnState() {
    //Action to do when output is on ON state.
}

```
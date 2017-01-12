The **AnalogInput** class is used to control the analogic inputs of the arduino.  
>The features include onChange handler, getValue and monitor functions.

##Inheritance Hierarchy
AnalogInoput > [AnalogIO](https://github.com/ponchio22/arduino-libraries/tree/master/AnalogIO)

##Constructors

**AnalogInput**(int pinNumber);
> Creates a new AnalogInput instance using pin number that will be used as an argument.

##Methods

**monitor**() 
> Check for the changes on the AnalogInput, this method should be in the main loop of the arduino code.

**getValue**()        
> Read the value in the AnalogInput pin.  

##Events

void **onChange**(handler)
> Calls the handler function passed every time the AnalogInput detects a change in it's value.

##Examples

Just create the object with the number of pin you want to use as an argument.
now you can handle the actions of the AnalogInput when a change is detected or request it's value.

eg.
``` c++
int value;

AnalogInput Analog1 = AnalogInput(A1);

void setup() {
     Serial.begin(9600);
     Analog1.onChange(handleChange);
}

void loop() {
     Analog1.monitor();
     value = Analog1.getValue();
     Serial.println(value);
}

void handleChange() {
    //Action to do when a change is detected.
}

```
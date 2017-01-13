The **DigitalInput** class is used to create an object connected to a digital input and handle it using DigitalIO class methods.
>The features include use same handlers of DigitalIO class.

##Inheritance Hierarchy
DigitalInput > [DigitalIO](https://github.com/ponchio22/arduino-libraries/blob/master/DigitalIO.h)

##Constructors

**DigitalInput**(int pinNumber);
> Creates a new DigitalInput instance using pin number that will be used as an argument.

##Methods

**monitor**() 
> Check for the changes on the AnalogInput, this method should be in the main loop of the arduino code.

##Examples

Just create the object with the number of pin you want to use as an argument.
now you can handle the actions of the DigitalInput when a change is detected or request it's value.

eg.
``` c++
DigitalInput DInput1 = DigitalInput(5);

void setup() {
     Serial.begin(9600);
}

void loop() {
     Analog1.monitor();
     if(DInput.getIsOn()){
        Serial.println("input is ON");
     }
}
```
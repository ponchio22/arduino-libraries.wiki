The **DigitalOutput** class is used to control a digital pin the arduino as an output.  
>The features include TurnOn, TurnOff, toggle and monitor actions, onRepetitionsCompleted event and pulse,blink, startRepetitions, stopRepetitions and some other methods.

##Inheritance Hierarchy
DigitalOutput > [DigitalIO](https://github.com/ponchio22/arduino-libraries)

##Constructors

**DigitalOutput**(int pinNumber);
> Creates a new DigitalOutput instance using pin number that will be used as an argument.

**DigitalOutput**(int pin,long timeOn,long timeOff);
> Creates a new DigitalOutput instance using pin number that will be used, time that output will be on and time that will be off as an arguments.

##Methods

**monitor**() 
> Check for the changes on the DigitalOutput, this method should be in the main loop of the arduino code.

**turnOn**()        
> Turn the value of the pin output as HIGH.

**turnOff**()
> Turn the value of the pin output as LOW.

**toggle**()
> Change the value of the pin output to HIGH if it is on LOW and same the other way.

**setTimeOn**(long timeOn)
> Set the time that the output will be on when repetition function is called. Argument Time is on milliseconds.

**startRepetitions**(int maxTimes, long timeOn, long timeOff)
> Start a procces of repetitions using number of times it will repeat, time that will be on and time that will be off as an arguments. Time on and time off are on milliseconds.

**stopRepetitions**()
> Stop the procces of repetitions even if the number of repetitions is not completed yet.

**blink**()
> Start a procces of "blinking" undefinedly.

##Events

void **onRepetitionsCompleted**(handler)
> Calls the handler function passed every time the seted number of repetitions are completed.

##Examples

Just create the object with the number of pin you want to use as an argument.
now you can handle the actions of the DigitalOutput when a change is detected or request it's value.

eg.
``` c++
DigitalOutput DOutput1 = DigitalOutput(5);

void setup() {
     
}

void loop() {
     DOutput1.monitor();
     DOutput1.turnOn();
}
```
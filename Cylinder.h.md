**Cylinder.h** is used to give actions to a cylinder press. also set some parameters such set the time it'll be pressing or read the status of the cylinder.  
Cylinder is connected to a digital output. you must indicate with an argument the number of pin where is connected when creating the object.

>The features include set time on, action methods on started and off started, paused, paused statuts, etc.

##Inheritance Hierarchy
>Cylinder > [DigitalOutput.h](https://github.com/ponchio22/arduino-libraries/tree/master/DigitalInput)

##Constructors

**Cylinder**(int pin);
>Creates a new cylinder instance using selected pin.

**Cylinder**(int pin,long timeOn,long timeOff);
>Creates a new cylinder instance using selected pin and setting the time that will be on and off.

**Cylinder**(int pin,long timeOn,long timeOff,long travelOnTime,long travelOffTime);
>Creates a new cylinder instance using selected pin, set the time that will be on, off and the time that will wait the press to be completly closed and open.

##Methods

**monitor**() 
> Check for the changes on the digital output, this method should be in the main loop of the arduino code.

**turnOn**()        
> Give the order to start pressing.   

**turnOff**()        
> Give the order to stop pressing.

**setPaused**(boolean paused)               
> Give the order to pause and do not do any action until is unpaused.

boolean **getPaused**()            
> Get the current state of the press (paused or not) as a boolean.

**setTravelOnTime**(long travelOnTime);
>set the time that press will wait until is completly closed.

**getTravelOnTime**();
>Get the time that press will wait until is completly closed.

**setTravelOffTime**(long travelOffTime);
>set the time that press will wait until is completly open.

**getTravelOffTime**();
>get the time that press will wait until is completly open.

##Events

void **onTravelOnStarted**(handler)
> Calls the handler function passed every time the press start pressing.

void **onTravelOffStarted**(handler)
> Calls the handler function passed every time the press stop pressing.

##Examples

Just create the object with the number of pin you want to use as an argument.
now you can handle the actions of the press when is activated.

eg.
``` c++
int pressPin = 4
Cylinder C1 = Cylinder(pressPin)

void setup() {
     C1.onTravelOnStarted(handleStart);
}

void loop() {
     C1.monitor();
     C1.turnOn();
     Delay(5000);
     C1.turnOff();
}

void handleStart() {
    //Action to do when press is started.
}

```
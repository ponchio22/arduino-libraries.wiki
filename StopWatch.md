**StopWatch.h** class is used to count time with seconds, minutes, hours and days. No argument is required to create the object. 
>The features include get how many seconds/munutes/hours/days has passed since the start function was called.  
>**NOTE: when seconds get to 60 they return to 0 and add +1 to minutes. same process to minutes/hours and hours/days (counting 24 hours for a day).**

##Inheritance Hierarchy
None

##Constructors

**StopWatch**();
> Creates a new StopWatch instance.

##Methods

**monitor**() 
> Check for the changes on StopWatch instance, this method should be in the main loop of the arduino code.

**start**()        
> Start the watch to count time.    

**stop**()        
> Stop counting time.

**reset**()               
> Return the values of seconds-minutes-hours-days to 0.

##Events

void **onReset**(handler)
> Calls the handler function passed every time the watch has been reseted (calling function reset).

void **onStarted**(handler)
> Calls the handler function passed every time the watch is started (calling the function start).

void **onStopped**(handler)
> Calls the handler function passed every time the watch is stopped (calling the function stop).

void **onChange**(handler)
> Calls the handler function passed every time the watch detects a change on it's values.

##Getters

**getSeconds**()
>Get the value of seconds.

**getMinutes**()
>Get the value of minutes.

**getHours**()
>Get the value of hours.

**getDays**()
>Get the value of days.

##Examples

Just create the object.  
now you can handle the actions or request time of the watch.

eg.
``` c++

StopWatch watch1 = StopWatch();
int seconds;

void setup() {
     Serial.Begin(9600);
     watch1.onStop(handleStop);
     watch1.start();
}

void loop() {
     watch1.monitor();
     seconds = watch1.getSeconds();
     Serial.println(seconds);
}

void handleStop() {
    //Action to do when watch is stopped
}

```
**CapSense** class is used to measure capacitivity with a capacitive sensor.

##Inheritance Hierarchy
None

##Constructors

**CapSense**(uint8_t sendPin, uint8_t receivePin);
> Creates a new CapSense instance using the pins to send and recive signals.

##Methods

**capSense**(uint8_t samples)        
> Measire the capacitivity using the number of samples as an argument.

##Examples

Just create the object with the number of pins you want to use as an argument.  
now you can measure capacitivity just calling the function to measure.

eg.
``` c++
int sendSignalPin = 4;
int reciveSignalPin = 5;
int measurement;

CapSense Sensor1 = CapSense(sendSignalPin, reciveSignalPin);

void setup() {
     Serial.begin(9600);
}

void loop() {
     measurement = Sensor1.capSense(50);
     Serial.println(measurement);
}

```
## INA226();

The INA226 class instantiation has no parameters and does not actually perform any actions. The [begin()](https://github.com/SV-Zanshin/INA226/wiki/begin()) function call does all of the heavy lifting and initialization. This split is done since a number of the initialization functionality might not have been defined at the point in time that the INA226 class is instantiated, this is part of the way that the Arduino IDE works and there is no control of that from the programmer's side.

***

### Example:
    INA226_Class INA226(); // instantiate the class
    /* Program code follows */
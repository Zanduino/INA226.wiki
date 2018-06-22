## INA226();

:bangbang: This library is now deprecated and has been replaced by the [INA](https://github.com/SV-Zanshin/INA) library. All existing INA226 functionality and functions have been implemented :bangbang:     
    
The INA226 class instantiation has no parameters and does not actually perform any actions. The [begin()](https://github.com/SV-Zanshin/INA226/wiki/begin()) function call does all of the heavy lifting and initialization. This split is done since some of the initialization functionality might not have been defined at the point in time that the INA226 class is instantiated, this is due to the way that the Arduino IDE works and there is no control of that from the programmer's side.

***

### Example:
    INA226_Class INA226(); // instantiate the class
    /* Program code follows */
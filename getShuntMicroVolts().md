## getShuntMicroVolts([wait]);

This function returns the shunt voltage in units of microvolts. The INA226 has an internal accuracy of 2.5 μV for shunt measurements giving a range from +81.92 to -81.91. The shunt voltage is returned as a nsigned 16-bit integer. The optional boolean parameter, when set to "true", will wait for any active conversions to complete before returning the new value. If the system mode is set to triggered measurements rather than continuous ones (see [setMode()](https://github.com/SV-Zanshin/INA226/wiki/setMode()) for details) then the next measurement is triggered by this read.

This value is directly read from the INA226 registers and is not affected by the settings for calibration given in the [begin()](https://github.com/SV-Zanshin/INA226/wiki/begin() function call.

***

### Example:

    INA226_Class INA226(); // Instantiate the class
    void setup() {
      INA226.begin(50,100000); // 5V bus with maximum current of 500mA
                               // A 0.1 Ohm shunt resistor generates 50mV max
    } // of setup
    void loop() {
      uint16_t ShuntMicrovolts = INA226.getShuntMicroVolts();
      Serial.print("Shunt voltage is ");
      Serial.print((float)ShuntMicrovolts/1000,3); // use floating to show
      Serial.print(" mV\n");
      delay(5000); // wait 5 seconds before next measurement        
    } // of main loop

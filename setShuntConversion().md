## setShuntConversion(Key[,deviceNumber]);

:bangbang: This library is now deprecated and has been replaced by the [INA](https://github.com/SV-Zanshin/INA) library. All existing INA226 functionality and functions have been implemented :bangbang:     
    
Set measurement time as specified below for the device given in "deviceNumber"; setting all devices if the "deviceNumber" parameter is omitted.

Measurement time for the shunt is controlled with this function, allowing the following values:

<table>
 <th>Key<br>(Binary)</th>
 <th>Measurement Time</th>
 <tr>  <td>001</td>  <td>140μs</td> </tr>
 <tr>  <td>001</td>  <td>204μs</td> </tr>
 <tr>  <td>010</td>  <td>332μs</td> </tr>
 <tr>  <td>011</td>  <td>588μs</td> </tr>
 <tr>  <td>100</td>  <td><u>1.1ms</u> (Default)</td> </tr>
 <tr>  <td>101</td>  <td>2.116ms</td> </tr>
 <tr>  <td>110</td>  <td>4.156ms</td> </tr>
 <tr>  <td>111</td>  <td>8.244ms</td> </tr>
<table>

The datasheet illustrates that longer measurement periods increase accuracy.

***

### Example:

    INA226_Class INA226(); // Instantiate the class
    void setup() {
      INA226.begin(50,100000); // 5V bus with maximum current of 500mA
                               // A 0.1 Ohm shunt resistor generates 50mV max
      INA226.setMode(INA_MODE_CONTINUOUS_BUS); // only compute bus values
      INA226.setShuntConversion(6); // set conversion time 4.156ms or 240.6 per second for all devices
    } // of setup
void loop() {
  uint16_t BusMicroAmps = INA226.getBusMicroAmps();
  Serial.print("Bus amperage is ");
  Serial.print((float)BusMicroAmps/1000,3);
  Serial.print(" mVolts\n");
  delay(5000); // wait 5 seconds before next measurement        
} // of main loop

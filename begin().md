## begin(MaxAmps, MaxShuntmV, ShuntResistance);

This function will set up the INA226 with the appropriate internal calibration setting so that the output readings for amps and watts are correct.  If the settings are entered incorrectly the readings for bus voltage and shunt voltage will remain unchanged and correct, the internal computations to derive power will be incorrect.

The INA226 uses the industry standard [I2C](https://en.wikipedia.org/wiki/I%C2%B2C) protocol for communications. Each I²C device has a unique address and this is selectable on the INA226 by setting certain pins high, low or shorting them with other pins. The [datasheet](http://www.ti.com/lit/ds/symlink/ina226.pdf) describes the possible address settings on page 18. The INA226 library will search the I²C bus for the first matching device (ignoring any subsequent devices with higher addresses) and initialize that to the default settings before computing the power calibration setting from the supplied parameters.

<table>
<th>Parameter</th>
<th>Units</th>
<th>Description</th>
<tr>
 <td>Maximum Shunt Voltage</td>
 <td>milliVolts</td>
 <td>This value is determined using <a href="https://en.wikipedia.org/wiki/Ohm's_law">Ohm's law</a>. The resistance of the shunt multiplied by the maximum expected bus amps give us the shunt voltage. The INA226 has a maximum shunt voltage of ±81.92mV so the value needs to be smaller than this in order to avoid damaging the device. Correct setting of this value is important to correctly scale the readings.</td>
</tr>
<tr>
 <td>Resistance</td>
 <td>nanoOhms</td>
 <td>The resistance of the shunt is the key factor in determining the amps and watts measured by the INA226. Since the library does not use floating point and many shunts for high-power applications have a resistance of 0.00025Ω (Ohm), so the value of the resistor in ohm needs to be multiplied by 1000000 to convert from Ohms to nanoOhms and allow entering the correct value without loss of precision.</td>
</tr>
</table>

I have a 200Amp / 50mV shunt which is initialized with begin(50,25);

***

### Example:
    INA226_Class INA226(); // Instantiate the class
    void setup() {
      INA226.begin(50,100000); // 5V bus with maximum current of 500mA
                               // A 0.1 Ohm shunt resistor generates 50mV max
                               // Note that a power resistor should be used 
                               // to dissipate any heat, 
                               // Watts = Amps² x Resistance (0.025W in this case)
    } // of setup


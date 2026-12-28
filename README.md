# LFVP Proyect
LFVP Project

LFVP Project to verify whether the content of the Git and KiCad courses has been successfully completed.

The main purpose of this project is to design an MPU (Microprocessor Unit) with all its necessary components and connections, as well as to manage the project's development and version control through this GitHub repository.

The design will include the following electronic components:

1. LDO Voltage Regulator (5V to 3.3V)

  *An LDO voltage regulator is used to provide the MPU with a stable 3.3V power supply. The following components are implemented:

  *AP2112K-3.3: LDO voltage regulator.

1 µF decoupling capacitors: Implemented according to the recommendations provided in the component's datasheet.

2. MPU – PUYA PY32F002AA15M6TU

The main processing unit is based on the PUYA PY32F002AA15M6TU microcontroller and includes the following components:

  *0.1 µF decoupling capacitor: Connected between the 3.3V (VCC) supply and GND (VSS), as required for proper operation and recommended in the datasheet.

  *Reset button: A push-button switch and a 10 kΩ resistor configured as a pull-down circuit.

  *Connection headers: Used to access the MPU signals and provide an external power connection to the PCB.

  *Programming headers: Used to connect the necessary programming interface to the MPU.

3. LED Indicators

  *LED indicators are implemented to visually verify that the power supply is working correctly at both 5V and 3.3V. They are connected using pull-up configurations.




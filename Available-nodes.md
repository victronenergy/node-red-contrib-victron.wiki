## AC Charger

The AC charger can be read with this node.

### charger

**AC Current limit (A)**  
Dbus path: `/Ac/In/CurrentLimit`, type _float_  
**AC Current (A)**  
Dbus path: `/Ac/In/L1/I`, type _float_  
**AC Power (W)**  
Dbus path: `/Ac/In/L1/P`, type _float_  
**High voltage alarm**  
Dbus path: `/Alarms/HighVoltage`, type _enum_  
* 0 - No alarm
* 1 - Warning
* 2 - Alarm


**Low voltage alarm**  
Dbus path: `/Alarms/LowVoltage`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**Output 1 - current (A)**  
Dbus path: `/Dc/0/Current`, type _float_  
**Output 1 - temperature (C)**  
Dbus path: `/Dc/0/Temperature`, type _float_  
**Output 1 - voltage (V)**  
Dbus path: `/Dc/0/Voltage`, type _float_  
**Output 2 - current (A)**  
Dbus path: `/Dc/1/Current`, type _float_  
**Battery 1 temperature (C)**  
Dbus path: `/Dc/1/Temperature`, type _float_  
**Output 2 - voltage (V)**  
Dbus path: `/Dc/1/Voltage`, type _float_  
**Output 3 - current (A)**  
Dbus path: `/Dc/2/Current`, type _float_  
**Battery 2 temperature (C)**  
Dbus path: `/Dc/2/Temperature`, type _float_  
**Output 3 - voltage (V)**  
Dbus path: `/Dc/2/Voltage`, type _float_  
**Error**  
Dbus path: `/ErrorCode`, type _enum_  
* 0 - No error
* 1 - Err 1: Battery temperature too high
* 2 - Err 2: Battery voltage too high
* 3 - Err 3: Battery temperature sensor miswired (+)
* 4 - Err 3: Battery temperature sensor miswired (-)
* 5 - Err 5: Battery temperature sensor disconnected
* 6 - Err 6: Battery voltage sense miswired (+)
* 7 - Err 7: Battery voltage sense miswired (-)
* 8 - Err 8: Battery voltage sense disconnected
* 9 - Err 9: Battery voltage wire losses too high
* 17 - Err 17: Charger temperature too high
* 18 - Err 18: Charger over-current
* 19 - Err 19: Charger current polarity reversed
* 20 - Err 20: Bulk time limit reached
* 22 - Err 22: Charger temperature sensor miswired
* 23 - Err 23: Charger temperature sensor disconnected
* 34 - Err 34: Input current too high
* 67 - Err 67: No BMS


**Charger on/off**  
Dbus path: `/Mode`, type _enum_  
* 1 - On
* 4 - Off


**Relay on the charger**  
Dbus path: `/Relay/0/State`, type _enum_  
* 0 - Open
* 1 - Closed


**Charge state**  
Dbus path: `/State`, type _enum_  
* 0 - Off
* 2 - Fault
* 3 - Bulk
* 4 - Absorption
* 5 - Float
* 6 - Storage
* 7 - Equalize
* 11 - Power supply mode
* 246 - Repeated absorption
* 247 - Equalize
* 248 - Battery safe




## AC Load

This node allows for AC load monitoring. Measuring can be done by using an energy meter and assigning it the 'ac load' role.

### acload

**L1 Current (A)**  
Dbus path: `/Ac/L1/Current`, type _float_  
**L1 Energy (kWh)**  
Dbus path: `/Ac/L1/Energy/Forward`, type _float_  
**L1 Power (W)**  
Dbus path: `/Ac/L1/Power`, type _float_  
**L1 Voltage (V AC)**  
Dbus path: `/Ac/L1/Voltage`, type _float_  
**L2 Current (A)**  
Dbus path: `/Ac/L2/Current`, type _float_  
**L2 Energy (kWh)**  
Dbus path: `/Ac/L2/Energy/Forward`, type _float_  
**L2 Power (W)**  
Dbus path: `/Ac/L2/Power`, type _float_  
**L2 Voltage (V AC)**  
Dbus path: `/Ac/L2/Voltage`, type _float_  
**L3 Current (A)**  
Dbus path: `/Ac/L3/Current`, type _float_  
**L3 Energy (kWh)**  
Dbus path: `/Ac/L3/Energy/Forward`, type _float_  
**L3 Power (W)**  
Dbus path: `/Ac/L3/Power`, type _float_  
**L3 Voltage (V AC)**  
Dbus path: `/Ac/L3/Voltage`, type _float_  
**Serial number**  
Dbus path: `/Serial`, type _string_  


## Alternator

This node allows for monitoring the state of BMVs configured in Monitor Mode and DC meter type is Alternator or an alternator controller which is interfaced to the Venus OS.

### alternator

**High auxiliary voltage alarm**  
Dbus path: `/Alarms/HighStarterVoltage`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**High temperature alarm**  
Dbus path: `/Alarms/HighTemperature`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**High voltage alarm**  
Dbus path: `/Alarms/HighVoltage`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Low auxiliary voltage alarm**  
Dbus path: `/Alarms/LowStarterVoltage`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Low temperature alarm**  
Dbus path: `/Alarms/LowTemperature`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Low voltage alarm**  
Dbus path: `/Alarms/LowVoltage`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**Current (A)**  
Dbus path: `/Dc/0/Current`, type _float_  
**Battery temperature (C)**  
Dbus path: `/Dc/0/Temperature`, type _float_  
**Voltage (V)**  
Dbus path: `/Dc/0/Voltage`, type _float_  
**Auxiliary voltage (V DC)**  
Dbus path: `/Dc/1/Voltage`, type _float_  
**Engine speed (RPM)**  
Dbus path: `/Engine/Speed`, type _float_  
**Alternator error code**  
Dbus path: `/ErrorCode`, type _enum_  
* 12 - High battery temperature
* 13 - High battery voltage
* 14 - Low battery voltage
* 15 - VBat exceeds $CPB
* 21 - High alternator temperature
* 22 - Alternator overspeed
* 24 - Internal error
* 41 - High field FET temperature
* 42 - Sensor missing
* 43 - Low VAlt
* 44 - High Voltage offset
* 45 - VAlt exceeds $CPB
* 53 - Battery instance out of range
* 54 - Too many BMSes
* 55 - AEBus fault
* 56 - Too many Victron devices
* 91 - BMS lost
* 92 - Forced idle
* 201 - DCDC converter fail
* 51-52 - Battery disconnect request
* 58-61 - Battery requested disconnection
* 201-207 - DCDC error


**Alternator Field Drive %**  
Dbus path: `/FieldDrive`, type _float_  
**Total energy produced (kWh)**  
Dbus path: `/History/EnergyOut`, type _float_  
**Alternator speed (RPM)**  
Dbus path: `/Speed`, type _float_  
**Charger State**  
Dbus path: `/State`, type _enum_  
* 0 - Off
* 1 - Bulk
* 2 - Absorbtion
* 5 - Float
* 7 - Ext. Control
* 8 - Disabled
* 9 - Fault




## Battery Monitor

This node allows for monitoring the state of the battery.

### battery

**Alarm**  
Dbus path: `/Alarms/Alarm`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**Cell Imbalance alarm**  
Dbus path: `/Alarms/CellImbalance`, type _enum_  
* 0 - No alarm
* 1 - Warning
* 2 - Alarm


**Fuse blown alarm**  
Dbus path: `/Alarms/FuseBlown`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**High charge current alarm**  
Dbus path: `/Alarms/HighChargeCurrent`, type _enum_  
* 0 - No alarm
* 1 - Warning
* 2 - Alarm


**High charge temperature alarm**  
Dbus path: `/Alarms/HighChargeTemperature`, type _enum_  
* 0 - No alarm
* 1 - Warning
* 2 - Alarm


**High discharge current alarm**  
Dbus path: `/Alarms/HighDischargeCurrent`, type _enum_  
* 0 - No alarm
* 1 - Warning
* 2 - Alarm


**High fused-voltage alarm**  
Dbus path: `/Alarms/HighFusedVoltage`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**High internal-temperature alarm**  
Dbus path: `/Alarms/HighInternalTemperature`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**High starter-voltage alarm**  
Dbus path: `/Alarms/HighStarterVoltage`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**High battery temperature alarm**  
Dbus path: `/Alarms/HighTemperature`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**High voltage alarm**  
Dbus path: `/Alarms/HighVoltage`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**Internal error alarm**  
Dbus path: `/Alarms/InternalFailure`, type _enum_  
* 0 - No alarm
* 1 - Warning
* 2 - Alarm


**Low cell voltage alarm**  
Dbus path: `/Alarms/LowCellVoltage`, type _enum_  
* 0 - No alarm
* 1 - Almost discharged
* 2 - Alarm


**Low charge temperature alarm**  
Dbus path: `/Alarms/LowChargeTemperature`, type _enum_  
* 0 - No alarm
* 1 - Warning
* 2 - Alarm


**Low fused-voltage alarm**  
Dbus path: `/Alarms/LowFusedVoltage`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**Low state-of-charge alarm**  
Dbus path: `/Alarms/LowSoc`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**Low starter-voltage alarm**  
Dbus path: `/Alarms/LowStarterVoltage`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**Low battery temperature alarm**  
Dbus path: `/Alarms/LowTemperature`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**Low voltage alarm**  
Dbus path: `/Alarms/LowVoltage`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**Mid-voltage alarm**  
Dbus path: `/Alarms/MidVoltage`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**Balancing**  
Dbus path: `/Balancing`, type _enum_  
* 0 - Inactive
* 1 - Active


**Capacity (Ah)**  
Dbus path: `/Capacity`, type _float_  
**Consumed Amphours (Ah)**  
Dbus path: `/ConsumedAmphours`, type _float_  
**Current (A)**  
Dbus path: `/Dc/0/Current`, type _float_  
**Mid-point voltage of the battery bank (V)**  
Dbus path: `/Dc/0/MidVoltage`, type _float_  
**Mid-point deviation of the battery bank (%)**  
Dbus path: `/Dc/0/MidVoltageDeviation`, type _float_  
**Battery temperature (C)**  
Dbus path: `/Dc/0/Temperature`, type _float_  
**Voltage (V)**  
Dbus path: `/Dc/0/Voltage`, type _float_  
**Starter battery voltage (V)**  
Dbus path: `/Dc/1/Voltage`, type _float_  
**Diagnostics; 1st last error**  
Dbus path: `/Diagnostics/LastErrors/1/Error`, type _enum_  
* 0 - No error
* 1 - Battery initialization error
* 2 - No batteries connected
* 3 - Unknown battery connected
* 4 - Different battery type
* 5 - Number of batteries incorrect
* 6 - Lynx Shunt not found
* 7 - Battery measure error
* 8 - Internal calculation error
* 9 - Batteries in series not ok
* 10 - Number of batteries incorrect
* 11 - Hardware error
* 12 - Watchdog error
* 13 - Over voltage
* 14 - Under voltage
* 15 - Over temperature
* 16 - Under temperature
* 17 - Hardware fault
* 18 - Standby shutdown
* 19 - Pre-charge charge error
* 20 - Safety contactor check error
* 21 - Pre-charge discharge error
* 22 - ADC error
* 23 - Slave error
* 24 - Slave warning
* 25 - Pre-charge error
* 26 - Safety contactor error
* 27 - Over current
* 28 - Slave update failed
* 29 - Slave update unavailable
* 30 - Calibration data lost
* 31 - Settings invalid
* 32 - BMS cable
* 33 - Reference failure
* 34 - Wrong system voltage
* 35 - Pre-charge timeout


**Diagnostics; 1st last error timestamp**  
Dbus path: `/Diagnostics/LastErrors/1/Time`, type _float_  
**Diagnostics; 2nd last error**  
Dbus path: `/Diagnostics/LastErrors/2/Error`, type _float_  
**Diagnostics; 2nd last error timestamp**  
Dbus path: `/Diagnostics/LastErrors/2/Time`, type _float_  
**Diagnostics; 3rd last error**  
Dbus path: `/Diagnostics/LastErrors/3/Error`, type _float_  
**Diagnostics; 3rd last error timestamp**  
Dbus path: `/Diagnostics/LastErrors/3/Time`, type _float_  
**Diagnostics; 4th last error**  
Dbus path: `/Diagnostics/LastErrors/4/Error`, type _float_  
**Diagnostics; 4th last error timestamp**  
Dbus path: `/Diagnostics/LastErrors/4/Time`, type _float_  
**Diagnostics; shutdowns due to error (count)**  
Dbus path: `/Diagnostics/ShutDownsDueError`, type _float_  
**Error**  
Dbus path: `/ErrorCode`, type _enum_  
* 0 - No error
* 1 - Battery initialization error
* 2 - No batteries connected
* 3 - Unknown battery connected
* 4 - Different battery type
* 5 - Number of batteries incorrect
* 6 - Lynx Shunt not found
* 7 - Battery measure error
* 8 - Internal calculation error
* 9 - Batteries in series not ok
* 10 - Number of batteries incorrect
* 11 - Hardware error
* 12 - Watchdog error
* 13 - Over voltage
* 14 - Under voltage
* 15 - Over temperature
* 16 - Under temperature
* 17 - Hardware fault
* 18 - Standby shutdown
* 19 - Pre-charge charge error
* 20 - Safety contactor check error
* 21 - Pre-charge discharge error
* 22 - ADC error
* 23 - Slave error
* 24 - Slave warning
* 25 - Pre-charge error
* 26 - Safety contactor error
* 27 - Over current
* 28 - Slave update failed
* 29 - Slave update unavailable
* 30 - Calibration data lost
* 31 - Settings invalid
* 32 - BMS cable
* 33 - Reference failure
* 34 - Wrong system voltage
* 35 - Pre-charge timeout


**Automatic syncs (count)**  
Dbus path: `/History/AutomaticSyncs`, type _float_  
**Average discharge (Ah)**  
Dbus path: `/History/AverageDischarge`, type _float_  
**Charge cycles (count)**  
Dbus path: `/History/ChargeCycles`, type _float_  
**Charged Energy (kWh)**  
Dbus path: `/History/ChargedEnergy`, type _float_  
**Deepest discharge (Ah)**  
Dbus path: `/History/DeepestDischarge`, type _float_  
**Discharged Energy (kWh)**  
Dbus path: `/History/DischargedEnergy`, type _float_  
**Full discharges (count)**  
Dbus path: `/History/FullDischarges`, type _float_  
**High fused-voltage alarms (count)**  
Dbus path: `/History/HighFusedVoltageAlarms`, type _float_  
**High starter voltage alarms (count)**  
Dbus path: `/History/HighStarterVoltageAlarms`, type _float_  
**High voltage alarms (count)**  
Dbus path: `/History/HighVoltageAlarms`, type _float_  
**Last discharge (Ah)**  
Dbus path: `/History/LastDischarge`, type _float_  
**Low fused-voltage alarms (count)**  
Dbus path: `/History/LowFusedVoltageAlarms`, type _float_  
**Low starter voltage alarms (count)**  
Dbus path: `/History/LowStarterVoltageAlarms`, type _float_  
**Low voltage alarms (count)**  
Dbus path: `/History/LowVoltageAlarms`, type _float_  
**History; Max cell-voltage (V DC)**  
Dbus path: `/History/MaximumCellVoltage`, type _float_  
**Maximum fused voltage (V DC)**  
Dbus path: `/History/MaximumFusedVoltage`, type _float_  
**Maximum starter voltage (V DC)**  
Dbus path: `/History/MaximumStarterVoltage`, type _float_  
**Maximum voltage (V DC)**  
Dbus path: `/History/MaximumVoltage`, type _float_  
**History; Min cell-voltage (V DC)**  
Dbus path: `/History/MinimumCellVoltage`, type _float_  
**Minimum fused voltage (V DC)**  
Dbus path: `/History/MinimumFusedVoltage`, type _float_  
**Minimum starter voltage (V DC)**  
Dbus path: `/History/MinimumStarterVoltage`, type _float_  
**Minimum voltage (V DC)**  
Dbus path: `/History/MinimumVoltage`, type _float_  
**Time since last full charge (seconds)**  
Dbus path: `/History/TimeSinceLastFullCharge`, type _float_  
**Total Ah drawn (Ah)**  
Dbus path: `/History/TotalAhDrawn`, type _float_  
**Min discharge voltage (V DC)**  
Dbus path: `/Info/BatteryLowVoltage`, type _float_  
**CCL - Charge Current Limit (A)**  
Dbus path: `/Info/MaxChargeCurrent`, type _float_  
**CVL - Charge Voltage Limit (V)**  
Dbus path: `/Info/MaxChargeVoltage`, type _float_  
**DCL - Discharge Current Limit (A)**  
Dbus path: `/Info/MaxDischargeCurrent`, type _float_  
**ATC (Allow to Charge)**  
Dbus path: `/Io/AllowToCharge`, type _enum_  
* 0 - No
* 1 - Yes


**ATD (Allow to Discharge)**  
Dbus path: `/Io/AllowToDischarge`, type _enum_  
* 0 - No
* 1 - Yes


**IO; external relay**  
Dbus path: `/Io/ExternalRelay`, type _enum_  
* 0 - Inactive
* 1 - Active


**Relay status**  
Dbus path: `/Relay/0/State`, type _enum_  
* 0 - Open
* 1 - Closed


**State of charge (%)**  
Dbus path: `/Soc`, type _float_  
**State of health (%)**  
Dbus path: `/Soh`, type _float_  
**State**  
Dbus path: `/State`, type _enum_  
* 0 - Initializing (Wait start)
* 1 - Initializing (before boot)
* 2 - Initializing (Before boot delay)
* 3 - Initializing (Wait boot)
* 4 - Initializing
* 5 - Initializing (Measure battery voltage)
* 6 - Initializing (Calculate battery voltage)
* 7 - Initializing (Wait bus voltage)
* 8 - Initializing (Wait for lynx shunt)
* 9 - Running
* 10 - Error (10)
* 11 - Unused (11)
* 12 - Shutdown
* 13 - Slave updating
* 14 - Standby
* 15 - Going to run
* 16 - Pre-charging


**System; batteries parallel (count)**  
Dbus path: `/System/BatteriesParallel`, type _float_  
**System; batteries series (count)**  
Dbus path: `/System/BatteriesSeries`, type _float_  
**System; ID of module with highest cell voltage**  
Dbus path: `/System/MaxVoltageCellId`, type _string_  
**Maximum cell temperature (Degrees celsius)**  
Dbus path: `/System/MaxCellTemperature`, type _float_  
**System; maximum cell voltage (V DC)**  
Dbus path: `/System/MaxCellVoltage`, type _float_  
**System; ID of module with highest cell temperature**  
Dbus path: `/System/MaxTemperatureCellId`, type _string_  
**System; ID of module with lowest cell voltage**  
Dbus path: `/System/MinVoltageCellId`, type _string_  
**Minimum cell temperature (Degrees celsius)**  
Dbus path: `/System/MinCellTemperature`, type _float_  
**System; minimum cell voltage (V DC)**  
Dbus path: `/System/MinCellVoltage`, type _float_  
**System; ID of module with lowest cell temperature**  
Dbus path: `/System/MinTemperatureCellId`, type _string_  
**System; number of batteries (count)**  
Dbus path: `/System/NrOfBatteries`, type _float_  
**System; number of cells per battery (count)**  
Dbus path: `/System/NrOfCellsPerBattery`, type _float_  
**Number of modules blocking charge**  
Dbus path: `/System/NrOfModulesBlockingCharge`, type _integer_  
**Number of modules blocking discharge**  
Dbus path: `/System/NrOfModulesBlockingDischarge`, type _integer_  
**Number of offline modules**  
Dbus path: `/System/NrOfModulesOffline`, type _integer_  
**Number of online modules**  
Dbus path: `/System/NrOfModulesOnline`, type _integer_  
**System-switch**  
Dbus path: `/SystemSwitch`, type _enum_  
* 0 - Disabled
* 1 - Enabled


**Time to go (h)**  
Dbus path: `/TimeToGo`, type _float_  


## DC Load

This node allows for monitoring the state of BMVs configured in Monitor Mode and DC meter type is a load.

### dcload

**High starter-voltage alarm**  
Dbus path: `/Alarms/HighStarterVoltage`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**High battery temperature alarm**  
Dbus path: `/Alarms/HighTemperature`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**High voltage alarm**  
Dbus path: `/Alarms/HighVoltage`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**Low starter-voltage alarm**  
Dbus path: `/Alarms/LowStarterVoltage`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**Low battery temperature alarm**  
Dbus path: `/Alarms/LowTemperature`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**Low voltage alarm**  
Dbus path: `/Alarms/LowVoltage`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**Current (A)**  
Dbus path: `/Dc/0/Current`, type _float_  
**Battery temperature (C)**  
Dbus path: `/Dc/0/Temperature`, type _float_  
**Voltage (V)**  
Dbus path: `/Dc/0/Voltage`, type _float_  
**Starter battery voltage (V)**  
Dbus path: `/Dc/1/Voltage`, type _float_  
**Total energy consumed (kWh)**  
Dbus path: `/History/EnergyIn`, type _float_  
**Relay status**  
Dbus path: `/Relay/0/State`, type _enum_  
* 0 - Open
* 1 - Closed




## DC Source

This node allows for monitoring the state of Battery Monitor Victron devices (BMV's) configured in Monitor Mode and DC meter type is a source.

### dcsource

**High starter-voltage alarm**  
Dbus path: `/Alarms/HighStarterVoltage`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**High battery temperature alarm**  
Dbus path: `/Alarms/HighTemperature`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**High voltage alarm**  
Dbus path: `/Alarms/HighVoltage`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**Low starter-voltage alarm**  
Dbus path: `/Alarms/LowStarterVoltage`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**Low battery temperature alarm**  
Dbus path: `/Alarms/LowTemperature`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**Low voltage alarm**  
Dbus path: `/Alarms/LowVoltage`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**Current (A)**  
Dbus path: `/Dc/0/Current`, type _float_  
**Battery temperature (C)**  
Dbus path: `/Dc/0/Temperature`, type _float_  
**Voltage (V)**  
Dbus path: `/Dc/0/Voltage`, type _float_  
**Starter battery voltage (V)**  
Dbus path: `/Dc/1/Voltage`, type _float_  
**Total energy produced (kWh)**  
Dbus path: `/History/EnergyOut`, type _float_  
**Relay status**  
Dbus path: `/Relay/0/State`, type _enum_  
* 0 - Open
* 1 - Closed




## DC System

DC system input node is a DC measurement for loads in your system.

### dcsystem

**High auxiliary voltage alarm**  
Dbus path: `/Alarms/HighStarterVoltage`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**High temperature alarm**  
Dbus path: `/Alarms/HighTemperature`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**High voltage alarm**  
Dbus path: `/Alarms/HighVoltage`, type _enum_  
* 0 - No alarm
* 1 - Warning
* 2 - Alarm


**Low auxiliary voltage alarm**  
Dbus path: `/Alarms/LowStarterVoltage`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Low temperature alarm**  
Dbus path: `/Alarms/LowTemperature`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Low voltage alarm**  
Dbus path: `/Alarms/LowVoltage`, type _enum_  
* 0 - No alarm
* 1 - Warning
* 2 - Alarm


**Battery current (A)**  
Dbus path: `/Dc/0/Current`, type _float_  
**Temperature (Degrees celsius)**  
Dbus path: `/Dc/0/Temperature`, type _float_  
**Battery voltage (V DC)**  
Dbus path: `/Dc/0/Voltage`, type _float_  
**Auxiliary voltage (V DC)**  
Dbus path: `/Dc/1/Voltage`, type _float_  
**Total energy consumed (kWh)**  
Dbus path: `/History/EnergyIn`, type _float_  
**Total energy produced (kWh)**  
Dbus path: `/History/EnergyOut`, type _float_  


## Digital Input

With this node it is possible to read the digital inputs from the Venus device. The node only shows the enabled digital inputs, so first make sure to enable the input from the Venus OS GUI (_Settings -> I/O -> digital inputs_) for the desired readout.Depending on the selected type of input, different measurements become available.Also see the section on digital inputs in the Cerbo GX manual.

### pulsemeter

**Pulse meter aggregate**  
Dbus path: `/Aggregate`, type _float_  
**Pulse meter count**  
Dbus path: `/Count`, type _float_  

### digitalinput

**Digital input alarm**  
Dbus path: `/Alarm`, type _enum_  
* 0 - No alarm
* 1 - Warning
* 2 - Alarm


**Digital input count**  
Dbus path: `/Count`, type _float_  
**Digital input state**  
Dbus path: `/State`, type _enum_  
* 0 - low
* 1 - high
* 2 - off
* 3 - on
* 4 - no
* 5 - yes
* 6 - open
* 7 - closed
* 8 - ok
* 9 - alarm
* 10 - running
* 11 - stopped


**Digital input type**  
Dbus path: `/Type`, type _enum_  
* 0 - Disabled
* 1 - Pulse meter
* 2 - Door sensor
* 3 - Bilge pump
* 4 - Bilge alarm
* 5 - Burglar alarm
* 6 - Smoke alarm
* 7 - Fire alarm
* 8 - CO2 alarm
* 9 - Generic input




## ESS

This node gives information on the energy storage system (ESS).

### battery

**Maximum battery cell temperature**  
Dbus path: `/System/MaxCellTemperature`, type _integer_  
**Maximum battery cell voltage**  
Dbus path: `/System/MaxCellVoltage`, type _integer_  
**Minimum battery cell temperature**  
Dbus path: `/System/MinCellTemperature`, type _integer_  
**Minimum battery cell voltage**  
Dbus path: `/System/MinCellVoltage`, type _integer_  
**Number of modules blocking charge**  
Dbus path: `/System/NrOfModulesBlockingCharge`, type _integer_  
**Number of modules blocking discharge**  
Dbus path: `/System/NrOfModulesBlockingDischarge`, type _integer_  
**Number of offline modules**  
Dbus path: `/System/NrOfModulesOffline`, type _integer_  
**Number of online modules**  
Dbus path: `/System/NrOfModulesOnline`, type _integer_  

### vebus

**Disable charge**  
Dbus path: `/Hub4/DisableCharge`, type _enum_  
* 0 - No
* 1 - Yes


**Disable feed-in**  
Dbus path: `/Hub4/DisableFeedIn`, type _enum_  
* 0 - No
* 1 - Yes


**Feed in overvoltage**  
Dbus path: `/Hub4/DoNotFeedInOvervoltage`, type _enum_  
* 0 - Yes
* 1 - No


**AC Power L1 setpoint (W)**  
Dbus path: `/Hub4/L1/AcPowerSetpoint`, type _integer_  
**Maximum overvoltage feed-in power L1 (W)**  
Dbus path: `/Hub4/L1/MaxFeedInPower`, type _integer_  
**AC Power L2 setpoint (W)**  
Dbus path: `/Hub4/L2/AcPowerSetpoint`, type _integer_  
**Maximum overvoltage feed-in power L2 (W)**  
Dbus path: `/Hub4/L2/MaxFeedInPower`, type _integer_  
**Maximum overvoltage feed-in power L3 (W)**  
Dbus path: `/Hub4/L3/MaxFeedInPower`, type _integer_  
**AC Power L3 setpoint (W)**  
Dbus path: `/Hub4/L3/AcPowerSetpoint`, type _integer_  
**Disable PV inverter**  
Dbus path: `/PvInverter/Disable`, type _enum_  
* 0 - No
* 1 - Yes


**VE.Bus Reset**  
Dbus path: `/SystemReset`, type _enum_  
* 0 - No
* 1 - Yes



### settings

**Grid set-point (W)**  
Dbus path: `/Settings/CGwacs/AcPowerSetPoint`, type _integer_  
**Minimum Discharge SOC (%)**  
Dbus path: `/Settings/CGwacs/BatteryLife/MinimumSocLimit`, type _integer_  
**Active SOC limit (%)**  
Dbus path: `/Settings/CGwacs/BatteryLife/SocLimit`, type _integer_  
**ESS state**  
Dbus path: `/Settings/CGwacs/BatteryLife/State`, type _enum_  
* 1 - BatteryLife enabled (GUI controlled)
* 2 - Optimized Mode /w BatteryLife: self consumption
* 3 - Optimized Mode /w BatteryLife: self consumption, SoC exceeds 85%
* 4 - Optimized Mode /w BatteryLife: self consumption, SoC at 100%
* 5 - Optimized Mode /w BatteryLife: SoC below dynamic SoC limit
* 6 - Optimized Mode /w BatteryLife: SoC has been below SoC limit for more than 24 hours. Charging the battery (5A)
* 7 - Optimized Mode /w BatteryLife: Inverter/Charger is in sustain mode
* 8 - Optimized Mode /w BatteryLife: recharging, SoC dropped by 5% or more below the minimum SoC
* 9 - 'Keep batteries charged' mode is enabled
* 10 - Optimized mode w/o BatteryLife: self consumption, SoC at or above minimum SoC
* 11 - Optimized mode w/o BatteryLife: self consumption, SoC is below minimum SoC
* 12 - Optimized mode w/o BatteryLife: recharging, SoC dropped by 5% or more below minimum SoC


**ESS mode**  
Dbus path: `/Settings/CGwacs/Hub4Mode`, type _enum_  
* 1 - Optimized mode or 'keep batteries charged' and phase compensation enabled
* 2 - Optimized mode or 'keep batteries charged' and phase compensation disabled
* 3 - External control


**Max inverter power (W)**  
Dbus path: `/Settings/CGwacs/MaxDischargePower`, type _integer_  
**Feed excess DC-coupled PV into grid**  
Dbus path: `/Settings/CGwacs/OvervoltageFeedIn`, type _enum_  
* 0 - Don’t feed excess DC-tied PV into grid
* 1 - Feed excess DC-tied PV into the grid


**Don’t feed excess AC-coupled PV into grid**  
Dbus path: `/Settings/CGwacs/PreventFeedback`, type _enum_  
* 0 - Feed excess AC-tied PV into grid
* 1 - Don’t feed excess AC-tied PV into the grid


**DVCC Charge current limit (A)**  
Dbus path: `/Settings/SystemSetup/MaxChargeCurrent`, type _float_  
**DVCC Maximum charge voltage (V)**  
Dbus path: `/Settings/SystemSetup/MaxChargeVoltage`, type _float_  


## EV Charger

EV charger input node

### evcharger

**Energy consumed by charger (kWh)**  
Dbus path: `/Ac/Energy/Forward`, type _float_  
**L1 Power (W)**  
Dbus path: `/Ac/L1/Power`, type _float_  
**L2 Power (W)**  
Dbus path: `/Ac/L2/Power`, type _float_  
**L3 Power (W)**  
Dbus path: `/Ac/L3/Power`, type _float_  
**Total power (W)**  
Dbus path: `/Ac/Power`, type _float_  
**Charging time (seconds)**  
Dbus path: `/ChargingTime`, type _float_  
**Charge current (A)**  
Dbus path: `/Current`, type _float_  
**Firmware version**  
Dbus path: `/FirmwareVersion`, type _float_  
**Maximum charge current (A)**  
Dbus path: `/MaxCurrent`, type _float_  
**Mode**  
Dbus path: `/Mode`, type _enum_  
* 0 - Manual
* 1 - Auto


**Model**  
Dbus path: `/Model`, type _float_  
**Product ID**  
Dbus path: `/ProductId`, type _float_  
**Serial**  
Dbus path: `/Serial`, type _string_  
**Set charge current (manual mode) (A)**  
Dbus path: `/SetCurrent`, type _float_  
**Start/stop charging (manual mode)**  
Dbus path: `/StartStop`, type _enum_  
* 0 - Stop
* 1 - Start


**Status**  
Dbus path: `/Status`, type _enum_  
* 0 - Disconnected
* 1 - Connected
* 2 - Charging
* 3 - Charged
* 4 - Waiting for sun
* 5 - Waiting for RFID
* 6 - Waiting for start
* 7 - Low SOC
* 8 - Ground fault
* 9 - Welded contacts
* 10 - CP Input shorted
* 11 - Residual current detected
* 12 - Under voltage detected
* 13 - Overvoltage detected
* 14 - Overheating detected




## Fuel cell

See https://github.com/victronenergy/venus/wiki/dbus#fuelcell for more information.

### fuelcell

**High voltage alarm**  
Dbus path: `/Alarms/HighVoltage`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**High auxiliary voltage alarm**  
Dbus path: `/Alarms/HighStarterVoltage`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**High temperature alarm**  
Dbus path: `/Alarms/HighTemperature`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Low auxiliary voltage alarm**  
Dbus path: `/Alarms/LowStarterVoltage`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Low temperature alarm**  
Dbus path: `/Alarms/LowTemperature`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Low voltage alarm**  
Dbus path: `/Alarms/LowVoltage`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Battery current (A)**  
Dbus path: `/Dc/0/Current`, type _float_  
**Temperature (Degrees celsius)**  
Dbus path: `/Dc/0/Temperature`, type _float_  
**Battery voltage (V DC)**  
Dbus path: `/Dc/0/Voltage`, type _float_  
**Auxiliary voltage (V DC)**  
Dbus path: `/Dc/1/Voltage`, type _float_  
**Total energy produced (kWh)**  
Dbus path: `/History/EnergyOut`, type _float_  


## Generator

Generator input node for relay controlled and Fischer Panda generators.In order to use the relay for controlling a generator, make sure to set the relay to _Generator_ via the Venos OS GUI first.Also see here for more information.

### generator

**Auto start enabled/disabled**  
Dbus path: `/AutoStartEnabled`, type _enum_  
* 0 - Autostart disabled
* 1 - Autostart enabled


**Manual Start**  
Dbus path: `/ManualStart`, type _enum_  
* 0 - Stop generator
* 1 - Start generator


**Condition that started the generator**  
Dbus path: `/RunningByConditionCode`, type _enum_  
* 0 - Stopped
* 1 - Manual
* 2 - TestRun
* 3 - LossOfComms
* 4 - Soc
* 5 - AcLoad
* 6 - BatteryCurrent
* 7 - BatteryVoltage
* 8 - InverterTemperatur
* 9 - InverterOverload
* 10 - StopOnAc1


**Runtime in seconds (seconds)**  
Dbus path: `/Runtime`, type _float_  
**Quiet hours active**  
Dbus path: `/QuietHours`, type _enum_  
* 0 - Quiet hours inactive
* 1 - Quiet hours active


**Generator start/stop state**  
Dbus path: `/State`, type _enum_  
* 0 - Stopped
* 1 - Running
* 10 - Error


**Generator remote error**  
Dbus path: `/Error`, type _enum_  
* 0 - No Error
* 1 - Remote disabled
* 2 - Remote fault


**Generator not detected at AC input alarm**  
Dbus path: `/Alarms/NoGeneratorAtAcIn`, type _enum_  
* 0 - No alarm
* 2 - Alarm




## Energy Meter

This node is essentially an energy meter showing volts, amps, power, energy etc. It is comparable with the input-gridmeter.

### genset

**Phase 1 current (A AC)**  
Dbus path: `/Ac/L1/Current`, type _float_  
**Phase 1 frequency (Hz)**  
Dbus path: `/Ac/L1/Frequency`, type _float_  
**Phase 1 power (W)**  
Dbus path: `/Ac/L1/Power`, type _float_  
**Phase 1 voltage (V AC)**  
Dbus path: `/Ac/L1/Voltage`, type _float_  
**Phase 2 current (A AC)**  
Dbus path: `/Ac/L2/Current`, type _float_  
**Phase 2 frequency (Hz)**  
Dbus path: `/Ac/L2/Frequency`, type _float_  
**Phase 2 power (W)**  
Dbus path: `/Ac/L2/Power`, type _float_  
**Phase 2 voltage (V AC)**  
Dbus path: `/Ac/L2/Voltage`, type _float_  
**Phase 3 current (A AC)**  
Dbus path: `/Ac/L3/Current`, type _float_  
**Phase 3 frequency (Hz)**  
Dbus path: `/Ac/L3/Frequency`, type _float_  
**Phase 3 power (W)**  
Dbus path: `/Ac/L3/Power`, type _float_  
**Phase 3 voltage (V AC)**  
Dbus path: `/Ac/L3/Voltage`, type _float_  
**Auto start**  
Dbus path: `/AutoStart`, type _enum_  
* 0 - Disabled
* 1 - Enabled


**DC output 1 - Current (A)**  
Dbus path: `/Dc/0/Current`, type _float_  
**DC output 1 - Power (W)**  
Dbus path: `/Dc/0/Power`, type _float_  
**DC output 1 - Voltage (V)**  
Dbus path: `/Dc/0/Voltage`, type _float_  
**Engine coolant temperature (Degrees celsius)**  
Dbus path: `/Engine/CoolantTemperature`, type _float_  
**Engine exhaust temperature (Degrees celsius)**  
Dbus path: `/Engine/ExaustTemperature`, type _float_  
**Engine load (%)**  
Dbus path: `/Engine/Load`, type _float_  
**Engine operating hours (s)**  
Dbus path: `/Engine/OperatingHours`, type _float_  
**Engine speed (RPM)**  
Dbus path: `/Engine/Speed`, type _float_  
**Engine winding temperature (Degrees celsius)**  
Dbus path: `/Engine/WindingTemperature`, type _float_  
**Error**  
Dbus path: `/ErrorCode`, type _enum_  
* 0 - No error
* 1 - AC voltage L1 too low
* 2 - AC frequency L1 too low
* 3 - AC current too low
* 4 - AC power too low
* 5 - Emergency stop
* 6 - Servo current too low
* 7 - Oil pressure too low
* 8 - Engine temperature too low
* 9 - Winding temperature too low
* 10 - Exhaust temperature too low
* 13 - Starter current too low
* 14 - Glow current too low
* 15 - Glow current too low
* 16 - Fuel holding magnet current too low
* 17 - Stop solenoid hold coil current too low
* 18 - Stop solenoid pull coil current too low
* 19 - Optional DC out current too low
* 20 - 5V output voltage too low
* 21 - Boost output current too low
* 22 - Panel supply current too high
* 25 - Starter battery voltage too low
* 26 - Startup aborted (rotation too low)
* 28 - Rotation too low
* 29 - Power contactor current too low
* 30 - AC voltage L2 too low
* 31 - AC frequency L2 too low
* 32 - AC current L2 too low
* 33 - AC power L2 too low
* 34 - AC voltage L3 too low
* 35 - AC frequency L3 too low
* 36 - AC current L3 too low
* 37 - AC power L3 too low
* 62 - Fuel temperature too low
* 63 - Fuel level too low
* 65 - AC voltage L1 too high
* 66 - AC frequency too high
* 67 - AC current too high
* 68 - AC power too high
* 70 - Servo current too high
* 71 - Oil pressure too high
* 72 - Engine temperature too high
* 73 - Winding temperature too high
* 74 - Exhaust temperature too low
* 77 - Starter current too low
* 78 - Glow current too high
* 79 - Glow current too high
* 80 - Fuel holding magnet current too high
* 81 - Stop solenoid hold coil current too high
* 82 - Stop solenoid pull coil current too high
* 83 - Optional DC out current too high
* 84 - 5V output voltage too high
* 85 - Boost output current too high
* 89 - Starter battery voltage too high
* 90 - Startup aborted (rotation too high)
* 92 - Rotation too high
* 93 - Power contactor current too high
* 94 - AC voltage L2 too high
* 95 - AC frequency L2 too high
* 96 - AC current L2 too high
* 97 - AC power L2 too high
* 98 - AC voltage L3 too high
* 99 - AC frequency L3 too high
* 100 - AC current L3 too high
* 101 - AC power L3 too high
* 126 - Fuel temperature too high
* 127 - Fuel level too high
* 130 - Lost control unit
* 131 - Lost panel
* 132 - Service needed
* 133 - Lost 3-phase module
* 134 - Lost AGT module
* 135 - Synchronization failure
* 137 - Intake airfilter
* 139 - Lost sync. module
* 140 - Load-balance failed
* 141 - Sync-mode deactivated
* 142 - Engine controller
* 148 - Rotating field wrong
* 149 - Fuel level sensor lost
* 150 - Init failed
* 151 - Watchdog
* 152 - Out: winding
* 153 - Out: exhaust
* 154 - Out: Cyl. head
* 155 - Inverter over temperature
* 156 - Inverter overload
* 157 - Inverter communication lost
* 158 - Inverter sync failed
* 159 - CAN communication lost
* 160 - L1 overload
* 161 - L2 overload
* 162 - L3 overload
* 163 - DC overload
* 164 - DC overvoltage
* 165 - Emergency stop
* 166 - No connection


**Heatsink temperature (C)**  
Dbus path: `/HeatsinkTemperature`, type _float_  
**Generator model**  
Dbus path: `/ProductId`, type _float_  
**Starter voltage (V DC)**  
Dbus path: `/StarterVoltage`, type _float_  
**Status**  
Dbus path: `/StatusCode`, type _enum_  
* 0 - Standby
* 1 - Startup 1
* 2 - Startup 2
* 3 - Startup 3
* 4 - Startup 4
* 5 - Startup 5
* 6 - Startup 6
* 7 - Startup 7
* 8 - Running
* 9 - Stopping
* 10 - Error




## GPS

GPS information can be obtained with this node. For an example usage see the location based scheduling example.

### gps

**Altitude (m)**  
Dbus path: `/Altitude`, type _float_  
**Course (Deg)**  
Dbus path: `/Course`, type _float_  
**Fix**  
Dbus path: `/Fix`, type _integer_  
**Number of satellites**  
Dbus path: `/NrOfSatellites`, type _integer_  
**Latitude (LAT)**  
Dbus path: `/Position/Latitude`, type _float_  
**Longitude (LNG)**  
Dbus path: `/Position/Longitude`, type _float_  
**Speed (m/s)**  
Dbus path: `/Speed`, type _float_  


## Grid Meter

This node gives allows for monitoring the grid. See also energy meters accessoires.

### grid

**Total Forward Energy (bought) (kWh)**  
Dbus path: `/Ac/Energy/Forward`, type _float_  
**Total Reverse Energy (sold) (kWh)**  
Dbus path: `/Ac/Energy/Reverse`, type _float_  
**L1 Current (A)**  
Dbus path: `/Ac/L1/Current`, type _float_  
**L1 Forward energy (bought) (kWh)**  
Dbus path: `/Ac/L1/Energy/Forward`, type _float_  
**L1 Reverse energy (sold) (kWh)**  
Dbus path: `/Ac/L1/Energy/Reverse`, type _float_  
**L1 Power (W)**  
Dbus path: `/Ac/L1/Power`, type _float_  
**L1 Voltage (V)**  
Dbus path: `/Ac/L1/Voltage`, type _float_  
**L2 Current (A)**  
Dbus path: `/Ac/L2/Current`, type _float_  
**L2 Forward energy (bought) (kWh)**  
Dbus path: `/Ac/L2/Energy/Forward`, type _float_  
**L2 Reverse energy (sold) (kWh)**  
Dbus path: `/Ac/L2/Energy/Reverse`, type _float_  
**L2 Power (W)**  
Dbus path: `/Ac/L2/Power`, type _float_  
**L2 Voltage (V)**  
Dbus path: `/Ac/L2/Voltage`, type _float_  
**L2 Current (A)**  
Dbus path: `/Ac/L3/Current`, type _float_  
**L3 Forward energy (bought) (kWh)**  
Dbus path: `/Ac/L3/Energy/Forward`, type _float_  
**L3 Reverse energy (sold) (kWh)**  
Dbus path: `/Ac/L3/Energy/Reverse`, type _float_  
**L3 Power (W)**  
Dbus path: `/Ac/L3/Power`, type _float_  
**L3 Voltage (V)**  
Dbus path: `/Ac/L3/Voltage`, type _float_  
**Serial**  
Dbus path: `/Serial`, type _string_  


## Inverter

This node is for reading from an inverter.

### inverter

**Output current (A)**  
Dbus path: `/Ac/Out/L1/I`, type _float_  
**Output power (W AC)**  
Dbus path: `/Ac/Out/L1/P`, type _float_  
**Output voltage (V)**  
Dbus path: `/Ac/Out/L1/V`, type _float_  
**High temperature alarm**  
Dbus path: `/Alarms/HighTemperature`, type _enum_  
* 0 - No alarm
* 1 - Warning
* 2 - Alarm


**High battery voltage alarm**  
Dbus path: `/Alarms/HighVoltage`, type _enum_  
* 0 - No alarm
* 1 - Warning
* 2 - Alarm


**High AC-Out voltage alarm**  
Dbus path: `/Alarms/HighVoltageAcOut`, type _enum_  
* 0 - No alarm
* 1 - Warning
* 2 - Alarm


**Low SOC alarm**  
Dbus path: `/Alarms/LowSoc`, type _enum_  
* 0 - No alarm
* 1 - Warning
* 2 - Alarm


**Low temperature alarm**  
Dbus path: `/Alarms/LowTemperature`, type _enum_  
* 0 - No alarm
* 1 - Warning
* 2 - Alarm


**Low battery voltage alarm**  
Dbus path: `/Alarms/LowVoltage`, type _enum_  
* 0 - No alarm
* 1 - Warning
* 2 - Alarm


**Low AC-Out voltage alarm**  
Dbus path: `/Alarms/LowVoltageAcOut`, type _enum_  
* 0 - No alarm
* 1 - Warning
* 2 - Alarm


**Overload alarm**  
Dbus path: `/Alarms/Overload`, type _enum_  
* 0 - No alarm
* 1 - Warning
* 2 - Alarm


**Ripple alarm**  
Dbus path: `/Alarms/Ripple`, type _enum_  
* 0 - No alarm
* 1 - Warning
* 2 - Alarm


**Battery current (A DC)**  
Dbus path: `/Dc/0/Current`, type _float_  
**Input voltage (V)**  
Dbus path: `/Dc/0/Voltage`, type _float_  
**Energy from battery to AC-out (kWh)**  
Dbus path: `/Energy/InverterToAcOut`, type _float_  
**Energy from AC-out to battery (kWh)**  
Dbus path: `/Energy/OutToInverter`, type _float_  
**Energy from solar to AC-out (kWh)**  
Dbus path: `/Energy/SolarToAcOut`, type _float_  
**Energy from solar to battery (kWh)**  
Dbus path: `/Energy/SolarToBattery`, type _float_  
**Firmware version**  
Dbus path: `/FirmwareVersion`, type _float_  
**Maximum power for today on tracker 0 (W)**  
Dbus path: `/History/Daily/0/Pv/0/MaxPower`, type _float_  
**Yield today for today on tracker 0 (kWh)**  
Dbus path: `/History/Daily/0/Pv/0/Yield`, type _float_  
**Maximum power for today on tracker 1 (W)**  
Dbus path: `/History/Daily/0/Pv/1/MaxPower`, type _float_  
**Yield today for today on tracker 1 (kWh)**  
Dbus path: `/History/Daily/0/Pv/1/Yield`, type _float_  
**Maximum power for today on tracker 2 (W)**  
Dbus path: `/History/Daily/0/Pv/2/MaxPower`, type _float_  
**Yield today for today on tracker 2 (kWh)**  
Dbus path: `/History/Daily/0/Pv/2/Yield`, type _float_  
**Maximum power for today on tracker 3 (W)**  
Dbus path: `/History/Daily/0/Pv/3/MaxPower`, type _float_  
**Yield today for today on tracker 3 (kWh)**  
Dbus path: `/History/Daily/0/Pv/3/Yield`, type _float_  
**Maximum power for yesterday on tracker 0 (W)**  
Dbus path: `/History/Daily/1/Pv/0/MaxPower`, type _float_  
**Yield today for yesterday on tracker 0 (kWh)**  
Dbus path: `/History/Daily/1/Pv/0/Yield`, type _float_  
**Maximum power for yesterday on tracker 1 (W)**  
Dbus path: `/History/Daily/1/Pv/1/MaxPower`, type _float_  
**Yield today for yesterday on tracker 1 (kWh)**  
Dbus path: `/History/Daily/1/Pv/1/Yield`, type _float_  
**Maximum power for yesterday on tracker 2 (W)**  
Dbus path: `/History/Daily/1/Pv/2/MaxPower`, type _float_  
**Yield today for yesterday on tracker 2 (kWh)**  
Dbus path: `/History/Daily/1/Pv/2/Yield`, type _float_  
**Maximum power for yesterday on tracker 3 (W)**  
Dbus path: `/History/Daily/1/Pv/3/MaxPower`, type _float_  
**Yield today for yesterday on tracker 3 (kWh)**  
Dbus path: `/History/Daily/1/Pv/3/Yield`, type _float_  
**Mode**  
Dbus path: `/Mode`, type _enum_  
* 2 - Inverter on
* 4 - Off
* 5 - Low Power/ECO


**Inverter model**  
Dbus path: `/ProductId`, type _float_  
**PV power for tracker 0 (W)**  
Dbus path: `/Pv/0/P`, type _float_  
**PV voltage for tracker 0 (V DC)**  
Dbus path: `/Pv/0/V`, type _float_  
**PV power for tracker 1 (W)**  
Dbus path: `/Pv/1/P`, type _float_  
**PV voltage for tracker 1 (V DC)**  
Dbus path: `/Pv/1/V`, type _float_  
**PV power for tracker 2 (W)**  
Dbus path: `/Pv/2/P`, type _float_  
**PV voltage for tracker 2 (V DC)**  
Dbus path: `/Pv/2/V`, type _float_  
**PV power for tracker 3 (W)**  
Dbus path: `/Pv/3/P`, type _float_  
**PV voltage for tracker 3 (V DC)**  
Dbus path: `/Pv/3/V`, type _float_  
**PV voltage (for single tracker units) (V DC)**  
Dbus path: `/Pv/V`, type _float_  
**Relay state**  
Dbus path: `/Relay/0/State`, type _enum_  
* 0 - Open
* 1 - Closed


**State**  
Dbus path: `/State`, type _enum_  
* 0 - Off
* 1 - Low Power
* 2 - Fault
* 9 - Inverting




## Meteo

**input-meteo** node allows for Solar Irradiance, Temperature and Wind Speed Sensors measuring.More information and supported devices can be found in the manual.

### meteo

**Sensor cell temperature (C)**  
Dbus path: `/CellTemperature`, type _float_  
**External temperature (C)**  
Dbus path: `/ExternalTemperature`, type _float_  
**Solar Irradiance (W/m^2)**  
Dbus path: `/Irradiance`, type _float_  
**Wind speed (m/s)**  
Dbus path: `/WindSpeed`, type _float_  


## Motordrive

This is the motordrive input node. See https://bitbucket.org/oceanvolt/dbus_motordrive/src for more information.

### motordrive

**Controller Temperature (Degrees celsius)**  
Dbus path: `/Controller/Temperature`, type _float_  
**Motor RPM (RPM)**  
Dbus path: `/Motor/RPM`, type _float_  
**Motor temperature (Degrees celsius)**  
Dbus path: `/Motor/Temperature`, type _float_  
**Controller DC Current (A DC)**  
Dbus path: `/Dc/0/Current`, type _float_  
**Controller DC Power (W)**  
Dbus path: `/Dc/0/Power`, type _float_  
**Controller DC Voltage (V DC)**  
Dbus path: `/Dc/0/Voltage`, type _float_  


## Multi

This is the Multi RS input node.

### multi

**Active AC input**  
Dbus path: `/Ac/ActiveIn/ActiveInput`, type _enum_  
* 0 - AC Input 1
* 1 - AC Input 2
* 240 - Disconnected


**Ac input 1 current limit (A)**  
Dbus path: `/Ac/In/1/CurrentLimit`, type _float_  
**Input frequency (Hz)**  
Dbus path: `/Ac/In/1/L1/F`, type _float_  
**Input current phase 1 (A AC)**  
Dbus path: `/Ac/In/1/L1/I`, type _float_  
**Input power phase 1 (W)**  
Dbus path: `/Ac/In/1/L1/P`, type _float_  
**Input voltage phase 1 (V AC)**  
Dbus path: `/Ac/In/1/L1/V`, type _float_  
**Input current phase 2 (A AC)**  
Dbus path: `/Ac/In/1/L2/I`, type _float_  
**Input power phase 2 (W)**  
Dbus path: `/Ac/In/1/L2/P`, type _float_  
**Input voltage phase 2 (V AC)**  
Dbus path: `/Ac/In/1/L2/V`, type _float_  
**Input current phase 3 (A AC)**  
Dbus path: `/Ac/In/1/L3/I`, type _float_  
**Input power phase 3 (W)**  
Dbus path: `/Ac/In/1/L3/P`, type _float_  
**Input voltage phase 3 (V AC)**  
Dbus path: `/Ac/In/1/L3/V`, type _float_  
**AC input 1 source type**  
Dbus path: `/Ac/In/1/Type`, type _enum_  
* 0 - Unused
* 1 - Grid
* 2 - Genset
* 3 - Shore


**Ac input 2 current limit (A)**  
Dbus path: `/Ac/In/2/CurrentLimit`, type _float_  
**AC input 2 source type**  
Dbus path: `/Ac/In/2/Type`, type _enum_  
* 0 - Unused
* 1 - Grid
* 2 - Genset
* 3 - Shore


**Phase count (count)**  
Dbus path: `/Ac/NumberOfPhases`, type _float_  
**Output frequency (Hz)**  
Dbus path: `/Ac/Out/L1/F`, type _float_  
**Output current phase 1 (A AC)**  
Dbus path: `/Ac/Out/L1/I`, type _float_  
**Output power phase 1 (W)**  
Dbus path: `/Ac/Out/L1/P`, type _float_  
**Output voltage phase 1 (V AC)**  
Dbus path: `/Ac/Out/L1/V`, type _float_  
**Output current phase 2 (A AC)**  
Dbus path: `/Ac/Out/L2/I`, type _float_  
**Output power phase 2 (W)**  
Dbus path: `/Ac/Out/L2/P`, type _float_  
**Output voltage phase 2 (V AC)**  
Dbus path: `/Ac/Out/L2/V`, type _float_  
**Output current phase 3 (A AC)**  
Dbus path: `/Ac/Out/L3/I`, type _float_  
**Output power phase 3 (W)**  
Dbus path: `/Ac/Out/L3/P`, type _float_  
**Output voltage phase 3 (V AC)**  
Dbus path: `/Ac/Out/L3/V`, type _float_  
**Temperature alarm**  
Dbus path: `/Alarms/HighTemperature`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**High voltage alarm**  
Dbus path: `/Alarms/HighVoltage`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**High AC-Out voltage alarm**  
Dbus path: `/Alarms/HighVoltageAcOut`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Low SOC alarm**  
Dbus path: `/Alarms/LowSoc`, type _enum_  
* 0 - No alarm
* 1 - Warning
* 2 - Alarm


**Low battery temperature alarm**  
Dbus path: `/Alarms/LowTemperature`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Low voltage alarm**  
Dbus path: `/Alarms/LowVoltage`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Low AC-Out voltage alarm**  
Dbus path: `/Alarms/LowVoltageAcOut`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Overload alarm**  
Dbus path: `/Alarms/Overload`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**High DC ripple alarm**  
Dbus path: `/Alarms/Ripple`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Battery current (A DC)**  
Dbus path: `/Dc/0/Current`, type _float_  
**Battery temperature (Degrees celsius)**  
Dbus path: `/Dc/0/Temperature`, type _float_  
**Battery voltage (V DC)**  
Dbus path: `/Dc/0/Voltage`, type _float_  
**Energy from AC-in-1 to AC-out (kWh)**  
Dbus path: `/Energy/AcIn1ToAcOut`, type _float_  
**Energy from AC-in-1 to battery (kWh)**  
Dbus path: `/Energy/AcIn1ToInverter`, type _float_  
**Energy from AC-in-2 to AC-out (kWh)**  
Dbus path: `/Energy/AcIn2ToAcOut`, type _float_  
**Energy from AC-in-2 to battery (kWh)**  
Dbus path: `/Energy/AcIn2ToInverter`, type _float_  
**Energy from AC-out to AC-in-1 (kWh)**  
Dbus path: `/Energy/AcOutToAcIn1`, type _float_  
**Energy from AC-out to AC-in-2 (kWh)**  
Dbus path: `/Energy/AcOutToAcIn2`, type _float_  
**Energy from battery to AC-in-1 (kWh)**  
Dbus path: `/Energy/InverterToAcIn1`, type _float_  
**Energy from battery to AC-in-2 (kWh)**  
Dbus path: `/Energy/InverterToAcIn2`, type _float_  
**Energy from battery to AC-out (kWh)**  
Dbus path: `/Energy/InverterToAcOut`, type _float_  
**Energy from AC-out to battery (kWh)**  
Dbus path: `/Energy/OutToInverter`, type _float_  
**Energy from solar to AC-in-1 (kWh)**  
Dbus path: `/Energy/SolarToAcIn1`, type _float_  
**Energy from solar to AC-in-2 (kWh)**  
Dbus path: `/Energy/SolarToAcIn2`, type _float_  
**Energy from solar to AC-out (kWh)**  
Dbus path: `/Energy/SolarToAcOut`, type _float_  
**Energy from solar to battery (kWh)**  
Dbus path: `/Energy/SolarToBattery`, type _float_  
**Error code**  
Dbus path: `/ErrorCode`, type _enum_  
* 0 - No error
* 1 - Battery temperature too high
* 2 - Battery voltage too high
* 3 - Battery temperature sensor miswired (+)
* 4 - Battery temperature sensor miswired (-)
* 5 - Battery temperature sensor disconnected
* 6 - Battery voltage sense miswired (+)
* 7 - Battery voltage sense miswired (-)
* 8 - Battery voltage sense disconnected
* 9 - Battery voltage wire losses too high
* 17 - Charger temperature too high
* 18 - Charger over-current
* 19 - Charger current polarity reversed
* 20 - Bulk time limit reached
* 22 - Charger temperature sensor miswired
* 23 - Charger temperature sensor disconnected
* 34 - Input current too high


**Maximum charge power today (W)**  
Dbus path: `/History/Daily/0/MaxPower`, type _float_  
**Maximum charge power today for tracker 0 (W)**  
Dbus path: `/History/Daily/0/Pv/0/MaxPower`, type _float_  
**Yield today for tracker 0 (kWh)**  
Dbus path: `/History/Daily/0/Pv/0/Yield`, type _float_  
**Maximum charge power today for tracker 1 (W)**  
Dbus path: `/History/Daily/0/Pv/1/MaxPower`, type _float_  
**Yield today for tracker 1 (kWh)**  
Dbus path: `/History/Daily/0/Pv/1/Yield`, type _float_  
**Maximum charge power today for tracker 2 (W)**  
Dbus path: `/History/Daily/0/Pv/2/MaxPower`, type _float_  
**Yield today for tracker 2 (kWh)**  
Dbus path: `/History/Daily/0/Pv/2/Yield`, type _float_  
**Yield today for tracker 3 (kWh)**  
Dbus path: `/History/Daily/0/Pv/3/Yield`, type _float_  
**Maximum charge power today for tracker 3 (W)**  
Dbus path: `/History/Daily/0/Pv/3/MaxPower`, type _float_  
**Yield today (kWh)**  
Dbus path: `/History/Daily/0/Yield`, type _float_  
**Maximum charge power yesterday (W)**  
Dbus path: `/History/Daily/1/MaxPower`, type _float_  
**Maximum charge power yesterday tracker 0 (W)**  
Dbus path: `/History/Daily/1/Pv/0/MaxPower`, type _float_  
**Yield yesterday for tracker 0 (kWh)**  
Dbus path: `/History/Daily/1/Pv/0/Yield`, type _float_  
**Maximum charge power yesterday tracker 1 (W)**  
Dbus path: `/History/Daily/1/Pv/1/MaxPower`, type _float_  
**Yield yesterday for tracker 1 (kWh)**  
Dbus path: `/History/Daily/1/Pv/1/Yield`, type _float_  
**Maximum charge power yesterday tracker 2 (W)**  
Dbus path: `/History/Daily/1/Pv/2/MaxPower`, type _float_  
**Yield yesterday for tracker 2 (kWh)**  
Dbus path: `/History/Daily/1/Pv/2/Yield`, type _float_  
**Maximum charge power yesterday tracker 3 (W)**  
Dbus path: `/History/Daily/1/Pv/3/MaxPower`, type _float_  
**Yield yesterday for tracker 3 (kWh)**  
Dbus path: `/History/Daily/1/Pv/3/Yield`, type _float_  
**Yield yesterday (kWh)**  
Dbus path: `/History/Daily/1/Yield`, type _float_  
**MPP operation mode**  
Dbus path: `/MppOperationMode`, type _enum_  
* 0 - Off
* 1 - Voltage/current limited
* 2 - MPPT active
* 255 - Not available


**PV power for tracker 0 (W)**  
Dbus path: `/Pv/0/P`, type _float_  
**PV voltage for tracker 0 (V DC)**  
Dbus path: `/Pv/0/V`, type _float_  
**PV power for tracker 1 (W)**  
Dbus path: `/Pv/1/P`, type _float_  
**PV voltage for tracker 1 (V DC)**  
Dbus path: `/Pv/1/V`, type _float_  
**PV power for tracker 2 (W)**  
Dbus path: `/Pv/2/P`, type _float_  
**PV voltage for tracker 2 (V DC)**  
Dbus path: `/Pv/2/V`, type _float_  
**PV power for tracker 3 (W)**  
Dbus path: `/Pv/3/P`, type _float_  
**PV voltage for tracker 3 (V DC)**  
Dbus path: `/Pv/3/V`, type _float_  
**PV voltage (V DC)**  
Dbus path: `/Pv/V`, type _float_  
**Relay on the Multi RS**  
Dbus path: `/Relay/0/State`, type _enum_  
* 0 - Open
* 1 - Closed


**Battery State of Charge (%)**  
Dbus path: `/Soc`, type _float_  
**Inverter/Charger state**  
Dbus path: `/State`, type _enum_  
* 0 - Off
* 1 - Low Power
* 2 - Fault
* 3 - Bulk
* 4 - Absorption
* 5 - Float
* 6 - Storage
* 7 - Equalize
* 8 - Passthru
* 9 - Inverting
* 10 - Power assist
* 11 - Power supply
* 252 - Bulk protection


**Switch position**  
Dbus path: `/Mode`, type _enum_  
* 1 - Charger Only
* 2 - Inverter Only
* 3 - On
* 4 - Off


**PV power (W)**  
Dbus path: `/Yield/Power`, type _float_  
**User yield (kWh)**  
Dbus path: `/Yield/User`, type _float_  


## Pulsemeter

This node is for obtaining information from a pulsemeter. In order to use this, set a digital input to Pulse meter first via the GUI (Under _I/O -> Digital inputs_)

### pulsemeter

**Count (number of pulses on meter)**  
Dbus path: `/Count`, type _float_  
**Aggregate (measured value) (m3)**  
Dbus path: `/Aggregate`, type _float_  


## PV Inverter

This node is for obtaining information from the PV inverter.

### pvinverter

**Total energy (kWh)**  
Dbus path: `/Ac/Energy/Forward`, type _float_  
**L1 Current (A)**  
Dbus path: `/Ac/L1/Current`, type _float_  
**L1 Energy (kWh)**  
Dbus path: `/Ac/L1/Energy/Forward`, type _float_  
**L1 Power (W)**  
Dbus path: `/Ac/L1/Power`, type _float_  
**Power limit (W)**  
Dbus path: `/Ac/PowerLimit`, type _float_  
**L1 Voltage (V)**  
Dbus path: `/Ac/L1/Voltage`, type _float_  
**L2 Current (A)**  
Dbus path: `/Ac/L2/Current`, type _float_  
**L2 Energy (kWh)**  
Dbus path: `/Ac/L2/Energy/Forward`, type _float_  
**L2 Power (W)**  
Dbus path: `/Ac/L2/Power`, type _float_  
**L2 Voltage (V)**  
Dbus path: `/Ac/L2/Voltage`, type _float_  
**L3 Current (A)**  
Dbus path: `/Ac/L3/Current`, type _float_  
**L3 Energy (kWh)**  
Dbus path: `/Ac/L3/Energy/Forward`, type _float_  
**L3 Power (W)**  
Dbus path: `/Ac/L3/Power`, type _float_  
**L3 Voltage (V)**  
Dbus path: `/Ac/L3/Voltage`, type _float_  
**Maximum Power Capacity (kW)**  
Dbus path: `/Ac/MaxPower`, type _float_  
**Total Power (W)**  
Dbus path: `/Ac/Power`, type _float_  
**Error**  
Dbus path: `/ErrorCode`, type _enum_  
* 0 - No Error


**Position**  
Dbus path: `/Position`, type _enum_  
* 0 - AC input 1
* 1 - AC output
* 2 - AC input 2


**Serial**  
Dbus path: `/Serial`, type _string_  
**Status**  
Dbus path: `/StatusCode`, type _enum_  
* 0 - Startup 0
* 1 - Startup 1
* 2 - Startup 2
* 3 - Startup 3
* 4 - Startup 4
* 5 - Startup 5
* 6 - Startup 6
* 7 - Running
* 8 - Standby
* 9 - Boot loading
* 10 - Error
* 11 - Running (MPPT)
* 12 - Running (Throttled)




## Relay

**input-relay** node reads the state of the relay(s) of the Venus device.

### system

**Venus relay 1 state**  
Dbus path: `/Relay/0/State`, type _enum_  
* 0 - Open
* 1 - Closed


**Venus relay 2 state**  
Dbus path: `/Relay/1/State`, type _enum_  
* 0 - Open
* 1 - Closed


**Venus relay 3 state**  
Dbus path: `/Relay/2/State`, type _enum_  
* 0 - Open
* 1 - Closed


**Venus relay 4 state**  
Dbus path: `/Relay/3/State`, type _enum_  
* 0 - Open
* 1 - Closed



### accharger

**Relay on the charger**  
Dbus path: `/Relay/0/State`, type _enum_  
* 0 - Open
* 1 - Closed



### battery

**Relay status**  
Dbus path: `/Relay/0/State`, type _enum_  
* 0 - Open
* 1 - Closed



### charger

**Relay on the charger**  
Dbus path: `/Relay/0/State`, type _enum_  
* 0 - Open
* 1 - Closed



### inverter

**Relay state**  
Dbus path: `/Relay/0/State`, type _enum_  
* 0 - Open
* 1 - Closed



### multi

**Relay on the Multi RS**  
Dbus path: `/Relay/0/State`, type _enum_  
* 0 - Open
* 1 - Closed



### solarcharger

**Relay on the charger**  
Dbus path: `/Relay/0/State`, type _enum_  
* 0 - Open
* 1 - Closed




## Settings

With this node several settings can be read. Currently the focus is mainly on the Carlo Gavazzi Wired AC Sensors (cgwacs).

### settings

**ESS active SoC (read only) (%)**  
Dbus path: `/Settings/CGwacs/BatteryLife/SocLimit`, type _float_  
**ESS max charge current (fractional) (%)**  
Dbus path: `/Settings/CGwacs/MaxChargePercentage`, type _float_  
**ESS max discharge current (fractional) (%)**  
Dbus path: `/Settings/CGwacs/MaxDischargePercentage`, type _float_  
**Maximum System Grid Feed In (W)**  
Dbus path: `/Settings/CGwacs/MaxFeedInPower`, type _integer_  

### hub4

**Grid limiting status**  
Dbus path: `/PvPowerLimiterActive`, type _enum_  
* 0 - Feed-in limiting is inactive
* 1 - Feed-in limiting is active




## Solar Charger

Information from the Solar charger can be read with this node.

### solarcharger

**Alarm**  
Dbus path: `/Alarms/Alarm`, type _enum_  
* 0 - No alarm
* 2 - Alarm


**High batt. voltage alarm**  
Dbus path: `/Alarms/HighVoltage`, type _enum_  
* 0 - No alarm
* 1 - Alarm


**Low batt. voltage alarm**  
Dbus path: `/Alarms/LowVoltage`, type _enum_  
* 0 - No alarm
* 1 - Alarm


**Current (A)**  
Dbus path: `/Dc/0/Current`, type _float_  
**Battery temperature (C)**  
Dbus path: `/Dc/0/Temperature`, type _float_  
**Voltage (V)**  
Dbus path: `/Dc/0/Voltage`, type _float_  
**Equalization pending**  
Dbus path: `/Equalization/Pending`, type _enum_  
* 0 - No
* 1 - Yes
* 2 - Error
* 3 - Unavailable- Unknown


**Equalization time remaining (seconds)**  
Dbus path: `/Equalization/TimeRemaining`, type _float_  
**Error code**  
Dbus path: `/ErrorCode`, type _enum_  
* 0 - No error
* 1 - #1 - Battery temperature too high
* 2 - #2 - Battery voltage too high
* 3 - #3 - Battery temperature sensor miswired (+)
* 4 - #4 - Battery temperature sensor miswired (-)
* 5 - #5 - Battery temperature sensor disconnected
* 6 - #6 - Battery voltage sense miswired (+)
* 7 - #7 - Battery voltage sense miswired (-)
* 8 - #8 - Battery voltage sense disconnected
* 9 - #9 - Battery voltage wire losses too high
* 10 - #10 - Battery voltage too low
* 11 - #11 - Battery ripple voltage on terminals too high
* 12 - #12 - Battery low state of charge
* 13 - #13 - Battery mid-point voltage issue
* 14 - #14 - Battery temperature too low
* 17 - #17 - Charger temperature too high
* 18 - #18 - Charger over-current
* 19 - #19 - Charger current polarity reversed
* 20 - #20 - Max Bulk-time exceeded
* 21 - #21 - Charger current sensor issue
* 22 - #22 - Temperature sensor miswired
* 23 - #23 - Charger temperature sensor disconnected
* 24 - #24 - Charger internal fan not detected
* 25 - #25 - Charger internal fan over-current
* 26 - #26 - Charger terminal overheated
* 27 - #27 - Charger short circuit
* 28 - #28 - Charger issue with power stage
* 29 - #29 - Over-charge protection
* 31 - #31 - Input voltage out of range
* 32 - #32 - Input voltage too low
* 33 - #33 - Input voltage too high
* 34 - #34 - PV over current
* 35 - #35 - Input excessive power
* 36 - #36 - Input polarity issue
* 37 - #37 - Input voltage absent (mains removed, fuse blown?)
* 38 - #38 - Input shutdown due to battery over-voltage
* 39 - #39 - Input shutdown due to battery over-voltage
* 40 - #40 - Internal failure (PV Input failed to shutdown)
* 41 - #41 - Inverter shutdown (panel isolation resistance too low)
* 42 - #42 - Inverter shutdown (ground current too high: >30mA)
* 43 - #43 - Inverter shutdown (voltage over ground relay too high)
* 50 - #50 - Inverter overload (iit protection)
* 51 - #51 - Inverter temperature too high
* 52 - #52 - Inverter excessive current
* 53 - #53 - Inverter dc level (internal dc rail voltage)
* 54 - #54 - Inverter ac level (output voltage not ok)
* 55 - #55 - Inverter dc fail (dc on output)
* 56 - #56 - Inverter ac fail (shape wrong)*/
* 57 - #57 - Inverter ac on output (inverter only)
* 58 - #58 - Inverter bridge fault (hardware signal)
* 59 - #59 - ACIN1 relay test fault
* 60 - #60 - ACIN2 relay test fault
* 65 - #65 - Device disappeared during parallel operation (broken cable?)
* 66 - #66 - Incompatible device encountered for parallel operation (e.g. old firmware/different settings)
* 67 - #67 - No BMS
* 68 - #68 - Network misconfigured
* 113 - #113 - Non-volatile storage write error
* 114 - #114 - CPU temperature to high
* 115 - #115 - CAN/SCI communication lost (when critical)
* 116 - #116 - Calibration data lost
* 117 - #117 - Incompatible firmware encountered
* 118 - #118 - Incompatible hardware encountered
* 119 - #119 - Settings data lost
* 120 - #120 - Reference voltage failure
* 121 - #121 - Tester fail
* 122 - #122 - Non-volatile history data invalid/corrupted
* 200 - #200 - Internal error
* 201 - #201 - Internal error
* 203 - #203 - Internal error
* 205 - #205 - Internal error
* 212 - #212 - Internal error
* 215 - #215 - Internal error


**Maximum charge power today (W)**  
Dbus path: `/History/Daily/0/MaxPower`, type _float_  
**Maximum charge power today for tracker 0 (W)**  
Dbus path: `/History/Daily/0/Pv/0/MaxPower`, type _float_  
**Yield today for tracker 0 (kWh)**  
Dbus path: `/History/Daily/0/Pv/0/Yield`, type _float_  
**Maximum charge power today for tracker 1 (W)**  
Dbus path: `/History/Daily/0/Pv/1/MaxPower`, type _float_  
**Yield today for tracker 1 (kWh)**  
Dbus path: `/History/Daily/0/Pv/1/Yield`, type _float_  
**Maximum charge power today for tracker 2 (W)**  
Dbus path: `/History/Daily/0/Pv/2/MaxPower`, type _float_  
**Yield today for tracker 2 (kWh)**  
Dbus path: `/History/Daily/0/Pv/2/Yield`, type _float_  
**Maximum charge power today for tracker 3 (W)**  
Dbus path: `/History/Daily/0/Pv/3/MaxPower`, type _float_  
**Yield today for tracker 3 (kWh)**  
Dbus path: `/History/Daily/0/Pv/3/Yield`, type _float_  
**Yield today (kWh)**  
Dbus path: `/History/Daily/0/Yield`, type _float_  
**Maximum charge power yesterday (W)**  
Dbus path: `/History/Daily/1/MaxPower`, type _float_  
**Maximum charge power yesterday tracker 0 (W)**  
Dbus path: `/History/Daily/1/Pv/0/MaxPower`, type _float_  
**Yield yesterday for tracker 0 (kWh)**  
Dbus path: `/History/Daily/1/Pv/0/Yield`, type _float_  
**Maximum charge power yesterday tracker 1 (W)**  
Dbus path: `/History/Daily/1/Pv/1/MaxPower`, type _float_  
**Yield yesterday for tracker 1 (kWh)**  
Dbus path: `/History/Daily/1/Pv/1/Yield`, type _float_  
**Maximum charge power yesterday tracker 2 (W)**  
Dbus path: `/History/Daily/1/Pv/2/MaxPower`, type _float_  
**Yield yesterday for tracker 2 (kWh)**  
Dbus path: `/History/Daily/1/Pv/2/Yield`, type _float_  
**Maximum charge power yesterday tracker 3 (W)**  
Dbus path: `/History/Daily/1/Pv/3/MaxPower`, type _float_  
**Yield yesterday for tracker 3 (kWh)**  
Dbus path: `/History/Daily/1/Pv/3/Yield`, type _float_  
**Yield yesterday (kWh)**  
Dbus path: `/History/Daily/1/Yield`, type _float_  
**Load state**  
Dbus path: `/Load/State`, type _enum_  
* 0 - Off
* 1 - On


**Charger on/off**  
Dbus path: `/Mode`, type _enum_  
* 1 - On
* 4 - Off


**MPP operation mode**  
Dbus path: `/MppOperationMode`, type _enum_  
* 0 - Off
* 1 - Voltage or current limited
* 2 - MPPT Tracker active
* 255 - Not available


**Tracker 1 power**  
Dbus path: `/Pv/0/P`, type _float_  
**Tracker 1 voltage**  
Dbus path: `/Pv/0/V`, type _float_  
**Tracker 2 power**  
Dbus path: `/Pv/1/P`, type _float_  
**Tracker 2 voltage**  
Dbus path: `/Pv/1/V`, type _float_  
**Tracker 3 power**  
Dbus path: `/Pv/2/P`, type _float_  
**Tracker 3 voltage**  
Dbus path: `/Pv/2/V`, type _float_  
**Tracker 4 power**  
Dbus path: `/Pv/3/P`, type _float_  
**Tracker 4 voltage**  
Dbus path: `/Pv/3/V`, type _float_  
**PV voltage**  
Dbus path: `/Pv/V`, type _float_  
**Relay on the charger**  
Dbus path: `/Relay/0/State`, type _enum_  
* 0 - Open
* 1 - Closed


**Charge state**  
Dbus path: `/State`, type _enum_  
* 0 - Off
* 2 - Fault
* 3 - Bulk
* 4 - Absorption
* 5 - Float
* 6 - Storage
* 7 - Equalize
* 245 - Off
* 247 - Equalize
* 252 - Ext. Control


**PV Power (W)**  
Dbus path: `/Yield/Power`, type _float_  
**Yield since last update (kWh)**  
Dbus path: `/Yield/System`, type _string_  
**Yield since reset (kWh)**  
Dbus path: `/Yield/User`, type _string_  


## System

This input node takes is for retrieving information from the com.victronenergy.system dbus path.

### system

**AC-Input**  
Dbus path: `/Ac/ActiveIn/Source`, type _enum_  
* 0 - Not available
* 1 - Grid
* 2 - Generator
* 3 - Shore
* 240 - Inverting


**AC Consumption L1 (W)**  
Dbus path: `/Ac/Consumption/L1/Power`, type _float_  
**AC Consumption L2 (W)**  
Dbus path: `/Ac/Consumption/L2/Power`, type _float_  
**AC Consumption L3 (W)**  
Dbus path: `/Ac/Consumption/L3/Power`, type _float_  
**Genset Device Type**  
Dbus path: `/Ac/Genset/DeviceType`, type _float_  
**Genset L1 (W)**  
Dbus path: `/Ac/Genset/L1/Power`, type _float_  
**Genset L2 (W)**  
Dbus path: `/Ac/Genset/L2/Power`, type _float_  
**Genset L3 (W)**  
Dbus path: `/Ac/Genset/L3/Power`, type _float_  
**Genset Number Of Phases**  
Dbus path: `/Ac/Genset/NumberOfPhases`, type _integer_  
**Grid Device Type**  
Dbus path: `/Ac/Grid/DeviceType`, type _float_  
**Grid L1 (W)**  
Dbus path: `/Ac/Grid/L1/Power`, type _float_  
**Grid L2 (W)**  
Dbus path: `/Ac/Grid/L2/Power`, type _float_  
**Grid L3 (W)**  
Dbus path: `/Ac/Grid/L3/Power`, type _float_  
**Grid Number Of Phases**  
Dbus path: `/Ac/Grid/NumberOfPhases`, type _integer_  
**PV Power AC-tied on Generator L1**  
Dbus path: `/Ac/PvOnGenset/L1/Power`, type _float_  
**PV Power AC-tied on Generator L2**  
Dbus path: `/Ac/PvOnGenset/L2/Power`, type _float_  
**PV Power AC-tied on Generator L3**  
Dbus path: `/Ac/PvOnGenset/L3/Power`, type _float_  
**PV Power AC-tied on Generator Number Of Phases**  
Dbus path: `/Ac/PvOnGenset/NumberOfPhases`, type _integer_  
**PV - AC-coupled on input L1 (W)**  
Dbus path: `/Ac/PvOnGrid/L1/Power`, type _float_  
**PV - AC-coupled on input L2 (W)**  
Dbus path: `/Ac/PvOnGrid/L2/Power`, type _float_  
**PV - AC-coupled on input L3 (W)**  
Dbus path: `/Ac/PvOnGrid/L3/Power`, type _float_  
**PV - AC-coupled on input Number Of Phases**  
Dbus path: `/Ac/PvOnGrid/NumberOfPhases`, type _integer_  
**PV - AC-coupled on output L1 (W)**  
Dbus path: `/Ac/PvOnOutput/L1/Power`, type _float_  
**PV - AC-coupled on output L2 (W)**  
Dbus path: `/Ac/PvOnOutput/L2/Power`, type _float_  
**PV - AC-coupled on output L3 (W)**  
Dbus path: `/Ac/PvOnOutput/L3/Power`, type _float_  
**PV - AC-coupled on output Number Of Phases**  
Dbus path: `/Ac/PvOnOutput/NumberOfPhases`, type _integer_  
**Buzzer State**  
Dbus path: `/Buzzer/State`, type _float_  
**Battery Consumed Amphours (Ah)**  
Dbus path: `/Dc/Battery/ConsumedAmphours`, type _float_  
**Battery current (A)**  
Dbus path: `/Dc/Battery/Current`, type _float_  
**Battery Power (W)**  
Dbus path: `/Dc/Battery/Power`, type _float_  
**Battery State of Charge (%)**  
Dbus path: `/Dc/Battery/Soc`, type _float_  
**Battery state**  
Dbus path: `/Dc/Battery/State`, type _enum_  
* 0 - idle
* 1 - charging
* 2 - discharging


**Battery temperature (C)**  
Dbus path: `/Dc/Battery/Temperature`, type _float_  
**Battery Time to Go (h)**  
Dbus path: `/Dc/Battery/TimeToGo`, type _float_  
**Battery voltage (V)**  
Dbus path: `/Dc/Battery/Voltage`, type _float_  
**AC-Chargers - power (W)**  
Dbus path: `/Dc/Charger/Power`, type _integer_  
**MPPTs - current (A)**  
Dbus path: `/Dc/Pv/Current`, type _float_  
**MPPTs - power (W)**  
Dbus path: `/Dc/Pv/Power`, type _float_  
**DC System (W)**  
Dbus path: `/Dc/System/Power`, type _float_  
**VE.Bus charge current (A)**  
Dbus path: `/Dc/Vebus/Current`, type _float_  
**VE.Bus charge power (W)**  
Dbus path: `/Dc/Vebus/Power`, type _float_  
**Serial (System)**  
Dbus path: `/Serial`, type _string_  
**System type**  
Dbus path: `/SystemType`, type _string_  
**Time off (s)**  
Dbus path: `/Timers/TimeOff`, type _float_  
**Time generator (s)**  
Dbus path: `/Timers/TimeOnGenerator`, type _float_  
**Time grid (s)**  
Dbus path: `/Timers/TimeOnGrid`, type _float_  
**Time inverting (s)**  
Dbus path: `/Timers/TimeOnInverter`, type _float_  

### settings

**System name**  
Dbus path: `/Settings/SystemSetup/SystemName`, type _string_  


## Tank Sensor

The input-tank node is for retrieving tank level sensor information.Also see the manual for more information.

### tank

**Tank capacity (m3)**  
Dbus path: `/Capacity`, type _float_  
**Fluid type**  
Dbus path: `/FluidType`, type _enum_  
* 0 - Fuel
* 1 - Fresh water
* 2 - Waste water
* 3 - Live well
* 4 - Oil
* 5 - Black water (sewage)
* 6 - Gasoline
* 7 - Diesel
* 8 - Liquid Petroleum Gas (LPG)
* 9 - Liquid Natural Gas (LNG)
* 10 - Hydraulic oil
* 11 - Raw water


**Tank level (%)**  
Dbus path: `/Level`, type _float_  
**Product ID**  
Dbus path: `/ProductId`, type _float_  
**Fluid remaining (m3)**  
Dbus path: `/Remaining`, type _float_  
**Tank sensor status**  
Dbus path: `/Status`, type _enum_  
* 0 - Ok
* 1 - Disconnected
* 2 - Short circuited
* 3 - Unknown




## Temperature Sensor

**input-temperature** node reads the temperate information from the dbus. This means that source of the temperature sensor can obtain its information from different sources (e.g. directly connected probe or Bluetooth connected Ruuvi tag).See the manual for information on connecting a temperature sensor.

### temperature

**Acceleration X (g)**  
Dbus path: `/AccelX`, type _float_  
**Acceleration Y (g)**  
Dbus path: `/AccelY`, type _float_  
**Acceleration Z (g)**  
Dbus path: `/AccelZ`, type _float_  
**Sensor battery voltage (V)**  
Dbus path: `/BatteryVoltage`, type _float_  
**Humidity (%)**  
Dbus path: `/Humidity`, type _float_  
**Temperature offset**  
Dbus path: `/Offset`, type _float_  
**Pressure (kPa)**  
Dbus path: `/Pressure`, type _float_  
**Product ID**  
Dbus path: `/ProductId`, type _float_  
**Temperature scale factor**  
Dbus path: `/Scale`, type _float_  
**Sensor status**  
Dbus path: `/Status`, type _enum_  
* 0 - Ok
* 1 - Disconnected
* 2 - Short circuited
* 3 - Reverse polarity
* 4 - Unknown


**Temperature (C)**  
Dbus path: `/Temperature`, type _float_  
**Sensor type**  
Dbus path: `/TemperatureType`, type _enum_  
* 0 - Battery
* 1 - Fridge
* 2 - Generic



### tank

**Sensor battery voltage (V)**  
Dbus path: `/BatteryVoltage`, type _float_  
**Temperature (C)**  
Dbus path: `/Temperature`, type _float_  


## VE.Bus System

Information from VE.Bus connected devices can be obtained with this node.

### vebus

**Active input**  
Dbus path: `/Ac/ActiveIn/ActiveInput`, type _enum_  
* 0 - AC Input 1
* 1 - AC Input 2
* 240 - Disconnected


**Active input current limit (A)**  
Dbus path: `/Ac/ActiveIn/CurrentLimit`, type _float_  
**Input frequency 1 (Hz)**  
Dbus path: `/Ac/ActiveIn/L1/F`, type _float_  
**Input current phase 1 (A)**  
Dbus path: `/Ac/ActiveIn/L1/I`, type _float_  
**Input power 1 (W)**  
Dbus path: `/Ac/ActiveIn/L1/P`, type _float_  
**Input voltage phase 1 (VAC)**  
Dbus path: `/Ac/ActiveIn/L1/V`, type _float_  
**Input frequency 2 (Hz)**  
Dbus path: `/Ac/ActiveIn/L2/F`, type _float_  
**Input current phase 2 (A)**  
Dbus path: `/Ac/ActiveIn/L2/I`, type _float_  
**Input power 2 (W)**  
Dbus path: `/Ac/ActiveIn/L2/P`, type _float_  
**Input voltage phase 2 (VAC)**  
Dbus path: `/Ac/ActiveIn/L2/V`, type _float_  
**Input frequency 3 (Hz)**  
Dbus path: `/Ac/ActiveIn/L3/F`, type _float_  
**Input current phase 3 (A)**  
Dbus path: `/Ac/ActiveIn/L3/I`, type _float_  
**Input power 3 (W)**  
Dbus path: `/Ac/ActiveIn/L3/P`, type _float_  
**Input voltage phase 3 (VAC)**  
Dbus path: `/Ac/ActiveIn/L3/V`, type _float_  
**Input 1 current limit (A)**  
Dbus path: `/Ac/In/1/CurrentLimit`, type _float_  
**Input 1 current limit is adjustable**  
Dbus path: `/Ac/In/1/CurrentLimitIsAdjustable`, type _enum_  
* 0 - No
* 1 - Yes


**Input 2 current limit (A)**  
Dbus path: `/Ac/In/2/CurrentLimit`, type _float_  
**Input 2 current limit is adjustable**  
Dbus path: `/Ac/In/2/CurrentLimitIsAdjustable`, type _enum_  
* 0 - No
* 1 - Yes


**Phase count**  
Dbus path: `/Ac/NumberOfPhases`, type _float_  
**Output frequency (Hz)**  
Dbus path: `/Ac/Out/L1/F`, type _float_  
**Output current phase 1 (A)**  
Dbus path: `/Ac/Out/L1/I`, type _float_  
**Output power 1 (W)**  
Dbus path: `/Ac/Out/L1/P`, type _float_  
**Output voltage phase 1 (VAC)**  
Dbus path: `/Ac/Out/L1/V`, type _float_  
**Output current phase 2 (A)**  
Dbus path: `/Ac/Out/L2/I`, type _float_  
**Output power 2 (W)**  
Dbus path: `/Ac/Out/L2/P`, type _float_  
**Output voltage phase 2 (VAC)**  
Dbus path: `/Ac/Out/L2/V`, type _float_  
**Output current phase 3 (A)**  
Dbus path: `/Ac/Out/L3/I`, type _float_  
**Output power 3 (W)**  
Dbus path: `/Ac/Out/L3/P`, type _float_  
**Output voltage phase 3 (VAC)**  
Dbus path: `/Ac/Out/L3/V`, type _float_  
**AC input 1 ignored**  
Dbus path: `/Ac/State/IgnoreAcIn1`, type _enum_  
* 0 - AC input not ignored
* 1 - AC input ignored


**AC input 2 ignored**  
Dbus path: `/Ac/State/IgnoreAcIn2`, type _enum_  
* 0 - AC input not ignored
* 1 - AC input ignored


**Grid lost alarm**  
Dbus path: `/Alarms/GridLost`, type _enum_  
* 0 - Ok
* 2 - Alarm


**Temperature**  
Dbus path: `/Alarms/HighTemperature`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Temperature alarm L1**  
Dbus path: `/Alarms/L1/HighTemperature`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Low battery alarm L1**  
Dbus path: `/Alarms/L1/LowBattery`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Overload alarm L1**  
Dbus path: `/Alarms/L1/Overload`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Ripple alarm L1**  
Dbus path: `/Alarms/L1/Ripple`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Temperature alarm L2**  
Dbus path: `/Alarms/L2/HighTemperature`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Low battery alarm L2**  
Dbus path: `/Alarms/L2/LowBattery`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Overload alarm L2**  
Dbus path: `/Alarms/L2/Overload`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Ripple alarm L2**  
Dbus path: `/Alarms/L2/Ripple`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Temperature alarm L3**  
Dbus path: `/Alarms/L3/HighTemperature`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Low battery alarm L3**  
Dbus path: `/Alarms/L3/LowBattery`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Overload alarm L3**  
Dbus path: `/Alarms/L3/Overload`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Ripple alarm L3**  
Dbus path: `/Alarms/L3/Ripple`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Low battery**  
Dbus path: `/Alarms/LowBattery`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Overload**  
Dbus path: `/Alarms/Overload`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Phase Rotation**  
Dbus path: `/Alarms/PhaseRotation`, type _enum_  
* 0 - Ok
* 1 - Warning


**Temperatur sensor alarm**  
Dbus path: `/Alarms/TemperatureSensor`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**Voltage sensor alarm**  
Dbus path: `/Alarms/VoltageSensor`, type _enum_  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


**BMS allows battery to be charged**  
Dbus path: `/Bms/AllowToCharge`, type _enum_  
* 0 - No
* 1 - Yes


**BMS allows battery to be discharged**  
Dbus path: `/Bms/AllowToDischarge`, type _enum_  
* 0 - No
* 1 - Yes


**VE.Bus BMS is expected**  
Dbus path: `/Bms/BmsExpected`, type _enum_  
* 0 - No
* 1 - Yes


**VE.Bus BMS error**  
Dbus path: `/Bms/Error`, type _enum_  
* 0 - No
* 1 - Yes


**Current (A)**  
Dbus path: `/Dc/0/Current`, type _float_  
**Temperature (C)**  
Dbus path: `/Dc/0/Temperature`, type _float_  
**Voltage (V)**  
Dbus path: `/Dc/0/Voltage`, type _float_  
**Energy ACIn1 to AcOut (kWh)**  
Dbus path: `/Energy/AcIn1ToAcOut`, type _float_  
**Energy AcIn1 to Inverter (kWh)**  
Dbus path: `/Energy/AcIn1ToInverter`, type _float_  
**Energy ACIn2 to AcOut (kWh)**  
Dbus path: `/Energy/AcIn2ToAcOut`, type _float_  
**Energy ACIn2 to Inverter (kWh)**  
Dbus path: `/Energy/AcIn2ToInverter`, type _float_  
**Energy AcOut to AcIn1 (kWh)**  
Dbus path: `/Energy/AcOutToAcIn1`, type _float_  
**Energy AcOut to AcIn2 (kWh)**  
Dbus path: `/Energy/AcOutToAcIn2`, type _float_  
**Energy Inverter to AcIn1 (kWh)**  
Dbus path: `/Energy/InverterToAcIn1`, type _float_  
**Energy Inverter to AcIn2 (kWh)**  
Dbus path: `/Energy/InverterToAcIn2`, type _float_  
**Inverter To AcOut (kWh)**  
Dbus path: `/Energy/InverterToAcOut`, type _float_  
**AcOut to Inverter (kWh)**  
Dbus path: `/Energy/OutToInverter`, type _float_  
**Solar offset voltage**  
Dbus path: `/Hub4/FixSolarOffsetTo100mV`, type _enum_  
* 0 - OvervoltageFeedIn uses 1V offset
* 1 - OvervoltageFeedIn uses 0.1V offset


**Sustain active**  
Dbus path: `/Hub4/Sustain`, type _enum_  
* 0 - Sustain inactive
* 1 - Sustain active


**AcPowerSetpoint acts as feed-in limit**  
Dbus path: `/Hub4/TargetPowerIsMaxFeedIn`, type _enum_  
* 0 - AcPowerSetpoint interpreted normally
* 1 - AcPowerSetpoint is OvervoltageFeedIn limit


**Switch Position**  
Dbus path: `/Mode`, type _enum_  
* 1 - Charger Only
* 2 - Inverter Only
* 3 - On
* 4 - Off


**Mode is adjustable**  
Dbus path: `/ModeIsAdjustable`, type _enum_  
* 0 - No
* 1 - Yes


**VE.Bus state of charge (%)**  
Dbus path: `/Soc`, type _float_  
**VE.Bus state**  
Dbus path: `/State`, type _enum_  
* 0 - Off
* 1 - Low Power
* 2 - Fault
* 3 - Bulk
* 4 - Absorption
* 5 - Float
* 6 - Storage
* 7 - Equalize
* 8 - Passthru
* 9 - Inverting
* 10 - Power assist
* 11 - Power supply
* 252 - Bulk protect


**VE.Bus Error**  
Dbus path: `/VebusError`, type _enum_  
* 0 - No error
* 1 - VE.Bus Error 1: Device is switched off because one of the other phases in the system has switched off
* 2 - VE.Bus Error 2: New and old types MK2 are mixed in the system
* 3 - VE.Bus Error 3: Not all, or more than, the expected devices were found in the system
* 4 - VE.Bus Error 4: No other device whatsoever detected
* 5 - VE.Bus Error 5: Overvoltage on AC-out
* 6 - VE.Bus Error 6: Error in DDC Program
* 7 - VE.Bus Error 7:  BMS connected, which requires an Assistant, but no assistant found
* 8 - VE.Bus Error 8: Ground relay test failed
* 9 - VE.Bus Error 9
* 10 - VE.Bus Error 10: System time synchronisation problem occurred
* 11 - VE.Bus Error 11: Relay test fault
* 12 - VE.Bus Error 12
* 13 - VE.Bus Error 13
* 14 - VE.Bus Error 14: Device cannot transmit data
* 15 - VE.Bus Error 15
* 16 - VE.Bus Error 16: Awaiting configuration or dongle missing
* 17 - VE.Bus Error 17: Phase master missing
* 18 - VE.Bus Error 18: AC Overvoltage on the output of a slave has occurred while already switched off
* 19 - VE.Bus Error 19
* 20 - VE.Bus Error 20
* 21 - VE.Bus Error 21
* 22 - VE.Bus Error 22: This device cannot function as slave
* 23 - VE.Bus Error 23
* 24 - VE.Bus Error 24: Switch-over system protection initiated
* 25 - VE.Bus Error 25: Firmware incompatibility. The firmware of one of the connected device is not sufficiently up to date to operate in conjunction with this device
* 26 - VE.Bus Error 26: Internal error
* 27 - VE.Bus Error 27
* 28 - VE.Bus Error 28
* 29 - VE.Bus Error 29
* 30 - VE.Bus Error 30
* 31 - VE.Bus Error 31
* 32 - VE.Bus Error 32




## AC Charger Control

This node is for controlling the AC charger.

### charger

**AC Current limit (A)**  
Dbus path: `/Ac/In/CurrentLimit`, type _float_  
**Charger on/off**  
Dbus path: `/Mode`, type _enum_  
* 1 - On
* 4 - Off


**Relay on the charger**  
Dbus path: `/Relay/0/State`, type _enum_  
* 0 - Open
* 1 - Closed




## Charger Control

This node allows for controlling a connected charger.

### charger

**AC Current limit (A AC)**  
Dbus path: `/Ac/In/CurrentLimit`, type _float_  
**Charger on/off**  
Dbus path: `/Mode`, type _enum_  
* 0 - Off
* 1 - On




## ESS Control

This node allows for controlling the Energy Storage System (ESS).

### vebus

**Disable charge**  
Dbus path: `/Hub4/DisableCharge`, type _enum_  
* 0 - No
* 1 - Yes


**Disable feed-in**  
Dbus path: `/Hub4/DisableFeedIn`, type _enum_  
* 0 - No
* 1 - Yes


**Feed in overvoltage**  
Dbus path: `/Hub4/DoNotFeedInOvervoltage`, type _enum_  
* 0 - Yes
* 1 - No


**AC Power L1 setpoint (W)**  
Dbus path: `/Hub4/L1/AcPowerSetpoint`, type _integer_  
**Maximum overvoltage feed-in power L1 (W)**  
Dbus path: `/Hub4/L1/MaxFeedInPower`, type _integer_  
**AC Power L2 setpoint (W)**  
Dbus path: `/Hub4/L2/AcPowerSetpoint`, type _integer_  
**Maximum overvoltage feed-in power L2 (W)**  
Dbus path: `/Hub4/L2/MaxFeedInPower`, type _integer_  
**AC Power L3 setpoint (W)**  
Dbus path: `/Hub4/L3/AcPowerSetpoint`, type _integer_  
**Maximum overvoltage feed-in power L3 (W)**  
Dbus path: `/Hub4/L3/MaxFeedInPower`, type _integer_  

### settings

**Grid set-point (W)**  
Dbus path: `/Settings/CGwacs/AcPowerSetPoint`, type _integer_  
**Minimum Discharge SOC (%)**  
Dbus path: `/Settings/CGwacs/BatteryLife/MinimumSocLimit`, type _integer_  
**ESS state**  
Dbus path: `/Settings/CGwacs/BatteryLife/State`, type _enum_  
* 1 - BatteryLife enabled (GUI controlled)
* 2 - Optimized Mode /w BatteryLife: self consumption
* 3 - Optimized Mode /w BatteryLife: self consumption, SoC exceeds 85%
* 4 - Optimized Mode /w BatteryLife: self consumption, SoC at 100%
* 5 - Optimized Mode /w BatteryLife: SoC below dynamic SoC limit
* 6 - Optimized Mode /w BatteryLife: SoC has been below SoC limit for more than 24 hours. Charging the battery (5A)
* 7 - Optimized Mode /w BatteryLife: Inverter/Charger is in sustain mode
* 8 - Optimized Mode /w BatteryLife: recharging, SoC dropped by 5% or more below the minimum SoC
* 9 - 'Keep batteries charged' mode is enabled
* 10 - Optimized mode w/o BatteryLife: self consumption, SoC at or above minimum SoC
* 11 - Optimized mode w/o BatteryLife: self consumption, SoC is below minimum SoC
* 12 - Optimized mode w/o BatteryLife: recharging, SoC dropped by 5% or more below minimum SoC


**ESS mode**  
Dbus path: `/Settings/CGwacs/Hub4Mode`, type _enum_  
* 1 - Optimized mode or 'keep batteries charged' and phase compensation enabled
* 2 - Optimized mode or 'keep batteries charged' and phase compensation disabled
* 3 - External control


**Max inverter power (W)**  
Dbus path: `/Settings/CGwacs/MaxDischargePower`, type _integer_  
**Maximum System Grid Feed In (W)**  
Dbus path: `/Settings/CGwacs/MaxFeedInPower`, type _integer_  
**Feed excess DC-coupled PV into grid**  
Dbus path: `/Settings/CGwacs/OvervoltageFeedIn`, type _enum_  
* 0 - Don’t feed excess DC-tied PV into grid
* 1 - Feed excess DC-tied PV into the grid


**Don’t feed excess AC-coupled PV into grid**  
Dbus path: `/Settings/CGwacs/PreventFeedback`, type _enum_  
* 0 - Feed excess AC-tied PV into grid
* 1 - Don’t feed excess AC-tied PV into the grid


**Charge current limit (A)**  
Dbus path: `/Settings/SystemSetup/MaxChargeCurrent`, type _float_  


## EV Charger Control

With this node the ev charger can be controlled.

### evcharger

**Maximum charge current (A)**  
Dbus path: `/MaxCurrent`, type _float_  
**Mode**  
Dbus path: `/Mode`, type _enum_  
* 0 - Manual
* 1 - Auto


**Position**  
Dbus path: `/Position`, type _enum_  
* 0 - AC input 1
* 1 - AC output
* 2 - AC input 2


**Set charge current (manual mode) (A)**  
Dbus path: `/SetCurrent`, type _float_  
**Start/stop charging (manual mode)**  
Dbus path: `/StartStop`, type _enum_  
* 0 - Stop
* 1 - Start




## GX Generator Control

This node can be used for controlling a generator via the relay. In order to use the relay for controlling a generator, make sure to set the relay to _Generator_ via the Venos OS GUI first

### generator

**Auto start enabled/disabled**  
Dbus path: `/AutoStartEnabled`, type _enum_  
* 0 - Autostart disabled
* 1 - Autostart enabled


**Manual Start**  
Dbus path: `/ManualStart`, type _enum_  
* 0 - Stop generator
* 1 - Start generator




## Inverter Control

This node can be used for controlling the inverter.

### inverter

**Mode**  
Dbus path: `/Mode`, type _enum_  
* 2 - Inverter on
* 4 - Off
* 5 - Low Power/ECO




## Multi Control

Multi RS output node.

### multi

**Ac input 1 current limit (A)**  
Dbus path: `/Ac/In/1/CurrentLimit`, type _float_  
**Ac input 2 current limit (A)**  
Dbus path: `/Ac/In/2/CurrentLimit`, type _float_  
**Switch position**  
Dbus path: `/Mode`, type _enum_  
* 1 - Charger Only
* 2 - Inverter Only
* 3 - On
* 4 - Off




## PV Inverter Control

This node is for setting information into the PV inverter.

### pvinverter

**Power limit (W)**  
Dbus path: `/Ac/PowerLimit`, type _float_  


## Relay Control

The relays of the Venus device can be controled with this node. Make sure to set the relay(s) to **Manual** via the Venus OS GUI first. 

### system

**Venus relay 1 state**  
Dbus path: `/Relay/0/State`, type _enum_  
* 0 - Open
* 1 - Closed


**Venus relay 2 state**  
Dbus path: `/Relay/1/State`, type _enum_  
* 0 - Open
* 1 - Closed


**Venus relay 3 state**  
Dbus path: `/Relay/2/State`, type _enum_  
* 0 - Open
* 1 - Closed


**Venus relay 4 state**  
Dbus path: `/Relay/3/State`, type _enum_  
* 0 - Open
* 1 - Closed



### battery

**Relay status**  
Dbus path: `/Relay/0/State`, type _enum_  
* 0 - Open
* 1 - Closed



### charger

**Relay on the charger**  
Dbus path: `/Relay/0/State`, type _enum_  
* 0 - Open
* 1 - Closed



### solarcharger

**Relay on the charger**  
Dbus path: `/Relay/0/State`, type _enum_  
* 0 - Open
* 1 - Closed



### inverter

**Relay state**  
Dbus path: `/Relay/0/State`, type _enum_  
* 0 - Open
* 1 - Closed




## Settings Control

With this node several settings can be adjusted. Currently the focus is mainly on the Carlo Gavazzi Wired AC Sensors (cgwacs).

### settings

**ESS control loop setpoint (W)**  
Dbus path: `/Settings/CGwacs/AcPowerSetPoint`, type _float_  
**ESS Minimum SoC (unless grid fails) (%)**  
Dbus path: `/Settings/CGwacs/BatteryLife/MinimumSocLimit`, type _float_  
**ESS BatteryLife state**  
Dbus path: `/Settings/CGwacs/BatteryLife/State`, type _enum_  
* 0 - Unused, BL disabled
* 1 - Restarting
* 2 - Self-consumption
* 3 - Self-consumption
* 4 - Self-consumption
* 5 - Discharge disabled
* 6 - Force charge
* 7 - Sustain
* 8 - Low Soc Recharge
* 9 - Keep batteries charged
* 10 - BL Disabled
* 11 - BL Disabled (Low SoC)
* 12 - BL Disabled (Low SOC recharge)


**DVCC system max charge current (A DC)**  
Dbus path: `/Settings/SystemSetup/MaxChargeCurrent`, type _float_  
**ESS Mode**  
Dbus path: `/Settings/CGwacs/Hub4Mode`, type _enum_  
* 1 - ESS with Phase Compensation
* 2 - ESS without phase compensation
* 3 - Disabled/External Control


**ESS max charge current (fractional) (%)**  
Dbus path: `/Settings/CGwacs/MaxChargePercentage`, type _float_  
**ESS max discharge current (fractional) (%)**  
Dbus path: `/Settings/CGwacs/MaxDischargePercentage`, type _float_  
**ESS max discharge current (W)**  
Dbus path: `/Settings/CGwacs/MaxDischargePower`, type _float_  
**Maximum System Grid Feed In (W)**  
Dbus path: `/Settings/CGwacs/MaxFeedInPower`, type _float_  
**Feed excess DC-coupled PV into grid**  
Dbus path: `/Settings/CGwacs/OvervoltageFeedIn`, type _enum_  
* 0 - Don’t feed excess DC-tied PV into grid
* 1 - Feed excess DC-tied PV into the grid


**AC-coupled PV - grid feed in excess**  
Dbus path: `/Settings/CGwacs/PreventFeedback`, type _enum_  
* 0 - Feed excess AC-tied PV into grid
* 1 - Don’t feed excess AC-tied PV into the grid


**Limit managed battery voltage (V DC)**  
Dbus path: `/Settings/SystemSetup/MaxChargeVoltage`, type _float_  


## Solar Charger Control

With this node the solar charger can be switched on and off.

### solarcharger

**Charger on/off**  
Dbus path: `/Mode`, type _enum_  
* 1 - On
* 4 - Off




## VE.Bus System Control

This output node is for writing to VE.Bus connected devices.

### vebus

**Active input current limit (A)**  
Dbus path: `/Ac/ActiveIn/CurrentLimit`, type _float_  
**Input 1 current limit (A)**  
Dbus path: `/Ac/In/1/CurrentLimit`, type _float_  
**Input 2 current limit (A)**  
Dbus path: `/Ac/In/2/CurrentLimit`, type _float_  
**ESS disable charge flag phase**  
Dbus path: `/Hub4/DisableCharge`, type _enum_  
* 0 - Charge allowed
* 1 - Charge disabled


**ESS disable feedback flag phase**  
Dbus path: `/Hub4/DisableFeedIn`, type _enum_  
* 0 - Feed in allowed
* 1 - Feed in disabled


**Feed DC overvoltage into grid**  
Dbus path: `/Hub4/DoNotFeedInOvervoltage`, type _enum_  
* 0 - Feed in overvoltage
* 1 - Do not feed in overvoltage


**Solar offset voltage**  
Dbus path: `/Hub4/FixSolarOffsetTo100mV`, type _enum_  
* 0 - OvervoltageFeedIn uses 1V offset
* 1 - OvervoltageFeedIn uses 0.1V offset


**ESS power setpoint phase 1 (W)**  
Dbus path: `/Hub4/L1/AcPowerSetpoint`, type _float_  
**Maximum overvoltage feed-in power L1 (W)**  
Dbus path: `/Hub4/L1/MaxFeedInPower`, type _float_  
**ESS power setpoint phase 2 (W)**  
Dbus path: `/Hub4/L2/AcPowerSetpoint`, type _float_  
**Maximum overvoltage feed-in power L2 (W)**  
Dbus path: `/Hub4/L2/MaxFeedInPower`, type _float_  
**ESS power setpoint phase 3 (W)**  
Dbus path: `/Hub4/L3/AcPowerSetpoint`, type _float_  
**Maximum overvoltage feed-in power L3 (W)**  
Dbus path: `/Hub4/L3/MaxFeedInPower`, type _float_  
**AcPowerSetpoint acts as feed-in limit**  
Dbus path: `/Hub4/TargetPowerIsMaxFeedIn`, type _enum_  
* 0 - AcPowerSetpoint interpreted normally
* 1 - AcPowerSetpoint is OvervoltageFeedIn limit


**Switch Position**  
Dbus path: `/Mode`, type _enum_  
* 1 - Charger Only
* 2 - Inverter Only
* 3 - On
* 4 - Off


**Disable PV inverter**  
Dbus path: `/PvInverter/Disable`, type _enum_  
* 0 - No
* 1 - Yes


**VE.Bus state of charge (%)**  
Dbus path: `/Soc`, type _float_  
**VE.Bus Reset**  
Dbus path: `/SystemReset`, type _enum_  
* 0 - No
* 1 - Yes





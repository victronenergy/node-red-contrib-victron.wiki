## VE.Bus System

Information from VE.Bus connected devices can be obtained with this node.

### vebus

#### Active input
Dbus path: `/Ac/ActiveIn/ActiveInput`  
* 0 - AC Input 1
* 1 - AC Input 2
* 240 - Disconnected


#### Active input current limit (A)
Dbus path: `/Ac/ActiveIn/CurrentLimit`  
#### Input frequency 1 (Hz)
Dbus path: `/Ac/ActiveIn/L1/F`  
#### Input current phase 1 (A)
Dbus path: `/Ac/ActiveIn/L1/I`  
#### Input power 1 (W)
Dbus path: `/Ac/ActiveIn/L1/P`  
#### Input voltage phase 1 (VAC)
Dbus path: `/Ac/ActiveIn/L1/V`  
#### Input frequency 2 (Hz)
Dbus path: `/Ac/ActiveIn/L2/F`  
#### Input current phase 2 (A)
Dbus path: `/Ac/ActiveIn/L2/I`  
#### Input power 2 (W)
Dbus path: `/Ac/ActiveIn/L2/P`  
#### Input voltage phase 2 (VAC)
Dbus path: `/Ac/ActiveIn/L2/V`  
#### Input frequency 3 (Hz)
Dbus path: `/Ac/ActiveIn/L3/F`  
#### Input current phase 3 (A)
Dbus path: `/Ac/ActiveIn/L3/I`  
#### Input power 3 (W)
Dbus path: `/Ac/ActiveIn/L3/P`  
#### Input voltage phase 3 (VAC)
Dbus path: `/Ac/ActiveIn/L3/V`  
#### Input 1 current limit (A)
Dbus path: `/Ac/In/1/CurrentLimit`  
#### Input 1 current limit is adjustable
Dbus path: `/Ac/In/1/CurrentLimitIsAdjustable`  
* 0 - No
* 1 - Yes


#### Input 2 current limit (A)
Dbus path: `/Ac/In/2/CurrentLimit`  
#### Input 2 current limit is adjustable
Dbus path: `/Ac/In/2/CurrentLimitIsAdjustable`  
* 0 - No
* 1 - Yes


#### Phase count
Dbus path: `/Ac/NumberOfPhases`  
#### Output frequency (Hz)
Dbus path: `/Ac/Out/L1/F`  
#### Output current phase 1 (A)
Dbus path: `/Ac/Out/L1/I`  
#### Output power 1 (W)
Dbus path: `/Ac/Out/L1/P`  
#### Output voltage phase 1 (VAC)
Dbus path: `/Ac/Out/L1/V`  
#### Output current phase 2 (A)
Dbus path: `/Ac/Out/L2/I`  
#### Output power 2 (W)
Dbus path: `/Ac/Out/L2/P`  
#### Output voltage phase 2 (VAC)
Dbus path: `/Ac/Out/L2/V`  
#### Output current phase 3 (A)
Dbus path: `/Ac/Out/L3/I`  
#### Output power 3 (W)
Dbus path: `/Ac/Out/L3/P`  
#### Output voltage phase 3 (VAC)
Dbus path: `/Ac/Out/L3/V`  
#### AC input 1 ignored
Dbus path: `/Ac/State/IgnoreAcIn1`  
* 0 - AC input not ignored
* 1 - AC input ignored


#### AC input 2 ignored
Dbus path: `/Ac/State/IgnoreAcIn2`  
* 0 - AC input not ignored
* 1 - AC input ignored


#### Grid lost alarm
Dbus path: `/Alarms/GridLost`  
* 0 - Ok
* 2 - Alarm


#### Temperature
Dbus path: `/Alarms/HighTemperature`  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


#### Temperature alarm L1
Dbus path: `/Alarms/L1/HighTemperature`  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


#### Low battery alarm L1
Dbus path: `/Alarms/L1/LowBattery`  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


#### Overload alarm L1
Dbus path: `/Alarms/L1/Overload`  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


#### Ripple alarm L1
Dbus path: `/Alarms/L1/Ripple`  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


#### Temperature alarm L2
Dbus path: `/Alarms/L2/HighTemperature`  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


#### Low battery alarm L2
Dbus path: `/Alarms/L2/LowBattery`  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


#### Overload alarm L2
Dbus path: `/Alarms/L2/Overload`  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


#### Ripple alarm L2
Dbus path: `/Alarms/L2/Ripple`  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


#### Temperature alarm L3
Dbus path: `/Alarms/L3/HighTemperature`  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


#### Low battery alarm L3
Dbus path: `/Alarms/L3/LowBattery`  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


#### Overload alarm L3
Dbus path: `/Alarms/L3/Overload`  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


#### Ripple alarm L3
Dbus path: `/Alarms/L3/Ripple`  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


#### Low battery
Dbus path: `/Alarms/LowBattery`  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


#### Overload
Dbus path: `/Alarms/Overload`  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


#### Phase Rotation
Dbus path: `/Alarms/PhaseRotation`  
* 0 - Ok
* 1 - Warning


#### Temperatur sensor alarm
Dbus path: `/Alarms/TemperatureSensor`  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


#### Voltage sensor alarm
Dbus path: `/Alarms/VoltageSensor`  
* 0 - Ok
* 1 - Warning
* 2 - Alarm


#### BMS allows battery to be charged
Dbus path: `/Bms/AllowToCharge`  
* 0 - No
* 1 - Yes


#### BMS allows battery to be discharged
Dbus path: `/Bms/AllowToDischarge`  
* 0 - No
* 1 - Yes


#### VE.Bus BMS is expected
Dbus path: `/Bms/BmsExpected`  
* 0 - No
* 1 - Yes


#### VE.Bus BMS error
Dbus path: `/Bms/Error`  
* 0 - No
* 1 - Yes


#### Current (A)
Dbus path: `/Dc/0/Current`  
#### Temperature (C)
Dbus path: `/Dc/0/Temperature`  
#### Voltage (V)
Dbus path: `/Dc/0/Voltage`  
#### Energy ACIn1 to AcOut (kWh)
Dbus path: `/Energy/AcIn1ToAcOut`  
#### Energy AcIn1 to Inverter (kWh)
Dbus path: `/Energy/AcIn1ToInverter`  
#### Energy ACIn2 to AcOut (kWh)
Dbus path: `/Energy/AcIn2ToAcOut`  
#### Energy ACIn2 to Inverter (kWh)
Dbus path: `/Energy/AcIn2ToInverter`  
#### Energy AcOut to AcIn1 (kWh)
Dbus path: `/Energy/AcOutToAcIn1`  
#### Energy AcOut to AcIn2 (kWh)
Dbus path: `/Energy/AcOutToAcIn2`  
#### Energy Inverter to AcIn1 (kWh)
Dbus path: `/Energy/InverterToAcIn1`  
#### Energy Inverter to AcIn2 (kWh)
Dbus path: `/Energy/InverterToAcIn2`  
#### Inverter To AcOut (kWh)
Dbus path: `/Energy/InverterToAcOut`  
#### AcOut to Inverter (kWh)
Dbus path: `/Energy/OutToInverter`  
#### Solar offset voltage
Dbus path: `/Hub4/FixSolarOffsetTo100mV`  
* 0 - OvervoltageFeedIn uses 1V offset
* 1 - OvervoltageFeedIn uses 0.1V offset


#### Sustain active
Dbus path: `/Hub4/Sustain`  
* 0 - Sustain inactive
* 1 - Sustain active


#### AcPowerSetpoint acts as feed-in limit
Dbus path: `/Hub4/TargetPowerIsMaxFeedIn`  
* 0 - AcPowerSetpoint interpreted normally
* 1 - AcPowerSetpoint is OvervoltageFeedIn limit


#### Switch Position
Dbus path: `/Mode`  
* 1 - Charger Only
* 2 - Inverter Only
* 3 - On
* 4 - Off


#### Mode is adjustable
Dbus path: `/ModeIsAdjustable`  
* 0 - No
* 1 - Yes


#### VE.Bus state of charge (%)
Dbus path: `/Soc`  
#### VE.Bus state
Dbus path: `/State`  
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


#### VE.Bus Error
Dbus path: `/VebusError`  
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

#### AC Current limit (A)
Dbus path: `/Ac/In/CurrentLimit`  
#### Charger on/off
Dbus path: `/Mode`  
* 1 - On
* 4 - Off


#### Relay on the charger
Dbus path: `/Relay/0/State`  
* 0 - Open
* 1 - Closed




## Charger Control

This node allows for controlling a connected charger.

### charger

#### AC Current limit (A AC)
Dbus path: `/Ac/In/CurrentLimit`  
#### Charger on/off
Dbus path: `/Mode`  
* 0 - Off
* 1 - On




## ESS Control

This node allows for controlling the Energy Storage System (ESS).

### vebus

#### Disable charge
Dbus path: `/Hub4/DisableCharge`  
* 0 - No
* 1 - Yes


#### Disable feed-in
Dbus path: `/Hub4/DisableFeedIn`  
* 0 - No
* 1 - Yes


#### Feed in overvoltage
Dbus path: `/Hub4/DoNotFeedInOvervoltage`  
* 0 - Yes
* 1 - No


#### AC Power L1 setpoint (W)
Dbus path: `/Hub4/L1/AcPowerSetpoint`  
#### Maximum overvoltage feed-in power L1 (W)
Dbus path: `/Hub4/L1/MaxFeedInPower`  
#### AC Power L2 setpoint (W)
Dbus path: `/Hub4/L2/AcPowerSetpoint`  
#### Maximum overvoltage feed-in power L2 (W)
Dbus path: `/Hub4/L2/MaxFeedInPower`  
#### AC Power L3 setpoint (W)
Dbus path: `/Hub4/L3/AcPowerSetpoint`  
#### Maximum overvoltage feed-in power L3 (W)
Dbus path: `/Hub4/L3/MaxFeedInPower`  

### settings

#### Grid set-point (W)
Dbus path: `/Settings/CGwacs/AcPowerSetPoint`  
#### Minimum Discharge SOC (%)
Dbus path: `/Settings/CGwacs/BatteryLife/MinimumSocLimit`  
#### ESS state
Dbus path: `/Settings/CGwacs/BatteryLife/State`  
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


#### ESS mode
Dbus path: `/Settings/CGwacs/Hub4Mode`  
* 1 - Optimized mode or 'keep batteries charged' and phase compensation enabled
* 2 - Optimized mode or 'keep batteries charged' and phase compensation disabled
* 3 - External control


#### Max inverter power (W)
Dbus path: `/Settings/CGwacs/MaxDischargePower`  
#### Maximum System Grid Feed In (W)
Dbus path: `/Settings/CGwacs/MaxFeedInPower`  
#### Feed excess DC-coupled PV into grid
Dbus path: `/Settings/CGwacs/OvervoltageFeedIn`  
* 0 - Don’t feed excess DC-tied PV into grid
* 1 - Feed excess DC-tied PV into the grid


#### Don’t feed excess AC-coupled PV into grid
Dbus path: `/Settings/CGwacs/PreventFeedback`  
* 0 - Feed excess AC-tied PV into grid
* 1 - Don’t feed excess AC-tied PV into the grid


#### Charge current limit (A)
Dbus path: `/Settings/SystemSetup/MaxChargeCurrent`  


## EV Charger Control

With this node the ev charger can be controlled.

### evcharger

#### Maximum charge current (A)
Dbus path: `/MaxCurrent`  
#### Mode
Dbus path: `/Mode`  
* 0 - Manual
* 1 - Auto


#### Position
Dbus path: `/Position`  
* 0 - AC input 1
* 1 - AC output
* 2 - AC input 2


#### Set charge current (manual mode) (A)
Dbus path: `/SetCurrent`  
#### Start/stop charging (manual mode)
Dbus path: `/StartStop`  
* 0 - Stop
* 1 - Start




## GX Generator Control

This node can be used for controlling a generator via the relay. In order to use the relay for controlling a generator, make sure to set the relay to _Generator_ via the Venos OS GUI first

### generator

#### Auto start enabled/disabled
Dbus path: `/AutoStartEnabled`  
* 0 - Autostart disabled
* 1 - Autostart enabled


#### Manual Start
Dbus path: `/ManualStart`  
* 0 - Stop generator
* 1 - Start generator




## Inverter Control

This node can be used for controlling the inverter.

### inverter

#### Mode
Dbus path: `/Mode`  
* 2 - Inverter on
* 4 - Off
* 5 - Low Power/ECO




## Multi Control

Multi RS output node.

### multi

#### Ac input 1 current limit (A)
Dbus path: `/Ac/In/1/CurrentLimit`  
#### Ac input 2 current limit (A)
Dbus path: `/Ac/In/2/CurrentLimit`  
#### Switch position
Dbus path: `/Mode`  
* 1 - Charger Only
* 2 - Inverter Only
* 3 - On
* 4 - Off




## PV Inverter Control

This node is for setting information into the PV inverter.

### pvinverter

#### Power limit (W)
Dbus path: `/Ac/PowerLimit`  


## Relay Control

The relays of the Venus device can be controled with this node. Make sure to set the relay(s) to **Manual** via the Venus OS GUI first. 

### system

#### Venus relay 1 state
Dbus path: `/Relay/0/State`  
* 0 - Open
* 1 - Closed


#### Venus relay 2 state
Dbus path: `/Relay/1/State`  
* 0 - Open
* 1 - Closed


#### Venus relay 3 state
Dbus path: `/Relay/2/State`  
* 0 - Open
* 1 - Closed


#### Venus relay 4 state
Dbus path: `/Relay/3/State`  
* 0 - Open
* 1 - Closed



### battery

#### Relay status
Dbus path: `/Relay/0/State`  
* 0 - Open
* 1 - Closed



### charger

#### Relay on the charger
Dbus path: `/Relay/0/State`  
* 0 - Open
* 1 - Closed



### solarcharger

#### Relay on the charger
Dbus path: `/Relay/0/State`  
* 0 - Open
* 1 - Closed



### inverter

#### Relay state
Dbus path: `/Relay/0/State`  
* 0 - Open
* 1 - Closed




## Settings Control

With this node several settings can be adjusted. Currently the focus is mainly on the Carlo Gavazzi Wired AC Sensors (cgwacs).

### settings

#### ESS control loop setpoint (W)
Dbus path: `/Settings/CGwacs/AcPowerSetPoint`  
#### ESS Minimum SoC (unless grid fails) (%)
Dbus path: `/Settings/CGwacs/BatteryLife/MinimumSocLimit`  
#### ESS BatteryLife state
Dbus path: `/Settings/CGwacs/BatteryLife/State`  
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


#### DVCC system max charge current (A DC)
Dbus path: `/Settings/SystemSetup/MaxChargeCurrent`  
#### ESS Mode
Dbus path: `/Settings/CGwacs/Hub4Mode`  
* 1 - ESS with Phase Compensation
* 2 - ESS without phase compensation
* 3 - Disabled/External Control


#### ESS max charge current (fractional) (%)
Dbus path: `/Settings/CGwacs/MaxChargePercentage`  
#### ESS max discharge current (fractional) (%)
Dbus path: `/Settings/CGwacs/MaxDischargePercentage`  
#### ESS max discharge current (W)
Dbus path: `/Settings/CGwacs/MaxDischargePower`  
#### Maximum System Grid Feed In (W)
Dbus path: `/Settings/CGwacs/MaxFeedInPower`  
#### Feed excess DC-coupled PV into grid
Dbus path: `/Settings/CGwacs/OvervoltageFeedIn`  
* 0 - Don’t feed excess DC-tied PV into grid
* 1 - Feed excess DC-tied PV into the grid


#### AC-coupled PV - grid feed in excess
Dbus path: `/Settings/CGwacs/PreventFeedback`  
* 0 - Feed excess AC-tied PV into grid
* 1 - Don’t feed excess AC-tied PV into the grid


#### Limit managed battery voltage (V DC)
Dbus path: `/Settings/SystemSetup/MaxChargeVoltage`  


## Solar Charger Control

With this node the solar charger can be switched on and off.

### solarcharger

#### Charger on/off
Dbus path: `/Mode`  
* 1 - On
* 4 - Off




## VE.Bus System Control

This output node is for writing to VE.Bus connected devices.

### vebus

#### Active input current limit (A)
Dbus path: `/Ac/ActiveIn/CurrentLimit`  
#### Input 1 current limit (A)
Dbus path: `/Ac/In/1/CurrentLimit`  
#### Input 2 current limit (A)
Dbus path: `/Ac/In/2/CurrentLimit`  
#### ESS disable charge flag phase
Dbus path: `/Hub4/DisableCharge`  
* 0 - Charge allowed
* 1 - Charge disabled


#### ESS disable feedback flag phase
Dbus path: `/Hub4/DisableFeedIn`  
* 0 - Feed in allowed
* 1 - Feed in disabled


#### Feed DC overvoltage into grid
Dbus path: `/Hub4/DoNotFeedInOvervoltage`  
* 0 - Feed in overvoltage
* 1 - Do not feed in overvoltage


#### Solar offset voltage
Dbus path: `/Hub4/FixSolarOffsetTo100mV`  
* 0 - OvervoltageFeedIn uses 1V offset
* 1 - OvervoltageFeedIn uses 0.1V offset


#### ESS power setpoint phase 1 (W)
Dbus path: `/Hub4/L1/AcPowerSetpoint`  
#### Maximum overvoltage feed-in power L1 (W)
Dbus path: `/Hub4/L1/MaxFeedInPower`  
#### ESS power setpoint phase 2 (W)
Dbus path: `/Hub4/L2/AcPowerSetpoint`  
#### Maximum overvoltage feed-in power L2 (W)
Dbus path: `/Hub4/L2/MaxFeedInPower`  
#### ESS power setpoint phase 3 (W)
Dbus path: `/Hub4/L3/AcPowerSetpoint`  
#### Maximum overvoltage feed-in power L3 (W)
Dbus path: `/Hub4/L3/MaxFeedInPower`  
#### AcPowerSetpoint acts as feed-in limit
Dbus path: `/Hub4/TargetPowerIsMaxFeedIn`  
* 0 - AcPowerSetpoint interpreted normally
* 1 - AcPowerSetpoint is OvervoltageFeedIn limit


#### Switch Position
Dbus path: `/Mode`  
* 1 - Charger Only
* 2 - Inverter Only
* 3 - On
* 4 - Off


#### Disable PV inverter
Dbus path: `/PvInverter/Disable`  
* 0 - No
* 1 - Yes


#### VE.Bus state of charge (%)
Dbus path: `/Soc`  
#### VE.Bus Reset
Dbus path: `/SystemReset`  
* 0 - No
* 1 - Yes

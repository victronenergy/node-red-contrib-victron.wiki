# Virtual Devices

These nodes create virtual Victron devices on D-Bus or inject data into Venus OS.

For reading values from physical devices, see [Input nodes](Input-nodes).


## Virtual Device

The _Virtual Device_ node creates a virtual Victron device on D-Bus, making it appear as a real device to Venus OS and the VRM portal. This is useful for feeding external data (e.g. from a sensor or third-party system) into the Victron ecosystem.

The service name on D-Bus will be `com.victronenergy.<type>.virtual_<nodeId>`.

### Usage

Send `msg.payload` as a JavaScript object where keys are D-Bus path names (without the leading `/`) and values are the corresponding readings:

```javascript
msg.payload = {
    "Dc/0/Voltage": 48.2,
    "Dc/0/Current": 12.5,
    "Soc": 85
};
```

Set `msg.connected = false` to take the device offline (releases the D-Bus service name), or `msg.connected = true` to bring it back online.

### Device types

| Type | D-Bus service | Key paths | Read node |
| --- | --- | --- | --- |
| AC Load | `com.victronenergy.acload` | `/Ac/Energy/Forward`, `/Ac/Energy/Reverse`, `/Ac/Frequency`, `/Ac/Power`, `/Ac/PowerFactor` | [Acload input](Input-nodes#acload-input) |
| Battery | `com.victronenergy.battery` | `/Dc/0/Current`, `/Dc/0/Power`, `/Dc/0/Voltage`, `/Dc/0/Temperature`, `/Info/ChargeRequest` | [Battery input](Input-nodes#battery-input) |
| DC Load | `com.victronenergy.dcload` | `/Dc/0/Current`, `/Dc/0/Power`, `/Dc/0/Voltage` | [Dcload input](Input-nodes#dcload-input) |
| E-drive | `com.victronenergy.motordrive` | `/Dc/0/Current`, `/Dc/0/Power`, `/Dc/0/Voltage`, `/Controller/Temperature`, `/Coolant/Temperature` | [E-drive input](Input-nodes#e-drive-input) |
| Electric Vehicle | `com.victronenergy.ev` | `/Ac/Power`, `/Soc`, `/TargetSoc`, `/ChargingState`, `/BatteryCapacity` | [Ev input](Input-nodes#ev-input) |
| Energy meter | `com.victronenergy.energymeter` | `/Ac/Energy/Forward`, `/Ac/Energy/Reverse`, `/Ac/Power`, `/Ac/PowerFactor`, `/Connected` | [Energymeter input](Input-nodes#energymeter-input) |
| EV charger | `com.victronenergy.evcs` | `/Ac/Energy/Forward`, `/Ac/Energy/Reverse`, `/Ac/Frequency`, `/Ac/Power`, `/Ac/PowerFactor` | [Evcs input](Input-nodes#evcs-input) |
| Generator | `com.victronenergy.genset` / `com.victronenergy.dcgenset` | `/AutoStart`, `/Start`, `/RemoteStartModeEnabled`, `/EnableRemoteStartMode`, `/Engine/CoolantTemperature` | [Generator input](Input-nodes#generator-input) |
| GPS | `com.victronenergy.gps` | `/Altitude`, `/Fix`, `/NrOfSatellites`, `/Position/Latitude`, `/Position/Longitude` | [Gps input](Input-nodes#gps-input) |
| Grid meter | `com.victronenergy.grid` | `/Ac/Energy/Forward`, `/Ac/Energy/Reverse`, `/Ac/Frequency`, `/Ac/N/Current`, `/Ac/Power` | [Gridmeter input](Input-nodes#gridmeter-input) |
| Heat pump | `com.victronenergy.heatpump` | `/Ac/Energy/Forward`, `/Ac/Energy/Reverse`, `/Ac/Frequency`, `/Ac/Power`, `/Ac/PowerFactor` | [Heatpump input](Input-nodes#heatpump-input) |
| Meteo | `com.victronenergy.meteo` | `/CellTemperature`, `/ExternalTemperature`, `/Irradiance`, `/InstallationPower`, `/WindSpeed` | [Meteo input](Input-nodes#meteo-input) |
| Pulse meter | `com.victronenergy.pulsemeter` | `/Count`, `/Aggregate` | [Pulsemeter input](Input-nodes#pulsemeter-input) |
| PV inverter | `com.victronenergy.pvinverter` | `/Ac/Energy/Forward`, `/Ac/Power`, `/Ac/MaxPower`, `/Ac/PowerLimit`, `/ErrorCode` | [Pvinverter input](Input-nodes#pvinverter-input) |
| Tank sensor | `com.victronenergy.tank` | `/Capacity`, `/FluidType`, `/Level`, `/RawUnit`, `/RawValue` | [Tank input](Input-nodes#tank-input) |
| Temperature sensor | `com.victronenergy.temperature` | `/Temperature` | [Temperature input](Input-nodes#temperature-input) |

### Output

- **Port 1 (Passthrough):** Passes through the original `msg` with `msg.connected` set to the current D-Bus connection state.

---

## Virtual Switch

The _Virtual Switch_ node creates a virtual I/O extender switch on D-Bus, appearing to Venus OS as a connected Cerbo GX I/O extender device. The GX device GUI will show the virtual switch and allow interaction with it.

### Usage

Send `msg.payload` as a JavaScript object with the property to set:

```javascript
msg.payload = { "SwitchableOutput/output_1/State": 1 };  // Turn on
msg.payload = { "SwitchableOutput/output_1/Dimming": 75 };  // Set dimming to 75%
```

Set `msg.connected = false` to take the switch offline.

### Switch types

| Type | Description | D-Bus path |
| --- | --- | --- |
| On/Off | Simple toggle | `/SwitchableOutput/{type}/State` (0=Off, 1=On) |
| Dimmable | On/off with dimming level | `/SwitchableOutput/{type}/State`, `/SwitchableOutput/{type}/Dimming` (0-100%) |
| Temperature setpoint | Thermostat slider | `/SwitchableOutput/{type}/Dimming` (°C), `/SwitchableOutput/{type}/Measurement` |
| Stepped | Slider with steps | `/SwitchableOutput/{type}/Dimming`, `/SwitchableOutput/{type}/State` |
| Basic slider | Numeric slider | `/SwitchableOutput/{type}/Dimming` |
| Dropdown | Selection list | `/SwitchableOutput/{type}/State` |
| Numeric input | Free numeric entry | `/SwitchableOutput/{type}/Dimming`, `/SwitchableOutput/{type}/State` |
| Three state | Off/On/Auto | `/SwitchableOutput/{type}/State` (0=Off, 1=On, 2=Auto) |
| RGB color wheel | RGB color picker | `/SwitchableOutput/{type}/State`, `/SwitchableOutput/{type}/LightControls` |
| CCT wheel | Color temperature | `/SwitchableOutput/{type}/State`, `/SwitchableOutput/{type}/LightControls` |
| RGB+White dimmer | RGBW dimmer | `/SwitchableOutput/{type}/State`, `/SwitchableOutput/{type}/LightControls` |

### Output

- **Port 1 (Passthrough):** Passes through the original `msg` with `msg.connected` set to the current D-Bus connection state.
- **Port 2 (State):** Emits a message when the switch state changes, with `msg.payload` containing the new state value.
- **Port 3 (Value, if applicable):** Emits a message when the dimming/value changes (for dimmable, stepped, numeric, and RGB types).

---

## Inject Notification

The _Inject Notification_ node sends a notification to the Venus OS notification center, where it appears in the GX device GUI.

Notifications are sent to D-Bus at `com.victronenergy.platform /Notifications/Inject`.

### Configuration

- **Type:** The notification severity: Warning (0), Alarm (1), or Information (2).
- **Title:** The notification title displayed in the GUI.

### Usage

Send the notification message in `msg.payload`:

```javascript
msg.payload = "Battery voltage is low";
```

Override the configured type and title at runtime:

```javascript
msg.payload = "Critical temperature alert";
msg.type = "alarm";   // string: "warning", "alarm", "info" - or number: 0, 1, 2
msg.title = "Temperature Alert";
```

Title is truncated to 100 characters and message to 500 characters.

### Output

Passes through the original `msg` with `msg.notification` added:

```javascript
msg.notification = {
    type: 1,              // type number used
    title: "Battery Alert",
    message: "Battery voltage is low"
}
```

---

## Inject Event

The _Inject Event_ node sends an event to the VRM portal Event logs tab, visible under Diagnostics -> Event logs.

Events are sent to D-Bus at `com.victronenergy.logger /EventLogging/Inject`.

### Configuration

- **Severity:** The event severity: Warning (0), Critical (1), or Info (2).
- **App:** The name identifying the source of the event (e.g. `node-red`, `my-flow`).

### Usage

Send the event message in `msg.payload`:

```javascript
msg.payload = "Relay activated by flow logic";
```

Override the configured severity and app at runtime:

```javascript
msg.payload = "Battery state of charge critically low";
msg.severity = 1;        // number: 0 (Warning), 1 (Critical), 2 (Info)
msg.app = "battery-monitor";
```

Severity can also be set as a string (`"warning"`, `"critical"`, `"info"`), case-insensitive.

### Output

Passes through the original `msg` with `msg.event` added:

```javascript
msg.event = {
    severity: 1,
    app: "node-red",
    message: "Battery state of charge critically low"
}
```

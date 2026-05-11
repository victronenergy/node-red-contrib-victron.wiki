# Available Nodes

This wiki covers all nodes provided by the node-red-contrib-victron package.

## Node types

- **[Input nodes](Input-nodes)** - Read values from Victron devices connected to Venus OS.
- **[Output / Control nodes](Output-nodes)** - Write values to control Victron devices.
- **[Virtual devices](Virtual-devices)** - Create virtual Victron devices on D-Bus or inject data into Venus OS.

**Input nodes:** [Accharger](Input-nodes#accharger-input), [Acload](Input-nodes#acload-input), [Acsystem](Input-nodes#acsystem-input), [Alternator](Input-nodes#alternator-input), [Battery](Input-nodes#battery-input), [Dcdc](Input-nodes#dcdc-input), [Dcload](Input-nodes#dcload-input), [Dcsource](Input-nodes#dcsource-input), [Dcsystem](Input-nodes#dcsystem-input), [Dess](Input-nodes#dess-input), [Digitalinput](Input-nodes#digitalinput-input), [Ess](Input-nodes#ess-input), [Ev](Input-nodes#ev-input), [Evcharger](Input-nodes#evcharger-input), [Fuelcell](Input-nodes#fuelcell-input), [Generator](Input-nodes#generator-input), [Gps](Input-nodes#gps-input), [Gridmeter](Input-nodes#gridmeter-input), [Inverter](Input-nodes#inverter-input), [Meteo](Input-nodes#meteo-input), [E-drive](Input-nodes#e-drive-input), [Multi](Input-nodes#multi-input), [Pulsemeter](Input-nodes#pulsemeter-input), [Pump](Input-nodes#pump-input), [Pvinverter](Input-nodes#pvinverter-input), [Relay](Input-nodes#relay-input), [Settings](Input-nodes#settings-input), [Solarcharger](Input-nodes#solarcharger-input), [Switch](Input-nodes#switch-input), [System](Input-nodes#system-input), [Tank](Input-nodes#tank-input), [Temperature](Input-nodes#temperature-input), [Vebus](Input-nodes#vebus-input)

**Output nodes:** [Accharger Control](Output-nodes#accharger-output), [Acsystem Control](Output-nodes#acsystem-output), [Alternator Control](Output-nodes#alternator-output), [Battery Control](Output-nodes#battery-output), [Dcdc Control](Output-nodes#dcdc-output), [Dess Control](Output-nodes#dess-output), [Ess Control](Output-nodes#ess-output), [Evcharger Control](Output-nodes#evcharger-output), [Generator Control](Output-nodes#generator-output), [Inverter Control](Output-nodes#inverter-output), [Multi Control](Output-nodes#multi-output), [Pump Control](Output-nodes#pump-output), [Pvinverter Control](Output-nodes#pvinverter-output), [Relay Control](Output-nodes#relay-output), [Settings Control](Output-nodes#settings-output), [Solarcharger Control](Output-nodes#solarcharger-output), [Switch Control](Output-nodes#switch-output), [Vebus Control](Output-nodes#vebus-output)

If there are services and paths not covered by the above nodes, there are also 2 [custom nodes](#custom-nodes) that allow you to read from and write to all found dbus services and paths.

**Other nodes:** [Virtual Device](Virtual-devices#virtual-device), [Virtual Switch](Virtual-devices#virtual-switch), [Inject Notification](Virtual-devices#inject-notification), [Inject Event](Virtual-devices#inject-event)


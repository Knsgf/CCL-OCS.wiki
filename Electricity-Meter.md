**Electricity Meter** is a component, which calculates electricity usage fees that can be only paid via Career Manager.

**Electricity Meter** has one editor inspector setting:

- **Electric Charge Consumption Factor** - a base electricity consumption multiplier. The default value of 2/3 corresponds to $10/kWh at Standard difficulty preset. The meter also respects Resource Consumption Multiplier in session difficulty preset.

**Electricity meter** component exposes the following port references as inputs:

- **Current Draw** - total current drawn by traction motors and auxiliaries such as compressors,
- **Supply Voltage** - voltage supplied by pantograph(s). Usually connected to **Supply Voltage** port of [Power Bus Bar](https://github.com/Knsgf/CCL-OCS/wiki/Power-Bus-Bar).

**Electricity meter** has 1 output port, which indicates total energy consumed by a vehicle in units of electric charge.
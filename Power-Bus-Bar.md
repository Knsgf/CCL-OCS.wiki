**Power bus bar** is a component, whose function is collecting power and spreading the load among multiple connected pantographs.

The editor inspector settings for the **Power Bus Bar Definition** are as follows:

- **Nominal voltage** - a reference voltage used to calculate the value of the **Supply Voltage Normalized** port,
- **Pantograph Count** - total number of pantographs connected to the bus.

**Power Bus Bar** exposes the following port references as an inputs:
- **Current Draw** - total current drawn by the vehicle, including traction motors and auxiliaries,
- **Pantograph In Contact X** - refers to the binary "Pantograph In Contact" port of a corresponding pantograph number X,
- **Pantograph Voltage X** - refers to the "Voltage" port of a corresponding pantograph.

The output ports of the bus bar component are as follows:
- **Supply Voltage** - voltage collected by raised pantograph(s),
- **Supply Voltage Normalized** - the supply voltage divided by **Nominal voltage**. Used for components which require it, e. g. air compressor,
- **Pantographs Raised Count** - the number of pantographs currently in contact with a wire,
- **Pantograph Input Current** - amperage flowing through each individual pantograph. Equals to **Current Draw** port divided by **Pantographs Raised Count**. This port is not guaranteed to be zero when all pantographs are lowered and may show NaN.
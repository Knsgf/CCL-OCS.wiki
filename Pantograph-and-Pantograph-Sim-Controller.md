Pantograph functionality is provided by 2 components: **Pantograph Definition** and **Pantograph Sim Controller**.

## Pantograph Definition
The editor inspector settings for **Pantograph Definition** component are as follows:

- **Head movement speed** - how fast in m/s does the contact shoe raise or lower,
- **Maximum raise** - the height above a top of the rail denoting maximum pantograph extension. Should roughly match the position of the pantograph head in Unity animation when fully extended. The minimum raise is obtained by Pantograph Sim Component (described below) from the initial position of the head,
- **Power Fuse Id** - the fuse supplying electric power and/or compressed air to drive the pantograph.
 
The pantograph component has a single port reference as an input:
- **Toggle** - a binary port which raises or lowers the pantograph, provided that the fuse is active,

The following external input ports of pantograph are usually fed by **Pantograph Sim Controller**:
- **Initial Head Height** - height above the rail when fully retracted,
- **Head Height** - current height of pantograph head above the rail,
- **Wire Height** - height of a wire above the pantograph, measured from the rail head,
- **Wire Voltage** - voltage in a wire directly above the pantograph,
- **Pantograph In Contact** - a binary port indicating whether the pantograph is currently touching a wire.

The output ports of pantograph component are as follows:
- **Pantograph Raise** - current height in metres of the pantograph head above the initial position,
- **Pantograph Raise Normalized** - current height of the pantograph head in 0 (minimum) - 1 (maximum) range. Typically used to drive the pantograph animation,
- **Voltage** - the current supply voltage if the vehicle is on an electrified track and pantograph is in contact. Zero if pantograph is lowered, or under a neutral section, or when vehicle is on an unelectrified track.

## Pantograph Sim Controller
The editor inspector settings for **Pantograph Sim Controller** component are as follows:
- **Pantograph base** - a fixed transform located on a vehicle directly underneath the pantograph. Used by the system to distinguish which wire to draw power from when there are 2 or more overlapping lines at different heights (the loop track at the north is an example),
- **Contact strip first end** - a transform denoting 1st end of pantograph contact shoe. It should raise and lower with the motion of the pantograph. The minimum recommended offset of this transform from centre along X axis is 0.92 to maintain contact when passing junctions and yard ladders,
- **Contact strip second end** - a transform denoting the other end of pantograph contact shoe. Like the 1st transform, it should raise and lower with the motion of the pantograph,
- **Contact tolerance** - the maximum difference between wire and pantograph head height for pantograph to make contact, 
used to simulate horns at either end of the head. The minimum recommended value is 0.2 to ensure contact when passing junctions and yard ladders,
- **1Initial Height Port Id**, **Head Height Port Id**, **Wire Height Port Id**, **Wire Voltage Port Id** and **Is In Contact Port Id** are set automatically to connect to the corresponding external input ports in the Pantograph definition. Please refer to the description of the Pantograph Definition above for details,
- **Input Current Port Id** - pantograph input current, sent to OCS to calculate substation load and voltage drops. It's usually set to "Pantograph Input Current" port of the [Power Bus Bar](https://github.com/Knsgf/CCL-OCS/wiki/Power-Bus-Bar) component.
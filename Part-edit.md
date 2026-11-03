# How to create part

So you want to create own part? Using GWire is really simple... but not for the first time. 

First step is to toggle editor view to _Part editor_, clicking on icon in toolbar. <img src="images/editor-icon.png" alt="The part editor icon" style="height: 1em;" />

# Part's parts

- **Basic information** describes the part and controls how it appears in the diagram. Set its title and description, define its width and height in pixels, and choose existing tags to help users find it. You can upload an SVG background to represent the component and adjust its position and rotation. If the part needs a value that users can change, such as a resistor's resistance or a capacitor's capacitance, enable **Editable value**, enter an example value, and drag the value label to the desired position in the preview.

- **Connection points** represent the terminals where wires can connect to the part. Add a point for each terminal, give it a recognizable name, and position it over the matching terminal in the background image. For example, a pickup might have points named Hot and Ground, while a switch might have numbered terminals. You can set each point's X and Y coordinates or drag it in the preview. These same points are used when defining the part's internal connections.

- **State groups** organize sets of states that can be switched independently. Each group has its own name and active state. Use one group when the part has a single switching function, such as a selector switch with several positions. Use separate groups for independent functions within the same part, such as the pickup selector and the push/pull switch in a combined component. Connections from the active states of all groups are shown together in the preview.

- **States** describe the possible settings within a state group. For example, an on/off switch can have states named On and Off, while a three-position selector can have states named Bridge, Both, and Neck. Each state defines its own internal connections through connection groups. Add and name the states you need, or use **Create copy** to start from an existing state and adjust its connections. A state with no connection groups defines no internal connections of its own.

- **Point groups**, called **Connection groups** in the editor, define which connection points are internally connected in a particular state. All points in one connection group are connected to one another. For example, a group containing Common and Output connects those two terminals; adding a third point connects it to both. Create separate groups for separate sets of connected terminals. Select a point in the preview or the Points tab, then use **Selected point to group** to add it to or remove it from the current group. You can also remove individual points using the close button beside their names.


## asdasdas

## asdasdasaq


## asdasdasqq
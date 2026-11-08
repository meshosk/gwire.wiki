# How to create a part

Want to create your own part? Creating a part in Gwire is straightforward once you understand the basics.

First, switch to the **Part editor** by clicking its icon in the toolbar.


# Part structure

Before you begin, get familiar with the three main elements of a part:

- **Basic information** defines the part's title, description, dimensions, tags, and SVG background. You can also enable an editable value, such as resistance or capacitance, and position its label in the preview.

- **Connection points** represent the terminals where wires attach to the part. Give each point a name and position it using X and Y coordinates or by dragging it in the preview.

- **States** define the internal connections between a part's connection points.


## Part tab - Basic information

The **Part** tab contains the part's basic information and settings:

- **Title**: Sets the part's name.
- **Description**: Describes the part and its purpose.
- **Editable value**: Lets users change a value, such as resistance or capacitance, in the wiring diagram.
- **Example value**: Sets the sample text shown when **Editable value** is enabled.
- **Width (px)**: Sets the part's width in pixels.
- **Height (px)**: Sets the part's height in pixels.
- **Tags**: Adds existing tags to help users find the part. Use the close button to remove a tag.
- **Upload SVG**: Adds or replaces the part's background image with an SVG file.
- **Remove SVG**: Removes the current background image.
- **SVG X**: Sets the background's horizontal position when an SVG is loaded.
- **SVG Y**: Sets the background's vertical position when an SVG is loaded.
- **SVG rotation (degrees)**: Sets the background's rotation when an SVG is loaded.

### Adding an SVG background

Part graphics must be SVG images. Vector graphics stay sharp at any size. After you upload an SVG, it appears in the preview, where you can adjust its size and position.

![SVG scaling](images/part-svg-edit-preview.gif)

> The SVG background and connection points are positioned using local coordinates, with [0, 0] at the top-left corner of the part preview. When creating a new part, use existing parts as a reference for its size.

## Points tab

Use this tab to add connection points for wiring parts together. Click **Add connection point** to create a point. The available controls are:

- **Points**: Selects the point you want to edit.
- **Point name**: Sets the selected point's label, such as Hot or Ground.
- **X**: Sets the point's horizontal position within the part.
- **Y**: Sets the point's vertical position within the part.
- **Delete selected Point**: Removes the selected connection point.

You can also drag a point or its label in the preview to change its position.

![Adding points](images/part-add-points.gif)

## States tab

Use this tab to define internal connections between the part's connection points. The part must have at least one connection point before you can add states. The configuration has three levels:

1. **State group** — An independent switching function with its own entry in the part's context menu. For example, a push-pull potentiometer can have separate state groups for the potentiometer and the push-pull switch, allowing you to change their states independently in the wiring diagram editor.
2. **State** — One setting within a state group. A five-way switch has five states, one for each position. Each state can contain separate connection groups for the two sides of the switch.
3. **Connection group** — A set of connection points that are internally connected in a particular state.

![States](images/part-states.gif)

### State groups

A state group represents one independently controlled switching function. Only one state in each group is active at a time.

Use **State group name** to name the function. **Add state group** creates another independent function. When several groups exist, use **State group** to select one. **Remove state group** deletes the selected group and its states; the last group cannot be removed.

### States

Each state represents a setting, such as On or Off. Click **Add state**, then enter its **State name**. Click a state's tab to edit it and show its connections in the preview.

**Create copy** duplicates the state and its connection groups. Select the copy to edit it. **Remove state** deletes the selected state.

### Connection groups

A connection group contains points that are internally connected in the selected state. All points in the same group connect to one another.

1. Select the state you want to configure.
2. Click **Add group** and open the new group's tab.
3. Select a connection point in the preview or the **Points** tab.
4. Click **Selected point to group** in the **States** tab.
5. Repeat for each point that belongs to this connection.
6. Add separate groups for other sets of connected points.

Click **Selected point to group** again to remove a point already in the group. The close button beside a point's name also removes it from the group. **Remove group** deletes the whole connection group.

For an on/off switch, create an On state with both terminals in one connection group. Create an Off state with no connection groups. Switching states changes the internal connection without removing any external wires.

The preview shows connections from the active state of every state group. Switching one group leaves the other groups' active states unchanged.

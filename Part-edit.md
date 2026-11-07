# How to create part

So you want to create own part? Using GWire is really simple... but not for the first time. 

First step is to toggle editor view to _Part editor_, clicking on icon in toolbar.


# Part's parts

Before we dive into detail, you have to know some basic parts of the part. In sort, here they are:

- **Basic information** defines the part's title, description, dimensions, tags, and SVG background. You can also enable an editable value, such as resistance or capacitance, and position its label in the preview.

- **Connection points** represent the terminals where wires attach to the part. Give each point a name and position it using X and Y coordinates or by dragging it in the preview.ach of them can be defined individually.

- **States** represents internal connections between part connection points.


## Part tab - Basic information

Is basic information and setting for part (content of the __part__ tab). Here are all options in detail:

- **Title**: Sets the part's name.
- **Description**: Describes the part and its purpose.
- **Editable value**: Lets users change a value, such as resistance or capacitance, in the diagram.
- **Example value**: Sets the sample text shown when Editable value is enabled.
- **Width (px)**: Sets the part's width in pixels.
- **Height (px)**: Sets the part's height in pixels.
- **Tags**: Adds existing tags to help users find the part. Use the close button to remove a tag.
- **Upload SVG**: Adds or replaces the part's background image with an SVG file.
- **Remove SVG**: Removes the current background image.
- **SVG X**: Sets the background's horizontal position when an SVG is loaded.
- **SVG Y**: Sets the background's vertical position when an SVG is loaded.
- **SVG rotation (degrees)**: Sets the background's rotation when an SVG is loaded.

### Adding part SVG 
As for part graphic, only SVG images are allowed. This forces to use vectors, so image is sharp in any size. As you add SVG into part, the svg will show up in preview part, where you can change its size and position.

![SVG scaling](images/part-svg-edit-preview.gif)

> SVG and points are positioned in internal space where point [0,0] is the left top corner of the part preview. If you are adding new part, thing of size of existing parts.

## Points tab

This tab adds points (clicking on _Add connection point_ button) used to connect cables between various parts. Details of points are:

- **Points**: Selects the point you want to edit.
- **Point name**: Sets the selected point's label, such as Hot or Ground.
- **X**: Sets the point's horizontal position within the part.
- **Y**: Sets the point's vertical position within the part.
- **Delete selected Point**: Removes the selected connection point.

You can also drag a point or its label in the preview to change its position.

![Adding points](images/part-add-points.gif)

## States tab

This is where internal connection between part points are created. It is multi-step process that can be lengthy.

Add connection points before opening this tab. States define how those points connect inside the part. Part has to have at last one point to be allowed to add states. It consist of this parts:

  1. __State group__ - Defines independent states, that can switch connections internally. Each group creates it own menu in part context menu. Part where is potentiometer and push-pull mechanism will contains two states group, one for pot and other for switch. With this you can switch state for pot and switch in scheme edit independently.
  2. __State__ - one state of state group. State can define multiple independent connected points in connection group. 5 way switch contains 5 states, each one for each switch position. Each state will contain two connection groups each one for each switch side.
  3. __Connection group__ - defines one group with interconnected points.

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
4. Click **Selected point to group** in the States tab.
5. Repeat for each point that belongs to this connection.
6. Add separate groups for other sets of connected points.

Click **Selected point to group** again to remove a point already in the group. The close button beside a point's name also removes it from the group. **Remove group** deletes the whole connection group.

For an on/off switch, create an On state with both terminals in one connection group. Create an Off state with no connection groups. Switching states changes the internal connection without removing any external wires.

The preview shows connections from the active state of every state group. Switching one group leaves the other groups' active states unchanged.

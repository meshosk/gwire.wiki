# How to create part

So you want to create own part? Using GWire is really simple... but not for the first time. 

First step is to toggle editor view to _Part editor_, clicking on icon in toolbar.


# Part's parts

Before we dive into detail, you have to know some basic parts of the part. In sort, here they are:

- **Basic information** defines the part's title, description, dimensions, tags, and SVG background. You can also enable an editable value, such as resistance or capacitance, and position its label in the preview.

- **Connection points** represent the terminals where wires attach to the part. Give each point a name and position it using X and Y coordinates or by dragging it in the preview.

- **State groups** organize sets of states that can be switched independently, with one active state per group. This means that if a part have multiple independed circuits inside, each of them can be defined individually.

- **States** represent the possible settings within a state group, such as On and Off or Bridge, Both, and Neck. Each state defines its internal connections through connection groups.

- **Point groups**, called **Connection groups** in the editor, define sets of terminals that are internally connected in a particular state. All points in a group are connected to one another; use separate groups for separate sets of connected terminals.


## Basic information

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


![alt text](images/part-ibasic-information.png)
## Connection points


## asdasdasqq
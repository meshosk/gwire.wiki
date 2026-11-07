# Scheme editor

The scheme editor lets you arrange parts, connect them with cables, and check signal paths in a guitar or bass wiring diagram. Open it using the **Scheme editor** icon in the main toolbar.

## Zooming

You can zoom in and out using mouse scroll wheel or clicking on zoom controls in right bottom corner. Zoom is limited in 20% and 200%.

![SVG scaling](images/scheme-zoom.gif)

## Panning

Panning can be done, be default, by holding `SPACE BAR`. Cursor change symbol and using dragging you can pan the scheme. Also there is a button for this in toolbar, see gif below.

![SVG scaling](images/scheme-panning.gif)

> Pressing space presses the pan button, releasing space undress the button. 

## Adding parts

GWire contains two main types of parts: cable and part. Adding each of them can be done using toolbar button or context menu (you have to pres right mouse button on empty space).

![SVG scaling](images/scheme-basic-part.gif)

As you see, part have its own context menu. 

## Making connections

To connect two parts you have to use cable and drag its points to specific par points. To disconnect cable, simply, drag connected point away.

![SVG scaling](images/scheme-cable-add.gif)

## Cable "management"

You can add cable __bend points__, which creates corners in cable route. This bend points can be sharp or curved, see gif below:

![SVG scaling](images/scheme-cable-bendpoints.gif)

And yes, you can change cable colour:

![SVG scaling](images/scheme-cable-colour.gif)

## Parts with custom text

If part has custom text, the text value can be changed using context menu:

![SVG scaling](images/scheme-part-customtext.gif)

# Circuit verification

Main feature of scheme editor is possibility to check circuit. First step is to click on __Show measurement pair__. This add on scheme element for __signal source__ and __ground__. You can attach those on any connection point in the scheme.

If you connect only __source__ it will show in _red_ where voltage soaks. When you add __ground__ it will shows all connected routed, so you see what part is active in circuit (cyan colorer routes).

Best pat is, that you can change states of connected parts, to si how circuit reacts. Yes, you can add cables and parts while checking circuit.

![SVG scaling](images/scheme-circuitvalidation.gif)
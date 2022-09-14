## Component structure

A Timeline drawn by Short Night contains 8 subcomponents. A TImeline contains:

-   An _Axis_ includes
    -   Multiple _milestones (AxisMilestone)_
    -   Multiple _scales (AxisScale)_
    -   An _AxisBody_
-   Many _events (Event)_, a single event includes:
    -   An _EventBody_
    -   An _EventMark_
    -   There may be an _EventAxis_

The following figure is the Short Night Component structure diagram:

![](https://go.gliffy.com/go/share/image/sbdt439xmctmmi8mq57i.png?utm_medium=live-embed)

## example

The following figure is an example of a Timeline drawn by Short Night:

![Full timeline](https://user-images.githubusercontent.com/13781420/52520763-437e7680-2ca8-11e9-8d2f-28e19a38dba5.png)

in;

_Axis_ includes three sub-components, _EventBody_, _AxisMilestone_, and _AxisScale_:

-   _AxisBody_ Black vertical line. means the whole time
-   _AxisMilestone_ Gray square containing the year on the black vertical line. Represents some large time nodes, such as years
-   _AxisScale_ Small orange square on black vertical line. Represents some small time node, such as month or quarter

_Event_ includes three sub-components, _EventBody_, _AxisMilestone_, and _AxisScale_:

-   _EventBody_ A light gray block with a lot of text. Indicates event information
-   The red dot on the black vertical line of the _EventMark_. Indicates the time the event occurred
-   _EventAxis_ Thin black line to the right of the red dot. Indicates the duration and end of the event

_Timeline_ includes _Event_ and _Axis_.

## Leaf Component and Logic Component

Leaf Component is the leaf node in the figure below, including _EventBody_, _EventMark_, _EventAxis_, _AxisBody_, _AxisMilestone_, and _AxisScale_.

![](https://go.gliffy.com/go/share/image/sbdt439xmctmmi8mq57i.png?utm_medium=live-embed)

The logical Component is the remaining three, and they all have child nodes, namely _Timeline_, _Event_, and _Axis_.

The leaf Component is responsible for the real drawing work, only the leaf Component will actually draw things to the _Canvas_ and add DOM nodes. The logical Component is responsible for its child Component, controlling them to complete the drawing work.

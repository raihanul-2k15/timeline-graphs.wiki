All components in Short Night follow the following rules:

1. Pass in basic runtime dependencies during construction, such as Canvas objects, etc.
1. The user manually assigns values ​​outside `comp.drawInfo.xxx` to modify the drawing effect, and calls `await comp.apply()` to apply `comp.drawInfo`
1. `comp.draw()` Call and `comp.hide()` to draw and hide components when necessary
1. `comp.destroy()` Called to destroy the component when this Component is not needed . If it has been called `comp.draw()`, it needs to be called `comp.destroy()` before calling `comp.hide()`

By default, the drawing of EventBody, AxisMilestone, and EventAxis (in `.drawInfo.endDate` some cases) depends on DOM nodes, so Component will do some additional work related to DOM nodes:

1. `apply()` Called in `this.createElement()` to create a DOM node to store in `this.element`, and set `this.element.style.visibility = 'hidden'`;the DOM node to be temporarily invisible
1. `draw()` call in `this.createElement()`
1. `destroy()` Attempt this.`container` to remove from `this.element`

## Individual method details

### constructor()

Short Night requires a single Component to be constructed with at least:

-   `canvas`: Canvas used for drawing
-   `container`: The DOM container for the Component. If a Component's drawing depends on a DOM node, the node should be inserted into it
-   `ext`: The extension manager used by the component. All components under the same timeline should use the same one `ext`

### apply()

`apply()` The exact meaning of the method is within the application Component `this.drawInfo`, the method returns a Promise indicating `apply()` whether the completion is complete or not.

When a Component `apply()` is called, the component should do `all the work except the actual drawing`, and should not leave any properties that need to be dynamically calculated. At the most basic level, it should be done at least:

-   `.drawInfo.box` boxcalculation
-   If the drawing of the Component depends on the DOM node, it should be called `this.createElement()` to fill `this.element` and set `this.element.style.visibility = 'hidden';` the DOM node to be temporarily invisible

If it is a logical Component, it will be called `this.initXXX()` to create child Component, and call the child Component one by one `apply()`.

The methods of each logical Component are `initXXX()` as follows:

-   Event: `initBody()`、`initMark`、`initAxis`
-   Axis: `initBody()`、`initScales`、`initMilestones`
-   Timeline: `initAxis()`、`initEvents`

### draw()

This method is responsible for drawing the Component out. Before a `draw()` call, there must have been one or more `apply()` calls. You can call it at any time `draw()` to display the various stages `drawInfo`.

If the drawing of the Component depends on the DOM node (if EventBody, AxisMilestone, and EventAxis `.drawInfo.endDate` are available), this method will also call `this.createElement()`

If it is a logical Component, the draw()methods of all child Component will be called.

### hide()

This method is responsible for hiding the Component, it will:

-   Clear all contents of Canvas
-   `this.element.style.visibility = 'hidden';` Set to make DOM nodes invisible, if any

If it is a logical Component, the `hide()` methods of all child Component will be called.

### destroy()

Destroy a component, set `this.destroyed` to true. If you want to destroy a component that has already been drawn, you may need to call the `hide()` method first and then call it `destroy()`.

In Debug mode, calling any method on a destroyed component will get a **fatal error**!

If it is a logical Component, the `destroy()` methods of all child Component will be called.

### createElement()

This method mainly exists in the leaf Component and is used for some Component filling that relies on DOM for drawing `this.element`, and calls to add nodes into `this.container` it.

`this.element` There are at least 3 classes:

1. `.short-night`
2. `.${this.name}`
3. `.${this.theme}`

### createBox（）

This method is used for computation `drawInfo.box` and is called every time the component is `apply()` generated `drawInfo.box`.

Short Night supports extensions, extensions may get instances of all components and monitor the life cycle of Component.

Among them, `onApply` can return a Promise to complete the asynchronous operation.

Ideally, a Timeline developed with Short Night should work without any extensions.

## Create an extension

The following is a basic extension:

```ts
import { Extension } from 'short-night/extensions';

class NewExtension implements Partial<Extension> {
    constructor(public ext: ExtensionManager) {}
}
```

The extension can `this.ext `get the instance of the extension manager (in fact, it is passed in at the time of construction), and the extension manager contains all the Component instances (excluding those that have been destroyed).

Extensions can also implement any of the following methods to monitor the lifecycle of all components:

-   onConstruct
-   onApply
-   onDraw
-   onHide
-   onDestroy

There is also an optional `type` field in the extension to indicate the type of extension.

## use an extension

You can use an extension at any time, just add it in the extension manager. If executed inside the component:

```ts
this.ext.extensions.push(new AnExtension(this.ext));
```

It is recommended to put the logic for adding extensions in the constructor of the Timeline Component.

## Extension manager

During component and extension construction, an extension manager object is passed in. Both Component and Extension under the same Timeline should use the same Extension Manager.

The Extension Manager provides some very useful information, the most common of which are:

-   `components`: all instances of Component, excluding destroyed ones
-   `extensions`: all extensions. An extension can be added by `.extensions.push(...)`

See [ExtensionManager](https://foxzilla.github.io/short-night/classes/_extensions_index_.extensionmanager.html) for more information.

In general, you don't need to extend the extension manager itself, you can do most of the functionality by adding an extension and adding [`.extraData`](extraData-for-Component-and-Extension-Manager).

## Disable extensions

It is recommended to disable the extension when developing the Timeline, first develop all components, and then apply the extension.

You can pass in when constructing the extension manager `disableAll` to disable all extensions, or use `disableAllButDebug` to disable all extensions except those related to debug:

```ts
new ExtensionManager({ disableAllButDebug: true }),
```

Or set in the constructor of Timeline `this.ext.disableAllButDebug = true;`.

## Some are written inside Component or stripped into extensions

Most of the functions can be extended at the same time, or written in the Component, both of which can be implemented. At this time, how to judge whether the code should be placed in the extension or the Component?

It is appropriate to implement as an extension if the following points are met:

-   Need to modify the internal state of multiple components (drawInfo, extraData, etc.) horizontally (non-direct child nodes)
-   If placed inside a Component, it must depend on the `this.ext` implementation
-   Timeline works correctly without the extension

## Core extensions

### PositionCounter

This extension will recalculate the positioning properties of some Component, the reason for its existence is: AxisMilestone should not occupy the length of the axis

Just imagine:

> There are 2 AxisMilestones on an axis with a length of 300px, and the height of each AxisMilestone is 50px.

At this time, all EventBody, EventAxis, AxisScale should be calculated according to the axis length of 200px when calculating their own positioning. And EventBody, AxisScale is extended when encountering AxisMilestone, and if EventAxis crosses AxisMilestone, additional length needs to be added.

Only in this way can the time alignment be exactly the same.

That's what PositionCounter does.

### IdGenerator

The extension type is `Debug`.

Create an id for each Component, the format is Component name + random string, stored in the component `.extraData.id.`

`apply()` If in Debug mode, a global variable with the same name is also created after a Component .

### BoxElementGenerator

The extension is of type `DebugOnly`, which only takes effect in Debug mode.

`.drawInfo.box` Create a DOM node according to the Component and insert it into the Component for .`container `easy debugging.

Depends on IdGenerator.

### BreakpointAnimation

Provides breakpoint support at component `apply()` time , and using pre-set breakpoints is very useful when debugging Short Night internal behavior.

The extension can also auto-advance, complete with animations that "step through the process of Short Night's work".

See [Debugging Tools#Breakpoints](Debugging-tools#breakpoint) for more information .

### ConflictFixer

Used to fix the overlap between components, currently supported:

-   EventAxis2EventAxis: Fix conflict between EventAxis by `.drawInfo.offsetX`
-   EventBody2AxisMilestone: Fix conflict between EventBody and AxisMilestone by `eventBody.drawInfo.offset.x`
-   EventBody2EventBodyFloater: Fix conflicts between EventBody by `eventBody.drawInfo.offset`
-   EventBody2EventBodyMover: Fix conflicts between EventBody by `eventBody.drawInfo.float`

Customizing this section is not currently supported.

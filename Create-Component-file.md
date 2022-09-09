A [Short Night timeline is made up of 9 parts](9-Components-in-Short-Night), so we're going to create 9 files first.

The file structure is as follows:

```
Axis/
 |- index.ts
 |- AxisBody.ts
 |- AxisScale.ts
 |- AxisMilestone.ts
Event/
 |- index.ts
 |- EventBody.ts
 |- EventMark.ts
 |- EventAxis.ts
Timeline.ts
```

## Create leaf components

![](https://go.gliffy.com/go/share/image/sbdt439xmctmmi8mq57i.png?utm_medium=live-embed)

According to the Component structure diagram above, these 3 files are removed `/Timeline.ts` from these 9 component files, and the others are files belonging to leaf nodes. `/Axis/index.ts`, `/Event/index.ts`

The leaf node is responsible for drawing things. The easiest way to implement a leaf node is to implement the `draw` method. Such as the code of the axis body AxisBody `/Axis/AxisBody.ts`:

```ts
import * as Engine from 'short-night';

export default class AxisBody extends Engine.AxisBody {
    theme = 'polar-day';

    draw() {
        return super.draw();
    }
}
```

In the above code, we imported the Short Night module, and then declared a `AxisBody` class that inherits the AxisBody in Short Night. There are 2 properties written in the above class

-   `theme` The name of the theme, you can fill in a name you like, make sure that all components use the same theme name
-   `draw()`: Method called when the component is drawn. This is not a "hook", but a function of the function itself. Theme authors need `draw()` to "paint" the component in. Here we simply call `super.draw()` and do nothing.

The files of other leaf nodes are the same, just replace the above code `AxisBody` with the corresponding Component name.

---

Document: `/Axis/AxisMilestone.ts`

```ts
import * as Engine from 'short-night';

export default class AxisMilestone extends Engine.AxisMilestone {
    theme = 'polar-day';

    draw() {
        return super.draw();
    }
}
```

Document: `/Axis/AxisScale.ts`

```ts
import * as Engine from 'short-night';

export default class AxisScale extends Engine.AxisScale {
    theme = 'polar-day';

    draw() {
        return super.draw();
    }
}
```

Document: `/Event/EventMark.ts`

```ts
import * as Engine from 'short-night';

export default class EventMark extends Engine.EventMark {
    theme = 'polar-day';

    draw() {
        return super.draw();
    }
}
```

Document: `/Event/EventAxis.ts`

```ts
import * as Engine from 'short-night';

export default class EventAxis extends Engine.EventAxis {
    theme = 'polar-day';

    draw() {
        return super.draw();
    }
}
```

Document: `/Event/EventBody.ts`

```ts
import * as Engine from 'short-night';

export default class EventBody extends Engine.EventBody {
    theme = 'polar-day';

    draw() {
        return super.draw();
    }
}
```

---

There are no other differences in the contents of the 6 files except for the class name, inherited class name, and file name.

> Note that the class name, inherited class name, and file name are kept the same

## Create logical components

Next, create 3 logical components, that is, the 3 remaining components after removing the 6 leaf components from the 9 components.

Do you think the "code is so simple" for leaf components ends here? No, the code for the logical component is simpler. Take `/Event/index.ts` for example:

```ts
import * as Engine from 'short-night';
import EventBody from './EventBody';
import EventAxis from './EventAxis';
import EventMark from './EventMark';

export default class Event extends Engine.Event {
    theme = 'polar-day';

    mark: EventMark = null as any;
    body: EventBody = null as any;
    axis: EventAxis = null as any;

    bodyConstructor = EventBody;
    axisConstructor = EventAxis;
    markConstructor = EventMark;
}
```

It can be seen that the logical component `Event` just declares itself: the constructor of the child node, the type of the child node, and the topic name.

As for the above three `as any`, this is to allow the instantiation of the leaf Component to be carried out inside the engine, so don't worry. If you don't use `this.body`, `this.axis`, `this.mark`, you can also omit the type of the child node, making the code only 10 lines!

```ts
import * as Engine from 'short-night';
import EventBody from './EventBody';
import EventAxis from './EventAxis';
import EventMark from './EventMark';

export default class Event extends Engine.Event {
    theme = 'polar-day';

    bodyConstructor = EventBody;
    axisConstructor = EventAxis;
    markConstructor = EventMark;
}
```

Similarly, `/Timeline.ts`, `/Axis/index.ts` also just declares its own subcomponent and theme name:

File: `/Axis/index.ts`

```ts
import * as Engine from 'short-night';
import AxisBody from './AxisBody';
import AxisMilestone from './AxisMilestone';
import AxisScale from './AxisScale';

export default class Axis extends Engine.Axis {
    theme = 'colors';

    bodyConstructor = AxisBody;
    milestoneConstructor = AxisMilestone;
    scaleConstructor = AxisScale;
}
```

File: `/Timeline.ts`

```ts
import * as Engine from 'short-night';
import Axis from './Axis';
import Event from './Event';

export default class Timeline extends Engine.Timeline {
    theme = 'colors';

    axisConstructor = Axis;
    eventConstructor = Event;
}
```

Does it feel too simple, so simple that you have already started to panic?

It's perfectly normal to have a small amount of code, and even fancy [Rules](https://github.com/FoXZilla/Rules) are less than 300 lines of code.

The reason is very simple, because although drawing a timeline is complex and tedious enough, there are a lot of repetitive work, or a lot of it. It is precisely because there is so much repetitive work that Short Night is an "engine" rather than a set of "tools" that can be drawn directly.

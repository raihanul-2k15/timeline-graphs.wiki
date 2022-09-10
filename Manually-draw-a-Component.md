Since `drawInfo` represents all the drawing information of a leaf Component, can we manually fill in drawInfo and then draw a single leaf Component?

Sure.

We use the following code in the entry file (`entry.ts`) to draw a group of Events instead of Events.

## import and initialize

```ts
import 'short-night/styles.css'; // 官方定义的引用 CSS 文件
import { Timeline, ExtensionManager } from 'short-night';
import AxisBody from './Axis/AxisBody';
import EventMark from './Event/EventMark';
import EventBody from './Event/EventBody';
import EventAxis from './Event/EventAxis';

const { canvas, container } = Timeline.mount('#app', 'polar-day');
const ext = new ExtensionManager();

const axisBody = new AxisBody({ canvas, container, ext });
const eventMark = new EventMark({ canvas, container, ext });
const eventBody = new EventBody({ canvas, container, ext });
const eventAxis = new EventAxis({ canvas, container, ext });
```

As mentioned earlier, `Timeline.mount `a DOM node is initialized, which returns a `canvas` and `container` DOM nodes. These two DOM nodes need to be passed in when the Short Night Component is constructed. In Component, you can also pass `this.canvas` and `this.container` get construction pass.

`ext`is a little more complicated, even if we don't need it for the time being, so it can be initialized and passed in directly.

## Manually initialize drawInfo

The next step is to manually assign an item to `drawInfo`:

```ts
(async function f() {
    axisBody.drawInfo.width = 6;
    axisBody.drawInfo.length = 500;
    axisBody.drawInfo.start = {
        x: 300,
        y: 0,
    };
    await axisBody.apply();
    axisBody.draw();

    eventMark.drawInfo.axisBodyDrawInfo = axisBody.drawInfo;
    eventMark.drawInfo.width = 10;
    eventMark.drawInfo.target = {
        x: axisBody.drawInfo.start.x,
        y: 300,
    };
    await eventMark.apply();
    eventMark.draw();

    eventBody.drawInfo.markDrawInfo = eventMark.drawInfo;
    eventBody.drawInfo.date = new Date().toString();
    eventBody.drawInfo.title = 'A evnet';
    eventBody.drawInfo.offset = {
        x: 20,
        y: 0,
    };
    await eventBody.apply();
    eventBody.draw();

    eventAxis.drawInfo.markDrawInfo = eventMark.drawInfo;
    eventAxis.drawInfo.axisBodyDrawInfo = axisBody.drawInfo;
    eventAxis.drawInfo.offsetX = 30;
    eventAxis.drawInfo.length = 100;
    await eventAxis.apply();
    eventAxis.draw();
})();
```

It might look like this:

![Draw an event manually](https://user-images.githubusercontent.com/13781420/52523266-949f6200-2cca-11e9-8cb3-b7d41e343998.png)

In the above code, for the convenience of use, we wrap it with a self-executing asynchronous function to ensure that await can be used.

You may find that the EventMark does not cover the upper horizontal line, this is normal, because it `draw()` is related to the order.

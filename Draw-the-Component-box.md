After running the program, we found that there was nothing but words on the drawn timeline. Very normal, remember in each leaf Component `draw()`? There we do nothing but call `super.draw()`.

Next we implement the `AxisBody` following `draw()`.

Now our `/Axis/AxisBody.ts` code should look like this:

```ts
import * as Engine from '@foxzilla/short-night';

export default class AxisBody extends Engine.AxisBody {
    theme = 'polar-day';

    draw() {
        return super.draw();
    }
}
```

AxisBody is responsible for drawing the axis part of the timeline. Add a few lines of code to `draw()` to display it. The code is as follows:

```diff
    draw() {
+       const ctx = this.canvas.getContext('2d')!;
+       const box = this.drawInfo.box;
+
+       ctx.beginPath();
+       ctx.fillStyle = '#000000';
+       ctx.fillRect(box.x, box.y, box.width, box.height);
+
        return super.draw();
    }
```

When done, refresh the page and you should see an additional black vertical line on the page. As shown below:

![Draw box of AxisBody](https://user-images.githubusercontent.com/13781420/52530531-6493a580-2d42-11e9-8360-967d206c8a46.png)

Let's explain what happened:

First of all, `this` represents the current Component itself, which has several very common properties:

- `canvas`: 存放用于绘制的 Canvas 元素
- `container`: A container for HTML elements, usually a DIV. If a Component needs to create a DOM node to complete its own drawing, it should put the DOM node `container` in
- `drawInfo`: Stores **all** drawing information that Component itself depends on, such as color, width, drawing coordinates, etc.
- `ext`: Extension Manager, an object for managing extensions

In the above code, `this.drawInfo.box` is an important property that all components have . It represents a block area occupied by the Component. The value is an object with 4 properties:

1. `x`: The x-coordinate of the square area, equivalent to CSS `left`
1. `y`: The y coordinate of the square area, equivalent to CSS `top`
1. `width`: The width of the square area, equivalent to CSS `width`
1. `height`: The height of the square area, equivalent to CSS `height`

Therefore, i `draw()` the above code is much clearer and simpler, in a word - draw the square area occupied by the component on the Canvas.

---

Next, we implement the `draw()` methods of other Component one by one.

Different components have different `drawInfo`, but all components must have `drawInfo.box`. So, we might as well draw all the components `drawInfo.boxw`first.

But before drawing, we have to clarify a concept:

> Only 6 leaf components are responsible for drawing, and the other 3 logical components (`/Timeline.ts`, `/Axis/index.ts`, `/Event/index.ts`) are only responsible for managing their leaf nodes

So, next we draw 6 leaf nodes, and draw different Component we use different colors to distinguish.

File: `/Axis/AxisBody.ts`

```diff
class AxisBody extends Engine.AxisBody {
     theme = 'polar-day';
 
     draw() {
+        const ctx = this.canvas.getContext('2d')!;
+        const box = this.drawInfo.box;
+
+        ctx.beginPath();
+        ctx.fillStyle = '#000000';
+        ctx.fillRect(box.x, box.y, box.width, box.height);
+
         return super.draw();
     }
 }
```

File: `/Axis/AxisMilestone.ts`

```diff
export default class AxisMilestone extends Engine.AxisMilestone {
     theme = 'polar-day';
 
     draw() {
+        const ctx = this.canvas.getContext('2d')!;
+        const box = this.drawInfo.box;
+
+        ctx.beginPath();
+        ctx.fillStyle = '#aaaaaa';
+        ctx.fillRect(box.x, box.y, box.width, box.height);
+
         return super.draw();
     }
 }
```

File: `/Axis/AxisScale.ts`

```diff
export default class AxisScale extends Engine.AxisScale {
     theme = 'polar-day';
 
     draw() {
+        const ctx = this.canvas.getContext('2d')!;
+        const box = this.drawInfo.box;
+
+        ctx.beginPath();
+        ctx.fillStyle = '#ff6600';
+        ctx.fillRect(box.x, box.y, box.width, box.height);
+
         return super.draw();
     }
 }
```

File: `/Event/EventBody.ts`

```diff
export default class EventBody extends Engine.EventBody {
     theme = 'polar-day';
 
     draw() {
+        const ctx = this.canvas.getContext('2d')!;
+        const box = this.drawInfo.box;
+
+        ctx.beginPath();
+        ctx.fillStyle = '#eeeeee';
+        ctx.fillRect(box.x, box.y, box.width, box.height);
+
         return super.draw();
     }
 }
```

File: `/Event/EventMark.ts`

```diff
export default class EventMark extends Engine.EventMark {
     theme = 'polar-day';
 
     draw() {
+        const ctx = this.canvas.getContext('2d')!;
+        const box = this.drawInfo.box;
+
+        ctx.beginPath();
+        ctx.fillStyle = '#ff0000';
+        ctx.fillRect(box.x, box.y, box.width, box.height);
+
         return super.draw();
     }
 }
```

After the modification, refresh the next page, you should be able to see the following effect:

![Draw all box of component](https://user-images.githubusercontent.com/13781420/52530608-2ba80080-2d43-11e9-82ec-0b6cfad2e262.png)

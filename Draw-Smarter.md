You should know that EventMark represents an event's mark on the axis. Now, let's think about a question

> How can EventMark draw it as a circle?

## Draw the EventMark as a circle

Now this is our code:

```ts
export default class EventMark extends Engine.EventMark {
    theme = 'polar-day';

    draw() {
        const ctx = this.canvas.getContext('2d');
        const box = this.drawInfo.box;

        ctx.fillStyle = '#ff0000';
        ctx.fillRect(box.x, box.y, box.width, box.height);

        return super.draw();
    }
}
```

In order to find the center and radius of the circle, you may think of calculating it through the box, and write the following code:

```diff
-        ctx.fillRect(box.x, box.y, box.width, box.height);
+        ctx.arc(
+            box.x + box.width / 2,
+            box.y + box.height / 2,
+            box.width / 2,
+            0,
+            2 * Math.PI,
+        );
+        ctx.fill();
```

This can of course be done without any errors, however, we have an easier way - using `drawInfo` other properties in EventMark.

In addition to `box` in `drawInfo` of EventMark, there are also the following properties:

-   `target`: An object that owns `x` and `y` attributes the coordinates at which the EventMark should be aligned.
-   `width`: a number, the width used by EventMark

According to semantics, we can just use `target` as the center of the circle and `width` as the diameter!

Let's make the following modifications:

```diff
     draw() {
         const ctx = this.canvas.getContext('2d');
-        const box = this.drawInfo.box;

         ctx.fillStyle = '#ff0000';
         ctx.arc(
-            box.x + box.width / 2,
-            box.y + box.height / 2,
-            box.width / 2,
+            this.drawInfo.target.x,
+            this.drawInfo.target.y,
+            this.drawInfo.width / 2,
             0,
             2 * Math.PI,
         );
         ctx.fill();
```

![EventMark which is arc](https://user-images.githubusercontent.com/13781420/52530719-3ca54180-2d44-11e9-87a2-710d1ebf58fd.png)

Refresh the page, everything is as good as before, but the EventMark changes from square to round~

## drawInfo.box

You may think that you can also draw circles in EventMark `.drawInfo.box`, so there is no need to use `.drawInfo.target` sum `.drawInfo.width`. In fact, simple graphics drawing is indeed `.drawInfo.box` enough.

`.drawInfo.box` It is `drawInfo` the only property in the `drawInfo` that is automatically calculated by other `drawInfo`. You can find code similar to the following in EventMark in short night:

```ts
createBox() {
    const width = this.drawInfo.width;
    const height = this.drawInfo.height || width;
    this.drawInfo.box = {
        width,
        height,
        x: this.drawInfo.target.x - width / 2,
        y: this.drawInfo.target.y - height / 2,
    };

    return super.createBox();
}
```

You can override in all Components `createBox` to change the "how to compute `drawInfo.box`" behavior of the engine. Every time the Component `.apply()` is called, `drawInfo.box` it will be `.createBox()` regenerated with.

Because it `drawInfo.box` is automatically generated, theoretically any `drawInfo.box` use of it can replace the use of other `drawInfo`. But conversely, there are situations where you have to use other properties in the component's `drawInfo`. Below is an example.

## More finely drawn Event

![Event raw](https://user-images.githubusercontent.com/13781420/52521690-deca1880-2cb5-11e9-858b-bc7f72575bc2.png)

Now the Event is a little rough, because the 3 child nodes of the Event are still connected, let's connect them with lines.

### Connect EventBody and EventMark

To connect EventBody and EventBody, we need to find 2 points. One of them is undoubtedly EventMark `.drawInfo.target`, which represents the center of EventMark. And the other, Y should be the `eventMark.drawInfo.target.y`. Same, X is the EventBody `box.x + box.width`.

As mentioned above, any place where a box is used can be replaced by other properties. In fact, in the EventBody's `drawInfo`, there is a `offset` property that represents the offset of the EventBody relative to the EventMark.

One question remains, do we need to draw this line in EventBody or EventMark? In fact, we can only draw in the EventBody, because the EventBody can `drawInfo.markDrawInfo` get all the `drawInfo` of the EventMark, but not the other way around.

Then, the `/Event/EventBody.ts` code is as follows:

```diff
    draw() {
        const ctx = this.canvas.getContext('2d');
        const box = this.drawInfo.box;

        ctx.beginPath();
        ctx.fillStyle = '#eeeeee';
        ctx.fillRect(box.x, box.y, box.width, box.height);
+       ctx.moveTo(
+           this.drawInfo.markDrawInfo.target.x,
+           this.drawInfo.markDrawInfo.target.y,
+       );
+       ctx.lineTo(
+           this.drawInfo.markDrawInfo.target.x - this.drawInfo.offset.x,
+           this.drawInfo.markDrawInfo.target.y,
+       );
+       ctx.stroke();

        return super.draw();
    }
```

![Event draw with one line](https://user-images.githubusercontent.com/13781420/52521829-218cf000-2cb8-11e9-95f7-61bbe55b4ee1.png)

After the modification, the drawing effect is as above. You can see that there is a connection between the red EventMark and the EventBody.

## Connect EventAxis and EventMark

Maybe you have already discovered that we have not implemented EventAxis `draw()`, so it has not drawn itself. However, let's implement it now.

EventAxis indicates the length of the event, some events have a length, some events do not. Mapping into data means whether there is an attribute entered in the entry file (`entry.ts`), `events`, `endDate`

EventAxis can also get the `drawInfo` of EventMark, and it also has its own property `offsetX` to indicate its X offset relative to AxisBody.

So, the `draw()` method of EventAxis is as follows:

```ts
draw() {
    const ctx = this.canvas.getContext('2d')!;

    ctx.beginPath();
    ctx.moveTo(
        this.drawInfo.markDrawInfo.target.x,
        this.drawInfo.markDrawInfo.target.y,
    );
    ctx.lineTo(
        this.drawInfo.markDrawInfo.target.x + this.drawInfo.offsetX,
        this.drawInfo.markDrawInfo.target.y,
    );
    ctx.lineTo(
        this.drawInfo.markDrawInfo.target.x + this.drawInfo.offsetX,
        this.drawInfo.markDrawInfo.target.y - this.drawInfo.length,
    );
    ctx.stroke();

    return super.draw();
}
```

![Full event](https://user-images.githubusercontent.com/13781420/52521913-a3314d80-2cb9-11e9-9a98-7f5877daf66b.png)

After drawing, it will look like the picture above. So far, we have spent all the components and achieved the initial effect.

If you want to find out what each Component's drawInfo has, there are 2 ways:

1. (recommended) through the interface declaration in the Short Night engine source code
1. View [All Modules](https://foxzilla.github.io/short-night/) documentation (automatically generated from code comments using typedoc[typedoc](https://typedoc.org/))

## Summary

Looking back, you have already drawn the entire Timeline unknowingly. It can automatically draw according to the event information, automatically calculate the length of the axis, automatically solve the overlapping problem, and most importantly, all the spaces are strictly according to the event. time aligned.

Then, you might be surprised that all the code adds up to less than 100 lines!

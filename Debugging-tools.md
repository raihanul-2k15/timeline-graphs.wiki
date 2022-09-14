Debugging a Canvas drawing software is difficult, because there is no way to easily view properties of an image drawn on a Canvas through the browser console.

But Short Night is different! Short Night has extremely powerful debugging tool support! You can inspect Short Night's Component and even breakpoints via the browser console!

> If you use a third-party Timeline based on Short Night, it may print an extra sentence in Debug mode. We recommend that each Timeline developed based on Short Night print an additional line of its own iconic log in Debug mode.

## Check if you are in DEBUG mode

If already in Debug mode, Short Night will print a `The night is short, walk on girl`.log line in the web console when running.

## Manage Debug mode manually

If you use Webpack's `--mode` options, in general Short Night can automatically follow `--mode` the specified way of working.

Of course there are some cases where it won't.

Specifically, Short Night will try to read `process.env.NODE_ENV` whether `development` to enable Debug mode. This relies on Webpack's DefinePlugin plugin configuration. `webpack --mode=development` Webpack will [automatically add](https://webpack.js.org/concepts/mode#mode-development) plugin configuration when you use it `new webpack.DefinePlugin({ "process.env.NODE_ENV": JSON.stringify("development") })`,. So Short Night can correctly read and enable Debug mode.

Of course, you can configure it manually `webpack.config.js` by adding:

```diff
    plugins: [
+       new Webpack.DefinePlugin({
+           'process.env.NODE_ENV': JSON.stringify(process.env.NODE_ENV),
+       }),
    ],
```

Then use [cross-env](https://www.npmjs.com/package/cross-env) to assign environment variables across platforms:

```shell
npm install cross-env --save-dev
```

Then modify `package.json`:

```diff
   "scripts": {
-    "dev": "webpack --watch --mode=development",
+    "dev": "cross-env NODE_ENV=development webpack --watch --mode=development",
     "test": "echo \"Error: no test specified\" && exit 1"
   },
```

## Check Short Night Component in console

Make sure you're in Debug mode, open the browser console, and use the browser's inspect element feature

![inspect](https://user-images.githubusercontent.com/13781420/52472515-748a7880-2bce-11e9-83b6-aa867e33fb6b.png)

Then, you'll find that you can choose a Short Night Component!

![Short Night Component in Element](https://user-images.githubusercontent.com/13781420/52472709-e9f64900-2bce-11e9-9dc2-512d9986cd9e.png)

Among them, the label name is Short Night Component name, and each attribute is the attribute in drawInfo.

And, we also created a global variable to save this Component, the variable name is the label `id`.

![Short Night Component in Console](https://user-images.githubusercontent.com/13781420/52472904-79036100-2bcf-11e9-9a4b-b5f7ff9876c1.png)

So, if you want to quickly find the timeline element in the console, just type timeline in the console, and the browser console will automatically complete the suffix for you

![Timeline in Console](https://user-images.githubusercontent.com/13781420/52473094-ee6f3180-2bcf-11e9-94e5-db4a414d72a8.png)

Creating global variables for each Component is `GeneratorId` done by extension.

Sometimes, you may feel that the `drawInfo.box` generated elements are too annoying and interfere with your normal use of devtools inspecting elements. In this case, you can use the global `clearBox()` to clear all automatically generated `box` elements.

---

Allowing developers to inspect elements through the browser console is `BoxElementGenerator `an extension that `drawInfo.box` creates DOM elements based on Component and stores them in Component .`extraData.boxElement`.

These 2 extensions have been integrated into Short Night by default, no additional installation and configuration are required, they will automatically follow the Debug mode to enable and disable.

## Breakpoint

Breakpoints are only supported in _async_ functions. Use the following code:

```ts
await this.ext.breakpoint.block(Breakpoint.Debug);
```

If in Debug mode, the code will automatically pause during Short Night drawing. If you want to restore, call `this.ext.breakpoint.next()` or global `next()`.

Looks a bit tasteless?

The point is that Short Night has many pre-defined breakpoints, you can specify the breakpoint to stop when initializing the Timeline:

```ts
import { ExtensionManager } from 'short-night';
import { Breakpoint } from 'short-night/extensions/BreakpointAnimation';

new Timeline({
    ...Timeline.mount('#app', 'polar-day'),
    ext: new ExtensionManager({
        breakpointAnimation: {
            breakpoints: [Breakpoint.FixEventBody2AxisMilestone],
        },
    }),
});
```

This way, Short Night will pause while the EventBody and AxisMilestone conflicts are resolved.

A program-level breakpoint has another benefit - it can advance automatically. Short Night automatically plays the drawing process, which is achieved by relying on breakpoints.

---

This functionality is provided by `BreakpointAnimation`, an extension and is integrated into Short Night by default.

## Hit log

Short Night provides a log method for each component (just provide a method, the engine Component itself does not log any log), which will only be displayed when the Debug mode is turned on.

For example, to print the log in the draw method:

```diff
    draw() {
+       this.l`Draw EventMark, the drawInfo is ${this.drawInfo}`;
        return super.draw();
    }
```

You can see in the console:

![this.l in Console](https://user-images.githubusercontent.com/13781420/52475198-cbe01700-2bd5-11e9-873e-86a832abc8af.png)

`console.log()` It has the following characteristics compared to ordinary:

-   It is convenient to call, and a pair of parentheses is omitted by using the template string.
-   Does not convert object to [object Object]string
-   add `*Topic name*/*Component name* #` prefix automatically
-   Follow Short Night's Debug mode to decide whether to output or not, you can not delete it in the official release

You can also call [`short-night/common/functionsthecreateLogFunction()`](https://foxzilla.github.io/short-night/modules/_common_functions_.html#createlogfunction) methods in to generate such a log function.

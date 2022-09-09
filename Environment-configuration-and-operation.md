## Configure Webpack

Short Night relies on Webpack to build, so our main work in this step is to configure Webpack.

First install some necessary dependencies:

```sh
npm install webpack webpack-cli ts-loader style-loader css-loader --save-dev
```

Then create a webpack configuration file (`webpack.config.js`) to the project root directory, a Webpack configuration file with only 20 lines~!

```js
const Webpack = require('webpack');

module.exports = {
    entry: './entry.ts',
    output: {
        path: __dirname,
        filename: 'output.js',
    },
    module: {
        rules: [
            { test: /\.ts$/, use: 'ts-loader' },
            { test: /\.css$/, use: ['style-loader', 'css-loader'] },
        ],
    },
    resolve: { extensions: ['.js', '.ts'] },
};
```

This is the end of Webpack, no scaffolding tools are needed at all, it can be done with bare hands :)

## Create HTML

Create one in the root directory `index.html` to run the entire project with the following content:

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8" />
    </head>
    <body>
        <div id="app"></div>
        <script src="output.js"></script>
    </body>
</html>
```

The key lies `body` in the 2 lines in:

1. `<div id="app"></div>`: We define a mount point where the timeline will be mounted in the future
1. `<script src="output.js"></script>`: We refer to the compiled output file of Webpack, the `src` corresponding `webpack.config.js` one here `output`

Then we create the entry file for Webpack `/entry.ts`:

```ts
import Timeline from './Timeline'; // 引用上一步中，你自己定义的 Timeline
import 'short-night/styles.css'; // 官方定义的引用 CSS 文件

const events = [
    {
        // 定义事件列表
        date: '2017-5',
        title: 'Axis example 1',
        endDate: '2017-8',
        endText: 'The axis can avoid for each others',
    },
    {
        date: '2017-6',
        title: 'Axis example 2',
        endDate: '2017-9-1',
        endText: 'End point is 2017.9',
    },
    {
        date: '2017-9-1',
        title: 'Start of 2017.9',
    },
    {
        date: '2017-1-2',
        title: 'Near the milestone',
    },
    {
        date: '2016-12-15',
        endDate: '2017-2',
        title: 'Near the milestone',
        description: 'The date of end is 2017.2.',
    },
    {
        date: '2018-8-15',
        title: 'Close together 1',
    },
    {
        date: '2018-8-1',
        title: 'Close together 2',
    },
    {
        date: '2018-7-15',
        title: 'Close together 3',
        description: 'The event description.',
    },
    {
        date: '2018-7-1',
        title: 'Close together 4',
        description: 'The event description.',
    },
    {
        date: '2016-8-1',
        title: 'Close together 5',
        description:
            'The event description. The event description. The event description. The event description. The event description.',
    },
    {
        date: '2016-8-15',
        title: 'Close together 6',
        description:
            'The event description. The event description. The event description. The event description. The event description.',
    },
    {
        date: '2018-4-2',
        title: 'A event which title is very very very very very very very very very very long',
    },
    {
        date: '2018-3-9',
        title: '39s Day two years!',
    },
    {
        date: '2017-3-9',
        title: '39s Day one years!',
    },
    {
        date: '2016-3-9',
        title: '39s Day!',
        description:
            'In japan and chinese, the pronunciation  of 39 is very like "Thank You". ' +
            'So some people call as Giving Day.',
    },
];

// Instantiate

const timeline = new Timeline(Timeline.mount('#app', 'polar-day'));

timeline.drawInfo.events = events; // 赋值事件列表

timeline.apply().then(function () {
    // 应用 timeline 中的 drawInfo。此方法返回一个 Promise
    timeline.draw(); // 当应用完成后，将 timeline 画出
});
```

You might wonder why using Timeline is so cumbersome. In fact, this is the flow from creation to drawing of a Component in Short Night:

1. The information passed in when constructing `container`, `canvas` etc.
1. Manual assignment modification `.drawInfo.xxx`
1. Call `.apply()` to apply `drawInfo`
1. Wait for `.apply()` the call to `.draw()` draw to finish

## Run

Now comes the most exciting part!

Add a script to `package.json`:

```diff
  "scripts": {
+   "dev": "webpack --watch --mode=development",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
```

Then on the command line, run `npm run dev`. Wait for Webpack to compile, and open `index.htm` we created above in lthe browser.

![First Run](https://user-images.githubusercontent.com/13781420/52722564-dab83680-2fe6-11e9-82fb-bcf222336afc.png)

As shown above, if you can see that the page has no errors and some text is displayed, it is a success!

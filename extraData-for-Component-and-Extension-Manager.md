In the world of Short Night, there are 2 "illegal places" where Timeline authors can do whatever they want.

-   extension manager's `.extraData`: an object shared by all components
-   Inside the component `.extraData`: a separate object for each Component

For example, if I want to count the number of times each Component is called `.apply()`, then I should use the one in each Component `.extraData`. There are 2 ways to achieve this:

-   By adding an extension
-   By adding logic in `apply()`

Apparently it should be solved by extension. code show as below:

```ts
import { Extension, ExtensionManager } from 'short-night/extensions';
import { Component } from 'short-night';
import { ExtraData } from 'short-night/common/Component';

declare module 'short-night/common/Component' {
    // 声明 Component 下的 ExtraData 新增一个属性
    export interface ExtraData {
        applyCount?: number;
    }
}

export default class ApplyCounter implements Partial<Extension> {
    constructor(public etx: ExtensionManager) {}

    async onApply(comp: Component) {
        if ('applyCount' in comp.extraData) {
            comp.extraData.applyCount!++;
        } else {
            comp.extraData.applyCount = 1;
        }
    }

    onDraw(comp: Component) {
        console.log(`${comp.name}: ${comp.extraData.applyCount}`);
    }
}
```

The statistics of the above requirements "the number of times each Component is called `.apply()`", what if I want to count the sum of all Component? Then it's time to use `ext.extraData`. code show as below:

```ts
import { Extension, ExtensionManager } from 'short-night/extensions';
import { ExtraData } from 'short-night/extensions';
import { Component, Timeline } from 'short-night';

declare module 'short-night/extensions' {
    // 声明 ext 下的 ExtraData 新增一个属性
    export interface ExtraData {
        applyCountAll?: number;
    }
}

export default class ApplyCounter implements Partial<Extension> {
    constructor(public etx: ExtensionManager) {
        this.etx.extraData.applyCountAll = 0;
    }

    async onApply(comp: Component) {
        this.etx.extraData.applyCountAll!++;
    }

    onDraw(comp: Component) {
        if (Timeline.is(comp)) {
            // 保证只打印一次
            console.log(`amount: ${this.etx.extraData.applyCountAll}`);
        }
    }
}
```

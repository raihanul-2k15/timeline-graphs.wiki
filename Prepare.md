Short Night is a Timeline engine that helps developers focus more on **the appearance** of the Timeline rather than **the logic** of the Timeline .

![Rules](https://user-images.githubusercontent.com/13781420/53284730-375be400-3793-11e9-91ad-1d74e25b7c38.png)

(A Timeline based on Short Night's development, [Rules](https://github.com/FoXZilla/Rules), only 400 lines of code)

The Short Night engine is developed using TypeScript. In order to have a good development experience, we recommend that developers also use TypeScript to write Timeline. This tutorial will also be based on TypeScript.

---

In order to use Short Night and TypeScript, we first initialize the project and install the dependencies:

```sh
npm init -y
npm install short-night typescript --save-dev
```

Then build the necessary `tsconfig.json`：

```json
{
    "compilerOptions": {
        "resolveJsonModule": true,
        "module": "commonjs",
        "lib": ["esnext", "dom"],
        "target": "es5"
    }
}
```

In addition to the above configuration items, we also recommend that developers add `"strict": true` to get stronger type checking.

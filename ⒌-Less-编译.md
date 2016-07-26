我们团队使用 Less 作为主要开发语言，目前 Sass 也已经支持。

以提供的项目示例代码为例：

```
── src
   ├── css
       ├── header.less
       ├── lib-mixins.less
       ├── lib-reset.less
       ├── style-index.less
       └── tips.less
```

**style-index.less**
```css
/**
 * @name: Test Project
 * @description: This is a demo use of `Gulp Workflow`
 * @author: littledu
 */

/* Import Less files */

@import "lib-mixins";
@import "lib-reset";

/* Import modules like `header.less` */

@import "header";
@import "tips";
```

`style-*.less` 为样式的出口文件，程序只编译 `style-` 开头的 Less 文件，其他的文件都可以认为是一个个模块，import 在出口文件里面，如 `header` 模块。

OVER！！！

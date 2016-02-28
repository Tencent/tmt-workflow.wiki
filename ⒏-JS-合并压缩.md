tmt-Workflow 支持将 html 引用的 javascript 文件进行合并压缩，以减少请求。

只需要按如下代码结构编写即可：

```html
<!-- build:js ../js/build.js -->
<script src="../js/lib.js"></script>
<script src="../js/workflow.js"></script>
<!-- endbuild -->
```

在 src 目录下，如果想哪些 js 在 build 时合并压缩，只需要用两条注释包起来，并且写上合并压缩后生成的路径和名字即可。

参考： [gulp-usemin2](https://github.com/pursual/gulp-usemin)

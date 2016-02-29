**tmt-workflow** 使用 [browserSync](http://www.browsersync.io/) 模块，勿需安装其他扩展，只需要将 `.tmtworkflowrc` 按如下配置：
```
    //是否开启自动刷新浏览器
    //available 开启自动刷新
    //port 指定端口
    //startPath 指定默认打开的页面
    "livereload": {
       "available": true,  //开启自动刷新
       "port": 8080,
       "startPath": "html/index.html"
     },
```

即可在开发过程中，自动在浏览器刷新我们修改的页面，以减少手动刷新，提高开发效率，特别是在双屏浏览器开发环境下。简直就是前端开发，解放双手的必备神器。

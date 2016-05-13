**tmt-workflow** 集成了 [自动补全](https://github.com/postcss/autoprefixer) 功能，代码里只需按标准来写即可。
注意 只有在gulp build_dist才有自动补全 开发版本按照最新最炫的来

如下代码：

```css
a {
    display: flex;
}
```

编译为：

```css
a {
    display: -webkit-box;
    display: -webkit-flex;
    display: -ms-flexbox;
    display: flex
}
```

更详细的了解请点击： https://github.com/postcss/autoprefixer

OVER!!!
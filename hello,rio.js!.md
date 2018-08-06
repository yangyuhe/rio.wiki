以下html均省略body 标签之外的部分
```html
<h1 id="app">{{title}}</h1>
```
```javascript
@App({
    el:"#app"
})
class Main extends AppMvvm{
    title:string="hello";
}
```
装饰器@App用于标识一个类是应用程序启动类，通过提供一个选择器限定rio.js的在html上的作用范围。记得一定要继承AppMvvm基础类。
Native 向 JS 全局对象中注入 `NativeAPI` 对象, 来达到向 JS 暴露接口. 因此, JS 可以通过全局对象 `NativeAPI` 中的类和方法, 间接调用 Native 功能. 例如:

```js
const { Toast } = NativeAPI
Toast.show('Hello Yun App', Toast.LENGTH_SHORT)
```

以下为目前接口的实现规划和情况:

- []
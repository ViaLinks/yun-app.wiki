# 概述
Native 向 JS 全局对象中注入 `NativeApi` 对象, 来达到向 JS 暴露接口. 因此, JS 可以通过全局对象 `NativeApi` 中的类和方法, 间接调用 Native 功能. 例如:

```js
const { Toast } = NativeApi
Toast.show('Hello Yun App', Toast.LENGTH_SHORT)
```
# 返回类型的格式
```js
{
    "code":1,
    "msg":"描述信息",
    "data":{...}
}
```


以下为目前接口的实现规划和情况:

# Api

### File

文件 API 提供对本地文件以及文件夹的读写能力. 

* read(path: String, encoding: [‘utf-8’ | ‘binary’]) -> Promise<[String | ArrayBuffer]>
  - 参数
    - path: 文件路径, 全路径或者相对路径
    - encoding: 会影响返回值. 见 *返回值*
  - 返回值
    一次性返回文件的全部内容
    - 当 `encoding === ‘utf-8’` 时, 返回 Promise<String> utf-8 编码
    - 当 `encoding === ‘binary’` 时, 返回 Promise<ArrayBuffer> 二进制格式
  
  从文件中读取内容. 支持读取 *utf-8* 以及 *二进制* 编码的文件.

* write(path: String, data: [String | ArrayBuffer], append: bool = false) -> Promise<bool>
  - 参数
    - path: 文件路径, 全路径或者相对路径
    - data: 待写入的数据. 目前支持写入 *utf-8 编码的 String* 或者 *二进制数据*
    - append: 默认 false. 当 `append === true` 时, 为追加模式, 否则为覆盖模式
  - 返回值
    成功成功返回 true, 否则为 false
  
  向文件写入内容. 

  此外, `write` 会创建参数 `path` 所需要的所有目录, 然后尝试写入操作.

* ls(path: String, recur: bool = true) -> Promise<Array<String>>
  - 参数
    - path: 目录全路径或相对路径
    - recur: 是否递归遍历
  - 返回值
    成功返回该目录下的所有文件及文件夹. 算法采用广度遍历, 但你不应该依赖文件系统的排序. 失败的情况, 则返回空数组(`[]`)

  枚举目录. 

  如果 `path` 是一个不存在的路径或是一个文件而非目录, 以及权限不足等问题, 都将导致函数失败.

* mkdir(path: String) -> Promise<bool>
  - 参数
    - path: 目录全路径或相对路径
  - 返回值
    - 成功返回 `true`, 失败返回 `false`

  创建文件夹(递归).

* rm(path: String) -> Promise<bool>
  - 参数
    - path: 目录全路径或相对路径
  - 返回值
    - 成功返回 `true`, 失败返回 `false`

  删除文件或文件夹(递归).

  之所以没有设计 `rm -rf` 这样的选项, 是因为我们认为 *你想删什么就该删除什么. 企图用一个选项来 ”保护“ 自己无异于掩耳盗铃*.

* status(path: String) -> Promise<{
  isDirectory: bool,
  size: Integer,
  permission: [File.READ, File.WRITE, File.EXECUTE]
 }>
  - 参数
    - path: 目录全路径或相对路径
  - 返回值
    - 当 `path` 为一个文件时, 返回对象包含:
      - isDirectory: false. 表明不是目录
      - size: 正整数文件大小, 单位 byte
      - permission: 文件权限. 为 `File.READ`, `File.WRITE`, `File.EXECUTE` 三个常量的组合
    - 当 `path` 为目录时, 返回对象不包含 `size`

  获取文件/文件夹属性.

* READ

  代表目标可读.

  常量(4). 

* WRITE

  代表目标可写.

  常量(2). 

* EXECUTE

  代表目标可执行

  常量(1). 

### Network

网络 API 目前提供 http(s) GET/POST 协议. 

* get(url: String, query: [Object | String], headers: Object) -> Promise<{
  code: Integer,
  headers: Object,
  body: Object,
}>
  - 参数
    - url: http(s) 网址
    - query: 参数会被自动 URL Encode. 如果是 Object, 无法保证每个参数的顺序
    - headers: 请求头集合
  - 返回值
    - code: 标准 http status code: https://en.wikipedia.org/wiki/List_of_HTTP_status_codes
    - headers: 响应头集合
    - body: 响应体. 根据响应头中 `Content-Type` 的不同, `body` 也可能为不同格式. 目前支持如下:
      - `Content-Type === 'text/plain'`: `body` 是 String
      - `Content-Type === 'application/json'`: `body` 是个 JSON 对象
      - 其他情况下, `body` 都是 ArrayBuffer

  发起 GET 请求.

  既可以在 `url` 中指定 Query String, 也可以在 `query` 中指定. 前者将会原封不动的发送 Query String, 而后者会被 URL Encode.
 我们会在 `url` 后面拼接 `query` 的参数, 因此同时在 `url` 和 `query` 都包含 Query String 也是没有问题的. 但是包含重复的参数, 会导致在 Query String 中也会重复. 

  既可以用于请求 API 接口, 也可以用于下载文件.

* post(url: String, body: Object, headers: Object) -> Promise<{
  code: Integer,
  headers: Object,
  body: Object,
}>
  - 参数
    - url: http(s) 网址
    - body: 请求参数. 会被 `JSON.stringify`
    - headers: 请求头集合
  - 返回值
    - code: 标准 http status code: https://en.wikipedia.org/wiki/List_of_HTTP_status_codes
    - headers: 响应头集合
    - body: 响应体. 根据响应头中 `Content-Type` 的不同, `body` 也可能为不同格式. 目前支持如下:
      - `Content-Type === 'text/plain'`: `body` 是 String
      - `Content-Type === 'application/json'`: `body` 是个 JSON 对象
      - 其他情况下, `body` 都是 ArrayBuffer

  发起 POST 请求.

### UI

UI 部分包含了与图形界面相关的 Native 类和方法. 

##### Page

我们的页面采用 *多 Webview 容器架构*. 也就是说, 每个 Activity/ViewController 都有一个或多个 Webview, 每个 Webview 对应一个 Page. 这样做的好处首先是避免了每个 Page 渲染的开销, 另一个好处是我们可以自由的控制 Page 的叠放次序.

* goto(name: String,replace: boolean ,params: Object) -> Promise<bool>
  - 参数
    - name: 页面的名字. 类似 ID, 不可重复
    - replace: 是否替换当前页面
    - params: 页面传递的参数
  - 返回值
    成功跳转返回 `true`, 否则返回 `false`

##### Toast

* show(text: String, duration: [`Toast.LENGTH_SHORT` | `Toast.LENGTH_LONG`]) -> Promise<Integer>
  - 参数
    - text: 要显示的文字
    - duration: 显示时长，只能取两种值，0代表LENGTH_SHORT，1代表LENGTH_LONG
  - 返回值
    代表该 Toast 的 id, 可以用于后续 `Toast.cancel` 来让提示文字立即消失

  Toast 弹窗

* cancel(id: Integer) -> Promise<null>
  - 参数
    - id: `Toast.show` 返回的 id
  - 返回值
    null

  如果 Toast 已经弹出并结束, 调用该函数不执行任何操作. 如果调用该函数时 Toast 正在展示, 则会立即隐藏该 Toast 窗口. 如果调用该函数时 Toast 还未展示, 则 Toast 会被从等待队列中移除, 因此未来也不会被弹出.

### Media
##### class Audio

* constructor(src: Url)
  - 参数
    - src: 带播放的资源. 支持 http(s), file 协议

* play() -> Promise<null>
  - 参数
  - 返回值
    null

* pause() -> Promise<null>
  - 参数
  - 返回值
    null

  `pause` 并不会重置播放位置. 如果需要重置播放位置, 使用 `seek`.

* seek(position: Integer) -> Promise<null>
  - 参数
    - position: 毫秒为单位的位置. 如果超过当前音频的有效区间, 则取最近的有效位置
  - 返回值
    null

  `seek` 是立即生效的, 因此即可以在停止状态下调整位置, 也可以在播放状态下调用 `seek` 来调整当前的位置.

* getStatus() -> Promise<{
  status: ['playing', 'paused', 'buffering']
  position: Integer,
  duration: Integer,
}>
  - 参数
  - 返回值
    - status: 表明当前所处的状态. 其中 'buffering' 也是暂停的一种状态, 表示正在缓冲
    - position: 调用时刻播放的位置, 单位: ms
    - duration: 音频总长度, 单位: ms. 对于流媒体该值可能并不准确

* onPlay = (position: Integer)
  - 参数
    - position: 当前启动播放的位置, 单位: ms
  
  每次播放状态由 *停止* 切换至 *进行中* 时回调. 如果当前正处于 *进行中* 时, 再次调用 `play` 则不会触发回调.

* onPause = (position: Integer)
  - 参数
    - position: 当前停止播放的位置, 单位: ms
  
  每次播放状态由 *进行中* 切换至 *停止* 时回调. 如果当前正处于 *停止* 时, 再次调用 `pause` 则不会触发回调.

* onUpdate = (position: Integer)
  - 参数
    - position: 当前播放的位置, 单位: ms
  
  播放过程中会被频繁回调. 

* onSeek = (prevPosition: Integer, newPosition: Integer)
  - 参数
    - prevPosition: 调整前的位置, 单位: ms
    - newPosition: 调整后的位置, 单位: ms

##### Record

* start({
  format: ['aac', 'mp3'],
  sampleRate: [8000, 44100, 96000], 
  sampleBit: [8, 16],
  channel: [1, 2],
}) -> Promise<bool>
  - 参数
    - format: 录音存储格式, 默认 'aac'
    - sampleRate: 采样率, 默认 44100
    - sampleBit: 采样位数, 默认 16
    - channel: 声道数, 默认 2
  - 返回值
    是否成功启动录音. 在一些机型上, 如果已经有一个设备占用麦克风, 这时录音就会失败

* stop() -> Promise<{
  filePath: String
}>
  - 返回值
    - filePath: 录音文件的路径

##### Video

  暂不支持.

### Location

* addListener(listener: Function<(desc: String, 
                                  latitude: Number, 
                                  longitude: Number,
                                  accuracy: Number)>) -> Promise<null>
  - 参数
    - listener: 当定位改变时回调. 
      - desc: 街区的文字描述
      - latitude: 经度
      - longitude: 纬度
      - accuracy: 精确度

  我们通过 [高德定位 SDK](https://lbs.amap.com/api) 提供 Location 能力.

* removeListener(listener: Function) -> Promise<null>
  - 参数
    - listener: 传入 `addListener` 时注册的函数

* getLocation() -> Promise<{
  desc: String, 
  latitude: Number, 
  longitude: Number,
  accuracy: Number
}>
  - 参数
    - desc: 街区的文字描述
    - latitude: 经度
    - longitude: 纬度
    - accuracy: 精确度

### Share

##### WeChat

* toFriend(
  title: String, 
  desc: String, 
  link: Url, 
  imgUrl: Url, 
  type: ['music', 'video', 'link'],
  dataUrl: Url, 
  onSuccess: Function<()>,
  onCancel: Function<()>
) 
  - 参数
    - title: 分享标题
    - desc: 分享描述
    - link: 分享链接
    - imgUrl: 分享图标
    - type: 分享类型, 默认为 link
    - dataUrl: 如果 `type` 是 'music' 或 'video', 则要提供数据链接, 默认为空
    - onSuccess: 用户确认分享后执行的回调函数
    - onCancel: 用户取消分享后执行的回调函数

* toMoments(
  title: String, 
  link: Url, 
  imgUrl: Url, 
  onSuccess: Function<()>,
  onCancel: Function<()>
) 
  - 参数
    - title: 分享标题
    - link: 分享链接
    - imgUrl: 分享图标
    - onSuccess: 用户确认分享后执行的回调函数
    - onCancel: 用户取消分享后执行的回调函数
  
# 附录

### 类型含义

| 类型 | 含义 |
| :-: | :- |
| Integer | 整数. 范围是 -9007199254740991(`Number.MIN_SAFE_INTEGER`) ~ 9007199254740991(`Number.MAX_SAFE_INTEGER`) |
| Number | 数字, 有可能是整数, 有可能是小数. 范围是 -1.79E+308 ~ 1.79E+308(`Number.MAX_VALUE`) |
| String | 代表常规字符串 |
| Url | 特定协议格式的字符串, 例如 'https://github.com/ViaLinks/yun-app' 以及文件协议 'file:///usr/bin/xxx' 等 |
| Object | JS 对象, 通常用于与 Native 传输数据或作为参数的集合 |
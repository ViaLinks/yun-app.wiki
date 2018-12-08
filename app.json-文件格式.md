```json
{
    "id": "必填项，包id, md5值，如：d41d8cd98f00b204e9800998ecf8427e", 
    "main":"必填项，入口页面id，默认值为main(注意，入口页面必须存在)",
    "backgroundColor": "选填项，app背景色，默认值为：#FFFFFF", 
    "statusBarColor": "选填项，app状态栏颜色，默认值为：#FFFFFF", 
    "pages": [
        {
            "id": "必填项，注册页面的id，如：main", 
            "doc": "选填项,页面的具体文件名，默认值为：view.html",
            "backgroundColor": "选填项，page背景色，默认值为：#FFFFFF", 
            "statusBarColor": "选填项，page状态栏颜色，默认值为：#FFFFFF", 
        }
    ]
}
```
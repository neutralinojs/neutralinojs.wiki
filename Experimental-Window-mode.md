Neutralinojs apps usually will be executed on browser. But electronjs creates a native window. Therefore we have added experimental native window mode for njs applications. 

## User can decide where to run apps

```js
{
    "appname" : "myapp",
    "appport" : "8080",
    "mode" : "desktop-window"
}
```

This config renders njs app in a native window using system browser controls. And njs app content will be rendered using gtk-webkit2 on Linux and MSHTML (IE10/11) on Windows.

### Example window

![](https://imgur.com/sR8ubSX.png)

- Experimental release : https://github.com/neutralinojs/neutralinojs/releases/tag/v1.0.7-alpha
- Give a try : https://github.com/neutralinojs/neutralinojs/blob/master/dist/dist.zip
- We have used this header file : https://github.com/zserge/webview

Neutralinojs apps usually will execute on browser. But electronjs creates a native window. Therefore we have added experimental native window mode for njs applications. 

## User can decide where to run apps

```js
{
    "appname" : "myapp",
    "appport" : "8080",
    "mode" : "desktop-window"
}
```

This renders app in a native window using system browser controls. And njs app will be rendered using gtk-webkit2 on Linux and MSHTML (IE10/11) on Windows.

Give a try : https://github.com/neutralinojs/neutralinojs/blob/master/dist/dist.zip
Used header file : https://github.com/zserge/webview

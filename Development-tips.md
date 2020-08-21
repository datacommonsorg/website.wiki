In Chrome DevTools:
Enable source maps
1. Click on the cogwheel (Settings):
1. Select: Enable JavaScript source maps
1. Select: Enable CSS source maps

To find source code:
1. Click on the Sources tab
1. Expand webpack:// > . > js
1. You should be able to see all the JS source files

To debug JS from VSCode:
```
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "chrome",
            "request": "launch",
            "name": "PLACES: Launch Chrome against localhost",
            "url": "http://localhost:8080/place?dcid=geoId/06",
            "webRoot": "${workspaceFolder}/dist",
            "sourceMaps": true,

            "sourceMapPathOverrides": {
                "webpack:///./*": "${workspaceRoot}/static/*"
            }
        }
    ]
}
```

Note: You might have to disable the new JS Debugger to get this to work (disable Debug > Javascript: Use Preview)
![image](https://user-images.githubusercontent.com/6052978/90917092-0dd74500-e397-11ea-9ce5-534235a0a1e4.png)
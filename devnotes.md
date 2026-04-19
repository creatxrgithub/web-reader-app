# trouble shoutting

## resolve error "CORS":

the easiest way is to use a unlimited unsafe web browser for dev


index.html
```
const { app, BrowserWindow } = require('electron');

function createWindow() {
  const win = new BrowserWindow({
    width: 1200,
    height: 800,
    webPreferences: {
      webSecurity: false,
      nodeIntegration: true,
      contextIsolation: false
    }
  });

  win.loadURL('http://localhost:8100');

  win.webContents.openDevTools();
}

app.whenReady().then(createWindow);
```

package.json
```
{
  "name": "dev_web_browser",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "electron ."
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "type": "commonjs",
  "devDependencies": {
    "electron": "^41.1.1"
  }
}
```

### resolve error "CORS" with proxy

```

//繞過 cors 錯誤，使用代理
//doGet('https://cors-anywhere.herokuapp.com/https://www.example.com/')

// 如何修復這個 403 錯誤？
// 如果你想繼續在瀏覽器測試，請執行以下步驟：
//
// 在瀏覽器中直接打開：https://cors-anywhere.herokuapp.com/corsdemo
//
// 點擊頁面中間的按鈕："Request temporary access to the demo server"。
//
// 看到 "Access granted" 後，回到你的 Ionic 頁面重新整理，你的 doGet 應該就能拿到數據了。
```

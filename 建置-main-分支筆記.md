> 注意: `adev` 網站無法在 Windows 環境建置，一定要在 macOS/Linux 環境下才能建置成功，所以不能把整個 Repo 都掛進去。

> 我主要的開發環境為 Windows，所以我直接跑在 Linux container 中，然後從 Windows 測試。

```ps1
docker run -it --rm --name=adev -w /usr/src/app -p 4200:4200 node:18.18.2-buster bash
```

```sh
git clone https://github.com/doggy8088/angular.git --depth=1 -b 17.2.x-zh-Hant
cd angular
yarn
```

安裝一下各種必要套件

```sh
apt update
apt install -y vim libnss3 libdrm2 libxkbcommon0 libxss1 libappindicator1 libindicator7 libgtk2.0-0 libnss3 libasound2 lsb-release xdg-utils libxpm4 libatk1.0-0 libatk-bridge2.0-0 libcairo2 libcups2 libgbm1 libpango-1.0-0 libpangocairo-1.0-0 libx11-6 libxcb1 libxcomposite1 libxcursor1 libxdamage1 libxext6 libxfixes3 libxi6 libxrandr2 libxrender1 libxtst6 fonts-liberation
```

修改容器中 `/usr/src/app/angular/adev/BUILD.bazel` 的內容，然後加入 `"--host=0.0.0.0",` 設定到 `name = "serve"` 的 `args` 參數中： 

```bazel
architect(
    name = "serve",
    args = [
        "angular-dev:serve",
        "--poll=1000",
        "--live-reload",
        "--watch",
        "--host=0.0.0.0",
    ],
    ...
```

啟動開發伺服器，這樣才可以從容器外連到容器內的開發伺服器。

```sh
yarn docs
```

從本機瀏覽網頁：<http://localhost:4200>

## 建置文件網站

```sh
yarn docs:build
```

## 複製產出檔案出來

```ps1
npm i -g lite-server

docker cp adev:/usr/src/app/angular/dist/bin/adev/build/browser g:\Projects\adev_output

cd g:\Projects\adev_output
lite-server
```

## 其他注意事項

翻譯的文件中有以下幾個自訂的 Markdown 標籤，前三個可以跳過不翻譯：

```txt
docs-code
docs-code-multifile
docs-video

docs-callout
docs-card
docs-card-container
docs-decorative-header
docs-pill
docs-pill-row
docs-step
docs-workflow
```

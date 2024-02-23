> 注意: `adev` 網站無法在 Windows 環境建置，一定要在 macOS/Linux 環境下才能建置成功，所以不能把整個 Repo 都掛進去。

> 我主要的開發環境為 Windows，所以我直接跑在 Linux container 中，然後從 Windows 測試。

## 先建立開發環境所需的 Image

```ps1
docker run -it --name=adev -w /usr/src/app -p 4200:4200 node:18.18.2-buster bash
```

```sh
git clone https://github.com/doggy8088/angular.git --depth=1 -b 17.2.x-zh-Hant
cd angular
yarn
exit
```

```ps1
docker commit adev angular:adev
docker rm adev
```

> 已建立 `angular:adev` 容器映像

## 準備開發環境

```ps1
cd g:\Projects
git clone https://github.com/doggy8088/angular.git --depth=1 -b 17.2.x-zh-Hant

code g:\Projects\angular\adev\src\content
```

> 主要內容: `g:\Projects\angular\adev\src\content`

## 啟動文件網站的開發伺服器

```ps1
docker run -it --rm --name=adev -v "g:\Projects\angular\adev\src\content:/usr/src/app/angular/adev/src/content" -w /usr/src/app/angular -p 4200:4200 angular:adev bash
```

安裝一下 `vim` 編輯器

```sh
apt update
apt install -y vim
```

修改容器中 `/usr/src/app/angular/adev/BUILD.bazel` 的內容，然後加入 `"--host=0.0.0.0",` 設定到 `args` 參數中： 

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
    chdir = package_name(),
    data = APPLICATION_DEPS + [
        ":application_files_bin",
    ],
)
```

啟動開發伺服器，這樣才可以從容器外連到容器內的開發伺服器。

```sh
yarn docs
```

## 建置文件網站

```ps1
docker run -it --rm --name=adev -v "g:\Projects\angular\adev\src\content:/usr/src/app/angular/adev/src/content" -w /usr/src/app/angular -p 4200:4200 angular:adev bash
```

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

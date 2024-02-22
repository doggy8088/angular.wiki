> 注意: `adev` 網站無法在 Windows 環境建置，一定要在 macOS/Linux 環境下才能建置成功，所以不能把整個 Repo 都掛進去。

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
docker commit adev angular:ade
docker rm adev
```

```ps1
cd g:\Projects
git clone https://github.com/doggy8088/angular.git --depth=1 -b 17.2.x-zh-Hant

code g:\Projects\angular\adev\src\content

docker run -it --rm --name=adev -v "g:\Projects\angular\adev\src\content:/usr/src/app/angular/adev/src/content" -w /usr/src/app/angular -p 4200:4200 angular:ade bash
```

```sh
yarn docs:build
```

主要內容: `g:\Projects\angular\adev\src\content`

複製產出檔案出來

```sh
docker cp adev:/usr/src/app/angular/dist/bin/adev/build/browser g:\Projects\adev_output
cd g:\Projects\adev_output

npm i -g lite-server

lite-server
```

產出網站: `g:\Projects\angular\dist\bin\adev\build\browser`

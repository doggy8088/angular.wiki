```ps1
cd g:\Projects
git clone https://github.com/doggy8088/angular.git --depth=1 -b 17.2.x-zh-Hant
cd angular
```

```ps1
docker run -it --rm -p 4300:4300 -v "$(PWD):/usr/src/app/angular" -w /usr/src/app -p 4200:4200 node:18.18.2-buster bash
```

```ps1
cd /usr/src/app/angular
yarn
```

```ps1
yarn docs:build
```

主要內容: `g:\Projects\angular\adev\src\content`

產出網站: `g:\Projects\angular\dist\bin\adev\build\browser`

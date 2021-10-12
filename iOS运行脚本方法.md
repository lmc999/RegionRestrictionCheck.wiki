+ 从APP Store安装[ish](https://apps.apple.com/au/app/ish-shell/id1436902243) ,这个app模拟了x86的alpine Linux

+ 下载alpine linux的mini root filesystem，注意不能用默认的3.14版本，默认版本阉割了apk，需要用3.13版本. [下载地址](https://dl-cdn.alpinelinux.org/alpine/v3.13/releases/x86/alpine-minirootfs-3.13.6-x86.tar.gz)

+ 把文件下载到iOS系统自带的file app，在ish上点右下角设置，点filesystems，点右上角import，选择下载的tar.gz包，app会自动重启。

   如不自动重启，可点选'Boot From This Filesystem'

+ ish重启后运行以下命令安装依赖:
````bash
apk add curl bash gawk python3
````

+ 执行脚本运行命令
````bash
curl -L -s -o ./check.sh https://git.io/JRw8R && chmod +x ./check.sh && bash ./check.sh
````
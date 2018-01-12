# Minio Client

## 安装

Windows：[https://dl.minio.io/client/mc/release/windows-amd64/mc.exe](https://dl.minio.io/client/mc/release/windows-amd64/mc.exe)

装好后测试一下：
```
mc.exe --help
```

## 设置
```
mc config host add minio http://minio.test.tron-m.com <YOUR-ACCESS-KEY> <YOUR-SECRET-KEY> S3v4
```
命令含义：mc config host add `<ALIAS>` `<YOUR-S3-ENDPOINT>` `<YOUR-ACCESS-KEY>` `<YOUR-SECRET-KEY>` `<API-SIGNATURE>`

## 上传文件到Minio

mc cp —recursive [你本地的文件路径] minio/www/[minio对应的文件路径]
比如你要上传当前目录下的dist文件夹到minio的www/aa/bb下，则命令为
mc cp —recursive ./dist/ minio/www/aa/bb/   # 文件路径后面带/，说明是上传文件夹
注：上传之前请确保你上传的文件是最新打包出来的代码

## 更多

请看https://docs.minio.io/docs/minio-client-complete-guide
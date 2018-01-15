Minio客户端工可以被使用作为上传内容到Minio服务器或者Amazon对象存储的工具。

## 安装

### Windows

下载地址：[https://dl.minio.io/client/mc/release/windows-amd64/mc.exe](https://dl.minio.io/client/mc/release/windows-amd64/mc.exe)

### Mac: 

使用[Homebrew](http://brew.sh/)安装

```bash
brew install minio/stable/mc
```

装好后测试一下：
```bash
mc.exe --help
```

## 设置

设置新对象存储云端实例的命令语法：

```bash
mc config host add <ALIAS> <YOUR-S3-ENDPOINT> <YOUR-ACCESS-KEY> <YOUR-SECRET-KEY> <API-SIGNATURE>
```

例如，添加一个新的minio服务。

```bash
mc config host add minio http://192.168.1.51 BKIKJAA5BMMU2RHO6IBB V7f1CwQqAcwo80UEIJEjc5gVQUSSx5ohQ9GSrr12 S3v4
```
#### 获取minio的ACCESS-KEY和SECRET-KEY
1. 登录部署了minio的机器
2. 查看minio配置文件
```bash
cat /data/minio/config/config.json
```
3. 输出的json->credential字段下的accessKey和secretKey

## 上传

上传文件夹，这里使用到了Minio命令行中最常用的`cp`命令。

mc cp —recursive [你本地的文件路径] minio/www/[minio对应的文件路径]

比如你要上传当前目录下的dist文件夹到minio的www/aa/bb下，
则命令为：

```bash
# 文件路径后面带/，说明是上传文件夹
mc cp —recursive ./dist/ minio/www/aa/bb/
```

注：上传之前请确保你上传的文件是最新打包出来的代码

## 更多

请看[Minio Doc](https://docs.minio.io/docs/minio-client-complete-guide)

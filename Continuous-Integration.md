创睦使用jenkins作为持续集成的工具

## 控制台界面
[http://ci.tron-m.com:8080](http://ci.tron-m.com:8080)

## 配置相关

### GitHub配置

#### sercret text

注：此处需要一个对项目有写权限的账户

> 进入github --> setting --> Personal Access Token --> Generate new token

![img](http://upload-images.jianshu.io/upload_images/2518611-6c844d8a6bb58800.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![img](http://upload-images.jianshu.io/upload_images/436630-943711ff2a74919d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

自己先保存此`token`，如果丢失，之后再也无法找到这个`token`。

#### GitHub webhooks 设置

> 进入GitHub上指定的项目 --> setting --> WebHooks&Services --> add webhook --> 输入刚刚部署jenkins的服务器的IP

![img](http://upload-images.jianshu.io/upload_images/436630-1dbb649d8ae063b3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### jenkins的GitHub配置

#### 配置GitHub Plugin

> 系统管理 --> 系统设置 --> GitHub --> Add GitHub Sever

如下图所示

![img](http://upload-images.jianshu.io/upload_images/2518611-df2c88b65c841fa6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

API URL 输入 `https://api.github.com`，Credentials点击Add添加，Kind选择Secret Text,具体如下图所示。

![img](http://upload-images.jianshu.io/upload_images/2518611-547c6e295e263296.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

设置完成后，点击`TestConnection`,提示`Credentials
 verified for user UUserName, rate limit: xxx`,则表明有效。

#### 创建一个freestyle任务

\- General 设置
填写GitHub project URL, 也就是你的项目主页
eg. `https://github.com/your_name/your_repo_name`

![img](http://upload-images.jianshu.io/upload_images/2518611-7c250beb46759edf.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

\- 配置源码管理

![img](http://upload-images.jianshu.io/upload_images/2518611-9d7836236cbf989b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

1. 填写项目的git地址, eg. `https://github.com/your_name/your_repo_name.git`
2. 添加github用户和密码
3. 选择githubweb源码库浏览器，并填上你的项目URL，这样每次构建都会生成对应的changes，可直接链到github上看变更详情

\- 构建触发器，构建环境

![img](http://upload-images.jianshu.io/upload_images/2518611-9906f0e72e95a468.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

\- 构建

![img](http://upload-images.jianshu.io/upload_images/2518611-a84115bff915a637.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

\- 构建后操作

![img](http://upload-images.jianshu.io/upload_images/2518611-e8678da6c93bc25c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

最后点击保存即可

### Bitbucket配置

### 安全权限

### NodeJS环境

### Docker

### MC-Upload工具

## 参考

> [Jenkins+Github持续集成](http://www.jianshu.com/p/b2ed4d23a3a9)
> [Jenkins入门总结](http://www.cnblogs.com/itech/archive/2011/11/23/2260009.html)
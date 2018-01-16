创睦使用jenkins作为持续集成的工具

## 控制台界面
[http://ci.tron-m.com:8080](http://ci.tron-m.com:8080)

## 配置相关

### Jenkins+Github持续集成环境

1. GitHub配置

#### sercret text

注：此处需要一个对项目有写权限的账户

> 进入github --> setting --> Personal Access Token --> Generate new token

自己先保存此`token`，如果丢失，之后再也无法找到这个`token`。

#### GitHub webhooks 设置

> 进入GitHub上指定的项目 --> setting --> WebHooks&Services --> add webhook --> 输入刚刚部署jenkins的服务器的IP

2.jenkins的GitHub配置

#### 安装GitHub Plugin

> 系统管理-->插件管理-->可选插件

直接安装Github Plugin, jenkins会自动帮你解决其他插件的依赖，直接安装该插件Jenkins会自动帮你安装plain-credentials 、[Git](http://lib.csdn.net/base/git) 、 credentials 、 github-api

#### 配置GitHub Plugin

> 系统管理 --> 系统设置 --> GitHub --> Add GitHub Sever

如下图所示

API URL 输入 `https://api.github.com`，Credentials点击Add添加，Kind选择Secret Text,具体如下图所示。

设置完成后，点击`TestConnection`,提示`Credentials
 verified for user UUserName, rate limit: xxx`,则表明有效。

#### 创建一个freestyle任务

\- General 设置
填写GitHub project URL, 也就是你的项目主页
eg. `https://github.com/your_name/your_repo_name`

\- 配置源码管理

1. 填写项目的git地址, eg. `https://github.com/your_name/your_repo_name.git`
2. 添加github用户和密码
3. 选择githubweb源码库浏览器，并填上你的项目URL，这样每次构建都会生成对应的changes，可直接链到github上看变更详情

\- 构建触发器，构建环境

\- 构建

\- 构建后操作

最后点击保存即可

### Jenkins+Bitbucket持续集成环境

### 安全权限

### NodeJS环境

### Docker

### MC-Upload工具

## 参考

> [Jenkins+Github持续集成](http://www.jianshu.com/p/b2ed4d23a3a9)
> [Jenkins入门总结](http://www.cnblogs.com/itech/archive/2011/11/23/2260009.html)
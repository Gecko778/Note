# Xiaozhi server 技术博客

## 在docker创建 mysql 容器，并且进入mysql建数据表

```bash
# 1. 创建容器
docker run --name xiaozhi-esp32-server-db -e MYSQL_ROOT_PASSWORD=123456 -p 3306:3306 -e MYSQL_DATABASE=xiaozhi_esp32_server -e MYSQL_INITDB_ARGS="--character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci" -e TZ=Asia/Shanghai -d mysql:latest

# 2. 执行容器
docker exec -it xiaozhi-esp32-server-db bash

# 3. 在容器里进入mysql
mysql -u root -p
```

```mysql
# 4. 在mysql里执行建表命令
CREATE DATABASE xiaozhi_esp32_server CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

# 5. 进入/使用数据库
USE xiaozhi_esp32_server;

# 6. 查看数据表
show tables;

# 7. 删除数据库
Drop database xiaozhi_esp32_server;
```



## Manager-mobie 为什么每次都会出现登录没有页面，并且各种错误频发？

```bash
14:05:00.934 获取智能体列表失败: ‍[⁠Error⁠]‍ {message: "[请求错误]：未登录"} at src/pages/index/index.vue:70
14:05:00.963 [Vue warn]: Unhandled error during execution of render function \n at <View>\nat <View>\nat <View>\nat <View>\nat <WdConfigProvider>\nat <Default>\nat <Index>\nat <AsyncComponentWrapper>\nat <PageBody>\nat <Page>\nat <Anonymous>\nat <KeepAlive>\nat <RouterView>\nat <Layout>\nat <App>
14:05:00.968 ‍[⁠TypeError⁠]‍ {message: "Cannot read properties of undefined (reading 'enableMobileRegister')"}
14:05:00.973 [Vue warn]: Unhandled error during execution of mounted hook \n at <Index>\nat <AsyncComponentWrapper>\nat <PageBody>\nat <Page>\nat <Anonymous>\nat <KeepAlive>\nat <RouterView>\nat <Layout>\nat <App>
14:05:00.977 ‍[⁠TypeError⁠]‍ {message: "Cannot read properties of undefined (reading 'name')"}
```

不用在`env/.env.development`里面继续添加与`.env`重复的配置



## jre 证书注册信息

```bash
(base) ➜  Desktop keytool -genkey -alias testalias -keyalg RSA -keysize 2048 -validity 36500 -keystore test.keystore
Enter keystore password: 123456
Enter the distinguished name. Provide a single dot (.) to leave a sub-component empty or press ENTER to use the default value in braces.
What is your first and last name?
  [Unknown]:  q j
What is the name of your organizational unit?
  [Unknown]:  Software development department
What is the name of your organization?
  [Unknown]:  Suzhou Aiyisheng Automation Technology Co., Ltd.
What is the name of your City or Locality?
  [Unknown]:  Suzhou
What is the name of your State or Province?
  [Unknown]:  Jiangsu
What is the two-letter country code for this unit?
  [Unknown]:  CN
Is CN=q j, OU=Software development department, O="Suzhou Aiyisheng Automation Technology Co., Ltd.", L=Suzhou, ST=Jiangsu, C=CN correct?
  [no]:  y

Generating 2,048 bit RSA key pair and self-signed certificate (SHA384withRSA) with a validity of 36,500 days
	for: CN=q j, OU=Software development department, O="Suzhou Aiyisheng Automation Technology Co., Ltd.", L=Suzhou, ST=Jiangsu, C=CN
```

```bash
(base) ➜  Desktop keytool -list -v -keystore test.keystore
Enter keystore password:
Keystore type: PKCS12
Keystore provider: SUN

Your keystore contains 1 entry

Alias name: testalias
Creation date: Feb 5, 2026
Entry type: PrivateKeyEntry
Certificate chain length: 1
Certificate[1]:
Owner: CN=q j, OU=Software development department, O="Suzhou Aiyisheng Automation Technology Co., Ltd.", L=Suzhou, ST=Jiangsu, C=CN
Issuer: CN=q j, OU=Software development department, O="Suzhou Aiyisheng Automation Technology Co., Ltd.", L=Suzhou, ST=Jiangsu, C=CN
Serial number: 18df859e178d3e22
Valid from: Thu Feb 05 10:08:12 CST 2026 until: Sat Jan 12 10:08:12 CST 2126
Certificate fingerprints:
	 SHA1: 61:21:16:4E:55:AE:B2:2E:D6:46:0A:A5:48:DE:48:AB:BC:FE:DE:37
	 SHA256: D8:BA:92:52:99:F2:87:7B:A3:94:11:3F:C0:C2:10:4F:EE:5E:1B:75:E6:34:79:8F:4D:4E:D0:F4:DE:14:2A:AA
Signature algorithm name: SHA384withRSA
Subject Public Key Algorithm: 2048-bit RSA key
Version: 3

Extensions:

#1: ObjectId: 2.5.29.14 Criticality=false
SubjectKeyIdentifier [
KeyIdentifier [
0000: 60 73 2A 22 10 92 38 4F   F4 04 DF 35 61 2F E2 4E  `s*"..8O...5a/.N
0010: DC FD 80 EA                                        ....
]
]



*******************************************
*******************************************
```



# Error

## Error 1 manager-mobile在通过6位数验证码连接时报错

```bash
09:20:59.652 绑定设备失败: ‍[⁠Error⁠]‍ {message: "请求错误[10062]：Activation code error"} at src/pages/device/index.vue:166
```

1. **Web 端绑定成功** -> 说明服务端核心逻辑、Redis、设备激活流程都 OK。
2. **Mobile 端绑定失败** -> 问题出在 Mobile 客户端。
3. **[agentId](vscode-file://vscode-app/private/var/folders/pk/r56fgn8s3fs572l_7cvy22sm0000gn/T/AppTranslocation/676BBFE6-4826-4E03-B767-523A735E8EAC/d/Visual Studio Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) 正常** -> 不是智能体 ID 的问题。
4. **错误码 `10062`** -> 服务端明确表示“激活码错误”。



### 1.1 修改MAC地址导致的“服务器错误”

```bash
127.0.0.1:6379> KEYS "ota:activation:code:*"
1) "ota:activation:code:457869"

127.0.0.1:6379> GET "ota:activation:code:457869"
"\"80:b5:4e:d8:49:d8\""
```

Gemini 怀疑是MAC地址的引号所导致的问题，于是将MAC地址修改成没有多余符号的版本

```bash
127.0.0.1:6379> SET "ota:activation:code:457869" "80:b5:4e:d8:49:d8"
```

修改后，web端显示“服务器内部异常”；并且硬件重新初始化后，再次连接到我的ota端口时，验证码依旧是457869；但是同事的ota地址使用和连接正常，验证码也是不同的6位数，并且可以正常连接。

在我<u>将 MAC 地址修改为原来的模样</u>时，web端连接恢复正常

```bash
127.0.0.1:6379> SET "ota:activation:code:457869" "\"80:b5:4e:d8:49:d8\""
```



### 1.2 手机端成功连接 2026.3.2

受到manager-mobile的`README.md`启发

记得在一开始运行manager-mobie的时候，就让我配置`.env.development`

示例（`env/.env.development`）：
```env
VITE_APP_TITLE=小智
VITE_FALLBACK_LOCALE=zh-Hans
VITE_UNI_APPID=
VITE_WX_APPID=

VITE_SERVER_BASEURL=http://localhost:8080

VITE_DELETE_CONSOLE=false
VITE_SHOW_SOURCEMAP=false
VITE_LOGIN_URL=/pages/login/index
```

#### 定位+分析

由于Web端能够成功接收验证码并绑定设备，而且在后台可以查看到验证码的具体信息。并且整篇阅读了整体代码的框架： Java后端作为服务端于用户的增商改查核设备管理， Python的代码用于服务端的语音处理和人工智能响应。Java和Python在一起的话就是整个后台的功能，然后Web和mobile端只是一个前端的数据处理；所以如果Web端能够成功连接设备，那就不是后台的问题，应该是后台的验证码没有成功，通过本地端口号传输到前端的数据库里面。又或者说整个后台都是在本地跑的，东西也都存在本地的数据库和redis后台，那就是Mobile端没有连接到本地后台。



#### **解决**

这里注意到`README.md`文档里面给的example的`VITE_SERVER_BASEURL`是<u>本地端口</u>，再加上之前GPT一直让我修改`.env`文件里面的`VITE_SERVER_BASEURL`的值为<u>本地端口</u>。于是就把`.env.development`里面的`VITE_SERVER_BASEURL`修改为<u>本地端口</u>。同时在`manager-mobile`文件夹下面运行`pnpm dev:h5`进行更新环境变量，在http://localhost:9000/端启动。但这里要注意，之前注册的mobile端账号登录不了，得用web端账号。

成功代码（`env/.env.development`）:

```bash
NODE_ENV= 'development'
VITE_DELETE_CONSOLE=false
VITE_SHOW_SOURCEMAP=true

# 开发时用相对路径，走 Vite 代理 → 本地 Java 后端 (127.0.0.1:8002)
VITE_SERVER_BASEURL= 'http://localhost:8002/xiaozhi'
# VITE_SERVER_BASEURL= '/xiaozhi'
VITE_APP_PROXY=true
```



#### 改进 - DONE

接下来还需要做Mobile端的**设备解绑功能**和**聊天历史记录**。另外把修改模型配置的代码全部返回注释

`manager-mobile/src/pages/agent/edit.vue`

恢复注释

​	line 447-451	

​	line 467-484

​	line 503-507

​	line 510-572

mobile端智谱AI的API如何配置？





### 1.4 解绑功能+手机端登录验证码显示 2026.3.3

解绑功能本来就有，设计成左划显示“删除”按钮

http://localhost:9000/ 端可以显示验证码，并且可以成功登录；但是安卓手机app端还是显示不了验证码，并且在点击时还是返回“SM2公钥未配置，请联系管理员”。

#### 解决

[getEnvBaseUrl()](vscode-file://vscode-app/private/var/folders/pk/r56fgn8s3fs572l_7cvy22sm0000gn/T/AppTranslocation/676BBFE6-4826-4E03-B767-523A735E8EAC/d/Visual Studio Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) 里已经有 [getServerBaseUrlOverride()](vscode-file://vscode-app/private/var/folders/pk/r56fgn8s3fs572l_7cvy22sm0000gn/T/AppTranslocation/676BBFE6-4826-4E03-B767-523A735E8EAC/d/Visual Studio Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) 的优先逻辑，但**用户首次打开 App 还没配置过**。需要让 App 端在没有 override 时，自动用 [.env](vscode-file://vscode-app/private/var/folders/pk/r56fgn8s3fs572l_7cvy22sm0000gn/T/AppTranslocation/676BBFE6-4826-4E03-B767-523A735E8EAC/d/Visual Studio Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) 里的绝对地址（公网地址），而不是 [.env.development](vscode-file://vscode-app/private/var/folders/pk/r56fgn8s3fs572l_7cvy22sm0000gn/T/AppTranslocation/676BBFE6-4826-4E03-B767-523A735E8EAC/d/Visual Studio Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) 里的 `/xiaozhi`。

详细见VScode的GPT记录。

#### 改进

内测账号



### 1.5 再次启动app端，又没有验证码 2026.3.6

虽然知道这跟Web端的配置没什么关系，但还是尝试修改Web端的ota和websocket地址; 改了之后还是没用。

但是忽然注意到.`env.development`里面的`VITE_APP_FALLBACK_BASEURL`的端口号还是`http://192.168.1.72`(现在的websocket端口号是`ws://192.168.1.72:8000/xiaozhi/v1/`)，尝试改成现在的22，成功了。

现在有一个很尴尬的问题就是每次xiaozhi-server后台启动的时候，wesocket和视觉分析接口的端口都会变，比如现在的接口号是http://192.168.1.72:8003/mcp/vision/explain和ws://192.168.1.72:8000/xiaozhi/v1/，上次后台启动是192.168.1.22，这次是.72，每次都会变。这也就意味着.env.development里面的VITE_APP_FALLBACK_BASEURL= 'http://192.168.1.72:8002/xiaozhi'每次也都得变，为了避免这样的麻烦，将VITE_APP_FALLBACK_BASEURL的端口号变为可变的，跟随Websocket接口的22或者72变动

#### 解决

利用构建时自动检测的本机局域网 IP 拼接出绝对地址

#### 改进 - Done

manager-mobile端修改

1. 整体ui设计，主题色调从蓝色变为金黄色，预示着财务和金钱的意思。
2. 在系统设置页面添加`退出登录`功能和按钮
3. 修改/删除`关于我们`
4. 去除`设备配置`页面
5. 注册
   1. 如果用已经注册过的手机号继续注册，没有“此电话号已被注册”的提示
   2. 新手机号注册，验证码收不到



### 1.6 Java后端报错

2026-03-06 15:14:07.807 [http-nio-8002-exec-9] ERROR xiaozhi.modules.sms.service.imp.ALiYunSmsService - Please set up the credentials correctly. If you are setting them through environment variables, please ensure that ALIBABA_CLOUD_ACCESS_KEY_ID and ALIBABA_CLOUD_ACCESS_KEY_SECRET are set correctly. See https://help.aliyun.com/zh/sdk/developer-reference/configure-the-alibaba-cloud-accesskey-environment-variable-on-linux-macos-and-windows-systems for more details.

手机端和web端都没法发送验证码。Java后台Error

阿里云配置问题

#### 分析

在 manager-web 的后台管理页面中配置短信参数。从 [202505182234.sql:12](vscode-file://vscode-app/private/var/folders/pk/r56fgn8s3fs572l_7cvy22sm0000gn/T/AppTranslocation/E7A71535-F9F5-4167-B6E7-2612C5379F2F/d/Visual Studio Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) 可以看到这些参数存在 `sys_params` 表中，默认值都是空字符串 `''`。

```sql
(610, 'aliyun.sms.access_key_id', '', 'string', 1, '阿里云平台access_key', NULL, NULL, NULL, NULL),
(611, 'aliyun.sms.access_key_secret', '', 'string', 1, '阿里云平台access_key_secret', NULL, NULL, NULL, NULL),
(612, 'aliyun.sms.sign_name', '', 'string', 1, '阿里云短信签名', NULL, NULL, NULL, NULL),
(613, 'aliyun.sms.sms_code_template_code', '', 'string', 1, '阿里云短信模板', NULL, NULL, NULL, NULL);
```

#### 解决

**配置方式**：登录 manager-web 后台（需要翻页，在第3页） → 系统管理 → 参数管理 → 找到上述参数 → 填入对应值。

| 参数 key                            | 说明                        | 在哪获取                                                     |
| ----------------------------------- | --------------------------- | ------------------------------------------------------------ |
| `aliyun.sms.access_key_id`          | 阿里云 AccessKey ID         | [阿里云控制台](vscode-file://vscode-app/private/var/folders/pk/r56fgn8s3fs572l_7cvy22sm0000gn/T/AppTranslocation/E7A71535-F9F5-4167-B6E7-2612C5379F2F/d/Visual Studio Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) |
| `aliyun.sms.access_key_secret`      | 阿里云 AccessKey Secret     | 同上                                                         |
| `aliyun.sms.sign_name`              | 短信签名（如"小新"）        | [短信服务控制台 → 签名管理](vscode-file://vscode-app/private/var/folders/pk/r56fgn8s3fs572l_7cvy22sm0000gn/T/AppTranslocation/E7A71535-F9F5-4167-B6E7-2612C5379F2F/d/Visual Studio Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) |
| `aliyun.sms.sms_code_template_code` | 短信模板 Code（如 SMS_xxx） | [短信服务控制台 → 模板管理](vscode-file://vscode-app/private/var/folders/pk/r56fgn8s3fs572l_7cvy22sm0000gn/T/AppTranslocation/E7A71535-F9F5-4167-B6E7-2612C5379F2F/d/Visual Studio Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) |



**accessKeyId**: LTAI5tJVnj3yMFdVFuqF4MdZ 

**accessKeySecret**: Wd3sKm4ENqpMhuBGehzvAIZjf28ol6

**template_code**: SMS_332760496



#### 改进

全部填好后，java后端没有报错，显示“验证码发送成功”，但是还是收不到信息





### 1.7 用户角度的连接设备

#### 分析

现在作为开发端，如果想连接设备我们需要

1. 去web端配置websocket地址和ota地址
2. 配置连接OTA地址
3. 设备连接网络
4. 然后在app端用6位数验证码连接

OTA地址只有在xiaozhi-server后端运行后才能看到，用户不可能运行xiaozhi-server后端来连接设备。所以该怎么解决用户连接设备的OTA问题？客户不需要懂这些接口，最多连接网络。然后用6位数验证码连接。

如果把后端放到服务器上跑的话，是不是ota地址都是不会变的？所以帮我整理一下逻辑：后端部署到服务器搭建之后ota地址会不会变更？如果不变更的话，那新用户拿到新设备的时候该怎么配置ota和网络？我注意到mobile端的“配网”页面里面有wifi网络的配置选项，但是点击之后没有相应。

所以说只要把用户端使用设备的ota地址链接和wifi连接解决就行。

#### 解决







#### 改进

logo：简约；传统；有企业管理方面的知识

登录验证码

服务器部署



### 1.8 手机APP端再次没有验证码 && mobile搜索不到wifi

#### 解决

必须与服务器在**<u>同一局域网wifi</u>**下，才能看到验证码

**⚠️ 但是H5模式（浏览器）下这个功能无法工作！** 因为浏览器不允许直接请求 `192.168.4.1`（跨域+非HTTPS）。这个功能只有在**App端**（打包成原生App后）才能正常运行。

#### app wifi测试注意点

只能在app端（H5浏览器无法工作）在<u>**同一台设备**</u>下**跑程序**、**连接小鑫热点**、**进入app配网页面进行配网**

#### 改进

这个问题的逻辑是什么？为什么只能在同一个局域网下面才能收到验证码？

如果app准备上线，后端跑在云服务器上，这个时候该怎么解决“只有在同一局域网里面才能收到验证码”这个问题？



### 1.9 APP端使用说明

1. 应用商店：手机下载app
2. 打开app：注册登录
3. 小新硬件：先后按3、4（两长一边、先外后里）进入`配网模式`
4. 手机：进入到手机`设置`->`wifi模块`，连接名为“小鑫”的热点
5. 然后再打开app，进入底部`配网页面`，点击wifi网络来让小鑫连接wifi

#### 改进

1. 在连接名为“小鑫”的热点之后，连接页面应该提示用户进入app端的`配网页面`进行连接
2. ota怎么配置？
3. 每次xiaozhi-server后端重启之后，ota和websocket端口号都会发生变化，从而每次web端的ota, websocket配置也需要调整，怎样自动进行调整来避免每次后端启动都需要手动修改web端的ota和websocket参数



### 2.0 wifi连接无响应 或者 不知道有没

手机热点源头显示没有设备连接

```bash
10:10:00.029 开始WiFi配网:,  OPPO Reno13 8ED8 at pages/device-config/components/wifi-config.vue:66
10:10:03.453 WiFi配网响应:,  [Object] {"data":{"success":true},"statusCode":200,"header":{"Content-Length":"16","Content-Type":"a...} at pages/device-config/components/wifi-config.vue:82
```

尝试少输一位密码，返回false

```bash
10:13:51.693 开始WiFi配网:,  OPPO Reno13 8ED8 at pages/device-config/components/wifi-config.vue:66
10:13:55.896 WiFi配网响应:,  [Object] {"data":{"success":false,"error":"Failed to connect to the Access Point"},"statusCode":200,...} at pages/device-config/components/wifi-config.vue:82
```

#### 分析

有可能需要wifi和ota都配置成功才会有反应



#### 改进

从用户的角度怎么来配置ota？

##### 方案A：预烧录OTA地址（推荐 ⭐）

在你发货/给客户设备之前，把固件里的默认OTA地址改成你的服务器地址。这样客户拿到设备后：

1. 设备进入配网模式 → 手机连热点 → App配WiFi → 完成
2. **完全不需要知道OTA是什么**

##### 方案B：App配网时自动填写OTA地址

在 App 的配网页面增加一个功能：**自动把你服务器的OTA地址一起发送给设备**，用户根本不需要手动输入。可以在 [wifi-config.vue](vscode-file://vscode-app/private/var/folders/pk/r56fgn8s3fs572l_7cvy22sm0000gn/T/AppTranslocation/2BC37BB3-7CAB-49D9-A578-62DF554958E0/d/Visual Studio Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) 的 `submitConfig` 里，除了发送 WiFi 信息，还发送 OTA 地址。

##### 方案C：扫码配网

生成一个包含 OTA地址 + WiFi信息的二维码，用户只需要扫一下就全部配好了。



方案A：后端地址不能变，如果后端重新启动，ota端口号变化，那用户的设备该怎么更新ota地址？

方案B：怎么传？通过短信？还是直接读取后端的ota地址直接配置到用户设备里面？

方案C：扫码的wifi配置还是需要自己填写密码，给我具体的方案规划。







### 2.1 OTA && Websocket

`http`: 请求-响应模式

​	浏览器 -> 请求-> 服务器

​	服务器 -> 响应-> 浏览器

`Websocket`: <u>**实时双向**</u>通信协议



为什么局域网IP每次都会变？

答：

- 在同一局域网（家里面的wifi）下面，连接不同设备时，设备需要一个**<u>IP地址</u>**才能在网络里通信。
- 由路由器来分配IP，其中有一个服务叫: **DHCP（Dynamic Host Configuration Protocol）**
- IP地址是临时租用的



192.168.x.x <u>**局域网IP**</u>

​	路由器分配一个局域网地址

云服务器拥有<u>**固定公网IP**</u>

- 不变
- 可以绑定域名
- 全球可访问



#### 疑问

1. 既然websocket这么好用，那http存在的意义是什么？

2. 什么是Java WebSocket server, 网络监听, Nginx；他们之间的数据传输又是什么样的？



一般部署两台服务器(之间用内网通信)，部署在同一家

​	后端大一点

​	前端



### 2.2 需不需后期远程升级/维护

下载的过程，；远程从后端下载文件，再传给用户

​	本地升级

​	线与线之间

​	本地蓝牙通讯

​	数据采到云端，从后端读数据



部署的时候，写固定ip地址，让路由器给我固定ip。





### 2.3 服务器开发

`ssh -i abc root@114.55.4.237` 进入服务器，密码123

`ssh -vv root@114.55.4.237`

`debug1: Trying private key: /Users/gecko/.ssh/id_rsa`

ssh-add /Users/gecko/abc



生成的`abc`还有`abc.pub`文件与`/Users/gecko/.ssh/id_rsa`有什么关系？为什么我需要使用`ssh-add /Users/gecko/abc`来添加？



把 key 放进 `.ssh` 并写 config

#### 移动 key

```
mv ~/abc ~/.ssh/
mv ~/abc.pub ~/.ssh/
```

#### 创建 config

```
~/.ssh/config
```

内容：

```
Host aliyun
    HostName 114.55.4.237
    User root
    IdentityFile ~/.ssh/abc
    IdentitiesOnly yes
```

之后：

```
ssh aliyun
```

无需 `-i`，也无需 `ssh-add`。



如果修改了代码

`bash deploy/deploy-to-server.sh`

`ssh root@114.55.4.237`

`cd /opt/xiaozhi-deploy`

`docker compose up -d`



```bash
#6 ERROR: process "/bin/sh -c apt-get update &&     apt-get install -y --no-install-recommends libopus0 ffmpeg locales &&     sed -i '/zh_CN.UTF-8/s/^# //g' /etc/locale.gen &&     locale-gen &&     apt-get clean &&     rm -rf /var/lib/apt/lists/*" did not complete successfully: exit code: 137
------
 > [2/6] RUN apt-get update &&     apt-get install -y --no-install-recommends libopus0 ffmpeg locales &&     sed -i '/zh_CN.UTF-8/s/^# //g' /etc/locale.gen &&     locale-gen &&     apt-get clean &&     rm -rf /var/lib/apt/lists/*:
2487.0 debconf: falling back to frontend: Readline
2487.0 debconf: unable to initialize frontend: Readline
2487.0 debconf: (Can't locate Term/ReadLine.pm in @INC (you may need to install the Term::ReadLine module) (@INC entries checked: /etc/perl /usr/local/lib/x86_64-linux-gnu/perl/5.40.1 /usr/local/share/perl/5.40.1 /usr/lib/x86_64-linux-gnu/perl5/5.40 /usr/share/perl5 /usr/lib/x86_64-linux-gnu/perl-base /usr/lib/x86_64-linux-gnu/perl/5.40 /usr/share/perl/5.40 /usr/local/lib/site_perl) at /usr/share/perl5/Debconf/FrontEnd/Readline.pm line 8, <STDIN> line 209.)
2487.0 debconf: falling back to frontend: Teletype
2487.0 debconf: unable to initialize frontend: Teletype
2487.0 debconf: (This frontend requires a controlling tty.)
2487.0 debconf: falling back to frontend: Noninteractive
2490.3 Preconfiguring packages ...
2498.9 Fetched 140 MB in 35min 1s (66.7 kB/s)
2505.6 Killed
------
Dockerfile-server-base:6
--------------------
   5 |     # 安装系统依赖
   6 | >>> RUN apt-get update && \
   7 | >>>     apt-get install -y --no-install-recommends libopus0 ffmpeg locales && \
   8 | >>>     sed -i '/zh_CN.UTF-8/s/^# //g' /etc/locale.gen && \
   9 | >>>     locale-gen && \
  10 | >>>     apt-get clean && \
  11 | >>>     rm -rf /var/lib/apt/lists/*
  12 |
--------------------
ERROR: failed to build: failed to solve: process "/bin/sh -c apt-get update &&     apt-get install -y --no-install-recommends libopus0 ffmpeg locales &&     sed -i '/zh_CN.UTF-8/s/^# //g' /etc/locale.gen &&     locale-gen &&     apt-get clean &&     rm -rf /var/lib/apt/lists/*" did not complete successfully: exit code: 137
```



#### 启动服务

`ssh root@114.55.4.237`

`cd /opt/xiaozhi-deploy`

`docker compose up -d`



#### 初始配置

1. **注册管理员**：浏览器打开 `http://114.55.4.237:8002`，注册第一个用户（即超管）
2. **配置 server.secret**：智控台 → 参数管理 → 复制 `server.secret` 的值，编辑 `/opt/xiaozhi-deploy/data/.config.yaml` 填入
3. **配置 LLM 密钥**：智控台 → 模型配置 → 大语言模型 → 填入你的API密钥
4. **重启server**：`docker restart xiaozhi-esp32-server`

`docker restart xiaozhi-esp32-server`
`docker logs -f xiaozhi-esp32-server`

#### 🔑 与原版docker-compose的关键区别

- **镜像来源**：使用 `xiaozhi-esp32-server:server_latest`（本地构建）而非 `ghcr.nju.edu.cn/...`（GitHub公共镜像）
- **密码安全**：MySQL和Redis都设置了密码（不再是默认的 `123456` 和空密码）
- **IP配置**：[config-production.yaml](vscode-file://vscode-app/private/var/folders/pk/r56fgn8s3fs572l_7cvy22sm0000gn/T/AppTranslocation/1AA0B81A-2D2C-4E50-AEFB-9A0B3E97DDE0/d/Visual Studio Code.app/Contents/Resources/app/out/vs/code/electron-browser/workbench/workbench.html) 里已经填入了你的公网IP `114.55.4.237` 作为WebSocket和OTA地址



后续如果修改了代码，只需再次运行 `bash deploy/deploy-to-server.sh`，rsync 会只传输变化的文件，然后在服务器上重新构建镜像即可。



```bash
[REMOTE] 1. 启动所有服务:
[REMOTE]    cd /opt/xiaozhi-deploy && docker compose up -d
[REMOTE] 
[REMOTE] 2. 查看智控台日志(等待启动完成):
[REMOTE]    docker logs -f xiaozhi-esp32-server-web
[REMOTE] 
[REMOTE] 3. 打开浏览器访问智控台: http://114.55.4.237:8002
[REMOTE]    注册第一个用户(第一个注册的为超级管理员)
[REMOTE] 
[REMOTE] 4. 配置 server.secret:
[REMOTE]    登录智控台 → 参数管理 → 复制 server.secret 的参数值
[REMOTE]    编辑 /opt/xiaozhi-deploy/data/.config.yaml 填入 secret
[REMOTE] 
[REMOTE] 5. 配置 LLM 密钥:
[REMOTE]    登录智控台 → 模型配置 → 大语言模型 → 填入API密钥
[REMOTE] 
[REMOTE] 6. 重启 server 使配置生效:
[REMOTE]    docker restart xiaozhi-esp32-server
[REMOTE]    docker logs -f xiaozhi-esp32-server
[INFO] 远程初始化完成！

========== 部署完成! ==========

[INFO] 后续操作：
[INFO]   SSH到服务器: ssh root@114.55.4.237
[INFO]   启动服务:    cd /opt/xiaozhi-deploy && docker compose up -d
[INFO]   智控台地址:  http://114.55.4.237:8002
[INFO]   OTA地址:     http://114.55.4.237:8002/xiaozhi/ota/
[INFO]   WebSocket:   ws://114.55.4.237:8000/xiaozhi/v1/
```







### 2.4 记忆

进入你的智能体的角色配置里，将记忆设置成`本地短期记忆`，一定要开启`上报文字+语音`。

#### 改进

每次第一声都是默认音色





### 2.5 注册 && app端wifi连接

1. 注册问题，现在的注册必须用手机号注册，我现在想选择可以不使用手机号注册的方式，只需要用户名和密码；在注册页面里面，添加一个选择手机号注册和用户名注册的按钮，可以切换注册页面。
2. 一台设备在第一次进行ota绑定时，以后就会默认保存ota地址，所以不需要进行二次绑定ota。但是现在在已经绑定ota的基础上，app端的wifi连接模块有问题：选择Wi-Fi，输入正确密码，点击连接之后，前端返回200，success，但是设备并没有重启；但是在xiaozhi热点的页面链接wifi之后，设备会重启（表示成功）然后返回6位验证码用于绑定







### 2.6 服务器端口

#### 🚀 服务器端（一条命令启动全部）

```bash
ssh -i ~/.ssh/abc root@114.55.4.237
cd /opt/xiaozhi-deploy
docker compose up -d          # 自动按依赖启动 MySQL → Redis → Java+Nginx → Python
docker compose ps             # 确认4个容器全部 Up
```

#### 📱 移动端本地开发

```bash
cd main/manager-mobile
pnpm install                  # 首次需要
pnpm dev:h5                   # 启动 H5 开发服务器 → http://localhost:9000/
# 或者到 HBuilderX 里面连接手机跑
```

现在的java后端, python后端, web端都是在服务器上面跑，但是mobile端需要在本地跑并且运行，是这样吗有一个问题，整个app上线的流程是什么样的？如果我现在想把我的app上线，让每个人都能够下载到，我接下来还需要做什么？







### 2.7 数据库

可视化数据库









### 2.8 加急优化

1. 语言延时，试试官方文档里面的FunSR流式配置

   使用**<u>火山引擎双向websocket</u>**

   虾哥用的是火山引擎双向websocket，现在这套是免费模型+免费语音

   修改控制台里面的 模型配置 里面的 

   - Speech Recognition： 👍XunfeiStreamASR(讯飞流式)
   - LLM：通义千问 👍qwen-flash(阿里百炼)
   - Text-to-Speech：火山引擎(流式) 👍HuoshanDoubleStreamTTS(火山流式)

2. 手机号注册，阿里云手机短信验证码

3. Wi-Fi在app内连接

4. 不需要重新按机器人的实体按钮才能刷新聊天记录

5. 财税角色，企业管理角色 设置



产品化

连接：有无手机

响应：换模型

外观：

app：SDK包，方便用户安装进行APP测试



用户使用手册注意项：

1. 网络连接
2. A按键进入聆听；不让他聆听，直接唤醒，修改唤醒词
3. 语音干扰，识别进去很多声音的时候，会不稳定



用户使用全流程手册

### 2.9 SDK包（发给用户进行下载）注意安卓/苹果

解决，直接在HBuilderX里面Build成apk包

#### 改进

IOS developer 账号注册问题

### 3.0 角色：企业咨询，儿童陪伴，成人陪伴（川渝宝龙）



### 3.1 wifi 2.4版本 wifi模块：连接老板的手机wifi，提前连接好，然后用于之后的展示

能够在还是



### 3.2 清明演示准备

1. apk包

   安卓已经完成

   ios还需要注册DUNS，网络问题无法完成

2. 响应问题，换付费模型，进行测试

   - Speech Recognition： 👍XunfeiStreamASR(讯飞流式)
   - LLM：👍qwen-flash(阿里百炼)
   - Text-to-Speech：👍HuoshanDoubleStreamTTS(火山流式)

3. wifi模块，实现在app内进行wifi连接

   ​	需要copilot

   ​	热点名称

   ​	app内的logo

   ​	所有“小智”字段

   ​	

4. 手机验证码登录，阿里云短信服务





最终测试效果：

1. 客户下载apk包，进行手机验证码**<u>注册/登录</u>**
2. 通电进行配网
3. 在app内进行网络配置，然后机器返回6位数验证码
4. 连接成功，准备唤醒
5. 在配置页面可以调整模型参数（但是这里只需要我们付费的、好用的模型，如果测试成功，就可以直接不允许用户更改）
6. 默认本地短期记忆，不需要再进行重置来刷新历史纪录



### 3.3 ERROR: 10079 调整外挂大模型意图识别

配置：

- Speech Recognition： 👍XunfeiStreamASR(讯飞流式)
- LLM：👍qwen-flash(阿里百炼)
- Text-to-Speech：👍HuoshanDoubleStreamTTS(火山流式)

这里注意：意图识别需要修改成“**<u>外挂的大模型意图识别</u>**”，不然会报错:

```cmd
11:08:37.568 保存失败:,  Error: 请求错误[10079]：LLM model and Intent recognition, parameter selection does not match at pages/agent/edit.vue:439
```





### 3.4 wifi 名称必须是英文

#### 改进

修改任何名称的wifi，还有频段都不能





### 3.5 使用更新的配置

#### 错误码: 11201, 消息: licc failed

```bash
260324 14:22:45[0.9.1-00000000000000][core.providers.tts.huoshan_double_stream]-ERROR-生成音频数据失败: server rejected WebSocket connection: HTTP 403

260324 14:02:39[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-正在连接ASR服务: ws://iat.cn-huabei-1.xf-yun.com/v1?authorization=Y...
260324 14:02:39[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-ASR WebSocket连接已建立
260324 14:02:39[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-已发送首帧，开始识别
260324 14:02:39[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-ERROR-识别错误，错误码: 11201, 消息: licc failed
260324 14:02:40[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-WARNING-发送音频数据时发生错误: received 1000 (OK) licc failed; then sent 1000 (OK) licc failed
260324 14:02:40[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-ASR服务连接已关闭
260324 14:02:40[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-正在连接ASR服务: ws://iat.cn-huabei-1.xf-yun.com/v1?authorization=Y...
```

##### 解决方法

将模型配置里面的方言选项改成 accent



#### 错误码: 10404, 消息: no category route found

```bash
260324 14:38:01[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-正在连接ASR服务: ws://iat.cn-huabei-1.xf-yun.com/v1?authorization=Y...
260324 14:38:01[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-ASR WebSocket连接已建立
260324 14:38:01[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-已发送首帧，开始识别
260324 14:38:01[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-ERROR-识别错误，错误码: 10404, 消息: no category route found
260324 14:38:02[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-WARNING-发送音频数据时发生错误: received 1000 (OK) no category route found; then sent 1000 (OK) no category route found
260324 14:38:02[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-ASR服务连接已关闭
```

##### 解决方法



260324 17:53:38[0.9.1-00000000000000][core.providers.tts.huoshan_double_stream]-ERROR-生成音频数据失败: server rejected WebSocket connection: HTTP 403

260324 17:55:40[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-ERROR-识别错误，错误码: 10404, 消息: no category route found





### 3.6 服务器代码更新

1. 上传代码 `rsync` 同步到服务器磁盘，但是容器还在运行旧版本。
2. 构建镜像 `docker build` 编译代码、打包成容器镜像
3. 启动容器 `docker compose up -d` 



在不修改依赖也就是`requirement.txt`的前提下更新代码，进入`xiaozhi-esp32-server/deploy`执行`bash quick-deploy.sh all`



### 3.7 切换模型失败

切换到原来的模型还是能够正常跑通

策略：从头到尾，一个一个地将模型接入

比如先接语音合成的，其他的保持不变；

先确保所有的模型能够单独运行，再考虑将他们串联起来使用

1 -> 2 -> 3

#### 1个变量

1. ##### ASR 失败

   ```bash
   260325 15:50:09[0.9.1-SiXuChEdshllCh][core.handle.textHandler.listenMessageHandler]-INFO-语音识别ASR - 模型ID: ASR_XunfeiStream, 类型: xunfei_stream
   260325 15:50:09[0.9.1-SiXuChEdshllCh][core.handle.textHandler.listenMessageHandler]-INFO-大语言模型LLM - 模型ID: LLM_ChatGLMLLM, 类型: openai
   260325 15:50:09[0.9.1-SiXuChEdshllCh][core.handle.textHandler.listenMessageHandler]-INFO-语音合成TTS - 模型ID: TTS_EdgeTTS, 类型: edge
   ```

   报错

   ```bash
   260325 15:50:15[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-正在连接ASR服务: wss://iat-api.xfyun.cn/v2/iat?authorization=YXBpX2...
   260325 15:50:16[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-ASR WebSocket连接已建立
   260325 15:50:16[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-已发送首帧，开始识别
   260325 15:50:34[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-正在连接ASR服务: wss://iat-api.xfyun.cn/v2/iat?authorization=YXBpX2...
   260325 15:50:34[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-ASR WebSocket连接已建立
   260325 15:50:34[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-已发送首帧，开始识别
   260325 15:50:48[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-正在连接ASR服务: wss://iat-api.xfyun.cn/v2/iat?authorization=YXBpX2...
   260325 15:50:48[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-ASR WebSocket连接已建立
   260325 15:50:48[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-已发送首帧，开始识别
   ```

   

2. ##### LLM 成功

   ```bash
   260325 15:20:39[0.9.1-00000000000000][core.handle.textHandler.listenMessageHandler]-INFO-语音识别ASR - 模型ID: ASR_FunASR, 类型: fun_local
   260325 15:20:39[0.9.1-00000000000000][core.handle.textHandler.listenMessageHandler]-INFO-大语言模型LLM - 模型ID: LLM_AliAppLLM, 类型: AliBL
   260325 15:20:39[0.9.1-00000000000000][core.handle.textHandler.listenMessageHandler]-INFO-语音合成TTS - 模型ID: TTS_EdgeTTS, 类型: edge
   ```

   

3. ##### TTS 成功

   ```bash
   260325 15:40:26[0.9.1-00000000000000][core.handle.textHandler.listenMessageHandler]-INFO-语音识别ASR - 模型ID: ASR_FunASR, 类型: fun_local
   260325 15:40:26[0.9.1-00000000000000][core.handle.textHandler.listenMessageHandler]-INFO-大语言模型LLM - 模型ID: LLM_ChatGLMLLM, 类型: openai
   260325 15:40:26[0.9.1-00000000000000][core.handle.textHandler.listenMessageHandler]-INFO-语音合成TTS - 模型ID: TTS_HuoshanDoubleStreamTTS, 类型: huoshan_double_stream
   ```

   

#### 2个变量

1. ##### ASR+LLM 失败

   ```bash
   260325 15:22:56[0.9.1-SiXuAlEdshllCh][core.handle.textHandler.listenMessageHandler]-INFO-语音识别ASR - 模型ID: ASR_XunfeiStream, 类型: xunfei_stream
   260325 15:22:56[0.9.1-SiXuAlEdshllCh][core.handle.textHandler.listenMessageHandler]-INFO-大语言模型LLM - 模型ID: LLM_AliAppLLM, 类型: AliBL
   260325 15:22:56[0.9.1-SiXuAlEdshllCh][core.handle.textHandler.listenMessageHandler]-INFO-语音合成TTS - 模型ID: TTS_EdgeTTS, 类型: edge
   ```

   报错

   ```bash
   260325 16:17:51[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-正在连接ASR服务: wss://iat-api.xfyun.cn/v2/iat?authorization=YXBpX2...
   260325 16:17:51[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-ASR WebSocket连接已建立
   260325 16:17:51[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-已发送首帧，开始识别
   260325 16:18:13[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-正在连接ASR服务: wss://iat-api.xfyun.cn/v2/iat?authorization=YXBpX2...
   260325 16:18:13[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-ASR WebSocket连接已建立
   260325 16:18:13[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-已发送首帧，开始识别
   260325 16:18:21[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-正在连接ASR服务: wss://iat-api.xfyun.cn/v2/iat?authorization=YXBpX2...
   260325 16:18:22[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-ASR WebSocket连接已建立
   260325 16:18:22[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-已发送首帧，开始识别
   ```

2. ##### ASR+TTS 失败

   ```bash
   260325 15:47:32[0.9.1-SiXuChHushllCh][core.handle.textHandler.listenMessageHandler]-INFO-语音识别ASR - 模型ID: ASR_XunfeiStream, 类型: xunfei_stream
   260325 15:47:32[0.9.1-SiXuChHushllCh][core.handle.textHandler.listenMessageHandler]-INFO-大语言模型LLM - 模型ID: LLM_ChatGLMLLM, 类型: openai
   260325 15:47:32[0.9.1-SiXuChHushllCh][core.handle.textHandler.listenMessageHandler]-INFO-语音合成TTS - 模型ID: TTS_HuoshanDoubleStreamTTS, 类型: huoshan_double_stream
   ```

   报错

   ```bash
   260325 15:47:47[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-ASR服务连接已关闭
   260325 15:47:50[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-正在连接ASR服务: wss://iat-api.xfyun.cn/v2/iat?authorization=YXBpX2...
   260325 15:47:50[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-ASR WebSocket连接已建立
   260325 15:47:50[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-已发送首帧，开始识别
   260325 15:47:59[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-正在连接ASR服务: wss://iat-api.xfyun.cn/v2/iat?authorization=YXBpX2...
   260325 15:47:59[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-ASR WebSocket连接已建立
   260325 15:47:59[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-已发送首帧，开始识别
   ```

3. ##### LLM+TTS 半成功半失败

   ```bash
   260325 15:53:55[0.9.1-00000000000000][core.handle.textHandler.listenMessageHandler]-INFO-语音识别ASR - 模型ID: ASR_FunASR, 类型: fun_local
   260325 15:53:55[0.9.1-00000000000000][core.handle.textHandler.listenMessageHandler]-INFO-大语言模型LLM - 模型ID: LLM_AliAppLLM, 类型: AliBL
   260325 15:53:55[0.9.1-00000000000000][core.handle.textHandler.listenMessageHandler]-INFO-语音合成TTS - 模型ID: TTS_HuoshanDoubleStreamTTS, 类型: huoshan_double_stream
   ```

   正常

   ```bash
   rtf_avg: 0.117: 100%|██████████| 1/1 [00:00<00:00,  3.09it/s]
   260325 15:58:13[0.9.1-00000000000000][core.providers.asr.base]-INFO-识别语言: zh
   260325 15:58:13[0.9.1-00000000000000][core.providers.asr.base]-INFO-识别情绪: 😶
   260325 15:58:13[0.9.1-00000000000000][core.providers.asr.base]-INFO-识别文本: 苏州天气怎么样？
   260325 15:58:13[0.9.1-00000000000000][core.providers.tools.unified_tool_manager]-INFO-执行工具: get_weather，参数: {'location': '苏州', 'lang': 'zh_CN'}
   260325 15:58:13[0.9.1-00000000000000][plugins_func.functions.get_weather]-ERROR-获取天气失败，原因：Authentication failed, check your KEY/Token or Host.
   260325 15:58:14[0.9.1-00000000000000][core.providers.tts.huoshan_double_stream]-INFO-使用已有链接...
   260325 15:58:14[0.9.1-SiFuAlHushllCh][core.handle.sendAudioHandle]-INFO-发送音频消息: SentenceType.FIRST, 抱歉，苏州的天气信息我暂时无法提供，请尝试查询当地天气预报。
   260325 15:58:16[0.9.1-00000000000000][core.providers.tts.huoshan_double_stream]-INFO-句子语音生成成功：抱歉，苏州的天气信息我暂时无法提供，请尝试查询当地天气预报。
   260325 15:58:16[0.9.1-SiFuAlHushllCh][core.handle.sendAudioHandle]-INFO-发送音频消息: SentenceType.LAST, None
   260325 15:58:21[0.9.1-SiFuAlHushllCh][core.handle.textMessageProcessor]-INFO-收到listen消息：{"session_id":"882a8b44-6b5c-4f23-b64b-39e17ecf8d3d","type":"listen","state":"start","mode":"auto"}
   ```

   ```bash
   rtf_avg: 0.117: 100%|██████████| 1/1 [00:00<00:00,  3.10it/s]
   260325 16:00:15[0.9.1-00000000000000][core.providers.asr.base]-INFO-识别语言: zh
   260325 16:00:15[0.9.1-00000000000000][core.providers.asr.base]-INFO-识别情绪: 😶
   260325 16:00:15[0.9.1-00000000000000][core.providers.asr.base]-INFO-识别文本: 今天是几月几日？
   260325 16:00:17[0.9.1-00000000000000][core.providers.intent.intent_llm.intent_llm]-INFO-llm 识别到意图: result_for_context, 参数: {}
   260325 16:00:17[0.9.1-00000000000000][core.providers.intent.intent_llm.intent_llm]-INFO-检测到result_for_context意图，将使用上下文信息直接回答
   260325 16:00:17[0.9.1-00000000000000][core.providers.tts.huoshan_double_stream]-INFO-使用已有链接...
   260325 16:00:18[0.9.1-SiFuAlHushllCh][core.handle.sendAudioHandle]-INFO-发送音频消息: SentenceType.FIRST, 3月25日。
   260325 16:00:18[0.9.1-00000000000000][core.providers.tts.huoshan_double_stream]-INFO-句子语音生成成功：3月25日。
   260325 16:00:18[0.9.1-SiFuAlHushllCh][core.handle.sendAudioHandle]-INFO-发送音频消息: SentenceType.LAST, None
   260325 16:00:20[0.9.1-SiFuAlHushllCh][core.handle.textMessageProcessor]-INFO-收到listen消息：{"session_id":"882a8b44-6b5c-4f23-b64b-39e17ecf8d3d","type":"listen","state":"start","mode":"auto"}
   ```

   ```bash
   rtf_avg: 0.114: 100%|██████████| 1/1 [00:00<00:00,  3.05it/s]
   260325 16:00:45[0.9.1-00000000000000][core.providers.asr.base]-INFO-识别语言: zh
   260325 16:00:45[0.9.1-00000000000000][core.providers.asr.base]-INFO-识别情绪: 😶
   260325 16:00:45[0.9.1-00000000000000][core.providers.asr.base]-INFO-识别文本: 将音量调至百分百。
   260325 16:00:49[0.9.1-00000000000000][core.providers.intent.intent_llm.intent_llm]-INFO-llm 识别到意图: self_audio_speaker_set_volume, 参数: {'volume': 100}
   260325 16:00:49[0.9.1-00000000000000][core.providers.intent.intent_llm.intent_llm]-INFO-检测到函数调用意图: self_audio_speaker_set_volume
   260325 16:00:49[0.9.1-00000000000000][core.providers.tools.unified_tool_manager]-INFO-执行工具: self_audio_speaker_set_volume，参数: {'volume': 100}
   260325 16:00:49[0.9.1-00000000000000][core.providers.tools.device_mcp.mcp_handler]-INFO-发送客户端mcp工具调用请求: self.audio_speaker.set_volume，参数: {"volume": 100}
   260325 16:00:49[0.9.1-SiFuAlHushllCh][core.handle.textMessageProcessor]-INFO-收到mcp消息：{"session_id":"882a8b44-6b5c-4f23-b64b-39e17ecf8d3d","type":"mcp","payload":{"jsonrpc":"2.0","id":1,"result":{"content":[{"type":"text","text":"true"}],"isError":false}}}
   260325 16:00:49[0.9.1-00000000000000][core.providers.tools.device_mcp.mcp_handler]-INFO-客户端mcp工具调用 self.audio_speaker.set_volume 成功，原始结果: {'content': [{'type': 'text', 'text': 'true'}], 'isError': False}
   260325 16:00:50[0.9.1-00000000000000][core.providers.tts.huoshan_double_stream]-INFO-使用已有链接...
   260325 16:00:50[0.9.1-SiFuAlHushllCh][core.handle.sendAudioHandle]-INFO-发送音频消息: SentenceType.FIRST, 好的，已调至百分百。
   260325 16:00:51[0.9.1-00000000000000][core.providers.tts.huoshan_double_stream]-INFO-句子语音生成成功：好的，已调至百分百。
   260325 16:00:51[0.9.1-SiFuAlHushllCh][core.handle.sendAudioHandle]-INFO-发送音频消息: SentenceType.LAST, None
   260325 16:00:53[0.9.1-SiFuAlHushllCh][core.handle.textMessageProcessor]-INFO-收到listen消息：{"session_id":"882a8b44-6b5c-4f23-b64b-39e17ecf8d3d","type":"listen","state":"start","mode":"auto"}
   ```

   无响应:

   ```bash
   rtf_avg: 0.125: 100%|██████████| 1/1 [00:00<00:00,  3.18it/s]
   260325 16:03:21[0.9.1-00000000000000][core.providers.asr.base]-INFO-识别语言: zh
   260325 16:03:21[0.9.1-00000000000000][core.providers.asr.base]-INFO-识别情绪: 😶
   260325 16:03:21[0.9.1-00000000000000][core.providers.asr.base]-INFO-识别文本: 你叫什么名字？
   260325 16:03:23[0.9.1-00000000000000][core.providers.intent.intent_llm.intent_llm]-INFO-llm 识别到意图: continue_chat, 参数: {}
   260325 16:03:23[0.9.1-SiFuAlHushllCh][core.connection]-INFO-大模型收到用户消息: {"content": "你叫什么名字？", "language": "zh", "emotion": "😶"}
   260325 16:03:23[0.9.1-00000000000000][core.providers.llm.AliBL.AliBL]-ERROR-code=403, message=App access denied., 请参考文档：https://help.aliyun.com/zh/model-studio/developer-reference/error-code
   260325 16:03:23[0.9.1-SiFuAlHushllCh][core.handle.sendAudioHandle]-INFO-发送第一段语音: None
   260325 16:03:23[0.9.1-SiFuAlHushllCh][core.handle.sendAudioHandle]-INFO-发送音频消息: SentenceType.LAST, None
   260325 16:03:23[0.9.1-SiFuAlHushllCh][core.handle.textMessageProcessor]-INFO-收到listen消息：{"session_id":"e8e37674-d5c0-42ba-b739-d2440bc42aad","type":"listen","state":"start","mode":"auto"}
   ```

   ```bash
   rtf_avg: 0.133: 100%|██████████| 1/1 [00:00<00:00,  3.21it/s]
   260325 16:00:02[0.9.1-00000000000000][core.providers.asr.base]-INFO-识别语言: zh
   260325 16:00:02[0.9.1-00000000000000][core.providers.asr.base]-INFO-识别情绪: 😶
   260325 16:00:02[0.9.1-00000000000000][core.providers.asr.base]-INFO-识别文本: 恐龙是怎么灭绝的？
   260325 16:00:04[0.9.1-00000000000000][core.providers.intent.intent_llm.intent_llm]-INFO-llm 识别到意图: continue_chat, 参数: {}
   260325 16:00:04[0.9.1-SiFuAlHushllCh][core.connection]-INFO-大模型收到用户消息: {"content": "恐龙是怎么灭绝的？", "language": "zh", "emotion": "😶"}
   260325 16:00:04[0.9.1-00000000000000][core.providers.tts.huoshan_double_stream]-INFO-使用已有链接...
   260325 16:00:04[0.9.1-00000000000000][core.providers.llm.AliBL.AliBL]-ERROR-code=403, message=App access denied., 请参考文档：https://help.aliyun.com/zh/model-studio/developer-reference/error-code
   260325 16:00:04[0.9.1-SiFuAlHushllCh][core.handle.sendAudioHandle]-INFO-发送音频消息: SentenceType.LAST, None
   260325 16:00:05[0.9.1-SiFuAlHushllCh][core.handle.textMessageProcessor]-INFO-收到listen消息：{"session_id":"882a8b44-6b5c-4f23-b64b-39e17ecf8d3d","type":"listen","state":"start","mode":"auto"}
   ```

   

#### 3个变量

##### ASR+LLM+TTS 失败

```bash
260325 15:34:07[0.9.1-SiXuAlHushllCh][core.handle.textHandler.listenMessageHandler]-INFO-语音识别ASR - 模型ID: ASR_XunfeiStream, 类型: xunfei_stream
260325 15:34:07[0.9.1-SiXuAlHushllCh][core.handle.textHandler.listenMessageHandler]-INFO-大语言模型LLM - 模型ID: LLM_AliAppLLM, 类型: AliBL
260325 15:34:07[0.9.1-SiXuAlHushllCh][core.handle.textHandler.listenMessageHandler]-INFO-语音合成TTS - 模型ID: TTS_HuoshanDoubleStreamTTS, 类型: huoshan_double_stream
```

报错

```bash
260325 15:34:22[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-ASR服务连接已关闭
260325 15:34:23[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-正在连接ASR服务: wss://iat-api.xfyun.cn/v2/iat?authorization=YXBpX2...
260325 15:34:23[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-ASR WebSocket连接已建立
260325 15:34:23[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-已发送首帧，开始识别
260325 15:34:49[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-正在连接ASR服务: wss://iat-api.xfyun.cn/v2/iat?authorization=YXBpX2...
260325 15:34:49[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-ASR WebSocket连接已建立
260325 15:34:49[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-已发送首帧，开始识别
260325 15:35:08[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-正在连接ASR服务: wss://iat-api.xfyun.cn/v2/iat?authorization=YXBpX2...
260325 15:35:08[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-ASR WebSocket连接已建立
260325 15:35:08[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-已发送首帧，开始识别
```





#### Summary

1. ASR 失败
2. ASR+TTS 失败
3. LLM+TTS 不完全失败
4. ASR+LLM+TTS 失败

其中1, 2, 4都会报错

```bash
260325 15:34:23[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-ASR WebSocket连接已建立
260325 15:34:23[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-已发送首帧，开始识别
260325 15:34:49[0.9.1-00000000000000][core.providers.asr.xunfei_stream]-INFO-正在连接ASR服务: wss://iat-api.xfyun.cn/v2/iat?authorization=YXBpX2...
```



**<u>FunASR+智普AI+火山</u>** 可行

豆包ASR流式、讯飞ASR流式都会出现同样的问题



修改web端模型配置，重启server

更改server等代码，bash/deploy/quick-deploy.bash all/server/web







#### 3.7.1 更新代码到App端：

`bash deploy/quick-deploy.sh all` 

​	`bash deploy/quick-deploy.sh server` 

​	 `bash deploy/quick-deploy.sh web`

cd /mobile 

​	`pnpm build:app`

​	`pnpm build:h5`



App必须连接wifi或者手机流量使用，在连接xiaozhi热点的时候，不能在app内进行操作





![image-20260327101502547](/Users/gecko/Library/Application Support/typora-user-images/image-20260327101502547.png)

![image-20260327101533944](/Users/gecko/Library/Application Support/typora-user-images/image-20260327101533944.png)

![bd81c8b1450728cbe5fc0008f8c9bbca](/Users/gecko/Library/Containers/com.tencent.xinWeChat/Data/Documents/xwechat_files/wxid_uytf8mu9njn412_8ae7/temp/RWTemp/2026-03/808c7db3ff9f2a9535f108c87d104b12/bd81c8b1450728cbe5fc0008f8c9bbca.png)







### 3.8 <u>Apr 1 2026</u> D-U-N-S注册账号 && 修改App内链接wifi模块功能

1. 根据苹果官方发的邮箱里面的步骤进行操作
2. 尝试未果，问401



### 3.9 UI设计重构 + 后期维护/升级

#### UI

1. ~~Logo,logo都设置成文件路径为`/Desktop/xiaoxin.png`的图片，注意这里本地的图片是标准的1024*1024。~~
2. 整体颜色，风格修改成更加简约，富有年轻活力，主题为深蓝色
3. 有交互动画，比如按钮有弹性。
4. 取消配网页面device-config（注释前端代码）

#### 升级维护

1. 软件远程升级

#### 版权

这个项目整个都说是mit协议的项目拉下来的，考虑到版权问题






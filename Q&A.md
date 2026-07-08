1. “ESP32只提供一个简单的HTTP API接口”

   ​	什么是HTTP API接口？

2. ESP32在IP地址`192.168.4.1`上启动一个HTTP服务器，监听端口80

   这里是怎么在IP地址上启动一个HTTP服务器的？

3. 这个H5页面（wifi-config.vue编译后的代码）怎么自动访问`http://192.168.4.1`获取设备信息？具体访问哪些信息？如何访问？

4. ESP32固件中硬编码了OTA服务器的URL，不需要从配网页面获取

   从哪看出固件硬编码了OTA的URL？

5. 返回JWT Token（用于后续认证）

   这里帮我讲解这个项目的JWT是如何实现的，以及什么是JWT，它有什么作用。如果没有JWT，会怎么样？

6. 我现在想知道本项目通过websocket传输了什么样的数据，以及如何传递？

7. “wss://你的服务器/xiaozhi/v1/”这个连接地址是如何生成的？它负责什么样的数据传输格式？

8. “当esp32连接websocket时”，这里的连接websocket具体是连接到了什么？给我举个例子，我不知道这个连接有什么作用，以及是以什么样的方式去连接的。

9. 后端是如何检测到这是一个未绑定数据的？给我具体代码。

10. “将验证码存入Redis”

    这里是怎么将验证码存入redis的？给我具体代码。

11. 设备播报验证码具体是使用了怎样的TTS引擎？查清楚

12. 用户在App输入验证码，这个验证码会通过什么协议传输到哪？我看到“请求地址：https://你的服务器/api/device/bind”，是不是请求地址的前面就是数据传输协议？比如websocket就是wss:，http协议就是http，https就是https协议。但是我现在想知道具体这些协议里面在干什么？数据格式是什么样的？比如通过websocket协议传输的数据和http还有https协议传输的的数据之间有什么区别？

13. 用户App输入验证码后，将输入的验证码通过什么样的协议发送到了哪里？是后端吗？后端是怎么接收到的？以及如何判断验证码是否正确的？给我具体的代码。





1. 客户把请求通过http协议发给服务器，服务器又是怎么接收http格式的请求呢？又是具体返回了什么样的响应？通过本项目进行讲解。
2. http服务是通过硬件层面的c语言/c++语言来创建热点和启动http服务器的吗？本项目是使用这种方法吗？详细可以查阅https://github.com/78/xiaozhi-esp32



1. 用一条线来解释整个流程：当前设备已被唤醒，我输入一条语音，比如“苹果的维生素成分是什么”，这条语音会被变成什么格式的数据？这个数据又会通过什么协议到什么文件里？围绕这条语音的数据传输过程，解释项目的运行逻辑。
2. 前端和后端是通过网络协议，也就是http协议进行通信？比如前端通过向一个url（"/api/device/bind"）发送一个post请求，然后后端代码通过路由("/api/device")来接收请求，或者说是响应？这以上我说的对吗？如果不对给我纠正出来。另外，在后端接收验证码之后，websocket是从哪接收到了什么样的数据？又发送了什么样的数据给谁？

   

   Python 收到连接后：

   1. WebSocketServer._handle_connection() 校验认证。

   2. 创建 ConnectionHandler。

   3. ConnectionHandler.handle_connection() 开始 async for message in self.websocket。

   4. 收到的消息分两类：

      `设备 -> Python WebSocket: JSON 文本消息：hello / listen / abort / iot / mcp / ping binary 二进制消息：OPUS 音频帧 `

   Python 发回设备的也分两类：

   ```
   Python WebSocket -> 设备: JSON 文本消息： - hello - stt 识别到的文字 - tts start / sentence_start / stop - mcp / iot / server 状态消息 binary 二进制消息： - TTS 合成后的 OPUS 音频帧
   ```



1. 设备和服务端握手时明确声明了音频格式：
2. 什么是监听？







## 基础

### 协议

1. ESP32连接websocket

   带请求头header，token也就是`Authorization`。在`websocket_protocol.cc`中的`OpenAudioChannel`里面的前三个`if`对整个`OpenAudioChannel`提供了判断，也就是必须满足这三个`if`才能执行`OpenAudioChannel`函数。

2. ESP32发送第一个`type:hello`JSON

   协议的核心就是

   - JSON 文本消息：必须有 type
   - 二进制消息：当作音频包

   ESP32开始/停止监听 `protocol.cc`里面的`SendStartListening`, `SendStopListening`。这里都是定义一个message变量，然后修改message变量里面的字符串内容

   比如`SendStartListening`

   ```c++
       std::string message = "{\"session_id\":\"" + session_id_ + "\"";
       message += ",\"type\":\"listen\",\"state\":\"start\"";
   ```

   比如

   ```c++
   void Protocol::SendStopListening() {
       std::string message = "{\"session_id\":\"" + session_id_ + "\",\"type\":\"listen\",\"state\":\"stop\"}";
       SendText(message);
   }
   ```

   这里都有一个`SendText()`函数，

3. python 服务端接收的类型

   ```python
   class TextMessageType(Enum):
       HELLO = "hello"
       ABORT = "abort"
       LISTEN = "listen"
       IOT = "iot"
       MCP = "mcp"
       SERVER = "server"
       PING = "ping"
   
   ```

4. python 服务端接收到此类型之后，根据`type`找`handle`

   `textMessageProcessor.py (line 14)`

   ```python
   msg_json = json.loads(message)
   message_type = msg_json.get("type")
   handler = self.registry.get_handler(message_type)
   if handler:
       await handler.handle(conn, msg_json)
   ```

   

5. python 处理 `listen`，将ESP32端的函数里处理过的message通过判断处理

   ```python
   if msg_json["state"] == "start":
       conn.reset_audio_states()
   elif msg_json["state"] == "stop":
       conn.client_voice_stop = True
       ...
   elif msg_json["state"] == "detect":
       ...
       await startToChat(conn, original_text)
   
   ```

   音频不是 JSON。Python 收到 bytes 时，直接放进 ASR 队列：

   ```python
   elif isinstance(message, bytes):
       ...
       self.asr_audio_queue.put(message)
   ```

6. ESP32收到服务端消息，分两种

   ```json
   {
     "type": "stt",
     "text": "苹果的维生素成分是什么",
     "session_id": "xxx"
   }
   
   {
     "type": "tts",
     "state": "start",
     "session_id": "xxx"
   }
   
   {
     "type": "tts",
     "state": "stop",
     "session_id": "xxx"
   }
   ```

   ```c++
   if (binary) {
       on_incoming_audio_(...)
   } else {
       auto root = cJSON_Parse(data);
       auto type = cJSON_GetObjectItem(root, "type");
       if (strcmp(type->valuestring, "hello") == 0) {
           ParseServerHello(root);
       } else {
           on_incoming_json_(root);
       }
   }
   
   ```

   所以 ESP32 侧接收格式是：

   binary = 服务端返回的 Opus 音频
   text JSON = hello / stt / tts / 其他控制消息







### Manager-api

<!--Xiaoxin Teacher 我以前用flask和flutter做过前后端分离的项目，我没有学过java也没有学过spring boot，用本项目中的具体例子向我讲解spring boot与vue之间的联系，以及Vue绑定设备和Java接收、Vue新增智能体和Java接收等等的详细过程。我以前看过一些flask后端的整体文件，先帮我讲一讲整个xiaozhi-esp32-server/main/manager-api/做为后端的结构，以及各种接口介绍，包括springboot的特殊性质，怎么将接口暴露给python和前端，根据本项目举几个详细的例子。-->

`src/main/java/xiaozhi/modules/`下面各个文件夹下都有

- `/controller` 接口层，负责接 HTTP 请求
-  `/dao`数据访问层，负责和 MySQL 打交道
-  `/dto`前端/外部请求传进来的数据对象
-  `/entity`数据库表对应的 Java 对象
-  `/service` 业务逻辑层，负责判断、组装、调用数据库



| 层           | 作用                             | 数据形态                |
| ------------ | -------------------------------- | ----------------------- |
| Controller   | 暴露 HTTP URL，接收前端/设备请求 | JSON、PathVariable、DTO |
| DTO          | 接收请求参数                     | Java 对象               |
| Service      | 写业务逻辑，查 Redis，查 MySQL   | DTO / Entity / Map      |
| Entity       | 对应数据库表                     | Java 对象               |
| DAO / Mapper | 执行数据库操作                   | SQL / MyBatis-Plus CRUD |
| Redis        | 临时状态和缓存                   | key-value               |
| MySQL        | 正式持久化数据                   | 表、行、字段            |

 

看代码先从无调用的开始看，比如这里`dto`, `entity`就是几乎没有`modules`内部调用，`controller`是暴露给前端的，所以还是

```java
extends BaseMapper<DeviceEntity>
```

意思是：“请 `MyBatis-Plus` 根据 `DeviceEntity` 自动给我提供常见数据库方法。”

`MyBatis-Plus` 自动生成简单的SQL增删改查语句。

<!--我现在发现每一步的数据类型或者格式的转换，目的应该都是为了方便一些工具来对数据进行处理，比如后端接受的是JSON数据格式，但是这里将JSON转换为java对象，肯定是为了方便某些功能对转换过来的java对象进行处理。之后的entity和dto应该也是有这样的目的。比如MyBatis-Plus只能对entity进行处理。我的理解对吗？-->

```json
前端 JSON
-> Spring/Jackson 将 JSON 转成 DeviceManualAddDTO 对象
-> Controller 把 dto 传给 ServiceImpl
-> ServiceImpl 新建 DeviceEntity 对象 = 把 dto 字段 + 当前用户 + 时间等服务端字段 填进 Entity
-> MyBatis-Plus 根据 Entity 生成 SQL
-> JDBC 把 SQL 发给 MySQL
-> MySQL 写入 ai_device 表
-> Controller 返回 Result<Void>
-> Spring/Jackson 转成 JSON 响应
```





#### <u>RESTful API</u>

<!--什么是restful api，本项目中具体哪里使用了restful api-->

一种接口设计习惯

```tex
URL 负责表达“资源是谁”
HTTP 方法负责表达“动作是什么”
```

普通口语式接口可能会这样设计：

```
POST /createAgent
POST /deleteAgent
POST /updateAgent
POST /getAgentInfo
```

RESTful 风格更倾向于这样：

```
POST   /agent       创建智能体
GET    /agent/{id}  获取某个智能体
PUT    /agent/{id}  更新某个智能体
DELETE /agent/{id}  删除某个智能体
```

#### <u>redis</u>

- redisUtils

utils是真正调用redis：

```java
redisTemplate.opsForValue().set(key, value);
```

`redisUtils.set(RedisKeys.getAgentDeviceLastConnectedAtById(agentId), new Date());`

- redisKeys

<!--在整个项目中，redis存储了哪些数据，并且在哪些条件下使用了redis存储。redis会直接与哪些部件(manager-api, mysql, xiaozhi-server)进行数据交互？具体到哪些文件？-->

在`xiaozhi-esp32-server/main/manager-api/src/main/java/xiaozhi/modules/sys/redis/SysParamsRedis.java`里面定义了redis key的增get, 删delete, 改set。

在common/redis里面定义了各种redis兑现。



<!--redis的存储方式是内存，mysql的存储方式是磁盘。那在我本地安装并使用mysql的时候，是不是存储的数据都在我自己的电脑上？本项目是将mysql用docker容器化，那本项目存储的数据是在我的硬盘上吗？redis也是同样的疑问，如果是redis使用内存，那我本地或者docker容器化redis是否都会使用我本台设备的内存？还是使用redis企业的内存？-->



<!--在整个java后端里面xiaozhi-esp32-server/main/manager-api/src/main/java/xiaozhi/modules/下面的目录里有哪些模块使用了redis？redis在不同模块里读取了具体哪些数据？写入了哪些数据？与mysql之间怎样进行交互？从哪读数据？把数据写到哪？具体讲清楚redis的函数里面的参数包含了什么-->







```
前端 / 设备 / Python 服务
        |
        v
Controller 接收请求
        |
        v
Service 处理业务
        |
        +--> Redis：查临时数据 / 查缓存 / 写短期状态
        |
        +--> MySQL：保存正式业务数据
        |
        v
返回 JSON / 文件流 / OTA 配置 / WebSocket 配置
```







#### <u>DTO</u>

https://www.reddit.com/r/dotnet/comments/gj31lz/why_use_dtos_data_transfer_objects/

Explain 1: 

​	In complex applications, where you have large data models, it doesn't make sense to send the entire information back to the client.

​	So, you create a DTO to collect the data you need and use it to populate the client's interface.

​	You just need to pay attention to your architecture in order to avoid a mess of redundant DTOs everywhere.

Explain 2: 
	The simplest scenario I often times see is a User object.

​	Imagine you got a User class containing

​	Name Email Password Dateofbirth

​	You want to pass an instance of this object to your SPA UI to Display "Hello, Username" via an REST API.

​	You dont want to transfer the password for obvious security reasons. So you create a DTO for the User object without the password.



**<u>如果想看一个技术的作用，看用了这个技术的对象/函数在项目中与其他哪些技术配合了。</u>**

1. 比如我现在想知道`DeviceManualAddDTO`具体做了什么，先定位创建了它的文件

   ```java
   public class DeviceManualAddDTO {
       private String agentId;
       private String board;        // 设备型号
       private String appVersion;   // 固件版本
       private String macAddress;   // Mac地址
   } 
   ```

2. 全局搜索引用了它的语句

3. 查询同一语句里面的其他方法/对象处理了什么样的数据，看懂这一步在干嘛

   ```java
       public Result<Void> manualAddDevice(@RequestBody @Valid DeviceManualAddDTO dto) {
           UserDetail user = SecurityUser.getUser();
           deviceService.manualAddDevice(user.getId(), dto);
           return new Result<>();
       }
   ```

   这里表示`Controller`只接受`dto`形式的数据: agentId, board, appVersion, macAddress.

4. 最后在Service层添加进数据库的规则

   ```java
   @Override
       public void manualAddDevice(Long userId, DeviceManualAddDTO dto) {
           ......
           Date now = new Date();
           DeviceEntity entity = new DeviceEntity();
           entity.setId(dto.getMacAddress()); // dto
           entity.setUserId(userId);
           entity.setAgentId(dto.getAgentId()); // dto
           entity.setBoard(dto.getBoard()); // dto
           entity.setAppVersion(dto.getAppVersion()); // dto
           entity.setMacAddress(dto.getMacAddress()); // dto
           entity.setCreateDate(now);
           entity.setUpdateDate(now);
           entity.setLastConnectedAt(now);
           entity.setCreator(userId);
           entity.setUpdater(userId);
           entity.setAutoUpdate(1);
           baseDao.insert(entity);
         
           redisUtils.delete(RedisKeys.getAgentDeviceCountById(dto.getAgentId()));
       }
   ```

   注意这里entity方法的参数，里面只有`agentId, board, appVersion, macAddress`这四个值是根据`DeviceManualAddDTO`的定义来使用的。

   拆解一下

   `entity.setId(dto.getMacAddress());` 

   `entity.setUserId(userId);` 
   
   这里不同的`dto`用处不同，这里只是简单介绍。



#### <u>Entity</u>

就拿这一段来说：

```java
				Date currentTime = new Date();
        DeviceEntity deviceEntity = new DeviceEntity();
        deviceEntity.setId(deviceId);
        deviceEntity.setBoard(board);
        deviceEntity.setAgentId(agentId);
        deviceEntity.setAppVersion(appVersion);
        deviceEntity.setMacAddress(macAddress);
        deviceEntity.setUserId(user.getId());
        deviceEntity.setCreator(user.getId());
        deviceEntity.setAutoUpdate(1);
        deviceEntity.setCreateDate(currentTime);
        deviceEntity.setUpdater(user.getId());
        deviceEntity.setUpdateDate(currentTime);
        deviceEntity.setLastConnectedAt(currentTime);
        deviceDao.insert(deviceEntity);
```

1. 从功能的角度来看，`deviceEntity`为什么有`setId`, `setBoard`？

因为`xxxEntity.java`里面的 `lombok.data` ，可以进行`Getter`, `Setter`等操作。

2. 为什么`deviceDao`有`insert`功能？

   回到`DeviceDao.java`文件，看到定义是`public interface DeviceDao extends BaseMapper<DeviceEntity>`，Mapper在继承`BaseMapper`该接口后，无需编写`mapper.xml`文件，即可获得CRUD，所以`DeviceDao`也继承了`BaseMapper`的`insert`功能。

   



#### <u>DAO</u>

从下面这一行代码来看，dao像是用java来对数据库进行操作，比如这里就用了select

```java
        KnowledgeBaseEntity existingEntity = knowledgeBaseDao.selectOne(
                new QueryWrapper<KnowledgeBaseEntity>().eq("dataset_id", datasetId));
        if (existingEntity != null) {
            ...
        }
```

`xiaozhi-esp32-server/main/manager-api/src/main/resources/mapper`里，都是`xxxDao.xml`

- `java/common/dao/BaseDao.java`  定义了`BaseDao` (extends BaseMapper) 

  BaseMapper: https://github.com/baomidou/mybatis-plus/blob/3.0/mybatis-plus-core/src/main/java/com/baomidou/mybatisplus/core/mapper/BaseMapper.java

- `java/modules/*/dao/xxxDao.java`  用`BaseMapper`, `xxxEntity`定义了`xxxDao`，

- `resources/mapper/*/xxxDao.xml` 

  首先通过`namespace`来定位具体的`xxxDao.java`文件。然后根据`xxxDao.java`文件里面`interface`接口里面的方法声明etc.

  - `List<String> getAudioIdsByAgentId(String agentId);，`, 

  - `void deleteAudioIdByAgentId(String agentId);`

  将这些方法作为`XML`文件里面`SQL`的`id`。

  另外，还有一些以前没有见过的SQL命令。以前遇到的都是update, delete等，这里出现了新的

  - <resultMap id="" type="" >

  ```xml
    <resultMap id="BaseResultMap" type="xiaozhi.modules.agent.entity.AgentChatHistoryEntity">
      <!--@mbg.generated-->
      <!--@Table ai_agent_chat_history-->
      <id column="id" jdbcType="BIGINT" property="id" />
      <result column="mac_address" jdbcType="VARCHAR" property="macAddress" />
      <result column="agent_id" jdbcType="VARCHAR" property="agentId" />
      <result column="session_id" jdbcType="VARCHAR" property="sessionId" />
      <result column="sort" jdbcType="BIGINT" property="sort" />
      <result column="chat_type" jdbcType="TINYINT" property="chatType" />
      <result column="content" jdbcType="VARCHAR" property="content" />
      <result column="audio" jdbcType="LONGVARCHAR" property="audio" />
      <result column="audio_url" jdbcType="VARCHAR" property="audioUrl" />
      <result column="created_at" jdbcType="TIMESTAMP" property="createdAt" />
      <result column="updated_at" jdbcType="TIMESTAMP" property="updatedAt" />
    </resultMap>
  ```

  `type`对应着`Entity`类，相应的里面的< column >就是`Entity`里面的值。

  这里就对应着把SQL获取的结果转换成对应的Entity Java对象。

  - <sql id="">

  ```xml
  <sql id="Base_Column_List">
      <!--@mbg.generated-->
      id, mac_address, agent_id, session_id, sort, chat_type, content, audio, audio_url, 
      created_at, updated_at
    </sql>
  ```

  

  

1. `@Mapper` 是什么？

   这是一个标记注解，用于标识该接口为 MyBatis 的 Mapper 组件，便于 Spring 进行依赖注入和 MyBatis 生成代理实现类。

   

2. `import com.baomidou.mybatisplus.core.mapper.BaseMapper;` 这里的`BaseMapper`里面具体干了什么事？

   `public interface DeviceDao extends BaseMapper<DeviceEntity>` 这里`DeviceDao`就会拥有基础的BaseMapper一样的能力，查阅BaseMapper官网: https://github.com/baomidou/mybatis-plus/blob/3.0/mybatis-plus-core/src/main/java/com/baomidou/mybatisplus/core/mapper/BaseMapper.java，它提供一组通用数据库 CRUD 方法。你可以理解成：只要你的 DAO 继承了 `BaseMapper<Entity>`，就自动拥有这些能力：

   ```java
   insert(entity)
   deleteById(id)
   updateById(entity)
   selectById(id)
   selectOne(wrapper)
   selectList(wrapper)
   selectPage(page, wrapper)
   ```

   比如`DeviceDao`在项目中的使用方法就是可以直接看出是在进行SQL操作：

   - `deviceDao.selectList(wrapper);`
   - `deviceDao.updateById(device);`

   `DeviceDao` 拥有 `BaseMapper` 提供的基础 `CRUD`；

   这些 `CRUD` 操作的是 `DeviceEntity`；

   `DeviceEntity` 映射到 `ai_device` 表。

   <!--这里`deviceDao`继承了`BaseMapper`的能力，但是`DeviceDao.xml`里面的`Sql`语句与BaseMapper的能力冲突吗？xml文件里面的SQL操作语句是在什么时候执行的？-->

   `DeviceDao.xml` 自定义SQL

   `BaseMapper<DeviceEntity>` 提供的是这些通用方法：

   ```
   insert(entity)
   selectById(id)
   selectOne(wrapper)
   selectList(wrapper)
   updateById(entity)
   deleteById(id)
   ```

   而 `DeviceDao.xml` 里定义的是：

   ```
   getAllLastConnectedAtByAgentId(agentId)
   ```

   

   

3. DeviceDao.java里面的`@Mapper` 是什么？用BaseMapper, xxxEntity定义了xxxDao，这里为什么用到了Entity？

   创建一个操作 `ai_device` 表的 DAO；输入/输出对象是 `DeviceEntity`；基础增删改查由 `MyBatis-Plus` 自动提供

   etc.

   `List<AgentPluginMapping> list = agentPluginMappingMapper.selectPluginsByAgentId(agentId);`

   `AgentPluginMapping`: Entity 

   `agentPluginMappingMapper`: Dao - Interface

   `selectPluginsByAgentId`: Interface里面的方法(函数)

4. XML 方法是怎么被调用的？

   在Service里面会调用Dao，Dao之后的.select就是在调用XML。

   比如 `List<AgentPluginMapping> list = agentPluginMappingMapper.selectPluginsByAgentId(agentId);` 这里的`selectPluginsByAgentId`就是对应着XML里面的

   ```xml
   <select id="selectPluginsByAgentId" resultMap="AgentPluginWithCodeMap">
     ...
   ```

5. `List<AgentPluginMapping> list = agentPluginMappingMapper.selectPluginsByAgentId(agentId);`

   `AgentPluginMapping`: Entity 

   `agentPluginMappingMapper`: Dao - Interface

   `selectPluginsByAgentId`: Interface里面的方法(函数)

   就拿这里举例，`AgentPluginMapping`(`xiaozhi-esp32-server/main/manager-api/src/main/java/xiaozhi/modules/agent/entity/AgentPluginMapping.java`)具体读XML里面的语句做了什么样的处理？比如经过`selectPluginsByAgentId`的数据是什么样的？在变成`List< AgentPluginMapping >`后又是什么样的？

   

   对应着之前的XML文件里面的 `< resultMap id="" type="" >` 语句。

   ```xml
   <resultMap id="BaseResultMap" type="xiaozhi.modules.agent.entity.AgentPluginMapping">
           <id property="id" column="id" jdbcType="BIGINT"/>
           <result property="agentId" column="agent_id" jdbcType="VARCHAR"/>
           <result property="pluginId" column="plugin_id" jdbcType="VARCHAR"/>
           <result property="paramInfo" column="param_info" jdbcType="VARCHAR"/>
       </resultMap>
   ```

   比如这里的 `< resultMap >`就是对`Entity`进行操作。这也就解释了为什么整个定义语句的开头使用了`Entity`为对象的类名

   ```java
   @Data
   @TableName(value = "ai_agent_plugin_mapping")
   @Schema(description = "Agent与插件的唯一映射表")
   public class AgentPluginMapping implements Serializable {
       /**
        * 主键
        */
       @TableId(type = IdType.ASSIGN_ID)
       @Schema(description = "映射信息主键ID")
       private Long id;
   ```

6. 在Dao里面，发现两种不同的import。

   在`AgentTemplateDao.java`中，`import com.baomidou.mybatisplus.core.mapper.BaseMapper;`

   在`AgentContextProviderDao.java`中，`import xiaozhi.common.dao.BaseDao;`

   然而在`BaseDao.java`中，`public interface BaseDao<T> extends BaseMapper<T>`

   这两者之间有什么区别？

   `BaseDao.java`目前没有新增任何功能，所以这里`extends BaseMapper`和`extends BaseDao`没有区别。但是这样写的目的是，如果在定义/新增功能`BaseDao.java`之后，在继承`BaseDao`就会与继承`BaseMapper`有区别了。

7. 



#### <u>MyBatis plus</u>

主要被引用于 `service`, `entity`, dto, dao





#### Services







#### Controller





### 数据库



<!--“在MySQL数据库中持久化存储系统配置，例如用户选择的AI服务提供商、API密钥、设备参数、插件设置等。”给我讲讲这里的AI服务提供商、API密钥、设备参数、插件设置的读取和写入的情况。比如用户每次登录时，具体什么时候读取mysql里面的配置？是在登录时就读取还是在进入配置网页时读取？还是在什么时候读取？然后什么情况下写入？给我展示所有的源代码。-->

```
Liquibase
manager-api 启动时由 Spring Boot 自动触发。
它读取 changelog 文件，对 MySQL 执行建表、改表、建索引、插入初始数据等“数据库结构/初始化”操作。
```

```
MyBatis-Plus
manager-api 运行期间被业务代码调用。
manager-web、xiaozhi-server、设备端不会直接调用 MyBatis-Plus，也不会直接改 MySQL。
它们通过 HTTP/WebSocket 触发 manager-api 的 Controller/Service，最后由 manager-api 内部的 MyBatis-Plus/MyBatis 执行 SQL 修改数据库。

通过 manager-api 的 Controller -> ServiceImpl -> DAO/Mapper -> MyBatis-Plus/MyBatis -> MySQL
```



如果 Dao.java 里声明了额外的自定义方法，这些方法的 SQL 可以写在 mapper/*.xml 里。

`mapper/*.xml` 是给 `Dao.java` 中自定义数据库方法提供 SQL 实现；基础 CRUD 通常由 MyBatis-Plus 的 `BaseMapper` 自动提供，超出基础 CRUD 或想手写控制的 SQL，就可以放到 XML 里。



#### .sql文件是怎么执行的？





#### 数据库与后端的映射流程

数据库表结构
    ↓ 开发者根据表结构写 Entity 类
Java Entity 类
    ↓ MyBatis-Plus 根据 Entity 生成 SQL
MySQL 表



<u><!--“在MySQL数据库中持久化存储系统配置，例如用户选择的AI服务提供商、API密钥、设备参数、插件设置等。”给我讲讲这里的AI服务提供商、API密钥、设备参数、插件设置的读取和写入的情况。比如用户每次登录时，具体什么时候读取mysql里面的配置？是在登录时就读取还是在进入配置网页时读取？还是在什么时候读取？然后什么情况下写入？给我展示所有的源代码。--></u>



```java
		SysUserDTO userDTO = sysUserService.getByUsername(login.getUsername());

    config.put("enableMobileRegister", sysParamsService
        .getValueObject(Constant.SysMSMParam.SERVER_ENABLE_MOBILE_REGISTER.getValue(), Boolean.class));

    config.put("beianIcpNum", sysParamsService.getValue(Constant.SysBaseParam.BEIAN_ICP_NUM.getValue(), true));
    config.put("beianGaNum", sysParamsService.getValue(Constant.SysBaseParam.BEIAN_GA_NUM.getValue(), true));
    config.put("name", sysParamsService.getValue(Constant.SysBaseParam.SERVER_NAME.getValue(), true));
// 性能问题
```



### Xiaozhi-server (Python)

#### OTA

OTA怎么来的？

`esp32`发`http post`给后端(manager-api,java)，后端通过暴露接口`@RequestMapping("/ota/")`来接受http JSON格式请求

`cJSON_Parse`用来解析c++解析不了的JSON格式的。

- OTA准备阶段
  - 准备URL：读取 OTA 接口地址
  - 准备Header：设置 Device-Id、Client-Id、Content-Type
  - 准备Body：生成设备 JSON 并放进 HTTP body
- 发送HTTP请求 `http->Open(method, url)`
- 接收状态码 `http->GetStatusCode()`
- 接收响应body `http->ReadAll()`
- 解析响应JSON `c_JSON_Parse()`



```
ESP32 启动
    │
    ▼
Application::Start() ──► CheckNewVersion(ota)
    │
    ▼
Ota::CheckVersion()  [ota.cc]
    │
    ├── 构造 URL:  CONFIG_OTA_URL / NVS "ota_url"
    ├── 构造 Header: Device-Id / Client-Id / User-Agent / Content-Type
    ├── 构造 Body: Board::GetJson()  的大 JSON
    └── 调用 http->Open("POST", url)
    │
    ▼
HTTP POST /xiaozhi/ota/  ──►  Java 智控台
    │
    ▼
OTAController.checkOTAVersion()  [OTAController.java]
    │
    ▼
DeviceServiceImpl.checkDeviceActive()  [DeviceServiceImpl.java]
    │
    ├── 查 MySQL 设备是否已绑定
    ├── 生成激活码 / 写入 Redis
    ├── 查 OTA 固件 / 生成下载 URL
    ├── 读取 server.websocket / server.mqtt_gateway 配置
    └── 构造 DeviceReportRespDTO
    │
    ▼
返回 JSON 响应
    │
    ▼
ESP32: http->ReadAll() ──► cJSON_Parse()
    │
    ├── server_time  ──► settimeofday()
    ├── mqtt         ──► Settings("mqtt")    ──► 选 MqttProtocol
    ├── websocket    ──► Settings("websocket") ──► 选 WebsocketProtocol
    ├── activation   ──► 显示激活码
    └── firmware     ──► ota.StartUpgrade() ──► Reboot()
```





后端OTA接口返回给`ota.cc`一个Response:

```json
{
  status: 200
  Header: {Content-Type: application/json}
  Body：{一段 JSON 字符串...}
}
ota.cc 里的 data = http->ReadAll()
  读取的是第 3 部分：HTTP Body
```

ESP32 `ota.cc` ----HTTP `POST`----> java manager-api `OTAController.java` ----HTTP `Response`----> ESP32 `ota.cc`



##### OTA URL -> OTA地址

就是在配网页面里面要填写的那个ota地址，在服务器稳定后，就直接将ota写死

这里的逻辑：如果wifi配网页面的ota配置栏为空，也就是用户端用HTTP POST为空；就直接使用 `CONFIG_OTA_URL`作为OTA地址。具体提逻辑代码如下：

```cpp
# xiaozhi-esp32-music-1.9.2/main/ota.cc
std::string Ota::GetCheckVersionUrl() {
    Settings settings("wifi", false);
  	// 通过wifi模块来获取 OTA URL 字符串(JSON HTTP POST),所以下面是用GetString来接收JSON
    std::string url = settings.GetString("ota_url");
    if (url.empty()) {
      	// 如果设备本地没有保存过 ota_url，就使用固件编译时默认写进去的 OTA 地址。
        url = CONFIG_OTA_URL;
    }
    return url;
}
```

`xiaozhi-esp32-music-1.9.2/components/78__esp-wifi-connect/wifi_configuration_ap.cc`



绑定成功后，设备后续会通过 OTA 拿到 WebSocket 地址和 token。









#### Websocket

(网络)监听：Python 服务端打开一个端口，等待 ESP32 设备主动连进来





真正提供 WebSocket 服务的是 Python 的 xiaozhi-server:

[/Users/gecko/Desktop/xiaoxin/xiaozhi-esp32-server/main/xiaozhi-server/core/websocket_server.py](/Users/gecko/Desktop/xiaoxin/xiaozhi-esp32-server/main/xiaozhi-server/core/websocket_server.py)



##### OTA与Websocket的关系

- ESP32通过http访问OTA接口

- OTA接口返回JSON，里面里面返回的websocket包含两个字段

1. websocket地址
2. token 
   - 生成 `DeviceServiceImpl.java.generateWebSocketToken`
   - Python 端验证 token `xiaozhi-server/core/auth.py.verify_token`

- ESP32保存websoeket配置，之后用这个websocket.url建立长连接：传输语音、文字、TTS音频



##### websocket接收OTA里面的Websocket配置

ESP32端 `ota.cc` 里解析 OTA response JSON。

```cpp
cJSON *websocket = cJSON_GetObjectItem(root, "websocket");
```

如果是字符串就保存

```json
{
  "url": "ws://your-server:8000/xiaozhi/v1/",
  "token": "signature.timestamp"
}
```

于是以上url和token就会被保存进ESP32本地配置



##### ESP32 什么时候决定使用 WebSocket？

设备启动后，`application.cc` 会先检查 OTA

```cpp
Ota ota;
CheckNewVersion(ota);
```

```cpp
if (ota.HasMqttConfig()) {
    protocol_ = std::make_unique<MqttProtocol>();
} else if (ota.HasWebsocketConfig()) {
    protocol_ = std::make_unique<WebsocketProtocol>();
} else {
    protocol_ = std::make_unique<MqttProtocol>();
}
```

```tex
如果 OTA 返回 mqtt 配置：优先用 MQTT
否则如果 OTA 返回 websocket 配置：用 WebSocket
否则默认用 MQTT
```



##### ESP32 怎样使用 WebSocket 配置连接服务器？

`websocket_protocol.cc`

```cpp
bool WebsocketProtocol::OpenAudioChannel()
```

先读取 `GetString` OTA保存的配置

```cpp
Settings settings("websocket", false);
std::string url = settings.GetString("url");
std::string token = settings.GetString("token");
int version = settings.GetInt("version");
```

也就是说：

- `ota.cc` 保存 websocket的url/token
- `websocket_protocol.cc` 读取 websocket的url/token

然后把 token 放进 WebSocket 连接 Header

```cpp
if (!token.empty()) {
    if (token.find(" ") == std::string::npos) {
        token = "Bearer " + token;
    }
    websocket_->SetHeader("Authorization", token.c_str());
}
```

继续设置设备身份：

```cpp
websocket_->SetHeader("Protocol-Version", std::to_string(version_).c_str());
websocket_->SetHeader("Device-Id", SystemInfo::GetMacAddress().c_str());
websocket_->SetHeader("Client-Id", Board::GetInstance().GetUuid().c_str());
```

连接：

```cpp
websocket_->Connect(url.c_str())
```

这一步才是真正建立 WebSocket 长连接。







##### Websocket服务端/客户端 流程

1. xiaozhi-server 启动 WebSocket 服务端（后台显示Websocket地址）
2. 管理员/部署配置把 WebSocket 地址写入 manager-api 的 server.websocket 参数（Web端的参数管理平台）
3. ESP32 通过 OTA 请求 manager-api
4. manager-api 把 server.websocket 放进 OTA JSON 返回给 ESP32
5. ESP32 保存 websocket.url/token
6. ESP32 创建 WebSocket 客户端，连接 xiaozhi-server



```tex
1. Python xiaozhi-server 启动 WebSocket 服务端
   app.py -> WebSocketServer.start()
   对外地址类似：
   ws://服务器IP:8000/xiaozhi/v1/

2. 这个地址被配置到 manager-api 的系统参数 server.websocket
   数据库表：sys_params
   param_code: server.websocket
   param_value: ws://服务器IP:8000/xiaozhi/v1/

3. ESP32 启动后先请求 OTA
   ESP32 ota.cc
   -> HTTP POST /ota/
   -> manager-api OTAController

4. manager-api 从 sys_params 读取 server.websocket
   DeviceServiceImpl.java:223

5. manager-api 把 websocket.url/token 放进 OTA JSON 响应
   {
     "websocket": {
       "url": "ws://服务器IP:8000/xiaozhi/v1/",
       "token": "signature.timestamp"
     }
   }

6. ESP32 ota.cc 读取 HTTP 响应，解析 websocket 字段
   保存到本地 Settings("websocket")

7. ESP32 WebsocketProtocol 读取本地保存的 url/token
   创建 WebSocket 客户端
   带上 Device-Id / Client-Id / Authorization
   连接 xiaozhi-server

8. xiaozhi-server 接收连接
   websocket_server.py
   校验 token
   创建 ConnectionHandler
   后面开始传输 JSON 控制消息和音频 bytes
```



#### 是否使用manager-api？

xiaozhi-server python 在`config.yaml`中自带了默认配置。

Python 端配置加载逻辑：

`xiaozhi-esp32-server/main/xiaozhi-server/config/config_loader.py`

```python
if custom_config.get("manager-api", {}).get("url"):
 
# 如果 data/.config.yaml 里配置了 manager-api.url
# 就从 Java manager-api 获取配置
```

#### MQTT





#### <u>上下文 && 用户记忆</u>

1. <!--"管理多轮对话中的上下文信息和用户记忆，以提供连贯的交互体验。" ->  如何实现？-->
2. 各个厂商的接口是怎么实现的？在`providers`文件夹下有各个工具(比如llm, tts, asr)的文件夹，每个工具的文件夹里面都有对应的厂商的.py文件接口，这写接口是如何实现的？实现的逻辑是什么？比如现在又openai的`provider`是怎么实现的？有什么模板吗？拿`xiaozhi-esp32-server/main/xiaozhi-server/core/providers/llm/openai/openai.py`举例，加入现在有一个新的模型厂商，我该怎么编写providers里面的`.py`文件？
3. 



## 工程化与高级后端层

这部分适合你后面慢慢学，用于面试和生产部署。

| 知识点   | 在本项目中的意义                             |
| :------- | :------------------------------------------- |
| 高并发   | 多台 ESP32 同时连接 WebSocket                |
| 长连接   | WebSocket/MQTT 持续在线                      |
| 异步 IO  | Python 同时处理多个设备连接                  |
| 分布式   | 前端、Java 后端、Python 服务、数据库分开部署 |
| 负载均衡 | 多个服务实例分摊请求                         |
| 服务发现 | 多个服务如何找到彼此                         |
| 消息队列 | 异步处理任务，削峰填谷                       |
| 日志系统 | 排查设备、用户、模型调用问题                 |
| 监控告警 | 发现服务异常、连接数过高                     |
| 权限系统 | 不同用户能访问不同数据                       |
| 数据备份 | 防止 MySQL 数据丢失                          |
| 灰度发布 | 新版本逐步上线                               |
| 容器化   | Docker 部署服务                              |
| CI/CD    | 自动测试、自动部署                           |






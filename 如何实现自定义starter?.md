#### 版本修订记录：

| 版本 | 日期  |  修改内容 |  作者 |
| :------------ | :------------ | :------------ | :------------ |
| 1.0 |  2021-02-20 | 初始版 | knight  |

## 目录
### <a href="#1">自定义starter</a>
### <a href="#2">测试</a>


## 背景
springboot相比spring配置简单很多，其核心在于spring-boot-starter, 在使用spring-boot来搭建一个项目时, 只需要引入官方提供的starter, 就可以直接使用, 免去了各种配置, 用起来很是方便。

#### 那么，starter是如何实现的呢？
接下来带大家一步一步手写一个自己的spring-boot-starter。



## <a name="1">自定义starter</a>
##### 1. 创建一个springboot项目，这里以format-spring-boot-starter为例。
```java
<groupId>cn.norshtein</groupId>
<artifactId>format-spring-boot-starter</artifactId>
<version>0.0.1-SNAPSHOT</version>
<name>format-spring-boot-starter</name>
<description>提供格式化模板</description>
```
添加如下依赖：
```java
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter</artifactId>
	<version>2.3.1.RELEASE</version>
	<scope>compile</scope>
</dependency>
<dependency>
	<groupId>org.projectlombok</groupId>
	<artifactId>lombok</artifactId>
	<optional>true</optional>
</dependency>
```

##### 2. 添加格式化处理器
处理器接口，仅定义了process一个方法：

```java
public interface FormatProcessor {
    <T> String process(T obj);
}
```
处理器实现，这里仅列出两种：json和toString：

*json格式化器*:
```java
public class JsonFormatProcessor implements FormatProcessor {
    @Override
    public <T> String process(T obj) {
        return "JsonFormatProcessor: " + JSON.toJSONString(obj);
    }
}
```
*toString格式化器*:
```java
public class StringFormatProcessor implements FormatProcessor{
    @Override
    public <T> String process(T obj) {
        return "StringFormatProcessor: " + Objects.toString(obj);
    }
}
```
注意：使用json格式化器，需要在pom.xml添加依赖：
```java
<dependency>
	<groupId>com.alibaba</groupId>
	<artifactId>fastjson</artifactId>
	<version>1.2.69</version>
	<scope>compile</scope>
	<optional>true</optional>
</dependency>
```
optional=true，代表该依赖不会传递到使用到该starter的项目中。
##### 3. 创建格式化处理器配置类
格式化处理器配置类中包含了前面创建的格式化处理器，如下：
```java
@Configuration
public class FormatConfig {
    @Bean
    @Primary
    @ConditionalOnMissingClass("com.alibaba.fastjson.JSON")
    public FormatProcessor stringProcessor(){
        return new StringFormatProcessor();
    }

    @Bean
    @ConditionalOnClass(name = "com.alibaba.fastjson.JSON")
    public FormatProcessor jsonProcessor(){
        return new JsonFormatProcessor();
    }
}
```
@ConditionalOnMissingClass: 当不存在某个类则初始化该bean
@ConditionalOnClass: 当存在某个类则初始化该bean

当客户端项目（指使用该starter的项目）中有依赖fastjson时，加载jsonProcessor，否则加载stringProcessor。

##### 4. 自定义格式化属性
```java
@Data
@ConfigurationProperties(prefix = FormatProperties.FORMAT_PROPERTY_PREFIX)
public class FormatProperties {
    static final String FORMAT_PROPERTY_PREFIX = "format.config";
    private String type;
    private String name;

    @Override
    public String toString() {
        return "FormatProperties{" +
                "type='" + type + '\'' +
                ", name='" + name + '\'' +
                '}';
    }
}
```
##### 5. 添加格式化模板
FormatTemplate类似于JdbcTemplate、RedisTemplate，可以隐藏内部具体实现，提供统一的API给客户端调用。
```java
public class FormatTemplate {
    private FormatProperties properties;
    private FormatProcessor processor;

    public FormatTemplate(FormatProperties properties, FormatProcessor processor) {
        this.properties = properties;
        this.processor = processor;
    }

    public <T> String doFormat(T obj){
        return "Begin format:<br>"
                + processor.process(properties) + "<br>"
                + processor.process(obj) + "<br>"
                + "End format.";
    }
}
```
模板类有个*doFormat(T obj)*方法，作用是将配置信息和待格式化对象一起格式化输出。

##### 6. 实现自动装配
1. 创建一个配置类，初始化模板类，如下：
```java
@EnableConfigurationProperties(FormatProperties.class) // 引入自定义属性
@Import(FormatConfig.class) // 引入配置（包含格式化处理器Bean）
@Configuration
public class FormatAutoConfiguration {
    	@Bean
    	public FormatTemplate formatTemplate(FormatProperties formatProperties, FormatProcessor formatProcessor){
        	return new FormatTemplate(formatProperties, formatProcessor);
    	}
}
```
2. 在resource/META-INF目录下，创建 ```spring.factories```文件，添加如下内容:
```
org.springframework.boot.autoconfigure.EnableAutoConfiguration=cn.norshtein.format.starter.configuration.FormatAutoConfiguration
```
注意：客户端项目中，需要在主类添加 @EnableAutoConfiguration 才可以实现starter的自动装配，不过@SpringBootApplication已经包含该注解。
###### springboot启动时会扫描jar包中的该文件，然后加载FormatAutoConfiguration配置类。

##### 7. 实现配置参数提示
我们在application.properties文件中添加spring配置时，会有相应的提示，如下：

![application.properties配置提示](images/a.png)

这个实现起来比较简单，按如下操作即可：
1. 在resource/META-INF目录下，创建```additional-spring-configuration-metadata.json```

2. 添加如下内容：
```json
{
  "groups": [
    {
      "sourceType": "cn.norshtein.format.starter.configuration.FormatProperties",
      "name": "format.config",
      "type": "cn.norshtein.format.starter.configuration.FormatProperties"
    }
  ],
  "properties": [
    {
      "sourceType": "cn.norshtein.format.starter.configuration.FormatProperties",
      "name": "format.config.type",
      "type": "java.lang.String",
      "description": "格式化类型"
    },
    {
      "sourceType": "cn.norshtein.format.starter.configuration.FormatProperties",
      "name": "format.config.name",
      "type": "java.lang.String",
      "description": "格式化名称"
    }
  ]
}
```
其中groups对应参数的类目，properties对应具体的参数。sourceType指包含该属性对应字段的类，type指该属性的类型。

3. 在pom.xml中添加```additional-spring-configuration-metadata.json```的处理器：
```java
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-configuration-processor</artifactId>
	<optional>true</optional>
</dependency>
```

4. 在客户端项目的application.properties（application.yml同理）中添加该属性，效果如下：

![application.properties配置提示](images/b.png)

至此，starter实现完成。


## <a name="2">测试</a>
1. 创建测试项目，starter-test
```
<groupId>cn.norshtein</groupId>
<artifactId>starter-test</artifactId>
<packaging>jar</packaging>
```
2. 添加如下依赖：
```java
<dependency>
        <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
		<dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
        </dependency>
		<!--    格式化starter    -->
        <dependency>
            <groupId>cn.norshtein</groupId>
            <artifactId>format-spring-boot-starter</artifactId>
            <version>0.0.1-SNAPSHOT</version>
        </dependency>
```
3. 在application.properties添加如下配置：
```java
server.port=8081
format.config.name=json-formater
format.config.type=JSON
```
4. 添加测试用的实体类和controller
```java
@Data
public class UserInfo {
    private String name;
    private int age;

    @Override
    public String toString() {
        return "UserInfo{" +
                "name='" + name + '\'' +
                ", age=" + age +
                '}';
    }
}
```
```java
@RestController
@RequestMapping("/format")
public class FormatController {
    @Autowired
    private FormatTemplate formatTemplate;

    @RequestMapping("/process")
    public String process(){
        UserInfo userInfo = new UserInfo();
        userInfo.setName("norshtein");
        userInfo.setAge(18);
        return formatTemplate.doFormat(userInfo);
    }
}
```
5. 启动项目，访问地址：http://localhost:8081/format/process
输出如下：
```
Begin format:
StringFormatProcessor: FormatProperties{type='JSON', name='json-formater'}
StringFormatProcessor: UserInfo{name='norshtein', age=18}
End format.
```
6. 添加fastjson依赖，重启项目，再次访问 http://localhost:8081/format/process
输出如下：
```
Begin format:
JsonFormatProcessor: {"name":"json-formater","type":"JSON"}
JsonFormatProcessor: {"age":18,"name":"norshtein"}
End format.
```
可以看到FormatTemplate根据是否存在fastjson依赖，自行选择了合适的格式化处理器。
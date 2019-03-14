**springboot集成mybatis进行SQL日志打印**

如果配置文件为properties格式时，需在配置文件中配置如下属性即可：

logging.level.com.test.dao=debug

com.test.dao 为所需要调试打印SQL的文件包，相当于 com.test.dao.* ，dao包下所有的文件只要有涉及的增删改查SQL语句都会打印到控制台。

如果配置文件给yml格式时，配置属性如下：

logging:
 level:
  com.test.dao:debug
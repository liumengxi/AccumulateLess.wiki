# SpringBoot 多环境配置文件(dev、test、prod)配置
**properties配置文件格式**

在SpringBoot开发环境中，配置文件名称需要满足 application-{profile}.properties格式。其中，{profile}表示环境名称。例如:

 1. application-dev.properties   表示开发环境配置文件
 2. application-test.properties  表示测试环境配置文件
 3. application-prod.properties  表示生产环境配置文件

![](https://raw.githubusercontent.com/wiki/liumengxi/AccumulateLess/images/1.png)

具体springboot应用会加载哪一个配置文件，可以在application.properties配置文件中设置。

![](https://raw.githubusercontent.com/wiki/liumengxi/AccumulateLess/images/2.png)

上述spring.profiles.active=daily 配置表明springboot应用启动时需要加载 application-daily.properties 日常环境的配置文件

根据application.properties可以任意切换环境，不用在部署应用时再修改配置文件。






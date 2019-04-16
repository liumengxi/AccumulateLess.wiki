### springboot项目引用本地jar包

1、首先在resources目录下建立lib目录，引用所需的jar文件。如下图：

![](https://raw.githubusercontent.com/wiki/liumengxi/AccumulateLess/images/lib.png)

2、在pom文件中定义本地jar的引用

![](https://raw.githubusercontent.com/wiki/liumengxi/AccumulateLess/images/4.png)

**注意:引用本地jar文件<scope>标签值须指定system，${project.basedir}为系统指定路径。systemPath为本地jar文件的真实路径**

### 如何把项目打成jar，同时把本地jar包也引入进去

直接在maven的pom里给springboot的打包插件引入一下参数就行

`<includeSystemScope>true</includeSystemScope>`

如下图:

![](https://raw.githubusercontent.com/wiki/liumengxi/AccumulateLess/images/5.png)



### 当在idea中导入maven项目时，不能自动识别pom文件

解决方法： 
1.右键pom.xml文件，选择” add as maven project”,即可自动导入pom所依赖的jar包

另外刷新Maven配置的方法为：

（1）右键单击项目；

（2）在弹出菜单中选择Maven->Reimport菜单项。

此时，IDEA将通过网络自动下载相关依赖，并存放在Maven的本地仓库中。另外，可以将Maven的刷新设置为自动，配置方法为：

（1）单击File|Setting菜单项，打开Settings选项卡；

（2）在左侧的目录树中，展开Maven节点；

（3）勾选Import Maven projects automatically选择项。

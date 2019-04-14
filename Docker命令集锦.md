## Docker常用命令积累

docker images  查看当前宿主机的所有镜像

docker images ubuntu 根据仓库名列出镜像

docker images ubuntu 14.04 指定仓库名和标签

docker start 容器名称(或容器ID)  例: docker start redis:3.2(或容器ID)  启动容器

docker restart 容器名称(或容器ID)  例: docker restart redis:3.2(或容器ID)  重启容器

docker stop 容器名称(或容器ID)  例: docker stop redis:3.2(或容器ID)  停止容器

docker build -t webservice . 表示使用当前目录下的DockerFile来生成镜像，-t参数的值表示镜像的tagname，如果DockerFile在当前路径下则使用.，如果不在当前路径下则使用相对路径。




### docker模式
为了标准化运行环境，特采用docker，请先安装docker！
#### db容器
1. 创建db容器
> docker run -P -d -v <宿主目录>:/db_data --name xquant-db mongo
2. 进入db容器
> docker exec -i -t xquant-db /bin/bash  
3. 退出db容器
> exit

#### xquant容器
1. 创建xquant镜像
> cd xquant/docker  
  docker build -t "xquant:v0.0.1" .
##### 交互式
1. 第一次
> docker run -i -t -v <宿主目录>:/xquant --name xquant dd1e3f6e2749 /bin/bash  
3. 第二次及以后
> docker start xquant  
  docker attach xquant
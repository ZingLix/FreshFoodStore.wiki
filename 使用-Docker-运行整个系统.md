本项目前后端分离，分别有各自的 Docker 镜像（[前端](https://hub.docker.com/r/zinglix/freshfoodstore-fe)和[后端](https://hub.docker.com/r/zinglix/freshfoodstore)），你可以通过本文了解如何将整个系统一同构建起来。

# 预先准备

你必须准备好用于后端的 `application.properties` 中数据库部分。

# nginx 配置

前端的页面是由 nginx 的镜像进行分发的，所以你需要做的就是让该 nginx 同时能够处理后端请求，因此我们需要修改 nginx 的配置文件。

```
server{
        listen 80;
        server_name localhost;

        location / {
            root /usr/share/nginx/html;
            index index.html index.htm;
            try_files $uri /index.html;
        }

        set $target http://freshfoodstore-be:8080;
        resolver 127.0.0.11 valid=10s;

        location /api {
            proxy_pass $target;
        }
        location /upload {
            proxy_pass $target;
        }
}
```

## Docker 配置

之后我们就需要修改 `docker-compose.yml`。

```
version: '3'
services:
  frontend:
    image: zinglix/freshfoodstore-fe:latest
    container_name: freshfoodstore-fe
    volumes:
      - "./nginx.conf:/etc/nginx/conf.d/default.conf"   # 映射新的配置文件
      - "img:/usr/share/nginx/html/img"   # 映射新的配置文件
    ports:
      - 5000:80       # 映射端口
    networks:
      - net           # 将两个容器通过网络相连
  backend:
    image: zinglix/freshfoodstore:latest
    container_name: freshfoodstore-be
    volumes:
      - ./application.properties:/config/application.properties   # 映射 application.properties
      - img:/img       # 映射 img 路径
    networks:
      - net
      - mysql_default     # 根据情况设置数据库，这里是连入数据库所在的 network
    expose:
      - 8080
networks:
  net:
  mysql_default:
    external: true
volumes:
  img: ./data/img/
```

之后运行 `docker-compose up -d` 即可。
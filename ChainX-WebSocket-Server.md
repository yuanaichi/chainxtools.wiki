### 下载最新节点程序
https://github.com/chainx-org/ChainX/releases/tag/v1.0.1

### 启动同步节点

#### 配置同步节点配置文件  config.json

```json
{
    "validator": false,
    "rpc-external": false, 
    "ws-external": true, // 开启ws服务
    "log": "info,runtime=info",
    "name": "ChainXTools", //改为自己的节点名字
    "port": 20222,
    "ws-port": 8087, // ws 服务端口号
    "rpc-port": 8086,
    "pruning": "archive",
    "base-path": "/data/chainx/data",
    "other-execution": "NativeElseWasm",
    "syncing-execution": "NativeElseWasm",
    "block-construction-execution": "NativeElseWasm",
    "bootnodes": []
}
```
上面3行注释自己去掉

#### 启动同步节点
```
nohup ./chainx --config=$(pwd)/config.json > chainx.log 2>&1 &
```

目前数据大小20G已上， 同步数据需要很长时间，如果你有备份数据可以使用部分数据

节点服务启动后，就会在配置的端口(默认 8087)上开启WS服务， 理论上就可以对外提供服务了

**桌面钱包不需要https 和 域名支持  您可以使用自己的ip 和端口好提供服务 例如 _ws://1.2.12.2:8087_， 如果不提供域名 可以直接跳过配置域名步骤**

如果你有域名可以配置通过域名访问WS服务（国内服务必须备案）

### 配置域名

#### 安装nginx

```
sudo apt-get install nginx
``` 
#### 配置nginx

创建 /etc/nginx/sites-available/chainx-ws.conf 配置文件

配置文件内容为：
```
server
{
    listen 80;
    server_name ws.chainxtools.com; # 改为自己的域名

    location / {
        proxy_pass http://127.0.0.1:8087; # 端口号同chainx 配置文件中 ws-port 默认 8087
        proxy_set_header   Host  $host;
    }
}
```

执行如下命令将 chainx-ws.conf 软链接到 sites-enabled 下

```
ln -s /etc/nginx/sites-available/chainx-ws.conf  /etc/nginx/sites-enabled
```

#### 配置https 服务 

我们使用**letsencrypt**免费https 服务，此服务3个月自动到期 到期再续租即可

打开  [https://certbot.eff.org/](https://certbot.eff.org/)  在 My HTTP website is running 处 选择你的 **软件** 和 **操作系统**  

Sofware选择nginx 系统选择你对应的系统  ， 然后按照他给的步骤安装即可

安装好后执行如下命令配置 https

```
certbot --authenticator standalone --installer nginx -d ws.chainxtools.com --pre-hook "nginx -s stop" --post-hook "nginx"
```

**ws.chainxtools.com** 改为自己的域名

执行完成后后自动修改 nginx配置 并重启nginx

你可以查看刚才的nginx 配置文件， 里面会多了https的配置 

这样我们就配置好了一个同步节点WS服务

我们可以使用 wss://domain.com 访问ws服务

### 测试WS服务 

打开 chainx wallet 在右上角 点击**配置** 打开配置页面，在节点管理里面添加配置好的节点

节点名称自定义， 节点地址填写  **wss://ws.chainxtools.com** (改为自己的域名)， 非https的使用 ws://

添加好后，会显示在最后一行， 可以看到网络延迟， 最新区块高度， 可以跟其他节点对比高度

**好啦，开始干吧！！！**

**ChainX to da moon**










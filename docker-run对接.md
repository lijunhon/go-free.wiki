> docker run -d --name=v2ray \\ \
-e speedtest=6  -e api_port=2333 -e usemysql=0 -e downWithPanel=0 \\ \
-e node_id=65 -e sspanel_url=https://xxxx.com -e key=mukey  -e MYSQLHOST=数据库ip地址  \\ \
-e MYSQLDBNAME=demo_dbname -e MYSQLUSR=demo_user -e MYSQLPASSWD=demo_dbpassword -e MYSQLPORT=3306 \\ \
--log-opt max-size=10m --log-opt max-file=5 \\ \
--network=host --restart=always \\ \
leedog/sci-v2:go-free> 

数据库对接将usermysql改为1

如果用到tls需要caddy反代的支持

## 安装caddy
> curl https://getcaddy.com | bash`
## 新建 /www/root/index.html
## caddyfile书写
> 域名:443
{
  root /www/root \
  index index.html \
  log ./caddy.log \
  proxy /v2ray 127.0.0.1:10550 { \
    websocket \
    header_upstream -Origin \
  }\
  gzip\
  tls 邮箱 {\
    protocols tls1.2 tls1.3\
    # remove comment if u want to use cloudflare (for DNS challenge authentication)\
    # dns cloudflare\
  }\
}
## 运行caddy
> caddy --conf /etc/caddy/Caddyfile
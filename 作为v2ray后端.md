这里面板设置是节点类型v2ray, 普通端口。 v2ray的API接口默认是2333

支持 tcp,kcp、ws+(tls 由镜像 Caddy或者ngnix 提供,默认是443接口哦)。或者自己调整。

> // ws 示例
xxxxx.com;10550;16;ws;;path=/xxxxx|host=oxxxx.com \

// ws + tls (Caddy 提供)\
xxxxx.com;0;16;tls;ws;path=/xxxxx|host=oxxxx.com|inside_port=10550\
xxxxx.com;;16;tls;ws;path=/xxxxx|host=oxxxx.com|inside_port=10550\



// nat🐔 ws 示例\
xxxxx.com;11120;16;ws;;path=/xxxxx|host=oxxxx.com\

// nat🐔 ws + tls (Caddy 提供)\
xxxxx.com;0;16;tls;ws;path=/xxxxx|host=oxxxx.com|inside_port=10550|outside_port=11120\
xxxxx.com;;16;tls;ws;path=/xxxxx|host=oxxxx.com|inside_port=10550|outside_port=11120\


目前的逻辑是

如果为外部链接的端口是0或者不填，则默认监听本地127.0.0.1:inside_port
如果外部端口设定不是 0或者空，则监听 0.0.0.0:外部设定端口，此端口为所有用户的单端口，此时 inside_port 弃用。
默认使用 Caddy 镜像来提供 tls，控制代码不会生成 tls 相关的配置。Caddyfile 可以在Docker/Caddy_V2ray文件夹里面找到。
Nat🐔，如果要用ws+tls，则需要使用outside_port=xxx，php后端会生成订阅时候，使用outside_port覆盖port部分。 outside_port是内部映射端口， 建议内网和外网的两个端口数值一致。 tcp 配置：
> xxxxx.com;非0;16;tcp;;
kcp 支持所有 v2ray 的 type：
* none: 默认值，不进行伪装，发送的数据是没有特征的数据包。

> xxxxx.com;非0;16;kcp;noop;
* srtp: 伪装成 SRTP 数据包，会被识别为视频通话数据（如 FaceTime）。
>xxxxx.com;非0;16;kcp;srtp;
* utp: 伪装成 uTP 数据包，会被识别为 BT 下载数据。
>xxxxx.com;非0;16;kcp;utp;
* wechat-video: 伪装成微信视频通话的数据包。
>xxxxx.com;非0;16;kcp;wechat-video;
* dtls: 伪装成 DTLS 1.2 数据包。
>xxxxx.com;非0;16;kcp;dtls;
* wireguard: 伪装成 WireGuard 数据包(并不是真正的 WireGuard 协议) 。
>xxxxx.com;非0;16;kcp;wireguard;
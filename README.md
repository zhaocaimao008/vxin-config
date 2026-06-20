# vxin-config

v信 三端（web / 桌面 / 移动）的**远程引导配置**。客户端启动时读取这里的 `config.json`
来决定连哪个 API / Socket / CDN 服务器。

## 换服务器（无需重新编译任何端）

1. 编辑 `config.json`，把 `api` / `socket` / `cdn` 改成新服务器地址
2. `git commit -am "switch server" && git push`
3. jsDelivr 会在几分钟内同步；需要**立即生效**就请求一次清缓存：
   `curl https://purge.jsdelivr.net/gh/zhaocaimao008/vxin-config@main/config.json`

客户端读取地址：
`https://cdn.jsdelivr.net/gh/zhaocaimao008/vxin-config@main/config.json`

> 仓库必须是 **public**，jsDelivr 才能提供服务。
> 字段为空字符串表示「与页面同源的相对路径」（仅 web 端有意义）。

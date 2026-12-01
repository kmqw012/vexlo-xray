# vexlo-xray

在 Vexlo Cloud 上跑一个 xray（VLESS + WebSocket）小节点用的部署包。仓库零密钥：UUID 与 WS 路径在 Vexlo 控制台里以环境变量注入，镜像本身不含任何凭据。

## 文件

- `Dockerfile` — alpine 构建期下载官方 Xray-core，启动时跑 `start.sh`
- `start.sh` — 读环境变量 `PORT`（平台注入，默认 3000）、`UUID`（必填）、`WS_PATH`（默认 /ws），生成 config 后启动 xray；出站屏蔽回国与内网 IP

## Vexlo 侧部署步骤

1. Vexlo 控制台新建应用，连接本 GitHub 仓库（main 分支），构建方式选 Dockerfile。
2. 环境变量加两项：`UUID`、`WS_PATH`（值见本地凭据文件，不进仓库）。
3. 部署后平台分配自动 HTTPS 子域名，节点走 wss 443 接入；实测重点：免费档是否常驻、应用层 WebSocket 是否透传。

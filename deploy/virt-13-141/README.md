# virt-13-141 生产部署与运维手册

本目录为 `virt-13-141`（`13.141.18.185`）定制，与现有 `ai-growth-ops-*` 容器完全隔离：
- 独立 Compose 项目名 `grok2api-prod` 与独立桥接网络 `grok2api_net`
- 独立 SQLite + Memory（不复用业务 MySQL / Redis）
- 仅监听 `127.0.0.1:8000`，通过宿主机 Caddy 暴露 HTTPS
- 容器资源上限（`mem_limit: 1g`、`cpus: "1.5"`）与日志轮转（`20m × 3`）

## 1. 克隆仓库并生成配置

```bash
git clone https://github.com/anzai007/grok2api.git /opt/grok2api
cd /opt/grok2api/deploy/virt-13-141

cp config.prod.example.yaml config.yaml
chmod 600 config.yaml

# 生成密钥（分别写入 config.yaml 的 jwtSecret / credentialEncryptionKey / bootstrapAdmin.password）
openssl rand -hex 32
openssl rand -base64 32
openssl rand -hex 12
```

## 2. 构建并启动

```bash
cd /opt/grok2api/deploy/virt-13-141
docker compose -f docker-compose.prod.yml up -d --build
docker compose -f docker-compose.prod.yml ps
curl -fsS http://127.0.0.1:8000/healthz
```

按需启用 FlareSolverr（用于自动维护 Cloudflare Clearance）：

```bash
docker compose -f docker-compose.prod.yml --profile flaresolverr up -d
```

## 3. 访问管理后台与配置 Caddy 反代

### 管理后台（推荐 SSH 隧道，零公网暴露）

```bash
ssh -L 18000:127.0.0.1:8000 virt-13-141
# 浏览器打开 http://127.0.0.1:18000
```

> 若改为通过独立 HTTPS 域名访问管理后台，请在 `config.yaml` 中将 `auth.secureCookies` 设为 `true`，并启用 BasicAuth 或 IP 白名单。

### 公网 API 反代（按需启用）

将 [Caddyfile.snippet](./Caddyfile.snippet) 中 `grok-api.vidora.top` 段落追加到 `/etc/caddy/Caddyfile`（仅放行 `/v1/*` 与 `/healthz`，后台与 `/api/admin/*` 返回 404），然后验证并重载：

```bash
caddy validate --config /etc/caddy/Caddyfile
systemctl reload caddy
```

## 4. 上线后必做检查

1. 使用初始管理员登录，立即修改密码并从 `config.yaml` 中删除 `bootstrapAdmin` 配置段。
2. **配置出口代理**：`virt-13-141` 机房 IP 访问 `console.x.ai` 会被 Cloudflare 返回 `403`，请在管理端 **设置 → 出口代理** 中配置独立的干净代理节点，避免污染主机 IP 信誉。
3. 确认 **设置 → Grok Web → x-statsig 获取方式** 保持 `关闭`（除非你有可用的签名服务）。
4. 本机业务（`ai-growth-ops` / `persona-core-api`）调用时建议将该网关定位为可降级辅助通道，并保留 fallback。

## 5. 备份（建议加入 crontab）

```bash
mkdir -p /opt/grok2api-backups
chmod 700 /opt/grok2api-backups

# 示例：每天凌晨 03:30 备份 config.yaml 与 SQLite 数据库
30 3 * * * /bin/sh -c 'TS=$(date +\%F_\%H\%M) && cp /opt/grok2api/deploy/virt-13-141/config.yaml /opt/grok2api-backups/config-$TS.yaml && docker exec grok2api-prod cat /app/data/backend.db > /opt/grok2api-backups/backend-$TS.db && find /opt/grok2api-backups -type f -mtime +14 -delete'
```

> 提醒：`credentialEncryptionKey` 一旦写入账号切勿更换，否则备份的 `backend.db` 中加密凭据无法解密。

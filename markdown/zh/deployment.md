# 部署

对外暴露时绑定地址、开启 API Key，并置于 HTTPS 反代之后。

## 对外监听

```bash
export HYPER_ENGINE_API_KEY=$(openssl rand -hex 32)
bash scripts/serve_public.sh

# equivalent:
# HYPER_ENGINE_HOST=0.0.0.0 HYPER_ENGINE_API_KEY=<token> python -m hyper_engine api
```

> **TLS**
> 引擎自身不提供 TLS。跨公网请用 Caddy/Nginx 反代，或 cloudflared / ngrok 隧道。不要把 21121 直接暴露到公网。细节见仓库 docs/guides/DEPLOYMENT.md。

## 反向代理示例

```caddyfile
hyper.example.com {
    reverse_proxy 127.0.0.1:21121
}
```

```nginx
server {
    listen 443 ssl;
    server_name hyper.example.com;
    ssl_certificate     /etc/ssl/hyper.crt;
    ssl_certificate_key /etc/ssl/hyper.key;
    location / {
        proxy_pass http://127.0.0.1:21121;
        proxy_set_header Host $host;
        proxy_read_timeout 600s;   # training can run long
    }
}
```

无公网 IP 时可用：cloudflared tunnel --url http://127.0.0.1:21121 或 ngrok http 21121。

## 部署产物

- deploy/Dockerfile 与 docker-compose.yml
- deploy/hyperagent-engine.service（systemd）
- scripts/serve_public.sh

```bash
cp deploy/.env.example deploy/.env     # set HYPER_ENGINE_API_KEY
docker compose -f deploy/docker-compose.yml up -d --build
docker compose -f deploy/docker-compose.yml logs -f
```

容器以 uid 10001 运行，只读根文件系统，丢弃全部 capability 并设置 no-new-privileges。数据在 /data 卷；健康检查打 /health；端口默认发布到 127.0.0.1，除非改 HYPER_ENGINE_BIND。

## systemd 与备份

deploy/hyperagent-engine.service 头注释说明安装步骤：创建 hyperagent 用户，把代码装到 /opt/HypergraphAgent 的虚拟环境，写入 /etc/hyperagent/engine.env（mode 600）并启用单元。数据在 /var/lib/hyperagent（StateDirectory）。

- 持久数据在 HYPERAGENT_DATA_ROOT（容器内 /data）：数据集、模型工件与 progress.sqlite3。
- progress.sqlite3 使用 WAL：停服务，或连同 -wal / -shm 一并备份。

## 生产注意

- API Key 是密码：勿提交、勿打进镜像。
- 限流与 IP 白名单交给反向代理。
- 一把密钥覆盖全部工具；无按用户鉴权或配额。
- /health 设计上免鉴权。

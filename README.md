# Steins-Onebot Docker

## Docker CLI

```bash
docker pull ghcr.io/steins-lab/steins-onebot:latest
mkdir -p data
docker run --rm -it \
  -v "$PWD/data:/data" \
  ghcr.io/steins-lab/steins-onebot:latest
sudo vi data/config.yml
```

```bash
docker run -dit \
  --name steins-onebot \
  --restart unless-stopped \
  --init \
  -v "$PWD/data:/data" \
  ghcr.io/steins-lab/steins-onebot:latest
docker logs -f steins-onebot
```

## compose.yml

```yaml
services:
  bot:
    image: ghcr.io/steins-lab/steins-onebot:latest
    pull_policy: never
    platform: linux/amd64
    container_name: steins-onebot
    restart: unless-stopped
    init: true
    stdin_open: true
    tty: true
    environment:
      TZ: Asia/Shanghai
    volumes:
      - ./data:/data
    # Only needed for OneBot HTTP API / forward WebSocket.
    # Set onebot.listen.host to 0.0.0.0 inside the container first.
    # ports:
    #   - "127.0.0.1:8080:8080"
```

## 启动

```bash
mkdir -p data
docker compose pull
docker compose run --rm bot
sudo vi data/config.yml
docker compose up -d
docker compose logs -f bot
```

容器启动时会将 `/data` 挂载目录及已有文件的所有者调整为 `10001:10001`，随后以该普通用户运行程序。使用 Docker 自动创建的目录或 root 所有的目录时，无需提前手动修改所有者。已有配置、设备信息和票据会保留内容及文件权限。

如果通过 `--user` 或 Compose 的 `user` 指定其他用户，则使用指定身份启动，不自动修改目录所有者；需要自行确保该用户能读写挂载目录。

## 更新

```bash
docker compose pull
docker compose up -d
```

## 重启 / 停止

```bash
docker compose restart bot
docker compose down
```

## 源码模块拆分后的构建

新的构建请求由 Steins.Onebot 发出，`build.json` 同时记录 `source_repository`、
`source_commit` 和 `core_commit`，Docker 使用确切的 Onebot / Core 提交。
旧的仅含 `source_commit` 的请求继续通过原独立部署密钥读取历史单仓库源码。

模块构建使用组织 `steins-lab-publisher` GitHub App 的只读安装令牌。设置
`STEINS_APP_CLIENT_ID` Variable 或 Secret、`STEINS_APP_PRIVATE_KEY` Secret，并让该 App
拥有 Steins.Onebot、Steins.Core 的 Contents 读取权限。源码和依赖均保持私有，
镜像上下文继续只包含运行程序、示例配置和许可证。

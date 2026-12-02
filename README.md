# Databag for TerraMaster TOS

独立应用说明与部署配置。

- 上游项目：https://github.com/balzack/databag
- Docker 镜像：`balzack/databag:0.1.18`
- 目标架构：`linux/amd64`、`linux/arm64`

## 运行

```bash
docker compose up -d
```

容器端口 `7000` 映射为示例宿主端口 `35523`，数据持久化到 `/data`。请勿在仓库中写入真实密码、令牌或私钥。

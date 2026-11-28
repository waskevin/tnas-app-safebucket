# Safebucket for TerraMaster TOS

用于 TerraMaster TOS 的容器应用说明与发布准备材料。

## 应用信息

- 上游项目：https://docs.safebucket.io/
- Docker 镜像：`renizmy/safebucket:ec78512`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）
- 依赖：RustFS S3（compose 已包含 `rustfs/rustfs:1.0.1`，应用内 endpoint 使用 `rustfs:9000`）

## 运行示例

```bash
请使用仓库中的 `docker-compose.yml`，并在运行前提供管理员密码、Token 密钥及恰好 32 个字符的 `APP__MFA_ENCRYPTION_KEY`。Safebucket 需要 RustFS、SQLite、内存缓存、事件队列名称和本地通知/活动目录等配置；compose 已按上游 local-lite 依赖补齐。
```

请按上游文档配置持久化目录和端口；仓库不包含密码、令牌或私钥。

## 状态

- 本地说明材料已准备。
- TerraMaster 审核：未提交。
- 本仓库仅用于应用说明与打包准备。

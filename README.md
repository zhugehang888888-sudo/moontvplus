# MoonTVPlus（Docker Compose 部署镜像）

> 🎬 **MoonTVPlus** 是基于 MoonTV v100 二次开发的增强版影视聚合播放器，新增外部播放器支持、视频超分、弹幕系统、评论抓取等功能。
>
> 本仓库**仅整理 Docker Compose 部署方式与镜像**，部署步骤按上游说明复制；源码与原项目请见 [https://github.com/mtvpls/MoonTVPlus](https://github.com/mtvpls/MoonTVPlus)。

## 镜像地址

| 平台 | 镜像地址 | 说明 |
|---|---|---|
| Docker Hub（飞牛 NAS / 群晖等推荐） | `xiaoyaozikeji/moontvplus:latest` | 在飞牛镜像仓库搜索 `xiaoyaozikeji` 或 `xiaoyaozikeji/moontvplus` 即可看到中文说明并拉取 |
| GitHub Container Registry | `ghcr.io/zhugehang888888-sudo/moontvplus:latest` | 无需 Docker Hub 限流 |

当前版本：`v228.0.0`（`latest` 与 `v228.0.0` 指向同一镜像，版本与上游 `VERSION.txt` 一致，支持 linux/amd64 与 linux/arm64）。

> 部署完成后为空壳应用，无内置播放源，需在管理后台「配置文件」中自行填写资源站配置。

### Docker 部署

#### Kvrocks 存储（推荐）

```yml
services:
  moontv-core:
    image: xiaoyaozikeji/moontvplus:latest
    container_name: moontv-core
    restart: on-failure
    ports:
      - '3000:3000'
    environment:
      - USERNAME=admin
      - PASSWORD=admin_password
      - NEXT_PUBLIC_STORAGE_TYPE=kvrocks
      - KVROCKS_URL=redis://moontv-kvrocks:6666
    networks:
      - moontv-network
    depends_on:
      - moontv-kvrocks
  moontv-kvrocks:
    image: apache/kvrocks
    container_name: moontv-kvrocks
    restart: unless-stopped
    volumes:
      - kvrocks-data:/var/lib/kvrocks/db
    networks:
      - moontv-network
networks:
  moontv-network:
    driver: bridge
volumes:
  kvrocks-data:
```
（若指定kvrocks-data目录，需要将所挂载的数据目录权限调整为777否则会导致创建数据库失败）

### SQLite 存储

```yml
services:
  moontv-core:
    image: xiaoyaozikeji/moontvplus:latest
    container_name: moontv-core
    restart: on-failure
    ports:
      - '3000:3000'
    environment:
      - USERNAME=admin
      - PASSWORD=admin_password
      - NEXT_PUBLIC_STORAGE_TYPE=d1
      - SQLITE_DB_PATH=/app/.data/moontv.db
    volumes:
      - ./data:/app/.data
```


### Redis 存储（有一定的丢数据风险）

```yml
services:
  moontv-core:
    image: xiaoyaozikeji/moontvplus:latest
    container_name: moontv-core
    restart: on-failure
    ports:
      - '3000:3000'
    environment:
      - USERNAME=admin
      - PASSWORD=admin_password
      - NEXT_PUBLIC_STORAGE_TYPE=redis
      - REDIS_URL=redis://moontv-redis:6379
    networks:
      - moontv-network
    depends_on:
      - moontv-redis
  moontv-redis:
    image: redis:alpine
    container_name: moontv-redis
    restart: unless-stopped
    networks:
      - moontv-network
    # 请开启持久化，否则升级/重启后数据丢失
    volumes:
      - ./data:/data
networks:
  moontv-network:
    driver: bridge
```

### Upstash 存储

1. 在 [upstash](https://upstash.com/) 注册账号并新建一个 Redis 实例，名称任意。
2. 复制新数据库的 **HTTPS ENDPOINT 和 TOKEN**
3. 使用如下 docker compose

```yml
services:
  moontv-core:
    image: xiaoyaozikeji/moontvplus:latest
    container_name: moontv-core
    restart: on-failure
    ports:
      - '3000:3000'
    environment:
      - USERNAME=admin
      - PASSWORD=admin_password
      - NEXT_PUBLIC_STORAGE_TYPE=upstash
      - UPSTASH_URL=上面 https 开头的 HTTPS ENDPOINT
      - UPSTASH_TOKEN=上面的 TOKEN
```

#### Lite 镜像说明

`ghcr.io/mtvpls/moontvplus-lite:latest`（上游原镜像，本仓库未同步 lite 版）为更小的镜像，但不支持启动内置观影室服务，也不支持 SQLite（`NEXT_PUBLIC_STORAGE_TYPE=d1`）自动初始化方案。

示例：

```yml
services:
  moontv-core:
    image: ghcr.io/mtvpls/moontvplus-lite:latest
    container_name: moontv-core
    restart: on-failure
    ports:
      - '3000:3000'
    environment:
      - USERNAME=admin
      - PASSWORD=admin_password
      - NEXT_PUBLIC_STORAGE_TYPE=kvrocks
      - KVROCKS_URL=redis://moontv-kvrocks:6666
    networks:
      - moontv-network
    depends_on:
      - moontv-kvrocks
  moontv-kvrocks:
    image: apache/kvrocks
    container_name: moontv-kvrocks
    restart: unless-stopped
    volumes:
      - kvrocks-data:/var/lib/kvrocks/db
    networks:
      - moontv-network
networks:
  moontv-network:
    driver: bridge
volumes:
  kvrocks-data:
```
（若指定kvrocks-data目录，需要将所挂载的数据目录权限调整为777否则会导致创建数据库失败）

> **指定运行 UID/GID**：容器默认以 `1001:1001`（`nextjs` 用户）运行。可通过 `PUID` / `PGID` 环境变量指定容器进程运行时使用的用户/组 ID。挂载宿主机目录时建议将其设为宿主机目录的属主 UID/GID，容器启动时会自动调整进程属主并修正 `/data`、`/app/.data` 等数据目录的属主，避免权限问题。


## 配置文件提示

部署后登录管理后台，在「配置文件」中填写资源站配置（标准苹果 CMS V10 API 格式）：

```json
{
  "cache_time": 7200,
  "api_site": {
    "dyttzy": {
      "api": "http://xxx.com/api.php/provide/vod",
      "name": "示例资源",
      "detail": "http://xxx.com"
    }
  }
}
```

## 免责声明

本镜像仅供个人学习与本地测试使用，请遵守所在地区法律法规及上游服务条款；由此产生的任何后果由使用者自行承担。

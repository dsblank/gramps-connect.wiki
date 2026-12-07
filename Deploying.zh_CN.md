<!-- translated-from-sha: 3bcc63d758e6 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Deploying) · [Deutsch](Deploying.de) · [Español](Deploying.es) · [Français](Deploying.fr) · [Nederlands](Deploying.nl)*
<!-- wiki-i18n:available-in:end -->

# 部署

`deploy/` 是 Gramps Connect 真正的多用户形态：容器化的 [`app/`](Architecture.zh_CN) 前端 + `gramps-web-api` 后端，以真正的 Postgres 为后端存储（通过 `SharedPostgreSQL` 插件），前面由 Caddy 提供 TLS，用于真正托管在某处——真实的密钥、真实的域名/证书，以及每人各有登录账号的多个用户。它也是亲眼看到实时协作的唯一方式；[独立桌面版](Installing.zh_CN)在设计上就是单用户的，因此看不到别人的编辑出现。

后端是官方的、未经修改的 `dmstraub/gramps-webapi` 镜像——也就是 `gramps-project/gramps-web-api` 自己的 CI 在每次发布时发布的镜像，`gramps-project/gramps-web` 本身也基于它构建——而不是由本仓库维护的源码构建。这让本部署保持为一个普通的标准 `gramps-web-api` 实例，任何兼容的客户端都可以与之通信，而不仅仅是 Gramps Connect 自己的前端。`SharedPostgreSQL`/PostgreSQL/FilterRules/JSON 插件、多家谱支持和已编译的翻译都已经包含在该镜像中；`deploy/Dockerfile` 唯一添加的就是 `app/` 的前端，以静态文件的形式叠加在上面。代价是：该上游镜像约 1.9GB（opencv、AI 聊天客户端、文字识别（OCR）及其语言包、ffmpeg），这些附加组件被无条件安装，因为没有可以改用的官方精简版本。如需小得多的部署方式，请参阅[小型服务器的单容器部署](#one-container-for-a-small-server-tiny-host)。

前端和后端默认共享一个容器/源（`gramps_webapi` 通过 `STATIC_PATH` 提供构建好的 SPA，并在同一进程中处理 `/api/*`），因此 Gramps Connect 本身不需要任何 CORS 配置——只有在另一个*单独*托管的前端从外部调用时才需要（这种情况下在 `deploy/.env` 中设置 `GRAMPSWEB_CORS_ORIGINS`）。

**服务**：`caddy`（TLS 终止，唯一公开的入口）、`app`（gunicorn，提供前端 + `/api/*`）、`worker`（Celery，运行导入/媒体/搜索重建索引任务）、`postgres`（通过 SharedPostgreSQL 存储家谱数据）、`redis`（Celery 消息代理）。

## 在本地运行 <a id="running-it-locally"></a>

```sh
cp deploy/.env.example deploy/.env    # 然后编辑它——见文件中的注释
docker compose -f deploy/docker-compose.yml --env-file deploy/.env up -d --build
```

然后访问 `https://localhost`（Caddy 会自动为自己签发一个本地自签名证书——接受浏览器的警告即可）。

## 在真实主机上运行 <a id="running-it-on-a-real-host"></a>

在 GitHub 的 runner 上而不是在主机上构建一次（`gh workflow run build-docker.yml`，或在 Actions 标签页中触发），它会推送 `ghcr.io/<owner>/gramps-connect:latest`，然后在主机上：

```sh
cp deploy/.env.example deploy/.env    # 这次使用真实的密钥/域名
docker compose -f deploy/docker-compose.yml --env-file deploy/.env pull
docker compose -f deploy/docker-compose.yml --env-file deploy/.env up -d
```

把一个域名指向该主机，并编辑 `deploy/Caddyfile`（见下文 [TLS](#tls)），即可获得真正的证书来代替自签名证书。

## 小型服务器的单容器部署（tiny-host） <a id="one-container-for-a-small-server-tiny-host"></a>

`deploy/Dockerfile.tiny-host` 把整个 Gramps Connect 打包进一个容器、一个卷：不需要 Postgres、Redis 或 Caddy。它面向小型服务器、NAS 或家用服务器的应用商店，供一个家庭的家谱使用。家谱和桌面版一样以 SQLite 文件保存。导入、导出和报告仍在后台运行并显示进度条，由同一容器内的一个后台进程处理。

对于非常大的家谱或很多人同时使用的情况，上文由五个服务组成的完整部署是更好的选择。

### 需要什么 <a id="what-it-needs"></a>

- **内存：**至少 768 MB，推荐 1 GB。装有两棵各 7,000 人的家谱时，空闲时约占 400 MB，导入期间最多约 700 MB。只有 512 MB 时，导入一个 7,000 人的 GEDCOM 文件会失败。
- **处理器：**一个核心就够。任务在一个核心上只比两个核心慢 5–10%。
- **磁盘：**镜像约 650 MB，另加您的数据。两棵各 7,000 人的家谱连同搜索索引共占 320 MB，尚不含任何照片。

### 启动 <a id="starting-it"></a>

```sh
cd deploy
docker compose -f docker-compose.tiny-host.yml up -d --build
```

然后立即打开 `http://<服务器>:5000`：第一次访问会请您创建管理员账号（见[第一个账号](#the-first-account)），之后主页会提示您创建第一棵家谱。该容器提供的是未加密的 HTTP：在向互联网开放之前，请在它前面放一个 HTTPS 代理（应用商店和 NAS 系统通常自带）。`PUBLIC_URL`、`PUID`/`PGID` 和电子邮件设置都列在 `deploy/docker-compose.tiny-host.yml` 中。

### 数据存放在哪里 <a id="where-your-data-lives"></a>

所有内容（家谱、用户账号、媒体文件、搜索索引、后台任务队列）都在挂载于 `/data` 的卷中。备份时，先停止容器，再复制该卷。

请把 `/data` 放在同一台机器的磁盘上。在网络共享（NFS 或 SMB）上，SQLite 无法可靠地锁定文件，这可能损坏家谱。

### 把家谱移出 <a id="moving-a-tree-out"></a>

每棵家谱都是 `/data/trees` 下的一个文件夹。家谱使用 SQLite 的 WAL 模式，这样导入写入数据时页面仍能继续加载。容器运行期间，最近的更改可能保存在家谱旁边一个单独的 `sqlite.db-wal` 文件中，所以在复制家谱文件夹之前（例如要在您自己电脑上的 Gramps 中打开它），请先停止容器。Gramps 可以正常打开 WAL 模式的家谱。不要把这样的家谱放在云同步文件夹中；请先用 `PRAGMA journal_mode=DELETE` 把它改回普通模式，或者改为把它导出成 `.gramps` 文件。

### 更新 <a id="updating"></a>

重新构建或拉取新镜像，然后重新启动容器。用户数据库会在启动时自动更新。在队列中等待的任务会保留下来，等容器恢复运行后执行。

### 限制 <a id="limits"></a>

后台任务一次只运行一个，所以一个耗时很长的报告会让下一次导入等待。设置 `CELERY_CONCURRENCY=2` 可以同时运行两个，代价是多用约 250 MB 内存。

如果某个任务内存不足，它会显示为运行中约五分钟，然后显示为失败。家谱保持任务开始前的样子。

此镜像运行 Gramps 6.0.8，并做了一处小改动：加入了 [gramps-project/gramps#2613](https://github.com/gramps-project/gramps/pull/2613) 为 Gramps 6.1 提议的 SQLite 设置，使它能为每棵家谱启用 WAL。不使用这些设置时，它的行为与未修改的 Gramps 相同。

## 示例：在 DigitalOcean droplet 上托管 <a id="example-hosting-on-a-digitalocean-droplet"></a>

从一个空账号到一个在小型云服务器（DigitalOcean 称之为“droplet”）上正式运行的站点的完整步骤。只要您有一台装了 Docker 的 Linux 服务器，任何 VPS 提供商的做法都一样。

### 1. 创建 droplet <a id="1-create-the-droplet"></a>

在 DigitalOcean 控制台中，选择 **Create → Droplets**：

- **Image**：*Marketplace* → **Docker on Ubuntu**（预装 Docker）。
- **Size**：Basic，**1 vCPU / 2 GB 内存**（`s-1vcpu-2gb`）是能良好运行的最小规格。后端镜像很大（约 4 GB，见上文），所以不要选更小的。
- **Region**：离您的用户最近的区域。
- **Authentication**：SSH 密钥（比密码更安全）。

然后在 **Networking → Firewalls → Create Firewall** 中：只允许入站的 **22、80 和 443** 端口，并把它应用到该 droplet。

### 2. 添加交换空间 <a id="2-add-swap"></a>

在导入和启动期间，2 GB 内存比较紧张，所以请添加一个 2 GB 的交换文件（以 `root` 身份通过 SSH 登录）：

```sh
fallocate -l 2G /swapfile && chmod 600 /swapfile && mkswap /swapfile && swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
```

### 3. 把一个域名指向它 <a id="3-point-a-domain-at-it"></a>

这一步是可选的，但推荐这样做，因为有了域名才能获得真正的 HTTPS 证书。免费的 [DuckDNS](https://www.duckdns.org/) 名称就可以，您自己域名上的一条 `A` 记录也可以。无论哪种，都把它指向 droplet 的公网 IP。

### 4. 安装并启动 Gramps Connect <a id="4-install-and-start-gramps-connect"></a>

```sh
git clone https://github.com/dsblank/gramps-connect /opt/gramps-connect
cd /opt/gramps-connect/deploy
cp .env.example .env
# 编辑 .env：PUBLIC_URL=https://your.domain，以及电子邮件设置
# （见下文）
docker compose pull
docker compose up -d
```

这会拉取预先构建好的公开镜像 `ghcr.io/dsblank/gramps-connect:latest`，所以不需要在 droplet 上构建任何东西。

### 5. 启用 HTTPS <a id="5-turn-on-https"></a>

按照 [TLS](#tls) 中的说明编辑 `deploy/Caddyfile`：把 `:443 { tls internal ... }` 块替换为一个 `your.domain { ... }` 块，其中包含 `import ratelimit.caddy` 和 `reverse_proxy app:5000`（各占一行），并删除 `:80` 块，然后再次运行 `docker compose up -d`。Caddy 会自行申请并续期 Let's Encrypt 证书。

### 6. 创建您的账号和第一棵家谱 <a id="6-create-your-account-and-the-first-tree"></a>

打开 `https://your.domain` 并创建管理员账号（见[第一个账号](#the-first-account)），然后在主页上创建一棵家谱（见[首次设置](#first-time-setup)）。请立即完成：在账号创建之前，谁先打开网站，谁就能创建它。

### 电子邮件（重置密码、邀请） <a id="email-password-resets-invitations"></a>

- 新的 DigitalOcean 账号会**屏蔽出站 SMTP**。请使用 587 端口上的中继服务（例如 [Brevo](https://www.brevo.com/)、SendGrid、Mailgun）；如果邮件仍然发不出去，请向 DigitalOcean 支持提交工单（类别 *Networking*），要求解除屏蔽。
- `GRAMPSWEB_EMAIL_USE_STARTTLS` 必须是小写的 `true`。`True` 会被悄悄当作字符串读取，导致连接失败。
- Brevo 的 SMTP 登录名是一个生成的地址（类似 `xxxx@smtp-brevo.com`），而不是您注册时使用的电子邮件地址。

### 以后更新 <a id="updating-later"></a>

见下文的[更新托管服务器](#updating-a-hosted-server)。

## 更新托管服务器 <a id="updating-a-hosted-server"></a>

这些步骤适用于任何运行 `deploy/` 栈的主机，无论是不是 droplet。命令假定仓库克隆在 `/opt/gramps-connect`，并且您位于其 `deploy/` 目录中。

### 1. 备份 <a id="1-back-up"></a>

```sh
cd /opt/gramps-connect/deploy
# 家谱数据（Postgres）
docker compose exec -T postgres sh -c 'pg_dumpall -U "$POSTGRES_USER"' > backup-$(date +%F).sql
# 用户账号（sqlite）和媒体文件
docker compose cp app:/app/users  ./backup-users-$(date +%F)
docker compose cp app:/app/media  ./backup-media-$(date +%F)
```

更新可能会在启动时运行无法回退的数据库迁移，所以备份是完全撤销一次更新的唯一办法。

### 2. 确认新镜像已经构建好 <a id="2-make-sure-the-new-image-is-built"></a>

服务器拉取的是 `ghcr.io/dsblank/gramps-connect:latest`，它只有在 `build-docker.yml` 工作流运行时才会改变。刚给一个版本打上标签后，请先确认 Docker 构建已经完成（仓库的 **Actions** 标签页）再更新，否则拉取到的会是上一个版本。

### 3. 更新 <a id="3-update"></a>

```sh
cd /opt/gramps-connect && git pull       # 更新后的 deploy/ 配置
cd deploy
docker compose pull app caddy            # 新镜像
docker compose up -d                     # 重新创建有变化的部分
docker compose restart caddy             # 仅当 deploy/ratelimit.caddy 有变化时
```

通常只有 `app` 和 `worker` 会被重新创建（`caddy` 的镜像有变化时它也会被重新创建）。`postgres` 和 `redis` 保持运行，所有数据都保留在 Docker 卷中。

`app` 在启动时迁移用户数据库，而 `worker` 会等到 `app` 已启动并能应答（“healthy”）后才启动。这样在更新迁移数据库时，不会有后台任务针对旧的数据库结构运行。在此期间 `up -d` 可能会在 “Waiting” 上停留一分钟左右。Caddy 不会自行察觉其配置文件的修改，所以需要重启。除非您确实想删除一切，否则永远不要给 `docker compose down` 加上 `-v`（见[备注](#notes)）。

**如果 `git pull` 因本地修改而拒绝执行**：使用真实域名的主机有一个编辑过的 `deploy/Caddyfile`（见 [TLS](#tls)），它从不会被提交，所以一次修改了仓库中该文件的更新会与它冲突。用以下命令保留您的修改：

```sh
git stash && git pull && git stash pop    # 然后解决 deploy/Caddyfile 中的冲突
```

`deploy/.env` 已被 gitignore，所以永远不会受影响。

### 4. 检查新增设置 <a id="4-check-for-new-settings"></a>

```sh
diff .env.example .env
```

把 `.env.example` 中新增的设置复制到 `.env`，如果有改动，再运行一次 `docker compose up -d`。

### 5. 验证 <a id="5-verify"></a>

```sh
docker compose ps                  # app 为 "Up ... (healthy)"，worker 刚刚创建
docker compose logs --tail 50 app  # gunicorn 的 "Booting worker" 行，没有 traceback
```

然后打开站点并登录。每个 gunicorn worker 出现一行 `Gtk-CRITICAL ... gtk_icon_theme_get_for_screen` 是正常且无害的：服务器装了 GTK，但没有显示器。

### 回滚 <a id="rolling-back"></a>

每个镜像还会打上构建它的提交的标签，即 `ghcr.io/dsblank/gramps-connect:<commit-sha>`（列表见仓库的 **Packages** 页面）。要回滚，把 `deploy/docker-compose.yml` 顶部 `x-app-image` 下的 `image:` 行改为那个标签，然后运行：

```sh
docker compose up -d
```

如果较新的版本迁移过数据库，还要恢复第 1 步中的备份。

### 运行您自己的分支 <a id="running-your-own-fork"></a>

分支（fork）会发布它自己的镜像。在您的分支中运行 `build-docker.yml`（推送 `ghcr.io/<your-user>/gramps-connect`），并把上面的 `image:` 行设为它；或者用 `docker compose up -d --build` 在服务器上构建。在服务器上构建需要比上面 2 GB 的 droplet 更多的磁盘和内存，因为仅基础镜像就约有 4 GB。

## Docker 命令 <a id="docker-commands"></a>

以下所有命令都假设您位于仓库根目录。`docker compose` 是插件形式；如果您的 Docker 安装只有独立的二进制文件，请改用 `docker-compose`（两种方式的参数相同）。

```sh
# 全部五个服务的状态
docker compose -f deploy/docker-compose.yml ps

# 日志（加 -f 持续跟踪，加 --tail=100 限制行数）
docker compose -f deploy/docker-compose.yml logs app
docker compose -f deploy/docker-compose.yml logs worker

# 重启一个服务（例如修改了 deploy/.env 中的环境变量之后）
docker compose -f deploy/docker-compose.yml up -d
# ^ 重新创建配置（镜像、环境变量、卷）发生变化的任何服务；
#   如果编辑了 deploy/Dockerfile 或 app/后端源码，请先加上 --build。

# 停止所有服务，保留数据（卷会保留）
docker compose -f deploy/docker-compose.yml down

# 停止并删除所有数据（小心——会删除 Postgres、媒体、用户等）
docker compose -f deploy/docker-compose.yml down -v

# 进入一个正在运行的容器的 shell
docker compose -f deploy/docker-compose.yml exec app sh
```

### 第一个账号 <a id="the-first-account"></a>

没有内置的登录账号。在新服务器上，第一个打开网站的人看到的不是登录表单，而是**创建管理员账号**的提示：用户名、姓名、电子邮件和密码。该账号成为站点管理员，并立即登录。一旦存在任何账号，页面就只提供登录。

由于谁先打开网站谁就得到这个账号，请在首次启动后立即自己打开它，然后再把地址告诉别人。如果希望改为在启动时创建账号（用于脚本化安装），请在首次启动前于 `deploy/.env` 中同时设置 `GRAMPSWEB_ADMIN_USER` 和 `GRAMPSWEB_ADMIN_PASSWORD`。

## 首次设置 <a id="first-time-setup"></a>

首次启动时（`app-users`/`app-db` 卷第一次为空时），入口脚本会：

- 如果 `GRAMPSWEB_SECRET_KEY` 留空，则生成并持久化一个 Flask 密钥
- 运行用户数据库迁移（每次启动都会运行，而不只是第一次：更新的迁移就是这样执行的）
- 仅当 `GRAMPSWEB_ADMIN_USER` 和 `GRAMPSWEB_ADMIN_PASSWORD` 都已设置时，才创建一个**站点管理员**（角色 5，不属于任何家谱）；否则由第一位访问者创建，如上所述

站点管理员一开始没有家谱。其主页会说明这一点，并有一个**创建家谱…**按钮，用来打开**家谱 → 管理家谱…**：点击**新建…**，为家谱命名，点击**创建**，然后点击**选择家谱**将其打开。之后可以用**家谱 → 导入...**载入 GEDCOM 或 Gramps 文件，并在**管理**中邀请其他人。

`role` 的取值，供用脚本调用 API 的人参考（`gramps_webapi.auth.const`）：

| 角色        | 值    | 说明                                          |
|-------------|-------|-----------------------------------------------|
| ADMIN       | 5     | 站点管理员；唯一可以不属于任何家谱的角色      |
| OWNER       | 4     | 完全控制自己的家谱                            |
| EDITOR      | 3     | 可以编辑家谱数据                              |
| CONTRIBUTOR | 2     | 可以添加数据                                  |
| MEMBER      | 1     | 读取权限                                      |
| GUEST       | 0     | 最低限度的读取权限                            |

## 导入数据（例如带媒体的 `example.gramps`） <a id="importing-data-eg-examplegramps-with-media"></a>

```sh
TOKEN=$(curl -sk -X POST https://localhost/api/token/ \
  -H 'Content-Type: application/json' \
  -d '{"username":"<owner>","password":"<password>"}' \
  | python3 -c "import sys,json;print(json.load(sys.stdin)['access_token'])")

# 1. 导入 .gramps XML 文件。重要：这个端点读取原始请求体并直接写入磁盘
#    ——它不会解析 multipart/form-data，所以请使用 --data-binary，而不是
#    curl 的 -F/--form（multipart 上传会悄悄地用分隔符/头部字节破坏文件，
#    然后 Gramps 的导入器会以一个笼统、毫无帮助的 "Import failed" 失败，
#    没有任何更多细节）。
curl -sk -X POST https://localhost/api/importers/gramps/file \
  -H "Authorization: Bearer $TOKEN" --data-binary @example.gramps

# 响应是一个任务句柄（导入通过 Celery 在 `worker` 服务上运行）——
# 轮询它直到 "state":"SUCCESS"（或 "FAILURE"）：
curl -sk https://localhost/api/tasks/<task_id> -H "Authorization: Bearer $TOKEN"

# 2. 媒体：把被引用的媒体文件打成 zip 包（任意子集/超集都可以——文件按
#    校验和匹配，未被引用的会被忽略），然后同样以原始请求体上传该压缩包：
curl -sk -X POST https://localhost/api/media/archive/upload/zip \
  -H "Authorization: Bearer $TOKEN" --data-binary @media.zip

# 3. 验证：已登录用户的家谱中的对象数量。
curl -sk https://localhost/api/metadata/ -H "Authorization: Bearer $TOKEN" \
  | python3 -m json.tool
```

**已知陷阱**：在 `GRAMPSWEB_MEDIA_PREFIX_TREE=True`（本 compose 文件中默认设置）的情况下，媒体存储在 `MEDIA_BASE_DIR/<tree_id>/` 下，但没有任何东西会自动创建这个按家谱划分的子目录——`POST /api/trees/` 不会，媒体压缩包上传任务也不会。在创建一次之前，为某棵家谱上传媒体会失败，提示 `Directory /app/media/<tree_id> does not exist`：

```sh
docker compose -f deploy/docker-compose.yml exec app mkdir -p /app/media/<tree_id>
```

**大型媒体上传超时**：单文件（`POST /api/media/`）和 ZIP 压缩包（`POST /api/media/archive/upload/zip`）两个上传端点，都会在 `app` 的 gunicorn worker 中同步读取请求体，然后才交给 Celery，因此一个大文件或一条慢速连接可能会超过 gunicorn 的单请求超时——浏览器随后只会看到一个没有 JSON 正文的 `Internal Server Error`（来自 gunicorn/Caddy，而不是 Gramps）。`deploy/docker-compose.yml` 默认把 `GUNICORN_TIMEOUT` 设为 600 秒；如果上传仍然失败，可以在 `deploy/.env` 中通过 `GUNICORN_TIMEOUT` 进一步调高（见该文件中的注释）。

## TLS

`caddy` 是唯一公开了端口（80/443）的服务，并在 `app` 前面终止 TLS。在没有配置域名的情况下，它会自动生成并持久化自己的本地 CA，并由它签发一个自签名证书（`deploy/Caddyfile` 中的 `tls internal`）——浏览器第一次会显示信任警告；接受即可继续（如果希望在没有真实域名的情况下消除警告，也可以把生成的 CA 加入系统/浏览器的信任存储）。80 端口会重定向到 443。

**一旦有真实域名指向这台服务器**，就编辑 `deploy/Caddyfile`：把 `:443 { tls internal ... }` 块替换为一个 `example.com { ... }` 块，其中包含两行：`import ratelimit.caddy` 和 `reverse_proxy app:5000`，并删除 `:80` 块——对于真实域名，Caddy 会自动处理 ACME 证书签发、续期和 80 端口重定向，不需要 `tls` 指令。同时把 `deploy/.env` 中的 `PUBLIC_URL` 更新为真实的 `https://` 域名，然后运行 `docker compose -f deploy/docker-compose.yml up -d` 使这两项更改生效。

## 请求限速 <a id="rate-limiting"></a>

`caddy` 会限制单个客户端 IP 可以发出多少 `/api/*` 请求（`deploy/ratelimit.caddy`），这样一个出问题的浏览器标签页、脚本或用户就无法占满服务器、拖慢其他所有人。超出限制的请求会收到带有 `Retry-After` 头的 `429 Too Many Requests`；前端静态文件从不受限。Gramps Connect 自身遇到 429 时会自动等待并重试（并且同时最多只保持 6 个进行中的 API 请求），因此达到限制的用户看到的是速度变慢，而不是报错。

| 区域 | 适用于 | 每个 IP 的限制 |
|---|---|---|
| `api_burst` / `api_sustained` | 除图片外的 `/api/*` | 每 10 秒 100 次 / 每 2 分钟 600 次 |
| `images_burst` / `images_sustained` | 媒体缩略图、裁剪图和缩放瓦片 | 每 10 秒 400 次 / 每 2 分钟 2000 次 |

正常使用远低于这些限制。要修改它们，请编辑 `deploy/ratelimit.caddy`，然后运行 `docker compose restart caddy`。

**位于另一个代理或 CDN 之后时**（Cloudflare、云负载均衡器、Caddy 前面的 Traefik 等），每个请求到达 Caddy 时都来自该代理自己的地址，于是所有用户会共用同一个限制，网站几乎马上就会被限速。请在 `deploy/Caddyfile` 顶部的全局选项块中加入 `servers { trusted_proxies static <其地址范围> }`，让 Caddy 信任该代理（文件中有一个被注释掉的示例）；这样限制就会按真实客户端（从 `X-Forwarded-For` 读取）分别生效。当 Caddy 直接面向互联网时不要设置它：否则客户端可以伪造该请求头来绕过限制。

标准 Caddy 镜像不包含限速功能，因此 `caddy` 运行的是 `ghcr.io/<owner>/gramps-connect-caddy`，它由与应用镜像相同的 `build-docker.yml` 工作流从 `deploy/Dockerfile.caddy` 构建。如果您用自己的文件替换 `deploy/Caddyfile`（例如使用真实域名，见 [TLS](#tls)），请在每个站点块中保留 `import ratelimit.caddy` 这一行，否则限制会在不知不觉中失效。

## 与 Gramps Connect 并行运行 gramps-web <a id="running-gramps-web-alongside-gramps-connect"></a>

默认没有配置（`docker-compose.yml` 中没有 `grampsweb` 服务），但值得了解：由于后端是一个普通的、未经修改的 `gramps-web-api` 实例，`gramps-project/gramps-web`（另一个官方 Gramps 前端）也可以连接这个后端运行——相同的数据、相同的家谱/用户，只是在另一个端口上提供不同的界面。

`gramps-web` 正是为此发布了 `ghcr.io/gramps-project/grampsjs:latest`：只用 nginx 提供它的静态构建，不包含后端。它的 nginx 配置会在容器启动时把 `/api` 反向代理到 `API_HOST` 环境变量所指定的地址，因此从浏览器的角度看是同源的——专门针对这条路径不需要 `GRAMPSWEB_CORS_ORIGINS`（该设置用于托管在完全不同位置、跨源调用而不经过此代理的 gramps-web 实例）。

要添加它，可以在 `docker-compose.yml` 中加入一个类似这样的服务：

```yaml
grampsweb:
  image: ghcr.io/gramps-project/grampsjs:latest
  environment:
    API_HOST: http://app:5000
    # Docker 内置的 DNS 解析器——default.conf.template 的 `resolver`
    # 指令要求显式设置它。
    NAME_SERVER: 127.0.0.11
  depends_on:
    - app
  restart: unless-stopped
```

并在它自己的端口上公开（要么直接公开，例如 `ports: ["8081:80"]`，要么放在 Caddy 后面，在 `deploy/Caddyfile` 中添加第二个形如 `:8443 { reverse_proxy grampsweb:80 }` 的块，以便像 `app` 服务一样使用 TLS）。

## 备注 <a id="notes"></a>

- 数据保存在具名 Docker 卷中（`app-db`、`app-media`、`app-indexdir`、`app-users`、`app-secret`、`app-cache`、`app-tmp`、`postgres-data`、`caddy-data`、`caddy-config`）。`docker compose down`（不带 `-v`）会保留它们；`docker compose down -v` 会删除一切（包括生成的 CA——这意味着下次启动时浏览器会再次出现信任警告，而不只是数据丢失）。
- `redis`（Celery 消息代理/结果后端）是后台任务（搜索索引、大型导入/导出任务）所必需的——不是可选项。`worker` 服务也是如此：一旦设置了 `GRAMPSWEB_CELERY_CONFIG__*`，导入、媒体压缩包上传和搜索重建索引都会通过 Celery 分派，如果没有东西消费队列，它们就会作为未完成的任务永远挂着。出于同样的原因，`app-cache`（`/app/cache`）必须是 `app` 和 `worker` 共享的卷：app 容器的请求处理程序把上传的文件写到那里，然后 worker 容器的 Celery 任务再把它读回来。
- `worker` 服务以 `--pool=solo`（不 fork）运行，这是出于谨慎考虑：Celery 默认的 prefork 池会 fork 一个已经接触过真正 PyGObject/GTK 状态的进程（Gramps 的 `gi.repository.GLib` 导入）。单个 worker 实例并不需要 `--pool=solo` 所放弃的并发能力，但如果 worker 吞吐量将来成为瓶颈，值得重新审视这一点。
- `app/` 的浏览器端本地缓存（sql.js、OPFS）以每个视图固定的文件名为键，而不是以后端 URL 或家谱 ID 为键——这会导致的陷阱以及如何清除，见[架构](Architecture.zh_CN#local-first-cache)。
- `.github/workflows/build-docker.yml`（手动触发——`gh workflow run build-docker.yml`，或 Actions 标签页）会构建 `deploy/Dockerfile` 并推送 `ghcr.io/<owner>/gramps-connect:latest`。`docker compose -f deploy/docker-compose.yml --env-file deploy/.env pull` 会拉取该镜像而不是在本地构建；`up -d --build` 仍然保留，用于在本地迭代修改 Dockerfile 本身。

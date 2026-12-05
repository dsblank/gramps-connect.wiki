<!-- translated-from-sha: 3e62b2d5e314 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](FAQ) · [Deutsch](FAQ.de) · [Español](FAQ.es) · [Français](FAQ.fr) · [Nederlands](FAQ.nl)*
<!-- wiki-i18n:available-in:end -->

# 常见问题

## gramps-connect-desktop 与基于服务器的部署有什么不同？ <a id="how-does-gramps-connect-desktop-differ-from-the-server-based-deployment"></a>

gramps-connect-desktop 是独立版本（见[安装](Installing.zh_CN)）。一个文件把 [`app/`](Architecture.zh_CN) 的前端和 `gramps-web-api` 的后端连同 SQLite 打包在一起，完全在您自己的电脑上运行，并且默认只监听 `127.0.0.1`——除非您用 `--host` 启动它（见[安装](Installing.zh_CN#choosing-the-port-or-reaching-it-from-another-computer)），否则它的任何部分都无法通过网络访问，而且始终只有一个硬编码的用户（`admin`/`admin`）。它用于在自己的电脑上试用 Gramps Connect，而不是与他人共享家谱。

[`deploy/`](Deploying.zh_CN) 才是真正的多用户形态：容器化的 `app/` + `gramps-web-api`，以真正的 Postgres 为后端，前面由 Caddy 提供 TLS，用于真正托管在某处——真实的密钥、真实的域名/证书，以及每人各有登录账号的多个用户。它也是亲眼看到实时协作的唯一方式——独立版在设计上就是单用户的，因此看不到别人的编辑出现。

## gramps-connect-desktop 与 Gramps 桌面版相比如何？ <a id="how-does-gramps-connect-desktop-compare-to-gramps-desktop"></a>

比上面的“基于服务器的部署”所暗示的更接近——两者都是基于同一个底层 Gramps 数据库的单用户、仅本地运行的应用。如今桌面版在功能上遥遥领先：几十年积累的原生工具、gramplet 和报告，是 `gramps-web-api` 的 REST 层（目前）还没有覆盖的，所以它还不能直接替代桌面版。但在同样的数据之上提供一个更快的、基于浏览器的界面，确实有望在日常使用中最终与桌面版一较高下。

## 我的数据或我在 gramps-connect-desktop 中的操作会被发送到任何地方吗？ <a id="will-my-data-or-anything-i-do-in-gramps-connect-desktop-get-sent-anywhere"></a>

不会。默认情况下它只监听 `127.0.0.1`，遥测已禁用，它存储的所有内容都位于您自己电脑上的 `~/.gramps-connect-desktop` 中。唯一需要主动开启的例外是外发电子邮件（密码重置等）——见 [Installing#configuration](Installing.zh_CN#configuration)——除非您特意设置，否则它是关闭的。

## 我可以把自己真实的家谱导入 gramps-connect-desktop 吗？ <a id="can-i-import-my-real-family-tree-into-gramps-connect-desktop"></a>

如果它在 Gramps 6.0 中，您无需导入：Gramps Connect Desktop 可以直接使用该家谱自己的文件，让 Gramps 和 Gramps Connect 共享它。请参阅[使用 Gramps 桌面版中的家谱](Installing.zh_CN#using-a-family-tree-from-desktop-gramps)。

否则，家谱 → 导入... 接受 Gramps XML（`.gramps`）或 GEDCOM（`.ged`）文件，与真正的部署相同。它的预览步骤会列出文件包含的内容；如果导入器对其中某些内容处理有困难（最常见的是它不理解的 GEDCOM 行），还会在您确认导入之前显示这份报告——附有出问题的文件行号和一个复制按钮。如果实际导入同样报告了问题，对话框会在重新加载之前显示它们，而不是直接重新加载。（这份报告需要 v3.23.0 或更高版本的 gramps-web-api 服务器；较旧的服务器会直接跳过。）在带有任务队列的服务器上，Gramps Web API 3.24 或更高版本会先完成导入再更新搜索索引，因此重新加载后会有提示说明索引仍在更新——在它提示完成之前，搜索可能找不到新记录。同一棵家谱同一时间只能运行一个导入、恢复或“检查与修复”：在一个任务运行时再启动另一个，会告诉您正在运行的是什么以及由谁启动，以便您在它完成后重试。只是不要把它当作您唯一的副本——无论如何都要保留备份，对任何仍在积极开发中的工具都应如此。

## 升级 gramps-connect-desktop 会清除我的数据吗？ <a id="does-upgrading-gramps-connect-desktop-wipe-my-data"></a>

不会——`~/.gramps-connect-desktop` 与应用程序本身是分开的，所以安装新版本会沿用已有的内容。如果想从头开始，请自行删除该文件夹。

## 使用 gramps-connect-desktop 时应该备份什么？ <a id="what-should-i-back-up-with-gramps-connect-desktop"></a>

两样东西，就像 Gramps 桌面版用户会备份数据库以及 `custom_filters.xml` 和 `.ini` 文件一样：

1. **`~/.gramps-connect-desktop` 文件夹**，在应用关闭时复制。其中包含您的家谱、媒体、用户账号，以及每棵家谱自己的首选项（日期和地点格式、引用模板）。您保存的过滤器和自定义规则与媒体存放在一起，所以也在其中。
2. **您的首选项设置**，在 首选项 → 常规 → **下载设置** 中。配色方案、语言、列布局、窗口位置、搜索网站等由您的浏览器保存，而在 Linux 上浏览器的数据不在那个文件夹中，因此只复制文件夹可能会漏掉它们。同一位置的 **加载设置…** 可以把它们恢复。

另外，**家谱 → 制作备份…** 会生成家谱的 `.gramps` 文件，可用于 **从备份恢复** 或 Gramps 桌面版。各自涵盖哪些内容，请参阅[备份](Administration-and-Settings.zh_CN#backups)。

## gramps-web（另一个 Gramps 网页前端）可以连接同一个后端吗？ <a id="can-gramps-web-the-other-gramps-web-frontend-run-against-the-same-backend"></a>

在服务器部署中可以。[部署](Deploying.zh_CN)中的后端是一个普通的、未经修改的 `gramps-web-api` 实例，因此 `gramps-project/gramps-web` 也可以指向它——相同的数据、相同的家谱/用户，只是在另一个端口上提供不同的界面。如何连接见 [Deploying#running-gramps-web-alongside-gramps-connect](Deploying.zh_CN#running-gramps-web-alongside-gramps-connect)。

## Gramps Connect 支持哪些家谱文件格式？ <a id="what-genealogy-file-formats-does-gramps-connect-support"></a>

Gramps XML（`.gramps`）和 GEDCOM（`.ged`）——与 Gramps 桌面版和 gramps-web 使用的格式相同，因此一棵家谱可以在三者之间自由迁移。

## 我可以同时在多个浏览器标签页中打开 Gramps Connect 吗？ <a id="can-i-have-gramps-connect-open-in-more-than-one-browser-tab-at-once"></a>

可以——每个标签页都是同一个 `gramps-web-api` 后端的独立客户端（见[架构](Architecture.zh_CN)）；标签页之间从不互相通信，也不会自己存储您的家谱数据。在不同标签页中处理不同的成员、地点或事件是完全安全的，增加的负载也可以忽略不计——每个标签页唯一的后台活动就是实时同步每隔几秒进行的一次小型轮询（见 [Architecture#live-sync](Architecture.zh_CN#live-sync)）。

有两点让这种做法真正安全，而不只是“通常没问题”：

- **存储的作用范围让标签页之间互不干扰。** 您的登录信息保存在每个标签页各自的 `sessionStorage` 中，所以每个标签页都会开始自己的会话（见[底层细节](Under-the-Hood.zh_CN#browser-storage-sessionstorage-vs-localstorage)）。标签页之间*确实*共享的，只有 `localStorage` 中少量的界面偏好设置（列宽、上次展开的树节点等）——从不包括家谱数据。
- **唯一真正的风险——在两个标签页中编辑同一条记录——会在造成损害之前被拦截。** 保存一个成员/事件/地点等是整个对象的写入；在发出之前，应用会重新获取该记录，并与您打开它进行编辑时的内容进行比较（`app/src/store/draftStack.ts` 的 `saveAll()`）。如果它在此期间在别处被修改了——另一个标签页，或共享服务器上的另一位用户——保存就会被阻止，并显示一条错误，提示您重新打开它，而不是悄悄覆盖先保存者的修改。

## 在多个标签页中使用桌面版的 SQLite 数据库安全吗？ <a id="is-the-desktop-builds-sqlite-database-safe-to-use-from-multiple-tabs"></a>

安全。尽管 gramps-connect-desktop 把您的家谱存储在单个 SQLite 文件中，但每个浏览器标签页都与同一个本地 `gramps-web-api` 副本通信，而该服务器被特意配置为一次只处理一个请求（`standalone/launcher.py` 中的 `threaded=False`），而不是同时处理多个。这并不是意外造成的瓶颈——之所以这样做，是因为如果两个请求同时调用 `close()`，Gramps 的 SQLite 后端可能会永久锁住数据库（已实际确认：导入一个约一万个对象的真实家谱后立即刷新页面就能复现，而且不杀掉进程的话家谱再也无法恢复）。让所有请求都经过一个线程串行处理，从根本上避免了这种竞态，因此无论您打开多少个标签页，该文件都不会同时被两个请求访问。

## 我在哪里提问或报告问题？ <a id="where-do-i-ask-questions-or-report-a-problem"></a>

讨论在 [Gramps Discourse 论坛](https://gramps.discourse.group/c/gramps-connect/35)上进行；欢迎向 [gramps-connect 仓库](https://github.com/dsblank/gramps-connect)提交 issue 和 pull request。见[开发](Development.zh_CN#contributing)。

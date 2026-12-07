<!-- translated-from-sha: 3a0e7ec83033 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Installing) · [Deutsch](Installing.de) · [Español](Installing.es) · [Français](Installing.fr) · [Nederlands](Installing.nl)*
<!-- wiki-i18n:available-in:end -->

# 安装（gramps-connect-desktop）

**gramps-connect-desktop** 是 Gramps Connect 的独立版本：一个可下载的应用，把 [`app/`](Architecture.zh_CN) 前端和 `gramps-web-api` 后端连同 SQLite 打包在一起，完全在您自己的电脑上运行。它是如今试用 Gramps Connect 最简单的方式，也是在自己的家谱上进行日常工作时 Gramps 桌面版的真正替代品——而不是其他什么东西的受限预览版。

它在设计上就是单用户的：默认情况下它只监听 `127.0.0.1`，因此它的任何部分都无法通过网络访问（如需更改，请参阅[配置](#choosing-the-port-or-reaching-it-from-another-computer)）。首次启动时，它会请您创建自己的账号（见[您的账号](#your-account)）。如果您希望全家人登录同一棵共享家谱，或者想亲眼看到实时协作功能，请改看[部署](Deploying.zh_CN)——独立版看不到别人的编辑出现。

当前所有下载都在**[最新发布版](https://github.com/dsblank/gramps-connect/releases/latest)**中。它们都从一棵空家谱开始——运行后，通过应用自己的 家谱 → 导入... 界面导入您自己的 Gramps XML（`.gramps`）或 GEDCOM（`.ged`）文件。

首次运行会在您的主目录中创建一个保存该家谱的小数据目录（`.gramps-connect-desktop`）；之后的运行会复用它。删除该文件夹即可恢复为空白状态。这些都是未签名、仅支持 x86_64 的构建，因此会出现下文所述的操作系统警告——这并不表示出了什么问题。

## Windows

1. 从[最新发布版](https://github.com/dsblank/gramps-connect/releases/latest)下载 `gramps-connect-desktop-windows.zip` 并解压（右键 → 全部解压缩）。
2. 打开解压后的文件夹，双击 `gramps-connect-desktop.exe`。
3. 由于这不是已签名的可执行文件，Windows 很可能会显示 **SmartScreen** 警告（“Windows 已保护你的电脑”）。点击**更多信息**，然后点击**仍要运行**。
4. 一个运行该应用的窗口会自动打开。第一次请创建您的账号，之后用它登录。

## macOS（Apple 芯片） <a id="macos-apple-silicon"></a>

适用于 M1/M2/M3/M4 Mac。

1. 从[最新发布版](https://github.com/dsblank/gramps-connect/releases/latest)下载 `gramps-connect-desktop-macos-arm64.zip` 并解压（双击，或右键 → 打开，取决于您的 Mac 设置），得到 `gramps-connect-desktop.app`。
2. 双击 `gramps-connect-desktop.app`。此构建已使用 Developer ID 签名并经过 Apple 公证，因此应当可以正常打开，完全不会出现 Gatekeeper 警告。如果仍然出现，请参阅下文的故障排除。
3. 一个运行该应用的窗口会自动打开。第一次请创建您的账号，之后用它登录。

## macOS（Intel） <a id="macos-intel"></a>

适用于较旧的 Intel 处理器 Mac（Apple 芯片之前）。步骤与上面的 Apple 芯片相同，只是改为下载 `gramps-connect-desktop-macos-intel.zip`。

## Linux（.deb——Debian、Ubuntu 及其衍生版） <a id="linux-deb--debian-ubuntu-and-derivatives"></a>

1. 从[最新发布版](https://github.com/dsblank/gramps-connect/releases/latest)下载 `.deb` 文件（`gramps-connect-desktop_*_amd64.deb`）。
2. 安装：`sudo apt install ./gramps-connect-desktop_*_amd64.deb`（由于是从本地文件而不是软件源安装，apt 很可能会警告该软件包未签名——这是预期的，见故障排除）。
3. 在终端中运行 `gramps-connect-desktop`，或在应用程序菜单中找到“Gramps Connect Desktop”。
4. 它会在自己的**原生窗口**中打开，使用系统中已有的 GTK3 + WebKit2（在 Linux 桌面上很常见——许多应用本来就依赖它们；本软件包不包含这两者）。如果您的系统没有它们，则会改为在**浏览器标签页**中打开（见故障排除）。第一次请创建您的账号，之后用它登录。
5. 卸载：`sudo apt remove gramps-connect-desktop`。

## Linux（.rpm——Fedora、RHEL、AlmaLinux 及其衍生版） <a id="linux-rpm--fedora-rhel-almalinux-and-derivatives"></a>

1. 从[最新发布版](https://github.com/dsblank/gramps-connect/releases/latest)下载 `.rpm` 文件（`gramps-connect-desktop-*.x86_64.rpm`）。
2. 安装：`sudo dnf install ./gramps-connect-desktop-*.x86_64.rpm`（在没有 `dnf` 的系统上，`sudo rpm -i gramps-connect-desktop-*.x86_64.rpm` 也可以，只是不会自动解析依赖）。与上面的 `.deb` 一样，从本地文件安装意味着 dnf/rpm 很可能会警告该软件包未签名——这是预期的。
3. 在终端中运行 `gramps-connect-desktop`，或在应用程序菜单中找到“Gramps Connect Desktop”。
4. 它会在自己的**原生窗口**中打开（或回退到浏览器标签页）——与上面的 `.deb` 相同。第一次请创建您的账号，之后用它登录。
5. 卸载：`sudo dnf remove gramps-connect-desktop`。

## 您的账号 <a id="your-account"></a>

没有内置的登录账号。应用第一次启动时，会请您**创建管理员账号**：选择用户名和密码，并填写您的姓名和电子邮件（电子邮件用于在您忘记密码时重置密码）。该账号就是桌面版家谱的站点管理员，创建后您会立即登录。之后，应用会显示普通的登录表单。

如果您用 `--host` 启动应用，让其他电脑也能访问它，请在别人打开它之前创建您的账号：在任何账号存在之前，谁先打开应用，谁就会创建它。

此前的版本会创建一个固定的 `admin` 账号，密码为 `admin`。已有该账号的安装会保留它；只要它的密码仍是 `admin`，应用启动时终端就会提示这一点。请通过用户菜单 → **个人资料** 修改密码，尤其是当其他电脑可以访问该应用时。

## 多棵家谱 <a id="more-than-one-tree"></a>

桌面应用可以容纳多棵家谱，而不只是启动时的那一棵。您的账号就是站点管理员，因此可以通过 **家谱 → 管理家谱…** 创建更多家谱、重命名它们，以及启用或停用它们。每棵家谱都把自己的照片和其他媒体保存在单独的文件夹中（`.gramps-connect-desktop` 里的 `media/<家谱 ID>/`），所以各家谱永远看不到彼此的文件。

### 从早期版本升级 <a id="upgrading-from-an-earlier-version"></a>

早期版本只运行一棵家谱，设置方式也不同。较新版本首次启动时，会自动转换您的数据文件夹，您无需做任何事。这些版本的 `admin` 登录账号会成为您现有家谱的站点管理员，您添加的其他账号会以相同的角色留在该家谱中，您的媒体文件会移入该家谱自己的文件夹。终端会打印一行，说明转换了什么。此操作只进行一次。如果中途被打断，会在您下次启动应用时完成。

### 使用 Gramps 桌面版中的家谱 <a id="using-a-family-tree-from-desktop-gramps"></a>

如果您已经在 Gramps 6.0 中维护家谱，Gramps Connect Desktop 可以直接按原样使用它：同一个数据库、同一个媒体文件夹，无需导出、导入或复制任何内容。您在任一程序中所做的更改，在另一个程序中也会看到。

以站点管理员身份登录，打开 **家谱 → 管理家谱…**，然后点击 **从 Gramps…**。列表中显示 Gramps 在其常用位置保存的家谱。对于保存在别处的家谱，点击 **家谱文件夹** 旁边的 **选择…**，选取 Gramps 保存它的文件夹（包含 `sqlite.db` 的那个），或输入它的路径。媒体文件夹一开始是该家谱在 Gramps 中自己的“相对媒体路径的基本路径”，用它旁边的 **选择…** 按钮可以更改。**选择…** 会打开您电脑自己的文件夹对话框，因此只会出现在运行 Gramps Connect Desktop 的那台电脑上。在 Linux 上它需要 `zenity` 或 `kdialog`，大多数桌面环境已经自带；没有它们时，请输入路径。在执行任何操作之前，对话框会告诉您该家谱有多少媒体文件可以显示。如果找不到媒体文件夹，或家谱没有设置媒体文件夹，您仍然可以使用这棵家谱；它的照片和文档只是显示为缺失。点击 **使用这棵家谱**，然后像选择其他家谱一样选择它。在列表中，以这种方式使用的家谱带有 **Gramps** 标签。

同一时间只能有一个程序修改家谱。Gramps 打开家谱时会将其锁定，Gramps Connect 会在顶部显示 **只读：已被 Gramps 锁定**，此时在这里无法修改任何内容。在 Gramps 中关闭这棵家谱（或退出 Gramps），即可在 Gramps Connect 中重新进行修改。

有时锁会残留下来：当 Gramps 或某个脚本在没有关闭家谱的情况下停止运行时。Gramps Connect 无法把这种情况与 Gramps 确实打开着家谱区分开来，因此这样的家谱在 **从 Gramps…** 列表中会一直显示为 **已锁定**，使用时也是只读的。在 Gramps 中打开再关闭这棵家谱即可解除锁定。站点管理员也可以点击 **解锁…**（在列表中，或点击顶部的只读标签），它会说明是谁、在什么时候锁定了这棵家谱，并先询问确认，就像 Gramps 自己的“解除锁定”一样。只解锁 Gramps 没有在使用的家谱：否则两个程序可能同时修改它。

当您在 Gramps 中修改家谱时，Gramps Connect 会在 Gramps 关闭它后察觉到，更新自己的搜索，并提示重新加载，以便您看到这些更改。在 Gramps 中所做的更改不会出现在 Gramps Connect 的 **历史** 中，也无法在那里撤销；请使用 Gramps 自己的撤销功能。

家谱必须以 SQLite（Gramps 6 的默认格式）存储，并且由 Gramps Connect 所使用的同一版本 Gramps（6.0）创建。Gramps Connect 从不升级您的家谱。如果 Gramps 之后升级了它，例如在您安装了更新版本的 Gramps 之后，Gramps Connect 会显示 **无法打开这棵家谱** 并说明原因，而您仍可以在 Gramps 中继续使用它。

当照片和其他文件在 Gramps 中的路径是相对于媒体文件夹的路径时（例如 `photos\grandma.jpg`），它们就会显示出来。以完整路径保存的文件（`D:\media\grandma.jpg`）以及位于媒体文件夹之外的文件会显示为缺失。Gramps Connect 不会更改您的路径。如果您希望这些文件显示出来，Gramps 的 **工具 → 实用程序 → 媒体管理器 → 从绝对路径转换到相对路径** 会改写媒体文件夹内的完整路径；它只更改家谱中保存的路径，不会移动任何文件。

Gramps Connect 会添加一些自己的文件：家谱文件夹中的 `undo.db`（它的历史），以及您在 Gramps Connect 中添加的照片（放在媒体文件夹中）。Gramps 会忽略这两者。同一对话框中的 **停止使用…** 会把这棵家谱从 Gramps Connect 中移除，并让每个文件保持原样。如果家谱文件夹位于未连接的驱动器上，应用仍会启动，该家谱会显示为不可用，直到驱动器重新连接。

### 把家谱的媒体放在别处 <a id="keeping-a-trees-media-somewhere-else"></a>

就像 Gramps 桌面版的“相对路径的基础路径”一样，每棵家谱都可以使用电脑上任意位置的自己的媒体文件夹，例如 Gramps 桌面版已经为该家谱使用的文件夹。把 `.gramps-connect-desktop/media/` 中该家谱的文件夹替换为指向您想要的文件夹的链接：

1. 关闭应用。
2. 在 `.gramps-connect-desktop/media/` 中找到该家谱的文件夹。那里的每个文件夹都以一棵家谱的 ID 命名（在浏览器中，ID 也会显示在地址里 `#/t/` 之后）。把其中的内容移到您的另一个文件夹，然后删除这个空文件夹。
3. 创建一个同名的链接。在 Linux 或 macOS 上：`ln -s /path/to/your/media ~/.gramps-connect-desktop/media/<家谱 ID>`。在 Windows 上，在命令提示符中：`mklink /J "%USERPROFILE%\.gramps-connect-desktop\media\<家谱 ID>" "D:\Your\Media"`。
4. 重新启动应用。

链接必须是家谱文件夹本身。指向家谱文件夹*内部*其他位置的链接不起作用：出于安全考虑，服务器会拒绝打开实际位于家谱文件夹之外的文件。家谱中的媒体路径必须相对于所链接的文件夹，就像 Gramps 桌面版的基础路径指向那里时一样。如果您的路径是绝对路径，请先在 Gramps 桌面版中用 **工具 → 实用程序 → 媒体管理器 → 从绝对路径转换到相对路径** 进行转换。

您在 Gramps Connect 中添加的任何内容（照片、已保存的过滤器、Gramplet、报告）也会保存到所链接的文件夹中，文件名是很长的校验和。如果该文件夹所在的驱动器未连接，应用仍会启动。它会打印一条警告，在驱动器重新连接之前，该家谱的媒体会显示为缺失。

## 配置 <a id="configuration"></a>

gramps-connect-desktop 无需任何配置即可工作。唯一可选的设置是外发电子邮件：默认情况下，任何会发送邮件的操作（密码重置、邮箱确认、新用户通知——虽然在单用户版本上并没有要通知的人）都会直接失败并提示“Connection was refused”，因为您的电脑上没有可供它连接的邮件服务器。要真正发送这些邮件，请在启动应用前设置以下环境变量：

| 变量 | 用途 |
| --- | --- |
| `GRAMPSWEB_EMAIL_HOST` | SMTP 服务器主机名 |
| `GRAMPSWEB_EMAIL_PORT` | SMTP 服务器端口（默认 `465`） |
| `GRAMPSWEB_EMAIL_HOST_USER` | SMTP 登录用户名 |
| `GRAMPSWEB_EMAIL_HOST_PASSWORD` | SMTP 登录密码 |
| `GRAMPSWEB_DEFAULT_FROM_EMAIL` | 所发邮件的“发件人”地址 |
| `GRAMPSWEB_EMAIL_USE_SSL` | `true`/`false`——隐式 TLS/SSL 连接 |
| `GRAMPSWEB_EMAIL_USE_STARTTLS` | `true`/`false`——通过 STARTTLS 升级的普通连接 |
| `GRAMPSWEB_EMAIL_USE_TLS` | `true`/`false`——较旧的别名；建议使用上面两个（默认 `true`，即隐式 TLS） |

只有您设置的变量才会生效；未设置的项会回退到 gramps-web-api 对该选项的默认值。例如，要通过 Gmail 使用[应用专用密码](https://support.google.com/accounts/answer/185833)发送：

```bash
GRAMPSWEB_EMAIL_HOST=smtp.gmail.com \
GRAMPSWEB_EMAIL_PORT=587 \
GRAMPSWEB_EMAIL_HOST_USER=you@gmail.com \
GRAMPSWEB_EMAIL_HOST_PASSWORD=your-app-password \
GRAMPSWEB_EMAIL_USE_STARTTLS=true \
GRAMPSWEB_DEFAULT_FROM_EMAIL=you@gmail.com \
./gramps-connect-desktop
```

从终端运行时，`--browser` 会在 macOS/Windows 上跳过原生窗口，始终改在您的默认浏览器中打开——与 Linux 总是使用的回退方式相同（见[架构](Architecture.zh_CN#repo-layout)），只是由您主动选择而不是自动发生。如果您更想使用自己浏览器的开发者工具/扩展，或者在出现异常时想排除原生 webview 的问题，这会很方便：

```bash
./gramps-connect-desktop --browser
```

### 把应用的数据放在别处 <a id="keeping-the-apps-data-somewhere-else"></a>

gramps-connect-desktop 保存的所有内容都位于您主文件夹中的 `.gramps-connect-desktop`。若要把它放在别处，例如在不碰自己数据的情况下试用新版本，请在启动应用之前把 `GRAMPS_CONNECT_DESKTOP_DIR` 设为另一个文件夹：`GRAMPS_CONNECT_DESKTOP_DIR=~/gc-test gramps-connect-desktop`。文件夹对话框以及对 Gramps 桌面版家谱的查找仍然使用您的主文件夹。

### 选择端口，或从另一台电脑访问 <a id="choosing-the-port-or-reaching-it-from-another-computer"></a>

默认情况下，应用监听 `127.0.0.1:5050`，因此只有运行它的那台电脑能打开它。`--port` 可选择其他端口，例如当 5050 已被其他程序占用时：

```bash
./gramps-connect-desktop --port 8080
```

`--host 0.0.0.0` 还会接受来自您网络中其他设备的连接，例如在主电脑上运行它，再从另一个房间的笔记本电脑上使用。终端随后会打印在另一台设备上要打开的地址，例如 `http://192.168.1.20:5050`。您的防火墙可能需要放行该端口。

这样做之前，请先创建您的账号：在任何账号存在之前，谁先打开应用，谁就会创建它。如果您还保留着早期版本的 `admin` 账号且密码仍是 `admin`，请先修改该密码（用户菜单 → **个人资料**）。只在您信任的网络上这样做。连接使用的是未加密的 HTTP，而连接公共 Wi-Fi 的笔记本电脑并不是安全的使用场所。要正式共享家谱，请参阅[部署](Deploying.zh_CN)。

## 故障排除 <a id="troubleshooting"></a>

- **Windows SmartScreen（“Windows 已保护你的电脑”）**——这是预期的，因为此构建未经代码签名。点击**更多信息** → **仍要运行**。
- **macOS Gatekeeper（“无法打开，因为 Apple 无法检查其是否包含恶意软件”）**——此构建已使用 Developer ID 签名并经过 Apple 公证，所以不应发生这种情况。如果发生了，请先尝试一次性清除整个 `.app` 的隔离标记：`xattr -cr gramps-connect-desktop.app`（在终端中、在您解压它的文件夹里运行）。也请报告这个问题——这很可能意味着公证凭证在下载/解压后没有如预期那样保留下来，或者构建没有被正确公证。
- **apt/dnf 警告 `.deb`/`.rpm` 未签名，或跳过了 OpenPGP 检查**——这是预期的。这些软件包由本仓库自己的 CI 构建，并未发布到已签名的发行版软件源中，因此从本地文件安装时总会这样；这并不表示有什么问题。
- **`dnf: command not found` / `rpm: command not found`**——您的发行版基于 Debian/Ubuntu（或者出于其他原因没有提供 `rpm`），因此 `.rpm` 软件包不是合适的下载。请改为获取 `.deb` 文件，并用 `sudo apt install ./gramps-connect-desktop_*_amd64.deb` 安装（见上文的 `.deb` 部分）。
- **在任何平台上都没有出现窗口或浏览器标签页**——一旦服务器启动，应用总会尝试自动打开一个；如果因故失败，请自己打开 `http://127.0.0.1:5050`（或您用 `--port` 指定的端口）。如果那里也没有任何服务在监听，说明在此之前就有东西崩溃了——请查看终端输出中的错误（Windows：在 `cmd`/PowerShell 窗口中运行 `gramps-connect-desktop.exe`，而不是双击，这样才能看到输出），并考虑附上该输出提交一个 issue。
- **应用无法启动 / 端口已被占用**——每个端口只能运行一个实例（除非指定了 `--port`，否则为 `5050`）。关闭其他正在运行的副本，或任何占用该端口的程序，然后重试，或者用 `--port` 在另一个端口上启动这个实例。
- **打开的是浏览器标签页而不是原生窗口**——应用总是先尝试原生窗口，如果做不到就会自动回退：在 Windows 上无法使用 WebView2（Windows 10/11 默认自带），或在 macOS 上无法使用 WKWebView（始终存在），或者在 Linux 上系统中没有安装 GTK3 + WebKit2（安装 `python3-gi`、`gir1.2-gtk-3.0` 和 `gir1.2-webkit2-4.1`，或您发行版中的等价软件包，然后重新启动即可获得原生窗口）。无论哪种情况，应用在浏览器标签页中都能完整工作——这只影响它的呈现方式，而不影响它能做什么。
- **从一棵空白家谱重新开始**——删除主目录中的 `.gramps-connect-desktop` 文件夹，然后重新启动。
- **想要真正的多用户部署，而不是这个单用户本地版本？** 请参阅[部署](Deploying.zh_CN)。

关于数据安全，以及 gramps-connect-desktop 与 Gramps 桌面版和服务器部署的比较，另请参阅[常见问题](FAQ.zh_CN)。

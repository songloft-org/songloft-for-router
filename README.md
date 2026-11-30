# songloft-for-router

本仓库提供面向家庭场景的路由器与光猫部署方案，由于路由器与光猫是家庭中常见的基础网络设备，天然支持 24 小时不间断运行，非常适合用于部署 [SongLoft](https://github.com/songloft-org/songloft)（轻量级自建音乐库管理与串流服务），帮助用户轻松部署 SongLoft 服务。项目覆盖 OpenWrt、Entware 与梅林（Merlin，含 SWRTdev / Koolshare 软件中心）三类主流路由器固件生态。

## 项目结构

- `openwrt/`：OpenWrt 官方包管理格式，包含 `songloft`（含 `songloft-lite` 无 Web UI 变体）以及配套的 `luci-app-songloft` LuCI 管理界面
- `entware/`：Entware 包管理格式，适用于安装 Entware 的各类路由器/NAS/光猫
- `merlin/`：梅林第三方固件离线安装包，包含 `songloft-SWRT`（SWRTdev 软件中心）与 `songloft-koolshare`（Koolshare 软件中心）两个版本
- `docs/`：使用文档
- `script/`：维护脚本

## 更新打包版本

运行以下脚本，自动查找 SongLoft 最新稳定版本标签，并同步更新 Entware 和 OpenWrt 的服务端版本、源码 SHA256、`pkg/tag` 子模块固定提交及 SHA256。更新检查只关注服务端，不查询 player Release：

```sh
./script/update-version.py
# 指定版本会强制下载检查，即使当前版本相同：
./script/update-version.py 2.13.2
```

不传版本号时，仅先查询最新稳定版本标签；只有上游服务端版本更高时才获取源码并更新 Makefile。版本相同时跳过全部后续步骤，不下载资源、不检查 Release、不打标签、不编译；也不会自动降级。player 单独更新不会触发编译。显式传入版本号仍可强制检查同版本。

准备更新时，主源码和子模块压缩包必须能完整下载。下载失败时不写入 Makefile，也不触发后续发布；下次检查可以重试。脚本在全部源码下载和校验成功后才写入两个 Makefile，升级版本时将 `PKG_RELEASE` 重置为 `1`；强制检查同版本会保留打包修订号。

编译时选择 `web_mode`，默认 `strict`（严格匹配）：

| 模式 | player Web 选择规则 |
| --- | --- |
| `strict`（默认） | 使用与服务端相同版本标签的稳定 player Release；缺失则构建失败，不自动回退 |
| `latest` | 使用构建准备时 GitHub `/releases/latest` 返回的最新稳定 player Release，允许前后端版本号不同 |

两种模式均要求 `songloft-web-embedded.tar.gz` 已上传完成且大小非零。每个平台在启动架构矩阵前解析一次版本和 SHA256，将准备好的 Makefile 共享给所有架构；SDK 使用固定版本的 URL 下载并校验，不使用可变化的 `latest/download` 地址。准备结果只用于本次构建，不提交回仓库。同一服务端版本选择 `latest` 重建时，可能包含更新的前端；该模式不保证 API 兼容。

本地编译前先准备对应平台的 Web 配置：

```sh
# 默认严格匹配服务端版本：
python3 script/prepare-web.py entware
# 使用最新稳定 player：
python3 script/prepare-web.py openwrt --mode latest
# 下载 Web 压缩包，额外验证 GitHub 提供的 SHA256：
python3 script/prepare-web.py openwrt --mode strict --verify-web
```

需要 Python 3.6+、curl 和 GitHub 网络访问；可通过 `GITHUB_TOKEN` 提高 API 限额。源码与子模块均从 codeload 压缩包下载，不使用 Git 拉取。Web 资源优先使用 GitHub 发布资产的 SHA256，未提供时自动下载计算；构建时 SDK 会校验资源。原 `update-version.py --verify-web` 已移至 `prepare-web.py --verify-web`。

GitHub Actions 的 `Check upstream and build router packages` 每天北京时间 09:00 自动检查一次，定时任务使用 `strict`；也可在 Actions 页面点击 **Run workflow**，选择 `web_mode`。只有确认服务端版本更高、源码获取成功且两个 Makefile 更新成功，才继续提交配置、创建 `entware-版本号` 和 `openwrt-版本号` 标签并检查对应 Release。正式 Release 已存在时跳过编译；Release 缺失或为草稿时调用对应编译工作流，无需额外配置 PAT。源码获取或更新失败时，后续发布步骤全部跳过。手动推送这两类标签也会触发编译，使用默认 `strict`。

两个平台的 `Release ... packages` 工作流也支持 **Run workflow**：填写已有发布标签并选择 `web_mode`，可在服务端版本不变时主动重建，或在严格匹配失败后改用 `latest`。构建准备失败（例如严格匹配的 player Release 缺失）会阻止该平台后续编译和发布。

新版本先创建草稿 Release，等该平台全部构建及上传成功后才正式发布，并删除该平台较旧版本的 Release（含附件）及对应标签，OpenWrt、Entware 各保留一个最新成功版本。失败构建保留草稿与上一成功版本，可手动重跑失败任务；每日检查不会因同版本 Release 缺失或为草稿而重新编译。Merlin 发布不参与清理。定时工作流需存在于默认分支，仓库规则须允许 `GITHUB_TOKEN` 写入版本提交、标签和 Release。

维护脚本的本地测试：

```sh
PYTHONDONTWRITEBYTECODE=1 python3 test/update-version.test.py
PYTHONDONTWRITEBYTECODE=1 python3 test/prepare-web.test.py
```

## 安装文档

发布包可从以下 GitHub Releases 下载：

| 固件生态 | 发布包 | 安装与使用文档 |
| --- | --- | --- |
| OpenWrt | [下载 OpenWrt 发布包](https://github.com/songloft-org/songloft-for-router/releases?q=openwrt) | [OpenWrt 安装与使用文档](docs/cn/openwrt.md) |
| Entware | [下载 Entware 发布包](https://github.com/songloft-org/songloft-for-router/releases?q=entware) | [Entware 安装与使用文档](docs/cn/entware.md) |
| 梅林（Merlin） | [下载 Merlin 发布包](https://github.com/songloft-org/songloft-for-router/releases?q=merlin) | [梅林（Merlin）安装与使用文档](docs/cn/merlin.md)（⚠️ 只在 SWRT 下测试通过） |

## 部署建议

对于内存资源有限的嵌入式设备（路由器/光猫），建议部署 **lite 版本**（不含内置 Web UI），运行时内存占用约 **27 MB**，非常适合资源受限的设备。

lite 版本需要单独部署 Web 客户端（前端），可选方案：

- **Flutter 客户端**（iOS / Android / macOS / Windows / Linux）：直接连接 SongLoft 服务，无需在路由器上部署前端，推荐大多数用户使用。
- **网页版客户端**：如需在浏览器中访问，可将 [songloft-player-flutter](https://github.com/songloft-org/songloft-player-flutter) 前端静态文件部署到路由器上，搭配轻量级静态文件服务器 [darkhttpd](https://github.com/emikulic/darkhttpd) 提供服务。`darkhttpd` 是一个开箱即用的静态文件 HTTP 服务器，单一二进制、无需安装配置；采用事件循环单线程模型，内存占用仅几十 KB；利用 `sendfile()` 零拷贝加速文件传输，支持断点续传（Range 请求）和 Keep-Alive，非常适合在路由器等嵌入式设备上托管前端静态文件。

## 关于 SongLoft

SongLoft 是一个使用 Go 编写的轻量级自建音乐库管理与串流服务，支持本地音乐管理、网络歌曲、电台及歌单等功能。更多信息请参考官方仓库：[songloft-org/songloft](https://github.com/songloft-org/songloft)。

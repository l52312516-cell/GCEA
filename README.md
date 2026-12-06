# GCEA

Genshin Communication & Event Adapter · 原神通信与事件适配器

本仓库用于发行版下载、更新说明和问题反馈，不公开核心源码。

## 下载

在 [Releases](https://github.com/l52312516-cell/GCEA/releases) 下载最新正式版的 Windows x64 便携 ZIP 和同名 SHA256 文件。请下载 Release 附件中的便携 ZIP；GitHub 自动生成的 Source code 归档不是可运行程序。

## 使用

1. 安装 [Npcap](https://npcap.com/#download)。
2. 将完整便携 ZIP 解压到可写目录，双击 gcea.exe，按提示操作。
3. 在本机面板填写当前启动窗口的 Token，验证会话后手动启用协议代理。
4. 保持代理运行到当前游戏连接结束。升级前先结束连接，将新版解压到新目录。

程序附带 Python 和 WinDivert，无需另装 .NET 或 Python。第三方授权声明随包保留在 notices。

仪表盘支持手动检查本仓库的正式 Release，只提示下载，不在运行中自动替换程序。

## 查询更新与镜像

在仪表盘“软件更新”中点击“检查更新”。查询和下载镜像可分别配置，留空使用官方源。当前已测试的查询前缀为 `https://gh-proxy.com/`；下载可使用 `https://gh-proxy.com/` 或 `https://ghfast.top/`。查询镜像失败时尝试官方源，并保留官方下载入口。

镜像由第三方提供，可用性会变化。下载后请核对同版本 SHA256；镜像中的 ZIP 和校验文件相互匹配不代表发布者数字签名。

## 运行资料

使用后产生的 work 目录可能含会话密钥、设置、日志和缓存，请勿上传或转发。对外分享原始 Release ZIP。反馈问题时遮挡 Token、账号、个人路径及聊天内容。

## 保护与验证范围

核心采用 NativeAOT 原生编译，提高逆向成本，不保证无法逆向。Python 插件和面板资源可读取。具体功能、限制和测试范围以每个 Release 的说明及验证附件为准。

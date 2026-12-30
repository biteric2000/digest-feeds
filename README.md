# digest-feeds

「每日启示」（digest_reader）App 的内容数据仓：每天一期的 Hacker News 中文日报 JSON、加密思路面板数据，以及 App 更新清单与安装包。

本仓库为 **公开只读数据源**，Android App 匿名拉取，不需要登录。同一份内容有两个镜像：

- GitHub：https://github.com/biteric2000/digest-feeds
- AtomGit：https://atomgit.com/biteric2000/digest-feeds

两个仓库由同一发布脚本同步写入，内容逐字节一致。

## 目录结构

| 路径 | 内容 |
| --- | --- |
| `feeds/hn.zh/issues/<YYYY-MM-DD>.json` | 每日一期 HN 中文日报（内容信封，schemaVersion 1；同一日期可有 `-rN` 修订文件） |
| `app-data/hn-reports/` | 思路面板加密报告（AES-256-GCM）与 `manifest.json` |
| `feeds/app/latest.json` | App 最新版本清单（versionCode / apkUrl / sha256 / sizeBytes / notes） |
| Releases（`app-v<版本>-<code>`） | Android 安装包 `digest_reader-v<版本>-<code>.apk` |

## 数据约定

- 期次文件不可变：修订递增生成新文件，不覆盖旧内容；App 侧有本地账本与 sha256 复验。
- 数据为公开信息（Hacker News 原始条目）的中文归纳与摘录，不含个人信息。
- 日期均为北京时间（UTC+8）。

## 读取示例

```bash
# AtomGit 匿名读取（国内直连）
curl -L "https://api.atomgit.com/api/v5/repos/biteric2000/digest-feeds/raw/feeds/hn.zh/issues/2026-12-28.json"

# GitHub 匿名读取
curl -L "https://raw.githubusercontent.com/biteric2000/digest-feeds/main/feeds/hn.zh/issues/2026-12-28.json"
```

匿名列目录需用 `api.github.com` Contents API（GitHub）或读取发布清单；AtomGit 的仓库元数据接口不支持匿名访问，App 侧以静态清单/按日期取文件为准。

## 安装包

最新版见 `feeds/app/latest.json`。Release 附件下载：

- GitHub：`https://github.com/biteric2000/digest-feeds/releases`
- AtomGit：`https://atomgit.com/biteric2000/digest-feeds/releases`

安装包签名固定（debug keystore，仅用于覆盖升级），请核对 `latest.json` 里的 sha256。

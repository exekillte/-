# Mini-Program

公开可复用工具的源码与下载入口。**正式公开版本以本仓库 `main` 分支的固定路径为准。**

> 找最新版时，先看下面的「当前维护版本」；不要从旧 commit、聊天附件或根目录历史副本中猜版本。

## 当前维护版本

| 工具 | 当前版本 | 状态 | 最新源码 / 下载 | 使用说明 |
|---|---|---|---|---|
| 学习通作业图文导出（AI友好版） | `1.3.1` | 维护中 | [安装 / 更新脚本](https://raw.githubusercontent.com/exekillte/Mini-Program/main/userscripts/chaoxing-question-export/chaoxing-question-export.user.js) | [使用说明](userscripts/chaoxing-question-export/README.md) |
| Clash Verge Rev / FlClash 智能分流 | `2026-12-10.1` | **试运行** | [获取最新版 JS（Raw）](https://raw.githubusercontent.com/exekillte/Mini-Program/main/network/clash-verge-rev/clash-verge-rev-extension.js) | [桌面端](network/clash-verge-rev/README.md) · [Android](network/flclash-android/README.md) · [更新日志](network/clash-verge-rev/CHANGELOG.md) |

**Clash 版本状态说明：** JavaScript 编译和模拟订阅回归测试已通过；真实机场环境、Meta / Muse 服务可用性及长连接稳定性仍需实际验收。因此 `2026-12-10.1` 是当前最新公开源码，但仍标记为试运行，不等于已完成生产环境验收。

## 历史 / 兼容下载

以下文件仍可下载，但不能与当前维护版本混为一谈。

| 工具 | 公开文件状态 | 下载入口 | 说明 |
|---|---|---|---|
| PDF 工坊 | `2025-12-24` 历史 HTML 快照 | [旧版 HTML](https://raw.githubusercontent.com/exekillte/Mini-Program/main/apps/pdf-toolbox.html) | 当前维护版为 **1.1.4**，不在本公开仓库；此处文件不是最新版。 |
| PDF 合并 | `2025-12-24` 历史 HTML 快照 | [HTML 文件](https://raw.githubusercontent.com/exekillte/Mini-Program/main/apps/pdf-merge.html) | 未登记后续正式版本，不应仅凭此文件判断当前维护状态。 |
| PDF 提取与导出 | `2025-12-24` 历史 HTML 快照 | [HTML 文件](https://raw.githubusercontent.com/exekillte/Mini-Program/main/apps/pdf-extract.html) | 未登记后续正式版本，不应仅凭此文件判断当前维护状态。 |

PDF 工具的公开规范路径统一位于 `apps/`。根目录下的中文同名文件是历史兼容副本，与 `apps/` 对应文件内容相同，不代表更新版本。

## 目录导航

- [程序目录（机器可读）](catalog.json) — 每个工具的版本、状态、固定路径和下载地址。
- [网络工具总目录](network/README.md) — Clash Verge Rev / FlClash 共享分流方案。
- [正式归档索引](archive-manifests/UPLOADED_FILES.md) — 已归档成果与版本记录。
- [文件交付与版本管理规范](docs/FILE_DELIVERY_POLICY.md) — 固定路径、版本、校验和安全规则。

## 怎样判断最新版

1. **先看本页「当前维护版本」**，只使用表格中的固定 Raw 地址。
2. `catalog.json` 是程序目录的机器可读索引；本页是便于人直接查找的入口。
3. 需要了解改动时，打开项目目录中的 `CHANGELOG.md`。
4. 需要恢复旧版本时，使用 GitHub 的 Commits 历史；不要把旧 commit 链接当成最新版下载地址。
5. 状态含义：`维护中` = 当前公开维护版本；`试运行` = 自动化测试通过但实机验收未完成；`历史快照` = 仅保留旧文件，不承诺是当前最新版。

## 安全边界

本仓库是 **Public**。这里只放可公开的通用源码、工具和规则逻辑，不放个人机场订阅链接、订阅 Token、节点配置、账号密码、Cookie、API Key、私人日志或身份资料。订阅链接等同访问凭证，应单独加密保存；不能因为分流脚本是公开的，就把实际订阅也一起公开。

## 仓库维护

- `main` 是公开源码主分支；正式文件使用稳定路径，更新时覆盖原路径。
- Git commit 历史负责保存版本，不额外堆积 `final2`、`final3` 等重复文件。
- 每次正式更新同步维护 `catalog.json`、本页入口、项目说明和归档索引。
- 发布前必须执行凭证 / 私人数据检查；具体要求见 [安全门禁](docs/FILE_DELIVERY_POLICY.md#public-release-security-gate)。

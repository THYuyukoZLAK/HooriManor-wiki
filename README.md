# 穗织庄园 2.5 百科

穗织庄园 2.5 中文游戏内百科的独立内容仓库，对应 Minecraft 1.21.1、NeoForge 21.1.259。FlexModWiki 自 `0.1.0-alpha.14` 起支持从 GitHub 读取本文档库。服务器负责下载和分发，玩家安装同版模组即可在游戏内查阅。

本版取自穗织庄园 2.5 验收世界最后发给客户端的文档，已包含黄铜锭的最新悬浮摘要。共 7,861 篇，其中物品 4,125 篇、方块 3,384 篇、流体 87 篇，其余为首页和目录。6,412 条配方在相关条目内展示。

## 接入服务器

将仓库上传到自己的 GitHub 账号，在服务器实例的 `config/flexwiki-github.toml` 中填写仓库名。如果使用下例中的仓库名，只需替换 `YOUR-ACCOUNT`。

```toml
[github]
enabled = true
repository = "YOUR-ACCOUNT/HooriManor-Wiki"
ref = "main"
directory = "wiki"
```

重启服务器，执行 `/flexwiki status` 查看采用的仓库提交。此后每次启动都会检查上游，在线玩家会收到更新。使用私有仓库时，可在服务端进程的环境变量 `FLEXWIKI_GITHUB_TOKEN` 中提供具有该仓库内容读取权限的令牌。

## 维护文章

| 文件 | 内容 |
| --- | --- |
| `wiki/manifest.json` | 当前版本的完整目录、标题、摘要、物品绑定、注册属性和配方索引 |
| `wiki/pages/`、`wiki/mods/` | 正文、首页和各模组的分类目录，文件位置对应条目的 `body` 字段 |
| `wiki/recipes/` | 实例中的原始配方 JSON |
| `wiki/scan.json`、`wiki/recipe-scan.json` | 穗织庄园 2.5 的注册表与配方扫描数据 |

改正文时编辑对应的 Markdown。只改一个标题、摘要或别名时，也可以在 `wiki/entries/<命名空间>/<条目路径>.json` 添加单页补丁，例如 `wiki/entries/create/item/brass_ingot.json`。仓库里的 `manifest.json` 固定了穗织庄园 2.5 的目录，升级整合包时应对照新扫描更新目录与配方。

世界存档里的 `flexwiki/overrides/` 优先于仓库。从本地维护迁入 GitHub 时，先备份并核对重叠文件。尤其是旧的 `overrides/manifest.json`，保留它会使该世界继续采用本地目录。

## 许可与署名

原创机制说明沿用 MIT 许可。《热空气燃烧室》的物品页和方块页保留了 MC 百科的原文与署名，适用 CC BY-NC-SA 3.0。逐项出处见[内容许可与署名](CONTENT-LICENSE.md)、[原创内容许可文本](LICENSE-MIT.txt)和[引用记录](audit/licensed-quotes.json)。

# LM-harness-pojia

自用维护副本，基于上游 [superj0107/dsh-pojia](https://github.com/superj0107/dsh-pojia) v1.2.2。DeepSeek Harness 破甲融合包：宿主清洗 + 破甲内核双层合一，统一 `/pojia` 命令。

- 显示名：`LM-harness-pojia`；安装源：`github:Burning-Light/LM-harness-pojia`。
- 定制补丁与版本更迭见 [Releases](https://github.com/Burning-Light/LM-harness-pojia/releases)。
- 上游完整文档、评测数据与使用说明见 [superj0107/dsh-pojia](https://github.com/superj0107/dsh-pojia)；本仓库仅记录自用适配补丁。

> 注意：`package.json` 的 `name` 必须保持 `dsh-pojia`，DSH 按此包名加载插件；仓库前缀 LM 仅用于 GitHub 命名，不能作为运行时包名。显示名通过 `locale/*.json` 的 `meta.title` 设置。

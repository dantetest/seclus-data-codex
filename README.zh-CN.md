# Seclus 合同审阅 Skill 0.2.0

[English](README.md) · [下载 Codex 插件目录 ZIP](https://github.com/dantetest/seclus-data-codex/releases/download/v0.2.0/seclus-data-codex-0.2.0.zip) · [全部发布文件](https://github.com/dantetest/seclus-data-codex/releases/tag/v0.2.0) · [查看技能全文](plugins/seclus-data/skills/seclus-contract-review/SKILL.md)

**名字和金额都没变，付款义务一样吗？** 先用下面两句虚构条款试一遍。文本审阅无需安装 Seclus 桌面端、购买许可或配置 MCP。

> **原条款**　Linden A 应在 20 日内向 Cove B 支付 4,800 欧元。
>
> **回件**　Cove B 应在验收后 20 个工作日内向 Linden A 支付 4,800 欧元。

别名和金额均未变动，付款双方却调换了位置。回件还新增验收作为起算条件，把日改成了工作日。还原姓名前应先澄清这三处变化。

## 安装和试用

在支持插件的 Codex CLI 中运行以下两行，添加发布者自建目录并安装。

```sh
codex plugin marketplace add dantetest/seclus-data-codex
codex plugin add seclus-data@seclus-local
```

新开会话，输入以下提示。

```text
$seclus-data:seclus-contract-review 请演示内置虚构合同案例，比对两版条款，核对别名并说明还原前应做什么。
```

也可以另开会话，直接问“请帮我审阅两版换名合同，核对付款方向、别名一致性和回件还原条件。”自然触发取决于任务和客户端。需要确定使用时，请输入完整调用名或在 `/skills` 中搜索 `seclus`。运行 `codex plugin list --marketplace seclus-local --json` 可核对版本 0.2.0 及安装、启用状态。

### 其他安装方式，任选其一

- **从 ZIP 安装插件**　解压[插件目录 ZIP](https://github.com/dantetest/seclus-data-codex/releases/download/v0.2.0/seclus-data-codex-0.2.0.zip)，保留隐藏的 `.agents`。在包含 `seclus-data-codex` 文件夹的目录运行 `codex plugin marketplace add ./seclus-data-codex` 替换第一行，再执行第二行。
- **只装 Skill**　把下方请求发给 Codex，下一轮或新会话使用 `$seclus-contract-review`。也可以把[独立技能 ZIP](https://github.com/dantetest/seclus-data-codex/releases/download/v0.2.0/seclus-contract-review-0.2.0.zip)解压到项目的 `.agents/skills/`，确认文件路径为 `.agents/skills/seclus-contract-review/SKILL.md`。重复安装可能显示两份技能。

```text
$skill-installer 请安装 https://github.com/dantetest/seclus-data-codex/tree/v0.2.0/plugins/seclus-data/skills/seclus-contract-review
```

## 四项检查

| 要做什么 | 可以提供什么 | 会得到什么 |
| --- | --- | --- |
| 分享前检查 | 描述准备分享的流程 | 需要在本机核查的姓名变体、隐藏信息和识别线索清单 |
| 合同条款比对 | 已核准的两段别名文本 | 付款方向、义务、金额、币种、期限、起算条件和例外的变化 |
| 别名一致性检查 | 已核准的别名稿和回件 | 缺失、新增、改写、易混字符等差异，例如数字 1 和小写 l |
| 还原前检查 | 已核准的文字和本机核验状态 | 停止、本机复核或可在本机核验，以及判断理由。技能无法校验封签或自动还原 |

回件摘要可能有意省略一方。不要自行补写或猜测改名。导出封签丢失、与任务不匹配或别名被改写，请停止还原。黑条遮盖不可逆。

**提交前必须人工核对。** 模型会收到你提交的文字。仅发送已人工核对并获准分享的最少片段。[3.1.5 源码演练](https://github.com/dantetest/seclus-data/tree/main/examples/contract-review)中，即使内部检查显示 verified，Customer、Buyer、Party A 三种标签下仍有漏名。请检查每一次出现、批注、签名、附件、元数据和扫描页。原件、身份映射、导出封签和还原稿留在原设备的代理工作区之外。交付前请在本机复核结果。

## 可选的本机连接

[Seclus Data 国际版](https://seclus.blctek.com/zh/)是 Blctek 提供的 Windows 和 macOS 本地文档脱敏软件。文件处理、换名映射和[本机还原](https://seclus.blctek.com/zh/restore)由独立桌面端负责。实际文档处理需要有效试用或许可。此插件不含可执行文件或账号连接。

如需实时查询输入格式，参考[MCP 指南](https://seclus.blctek.com/zh/mcp)和[仅开放格式查询的示例配置](codex-formats-only.toml)，填入实际程序路径并合并到现有设置。新开会话后要求实时查询，核对 `v3_supported_formats` 调用成功的记录。输入格式不代表可还原格式。检测可能返回原值，白名单只约束这一台 MCP 服务，官网不提供 MCP 接口。

## 更新与卸载

从 GitHub 目录安装的用户先运行 `codex plugin marketplace upgrade seclus-local`，再执行 `codex plugin add seclus-data@seclus-local`，新开会话核对版本。ZIP 用户可以在原位置更新解压目录后重新安装。单装 Skill 的用户先在技能目录外备份自定义修改，再替换对应文件夹。桌面端与技能独立更新。

卸载插件使用 `codex plugin remove seclus-data@seclus-local`。不再使用这个目录时，执行 `codex plugin marketplace remove seclus-local`。另行添加的 MCP 配置需单独恢复。

[复测用例](CHECKS.md) · [桌面版下载](https://seclus.blctek.com/zh/download)

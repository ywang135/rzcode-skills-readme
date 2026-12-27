# RZCode Agent Skills 使用指南

本仓库汇总 RZCode 在 SkillPay 上架的 Agent Skills，包括软件开发方案生成与项目开发、软著材料生成与检查、AIGC 风险处理、网页功能截图和网页流程自动化。各技能可以独立使用，也可以按需要组合。

## 技能列表

| 技能名称 | 主要用途 | 使用指南 |
|---|---|---|
| `rzcode-workflow` | 根据真实本地项目生成软件使用手册、登记申请帮助表格和源代码文档 | [查看](rzcode-workflow-README.md) |
| `rzcode-materials-check` | 检查软著申请材料，集中列出需要补充、修改或人工确认的问题 | [查看](rzcode-materials-check-README.md) |
| `rzcode-deaigc` | 根据 AIGC 预检结果处理源代码风险项，重新生成文档并复检 | [查看](rzcode-deaigc-README.md) |
| `rzcode-web-screenshots` | 为软著使用手册截取网页功能图片，并可生成已配图的新手册 | [查看](rzcode-web-screenshots-README.md) |
| `page-flow` | 录制、回放、修改网页操作流程，并编译为可运行的脚本 | [查看](page-flow-README.md) |
| `rzcode-instr-gen` | 梳理软件创意、生成开发指导文件，并驱动项目开发、进度检查和交付质检 | [查看](rzcode-instr-gen-README.md) |

## 购买与安装

### 1. 准备环境

请准备：

- 一个支持 Agent Skills 的 AI 助手，以下以 Codex 或 Workbuddy 等 Agent 为例；
- Node.js 环境，用于运行 SkillPay 安装命令及技能所需组件。

各技能需要的账号、文件和其他依赖，请参阅对应的使用指南。

### 2. 购买技能

前往 [RZCode 的 SkillPay 货架](https://skillpay.alipay.com/public/rzcode)，选择并购买需要的技能。安装时使用上表中的完整技能名称。

### 3. 安装 SkillPay 官方安装技能

在终端执行：

```bash
npx -y @alipay/agent-payment@latest install-skill --skill-name skillpay-onboarding
```

### 4. 安装已购买的技能

安装成功后，在 AI 助手中输入以下提示词，并将 `<技能名称>` 替换为实际名称：

```text
请读取 skillpay-onboarding 的 SKILL.md，按照 SkillPay 官方流程安装我已购买的 <技能名称>，并在完成后验证技能是否可用。
```

需要安装多个技能时，可以分别替换技能名称并重复此步骤。过程中如需登录授权或确认订单，请由你本人操作。安装完成后，建议新建一个会话再开始使用。

SkillPay 官方安装说明：<https://skillpay.alipay.com/userguide.md>

## 开始使用

安装并新建会话后，可以通过以下任一方式调用 `rzcode-*` 技能：

- 输入斜杠命令：`/<技能名称>`，后接你的具体需求；
- 输入 `/`，在 Skills 列表中选择技能，再描述需求；
- 直接用自然语言说明要使用的技能和任务。

`page-flow` 提供 `/page-flow-record`、`/page-flow-replay` 等专用命令，具体用法请参阅其使用指南。

例如：

```text
/rzcode-materials-check /Users/你的用户名/软著申请材料
```

```text
请使用 rzcode-workflow，为 /Users/你的用户名/my-project 生成软著源代码文档。
```

具体参数、材料要求、操作过程和交付内容，请参阅各技能的使用指南。

## 软宝宝账号配置

`rzcode-workflow` 和 `rzcode-deaigc` 需要可用的[软宝宝](https://rzcode.vip)账号及 API Key。`rzcode-web-screenshots` 仅在使用软宝宝项目作为材料来源时需要相关配置。

API Key 可在登录软宝宝后前往 <https://rzcode.vip/settings> 生成。请妥善保管，不要在公开对话或文档中发送 API Key。

## 常见问题

### 输入命令后找不到技能

确认 SkillPay 安装流程已成功完成，然后新建会话，再次输入 `/` 检查 Skills 列表。仍未显示时，把安装过程中的完整提示发给 AI 助手排查。

### 如何确认技能已经可用

在 Skills 列表中找到对应技能，并让 AI 助手验证技能是否可用。需要软宝宝账号或额外组件的技能，还应完成对应指南中的配置。

### 安装过程中需要登录或确认订单怎么办

按 SkillPay 官方流程，由你本人完成登录授权和订单确认，然后继续安装。

## 相关链接

- RZCode SkillPay 货架：<https://skillpay.alipay.com/public/rzcode>
- SkillPay 安装说明：<https://skillpay.alipay.com/userguide.md>
- 软宝宝：<https://rzcode.vip>

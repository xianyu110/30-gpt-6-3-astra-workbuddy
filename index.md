---
layout: default
title: "如何在30秒内用上GPT-6.3 Astra？WorkBuddy版保姆级！下载安装+模型切换全流程，新手小白也能轻松上手，建议先收藏！"
description: "想在 WorkBuddy 里用上 GPT-6.3 Astra，但又不想折腾海外账号、海外支付和网络问题？这篇教程就是为新手准备的：先装好 WorkBuddy，再通过 TryAllAPI 拿到一个 API Key，然后在 WorkBuddy 里把 添加为自定义模型，最后在对话里切换过去就能用。"
---

# 如何在30秒内用上GPT-6.3 Astra？WorkBuddy版保姆级！下载安装+模型切换全流程，新手小白也能轻松上手，建议先收藏！

想在 WorkBuddy 里用上 GPT-6.3 Astra，但又不想折腾海外账号、海外支付和网络问题？这篇教程就是为新手准备的：先装好 WorkBuddy，再通过 TryAllAPI 拿到一个 API Key，然后在 WorkBuddy 里把 `gpt-6.3-astra` 添加为自定义模型，最后在对话里切换过去就能用。

模型配置这一步本身只需要填 3 个字段、勾几个选项，熟练之后半分钟左右就能配好；第一次操作的话，跟着下面的截图一步步来即可。全程不需要写代码，也不需要改配置文件。

> 👉 **TryAllAPI 注册入口（邀请链接）**：[https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)

---

## 开始前：先认识一下 gpt-6.3-astra

2026 年 12 月 22 日，我通过 TryAllAPI 的模型列表接口查询，`gpt-6.3-astra` 已经在可用模型列表中。接口返回的信息如下：

- **模型 ID**：`gpt-6.3-astra`（相关的还有 `gpt-6-astra`、`gpt-6.2-astra` 等，本文接入的是 `gpt-6.3-astra`）
- **模型描述**：GPT-6.3 Astra 是一个面向复杂编程、视觉设计和科研任务的推理模型，能够遵循你项目自身的规范，会检查自己的工作，并在检查不通过时尝试换一种思路。
- **能力标签**：对话、工具、识图、思考、1M、联网
- **支持的接口格式**：OpenAI 兼容格式（`/v1/chat/completions`）和 OpenAI Responses 格式（`/v1/responses`），两种都支持

这些标签和 WorkBuddy 很对口：支持工具调用，适合交给它执行类任务；支持图片输入，可以配合截图分析；支持思考，适合复杂推理。

---

## 第一步：下载并安装 WorkBuddy

![WorkBuddy 官网下载入口：鼠标移到「下载」，选择 Mac 或 Windows x64 安装包](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/ce8c93b0-017f-486a-9f84-5693fda7f038.png)

> 图注：WorkBuddy 官网 www.workbuddy.cn 实拍，右上角「下载」菜单已展开。

1. 打开 WorkBuddy 官网 [https://www.workbuddy.cn/](https://www.workbuddy.cn/)，把鼠标移到右上角的 **「下载」**，或者直接点击页面中间的 **「立即下载 WorkBuddy」**。
2. 按自己的电脑选择安装包：
   - **Windows**：选择「Windows x64 (兼容 ARM64)」。官方要求 Windows 10 及以上，不支持 Windows 7/8/8.1。
   - **Mac**：选择「Mac」。官方要求 macOS 12 (Monterey) 及以上；M 系列芯片选 Mac ARM64 版本，Intel 芯片选 Mac X64 版本。
3. 安装：
   - **Windows**：双击安装包，勾选「我同意此协议」，按提示点击下一步，建议勾选「创建桌面快捷方式」，最后点击「安装」。
   - **Mac**：双击 .dmg 文件，把 WorkBuddy 图标拖入 Applications（应用程序）文件夹。官方特别提醒，不要直接从磁盘映像里运行，否则后续无法自动更新。
4. 登录：启动 WorkBuddy，点击「登录」，浏览器会打开登录页面，勾选协议后可以用微信扫码登录，也支持手机号、邮箱等方式。登录成功后返回客户端即可。

---

## 第二步：注册 TryAllAPI，获取 API Key

TryAllAPI（[https://tryallapi.com/](https://tryallapi.com/)）是第三方 API 聚合站。WorkBuddy 通过它来调用 `gpt-6.3-astra`，所以需要先准备一把 TryAllAPI 的 API Key。

![TryAllAPI 用户注册页：填写用户名、密码、邮箱后点击「注册」](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/6ccefa69-2b09-459b-8830-71fcb40efe16.png)

> 图注：TryAllAPI 注册页实拍，页面未填写任何信息。

根据 TryAllAPI 首页的使用指南，流程是：**注册账号 → 登录账号 → 充值额度 → 获取令牌（生成 API Key）**。

1. 打开注册链接 [https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)，填写用户名、密码和邮箱，按提示完成注册。
2. 登录后充值额度，保证账户有可用余额。
3. 进入控制台的「API 令牌」页面（[https://tryallapi.com/console/token](https://tryallapi.com/console/token)），新建一个令牌。
4. 复制 **`sk-` 开头**的 API Key，先保存好，第三步要填进 WorkBuddy。

API Key 相当于你账户的钥匙，不要发到聊天、截图或公开文章里。如果想确认模型，可以到[模型广场](https://tryallapi.com/pricing)搜索 `gpt-6.3-astra`，价格以页面实时显示为准。

---

## 第三步：在 WorkBuddy 中添加 gpt-6.3-astra 自定义模型

### 1. 打开添加模型入口

根据 WorkBuddy 官方「模型配置」文档，入口是：**头像 > 系统设置 > 模型**。

![WorkBuddy 系统设置的「模型」页：点击「添加模型」，提供商选择「自定义 / Custom」](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/9fd73ab5-4ed5-469b-b869-e7f1103038ac.png)

> 图注：截图来自 WorkBuddy 官方文档「模型配置」，红框和文字标注为本文添加。图中提供商显示的是官方示例选项，接入 TryAllAPI 时请改为「自定义 / Custom」。

1. 点击左下角头像，进入 **系统设置**，选择 **模型**；
2. 在「自定义模型」区域点击 **添加模型**；
3. 在「提供商」下拉框里选择 **自定义 / Custom**。官方文档说明，模型服务不在预设列表中时，就选这一项，手动填写接口地址、API Key 和模型名。

### 2. 逐项填写

![WorkBuddy 编辑模型配置参数对照示意图：gpt-6.3-astra 的接口地址、API Key、模型名称和高级配置](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/3ae71ca4-f8ad-46ac-a0c9-e2762cb8bd87.png)

> 图注：配置参数对照示意图（非软件截图），按 WorkBuddy「编辑模型」弹窗的字段结构绘制，添加时弹窗标题为「添加模型」。

**① 接口地址**

填写：

```text
https://tryallapi.com/v1/chat/completions
```

这里写到完整的 `/v1/chat/completions` 路径。如果国内网络访问主域名不稳定，可以改用国内线路 `https://api.tryallapi.com/v1/chat/completions`。

**② API Key**

粘贴第二步复制的 `sk-` 开头的 API Key，注意前后不要带空格。

**③ 模型名称**

填写：

```text
gpt-6.3-astra
```

官方文档提醒，模型名称要填接口接受的参数值，所以要原样填写小写的 `gpt-6.3-astra`，不要写成「GPT-6.3 Astra」，也不要误填成 `gpt-6-astra` 或 `gpt-6.2-astra`。

**④ 高级配置**

| 选项 | 建议 | 原因 |
| --- | --- | --- |
| 工具调用 | ✅ 勾选 | TryAllAPI 标签含「工具」，WorkBuddy 执行任务需要调用工具 |
| 图片输入 | ✅ 勾选 | TryAllAPI 标签含「识图」，可以上传截图让它分析 |
| 思考模式 | ✅ 勾选 | `gpt-6.3-astra` 是推理模型，标签含「思考」 |
| 仅思考模式 | ⬜ 不勾选 | 保留按需关闭思考的空间 |
| 允许关闭思考 | ✅ 勾选 | 简单任务可以关掉思考，响应更快 |
| 自定义协议 | ⬜ 不勾选 | 使用的是标准 `/chat/completions` 地址，默认即可 |
| OpenAI Responses API | ⬜ 不勾选 | 接口地址填的是 Chat Completions 路径，保持默认协议 |

关于 **OpenAI Responses API**：`gpt-6.3-astra` 在 TryAllAPI 上同时支持 Chat Completions 和 Responses 两种格式，但本文填写的接口地址是 `/v1/chat/completions`，所以这一项不勾选，继续走 Chat Completions。

关于 **自定义协议**：官方文档说明，关闭（默认）时 WorkBuddy 会使用标准 `/chat/completions` 路径并自动校验、补全接口地址；开启后则直接按填写的地址请求。一般无需开启。

弹窗里如果出现这行提示：「当前仅展示思考开关，不展示强度选择；如需调节强度，请在下方选择可用档位。」说明这几个复选框只管思考的开关，具体强度在下方档位里选。

**⑤ 测试连接 → ⑥ 保存**

1. 点击 API Key 右侧的 **「测试连接」**，确认接口能正常响应；
2. 点击右下角的 **「保存」**。

官方文档提醒：保存配置不等于连接成功，也不会自动把所有会话切换到新模型；测试连接只是初步检查，测试请求本身也可能产生调用用量。

---

## 第四步：在对话界面切换到 gpt-6.3-astra

![WorkBuddy 模型切换步骤示意图：在模型选择器的自定义模型分组中选中 gpt-6.3-astra](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/622402bf-8bfd-4c6f-8f7e-0277a5f74030.png)

> 图注：模型切换步骤示意图（非软件截图），依据 WorkBuddy 官方文档「模型配置」的说明绘制，实际界面以客户端为准。

1. 回到 WorkBuddy 的对话界面，点击输入框旁当前的模型名称，打开 **模型选择器**。官方文档说明，模型选择器会展示「自定义模型」分组。
2. 在「自定义模型」分组里选中 **`gpt-6.3-astra`**。
3. 按需开关思考：勾选了「思考模式」和「允许关闭思考」后，复杂编程、长文档分析这类任务建议保持思考开启；简单问答、格式转换可以关闭思考，让响应更快。
4. 发一个简单任务验证，例如先问一句普通问题，确认能正常回复；再上传一张截图，让它描述图片内容；最后交给它一个需要读写文件的任务，看看工具调用是否正常。

如果 `gpt-6.3-astra` 在列表里是灰色、不能选中，官方文档说明通常是没有填写接口地址或 API Key，点击提示里的「前往配置」补全并保存即可。

---

## 新手常见报错排查

**1. 测试连接失败，提示认证错误或 401**

检查 API Key 是否完整复制、前后有没有多余空格，确认用的是「API 令牌」页面里 `sk-` 开头的 Key，并检查账户是否还有可用额度。

**2. 提示模型不存在或无可用渠道**

确认模型名称是 `gpt-6.3-astra`，一个字符都不能差；再确认当前令牌所属分组可以使用这个模型，可以到模型广场搜索查看。

**3. 返回内容像网页，或者报 JSON 解析错误**

通常是接口地址写错，返回了 HTML 页面。检查域名是否为 `https://tryallapi.com`，路径是否包含 `/v1/chat/completions`，不要漏掉 `/v1`。

**4. 协议选项勾错**

按本文填写 Chat Completions 地址时，「OpenAI Responses API」和「自定义协议」都保持不勾选。如果之前误勾了，取消勾选后重新测试连接并保存。

**5. 连接成功，但上传图片或调用工具不生效**

回到模型编辑页，确认「图片输入」和「工具调用」都已勾选并保存，再用对应任务单独验证。

**6. 费用怎么算？**

自定义模型的调用费用由第三方服务收取。WorkBuddy 官方文档说明，自定义模型产生的全部费用由你向第三方支付，实际扣费以 TryAllAPI 控制台的用量记录为准。

---

## 总结

在 WorkBuddy 里用上 GPT-6.3 Astra，只需四步：

1. 从 [WorkBuddy 官网](https://www.workbuddy.cn/)下载安装并登录；
2. 在 [TryAllAPI](https://tryallapi.com/register?aff=5A6A) 注册并创建 `sk-` 开头的 API Key；
3. 在 **头像 > 系统设置 > 模型** 添加自定义模型：接口地址 `https://tryallapi.com/v1/chat/completions`，模型名称 `gpt-6.3-astra`，高级配置勾选「工具调用」「图片输入」「思考模式」「允许关闭思考」，然后测试连接并保存；
4. 在对话的模型选择器里切换到 `gpt-6.3-astra`，开始使用。

觉得有用的话，**建议先收藏**，配置时可以对照截图一步步操作！

👉 还没有 TryAllAPI 账号的话，从这里注册：[https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)

---

资料来源：WorkBuddy 官网及官方文档「Windows 系统安装指南」「Mac 系统安装指南」「模型配置」（workbuddy.cn，2026 年 12 月 22 日查看）；TryAllAPI 模型列表接口、模型广场与首页使用指南（2026 年 12 月 22 日查询）。

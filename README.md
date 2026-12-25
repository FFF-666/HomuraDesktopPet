<div align="center">
  <img src="assets/app-icon.png" width="168" alt="Homura Desktop Pet 图标">

  <h1>Homura Desktop Pet</h1>

  <p>一只会陪你待在 macOS 桌面上的晓美焰桌宠。</p>

  <p>
    <img src="https://img.shields.io/badge/version-v0.1.0-6f5bd3?style=flat-square" alt="版本 v0.1.0">
    <img src="https://img.shields.io/badge/macOS-13%2B-111827?style=flat-square&logo=apple" alt="macOS 13 或更高版本">
    <img src="https://img.shields.io/badge/Apple%20Silicon-arm64-7c3aed?style=flat-square" alt="仅支持 Apple Silicon arm64">
    <img src="https://img.shields.io/badge/language-简体中文-e879f9?style=flat-square" alt="简体中文">
  </p>

  <p>
    <a href="https://github.com/FFF-666/HomuraDesktopPet/releases/latest">
      <img src="https://img.shields.io/badge/下载最新版-前往%20Releases-8b5cf6?style=for-the-badge&logo=github" alt="下载最新版">
    </a>
  </p>
</div>

> [!IMPORTANT]
> 当前版本为 **v0.1.0**，需要 **macOS 13 或更高版本**，并且仅支持搭载 Apple Silicon 的 Mac（M1、M2、M3、M4 等 arm64 机型）。应用目前没有 Developer ID 签名，也未经过 Apple 公证，因此首次打开时会出现 macOS 安全提示。

## 下载、安装与系统版本选择

| 你的设备 / 系统 | 应该下载 | 说明 |
|---|---|---|
| **Mac（Apple Silicon，macOS 13+）** | `HomuraDesktopPet-v0.1.0-macOS-arm64.zip` | 原生 Swift / SpriteKit 版（含桌宠互动与对话） |
| **Windows 10 / 11（x64，安装版）** | `HomuraDesktopPet-v0.1.0-windows-x64-setup.exe` | 原生 Win32 透明置顶桌宠（双服装、拖拽、动作菜单、快捷方式与卸载） |
| **Windows 10 / 11（x64，便携版）** | `HomuraDesktopPet-v0.1.0-windows-x64.zip` | 解压即用，双击 `HomuraDesktopPet.exe` |

前往 [HomuraDesktopPet Releases v0.1.0](https://github.com/FFF-666/HomuraDesktopPet/releases/tag/v0.1.0) 下载。

**macOS 安装命令：**
```sh
curl -LO https://github.com/FFF-666/HomuraDesktopPet/releases/download/v0.1.0/HomuraDesktopPet-v0.1.0-macOS-arm64.zip
unzip HomuraDesktopPet-v0.1.0-macOS-arm64.zip
# 拖入「应用程序」；未公证首次打开右键「打开」或在「隐私与安全性」放行
```

**Windows 安装命令（PowerShell）：**
```powershell
Invoke-WebRequest -Uri "https://github.com/FFF-666/HomuraDesktopPet/releases/download/v0.1.0/HomuraDesktopPet-v0.1.0-windows-x64-setup.exe" -OutFile "HomuraDesktopPet-v0.1.0-windows-x64-setup.exe"
Get-FileHash -Algorithm SHA256 .\HomuraDesktopPet-v0.1.0-windows-x64-setup.exe
# 与 HomuraDesktopPet-v0.1.0-windows-x64.SHA256SUMS.txt 核对后双击运行
```

## 一眼看懂

Homura Desktop Pet 是一个原生 macOS 桌宠应用。你可以把晓美焰拖到桌面的任意位置，与她互动、调整动作节奏，或通过无边框气泡进行对话。

| 桌宠与形象 | 设置中心 |
|:---:|:---:|
| <img src="assets/pet-magical-clear.jpg" alt="魔法少女形象晓美焰桌宠实机截图" width="420"> | <img src="assets/settings.jpg" alt="桌宠设置中心" width="420"> |
| 八种互动动作 | 无边框对话气泡 |
| <img src="assets/interactions.jpg" alt="互动动作选项" width="420"> | <img src="assets/chat.jpg" alt="无边框对话气泡" width="420"> |

## 角色画廊

> [!NOTE]
> 展示图中的角色头像和 Q 版动作均来自应用现有素材，人物没有经过 AI 重绘；紫色时钟背景为本项目新制作，也没有使用参考图中的作者签名或水印。应用中的实际显示效果请看下方“实机桌宠截图”。

<p align="center">
  <img src="assets/gallery-homura-dual.jpg" width="880" alt="晓美焰头像、挥手动作与枪械战斗动作组成的紫色时钟主题双形象展示图">
</p>

| 魔法少女形象 · 展示排版 | 枪械战斗形象 · 展示排版 |
|:---:|:---:|
| <img src="assets/gallery-homura-magical.jpg" width="420" alt="晓美焰魔法少女头像、站立与挥手动作的紫色时钟背景展示图"> | <img src="assets/gallery-homura-firearms.jpg" width="420" alt="晓美焰枪械战斗头像、持枪站立与战斗准备动作的深紫色时钟背景展示图"> |

### 实机桌宠截图

两张截图都在桌宠尺寸调至 **440 px 最大值** 后重新捕获，未持枪与持枪形象使用相同构图，方便直接比较。

| 魔法少女形象 · 未持枪 | 枪械战斗形象 · 持枪 |
|:---:|:---:|
| <img src="assets/pet-magical-clear.jpg" width="420" alt="440 px 最大尺寸下的魔法少女形象晓美焰桌宠实机截图"> | <img src="assets/pet-firearms-clear.jpg" width="420" alt="440 px 最大尺寸下的枪械战斗形象晓美焰桌宠实机截图"> |

## 下载与安装

### 只需 3 步

1. 点击上方“下载最新版”，进入 Releases 页面并下载 [`HomuraDesktopPet-v0.1.0-macOS-arm64.zip`](https://github.com/FFF-666/HomuraDesktopPet/releases/latest/download/HomuraDesktopPet-v0.1.0-macOS-arm64.zip)。
2. 双击 ZIP 解压，将 `HomuraDesktopPet.app` 拖入“应用程序”文件夹。
3. 首次启动时，在 Finder 中找到应用，按住 Control 点击或右键点击它，选择“打开”，再在弹窗中确认“打开”。

> [!NOTE]
> 直接双击时，macOS 可能提示无法验证开发者。这是因为 v0.1.0 尚未进行 Developer ID 签名和 Apple 公证，并不代表应用已经获得系统信任。

如果右键打开后仍被拦截：

1. 打开“系统设置”。
2. 前往“隐私与安全性”。
3. 向下找到与 HomuraDesktopPet 相关的拦截提示。
4. 点击“仍要打开”，并按系统提示确认。

无需关闭 Gatekeeper，也不建议运行来路不明的终端绕过命令。

## 功能

| 功能 | 说明 |
|---|---|
| 两套角色形象 | 可随时切换魔法少女形象与枪械战斗形象 |
| 八种互动 | 摸摸头、挥手、跳跃、战斗准备、观察、休息、转头、转圈 |
| 自由调整尺寸 | 桌宠宽度可在 **160–440 px** 之间调整 |
| 动作速度滑杆 | 可在 **0.50×–1.25×** 之间调整眨眼、抖动及其他动画节奏 |
| 16 向注视 | 桌宠可根据指针方位自然转头观察 |
| 随机待机 | 空闲时会随机挥手、转头、转圈、观察或休息 |
| 气泡式聊天 | 无系统边框的轻量对话气泡，可随时关闭 |
| 离线回复 | 不填写 API Key 也可以获得基础本地角色回复 |
| 在线模型对话 | 可选接入 OpenAI Responses API，回复会以流式方式显示 |
| 本机密钥存储 | OpenAI API Key 保存到 macOS Keychain，不写入普通偏好设置 |

## 如何操作

| 操作 | 效果 |
|---|---|
| 点击角色头部 | 摸摸头，并显示爱心反馈 |
| 点击角色身体 | 挥手 |
| 双击角色 | 打开对话气泡 |
| 拖动角色 | 移动桌宠 |
| 双击气泡空白处 | 打开设置中心 |
| 点击气泡右上角关闭按钮 | 隐藏对话气泡，桌宠继续运行 |
| 打开菜单栏角色图标 | 设置、切换形象、播放动作、显示或隐藏桌宠 |
| 设置中心 → 互动 | 手动播放八种动作，并调整速度和待机行为 |
| 设置中心 → 退出桌宠 | 完全退出应用；现有外观与互动设置会保留 |

## 对话模式

### 离线回复

默认不需要任何账号或 API Key。应用会使用内置的本地角色回复，适合简单陪伴和快速体验；此模式不会将对话发送给 OpenAI。

### OpenAI Responses API

需要更完整的对话时：

1. 打开“设置中心 → 对话”。
2. 填写你自己的 OpenAI API Key。
3. 保留默认模型，或填写你的账号有权使用的模型名称。
4. 点击“保存对话设置”，再返回气泡开始聊天。

在线模式会通过 OpenAI Responses API 发送消息，并逐步显示回复。API 用量会计入 API Key 所属账户；ChatGPT 订阅与 OpenAI API 计费是彼此独立的。

> [!CAUTION]
> 当前对话功能只负责聊天，不会执行系统操作。它不能写入备忘录、运行 Codex 或终端命令，也不能替你操作文件、账号或其他应用。

## 当前限制

- 暂不支持 Intel Mac（x86_64）。
- 暂不支持语音输入或语音朗读。
- 暂不支持写入“备忘录”。
- 暂不支持执行 Codex、Shell、AppleScript 或其他系统命令。
- “添加其他角色”目前只是预留入口，尚未实现角色导入。
- v0.1.0 未进行 Developer ID 签名，也未经过 Apple 公证。

## 隐私说明

- 离线回复不需要 API Key，也不会向 OpenAI 发送对话。
- 启用 OpenAI 对话后，你发送的文字会被提交至 OpenAI Responses API 以生成回复。
- API Key 只保存在当前 Mac 的 Keychain 中，不会写入应用资源或普通偏好设置。
- 请不要在对话中输入密码、验证码、银行卡信息或其他敏感内容。
- 删除在线配置时，可在“设置中心 → 对话”中清空并保存 API Key。

使用在线模式前，请同时阅读 OpenAI 的相关服务条款与隐私政策。

## 校验下载文件

下载后可以在“终端”中计算 SHA-256：

```bash
shasum -a 256 ~/Downloads/HomuraDesktopPet-v0.1.0-macOS-arm64.zip
```

将输出的哈希值与对应 Release 页面公布的 SHA-256 值逐字比较。只有两者完全一致时，才能确认下载文件与发布文件相同。

v0.1.0 的正确 SHA-256：

```text
717eae5d002b3e5bcbeb7ae8ce69d8bc174b7c8631a98d8e70c5a863dbc88c3c
```

## 常见问题

<details>
<summary><strong>macOS 提示“无法验证开发者”，怎么办？</strong></summary>

v0.1.0 没有 Developer ID 签名或 Apple 公证。请在 Finder 中右键应用并选择“打开”；若仍被拦截，请前往“系统设置 → 隐私与安全性”，选择“仍要打开”。不要关闭 Gatekeeper。
</details>

<details>
<summary><strong>为什么应用在我的 Intel Mac 上打不开？</strong></summary>

当前构建仅包含 Apple Silicon arm64 版本，Intel Mac 暂不受支持。
</details>

<details>
<summary><strong>桌宠动作太快或太慢怎么办？</strong></summary>

打开“设置中心 → 互动”，使用“动作速度”滑杆在 0.50×–1.25× 之间调节。设置会自动保存。
</details>

<details>
<summary><strong>为什么她只能进行简单对话？</strong></summary>

API Key 留空时使用的是基础离线回复。如需更完整的回答，请在“设置中心 → 对话”中配置你自己的 OpenAI API Key 和可用模型。
</details>

<details>
<summary><strong>ChatGPT Plus 可以直接用于这里吗？</strong></summary>

不能直接通用。应用使用 OpenAI API，API Key、模型权限和用量计费由 OpenAI API 账户管理，与 ChatGPT 订阅分开。
</details>

<details>
<summary><strong>可以添加其他角色吗？</strong></summary>

暂时不可以。设置中的“＋”只用于保留未来扩展位置，v0.1.0 尚未实现角色资源导入。
</details>

<details>
<summary><strong>可以通过对话写备忘录或执行 Codex 命令吗？</strong></summary>

不可以。当前版本明确限制为对话与本地白名单动画，不具备备忘录写入、终端执行或 Codex 命令权限。
</details>

<details>
<summary><strong>如何完全退出桌宠？</strong></summary>

双击对话框打开设置中心，点击右下角“退出桌宠…”，确认后即可完全退出；也可以从菜单栏角色图标中选择“退出”。
</details>

## 非官方粉丝作品与版权说明

本项目是非官方粉丝作品，未获得《魔法少女小圆》及其相关权利方的授权、赞助或背书，与作品的制作委员会、发行方及其他官方主体无隶属关系。

“晓美焰”及相关名称、角色设定和视觉元素归各自权利人所有。请勿将本应用或其中的角色素材用于商业用途，也不要据此主张对相关角色素材的权利。如权利人认为仓库内容存在问题，请通过仓库 Issue 联系维护者处理。

---

<div align="center">
  <sub>让小焰安静地陪你工作，也偶尔转过头看看你。</sub>
</div>

# CoG Plus

[English README](README.en.md) · [Crane's Save File](https://indiecrane.github.io/)

由雨宫竹鹤（IndiePixel）维护的非官方 ChoiceScript 网页游戏辅助工具项目。

目前提供 **CoG AI Translator** 翻译模块：在正常游玩 Choice of Games / Hosted Games 网页游戏时，使用自己的 AI API 实时翻译当前页面的剧情与选项，无需预翻译整部游戏。

> 当前版本：v0.2.1 Beta。iPhone Safari + Userscripts + Tally Ho 已由项目维护者实际试用。其他游戏、浏览器及 API 服务仍需要更多测试。该项目不提供游戏本体、版权文本、游戏解锁或完整汉化补丁。

## 功能

- **AI 阅读翻译**：整页上下文、正文与选项、自动翻页翻译；尽量保留游戏标题和作者署名。
- **多 API 支持**：DeepSeek、OpenAI 及兼容 OpenAI Chat Completions 的自定义服务。不同服务的密钥分别保存。
- **术语与风格**：可自定义角色译名、术语、语气和翻译偏好。
- **本地翻译缓存**：优先复用同一原文页面已保存的译文，避免重复 API 请求；支持按游戏导入、导出、校对及恢复原文。
- **费用控制**：可设置每日费用估算上限；显示请求次数和 token 用量。
- **存档兼容**：与 cxcp 的 [ChoiceScript Save Manager](https://greasyfork.org/zh-CN/scripts/567296-choicescript-save-manager) 配合使用。此模块不提供存档编辑，也不修改游戏进度或存档格式。

## 安装

从本仓库的 [Releases](../../releases) 下载标记为 v0.2.1-beta 的 ZIP，解压后使用其中的 `CoG-AI-Translator.user.js`。不要安装多个版本。

### iPhone / iPad Safari

1. 从 App Store 安装 [Userscripts](https://apps.apple.com/app/userscripts/id1463298887)。
2. 在 Userscripts 设置中选定脚本目录，把解压出来的 `.user.js` 放入该目录。更新时覆盖同名文件，保留脚本目录。
3. 在 Safari 扩展中启用 Userscripts，允许它在 choiceofgames.com 运行。打开扩展菜单，确认脚本已启用。
4. 打开已购买或官方开放的游戏网页，例如 [Tally Ho](https://www.choiceofgames.com/tally-ho/)。
5. 点击浮动「译」按钮，打开「翻译设置」。

### Windows / macOS Chrome、Edge 等桌面浏览器（待测试）

1. 在官方扩展商店安装支持 GM 跨域请求和私有存储的脚本管理器，例如 [Tampermonkey](https://www.tampermonkey.net/)。
2. 通过管理面板的导入功能安装解压后的脚本。如需要，按管理器指导允许用户脚本运行。
3. 打开游戏，若没有出现「译」按钮，检查脚本启用状态和网站访问权限。

iPhone Edge 尚未确认支持本脚本；建议使用已测试的 Safari 方案。原生 iOS / Android 游戏 App、Steam 原生客户端不属于本次支持范围。

## 配置与使用

1. 选择翻译服务，填入自己的 API Key 和服务商实际支持的模型名称；默认预设为 DeepSeek Flash（`deepseek-flash`）。
2. 可选：在「术语 / 人名 / 翻译偏好」栏填入所需规则，例如：

```text
Rory = 罗里
保留第二人称叙述，不擅自确定角色性别。
准确翻译选项，不改变选择的意图和含义。
```

3. 建议首次先关闭自动翻译，设置低额每日费用上限，勾选向指定 API 发送当前页面文本的授权，保存设置。
4. 点「翻译本页」测试效果，成功后再打开自动翻译。
5. 翻页时会优先读取本地缓存；如需替换当前译文，手动重新翻译。手动重译可能产生额外费用。
6. 想保留某段英文时，可在「校对」中点击恢复原文或留空并保存。
7. 请关闭浏览器自带网页翻译和旧版 CoG Plus 导航脚本，避免冲突。

### API 账户

- DeepSeek：[官方 API 平台](https://platform.deepseek.com/)，默认 HTTPS 地址 `https://api.deepseek.com`。
- OpenAI：[官方 API 平台](https://platform.openai.com/)，默认 HTTPS 地址 `https://api.openai.com/v1`，使用 Responses API；ChatGPT Plus 与 API 用量计费分开。
- 自定义服务：填写你信任的 HTTPS API 基础地址、有效模型、该服务专用密钥及费率；具体兼容性以服务商为准。

不同版本的模型或价格可能变化。内置预设并非所有模型的实测承诺；费用上限仅是插件端估算，不是服务商账户的硬性扣费限额。请在服务商后台核对实际用量，并建议使用专用、低额度、可撤销的密钥。

## 存档与跨设备使用

本工具仅负责翻译。需要随时 Save / Load 时，请另装 [ChoiceScript Save Manager](https://greasyfork.org/zh-CN/scripts/567296-choicescript-save-manager)（独立的第三方项目）。

- 在旧设备的翻译面板中导出当前游戏的本地翻译缓存，到新设备同一游戏页面导入。相同原文分组匹配时即可复用译文。
- 游戏存档需要在存档插件中单独导出和导入；两者不会自动云同步。
- 个人缓存可能包含受版权保护的原文和译文，请勿公开传播。不要把缓存或存档误传进 GitHub。
- 旧版用户升级时使用同名脚本覆盖，不必清除缓存或删除游戏存档。

## 隐私与安全

- 发布的脚本不包含维护者或用户的 API Key；首次配置需自行填写。
- 密钥由脚本管理器私有存储管理，不写入公开脚本或译文导出文件。
- 经用户授权后，工具会直接向所选 API 发送当前可见游戏文本，可能包括游戏内姓名等信息。AI 服务商将按其政策处理这些内容。
- 支持自定义接口因此需要 `@connect *`；代码要求用户确认接口，且检查不同接口的密钥隔离。请勿填写不可信第三方中转地址。
- 没有项目方自建代理、账号系统、遥测或远程缓存。浏览器端环境并非绝对安全；不要把密钥发送给任何维护者或上传截图公开展示。
- 脚本不会读取游戏密码、支付表单或存档槽，不修改游戏引擎、数值与存档。

## 支持范围与反馈

目前为公开测试版，兼容性尚不完整。报告问题时请说明游戏名、设备、浏览器、脚本管理器、脚本版本、模型名、现象及复现步骤。截图请遮盖 API Key，避免上传长篇游戏剧情或私人存档。

## 开发计划

- CoG AI Translator：现有翻译模块。
- 数值查看与修改：计划在维护者完成完整一周目后再研究，当前未实现。
- 存档与界面整合：以后评估；当前使用第三方存档插件，不将其代码打包。
- 更多浏览器、游戏和 API 兼容性测试。

CoG Plus 是非官方玩家工具，与 Choice of Games、Hosted Games、ChoiceScript 或上述第三方工具作者没有从属或合作关系。游戏版权归各自权利人所有。公开下载不代表自动获得再分发、修改或商业使用授权。

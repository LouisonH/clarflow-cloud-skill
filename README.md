# clarflow-cloud-skill

澄流云（ClarFlow Cloud）Agent 技能：把「我想做一个网站 / 小游戏」告诉 AI，选套餐、建站、部署上线或开通轻云服务都由 AI 完成。新手也能用，全程对话，不用买服务器、不用敲代码；只有付款、登录等步骤需要本人完成。

- 官网 / 文档：<https://clarflow.cn> · <https://clarflow.cn/docs>
- 技能入口：`clarflow-cloud/SKILL.md`
- 公开接口说明（脱敏请求 / 响应示例）：<https://raw.githubusercontent.com/LouisonH/clarflow-cloud-skill/main/clarflow-cloud/API.md>
- 许可证：[MIT](LICENSE)

## 这是什么

`clarflow-cloud` 是一个面向新手的 AI 建站与轻云服务技能包，通过澄流云公开接口（MCP 或 REST API）完成从开通空间到网站上线的全过程。

- **两种模式，默认极简**：AI 会先问你要哪种模式；不回答或不确定时按极简模式继续。
  - **极简模式**：免注册，用一次性身份码 `cf_id_...`。支持 3 套内置模板（蝶韵博客、轻羽主页、极简文志）与纯静态网站，最多 1 个站点；适合个人主页、作品集、活动页和纯前端小游戏。
  - **常规模式**：注册登录后用设备码 `cf_dev_...`。支持 WordPress、Typecho、PHP、自定义域名（自动 HTTPS）、云数据库、游戏排行榜、轻量用户鉴权、云剪贴板、轻文件同步和短时云函数。
- **能做什么**：网站搭建（个人主页、作品集、博客、活动页）、小游戏（纯前端直接上线，带排行榜/存档/登录可搭配预设云服务）、轻云服务（数据库、排行榜、鉴权、剪贴板、文件同步、云函数）。
- **价格**：入门档月付 ¥1.99 起，价格、套餐与配额以官网页面实际显示为准。极简模式是免注册，不是免费，开通主机仍需选择套餐并付款。
- **会守住边界**：不承诺极简模式做不到的动态能力；付款前先完整展示风险告知并等你同意；违规内容直接拒绝。

## 安装

克隆本仓库后，把 `clarflow-cloud/` 目录放到对应助手的技能目录即可。下面每个选项都会先用 `mkdir -p` 建好父目录，因此在全新机器上（目标目录还不存在时）也能直接复制成功。

```bash
git clone https://github.com/LouisonH/clarflow-cloud-skill.git
```

### MiniMax Code

安装到 `~/.minimax/skills/`：

```bash
mkdir -p ~/.minimax/skills
cp -R clarflow-cloud-skill/clarflow-cloud ~/.minimax/skills/clarflow-cloud
```

### Claude Code

安装到 Claude Code 文档规定的个人技能目录 `~/.claude/skills/`：

```bash
mkdir -p ~/.claude/skills
cp -R clarflow-cloud-skill/clarflow-cloud ~/.claude/skills/clarflow-cloud
```

### Codex

安装到 Codex 文档规定的用户级技能目录 `~/.agents/skills/`（仅用于 Codex，不会安装到 Claude Code）：

```bash
mkdir -p ~/.agents/skills
cp -R clarflow-cloud-skill/clarflow-cloud ~/.agents/skills/clarflow-cloud
```

### 手动阅读（不注册到客户端）

如果你只想把技能文件交给助手手动读取，先建好目录再复制，然后在对话中直接提供 `~/.agent-skills/clarflow-cloud/SKILL.md`（作为附件或在对话中粘贴内容）。复制到该目录不会让 Claude Code、Codex 或 MiniMax Code 自动发现技能：

```bash
mkdir -p ~/.agent-skills
cp -R clarflow-cloud-skill/clarflow-cloud ~/.agent-skills/clarflow-cloud
```

其他支持 Agent Skill 的助手，可以直接把 `clarflow-cloud/SKILL.md` 提供给助手读取；支持 MCP 的 Agent 会走远程 MCP，不支持时由技能改用 REST API。

公开接口说明（含脱敏请求 / 响应示例）：<https://raw.githubusercontent.com/LouisonH/clarflow-cloud-skill/main/clarflow-cloud/API.md>

## 一句话场景

- 「帮我用澄流云做一个个人主页，放昵称、简介和联系方式。」
- 「我想做一个纯前端小游戏并放到网上，选最省事的模式。」
- 「帮我做一个带排行榜的答题小游戏。」
- 「帮我搭一个 WordPress 博客，并绑定我的域名。」

## 目录结构

```
clarflow-cloud/
  SKILL.md         技能主文件（AI 助手读取的规则与接口说明）
  API.md           公开接口说明（脱敏请求 / 响应示例）
  README.md        完整介绍（模式对比、场景、价格、FAQ）
  listing.md       上架文案（标题、简介、标签、示例提示词）
  submit-intro.md  投稿用简介合集（短/中/英文文案、标签、平台用法）
  icon.png         技能图标（512×512）
  icon.svg         技能图标矢量源文件
```

## 安全与边界

- **不要**把澄流云账号密码、邮箱验证码、支付密码交给 AI；AI 只使用身份码 `cf_id_...` 或设备码 `cf_dev_...`。
- 设备码只在创建时显示一次，可设置权限并随时在控制台吊销。
- 付款前必须确认风险告知；登录、付款与人机验证只能由本人完成。
- 禁止压测、刷量、挖矿、大模型训练/推理、视频转码等资源滥用，以及赌博、色情、诈骗、钓鱼、仿冒、侵权、代理转发、端口扫描与凭据收集。

## 作者与许可

作者：[LouisonH](https://github.com/LouisonH)，项目平台：澄流云 ClarFlow Cloud（<https://clarflow.cn>）。

本项目基于 [MIT License](LICENSE) 开源。

# 主页维护与部署

这是一套真正的 GitHub Profile README，不是独立网站。`README.md` 在同一页包含中、日、英三种语言；顶部的「简体中文」「日本語」可直接点击展开，英文默认展开。语言入口不再链接到其他 README。三种语言介绍的是同一位作者，不表示作者精通这三种语言。

语言区使用 GitHub 原生支持的 `details` / `summary` 折叠控件，可独立展开或收起，不会自动关闭其他语言。中文、日文放在英文之前，确保初次打开主页时三个入口都能看见。GitHub README 不运行自定义脚本，因此这里采用同页展开，而不是自动替换正文的标签页。

## 文件结构

```text
9178osage/
├── README.md                  # GitHub 个人主页入口；三语同页展开
├── README.zh-CN.md             # 简体中文独立副本，须与主页内中文一致
├── README.ja.md                # 日本語独立副本，须与主页内日文一致
├── assets/
│   ├── 6kmm14t6.png
│   ├── 3o95u1qs.png
│   ├── 8cg7n68h.png
│   ├── eugene-desk-desktop.png
│   ├── eugene-desk-zh.webp
│   ├── d4v8h2m5.png
│   ├── jk2pd748.webp
│   ├── h4e688wh.webp
│   ├── b6hrw112.webp
│   ├── 879ty4bg.jpg
│   └── ai-tools/
│       ├── p4sl38m4.svg
│       ├── 48mj98gq.svg
│       ├── m8i27qg8.svg
│       ├── 29lo61wg.svg
│       ├── g0sc016w.svg
│       ├── 4dw3sq25.svg
│       ├── c794s1hj.svg
│       ├── a04vs9j0.svg
│       └── SOURCES.md
├── docs/
│   └── MAINTENANCE.md          # 本文：部署、事实来源、素材说明
└── scripts/
    └── check_profile.py        # 无第三方 Python 依赖的检查工具
```

主页展示只需要 `README.md`，其中已包含三语完整内容。另两份 README 保留为独立副本和旧链接兼容入口；它们不再提供跨文件的语言导航。维护文档和检查工具无需展示在个人主页上，但建议留在仓库中。

简介只概述身份与兴趣；AI 分工与检查限制集中在后面的项目制作章节，避免重复。不要把整份 README 包在代码块内，首行应是正常的标题或正文。

## 部署与更新

主页位于公开仓库 [9178osage/9178osage](https://github.com/9178osage/9178osage)，默认分支为 `main`。初版取代了 GitHub 的初始欢迎模板，经本人授权后发布到 `main`。

以后更新时：

1. 在 `README.md` 对应的语言折叠区修改正文；修改中文或日文时，同步更新对应的独立副本。检查三语文案、项目链接、免责声明和隐私信息。
2. 运行下面的本地检查；联网检查会访问文档中的公开链接。
3. 提交后推送到 `main`（或通过 PR 合并到 `main`）。GitHub 网页上传也会直接创建提交。
4. 打开 [个人主页](https://github.com/9178osage)，核对英文默认展开、中文和日文点击后在同页展开与收起、章节导航、浅色与深色主题以及手机显示。
5. 顶部头像直接引用 GitHub 账号头像，会随账号头像变化。若以后加入其他图片，放在仓库内的 `assets/` 并用相对路径引用，确认它们一起发布。图片缺失时，优先检查大小写、相对路径和默认分支上的文件，而不是引入外部图片服务。

**不需要** GitHub Pages、Vercel、域名、构建步骤、API 密钥、统计服务或定时工作流。公开同名仓库根目录中的 `README.md` 由 GitHub 自动展示。若以后迁移到尚不存在的同名仓库，先创建公开的 `9178osage/9178osage`，再放入相同文件。

## 检查方式

需要 Python 3.9 或以上；联网检查另需 `curl`：

```bash
python3 scripts/check_profile.py
python3 scripts/check_profile.py --online
git diff --check
```

检查工具覆盖三语项目顺序、必需的个人主站与项目链接、允许的 HTML 标签、相对文件路径和导航锚点，也检查语言折叠区的闭合、顺序、默认展开状态、无跨文件语言导航，以及中文和日文正文与独立副本的一致性；比较时会跳过独立副本顶部的头像和标题。工具还会阻止把邮箱地址或即时通讯号码重新写回主页。README 若以代码围栏开头，会明确报错，避免把整篇介绍误写成代码块。图片需要替代文本；若以后加入 `assets/` 中的 SVG，还会检查 XML、独立资源、尺寸预算和减弱动态设置。`--online` 对唯一 HTTPS 链接执行带超时的 HEAD 请求，失败会明确报错，不会当作通过。

这些是有边界的检查，不是通用 Markdown 解析器或安全审计：修改复杂 Markdown 时仍需查看 GitHub 渲染结果；HTTP 成功不代表登录、留言、下载内容或网站全部功能已经验收。公开主页最终效果需在发布后确认。

### 三语同页维护约定

- `README.md` 中中文、日文、英文三个折叠区共用同一结构：介绍、数学与兴趣、精选项目、制作方式、音乐、联系与支持。
- 三语都按 Weather Observation Station、Eugene Desk、Codex Desktop Pet 的顺序展示同一组三个项目。
- 中文和日文正文分别与 `README.zh-CN.md`、`README.ja.md` 完全对应；英文只保存在主页内，并默认展开。

### 既有版本检查记录

下表中标注的检查是较早版本的历史结果，不代表现行版本的线上效果；发布后仍须复核 GitHub 实际渲染。

| 项目 | 结果 |
| --- | --- |
| 三语 Markdown | 曾移除图片后使用 GitHub Markdown API 渲染三份文档：语言导航和简单 HTML 被保留；该 API 调用不会发布文档。 |
| 本地文件 | 四份 Markdown 文档、相对链接与导航锚点通过检查；此项记录于活动概览移除前。 |
| 外部链接 | 文档中的 14 个唯一 HTTPS 地址均返回 HTTP 200，包括两个网站、项目仓库、固定版本来源、动作演示、资源包页面和初版插画的历史目录。 |
| 响应式与主题 | 初版曾用 GitHub API 返回的正文和 GitHub CSS，在本地检查三种语言 × 两种主题 × 320 / 375 / 900 像素宽度，共 18 个组合，均无横向溢出。当时的纯文本版本没有图片或固定宽度元素。 |
| 检查工具 | 初版时用临时副本确认损坏的锚点、缺失的图片路径、被改写的支持语句、错误项目顺序、内联 CSS、空替代文本、无效 XML 和 HTTP 错误会被检出。 |
| 文件差异 | 当时 `git diff --check` 通过；没有引入构建依赖或自动发布配置。 |

预览工具及 GitHub 样式副本只存在会话产物中，不属于要发布的仓库。上述记录不代表现行版本，发布后仍应复核实际主页。

## GitHub 渲染与可访问性

- 页面正文使用 GitHub 原生 Markdown 和简单的 `p`、`img`、`a`、`h1`、`strong`、`em`、`br`、`sub`、`details`、`summary` 标签，无脚本、iframe、内联 CSS 或自定义布局。语言折叠区的摘要可通过键盘聚焦并展开。
- 正文采用单列排版，不用固定宽度表格；顶部显示 GitHub 账号头像。观测站和 Eugene Desk 使用 640 px 宽的真实主页截图，桌宠项目使用已有角色图，音乐板块并排展示两张静态图片。
- 正文完全跟随 GitHub 的浅色与深色主题，没有固定颜色的文字。
- 身份、项目名称、功能和入口都是正常文本；头像带有替代文本。
- 不嵌入音乐播放器，也不伪造 “now playing” 或听歌记录。不使用访问计数器、统计图片、第三方统计卡片、外部字体或徽章图片服务。

## 资料核验记录

核验日期：**2026-11-18 UTC**（**2026-12-13 PST** 补充核验其余公开项目仓库）。以下为当时读取的公开项目资料，不代表后续功能永不变化。

| 项目 | 固定版本来源 | 本次采用的信息与限制 |
| --- | --- | --- |
| Weather Observation Station | [README](https://github.com/9178osage/inabakumori-site/blob/aa54b0fdd9b111db196c724247f017b85d34ec3e/README.md) | 非官方多语粉丝网站；歌曲资料与检索、浏览器内收藏、整理后的创作者动态、插画、中英日界面、账号、留言墙和主题切换。动态不是实时完整信息流。 |
| Eugene Desk | [README](https://github.com/9178osage/13th-desk/blob/a98680c8708dad1f56f2f946e4ee44e934716f61/README.md) | 尤金学生书桌仪表盘；待办、课表、校园与城镇资源、天气、六种语言、GPA 估算、日历和图片导出。无需登录，状态保存在当前浏览器；GPA 和地方信息分别保留估算与以官方来源为准的说明。 |
| 小辫子酱 | [README](https://github.com/9178osage/xiaobianzijiang-codex-pet/blob/4b2e4609346b462b5f679c59014cd0b9a9aaa308/README.md) · [v1.0.0](https://github.com/9178osage/xiaobianzijiang-codex-pet/releases/tag/v1.0.0) | 非官方 Codex 灵感桌宠；自定义动画、可爱角色、MP4 动作演示和可下载资源包。没有把资源包描述为经过验证的安装程序或官方 OpenAI 产品。 |
| 落片 · Luopian | [README](https://github.com/9178osage/luopian/blob/910c25f84a3ae3a234b4954589d2bc4c593d5cc1/README.md) | 本地视频与文件直链下载工具，支持 YouTube、哔哩哔哩视频和普通文件直链，提供 macOS / Windows 桌面版与 CLI（基于 `yt-dlp` 与 `ffmpeg`，可选 `aria2`）。 |
| 今日运势 · Daily Fortune CLI | [README](https://github.com/9178osage/daily-fortune/blob/25a4552204d85bf9eae7fd423b822bf3e2b7ab5d/README.md) | 离线 macOS / Windows 终端中文娱乐抽签工具，仅用 Python 3.11+ 标准库、无第三方依赖；支持短签、详卦、今日小事与二选一；注明仅供娱乐、数据仅保存在本机。 |
| 优化脚本 · Optimized Scripts | [README](https://github.com/9178osage/optimized-scripts/blob/b7e0c815648ec87549686bef4f00fa41091bc0cb/README.md) | 浏览器用户脚本合集（`.user.js`），包含源自 `diorhc/YTP` 的 YouTube+ 优化版、Safari 版 YouTube CPU Tamer、BetterX 与文本选中复制脚本；各自作者与许可保留在脚本文件头中说明。 |

带预览图的精选项目保持 `01`–`03` 以上三个并按此顺序展示，其余三个工具与脚本仓库列于「更多项目」中，覆盖当前账号下全部公开项目仓库。没有添加性能数字、用户规模、奖项（除经核实的 Eugene Desk 获奖记录）、学术成果、开发资历或安全保证。Eugene Desk 使用从公开在线演示截取的 1280×800 真实桌面首页，不使用合成图片或虚构数据。

个人介绍来自用户提供、授权用于主页的资料，并非外部身份认证。只公开国家与州级位置，不公开具体学校、法律或移民身份等信息。为减少隐私暴露，主页不再直接公开邮箱地址、QQ 号码或即时通讯账号。

AI 工作方式如实表述为：作者负责想法、功能需求和设计方向，AI 辅助生成大部分代码；作者负责试用、测试、反馈和反复改进。多模型交叉检查不等同于安全保证。支持方式只保留试用、Issue 反馈和 Star，不添加未经确认的捐赠入口。

## 图片与维护约定

当前主页顶部引用 GitHub 账号头像，不把头像文件复制进仓库。关于我板块展示雨窗学习桌面插画 `assets/b6hrw112.webp`（由原 PNG 优化压缩为 WebP）。观测站项目使用 `assets/6kmm14t6.png`、`assets/3o95u1qs.png` 和 `assets/8cg7n68h.png` 展示三种语言的主页截图；Eugene Desk 英文与日文板块使用 2026-11-18 从公开在线演示截取的 `assets/eugene-desk-desktop.png`（1280×800，学段 High、界面 English），中文板块使用 `assets/eugene-desk-zh.webp`（1200×630 中文界面）；桌宠项目展示已有角色图 `assets/d4v8h2m5.png`；音乐板块使用 `assets/jk2pd748.webp` 和 `assets/h4e688wh.webp` 展示两张静态图片，主页维护者已确认它们可用于公开主页。数学兴趣板块使用用户提供的 `assets/879ty4bg.jpg`；用户已确认该图可公开展示。主页不包含动态活动概览，也没有定时更新工作流。初版的三张原创 SVG（顶部雨窗插画、项目一概念封面、音乐角落磁带插画）已按本人要求移除，需要时可从提交 [`4fc5e20`](https://github.com/9178osage/9178osage/tree/4fc5e209c6d8881b65602c5ea58e555726833e47/assets) 的 `assets/` 恢复。

音乐人姓名只用于表达个人喜好，项目名称用于介绍对应作品，不暗示官方合作或背书，也不代表对相关音乐、角色或品牌拥有权利。

如日后新增第三方图片，应先确认素材获准用于公开主页。图片放在本仓库的 `assets/` 并提供有意义的替代文本；单张 SVG 不超过 30 KB，动画需支持减弱动态设置。不要添加依赖不稳定服务的动态卡片。

`assets/ai-tools/` 中的图标来源及权利说明见 `SOURCES.md`。当前主页为保持 AI 制作说明紧凑，改用纯文字、不嵌入品牌图标；这些本地文件仅作为未来素材留存。若重新使用标志，应仅用于识别工具，不暗示与品牌方存在官方关联或获得背书。

更新项目、个人主站、联系方式、支持方式或个人介绍时，请同步修改主页内三语正文和对应的独立副本；新增付款入口前应先由本人确认。保留 `summary` 后、`details` 闭合前的空行，确保折叠区内的 Markdown 正常渲染。改动后重新运行检查，并在 GitHub 上复核实际渲染。

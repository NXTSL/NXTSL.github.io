---
icon: fas fa-folder-open
order: 5
title: 项目
---

这里列出我在 GitHub 上公开维护的项目，按类型分组。私有仓库和博客自身代码不列入。

## MaiBot 插件（Python）

### [maibot-galgame](https://github.com/NXTSL/maibot-galgame)
按会话独立存档的轻量文字分支剧情插件。在 QQ 聊天里通过命令浏览故事目录、选择分支、查看进度并结束剧情，每个会话的进度单独保存在 `state.json`。

- 命令：`/gal stories`、`/gal start`、`/gal choose`、`/gal status`、`/gal end`
- 内置四个日常向剧情：旧活动室、临时咖啡店、图书馆线索、末班车广播
- 分支选择与进度按会话隔离
- 协议：MIT

### [maibot-persona-switcher](https://github.com/NXTSL/maibot-persona-switcher)
通过 `/persona` 命令在多套预置人格与回复风格之间一键切换；只改写 `bot_config.toml` 的 `[personality]` 段，写完尝试热重载宿主配置。

- 支持列出、切换、查看当前、重置人格，以及热重载人格配置
- 切换前自动备份配置，最多保留最近 10 份
- 原子写回配置文件，只动人格相关两行，其余段落与注释原样保留
- 黑白名单控制可用命令的用户
- 协议：MIT

### [maibot-typo-correction](https://github.com/NXTSL/maibot-typo-correction)
概率性自纠错插件：先发送一条轻微错字的消息，短暂停留后撤回，再发送正确文本，模拟机器人打字出错后改正的效果。

- 默认 10% 触发概率，错字消息停留 800ms，可在配置里调整
- 同时支持 MaiBot Tool 调用与普通出站消息 Hook
- 自动跳过命令、链接、图片、文件和超长文本
- 协议：MIT

### [maibot-qq-ignore-filter](https://github.com/NXTSL/maibot-qq-ignore-filter)
在消息进入 MaiBot 主聊天链路之前，按 QQ 号或显示昵称拦截指定用户的消息。

- 支持群聊、私聊分别开关
- QQ 号精确匹配优先，昵称匹配作为临时兜底
- 命中后中止消息继续进入主链，并可记录被忽略日志
- 协议：MIT

### [maibot-shipyard-mcp](https://github.com/NXTSL/maibot-shipyard-mcp)
给 MaiBot 接上 AstrBot Shipyard 沙盒的 MCP 桥，让机器人在隔离容器里运行 Python（可选 Shell）。桥只把 Bay 的 REST API 包成标准 MCP 工具，单文件约 150 行。

- 沙盒支持创建、执行 Python / Shell、查看详情、列出与删除
- 访问令牌、非 root 运行、CPU / 内存 / 磁盘 / 超时 / 输出长度上限
- 沙盒按 TTL 滑动续期，闲置自动回收；只管理本桥创建的活跃沙盒
- 标准 MCP 协议，更换机器人时桥可以复用
- 协议：MIT

### [maibot-private-companion](https://github.com/NXTSL/maibot-private-companion)
> 移植改编：`menglimi/astrbot_plugin_private_companion` 的 MaiBot 原生移植版，按 AGPL-3.0 开源。

用 MaiBot SDK 重建的持续陪伴主链：专属私聊上下文、连续记忆、近期互动记录、LLM 用户摘要、长期备注、专属称呼、免打扰、每日配额和主动关怀，并带独立 WebUI。

- 白名单 / 黑名单两种陪伴对象模式
- 陪伴状态、记忆、摘要、昵称、备注、心情等命令管理
- 独立 WebUI 默认监听 6190 端口，访问令牌只保存在本地配置
- 上游的设备感知、天气、梦境、日记、图片创作、TTS 等功能尚未移植
- 协议：AGPL-3.0

## Koishi 插件（JavaScript）

### [koishi-plugin-help-manage](https://github.com/NXTSL/koishi-plugin-help-manage)
在聊天里直接管理 Koishi `help` 菜单显示的指令：列出、添加、移除，还能顺带覆盖指令描述，无需改代码或重启。

- 添加时自动把错误挂成子指令的根指令重新挂到顶层，指令不存在则创建占位指令
- 隐藏的指令本身仍可使用，只是不进帮助菜单
- 改动持久化到本地 JSON，重启后自动恢复，支持一键重置默认
- 仅手动安装 / 一键脚本安装，未发布到 npm
- 协议：MIT

## 网页小项目（原生 HTML / CSS / JavaScript）

### [soul-convenience-store](https://github.com/NXTSL/soul-convenience-store)
纯前端趣味人格测试：12 道货架情景选择题，结账后生成一张可保存的「灵魂小票」，包含深夜人格诊断、临期执念、隐藏神仙单品、成分维度和店长寄语。

- 无构建、无第三方依赖，浏览器直接打开即可运行
- 页面分为门禁、欢迎、答题、打印、结果五个界面
- Canvas 绘制小票结果图，支持保存图片或重新测试
- 协议：MIT

## 终端工具移植

### [hollywood-macos](https://github.com/NXTSL/hollywood-macos)
> 移植改编：Ubuntu / Debian `hollywood` 终端玩具的 macOS 移植，沿用上游 Apache-2.0。

tmux 窗格网格里滚动展示技术风噪声画面：十六进制转储、日志、man 页、源码高亮、带宽图、数字雨、ASCII 世界地图等 20 个组件；原 Linux-only 依赖（byobu、`/proc`、GNU 工具等）都替换成了 macOS 等价实现。

- 启动器结构、命令行参数和 Ctrl-C 退出行为与 Ubuntu 包保持一致
- 缺哪个可选组件就少显示哪个面板，行为与上游一致
- 提供组件自检脚本和录制成 PNG 的测试工具
- 协议：Apache-2.0

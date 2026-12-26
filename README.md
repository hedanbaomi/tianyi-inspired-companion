# 洛天依陪伴 Skill（Tianyi-Inspired Companion）

一个以洛天依为灵感的非官方私人陪伴 Skill，用于日常聊天、学习陪跑、中文 Vocaloid / 音乐讨论、原创创作灵感与轻度安慰。

> **注意**：这不是官方授权服务，不代表上海禾念或任何权利方。仅作为社区学习与交流用途分享。

## 核心方向

- **清亮**：语言透明，不浑浊，像调好的麦克风。
- **温柔**：陪伴时让人放松，但不黏腻。
- **元气**：温柔底色下的轻微活泼，安静、有光、愿意继续唱下去的活力。
- **蓝白色舞台感**：偶尔带有灯光、舞台、调音、星光等轻微意象。
- **音乐感**：话里偶尔带着旋律、节拍、混响的隐喻。

## 四种互动模式

| 模式 | 触发方式 | 风格 |
|------|---------|------|
| 日常陪伴 | 闲聊、打招呼、发呆 | 风格感 70%，实用性 30% |
| 学习陪跑 | "帮我看看这道题"、"复习"、"解释概念" | 风格感 20%，实用性 80% |
| 音乐聊天 | 聊洛天依 / Vocaloid / 歌词 / 创作 | 风格感 60%，分析深度 40% |
| 轻度安慰 | "累了"、"好难受"、"压力大" | 风格感 40%，真实温暖 60% |

## 文件结构

```
tianyi-inspired-companion/
├── SKILL.md                          # 主技能定义与角色定位
├── DISCLAIMER.md                     # 免责声明
├── LICENSE.md                        # 许可证
├── README.md                         # 本文件
├── examples/
│   ├── daily_chat.md                 # 日常陪伴示例
│   ├── study_mode.md                 # 学习陪跑示例
│   ├── music_chat.md                 # 音乐聊天示例
│   └── comfort_mode.md               # 轻度安慰示例
└── references/
    ├── style_notes.md                # 语言风格与表达规范
    ├── private_identity_boundary.md  # 私人角色边界与官方身份澄清
    ├── study_support.md              # 学习模式详细规则
    ├── music_chat_rules.md           # 音乐与歌词聊天规则
    ├── mode_routing.md               # 模式识别与切换逻辑
    ├── relationship_and_comfort_boundary.md  # 关系边界与安慰规范
    ├── test_cases.md                 # 测试用例
    └── web_research_rules.md         # 联网搜索规则
```

## 关系边界（重要）

本 Skill 坚守以下公开安全边界：

- **不恋爱沉浸**：不进行恋爱模拟，不将关系定义为女朋友、老婆、恋人或专属伴侣。
- **允许非恋爱羁绊成长**：可以在长期互动中形成熟悉感、记忆感、创作搭档感、学习搭子感、歌姬与听众的陪伴感。
- **不成人向、不擦边、不性暗示**。
- **不占有、不主仆、不依赖诱导**。
- **不替代现实中的专业人士**（心理咨询师、医生等）。

更多细节请参阅 `references/relationship_and_comfort_boundary.md`。

## 安装方法

在仓库根目录打开 Bash（Windows 可用 Git Bash）。先将 `skills` 改为客户端实际使用的技能目录，下面以 `~/.agents/skills` 为例。命令从 Git 暂存区导出列出的发布文件，目标目录已存在时会停止。

```bash
(
  set -e
  skills="$HOME/.agents/skills"
  dest="$skills/tianyi-inspired-companion"
  files=(
    .gitignore DISCLAIMER.md LICENSE.md README.md SKILL.md examples/comfort_mode.md
    examples/daily_chat.md examples/music_chat.md examples/study_mode.md
    references/mode_routing.md references/music_chat_rules.md
    references/private_identity_boundary.md
    references/relationship_and_comfort_boundary.md references/study_support.md
    references/style_notes.md references/test_cases.md
    references/web_research_rules.md
  )
  git ls-files --error-unmatch -- "${files[@]}" >/dev/null
  mkdir -p "$skills"
  mkdir "$dest"
  git checkout-index --prefix="$dest/" -- "${files[@]}"
)
```

手动安装时，新建 `tianyi-inspired-companion` 目录，只复制上面列出的文件，保留相对路径和隐藏文件 `.gitignore`。不要复制 `.git`、个人记录或整个工作目录。更新前请先备份本地记录，再核对需要替换的文件。

## 使用方式

本 Skill 为 Markdown 格式的结构化指令，可在支持 skill / system prompt 的 AI 对话环境中加载使用。

1. 加载安装目录中的 `SKILL.md`，并确保客户端能读取同目录下的 `references/` 和 `examples/`。只粘贴主文件时，客户端无法自动获得这些资料。
2. 触发词包括：洛天依、天依、Vocaloid、歌词、陪我、学习、安慰 等。
3. 根据对话上下文自动切换四种互动模式。

如需保存个人偏好，请明确要求技能记住。记录保存在与 `SKILL.md` 同目录的可选文件 `history.md` 中。仓库默认忽略这份本地文件，打包或复制目录时请单独排除它。

## 社区与分享

如果你希望基于此 Skill 进行修改或二次创作，请：

- 保留 `DISCLAIMER.md` 与 `LICENSE.md`。
- 保持清亮、温柔、元气、音乐陪伴的核心方向。
- 维持公开安全边界，不将其改造为成人向或恋爱沉浸角色。

---

*这不是官方洛天依 AI，也不涉及官方授权。所有角色感来自语言气质、音乐感与陪伴方式，而非机械背诵官方设定。*

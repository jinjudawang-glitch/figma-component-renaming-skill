# Figma 组件重命名 Skill

这是一个可复用的 Codex Skill，用于整理、重命名和本地接管 Figma 中命名混乱的组件，让它们逐步变成一套更适合 AI 调用、设计复用和开发对齐的组件系统。

## 这个 Skill 解决什么问题

很多 Figma 文件都会有这些情况：

- 组件名中英混杂
- variant 命名不统一
- 内部层级还是 `Frame 123`、`文本`、`矩形`
- 页面样本里有稳定模块，但没有正式组件名
- 远端源是只读，无法继续整理
- AI 在读取组件时容易乱造组件名

这个 Skill 的目标不是“重新设计组件”，而是把真实 Figma 组件整理成一套更稳定的组件语言。

## 适用场景

适合在这些场景使用：

- 需要整理 Figma 组件命名
- 需要把中文命名收敛为更适合 AI / 开发理解的英文命名
- 需要把 variant 值改成统一枚举
- 需要清理组件内部层级
- 需要把远端只读源接管成本地可维护组件
- 需要把页面样本中的稳定模块提炼成正式组件

## 核心规则

这个 Skill 里重点强调了几条规则：

- 组件必须来自真实来源，不能凭空脑补
- 组件名使用 `PascalCase`
- variant 使用 `Key=EnumValue`
- 内部层级使用语义化英文
- 中文可以保留在显示文案中，但不作为主调用语义
- 页面样本和组合样本默认不能直接当正式组件，除非已经接管成本地正式源

## 仓库结构

```text
figma-component-renaming/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── rename-rules.md
```

## 安装方式

把 skill 文件夹复制到本地 Codex skill 目录即可：

```bash
cp -R figma-component-renaming ~/.codex/skills/
```

或者复制到你自己的 Codex skills 路径中。

## 示例

- `学科` -> `SubjectEntryCard`
- `做作业` -> `HomeworkEntryCard`
- `做练习` -> `PracticeEntryCard`
- `Task=拍照讲题` -> `Task=PhotoQuestion`
- `State=学完` -> `State=Completed`

## 当前状态

这个 Skill 已经在本地完成结构整理，并通过基础校验，可作为后续继续扩展白名单、页面复刻等 Skill 的第一步。

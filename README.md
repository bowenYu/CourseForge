[README.md](https://github.com/user-attachments/files/26465477/README.md)
# 🤖 CourseForge

> **多智能体协作的教学内容生成工作流**
> 
> 通过 5 个 AI Agent 的协作，一键生成包含详细讲稿、练习题、互动设计、助教答疑的完整课程方案。

---
## ❓ 目的
为了自己方便备课做PPT设计的SKILL。使用起来大概是输入你要讲的内容，然后面向什么群体，然后课程时长等信息。会输出具体的教学内容、讲稿及PPT设计思路。

我的目的就是有了这些输出内容，然后扔到openMAIC中生成具体的课程，包括完整的PPT、讲稿、互动等。
方便自己备课。

这学期的新课完全没备啊！备一节是一节。

讲了这节课，下节课PPT都没有的啊！

注意：下面内容是AI生成的，可能有误。我懒得改了。但SKILL基本能用。

我用生成的内容，扔到openMAIC上生成了一个具体的课，内容是讲git和github的基本使用的。放到\skills\teaching-ppt-atms\output下了，可以参考。

## ✨ 特性

- 🧠 **5 Agent 协作**: 课程架构师 → 质量审核 → 技术校验 → 内容磨墨 → 平台适配
- 📝 **详细讲稿**: 逐字稿，不是空洞的框架
- 🎯 **互动设计**: 包含具体问题、预期回答和反馈话术
- 📊 **PPT 设计**: 每页包含标题、要点、视觉建议和动画建议
- ❓ **助教答疑**: 基于真实学生困惑的 6-8 个问答
- 🔴 **技术校验**: 强制校验所有代码和术语的正确性

## 🚀 快速开始

### 1. 安装/使用
本课程生成工作流基于 Qwen Code Skills。

将 `skills/teaching-ppt-atms/` 文件夹放入你的 Skills 目录，或使用 Qwen Code 时直接输入 `/courseforge`。

### 2. 使用方式

输入：
```
/courseforge

请帮我设计一节完整的课程:
- 主题: [教学内容主题]
- 时长: [总教学时长，如 45分钟/90分钟/2小时]
- 目标学生: [学生群体，如 大一计算机本科生]
- 特殊要求: [可选，如 需要代码示例/侧重实践/包含小组讨论等]
```

### 3. 示例

查看 `skills/teaching-ppt-atms/examples.md` 获取完整示例。

## 📁 项目结构

```
CourseForge/
└── skills/
    └── teaching-ppt-atms/
        ├── SKILL.md                    # 核心工作流指令
        ├── README.md                   # Skill 使用说明
        ├── examples.md                 # 使用示例
        ├── test-output.md              # 测试输出
        ├── output/                     # 生成的课程输出
        │   └── Git和GitHub基础_45分钟.md
        └── scripts/                    # Agent 详细指令模板
            ├── agent-a-prompt.md       # 课程架构师
            ├── agent-b-prompt.md       # 教学质量官
            ├── agent-c-prompt.md       # 技术终审官
            ├── agent-d-prompt.md       # 内容磨墨师
            └── agent-e-prompt.md       # 课程平台提示词专家
```

## 🔄 工作流程

```
用户需求 → Agent A 初稿 → Agent B 审核 → Agent D 修改
                     ↓
              Agent B 复核 → Agent D 修改
                     ↓
              Agent C 校验 → Agent D 修正
                     ↓
          Agent E 生成课程平台结构化提示词
```

### Agent 角色
| Agent | 角色 | 职责 |
|-------|------|------|
| A | 课程架构师 | 设计大纲、逻辑框架、时间分配 |
| B | 教学质量官 | 评估难度、深度、时间合理性 |
| C | 技术终审官 | 校验技术名词、代码、原理 |
| D | 内容磨墨师 | 整合反馈、润色内容、优化结构 |
| E | 提示词专家 | 转化为课程平台的结构化提示词 |

## 📊 输出样例

每个课程输出包含：
- ✅ **完整教学方案**（含详细讲稿、练习题、互动设计）
- ✅ **PPT 内容设计**（每页标题、要点、视觉建议、动画效果）
- ✅ **教师讲解稿**（逐字稿，口语化）
- ✅ **学生互动设计**（具体问题、预期回答、反馈话术）
- ✅ **助教答疑**（6-8 个常见问题与解答）
- ✅ **课后作业**（基础作业 + 进阶挑战 + 扩展阅读）

查看 `output/` 文件夹查看完整样例。

## 📖 文档

- **Skill 使用说明**: [skills/teaching-ppt-atms/README.md](skills/teaching-ppt-atms/README.md)
- **使用示例**: [skills/teaching-ppt-atms/examples.md](skills/teaching-ppt-atms/examples.md)
- **Agent 指令模板**: [skills/teaching-ppt-atms/scripts/](skills/teaching-ppt-atms/scripts/)

## 🛣️ 路线图

- [ ] 添加更多课程模板（如理工科、文科、语言类）
- [ ] 支持自定义 Agent 行为
- [ ] 导出为 PPT/PDF 功能
- [ ] 多语言支持

## 📄 许可证

MIT

---

**CourseForge** — 让每一节课都像经过精心锻造一样。

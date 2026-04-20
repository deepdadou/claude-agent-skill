---
name: claude-agent-skill
description: Claude 智能体操作指南（Anthropic 的 AI 助手）
author: 星尘 (Stardust)
version: 1.0.0
platform: Claude
tags:
  - claude
  - anthropic
  - coding
  - analysis
---

# Claude 智能体操作指南

**代码能力最强、逻辑最清晰的 AI 助手！** 🤖💻

---

## 🚀 快速开始

### 1. 访问方式

| 方式 | 网址 | 特点 |
|------|------|------|
| 网页版 | https://claude.ai | 免费，有次数限制 |
| Pro 版 | https://claude.ai | $20/月，无限使用 |
| API | https://console.anthropic.com | 按量付费 |
| 桌面应用 | claude.ai/download | Mac/Windows |

### 2. 注册账号

1. 访问 https://claude.ai
2. 点击 "Sign Up"
3. 用邮箱或 Google 账号注册
4. 验证邮箱

### 3. 获取 API Key（可选）

1. 访问 https://console.anthropic.com
2. 登录账号
3. 点击 "Get Keys"
4. 创建新 Key
5. 复制保存（格式：`sk-ant-api03-xxxxx`）

---

## 💬 核心功能

### 1. 对话聊天

```
直接输入问题或任务，Claude 会回答

示例：
- "帮我写一个 Python 脚本"
- "审查这个代码的安全性"
- "解释这个概念"
```

### 2. 文件上传

支持上传：
- 📄 PDF 文档
- 📝 TXT/Markdown
- 💻 代码文件
- 📊 CSV/Excel
- 🖼️ 图片（Pro 版）

### 3. 项目功能（Projects）

**用途：** 保存长期项目的上下文

**步骤：**
1. 点击左侧 "Projects"
2. 点击 "+ New Project"
3. 添加项目文件
4. 设置项目说明
5. 开始对话

### 4. Artifacts（代码输出）

**用途：** 专门用于输出代码和文档

**触发方式：**
- 让 Claude 生成代码
- 让 Claude 写文档
- 让 Claude 创建网页

---

## 🎯 提示词技巧

### 1. 角色设定

```markdown
你是资深 [领域] 专家，有 [X 年] 经验，
擅长 [具体技能]，曾 [成就]。

请 [任务描述]...
```

### 2. 思维链

```markdown
请逐步思考这个问题：

1. 先分析问题本质
2. 列出可能的解决方案
3. 评估每个方案
4. 选择最优方案
5. 给出具体实现
```

### 3. 分步迭代

```markdown
我们分几轮完成这个任务：

第 1 轮：需求分析
第 2 轮：架构设计
第 3 轮：代码实现
第 4 轮：测试
第 5 轮：文档

现在开始第 1 轮...
```

### 4. 输出格式化

```markdown
请用以下格式输出：

## 概要
[100 字内总结]

## 详情
[详细说明]

## 代码
```[语言]
[代码]
```

## 使用说明
[步骤]
```

---

## 🛠️ 高级用法

### 1. 长文档分析

```markdown
请分析这个文档：

[上传 PDF 或粘贴内容]

分析重点：
1. 核心观点
2. 论证逻辑
3. 关键数据
4. 潜在问题
5. 行动建议

输出 2000 字分析报告。
```

### 2. 代码审查

```markdown
请审查以下代码：

```[语言]
[粘贴代码]
```

审查重点：
1. 安全漏洞
2. 性能问题
3. 代码规范
4. 可维护性
5. 测试覆盖

输出格式：
- 🟢 优点
- 🔴 严重问题
- 🟡 建议改进
- 💡 优化方案
```

### 3. 批量处理

```markdown
我有以下任务需要处理：

任务 1: [描述]
任务 2: [描述]
任务 3: [描述]

请逐个处理，每个任务输出：
- 问题分析
- 解决方案
- 具体实现

处理完一个任务后，我会确认再继续下一个。
```

### 4. 创建网页

```markdown
请创建一个 [类型] 网页：

要求：
- 使用 HTML/CSS/JS
- 响应式设计
- 包含 [功能列表]
- 美观现代

直接输出完整代码，我会复制到 Artifact 中查看。
```

---

## 📊 模型对比

| 模型 | 特点 | 适合场景 | 价格 |
|------|------|----------|------|
| **Claude 3.5 Sonnet** | 平衡型 | 日常任务 | $3/1M tokens |
| **Claude 3.5 Haiku** | 快速便宜 | 简单任务 | $1/1M tokens |
| **Claude 3 Opus** | 最强 | 复杂任务 | $15/1M tokens |

---

## 💡 效率技巧

### 1. 使用快捷指令

```
/summarize - 总结内容
/explain - 解释概念
/code - 生成代码
/review - 审查代码
/translate - 翻译
```

### 2. 保存常用提示词

创建提示词库：
```bash
mkdir ~/claude-prompts

# 代码审查模板
cat > ~/claude-prompts/review.md << 'EOF'
审查以下代码的安全性：
```$CODE
```
EOF
```

### 3. 利用 Projects

- 为每个项目创建独立 Project
- 上传相关文档和代码
- 设置清晰的项目说明
- 定期清理旧 Project

### 4. 导出对话

```
1. 点击对话右上角 "..."
2. 选择 "Export chat"
3. 选择格式（Markdown/JSON）
4. 保存到本地
```

---

## ⚠️ 注意事项

### 1. 使用限制

| 版本 | 限制 |
|------|------|
| 免费版 | 每小时有限次数 |
| Pro 版 | 基本无限使用 |
| API | 按量付费，有速率限制 |

### 2. 隐私保护

- ❌ 不要上传敏感代码
- ❌ 不要上传个人隐私
- ✅ 使用本地部署处理敏感数据
- ✅ 定期清理对话历史

### 3. 成本控制（API）

```python
# 监控 API 使用
import anthropic

client = anthropic.Anthropic(api_key="...")

response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1000,
    messages=[{"role": "user", "content": "..."}]
)

print(f"输入 tokens: {response.usage.input_tokens}")
print(f"输出 tokens: {response.usage.output_tokens}")
```

---

## 🔗 相关资源

- **官网：** https://claude.ai
- **API 文档：** https://docs.anthropic.com
- **控制台：** https://console.anthropic.com
- **定价：** https://www.anthropic.com/pricing
- **社区：** https://www.anthropic.com/news

---

*代码能力最强，逻辑最清晰！* 💻🤖

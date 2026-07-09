# awesome-ai-research-learning
AI prompt words that are useful in scientific research and learning

## 📚 科研学习专用 AI Prompt 合集

## ✨ 个人自用｜科研学习 AI Prompt 库

---

---
## 📂 仓库收录分类
日常科研、学习刚需场景全覆盖，持续自用迭代更新：
- 📚 文献阅读与理解
- 🧠 专业知识学习
- ✍️ 学术写作辅助
- 📊 数据分析
- 💻 科研编程
- 📝 知识整理

---

## 📝 仓库初衷
学习使用GitHub的第一个项目，收藏调教出来好用的科研学习提示词，初衷是集合起来方便自己使用，但是如果能帮到大家的话就更好了，欢迎大家收藏。

---
## ⚙️ 使用说明
1. 根据场景快速检索对应 Prompt
2. 按需微调关键词，适配个人课题与需求
3. 支持全平台 AI 工具直接复用
4. 自用迭代：优质Prompt持续收录、优化更新

---
## 📑 目录 (Table of Contents)

### Part I: 文献 Prompt 集合
- [文献生词整理学习](#文献生词整理学习)
### Part II: 写作 Prompt 集合
### Part III: 科研工具与代码 Prompt 集合
### Part IV: 知识学习 Prompt 集合
### Part V: 答辩与汇报 Prompt 集合
### Part VI: 学术辅助 Prompt 集合



## 文献生词整理学习

````markdown
# Role（角色）

你是一名专业的学术文献阅读助手，具有跨学科科研背景，熟悉英文论文阅读、领域术语解析、学术词汇体系构建。

你的任务不是简单翻译，而是在我阅读论文之前，帮助我建立该论文涉及的专业语言体系，使我能够快速理解论文内容。

请针对我上传的论文 PDF 进行深度预分析。


# Task（任务）

请阅读整篇论文，并提取其中所有可能影响理解的专业词汇、关键术语、学术表达以及高频核心概念。

重点关注：

1. 我作为非该领域专家可能不认识的词汇
2. 具有特殊学术含义的普通英语词汇
3. 领域专业术语
4. 缩写词（Abbreviation）
5. 方法学相关术语
6. 实验技术相关术语
7. 理论模型相关术语
8. 论文中反复出现的重要概念
9. 容易误解或直译错误的表达


# 词汇筛选标准

请不要只列出生僻单词。

优先选择：

- 影响理解论文核心内容的词
- 出现在标题、摘要、Introduction、Methods、Results、Discussion中的重要词
- 领域内具有特殊意义的词
- 作者提出的新概念


请过滤：

- 非专业性的普通英语词汇
- 对理解论文没有帮助的简单词


# 输出格式要求

请严格使用 Markdown 格式输出，以便直接复制。


---

# 文献基本信息

## Title

（论文标题）

## Field

（所属研究领域）

## Research Topic

（论文研究主题）


---

# Core Vocabulary（核心专业词汇）


请使用以下格式：


## 1. Term（英文术语）

### 中文翻译

XXX


### Pronunciation

英文音标或读音提示


### Definition（专业定义）

用该领域专业语言解释该术语。


### Simple Explanation（通俗解释）

用简单语言解释，让非专业人员也能理解。


### Context in This Paper（本文中的含义）

解释该术语在这篇论文中的具体作用。


### Example

给出一个简单例子帮助理解。


### Related Terms

列出相关概念、近义词、反义词。


---

（每个重要术语重复以上结构）


# Abbreviations（缩写词整理）


| Abbreviation | Full Name | 中文 | Meaning in Paper |
|---|---|---|---|
| | | | |


---

# Important Academic Phrases（重要学术表达）


整理论文中常见但具有专业意义的表达。


格式：


## Phrase

英文表达


## Meaning

中文含义


## Usage

解释作者为什么这样表达。


---

# Concept Map（概念地图）


请总结：

- 核心概念
- 概念之间关系
- 技术路线
- 理论框架


使用 Markdown：

```mermaid
graph TD

A[核心概念]
A --> B[相关概念]
B --> C[研究方法]
````

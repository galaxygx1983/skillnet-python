---
name: skillnet-python
description: 使用 Python SDK 搜索和下载 SkillNet 上的 AI Skills。当用户需要搜索特定领域的 Skills（如 pdf、redis、golang、machine learning 等）、从 SkillNet 下载 Skills 到本地、批量获取多个 Skills、使用语义搜索查找相关技能时立即使用。支持关键词搜索、向量语义搜索、按类别筛选、单个或多个 Skills 下载。
---

# SkillNet Python SDK 使用指南

## 安装

```bash
pip install skillnet-ai
```

## 基本使用

### 初始化客户端

```python
from skillnet_ai import SkillNetClient

# 搜索和下载无需 API key
client = SkillNetClient()
```

### 搜索 Skills

```python
# 关键词搜索 - 搜索 PDF 相关技能
results = client.search(q="pdf", limit=5)

# 语义搜索（向量模式）
results = client.search(q="pdf 处理", limit=5, mode="vector")

# 按类别筛选
results = client.search(q="pdf", category="document", limit=5)
```

### 下载 Skills

```python
# 下载单个技能
client.download(url=results[0].skill_url, target_dir="./my_skills")

# 批量下载前 3 个技能
for skill in results[:3]:
    client.download(url=skill.skill_url, target_dir="./my_skills")

# 覆盖已存在的技能
client.download(url=skill_url, target_dir="./skills", overwrite=True)
```

## 完整示例

### 一行代码完成搜索 + 下载

```python
from skillnet_ai import SkillNetClient

client = SkillNetClient()

# 搜索并下载前 3 个 PDF 相关技能
skills = client.search(q="pdf", limit=3)
for s in skills:
    client.download(url=s.skill_url, target_dir="./skills")
```

### 搜索不同领域的 Skills

```python
from skillnet_ai import SkillNetClient

client = SkillNetClient()

# 搜索 Redis 相关技能
redis_skills = client.search(q="redis", limit=5)

# 搜索 Go 语言相关技能
go_skills = client.search(q="golang", limit=5)

# 搜索机器学习相关技能
ml_skills = client.search(q="machine learning", limit=5)

# 下载所有搜索结果
for skill in redis_skills + go_skills + ml_skills:
    client.download(url=skill.skill_url, target_dir="./skills")
```

### 打印搜索结果

```python
from skillnet_ai import SkillNetClient

client = SkillNetClient()

results = client.search(q="pdf", limit=5)

for i, skill in enumerate(results):
    print(f"{i+1}. {skill.name}")
    print(f"   描述：{skill.description}")
    print(f"   URL: {skill.skill_url}")
    print()
```

## API 参数参考

### search() 方法

| 参数 | 类型 | 说明 |
|------|------|------|
| q | str | 搜索关键词 |
| limit | int | 返回结果数量（默认 10） |
| mode | str | 搜索模式："keyword" 或 "vector" |
| category | str | 类别筛选 |

### download() 方法

| 参数 | 类型 | 说明 |
|------|------|------|
| url | str | Skill 下载 URL |
| target_dir | str | 保存目录路径 |
| overwrite | bool | 是否覆盖已存在文件（默认 False） |

## 常用搜索关键词

- 文档处理：`pdf`, `docx`, `xlsx`, `pptx`, `ocr`
- 编程：`python`, `golang`, `redis`, `react`, `typescript`
- AI/ML: `machine learning`, `llm`, `nlp`, `computer vision`
- 工具：`ffmpeg`, `git`, `docker`, `kubernetes`
- 数据：`database`, `sql`, `mongodb`, `elasticsearch`

## 资源链接

- **GitHub**: https://github.com/zjunlp/SkillNet
- **官方网站**: http://skillnet.openkg.cn/
- **PyPI**: https://pypi.org/project/skillnet-ai/

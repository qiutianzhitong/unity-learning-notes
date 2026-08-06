# Git 基础

> Unity 项目版本管理要点：忽略缓存目录、Force Text 序列化、远程协作

## 初始化流程

- 本地 `git init` → Unity `.gitignore`（排除 Library/Temp/UserSettings 等大缓存目录）→ 首次 commit
- Unity 序列化模式设为 Force Text（`m_SerializationMode: 2`），场景和 prefab 在 git 中可读
- `git remote add origin` + `git branch -M main` + `git push -u origin main`
- GitHub 建空仓库时不勾 README/.gitignore/License，以免和本地冲突

## 常用命令速查

| 命令 | 用途 |
|------|------|
| `git status` | 查看工作区改动 |
| `git add .` | 暂存改动 |
| `git commit -m "..."` | 提交 |
| `git log --oneline` | 查看提交历史 |
| `git push` / `git pull` | 同步远程 |
| `git branch -M main` | 主分支改名 |
| `git remote add origin <url>` | 关联远程仓库 |

## Unity 项目的 .gitignore 核心项

```
[Ll]ibrary/
[Tt]emp/
[Oo]bj/
[Bb]uild/
[Bb]uilds/
[Ll]ogs/
[Uu]ser[Ss]ettings/
[Mm]emoryCaptures/
```

> 大缓存目录（Library/Temp/UserSettings）不要提交，否则仓库膨胀、冲突频繁。

## 相关笔记

- [[对象池]] — 项目代码提交规范（如有）

# github-skills 学习汇总仓库

本仓库用于集中管理我学习过的 GitHub Skills 项目，并尽量保留 Git 提交历史。

---

## 🎯 目标

- 收集多个 GitHub Skills 学习仓库
- 保留原始 commit history
- 所有内容统一直接存放在当前仓库根目录

---

## 🚀 导入方式（git subtree）

⚠️ 注意：不要使用 --squash，否则会丢失提交历史

---

### 1️⃣ 添加 remote（本地或远程均可）

```bash
# 本地仓库方式
git remote add temp-skills temp/skills-introduction-to-github

# 远程 GitHub 仓库方式（推荐）
git remote add temp-skills https://github.com/Dhgaj/skills-introduction-to-github.git
```

---

### 2️⃣ 拉取历史

```bash
git fetch temp-skills main
```

---

### 3️⃣ 导入到当前仓库根目录

```bash
git subtree add --prefix=00-introduction-to-github temp-skills main
```

---

### 4️⃣ 验证历史

```bash
git log --oneline --graph --decorate
```


---

### 5️⃣ 清理 remote

```bash
git remote remove temp-skills
```

---

## 🔄 更新方式

如果原仓库有更新：

```bash
git fetch temp-skills main

git subtree pull --prefix=00-introduction-to-github temp-skills main
```

---

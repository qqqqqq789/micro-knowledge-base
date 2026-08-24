# 微生物知识库

一个关于微生物分离与鉴定的个人知识库网站，内容全部是 Markdown 文件，使用 MkDocs + Material 主题构建，并免费部署到 GitHub Pages。

## 网站内容

- 微生物基础概念与定义
- 实验操作、鉴定分析、生态功能等问题与小结
- 实验记录模板
- 微生物结构示意图（SVG 矢量图）

## 目录结构

| 路径 | 用途 |
|---|---|
| `问题记录/` | 笔记与问答（按主题分类） |
| `实验记录/` | 实验记录模板与记录 |
| `图片/微生物图鉴/` | 微生物结构示意图 |
| `index.md` | 网站首页 |
| `mkdocs.yml` | 网站配置 |
| `.github/workflows/ci.yml` | 自动构建与部署脚本 |

## 如何更新内容（日常流程）

1. 编辑任何 `.md` 文件（也可以让我帮你改）。
2. 打开 GitHub Desktop，勾选改动、填写摘要、Commit 后 Push。
3. 等待 1–2 分钟，GitHub Actions 会自动重新构建并发布，网址不变。

## 首次上线步骤

1. 注册 GitHub 账号。
2. 新建一个空仓库（例如 `micro-knowledge-base`）。
3. 用 GitHub Desktop 添加本文件夹并发布（Publish）到该仓库。
4. 在仓库 Settings → Pages → Source 选择 "GitHub Actions"。
5. 首次 Push 后，Actions 自动部署，访问 `https://你的用户名.github.io/仓库名/` 即可。

> 本地无需安装 Python 或 Git，构建在 GitHub 云端完成。

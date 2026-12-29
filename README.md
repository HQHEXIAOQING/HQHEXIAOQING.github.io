# HQHEXIAOQING.github.io

个人主页，托管于 GitHub Pages。

访问地址：https://hqhexiaoqing.github.io/

## 结构

```
.
├── index.html    # 整站页面（HTML/CSS/JS 全部内联，单文件）
├── .nojekyll     # 跳过 Jekyll 处理，按静态文件原样发布
└── README.md
```

## 修改方式

页面全部内容都在 `index.html` 里：

| 要改什么 | 位置 |
| --- | --- |
| 名字 / 简介 | `<section class="hero">` 里的 `h1` 和 `.hero-sub` |
| 关于段落 | `<section id="about">` 的 `.about-text` |
| 技术栈标签 | `.skill-block` 里的 `.tag` |
| 项目卡片 | `<section id="projects">` 里的 `.card`，复制一块即可新增 |
| 联系方式 | `<section id="contact">` |
| 配色 | 文件顶部的 `:root` 变量（`--accent` 等） |

改完后提交并推送，约 1 分钟自动生效：

```bash
git add .
git commit -m "更新首页内容"
git push
```

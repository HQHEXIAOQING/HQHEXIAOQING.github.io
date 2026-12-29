# HeXiaoQing

博客与开发记录，托管于 GitHub Pages。

访问地址：https://hqhexiaoqing.github.io/

## 结构

```
.
├── index.html    # 整站页面（HTML/CSS/JS 全部内联，单文件）
├── .nojekyll     # 跳过 Jekyll 处理，按静态文件原样发布
└── README.md
```

## 怎么加一篇记录

打开 `index.html`，找到 `<section id="posts">`，在最后一条 `.post` 后面复制一份改掉内容：

```html
<a class="post" href="#">
  <div class="post-date">2027.01.01</div>
  <h2>标题</h2>
  <p>一两句摘要。</p>
</a>
```

- 新的写在上方 = 从新到旧排序
- `href="#"` 可以改成某篇文章的链接；想写长文就新建一个 `posts/xxx.html`，把 `href` 指过去
- 新增的记录多了，把 `<p class="empty">…</p>` 这行删掉

## 其他要改的地方

| 要改什么 | 位置 |
| --- | --- |
| 名字 | 顶栏 `.bar .me`、首屏 `h1`、页脚 |
| 首屏介绍 | `.hero p` |
| 链接（B站 / GitHub / 邮箱） | `<section id="links">` 里的 `.link` |
| 配色 | 文件顶部 `:root` 里的 `--bg`、`--text`、`--dim`、`--accent` |

改完提交推送，约 1 分钟自动生效：

```bash
git add .
git commit -m "新增记录"
git push
```

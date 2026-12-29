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

## 项目文档

文档页放在 `docs/` 目录，首页的「文档」区块负责索引和搜索。

**加一篇文档，两步：**

1. 复制 `docs/template.html`，改名成项目名，比如 `docs/dialog-system.html`，然后把里面的标题、日期、正文换成自己的
2. 打开 `index.html`，在脚本里的 `DOCS` 数组加一条：

```js
var DOCS = [
  { name: 'DialogSystem', desc: '编辑器蓝图图表模块的使用与实现说明。', url: 'docs/dialog-system.html', tags: ['C++', 'UE5', '编辑器'] },
];
```

| 字段 | 作用 |
| --- | --- |
| `name` | 列表里显示的名字 |
| `desc` | 一句话说明 |
| `url` | 文档页路径，相对首页 |
| `tags` | 可选，参与搜索但不单独显示分类 |

加完这条，页面上就能看到，也能在搜索框里被搜到（匹配名称、说明和标签）。
`docs/template.html` 本身不会被自动列出，只有写进 `DOCS` 的才会出现。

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

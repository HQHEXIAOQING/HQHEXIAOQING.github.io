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

## 留言板

`<section id="guestbook">` 是一个纯前端留言板，**默认存在浏览器 localStorage 里**（`hxq.guestbook.v1`），
所以只有本机、同一个浏览器能看到自己留的言，别人访问看不到。

想让它对所有人可见，必须接一个在线存储。代码里已经把数据层隔离成两个函数，替换即可：

```js
function load() { /* 返回 [{name, text, ts}, ...] */ }
function save(items) { /* 把整个数组写回远端 */ }
```

界面渲染、表单校验、XSS 转义（用 `textContent` 写入）都不用改。

可选方案：

| 方案 | 访客门槛 | 说明 |
| --- | --- | --- |
| giscus / utterances | 需要 GitHub 账号登录 | 复用仓库的 Discussions / Issues 当存储，零服务器 |
| Cusdis | 不用登录，填昵称即可 | 有免费托管，接一个 iframe 就行 |
| Waline + Vercel | 不用登录 | 功能最全（含审核、表情），需要部署一次服务端 |
| Formspree 等表单服务 | 不用登录 | 只发到邮箱，不在页面上公开显示 |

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

# HeXiaoQing

博客与开发记录，托管于 GitHub Pages。

访问地址：https://hqhexiaoqing.github.io/

## 结构

```
.
├── index.html               # 首页（HTML/CSS/JS 全部内联，单文件）
├── .nojekyll                # 跳过 Jekyll 处理，按静态文件原样发布
├── README.md
├── docs/
│   ├── template.html        # 文档页模板，复制它开始写
│   ├── dialog-system.html   # DialogSystem 项目文档
│   └── traveling-alone.html # TravelingAlone 项目文档
└── skills/
    └── hexiaoqing-site/     # 维护本站的 Skill（给 AI 用）
        └── SKILL.md
```

## 怎么加一条记录

首页的「记录」区块由脚本里的 `POSTS` 数组渲染，改数据就行，不用碰 HTML：

```js
var POSTS = [
  { date: '2027.01.01', title: '标题', desc: '一两句摘要。', url: '#' },
];
```

- 数组靠前的显示在上面，所以新的加在**最前面**
- `url` 写 `'#'` 就是纯文字条目；想写长文就新建 `posts/xxx.html`，把 `url` 指过去
- 删除整条 = 删掉数组里那一行

## 项目文档

文档页放在 `docs/` 目录，首页的「文档」区块负责索引和搜索。

**加一篇文档，两步：**

1. 复制 `docs/template.html`，改名成项目名，比如 `docs/dialog-system.html`，然后把里面的标题、日期、正文换成自己的
2. 打开 `index.html`，在脚本里的 `DOCS` 数组加一条：

```js
var DOCS = [
  { name: 'DialogSystem', desc: '对话与任务两套资产系统，从运行时求值到自定义图表编辑器的完整实现。', url: 'docs/dialog-system.html', tags: ['C++', 'UE5', '编辑器', '蓝图', '对话系统'] },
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

## 给 AI 用：维护 Skill

`skills/hexiaoqing-site/SKILL.md` 是本站的维护说明，写给 AI 读的：设计规范（配色、字号、组件）、
文档页骨架、`DOCS`/`POSTS` 索引机制、提交与上线验证命令、常见错误对照表都在里面。

让另一个 AI 接手改站时，把 `skills/hexiaoqing-site/` 整个目录放进它的 skills 目录即可，
不需要再口述任何要求。

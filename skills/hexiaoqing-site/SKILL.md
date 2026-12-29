---
name: hexiaoqing-site
description: 维护 HeXiaoQing 个人站（hqhexiaoqing.github.io）的页面与内容。当需要给这个站新增项目文档页、新增记录条目、调整首页区块、或修改站点样式时使用；包含设计规范、页面骨架、DOCS/POSTS 索引机制和发布验证流程。
---

# HeXiaoQing 个人站维护

一个纯静态单页站 + 若干文档页，托管在 GitHub Pages。没有构建步骤、没有框架、没有后端——
改文件、`git push`、等构建完成，就上线了。

## 站点事实（先确认，别猜）

| 项 | 值 |
|---|---|
| 线上地址 | `https://hqhexiaoqing.github.io/` |
| 仓库 | `HQHEXIAOQING/HQHEXIAOQING.github.io`（public） |
| 本地路径 | `E:\GitHubProjects\HQHEXIAOQING.github.io` |
| 发布方式 | GitHub Pages，branch `main`，仓库根目录发布 |
| Git 位置 | `E:\GitHubProjects\_tools\Git\cmd\git.exe`，已在 PATH |
| 编码 | 全部文件 **UTF-8 无 BOM**，换行 LF（CRLF 警告可忽略） |

目录结构：

```
index.html          # 首页：首屏 + 文档索引 + 记录 + 链接
.nojekyll           # 必须保留，空文件，让 Pages 跳过 Jekyll
README.md           # 改站说明（给站主看的）
docs/
  dialog-system.html    # DialogSystem 文档（当前样式基准）
  traveling-alone.html  # TravelingAlone 文档
  template.html         # 文档页模板，复制它开始写新页
skills/hexiaoqing-site/ # 本 Skill
```

## 硬性约束

- **单文件自包含**：CSS、JS 全内联在页面里，不引用外部 CSS/JS/字体 CDN。离线打开也必须正常。
- **不要引入后端、表单提交、评论/留言功能**。曾做过留言板，站主决定去掉——静态页写仓库需要把 token 放前端，等于公开。
- **不要改 `.nojekyll`**，删了 Pages 会走 Jekyll 处理，`docs/` 之外的路径可能 404。
- **不要引入构建链**（npm / 打包 / 预处理器）。改完直接推。
- 两个页面级别的宽度不同，别混：首页 `.page{max-width:700px}`，文档页 `720px`。
- 中文文案，句号结尾，不用感叹号堆情绪。

## 设计规范

深色。所有颜色走 CSS 变量，不要写死新颜色：

```css
:root{
  --bg:#0b0c0f;                     /* 背景 */
  --text:#e6e9ef;                   /* 正文 */
  --dim:#8a93a3;                    /* 次要文字、日期、标签 */
  --line:rgba(255,255,255,.10);     /* 所有分割线 */
  --accent:#6ea8fe;                 /* 链接、强调 */
}
```

| 元素 | 规则 |
|---|---|
| 正文 | 系统 sans 栈，`line-height:1.8~1.85`，颜色 `#c3cbd8`（比 `--text` 略暗） |
| 大标题 h1 | 衬线 `Georgia, "Songti SC", serif`，`font-weight:400`，`letter-spacing:-.01em` |
| 小标题 h2 | 无衬线、`650` 字重、**上边框分割**（文档页）或纯标题（首页） |
| 代码 | `ui-monospace, Consolas`，行内浅色底 `rgba(255,255,255,.07)`，块级带边框圆角 9px |
| 表格 | 只用下边框，`th` 用 `--dim` 小字，禁斑马纹 |
| 圆角 | 6px（小按钮）/ 9px（输入框、代码块、提示框）/ 10px（目录框） |

## 页面类型一：文档页（最常做）

结构固定为 `header → article(.meta / h1 / .lead / 正文 / hr / 返回链接) → footer`。

### 必备骨架

```html
<header>
  <div class="bar">
    <a href="../index.html#docs">← 返回文档列表</a>
    <a href="../index.html">HeXiaoQing</a>
  </div>
</header>

<article>
  <div class="meta">2026.12.29 · 项目名 · C++ / UE</div>
  <h1>标题：一句说清这个项目做了什么</h1>
  <p class="lead">导语 1~2 句，交代它为什么值得读。</p>

  <!-- 正文 -->

  <hr>
  <p>返回 <a href="../index.html#docs">文档列表</a>。</p>
</article>

<footer><a href="../index.html#docs">← 所有文档</a> · © HeXiaoQing</footer>
```

### 可用的组件（都在 template.html 里，直接复制）

- `.meta` — 日期 · 项目 · 语言，一行灰字
- `h1` + `.lead` — 衬线大标题 + 导语
- `.note` — 蓝色边框提示框，用于「本文范围」「未验证部分」这类限定说明
- `.toc` — 顶部目录框，超过 6 节约内容时加，锚点跳转
- `h2` — 自动带上边框，节与节之间自然分开
- `h3` — 节内小标题，用于步骤（①②③）
- `pre > code` — 代码块，注释用中文，片段必须来自真实源码
- `table` — 三类信息最适合用表：类名/职责/字段、时机/函数/方向、概念/类/说明
- `blockquote` — 需要提醒但不宜打断正文的话

### 写文档的要求

按重要性排，这几条是实际踩出来的：

1. **结论先行**：第一段就说明这个项目是什么、解决什么问题。不要从「随着游戏行业发展」开头。
2. **写真的，不写通用话**。所有类名、字段名、函数名必须能在源码里找到；读不到就说读不到，不要编。
3. **区分事实与推断**。没编译、没运行的，在 `.note` 里明确写「本页来自静态阅读，未实际运行验证」。
4. **已知问题单独一节**，按严重程度排（运行时崩溃 > 逻辑缺陷 > 命名问题），每条说清「在哪、会怎样」。
5. **表格优于长段落**，但只用于同字段对比；叙述性内容仍用段落。
6. 篇幅参考：一个中等复杂度的 UE 插件，约 12 节 / 15–25 KB HTML 是合适的。

### 新增一个文档页（5 步）

1. 复制 `docs/template.html` → `docs/<项目名小写连字符>.html`
2. 改 `<title>`、`<meta name="description">`、`.meta`、`h1`、`.lead`
3. 写正文，删掉模板里没用到的组件和注释
4. 在 `index.html` 的 `DOCS` 数组里加一条索引（见下）
5. 提交推送，等构建，验证 URL 返回 200

## 页面类型二：首页区块

首页四个部分，顺序不要动：首屏 `.hero` → `#docs` 文档索引 → `#posts` 记录 → `#links` 链接。

顶部导航锚点固定为：`#docs`、`#posts`、`#links`，外加 B 站外链。

### 加一条记录（改数组，不改 HTML）

`index.html` 里的 `POSTS`，**越靠前越新**：

```js
var POSTS = [
  { date: '2026.12.29', title: '站点开张', desc: '一句摘要，40 字内。', url: '#' },
];
```

`url` 可以填站内文章页路径，没有就写 `'#'`。

### 加一份文档索引

`index.html` 里的 `DOCS`：

```js
var DOCS = [
  { name: 'DialogSystem', desc: '一句话说明。', url: 'docs/dialog-system.html',
    tags: ['C++', 'UE5', '编辑器'] },
];
```

搜索框按 `name + desc + tags` 做小写子串匹配，所以 tags 要写读者可能搜的词（技术栈、类型），
不要写「精品」「推荐」这类无检索价值的词。

## 发布与验证

推送（常规）：

```powershell
cd 'E:\GitHubProjects\HQHEXIAOQING.github.io'
git add -A
git commit -m "docs: 新增 XXX 文档"
git push origin main
```

凭据已在 Windows 凭据管理器里（Git Credential Manager），正常不需要重新登录。
如果弹出浏览器授权，让站主点完成即可。

验证上线（**必须做**，别推完就说好了）：

```powershell
$cred  = "protocol=https`nhost=github.com`n`n" | git credential fill
$token = ($cred | Select-String '^password=').ToString().Split('=',2)[1]
$h = @{ Authorization = "Bearer $token"; Accept = 'application/vnd.github+json';
        'X-GitHub-Api-Version' = '2022-11-28' }

# 1) 等 Pages 构建完成（每 10 秒查一次）
Invoke-RestMethod -Uri 'https://api.github.com/repos/HQHEXIAOQING/HQHEXIAOQING.github.io/pages/builds/latest' -Headers $h |
  Select-Object status, commit

# 2) 抓页面确认真的更新了
$r = Invoke-WebRequest -Uri 'https://hqhexiaoqing.github.io/docs/xxx.html' -UseBasicParsing
"HTTP $($r.StatusCode) bytes=$($r.RawContentLength)"
$r.Content -match '页面里独有的一句话'
```

`status` 变 `built` 后通常还需几秒生效；`errored` 说明构建失败，去 Actions/Pages 看日志。

## 常见错误

| 现象 | 原因 |
|---|---|
| 页面 404 | 路径写错；或 `.nojekyll` 被删；或文件没进提交（`git status` 确认） |
| 中文变乱码 | 文件存成了 GBK 或带 BOM，重存为 UTF-8 无 BOM |
| 加了文档但列表里没有 | 忘了在 `DOCS` 里注册，或 `url` 与文件名不一致 |
| 本地打开正常、线上样式错乱 | 用了相对路径引外部文件，或写了 `href="/xxx"` 这种根路径 |
| 链接点了回到首页顶部 | 文档页返回链接应写 `../index.html#docs`，不是 `#docs` |
| 推完刷新还是旧页面 | Pages 还在 building，或浏览器缓存；先查 `builds/latest` 的 commit 是否等于刚推的 |

## 交给另一个 AI 时

把 `skills/hexiaoqing-site/` 整个目录放进它的 skills 目录即可，SKILL.md 已自带全部规范。
它需要能访问仓库工作副本（默认 `E:\GitHubProjects\HQHEXIAOQING.github.io`）；
如果路径不同，只改上文「站点事实」表里的本地路径，其余不用动。
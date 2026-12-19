# 踩坑记录（每次执行任务前先读一遍）

> 规则：**动手前先读本文件**。每踩一个新坑，追加一条，格式固定：
> `现象 → 根因 → 正确做法 → 自检动作`。
> 只记"会导致返工/误导用户"的坑，不记正常的 bug 修复细节。

---

## 一、PowerShell 与文件编码（最高频，害我最多）

### 1. PowerShell 5.1 把无 BOM 的 UTF-8 当 ANSI 读
- **现象**：脚本跑完中文全变乱码（`小时前` → `灏忔椂鍓`），JS 语法直接崩。
- **根因**：PS 5.1 的 `Get-Content`/`Set-Content` 默认按系统 ANSI 解码；`Get-Content -Raw | Set-Content -Encoding utf8` 会二次转码，把原本正确的 UTF-8 写坏。
- **正确做法**：
  - 改前端源码**一律用 `edit` / `write` 工具**，不用 PowerShell 重写文件。
  - 万不得已用 PowerShell 时：`[IO.File]::ReadAllText($abs, [Text.UTF8Encoding]::new($false))` + `[IO.File]::WriteAllText($abs, $text, [Text.UTF8Encoding]::new($false))`。
- **自检**：改完立刻 `node --check <file>`，并 grep 一次中文关键字是否还在。

### 2. 相对路径解析到进程 CWD，不是脚本目录
- **现象**：`[IO.File]::ReadAllText("public/index.html")` 报找不到文件。
- **正确做法**：**永远用绝对路径**。

### 3. PS 5.1 不支持 `??`、管道里 `&&`
- **现象**：`ParserError: 表达式或语句中包含意外的标记“??”`。
- **正确做法**：用 `if ($x) { ... } else { ... }`；`gh api ... --jq '.a + " " + (.b // "ok")'` 里的 `//` 属于 jq，不是 PS。

### 4. `node -e "..."` 里的引号/`${}`/`||` 会被 PowerShell 解析
- **现象**：`Expression expected`、`SyntaxError: Unexpected end of input`，或 `||` 被当成管道。
- **正确做法**：把补丁写成 `.mjs` 文件（用 `write` 工具创建）再 `node xxx.mjs` 执行；不要在 `node -e` 里塞复杂字符串。

---

## 二、缓存（害用户反复说"没生效"）

### 5. 用固定版本号做缓存击穿 = 永久缓存
- **现象**：连续三次改了 `community.js`，用户刷新都说"没有变化"。
- **根因**：`import('./community.js?v=' + (window.__LH_BUILD || '1'))`，`__LH_BUILD` 从未赋值 → URL 恒为 `?v=1` → 浏览器永久用旧文件。
- **正确做法**：
  - 用**构建时生成的哈希/时间戳**做版本号；
  - 或开发期直接 `Date.now()`；
  - 子模块 import 也要带版本（`./supabase-lite.js?v=N`），否则父模块更新了、子模块还是旧的，报 `doesn't provide an export named`。
- **自检**：`curl` 线上文件，grep 新增的函数名/关键字是否真的在里面。

### 6. 资源指纹只算数据，不算代码
- **现象**：改了 `app.js`，但 HTML 里还是 `app.js?v=2026-11-26-...-2j1j`，URL 没变 → 用户拿旧代码。
- **正确做法**：指纹 = **所有前端文件内容哈希 + 构建时间**，任一文件变化都要变。
- **自检**：改动前后对比 HTML 里的 `?v=` 是否变化。

### 7. 判断"是否已生效"不能靠肉眼看仓库
- **正确做法**：每轮部署后 `curl` 线上文件，grep 关键字 + 比对 `Content-Length` + `node --check`。

---

## 三、部署与仓库

### 8. 没跑语法检查就推送
- **现象**：把编码损坏的 `community.js` 推上线，全站社区报错。
- **正确做法**：**推送前必须** `node --check` 全部改动的 JS；失败就停止，绝不 commit。
- **自检**：部署脚本里加 `if ($LASTEXITCODE -ne 0) { exit 1 }`。

### 9. 大文件被截断却以为坏了
- **现象**：`games.json` 报 `Unexpected end of JSON input`，实际是**我下载被网络截断**（1.59MB / 6.37MB）。
- **正确做法**：用 `curl -I` 看 `Content-Length` 对比仓库 `git` size 与本地文件大小，三方一致才算完整。

### 10. 拷贝 + merge 冲突把数据文件写坏
- **现象**：`data/games.json` 变成 6.02MB 的截断文件，全站随机/详情接口全挂（`LOCAL_ENGINE_FAILED`）。
- **正确做法**：部署顺序固定为 `git pull --rebase` → 构建 → 拷贝 → 提交 → 推送；数据文件冲突用 `git checkout --theirs data/*.json`；拷贝后立刻 `JSON.parse` 校验。

### 11. GitHub Pages 项目页不能用根绝对路径
- **现象**：`<script src="/config.js">` → 404（解析到 `用户名.github.io/config.js`），配置没加载，登录按钮显示"未配置"。
- **正确做法**：项目页一律**相对路径** `config.js`。

### 12. "推送成功"不代表线上生效
- **正确做法**：等 40–60 秒（Pages 构建）后再 `curl` 验证；Pages 偶发 404 时先怀疑网络/CDN，再用 `?q=随机` 重试。

---

## 四、Supabase / 后端

### 13. RLS 策略缺失导致"静默失败"
- **现象**：删帖没按钮、补 UID 不生效、发帖失败，但前端只显示通用错误。
- **根因**：`posts` 表缺 `update`/`delete` 策略，或 `author_email` 为空对不上 `auth.jwt()->>'email'`。
- **正确做法**：每加一个写操作，同步补齐 insert/update/delete 三条策略，并把 `auth.jwt() ->> 'email'` 作为归属判据。
- **自检**：`select policyname, cmd from pg_policies where tablename='posts';`

### 14. 建表后 PostgREST 有 schema 缓存
- **现象**：SQL 执行成功，但 API 仍报 `Could not find the table`。
- **正确做法**：等 1 分钟，或执行 `notify pgrst, 'reload schema';`

### 15. 免费版不能改邮件模板
- **现象**：想在验证码邮件里加 `{{ .Token }}`，编辑器只读。
- **根因**：Supabase 免费版要求配置 **自定义 SMTP** 才能编辑模板。
- **正确做法**：要么配 SMTP（Gmail 500 封/天、Brevo 300/天、SES 6.2 万/月），要么走"邮件链接 + 密码登录 + 配对码中转"的组合。

### 16. JWT 1 小时过期会裸报 `JWT expired`
- **正确做法**：`rest()` 里统一拦截 401 → 用 `refresh_token` 换新 token 并重试一次 → 仍失败才提示"重新登录"，并把本地会话清掉。

### 17. 邮箱魔法链接"只在手机上登录"
- **根因**：链接里的 token 属于打开它的那台设备；电脑发起、手机点开 → 只有手机登录。
- **正确做法**：并发三条路 —— ① 密码登录；② 配对码中转（6 位码 + 32 位 secret + AES-GCM）；③ 复制登录链接到电脑。

---

## 五、前端架构

### 18. 把"数据就绪"和"界面可用"绑死
- **现象**：语料 6MB 没下完时，登录按钮点了没反应，全站像挂了。
- **正确做法**：HTML 内联一段独立脚本绑定关键按钮（登录），不依赖主程序初始化；数据加载只影响内容区，并在顶部显示进度。

### 19. `display:grid/flex` 覆盖 `[hidden]`
- **现象**：弹窗遮罩永远盖着页面，点哪儿都没反应（小程序 `.sheet` 那次）。
- **正确做法**：全局加 `[hidden], .hidden { display: none !important; }`

### 20. 入口藏太深 = 用户找不到
- **现象**：删帖按钮放进了详情页，用户一直说"不能删帖"。
- **正确做法**：凡是"用户明确要求过"的操作，主视图就要有入口或明显提示；改了位置要主动说明。

---

## 六、沟通与交付纪律

### 21. 不许用"应该好了"代替验证
- 每次报告"完成"前，必须给出：`node --check` 结果、线上 `curl` grep 结果、或截图。

### 22. 前端片段别扔给用户在 SQL Editor 里跑
- **现象**：用户把 JS 代码粘进 Supabase SQL Editor，报 `syntax error at or near "const"`。
- **正确做法**：给用户的永远是**可执行的 SQL**；讲解代码时明确标注"这是说明，不用执行"。

### 23. 一个人踩过的坑要写下来
- 就是本文件。每次新坑 → 追加 → 提交。

---

### 24. Supabase 免费项目 7 天不活跃会被自动暂停
- **现象**：`xxxx.supabase.co` 域名 DNS 解析失败（NXDOMAIN，公共 DNS 8.8.8.8 / 223.5.5.5 / 1.1.1.1 都查不到），curl 返回 `HTTP 000 Could not resolve host`。网页端所有登录/社区/好友功能全部不可用。
- **根因**：Supabase 免费项目 7 天无访问会自动暂停（paused/inactive），暂停后域名解析会被撤掉，看起来像"项目没了"。
- **正确做法**：
  - 先用 Supabase Management API 查状态：`GET https://api.supabase.com/v1/projects`（Bearer 个人 access token）→ 看 `status` 是否为 `INACTIVE`
  - 暂停的项目不要重建，直接恢复：`POST https://api.supabase.com/v1/projects/{ref}/restore`，数据都在，URL/密钥不变
  - 恢复需要 2–5 分钟（状态 `COMING_UP` → `RESTORING` → `ACTIVE_HEALTHY`），要轮询
  - 恢复后 PostgREST 的 schema cache 可能短暂返回 `PGRST205` 404，等几十秒或执行 `notify pgrst, 'reload schema'`
  - **根本预防**：在 GitHub Actions 里每天对 Supabase REST 发一次查询保活（已加在 `.github/workflows/update.yml` 的 `Supabase 保活` 步骤）
- **自检**：`node` 用 fetch 打一张表，确认返回 200；不要只用 curl（PowerShell 下 curl 的参数问题容易误判）。

---

## 七、资料（profiles）与账号面板

### 24. `profile()` 少返回一个字段，界面就“永远保存不上”
- **现象**：简介填好点保存，弹 toast「资料已保存」，再打开「我的账号」文本框又空了。
- **根因**：`profile()` 只返回 `id/name/avatar/img/color`，**没返回 `bio`**。账号面板是 `DRAFT = {...profile()}` 渲染的，`DRAFT.bio` 恒为 `undefined` → `textarea` 每次都被刷成空。
- **正确做法**：`profile()` 是本地资料的**唯一读口**，新增字段必须同步加进去（`bio: p.bio || ''`）；`apiGetProfile()` 的 `select=` 也要带上，否则 `syncProfile()` 的远端合并同样拿不到。
- **自检**：`localStorage.setItem('lh.profile', '{"bio":"x"}')` → 调 `profile().bio` 应返回 `"x"`。

### 25. `.catch(() => {})` 把云端写入失败全吞了
- **现象**：本地看着存上了，换设备/看别人的主页还是旧资料，控制台干净得像成功了。
- **根因**：`apiUpsertProfile(draft).catch(() => {})` —— 写失败（RLS 缺 UPDATE 策略、401、列不存在）一律静默。
- **正确做法**：
  - 保存按钮 `await` 云端写入，成功才关面板；失败就把原始错误翻译成人话显示在面板里（`saveErrText()`）。
  - 写资料用 **PATCH 先更新**（`?user_email=eq.xxx` + `Prefer: return=representation`），返回空数组再走上游 upsert 建行；只靠 `ON CONFLICT` 会同时踩 INSERT 策略和中文列名两个坑。
  - `profiles` 表必须有 `profiles_update` 策略，SQL 在 `db/profiles.sql`。
- **自检**：登录后点保存，Network 里 PATCH `/rest/v1/profiles` 应返回 200 + 一行 JSON，而不是 `[]`。

### 26. 折叠面板的状态要存在模块里，不能存在 DOM 上
- **现象**：选完头像 → 裁剪弹窗确认 → 面板重开，刚展开的那一栏又收起来了。
- **根因**：`openAvatarEditor()` 的 onDone 会重新 `openLogin()` 整块重渲染 DOM，任何挂在元素上的 class 都丢了。
- **正确做法**：展开状态、未保存标记（`ACC` / `DIRTY`）放模块级变量，渲染时读回来；头像 dataURL 就地改 `draft.img`，不要新建对象（否则闭包里的 `draft` 变旧引用）。

### 27. 补丁脚本"截断到某个标记再从零追加"会删掉别人后加的整段 CSS
- **现象**：聊天窗口突然变回无样式：气泡没边框、图片按原始尺寸铺满全屏、输入框堆在消息下面。
- **根因**：`patch-friends-tabs.mjs` 用了 `c = c.slice(0, c.indexOf('/* 好友面板（三板块固定高度） */'))` 再 `c += 新好友样式`。而聊天样式和灯箱样式是 20 分钟前**追加在文件末尾**的，正好落在被截断的区间里 → 整段被删，`community.js` 却还是新版的，于是 DOM 有了、样式没了。
- **正确做法**：
  - CSS **只 append，不 slice 到文件尾**；
  - 真要替换某一段，用 `c.slice(0, start) + NEW + c.slice(end)`，且 `end` 必须取**下一段的起始标记**，不能取文件末尾；
  - 相关样式集中在 `style.css` 末尾「好友 + 私聊」那一节，改动只许在该节内部编辑。
- **自检**：每次改完 CSS 立刻 grep 关键类名是否还在：
  `Select-String -Path public\style.css -Pattern 'chat-compose|msg-pics|lightbox|fr-list-grid'`

---

## 八、私聊 / 我的信息

### 28. 异步资料 + "条数没变就不重绘" = 对方头像永远是默认 🎮
- **现象**：聊天顶栏是对方头像，但每条消息旁边都是默认的 🎮 方块。
- **根因**：`openChat()` 同时发起 `paintPresence()`（拉 profiles，慢）和 `load()`（拉 messages，快）。消息先渲染时 `peerProf` 还是 `null`，只能画默认头像；等资料回来，`load()` 里又有一句 `if (rows.length === lastCount) return;`，消息条数没变 → 直接 return，头像再也不会补上。
- **正确做法**：`load(force)` 支持强制重排；`paintPresence()` 里对比 `avatar|name` 签名，一变就 `load(true)`。
- **自检**：进私聊看历史消息左侧头像，不该是 🎮 / 空方块，除非对方真的没设头像。

### 29. app.js 和 community.js 不要互相 import
- **现象**：想在「我的信息」里点收藏卡打开游戏详情，但 `openDetail()` 在 app.js 里，两个模块都在顶层跑副作用（boot、事件绑定），互相 import 会二次执行。
- **正确做法**：靠 `window` + `CustomEvent` 单向通信：
  - app.js 暴露 `window.LH_FAV = { ids, has, toggle, onChange }`（收藏存 `localStorage['lighthouse.favs.v1']`，只存 id 数组）；
  - community.js 发 `new CustomEvent('lh:openGame', { detail: { id } })` / `'lh:gotoCommunity'`，app.js 监听后自己 `openDetail()` / `switchView()`。
- **自检**：从「我的信息」点收藏卡应打开游戏详情弹窗；点帖子应跳到「社区」并打开该帖详情。

### 30. 本地 dev server 会改写 data/corpus.json，构建前必须先还原
- **现象**：打包突然报「9815 款游戏 · 2.68 MB」（一直是 11777 款 · 6.08 MB），照这么推上线等于砍掉 2000 款。
- **根因**：本地跑 `node server/index.mjs` 时访问 `/api/game/<不认识的 id>`，服务端会 `enrichAppIds()` 回填并**重写 `data/corpus.json` + `data/build-state.json`**；改写出来的语料是"当前快照"的规模，比已发布的语料小。
- **正确做法**：
  - 构建前先 `git status data`，看到 `M data/corpus.json` 就 `git checkout -- data/corpus.json data/build-state.json`；
  - 构建后核对款数与 `dist/data/games.json` 的字节数（正常 `11777 款 / 6375364 bytes`）；
  - 推送前和站点仓库里的 `games.json` 做一次 `Get-FileHash` 对比，一致才推。
- **自检**：`node scripts/build-static.mjs` 输出里必须是「11777 款游戏 · 428 标签 · 6.08 MB」。

### 31. 站点仓库的 games.json 有两条写入路径，别互相覆盖
- **两条路**：① 本地 `build-static.mjs` 由 `data/corpus.json` 生成；② GitHub Action 的 `tools/sync.mjs` 直接在站点仓库里增量追加。
- **风险**：本地构建出的 `dist/data/games.json` 若比 Action 抓到的少，`Copy-Item dist\* 站点仓库` 会把 Action 的增量盖掉。
- **正确做法**：部署前 `Get-FileHash` 比对两边 `data/games.json`；不一致时以**款数更多**的那份为准，或干脆不覆盖 `data/`（只拷 app.js / community.js / style.css / index.html）。
- **自检**：`git show --stat HEAD` 里 `data/games.json` 不该出现在"本次改动"里，除非确认要更新它。

### 32. 新 UI 一律先在 390px 宽度下看一遍（硬规矩）
- **背景**：站上大部分布局是给桌面写的，按钮一加大、行一加长，手机上就挤压/溢出。
- **做法**：
  - 新组件写完先截 390px 的图（`preview/_xxx-frame.html` 里塞 390px iframe，再用 Edge headless 截图）；
  - 按钮 `white-space: nowrap`，窄屏缩字号/内边距；长文案在窄屏换短文案或隐藏副标题；
  - 网格写 `repeat(auto-fit|auto-fill, minmax(140px, 1fr))`，别写死列数；
  - 弹窗宽度一律 `min(900px, 92vw)` 这种双重约束，永远别吃满屏；
  - 详情页/卡片里的操作按钮放在**容器内部**（`margin-left:auto` 顶到右边），不要用绝对定位往卡片外飘。
- **自检**：390px 截图里横向不出现滚动条、按钮不出卡片边框。

### 33. 排版先问三个问题：**对齐 / 等宽 / 会不会挤**
- **现象**：顶栏三个主入口原本挂在右侧按钮群左边，`margin-left:auto` 一推，视觉上偏右、大小也不一；社区帖子标题和正文重量一样，读起来糊成一团。
- **根因**：只想着"元素放哪儿不重叠"，没想"这组东西作为一个视觉单元是否居中、比例是否一致"。
- **正确做法**（每次加/改 UI 都过一遍）：
  1. **对齐**：成组的入口用绝对定位 `left:50%; transform:translate(-50%,-50%)` 居中，别靠 `margin:auto`（会被另一侧更重的元素拽偏）；居中的组要有 `@media` 回退到流式布局。
  2. **等宽**：同一组按钮给 `min-width` + `text-align:center`，字数不同也看起来一样大。
  3. **层级**：标题 / 正文 / 辅助信息用字号 + 颜色 + 分割线区分三层以上，不要靠"加粗"硬撑。
  4. **会不会挤**：写之前先想 390px 下这几个东西还放得下吗；放不下就换行 / 改短文案 / 收进折叠。
- **自检**：截一张桌面 + 一张 390px，问自己"这组东西看着是不是一个整体、有没有谁比旁边大一圈"。

### 34. 任何"别人对你做的事"都要写进通知表（硬规矩）
- **背景**：评论、点赞、好友申请早就有通知，但主页留言、主页点赞这些新互动一开始漏了，用户根本不知道自己被互动过。
- **正确做法**：每加一个交互动作（留言 / 点赞 / 关注 / 回复 / 接受好友 / 拉黑后留言被删…），在写入成功后同步 `rest('/rest/v1/notifications', { method:'POST', body:[{ user_email: 收件人, kind, post_title, from_name, body }] })`。
  - `kind` 统一走 `community.js` 里的 `NOTIF_KINDS` 表：`reply / like / comment / wall / plike / friend`，新类型先在表里加「图标 + 文案」，通知面板会自动认得。
  - 自己给自己操作**不推**（`pushNotif` 内部已拦）。
  - 推送失败一律 `.catch(() => {})`，别让通知把主流程带崩。
- **自检**：用 A 账号给 B 留言 / 点赞主页，切 B 账号点头像旁的邮件图标，两条通知都要在，且点开有对应文案。

### 35. 建表必须同时 `enable row level security` + 建策略，否则 Supabase 报 CRITICAL
- **现象**：Supabase Advisors 里 `profile_likes` / `blocks` / `profile_photos` 三条 **RLS Disabled in Public（CRITICAL）**——任何拿到 anon key 的人都能读写删这些表。
- **根因**：执行 SQL 时只跑了 `create table ...`，后面的 `alter table ... enable row level security` 和 `create policy` 没跟着跑（或者被截断）。
- **正确做法**：
  - **建表 SQL 和 RLS 必须写在同一个脚本里**，`create` 后紧跟 `enable row level security` + 三条策略（select / insert / delete 或 update）；
  - 每张新表都过一遍 `db/fix-rls.sql` 那种「drop policy if exists → create policy」的幂等写法；
  - 跑完用文件末尾那条 `pg_class.relrowsecurity` 自检查询确认 `rls_enabled = true` 且 `policy_count ≥ 1`。
- **自检**：Supabase → Advisors 里这张表不该再出现 "RLS Disabled in Public"。

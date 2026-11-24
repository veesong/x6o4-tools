# x6o4 CLI Reference · 命令行说明

[English Doc](#english-doc) ｜ [Chinese Doc 中文](#chinese-doc) — the two sections carry the same content; ｜ 两节内容一致。

---

# English Doc

`x6o4` is the small tool this repository provides. Normally your AI assistant runs it for you; you can also use it yourself in a terminal. Install: `npm install -g x6o4-tools` (needs Node.js 18 or newer); after installing, just type `x6o4`.

**Terminal output language**: every command's prompts and errors exist in two sets, Chinese and English, chosen by "`--lang` flag > config `ui.language` > system locale" — a Chinese system gets Chinese, any other system gets English. `x6o4 login` also asks you once, bilingually, on first login; `x6o4 config language zh|en|auto` shows or changes it at any time. `--lang` works on **any** command (it only switches that run's terminal language); on build-epub / send-kindle / export-md it also decides the language of the generated output (see each command below).

## Where it connects and where things are stored

It always connects to the official RSS Cloud service `https://rss-cloud.x6o4.com`; no configuration needed.

Your credentials and personal settings are stored on **your own computer**, in the `.x6o4-tools` folder of your user directory:

| File | What it is | Edit by hand? |
|---|---|---|
| `config.json` | your configuration | yes (see the table below) |
| `export-state.json` | the tool's own record of "which articles are already in your notes" | no |
| `skip-state.json` | the tool's own record of "which articles stay out of screening for 30 days" | no |
| `sync-state.json` | the tool's own record of "how far incremental unread fetching has progressed" (separate progress per category/feed) | no |

## Configuration file (config.json) fields

| Field | Purpose | Default |
|---|---|---|
| `base_url` | service address | the official address (normally leave it alone) |
| `token` | long-lived token obtained at login | empty (written automatically by `login`) |
| `kindle_email` | your Kindle receive address | empty |
| `mail_transport` | how mail is sent: `smtp` or `agently` | `smtp` |
| `smtp` | sender mailbox: `preset` / `host` / `port` / `secure` / `user` / `pass` (only needed with `smtp`) | empty |
| `mail` | per-email total attachment size cap `max_attachment_mb` (unread pushes pack the e-book up to this cap) | `45` |
| `obsidian` | notes vault: `vault_dir` (required), `subdir`, `assets_subdir`, `download_images` | `RSS`, `RSS/assets`, `true` |
| `epub` | e-book generation: `image_max_width` / `image_jpeg_quality` / `image_grayscale` / `max_total_mb` / `max_articles_per_book` / `language` (language of the book's fixed texts and title, `zh` or `en`; empty = follow system locale) | `1200` / `70` / `true` / `20` / `50` / empty |
| `unread` | per-run article target and cap `max_articles_per_run` (keeps fetching until the target is met) | `30` |
| `ui` | interface language `language` (language of terminal prompts and errors, `zh` or `en`; empty = follow system locale). Independent of `epub.language`: this one governs the terminal conversation, that one governs the produced book and email | empty |

`smtp.preset` accepts `qq` / `163` / `gmail` / `outlook` / `icloud`: once chosen, the server settings are filled in automatically; you only add `user` (the mailbox account) and `pass` (an **app password**, not the login password; how to get one is in the README).

When `mail_transport` is `agently`, sending goes through agent mail (Tencent's separate agent-mailbox product, not QQ Mail) via its official command-line tool [agently-cli](https://agent.qq.com/doc/cli-setup.md) (first `npm install -g @tencent-qqmail/agently-cli`, then run `agently-cli auth login` once in a terminal for browser authorization); none of the `smtp` fields or an app password is needed. This mailbox has only 1GB of total space, so after each successful send the tool finds that message in the "Sent" folder and permanently deletes it — only the copy in "Sent" is deleted, the recipient still receives the mail; if deletion fails, the push still counts as sent, with one extra reminder line in the result.

## Subcommands

### `x6o4 login [--name NAME] [--scope read|readwrite]`

Type your RSS Cloud email and password in the terminal (the password is not echoed); a long-lived token is obtained and saved. If no interface language is configured, the first step asks once, bilingually, which language to use (`1. 中文  2. English`; Enter = follow the system; the choice is saved to `ui.language` and never asked again). The default is a **read-write** token — marking articles as read after a Kindle push needs write permission; if you only plan to use "starred articles to notes", add `--scope read`. When your token count reaches its limit, it lists your existing tokens and asks which one to revoke.

### `x6o4 logout`

Log out: revokes the long-lived token saved on this machine (invalid on the server immediately) and clears the local copy. The token is located by comparing the 12-character display prefix from the server's token list against the local token's prefix. Tokens on other computers are unaffected; to revoke everything, use `x6o4 tokens list` / `tokens revoke <n>` one by one, or change your RSS Cloud password (revokes every token immediately). If the local token is already invalid on the server, the local copy is simply cleared without an error.

### `x6o4 status`

Shows your account, subscription status, unread count, starred count, and token prefix (prefix only, never the full token).

### `x6o4 tokens list` / `x6o4 tokens revoke <n>`

List and revoke your long-lived tokens. After a revoke, that computer needs `login` again.

### `x6o4 feeds`

Lists your feeds and each feed's unread count. The number at the start of each line is the **feed id** (used by `entries --feed-id`, `feeds config --id`); the number inside the category brackets `[#id name]` is the **category id** (used by `entries --category-id`). A trailing `[fulltext]` or `[hotlink]` marks feeds with reading settings configured.

### `x6o4 feeds config --id N --full true|false --referer true|false [--referer-url URL]`

Saves one feed's reading settings to the server (shared with the phone app and the web management page):

- `--full`: fetch the original page. On = when a feed only provides a summary, automatically open the article page and take the full text; off = don't.
- `--referer`: defeat image hotlink protection. On = send the referring page when downloading images (protected image hosts only serve images then).
- `--referer-url`: the referring URL to send; normally leave it empty (derived from the article's site).

Needs a **read-write** token (the `login` default). Find ids with `x6o4 feeds`.

### `x6o4 entries [options]`

Fetches the article list. Common options:

| Option | Purpose |
|---|---|
| `--status unread` or `read` | only unread / only read |
| `--starred` | only starred |
| `--feed-id N` / `--category-id N` | only one feed / one category |
| `--limit N` (page size, max 100) / `--offset N` | paging. Note `--limit` caps a single page, not the total; to gather N candidates in one go, use `--fill N` |
| `--min-reading-time N` | keep only articles whose reading time is at least N minutes |
| `--fill N` | keeps turning pages (100 per page) until N candidates survive the filters, then stops — long articles at the back are still reached when the unread pool is clogged with short ones. Processing ends at the last candidate: same-page data after it is neither written to the file nor does it advance the cursor, so the next run fetches it again; entries excluded by the filters are passed over as the cursor advances (treated as processed) |
| `--sync` | incremental fetch: only articles with an id greater than the local cursor (ascending by id, i.e. arrival order old to new); after `--out` writes successfully, the cursor advances automatically. The same mechanism as the reading app's incremental sync; cannot be combined with `--order`/`--direction`. With a `--category-id`/`--feed-id` filter, only that filter's own cursor advances (continuing from the larger of the global cursor and its own) — the global cursor stays put, so a later full unread fetch misses nothing in other categories. When the filter's cursor is below the global one, the output gains one notice line (with `--print`, a top-level `pool_bound_warning` field): unread at or below the global cursor is not in this candidate pool, because unfiltered fetches already processed it; to screen those again you need `sync reset` (below) |
| `--excerpt N` | also include each article's summary (default 160 characters) |
| `--out FILE` | write the full data to a file (**the article text is only in the file**, never on screen) |
| `--print` | print metadata and summaries to the screen (not the text). Entry fields match the `--out` file, where `feed` is an object (with `id` and `title`); with `--fill` the top level also carries `exhausted` (`true` = the unread pool is drained, nothing more to fetch) |
| `--no-skip-state` | don't filter by the skip list (filtered by default) |

Without `--print`, a one-line summary is printed; what the numbers mean: "N in total" is the server-side count under the current conditions (status, filters, past the cursor) — with a filter whose cursor is below the global one, this excludes the backlog before the global cursor; "fetched X this run" is the number of entries written to the file and counted for cursor advance (with `--fill`, up to the last candidate); "Y excluded by skip list" is how many of this run's fetches the skip list removed; "unread pool exhausted" corresponds to `exhausted: true` in `--print` output.

### `x6o4 build-epub --ids id1,id2 --from a.json[,b.json] [--max-mail-mb N] [--title TITLE] [--out FILE] [--lang zh|en]`

Builds an epub e-book from the given articles; the article text comes from files written by `entries`; `--from` accepts several files comma-separated or repeated (`--from a.json --from b.json`, the two are equivalent). In Git Bash a single path argument is auto-converted to a Windows path, but a comma-separated whole string is not — with multiple files, prefer the repeated form. Without `--out` and `--title`, the file name and the in-book title both become "RSS Digest-DATE-FIRST TITLE and N more" (Chinese: 「RSS 阅读-日期-首篇标题 等N篇」; the date is today; the first title is capped at 24 characters for Chinese, 48 for English, truncated with an ellipsis beyond that; with a single article there is no count suffix; with multiple volumes each gets a suffix (1)(2), Chinese （一）（二）. Regenerating the same batch yields the same file name and simply overwrites; different batches on the same day start with different first titles, so name collisions are rare; the Kindle library shows the file name while most readers show the in-book title, and the two stay consistent). The epub is written to **the directory the command was run in** (the current working directory), not a temp directory; `--out` is a file-name prefix, not a "different directory" switch (a value containing a directory is honored, but the directory must already exist). On each volume's completion line, after "→" comes that volume's full path — copy it verbatim when sending.

`--lang zh|en` sets the language of the **fixed texts inside the book**: the header "Source: / Author: / Published:", the footer "Original:", "Bookmark or read later", the contents-page title, the count suffix in the book title, the placeholder text when an image cannot be fetched, and the book's language declaration (readers use it to pick dictionaries and typography) all follow the chosen language; a Chinese book uses 「来源：/作者：/发布：」「原文链接：」「添加到收藏或稍后阅读」「目录」 etc. Without the flag, config `epub.language` decides; if that is empty too, the system locale decides (Chinese system → Chinese book, anything else → English book). `send-kindle` and `export-md` use the same decision chain.

`--max-mail-mb N` is the **per-email total attachment cap** (without it, config `mail.max_attachment_mb`; pass 0 = no limit): while generating, articles are packed oldest first under a conservative size estimate, stopping before the next one would overflow (the cut is at article boundaries — every article stays whole). The completion line is then followed by the list of entries left out for size — they stay unread, and together with `sync set` (below) the next fetch picks them up again. Whether or not truncation happened, the last line is "Last included entry id", for rewinding the cursor. Each volume's completion line also shows the file size and the entry ids inside.

Two kinds of problems are handled automatically while building (no flags needed): **feeds that only publish summaries** are fetched from the original page (per the feed's reading setting; without one, only when the text is very short); **hotlink-protected images** are downloaded with the referring page and a real browser identity, switching strategy and retrying when refused. A statistics line follows the completion line (e.g. `Full text: 2 via feed setting / 3 via heuristic / 1 kept original`); when nothing needs fetching, it still prints `Full text: nothing to fetch (content already complete)`.

Every article ends with an "Original" link; when built with a read-write token there is also a **"Bookmark or read later"** link — it opens a page on the RSS Cloud gateway (it shows whether this article is starred; tap Save to finish; already-starred articles show the state directly), for keeping an article mid-read on an e-reader. If you have connected Instapaper in the RSS Cloud console, the same page also lets you add the article to read later (and, once it has been added, archive or delete it from there). The link is signed by the gateway, valid for that single article for 90 days, and contains none of your personal tokens; with a read-only token the tool notes that the bookmark / read later links were not added and still builds the book.

### `x6o4 send-kindle --file file1[,file2...] [--subject SUBJECT] [--lang zh|en]`

Sends the e-book(s) to your Kindle address. Multiple volumes are merged into one email; near the size cap they are packed into a zip (Amazon unpacks it automatically). Multiple volumes can also be passed repeatedly (`--file vol1 --file vol2`; in Git Bash a comma-separated path list is not auto-converted, the repeated form is safer). `--file` takes literal file paths — copy the full path after the "→" on the build-epub completion line verbatim; this tool does not expand wildcards (`*`), and in Windows terminals wildcards containing Chinese characters can fail to match due to encoding, so prefer full paths. Config `mail_transport` decides SMTP or agently-cli; with the agently transport the send timeout adapts to the attachment size (120 seconds base, plus 30 seconds per MB, 15 minutes max), and an abnormal exit is not immediately a failure: the tool first checks the agent mailbox's "Sent" list — if the message is verified as actually sent, it is treated as success and the copy is cleaned up as usual (one extra reminder line in the result); only a confirmed non-send is reported as failure. After a successful agently send, the "Sent" copy is permanently deleted automatically (see the config notes above). The email subject defaults to the first file's name (language follows the book title); `--lang` only affects the **email body** and the subject suffix when the mail splits into several, with the same decision chain as `build-epub`.

### `x6o4 mark-read --ids id1,id2`

Marks the given articles as read (at most 500 per run).

### `x6o4 export-md --from entries.json [--since DATE] [--lang zh|en]`

Converts articles to Markdown files in your notes vault. Already-imported articles are skipped automatically; re-running is safe. Like the e-book path, it handles summary feeds (fetches the full text) and hotlink-protected images (graded download) automatically, with a statistics line after the completion line. `--lang` only affects the **placeholder text when an image cannot be fetched** (frontmatter field names are English regardless); the decision chain is the same as `build-epub`.

### `x6o4 skip add --ids ...` / `skip list` / `skip clear`

Maintains the "skip list": listed articles stay out of unread screening for 30 days. (After the unread skill moved to the `--sync` incremental cursor, the normal flow no longer writes skip records; this command remains for manually suppressing individual articles — e.g. a few feeds' low-quality items reappearing after a cursor rewind.)

### `x6o4 sync status` / `sync set <id>` / `sync reset` (optionally `--category-id N` or `--feed-id N`)

Show / position / zero the incremental-fetch cursor. After `reset`, the next `--sync` starts again from the oldest unread — an accidental reset loses no data, it only refetches everything; resetting cannot be undone, so the output lists the cleared values, and `set` can restore them. `set <id>` positions the cursor at the given entry: unread above it will be fetched again. After a successful e-book build, the unread-push flow uses it automatically to rewind to the "last included entry" — articles beyond the quota, beyond the size cap, or never reached by evaluation all sit after the last included entry, so none is missed and all get another chance; articles filtered out during evaluation that sit before the last included entry are passed over for good (the expected incremental behavior).

Cursors have two layers: unfiltered fetches advance the **global cursor**; a `--sync` fetch with `--category-id`/`--feed-id` advances **only that filter's own cursor**, starting from the larger of the two. That way, after incremental fetching by category, the next full unread fetch continues from the global cursor and misses nothing in other categories; conversely, articles below the global cursor never re-enter a filtered fetch's candidate pool (unfiltered fetches already processed them), and when a filter's cursor is below the global one, `entries` prints a notice line. `sync set` without arguments acts on the global cursor; with `--category-id`/`--feed-id` it acts on that one filter's cursor only. `sync reset` without arguments clears the global cursor **and every filter cursor** (the output lists each original value); with `--category-id`/`--feed-id` it clears only that filter's cursor, but the start point is still bounded by the global cursor — entries before it cannot be screened out again that way; to screen them you must `reset` without arguments, then restore the global cursor and the other filter cursors with `set`.

### `x6o4 config path` / `config show` / `config check` / `config language [zh|en|auto]`

Shows the config file's location / key settings (per-run article target, attachment size cap, the interface and text-language decisions, mail transport, etc.; no tokens or passwords) / checks completeness / shows or changes the interface language.

`config language` without a value shows the current interface language and where it came from; `zh` or `en` is written to the config and takes effect from the next command (the confirmation line still displays in the previous language); `auto` clears the setting and restores system detection.

### `x6o4 skills install`

Installs the repository's three AI skills into the `.agents/skills` folder of your user directory (the location the various AI assistants agreed to scan together). Installation is by "link": the skill files actually live in the npm package, so `npm update -g x6o4-tools` updates the skill content automatically — no reinstall needed. A same-named folder that already exists and was not created by this tool's link is skipped, not overwritten.

## Common errors and what to do

Prompt texts exist in Chinese and English (decision rules under "Terminal output language" at the top); this table lists the English wording — the Chinese section's table lists the Chinese wording; the meanings are identical.

| Appears in the error | Meaning | Fix |
|---|---|---|
| Token invalid or revoked | your RSS Cloud password changed, or the account state changed | `x6o4 login` again |
| read-only and cannot write | the current token is read-only | `x6o4 login` again (read-write is the default) |
| Feed id not found | wrong `--id` | check ids with `x6o4 feeds` |
| entitlement missing (SUBSCRIPTION…) | the RSS Cloud subscription expired | continue after renewing |
| Too many requests | operations came too densely | wait a minute and retry |
| RSS upstream is temporarily unavailable | the service is busy | retry later |
| agently-cli command not found | the agently transport is selected but the tool is not installed | `npm install -g @tencent-qqmail/agently-cli` |
| Attachment not found | `send-kindle`'s `--file` path is wrong, no file at that location | resend with the full path after the build-epub completion line's "→"; the epub is written to the directory build-epub was run in |
| agently-cli is not logged in | installed but not authorized, or the authorization expired | run `agently-cli auth login` in a terminal |
| force-terminated (agently send) | large attachment, the upload outlasted the adaptive timeout | follow the note in the error: first check the mailbox's "Sent" folder for this message before resending — resending a message that actually went out delivers it twice |

---

# Chinese Doc

`x6o4` 是本仓库提供的小工具。平时由 AI 助手替你调用；你也可以自己在终端使用。安装：`npm install -g x6o4-tools`（需要 Node.js 18 或更高版本），装好后直接输入 `x6o4`。

**终端输出语言**：所有命令的终端提示与报错有中文、英文两套，按「`--lang` 参数 > 配置 `ui.language` > 系统区域设置」判定——中文系统出中文、英文系统出英文；`x6o4 login` 第一次登录时也会用双语提问让你选一次；`x6o4 config language zh|en|auto` 随时查看或修改。`--lang` 在**任何**命令上都生效（只影响本次运行的终端语言）；对 build-epub / send-kindle / export-md 三个命令它同时决定生成物的语言（见各命令说明）。

## 它连接哪里、东西存在哪里

固定连接 RSS Cloud 官方服务 `https://rss-cloud.x6o4.com`，不需要你配置。

你的凭证和个人设置保存在**你自己电脑**的用户目录下 `.x6o4-tools` 文件夹里：

| 文件 | 是什么 | 要手工改吗 |
|---|---|---|
| `config.json` | 你的配置 | 可以（见下表） |
| `export-state.json` | 工具自己记的「哪些文章已存进笔记」 | 不要 |
| `skip-state.json` | 工具自己记的「哪些文章 30 天内不再筛选」 | 不要 |
| `sync-state.json` | 工具自己记的「未读文章增量拉取到哪了」（含各分类/订阅源的单独进度） | 不要 |

## 配置文件（config.json）字段

| 字段 | 作用 | 默认值 |
|---|---|---|
| `base_url` | 服务地址 | 官方地址（一般不要改） |
| `token` | 登录得到的长期令牌 | 空（`login` 自动写入） |
| `kindle_email` | 你的 Kindle 接收邮箱 | 空 |
| `mail_transport` | 发信方式：`smtp` 或 `agently` | `smtp` |
| `smtp` | 发件邮箱：`preset` / `host` / `port` / `secure` / `user` / `pass`（仅 `smtp` 方式需要） | 空 |
| `mail` | 一封邮件附件总体积上限 `max_attachment_mb`（未读推送生成电子书时按它截断装篇） | `45` |
| `obsidian` | 笔记库：`vault_dir`（必填）、`subdir`、`assets_subdir`、`download_images` | `RSS`、`RSS/assets`、`true` |
| `epub` | 电子书生成参数：`image_max_width` / `image_jpeg_quality` / `image_grayscale` / `max_total_mb` / `max_articles_per_book` / `language`（书内固定文案与书名的语言，`zh` 或 `en`；留空 = 按系统环境自动判断） | `1200` / `70` / `true` / `20` / `50` / `空` |
| `unread` | 单次推送的凑篇目标兼上限 `max_articles_per_run`（不够就继续拉，凑满为止） | `30` |
| `ui` | 界面语言 `language`（终端提示与报错的语言，`zh` 或 `en`；留空 = 按系统环境自动判断）。与 `epub.language` 互不影响：这里管终端对话，那边管做出来的书和邮件 | `空` |

`smtp.preset` 可选 `qq` / `163` / `gmail` / `outlook` / `icloud`：选好后服务器参数自动填上，你只需再填 `user`（邮箱账号）和 `pass`（**授权码**，不是登录密码；获取方法见 README）。

`mail_transport` 填 `agently` 时改用 agent mail（腾讯的独立 Agent 邮箱产品，非 QQ 邮箱）的官方命令行工具 [agently-cli](https://agent.qq.com/doc/cli-setup.md) 发信（先 `npm install -g @tencent-qqmail/agently-cli`，再在终端运行 `agently-cli auth login` 完成一次浏览器授权），此时不需要填 `smtp` 的任何字段、也不需要授权码。这种方式的邮箱总空间只有 1GB，因此每封邮件发送成功后会自动在「已发送」文件夹里找到它并永久删除——删除的只是发件箱里的副本，不影响对方收到邮件；万一删除失败也不影响推送，只会在结果里多一行提醒。

## 子命令一览

### `x6o4 login [--name 名] [--scope read|readwrite]`

终端里输入 RSS Cloud 邮箱和密码（密码不回显），自动换取长期令牌并保存。配置里没有界面语言时，第一步先用双语提问让你选界面语言（`1. 中文  2. English`，回车 = 按系统自动判断；选定即存入 `ui.language`，之后再登录不再问）。默认创建**读写**令牌——推送到 Kindle 后要把文章标记已读，需要写权限；只打算用「收藏转笔记」的可以加 `--scope read`。你的令牌数量达到上限时，它会列出你现有的令牌让你选择吊销哪一个。

### `x6o4 logout`

退出登录：吊销本机保存的长期令牌（服务端立即失效），并清除本机保存。定位方式是服务端令牌列表返回的 12 位展示前缀与本机令牌前缀比对。其他电脑上的令牌不受影响；要吊销全部令牌，用 `x6o4 tokens list` / `tokens revoke <编号>` 逐个吊销，或修改 RSS Cloud 密码（会立即吊销全部令牌）。本机令牌在服务端已失效时直接清除本地保存，不报错。

### `x6o4 status`

显示账号、订阅状态、未读总数、收藏总数、令牌前缀（只显示前缀，不显示完整令牌）。

### `x6o4 tokens list` / `x6o4 tokens revoke <编号>`

查看与吊销你的长期令牌。吊销后，对应电脑需要重新 `login`。

### `x6o4 feeds`

列出你的订阅源和每个源的未读数。每行开头的数字是**订阅源编号**（`entries --feed-id`、`feeds config --id` 用它）；分类方括号 `[#编号 名称]` 里的数字是**分类编号**（`entries --category-id` 用它）。行尾的 `[全文]`、`[防盗链]` 表示该源设置了阅读配置。

### `x6o4 feeds config --id 编号 --full true|false --referer true|false [--referer-url 网址]`

保存某个订阅源的阅读设置到服务端（和手机 App、网页管理页共用同一份）：

- `--full`：拉取原文。开 = 订阅源只给摘要时自动打开原文网页取全文；关 = 不拉。
- `--referer`：解除图片防盗链。开 = 下载图片时带上来源网址（有防盗链的图床才能取到图）。
- `--referer-url`：防盗链来源网址，一般留空（自动按文章所在网站）。

需要**读写**令牌（`login` 默认创建的就是）。编号用 `x6o4 feeds` 查。

### `x6o4 entries [参数]`

拉取文章列表。常用参数：

| 参数 | 作用 |
|---|---|
| `--status unread` 或 `read` | 只看未读 / 已读 |
| `--starred` | 只看收藏 |
| `--feed-id N` / `--category-id N` | 只看某个订阅源 / 分类 |
| `--limit N`（单页条数，最多 100）/ `--offset N` | 分页。注意 `--limit` 只限制单页条数、不是总条数；要一次凑够 N 条候选，用 `--fill N` |
| `--min-reading-time N` | 只留阅读时长不少于 N 分钟的 |
| `--fill N` | 自动逐页翻取（每页 100 条），过滤后凑够 N 条候选即停——未读池前面堆着大量短文时也能取到后面的长文。处理范围截止到最后一条候选：候选之后的同页数据不写入文件、不推进游标，下次运行会重新取到；被筛选条件排除的条目随游标推进（视为已处理） |
| `--sync` | 增量拉取：只取编号比本机游标大的文章（按编号升序，即到达顺序从旧到新），`--out` 写入成功后游标自动推进。与阅读 App 的增量同步同一机制；不能与 `--order`/`--direction` 同用。配合 `--category-id`/`--feed-id` 筛选时，只推进该筛选自己的游标（从全局游标与它的较大者继续），全局游标不动——下次拉取全部未读不会因此漏掉其他分类的文章。该筛选的游标低于全局游标时，输出会多一行提示（`--print` 时是顶层 `pool_bound_warning` 字段）：编号不大于全局游标的未读不在本次候选池里，因为不带筛选的拉取已经处理过它们；要把它们重新筛出来需要 `sync reset`（见下） |
| `--excerpt N` | 同时给出每篇的摘要（默认 160 字） |
| `--out 文件` | 把完整数据写入文件（**正文只在文件里**，不会显示在屏幕上） |
| `--print` | 在屏幕上显示元数据和摘要（不显示正文）。条目字段与 `--out` 文件里的一致，其中 `feed` 是对象（含 `id` 与 `title`）；用了 `--fill` 时顶层还带 `exhausted`（`true` = 未读池已取尽，没有下一批可拉） |
| `--no-skip-state` | 不按「跳过记录」过滤（默认会过滤） |

不加 `--print` 时输出一行汇总，各个数字的含义：「共 N 条」是服务端按当前条件（状态、筛选、游标之后）统计的总数——带筛选且该筛选游标低于全局游标时，这个数不含全局游标之前的存量；「本次取 X 条」是写入文件并推进游标的条目数（`--fill` 时截止到最后一条候选）；「跳过记录排除 Y 条」是本次取出的条目中因跳过记录被剔除的条数；「未读池已取尽」对应 `--print` 输出里的 `exhausted: true`。

### `x6o4 build-epub --ids 编号1,编号2 --from a.json[,b.json] [--max-mail-mb N] [--title 书名] [--out 文件] [--lang zh|en]`

把指定文章做成 epub 电子书，正文取自 `entries` 命令写出的文件；`--from` 可以逗号分隔多个文件，也可以重复传入（`--from a.json --from b.json`，两者等价）。在 Git Bash 终端里，单个路径参数会被自动转换成 Windows 路径，但是逗号分隔的整串不在转换范围内——多文件时建议用重复传参的写法。不指定 `--out` 与 `--title` 时，文件名与书内书名自动统一为「RSS 阅读-日期-首篇标题 等N篇」（英文为「RSS Digest-日期-首篇标题 and N more」，日期为当天；首篇标题最多保留 24 个字、英文 48 个字符，超出截断并加省略号；只有一篇时不加篇数后缀；多册时每册末尾追加（一）（二），英文为 (1)(2)。同一批文章重复生成会得到相同文件名并直接覆盖，同一天的不同批次首篇不同、不易重名；Kindle 书库显示文件名、多数阅读器显示内部书名，两边因此一致）。epub 文件生成在**运行命令时所在的目录**（当前工作目录），不在临时目录；`--out` 是文件名前缀而不是「换个目录」的开关（值里带目录时按该目录生成，目录必须已存在）。每册完成行「→」后面是那一册文件的完整路径，发送时原样复制它即可。

`--lang zh|en` 指定**书内固定文字**的语言：页眉的「来源：/作者：/发布：」「原文链接：」「添加到收藏或稍后阅读」、目录页标题、书名里的「等N篇」「（一）」、图片取不到时的占位文字，以及书的语言声明（阅读器据此选字典和排版）都会用对应语言；英文书为 `Source:`、`Author:`、`Published:`、`Original:`、`Bookmark or read later`、`Contents` 等。不传时按配置 `epub.language` 判断，配置也没填就按系统区域设置自动判断（中文系统给中文书，其他给英文书）。`send-kindle` 与 `export-md` 的 `--lang` 是同一套判定。

`--max-mail-mb N` 是**一封邮件附件总体积上限**（不传时读配置 `mail.max_attachment_mb`，传 0 = 不限制）：生成时按保守估算从旧到新装篇，下一篇会触顶就到此为止（篇边界截断，每篇都完整）。此时完成行之后会列出「因体积未入选」的篇目清单——它们保持未读，配合 `sync set`（见下）下次拉取还会取到。不管有没有截断，末尾都会输出「最后入选条目 id」，供回拨游标用。每册完成行还会给出文件大小与该册包含的条目编号。

制作时会自动处理两类问题（无需参数）：**只输出摘要的订阅源**自动打开原文网页取全文（按源的阅读配置；没配置时正文太短就取）；**有防盗链的图片**自动带来源网址、用真实浏览器标识下载，被拒时换策略重试。处理结果会在完成行后面输出一行统计（如「全文拉取：配置成功 2 篇 / 启发式成功 3 篇 / 失败保留原文 1 篇」）；没有需要拉取的也会输出一行「全文拉取：无需拉取（正文均已完整）」。

每篇文章末尾有「原文链接」；使用读写档令牌生成时还会多一行**「添加到收藏或稍后阅读」**——点开是 RSS Cloud 上的一个页面（显示是否收藏这篇文章，点「收藏」即完成；已收藏的文章会直接显示已收藏），适合在电纸书上读到一半想留下某篇时用。如果你已经在 RSS Cloud 控制台授权了 Instapaper，这个页面上还有「添加到稍后阅读」按钮，可以把文章放进 Instapaper 的稍后阅读列表；已添加的文章在这里可以直接归档或删除。链接由网关签发、只对那一篇文章有效（90 天内），不含你的个人令牌；只读档令牌生成时会提示「收藏与稍后阅读链接未添加」并照常出书。

### `x6o4 send-kindle --file 文件1[,文件2...] [--subject 标题] [--lang zh|en]`

把电子书发到你的 Kindle 邮箱。多册合并成一封邮件；总大小接近上限时自动打包成 zip（亚马逊会自动解压）。多册时也可以重复传参（`--file 册1 --file 册2`；Git Bash 下逗号分隔的路径列表不会被自动转换，重复传参更稳妥）。`--file` 传的是字面文件路径——建议原样复制 `build-epub` 完成行「→」后面的完整路径；本工具不做通配符（`*`）展开，而且 Windows 终端里含中文的通配符可能因编码问题匹配不到文件，尽量直接用完整路径。按配置 `mail_transport` 决定走 SMTP 还是 agently-cli；agently 方式的发送时限按附件体积自适应（120 秒起步、每 MB 追加 30 秒、最长 15 分钟），发送命令异常退出时不会立刻判定失败：工具会先核对 agent mail 邮箱的「已发送」列表——确认这封邮件实际已发出就按成功处理并照常清理副本（结果里多一行提醒），确认未发出才报失败。agently 方式发送成功后会自动永久删除「已发送」里的副本（见上文配置说明）。邮件主题默认取首个文件名（语言随书名）；`--lang` 只影响**邮件正文**和拆成多封时的主题后缀，不传时的判定顺序与 `build-epub` 相同。

### `x6o4 mark-read --ids 编号1,编号2`

把指定文章标记为已读（单次最多 500 篇）。

### `x6o4 export-md --from entries文件.json [--since 日期] [--lang zh|en]`

把文章转成 Markdown 存进笔记库。已经存过的自动跳过，重复执行是安全的。与电子书一样自动处理摘要源（拉原文全文）和防盗链图片（分级下载），完成行后输出处理统计。`--lang` 只影响**图片取不到时的占位文字**的语言（frontmatter 的字段名是英文、不受影响），不传时的判定顺序与 `build-epub` 相同。

### `x6o4 skip add --ids ...` / `skip list` / `skip clear`

维护「跳过记录」：被标记的文章 30 天内不会出现在未读筛选里。（未读技能改用 `--sync` 增量游标后，正常流程不再写入跳过记录；此命令保留给手动排除个别文章——例如某几个源的低质内容在游标回拨后反复出现，可记入跳过压制。）

### `x6o4 sync status` / `sync set <id>` / `sync reset`（可加 `--category-id N` 或 `--feed-id N`）

查看 / 摆位 / 清零增量拉取游标。`reset` 清零后下次 `--sync` 拉取将从最早的未读文章重新开始——误清不丢数据，只是会重新取一遍；清零不可撤销，因此输出里会列出被清掉的原值，需要时可用 `set` 恢复。`set <id>` 把游标摆到指定条目：比它大的未读下次还会取到。未读推送流程在电子书生成成功后会自动用它回拨到「最后入选条目」——配额外、体积外、没轮到评估的文章都在最后入选条目之后，因此不会错过，下次还有机会；评估中被筛掉且位于最后入选条目之前的文章则随游标越过，不会再出现（增量拉取的预期行为）。

游标分两层：不带筛选的拉取推进**全局游标**；`--sync` 配合 `--category-id`/`--feed-id` 的拉取只推进**该筛选自己的游标**，起点是两层游标中较大的那个。这样按分类增量拉取之后，下次拉取全部未读仍从全局游标继续，其他分类的文章一篇都不会漏；反过来，全局游标之前的文章也不会再进入筛选拉取的候选池（不带筛选的拉取已经处理过它们），筛选游标低于全局游标时 `entries` 的输出会有一行提示。`sync set` 不带参数作用于全局游标，带 `--category-id`/`--feed-id` 只作用于那一个筛选的游标。`sync reset` 不带参数会清零全局游标**和全部筛选游标**（输出列出各自的原值）；带 `--category-id`/`--feed-id` 只清那一个筛选的游标，但是起点仍受全局游标约束，清不出全局游标之前的文章——要把它们重新筛出来，必须不带参数 `reset`，事后再用 `set` 把全局游标和其他筛选的游标恢复到原值。

### `x6o4 config path` / `config show` / `config check` / `config language [zh|en|auto]`

显示配置文件的位置 / 关键设置（凑篇目标、附件体积上限、界面与文案语言的判定结果、发信方式等，不含令牌与授权码）/ 检查配置是否完整 / 查看或修改界面语言。

`config language` 不带值显示当前界面语言与判定来源；`zh` 或 `en` 写入配置立即对后续命令生效（确认行仍用切换前的语言显示，下一次命令才切换）；`auto` 清除设置恢复按系统判断。

### `x6o4 skills install`

把仓库的三个 AI 技能安装到用户目录的 `.agents/skills` 文件夹（这是各家 AI 助手约定共同扫描的位置）。安装方式是「链接」：技能文件实际存放在 npm 安装包里，所以执行 `npm update -g x6o4-tools` 升级时技能内容自动跟着更新，不需要重新安装。若同名文件夹已存在且不是本工具创建的链接，会跳过而不覆盖。

## 常见错误与处理

提示文字有中英两套（判定规则见文首「终端输出语言」），下表按中文列出，英文界面下含义相同。

| 错误提示里出现 | 意思 | 处理 |
|---|---|---|
| 令牌无效或已吊销 | 改过 RSS Cloud 密码，或账号状态变化 | 重新 `x6o4 login` |
| 只读权限，无法执行写操作 | 当前令牌是只读的 | 重新 `x6o4 login`（默认读写） |
| 订阅源编号不存在 | `--id` 填错了 | 用 `x6o4 feeds` 查编号 |
| 权益不足（SUBSCRIPTION_ 开头） | RSS Cloud 订阅到期 | 续订后继续 |
| 请求过于频繁 | 操作太密集了 | 等一分钟再试 |
| RSS 上游暂时不可用 | 服务暂时繁忙 | 稍后再试 |
| 未找到 agently-cli 命令 | 用的 agently 发信方式，但电脑上还没装这个工具 | `npm install -g @tencent-qqmail/agently-cli` |
| 附件文件不存在（ENOENT） | `send-kindle` 的 `--file` 路径不对，那个位置没有这个文件 | 用 `build-epub` 完成行「→」后面的完整路径重发；epub 生成在运行 build-epub 时所在的目录 |
| agently-cli 尚未登录 | 装了但没授权，或授权过期 | 终端运行 `agently-cli auth login` |
| 命令被强制结束（agently 发送） | 附件大，上传超过了自适应时限 | 按报错里的提示先核对邮箱「已发送」里是否已有这封邮件，再决定是否重发——邮件实际已发出时重发会造成重复推送 |

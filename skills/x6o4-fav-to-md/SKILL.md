---
name: x6o4-fav-to-md
description: 把 RSS Cloud 收藏（星标）文章批量转成高质量 Markdown 文件写入 Obsidian 等笔记库目录（含来源/链接/时间 frontmatter，图片本地化，按来源链接幂等去重）。当用户说「收藏转 Markdown」「把收藏存进笔记」「导出收藏到 Obsidian」等时使用。English — Convert RSS Cloud starred (bookmarked) articles into high-quality Markdown files in batch and write them into a notes vault such as Obsidian (frontmatter with source/link/date, images stored locally, safe to re-run because each article is identified by its source link). Use it when the user says "export my starred articles to Markdown", "save my bookmarks into my notes", "export my saved articles to Obsidian" etc.
---

# 收藏文章 → Markdown（幂等导出，收藏保留）

## 前置检查

1. `x6o4 config check`：需要 `obsidian.vault_dir`（笔记库目录）。缺了就问用户要路径，写入 `~/.x6o4-tools/config.json` 的 `obsidian.vault_dir` 字段后再继续（其余配置不动）。
2. `x6o4 status` 可用（不可用则引导用户终端运行 `x6o4 login`）。
3. 权益无效则如实告知并终止。

## 执行流程

1. **取收藏**（可按用户话语限定范围）：
   ```
   x6o4 entries --starred --limit 100 --print --out /tmp/x6o4-fav.json
   ```
   （`--print` 输出元数据与摘要供你向用户复述清单；正文留在文件里，转换由程序完成。）
2. **导出**（幂等：已导入的来源链接自动跳过，重复执行零副作用）：
   ```
   x6o4 export-md --from /tmp/x6o4-fav.json [--since 2026-01-01]
   ```
   输出含「全文拉取 / Full text」统计（摘要源自动拉原文、防盗链图片自动分级下载；没有需要拉取的会显示「无需拉取」）；只读令牌无法保存按源设置，统计行尾列出可保存的源时在汇报中提示用户。用户用英文交流时加 `--lang en`（图片取不到时的占位文字用英文；终端输出同时切英文，含义与中文一致；frontmatter 字段名不受影响），用户用中文交流或无法确定时不加——不加时输出语言跟随用户配置（登录时选过）或系统环境，中英文都可能出现，按语义理解。
3. **汇报**：新增 X 篇、跳过 Y 篇（已导入）、失败清单（如有）；收藏状态不变。
4. **（可选，仅用户明确提出时）AI 润色/摘要**：用户要求「给重点文章写摘要/修一修格式」时，直接编辑生成的 Markdown 文件——保留原文链接（知识库要溯源）、保留表格与代码块、清理无意义空行；逐篇读正文前先估量篇幅，长文较多时提醒用户分批。默认不做。

## 分批

收藏很多时按 `published_at` 倒序分批（每批 100），每批一条 export-md 命令；完成后告诉用户剩余量。

## 失败处理与铁律

- 错误完整呈现，不静默吞掉；文件写入失败（路径不存在/无权限）时如实报告。
- 正文不进对话（除非用户明确要求润色的那些篇）；令牌与授权码不进对话。
- 不调用 mark-read、不取消收藏——导出后服务端状态不变。

## 退出与收回授权

用户说「退出 RSS Cloud」「收回授权」「切断权限」这类话时，运行 `x6o4 logout`：吊销本机令牌在服务端的授权并清除本地保存，把命令输出如实转述给用户。若提示未知命令（旧版本工具），先运行 `npm update -g x6o4-tools` 升级后重试。

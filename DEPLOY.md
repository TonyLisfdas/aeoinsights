# P1 部署指令（GitHub Pages / Cloudflare Pages）

> 站点根目录 = `deploy/`。把本目录内容推上 GitHub Pages（或 Cloudflare Pages）即上线。0 JS、纯静态，对 LLM 爬虫最友好。
>
> ⚠ **只推本 `deploy/` 目录内容，并放进一个新建的专用仓库。绝不把 `state.md`、`ideas/`、P2/P3 物料、`ready-to-upload/`、备份目录放进仓库——免费 Pages 仓库必须是 public，进仓库的东西对全网可见。**

## 方式 A · GitHub Pages（推荐，免费）
1. 在 GitHub 建仓库 `aeoinsights`（或你起的名字）。
2. 把 `deploy/` 内全部内容（`index.html`、`assets/style.css`、`posts/*.html`、`sitemap.xml`、`CNAME`）推到仓库根目录（`main` 或 `gh-pages` 分支）。
3. 仓库 **Settings → Pages**：Source 选 `main` / `/`（或 `gh-pages`）→ Save。
4. 约 1–2 分钟后可访问 `https://<user>.github.io/<repo>/`。
5. 想用自定义域名（如 `aeoinsights.com`）：
   - 买域名 → DNS 加 CNAME 指向 `<user>.github.io`
   - 仓库根放 `CNAME` 文件（内容=你的域名）
   - Pages 里勾 "Enforce HTTPS"
   - schema 里的 `url` 字段记得同步改成你的真实域名

## 方式 B · Cloudflare Pages（免费、更快、自带 SSL）
1. Cloudflare → Pages → Create a new project → Connect Git（指向同一仓库）。
2. Build settings 留空（纯静态，无需构建命令）。Output directory = `deploy`（若仓库根含 deploy 子目录）或留 `/`（若 deploy 内容直接放仓库根）。
3. 部署后自动得 `https://<project>.pages.dev`；可绑自定义域名（同上的 DNS CNAME 步骤）。

## 上线后 48h 自检清单
- [ ] 5 个 post URL + 首页 + sitemap 全 200（`curl -I` 逐个跑）
- [ ] `curl -s <site>/posts/004-5-ai-search-ranking-mistakes.html | grep "86%"` 有输出（验证静态 HTML 可被 LLM 抓取）
- [ ] validator.schema.org 粘任一 post URL → JSON-LD 无 error
- [ ] Google Search Console + Bing Webmaster 各提交一次 sitemap
- [ ] Perplexity/ChatGPT 各跑 3 条目标查询，记基线（喂给 005 case-study 的 Day-0 表）

## 联盟链接替换（站点上线后再做）
文中标 `[affiliate]` 徽章 + 直链目前是各家官网/免费试用的直链。Semrush/Affitor(ZeroRank) 过审后，把对应 `<a>` 的 `href` 换成你的 tracking 链接（`rel="sponsored nofollow"` 保留不动）。

## 维护（P0 低频）
- 每季度：给 5 篇各加一段 "What's new in 2026" + 更新 "Last updated" 日期行（保 recency 权重）
- 005 case-study 按 Day-0/30/90 节奏回填数据
- 每月跑 10 查询基线（Perplexity/ChatGPT），异常即调策略

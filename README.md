# Pinewood Academy · 松灵学院 — 中国大陆优化版

这是 [`pinewood-website`](https://github.com/PineWood0502/pinewood-website) 的 **China-safe fork**，
移除了所有在中国大陆不稳定的海外依赖。

> 与原仓库结构一致，**唯一区别是无外部 CDN**。原仓库保留不动，方便日常迭代；本仓库专门用于在中国大陆访问。

---

## 一、 审计结果

完整扫描所有 `*.html` `*.css` `*.js` 文件，仅找到以下外部依赖：

| 依赖 | 出处 | 在中国大陆是否可达 |
|---|---|---|
| `fonts.googleapis.com` | `index.html` / `english.html` 的 `<link rel="stylesheet">` | ❌ 被墙 |
| `fonts.gstatic.com` | 同上（preconnect） | ❌ 被墙 |

不存在以下常见障碍：

- ✅ 无 YouTube / Vimeo 嵌入
- ✅ 无 Google Analytics / Firebase / reCAPTCHA
- ✅ 无 jsdelivr / unpkg / 其他外部 JS CDN
- ✅ 无 raw.githubusercontent.com 资源
- ✅ 无 Google Maps / 外部地图
- ✅ 无远程图片（所有 `assets/*` 都本地托管）
- ✅ 无 GitHub API 请求
- ✅ 无 Service Worker / Workers 边缘函数依赖

换句话说：**全站只有 Google Fonts 一个会被墙**。修掉它，整个站点对中国大陆就是干净的。

---

## 二、 修改内容

### 1. 移除 Google Fonts `<link>`
`index.html` 与 `english.html` 各删 3 行：

```diff
- <link rel="preconnect" href="https://fonts.googleapis.com">
- <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
- <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=...">
+ <!-- China-safe build: no external font CDN; uses local system fonts only -->
+ <link rel="preload" href="styles.css" as="style">
  <link rel="stylesheet" href="styles.css">
```

### 2. 字体改为纯系统栈（`styles.css`）

```diff
- --font-sans: "Inter","Noto Sans SC","PingFang SC","Microsoft YaHei",system-ui,-apple-system,sans-serif;
- --font-serif:"Fraunces","Noto Serif SC","Songti SC",Georgia,serif;
+ --font-sans:
+   -apple-system, BlinkMacSystemFont,
+   "PingFang SC", "Microsoft YaHei", "Hiragino Sans GB",
+   "Helvetica Neue", "Segoe UI", Arial,
+   system-ui, sans-serif;
+ --font-serif:
+   "New York", "Songti SC", "STSong",
+   "Source Han Serif SC", "Noto Serif CJK SC",
+   Georgia, "Times New Roman", serif;
```

不再下载 Inter / Fraunces / Noto Sans SC，全部直接使用用户操作系统自带字体：
- macOS / iOS：苹方 PingFang SC + 纽约体 New York
- Windows：微软雅黑 + Georgia
- Android：思源黑体 / 默认 sans + 默认 serif

视觉细节略有差异，但都自带、零下载、零等待。

### 3. 增加 Cloudflare Pages 缓存头（新文件 `_headers`）

```
/assets/*       → max-age=31536000, immutable   # 资源 1 年缓存
/*.css /*.js    → max-age=86400, s-maxage=2592000
/*.html         → max-age=300, s-maxage=3600
```

资源被 Cloudflare 边缘节点长期缓存，即便回源中断，用户也能继续看到上次版本。

### 4. 容错与可访问性
- `<link rel="preload" href="styles.css" as="style">` 提前发起 CSS 请求
- 表单、按钮全是原生 HTML，无 JS 阻塞渲染
- `script.js` 在 `</body>` 前加载，不阻塞首屏
- 图片全本地化，单点失败影响最小

---

## 三、 仍然存在的限制（诚实说明）

1. **`*.workers.dev` / `*.pages.dev` 域名本身**
   Cloudflare 免费三级域名在中国大陆可用性不稳定——有时通、有时慢、偶尔被中间盒丢包。
   **完全免费方案无法消除这一点**。
   彻底解决需要：
   - 自有域名（年费 ~$10）
   - 或接入国内 CDN（绝大多数要求 ICP 备案）

2. **Cloudflare 节点回源延迟**
   中国大陆访问 Cloudflare 通常解析到 HKG / NRT / LAX，平均延迟 80–250ms。
   `_headers` 中的 `s-maxage` 长缓存会显著缓解这一点。

3. **HTTPS 中间盒干扰**
   极少数地区运营商对 Cloudflare 的 TLS 会进行干扰。这一层无法在前端代码中规避。

---

## 四、 预估改善

| 指标 | 原版（含 Google Fonts） | 中国优化版 |
|---|---|---|
| 首屏字体阻塞 | **白屏 5–15 秒**直到 Google Fonts 请求超时 | 0ms，立即用系统字体渲染 |
| 总外部请求 | 至少 3 次到被墙域名 | 0 次到被墙域名 |
| 中国大陆可用性 | 大概率失败（白屏 / 字体加载超时） | 大概率成功 |
| 字体下载体积 | +约 500KB | 0 |

---

## 五、 部署到 Cloudflare Pages

不需要任何构建步骤：

1. Cloudflare 控制台 → **Pages → Create a project → Connect to Git**
2. 选择 `PineWood0502/pinewood-website-cn`
3. Framework preset：**None**
4. Build command：**留空**
5. Build output directory：**`/`**（项目根目录）
6. Deploy

部署后域名：`https://pinewood-website-cn.pages.dev`
`_headers` 和 `_redirects` 文件会被 Pages 自动识别。

如果你倾向于继续用 Workers（而不是 Pages），也可以——直接把这个仓库的内容 push 上去，效果一样，因为没有任何外部依赖了。

---

## 六、 后续可选优化

- **绑自有域名** — 比 `*.pages.dev` 稳定一档（仍需注意运营商干扰）。
- **同时部署一份到国内静态托管**（Gitee Pages / 腾讯云 EdgeOne / 阿里云 OSS）：
  - 通常需备案
  - 但可彻底消除访问 Cloudflare 的延迟

如需推进，告诉我具体方向。

---

## Pages

- [`index.html`](index.html) — 中文版
- [`english.html`](english.html) — English version

## Contact

- Email: joycelyn@pinewood.top
- WeChat: PineWood0502

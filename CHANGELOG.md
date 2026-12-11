# Changelog / 更新日志

## v1.6.0 (2026-12-12)

### English

#### Added
- **Immersive Chapters Sidebar:** Automatically extracts video chapters from `ytInitialData` (`macroMarkersListRenderer` → `multiMarkersPlayerBarRenderer` → description timestamps fallback) with per-video caching.
  - Dual toggle entry points: a compact `☰ N` button in the upper-left toolbar (shown only when chapters exist) and clicking the native player's bottom chapter title (`.ytp-chapter-title`).
  - Responsive layout: displays side-by-side with the player on wide viewports (`>= 960px`), switches to a slide-over drawer on narrow screens, and auto-collapses in fullscreen.
  - Click any chapter to seek accurately via `SEEK_TO`, with real-time active chapter highlighting.
- **Configurable Hover Prewarm Modes (`ytPrewarmMode`):** Added a 3-mode selector in **Open Settings**:
  - `Hover ▶ button only` (**default**): Keeps homepage native thumbnail previews completely smooth without interruption, starting prewarm only when hovering the `▶` button.
  - `Off`: Disables hover prewarming completely.
  - `Hover entire thumbnail`: Restores legacy card-wide hover prewarming.

#### Fixed
- **Progress bar chapter alignment & performance:** Rewrote timeline synchronization to measure each unscaled chapter segment (`.ytp-progress-list`) and update `.ytp-play-progress` (`scaleX`) and `.ytp-scrubber-container` (`translateX`) accurately together; yields to native dragging (`ytp-drag`) and caches DOM references instead of rescanning the full DOM tree at 30fps.
- **Missing & disappearing thumbnail buttons:**
  - Added support for newer YouTube ViewModel cards (`yt-lockup-view-model`, `yt-thumbnail-view-model`, `ytm-shorts-lockup-view-model(-v2)`, playlist items, etc.).
  - Fixed stale `dataset.previewReady` state after YouTube SPA card recycling and removed the `offsetWidth === 0` skip deadlock.
  - Upgraded the fixed-position top-layer floating buttons to take over thumbnail hover site-wide with bounding-box tracking, preventing YouTube's native `ytd-video-preview` overlay from hiding buttons after ~0.5s.
- **First-click prewarm reload:** Created `#yt-immersive-hero` upfront inside `createPlayer()` so opening the popup no longer reparents and reloads the prewarmed `iframe`.
- **Player & audio state machine:** Separated direct-open vs. prewarm-reuse paths (restoring transition overlays and SponsorBlock on direct open, plus SponsorBlock and watchdog recovery on reuse); checked `isMutedNow()` before toggling native mute buttons; guarded `hidePlayer()` 150ms blanking timer against rapid reopen; fixed `window.message` listener leak in `attachIframeWatchdog`.
- **Immersive settings & scroll lock:** Isolated immersive appearance keys (`ytImmersiveOverlayOpacity`, `ytImmersiveToolbarTop`, `ytImmersiveToolbarSize`, `ytImmersiveToolbarOpacity`) to prevent legacy stored settings from breaking overlay dimming or toolbar sizing; added real-time spacing updates; locked underlying page scroll (`overscroll-behavior: contain` + `overflow: hidden`) while the popup is open.
- **Comments & translation:** Avoided blocking the video with a fullscreen API key modal when no key is configured (relying on the non-blocking card below the player); fixed reopening comments on the same video after closing the player; added request session guards to prevent race conditions; capped comment translation concurrency to 4 workers to reduce HTTP 429 rate limits.

#### Cleaned Up
- Removed 5 unused legacy dead-code blocks (`protectMenu`, `_ytcppFindPreloadVideoDeep`, `_ytcppPreloadActivationPending`, `messageListener`, and unused `#yt-ctrl-dropdown` / `showDropdown`).

---

### 简体中文

#### 新增功能
- **沉浸式章节目录**：支持从 `ytInitialData` 三级回退提取视频章节（`macroMarkersListRenderer` → `multiMarkersPlayerBarRenderer` → 视频简介时间戳）并按视频缓存。
  - **双入口展开/收起**：有章节时在左上角工具栏自动显示 `☰ N` 按钮，同时支持直接点击播放器底部原生章节标题联动展开。
  - **自适应布局**：宽屏（`>= 960px`）下与播放器并排显示，窄屏自动切为右侧抽屉，全屏时自动收起。
  - **精准跳转与实时高亮**：点击章节通过 `SEEK_TO` 精准跳转，并随播放进度自动高亮当前章节。
- **三档悬停预热模式（`ytPrewarmMode`）**：在设置面板新增“⚡ 悬停预热模式”选项：
  - `仅悬停 ▶ 按钮`（**默认**）：停留封面看标题或原生小预览时不再打断首页预览，仅在移向 `▶` 按钮时启动预热。
  - `关闭悬停预热`：彻底关闭预热，零后台开销。
  - `悬停整个封面`：保留整卡悬停后台预热模式。

#### 问题修复
- **进度条多章节错位与卡顿**：重写进度条刷新逻辑，按各章节分段容器计算每段红条的 `scaleX`，与圆点 `translateX` 严丝合缝对齐；拖动进度条时自动让位原生控制；缓存播放器 DOM 引用，消除每秒 120 次的全树递归扫描。
- **封面小图标缺失与悬停 0.5 秒后消失**：
  - 补全 YouTube 新版卡片与缩略图组件支持（`yt-lockup-view-model`、`yt-thumbnail-view-model`、`ytm-shorts-lockup-view-model(-v2)`、播放列表等）。
  - 修复卡片复用后 `dataset.previewReady` 假就绪死锁与 `offsetWidth === 0` 永久跳过问题。
  - 将顶层固定悬浮按钮升级为全站通用的封面悬停接管层，结合封面坐标判定，彻底解决悬停约 0.5 秒后被 YouTube 原生预览层（`ytd-video-preview`）遮挡导致图标消失的问题。
- **首次点击导致预热 iframe 重载**：在 `createPlayer()` 中提前创建 `#yt-immersive-hero`，消除首次打开弹窗时搬动容器父节点引起的强制重载。
- **播放器与预热状态机**：分流“未预热直开”与“已预热复用”路径（恢复过渡动画与 SponsorBlock）；转正解除静音前先检查当前静音状态，避免把有声视频双击点哑；修复关闭后 150ms 竞态清空刚打开的新视频；修复看门狗 `window.message` 监听器泄漏。
- **沉浸式设置联动与防滚动穿透**：改用独立沉浸式外观配置键彻底隔离旧版本脏存档，打通背景遮罩透明度、左上角工具栏位置/大小与封面按钮间距的实时预览；打开弹窗时锁定底层主页滚动，彻底解决滚到底部时主页跟着滚动的问题。
- **评论与翻译**：未配置 API Key 时不再强弹全屏模态框打断观看；修复关掉播放器后再点同视频 `💬` 无反应的问题；增加评论请求会话校验防快速切视频竞态；评论翻译改为 4 并发队列降低 429 限流风险。

#### 代码清理
- 清理 5 处全脚本零引用的历史死代码（`protectMenu`、`__YTCPP` 残留 `_ytcppFindPreloadVideoDeep` / `_ytcppPreloadActivationPending`、`messageListener` 以及未使用的 `#yt-ctrl-dropdown` 样式与 `showDropdown`）。

---

## v1.5.1.41

- Initial public derivative release based on Star_tanuki07's *YouTube Thumbnail Preview — Clean Popup Player* (MIT).
- 基于 Star_tanuki07 原作的首个公开衍生版本（MIT 协议）。

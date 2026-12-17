# 唐尉保作品集 · 项目规则与变更记录

> 本文件是本仓库的「全局规则」：任何后续改动（人或 AI）都先按这里的规范执行，并在文末「变更记录」追加条目。
> 目标：保持纯静态、零依赖、可直接部署/双击打开；保持设计规范与信息结构稳定。

## 1. 项目概况

- 纯静态个人作品集：`index.html` + `styles.css` + `script.js` + 素材目录，**无构建工具、无依赖、无 package.json**。
- 数据驱动：所有经历、项目、封面、图标都在 `script.js` 顶部的 `experiences` 对象里维护。
- 本地预览：`node ../.qa/serve.mjs . 8099`（或 `python3 -m http.server 8099`），打开 http://127.0.0.1:8099 。
- 三个屏幕：`home`（首页 + 横向作品流）、`projects`（经历下的项目导航）、`viewer`（作品翻页浏览）。
- 埋点与看板在 `analytics.js` + `analytics/`，**不参与站点构建、可整体移除**；后台（Cloudflare Worker + D1）与看板独立部署，站点仍是纯静态。
- 部署：GitHub Pages 通过 `.github/workflows/pages.yml` 以 Actions 方式整站发布（`build_type=workflow`）；仓库位于 `tangyubao33/tangyubao`（GitHub 用户名已改为 `tangyubao33`），线上地址 https://tangyubao33.github.io/tangyubao/ 。

## 2. 文件职责

| 文件/目录 | 职责 |
|---|---|
| `index.html` | 三个屏幕的静态骨架、固定头部、「关于我」弹窗（个人简介 + 项目经历） |
| `styles.css` | 基础样式 + “Editorial interaction layer” 覆盖层 + 响应式断点（≤760px / 1100px / ≤720px 高 / ≤520px 高） |
| `script.js` | 数据、hash 路由、横向工作流（阻尼/拖拽）、查看器、缩略图、「关于我」弹窗、焦点管理；同时是埋点触发点（卡片曝光/点击、查看器、关于我、简历下载等） |
| `analytics.js` | 无依赖埋点采集器（无 cookie、批量上报、心跳/Web Vitals/错误、DNT/GPC 降级）；未配置 endpoint 时只写本地调试环 |
| `analytics/` | 埋点数据层：共享聚合 `summary.js`、本地 collector `local/`、Cloudflare Worker `worker/`、自包含看板 `dashboard.html`、示例数据与工具；说明见 `analytics/README.md`、分析见 `analytics/体验分析报告.md`。不参与 GitHub Pages 站点构建，但会随仓库发布 |
| `assets/fonts/` | Caveat / Kalam woff2（手写体强调）。`caveat-600.woff2` 已子集化为 **2.5KB**（仅数字 0–9 与 `~`，只服务「2016~2026」）；`caveat-600.source.woff2` 是未子集的母版（51KB，不直接引用，改文案后用它重新子集）。Kalam 未被引用，仅作 fallback。 |
| `assets/marks/` | 三家公司图标：第一段经历用 `douyin.webp`（抖音，黑底圆角 + 音符，183px）、`jd.webp`、`kingsoft.webp`；均为 180–183px RGBA 透明圆角。`bytedance.webp`（字节跳动蓝色柱状标）保留但已不再引用 |
| `assets/thumbs/` | 卡片封面（允许压缩）：抖音四个项目 + 金山词霸由 5760×3240 设计稿压成 `douyin-platform / douyin-ai-cover / douyin-other / douyin-ai-practice / mobile.jpg`（3200×1800 JPEG q84，~370–670 KB）；JD 由 `唐尉保作品集2_files/图片1.png`（3840×2160）导出同规格 `jd.jpg`。另对每张封面生成 **0.8 宽高比的竖版裁切变体** `*.crop0.8.{720,960,1280}.webp`（保留全高、水平居中裁切），供竖长卡片按实际裁切比例选图，避免用 16:9 大图硬裁导致发糊。 |
| `assets/slide-thumbs/` | 查看器缩略图（16:9，WebP；`byte-*` 为抖音四个项目、`kingsoft` 为历史项目；JD 第 37 页缩略图已于 2026-11-19 删除（其余 36 页保留）；`back-cover.webp` 为统一封底）。每张同时有 320×180 基线与 `*.w240.webp`（240×135），缩略图栏用 `srcset` 240/320 按 DPR 选档。 |
| `assets/works/bytedance/` | 2026 作品材料导入的抖音四个项目：`platform`（24 页；图库 7–11、13–16、17–20、25–26 页各合并为 1 页原位渐隐叠加，进入始终从首层开始，缩略图取最终层；开场 6 页按图库 1/2/5/3/6/4 排布）、`ai-cover`（18 页）、`other`（5 页）、`ai-practice`（5 页图片 + 1 页复合视频）；原图均为原始 3840×2160 PNG，不做缩放/有损压缩；每页旁边有 `.w960/.w1280/.w1920/.w2560.webp` 响应式变体（q95）与 `.w3840.webp`（q85，3840 宽，5K/6K 屏使用）；`w3840` 与 3840 母版同分辨率，体积约为 PNG 的 1/10。其中 `other/01.jpg`、`ai-cover/14.jpg`、`ai-cover/15.jpg` 已换成 2026 图库的 5760×3240 视频页背景；视频页另生成 `*-preview.jpg`（背景 + poster 合成，用于统一翻页） |
| `assets/works/` | 统一封底 `back-cover.png`（由图库 `2026 作品材料/作品网站图库/01 作品封面/封底.jpg` 转 3840×2160 PNG）+ `.w960/.w1280/.w1920/.w2560.webp`（q95）+ `.w3840.webp`（q85）变体；所有项目的最后一页共用这一张 |
| `assets/resume/` | 「关于我」弹窗里的简历 PDF：`tangyubao-resume-2026.pdf`（原文件 `唐尉保-UI设计师-个人简历2026.pdf`，735 KB，单页）；下载按钮带 `download="唐尉保-UI设计师-个人简历2026.pdf"`，浏览器保存时用中文文件名 |
| `assets/video/` | 复合页演示视频（H.264）与 `-poster.jpg` 静帧：`other-37-demo`（37.mov，18s）、`ai-cover-39-demo`（对应20240539.mov，14s）、`ai-cover-step-1/2/3`（20240540-1/2/3.mov）、`ai-practice-demo`（IMG_6245.mov，45s，1920×1080，含 AAC 音轨，9.8 MB）；**5 条抖音屏幕录制源视频无音轨，个人实践视频有音轨** |
| `assets/demo/` | 复合页 demo 的 PPT 背景图（占位；正式页面由 `.qa/media/compose.html` 产出） |
| `assets/layers/` | 复合页的 PNG 图层素材（透明 PNG，按清单里的百分比定位） |
| `唐尉保作品集1_files/` `唐尉保作品集2_files/` | 作品大图（4K PNG，按 script.js 里的命名规则拼路径，**不要随意改名**）；京东数坊第 37 页母版/变体已于 2026-11-19 删除（其余 36 页保留），`作品集2_files` 同时承载 JD 前 36 页与金山词霸 C 端页面 |

## 3. 设计规范

### 3.1 首页「经历」信息块（横向组合，顺序不可乱）

从左到右四组：

1. **公司图标**：41px 桌面 / 36px 手机 / 31px 矮窗口 / 24px 横屏（图形自带圆角，不加额外描边）
2. **公司名 + 时间段**（组合内上下两行，公司名在上）：公司名 Impact 字族 `clamp(12px, 1.05vw, 16px)`（手机 12.5px / 矮窗口 11.5px / 横屏 9.5px）；时间 DIN Alternate 700，14.5px 桌面 / 13px 手机 / 11.5px 矮窗口 / 10px 横屏，颜色 `#9aa3ae`，格式用波浪号（`2022~NOW`、`2020~2022`、`2016~2020`）
3. **浅色竖分割线**：1px、上下渐隐，高度 `clamp(24px, 3.4vh, 38px)`（手机 30px、矮窗口 26px、横屏 22px）
4. **职能角色 + 负责信息**（组合内上下两行）：字号 `clamp(10px, .85vw, 12px)`；角色 `#b4b8be`，负责信息 `#8a929e`

结构实现：`.group-meta` 横向 flex（`.group-mark` → `.group-identity` → `.group-divider` → `.group-copy`）；`.experience-group` 为两行网格，视觉第一行是作品卡（`1fr`）、第二行是经历信息（`auto`）；DOM 仍保持信息在前、卡片在后，用 `grid-row` 交换视觉顺序（不影响读屏语义）。作品卡 `height: 100%` 填满可伸缩行，避免行内留白把「封面 → 信息」拉远。`.group-meta` 用 CSS 变量 `--meta-air-top` / `--meta-air-bottom` 控制留白，**上 20px、下 60px**（`≤520px 高`横屏按比例降到 10 / 30，否则会把作品卡压得过矮）；行间距 `row-gap` 已并入上边距，所以 20 / 60 就是量出来的视觉间距（进度线自身占 3px，实测下间距 57px）。手机端 `.group-meta` 限宽 `calc(100vw - 40px)`，角色/负责信息可换行，避免被视口裁切。**手机端首页 hero 统一左对齐 + 字号比例（2026-11-16）**：`Project Design / Portfolio` 标题、`简历 & 个人作品集`、姓名/UI·UX DESIGNER/学历职位都从左侧 `20px` 起排，头像移到文字左侧（`order:-1`，`x=20`）；标题由 `--home-type: clamp(20px, 5.8vw, 26px)` 派生，简历与个人信息为其 **0.4 倍**（`calc(var(--home-type) * .4)`），头像为 36px。因此标题更突出、信息层级更轻：390 宽为 22.6 / 9.0px，320 宽为 20 / 8px，674 宽为 26 / 10.4px。桌面端仍保持标题左、个人信息右的两栏布局与原有字号，不受影响。

**经历可见性（2026-11-19）**：`experiences` 里的经历可带 `hidden: true`（当前只有 `kingsoft` 金山办公 2016~2020）。隐藏的经历**不进首页作品流，也不进末页「其他项目」面板与手机预览的「其他项目」**，`#experience/kingsoft`、`#project/kingsoft/…` 等直达链接按无效路由回退首页并用 `replaceState` 规范化；数据、封面、作品页与「关于我」里的任职记录都保留，恢复展示只需删掉该字段。首页渲染统一走 `visibleExperiences()`，不要再直接 `Object.values(experiences)` 铺流。另外：作品流在宽屏可能完全不溢出（如 2560），此时 `syncStreamHint()` 给页脚 `[data-stream-hint]` 加 `.is-static` 把「SCROLL / DRAG TO EXPLORE」隐藏（保留占位、不跳版），避免提示无效操作。

### 3.2 卡片封面（首页小卡 + 项目页大卡共用一张）

- 封面允许压缩，但分辨率必须够：首页卡与项目卡是竖长裁切，2× DPR 下约需 3000px 宽的源图才不糊，1600×900 会明显发虚。当前 `assets/thumbs/*.jpg` 统一为 **3200×1800 JPEG q84**（约 370–670 KB/张，五张在流合计约 2.4 MB；金山封面保留但不上站）；作品内页不压缩，保持原始 3840×2160 PNG。
- 抖音封面 `assets/thumbs/douyin-*.jpg`，来自 `2026 作品材料/作品网站图库/01 作品封面/` 的 5760×3240 设计稿：`抖音创作服务平台.jpg`、`抖音AI封面.jpg`、`抖音其他项目.jpg`、`个体AI转型探索.jpg`；金山办公使用 `金山办公.jpg`，均导出为 3200×1800 JPEG q84。当前封面同时作为作品第 1 页，更新封面会同步更新第 1 页与第一张缩略图。**抖音AI封面（2026-12-09）**：卡片封面与第 1 页继续使用 `01 作品封面/抖音AI封面.jpg`（站主要求；图库 `抖音AI封面/1.jpg` 只是导入底稿，不单独露出），第 1 页仍由封面覆盖，站内 18 页 = 封面 + 图库 2–18 页。
- 京东数坊使用 `jd.jpg`（由 `唐尉保作品集2_files/图片1.png` 导出，第 37 页移除后封面与第 1 页不变）；金山词霸使用最新金山设计稿压缩的 `mobile.jpg`（金山经历已隐藏，封面保留）。
- 卡片呈现统一 `object-fit: cover` 居中裁切；首页卡与项目页卡比例差异较大（首页卡约 0.59、横屏 1.31、项目页最窄约 0.25），保证封面中心内容落在裁切安全区。
- **首页封面卡宽度在 2026-11-13 增加 20%**：桌面 `clamp(210px, 18vw, 324px)`（原 175/15vw/270）；手机 `74.4vw`、上限 324px；横屏 `clamp(180px, 26.4vw, 264px)`。加宽后卡片横向比例更大，封面能露出更多横向内容。
- 换封面时替换对应 `assets/thumbs/*.jpg` 即可；**当前封面同时作为作品第 1 页**（`slides[0]` 使用 `project.cover`，第一张缩略图也用封面重生成），后续内页保持原图、顺序与封面独立。
- **卡片封面走响应式图片（2026-11-16）**：`assets/thumbs/*` 除 3200×1800 JPEG 母版外新增 **640 宽 WebP**（w640），卡片 `<img>` 使用 `srcset`（640/960/1280/1920/2560）+ `sizes` 按卡片实际显示宽度选档，`decoding=async`；首页第一张封面额外 `fetchpriority=high`，**index.html 不再用 `<link rel=preload>` 预加载首卡**（2026-11-24 移除）：`updateCoverSizes()` 按实测卡片矩形选档，静态 `imagesizes` 与运行时不一致时 Chrome 会当成两个资源、把同一张 190–275KB 封面下载两次；首卡保留 `fetchpriority=high`，由脚本渲染后立即请求。手机端 ≤760 没有 hover，同样不预加载。悬停卡片 150ms 后预取该作品第 1 页（2500 宽变体），点开预览更快命中。实测 4G 限速（1.6Mbps / 150ms RTT / CPU 4×）桌面首页图片从 ~2.9MB 降到 ~0.31MB，移动 ~0.39MB。
- **封面清晰度按"实际裁切比例"选图（2026-11-16）**：卡片是 `object-fit: cover` 的竖长框（首页卡约 0.62、项目卡约 0.37），16:9 封面被竖向裁切时，所需分辨率由**卡片高度**决定而不仅是宽度——旧 `sizes` 只写宽度，浏览器会选 w640，Retina 上明显发糊。现在 `updateCoverSizes()` 会测量每张卡的真实矩形：
  - 竖卡（aspect < 0.8）：改用 `*.crop0.8.{720,960,1280}.webp`（保留全高、水平居中裁切，`object-fit: cover` 后可见像素与原来完全一致），`sizes = 画面宽度 × 0.8`；
  - 宽卡（aspect ≥ 0.8，如手机项目卡 / 横屏首页卡）：继续用 16:9 的 w640–w2560 变体，`sizes = max(宽度, 高度×16/9)`；
  - 在页面渲染后、screen 显示后与 resize 时重算（隐藏屏幕渲染时矩形为 0，必须等布局可见）；
  - **hover 展开用同一张 16:9 封面（单图层，无淡入层）**：有 hover 的桌面端，首页卡直接用 16:9 的 w640–w2560 `srcset`（`sizes = max(卡宽, 卡高×16/9)`，1440@2x 选 w1920）；静止竖卡显示的是这张 16:9 图的中心裁切，hover 展开成严格 16:9（741×417）时同一张图正好完整铺满，**不换源、不加第二层、没有淡入淡出**，所以不会闪、也不会出现“放大后消失”的中间图层。封面无任何 scale/位移（`transform:none`），离开 hover 只是卡片缩回，同一张图从完整封面渐回中心裁切。手机端（≤760px 或 `hover:none`）没有 hover，仍按实际裁切比例选图（竖卡用 crop0.8，横卡/矮屏用 16:9）。
 实测（2026-11-24，首页 hover 桌面走 16:9 单图层）：1440@2x 首页 5 张封面约 1.4MB（w1920 档，卡高 417 → 741 CSS → 1482 设备像素）；2560@2x / 5K 首页 5 张约 1.9MB（w2560 档，卡高 816 → 1451 CSS → 2902 设备像素）。这是当前首页的主要图片成本，优先用 CDN / 网络解决，不要再降档以免糊。
- **卡片文字层**：顶部是项目名 + 页数/类型（`24 PAGES · EXPLORE` 或「项目资料整理中」），底部是序号 `01` + 类型（`PLATFORM · WEB`）；遮罩为「顶部强渐变 + 底部弱渐变」两层，hover 时整层透明度 .76 → .38；`PENDING` 角标位于项目名块下方 52px。**2026-11-15 调整**：顶部文字块内缩到 `top: 22px / left: 22px`（原来 13 / 15），并且项目名改用站点字体（`font-family: inherit`，Inter / PingFang SC 栈）——项目名里中英文混排（如「抖音AI封面」）此前中文走回退字体、Latin 走 Impact，两种字形混在一起；现在标题与下方页数行同字体（600 字重、`line-height 1.2`）。
- **Safari / 微信 WebKit 封面重叠修复（2026-11-16）**：WebKit 计算 `.group-projects { width: max-content }` 时**不把「只有 `flex-basis`、没有 `width`」的卡片算进内在宽度**（实测项目容器宽被算成 0/27px），导致首页三组经历按信息块宽度排布、封面互相叠在一起（Chrome 正常）。修法是给 `.stream-project` 补上显式 `width: var(--stream-card-width)`，hover / focus-visible 展开时同步 `width: var(--expanded-card-width, var(--stream-card-width))` 并把 `width` 加进 `.65s cubic-bezier(.66,0,.2,1)` 过渡，这样分组宽度会随展开一起变宽（Safari 与 Chrome 实测几何完全一致）；`.is-returning` 期间 `width` 也要用 `!important` 钉回静止值。iPhone 微信（WKWebView）与 iPhone/桌面 Safari 均按此修复。
- **hover 展开延迟 150ms（2026-11-16）**：指针停留在卡片上 **150ms** 后才添加 `.stream-project.is-expanded`、开始展开；首页所有 hover 视觉态（展开宽度、压暗其余封面、隐藏左上项目名、封面提亮、阴影）都改为由这个 class 驱动，**快速划过（含横向扫过整排）不会展开、不压暗**。键盘 `:focus-visible` 仍然即时展开；拖拽开始时会清掉展开状态，松手后对**鼠标**指针下的卡片重新计时（触摸拖拽不再重新 arm hover —— 之前手机滑动后卡片会在 150ms 后自己展开，整排跳动，2026-11-16 修）；**`hoverCapable()` = `(hover: hover) and (pointer: fine)`，手机上完全不 arm hover**（iOS Safari 在触摸后还会补发 `pointerType === "mouse"` 的兼容 pointer 事件，之前会再次把卡片展开成 16:9，2026-11-16 修）；离开卡片立即收起（收起不加延迟）。实现集中在 `script.js` 的 `setStreamExpanded / armStreamHover / resetHoverReveal` 与 `styles.css` 的 `.is-expanded` / `.is-hovering` 规则。
- **悬停不做位移**：`.stream-project.is-expanded` 只提阴影与层级，**不加 `translateY` 上浮**——卡片上浮会让贴近下边缘的光标脱离 hover 区，造成 hover 反复开关、封面闪动（2026-11-14 修）。
- **首页悬停统一**：悬停任意经历下的任意封面时，流内**所有其他经历的封面**统一降到 `opacity .32 / brightness .55`，不只当前经历组；实现用 `.work-stream-shell.is-hovering .stream-project:not(.is-expanded)`（`focus-visible` 仍用 `:has` 版本），hover 离开后按 `.45s` 恢复。
- **首页悬停宽度动效（中心就地展开，2026-11-14 改）**：参考 Figma 节点 `3089:192732` 的横向卡片组。hover / `focus-visible` 时当前卡片按封面 **16:9 完整展示比例**从**自己的中心向两侧**展开（宽度 = 卡片高度 × 16/9，由 `script.js` 写入 `--expanded-card-width`），650ms `cubic-bezier(.66,0,.2,1)`：卡片左边缘向左移一半、右边缘向右移一半，**其他卡片保持原宽被整体推开**（不收窄、不覆盖）。实现上只让 `.stream-project` 的 `flex-basis` 过渡（固定 `flex: 0 0 var(--stream-card-width)`，组宽 `max-content`），同时给整条轨道叠加一个 `stream.shift` 平移量 = 各卡片独立限制后的左移量之和（`updateAccordionShift()` 每帧按实时宽度计算，因此与 CSS 过渡逐帧同步、被中断也不跳）；`applyStream()` 的位移 = `stream.current + stream.shift`。**第一张卡左侧没有空间**，仅该卡的左移量会被限制为 0，此时它退化为从左边缘向右展开、不会被推出视口。反向返回期间 `.is-returning` 恢复等宽。
- **展开后隐藏左上角文字（2026-11-14）**：卡片展开后只展示封面，左上角的项目名与「N PAGES · EXPLORE」淡出（`.stream-project.is-expanded .stream-project-info` / `:focus-visible`，0.28s），收起时淡入。
- **展开只做中心让位（2026-11-15 改）**：hover 时其他卡片保持原宽被推开、展开卡从**自己的中心**向两侧长大，每张卡先按完全展开时的增宽和左右空间算出最终左移量，再乘以自身宽度过渡进度，最后相加（逐帧按实时宽度计算，与 `flex-basis` 过渡同步）。**展开后不再有任何额外的平移或滚动**：靠屏幕边缘的卡片允许被视口裁切，整排不会为了露出它而整体滑动——这是上一版「展开后再平移一次」被反馈为「跳一下 / 挤压其他卡」的原因，已整段移除。两个上限仍然保留：① 第一张卡左侧没有空间时仅该卡的左移量归零，退化为向右展开；② 右端按完全展开时的剩余空间限制终点（`restingOverflow + fullGrowth - current`），禁止用实时 `scrollWidth` 限制每帧位移。**键盘 `focus-visible` 例外**：展开结束后（`flex-basis` 的 `transitionend`）`revealStreamCard()` 会把流平移到卡片可见位置，且平移量不超过静止态 `stream.max`，保证 Tab 到的卡片不会被留在屏幕外。

### 3.3 公司图标

- 数据字段 `logo: "assets/marks/<id>.webp"`；首页小图与项目页大图共用，项目页显示 64px。**第一段经历的品牌为「抖音」，图标用 `assets/marks/douyin.webp`**（之前用过 `bytedance.webp` 与「字节跳动」文字，2026-11-14 改回抖音；路由 ID 仍是 `douyin`）。
- 无 logo 时回退到字母块（`mark` + `markBg`），保留兜底逻辑。

### 3.4 字号与对比度

- 小号说明文字对比度必须 ≥ 4.5:1（`#8a929e`、`#7d8794`、`#9aa3ae` 等已按此校准，改色需复测）。
- 程序化聚焦标题（`h1[tabindex="-1"]`）不显示焦点框；按钮/链接保留 `:focus-visible` 描边。
- 手写体黄色年份「2016~2026」：`calc(clamp(12px, .95vw, 16px) + 9px)`（手机 `clamp(12px, 4.1vw, 16px)`、横屏 13px）。字体为子集后的 `caveat-600.woff2`（2.5KB，只含 0–9 与 `~`）；这段文案若增加其它字符（如 `年`、`至今`），需要从 `caveat-600.source.woff2` 重新子集，否则这些字会落到 Kalam / 系统手写体回退。
- 品牌字（左上「TANG」）与首页大标题（`#home-title` 两行：**Project Design** / **Portfolio** + 黄色手写年份「2016~2026」；已去掉原先的「Resume &」）当前使用 **Arial 600**：`Arial, "Helvetica Neue", Helvetica, sans-serif`，`font-weight: 600`（Arial 只有 Regular/Bold 两个字重，600 实际会用到 Bold 字形；想真正介于两者之间需换 Helvetica Neue Medium / Inter 等有 500–600 字重的字体）。
- 大标题字号随宽度缩放，保证两行「Project Design / Portfolio」**各自单行**、年份「2016~2026」不压住右侧个人信息：桌面 `clamp(26px, 3.4vw, 64px)`，手机 `clamp(14.8px, 4.6vw, 21px)`，横屏 24px。

### 3.5 响应式断点

- `≤760px`：手机竖屏（项目单列、缩略图栏 72px、经历竖排更紧凑）。**尺寸随浏览器宽度收窄、高度保持**：① 首页封面卡 `--stream-card-width: clamp(190px, 32vw, 210px)`——断点处延续桌面 210px 不再突然变宽，继续拉窄时宽度按 32vw 缩到 190px；作品流高度用 `calc(73% - 47px)` 补偿手机经历信息行较紧凑的约 5px 差异，因此跨过 760px 时封面高度连续（900px 高：417.2→417.3px；844px 高：375.8→376.4px）；② 项目导航页封面卡 `height: 72vh` 固定、`width: min(calc(72vh*.62), calc(100vw-40px))`——拉窄浏览器只收窄宽度，高度不变（760×900 402×648、390×900 350×648、320×900 280×648，无横向溢出）。
- `≤720px 高 且 ≥761px 宽`：矮桌面窗口（紧凑竖排：图标 31、时间 11.5、公司 11.5）
- `≤520px 高`：横屏手机（经历信息退回单行：时间 · 图标 · 公司 · 职位，隐藏团队说明；页脚隐藏）
- 预览页缩略图：宽 > 高时在右侧竖排；宽 ≤ 高（竖屏 / 窄屏，`@media (max-aspect-ratio: 1/1)`）时移到底部横向排列，遮罩改为左右渐隐，切换方向时自动居中当前页。
- 任何改动都要保证：卡片不被屏幕/页脚裁切，信息块不与标题互压。

### 3.6 交互约定

- 路由：`#home` / `#experience/<experienceId>` / `#project/<experienceId>/<projectId>`。
- **无效或禁用路由必须回退**（禁用项目 → 该经历的项目导航页；未知路由 → 首页），并用 `replaceState` 把地址栏规范化，不允许「地址栏与画面不一致」。
- 屏幕切换后焦点移到新屏幕标题（仅在首次渲染完成后生效）。
- **「关于我」弹窗（2026-11-16 改）**：顶栏右侧按钮文案为「关于我」（原「联系」），图标默认旋转 180°（`↗` → 指向左下），打开后转回 0°（指向右上），0.3s 过渡；**首页右上角个人信息（姓名 + 头像）也是第二个触发点**（`button.profile-top[data-contact-toggle]`，hover 只改 `cursor:pointer`，不加任何视觉反馈，focus-visible 有描边）。点开是**居中**的两栏弹窗（`.contact-card`，1080px / 92vw 宽，最高 `min(880px, 100vh - 88px)`）：
  - **左栏**：左上角是 `ABOUT` 小标 + 「关于我」标题（**左对齐**，标题底边距头像 **40px**：`calc(40px - var(--about-side-gap))`，因为左栏是 `gap: 9px` 的 flex 列）；下面是头像、姓名、UI/UX DESIGNER、学历/现职说明、**经验 / 方向 / 现职 / 状态四行**（状态 = 「在职 · 寻找新机会」）、TEL/微信 + E-MAIL，**最底部是「下载 PDF 简历」按钮**（`assets/resume/tangyubao-resume-2026.pdf`，带 `download` 属性、显示 735 KB）。
  - **右栏**：自我介绍（首段常显）+ **可折叠的「能力亮点 3 项」** + 项目经历三段（金山办公 / 京东零售 / 抖音，含起止时间、职位、业务描述）；后两段带**可折叠的「主要职责 4 项」**。折叠统一用 `data-fold` 组件：`.about-fold-toggle` 按钮（`aria-expanded`）+ `.about-fold-panel`（`grid-template-rows: 0fr→1fr` 动画，`inert` / `aria-hidden` 同步，箭头旋转；面板本身挂 `inert`，不要挂在内层列表上）。默认状态：**能力亮点折叠、京东职责折叠、抖音职责展开**。
  - 两栏都可内部滚动，但**原生滚动条隐藏**（`scrollbar-width: none` + `::-webkit-scrollbar { width:0 }`），改用**自绘 overlay 滚动条**：每列外层 `.about-col`（`position:relative`）+ `.about-scrollbar > i` 细条，按 `scrollHeight/clientHeight/scrollTop` 逐帧算高度与位移；**默认 opacity 0，鼠标进入弹窗（`.contact-card:hover .about-col[data-scrollable="true"]`）时 0.32s 淡入**——原生滚动条做不出过渡，只能自绘；内容没超出时 `data-scrollable="false"`、不显示。
  - 背后有 `.contact-backdrop` 模糊遮罩，`aria-modal="true"`、焦点进入弹窗并可 Tab 循环、Esc 关闭并还原到按钮、点遮罩关闭、打开时 `body.is-about-open` 锁滚动；`≤860px` 自动改成单栏（标题占满一行、个人信息横排、简介与经历在下方滚动）。弹窗在 home / viewer 都可用。
- 查看器：滚轮/上下键/PageUp/PageDown 翻页；缩略图 `listbox` + roving tabindex（只有当前项可 Tab）；Ctrl/⌘+滚轮放行浏览器缩放。**一次连续滚动手势只翻一页**：翻页后吞掉同一串间隔 <60ms 的惯性事件（Mac 触控板惯性可延续约 2s），并等 640ms 翻页动画结束；停顿 ≥60ms 才重新接受下一手势，有间隔的鼠标滚轮档位仍可逐档翻页。层叠页同样一次手势只进/退一层（`stackStepLock` 620ms + 相同的滚轮手势锁）。
- 查看器信息条：从左到右「返回（< 箭头）→ 浅色分割线 → 项目名 → 公司·时间段 → 当前页/总页数」，三处文字统一 14px；查看器状态下导航栏隐藏 TEL/E-MAIL（保留「关于我」入口），作品区不再有独立信息行。
- 横向作品流：滚轮/拖拽带阻尼；拖拽后 400ms 内抑制误触点击。
- 首页卡片 → 预览：点击后把卡片封面克隆成固定层，从卡片位置 FLIP 到作品框；在卡片尺寸阶段（约 0–200ms）就把封面溶解为第一页，页面层随扩张逐步还原为完整画面，膨胀结束与预览图同帧交接（交接前后像素 diff 为 0）。`prefers-reduced-motion` 下退化为原有淡入；中途 Esc/返回会清理过渡层。
- 预览翻页：上下滑动/滚轮/键盘/缩略图翻页时，旧页向一侧滑出（位移 -100%，**不做 scale 缩小**——缩小会在页面之间留下 1% 缝隙，浅色旧页滑到深色封底时露出白色接缝），新页从另一侧滑入（±100% → 0、scale 1.02 → 1），640ms `cubic-bezier(.76,0,.24,1)`；新图预加载完成后才启动动画；`prefers-reduced-motion` 直接切换。
- 预览全屏：舞台右上角为胶囊按钮（图标 + 文案「全屏浏览 / 退出全屏」，`aria-pressed` + 动态 `aria-label`）；进入/退出用克隆层几何过渡（460ms），优先 Fullscreen API，不支持或被拒绝时降级 `.is-pseudo-fullscreen`（fixed inset 0、z-index 90）。全屏下隐藏缩略图条与站点导航、舞台 padding 归零，作品按视口最大化铺满屏幕（16:9 屏幕上正好满屏，其他比例保留等比留边）；退出按钮与页码浮在画面上、不占布局（按钮距屏幕底部 10px，页码在右下角），两者在 2.4s 无操作后一起淡出（0.35s），指针/触摸/键盘唤醒；Esc 先退出全屏、再按一次返回上一级，离开预览自动退出。非全屏时按钮放在大图下方独立的 `.artwork-toolbar` 列中（与 `.artwork-frame` 同宽、水平居中），距图片下边缘 16px，随大图尺寸变化，不覆盖图片、不锚定舞台或视口；全屏时该工具栏改为画面底部浮层。
- **点击/全屏翻页手势**：**普通视图与大图模式下，左键单击大图区域 = 下一页/下一层**；全屏时额外支持**右键单击 = 上一页/上一层**（`contextmenu` 先阻止浏览器菜单）。点击链接热区、按钮、视频控件、复合页媒体层、底部「其他项目」面板时不翻页，交由其自身处理；普通视图只有**作品框内**是点击翻页热区，点舞台空白处不翻页。
- **图片防盗（2026-11-16）**：全局拦截 `contextmenu` 与 `dragstart`，命中 `img / video / .artwork-frame / .stream-project / .project-card / .other-project / .media-box / .thumbnail` 时阻止菜单与拖拽保存；CSS 对 `img, video` 关闭 `-webkit-user-drag`、`user-select` 与 `-webkit-touch-callout`（iOS 长按不再弹「存储图像」）。全屏下右键翻上一页的手势挂在 `viewerScreen` 的 `contextmenu` 上，先于全局拦截执行，不受影响；页面空白处的右键菜单保持原样。只能挡 casual 保存，**截图、开发者工具、直接请求图片地址无法阻止**。
- 预览退出：从预览返回首页时，若来源是首页卡片且卡片仍可见，作品图以同样的 660ms 缓动缩回卡片位置；**缩到卡片尺寸之后**，再在卡片尺寸处柔和溶解回封面并交给首页（不允许先换封面再缩放）；卡片不可见时退化为普通淡出。缩略图栏按所在边缘滑出。
- 缩略图导航动效：进入预览时缩略图栏从右侧（竖屏从底部）滑入，退出时向同侧滑出；首页卡片进入时在图片落位后再滑入。
- 缩略图居中：翻页/滚轮时用 160ms 防抖 + 自定义 `scrollTo`，连续翻页或大图加载中不追帧，停止后再平滑居中一次；禁止每次 `showSlide` 直接 `scrollIntoView({behavior:"smooth"})`，否则会出现上下跳。
- 缩略图数量少于 15 张且能在轨道内完整容纳时，右侧纵向轨道上下居中、竖屏底部横排左右居中（`is-short-list`）；放不下时仍从顶部/左侧开始滚动。
- **缩略图资源（2026-11-16）**：`assets/slide-thumbs/` 统一为 WebP（q90，320×180 基线）并额外生成 `*.w240.webp`（q88，240×135）；`<img>` 使用 `srcset` 240/320 + `sizes="120px"` —— 桌面 2× 屏选 240（约 5KB/张），手机 3× 屏选 320；同时 `loading=lazy`、`decoding=async`、`fetchpriority=low`，打开预览时不再与大图抢带宽。
- **页面链接热区**：页面可带 `links: [{ x, y, w, h, href, label }]`（百分比坐标），渲染为作品框内的透明 `<a target="_blank">`；悬停/聚焦显示浅色高亮，点击新窗口打开。翻页/层切换开始时清空、交接完成后重建；全屏下同样可点，且不会触发全屏翻页。详见 §3.11。
- 最后一页其他项目：**只在真正的最后一页（封底页）出现**；底部滑出「其他项目」面板（隐藏时 `visibility: hidden` 且被舞台裁剪，平时不占布局、不影响大图尺寸），按经历顺序（抖音 → 京东零售；金山办公已隐藏，见 §3.1）列出其他可预览项目；卡片从下往上逐个出现（index² 抛物线延迟）；点击用「缩略图 → 大图」克隆层过渡切换到该项目第 1 页；全屏下隐藏；滚轮在面板上横向滚动、不触发翻页。
- 最后一页避让：面板展开时必须为它预留高度——`sizeArtworkFrame()` 用 `otherProjectsReserve()`（`panel.offsetHeight + 14px`）压缩大图可用高度，并按居中公式把 `.artwork-stack` 上移（CSS 变量 `--stack-shift`），保证「大图 + 全屏按钮」整体落在面板上方（按钮距面板 14px）；与面板 550ms 同时动画（`.is-panel-adjusting` 期间给 `.artwork-frame` 加宽高过渡，栈位移本身有过渡）。**面板状态与翻页同时切换**：进入/离开末页时，面板滑入/滑出、作品框宽高过渡（550ms）与栈上移/复位都在翻页开始那一帧一起启动，形成一段连续运动；不再等翻页结束后再缩框，否则封底页落位后会再缩一次、看起来卡顿。`prefers-reduced-motion` 下关闭这些过渡。离开末页/进全屏时 reserve 归零并复位位移。短屏（`max-height: 520px`）面板同时压缩卡片与内边距，避免把大图挤得过小。

### 3.7 动效与过渡规范（全局）

**动效令牌**

- 缓动：展开/进入/全屏 `cubic-bezier(.66,0,.2,1)`；上下翻页 `cubic-bezier(.76,0,.24,1)`；侧栏/面板 `cubic-bezier(.22,1,.36,1)`；内容溶解/淡入淡出 0.18–0.3s。
- 时长：卡片 → 大图 660ms；退出反向 660ms + 200ms 封面溶解 + 180ms 淡出；上下翻页 640ms；全屏放大/缩小 460ms；缩略图栏滑入/滑出 550ms；其他项目面板 550ms、卡片逐个 520ms；控件淡入淡出 0.35s。

**光栅化**

- 横向流整排的位移（`stream.current + stream.shift`，见 `applyStream()`）必须**量化到整设备像素**再写 `translate3d`：用分数像素平移会让合成器每帧重采样整排图层，卡片之间 1px 的缝隙会随亚像素相位闪烁（hover 手风琴平移时最明显）。量化后每张卡的边缘相位固定，缝隙稳定；`devicePixelRatio` 为 2 时步进 0.5 CSS px，肉眼看不出台阶。

**共享元素过渡**

- 任何「卡片 / 缩略图 → 大图」必须用固定克隆层做 FLIP：克隆层从点击项矩形过渡到作品框，内容用两层 img（封面 → 页面）交叉淡入，最后与真实大图**同帧交接**；交接前后截图 diff 必须为 0。
- 交接前克隆层要切到与真实大图相同的全分辨率位图并等待解码，避免空白帧。
- 反向（大图 → 卡片）使用同一路径与曲线反向播放；必须先缩到目标尺寸，再在目标尺寸处溶解回封面，禁止先换内容再缩放。
- 克隆层、隐藏类、过渡计时器必须在 Esc / 返回 / 再次点击时全部清理，不能残留。
- 两层图片交叉淡入时**不得同时降低不透明度**（否则中间帧会透出深色底，出现 3–5 帧的「亮度凹陷」闪动）；必须保持下层 opaque、只让上层淡入（进入：cover 在下、page 淡入；退出：page 在下、cover 淡入）。
- 交接前要等内容溶解完成（≥0.2s）再移除克隆层，避免最后一帧的内容跳变。
- 克隆元素的样式必须在目标屏幕**可见后**读取：屏幕 `hidden`（display:none）时 `getComputedStyle` 的 `transform` 会返回 `none`，据此复制会让克隆封面缺少缩放，交接时封面「跳一下」。反向克隆封面必须复制卡片 `img` 的真实 `transform`/`filter`，并在反向期间用 `.is-returning` 把卡片封面固定为静止外观，保证交接前后一致。
- 反向过渡的目标必须是目标元素的**默认（非 hover）矩形**，不能取 hover 后位置；通过扣除当前 transform 位移得到默认矩形。
- 反向过渡前清理目标的一次性入场动画（`animationend` 后置 `animation: none`），并在过渡期间用 `.is-returning` 抑制 hover 位移；由于卡片本身仍保留正常的 0.7s transform 过渡，hover 的释放/恢复都是缓动的，不允许通过冻结 transition 造成瞬跳。

**全屏**

- 进入/退出全屏必须有几何过渡（克隆层在当前大图矩形与全屏矩形之间 460ms 插值），不允许瞬间切换。
- 全屏控件为胶囊按钮（图标 + 「全屏浏览 / 退出全屏」）：非全屏时居中在大图下方；全屏时浮在画面底部居中、距屏幕底部 10px，页码浮在右下角，两者都不占布局；全屏内 2.4s 无指针/触摸/键盘操作一起自动隐藏，任意操作唤醒，隐藏/显示 0.35s。
- `Esc` 先退出全屏，再按一次返回上一级；离开预览自动退出全屏。

**栏与面板**

- 缩略图栏跟随所在边缘进出：右侧 `translateX(105%)`、底部 `translateY(105%)`，550ms。
- 栏/控件的出现时机只取决于动画进度，**不得依赖网络图片加载完成**（首次进入时缩略图栏应在展开动画结束即滑入，而不是等 4K 大图 onload）。
- 属于大图的控件（全屏按钮等）放在 `.artwork-stack` 末尾的 `.artwork-toolbar` 内（图片之后）：非全屏时与 `.artwork-frame` 同宽、水平居中、距图片下边缘 16px，随容器缩放，不覆盖图片，也不锚定舞台/视口；全屏时工具栏绝对定位在画面底部居中、距屏幕底部 10px，覆盖在作品上。
- 末页过渡期间（面板滑入/滑出 550ms）按钮可能短暂压在面板上方：`.artwork-toolbar` 需 `z-index` 高于面板（面板 6 / toolbar 7）且 `pointer-events: none`（按钮自己 `auto`），保证动画中按钮可点、面板卡片不被拦截。
- 底部「其他项目」只在最后一页出现；隐藏态用 `visibility: hidden` + 父级 `overflow: hidden` 裁剪，平时不得占据布局或改变大图尺寸；**末页展开时**必须预留其高度（见 §3.6 最后一页避让），让大图与全屏按钮整体位于面板上方，不允许互相重叠。
- 列表项逐个出现：从下往上，延迟按 `index²` 抛物线递增（如 2 项为 60ms / 210ms）。
- 面板内项目点击同样走「缩略图 → 大图」克隆层过渡。

**降级与验收**

- `prefers-reduced-motion: reduce`：关闭位移/缩放/克隆层动画，保留瞬时切换。
- 验收：8 个基准视口 + 旋转；无 JS 报错、无横向溢出、无残留克隆层/类名；关键交接用 screencast 逐帧对比像素 diff。

### 3.8 复合页（PPT 背景图 + 视频框）

- **形态**：一页 = 一张 PPT 导出的 16:9 背景图 + 叠在背景上的 1..n 个视频框；视频与这一页绑定，翻页时整页一起走。
- **数据**：`{ type: "composite", src, variants, background, thumb, alt, overlays: [{ kind: "video", id, label, src, poster, box: { x, y, w, h }, fit, radius, radiusCorners?, objectPosition?, muted, loop, autoplay, soundHint?, silent? }] }`；`silent: true` 表示这条录屏没有音轨（不显示静音按钮、不弹提示）；**不再使用 `controls` 字段**（原生控件已换成站点自己的控制条）；`src` 是背景 + poster 预合成的预览图（用于统一翻页/克隆层），`background` 保留原始背景；`radiusCorners` 可分别设置四角，`objectPosition` 控制媒体裁切焦点。旧图片页零迁移。
- **定位**：`box` 用百分比（相对整页），`radius`/`shadow` 用「页宽的百分比」——`sizeArtworkFrame()` 把页宽写入 `--frame-unit`，CSS 用 `calc(var(--frame-unit) * var(--media-radius))`。实测 6 个视口 x/y/w/h 与清单完全一致、圆角随页宽 2.7→4.1px 等比缩放。
- **播放（2026-11-15 改为自动播放 + 站点自控）**：视频页进入/翻到即**自动播放**，且**默认静音**（浏览器只允许静音自动播放，所有视频数据 `muted:true`）；多视频页按 `box.x` **从左往右依次播放**——第一个 `ended` 后自动接第二个（`mediaState.queue`），全部播完后回到「大 ▶ 重播」状态。未播放时只有 poster + 居中 ▶（`<video>` 无 `src`，零流量）；点击 ▶ 或画面才注入 `src` 播放。**控制条是站点自己的**（`.media-controls`：播放/暂停、进度条、静音开关），不再用原生控件——原生条在 200–300px 宽的手机框里挤成一团、也没法从 CSS 精确对齐提示气泡；`<video>` 只负责播放。静音开关会记住这次选择（`mediaState.soundOn`），后续视频尝试带声音播，被浏览器拒绝则退回静音。**同一页只播一个**，点另一个会把前一个暂停并复位。**loading 只有一个**：开始播放时立刻隐藏大 ▶，只留中央转圈（避免 ▶ 圆底和转圈叠在一起）。**取消静音一次点击生效**：带音轨的视频在静音状态时控制条常显（取消静音是仍需完成的操作），点一次静音按钮会同时 `video.muted=false`、`volume=1` 并在同一手势里补一次 `play()`（WebKit / 微信里自动播放过的静音视频需要这次 play 才真正出声）；取消静音后控制条恢复 2.6s 自动隐藏。控制条隐藏时点击画面底部控制条区域只会唤出控制条、不会误触暂停；纯静音录屏（`silent`）没有静音按钮，控制条仍自动隐藏。离开页面/退到别的屏会暂停并销毁。
- **翻页与进出场**：视频页与其他页统一使用 640ms `translateY` 上下翻页。转场期间隐藏 overlay canvas、使用预合成 `src` 预览图（背景 + poster）参与滑动/克隆层；转场结束后再显示 canvas。这样既保持全局滚动一致，也不会移动 `<video>`。
- **播放图标**：所有视频的居中播放按钮为半透明黑色玻璃圆底（`rgba(8,10,14,.56)` + `backdrop-filter: blur(12px)`）+ 标准白色播放三角形（Heroicons solid play），三角形轻微右移（`margin-left:4%`），视觉上居中平衡。
- **声音提示**：**只有「个人AI转型实践」第 6 页那条带音轨的录屏出提示**（数据里 `soundHint` 只写在它的 overlay 上）；抖音的 5 条屏幕录制只有视频轨，静音也没声，所以标 `silent: true`、控制条不显示静音按钮、也不弹气泡。提示在静音播放时浮出「注意检查电脑音量后，可取消静音播放」，7 秒后淡出；取消静音、暂停、播放结束时立即隐藏；每页只提示一次。气泡挂在 `.slide-canvas` 上（媒体框 `overflow:hidden`，窄框会裁掉气泡），`showSoundHint()` 直接量**静音按钮的矩形**来定位：气泡右边缘对齐按钮右边缘、底边在按钮上方 8px、尾巴中心 = 按钮中心（`--media-hint-tail`），所以任何框宽/DPR 都精确对齐；`pointer-events:none`。
- **清理**：离开页面 / 退出预览时 `stopSlideMedia()` 暂停并把控制条、大 ▶、提示气泡复位，再销毁 `<video>`（`pause()` + 移除 `src` + `load()`）；实测翻走后 `<video>` 元素 0 个、`[data-slide-canvas]` 隐藏。视频框内的点击不再被 640ms 翻页滑动手势误判（`artworkFrame` 的 `pointerdown` 在捕获阶段忽略 `.media-box` 内的手势）。
- **缩略图**：背景图 + 蓝色 `▶` 角标（多个视频显示数量），`aria-label` 追加「（含视频）」。
- **视频铺满**：视频/ poster 的 `object-fit` 必须是 `cover`，让画面填满手机框；`.artwork-frame img` 的全局 `contain` 会覆盖普通 `.media-poster` 规则，必须用 `.artwork-frame .media-poster/.media-video` 这类更高特异性选择器修正，否则框内会出现黑边缝隙。
- **顶部对齐 + 直角底部**：其他项目第 3 页、抖音AI封面第 14 页的视频都设置 `objectPosition:"top"`，只保留上方两个圆角（`radiusCorners { tl/tr: …, br/bl: 0 }`），底部被媒体框直接裁切；预览图也按同样的 top 裁切、上圆下方生成。`objectPosition` 只在录屏比框更窄（`cover` 需要纵向裁切）时才影响对齐，第 15 页的三个框是横向裁切，不需要。
- **当前视频页**：
  - 抖音其他项目第 3 页（`other/01-preview.jpg`）：1 个视频框 `x 8.57 / y 25.29 / w 20.71 / h 67.09`，`objectPosition: top`、上方圆角 1.6 / 下方 0，接 `other-37-demo.mp4`（来源 `37.mov`）；
  - 抖音AI封面第 14 页（`ai-cover/14-preview.jpg`）：1 个视频框 `x 8.906 / y 30.679 / w 18.594 / h 69.321`，`objectPosition: "top"`、上方圆角 1.06 / 下方 0，接 `ai-cover-39-demo.mp4`（来源 `对应20240539.mov`）。**框坐标按 2026-12-09 新版 `14.jpg` 的手机边框内沿实测**（图内横向 513..1583、内沿顶 994，画布 5760×3240；框高改为到页底 3240，避免超出画布 22px）：录屏是 592×1280，比框更窄，默认居中的 `cover` 裁切会把顶部状态栏挤出边框；用 `objectPosition: "top"` 让录屏顶边贴住边框内沿；
  - 抖音AI封面第 15 页（`ai-cover/15-preview.jpg`）：3 个视频框 `x 29.774 / 52.205 / 74.635`、`y 33.272`、`w 17.743 / 17.76 / 17.76`、`h 66.728`（到页底），分别接 `ai-cover-step-1/2/3.mp4`（来源 `20240540-1/2/3.mov`）；三框只保留上方圆角 1.3、下方 0，底部由页面裁切；
  - 个人AI转型实践第 6 页（`assets/demo/ai-reading-01-preview.jpg`）：1 个视频框 `x 41.02 / y 33.01 / w 52.45 / h 54.35`，接 `ai-practice-demo.mp4`（源 `IMG_6245.mov`，带 AAC 音轨）与 `ai-practice-demo-poster.jpg`；自动播放、默认静音，静音时显示声音提示；
  - 抖音 5 条视频为 592×1280 H.264 + 592×1280 JPEG poster（无音轨）；个人实践视频为 1920×1080 H.264 + 1280×720 poster（带 AAC 音轨）。**所有视频都自动播放、默认静音**（浏览器策略要求），用站点自己的控制条取消静音即可发声。
- **产出方式**：本地放置编辑器 `.qa/media/compose.html`（工作区辅助文件，不提交）拖入背景图与视频 → 拖动/缩放框 → 自动截 poster → 导出 slide 对象粘进 `script.js`；视频先转 720p 竖屏 H.264（≤12 MB/条）。
- **改写视频源**：`overlays[].src` 支持相对路径或绝对 URL，换托管只改前缀，其他代码不动。
- **PNG 图层**：`overlays[].kind: "image"` 渲染为绝对定位 `<img>`，用同一套百分比体系；支持 `z`（层级）、`opacity`、`fit`（默认 `contain`，保留透明边距）、`radius`；图层 `pointer-events: none`，不会挡住压在它下面的视频按钮。
- **分层 PPT 的两种对齐方式**：① **整页分层导出**（PPT 里每一层单独导出成一张全画布 PNG，含透明）→ 每层 `0 / 0 / 100 / 100` 按顺序叠放即自动对齐；② **裁切导出**（PNG 只含元素本身）→ 用 `.qa/media/compose.html` 拖动定位，或把 `.pptx` 交给 `.qa/media/pptx2layers.py`，从 `slideN.xml` 的 `a:off / a:ext` 读取精确坐标（EMU → 百分比，支持组合与嵌套），再用 `--out --copy` 把媒体导出。实测构造样本：两张独立图 10/10/20/20、50/50/25/25，组合内图片 10/10/20/20，全部精确命中。

### 3.9 高清与加载策略（响应式图片）

- **原图母版不动**：`assets/works/bytedance/*` 保留原始 3840×2160 PNG（以及 JD/金山历史 4K PNG；京东数坊第 37 页母版已删除），任何优化都不覆盖母版。
- **派生变体**：每页生成 `w960 / w1280 / w1920 / w2560` 四档 WebP（q95，视觉近无损）+ `w3840`（q85，3840 宽），放在原图同目录；JD/金山页在 `唐尉保作品集2_files/` 下同样生成，封面（`assets/thumbs/*.jpg`，3200 宽母版）也有 w3840。生成脚本在本机 `.qa/gen-large-variants.py`（工作区辅助文件，不入库）。
- **运行时选择**：`pickSlideSource()` 计算「作品框 CSS 宽度 × min(devicePixelRatio, 2)」，选最小够用的变体；超过最大变体（3840）时用它上采样（阈值 1.7× = 6528 设备像素），**不再回退 2–8MB 的原 PNG**。典型档位：1440@2x（框 1233 → 2466）用 2560；1920@2x（框 1643 → 3286）用 3840；2560@2x / 5K（框 2283 → 4566）用 3840；5K 全屏（5120）仍用 3840（上采样 1.33×）。
- **预加载**：可见页**优先**——`showSlide` 只加载当前页；等当前页 `decode()` 完成（初始进入在 `markArtworkReady`、翻页在动画启动前）再 `warmViewerNeighbors()` 预热相邻页。**初始进入与翻页都只预取下一页**（visited 页已进 HTTP 缓存，`-1` 只会和可见图抢带宽）；另外仅当链路快时再补 `-1` 与 `+2`（`+2` 延后 900ms）。**慢链路判定**（`linkIsSlow`，2026-11-24 加）= `navigator.connection.saveData` / `2g|3g` / 导航 `responseStart > 1500ms`，命中时不做 `-1/+2`、悬停卡片也不预取、`saveData` 时完全不预取。`warmSlideImage()` 的预取图带 `fetchPriority = "low"`，预热后立即 `decode()` 并用 LRU(4) 保住已解码位图。
- **首图预加载与优先度（2026-11-16，2026-11-24 改）**：index.html 的 `<link rel=preload>` 已移除（与运行时 `sizes` 不一致，实测同一封面下载两次）；首卡仍 `fetchpriority="high"`，脚本渲染后立即请求。查看器大图 `<img data-main-artwork>` 加 `fetchpriority="high" decoding="async"`。**Page 1 复用卡片位图**：`placeArtwork(slide, true)` 的初始进入先用首页/项目卡上已解码的 16:9 封面 URL（`cachedCoverSource()`，排除竖版 crop）立即出图，再由 `refreshArtworkResolution()` 静默换成 3840/2560 档——卡片→预览的克隆层也用同一 URL（`startViewerEntry` 的 `reuseCover`），交接像素一致，且不会因为等一张更大的新图而卡住 660ms 展开动画。
- **全屏/窗口变化**：`refreshArtworkResolution()` 在 resize、进入/退出全屏、图片加载完成后重新选档；尺寸变大升级、变小降级，不重复请求同一 URL。
- **渐进占位**：首次进入/直接加载时用 320×180 轨道缩略图作为 `.artwork-frame` 背景（`setArtworkPlaceholder`），大图就绪后清除，避免白屏；**翻页过程中不再改占位背景**，避免额外重绘。
- **占位不能平铺**：占位缩略图必须 `background-size: cover` + `background-repeat: no-repeat` + `background-position: center`；后面的 `.artwork-frame` 简写会把它们重置，需在 CSS 末尾再次声明（并在 JS 内联设置），否则硬刷新时 320×180 缩略图会平铺成“一屏很多图片”。
- **翻页不闪屏**：翻页期间不得把当前图层压暗（旧实现加 `.is-loading` 会把图降到 15% 不透明度）；必须等实际 `<img>` 的 `decode()` 完成后再启动位移动画，且新图在动画开始前已放到画面外，慢解码时旧图保持完整可见。
- **加载遮罩（loading veil，2026-11-16）**：大图未就绪时 `.image-loader` 覆盖作品框，用 `backdrop-filter: blur(22px)` + `rgba(9,12,17,.24)` 把下方的占位缩略图/上一页整体虚化，中央叠一枚半透明黑色玻璃圆底 + 白色 spinner（与视频播放按钮同一套玻璃语言，浅色/深色页都清楚）。**出现在加载超过 220ms 之后**（`ARTWORK_LOADER_DELAY`，快缓存翻页不闪现），一旦出现至少保持 300ms（`ARTWORK_LOADER_MIN_VISIBLE`，避免阈值附近只闪一下）；大图 `decode()` 完成后淡出 0.32s，且必须在 decode 之后才移除。切页/退出查看器用 `clearArtworkLoading()` 立即收掉，不把模糊带进转场。`.image-loader` 的 z-index 为 4（links 3 / canvas 2 / 工具栏 7）。
- **缓存**：变体与原图同目录、同 URL 规则；替换图片时保留同名变体或重新生成，避免旧缓存。
- **2026 图库单页更新**：设计稿在 `2026 作品材料/作品网站图库/` 下按项目分目录维护（iCloud，16:9，5760×3240 JPEG，文件名即图库页号）。替换时取对应页 → 转 3840×2160 PNG 母版（沿用 `<原页号>.png` 命名）→ 重生成 960/1280/1920/2560 WebP q95 变体与 320×180 / 240×135 WebP 缩略图；只动该页，其余页不重导。站内页号会因合并页整体前移，图库页号 → 站内页号的当前映射见 §3.10「当前使用」（例：图库 `21.jpg` 现为站内第 11 页）。
- **深链/硬刷新首屏**：`<html class="is-booting">` + 内联 CSS 先隐藏所有 `[data-screen]`，等 `handleRoute()` 完成后再移除；初次渲染的 inactive 屏幕立即 `hidden`，避免刷新查看器时先绘制首页卡片网格。

### 3.10 滚动叠加页（stack）

- **形态**：一页 = 一张基础图 + 若干张覆盖层；滚轮/键盘/滑动向下时，下一层在**原位置渐隐渐现**（不做位移、不缩放）盖住当前层，向上则反过来；到首/末层后再滚动才切换上一页/下一页。
- **进入即初始态**：无论从上一页向下还是从下一页向上进入叠层页，进入后都停在第 1 层（基础层），层进度不跨页保留；缩略图仍显示最终层。
- **数据**：`{ type: "stack", src, variants, thumb, alt, layers: [{ src, variants, alt }] }`；`src` 是基础层（进入页），`layers` 按顺序叠放；**缩略图使用最后一层（最终状态）**，层图沿用响应式变体与预加载。
- **动效**：每层 480ms `cubic-bezier(.4,0,.2,1)` 原位 `opacity` 交叉淡化；旧层放在 `ghost` 上淡出、新层先 `decode()` 后置于其下，全程无位移、无空白帧；页面计数在层切换期间保持不变；`prefers-reduced-motion` 直接切换。
- **当前使用**：抖音创作服务平台把「7–11」「13–16」「17–20」「25–26」四组合并：站内第 7 页（5 层）、第 9 页（4 层）、第 10 页（4 层）、第 15 页（2 层），项目总页数 35 → 24。开场 6 页按图库 1、2、5、3、6、4 排列（图库页号 → 站内页号：1→1、2→2、5→3、3→4、6→5、4→6）；其后 7–11 → 7；12 → 8；13–16 → 9；17–20 → 10；21–24 → 11–14；25–26 → 15；27–35 → 16–24。
- **验收**：第 7 页向下 4 次、第 9 页向下 3 次、第 10 页向下 3 次、第 15 页向下 1 次到最终层，页码保持不变，画面原位淡化、无上下滑动；从前后任意方向重新进入这四页都回到首层；缩略图分别显示图库 11 / 16 / 20 / 26 的最终状态；移动端、全屏、翻页预加载正常。

### 3.11 页面链接热区（links）

- **数据**：页面对象可带 `links: [{ x, y, w, h, href, label }]`，`x/y/w/h` 为相对作品页的百分比，与复合页 overlay 同一坐标系；可选，旧页零迁移。
- **渲染**：`renderSlideLinks()` 在 `.artwork-links` 图层生成透明 `<a target="_blank" rel="noopener noreferrer">`，`title` / `aria-label` 取 `label`；悬停/聚焦显示浅色高亮（`focus-visible` 换成蓝色描边），键盘可 Tab 聚焦。
- **生命周期**：`placeArtwork()` 与页切换交接完成时重建；`resetArtworkLayers()`（翻页/层切换开始时）立即清空，避免旧页热区在过渡过程中残留可点击。
- **当前数据**：「个人AI转型实践」图库第 1–4 页（站内第 1–4 页）图片里印刷的产品体验地址，热区按页固定百分比对准该行文字，指向 `https://tranquil-harmony-production-e442.up.railway.app/dashboard`；第 5 页（iOS 实践）与第 6 页（复合视频页）没有热区。
- **验收**：四页热区与印刷 URL 对齐；悬停出现高亮、点击在新窗口打开产品，当前页不翻页；全屏下同样可点，点热区不触发全屏翻页。

### 3.12 结尾封底页（back cover）

- **形态**：每个项目的最后一页改成「作品封面」文件夹里的设计稿封底 `封底.jpg`（5760×3240）：深色 THANKS 页，「唐尉保 · UI/UE DESIGNER」与 `TEL：189113300923 ｜ E-MAIL：834316142@qq.com` 已印刷在图片里。站内导入为 3840×2160 PNG 母版 `assets/works/back-cover.png` + `.w960/.w1280/.w1920/.w2560.webp`（q95）+ `.w3840.webp`（q85）+ 320×180 缩略图 `assets/slide-thumbs/back-cover.webp`，六个项目共用同一张。
- **注入方式**：`script.js` 在「封面即第 1 页」归一化之后给每个有 slides 的项目 `push` 一份 `BACK_COVER_SLIDE`（`closing: true`），因此它永远是最后一页；项目卡片上的「N PAGES」用 `contentPageCount()` 排除 `closing` 页（如抖音创作服务平台仍是 24），查看器页码包含它（25 / 25）。
- **查看器接入**：这是一张普通图片页，没有任何特殊分支——预加载、响应式选档、640ms 上/下滑动、缩略图、全屏、`links` 热区全部沿用已有逻辑，进入/离开封底的转场与其它页完全一致。
- **联系方式**：图片上的 TEL / E-MAIL 用 `links` 百分比热区叠成真实链接（`tel:+8618911300923` / `mailto:834316142@qq.com`），点击不翻页，全屏下也可点。
- **缩略图**：直接使用封底的 320×180 缩略图，与大图一致。
- **末页「其他项目」面板**：只在最后一页（封底）出现；面板滑入/滑出、作品框缩放与栈位移和翻页动画同帧开始（见 §3.6 最后一页避让），避免封底落位后再缩一次的卡顿感。

### 3.13 埋点与数据看板

- **定位**：站点仍纯静态、零依赖、无构建；`analytics.js` 是唯一新增运行时文件，`analytics/` 是独立数据层。埋点调用都经 `track()` 空值保护，analytics.js 被拦截/失败不影响页面；不得为埋点引入第三方 SDK。
- **口径**：会话 30 分钟无操作即新会话；查看器以 `viewer_id` 的「打开→离开」为单位聚合页面深度/停留/跳出；曝光 = 卡片 ≥50% 可见 500ms 且每页加载去重；简历下载记录的是点击意图。完整事件表见 `analytics/README.md §3`。
- **隐私**：无 Cookie、不存 IP/UA/指纹/输入内容、不接第三方；仅匿名 `vid`/`sid`/白名单 props；DNT/GPC 默认关闭；保留 180 天。看板令牌只走 Authorization/sessionStorage，禁止写入公开链接或仓库。
- **本地隔离**：`file://` 与 `localhost` 默认不启用（不发请求、不写队列），避免站主调试污染线上；自动化验收用 `?analytics_endpoint=<collector>` 显式开启。改 `analytics.js`/`script.js` 时同步提升 `?v=`。
- **打开成功率探针**：`index.html` 里的内联小脚本独立上报 `boot_start / boot_ready / boot_fail`（不依赖 analytics.js，业务脚本 404/超时也能统计）；就绪判定 = 不再 `is-booting` 且首页有卡片/查看器已激活；10s 超时、`script.js` 加载失败、JS 错误分别记录；本地预览默认跳过。不得把它改成依赖主脚本或第三方 SDK，也不要在探针里采集额外个人信息。
- **加载性能**：`page_load` 记录 load/DOM/传输/图片体积/请求数；`web_vitals` 记录 LCP/FCP/CLS/INP/TTFB；`artwork_load` 记录作品页图片选图→解码耗时（phase 分 initial/turn，不含 640ms 翻页动画）。聚合输出 `boot`、`artwork`、`resource_errors` 与 `vitals/load` 的 p75；看板「打开成功率 & 加载性能」板块消费这些字段。
- **访问地域**：Worker 从 Cloudflare 边缘取粗粒度地域并写入 D1（`0002_geo` 新增 `region/city/continent`；`0003_asn` 新增 `asn`/`as_org`）；**原始 IP 不落库、不写日志**，客户端也不发送地域。聚合按会话去重输出 `geo`（国家/省州/城市），看板「访问地域」板块消费。城市精度受 Cloudflare 边缘库限制，可能为空。
  - **口径**：地域是**上报那一刻出口 IP** 的归属，不是访客所在地——挂 WARP / VPN / 代理的访问会显示成出口节点所在国（实测站主自己的网络出口是 Cloudflare WARP：US San Jose / JP Tokyo / SG，于是 55 个会话全部记成 JP/US/SG、0 个 CN，这是「准确但不代表真实所在地」）；切换网络后批量上报的事件也可能记到新出口。
  - **疑似代理出口（2026-11-18 加）**：`summary.js` 用 ASN 白名单（Cloudflare 13335、AWS、Google、Azure、DigitalOcean、Vultr、OVH、Hetzner、Oracle、阿里云、腾讯云、M247 等）+ 运营商关键字（cloudflare/warp/vpn/hosting/datacenter…）判定，输出 `geo.proxy_sessions`、每个国家/省州/城市的 `proxy`/`residential`、以及 `geo.proxy_orgs`。看板：多一个「疑似代理出口」统计卡；国家/省州/城市条形图里代理部分用**橙色叠加段**（hover 有详细数字，不塞长文案避免裁切）；下方列出出口运营商。旧版 Worker 无这些字段时看板显示「部署 0003 迁移后开始记录」，不报错。

- **数据端**：`analytics/summary.js` 是唯一聚合实现（Worker/本地共用），看板只读 `/api/summary` 的 `{current, previous}`；新增作品同步 `PROJECTS` 注册表。改事件按「analytics.js → script.js → summary.js → dashboard.html → generate/make-sample → verify-summary」顺序执行并跑 `node analytics/tools/verify-summary.mjs`。
- **运维**：`cd analytics/worker && wrangler deploy`；D1 备份 `wrangler d1 export`；删访客数据 `DELETE FROM events WHERE vid=…`；保留策略由 cron 清理；`workers.dev` 国内不稳时绑定自定义域名。

## 4. 工作流规则（每次改动必须执行）

1. 启动本地预览（8099），在基准视口逐一看：1920×1080、1440×900、1280×800、1024×768、768×1024、390×844、320×568、844×390。
2. 检查四件事：卡片是否裁切/溢出、文字是否互压、图片是否 404、控制台是否报错。
3. 跑自动化回归（若 `.qa/` 存在）：`node .qa/run-qa.mjs`、`node .qa/verify-fixes.mjs`、`node .qa/measure-home-layout.mjs`、`node .qa/measure-projects.mjs`。要求：无 JS 报错、无失败请求、卡片 `cardClipped` 为 0。
4. **记录**：改动完成后在本文档 §6「变更记录」追加一条（日期 + 改了什么 + 为什么），重大设计决策写进 §3，避免下次重复讨论。
5. 提交信息用中文，写清「改了什么 + 为什么」；提交前确认没有把 `.qa/`、`design-guides/`、`preview/` 等辅助内容带进仓库。
6. 不引入构建工具/框架依赖；保持静态、可直接部署。

## 5. 已知事项 / 待办

- 平板竖屏（768–820 宽）时项目卡被拉成 0.25–0.38 的超窄长条，封面裁切严重 → 建议给 `.project-card` 限制最大宽高比（如不超过 1:2）。
- 图片防盗只挡右键/长按/拖拽这类 casual 保存：截图、录屏、开发者工具、直接请求 `assets/` 地址仍能拿到原图。真要限制需要服务端鉴权或把大图切块/加水印，纯静态站点做不到。
- 封面（`assets/thumbs/`）允许压缩，当前为 3200×1800 JPEG q84，约 370–670 KB/张（五张在流合计约 2.4 MB；金山封面保留但首页不请求）；作品内页保留原始分辨率母版，同时提供 960/1280/1920/2560 四档 WebP q95 + 3840 档 WebP q85 变体；查看器按屏幕需要加载（1440@1x ≈ 1280w、1440@2x ≈ 2560w、2560@2x/5K 与 5K 全屏 ≈ 3840w），**不再回退 2–8MB 的 PNG 母版**（母版只在目标超过 3840×1.7 ≈ 6.5K 设备像素时使用）。
- 有 11 个历史遗留、已无引用的 CSS 类（`card-enter`、`company-row`、`experience-card`、`experience-media`、`experience-projects`、`experience-timeline`、`project-caption`、`role-meta`、`timeline-line`、`timeline-shell` 等）可清理。
- DIN Alternate 仅 macOS 系统自带，Windows/Android 会回退 Helvetica/Arial；若要求跨设备完全一致，需要打包 webfont（注意授权）。
- 项目导航页左侧公司信息顺序仍是「图标 → 时间 → 公司」，首页是「时间 → 图标 → 公司」；如需统一可再调。
- 复合页视频托管未定：个人实践演示视频 `assets/video/ai-practice-demo.mp4` 约 9.8 MB，其他 5 条视频在仓库；正式上线前决定「留仓库 / 迁 Cloudflare R2 / 迁 OSS / GitHub Releases 直链」。
- 复合页只实现了 `play: "click"`；`enter`（进入即播）/ `hover`（悬停预览）两档数据字段已留，渲染逻辑未实现。
- 复合页现挂在「个人AI转型实践」项目第 6 页：背景为 `assets/demo/ai-reading-01.png`（亲声伴读 · iOS 端 AI 开发实践），视频框 `x 41.02 / y 33.01 / w 52.45 / h 54.35`、`radius 1`；视频已替换为 `IMG_6245.mov` 转码的 `assets/video/ai-practice-demo.mp4`（1920×1080 H.264 + AAC 160k），点击播放有声音。
- 新增视频页：抖音其他项目第 3 页（1 框）、抖音AI封面第 14 页（1 框）、第 15 页（3 框）；映射分别为 `37.mov`、`对应20240539.mov`、`20240540-1/2/3.mov`。
- 视频自动播放、默认静音；站点的控制条上有静音开关，取消静音后可正常出声（个人实践视频已带 AAC 音轨；其余 5 条抖音屏幕录制源视频只有视频轨，取消静音也无声音）。
- 该真实页面已归入「个人AI转型实践」项目（抖音经历下第 4 个项目的第 6 页），不再占用「抖音创作服务平台」的页码。
- 抖音创作服务平台已把图库 7–11、13–16、17–20、25–26 页分别合并为叠层页（站内第 7 / 9 / 10 / 15 页，层间原位渐隐渐现、每次进入从首层开始、缩略图取最终层），项目总页数 35 → 24；其余页按 §3.10 的映射顺延。
- 金山词霸已按 `作品网站图库/金山办公/` 更新为 10 页：C端 30 / 31 / 32 / 33 / 34 / 35 / 37 / 38 / 40 / 41；旧 C端 36 / 39 / 43 不再进入数据，旧资源仍保留在 `唐尉保作品集2_files/`。
- 页内图片左下角的 `TANG WEI BAO` 水印是设计稿导出时烧进图片的（设计稿里就是这个名字）；站内可见文案已统一为 `TANG YUBAO`（页脚），如需图片水印也同步，需要重新导出设计稿后再入库。
- `assets/demo/ppt-demo.png` + `assets/slide-thumbs/demo-01.webp` 保留为 `.qa/media/compose.html` 的默认测试素材，不在站点里引用。
- 占位项目（抖音分成 / 抖音精选 / 黄金眼 / 小米邮箱 / WPS Office）已从数据里移除；`disabled` 兜底与未知项目回退逻辑保留，`#project/douyin/douyin-revenue` 现在回退到该项目导航页。
- PNG 图层已在代码与编辑器里跑通，但**还没接过真实的分层 PPT**；真实 `.pptx` 到手后先用 `.qa/media/pptx2layers.py` 对一遍坐标再入库。
- 京东数坊第 37 页已于 2026-11-19 移除：项目与其余 36 页 + 封底保留，卡片显示 36 PAGES、查看器 37 页；仅第 37 页的母版/变体/缩略图（7 个文件）删除，封面与「关于我」履历不变。详见 §6.10。
- 埋点已上线：`index.html` 的 `portfolio-analytics-endpoint` 指向 `https://tangyubao-analytics.tangweibao.workers.dev/collect`；Cloudflare Worker + D1（`tangyubao-analytics`，uuid `422352f9-91df-44b9-bbd8-f62df30dedf8`）已于 2026-11-16 部署并验证（`/health` 200、无令牌 401、测试事件入库后清理、`/api/summary` 正常）；`0002_geo` 迁移已应用，D1 增加 `region/city/continent` 列（由 Cloudflare 边缘写入，不存 IP）。
- 看板令牌不写入仓库，本机保存在 `analytics/local/.data/dashboard-token.txt`（已 gitignore）；本地 `file://` / `localhost` 预览默认不上报，需显式加 `?analytics_endpoint=…`（或 `?analytics_force=1`）才会走线上 collector。
- 「访问地域」当前显示 JP 55% / US 29% / SG 16%、没有 CN：**不是统计错误**，是站主网络走 Cloudflare WARP（出口 `104.28.x.x`，San Jose/Tokyo/Singapore），看板记录的是出口 IP。**2026-11-18 已部署**「疑似代理出口」识别：D1 用 `ALTER TABLE` 加了 `asn`/`as_org` 两列并补登 `d1_migrations`（0001–0003），Worker 升到 **1.2.0** 后 `/collect` 写入 `cf.asn`/`cf.asOrganization`；验收：测试事件（本机 WARP 出口）入库为 `country=US / San Jose / asn=13335 / as_org=Cloudflare, Inc.`，`/api/summary` 的 `geo.proxy_sessions=1`、`proxy_orgs=[Cloudflare, Inc.]`、US 的 `proxy=1`，随后已删除测试事件（0 条残留）。**历史 3,384 条事件没有 ASN，不会被标代理**，代理标记只对部署后的新访问生效；站主用当前网络打开一次作品集即可在「访问地域」看到「疑似代理出口 / Cloudflare, Inc.」。
- 看板 `/api/summary` 的 Worker 查询是 `ORDER BY ts ASC LIMIT 30000`（60 天窗口）：事件超过 3 万条时会先截断**最旧**的一段，最新数据反而进不来（`meta.truncated` 会置 true，但看板没有显式提示）。建议改成 `ORDER BY ts DESC` 取最新再反转，并在看板提示截断；属未部署改动，下次 `wrangler deploy` 时一并处理。
- `analytics/dashboard.html` 会随 GitHub Pages 公开（`noindex`），但不含真实数据；示例数据 `analytics/sample-summary.js` 是合成的，不能对外当业务结论。
- 首屏图片已响应式（封面 16:9 WebP 640–2560 + 竖版裁切 crop0.8 720/960/1280，按卡片实际裁切比例选图）；Caveat 手写体已子集化（51KB → 2.5KB）；预览缩略图已 WebP + 240/320 `srcset`；预览首图直接加载 2560，加载期间显示既有「模糊遮罩 + spinner」，不再插入 1280 过渡（避免首屏发糊）。剩余可继续：① 变体改 AVIF（再省 25–35%）；② 国内访问把 `assets/` 放 Cloudflare R2 自定义域名或其它国内可达 CDN（GitHub Pages 走 Fastly，跨境 RTT 是剩余最大变量）；③ Service Worker 预缓存首屏资源，改善复访。详见 `analytics/体验分析报告.md`。
- 埋点口径的已知局限（下载点击≠保存成功、DNT 不上报、无跨设备、会话 30 分钟上限、封底页计入总页数等）集中写在 `analytics/体验分析报告.md §7`，对外解释数据时以此为准。

## 6. 变更记录（主题合并）

> 本节只保留仍然有效、会影响全站设计或后续开发方式的结论，不记录逐次试改、局部修补、重复验证数据和已撤回方案。具体参数以 §3 为准，当前遗留事项以 §5 为准。后续只有新增或改变全局规则时才更新本节；一般内容更新与单点修复不再追加流水账。

### 6.1 信息架构与内容基线

- 站点保持纯静态、数据驱动的三屏结构：主页作品流、经历项目导航和作品查看器；内容统一从 `script.js` 的 `experiences` 维护。
- 第一段经历的展示品牌为「抖音」，但历史路由 ID `douyin` 保持不变，避免破坏已有链接。
- 抖音经历当前包含「抖音创作服务平台」「抖音AI封面」「抖音其他项目」「个人AI转型实践」四个真实项目；京东数坊保留一个真实项目（36 页，第 37 页已于 2026-11-19 移除），金山办公（金山词霸）数据保留但 `hidden: true` 不上站（见 §3.1 与下方 2026-11-19 条）；已移除的占位项目不再展示，但禁用项目和坏路由的兜底逻辑继续保留。
- 「抖音其他项目」共 5 页：第 1 页为新增的「抖音其他项目」总览图（`other/00.png`），后续依次为原第 3、1、2、4 页。
- 「抖音创作服务平台」共 24 页：图库第 7–11、13–16、17–20、25–26 页分别合并为站内第 7、9、10、15 页的叠层页（层间原位渐隐渐现、进入从首层开始、缩略图取最终层），其余页顺延，映射见 §3.10。
- 站点可见品牌文案统一为 `TANG YUBAO`（页脚）；页内图片左下角水印仍是设计稿烧进的 `TANG WEI BAO`，如需一致要重导设计稿（见 §5）。
- 开场 6 页按「封面 → 宏观背景 → 现阶段问题 → 创作路径洞察 → 作者生命周期 → 三大方向」排布，对应图库页序 **1、2、5、3、6、4**；三大方向（图库 4）紧邻 STEP 1–3 章节，便于后续案例承接。
- 抖音四个项目、京东数坊与金山词霸使用独立封面图（`assets/thumbs/douyin-*.jpg` / `jd.jpg` / `mobile.jpg`，由设计稿压到 3200×1800 JPEG q84）。**当前封面同时作为各项目作品第 1 页**，首页与项目页共用同一封面。
- **2026-11-19**：首页作品流与末页「其他项目」隐藏金山办公（2016~2020）经历及「金山词霸」作品——站主判断这段经历距今太远，不想再作为代表作品露出。做法：给 `kingsoft` 加 `hidden: true`，新增 `visibleExperiences()` 供首页渲染与 `otherProjectItems()` 使用；`handleRoute()` 把隐藏经历的 `#experience/kingsoft`、`#project/kingsoft/…` 当无效路由回退首页并 `replaceState`；「关于我」里的金山任职记录（2016.03~2020.03）保留，履历不断档；`index.html` 的 meta description 去掉金山办公；`home_view` 埋点的 `experiences` 改报可见经历数。顺带新增 `syncStreamHint()`：作品流在超宽屏（如 2560）完全不溢出时隐藏页脚「SCROLL / DRAG TO EXPLORE」（保留占位，2560 实测 `visibility: hidden`、1920 仍显示）。验收：1920/1440/1280/1024 首页均为 2 组经历 5 张封面、无横向溢出、`cardClipped` 为 0；`#experience/kingsoft` 与 `#project/kingsoft/kingsoft-powerword` 都落在 `#home`；桌面末页面板 4 项、手机预览「其他项目」4 项，均无金山词霸；「关于我」三段经历不变；`run-qa` / `verify-fixes` / `measure-home-layout` / `measure-projects` 通过（`run-qa` 手机段那条 `.thumbnail:nth-child(4)` 失败为改动前既有问题，基线一致）。恢复展示：删掉 `hidden: true` 即可。
- **2026-11-17**：抖音创作服务平台末页（站内第 24 页，查看器 24/25）按图库 `抖音创作服务平台/36.jpg` 的最新版重出（当天两次修订依次落地）：① 案例区三块证据截图不再互相遮挡（creator-center 目录、Skill 改造需求清单、提效分析表并排）；②「传统开发工作流程（多角色协同）」前补上红色 `Before` 标签，交付效率文案恢复为「常规需求交付效率」。只重出该页 3840×2160 PNG 母版 `assets/works/bytedance/platform/35.png`、w960/w1280/w1920/w2560 四档 WebP q95 变体与 320×180 / 240×135 缩略图 `byte-platform-35(.w240).webp`，页数（24 页 + 封底）和图库→站内映射不变。注意：图库当前文件编号为 `1–28、30–36`（缺 29），站内按顺序 `01–35.png` 命名，站内第 24 页对应图库 `36.jpg`（第 n 页 → 站内第 n 页仅对 n ≤ 28 成立）。
- **2026-11-16**：抖音创作服务平台封面改用图库最新设计稿（`2026 作品材料/作品网站图库/01 作品封面/抖音创作服务平台.jpg`，5760×3240），重新导出 `assets/thumbs/douyin-platform.jpg`（3200×1800 q84）与四档 WebP 变体，并同步重出 320×180 缩略图 `assets/slide-thumbs/byte-platform-01.webp`；首页卡、项目卡、查看器第 1 页与第一张缩略图一起更新。
- **2026-11-14**：第一段经历的品牌文案由「字节跳动」改回「抖音」，图标由 `assets/marks/bytedance.webp` 换成 `assets/marks/douyin.webp`（首页经历组与项目页共用同一 logo 字段）；路由 ID `douyin`、项目名、素材目录 `assets/works/bytedance/` 均不变。
- **2026-11-13**：金山词霸按 `2026 作品材料/作品网站图库/金山办公/` 更新为 10 页（C端 30 / 31 / 32 / 33 / 34 / 35 / 37 / 38 / 40 / 41）；图库中已不存在的 C端 36 / 39 / 43 从数据移除，母版、四档 WebP 变体与 320×180 缩略图同步重生成。
- **2026-11-12**：抖音创作服务平台图库第 21 页（当前站内第 11 页）换为修正后的数据页——默认视图作者占比 27% → 71%，自定义视图改为「作者占比 6%」，中间条改为「首页访问留存均值 +5.62% / 作者占比 23%」，母版、四档 WebP 变体与缩略图同步重生成。原因是设计稿修正了该页实验数据。

### 6.2 视觉与响应式基线

- 首页形成「标题与个人信息 → 横向作品流 → 经历信息」的稳定结构；经历信息使用「公司图标 → 公司名/时间 → 分割线 → 职能/负责信息」横向组合，DOM 语义顺序不因视觉换位而改变。
- 品牌字与首页标题使用 Arial 600 体系，项目名和公司名继续使用 Impact；时间使用 DIN Alternate 并保留跨平台回退字体。小号文字必须满足 WCAG AA 对比度。
- 首页卡片采用居中裁切、顶部强渐变与底部弱渐变，项目名在上、序号与类型在下；封面卡宽度已加宽 20%（见 §3.2），卡片和经历信息的间距、短屏压缩规则以 §3.1–§3.5 为准。
- 首页任意封面 hover 时，其他经历下的封面也统一压暗，保证跨经历交互一致。
- 响应式以手机竖屏、矮桌面、横屏短窗口和查看器横竖方向为主要分支；所有页面必须避免卡片裁切、文字互压、页脚遮挡和横向溢出。
- **2026-11-13**：首页封面卡宽度增加 20%（桌面 233→280px、1920 宽下 292→350px；手机 261→313px；横屏 201→241px），卡片比例随之变横；同时封面源图为 3200×1800、经历信息缩小约 10%，整体提高首屏清晰度与封面露出面积。实测 8 个基准视口无裁切、无横向溢出，hover 压暗与进入预览的 FLIP 交接不受影响。
- **2026-11-13**：首页经历组改为按封面 16:9 完整比例展开的 hover 动效：当前卡完全露出封面，三段经历均生效，键盘聚焦同步，反向返回恢复等宽。
- **2026-11-14**：hover 展开最终形态为**中心就地展开**：卡片从自己的中心向两侧按 16:9 放大，其他卡保持原宽被推开，整条轨道叠加「累计增宽的一半」的平移量（逐帧按实时宽度计算，与 `flex-basis` 过渡同步），第一张卡因左侧无空间自动退化为向右展开；展开后**隐藏左上角项目名与页数/类型行**，只留封面。前一轮修掉的结论继续有效：不再收窄兄弟卡（不覆盖、不出现 ~98px 窄条文字）、收起只过渡 `flex-basis` 所以宽度连续回缩（旧实现收起首帧 741→~506px 的跳动消失）、平移越过静止滚动上限时按每帧 live max 平滑退回。验收：1024 / 1280 / 1440 / 1920 展开比例 1.778、第二张卡展开前后中心不变、第一张卡左边缘不动且完整可见、兄弟卡宽度不变、无重叠、展开卡左上角文字 opacity 0、收起无单帧跳变，京东 / 金山 hover 完整可见且不丢 hover，8 个基准视口无横向溢出、无 JS 报错，`.qa/` 的 `run-qa` / `verify-fixes` / `measure-home-layout` / `measure-projects` 与 `hover-accordion.mjs` 全部通过（`cardClipped` 为 0）。
- **2026-11-16**：首页卡片 hover 改为「停留 150ms 再展开」：避免指针扫过页面时整排立即展开/压暗；`.is-expanded`（卡片）与 `.is-hovering`（整条流）由 `script.js` 延迟添加，快速划过不触发，键盘聚焦仍即时，拖拽会取消并在松手后重新计时。
- **2026-11-16**：修掉 Safari / 微信 iOS 内置浏览器里「首页封面挤在一起」——WebKit 不把只靠 `flex-basis` 的卡片计入 `width: max-content`，三组经历按信息宽度排布导致封面重叠；给卡片补显式 `width`（hover 同步展开宽度并过渡）后，9 个基准视口在 WebKit 与 Chrome 的卡片/分组几何完全一致，无重叠、无横向溢出、无 JS 报错。
- **2026-11-15（界面打磨）**：首页卡片左上角文字块内缩到 22 / 22 并整体下移，项目名改用站点字体栈（中英文同字体），与下方 `N PAGES · EXPLORE` 行统一。
- **2026-11-15**：hover 展开改为「其他卡继续被推开 + 展开卡原地从中心长大 + 靠边允许裁切」——移除展开结束后为露出边缘卡片而做的额外平移，整排不再跟着滑动（这是「展开后跳一下 / 挤压其他卡」的根源）；键盘聚焦仍会在展开结束后平移把卡片带进视口，且不越过滚动上限。
- **2026-11-14（补）**：修掉「展开后光标停在图片下边缘时封面闪动」——hover 时卡片原本 `translateY(-6px)` 上浮 6px，贴边光标会反复进出卡片导致 :hover 抖动；现在 hover 只保留阴影 + 层级，不再位移（FLIP 的反向目标本来就会扣除 transform，不受影响）。
- **2026-11-14（补）**：修掉「hover 屏幕边缘的封面，展开后还会跳一下」——露出位移改为**并入展开偏移逐帧驱动**（`updateAccordionShift()` 里取 `left + width - rightEdge` 与居中量取 max，再按左边缘/轨道尾部/指针三个上限夹住），展开与露出是同一个连续运动；原来在 `flex-basis` 的 `transitionend` 后才补一次平移，视觉上就是「展开完再跳一下」。
- **2026-11-14（补）**：修掉「hover 时卡片之间存在缝隙抖动」——整排的水平位移原来按分数像素写进 `translate3d`，合成器每帧重采样整个图层，导致卡片之间 1px 的缝隙随亚像素相位闪烁；`applyStream()` 现在把位移量化到整设备像素（`Math.round(v * dpr) / dpr`），所有卡边缘相位固定，缝隙不再抖。
- **2026-11-14（补）**：修掉「鼠标移开后卡片缩回不流畅」——收起时「轨道尾部不能露空白」的上限公式用了 `timeline.offsetWidth`，少算 shell 的内边距，导致收起中途 `shift` 被提前截断、上限失效时再弹回（约 17px 的向左回抽）；改用 `shell.scrollWidth` 后，1024–1920 下收起位移逐帧单调、无回抽。
- **2026-11-14（补）**：修掉「hover 金山时整排往左跳一下」——滚动末端的超出部分不再靠平移越过 `stream.max` 实现，而是并入展开偏移（`updateAccordionShift()` 的 `panHeadroom` 计算），最后一组展开是一次连续运动、滚动位置始终停在正常范围内；验收时在展开状态再滚一次滚轮，横向流不应再有任何位移（旧实现会跳 ~100px）。

### 6.3 路由、无障碍与交互基线

- 无效或禁用路由必须回退到有效页面并用 `replaceState` 规范化地址；查看器返回目标根据进入来源决定。
- 屏幕切换、「关于我」弹窗、缩略图列表和页码播报均保留完整键盘与读屏支持；弹窗使用模态焦点循环，程序化标题聚焦不显示多余焦点框。
- 横向作品流支持滚轮、拖拽和误触抑制；查看器支持滚轮、键盘、触摸与缩略图导航，并放行 Ctrl/⌘ + 滚轮进行浏览器缩放。
- 预览信息固定在顶部导航栏；横屏使用右侧纵向缩略图，竖屏使用底部横向缩略图，并在方向变化后重新居中当前页。

### 6.4 查看器与动效基线

- 卡片或其他项目缩略图进入查看器时统一使用固定克隆层 FLIP；退出首页走反向路径。交接必须使用同一全分辨率内容、保持下层不透明并等待溶解完成，避免尺寸跳变、暗帧和空白帧。
- 查看器图片按显示尺寸与 DPR 选择 960/1280/1920/2560/3840 WebP 变体，超过最大档只上采样、不回退原始 PNG（2026-11-24）；预取默认只取下一页、慢链路不再补前后页，全屏/resize 自动重选，加载期间用轨道缩略图占位。
- 翻页、缩略图栏、全屏和末页面板使用 §3.7 的统一时长与缓动令牌；`prefers-reduced-motion` 下关闭位移、缩放和克隆层动画。
- 翻页前先对实际展示的图片 `decode()`，期间旧图不压暗、不改占位背景；避免慢解码或高分辨率变体造成暗闪/白闪。
- **2026-11-16**：大图加载状态改为「模糊遮罩 + spinner」：加载超过 220ms 时用 `backdrop-filter` 把下方占位缩略图/上一页整体虚化（不再把 `<img>` 压到 15% 不透明度），中央显示玻璃圆底白色 spinner，decode 完成后 0.32s 淡出；切页/退出立即收掉。细节见 §3.9。
- 硬刷新深链时先用 `is-booting` 隐藏所有屏幕，路由完成后再显示；占位缩略图必须单张 cover，禁止平铺。
- 缩略图轨道居中做 160ms 防抖，仅在一次翻页序列结束后平滑滚动，避免加载中连续滚轮造成上下抖动。
- 全屏优先使用 Fullscreen API，失败时降级为伪全屏；全屏时作品铺满整个视口，退出按钮与页码改为浮层（按钮距底 10px、页码右下角），随 2.4s 空闲一起隐藏；Esc 先退出全屏再返回上级。
- 全屏阅读手势：左键单击画面翻到下一页/下一层，右键单击翻回上一页/上一层；热区、按钮、视频控件与媒体层不触发翻页。
- 「其他项目」面板只在最后一页（封底）出现；面板滑入/滑出、作品框缩放与栈位移和翻页动画**同时开始**，避免封底落位后再缩一次的卡顿感。展开时为面板预留空间并同步压缩、上移作品栈，保证图片、工具栏和面板不重叠。
- 所有临时克隆层、定时器、隐藏类和媒体实例都必须在中断、返回、切页或退出时清理。
- 页面链接热区（`links`）盖在作品图上，百分比坐标跟随页面缩放；新窗口打开产品地址，翻页与层切换开始时清空、交接后重建，避免旧页热区在过渡中残留。

- **2026-11-16**：查看器翻页卡顿优化——预加载从「前后各一页」扩到「当前页 + 后 2 页 + 前 1 页」，`warmSlideImage()` 预热后立即 `decode()` 并用 LRU(4) 保住已解码位图，翻页时不再临场解码 2560px WebP（实测 500ms/张网络下连续 6 次翻页 loading 遮罩不再出现）；普通视图下左键点击大图也翻下一页（全屏下右键可翻上一页），点空白/按钮/热区/面板不翻页。
- **2026-11-16（图片加载优化）**：4G 限速（1.6Mbps / 150ms / CPU 4×）实测首页图片 **2914KB → 311KB**、FCP 2588→1156ms、LCP 15684→2780ms；移动 390@3x 首页图片 386KB、LCP 1716ms。做法：封面 `srcset`（新增 w640，按卡片宽度选档）+ 首图 preload/fetchpriority、首页卡片悬停预取第 1 页、全屏改为 2560 变体不回退 4K PNG（省 ~0.67MB/张）、预览先加载可见页再预热相邻页（打开预览 4315→2362ms，连续翻页 loading 0 次）。
- **2026-11-16（视频声音与图片防盗）**：修掉「个人AI转型实践第 6 页声音要点两次以上」——控制条 2.6s 自动隐藏后，第一次点击落在隐藏控制条的底部区域会被当成点画面而**暂停视频**，用户需要再点静音、再点播放；现在带音轨且静音的视频控制条常显、取消静音在同一手势里补 `play()`，控制条隐藏时点击底部区域只唤出控制条不暂停。同时加图片防盗：拦截图片/作品框/卡片/缩略图的右键菜单与拖拽、iOS 长按 callout，全屏右键翻页不受影响。
- **2026-11-16（触控板翻页）**：修掉 Mac 触控板一次滑动会连续翻多页——原来每个 wheel 事件累计到 24px 且间隔 230ms 就翻页，触控板的惯性流每帧都在触发；现在翻页后忽略同一串惯性事件（事件间隔 <60ms）并等 640ms 动画，停顿 60ms 以上才重新计数，鼠标滚轮有间隔的档位不受影响；叠层页一次手势只走一层。
- **2026-11-16（加载体验优化第二轮 / 封面清晰度修复）**：① Caveat 手写体子集化（51KB → **2.5KB**，只含 `0-9~`，渲染像素 diff 为 0，母版保留为 `caveat-600.source.woff2`）；② 预览缩略图从 JPEG 换 WebP 并增加 `*.w240.webp` 变体（`srcset` 240/320 + `sizes=120px` + `fetchpriority=low`，桌面缩略图单张约 5KB）；③ 修掉"首次加载完封面有点糊"：卡片是竖长裁切，旧 `sizes` 只看宽度导致浏览器选 w640 硬裁 16:9 大图；改为按卡片真实矩形选图——竖卡用新增的 `crop0.8.{720,960,1280}.webp` 竖版裁切变体（可见像素与原图一致，文件小 3–5 倍），宽卡仍用 16:9 变体。4G 限速与 8 视口复测：1440@2x 首页封面 315KB、项目页 589KB 且清晰（不裁切方案需 1.5MB/3MB）；全部视口无 404、无 JS 报错；此前尝试的"首图 w1280 渐进升级"因会让首屏显得糊已撤回，预览首图仍直接加载 2560，加载期间显示模糊遮罩。④ 悬停/键盘展开卡是 16:9 全封面，竖版裁切图在展开态会被放大并纵向裁切，因此展开时切回 16:9 变体（1440@2x 用 w1920）并提前 150ms 预取，收起动画结束后再恢复竖版，保证"静止清晰、展开也清晰"。⑤ 只做加载性能、不改交互/呈现：修掉 index.html 里「预加载 16:9 w640、实际卡片用 crop0.8」的错配（白拉 40KB），改为按首卡实际变体 `imagesrcset`（crop0.8 720/960/1280，`32vh`/`40vh`）+ 短横屏 16:9 w960 三个互斥 media preload；查看器首图加 `fetchpriority=high decoding=async`。1440@2x 首页封面 315KB → 275KB（−13%），预加载 URL 与选中 URL 一致、无重复请求；封面/作品图在静止、hover、项目页、查看器各态的源图密度均 ≥1.0（crop720→667 设备像素、crop960→955、hover w1920→1482、查看器 w2560→2466），没有放大，画质不变。
- **2026-11-16（响应式尺寸：高度保持、宽度收窄）**：① 首页 ≤760px 卡片宽度从 `min(74.4vw,324px)` 改为 `clamp(190px,32vw,210px)`，断点处宽度与桌面一致（210px）不再变宽，继续拉窄时按 32vw 缩到 190px，同一浏览器高度下卡片高度不变（390×900：190×439；760×900：210×439）；② 项目导航页手机卡去掉 `aspect-ratio`，改为 `height:72vh` + `width:min(calc(72vh*.62), calc(100vw-40px))`：拉窄浏览器时高度保持 72vh 不变、只缩宽度（760/390/320 宽分别为 402/350/280 × 648，无横向溢出）。
- **2026-11-16（hover 改为单图层封面）**：用户反馈 hover 仍会“闪一下”。根因是两层封面（静止竖版裁切 + 16:9 展开图层）在切换/淡入时产生闪烁。现在彻底删掉第二图层：有 hover 的桌面首页卡直接用 16:9 封面（`sizes=max(宽, 高×16/9)`，1440@2x 选 w1920），静止时显示其中心裁切，展开成 16:9 时同一张图完整铺满——不换源、不叠层、无淡入，因此不会闪；`transform:none` 也不会放大。手机端保持原有裁切选图逻辑。实测 hover 前后 `currentSrc` 均为 w1920、`<img>` 数量 1、`srcset` 未变化，展开 741×417（1.778）完整封面；离开恢复 259×417，无残留类名/404/JS 报错。
- **2026-11-16（hover 去掉放大后消失的图层）**：上一版虽然去掉了 scale，但展开动画期间仍在下方显示静止的竖版裁切图——卡片变宽时它被 `object-fit: cover` 放大约 2×（只露中间一条），等 16:9 图层淡入后又消失，看起来就是“一个图片放大后消失”。现在展开时立即隐藏竖版图，卡片用 320px 封面缩略图作为 16:9 背景（完整构图、悬停 arm 时预加载），16:9 图层随后淡入；全程只有完整封面在变宽/变清晰，没有放大的裁切图层。实测展开时 base `opacity:0`、背景为 cover thumb、16:9 图层最终显示 w1920；离开后 base 恢复、无残留类名；0 个 404/JS 报错。
- **2026-11-16（hover 完整封面 + 去掉放大）**：桌面 hover 的两侧裁切来自封面 `scale(1.08)`（旧的两态统一值），已彻底去掉：`.stream-project img` / `.cover-expanded` 全部 `transform: none`，展开卡 741×417 正好 16:9，16:9 封面按 cover 完整铺满（不再裁两侧）；展开图层先以 w960 快速显示完整封面、再升级 w1920，收起时保留图层随卡片缩小（无放大/无中心裁切跳变）。点击/退出/键盘 focus 均回归正常，0 个 404/JS 报错。
- **2026-11-16（手机字号比例 1:0.6）**：手机端英文标题与「简历 & 个人作品集」/姓名/UI·UX DESIGNER/学历职位统一按 1:0.6 缩放：`--home-type: clamp(16.7px, 4.6vw, 21px)`，信息行 `calc(var(--home-type) * .6)`（不再用 0.72 的中间档）。实测 390 宽 17.9/10.8、320 宽 16.7/10、412 宽 19/11.4、430 宽 19.8/11.9，比例均为 1:0.60，无溢出；头像仍在文字左侧、整体左对齐。
- **2026-11-16（手机项目卡竖版 + hover 离开不放大）**：① 手机项目导航页封面卡从「整宽 244px 横向 banner」改为竖版 `width: min(72vh*.62, 100vw-40)` + `aspect-ratio:.62`、居中：390×664 为 296×478，760×900 为 402×648，761→760 高度从 665 连续到 648（不再突然缩到 244），宽度缩小、高度≈72vh；封面仍按竖卡规则选 `crop0.8.1280`（清晰）。② 桌面 hover 离开时封面“放大”：原因是展开图 `scale(1.01)` 与静止图 `scale(1.08)` 不一致，且旧实现离开立刻撤掉 16:9 图层，露出已被放大的竖版裁切。现在两态统一 `scale(1.08)`，并把 16:9 图层保留到收起动画结束（`.is-cover-collapsing`，1050ms 后淡出），离开过程封面随卡片缩小、无缩放跳变；重新 hover / 键盘 focus / 进入查看器均正常。
- **2026-11-16（首次 hover 抽动 + 手机字号/头像）**：① 桌面首次 hover 封面偶尔“抽动”：旧实现直接改静止 `<img>` 的 `srcset/src` 来切 16:9，冷缓存时浏览器会清空当前位图约 0.2s（闪白），且查看器首图预取同时抢带宽。改为卡内独立 `.cover-expanded` 图层（16:9、`load` 后 0.2s 淡入，静止位图全程保留），查看器预取等展开封面加载后再发；本地快网首次 hover 204ms 淡入、无白屏，4G 限速 2.2s 淡入但全程可见，无 404/JS 报错。② 手机端字号统一由 `--home-type` 派生（标题 1×、简介/姓名 0.72×、职位 0.6×），头像 `order:-1` 移到左边；390/320/412 实测标题 17.9/14.8/19.0、姓名 12.9/11/13.6、职位 10.8/10/11.4，头像 x=20、文字 x=75，无溢出/报错。
- **2026-11-16（手机端修复 2）**：手机/平板（`hover: none`）完全禁用卡片 hover 展开：iOS Safari 在触摸后会补发 `pointerType === "mouse"` 的兼容 pointer 事件，只看 pointerType 仍可能把卡片展开成 16:9（表现为"封面突然变得很宽、高度很小"）；现在 `armStreamHover` / `pointerover` / `endStreamDrag` 都过 `hoverCapable()`，触摸设备只保留点按打开预览，桌面鼠标 hover 行为不变（1440@2x 仍 741px、w1920）。
- **2026-11-16（手机端修复）**：① 手机首页 hero 统一左对齐（标题 20px 起、`简历 & 个人作品集`、姓名/职位、头像行；桌面两栏布局不变）；② 修掉触摸拖拽后误 arm hover 导致卡片自动展开、整排跳动的问题（`endStreamDrag` 只在 `pointerType === "mouse"` 时重新 arm）；③ 手机端回归：390/320 下拖动后卡片保持静止宽度、点按正常进入预览、查看器上下滑动每次只翻 1 页、缩略图滑动不误翻页，无 JS 报错。
### 6.5 复合媒体页基线

- 查看器支持普通图片页与 `type: "composite"` 复合页共存；复合页由 16:9 背景、百分比定位的视频框和 PNG 图层组成，旧图片数据无需迁移。
- 视频进入页面即自动静音播放，多视频页从左往右依次接力；同页只播放一个，离页时暂停、移除源并销毁元素、复位控制条与大 ▶。视频页与其他页一致使用 640ms 上下翻页，转场使用预合成 preview 图、隐藏 canvas，结束后恢复 overlay。
- PNG 图层与视频共用百分比坐标体系，支持层级、透明度、适配方式和等比圆角；分层 PPT 应先用现有编辑器或坐标转换工具校验后再入库。
- 「个人AI转型实践」第 6 页继续使用复合页实现；视频已替换为带 AAC 音轨的 `ai-practice-demo.mp4`，默认静音播放，点击后提示可取消静音，取消后正常出声。
- **2026-11-15**：抖音AI封面视频页（当时第 6 页，现第 14 页）按 PPT 手机边框内沿重测（`x 8.91 / y 30.68 / w 18.59`、内圆角 1.06）并加 `objectPosition:"top"`；重出 `06-preview.jpg`、四档 WebP 变体与 320×180 缩略图。原因是录屏（592×1280）比框更窄，默认居中 `cover` 会把顶部状态栏裁到边框外，视觉上「视频没对齐顶部边框」。
- **2026-11-16（补2）**：「关于我」弹窗继续打磨——原生滚动条换成自绘 overlay 细条，鼠标进入弹窗才 0.32s 淡入（原生条无法做过渡）；自我介绍的三条能力亮点也做成折叠（默认收起）；左栏「现职」下新增「状态：在职 · 寻找新机会」；顶栏箭头默认指向左下、打开后指向右上；首页右上角姓名 + 头像成为第二个触发点，hover 只改指针。
- **2026-11-16（补）**：「关于我」弹窗按反馈调整——「关于我」标题移到左栏左上角、左对齐、距头像 40px；左栏底部加「下载 PDF 简历」按钮（`assets/resume/tangyubao-resume-2026.pdf`，download 属性）；项目经历的主要职责改可折叠（京东默认收起、抖音默认展开，`grid-template-rows` 动画）；两栏滚动条默认隐藏、鼠标进弹窗才显示，并加 `scrollbar-gutter: stable` 防跳动。
- **2026-11-16**：顶栏「联系」改为「关于我」，原居右小名片改成**居中两栏弹窗**：左边个人信息与联系方式，右边自我介绍 + 项目经历（金山办公 / 京东零售 / 抖音三段，含职位、业务描述与主要职责 01–04，内容按简历截图录入）；右栏可内部滚动，窄屏变单栏，Esc / 点遮罩关闭。
- **2026-11-15**：声音提示只保留在「个人AI转型实践」第 6 页（唯一带音轨的录屏）；抖音 5 条无声录屏标 `silent: true`，控制条不再显示静音按钮、也不再弹气泡。气泡改为直接量静音按钮矩形定位，尾巴中心与按钮中心严格重合（1440 实测 1019.6 = 1019.6）。另外 `index.html` 的 `script.js`/`styles.css` 加了 `?v=` 版本号，避免浏览器缓存继续跑旧版本。
- **2026-11-15**：视频页改为**自动播放 + 站点自控控制条**——进入页面即自动静音播放，多视频页从左往右依次接力；大 ▶ 只在未播放/重播时出现，开始播放立刻隐藏（修「点一下出现多个 loading」）；原生控件换成站点自己的播放/暂停 + 进度 + 静音条，静音提示气泡改成挂在画布层、按控制条几何精确对准静音按钮（修「气泡和音量图标错位」，每页只提示一次）。
- 抖音其他项目第 3 页、抖音AI封面第 14/15 页为视频复合页；视频/ poster 与框坐标以 §3.8 为准；播放器不强制静音，但源视频目前无音轨。
- 抖音其他项目第 3 页视频顶部对齐媒体框，仅上方圆角、底部直角并被裁切；其他视频页仍四角圆角。
- 播放按钮统一半透明黑色玻璃圆底（带背景模糊）+ 标准白色播放三角，三角轻微右移；静音提示气泡挂在画布层、尾巴精确对准站点控制条的静音按钮。
- 抖音创作服务平台第 7 / 9 / 10 / 15 页为叠层页（图库 7–11、13–16、17–20、25–26 页），层间 480ms 原位渐隐渐现、页码不变，每次进入从首层开始，缩略图显示最终层；规则以 §3.10 为准。

### 6.6 工程、部署与验收基线

- 项目继续保持零依赖、无构建步骤，可直接静态部署；GitHub Pages 使用 `.github/workflows/pages.yml` 发布到 `https://tangyubao33.github.io/tangyubao/`。
- 作品大图、缩略图、视频、品牌图标和历史素材的路径约定保持稳定；素材优化不得破坏 `script.js` 的数据引用和既有路由。
- 每次全局改动必须检查 8 个基准视口、旋转场景、控制台、失败请求和横向溢出，并运行 §4 列出的自动化脚本；目标始终是无 JS 报错、无 404、`cardClipped = 0`。
- 提交前不得混入 `.qa/`、`design-guides/`、`preview/` 等辅助内容；提交信息使用中文并说明“改了什么、为什么”。
- **2026-11-24（大屏/5K 图片加载修复）**：站主反馈「图片加载特别慢、一直转圈」。排查结论：主显示器 `DELL U2720QM` 为 5120×2880、「UI looks like 2560×1440」（CSS 2560 / DPR 2），查看器作品框 2283 CSS → 目标 4566 设备像素，旧逻辑「超过最大变体就回退原 PNG」让**每一页都去下 1.5–8.4MB 的 4K PNG 母版**，而 `warmViewerNeighbors()` 每次还预取前后 3 页，单次翻页最高 21MB；叠加本机代理到 GitHub Pages 实测 TTFB 8–16s、吞吐 20–45KB/s，1440@2x 打开预览时一张 269KB 封面就要 13.8s，spinner 全程转。修复：① 新增 **`w3840` 档 WebP（q85）**，115 张（作品页 + 封底 + JD/金山 + 6 张封面）合计 31MB，与 3840 母版同分辨率、约为 PNG 的 1/10；`slideVariants()` 加入 3840，`pickSlideSource()` 超过最大档只上采样（≤1.7×）**不再回退母版**。② **Page 1 复用卡片位图**：初始进入先用首页/项目卡已解码的 16:9 封面 URL 立即出图（`cachedCoverSource()`，排除竖版 crop），再由 `refreshArtworkResolution()` 静默升级；卡片→预览的克隆层（`startViewerEntry` 的 `reuseCover`）也用同一 URL，不再为等一张更大的新图卡住 660ms 展开。③ **预取只取下一页**，`-1/+2` 仅快链路保留、`+2` 延后 900ms；新增 `linkIsSlow`（`saveData` / `2g|3g` / 导航 `responseStart > 1500ms`），命中时不补前后页、悬停卡片也不预取；预取图 `fetchPriority="low"`。④ **删掉 index.html 的首卡 `<link rel=preload>`**：静态 `imagesizes` 与运行时实测尺寸不一致，Chrome 把同一张封面下载两次（1440@2x 多 186KB、5K 多 275KB）。验收：5K（2560×1440@2）、1440@2x、1920@1x、768@2 四个视口把五个项目共 85 页逐页点一遍——**全部命中 w1280/w1920/w2560/w3840 变体，0 次 PNG 母版、0 个 404**；5K 全屏仍取 w3840（5120 设备像素上采样 1.33×）；390@3 手机平铺 40 张图全部加载、无 404；`run-qa` / `verify-fixes` / `measure-home-layout` / `measure-projects` 通过（`run-qa` 手机段 `.thumbnail:nth-child(4)` 为改动前既有失败，基线一致）。**剩余最大变量不是前端**：5K 首页 5 张封面仍约 1.9MB、单页 w3840 约 300KB，在本机代理 20–45KB/s 下仍慢；根治要么把 `assets/` 放到国内可达 CDN / Cloudflare R2 自定义域名，要么先修本机 `127.0.0.1:1082` 代理到 Fastly 的链路（见 §5）。Pages 缓存 10 分钟，验收前强制刷新。

- **2026-11-16**：Safari / 微信封面重叠修复随提交 `d7cddc9` 部署到 GitHub Pages（线上资源版本 `?v=20261116e`，同批带上「大图加载模糊遮罩」）。验收方式：用 Playwright WebKit（Safari 内核；真机 Safari 的 `safaridriver` 远程自动化默认未开启）＋ Chrome 对**线上地址**复测桌面 1440、iPhone 14、微信 UA、320 小屏——分组宽度 `1071 / 1188 / 979`（三组均正常展开）、无封面重叠、无横向溢出、无 JS 报错，hover 展开（259→741）正常。**GitHub Pages 缓存固定 10 分钟**，改版验收前必须强制刷新（Mac Safari `⌘⇧R`、iPhone 清 Safari 网站数据、微信关掉重进），否则会看到旧 CSS。

- **2026-11-16**：结尾页由 DOM 渲染的 THANK 页改为图库封底图（`assets/works/back-cover.png`，来源 `作品网站图库/01 作品封面/封底.jpg`）：六个项目最后一页共用同一张深色 THANKS 封底（3840×2160 PNG 母版 + WebP 变体 + 320×180 缩略图），项目卡片页数仍按内容页计、查看器页码 +1；封底是普通图片页，上/下滑动、缩略图、全屏、热区与其它页完全一致，图片上的 TEL / E-MAIL 用 `links` 热区保持可点；「其他项目」面板仍只在最后一页出现，并改为与翻页同帧展开（不再等翻页结束后再缩框）。细节见 §3.12。
- **2026-11-16**：封底页替换与抖音创作服务平台封面更新已部署上线：提交 `dbdc817`（封底）与 `d7c06b0`（封面），线上资源版本 `?v=20261116m` / `?v=20261116n`。线上验收（Playwright WebKit = Safari 内核 + Chrome）：六个项目最后一页均加载 `assets/works/back-cover.*`、缩略图 `back-cover.jpg`、TEL / E-MAIL 热区可点、页码 = 内容页 + 1、面板只在末页且翻页结束后展开；抖音创作服务平台封面文件线上 SHA-256 与本地一致（685069 bytes），查看器第 1 页加载 `douyin-platform.w2560.webp`、首页卡加载 `douyin-platform.jpg`；8 个基准视口无 JS 报错、无 404、无横向溢出。Pages 缓存 10 分钟，验收前强制刷新。


- **2026-11-16**：加载性能优化与交互修复已上线：提交 `d46c3cb`（封面 srcset/640 变体/首图 preload，与埋点同批）、`3f985d1`（预览首图优先、相邻页预取改到解码之后）、`4d487df`（性能结论与后续建议）、`0373ee0`（视频取消静音一次点击 + 图片防盗）。线上资源版本 `script.js?v=20261116v`、`styles.css?v=20261116v`。线上验收（Playwright Chrome 限速 4G 1.6Mbps/RTT150ms/CPU2× + WebKit＝Safari 内核）：首页图片 311KB（优化前 2914KB）、FCP 1.16s、LCP 2.78s（优化前 15.68s）；预览打开 2.36s（优化前 4.32s）、连续翻页 loading 遮罩 0 次；全屏加载 `*.w2560.webp` 不再回退 4K PNG；移动 390@3x 首页 386KB / LCP 1.72s。交互方面：AI 实践第 6 页静音视频控制条常显、单击取消静音即出声；图片/作品框/卡片/缩略图右键与拖拽被拦截（`contextmenu`/`dragstart` prevented=true）、全屏右键翻上一页仍正常（01→25）；全程无 JS 报错。Pages 缓存 10 分钟，验收前强制刷新。

- **2026-11-16（hover / 手机排版 / 响应式尺寸收口）**：本轮连续修复已全部提交并部署，最新线上版本 `script.js?v=20261116z15`、`styles.css?v=20261117h`。主要提交：`9b52c54`（修正首图预加载错配、查看器首图提权）、`ed8abb5`（hover 切 16:9 变体）、`772a5d5`（手机首页左对齐 + 触摸拖拽不再误展开）、`17cf402`（触摸设备彻底禁用卡片 hover）、`289fa7a`（hover 独立图层）、`5db53fd`（手机项目卡竖版）、`26d9284`（手机标题:信息字号 = 1:0.6）、`f3b75e7`（去掉封面 scale、hover 完整封面）、`cc4121f`（隐藏竖版裁切、用缩略图背景）、`52679e6`（彻底删掉两层封面，改单图层 16:9）、`fefaa26`（预加载同步）、`0fa1fcd`（拉窄浏览器高度保持、宽度收窄）。线上验收（Playwright Chrome/WebKit 对 `https://tangyubao33.github.io/tangyubao/`）：hover 前后仅 1 个 `<img>`、`currentSrc` 始终 w1920、卡片 259×417 ↔ 741×417（16:9），无换源/叠层/闪烁；桌面宽度 1440→390 时首页卡 259×417 → 210×417（断点）→ 190×439，项目页卡在 760/600/500/430/390/320 宽下高度恒为 648、宽度 402→280，无横向溢出；手机字号标题:信息 = 1:0.6（390 宽 17.9/10.8）；0 个 404、0 个 JS 报错。Pages 缓存 10 分钟，验收前强制刷新。

- **2026-11-16（首页封面断点连续性）**：手机规则中的作品流高度由 `calc(75% - 44px)` 改为 `calc(73% - 47px)`，并将底部内边距与桌面统一为 30px。原因是原规则在宽度缩到 760px 时把首页封面从桌面高度突增约 21px；新基线补偿手机经历信息行的高度差，实测 900px 高为 417.2→417.3px、844px 高为 375.8→376.4px，断点不再有可见高度跳变。

- **2026-11-16（手机首页标题层级）**：按反馈将首页标题与个人信息的字号比例调整为 1:0.4：标题改为 `clamp(20px, 5.8vw, 26px)`，简历、姓名与职位统一为其 0.4 倍，头像从 45px 缩至 36px。674 / 390 / 320 宽实测无文字互压、卡片碰撞或横向溢出。

### 6.7 文档治理

- **2026-11-12**：将原按日期累积的变更流水合并为上述主题基线。原因是历史条目包含大量重复验证、阶段性试改和已撤回方案，容易与当前规范冲突；此后设计参数更新到 §3，遗留状态更新到 §5，§6 只记录通用、全局且长期有效的决策。

### 6.8 埋点与数据看板基线

- **2026-11-16**：新增完整埋点与看板体系，站点本身仍是纯静态、零依赖：`analytics.js` 采集器 + `analytics/`（共享聚合 `summary.js`、本地 collector、Cloudflare Worker + D1、自包含看板、示例数据与回归工具、部署文档、体验分析报告）。触发点覆盖首页曝光/封面曝光/作品点击、查看器打开/逐页/退出、关于我打开/折叠、简历下载、联系方式点击、全屏/视频/热区链接，并采集 Web Vitals、首屏资源体积与 JS/资源错误。选择自建 Worker + D1 而不是第三方原因：国内可访问（支持自定义域名）、原始事件自己掌控、能算逐页到达/漏斗、无 Cookie 与第三方脚本。**2026-11-16 已配置 endpoint 并部署 Worker（见 §5）**；部署步骤见 `analytics/README.md §4`，使用说明与数据契约见同文，体验结论与优化优先级见 `analytics/体验分析报告.md`。
- **2026-11-16**：验收范围——本地 collector 端到端（Chrome 驱动真实交互：首页曝光→点击→键盘/缩略图翻页→关于我→下载→返回，事件全部落库）、8 个基准视口无 JS 报错/横向溢出/卡片裁切、analytics.js 被拦截时站点正常、DNT 关闭采集、`file://` 双击打开站点与看板正常、Worker 路由与鉴权用 mock D1 验证、聚合不变量 26 项通过。实测首屏：桌面 2.9 MB（图片 2.6 MB）、移动 2.1 MB（图片 1.8 MB），作为后续封面响应式优化的基线。
- 维护约定：新增/修改事件按「analytics.js → script.js → summary.js → dashboard.html → generate/make-sample → verify-summary」顺序改，并提升 `script.js`/`analytics.js` 的 `?v=`；新增作品同步 `summary.js` 的 `PROJECTS`；看板令牌、D1 备份/删除/保留策略见 `analytics/README.md §7`。

- **2026-11-16**：看板改为默认直连线上 Worker（`DEFAULT_API`），并支持 `#token=…` 单地址访问（hash 不随 Referer 发送）；`?api=` 仍可覆盖、`?demo=1` 仍为示例数据。手机/新浏览器用一个收藏链接即可直接看数据，令牌只留在地址栏和历史中，不写入仓库。
- **2026-11-16**：Cloudflare Worker + D1 实际部署完成（`tangyubao-analytics.tangweibao.workers.dev`，D1 `tangyubao-analytics` / `422352f9-91df-44b9-bbd8-f62df30dedf8`），`DASHBOARD_TOKEN` 用 secret 写入；`index.html` meta 切到线上 collector，看板支持 `?token=` 并转存 sessionStorage。同时给 `analytics.js` 加本地预览隔离（`file://`/localhost 默认不上报，需 `?analytics_endpoint=` 才上报）。验收：`/health` 200、`/collect` 收事件、`/api/summary` 需 Bearer、测试事件清理后归零。

- **2026-11-16**：新增「网页打开成功率 + 加载性能」监控层：`index.html` 内联启动探针（boot_start/ready/fail，独立于 analytics.js）、`artwork_load`（作品图加载耗时，首屏/翻页分开）、Web Vitals 增补 FCP/load、资源失败聚合；`summary.js` 输出 `boot/artwork/resource_errors` 与 p75，看板新增对应板块、趋势与诊断规则。本地验收：正常打开 100% 成功、阻断 script.js 上报 script_error、图片首屏/翻页 p75 可读。

- **2026-11-16**：新增访问地域监控（不存原始 IP），提交 `5fbdf79`：Worker 采集 Cloudflare 边缘 `cf.country/region/city/continent`，D1 增加 `region/city/continent` 字段（`0002_geo` 迁移已应用），`summary` 输出 `geo`（国家/省州/城市，按会话去重），看板新增「访问地域」板块；README 隐私说明同步为「IP 仅用于边缘解析、不落库」。验收：测试请求被边缘识别为 `JP / Tokyo / Asagaya-minami`，看板国家/省州/城市与中文标签正常；旧数据只有 `country` 时省州显示「未知」，新事件才带完整地区。上线后已清空此前 1,361 条自动化测试事件（出口 IP 均为日本），真实访客从 0 开始积累；GitHub Pages 部署 `43843941498` 成功。

- **2026-11-17**：修复看板「一直在读取数据中」。根因不是 Worker/D1 故障（`/health` 200、`token_configured` true、无令牌 401 正常），而是看板对 `/api/summary` 的 `fetch()` **没有超时**：该请求要跨境访问 `workers.dev`，实测本机 TLS 握手 2.3–2.7s、冷启动整包 3–9s（出口是本地代理 fake-ip `198.18.x.x`），链路一旦停滞，请求永不返回，页面就一直停在「正在读取数据…」。改动：① 每次请求 12s 硬超时（AbortController），超时/网络错误/401/500 都给出明确文案 + 「重试」按钮；② 等待超过 2.5s 时显示已等待秒数；③ 成功结果按时间范围缓存进 `localStorage`（`pf_dash_summary_v1`，只保留 7/14/30/90 四档），下次打开先渲染缓存再后台刷新——徽标「缓存数据 · 刷新中…」→「实时数据 · 最近 N 天 · 耗时」，刷新失败保留旧数据并标红「刷新失败」；④ 刷新/范围切换加 `loadSeq` 守卫，迟到的旧响应不覆盖新结果。验收（mock API + 真实 Worker）：正常 1.5s 出数、链路挂起 12.1s 转错误并保留缓存、无缓存 12.1s 回退示例数据、401/500 有重试、390 宽无横向溢出、7/14/30 各自缓存且切换正常。

- **2026-11-18**：看板令牌改为**页面内联输入框**，不再用 `window.prompt`。原因是站主所在浏览器的内嵌环境不支持弹窗，报 `prompt() is not supported.`，看板拿到 401 后无法收令牌、直接退到示例数据。现在 401/503 时在提示条里渲染 `<form data-token-form>`（`type=password` 输入 + 「连接」按钮），提交后 `storeToken()` 写入内存（`state.token`，作为 sessionStorage 不可用时的兜底）再重新 `load()`；令牌无效会重新出现表单并提示「令牌无效或已失效」。错误文案统一去掉重复句号。验收：用 CDP 把 `window.prompt` 改为抛错来模拟该环境——首次 401 出现内联表单、错误令牌再次出现表单、正确令牌（mock 校验 Bearer）→「实时数据 · 最近 30 天 · 3ms」并写入缓存；真实 Worker + 禁用 prompt 同样只出现内联表单、无 `prompt() is not supported` 报错；390 宽表单不溢出。
- **2026-11-18**：修复看板拿到真实数据却报 `Cannot read properties of undefined (reading 'per_open')`。根因是「体验诊断」里「简历下载转化低」那条读的是 `overview.about.per_open`，而 `overview` 只有 `resume_per_open`，`about` 段根本不在 overview 里——示例数据下载率 6.7% 不触发该分支，真实数据（55 会话、0 下载）触发，于是 render 抛错、整页退化成「连不上数据源」。改动：① 该处改用 `current.about.per_open`；② `render()` 拆成 `safeSection()` 逐板块 try/catch（KPI / 打开成功率 / 漏斗 / 趋势 / 首页 / 作品浏览 / 关于我 / 结构 / 地域 / 诊断），单块失败只在顶部提示「部分板块渲染失败（N）」+ 控制台堆栈，其余板块照常显示；③ `paint()` 先显示内容区再渲染，避免抛错时整页空白；④ 请求成功但渲染抛错时错误文案改为「数据已获取，但看板渲染出错」，不再谎报连不上。验收：用真实 `/api/summary`（3,384 事件 / 55 会话）渲染——10 个 KPI、5 条诊断全部正常、无报错；把 `about` 置 null 后只有「关于我」板块失败并提示、其余正常；真实 Worker + 真实令牌端到端 4.1s 出数。

- **2026-11-18**：访问地域增加「疑似代理出口」识别与口径说明。起因：看板 30 天显示 JP 56.4% / US 27.3% / SG 16.4%、0 个 CN，站主判断「大部分应该来自中国」。排查确认：地理数据取的是 `request.cf` 的**出口 IP** 归属，站主整条网络走 Cloudflare WARP（实测出口 `104.28.166.42`、AS13335 Cloudflare、San Jose；此前窗口出现 Tokyo/Singapore 节点），原始事件最近 300 条只有 JP/SG，180 天全量同样无 CN——即「准确但会被代理误导」。改动：① `0003_asn` 迁移新增 `asn`/`as_org`，Worker `/collect` 写 `cf.asn`/`cf.asOrganization`（仍不存 IP）；② `summary.js` 增加 `PROXY_ASNS` 白名单 + 运营商关键字判定，`geo` 输出 `proxy_sessions`/`residential_sessions`/`proxy_orgs` 及各国家·省州·城市的 `proxy`/`residential`；③ 看板「访问地域」加口径说明、疑似代理出口统计卡、条形图橙色代理段（hover 显示数字）、出口运营商列表，未部署迁移时显示提示不报错；④ 示例数据生成器同步 asn/as_org（Cloudflare/Amazon 为代理，国内为联通/电信/移动），`verify-summary` 增加 4 条代理断言（40 项全过）。验收：示例数据 205/1098 会话判为代理、Cloudflare 176 + Amazon 29；旧版真实 payload 渲染不报错并提示待部署；站点 `verify-fixes` 回归通过。**Worker 部署待站主执行**（本机无 Cloudflare 凭据），步骤见 AGENTS §5。

- **2026-11-18（部署）**：访问地域「疑似代理出口」功能上线。站主创建 Cloudflare API Token（需 Account · Workers Scripts **Edit** + Account · D1 **Edit**；只读 Token 会在 D1 写入和 `deploy` 时分别报 `7500` / `No access to the specified resource`），由本机用 `XDG_CONFIG_HOME=/tmp/wrangler-cfg` + `CLOUDFLARE_API_TOKEN` 跑 wrangler 4.164（`npx --cache /tmp/npm-cache …` 绕开 root 属主的 npm 缓存）。执行：`ALTER TABLE events ADD COLUMN asn INTEGER` / `ADD COLUMN as_org TEXT`、建 `d1_migrations` 并登记 0001–0003（避免以后 `migrations apply` 重跑 0002 报重复列）、`wrangler deploy` → Worker **1.2.0**、`token_configured` 仍为 true。验收见 §5。部署后 Token 应 Revoke/轮换（曾出现在对话里）。

### 6.9 手机端纵向布局上线（2026-11-17）

- **发布记录**：手机竖屏（`≤760px`）纵向布局在本地分支 `feat/mobile-portrait` 完成（4 个提交：纵向布局、封面完整摊开、标题/间距/隐藏封面文字、主标题再放大），合并时远端 `main` 已前进 5 个提交（看板读取超时修复、抖音创作服务平台末页图更新等），因此先 `merge origin/main` 再上线；最终合并提交 `bfef3a4`，`main` 推送 `29e19bd..bfef3a4`，GitHub Pages 于 2026-11-17 15:31（CST）部署完成。线上版本号 `styles.css?v=20261117m4` / `script.js?v=20261117m4`；`origin` 已同步改为 `https://github.com/tangyubao33/tangyubao.git`（旧地址仅重定向）。
- **线上验收**：手机 390×844：标题 29.6px、首行文字宽 258px；5 张封面 350×197 完整 16:9 平铺、无左右裁切；简历/个人信息与封面下方文字均隐藏；无横向溢出、无 JS 报错。手机 320 宽：标题 24.3px、封面 280×158，无溢出。手机预览：连续纵向平铺、无缩略图、页码 `01/10` 正确、图片从线上 CDN 正常加载。桌面 1440×900 / 1024×768 与合并前远端 `main` 基准**逐像素一致**；手机横屏仍走原有紧凑横屏布局。
- **产品取舍**：手机端不做卡片→大图 FLIP、不做 640ms 页间翻页与缩略图；叠层页以多状态纵向平铺呈现；复合页视频改为点击后原生全屏播放。后续手机端规则以 §7 为准，§3.1 / §3.5 中旧的手机 hero 字号比例与作品流高度规则不再适用于 `≤760px`。

### 6.10 移除京东数坊第 37 页（2026-11-19）

- **需求与纠正**：站主要求去掉「京东数坊平台 · 营销数据」的**第 37 页**（该项目共 37 页 + 统一封底），不是下线整个项目。首次实施时误将整个项目下线（删除 `jd` 经历与 268 个素材文件），已按反馈回滚：恢复 JD 项目、封面与 36 页内容，只移除第 37 页。
- **内容**：`jdSlides` 长度 37 → **36**（`图片1–36`，第 37 页不再引用）；项目卡片显示 **36 PAGES**，查看器共 **37 页**（36 内容页 + 封底），缩略图 37 张；首页恢复「抖音 4 + 京东零售 1」两段经历 **5 张封面**（金山办公仍 `hidden: true`，见 §3.1）；末页「其他项目」4 项（抖音 4 个）。
- **素材**：仅删除第 37 页的 7 个文件——`唐尉保作品集2_files/图片37.png` 与 `.w960/.w1280/.w1920/.w2560.webp`、`assets/slide-thumbs/jd-37.webp` 与 `jd-37.w240.webp`；其余 36 页母版 + 144 个变体、72 张 JD 缩略图、`jd.jpg` 封面及 8 个变体均保留。
- **埋点**：`analytics/summary.js` 与 `analytics/tools/generate.mjs` 的 `jd/jd-shufang` 恢复为 **content 36 / total 37**，并重新生成 `analytics/sample-summary.js`；`verify-summary` 40 项检查通过。
- **验收**：首页 2 段经历 5 张封面、JD 卡片 `36 PAGES`；查看器 37 页（第 36 页为最后内容页、第 37 页为封底）；手机预览连续平铺 37 页、其他项目 4 项；`#project/jd/jd-shufang` 正常打开；`图片37*` / `jd-37*` 旧地址返回 404；无 JS 报错；`script.js?v=20261119m3` 升版。
- **上线（2026-11-19）**：修正提交 `3bc5d2b` 推送（`285e8cd..3bc5d2b`），GitHub Pages 部署后线上 `script.js?v=20261119m3`。线上复核：首页「抖音 4 + 京东零售 1」2 段经历 5 张封面、JD 卡片 `36 PAGES`；JD 查看器缩略图 37 张、`01/37` 起、第 36 页为 `图片36.w1280.webp`、第 37 页为封底、`37/37`；手机预览 37 页、其他项目 4 项；`assets/slide-thumbs/jd-36.webp` 与 `图片36.png` 返回 200、`图片37.png` 返回 404、`jd.jpg` 返回 200；无 JS 报错。

### 6.11 抖音AI封面按图库 1–18 页重建（2026-12-09）

- **需求**：站主更新了 `2026 作品材料/作品网站图库/抖音AI封面/`，要求严格按图库的图片数量和顺序更新，并特别指出**第 14、15 页是视频页**。
- **页面集**：图库已重命名为 `1.jpg`–`18.jpg`（18 张），文件名即页面顺序；第 14 页（14.jpg，单手机框）与第 15 页（15.jpg，三手机框）是视频页。与上一版的差异：图库移除了原 537/538（好封面标准、模型阶段性成果），且**不再去重**——第 5/6 页（544/546 两个版本）与第 13/16 页（4.jpg / 552 同一张总结页）都按图库原样保留。按「封面即第 1 页」的站点规则，**图库 1.jpg 不单独露出**，站内 18 页 = 项目封面 + 图库 2–18 页（视频仍为 14/15）。
- **封面**：站主要求首页 AI 封面仍用作品封面图库的 `01 作品封面/抖音AI封面.jpg`，因此卡片封面与第 1 页继续由它导出（3200×1800 q84、`w640–w3840`、`crop0.8`），第一张缩略图也由它重生成；图库 `1.jpg` 不作为可见页。
- **素材**：18 页全部重出——普通页为 3840×2160 PNG 母版 + `w960/w1280/w1920/w2560` WebP q95 + `w3840` WebP q85；第 14/15 页保留 5760×3240 JPEG 背景（`14.jpg` / `15.jpg`），按手机边框重新合成 `14-preview.jpg` / `15-preview.jpg` 并生成五档变体；缩略图 `byte-ai-cover-01–18`（320×180 + 240×135）全部重生成。旧的 `06.jpg` / `07.jpg` / `06-preview.jpg` / `07-preview.jpg` 及变体已随整目录重建删除。
- **视频框**：第 14 页沿用单框 `x 8.906 / y 30.679 / w 18.594 / h 69.321`（到页底）；第 15 页三框 `x 29.774 / 52.205 / 74.635`、`y 33.272`、`w 17.743 / 17.76 / 17.76`、`h 66.728`（到页底），圆角上圆下方。`bytedanceAiCoverSlides[13]` / `[14]` 分别挂两个复合页，缩略图指向 `byte-ai-cover-14/15`。
- **代码/埋点**：项目仍为 18 内容页 + 统一封底 = 查看器 19 页，`analytics` 的 content 18 / total 19 不变；`index.html` 的 `script.js?v` 升到 `20261209a2`。
- **上线（2026-12-09）**：提交 `de37e0e` 推送（`b89b0d6..de37e0e`）。push 触发的 Pages 部署连续两次在 deploy 步骤报 `No artifacts named "github-pages"`（upload 步骤已生成 artifact），按上次同类故障的处理方式手动 `workflow_dispatch` 重跑，run `48274902250` 部署成功。线上复核：`script.js?v=20261209a2`、首页 AI 卡片 `18 PAGES`、查看器 `01/19`、第 1 页为 `01 作品封面` 导出的 `douyin-ai-cover.w2560`、第 14 页 `14-preview.w2560`（1 个视频框）、第 15 页 `15-preview.w2560`（3 个视频框）、5K 第 2 页选 `02.w3840`，无 404 / JS 报错 / 横向溢出。
- **首页排序（2026-12-09）**：抖音经历的项目顺序改为「抖音AI封面 → 抖音创作服务平台 → 抖音其他项目 → 个人AI转型实践」，首页作品流、项目导航页、末页「其他项目」面板与手机预览的顺序同步，卡片序号随之为 01–04；`projectNames` 同步调整。原因是站主要把 AI 封面项目放到第一个位置。
- **验收**：本地 1440×900 / 390×844 / 1920×1080 / 5K：首页与项目页卡片 `18 PAGES`，查看器 `01/19`；第 1 页与首页卡均为 `01 作品封面` 的封面图，第 14 页单视频、第 15 页三视频自动播放且框位对齐，第 19 页为封底 + 其他项目面板；19 张缩略图与页面顺序一致，5K 选 `w3840`，无 404 / JS 报错 / 横向溢出。

- **封面修正与置顶（2026-12-09）**：站主要求首页 AI 封面仍使用 `01 作品封面/抖音AI封面.jpg`，并把 AI 封面项目移到第一位。提交 `0822ded`（项目顺序）与 `6f945e1`（封面素材）先后推送，Pages 均部署成功；线上 `script.js?v=20261209a3`，首页第一张卡为「抖音AI封面 18 PAGES」且封面为作品封面图库的版本，查看器 `01/19`，第 14/15 页视频不变。图库 `抖音AI封面/1.jpg` 仅作导入底稿，不单独露出。

- **第 3 页更新（2026-12-10）**：图库 `抖音AI封面/3.jpg` 更新（右侧补充运营/产品/模型三层能力说明、底部增加项目核心目标条、副标题调整），只重出 `assets/works/bytedance/ai-cover/03.png`、w960–w3840 变体与 `byte-ai-cover-03` 缩略图；页序、18 页总数与第 14/15 页视频不变。

### 6.12 修复首页悬停切卡时的横向闪跳（2026-12-16）

- 从第二张移回第一张时，旧算法将第一张的左边界限制应用到整条轨道，瞬间清除了第二张尚未收完的位移。
- `updateAccordionShift()` 逐帧按每张卡的实际增宽和左侧空间计算位移，再合计并限制轨道右端。保留 150ms 悬停延迟、650ms 宽度过渡与 16:9 展开比例。脚本版本更新为 `20261216a1`。
- 回归时先停在第二张中央，完全展开后移到第一张原始左边缘内侧 6px，确认两张交接时轨道连续移动，移出后回到原位。

### 6.13 修复宽屏首页单张卡片展开、收起时的折返（2026-12-16）

- 2560×1440 下，第一张左边固定，后四张会因实时滚动宽度从无溢出变成溢出而突然改变移动速度或方向。第三至第五张展开时中心先向右漂约 205px 再返回。
- 用末组右边界保留静止时的剩余空间，预先限制完整展开的位移终点，每张卡按自身实时增宽比例移动。保留首卡左对齐和卡片切换时的独立收起。脚本版本 `20261216a2`。
- 回归用 `node ../.qa/hover-trajectory.mjs`，在 2560×1440 和 1440×900 按顺序检查所有卡片的展开和收起，逐帧验证横向位置与宽度变化同步，误差小于 1 CSS 像素。

### 6.14 抖音AI封面第 8、10、11 页更新（2026-12-17）

- 同步图库新版 8.jpg、10.jpg、11.jpg，重出对应的 4K PNG、五档 WebP 和两档缩略图。首页封面、18 页顺序及第 14、15 页视频保持不变。

- **缓存修复（2026-12-17）**：第 8、10、11 页的母版、五档大图及两档缩略图统一使用同一发布版本参数，避免浏览器沿用旧大图。更新这些页面时同步调整 revisions 和入口脚本版本。

## 7. 手机端纵向布局（2026-11-17）

> 本轮变更记录（对应 §6）：新增手机竖屏（`≤760px`）纵向浏览方案；桌面 / 平板 / 手机横屏的现有适配**零改动**，已用 5 个桌面基准视口截图逐像素回归。
> 上线状态：已在本地分支 `feat/mobile-portrait` 完成，合并期间远端 `main` 前进 5 个提交，先合入远端再上线；最终合并提交 `bfef3a4`，`main` 已推送（`29e19bd..bfef3a4`），2026-11-17 15:31（CST）GitHub Pages 部署完成，线上 `styles.css?v=20261117m4` / `script.js?v=20261117m4`。

### 7.1 生效范围与代码入口

- 只对 `max-width: 760px` 生效。CSS 全部收在 `styles.css` 末尾「手机端纵向布局（2026-11-17）」媒体查询内；JS 统一用 `mobileLayoutQuery = matchMedia("(max-width: 760px)")` / `isMobileLayout()` 判断，**与 CSS 阈值必须保持一致**。
- 本次同步升版：`index.html` 的 `styles.css?v=20261117m4`、`script.js?v=20261117m4`。
- **手机端以本节为准**：2026-11-17 合并远端 `main` 时保留了看板修复、末页图片更新与旧的手机标题层级调整；§3.1 / §3.5 中「手机端 hero 1:0.4 比例」「手机作品流高度 calc(73% - 47px)」只对旧版单屏横向布局有效，≤760px 已由本节纵向布局覆盖（首页不可横向滚动、`.work-stream-shell` 高度 auto）。
- 新增 DOM：`index.html` 的 `.viewer-screen` 内 `<div class="mobile-gallery" data-mobile-gallery>`，桌面端 `display:none` 且清空内容，只有手机预览会填充。
- 主要 JS 入口：`isMobileLayout()`、`renderMobileGallery()`、`galleryPageMarkup()`、`syncGalleryIndex()`、`openGalleryVideo()`；桌面路径（`renderViewer()` 的缩略图 + `showSlide`、`startViewerEntry/Exit` 的 FLIP、横向流引擎）全部原样保留。

### 7.2 首页：隐藏简历信息 + 纵向作品列表

- 手机端隐藏 `.home-profile` 整块（「简历 & 个人作品集」+ 头像 + 姓名 + 学历/职位），首屏只保留 `Project Design / Portfolio 2016~2026` 标题；联系方式仍从右上角「关于我」进入。
- 首页从「单屏 + 横向阻尼流」改为**原生纵向滚动页**：`.home-screen{overflow-y:auto}`、`.work-stream` 改为 block、`.experience-group` 改为块级（信息头在上、封面列表在下）、`.group-projects` 改为单列 grid、间距 14px；进度条隐藏，页脚回到文档流末尾（含 `env(safe-area-inset-bottom)` 留白）。
- **手机首页封面完整摊开、不左右裁切（2026-11-17 调整）**：封面按原始 **16:9** 全宽显示（与卡片比例一致，等于整图），不再使用 `crop0.8` 居中裁切；**项目名/页数/序号/类型在手机上全部隐藏**（`.stream-project-info`、`.stream-project-top` `display:none`），首页只留纯封面，读屏名称仍由按钮 `aria-label` 提供。封面图按**图片自身矩形**选 16:9 变体（`sizes=图片宽`，390 宽选 w1280、320 宽选 w960），`crop0.8` 竖版裁切在手机上不再使用；桌面竖卡逻辑（含 hover 与项目页）完全不变。
- **手机首页标题放大 + 与经历拉大间距（2026-11-17 调整）**：`--home-type`（手机）从 `clamp(16.7px, 4.6vw, 21px)` 提到 **`clamp(24px, 7.6vw, 34px)`**（320→24.3、390→29.6、430→32.7、760→34），手写年份同步到 `clamp(15px, 5vw, 21px)`；`.home-heading` 底内边距由 10px 提到 **46px**，标题底边到第一条经历信息顶边实测约 **52px**（原来约 26px）。
- 横向流引擎在手机上整体关闭：`measureStream / applyStream / streamFrame / runStream` 早退，滚轮、拖拽、`pointerover`、`armStreamHover`、键盘左右键、`revealStreamCard` 全部被 `isMobileLayout()` 拦截；CSS 兜底 `transform:none !important`，`:focus-visible` 不再展开。
- 首页滚动位置在离开时记入 `homeScrollMemory`，返回首页时恢复（与桌面保留横向偏移的行为一致）。

### 7.3 作品预览：连续纵向大图平铺（无缩略图）

- 手机端 `renderViewer()` 不渲染单帧 + 缩略图，改走 `renderMobileGallery()`：每页一个 16:9 全宽 `<figure class="gallery-page">` 从上到下平铺、间距 12px；缩略图条、舞台、全屏按钮、末页「其他项目」浮层全部隐藏。
- 页类型处理：
  - 普通图片页：全宽铺图，`srcset` 全变体 + `sizes="100vw"` + `loading="lazy"`，手机 3x 自动选 `w1280`；
  - 复合页（`type:"composite"`）：用预合成预览图，视频框变成播放热区，点击弹出原生全屏播放器（`.gallery-video-modal`，Autoplay+controls，Esc / 点遮罩 / × 关闭并销毁 `video`），适合手机小框；
  - 叠层页（`type:"stack"`）：状态按纵向展开为多张 16:9 图层（`.gallery-layer`），左上角标 `STATE n / m`，页码仍按项目页数计、不按状态数膨胀；
  - 页面链接热区（产品地址 / TEL / E-MAIL）按原百分比叠在页面上，手机直接可点。
- 页码：滚动时以「页面顶边越过视口顶部 26px」的页为当前页（`syncGalleryIndex()`），更新页头 `01/25`；列表末尾直接取最后一页；页码变化时上报 `viewer_slide`（`source=scroll`）。项目打开时为 `01`（不做居中探测，避免一上来就显示 02）。
- 进入 / 退出：手机不做卡片→大图的 660ms FLIP（`startViewerEntry/startViewerExit` 在手机上返回），改用屏幕淡入淡出；返回首页恢复之前滚动位置；从项目页进入的预览仍走 `history.back()` 回到项目页。
- 封底之后追加 `.gallery-other` 两列「其他项目」卡片，点击直接切换项目（无克隆层过渡）。
- 横竖屏 / 跨断点：resize 时若布局模式变化，`renderViewer()` 重建 —— 桌面→手机回到对应页、手机→桌面用 `showSlide(state.slideIndex)`；`sizeArtworkFrame()` 在手机 gallery 模式下直接返回。

### 7.4 验收与回归

- 手机（390×844 / 375×812 / 360×800 / 320×568 / 414×896 / 430×932）：无横向溢出（`document.body.scrollWidth === innerWidth`）、无 404、无 JS 报错；首页 5 张封面按 16:9 完整铺开、无文字层；标题字号加大且与首条经历间距约 52px；预览连续平铺、页码 01→25 正确、视频页可播放、叠层页状态齐全、热区可点；返回首页滚动位置恢复；旋转与跨断点重建正常。
- 桌面回归：1920×1080 / 1440×900 / 1280×800 / 1024×768 / 768×1024 与改动前逐像素对比，除 1px 渐变分隔线的亚像素噪点外完全一致。
- 手机横屏（844×390）仍走原 `max-height:520` 紧凑横屏布局（横向流 + 单帧预览 + 缩略图），与旧版一致。

### 7.5 已知限制

- 手机端不再有卡片→大图共享元素动画、640ms 页间翻页动效与缩略图导航，改为原生滚动体验。
- 叠层页在手机上以「多状态纵向平铺」呈现，而非原位的原位渐隐；页码按项目页数计。
- 视频页在手机上不再页面内静音自动播放，改为点击后在原生全屏播放器播放（带声音，符合移动端自动播放策略）。
- 长列表仅靠 `loading=lazy` 控制加载，未引入虚拟列表；超长项目在低端机上仍需关注滚动性能。

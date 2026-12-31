# LiveCalc × 灵活计算器（FlexiCalc）：UX 与动效实现方案

> 2026-12-31 · 基于 FlexiCalc 官方[核心功能文档](https://flexicalcapp.com/zh-CN/docs/core-features)与[更新日志](https://flexicalcapp.com/docs/cn/changelog)、以及当前 LiveCalc demo 的代码结构分析
> 关联：[结单计算器-特性全集与方案.md](./结单计算器-特性全集与方案.md) · [两App功能对照与需求定义.md](./两App功能对照与需求定义.md) · [DEPLOY.md](./DEPLOY.md)

---

## 〇、结论先行

FlexiCalc 的「手感」不是一整块，而是**三层可拆的能力**：

| 层 | 内容 | 是否动事实源 | 当前形态（单文件 PWA）可行性 | 建议 |
|---|---|---|---|---|
| **A. 呈现动效** | 键盘收放、下滑收键盘、磨砂玻璃、数字脉冲、弹层弹簧、复制浮层、启动防闪现 | ❌ 纯 DOM 表现 | **完全可行**，零架构改动，1–2 天 | ✅ 立刻做 |
| **B. 轻量交互 UX** | 点结果续算、结果预览强化、价位↔流水连线、键盘布局拖拽、拖拽排序 | ⚠️ 视具体项 | **可行**，需加 SVG/指针层与局部状态，1–2 周 | ✅ 选做 P1 |
| **C. 自由画布** | 任意坐标拖拽数字/公式、画布捏合缩放、小地图、对齐辅助线 | ✅ 需要坐标持久化 | **与当前架构冲突**，需重构为二维布局 + 第二份落盘状态 | ❌ 结单场景不建议 |

**最关键的一条判断**：FlexiCalc 最「炫」的自由画布（v1.7.0）恰恰是 LiveCalc 最不该抄的部分。直播间结单的价值是**单手快录 + 行序可对账 + 文本可 diff**；自由拖拽会引入坐标元数据、破坏「行序=录入序」、拖慢高频录入。真正值得抄的是它的**键盘动效、磨砂质感、结果预览、连线可读性**。

---

## 一、FlexiCalc 的 UX / 动效清单（逐项核实）

### 1.1 动效类（来自[更新日志](https://flexicalcapp.com/docs/cn/changelog)）

| 版本 | 动效 / 交互 | 交互意图 |
|---|---|---|
| v1.6.0 | 在键盘区域**向下滑动**快速隐藏键盘 | 单手不用点按钮就能收键盘看长画布 |
| v1.6.2 | 键盘**收起动画**；收起后右下角出现便捷浮标重新展开；8 种键盘风格 | 键盘可临时让出屏幕又随时唤回 |
| v1.6.4 | **自定义键盘布局**：自由拖动按键位置 | 高频键挪到拇指区 |
| v1.6.5 | **数字交互动画**；键盘工具栏半透明；拖动数字到表达式末尾的灵敏度提升；复制 Popover | 数字「活」起来，反馈即时 |
| v1.6.6 | 顶部工具栏**磨砂玻璃背景 + 动画**；公式拖拽由「长按等号 300ms」改为「先选中等号再拖」；标题点击触发菜单（原长按） | 减少长按等待与误触 |
| v1.6.7 | **键盘收起/展开动画更流畅自然**；拖动数字时**连接线实时更新** | 动效与计算关系同步 |
| v1.6.8 | **磨砂玻璃键盘**；修复启动瞬间键盘在页面中部闪现再落底 | 启动稳定、通透质感 |
| v1.7.0 | 自由布局：数字与公式可任意位置拖拽；**画布捏合缩放**；底层重构让拖拽/缩放更跟手 | 从纵向稿纸升级为二维画布 |

### 1.2 UX 类（来自[核心功能](https://flexicalcapp.com/zh-CN/docs/core-features)）

- **实时计算 / 改一处联动**：改任意数字，下游结果级联刷新
- **动态关联**：点上一个结果再按运算符，自动生成依赖它的新表达式
- **结果预览**：输入途中给淡色预览，不必等到提交
- **数字标签**：给数字加「房租 / 工资」等文字标签
- **线条连接**：点结果显示相关数字与公式之间的连接线
- **数字格式**：选中结果点 `#` 调整小数位、千分位、本地化格式
- **大量个性化**：主题色、背景网格、字号/间距/粗体、键盘大小与风格、声音与触感、自动显隐、隐私屏

---

## 二、LiveCalc 现状对照

| FlexiCalc 能力 | LiveCalc 当前 | 差距 |
|---|---|---|
| 实时计算 / 全量联动 | ✅ 每次改动重写 text → 单事务提交 → 全量重解析刷新双区 | 已对齐 |
| 结果预览 | ✅ 输入行 `记 5.9 后 → ¥61.10` 淡色预览 | 已对齐，可加强动效 |
| 自定义数字键盘 | ✅ 4×4 常驻、末列蓝底、`.9`/`×`/`÷` 即点即上屏 | 缺收放动画与下滑手势 |
| 磨砂玻璃 / 键盘风格 | ❌ 纯色 surface | 可低成本补齐 |
| 数字交互动画 | ◐ 仅有 `.pchip.flash` / `.pchip.dec` / `pressed` 缩放 | 可扩展为统一动效语言 |
| 点结果续算 | ❌ 总价只读 | 可做 |
| 连接线 | ◐ 轻量「同价位行」列表 | 可做 SVG 连线 |
| 键盘布局拖拽 / 8 风格 | ❌ | 可做低配版 |
| 自由画布 / 捏合缩放 | ❌ | 建议不做（见第四节） |
| 触感 / 声音 | ❌ | iOS Web 无 `navigator.vibrate`，需原生 |

---

## 三、分层技术方案

### A 层：呈现动效（推荐先做，零架构改动）

**1. 键盘收放 + 下滑收键盘**

当前 `#keypad` 用 `display:none` 切换（`body.no-keypad` / `body.sheet-open`），无法做过渡。改为固定高度 + `transform: translateY(100%)`：

```css
#keypad{transition:transform .28s cubic-bezier(.22,1,.36,1)}
body.no-keypad #keypad,body.sheet-open #keypad{transform:translateY(100%);pointer-events:none}
body.no-keypad #inputbar,body.sheet-open #inputbar{transform:translateY(100%);pointer-events:none}
#app{padding-bottom:calc(var(--kbd-h) + env(safe-area-inset-bottom))}
```

- 收起态右下角放一个 44pt 浮标（对应 v1.6.2），点击恢复
- 下滑手势：在 `#keypad` 上监听 `touchstart/touchmove/touchend`，`deltaY > 60px` 且垂直分量大于水平分量时收起；注意与 `touch-action: manipulation` 共存（不要设 `none`，否则页面不能滚动）
- **启动防闪现**（v1.6.8 修复过的问题）：`fitViewport()` 在首帧前同步设置 `--vvh`，键盘初始就定位在底部，不要先渲染在中间再过渡

**2. 磨砂玻璃**

```css
header,#keypad,#inputbar,.sheet{
  background:color-mix(in srgb,var(--surface) 82%,transparent);
  backdrop-filter:blur(18px) saturate(180%);
  -webkit-backdrop-filter:blur(18px) saturate(180%);
}
```

iOS PWA 支持 `-webkit-backdrop-filter`；深色模式下效果更明显，浅色下控制在 82% 不透明度避免文字对比度下降。

**3. 数字动效语言（统一现有零散动画）**

- 只动画 `transform` 和 `opacity`（不触发布局），时长 150–250ms，曲线 `cubic-bezier(.22,1,.36,1)`
- `+1`：chip 轻微弹起 + 数字上滚淡入（可用两层文本做 6px translateY 交替）
- 长按 `−1`：保留现有 `.pchip.dec` 警告描边闪 + 琥珀色 toast
- 落盘成功：流水末尾新 token 左侧蓝条 0.2s 淡入（已有 `.rtoken.last` 静态样式，补 `@keyframes`）
- 加 `prefers-reduced-motion: reduce` 统一降级为无动画

**4. 弹层与复制 Popover**

- sheet 由 `transform: translateY(100%)` 弹簧曲线入场，取代直接出现
- 点流水 token 的操作改为锚定在该 token 附近的 Popover（对应 v1.6.5），避免底部大 sheet 遮挡正在录入的上下文

**5. 启动时状态栏与首帧**

沿用已做的 `header` 吸收 `env(safe-area-inset-top)` + `status-bar-style=default`，并把 `render()` 放在 `Storage.open()` 完成后一次性执行，避免「¥0.00 一闪 → 真实总价」的闪烁。

### B 层：轻量交互 UX（P1，按收益排序）

| 项 | 实现方案 | 对事实源的影响 |
|---|---|---|
| **点结果续算** | 点 `#hd-total` 或「合计」把当前总价填入输入显示行并进入「续算」态；下一次 `×`/`÷`/`记一笔` 按前缀 fold 追加一行 | 仅追加一行 `* N` / `/ N` 或运算行，不破坏单源 |
| **价位 ↔ 流水连线** | 在 `#app` 上叠一层 `<svg>` pointer-events:none；选中某个 `.pchip` 时，用 `getBoundingClientRect()` 找到所有同价位 `.rtoken`，画贝塞尔曲线；`ResizeObserver` + `scroll` + `requestAnimationFrame` 重算 | 零落盘，纯视觉派生（现有「同价位行」列表的升级版） |
| **键盘布局拖拽** | 用 Pointer Events 拖放按键，`localStorage` 存一份键序偏好（与账本数据无关，属于设备偏好）；提供「恢复默认」 | ✅ 不进账本文本，符合单源约束 |
| **键盘风格低配版** | 2–3 套 CSS 变量皮肤（经典灰 / 蓝底运算符 / 磨砂），设置页切换存 `localStorage` | ✅ 同上 |
| **公式行拖拽排序** | ⚠️ 若做，必须重写 `.txt` 中对应行顺序再全量重解析；会与「行序=录入序」对账不变量冲突 | ⚠️ 建议**不做**，或仅允许在派生视图里拖拽排序 |

### C 层：自由画布（不推荐）

FlexiCalc v1.7.0 的自由布局需要：

1. 每个数字/公式单元存二维坐标 `(x, y)`，要么进账本文本（如 `@pos 12 340`），要么另存一份布局文件 → **引入第二份落盘状态**，破坏「text 唯一事实源」
2. 画布容器改为绝对定位 + 平移/缩放矩阵（`transform: translate() scale()`），命中测试与滚动、安全区、键盘避让都要重算
3. 捏合缩放 + 拖拽 + 点按 + 长按减一 + 双击禁放大，手势冲突复杂度陡增（FlexiCalc 自己在 v1.6.8 就修过键盘左滑与侧边栏手势冲突）
4. 对直播间结单的实际收益：**负**——录入节奏是「连续点价位 + 偶尔敲新价」，不需要拖来拖去；几十个价位单元在自由画布上反而更难找

如果将来真要二维画布，应视为**另一个产品**，另起仓库与数据模型（DOM absolute 或 Canvas/SVG 渲染器 + 独立布局元数据），不要在原账本文本上硬加坐标。

---

## 四、iOS PWA 与原生 SwiftUI 的能力边界

| 能力 | 单文件 PWA（当前形态） | 原生 SwiftUI / UIKit |
|---|---|---|
| 键盘收放、磨砂、弹簧、数字动效 | ✅ CSS / WAAPI / Pointer Events | ✅ `withAnimation(.spring)` / `matchedGeometryEffect` |
| 下滑收键盘、拖拽、捏合缩放 | ✅（手势冲突需自行处理） | ✅ `DragGesture` / `MagnificationGesture` / `UIGestureRecognizer` |
| SVG 连接线实时跟随 | ✅ `getBoundingClientRect` + `ResizeObserver` | ✅ `Canvas` / `GeometryReader` |
| 触觉反馈（Taptic Engine） | ❌ iOS Safari 无 `navigator.vibrate` | ✅ `UIImpactFeedbackGenerator` |
| 系统键盘自定义 accessory bar | ❌ 只能 `<input>` 走系统键盘 | ✅ `inputAccessoryView` |
| 音量键连发、摇一摇撤销 | ❌ | ✅ |
| iCloud Documents 自动同步 | ❌ 只能手动导出 | ✅ 但需付费 Apple Developer Program（¥688/年）+ Xcode + entitlement |
| 发布与更新 | ✅ `git push` 即生效，无需重装 | ❌ TestFlight / App Store 审核，或免费签名 7 天过期 |

**结论**：A 层 + B 层全部落在 PWA 能力内，且与「手动存 iCloud、`git push` 热更新」的部署优势完全兼容；只有触感、系统级手势和真 iCloud 自动同步才需要原生，而这些不是当前 UX 的瓶颈。

---

## 五、推荐分期与不变量

**P0（A 层，建议立刻做）**
1. 键盘收放过渡 + 右下角唤回浮标 + 下滑收键盘
2. `backdrop-filter` 磨砂键盘与工具栏
3. 统一数字动效（`+1` 弹入 / `−1` 警告闪 / 新 token 淡入 / `prefers-reduced-motion`）
4. 底部 sheet 改弹簧入场，操作菜单改锚定 Popover

**P1（B 层，看使用反馈再做）**
5. 点总价续算
6. 价位 ↔ 流水 SVG 连线
7. 键盘布局拖拽 + 2–3 套键盘风格

**明确不做**：自由画布、捏合缩放、8 套皮肤、触感/声音、连接线完整版上下游图。

**必须守住的不变量**：
- `text` 仍是唯一活事实源；所有动效只作用于 DOM 呈现，不新增持久化状态（键盘布局/皮肤属于设备偏好，与账本分离）
- 行序 = 录入序；不做行拖拽重排
- 金额整数分、禁浮点；`Σ(净个数×价) ≡ 小计`
- 动画只碰 `transform`/`opacity`， dozens 档位下保持 60fps；`prefers-reduced-motion` 降级
- 每次改动的 `APP_VER` 与 `sw.js` 的 `CACHE` 同步递增，确保 iPhone 主屏重开即拿到新动效

---

## 主要来源

- [FlexiCalc 核心功能文档](https://flexicalcapp.com/zh-CN/docs/core-features)
- [FlexiCalc 更新日志（v1.6.0–v1.7.0）](https://flexicalcapp.com/docs/cn/changelog)
- [灵活计算器（FlexiCalc）功能与版本镜像](https://qudao.funnycafe.top/zh/certificate/ling-huo-ji-suan-qi-li-cai-dai-kuan-ji-suan)
- 本地：[两App功能对照与需求定义.md](./两App功能对照与需求定义.md) · [结单计算器-特性全集与方案.md](./结单计算器-特性全集与方案.md)

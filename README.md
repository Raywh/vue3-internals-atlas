# Vue 3 内核地图

把 `vuejs/core` 的 233 个源文件变成三件可用的东西：**一张结构地图、一本设计精读、一个能打断点的调试台**。

基于 `vuejs/core @ 3.5.46`（提交 `7de9e41`）。

- 在线：<https://raywh.github.io/vue3-internals-atlas/>
- 教程：<https://raywh.github.io/vue3-internals-atlas/vue-tutorial.html>
- 地图：<https://raywh.github.io/vue3-internals-atlas/vue-graph.html>
- 调试：<https://raywh.github.io/vue3-internals-atlas/debug-lab.html>

## 三个页面

| 页面 | 它回答什么 | 规模 |
|---|---|---|
| `vue-tutorial.html` | **为什么这样设计**：每章一个设计问题（约束 → 朴素解为什么坏 → Vue 的选择 → 代价与边界），配可运行实验 | 12 章 · 23 个实验 · 57 条陷阱 |
| `vue-graph.html` | **结构长什么样**：233 个文件的四维索引（职责 / 强关联 / 对外符号 / 不可推断约束）+ 源码摘录 + 读码卡 | 50 张卡 · 259 条注解 · 9189 行摘录 |
| `debug-lab.html` | **亲手验证**：从源码现打的 dev 构建 + 内联源码的 sourcemap，DevTools 里能停在 `.ts` 上 | 3 组断点实验 |

三者互相链接：教程里每个 `packages/…:行` 点开就是地图里的那个节点；地图里每张读码卡都有「去调试」告诉你断在哪一行、该看哪个变量。

## 教程的 12 章

| # | 设计问题 |
|---|---|
| 01 | 响应式：Proxy、三张表，和一次 3.5 的重构 |
| 02 | 依赖图的数据结构：链表、版本号、引用计数 |
| 03 | 渲染器：vnode、patch，和「谁该被复用」 |
| 04 | 编译期与运行期的契约：两个位掩码 |
| 05 | 编译器为什么生成代码，而不是解释 AST |
| 06 | 组件为什么需要 instance 这层对象 |
| 07 | 更新粒度：Block Tree 与「整块跳过」 |
| 08 | 宿主无关：渲染器为什么不认识 DOM |
| 09 | 调度：为什么更新要晚一点发生 |
| 10 | 时序与边界：为什么有的钩子看到的 DOM 是旧的 |
| 11 | 水合：为什么是「修」而不是「重渲染」 |
| 12 | 收口：Vue 反复在用的十种手段 |

每个实验都是可断言的：页面里真跑一遍，自动判定 `expect` 文本是否出现，失败会在卡片上标红。

## 读码卡

50 个核心文件有读码卡，结构固定：

```
角色       这个文件在系统里是干嘛的
数据流     输入 → 输出（一行）
①②③       代码里的行级注解，每条讲「为什么」而不只是「做了什么」
去调试     断点位置 + 到那儿该看什么变量
反例       换成别的设计会怎样
```

地图左上角的 `★ 读码卡` 可以只显示这 50 个文件。7 个 `index.ts` 桶文件会显式标注「只有 re-export，没有读码卡」——不假装有解读。

## 调试台怎么用

1. 打开 `debug-lab.html`
2. `F12` → Sources 面板 → `Ctrl+P` 搜 `effect.ts`
3. 第 162 行应是 `run(): T {`，在这里下断点
4. 回页面点「运行（先下断点再点）」

页面里的 `vue.debug.js` 是 `tutorial/build-debug.mjs` 从源码打的：未压缩、`--sourcemap --sources-content`，所以 `.ts` 原文被内联进 map，不依赖你本地有仓库。

## 校验

每次构建都跑同一套检查，全绿才发布：

```
API 索引 1266 符号 → 白名单 24 条断言
教程 12 章 23 实验 → 23/23 通过 · 80 个 API 链接无死链
图谱 233/233 有摘录 · 50 张卡 259 条注解 · 0 条越界
sourcemap 7 个断点行全部反解回 .ts
```

## 本地构建

```powershell
node tutorial/build-api-index.mjs   # graph.json → api-index.json
node tutorial/build-tutorial.mjs    # chapters/*.json → vue-tutorial.html
node tutorial/verify-demos.mjs      # 无头 Chrome 跑全部实验
node tutorial/check-links.mjs       # 死链检查
node build-sources.mjs              # vue-core → sources.json（摘录 + 读码卡）
node build-html.mjs                 # → vue-graph.html
node build-debug.mjs                # → vue.debug.js + .map（在 tutorial/ 下）
node tutorial/serve.mjs             # 本地起服务，调 sourcemap 最稳
```

需要本地有一份 `vue-core`（`git clone https://github.com/vuejs/core.git`，checkout `v3.5.46`）。

## 一些边界，先说清楚

- **教程内联的是生产构建**：dev 警告在这些页面里不存在，所以涉及警告的实验改成看行为差异（ch06 里写明了）。
- **手写 `h()` 没有编译期优化**：patchFlag 为 0，等价于 Vue 2 的 diff——教程 ch04 有对照实验。
- **读码卡只覆盖章节必读的 50 个文件**：其余 183 个只有源码摘录，不做解读。
- **调试台依赖地图**：`tutorial/vendor/vue.debug.js.map` 在仓库里（2.7 MB），删了就只能看到打包后的 JS。

## License

MIT。Vue 源码版权归 Vue.js 团队（MIT）。

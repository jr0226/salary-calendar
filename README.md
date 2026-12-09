# Salary Calendar · 实时日历工资计算器

一个**纯单文件、零依赖**的轻量级网页端实时工资计算器，结合真实月历排班与系统级全局置顶悬浮小窗（Document Picture-in-Picture），双击 `index.html` 即可在浏览器中直接运行。

---

## ✨ 核心亮点

- **实时跳动计薪**：每 `100ms` 刷新一次今日已赚金额（保留 4 位小数），采用 `tabular-nums` 等宽数字排版，数字跳动不抖动；浏览器标签页标题同步显示当前收益。
- **真实月历动态排班**：自动读取系统当前年月，默认将周一至周五标为出勤、周末标为休息；**点击日历任意日期**即可切换“出勤 / 休息或请假”，并按当月实际有效出勤天数 $N$ 实时重算日薪（`日薪 = 月薪 ÷ N`）与秒薪，确保月底累计刚好等于完整月薪。
- **系统级全局置顶悬浮小窗**：点击顶部 **置顶小窗** 按钮，优先调用原生 `Document Picture-in-Picture API` 弹出紧凑悬浮窗（约 `340×215`），可全局置顶在 Word、Excel、IDE、微信等所有桌面应用最前方；不支持该 API 的环境会自动降级为 `window.open` 精简小窗。
- **纯单文件零依赖**：所有 HTML / CSS / JS 均内聚于单个 `index.html`，无需后端服务或构建工具，配置与日历数据按 `YYYY-MM` 自动保存在浏览器 `localStorage` 中。

---

## 🚀 快速使用与本地预览

1. 直接双击打开 `index.html`（推荐使用 **Chrome** 或 **Edge** 浏览器以体验系统级全局置顶小窗）。
2. **置顶悬浮窗**：点击顶部 **置顶小窗** 按钮，即可将实时收益、进度条、本月累计与下班倒计时置顶悬浮在桌面任意位置。
3. **修改薪资与工时**：点击右上角 **设置** 按钮，可自定义货币符号（默认 `RM`）、月薪（默认 `4000`）、上下班时间（默认 `08:30 - 18:00`），或一键切换 `4k / 8:30-18:00` 与 `1k / 8:30-17:30` 预设。
4. **排班调整**：直接点击下方月历中的任意日期即可请假或加班；点击 **重置本月日历** 可恢复默认周一至周五排班。
5. **演示模式**：在非工作时间或休息日，可点击 **演示** 按钮预览实时跳动效果。

---

## 🌐 一键部署指南（纯静态托管）

本项目为纯静态单文件应用，可零配置部署到任意静态托管平台：

### Vercel
```bash
npx vercel --prod
```
或直接在 Vercel 控制台导入 GitHub 仓库，Framework Preset 选择 `Other`，无需构建命令即可上线。

### Render (Static Site)
1. 在 Render 新建 **Static Site** 并关联本 GitHub 仓库。
2. `Build Command` 留空，`Publish Directory` 填写 `.`，点击部署即可。

### Docker + Nginx
```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

---

## 📁 项目结构与技术栈

```text
salary-calendar/
├── index.html      # 完整单文件应用（UI、日历排班、计薪引擎、PiP 悬浮小窗）
├── .gitignore      # Git 忽略规则
└── README.md       # 项目说明文档
```

**技术栈**：HTML5 · CSS3（Dark Glassmorphism 暗色磨砂玻璃 + 响应式布局）· Vanilla JavaScript · Document Picture-in-Picture API · Web Storage (`localStorage`)

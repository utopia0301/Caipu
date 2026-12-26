# EU4 控制台指令全收录 (v12.1 极速性能优化 · Git 多文件部署版)

专为《欧陆风云4》(Europa Universalis IV) 打造的离线/在线两用控制台速查与战术工作台：收录 **3,177 条控制台指令（含 3,000 条去重官方 Wiki 全 DLC 事件）**、976 国家代码、80 热门省份、50 国历史崛起模拟、陆/海智能配兵工作台、25 理念组政策搭配器、26 全球奇观与 12 套一键省包。

## 目录结构

```text
.
├── index.html               # 主页面入口（零内联脚本，严格 CSP，支持自动版本更新检测）
├── .nojekyll                # 禁用 GitHub Pages 的 Jekyll 编译，静态资源直出
├── assets/
│   ├── styles.css           # 全站样式表（含 v12.1 零掉帧动画与合成层优化）
│   └── logo.svg             # 矢量站点徽标（Favicon + 离线兜底图标）
└── js/
    ├── data-core.js         # 177 条核心破局/特质/宗教指令 + 976 国家 Tag + 80 热门省份
    ├── data-events.js       # 3,000 条官方 Wiki 全 DLC 经典事件库
    ├── data-workbenches.js  # 50 国崛起路线、开局连招、28 篇实战 Wiki、理念/奇观/省包数据
    └── app.js               # 主交互引擎（按需懒渲染、全局联动、陆海配兵、命令面板、置顶浮窗）
```

## 快速部署到 Git

### 1. GitHub Pages（推荐）
1. 将本压缩包解压到你的 Git 仓库根目录（确保 `index.html` 位于根目录）。
2. 提交并推送至 GitHub：
   ```bash
   git add .
   git commit -m "Deploy EU4 Console v12.1 multi-file edition"
   git push origin main
   ```
3. 在仓库的 **Settings → Pages → Build and deployment** 中选择 `Deploy from a branch` → `main` → `/ (root)` 保存即可。

### 2. Cloudflare Pages / Vercel / Netlify
* 无需构建命令（Build command 留空），输出目录设为根目录 `.` 即可零配置上线。

### 3. 本地离线使用
* 所有脚本采用标准 `defer` 顺序加载，不依赖构建工具或本地服务器，直接双击 `index.html` 亦可离线流畅运行。

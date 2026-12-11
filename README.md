# 刘佳华 · 内容运营作品集（GitHub 版）

一个**纯静态、零构建、零依赖**的个人作品集单页网站：HTML + CSS + 原生 JavaScript，响应式适配桌面与手机，支持暗色模式、作品详情、图片灯箱、视频播放与简历下载。

- 定位：B 端产品营销 / 企业品牌内宣 / C 端新媒体三类场景
- 内容：作品案例、项目背景与动作、数据成果、技能工具、经历与教育
- 在线版（豆包托管）：https://xcnryledxmi5.doubao.link/app/app_17kk520u8gy

> ⚠️ **公开到 GitHub 前必读（隐私与合规）**
> 当前仓库是**与在线版一致的「原样版」**，包含：① 页面可见的内部产品名（MyAI / AI Builder / T&E Agent / SkillHub 等，与简历一致）；② 源码中 `briefOnly` 隐藏段（页面不显示，但「查看网页源代码」可见）的内部团队名、精确效率数据、内部技术栈与出镜措辞；③ 手机号 / 微信号（二者相同）、邮箱与简历 PDF；④ 视频、截图、海报画面内可能出现的内部界面、同事人脸、客户数据或第三方人物。
> **若仓库设为公开（Public）并开启 GitHub Pages，以上内容任何人都能查看源码、下载全部素材，且会被搜索引擎收录、可被 fork。** 建议：
> - 先建 **Private 私有仓库**备份与投递；
> - 若要公开，请先对照 [`敏感素材排查清单.md`](./敏感素材排查清单.md) 决定保留 / 打码 / 替换 / 移除，并可让助手生成「脱敏公开版」；
> - 第三方人物稿（如《一次台风中的坚守》）与含品牌标识（如奔驰 BMBS）的素材，公开前请确认授权。

---

## 一、本地预览

本项目是纯静态页面，**推荐用本地静态服务器**打开（直接双击 `index.html` 通常也能运行，但部分浏览器对本地文件的视频/字体策略更严格）：

```bash
# 进入本目录后执行（Python 3，macOS 自带）
python3 -m http.server 8000
```

然后浏览器访问 <http://localhost:8000> 。停止服务：在终端按 `Control + C`。

## 二、目录结构

```
portfolio-github/
├── index.html                 # 网站全部结构 / 样式 / 脚本（单文件，内联 CSS+JS）
├── assets/                    # 178 个本地素材（图片 / 视频 / 图标 / 简历 PDF）
│   ├── *.jpg / *.png / *.svg  # 海报、长图、封面、头像、图标
│   ├── *.mp4                  # 7 个作品视频（约 104MB）
│   └── *.pdf                  # 简历 PDF
├── 敏感素材排查清单.md         # 每个作品引用了哪些文件、哪些建议优先排查
├── README.md                  # 本文件
├── .gitignore
└── .nojekyll                  # 让 GitHub Pages 跳过 Jekyll，保证资源原样发布
```

> `assets/` 内文件名是素材的唯一标识（token），**请勿单独重命名或删除**，否则页面会裂图；新增素材时在 `index.html` 中按 `assets/文件名` 引用即可。

## 三、部署到 GitHub Pages（推荐命令行）

1. 在 GitHub 新建一个**空仓库**（建议先选 **Private**），例如 `portfolio`，不要勾选初始化 README。
2. 在本目录执行（把 `你的用户名` / `仓库名` 换成实际值）：

```bash
git init -b main
git config user.name  "刘佳华"
git config user.email "liujiahua221@163.com"   # 若不想暴露真实邮箱，可改用 GitHub noreply 邮箱
git add .
git commit -m "feat: 刘佳华内容运营作品集首版"
git branch -M main
git remote add origin https://github.com/你的用户名/portfolio.git
git push -u origin main
```

> 推送需要你的 GitHub 账号认证：可使用 GitHub 用户名 + Personal Access Token（勾选 `repo` 权限），或安装 [GitHub CLI](https://cli.github.com/) 后 `gh auth login`，或使用 GitHub Desktop 图形化推送。

3. 开启 Pages：仓库 **Settings → Pages → Build and deployment → Source 选 `Deploy from a branch` → Branch 选 `main`、目录选 `/ (root)` → Save**。
4. 等待 1–2 分钟，访问：`https://你的用户名.github.io/portfolio/`。
5. 若仓库是 **Private**，GitHub Pages 需 Pro 套餐；私有库仅作备份/投递时，可不开启 Pages，直接把仓库链接或打包文件发给面试官。

> 本站使用 hash 路由（`#/project/xxx`），资源全部为相对路径 `assets/...`，因此无论部署在用户主页根路径（`用户名.github.io`）还是项目子路径（`用户名.github.io/portfolio/`）都能正常显示。

## 四、更新内容

1. 直接编辑 `index.html`（文案 / 结构 / 样式 / 脚本都在这一个文件）；替换素材时把新文件放进 `assets/` 并更新引用。
2. 本地 `python3 -m http.server 8000` 自检无误后：

```bash
git add .
git commit -m "update: 描述本次改动"
git push
```

3. 推送后 Pages 会自动重新部署（约 1 分钟）。

## 五、技术说明

- 纯 HTML/CSS/原生 JS，无框架、无构建步骤、无 npm 依赖；
- 响应式：桌面 1280 / 移动 390 均已验证无横向溢出；
- 支持明暗主题切换（记忆到 localStorage）、作品 Tab 切换、详情页、图片灯箱（Esc 关闭）、视频播放、简历下载；
- 字体走公网 CDN（Inter + Noto Sans SC），并配置了系统字体回退，离线时仍可正常阅读；
- 公众号 / 企业微信文章为外部链接，点击在新标签页打开。

## 六、版权与使用

- 本站作品（海报、长图、视频、文案）版权归原作者及对应权利人所有，仅用于个人求职展示；
- 内宣物料、客户案例、第三方人物稿等如涉及前雇主或第三方权益，公开发布前请确认授权范围；
- 简历 PDF 与联系方式仅用于求职沟通，请勿用于其他用途。

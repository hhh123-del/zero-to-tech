---
title: 全栈开发
description: Linux/Git、Web 基础、HTML、模块化、Vite、React/Next、后端 API 与 FastAPI
order: 2
---


# 2.1 Linux、Git 与 Web 基础

## 一、Linux 终端常用命令

| 命令 | 作用 |
| ----- |----- |
|`ls`|列出当前目录下的文件 |
|`pwd`|查看当前所在路径 |
|`cd 目录名`|进入某个目录；`cd ..` 返回上一级；`cd ~` 回到用户主目录；`cd /` 进入根目录 |
|`touch 文件名`|创建空文件 |
|`rm 文件名`|删除文件；`rm -r 目录` 删除文件夹|
|`mkdir 目录名`|创建文件夹 |
|`cat 文件名`|查看文件内容 |
|`clear`|清空终端屏幕|
|`vim 文件名`| 编辑文件：`i` 进入编辑，`Esc` 退出编辑，`:wq` 保存退出（`:q!` 不保存退出） |
---


## 二、Git 全套操作

### 1. 初次全局配置（只执行一次）

```bash
git --version                     # 查看 git 版本，确认安装成功
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

### 2. 本地仓库操作

```bash
git init                          # 在当前文件夹初始化 git，生成隐藏目录 .git
git add 文件名                    # 把指定文件加入暂存区
git add .                         # 把当前目录的全部改动加入暂存区
git commit -m "提交描述文字"      # 提交暂存区，生成本地版本快照
git status                        # 查看文件状态，哪些改动还没提交
git log --oneline                 # 简洁查看所有提交记录
git checkout 提交id               # 回退到历史某次提交
git checkout main                 # 切回 main 分支最新版本
touch .gitignore                  # 配置忽略文件，写在这里的文件不会被 git 追踪
```

### 3. SSH 密钥配置（本地 ↔ GitHub，免密 push / pull）

> 目的：让本地电脑和 GitHub 建立 SSH 信任，之后 push / pull 不用每次输入账号密码。

```bash
ssh-keygen -t ed25519 -C "你的 GitHub 注册邮箱"
```

生成后，本地 `~/.ssh` 目录下有两个文件：

- `id_ed25519`：私钥，本地保留，不能泄露；
- `id_ed25519.pub`：公钥，复制全部内容，粘贴到 GitHub 的 Settings → SSH keys。

### 4. 本地仓库关联 GitHub 远程仓库

> 先在 GitHub 网页新建一个空仓库，复制仓库的 SSH 地址，格式类似 `git@github.com:用户名/仓库名.git`。

```bash
git remote add origin git@github.com:用户名/仓库名.git   # 绑定远程仓库，远程别名叫 origin（名字可自取）
git branch -M main                                      # 把本地分支重命名为 main
git push -u origin main                                 # 第一次推送本地 main 分支到远程
```

### 5. 日常 push / pull

```bash
git push origin main      # 把本地提交推送到 GitHub 远程
git pull origin main      # 拉取 GitHub 远程最新代码到本地
git clone ssh仓库地址     # 把 GitHub 远程仓库完整下载到本地
```

### 6. 云服务器连接 GitHub

> 云服务器上也要生成 SSH 密钥，把公钥加到 GitHub，服务器才能执行 `git pull` 拉取代码。

```bash
ssh-keygen -t ed25519 -C "邮箱"   # 在云服务器终端执行，步骤同上
# 复制 .pub 公钥内容，添加到 GitHub 的 SSH keys
git clone xxx(ssh地址)            # 服务器下载仓库
git pull                          # 服务器拉取更新代码
```
---
## 三、Web 互联网基础

### 1. 四个基本概念

- **服务器**：一台 24 小时开机的远程电脑，提供网页、接口、静态文件等资源，对外提供访问。
- **IP 地址**：网络中每台设备的唯一编号，用来定位机器，例如 `12.12.12.12`。
- **域名**：给 IP 起的好记的名字，例如 `github.com`。人记域名，机器识别 IP。
- **DNS**：域名解析，负责把域名翻译成 IP。

> DNS 流程：浏览器输入网址 → 请求 DNS 服务器 → DNS 返回对应服务器的 IP → 浏览器拿着 IP 去访问服务器。

### 2. 端口：一台服务器靠端口区分服务

- `80` 端口：HTTP 普通网页
- `443` 端口：HTTPS 加密网页

### 3. 一次完整的访问流程

浏览器输入 URL → DNS 解析域名得到 IP → 通过 IP + 端口访问服务器 → 服务器返回 response 响应 → 浏览器解析响应，渲染网页给用户。

### 4. SSH 协议：操作远程机器

SSH 是安全外壳协议，用于本地电脑远程登录、操作另一台电脑（云服务器）。

```bash
ssh 用户名@服务器IP
# 示例：ssh ubuntu@120.xx.xx.xx
```

前提：服务器开启 SSH 服务，默认端口 22。

两种使用场景：

- 本地电脑 SSH 登录云服务器，操作服务器；
- 用 SSH 密钥完成本地 ↔ GitHub、云服务器 ↔ GitHub 的免密通信。
---

## 四、Nginx Web 服务器

### 1. 安装与常用命令（Ubuntu）

```bash
sudo apt update
sudo apt install nginx -y
systemctl status nginx          # 查看 nginx 运行状态
sudo systemctl reload nginx     # 修改配置后重载生效
sudo nginx -t                   # 校验配置文件语法是否正确
```

### 2. 重要目录与文件

| 路径 | 作用 |
| --- | --- |
| `/usr/bin/nginx` | nginx 可执行程序 |
| `/etc/nginx/` | nginx 全部配置的存放根目录 |
| `/etc/nginx/nginx.conf` | nginx 总入口配置文件 |
| `/etc/nginx/sites-available/` | 各个网站站点的配置，`default` 是默认站点配置 |
| `/etc/nginx/sites-enabled/` | 已启用的站点，软链接指向 `sites-available` 里的配置 |
| `/var/www/html` | nginx 默认的网页静态文件存放目录 |
| `/var/log/nginx/` | nginx 的访问日志、错误日志 |

### 3. 配置的核心逻辑

访问流程：浏览器请求 IP / 域名 → nginx 接收请求 → 按配置转发到对应项目文件夹 → 返回网页内容。

具体做法是修改 `/etc/nginx/sites-available/default`，把 `root` 字段改成项目的静态文件目录。修改完成后：

1. `sudo nginx -t` 校验配置语法；
2. `sudo systemctl reload nginx` 重载配置生效。

### 4. 权限问题

网页项目文件夹需要 nginx 用户可访问。权限不足时，用 `chmod` 给其他用户加上该目录的执行权限（能进入这个目录）：

```bash
sudo chmod o+x 网页项目文件夹地址
```

# 2.2 HTML 基础知识

## 一、HTML 基本文档结构

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <!-- 头部区域 -->
</head>
<body>
  <!-- 主体区域 -->
</body>
</html>
```

- `<!DOCTYPE html>`：文档声明，告诉浏览器这是 HTML5 网页，必须写在第一行。
- `<html lang="zh-CN">`：整个网页的根标签，`lang="zh-CN"` 表示网页语言是中文。
- `<head></head>`：头部，存放网页元信息，内容不会直接显示在页面上。
- `<body></body>`：主体，页面所有看得见的内容全部写在这里。
---

## 二、head 里可以放什么

head 负责网页的描述、配置和引入外部资源，不在页面中渲染展示。

1. `<meta charset="UTF-8">`：设置网页字符编码，防止中文乱码。
2. `<title>页面标题</title>`：浏览器标签页上显示的标题。
3. `<link rel="stylesheet" href="./style.css">`：引入外部 CSS 样式文件。
4. `<style></style>`：在页面内直接写 CSS（内嵌样式）。
5. `<meta name="description" content="网页描述">`：网页简介，给搜索引擎看。
6. `<script src="./script.js"></script>`：引入 JS 脚本，也可以写在 body 末尾。
---

## 三、body 里可以放什么

body 中写用户肉眼可见的全部页面内容。

- 标题：`<h1>` ~ `<h6>`，一级到六级标题
- 段落：`<p>段落文字</p>`
- 块容器：`<div></div>`，用来划分页面区块
- 行内容器：`<span></span>`，包裹一小段文字
- 图片：`<img src="图片地址" alt="图片描述">`
- 超链接：`<a href="跳转地址">跳转文字</a>`
- 按钮：`<button>按钮</button>`
- 列表：`<ul><li></li></ul>`、`<ol><li></li></ol>`
- 输入框：`<input>`

示例：

```html
<body>
  <h1>大标题</h1>
  <div>
    <p>这是一段普通的段落文字</p>
    <button>点击按钮</button>
  </div>
</body>
```
---
# 2.3 HTML 结构、样式、行为三者分离

## 一、为什么要分离

把三类代码拆开，不要全部堆在一个 html 文件里，方便维护。

| 分类 | 负责什么 | 存放文件 |
| --- | --- | --- |
| 结构 | 页面骨架、标签、文字内容 | index.html |
| 样式 | 颜色、大小、布局、美化页面 | style.css |
| 行为 | 交互逻辑：点击、修改内容、运算 | script.js |
---

## 二、分离步骤

### 1. 结构：index.html

只专注写标签与内容，尽量不写 CSS，也不写 JS 逻辑。

### 2. 抽离样式到 style.css

1. 新建 `style.css`，写所有样式代码；
2. 在 index.html 的 `<head>` 里引入：

```html
<link rel="stylesheet" href="./style.css">
```

### 3. 抽离行为到 script.js

1. 新建 `script.js`，写全部 JavaScript 交互代码；
2. 在 index.html 中引入，一般放在 `</body>` 前面：

```html
<script src="./script.js"></script>
```
---
## 三、完整示例

### 1. index.html

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>示例页面</title>
  <!-- 引入外部 css 样式 -->
  <link rel="stylesheet" href="./style.css">
</head>
<body>
  <h1>演示标题</h1>
  <p id="text">原始文字</p>
  <button id="btn">点我修改文字</button>
  <!-- 引入外部 js 脚本，放在 body 末尾 -->
  <script src="./script.js"></script>
</body>
</html>
```

### 2. style.css

```css
h1 {
  color: #333;
}

#text {
  font-size: 16px;
}
```

### 3. script.js

```javascript
function changeText() {
  document.getElementById("text").textContent = "文字被修改了";
}

// 把事件绑定也放在 js 里，html 中不写 onclick
document.getElementById("btn").addEventListener("click", changeText);
```
---
## 四、分离的好处

1. html 只管内容，css 只管外观，js 只管交互；
2. 文件分工清晰：改样式不用动 html，改逻辑不用动样式。
---

# 2.4 前端模块化（ES Module）

## 一、早期写法：结构 / 样式 / 交互分离（非模块化）

### 1. 文件结构

```plaintext
├── index.html
├── style.css
├── utils.js
└── cards.js
```

### 2. index.html

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>页面</title>
    <!-- 引入外部 css 样式 -->
    <link rel="stylesheet" href="./style.css">
</head>
<body>
    <h1>页面标题</h1>
    <div id="cardWrap"></div>

    <!-- 按顺序引入多个 js 脚本 -->
    <script src="./utils.js"></script>
    <script src="./cards.js"></script>
</body>
</html>
```

### 3. style.css

```css
h1 {
    color: #333;
}
#cardWrap {
    margin: 10px;
}
```

### 4. utils.js

```javascript
// 变量全部挂载到 window 全局对象
window.formatData = function () {
    console.log("格式化数据");
}
```

### 5. cards.js

```javascript
// 依赖 utils.js，必须保证 utils 先加载
window.renderCard = function () {
    window.formatData();
    console.log("渲染卡片");
}
```

### 6. 旧方案的问题

1. JS 全部暴露到 window 全局，容易命名冲突；
2. html 需要手动写多个 `<script>`，必须严格控制引入顺序；
3. 文件一多就难维护，没有统一入口。
---

## 二、现代写法：ES Module 模块化

### 1. 改造后的文件结构

新增 `main.js` 作为统一入口：

```plaintext
├── index.html
├── style.css
├── utils.js
├── cards.js
└── main.js    # 【新增】模块统一管理入口
```

### 2. 改造后的 index.html

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>页面</title>
    <link rel="stylesheet" href="./style.css">
</head>
<body>
    <h1>页面标题</h1>
    <div id="cardWrap"></div>

    <!-- 只引入这一个脚本，type="module" 开启 ES 模块化 -->
    <script type="module" src="./main.js"></script>
</body>
</html>
```

html 的变化点：

1. 删除分散的多个 `<script src="xxx.js">`；
2. 只保留 1 个脚本，并加上 `type="module"` 属性。

### 3. utils.js：用 export 导出

```javascript
// export 向外导出函数，不再挂载 window
export function formatData() {
    console.log("格式化数据");
}
```

### 4. cards.js：用 import 导入其他模块

```javascript
// import 导入其他模块的函数
import { formatData } from "./utils.js";

export function renderCard() {
    formatData();
    console.log("渲染卡片");
}
```

### 5. main.js：统一入口

```javascript
// main.js：统一导入所有业务模块
import { formatData } from "./utils.js";
import { renderCard } from "./cards.js";

// 可以再次向外导出，供其他模块继续使用
export { formatData, renderCard };

// 页面初始化逻辑
function bootstrap() {
    renderCard();
}

// 执行启动
bootstrap();
```

### 6. main.js 的作用

1. 集中 `import` 导入所有分散的 js 模块；
2. 统一执行页面初始化业务逻辑；
3. html 只需要引入 main.js，不需要关心底层有多少 js 文件；
4. 变量不再挂载 window，避免全局污染。

### 7. ES Module 的关键规则

1. html 脚本标签必须写 `type="module"`，浏览器才识别 `import` / `export` 语法；
2. module 脚本默认开启严格模式，变量不会自动挂到 window；
3. `export`：模块把内部的函数、变量对外暴露；
4. `import`：读取其他模块 `export` 出来的内容；
5. main.js 充当唯一入口，聚合所有 js 模块，简化 html。
---

# 2.5 Vite 学习笔记

## 一、为什么需要 Vite

### 1. 旧手写模块化的问题

1. 文件多，浏览器要发起大量网络请求；
2. 浏览器缓存：改了代码，浏览器还在加载旧缓存文件，看不到新效果；
3. 项目写起来之后，在本地改项目、看效果很麻烦。

### 2. Vite 的优势

1. 开发：热更新，修改代码立刻刷新页面；
2. 打包构建：把多个 js / css 合并压缩，文件名带上 hash 指纹，解决浏览器缓存问题；
3. 可以在本地电脑实时预览效果。

### 3. 前置环境：Node.js

Vite 是用 JS 写的工具，必须依赖 Node.js 运行环境。

```bash
node -v
npm -v
```

能输出版本号，说明 Node 环境安装成功。

---

## 二、手动初始化项目

### 1. npm init -y

```bash
# -y 全部默认确认，快速生成 package.json（项目记账本）
npm init -y
```

`package.json` 是项目的记账本，记录项目名字、版本、用到哪些包、脚本命令。此时只有 `package.json`，还没有 `node_modules` 和 lock 文件。

### 2. 安装 vite（开发依赖）

```bash
# -D 代表开发依赖：只在开发阶段用，上线打包不需要
npm install -D vite
```

执行完这条命令，才新增两个东西：

1. `node_modules`：存放所有下载的第三方包（vite 工具就在这里）；
2. `package-lock.json`：锁版本文件，锁定每个包的精确版本，保证所有人环境一致。

### 3. node_modules/.bin 目录（重点）

`.bin` 在 `node_modules` 内部，存放工具的可执行脚本：

- `vite`：开发服务器脚本
- `vite-build`：打包构建脚本
- `vite-preview`：预览打包产物 dist 的脚本

`package.json` 里的 `scripts` 脚本，本质就是调用 `.bin` 下面这些文件。

### 4. 安装业务依赖：以 animejs 为例

```bash
npm install animejs
```

- 不加 `-D`：业务代码运行时要用的，打包后也存在；
- 作用：库保存在本地，浏览器不需要再额外发起网络请求下载这个 js。
---
## 三、文件目录对比

手写 ES Module 的旧项目：

```plaintext
├── index.html
├── style.css
├── utils.js
├── cards.js
└── main.js
```

从零 `npm init` 之后，Vite 项目新增的内容：

```plaintext
├── index.html
├── package.json          ✅ npm init -y 生成（记账本）
├── package-lock.json     ✅ npm install -D vite 之后生成
├── node_modules/         ✅ npm install -D vite 之后生成
│   └── .bin/             ✅ vite 命令脚本在此
├── src/                  ✅ 源代码文件夹，js / css 放这里
│   ├── css/
│   └── js/
└── dist/                 ✅ npm run build 之后自动生成（部署产物）
```
---
## 四、package.json scripts 配置命令别名

修改 `package.json`：

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

之后运行简写命令：

```bash
npm run dev      # 启动开发服务器
npm run build    # 打包生成 dist 文件夹
npm run preview  # 本地预览 dist 打包效果
```

**dist 打包产物说明**

- `assets/`：合并压缩后的 css、js，文件名带 hash，解决浏览器缓存问题；
- `index.html`：网站入口。

把 dist 文件夹全部上传到服务器，即可部署上线。

---

## 五、完整从零搭建流程

1. `npm init -y` → 创建记账本 `package.json`；
2. `npm install -D vite` → 安装开发工具 vite，生成 `node_modules`、`package-lock.json`；
3. `npm install animejs` → 安装业务第三方库；
4. 配置 `scripts` 脚本命令；
5. `npm run dev` 开发写代码；
6. `npm run build` 打包输出 dist；
7. `npm run preview` 本地检查打包结果；
8. 部署 dist 文件夹。
---

# 2.6 React 笔记（在 Vite 基础上进行）

## 一、React 的作用

React 是组件化的前端库。

- 把页面拆成一个个独立的小组件，UI 和逻辑封装在一起，代码可复用、结构清晰；
- 用 JSX 写页面，浏览器不能直接识别 JSX，需要 Vite 构建工具做翻译。

> 概念区分：
> - Vanilla：原生 JS，直接操作 DOM；
> - React：组件化开发，依赖 Vite 编译 JSX。
---
## 二、创建 React 项目的两种方式

### 1. 方式 A：全新创建（推荐）

```bash
npm create vite@latest my-react-proj -- --template react
```

脚手架会自动生成全部文件、自动配置 vite，不需要手写 `vite.config.js`。

### 2. 方式 B：已有普通 Vite 项目，追加 React 能力

1. 安装核心包：

```bash
npm install react react-dom
```

2. 安装编译 JSX 的插件：

```bash
npm install -D @vitejs/plugin-react
```

3. 手动编写 `vite.config.js`：

```javascript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()]
});
```

> `@vitejs/plugin-react` 负责把 JSX 翻译成浏览器可识别的 JS。
---
## 三、开发顺序：从组件到页面

逻辑顺序：先拆分小组件 → 再组装 App 根组件 → main.jsx 挂载 → index.html 提供容器。

### 1. 拆分页面，写各个小组件（components 目录）

示例 1：`components/InputCard.jsx`

```jsx
// 输入卡片小组件
export default function InputCard() {
  return <div className="input-card">输入区域</div>
}
```

示例 2：`components/ResultCard.jsx`

```jsx
// 结果卡片小组件
export default function ResultCard() {
  return <div className="result-card">结果区域</div>
}
```

示例 3：`components/AnimatedCardGrid.jsx`

```jsx
// 动画布局组件
export default function AnimatedCardGrid({ children }) {
  return <div className="animate-wrap">{children}</div>
}
```

示例 4：`components/HomePage.jsx`

```jsx
// 首页页面组件，导入并拼装上面几个小组件
import InputCard from "./InputCard.jsx";
import ResultCard from "./ResultCard.jsx";
import AnimatedCardGrid from "./AnimatedCardGrid.jsx";

export default function HomePage() {
  return (
    <AnimatedCardGrid>
      <InputCard />
      <ResultCard />
    </AnimatedCardGrid>
  )
}
```

### 2. App.jsx：根组件，做顶层组装

```jsx
// src/App.jsx
import HomePage from "./components/HomePage.jsx";

function App() {
  return (
    <div className="app">
      <HomePage />
    </div>
  )
}

export default App
```

> App.jsx 本身不会直接显示到浏览器，它只做组件汇总。

### 3. main.jsx：入口文件，把 App 挂载到 DOM

```jsx
// src/main.jsx
import { createRoot } from "react-dom/client";
import App from "./App.jsx";

// 把 App 渲染进页面 DOM 节点
createRoot(document.getElementById("root")).render(<App />);
```

### 4. index.html：只提供空容器

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>react 项目</title>
</head>
<body>
  <!-- 空白挂载容器，所有 react 内容全部渲染进这里 -->
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>
```

### 5. 浏览器实际运行时序

1. 浏览器加载 index.html，读到空的 `<div id="root"></div>`；
2. 执行 main.jsx；
3. main.jsx 导入 App.jsx；
4. App.jsx 导入 HomePage 页面组件；
5. HomePage 导入 InputCard、ResultCard 和布局组件；
6. 全部组件拼装完成，渲染填入 `#root`，页面展示内容。
---
## 四、项目文件夹结构

```plaintext
├── index.html
├── vite.config.js
├── package.json
├── src/
│   ├── main.jsx             # 入口，负责挂载渲染
│   ├── App.jsx              # 顶层根组件，组装页面
│   ├── components/          # 第一步写的各个拆分小组件
│   │   ├── InputCard.jsx
│   │   ├── ResultCard.jsx
│   │   ├── AnimatedCardGrid.jsx
│   │   └── HomePage.jsx
│   └── css/
└── node_modules/
```
---
## 五、重点总结

1. 开发写代码的顺序：先写 components 里各个小组件 → HomePage 拼装小组件 → App 拼装页面组件 → main.jsx 执行挂载 → html 放容器；
2. 浏览器执行顺序正好相反：html → main.jsx → App → HomePage → 各个小组件；
3. `npm create vite --template react` 新建项目不用手写 vite 配置，只有旧项目追加 react 才需要手动写配置。
---
# 2.7 React / Next.js 笔记

## 一、数据与界面分离

> 适用场景：组件复用、多语言切换、页面多处使用同一套数据。

### 1. 做法

- 把文字、链接、配置等**数据抽离到独立的数据文件**（例：`data/site.js`）；
- jsx 组件只负责 UI 渲染，不写死业务文字内容；
- 组件导入外部数据文件，读取数据渲染页面；修改内容只改数据文件，不用动组件 JSX。

### 2. 示例

`data/site.js`（存放纯数据）

```javascript
export const siteData = {
  title: "Zero-To-Tech",
  projects: [
    { name: "文字实验室", href: "/text-lab" },
    { name: "SQL-Agent 实验室", href: "/sql-agent" }
  ]
}
```

组件中读取数据

```jsx
// components/CardList.jsx
import { siteData } from "../data/site.js";

export default function CardList() {
  return (
    <div>
      {siteData.projects.map(item =>
        <div key={item.name}>{item.name}</div>
      )}
    </div>
  )
}
```

### 3. 好处

1. UI 组件可以复用，更换内容只改数据源；
2. 便于做多语言，准备多套 data 文件切换即可；
3. 视图与数据解耦，维护简单。
---
## 二、路由：页面跳转与 URL

### 1. 原生 React 需要第三方路由

Vite + React 本身没有路由能力，需要安装第三方库 `react-router-dom`。

- 路由作用：点击导航切换页面组件，浏览器 URL 地址同步变化；
- state：组件内部状态，只存在当前组件内存里，刷新页面就丢失；
- `useNavigate`、`useParams` 等钩子：用于跳转页面、读取 URL 参数。

> 缺点：需要额外安装依赖，还要手动配置路由规则。

### 2. Next.js 内置路由

Next.js 内置路由，不需要额外装包：`app/` 下的文件夹结构就是路由表，跳转用 `<Link href="/notes">`，读当前地址用 `usePathname()`。所以本项目里既没有 `react-router-dom`，也没有 `main.jsx` 挂载这一步（细节见下一节第 3、7 小节）。

---

## 三、Next.js 框架

### 1. 新建项目

```bash
npm create next-app@latest
```

### 2. Next.js 带来的好处

1. **内置路由**：`app/page.jsx` 文件系统即路由，新建文件自动生成访问 url，不用配置路由库；
2. SEO 友好：支持服务端渲染、静态生成，浏览器可以拿到完整的 html；
3. 内置布局 Layout，多个页面共用导航栏、侧边栏；
4. 生产构建、部署能力开箱即用。

### 3. 和普通 Vite + React 项目对比

1. Vite + React：全部是客户端渲染，入口 `main.jsx` 手动挂载 root 容器；路由需要手动引入 `react-router-dom`；
2. Next.js：**没有 main.jsx，也没有手写的 index.html 挂载点**，由框架接管渲染；文件系统驱动路由，`app` 文件夹决定 url 路径。

### 4. App Router 文件结构

```plaintext
app/
├── layout.jsx              # 全站外壳：html/body、CSS、导航条，所有页面共用
├── page.jsx                # /                首页
├── text-lab/
│   └── page.jsx            # /text-lab        文字实验室
├── sql-agent-lab/
│   └── page.jsx            # /sql-agent-lab   RFM 分析
├── notes/
│   └── page.jsx            # /notes           学习笔记
└── tech-review/
    └── page.jsx            # /tech-review     技术复盘
```

文件和地址的对应关系：

| 文件 | 访问地址 | 里面渲染的组件 |
| --- | --- | --- |
| `app/page.jsx` | `/` | `HomeView` |
| `app/text-lab/page.jsx` | `/text-lab` | `TextLabView` |
| `app/sql-agent-lab/page.jsx` | `/sql-agent-lab` | `SqlAgentLabView` |
| `app/notes/page.jsx` | `/notes` | `NotesView` |
| `app/tech-review/page.jsx` | `/tech-review` | `TechReviewView` |

1. `app` 目录专门放页面路由组件，`components` 只放可复用的通用小组件，职责划分更清晰；
2. Next 13+ App Router：有动画、交互、事件、state 的组件，必须在文件最顶部加 `'use client'` 声明。

1. 文件夹名 = URL 的一段，嵌套文件夹就是嵌套路径（`app/text-lab/` → `/text-lab`）；
2. 文件夹里**有 `page.jsx`** 才会成为一个地址，没有 page.jsx 的文件夹只是一个普通目录；
3. 想加一个 `/blog` 页面，就新建 `app/blog/page.jsx`，不用改任何路由配置；
4. `app/` 只放路由相关文件，可复用的 UI 组件统一放项目根目录的 `components/`；
5. 文件夹改名 = URL 改名，`components/Nav.jsx` 里的 `href` 也要跟着改；
6. `layout.jsx` 不产生新地址，它只给同目录（及子目录）的页面套一层外壳。

- 什么时候加：用到 `onClick`、`useState`、动画库、浏览器 DOM API 的组件；
- 什么时候不加：纯展示的静态组件，只做渲染、没有交互逻辑。

`page.jsx` 回答一个问题：**访问这个地址时，渲染什么。** 它就是个普通 React 组件，默认导出即可，Next 自己会调用它，不需要在别处注册。

一个 `page.jsx` 通常只做三件事：引入要展示的组件 → 需要时取数据 → 返回 JSX。

三个真实例子，从简到繁：

例 1：最简，只挂一个页面组件。`app/text-lab/page.jsx`

```jsx
// 对应网址 /text-lab
import TextLabView from "../../components/TextLabView.jsx";

export default function Page() {
  return <TextLabView />;
}
```

进入 `/text-lab` 时就渲染 `TextLabView`。页面的标题、卡片、交互全在组件里，page 本身只有 3 行。

> 相对路径要看层级：`app/text-lab/page.jsx` 回到项目根要退两级，所以是 `../../components/...`；`app/page.jsx` 只退一级，写 `../components/...`。

例 2：根路径。`app/page.jsx`

```jsx
// 对应网址 /
import HomeView from "../components/HomeView.jsx";

export default function Page() {
  return <HomeView />;
}
```

例 3：在服务端取数据。`app/notes/page.jsx`

```jsx
// 对应网址 /notes
import { getNotes } from "../../lib/notes.js";
import NotesView from "../../components/NotesView.jsx";

export default async function Page() {
  const notes = await getNotes();   // 构建时读 content/notes/*.md，转成 HTML + 大纲
  return <NotesView notes={notes} />;
}
```

这里没有 `'use client'`，是**服务端组件**，所以可以直接 `await` 读文件；读到的数据当 props 交给客户端组件 `NotesView`，由它负责搜索、大纲折叠、滚动定位。

`page.jsx` 里不用做的事：

- 不写 `<html>`、`<body>`（layout 里有了）；
- 不写导航条（layout 里有了）；
- 不写路由表、不判断 URL（文件夹已经决定了）。

> 一个文件夹只能有一个 `page.jsx`，它就是该地址的“终点”。

### 5. layout.jsx：全站外壳

`layout.jsx` 包住所有页面，它的 `children` 参数就是“当前地址对应的那个 page.jsx”。切换页面时 layout **不会重新创建**，只替换 `children`，所以导航条不闪、状态能保留。

本项目 `app/layout.jsx`（保留了关键行，CSS 引入有省略）：

```jsx
// 所有页面都套在这一层里
import "../css/reset.css";
import "../css/variables.css";
// …其余 css 省略
import "highlight.js/styles/github.css";
import Nav from "../components/Nav.jsx";

export const metadata = {
  title: "zero to tech",
  description: "个人主页 + 文字实验室",
};

export default function RootLayout({ children }) {
  return (
    <html lang="zh-CN">                 {/* 根 layout 必须自己写 html/body */}
      <body>
        <div className="app-shell">
          <header className="site-header">
            <div className="site-header-inner">
              <Nav />
            </div>
          </header>
          <div className="page-shell">
            <main className="page-content">{children}</main>
          </div>
        </div>
      </body>
    </html>
  );
}
```

里面每一块是干什么的：

| 内容 | 作用 |
| --- | --- |
| `import "../css/*.css"` | 全局样式只在这里引一次，所有页面生效；引入顺序决定覆盖关系 |
| `import Nav` | 导航条只写一次，全站共用 |
| `export const metadata` | 页面标题、描述，由 Next 写进 `<head>`，相当于以前手写的 `<title>`、`<meta>` |
| `<html lang="zh-CN">` `<body>` | 根 layout 必须自己写这两层，在 Vite 项目里这是 `index.html` 的活 |
| `{children}` | 占位符：访问 `/` 时是 `app/page.jsx`，访问 `/notes` 时是 `app/notes/page.jsx` |
| `app-shell` / `page-shell` / `page-content` | 页面骨架，和 2.6 里 App.jsx 的外层一致，CSS 才套得上 |

注意：

- 根 layout 必须有 `<html>` 和 `<body>`，缺了 Next 会报错；
- layout 也可以只属于某个子目录，例如 `app/notes/layout.jsx` 只包 `/notes` 及其子路径；本项目没用到，只有根 layout；
- 这个文件是服务端组件，不要写 `'use client'`；需要交互的部分（比如 `Nav`）自己在组件里声明。

### 6. 一次访问的链路（以 /text-lab 为例）

```plaintext
浏览器请求 /text-lab
   ↓
app/layout.jsx             外壳：html/body、全局 CSS、导航条
   ↓ {children}
app/text-lab/page.jsx      这一页的入口
   ↓
components/TextLabView.jsx 客户端组件：管理 result 状态
   ↓
InputCard / ResultCard      页面里的两张卡片
```

对着代码走一遍：

1. layout 渲染 `<Nav />` 和 `{children}`；
2. 此时 `children` 就是 `app/text-lab/page.jsx` 返回的 `<TextLabView />`；
3. `TextLabView` 用 `useState` 管结果，渲染 `<InputCard apiUrl=… onResult=…>` 和 `<ResultCard result=…>`；
4. InputCard 拿到数据后通过 `onResult` 交回 TextLabView，再传给 ResultCard 显示。

`components/Nav.jsx`（本项目真实代码，有简化）：

> 这和 2.6 的 `main.jsx → App → HomePage → 小组件` 是同一套“套娃”，只是最外层换成了 layout，入口换成了“文件夹 + page.jsx”。

### 7. 页面之间怎么跳：Link + usePathname

```jsx
"use client";                    // 用了 usePathname，必须在浏览器里跑
import Link from "next/link";
import { usePathname } from "next/navigation";

export default function Nav() {
  const pathname = usePathname(); // 当前地址，例如 "/notes"
  const items = [
    { href: "/", label: "个人主页" },
    { href: "/text-lab", label: "文字实验室" },
    { href: "/sql-agent-lab", label: "RFM分析" },
    { href: "/notes", label: "学习笔记" },
  ];

  return (
    <nav>
      <Link href="/notes" className={pathname === "/notes" ? "active" : ""}>
        学习笔记                          {/* Link 代替 <a>：跳转不整页刷新 */}
      </Link>
    </nav>
  );
}
```

要点：

- `Link` 代替 `<a>`：客户端跳转，不整页刷新，页面状态不丢；
- `usePathname()` 读当前地址，用来给导航项加 `active` 高亮；
- 用了 React 钩子 → 必须 `'use client'`；但 layout（服务端组件）里可以直接写 `<Nav />`，因为服务端组件可以包含客户端组件。

### 8. app 与 components 的分工

```plaintext
app/             哪个网址渲染哪个页面（路由）
components/      页面长什么样、怎么交互（UI）
data/site.js     页面上显示什么文字（数据）
lib/notes.js     笔记怎么读、怎么转 HTML（逻辑）
content/notes/   真正的内容（markdown 文件）
```

| 目录 | 放什么 | 本项目例子 |
| --- | --- | --- |
| `app/` | 每个地址一个文件夹 + `page.jsx`；根 `layout.jsx` | `app/text-lab/page.jsx` |
| `components/` | 可复用组件，页面级组件也放这里 | `TextLabView`、`InputCard`、`Nav` |
| `data/` | 纯数据 | `site.js` 里的 `home`、`textLab` |
| `lib/` | 工具、数据处理 | `notes.js` 读 markdown |

一句话：`app` 决定路由，`components` 决定长相，`data` 决定内容。

### 9. `'use client'` 什么时候加

判断标准只有一条：**这段代码需不需要在浏览器里跑。**

- 要加：用了 `useState` / `useEffect`、绑定 `onClick`、用动画库、用 `window` / `document`；
- 不加：纯展示，只接收 props 渲染标签。

本项目正反两个例子：

`components/PageHeading.jsx`（纯展示 → 服务端组件，不加）

```jsx
export default function PageHeading({ title, subtitle }) {
  return (
    <div className="hero-copy">
      <h1 className="hero-display">{title}</h1>
      <p className="hero-subtitle">{subtitle}</p>
    </div>
  );
}
```

`components/AnimatedCardGrid.jsx`（用 useEffect + anime.js → 必须加）

```jsx
"use client";                 // 必须放在文件最顶部
import { useEffect, useRef } from "react";
import { animate, stagger } from "animejs";

export default function AnimatedCardGrid({ className, children }) {
  const ref = useRef(null);

  useEffect(() => {
    const cards = ref.current.querySelectorAll(".card");
    animate(cards, {
      opacity: [0, 1],
      translateY: [24, 0],
      delay: stagger(120),   // 每张卡错开 120ms
      duration: 700,
      ease: "outBack",
    });
  }, []);

  return (
    <section ref={ref} className={className}>
      {children}
    </section>
  );
}
```

> `'use client'` 只影响“这个文件和它 import 的子组件”，不会把整站变成客户端渲染；页面本身仍然可以是服务端组件。
---

## 四、Next.js 部署（本项目走静态导出）

### 1. 先分清：服务端组件 / 客户端组件的“渲染结果”

1. **服务端组件（无 `'use client'`）**
   Next 默认，组件在服务端构建时渲染成 HTML。浏览器请求时，服务器直接返回已经渲染完成的 HTML，**不额外下发 JS**。
2. **客户端组件（顶部写 `'use client'`）**
   组件包含交互、点击事件、state 状态、动画，返回的是 `HTML + JS`。交互逻辑只能在浏览器里运行，需要额外下发 JS 给浏览器执行。

> 纯展示页面导出后就是死 HTML；带交互的页面会多输出对应 JS，浏览器加载后再接管。

### 2. 两种部署方式

**方式 A：静态导出（本项目）** —— 构建时把每页预渲染成静态文件，产物 `out/` 直接交给 Nginx 托管：

```javascript
// next.config.mjs
const nextConfig = {
  output: "export",
};
export default nextConfig;
```

```bash
npm run build
```

产物（默认 `trailingSlash: false`）：

```plaintext
out/
├── index.html            # /
├── notes.html            # /notes
├── text-lab.html         # /text-lab
├── sql-agent-lab.html    # /sql-agent-lab
├── tech-review.html      # /tech-review
└── _next/static/…        # 公共 JS、CSS
```

路由的落盘形式要记牢：默认是 `notes.html`，**不是** `notes/index.html`；在 `next.config.mjs` 里加 `trailingSlash: true` 才导出成 `notes/index.html`。这一点直接决定下面的 Nginx 配置怎么写。

**方式 B：next start 常驻 Node 服务（本项目不用）** —— 删掉 `output: "export"`，服务器装 Node，构建后让 Node 进程常驻，Nginx 再做反向代理：

```bash
npm run build
npx next start        # 默认 3000 端口
```

能实时查库、读请求数据，代价是服务器要多维护一个 Node 进程；本项目全是静态页面 + 独立的后端 API，用不上。

### 3. 部署到 Nginx（本项目实际流程）

1. 本地构建，确认 `out/` 生成：

```bash
npm run build
```

2. 把 `out/` 里的内容上传到服务器固定目录（如 `/home/ubuntu/zero-to-tech/out`）：

```bash
rsync -avz --delete out/ ubuntu@服务器IP:/home/ubuntu/zero-to-tech/out/
# --delete 让服务器目录和本地 out/ 完全一致，旧文件不会残留
```

3. Nginx 配置，`root` 指向这个目录：

```nginx
server {
    listen 80;
    server_name 你的域名;
    root  /home/ubuntu/zero-to-tech/out;   # 指向 out 上传后的位置，不是 dist、不是 .next
    index index.html;

    location / {
        try_files $uri $uri.html $uri/ =404;
    }
}
```

`try_files $uri $uri.html $uri/ =404;` 按顺序试，前一个命中就不再往后走：

| 尝试 | 作用 |
| --- | --- |
| `$uri` | 请求 `/notes` 时找同名的文件 / 目录 |
| `$uri.html` | 命中 `notes.html`（本项目的主要情况） |
| `$uri/` | 找目录，配合 `index index.html`（`trailingSlash: true` 时是 `notes/index.html`） |
| `=404` | 都没有就返回 404 |

> 不要照抄 SPA 的 `try_files $uri $uri/ /index.html;`：本项目的 `/notes` 文件叫 `notes.html`，`$uri` 和 `$uri/` 都匹配不上，全部兜回首页 `index.html`，点哪个导航都显示首页——就是这个原因。

4. 校验并重载：

```bash
sudo nginx -t                # 先过语法检查
sudo systemctl reload nginx  # 重载配置生效
```

5. 逐个访问 `http://服务器IP/`、`/notes`、`/text-lab` 确认；之后改过 `.env.local` 里的后端地址，必须重新 `npm run build` 并上传（`NEXT_PUBLIC_` 是构建时写进 JS 的）。

---

# 2.8 后端 API 基础笔记

## 一、后端与 API 概念

- **后端**：持续运行在服务器上的程序，接收网络请求，做计算、业务处理、读写数据，对外提供能力。
- **API**：把后端能力封装成固定的 URL 入口，供前端、其他程序调用。

### 1. API 调用的四个步骤

1. 调用方向指定 URL 发出网络请求；
2. 后端服务器执行业务逻辑；
3. 后端一般返回 JSON 格式数据；
4. 调用方接收并解析数据，程序直接使用这份数据。

> 通信载体是 HTTP 协议，分为 `request（请求）` 和 `response（响应）`。

### 2. HTTP 请求 request

1. **请求行**：请求方法 + URL 路径 + HTTP 版本，例 `GET /api/profile HTTP/1.1`；
2. **请求头**：附加说明，一行一条（客户端身份、格式、身份凭证等）；
3. **空行**：分隔头与请求体；
4. **请求体**：POST / PATCH 等请求携带的提交数据，GET 一般没有请求体。

### 3. HTTP 响应 response

1. **状态行**：HTTP 版本 + 状态码，2xx 成功、4xx 客户端错误、5xx 服务端错误；
2. **响应头**：附加说明，例如 `Content-Type: application/json` 告诉客户端返回的数据格式；
3. **空行**：分隔头与响应体；
4. **响应体**：真正返回给调用方的数据，如 JSON 字符串。

### 4. curl 工具

作用：在终端发送 HTTP 请求，完整打印原始请求报文和响应报文，方便调试 API。

```bash
# GET：参数在 URL 里
curl -v 'http://127.0.0.1:8000/api/profile'

# POST：-X 指定方法，-H 加请求头，-d 带请求体
curl -v -X POST 'http://127.0.0.1:8000/api/chat' \
  -H 'Content-Type: application/json' \
  -d '{"text":"你好，后端"}'
```

- `-v`：verbose，展示完整交互全过程；
- `-X POST`：指定请求方法，不写 `-d` 时默认发 GET；
- `-H`：追加一条请求头，提交 JSON 必须带 `Content-Type: application/json`；
- `-d`：请求体内容。

> Windows 的 cmd 不认单引号，要换成双引号并转义内部引号：`-d "{\"text\":\"你好\"}"`；PowerShell 里 `curl` 是 `Invoke-WebRequest` 的别名，建议直接写 `curl.exe`。

---
## 二、HTTP 常见请求方法

| 方法 | 含义 |
| --- | --- |
| GET | 获取资源：把某样东西给我 |
| POST | 提交内容，请服务端处理 |
| PUT | 整体替换资源 |
| PATCH | 局部修改资源 |
| DELETE | 删除资源 |
| HEAD | 和 GET 一样，只要响应头、不要响应体，用于探测 |
| OPTIONS | 询问服务端：我可以对这个资源做哪些操作（跨域时会见到） |
---
## 三、HTTP 常见请求头与响应头

### 1. 请求头（调用方描述本次请求）

- `Host`：访问哪一台服务器
- `User-Agent`：客户端是什么工具 / 浏览器
- `Accept`：客户端希望接收什么格式
- `Content-Type`：我提交的内容是什么格式
- `Content-Length`：请求体数据长度
- `Authorization`：身份凭证
- `Cookie`：客户端携带的会话小纸条

### 2. 响应头（服务端返回给调用方）

- `Content-Type`：服务端返回内容格式
- `Content-Length`：响应体长度
- `Server`：后端服务器软件
- `Set-Cookie`：给客户端下发会话小纸条
- `Location`：资源跳转的新地址
- `Access-Control-Allow-Origin`：跨域允许的来源
---
## 四、手写原生 API（Python http.server，理解底层）

> 目的：理解 API 底层。不使用框架，手动处理请求行、请求体、响应头和字节编码。

### 1. 文件准备

Python 自带的 `http.server` 不需要装任何包，只写一个文件：

| 操作 | 文件 | 说明 |
| --- | --- | --- |
| 新建 | `backend/` 目录 | 后端代码统一放这里，和前端 `app/`、`components/` 分开 |
| 新建 | `backend/main.py` | 后端入口，本节把 GET 和 POST 两个接口写在同一个文件里 |

### 2. 完整代码（GET + POST）

`backend/main.py`（新增）

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
import json

profile = {
    "heroTitle": "关于我",
    "heroSubtitle": "项目，创意，灵感，心得，我的作品"
}


class Handler(BaseHTTPRequestHandler):
    # 处理 GET 请求
    def do_GET(self):
        if self.path == "/api/profile":
            # 1. 返回状态码
            self.send_response(200)
            # 2. 设置响应头，告诉客户端返回 json
            self.send_header("Content-Type", "application/json")
            self.end_headers()
            # 3. 构造响应体 json 字符串
            body = json.dumps(profile, ensure_ascii=False)
            # 4. 写回响应体，必须 encode 转成字节
            self.wfile.write(body.encode("utf-8"))
        else:
            # 404：路径不存在
            self.send_response(404)
            self.end_headers()

    # POST 里要返回好几次 JSON，把上面 1~4 步包成一个方法，省得重复
    def _send_json(self, status, data):
        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.end_headers()
        self.wfile.write(json.dumps(data, ensure_ascii=False).encode("utf-8"))

    # 处理 POST 请求
    def do_POST(self):
        if self.path != "/api/chat":
            self._send_json(404, {"detail": "路径不存在"})
            return

        # 1. 请求体长度写在 Content-Length 头里，没有就当 0
        length = int(self.headers.get("Content-Length", 0))
        # 2. 读请求体：rfile.read 读出来是字节，要自己 decode
        raw = self.rfile.read(length).decode("utf-8")

        # 3. 把 JSON 字符串解析成字典
        try:
            data = json.loads(raw or "{}")
        except json.JSONDecodeError:
            self._send_json(400, {"detail": "请求体不是合法的 JSON"})
            return

        text = (data.get("text") or "").strip()
        if not text:
            self._send_json(400, {"detail": "text 不能为空"})
            return

        # 4. 用请求内容拼一个回答返回
        reply = "你好，我是这个项目的后端。" if "你好" in text else f"收到 {len(text)} 个字的输入。"
        self._send_json(200, {"text": text, "reply": reply})


if __name__ == "__main__":
    print("后端已启动：http://localhost:8000")
    server = HTTPServer(("", 8000), Handler)
    server.serve_forever()
```

### 3. 运行与测试

在 `backend/` 目录下启动：

```bash
cd backend
python main.py
```

```bash
# GET：浏览器地址栏打开也行
curl http://127.0.0.1:8000/api/profile

# POST：必须带请求体 + Content-Type
curl -X POST http://127.0.0.1:8000/api/chat \
  -H 'Content-Type: application/json' \
  -d '{"text":"你好"}'

# 故意出错：text 为空 → 400
curl -X POST http://127.0.0.1:8000/api/chat \
  -H 'Content-Type: application/json' \
  -d '{"text":""}'
```

依次返回：

```json
{"heroTitle": "关于我", "heroSubtitle": "项目，创意，灵感，心得，我的作品"}
{"text": "你好", "reply": "你好，我是这个项目的后端。"}
{"detail": "text 不能为空"}
```

浏览器地址栏只能发 GET，**POST 必须用 curl、Postman 或前端代码来测**；下面换成 FastAPI 之后，`/docs` 页面可以直接点按钮测。

### 4. 底层要点

1. 收到请求后读取请求行、请求路径 `self.path`；
2. `send_response()` 设置状态码，必须写；
3. `send_header()` 设置响应头，`end_headers()` 结束头部分；
4. 空行是协议规定，`end_headers()` 内部会自动处理；
5. `wfile.write()` 写入响应体，只能写字节，字符串需要 `.encode("utf-8")`；
6. 服务端循环等待，持续接收新请求；
7. POST 比 GET 多的三步：从 `Content-Length` 拿长度 → `rfile.read` 后 `decode` → `json.loads` 解析；JSON 不合法或字段缺失要自己返回 400（框架会代劳）。

---

## 五、FastAPI 使用笔记

### 1. FastAPI 简介

FastAPI 是 Python 的 web 后端框架，把底层 HTTP 报文全部封装，不用手动处理请求行、响应头、字节编码。只需要写函数 + 装饰器定义接口路由，框架自动完成请求解析、返回 JSON、状态码处理。

### 2. 安装依赖

```bash
pip install fastapi uvicorn python-dotenv
```

- `fastapi`：web 框架本体，自带 pydantic 做请求体校验；
- `uvicorn`：ASGI 服务器，用来跑 FastAPI 项目；
- `python-dotenv`：读取 `.env` 配置，第六节用来把后端地址、密钥挪出代码。


`backend/requirements.txt`（新增或更新）

```text
fastapi==0.141.1
uvicorn==0.52.3
python-dotenv==1.2.2
httpx==0.28.1
```

> 不确定版本号时，用 `pip freeze > requirements.txt` 整体导出。

### 3. 基础示例：GET 与 POST 两个接口

原来的原生版本直接覆盖掉，同一个 `backend/main.py` 只留一份：

`backend/main.py`（修改）

```python
from fastapi import FastAPI
from pydantic import BaseModel

# 创建应用实例
app = FastAPI()


# GET：参数都在 URL 里，不读请求体；函数必须 return，返回的 dict 自动转成 JSON
@app.get("/api/profile")
def get_profile():
    profile = {
        "heroTitle": "关于我",
        "heroSubtitle": "项目，创意，灵感，心得，我的作品"
    }
    return profile


# 用类描述请求体长什么样：前端必须发 {"text": "..."}
class ChatRequest(BaseModel):
    text: str


# POST：接收请求体 → 处理 → 返回回答
@app.post("/api/chat")
def chat(req: ChatRequest):
    text = req.text.strip()
    return {"text": text, "reply": f"收到 {len(text)} 个字的输入。"}
```

两个接口的区别：

| | GET `/api/profile` | POST `/api/chat` |
| --- | --- | --- |
| 数据放哪 | URL 查询参数，从函数参数里取 | 请求体 JSON，靠 `BaseModel` 声明的字段校验 |
| 怎么测 | 浏览器地址栏直接打开 / curl | 必须带请求体 + `Content-Type: application/json` |

### 4. 运行项目

开发模式（代码修改后自动重启）：

```bash
uvicorn main:app --reload
#或者是fastapi.dev开启后端
```

- `main`：文件名 main.py（不写 `.py` 后缀）
- `app`：代码里 `app = FastAPI()` 的实例对象
- `--reload`：代码改动自动重启，只用于开发环境

> 这条命令要在 `backend/` 目录下执行（`cd backend` 再运行），否则会找不到 `main` 模块。

**测一下两个接口**

```bash
# GET：浏览器地址栏直接打开也行
curl http://127.0.0.1:8000/api/profile

# POST：请求体必须是 JSON，字段和 ChatRequest 对得上（这里是 text）
curl -X POST http://127.0.0.1:8000/api/chat \
  -H 'Content-Type: application/json' \
  -d '{"text":"今天心情很好"}'
```

返回：

```json
{"heroTitle":"关于我","heroSubtitle":"项目，创意，灵感，心得，我的作品"}
{"text":"今天心情很好","reply":"收到 6 个字的输入。"}
```

常见状态码：正常 200；POST 不传请求体或字段对不上返回 **422**（FastAPI 自动校验）；方法用错（比如 GET 访问 `/api/chat`）返回 405。

也可以换成 FastAPI CLI 启动：

- 不用写 `main:app`；
- 默认开启自动重载，不用加 `--reload`；
- 需要先装 CLI：`pip install fastapi-cli`（装 `fastapi[standard]` 也会带上）。

两种方式对比：

| 方式 | 命令 | 写不写实例名 | 特点 |
| --- | --- | --- | --- |
| uvicorn | `uvicorn main:app --reload` | 要 | 最通用，装了 uvicorn 就能用，重载靠手动加参数 |
| FastAPI CLI | `fastapi dev main.py` | 不用 | 一条命令即开发模式，自动重载 |

生产环境则是去掉开发特性：`uvicorn main:app`，或 `fastapi run main.py`。

两种方式启动的是同一个应用，地址都是 `http://127.0.0.1:8000`，文档页面：

- 交互式文档：`http://127.0.0.1:8000/docs`（可以直接点 Try it out 测 GET / POST）
- 简洁文档：`http://127.0.0.1:8000/redoc`

### 5. 生产环境导出依赖

把当前所有包写入 `requirements.txt`，部署服务器时直接批量安装。

```bash
pip freeze > requirements.txt
```

服务器上安装：

```bash
pip install -r requirements.txt
```

> 生产部署不要加 `--reload`，只在开发环境用。
---



## 六、前后端联调与 CORS

### 1. 跨域是什么

浏览器的安全策略：**JS 只能请求和当前网页域名、端口完全相同的后端接口**。

- 前端页面：`http://localhost:3000`
- FastAPI 后端接口：`http://127.0.0.1:8000`

域名或端口不一致就是**跨域**，浏览器 JS 会拦截返回结果，控制台报 CORS 错误。

> 注意：curl、Postman 调用接口**不受 CORS 限制**，CORS 只是浏览器 JS 的安全限制。所以“curl 能通、页面报错”基本都是 CORS 配置问题。

> `allow_credentials=True` 时，前端必须写 `credentials: "include"`，两边要成对出现；同时 `allow_origins` 不能用 `["*"]`，浏览器会直接拒绝。项目里的 `session_id` 就是靠这一对配置在前后端之间传递的。

### 2. 后端开启 CORS（FastAPI）

FastAPI 自带中间件，无需额外安装，导入 `CORSMiddleware` 注册到 app：

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],  # 允许的前端来源，写到协议+域名+端口
    allow_credentials=True,                   # 允许携带 Cookie（session_id）
    allow_methods=["GET", "POST"],            # 本项目只用到 GET / POST
    allow_headers=["*"],                      # 放行全部请求头（含 Content-Type）
)


@app.get("/api/profile")
def get_profile():
    return {
        "heroTitle": "关于我",
        "heroSubtitle": "项目，创意，灵感，心得，我的作品",
    }
```

四个参数：

- `allow_origins`：允许哪些前端来源访问；有些教程开发环境写 `["*"]`，但和 `allow_credentials=True` 一起用时浏览器不接受 `"*"`，线上更必须写真实域名；
- `allow_credentials`：是否允许携带 Cookie 凭证；开了它，前端 `fetch` 就要写 `credentials: "include"`，两边成对出现；
- `allow_methods`：允许的 HTTP 方法；
- `allow_headers=["*"]`：放行全部请求头。

### 3. 前端客户端组件怎么发请求

先分清三个文件：页面文件保持服务端组件，真正需要交互的部分才加 `"use client"`。

| 操作 | 文件 | 说明 |
| --- | --- | --- |
| 不改 | `app/text-lab/page.jsx` | 服务端组件，只负责把页面交给 `TextLabView` |
| 修改 | `components/TextLabView.jsx` | 客户端组件：读环境变量，把完整地址作为 props 传下去 |
| 修改 | `components/InputCard.jsx` | 客户端组件：只负责发 POST 请求和错误提示 |

`app/text-lab/page.jsx`（不用改，说明职责）

```jsx
// app/text-lab/page.jsx 对应网址 /text-lab
// 服务端组件：没有交互，只是把页面渲染交给下面的客户端组件
import TextLabView from "../../components/TextLabView.jsx";

export default function Page() {
  return <TextLabView />;
}
```

`components/TextLabView.jsx`（修改）

```jsx
"use client";
// 页面级客户端组件：管理 result 这份 state，所以必须有 "use client"
import { useState } from "react";
import InputCard from "./InputCard.jsx";
import ResultCard from "./ResultCard.jsx";

// 只在这里读一次环境变量，子组件不关心地址是从哪来的
const API = process.env.NEXT_PUBLIC_API_BASE_URL;

export default function TextLabView() {
  const [result, setResult] = useState(null);

  return (
    <>
      <InputCard onResult={setResult} apiUrl={`${API}/api/analyze`} />
      <ResultCard result={result} />
    </>
  );
}
```

`components/InputCard.jsx`（修改）

```jsx
"use client";
// 输入卡片：点按钮 → POST 一段文字 → 把结果交给父组件
// 地址由父组件传进来，这个组件只管发请求
import { useState } from "react";

export default function InputCard({ onResult, apiUrl }) {
  const [text, setText] = useState("");
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);

  async function handleAnalyze() {
    setError("");
    setLoading(true);
    const finalText = text.trim() || "生活没有标准答案，但每一天都值得认真感受。";

    try {
      const res = await fetch(apiUrl, {
        method: "POST",
        headers: { "Content-Type": "application/json" }, // 告诉后端：我发的是 JSON
        credentials: "include",                          // 带上后端下发的 Cookie
        body: JSON.stringify({ text: finalText }),       // 请求体字段要和后端模型对齐
      });

      // fetch 只有断网才 reject，4xx / 5xx 要自己判断
      if (!res.ok) {
        const body = await res.json().catch(() => ({}));
        throw new Error(body.detail || `分析失败：${res.status}`);
      }

      onResult(await res.json());
    } catch (err) {
      setError(err.message); // 页面上给一行提示，不要静默失败
    } finally {
      setLoading(false);
    }
  }

  return (
    <form onSubmit={(e) => e.preventDefault()}>
      <textarea
        rows="6"
        value={text}
        onChange={(e) => setText(e.target.value)}
        placeholder="贴一段中文"
      />
      {error && <p className="lab-error">{error}</p>}
      <button type="button" onClick={handleAnalyze} disabled={loading}>
        {loading ? "分析中…" : "开始分析"}
      </button>
    </form>
  );
}
```

几个容易踩的点：

1. 发请求的组件必须有 `"use client"`（用了 state 和事件），否则 `onClick` 绑不上；纯展示的 `ResultCard` 不需要；
2. `body` 必须是字符串：对象先 `JSON.stringify`，同时 `headers` 里写 `Content-Type: application/json`，否则后端拿不到 JSON；
3. `fetch` 不会因为 404 / 500 就抛异常，必须自己看 `res.ok`；
4. 请求地址不要写在这个组件里，由父组件通过 `apiUrl` 传进来，下一节讲为什么。

### 4. 接口地址要随环境变化：.env.local

问题：`const API = "http://localhost:8000"` 写死，本地能跑；部署上线后浏览器执行的还是这段 JS，会去请求“用户自己电脑的 8000 端口”，接口必然失败。开发、测试、线上的后端地址本来就不一样，地址得从配置里来。

Next.js 的环境变量规则：

1. 优先级：`.env.local`（本机私有，最高）> `.env.development` / `.env.production`（按环境）> `.env`（所有环境共用）；
2. 只有 `NEXT_PUBLIC_` 开头的变量才会注入到浏览器代码；不带这个前缀的，只能在服务端（Node 侧）读；
3. 变量是在**构建时**替换成字面量的：改完 `.env.local` 要重启 `npm run dev`；`output: "export"` 的静态站点要重新 `npm run build` 才生效；
4. `NEXT_PUBLIC_` 的值会明文出现在浏览器 JS 里，**不能放密钥**。

文件怎么加：

| 操作 | 文件 | 内容 | 是否提交 |
| --- | --- | --- | --- |
| 新建 | `.env.local` | 本机真实地址 | 不提交 |
| 新建 | `.env.example` | 只写变量名和说明，给队友 / 部署看 | 提交 |
| 检查 | `.gitignore` | 需要包含 `.env*` 和 `!.env.example` | 提交 |

`.env.local`（新增，本地真实值）

```bash
# 只写到端口，不要带结尾斜杠
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
```

`.env.example`（新增，模板）

```bash
# 复制成 .env.local 后按自己的环境填
# 本地开发一般填 http://localhost:8000，线上填真实后端域名
NEXT_PUBLIC_API_BASE_URL=
```

代码改动：删掉写死的常量，改成读环境变量。

```diff
- const API = "http://localhost:8000";        // 写死，换环境就得改代码
+ const API = process.env.NEXT_PUBLIC_API_BASE_URL;  // 由 .env.local 提供
```

> 值里不要带结尾斜杠，否则 `${API}/api/analyze` 会拼成 `//api/analyze`。

两种环境的使用方式：

- 本地：`.env.local` 写 `http://localhost:8000`，然后 `npm run dev`；
- 线上：把 `.env.local`（或部署平台的环境变量）改成线上后端地址，再 `npm run build` 并上传产物。静态导出的站点在构建时就把地址写进了 JS，所以换环境必须重新构建。

### 5. 后端也要读配置：密钥不进代码

前端用 `.env.local` 解决“地址”问题，后端同样需要一份配置，解决“允许哪些来源”“密钥放哪”的问题。

| 操作 | 文件 | 说明 |
| --- | --- | --- |
| 新建 | `backend/.env` | 真实配置，不提交 |
| 新建 | `backend/.env.example` | 变量模板，提交 |
| 修改 | `backend/main.py` | `load_dotenv()` + `os.getenv()` 读配置 |

`backend/.env`（新增，不提交）

```bash
# 允许访问的前端来源，多个用逗号分隔
ALLOWED_ORIGINS=http://localhost:3000
# 大模型密钥只留在后端
QWEN_API_KEY=sk-xxxxxxxx
```

`backend/.env.example`（新增，提交）

```bash
ALLOWED_ORIGINS=http://localhost:3000
QWEN_API_KEY=你的千问 API 密钥
```

`backend/main.py`（修改）

```python
import os
from pathlib import Path

from dotenv import load_dotenv
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

# 写死 .env 的位置，避免在别的目录启动时读不到
load_dotenv(Path(__file__).parent / ".env")

# 没配置时给默认值，否则 os.getenv 返回 None，.split 直接报错
ALLOWED_ORIGINS = os.getenv("ALLOWED_ORIGINS", "http://localhost:3000").split(",")

app = FastAPI()
app.add_middleware(
    CORSMiddleware,
    allow_origins=ALLOWED_ORIGINS,   # 上线只改 .env，不动代码
    allow_credentials=True,
    allow_methods=["GET", "POST"],
    allow_headers=["*"],
)
```

注意：

- `.env` 里不要加引号，等号两边不要加空格；
- 改完 `.env` 要重启后端进程才生效，`--reload` 只监听代码文件；
- `.env` 不能提交。仓库根目录的 `.gitignore` 写了 `.env*`，子目录下的 `backend/.env` 也会被忽略。

### 6. 联调排错清单

1. 控制台报 CORS：`allow_origins` 必须和浏览器地址栏的源**完全一致**（协议 + 域名 + 端口），`localhost` 和 `127.0.0.1` 算两个不同的源；
2. 请求 404：先确认端口（前端 3000、后端 8000）和路径，再看后端是不是在 `backend/` 目录下启动的；
3. 接口通了但读不到 session：前端 `credentials: "include"` 与后端 `allow_credentials=True` 必须成对出现，且此时 `allow_origins` 不能是 `["*"]`；
4. 改了地址没生效：重启 `npm run dev`，或者重新 `npm run build`；
5. 后端启动报 `'NoneType' object has no attribute 'split'`：环境变量没读到，检查文件名、所在目录和 `load_dotenv()` 的路径。

### 7. 本章文件清单

| 操作 | 文件 | 作用 |
| --- | --- | --- |
| 新建 | `backend/main.py` | 后端入口：先写原生 GET / POST，再换成 FastAPI |
| 新建 | `backend/requirements.txt` | 后端依赖清单，部署时 `pip install -r` 还原 |
| 新建 | `backend/.env` | 后端配置：允许来源、密钥（不提交） |
| 新建 | `backend/.env.example` | 后端配置模板（提交） |
| 新建 | `.env.local` | 前端接口地址（不提交） |
| 新建 | `.env.example` | 前端变量模板（提交） |
| 修改 | `.gitignore` | 忽略 `.env*`，只放行 `.env.example` |
| 修改 | `components/TextLabView.jsx` | 读环境变量，拼 `/api/analyze` 传给子组件 |
| 修改 | `components/InputCard.jsx` | `"use client"` + `fetch` POST + 错误提示 |
| 不改 | `app/text-lab/page.jsx` | 保持服务端组件，只渲染 `TextLabView` |

> 原生版本和 FastAPI 版本是同一个 `backend/main.py`，后者覆盖前者，不要留两份；`node_modules/`、`backend/.venv/`、`out/`、`*.db` 都不提交。

---

## 七、文字实验室真正跑起来

> **前端一行都不用改**。`InputCard` 本来就把 `{"text": ...}` POST 到 `/api/analyze`，`ResultCard` 也是按 `result.score`、`result.label`、`result.pinyin` 显示的，缺的只是后端把这三个字段算出来。

### 1. 装包

```bash
pip install snownlp pypinyin
```

| 包 | 用途 | 关键用法 |
| --- | --- | --- |
| `snownlp` | 中文情感分析 | `SnowNLP(text).sentiments` → 0~1 的分数 |
| `pypinyin` | 汉字转拼音 | `lazy_pinyin(text, style=Style.TONE)` → 带声调的拼音列表 |

装完顺手更新依赖清单：`pip freeze > requirements.txt`。

### 2. 后端改动
`backend/main.py`
```python
from pypinyin import lazy_pinyin, Style   # 汉字 → 拼音
from snownlp import SnowNLP               # 中文 → 情感分数
# 请求体：前端发的就是 {"text": "..."}
class AnalyzeRequest(BaseModel):
    text: str
# 分数 → 人看的标签（根据分数结果补充的）
def score_label(score):
    if score >= 0.6:
        return "偏积极"
    elif score <= 0.4:
        return "偏消极"
    return "中性"


@app.post("/api/analyze")
def analyze(req: AnalyzeRequest):
    text = req.text
    score = round(SnowNLP(text).sentiments, 2)                    # 0~1，保留两位
    return {
        "text": text,
        "score": score,
        "label": score_label(score),                              # 分数转成结论
        "pinyin": " ".join(lazy_pinyin(text, style=Style.TONE)),  # 列表拼成一句
    }
```

改的只有后端：两个 import、一个请求体模型、一个 `score_label`、一个 `/api/analyze` 路由。

### 3. 测试

```bash
curl -X POST http://127.0.0.1:8000/api/analyze \
  -H 'Content-Type: application/json' \
  -d '{"text":"今天心情很好"}'
```

```json
{
  "text": "今天心情很好",
  "score": 0.86,
  "label": "偏积极",
  "pinyin": "jīn tiān xīn qíng hěn hǎo"
}
```

也可以在 `http://127.0.0.1:8000/docs` 里点开 `POST /api/analyze` → Try it out。

# 2.9数据库

## 一、文件存储

> 把分析记录落盘 + 给运营一个查询接口，改动全在 `backend/main.py`。

**1. 定义 `history.json` + 读文件 + 写文件**

```python
import json
from datetime import datetime, timezone, timedelta
from pathlib import Path

# 定义历史文件：和 main.py 同目录，用 __file__ 定位，换个目录启动也不会跑偏
HISTORY_FILE = Path(__file__).resolve().parent / "history.json"
CST = timezone(timedelta(hours=8))                    # 东八区


# 读文件：不存在、内容被改坏都返回空列表，不让接口 500
def load_history():
    if not HISTORY_FILE.exists():
        return []
    try:
        with open(HISTORY_FILE, "r", encoding="utf-8") as f:      # 不写 utf-8，Windows 默认 GBK 会解码失败
            return json.load(f)
    except (json.JSONDecodeError, OSError):
        return []


# 写文件：先写 .tmp 再原子替换，读到的永远是完整文件；ensure_ascii=False 保住中文
def save_history(records):
    tmp = HISTORY_FILE.with_suffix(".json.tmp")
    with open(tmp, "w", encoding="utf-8") as f:
        json.dump(records, f, ensure_ascii=False, indent=2)
    tmp.replace(HISTORY_FILE)


def append_history(record):
    records = load_history()      # 读全量 → 追加 → 整体写回（每次 O(N)，几万条内无感）
    records.append(record)
    save_history(records)
```

**2. POST 用户请求：保存结果 + 返回时间**

```python
@app.post("/api/analyze")
def analyze(req: AnalyzeRequest):
    text = req.text
    score = round(SnowNLP(text).sentiments, 2)
    result = {
        "text": text,
        "score": score,
        "label": score_label(score),
        "pinyin": " ".join(lazy_pinyin(text, style=Style.TONE)),
        "created_at": datetime.now(CST).isoformat(timespec="seconds"),  # 新增：返回时间
    }
    append_history(result)                                            # 新增：结果落盘
    return result
```

**3. GET 历史记录接口**

```python
@app.get("/api/history")
def history(limit: int = 10):
    records = load_history()
    return {"total": len(records), "items": records[-limit:][::-1]}   # 最近 limit 条，新的在前
```

字段只能多不能少：前端按 `score` / `label` / `pinyin` 取值，删字段或改名就是 `undefined`、页面直接空白；多一个 `created_at` 前端不认识也无害。

---
## 二、数据库

| 问题 | 具体表现 | 数据库怎么解决 |
| --- | --- | --- |
| 效率 | 每次追加都要读全量、写全量，O(N) | 引擎按索引定位到行，不用重写整张表 |
| 并发 | 两个请求同时"读-改-写"，后写的把先写的覆盖掉 | 事务 + 锁，写入排队执行 |
| 健壮 | 写到一半崩溃就是半个 json；字段写错类型也没人拦 | 原子提交（要么全成要么全不成）+ 字段类型约束 |

这三点正是数据库存在的理由：**把"数据怎么存、怎么找、怎么保证不出错"从业务代码里拿出去，交给存储引擎。**

**1.四类数据库：两个维度**

- **关系型 vs 非关系型**：关系型是"表 / 行 / 列"，结构先定义好，用 SQL 查；非关系型是键值、文档、图，结构灵活，按 key 取。
- **服务型 vs 嵌入式**：服务型是独立进程，客户端通过网络连（可多机共享）；嵌入式就是一个库文件，进程内直接读写，没有网络、没有账号。

| | 关系型 | 非关系型 |
| --- | --- | --- |
| 服务型（独立进程，走网络） | MySQL、PostgreSQL | Redis、MongoDB |
| 嵌入式（库文件，进程内） | SQLite、DuckDB | LevelDB、RocksDB |

- **MySQL / PostgreSQL**：多用户并发、要权限和备份，网站后端的主流选择；
- **SQLite**：一个文件、零配置，单机小项目开箱可用；
- **Redis**：数据放内存，做缓存、会话、计数器，快但容量受内存限制；
- **MongoDB**：存结构不固定的文档；**LevelDB**：给程序内部当键值库用，不面向查询。

**2.本项目考虑SQLite**

- 单机部署、只有一个后端进程在写，并发压力小；
- Python 标准库自带 `sqlite3`，不用装服务、不用配账号密码；
- 全部数据就是 `backend/history.db` 一个文件，备份 = 拷走这个文件；
- 代价：同一时刻只允许一个写者，真要多实例高并发，再换 MySQL / PostgreSQL。


**3.SQLite 的建表与增删查改**

```python
import sqlite3

# 1. 连接：文件不存在会自动创建；row_factory 让查询结果带列名（row["text"]）
conn = sqlite3.connect("history.db")
conn.row_factory = sqlite3.Row
cur = conn.cursor()

# 2. 建表：IF NOT EXISTS 保证重复执行不报错
cur.execute("""
CREATE TABLE IF NOT EXISTS history (
    id INTEGER PRIMARY KEY AUTOINCREMENT,   -- 自增主键
    text TEXT,
    score REAL,
    label TEXT,
    pinyin TEXT,
    created_at TEXT
)
""")
conn.commit()

# 3. 增：值一律用 ? 占位符传，不要 f-string 拼 SQL（会 SQL 注入）
cur.execute(
    "INSERT INTO history (text, score, label, pinyin, created_at) VALUES (?, ?, ?, ?, ?)",
    ("今天心情很好", 0.86, "偏积极", "jīn tiān xīn qíng hěn hǎo", "2026-10-29T09:00:00+08:00"),
)
conn.commit()          # 增删改都要 commit，只查不用

# 4. 查：按时间倒序取最近 10 条
cur.execute("SELECT * FROM history ORDER BY created_at DESC LIMIT ?", (10,))
rows = [dict(r) for r in cur.fetchall()]

# 5. 改：把 id = 1 那条的结论改掉
cur.execute("UPDATE history SET label = ? WHERE id = ?", ("中性", 1))
conn.commit()

# 6. 删：删掉 id = 2 那条
cur.execute("DELETE FROM history WHERE id = ?", (2,))
conn.commit()

conn.close()
```

- 常用类型只有 INTEGER / REAL / TEXT（没有布尔和日期，时间存 TEXT）；
- 增删改忘了 `commit()`，程序关了数据就没了；
- 参数永远走 `?` 占位符，别把用户输入拼进 SQL 字符串。

---

## 三、把存储代码提炼到 storage.py

`main.py` 里跟数据存储有关的代码（连接、建表、读写历史）全部搬到 `storage.py`，同时把文件存储换成 SQLite：原来的 `load_history` / `append_history` 删掉，`save_record` 改成 INSERT，`get_history` 改成 SQL 查询。`main.py` 只改导入和三处调用，业务逻辑一行不动。

```python
# storage.py
import sqlite3
from pathlib import Path

# 库文件跟着代码走，用 __file__ 定位，换个目录启动也不会跑到别处
BASE_DIR = Path(__file__).resolve().parent
DB_FILE = BASE_DIR / "history.db"


def get_conn():
    conn = sqlite3.connect(DB_FILE)      # 文件不存在会自动创建
    conn.row_factory = sqlite3.Row       # 查询结果带列名，方便转 dict
    return conn


def init_db():                           # 服务启动时调一次：建表 + 建索引
    conn = get_conn()
    cur = conn.cursor()
    cur.execute("""
        CREATE TABLE IF NOT EXISTS history (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            session_id TEXT,
            text TEXT,
            score REAL,
            label TEXT,
            pinyin TEXT,
            created_at TEXT
        )
    """)
    # 查询是 WHERE session_id = ? ORDER BY created_at DESC，复合索引一次满足过滤 + 排序
    cur.execute(
        "CREATE INDEX IF NOT EXISTS idx_history_session_created"
        " ON history (created_at)"
    )
    conn.commit()
    conn.close()


def save_record(record):     # 由"读全量→追加→写全量"换成一条 INSERT
    conn = get_conn()
    conn.execute(
        "INSERT INTO history (text, score, label, pinyin, created_at)"
        " VALUES (?, ?, ?, ?, ?)",
        (record["text"], record["score"],
         record["label"], record["pinyin"], record["created_at"]),
    )
    conn.commit()                        # 增删改必须 commit
    conn.close()


def get_history(limit):      # 排序、限量下推给 SQL，出口统一成 dict
    conn = get_conn()
    rows = conn.execute(
        "SELECT * FROM history ORDER BY created_at DESC LIMIT ?",
        (limit,),                        # 单参数也要写成元组
    ).fetchall()
    conn.close()
    return [dict(row) for row in rows]
```

`main.py` 这边只剩三行改动：导入 `from storage import init_db, save_record, get_history`，启动时调一次 `init_db()`（`IF NOT EXISTS` 保证重复执行不报错），接口里分别调 `save_record(result)` 和 `return get_history(limit)`。原来文件式的 `history.json`、`HISTORY_FILE`、`load_history` 一并删掉，数据从空表重新开始。

## 四、状态与会话：session_id

上面的版本还有一个坑：`get_history(limit)` 只按时间取，不看是谁，**任何浏览器打开文字实验室都能看到所有人的历史**。原因是 HTTP 无状态，服务端不记得两次请求是不是同一个人。解决办法是给每个浏览器发一个编号 `session_id`：服务端第一次用 `uuid.uuid4().hex` 生成，通过 `Set-Cookie` 交给浏览器；浏览器之后每次请求自动带回来（`request.cookies`）；服务端拿它当查询条件，去 SQLite 里只取这个编号的记录。Cookie 里只有编号，真实数据仍在数据库。

1. **跨源请求**：带 Cookie 的跨源要多两个条件——`allow_credentials=True`，且 `allow_origins` 不能写 `["*"]`（写通配符浏览器会拒绝带凭证的请求）；前端 `fetch` 也要加 `credentials: "include"`。

2. **main.py 发号**：导入 `uuid`，从 fastapi 导入 `Request, Response`，加一个工具函数；两个接口的签名都加上 `request` / `response`，各调一次。

```python
def get_session_id(request: Request, response: Response):
    session_id = request.cookies.get("session_id")
    if not session_id:                          # 第一次来才发号
        session_id = uuid.uuid4().hex           # 随机、不可猜，别用自增 id 当身份
        response.set_cookie("session_id", session_id,
                            httponly=True,      # JS 读不到
                            samesite="lax",     # 别的站点发起的请求不带
                            max_age=3600 * 24 * 30)
    return session_id


@app.post("/api/analyze")
def analyze(req: AnalyzeRequest, request: Request, response: Response):
    session_id = get_session_id(request, response)
    ...
    save_record(session_id, result)


@app.get("/api/history")
def history(request: Request, response: Response, limit: int = 10):
    session_id = get_session_id(request, response)
    return get_history(session_id, limit)
```

3. **storage.py 按编号隔离**：①建表时加一列 `session_id TEXT`，索引改成 `(session_id, created_at)` 复合索引；②`save_record` 多收一个 `session_id` 写进 INSERT；③`get_history` 变成 `WHERE session_id = ? ORDER BY created_at DESC LIMIT ?`。④老库 `CREATE TABLE IF NOT EXISTS` 不会加列，要补 `ALTER TABLE history ADD COLUMN session_id TEXT;` 或直接删 `history.db` 重建。

4. **验证**：`curl` 用 `-c a.txt` / `-c b.txt` 拿两份 Cookie，再分别 `-b a.txt`、`-b b.txt` 查历史，各自只看到自己的；不带 Cookie 的请求会被发新号，历史为空。

---

# 2.10项目部署

前端静态页面已经在 2.7 交给 Nginx 了，这一节只处理后端：配置怎么分、服务器上怎么装、怎么让 8000 端口的进程一直活着并留下日志。

## 一、先分清两边的配置文件

前端用 `.env.local`（项目根目录），后端用 `.env`（`backend/` 下，`load_dotenv()` 读的就是同目录这个文件）：

```bash
# .env.local —— 前端接口地址，必须以 NEXT_PUBLIC_ 开头才会打进浏览器代码
NEXT_PUBLIC_API_BASE_URL=http://服务器IP:8000
```

```bash
# backend/.env —— 后端允许的前端来源 + 第三方密钥
ALLOWED_ORIGINS=http://服务器IP
QWEN_API_KEY=sk-xxxx
```

这两个文件里有地址和密钥，一律不进仓库（`.gitignore` 的 `.env*` 已经覆盖）。但仓库里要留**样例文件**，让克隆下来的人知道每个键填什么：

```bash
# .env.example
NEXT_PUBLIC_API_BASE_URL=前端地址(例如:http://localhost:8000)
```

```bash
# backend/.env.example
ALLOWED_ORIGINS=http://前端地址
QWEN_API_KEY=你的千问API密钥
```

`!.env.example` 这个例外必须写在 `.env*` 之后才生效，否则样例文件也会被忽略掉。

## 二、服务器上准备环境

```bash
ssh ubuntu@120.xx.xx.xx
git clone git@github.com:你的账号/zero-to-tech.git     # 已有代码就 git pull
```

**后端**：建虚拟环境、装依赖（`requirements.txt` 里已经带了 `uvicorn`、`python-dotenv`）：

```bash
cd zero-to-tech/backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**改配置**：样例复制成真实文件，把地址换成服务器地址——前端的接口地址指向后端，后端的允许来源指向前端，两边要对应上：

```bash
cp .env.example .env            # backend
vim .env                        # ALLOWED_ORIGINS=http://服务器IP
cd ..
cp .env.example .env.production      # 前端(上线后的)
vim .env.production                  # NEXT_PUBLIC_API_BASE_URL=http://服务器IP:8000
```

**前端构建产物**：`out/` 是 `npm run build` 生成的，仓库里没有，必须在服务器上现构建：

```bash
npm install
npm run build                   # 生成 out/，Nginx 的 root 指向它
```

## 三、开放 8000 端口并把服务跑起来

端口要放行两层：云厂商控制台的**安全组**入方向加一条 TCP 8000，系统自带的防火墙也要开：

```bash
sudo ufw allow 8000
sudo ufw status
```

先在前台跑一次，确认能起来（`fastapi run` 是 fastapi-cli 的命令，底层还是 uvicorn，生产模式默认监听 `0.0.0.0:8000`）：

```bash
cd backend
.venv/bin/fastapi run
```

两点说明：

- `.venv/bin/fastapi` 直接指向虚拟环境里的可执行文件，**不用先 `activate`**；`activate` 只是把 `.venv/bin` 加进 PATH，最终执行的还是同一个程序；
- `fastapi run` 默认就是 `0.0.0.0:8000`，外部能访问；`fastapi dev` 才是 `127.0.0.1:8000` + 热重载，只适合本机改代码。

确认没问题后丢到后台常驻，关掉 SSH 也继续跑，同时把输出写进日志：

```bash
nohup .venv/bin/fastapi run > backend.log 2>&1 &
tail -f backend.log        # 实时看日志，Ctrl+C 只是退出查看
ps -ef | grep fastapi      # 看进程还在不在
kill 进程号                # 改完代码要重启时先停掉
```

这行命令拆开看：

| 片段 | 作用 |
| --- | --- |
| `nohup` | 忽略挂断信号，SSH 断开后进程继续跑 |
| `.venv/bin/fastapi run` | 用虚拟环境里的 fastapi-cli 启动应用 |
| `> backend.log` | 标准输出写进文件；`>` 是覆盖写，每次重启都清空，想累积历史用 `>>` |
| `2>&1` | 把标准错误也导进同一个文件，报错才留得下来 |
| `&` | 放后台执行，终端立刻回到命令行 |

## 四、这只是临时方案

- 8000 直接对外暴露，没有 HTTPS，Cookie 里的 `session_id` 明文过网络；
- 没有域名和反向代理，服务器换 IP 就要重新改前端配置、重新构建；
- `nohup` 起的进程挂了不会自愈，服务器重启也不会自己起来。

下一步是用 Nginx 反向代理到只监听 `127.0.0.1` 的 8000，再配域名 + HTTPS，用 `systemd` 托管进程（开机自启、崩溃自动重启），外部只暴露 80/443。

## 五、进程守护与反向代理

**1. 后端程序现在是怎么停的**

```bash
ps aux | grep fastapi     # 第二列就是 PID
kill PID                  # 正常停止；杀不掉再用 kill -9 PID
```

`nohup` 的四个毛病：服务器重启就没了、崩了没人拉起来、查状态得自己 `grep`、日志永远往同一个文件里堆。

**2. 守护进程解决什么**

把"启动程序"这件事交给系统的 init（systemd）：开机自启、崩溃自动重启、一条命令看状态、日志统一收走。Nginx 自己就是这么被管着的——`nginx -s reload` 是 Nginx 自己的命令，`systemctl reload nginx` 是同一件事的 systemd 写法。后端也照这个方式纳进来。

**3. service 文件的三块内容**

| 段落 | 写什么 |
| --- | --- |
| `[Unit]` | 元信息：描述、依赖谁先启动（`After=network.target`） |
| `[Service]` | 怎么跑：启动命令、工作目录、用户、崩了是否重启 |
| `[Install]` | 装到哪个目标下，`WantedBy=multi-user.target` 才有开机自启 |

**4. 写一份后端 service（委托给systemd的配置）**

```ini
# /etc/systemd/system/backend.service
[Unit]
Description=Text Lab FastAPI backend
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/zero-to-tech/backend
# host目的是让后端只接受本地请求，去掉0.0.0.0:8000的任意请求
ExecStart=/home/ubuntu/zero-to-tech/backend/.venv/bin/fastapi run --host 127.0.0.1 
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

路径必须写全：systemd 不读你的 PATH，也不在你 `cd` 过的目录里。`ExecStart` 起不来时，把这条命令手动敲一遍看报错，最快。

`--host 127.0.0.1` 是这次新增的参数：`fastapi run` 默认听 `0.0.0.0`，等于把 8000 直接敞给公网；改成只听本机之后，外部请求必须走 Nginx 的 80 端口转发进来，8000 才能真正不对外开放。

**5. 委托给它之后的管理命令**

```bash
sudo systemctl daemon-reload          # 改过 service 文件必须执行
sudo systemctl start backend     #后端跑起来
sudo systemctl status backend     # 状态 + 最近几行日志
sudo systemctl restart backend
sudo systemctl stop backend   #停止进程
sudo systemctl enable backend     # 开机自启；只加软链，不启动
sudo systemctl disable backend
```

**6. 日志的三种看法**

| 方式 | 用途 |
| --- | --- |
| `systemctl status 服务名` | 状态摘要 + 最后几行，先看死活 |
| `journalctl -u 服务名` | 该服务的全部日志（加 `-n 50` 看最近 50 行） |
| `journalctl -u 服务名 -f` | 实时跟踪，相当于 `tail -f` |

日志由 journald 接管之后，`backend.log` 就没用了：删掉它，再把之前 `nohup` 起来的进程 `kill` 掉，否则两个进程抢同一个 8000 端口。

**7. 统一从 Nginx 的 80 端口进来（按路径区分前后端）**

后端接口全是 `/api` 前缀，所以 Nginx 按路径转发就行：

```nginx
# /etc/nginx/sites-enabled/default server块新增location
server {
    listen 80;
    server_name 你的域名或IP;
    root /home/ubuntu/zero-to-tech/out;        # 前端 out/ 的静态文件
    index index.html;

    location / {
        try_files $uri $uri.html $uri/ =404;   # 导出的是 notes.html，靠 $uri.html 命中（见 2.7）
    }

    location /api/ {
        proxy_pass http://127.0.0.1:8000;   # 结尾不要加 /，原样保留 /api 前缀
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

```bash
sudo nginx -t && sudo systemctl reload nginx
```

配完要连带改三处，否则前端请求会 404 或 CORS 报错：

- **安全组**：删掉 8000 那条规则，外部只剩 80；
- **前端 `.env.local` 的值改成空**（`NEXT_PUBLIC_API_BASE_URL=`）：`const API = ""`，`fetch(`${API}/api/analyze`)` 就变成相对路径 `/api/analyze`，浏览器按当前页面域名请求，和页面同源，根本不触发 CORS，也不用再区分本地和线上地址；改完必须重新 `npm run build`，因为 `NEXT_PUBLIC_` 是构建时替换的；
- **`backend/.env` 的 `ALLOWED_ORIGINS`** 留空即可（写成 `ALLOWED_ORIGINS=`），同源请求不会再走跨域检查；整行别删，代码里 `os.getenv(...).split(",")` 拿到 `None` 会直接报错。

## 六、域名与 HTTPS

前面五节访问的还是"服务器 IP + 80 端口"。这一段补上正式域名：买域名、解析、Nginx 只认域名（IP 访问 404）、用免费 CA 签证书上 HTTPS、Cookie 加 `Secure`。
**①. 域名：购买、实名、备案**

1. **先买域名，再实名**：域名注册商强制要求完成实名认证，国内、海外服务器都一样。
2. **实名 ≠ ICP 备案**，要不要备案看服务器在哪：

| 服务器位置 | 域名实名 | ICP 备案 | 说明 |
| --- | --- | --- | --- |
| 国内（腾讯云、阿里云等） | 要 | **要** | 备案没放行前，云厂商上游网关会拦截 80 端口，后面 certbot 的 HTTP 校验会直接失败 |
| 香港 / 海外 | 要 | 不用 | 绑定后即可对外提供网站服务 |

3. **中文域名要转 Punycode**：比如 `测试.xyz`，浏览器会自动转成 `xn--xxxx` 这种编码再发请求。但 DNS 解析后台、Nginx 的 `server_name` 不认中文，统一填 Punycode；绑国内服务器的话中文域名一样要 ICP 备案。

域名买完先在解析后台加 A 记录，指向服务器公网 IP（`xying.asia` 和 `www.xying.asia` 各一条），否则 Nginx 配好也访问不到。

**② Nginx：域名可访问、IP 返回 404、独立访客日志**

| 目录 | 作用 |
| --- | --- |
| `/etc/nginx/sites-available/` | 配置仓库，放站点草稿（`default`、`xying.asia`） |
| `/etc/nginx/sites-enabled/` | 启用目录，放指向 available 的软链接；Nginx 实际读这里的 |

**2.1 `default`：兜底站，接住 IP 访问和未知 Host**

`/etc/nginx/sites-available/default`：

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    # 没有匹配上其他 server_name 的请求（直接输公网 IP）全落到这里
    return 404;
}
```

`default_server` 把这块设为 80 端口的默认站点：请求的 `Host` 匹配不上任何域名时走它，于是"只有域名能访问、IP 直接访问返回 404"。

**2.2 域名站点：独立日志 + 静态资源 + 接口转发**

`/etc/nginx/sites-available/xying.asia`：

```nginx
server {
    listen 80;
    server_name xying.asia www.xying.asia;

    # 这个域名单独的访客 / 错误日志，不和其他站混在一起
    access_log /var/log/nginx/xying.asia.access.log;
    error_log  /var/log/nginx/xying.asia.error.log;

    root /home/ubuntu/zero-to-tech/out;      # Next 静态导出的 out 目录
    index index.html;
    try_files $uri $uri.html $uri/ =404;     # /report/rfm → report/rfm.html

    location /api/ {
        proxy_pass http://127.0.0.1:8000;    # 结尾不要加 /，/api 前缀要原样给后端
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

两处容易写错的：

- `proxy_pass http://127.0.0.1:8000/;` 末尾多一个 `/`，Nginx 会把匹配到的 `/api/` 剥掉，`/api/analyze` 变成 `/analyze`，后端直接 404；
- `try_files` 用 2.7 校对过的 `$uri $uri.html $uri/ =404`，不要用 SPA 那套 `/index.html` 兜底。

**2.3 建软链接启用站点**

```bash
sudo ln -s /etc/nginx/sites-available/xying.asia /etc/nginx/sites-enabled/xying.asia
```

**2.4 校验并重载**

```bash
sudo nginx -t
sudo systemctl reload nginx
```

效果：`xying.asia`、`www.xying.asia` 正常打开；直接输公网 IP 命中 `default_server` 返回 404；访客日志在 `/var/log/nginx/xying.asia.access.log`（`tail -f` 看实时访问）。

**③ HTTPS：证书从哪来、怎么装**

**3.1 CA 两类**

| 类型 | 例子 | 特点 |
| --- | --- | --- |
| 商业 CA | DigiCert、CFCA、GlobalSign | 收费；除域名所有权还能核验企业身份，企业官网常用 |
| 免费自动化 CA | Let's Encrypt、ZeroSSL、Google Trust Services | 免费；只验证域名所有权；证书固定 90 天，必须自动续期 |

**3.2 签一张证书的完整工序**

1. 在服务器本地生成私钥 `privkey.pem`（保密，绝不能外传）；
2. 生成证书请求文件 CSR，提交给 CA；
3. CA 从公网访问服务器 80 端口上的验证文件（HTTP-01 方式），确认域名归你——这就是国内服务器没备案、80 被拦截会失败的那一步；
4. 校验通过，CA 返回 `fullchain.pem`（公钥证书链，发给浏览器）和 `privkey.pem`（私钥）；
5. 改 Nginx：加 `listen 443 ssl`，填证书与私钥路径，80 自动跳 443；
6. `nginx -t` 校验 + reload，HTTPS 生效；
7. 到期前续期。

**3.3 certbot 自动化整套流程**

certbot 自动完成上面的申请、验证文件、拿证书、改 Nginx 配置、加定时任务到期续期：

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx
```

交互式勾选域名（`xying.asia` 和 `www.xying.asia` 都要，前提是两条 A 记录都已解析），它会自动写好 443 配置和 HTTP → HTTPS 跳转。

**3.4 续期彩排**

别等 90 天真过期才发现续不上，用 `--dry-run` 演练（只模拟流程，不动真实证书）：

```bash
sudo certbot renew --dry-run
```

正式续期 `sudo certbot renew` 已由定时任务自动执行，一般不用手动。

**④ 代码唯一改动：Cookie 加 `Secure`**

上了 HTTPS 之后，`session_id` 应该只在 HTTPS 连接里下发：`set_cookie` 加 `secure=True`。但本地开发是 `http://localhost`，带 `Secure` 的 Cookie 浏览器直接不收，所以用环境开关区分。

`backend/main.py`：

```python
IS_PROD = True      # 线上 HTTPS 环境 True；本地 http 开发改 False


def get_session_id(request: Request, response: Response):
    session_id = request.cookies.get("session_id")
    if not session_id:
        session_id = uuid.uuid4().hex
        response.set_cookie(
            "session_id", session_id,
            httponly=True,
            secure=IS_PROD,      # 重点：只在 HTTPS 连接中下发
            samesite="lax",
            max_age=3600 * 24 * 30,
        )
    return session_id
```

`Secure` 的作用：浏览器只在 HTTPS 请求里回传这个 Cookie。本地 `http://localhost` 收不到会一直显示新用户，所以本地要 `IS_PROD = False`。

**⑤ 发布这份改动**

```bash
# 本地
git add .
git commit -m "feat: cookie add secure flag for https"
git push

# 服务器
cd ~/zero-to-tech
git pull
sudo systemctl restart backend     # 后端 service 名，对应第五节那份
```

验证：打开 `https://xying.asia`，开发者工具 Network 看响应头 `Set-Cookie: session_id=...; Secure; HttpOnly; SameSite=lax`；再刷新 `/api/history` 仍能看到自己的历史，说明 Cookie 在 HTTPS 下正常往返。

## 七、访客日志、恶意嗅探、Cookie 与网页埋点

接着第六节说：免费 CA 签发的证书会写进证书透明度日志（CT log）对外公开，扫描机器人批量抓这份公开名单，拿到域名就定向嗅探。所以这一节靠 Nginx 访客日志看清所有访问行为，区分正常用户 / 合规爬虫 / 恶意探测，再配套 Cookie 安全属性、`robots.txt` 和前端埋点。

### 1. Nginx 访客日志

**日志格式**：`log_format` 决定一行日志记哪些字段，写在 `nginx.conf` 里：

```nginx
log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                '$status $body_bytes_sent "$http_referer" "$http_user_agent"';
```

| 变量 | 含义 |
| --- | --- |
| `$remote_addr` | 访客公网 IP（最核心，用来统计独立访客） |
| `$time_local` | 服务器本地访问时间 |
| `$request` | 请求行：方法 + 路径 + 协议，如 `GET /robots.txt HTTP/1.1` |
| `$status` | 状态码：200 成功、404 不存在、403 禁止、500 服务报错 |
| `$body_bytes_sent` | 返回给客户端的数据大小 |
| `$http_referer` | 来源页面，看用户从哪跳过来的 |
| `$http_user_agent` | UA，识别客户端：浏览器、爬虫、扫描工具 |

站点配置里指定输出（第六节那份 `xying.asia` 里的两行就是）：

```nginx
access_log /var/log/nginx/xying.asia.access.log main;
error_log  /var/log/nginx/xying.asia.error.log;
```

- `access_log`：**所有**进来的 HTTP 请求都记（正常用户、爬虫、扫描、接口请求）；
- `error_log`：请求处理发生异常才记，比如权限错误、代理超时；
- `journalctl -u nginx`：系统服务日志，只记 Nginx 进程启停、重载失败、端口占用，**不记单条访问**，和访问日志是两回事。

**查看命令和场景**（日志路径 `/var/log/nginx/xying.asia.access.log`）：

| 命令 | 用途 |
| --- | --- |
| `sudo cat xxx.log` | 一次性看全量，适合把整份日志复制给大模型分析 |
| `sudo tail xxx.log` | 看末尾几行，快速确认最近访问 |
| `sudo tail -f xxx.log` | 实时跟踪新写入的记录，调试用 |
| `sudo zcat xxx.log.gz` / `sudo zgrep "关键词" xxx.log.gz` | 轮转后的日志是 `.gz` 压缩包，不能直接 `cat`，用 `zcat` / `zgrep` |

**日志轮转（logrotate）**：系统自带策略，按大小或时间自动把旧日志分割、压缩、归档，防止占满磁盘；看到 `.log.1.gz`、`.log.2.gz` 就是这么来的。

**丢给大模型分析的提示词**（直接复制）：

> 我提供一份标准格式的 Nginx access 访问日志。请完成下面三项分析：
> 1. 统计每一条请求路径的访问次数，按访问次数从高到低排序，输出前 20 个路径；
> 2. 统计一共有多少个互不重复的访客 IP；
> 3. 从日志中识别机器人、扫描器、恶意嗅探请求，总结它们的请求特征，区分正常浏览器访问和恶意探测。

### 2. 恶意嗅探（恶意扫描）

**背景**：证书透明度日志公开域名列表 → 扫描脚本批量拿到域名后直接发探测请求，**不用先点开网页**。目标是找泄露的密钥、后台入口、框架漏洞、没防护的服务。

常见探测路径：

- `/.env`、`/.env.local`、`/.env.bak`：读环境变量，想拿密钥；
- `/.git/config`：拿 git 仓库配置，偷源码；
- `/login`、`/account`：找登录页，准备爆破密码；
- `eval-stdin.php`、`invokefunction`：PHP 老漏洞；
- `/containers/json`：没做防护的 Docker 接口；
- `/v1/models`：没鉴权的大模型接口；
- `/_next/...`：Next.js 框架漏洞探测。

扫描器的行为特征：

1. 高频批量请求大量陌生路径，大量 404；
2. UA 带扫描工具标识（如 `libredtail-http`）；
3. 不执行 JS，不会触发前端埋点上报；
4. 无视 `robots.txt`，照样探测敏感路径；
5. 短时间大量不同 IP，或同一个 IP 疯狂遍历路径。

**合规爬虫**的访问顺序：先请求 `/robots.txt` → 读 `Allow` / `Disallow` 规则 → 只抓允许的页面，不碰禁止目录。

> 关键区分：`robots.txt` 只能约束守规矩的爬虫，**拦不住恶意嗅探的扫描器**；真正的拦截得靠 Nginx（返回 404 / 403 / 限速）。

### 3. Cookie 完整知识点

Cookie 是服务器保存在浏览器里的标记，两种写入方式，配套安全属性，和 HTTPS 强绑定。

**写入方式**：

1. **前端 JS 写**（`document.cookie`）：GA 埋点的访客标识 `_ga` 就是这样写的。JS 能读能写，风险是 XSS 漏洞下攻击者的 JS 能把它偷走。
2. **后端响应头 `Set-Cookie` 下发**：登录会话 `session_id` 一般这么来。浏览器收到响应头自动保存，之后每次请求自动带上。

**三个安全标记**：

- `HttpOnly`：Cookie 不能被前端 JS 读取，防 XSS 偷登录凭证；
- `Secure`：只在 HTTPS 加密连接下发送，HTTP 环境不携带（对应上一节的 `IS_PROD`）；
- `Max-Age=<秒数>`：存活时长，单位秒，取代旧的 `Expires` 绝对时间；超时浏览器自动丢弃。

**两类 Cookie**：

| 类型 | 例子 | 谁写入 | 用途 |
| --- | --- | --- | --- |
| 统计类 | GA 的 `_ga` | 前端 JS | 标记访客 ID、区分用户、做访问统计 |
| 身份会话类 | `session_id` | 后端 `Set-Cookie` | 一般带 `HttpOnly + Secure`，保护登录状态 |

### 4. robots.txt

放在 Next.js 的 `public/robots.txt`，部署后访问 `https://xying.asia/robots.txt`。本项目实际内容：

```txt
User-agent: *
Disallow: /api/

User-agent: GPTBot
Disallow: /

User-agent: ClaudeBot
Disallow: /
```

含义：对所有爬虫禁止抓接口目录 `/api/`；对 GPTBot、ClaudeBot 这两个 AI 爬虫整站禁止抓取。再次强调：**它只是协议告知，不是权限拦截**。

### 5. Nginx 安全加固与静态资源优化

```nginx
# 关闭响应头里的 Nginx 版本号：少给嗅探者一条版本线索，减少匹配已知漏洞的机会
server_tokens off;

# 文本类静态资源压缩传输：体积小，加载快
gzip on;
gzip_types text/css application/javascript;
```

### 6. 访客日志 vs 网页埋点（GA4）

一句话：**Nginx 日志是真相，埋点统计是视图。**

| | Nginx 访问日志 | GA4 网页埋点（gtag.js / GTM） |
| --- | --- | --- |
| 记录位置 | 服务器侧，请求打到服务器就记 | 浏览器侧，JS 上报 |
| 覆盖 | 所有请求：爬虫、扫描器全计入 | 只统计执行了 JS 且成功上报的访问 |
| 拿不到 | 停留时长、点击、滚动等前端行为 | 扫描器不执行 JS 不报；广告拦截、网络环境会拦上报 |
| 优势 | 真实、完整、可按 IP / UA 分析 | 设备、地域、来源、停留、交互 |

GA4 链路：浏览器加载页面 → 加载谷歌埋点脚本 → JS 写入 GA 的 Cookie 标记访客 → 数据上报到 `analytics.google.com`。

部署三步：

1. 进 `analytics.google.com` 建账号、媒体资源、网站数据流；
2. 拿到测量 ID（或 GTM 容器 ID）和官方脚本；
3. 嵌入 Next.js（一般放 `app/layout.jsx` 的 `<head>`）：

```jsx
// app/layout.jsx（本项目真实写法：GTM 容器脚本 + dataLayer 初始化）
<head>
  <script
    async
    src="https://www.googletagmanager.com/gtm.js?id=GTM-XXXXXXX"
  ></script>
  <script
    dangerouslySetInnerHTML={{
      __html: `
        window.dataLayer = window.dataLayer || [];
        function gtag(){dataLayer.push(arguments);}
        gtag('js', new Date());
      `,
    }}
  />
</head>
```

### 7. 收尾发布流程

1. 本地改：`public/robots.txt`、GA 埋点代码、Nginx 配置、Cookie 安全逻辑；
2. `git push` 推到远程仓库；
3. 服务器拉最新代码并重新构建 Next.js 项目；
4. 重载 Nginx、重启后端服务，配置生效；
5. 验证：访问网站、`tail` 看日志、Network 里确认埋点上报。


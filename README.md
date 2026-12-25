# 我的第一个网页 🌱

> 这是我跟着教程一步一步做的网页。
> - 不会的可以去问 AI
> - 拥抱 AI

一个用 HTML + CSS + JavaScript 写的入门小项目：一个居中的卡片，写着「你好！互联网」，点一下按钮，文字就会变——这就是我第一次让网页“动”起来的地方。

## ✨ 功能

- 居中卡片式布局，浅灰蓝背景 + 白色卡片 + 圆角阴影
- 卡片里有一句欢迎语和一个按钮
- 点击「点我试试」按钮，通过 JavaScript 把文字改成「你刚刚触发了一段 JavaScript。」

## 🛠 技术栈

| 技术 | 用来做什么 |
| --- | --- |
| HTML5 | 页面结构：卡片、标题、段落、按钮 |
| CSS3 | 样式：Flex 居中、配色、圆角、阴影、hover 效果 |
| JavaScript | 交互：点击按钮后修改页面文字 |
| Git / GitHub | 版本管理，把代码推到远程仓库 |

## 🚀 怎么运行

不需要安装任何依赖，克隆下来直接打开就行：

```bash
# 1. 克隆仓库（用 SSH，已经配好密钥的话）
git clone git@github.com:zeyuliu81/zero-to-tech.git
cd zero-to-tech

# 2. 打开网页
open index.html          # macOS
```

或者直接双击 `index.html`，用浏览器打开也可以。

## 📁 目录结构

```
zero-to-tech/
├── index.html   # 页面结构
├── style.css    # 页面样式
├── script.js    # 按钮交互逻辑
└── README.md    # 项目说明（就是这个文件）
```

## 📚 我做这个项目学到了什么

- HTML 的基本标签和页面骨架
- CSS 的 Flex 布局，以及卡片、按钮的样式写法
- 用 `onclick` 给按钮绑定 JavaScript 函数，通过 `document.getElementById` 操作 DOM
- Git 的三板斧：`git add` → `git commit` → `git push`
- 顺手解决了两个小坑：detached HEAD 怎么回到 `main`、GitHub 不再支持密码推送要改用 SSH

## 🎯 接下来想做的

- [ ] 给按钮加个点击动画
- [ ] 换一换卡片配色，试试深色模式
- [ ] 把页面部署到 GitHub Pages，让别人也能在线打开
- [ ] 继续跟着教程往下做

## 👤 关于我

- GitHub：[@zeyuliu81](https://github.com/zeyuliu81)
- 正在学习前端，一步一步来 🚶

---

如果这个项目对你有帮助，欢迎点个 ⭐；有不会的，也记得去问 AI 😉
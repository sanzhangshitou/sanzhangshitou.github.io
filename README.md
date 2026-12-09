# sanzhangshitou.github.io

个人 GitHub Pages 站点仓库，用于发布个人主页与静态页面。

- 站点地址：<https://sanzhangshitou.github.io/>
- 仓库地址：<https://github.com/sanzhangshitou/sanzhangshitou.github.io>

## 技术栈

纯静态站点，无构建步骤：

- HTML5 / CSS3 / 原生 JavaScript（按需引入）
- GitHub Pages 托管（`master` 分支根目录直接发布）

## 目录结构

```text
sanzhangshitou.github.io/
├─ index.html          # 站点首页入口
├─ README.md           # 项目说明
├─ LICENSE             # MIT 开源许可
├─ .editorconfig       # 跨编辑器编码风格统一
├─ .gitattributes      # 换行符与二进制文件规则
└─ .gitignore          # 忽略规则
```

后续新增页面时，按页面名称建立目录（如 `about/index.html`），并在根目录入口中补充链接。

## 本地预览

无需安装依赖，任选一种方式在项目根目录启动静态服务：

```bash
# 方式一：Python 3
python -m http.server 8080

# 方式二：Node.js
npx serve .
```

然后访问 <http://localhost:8080/>。

## 部署

本站使用 GitHub Pages 的「分支直接发布」模式：

1. 将改动推送到 `master` 分支；
2. 在仓库 **Settings → Pages** 中确认 Source 为 `Deploy from a branch`，分支 `master`、目录 `/ (root)`；
3. 推送后约 1 分钟自动构建生效，可在 **Actions** 页签查看 `pages build and deployment` 状态。

用户站点（`<username>.github.io`）的访问路径为根路径，页面内引用资源建议使用 `/` 开头的绝对路径或相对路径，避免写死域名。

## 编码规范

- 编码统一 UTF-8，换行符 LF（由 `.gitattributes` 保证）；
- 缩进：HTML 4 空格，CSS / JS / JSON / YAML 2 空格（由 `.editorconfig` 保证）；
- 文件末尾保留一个空行，不保留多余行尾空格；
- 提交信息遵循 `type(scope): subject` 约定，常用类型：
  - `feat` 新功能 / 新页面
  - `fix` 修复问题
  - `docs` 文档更新
  - `style` 样式调整（不影响逻辑）
  - `refactor` 重构
  - `chore` 构建、配置、依赖等杂项

## 许可证

本项目基于 [MIT License](LICENSE) 开源。

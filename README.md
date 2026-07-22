[README.md](https://github.com/user-attachments/files/30268652/README.md)
# 杨继龙个人主页

一个简洁的产品与增长方向个人主页，使用原生 HTML、CSS 和 JavaScript 实现，不依赖构建工具或第三方框架。

## 文件结构

```text
.
├── index.html  # 页面结构与内容
├── index.css   # 页面样式与响应式布局
├── index.js    # 滚动出现动画
└── README.md   # 项目说明
```

## 使用方式

将 `index.html`、`index.css` 和 `index.js` 放在同一个目录中，直接使用浏览器打开 `index.html` 即可预览。

也可以在当前目录启动一个本地静态服务器：

```bash
python3 -m http.server 8000
```

然后访问：

```text
http://localhost:8000
```

## 页面模块

- Hero：姓名、职业方向和个人定位
- About：个人简介
- Focus：当前关注方向
- Work：代表项目与工作内容
- Principles：产品工作原则
- Contact：内部联系方式

## 移动端适配

页面在 `760px` 以下切换为移动端布局，主要包括：

- 首屏内容改为单列排列
- 导航支持横向滚动
- 标题字号和页面间距随屏幕缩小
- 作品与原则列表使用窄屏网格
- 修复中文说明文字被挤成单字竖排的问题
- 优化联系区域与页脚排列
- 为网格子项设置宽度约束，避免横向溢出

## 内容修改

页面文案集中在 `index.html` 中，可直接修改姓名、简介、项目和联系方式。

颜色、字体、间距与响应式规则位于 `index.css`。页面的基础颜色变量定义在 `:root` 中：

```css
:root {
  --ink: #111111;
  --paper: #f1f0eb;
  --acid: #d9ff43;
  --muted: #777770;
  --line: rgba(17, 17, 17, 0.2);
}
```

滚动出现动画位于 `index.js`。当浏览器不支持 `IntersectionObserver`，或用户开启“减少动态效果”时，内容会直接显示。

## 浏览器支持

建议使用较新版本的 Chrome、Edge、Safari 或 Firefox 浏览器访问。页面无需安装依赖，也无需执行编译命令。

# Sunny B-end UI Portfolio

纯静态的资深 B 端 UI 设计师作品集网站，聚焦不动产政务、复杂业务系统、数据可视化与设计系统能力。

## 本地运行

可以直接双击 `index.html` 打开，也可以用本地静态服务预览：

```bash
python3 -m http.server 4173
```

然后访问：

```text
http://localhost:4173
```

## 部署

### GitHub Pages

1. 将 `index.html`、`style.css`、`script.js`、`README.md` 推送到 GitHub 仓库。
2. 在仓库 `Settings -> Pages` 中选择部署分支。
3. Source 选择根目录即可。

### Vercel

1. 在 Vercel 导入该 GitHub 仓库。
2. Framework Preset 选择 `Other`。
3. Build Command 留空，Output Directory 留空或填写 `.`。

### Netlify

1. 在 Netlify 导入该 GitHub 仓库。
2. Build command 留空。
3. Publish directory 填写 `.`。

## 文件说明

- `index.html`：页面结构、案例内容、设计系统展示。
- `style.css`：视觉系统、响应式、CSS 产品界面 mockup。
- `script.js`：导航、筛选、滚动显现、数字递增、案例详情定位。

# ワイエフメディア (YF Media) — 日本語レッスンサイト

面向在日华人的日语课程展示网站。纯日语、纯静态、响应式设计。

## 站点信息

- **品牌**：ワイエフメディア (YF Media)
- **定位**：面向刚到日本的中国人，基于《みんなの日本語》教材的基础日语沟通课程
- **模式**：纯展示站 + WeChat 线下成交
- **课程**：初級Ⅰ/Ⅱ、中級Ⅰ/Ⅱ × 一ヶ月 (¥10,000) / 三ヶ月 (¥30,000)

## 技术栈

- 纯静态 HTML + CSS + JS（零构建、零依赖）
- 字体：Google Fonts（Noto Sans JP + Shippori Mincho）
- 部署：Docker nginx（`nginx:alpine`）挂载静态目录

## 目录结构

```
├── index.html          # 单页站点（Hero / コース / レッスン / お問い合わせ）
├── style.css           # 全部样式（响应式，1024px 双列 / 720px 单列+汉堡菜单）
├── script.js           # 移动端汉堡菜单
└── assets/
    ├── hero-mountain.jpg   # Hero 背景（Unsplash 雪山）
    └── wechat-qr.jpg       # 微信二维码名片
```

## 本地预览

```bash
python3 -m http.server 8899
# 打开 http://localhost:8899
```

## 部署（AWS EC2）

```bash
# 服务器上
mkdir -p ~/yfmedia-site/assets
# 上传 index.html / style.css / script.js / assets/* 到 ~/yfmedia-site/

sudo docker run -d --name yfmedia-nginx --restart unless-stopped \
  -p 80:80 \
  -v /home/ubuntu/yfmedia-site:/usr/share/nginx/html:ro \
  nginx:alpine
```

⚠️ 注意：上传后需 `sudo chmod -R a+rX ~/yfmedia-site/`，否则 nginx 无权限读取（scp 默认 600 权限会导致 403）。

## 更新内容

改完本地文件后重新上传到服务器 `~/yfmedia-site/` 即可，nginx 容器实时生效，无需重启。

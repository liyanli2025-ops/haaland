# 哈兰德 H5 · 腾讯新闻·数读

> 快跑，哈兰德来了！—— 2026世界杯最贵的脑袋如何在中文互联网完成一次教科书级的反差出圈。

## 在线访问

- 正式：https://h5.news.qq.com/qqfile/newsh5/haaland.html
- 测试：https://testqqnews.qq.com/qqfile/newsh5/haaland.html

## 目录结构

```
ha01/
├── dist/                    # 线上部署产物（HTML / JS / 字体 / 图片帧序列）
│   ├── index.html           # 主页面
│   ├── report.js            # 灯塔 Beacon 埋点（PV/UV、scroll_50/100）
│   ├── tailwind.js          # 本地 Tailwind
│   ├── assets/              # 视频帧序列、人物图、漫画图
│   │   ├── hero-frames/             # PC 端开屏视频帧（横屏）
│   │   ├── hero-frames-portrait/    # 移动端开屏视频帧（竖屏）
│   │   └── ...
│   └── fonts/               # 思源宋体子集、Oswald 字体
├── haaland-h5-sporty.html   # 早期源版本（保留参考）
└── .codebuddy/skills/       # 内部部署脚本（@tencent/qn-page-deploy）
```

## 本地预览

```bash
cd dist
python3 -m http.server 8080
# 浏览器打开 http://localhost:8080
```

## 部署

测试环境：
```bash
node .codebuddy/skills/page-deploy/scripts/deploy.cjs \
  $(pwd)/dist haaland test --title-checked
```

正式环境：
```bash
node .codebuddy/skills/page-deploy/scripts/deploy.cjs \
  $(pwd)/dist haaland production --title-checked --confirmed
```

## 主要交互

- **开屏视频**：97 帧 jpg 序列模拟视频，移动端竖屏 / PC 横屏自动切换
- **滚动驱动**：滚动到顶部 88%~100% 区间，左侧人物启动水平 motion blur，营造"运动抓拍"质感
- **响应式标题**：H1「快跑，哈兰德来了！」与 H2「他是哈兰德」垂直对齐
- **灯塔埋点**：自动上报 PV / UV、滚动深度 50% / 100%

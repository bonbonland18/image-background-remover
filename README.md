# Image Animator 🎬

> 将静态图片转换为 3-5 秒动态视频，无需专业技能。

## 功能特性

- **Ken Burns 效果**：缓慢平移+缩放，适合风景、人物特写
- **粒子漂浮**：光点浮动效果，适合夜景、浪漫场景
- **渐变叠加**：动态渐变色，适合文字海报、产品图

## 输出规格

- 时长：3秒 / 5秒
- 尺寸：1:1 / 9:16 / 16:9
- 格式：MP4（H.264）

## 技术栈

- React 18 + TypeScript + Tailwind CSS
- Canvas API（动效渲染）
- ffmpeg.wasm（纯浏览器内视频编码）
- Vercel（部署）

## 开发进度

- [ ] 第1周：框架搭建、图片上传、Canvas 渲染
- [ ] 第2周：3种动效实现
- [ ] 第3周：ffmpeg.wasm 集成、MP4导出
- [ ] 第4周：UI优化、跨浏览器测试、部署

## 快速开始

```bash
npm install
npm run dev
```

详细需求见 [REQUIREMENTS.md](./REQUIREMENTS.md)

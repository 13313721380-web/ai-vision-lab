# VisionLab 智视

AI 智能图像识别与可视化分析平台。纯静态网页，模型在浏览器里跑，图片不上传服务器。

在线地址：https://13313721380-web.github.io/ai-vision-lab/

## 功能

- 单图识别：MobileNet v2 分类 + COCO-SSD 目标检测
- 画质分析：清晰度、曝光、对比度、色彩、信息量、构图六项指标
- 批量分析：多图排队推理，类别分布、置信度区间、亮度散点
- 数据洞察：历史结果的统计图表
- 分析历史：本地保存，最多 48 条，支持两张图雷达对比
- 导出：单图报告、批量 CSV

## 本地运行

需要 Node.js 20+ 和 pnpm。

```bash
pnpm install
pnpm dev
```

打开终端提示的地址（默认 http://127.0.0.1:5173）。

构建静态文件：

```bash
pnpm build
```

产物在 `dist/`，`base` 为相对路径，可以直接放到任意子目录。

## 测试

```bash
pnpm test
```

共 10 个单元测试，覆盖标签映射、画质指标和颜色量化。

## 仓库说明

- `source.zip`：完整源代码（含 `src/`、`public/`、配置文件和运行说明）
- `docs/`：已经构建好的静态网页，GitHub Pages 从 `main` 分支的 `/docs` 目录部署

## 技术栈

React 19、TypeScript、Vite 7、TensorFlow.js 4.22、MobileNet v2、COCO-SSD Lite、ECharts 5、Vitest。

## 注意

- 首次打开需要从 CDN 下载约 19 MB 模型，之后会走浏览器缓存。
- 分类模型是 ImageNet 1000 类，检测模型是 COCO 80 类，两者类别空间不同，检测不到的目标属于正常情况。
- 报告、AI 交互记录和演示视频作为课程提交附件单独提交，不在本仓库内。

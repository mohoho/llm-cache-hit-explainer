# 大模型的缓存命中究竟是什么 · 交互式讲解

![hero banner](images/hero-banner.png)

<p>
  <img alt="纯静态" src="https://img.shields.io/badge/%E7%BA%AF%E9%9D%99%E6%80%81-HTML%2FCSS%2FJS-e8b64c">
  <img alt="零依赖" src="https://img.shields.io/badge/%E5%A4%96%E9%83%A8%E4%BE%9D%E8%B5%96-0-34d399">
  <img alt="中文讲解" src="https://img.shields.io/badge/%E8%AF%AD%E8%A8%80-%E4%B8%AD%E6%96%87-60a5fa">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-8b96b3">
</p>

一个**自包含的单文件交互式网页**，用动画和可操作的模拟器讲清楚一件事：

> **缓存命中 = 这次请求的 prompt 前缀和之前某次完全一致，推理引擎直接复用上次算好的 KV Cache，跳过重算。**
> 省的不是"思考"，而是重复的计算 —— 表现为首 token 更快（TTFT ↓）、命中部分更便宜（通常约 1 折计费）。

🔗 **在线预览**：http://xiaobang.ctripcorp.com/chengxiaobang/site/c59091db6e4baaa52bd89880e6f68372/ （公司内网）

## ✨ 页面内容

| 章节 | 形式 | 讲什么 |
| --- | --- | --- |
| 01 先修课 | ▶ 可播放动画 | Prefill（并行预填充）vs Decode（逐字生成），GPU 到底在算什么 |
| 02 核心演示 | ▶ 缓存命中模拟器 | 两次请求对比：冷启动全量重算 vs 前缀"瞬间点亮"命中，实时统计命中/重算 token |
| 03 命中规则 | 👆 可点击交互 | 点击任意 token 模拟"在这里改了内容"，直观看到缓存从修改点起雪崩式失效 |
| 04 算一笔账 | 🎚 滑块计算器 | 拖动前缀占比与价格系数，实时换算费用与 TTFT 降幅 |
| 05 速查表 | 表格 | 8 种典型场景的命中 / 失效判定及原因 |
| 06 工程实践 | 卡片 | 如何写出"缓存友好"的 prompt（静态前置、动态后置…） |
| 07 FAQ | 折叠面板 | "命中会不会返回旧答案？"等常见误解 |

![prefix match](images/prefix-match.png)

## 🚀 本地运行

无任何构建步骤、无外部依赖，直接用浏览器打开：

```bash
# 方式一：双击打开
visual-explainer/llm-cache-hit-explainer.html

# 方式二：起个本地服务（可选）
npx serve .
```

## 📁 仓库结构

```
.
├── README.md
├── images/                              # README 配图
│   ├── hero-banner.png
│   └── prefix-match.png
└── visual-explainer/
    └── llm-cache-hit-explainer.html     # 交互式讲解页面（单文件，自包含）
```

## 🧠 核心知识点速记

- **缓存的是什么**：每个 token 在注意力层算出的 Key / Value 向量（KV Cache），不是最终文本
- **命中规则**：从第 1 个 token 起**严格前缀匹配**，第一个不一致的位置之后全部失效
- **收益**：TTFT 大幅下降；命中 token 通常按约 0.1× 价格计费
- **输出不变**：命中与不命中数学上完全等价，模型仍逐字重新生成回答
- **最常见翻车**：在 prompt 开头塞时间戳 / request-id —— 第 1 个 token 就变，命中率恒为 0
- **验证方式**：看 API 返回 usage 里的 `cached_tokens` / `cache_read_input_tokens` 是否 > 0

## 🛠 技术说明

- 单个 HTML 文件，内嵌全部 CSS 与 JS，**零外部依赖**（无 CDN、无字体服务）
- 交互动画为原生 JavaScript 实现，尊重 `prefers-reduced-motion`
- 深蓝 + 金配色，暗色主题，响应式布局

## License

MIT

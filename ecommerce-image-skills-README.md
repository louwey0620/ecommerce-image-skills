# 电商图片制作 Skill 精选清单

> 整理时间：2026-12-09
> 数据来源：GitHub 仓库检索（ecommerce product image generation 英文检索、电商 商品图 AI 生成 中文检索）
> 收录标准：以 Agent Skill / Codex Skill 形态提供、可直接用于电商主图、详情页图、轮播图、场景图制作的项目。平台型工具仅作补充参考。
> 星数为检索当日快照，项目状态以 GitHub 页面为准。

---

## 一、Codex Skill / Agent Skill（推荐）

| 项目 | 星数 | 语言 | 能力概述 | 链接 |
|---|---:|---|---|---|
| ninemouth/sellerpilot-product-image-industrial | 47 | JavaScript | 工业品电商套图：规划、生成、质检、评审全流程 | https://github.com/ninemouth/sellerpilot-product-image-industrial |
| Gayaya999/ecommerce-detail-page-generator | 45 | Python | 商品图转平台适配详情页，含 Amazon A+ 合规策略（policy-aware） | https://github.com/Gayaya999/ecommerce-detail-page-generator |
| liangdabiao/claudesdk-ecom-image-chat | 24 | TypeScript | 基于 Claude Agent SDK，自然语言匹配 25 个电商场景模板并生成图片 Prompt | https://github.com/liangdabiao/claudesdk-ecom-image-chat |
| InspireWu98/ecommerce-detail-memory | 4 | Python | 商品图规划、详情页视觉、NeoSpark 生成工作流 | https://github.com/InspireWu98/ecommerce-detail-memory |
| wind-far/aigc-product-images | 1 | Python | 电商商品图片工作流：主图、详情、服饰多角度、广告、社媒素材，含生成引擎与交付校验 | https://github.com/wind-far/aigc-product-images |
| luobinger/lumind-product-shot | 4 | Python | 为 AI Agent 设计：输入产品与受众，输出英文营销文案、排版、可上架图包（主图+详情图） | https://github.com/luobinger/lumind-product-shot |
| 9801zhx/feiying-ecommerce-skill | 4 | — | 飞影 AI 电商图视助手：爆款首图、套图、详情页、模特换装、跨境翻译、短视频 | https://github.com/9801zhx/feiying-ecommerce-skill |
| Cole0628/listing-image-generation | 3 | Python | 基于证据的电商上架图：调研、主图探索、主体一致性 | https://github.com/Cole0628/listing-image-generation |
| wu66chen/ecommerce-visual-skills | 3 | Python | Agent Skills 合集：视觉规划、图片生成、质检（Amazon listings 相关） | https://github.com/wu66chen/ecommerce-visual-skills |
| abvaqo/ecom-merchant-kit | 2 | — | 上传商品图，AI 自动生成 14 张电商平台图片（5 张轮播图 + 9 张详情图） | https://github.com/abvaqo/ecom-merchant-kit |
| djgun2233/shopee-ecommerce-skills | 2 | PowerShell | Shopee 图片生成 + 泰语本地化上架技能，强调基于证据的文案 | https://github.com/djgun2233/shopee-ecommerce-skills |
| vibbit-ai/skills | 1 | JavaScript | Vibbit 官方 Agent Skills：端到端内容创作（商品链接/脚本 → 视觉素材） | https://github.com/vibbit-ai/skills |
| Olalall/product-image-agent-kit | 1 | Python | 本地优先的商品图工作流工具包：模拟生成、质检报告、审批门控 | https://github.com/Olalall/product-image-agent-kit |
| ai-martin-lau/temu-batch-imagegen | 1 | Shell | 用 Codex 从参考图批量生成 TEMU 商品图，无需 API Key | https://github.com/ai-martin-lau/temu-batch-imagegen |
| jack-Li-C/product-detail-images-skill | 0 | — | Codex 插件与 Skill：忠于原图的商品详情图生成 | https://github.com/jack-Li-C/product-detail-images-skill |
| mferrychu/Ecommerce-Image-Suite | 0 | — | 电商主图与详情页图制作：规划、生成、质量保障 | https://github.com/mferrychu/Ecommerce-Image-Suite |
| sjinbao439-rgb/KV-design | 0 | — | 电商主视觉设计 AI Skill：视觉策划、文案排版、生图、质量核验 | https://github.com/sjinbao439-rgb/KV-design |

---

## 二、平台型工具（非 Skill 形态，可作补充参考）

| 项目 | 星数 | 语言 | 能力概述 | 链接 |
|---|---:|---|---|---|
| xiaov971023/crossborder-image-agent-New- | 31 | JavaScript | 跨境电商 AI 商品图生成与审核，适配 Temu / Amazon / Ozon / Noon 规则 | https://github.com/xiaov971023/crossborder-image-agent-New- |
| shaozheng0503/Shoplive | 31 | Python | 电商营销 AI 视频生成与编辑工作台 | https://github.com/shaozheng0503/Shoplive |
| zhibilin/vibeCoding-ecommerce-visual-ai-simplified | 20 | TypeScript | 电商图片分析与生成，提升图片质量与转化率 | https://github.com/zhibilin/vibeCoding-ecommerce-visual-ai-simplified |
| yiqing168/canvas-commerce | 15 | TypeScript | 开源自托管电商 AI 生图无限画布，支持 Agent 规划、多 Provider、批量商品图 | https://github.com/yiqing168/canvas-commerce |
| xiaoqahax-ui/comfyui-ecommerce-workflows | 14 | Python | ComfyUI 电商工作流，替代 Flair AI / Pixelcut | https://github.com/xiaoqahax-ui/comfyui-ecommerce-workflows |
| pang-qin/ai-product-image-generator | 8 | Python | 上传产品图与场景图，一键生成九宫格与场景融合主图（FastAPI + Vue 3） | https://github.com/pang-qin/ai-product-image-generator |

---

## 三、选型要点

1. **形态匹配**：如需直接嵌入 AI 编码助手工作流，优先选第一节的 Codex Skill / Agent Skill；如需独立 Web 应用或可视化工作台，看第二节。
2. **平台适配**：跨境场景优先关注带平台合规能力的项目（Amazon A+、Shopee 泰语、Temu 批量生成）。
3. **合规与质量**：优先选含交付校验、质检报告、主体一致性约束的项目，降低商品图失真风险。
4. **星数局限**：多个优质 Skill 项目星数为个位数或 0（发布较晚），星数不宜作为唯一判断依据。

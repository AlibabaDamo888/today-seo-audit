---
name: seo-audit
description: "整站 SEO 体检：抓取分析，给带评分的优先级报告（技术、内容、结构化数据等）。DataForSEO/Google API 都是可选项，不做也能跑。用户说「做个 SEO 体检」时用。"
metadata:
  version: "today.1"
  today:
    category: seo
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash, WebFetch"
---

# seo-audit（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：整站 SEO 问题排查
- **用**：要一份按优先级排序的整改清单
- **用**：网站改版前后做基线
- **不用**：单个页面快速检查
- **不用**：纯技术项检查

## 怎么做

1. 确认站点地址、目标关键词、抓取范围。
2. 能抓就抓：抓 sitemap/关键页，查 robots、canonical、状态码、标题/描述、H 标签、内链、结构化数据、速度信号。
3. 没联网或抓不到：只用已有材料，缺的项标「未核查」。
4. 按影响与工作量排优先级，给分与整改清单。

## 规则

- 没测的项标「未核查」，不编分数。
- 不买任何付费 API 也能完成基础审计；上游 DataForSEO 增强可选，别让用户为此付费。
- 建议要能落地到具体页面和改法。

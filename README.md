# today-seo-audit

```yaml
skill: seo-audit
repo: https://github.com/AlibabaDamo888/today-seo-audit
for: Today (todayai.cn) local skill
category: seo
what: "整站 SEO 体检：抓取分析，给带评分的优先级报告（技术、内容、结构化数据等）。DataForSEO/Google API 都是可选项，不做也能跑。"
use_when:
  - "整站 SEO 问题排查"
  - "要一份按优先级排序的整改清单"
  - "网站改版前后做基线"
not_for:
  - "单个页面快速检查"
  - "纯技术项检查"
triggers:
  - "做个 SEO 体检"
  - "整站 SEO 有没有问题"
  - "帮我出 SEO 报告"
  - "网站哪里的 SEO 要改"
skill_path: ~/.today/skills/user/seo-audit/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-seo-audit.git ~/.today/skills/user/seo-audit
commands:
  - "读 references/upstream-skill.md 完整流程"
input: "站点 URL 或页面材料"
output: "评分报告 + 分级整改清单"
runtime: "纯提示词（可联网抓取）；可选脚本见 scripts/"
upstream: https://github.com/AgriciDaniel/claude-seo
upstream_stars: "37138"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo)（2026-12-28：37138 ★ · MIT · 最近更新 2026-12-24）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-seo-audit.git ~/.today/skills/user/seo-audit
```

「帮我做一次整站 SEO 体检，我站是 xxx」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
LICENSE.txt
NOTICE.md
SKILL.md
references/audit-deliverables.md
references/upstream-skill.md
```

## 致谢

- 上游：[AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo)

## 许可证

MIT，见 `LICENSE`。

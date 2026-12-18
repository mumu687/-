# -
三年级语数英教学资料

---

# primarystudy · 拆书仓库

> 方法照抄月大：https://mp.weixin.qq.com/s/Qbgpq26kUVfNALW2EF7i0A
> 参考仓库：https://github.com/Finnlove/primarystudy

## 文件夹怎么用

| 文件夹 | 放什么 | 谁来干 |
|--------|--------|--------|
| `原书/` | 教材、练习册的 PDF 原件 | 你下载后丢进来 |
| `拆解/` | MinerU 转出的 Markdown / JSON | MinerU 或 AI 读 PDF 后生成 |
| `结构/` | 单元结构表、知识点、探针题清单、缺口表 | AI 生成 |
| `interactive/` | 可交互 HTML（能拖能点的演示页） | AI 一句话生成 |

## 操作流程

1. **丢书**：把 PDF 丢进 `原书/`
2. **拆**：让 OpenCode 读 PDF → 出结构化 Markdown（图多的先过 MinerU）
3. **结**：生成 `结构/00-教材结构表.md`、缺口表
4. **用**：按缺口出探针题、生成 `interactive/` 交互页
5. **存**（可选）：`git init` → 推 GitHub → 开 Pages 变网页

## 当前任务

- [x] 北师大版三年级数学下册（2026春）MinerU 拆解 JSON → `拆解/`
- [ ] 北师大版三年级数学下册（2026春）PDF → `原书/`
- [ ] 拔尖特训 北师版三下（26春）→ 买 → `原书/`
- [ ] 拆教材 → 结构表
- [ ] 拆练习册 → 题源映射
- [ ] 缺口表 + 探针题

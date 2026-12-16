# Changelog / 变更日志

本仓库遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/) 格式，版本号采用 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

This repository follows the Keep a Changelog format and Semantic Versioning.

## [0.1.0] - 2026-12-16 (Asia/Shanghai)

### 新增 / Added
- 建立和平轨道候选课题档案：乐施会 Oxfam 国际联盟，从 1942 年牛津饥荒救济委员会到 1995 年反贫困与极端不平等的人道救援、长期发展与政策倡导联盟。
- Initial Peace-track archive for the Oxfam International confederation: from the 1942 Oxford Committee for Famine Relief to a 1995 confederation for humanitarian relief, long-term development and policy advocacy against poverty and extreme inequality.
- 中文 README.md 与英文 README.en.md 逐条对齐。
- Aligned Chinese README.md and English README.en.md.
- Lean 4 开放命题脚手架（Topic.lean，占位 candidateStatement，sorry 未证；和平轨道为组织与政策议题，无标准数学形式化命题，脚手架仅为仓库一致性保留）。
- Lean 4 open-proposition scaffold (Topic.lean; placeholder candidateStatement; sorry, not proved; Peace is an organization-and-policy subject with no standard mathematical formal proposition, scaffold retained for repository consistency only).
- lakefile.toml、lean-toolchain（leanprover/lean4:v4.37.0-rc1）、.gitignore。
- lakefile.toml, lean-toolchain (leanprover/lean4:v4.37.0-rc1), .gitignore.

### 说明 / Notes
- 「有望获奖」是基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- The likely-laureate label is a public-heat/influence selection judgment, not an award prediction and not original research.
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；sorry 不代表已完成证明。
- The cloud has no Lean toolchain or Mathlib cache, so lake build is not guaranteed; sorry does not mean a completed proof.

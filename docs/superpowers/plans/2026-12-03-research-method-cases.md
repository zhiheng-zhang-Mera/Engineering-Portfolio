# HNS 与 Boss 研究方法案例实施计划
# HNS and Boss Research-Method Cases Implementation Plan

> **自动化执行者：** 本计划仅修改公开 Portfolio 的双语文档；原始 HNS/Boss 仓库只读。按核实后的固定 SHA 添加来源和结果，不增加未经授权的数据公开。
> **For agentic workers:** This plan edits only the public Portfolio’s bilingual documents; HNS/Boss source repositories remain read-only. Add results and references from the verified pinned SHAs without publishing unauthorized data.

**目标：** 在现有 HNS 与 Boss 案例中分别呈现可核验研究记录、方法、结果、复现入口和边界，并以通用方式链接到 CFE/CRI 的金融研究链路。
**Goal:** Present verifiable research records, methods, results, reproducibility entries, and limitations separately in the existing HNS and Boss cases, with a general link to the CFE/CRI financial-research workflow.

**架构：** 扩充各自 `evidence.md`，不把 HNS/Boss 合并成一个结果页；`research/README.md` 作为索引分别链接两个案例和 CFE/CRI。根介绍只增通用研究案例入口。
**Architecture:** Extend each project’s own `evidence.md` without merging HNS/Boss into one results page; use `research/README.md` as the index with separate links to each case and to CFE/CRI. Add only a general research-case entry to the home page.

**技术栈：** Markdown、Git pinned links、既有本地文档检查工具。
**Tech Stack:** Markdown, pinned Git links, and existing local document checks.

**规格：** `Celestial-Finance-Engine-CFE/docs/superpowers/specs/2026-12-03-cri-cfe-research-evidence-chain-design.md`
**Spec:** `Celestial-Finance-Engine-CFE/docs/superpowers/specs/2026-12-03-cri-cfe-research-evidence-chain-design.md`

## 全局约束
## Global Constraints

- HNS 固定 `d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f`；Boss 固定 `8df428eaa437a409368401e95194e40266b83080`；不可改源仓。
- Pin HNS at `d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f` and Boss at `8df428eaa437a409368401e95194e40266b83080`; do not modify source repositories.
- 两案均标为“项目研究记录/论文修订证据包”，无 DOI/发表/评审材料时不得称为已发表或同行评审论文。
- Label both as “project research record / paper-revision evidence package”; do not call either published or peer-reviewed without DOI/publication/review evidence.
- HNS 900 challenge/60 簇、240 external/40 CI runs、900 ablation/60 簇；challenge/external 的 B2 与 ECQ 结果相同；重复运行不属于独立样本。
- HNS includes 900 challenge cases/60 clusters, 240 external cases/40 CI runs, and 900 ablation cases/60 clusters; B2 and ECQ tie on challenge/external outcomes; reruns are not independent samples.
- Boss 仅报告固定 Phase 0 的源码级测量；1 仓/1 主机/1 提交，边数不等于运行时依赖/能力边。
- Boss reports only the pinned Phase 0 source-level measurement: one repo/host/commit; edge counts do not equal runtime dependency/capability edges.
- 中文在前，英文紧接；不报告未审计的个人贡献百分比，不写量化金融岗位倾向或免面试录用概率。
- Chinese precedes English; do not report unaudited personal-contribution percentages or quant-role/interview-free-hiring intent/probabilities.

## 重点审查输入
## Review Focus

1. 固定结果、baseline 或计数与原始证据不一致：引用 `RESULTS.json` / acceptance report，不靠摘要复制数字。
1. A result, baseline, or count conflicts with source evidence: cite `RESULTS.json`/the acceptance report instead of copying unverified summaries.
2. HNS 的 B2 对照、外部样本范围和重复语义输出：不可写成相对所有 baseline 有优势。
2. HNS B2 comparison, external sample scope, and repeated semantic outputs: do not claim gains over all baselines.
3. Boss 的源码边被读成 runtime/capability 依赖：说明 parser 与层级边界。
3. Boss source edges mistaken for runtime/capability dependencies: state parser and layer boundaries.
4. 研究摘要被误读成已出版论文：醒目标注发表状态未知/无证据。
4. A research summary mistaken for a published paper: visibly label publication status as unverified/no evidence.
5. 将两案横跨到金融因子表现或候选人个人学术作者身份：明确否定无证据推断。
5. The cases extrapolated to financial-factor performance or personal academic authorship: explicitly reject unsupported inference.

---

### Task 1：补充 HNS 研究记录
### Task 1: Add the HNS research record

**Files:**
**文件：**

- Modify: `case-studies/ds-hns/evidence.md`
- 修改：`case-studies/ds-hns/evidence.md`
- Modify: `case-studies/ds-hns/README.md`
- 修改：`case-studies/ds-hns/README.md`

- [x] **步骤 1：用固定 SHA 检查 `artifacts/paper-revision/ecq-v37/README.md`、`RESULTS.json`、freeze JSON 与原始 evidence archive manifest；复核 900/60、240/40、900/60 与 B2 对照数。**
- [x] **Step 1: At the pinned SHA inspect `artifacts/paper-revision/ecq-v37/README.md`, `RESULTS.json`, freeze JSON, and raw-evidence archive manifest; verify 900/60, 240/40, 900/60 and the B2 comparisons.**
- [x] **步骤 2：在 `evidence.md` 新增中英双语“研究记录与统计结果”“复现与边界”小节，引用固定仓库路径/提交，不复制原始归档。**
- [x] **Step 2: Add Chinese-first bilingual “Research record and statistical results” and “Reproduction and limits” sections to `evidence.md`, linking pinned repository paths/revision without copying raw archives.**
- [x] **步骤 3：在 README 摘要加研究方法入口及“项目研究记录、非发表状态声明”；保留现有测试/依赖风险。**
- [x] **Step 3: Add a research-method entry and “project record, not publication” statement to the README summary; preserve existing test/dependency risks.**
- [x] **步骤 4：检查 GitHub 相对链接、语言顺序、数字与 B2 非劣化结论，提交 `docs(portfolio): document HNS ECQ research record`。**
- [x] **Step 4: Check pinned links, language order, counts, and the ECQ/B2 tie; commit `docs(portfolio): document HNS ECQ research record`.**

### Task 2：补充 Boss Architecture Observatory 研究记录
### Task 2: Add the Boss Architecture Observatory research record

**Files:**
**文件：**

- Modify: `case-studies/boss/evidence.md`
- 修改：`case-studies/boss/evidence.md`
- Modify: `case-studies/boss/README.md`
- 修改：`case-studies/boss/README.md`

- [x] **步骤 1：固定 Boss SHA 后复核 Phase 0 acceptance report、measured/spec commit、artifact semantic hash、test/CI run、parser 与 runtime-edge limitation。**
- [x] **Step 1: At the pinned Boss SHA verify the Phase 0 acceptance report, measured/spec commits, artifact semantic hash, test/CI run, parser limitation, and runtime-edge limitation.**
- [x] **步骤 2：分别新增中英双语研究方法、测量结果、复现、负结果/已修正记录和外推限制；不得把 1,671 条源码边改写成 runtime 依赖。**
- [x] **Step 2: Add separate bilingual sections for method, measurements, reproduction, negative/corrected findings, and generalization limits; never rewrite the 1,671 source edges as runtime dependencies.**
- [x] **步骤 3：与现有贡献页对照，明确项目研究成果不自动证明个人论文作者身份或贡献比例。**
- [x] **Step 3: Cross-check the contribution page and state that project research does not automatically prove individual paper authorship or contribution share.**
- [x] **步骤 4：核对链接、数字、发表措辞与 AI 边界后提交 `docs(portfolio): document Boss observatory study`。**
- [x] **Step 4: Verify links, metrics, publication wording, and AI boundaries; commit `docs(portfolio): document Boss observatory study`.**

### Task 3：通用研究案例索引
### Task 3: General research-case index

**Files:**
**文件：**

- Modify: `research/README.md`
- 修改：`research/README.md`
- Modify: `README.md`
- 修改：`README.md`
- Modify: `CHANGELOG.md`
- 修改：`CHANGELOG.md`

- [x] **步骤 1：更新 `research/README.md`，将 DS-Hns、Codex Boss 分为两个独立链接案例，并添加 CFE/CRI 的研究流程入口；所有描述先中文后英文。**
- [x] **Step 1: Update `research/README.md` with separate DS-Hns and Codex Boss case links plus the CFE/CRI workflow entry; put Chinese before English throughout.**
- [x] **步骤 2：根 README 增加通用研究案例入口，不增加岗位定向的量化金融文案；CHANGELOG 记录证据更新和边界。**
- [x] **Step 2: Add a general research-case entry to the root README without quant-role targeting; record the evidence update and limits in CHANGELOG.**
- [x] **步骤 3：运行 Markdown 相对链接和锚点核验、`git diff --check`，人工比对所有数字和双语段落顺序；提交 `docs(portfolio): index independent research-method cases`。**
- [x] **Step 3: Check Markdown relative links/anchors and `git diff --check`, then manually compare all numbers and bilingual ordering; commit `docs(portfolio): index independent research-method cases`.**

## 执行顺序
## Execution order

Task 1 → Task 2 → Task 3。前两案用各自证据固定；索引只引用两个独立案例与已实现的 CFE/CRI 页面，不把跨领域结果汇总成金融结论。
Task 1 → Task 2 → Task 3. Pin each case to its own evidence; the index links the separate cases and implemented CFE/CRI pages without aggregating cross-domain results into a financial conclusion.

**执行回执（2026-12-04）：** HNS/Boss 源仓库保持只读；两个案例分别补了固定 SHA、结果、复现入口和解释边界。CFE/CRI 流程作为独立金融研究工程入口呈现。已对 14 份 Portfolio Markdown 文件检查相对链接和本地锚点（均解析）、运行 `git diff --check`，并逐项核对中文先、英文后的段落顺序。正式 CFE GUI 视频仍为 `NOT_RUN`，已在案例与运行记录中披露。
**Execution receipt (2026-12-04):** HNS/Boss source repositories remained read-only; each case now has its own pinned SHA, results, reproduction entry, and interpretation limits. CFE/CRI appears as a separate financial research-engineering workflow. Relative links and local anchors in 14 Portfolio Markdown files resolved, `git diff --check` passed, and Chinese-first/English-second paragraph ordering was reviewed. Formal CFE GUI video remains `NOT_RUN` and is disclosed in the case and run record.
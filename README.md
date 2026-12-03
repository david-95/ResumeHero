# ResumeHero
A great tool for person to write reume with AI assistant

## 2. 中文市场 Listing（zh-CN）

### 2.1 应用描述（Description）

```
ResumeHero 是一款本地优先的 AI 简历工作台：简历数据 100% 保存在你自己的电脑，AI 起草前自动脱敏，中英双语简历输出，9 套专业模板，内置 ATS 体检帮你通过机器筛选。

【隐私优先，数据不出门】
• 无账号、无云端：简历、素材、版本历史全部存储在本地数据库，不经过任何开发者服务器
• 脱敏保险库：调用 AI 前自动把真实姓名/电话/邮箱替换为化名并做泄漏扫描，AI 返回后在本机自动还原——AI 全程看不到你的真实身份
• API Key 加密存储：模型密钥经 Windows 凭据管理器 + AES-256-GCM 加密保存在本机
• 支持本地模型（Ollama）：AI 处理完全离线，零出网

【AI 起草，杜绝编造】
• 导入旧简历、工作总结、项目文档（PDF/DOCX/TXT/MD），AI 按目标岗位 JD 起草结构化简历
• 硬性约束：AI 只使用你提供的真实素材，无事实依据的字段一律留空，严禁编造经历与数字
• 岗位目标库：保存目标公司与 JD，生成时定向优化
• AI 迭代：对草稿提补充意见，AI 只改涉及部分，其余原样保留

【ATS 体检，通过机器筛选】
• 模拟 ATS（Workday/Taleo 等）解析视角，检测缺失字段、弱动词开头、关键词覆盖等 8 类问题
• 评分 + 逐条建议；弱动词问题可 AI 一键批量改写（原文/AI 建议对照，可编辑后应用）
• ATS 友好模板：黑白紧凑单栏，机器解析零干扰

【中英双语简历】
• 界面语言与简历输出语言独立设置，互不影响
• 简历语言驱动节标题、模板货架、导出字体、纸张规格（英文 Letter / 中文 A4）
• 英文模板含 Harvard 风格、高管衬线风；中文模板含标准表格+照片位

【9 套专业模板】
经典 / 现代 / 简约 / 时间轴 / 侧栏 / 高管 / ATS 友好 / 中文标准表格 / Harvard，按简历语言智能匹配货架

【完整导出】
• DOCX：Word 原生排版，可继续编辑
• PDF：文字可选中、机器可解析（非截图式 PDF），ATS 友好

【版本历史】
AI 生成与迭代自动存快照，误改误删一键回滚；删除简历前自动留快照

【免费 vs Pro】
免费：简历编辑、9 套模板、DOCX/PDF 导出、ATS 体检、脱敏保险库、素材库、版本历史、双语支持
Pro（一次性买断，无订阅）：AI 生成简历、AI 迭代修改、AI 智能修复

【模型服务自行配置】
支持 DeepSeek、智谱、Kimi、通义千问、OpenRouter、OpenAI、Anthropic 及本地 Ollama，国内模型一键预填接入。AI 功能按你自己的账号与用量计费给模型服务商，本应用不收订阅费、不加价。
```

### 2.2 功能亮点（Features，每条 ≤200 字符）

```
本地优先：无账号无云端，简历与素材加密存储在你的设备，数据 100% 不出门
AI 起草简历：导入旧简历与工作文档，按目标 JD 生成结构化简历，只用真实素材、严禁编造
脱敏保险库：AI 出站前自动替换姓名/电话/邮箱为化名并泄漏扫描，返回后本机自动还原
ATS 体检：模拟机器筛选，8 类问题检测 + 评分 + 逐条修复建议
AI 智能修复：弱动词批量改写为强动词，原文与 AI 建议对照，可编辑后一键应用
中英双语简历：输出语言独立于界面语言，节标题/模板/字体/纸张随语言联动
9 套专业模板：含 Harvard 风格、ATS 友好黑白版、中文标准表格+照片位
DOCX + PDF 导出：Word 原生排版；PDF 文字可选中，ATS 可解析
版本历史：AI 修改自动快照，误改误删一键回滚
岗位目标库：保存目标公司与 JD，AI 生成定向优化
国内模型一键接入：DeepSeek/智谱/Kimi/通义预填配置；支持 Ollama 本地模型完全离线
```

### 2.3 搜索关键词（Search terms，≤7 个，每个 ≤30 字符）

```
简历,简历模板,AI简历,求职,ATS,英文简历,简历生成器
```

### 2.4 截图说明文字（Caption，按截图顺序选用）

1. 工作台全景：`编辑、预览、ATS 体检一屏完成`
2. 模板切换：`9 套专业模板，按简历语言智能匹配`
3. AI 生成：`导入素材 + 目标 JD，AI 起草结构化简历，严禁编造`
4. ATS 体检：`模拟机器筛选，评分 + 逐条修复建议`
5. AI 修复：`弱动词一键批量改写，原文对照可编辑`
6. 脱敏保险库：`AI 出站前自动脱敏，AI 永远看不到你的真实身份`
7. 导出：`DOCX + PDF，文字可选中、ATS 可解析`
8. 双语：`界面与简历语言独立设置，中英输出无缝切换`

### 2.5 版本说明（Release Notes，v1.0.0.0）

```
首个正式版本：
• AI 简历生成 / 迭代修改 / 智能修复（Pro 一次性买断）
• ATS 体检：8 类问题检测、评分封顶、逐条建议
• 9 套模板：中文货架 6 套 + 英文货架 6 套（含 Harvard 风）
• 中英双语：界面与简历输出语言独立
• DOCX / PDF 导出：PDF 文字可选中、ATS 可解析
• 脱敏保险库：AI 出站自动脱敏 + 泄漏扫描 + 确定性还原
• 版本历史：AI 修改自动快照，一键回滚
```

---

## 3. 英文市场 Listing（en-US 等国际市场）

### 3.1 应用描述（Description）

```
ResumeHero is a local-first AI resume workspace: your resume data stays 100% on your own PC, AI drafting runs through an automatic privacy vault, bilingual (English/Chinese) output with 9 professional templates, and a built-in ATS check that helps you pass machine screening.

PRIVACY FIRST — YOUR DATA NEVER LEAVES YOUR PC
• No account, no cloud: resumes, source materials, and version history are stored in a local database on your device — no developer server involved
• Privacy Vault: before any AI call, your real name/phone/email are automatically replaced with aliases and scanned for leaks; results are restored locally when AI responds — the AI never sees your real identity
• Encrypted API keys: model keys are stored on your device with Windows Credential Manager (DPAPI) + AES-256-GCM
• Local models supported (Ollama): fully offline AI processing, zero network egress

AI DRAFTING — NO FABRICATION
• Import your old resumes, work summaries, and project docs (PDF/DOCX/TXT/MD); AI drafts a structured resume tailored to the target job description
• Hard constraint: AI uses only facts from your materials — fields without evidence stay empty, no invented experience or numbers
• Job target library: save companies and JDs for targeted drafting
• AI iteration: give feedback on any draft; AI changes only what you mention, everything else stays untouched

ATS CHECK — PASS MACHINE SCREENING
• Simulates how ATS platforms (Workday, Taleo, etc.) parse your resume; detects 8 issue categories: missing fields, weak-verb bullets, keyword coverage, and more
• Score + per-item advice; weak verbs can be rewritten in bulk by AI (original vs. suggestion side-by-side, editable before applying)
• ATS-friendly template: clean black-and-white single column, zero parsing interference

BILINGUAL RESUMES
• UI language and resume output language are set independently
• Resume language drives section titles, template shelf, export fonts, and paper size (Letter for English, A4 for Chinese)
• English templates include Harvard style and executive serif; Chinese templates include a standard table layout with photo placeholder

9 PROFESSIONAL TEMPLATES
Classic / Modern / Minimal / Timeline / Sidebar / Executive / ATS-friendly / Chinese standard table / Harvard — matched to your resume language automatically

FULL EXPORT
• DOCX: native Word layout, fully editable
• PDF: selectable, machine-parseable text (not a screenshot), ATS-friendly

VERSION HISTORY
AI drafts and iterations are auto-snapshotted; roll back anytime. Snapshots are kept before deletions too.

FREE VS PRO
Free: editing, all 9 templates, DOCX/PDF export, ATS check, privacy vault, materials library, version history, bilingual support
Pro (one-time purchase, no subscription): AI resume drafting, AI iteration, AI smart fix

BRING YOUR OWN MODEL
Works with DeepSeek, Zhipu, Kimi, Qwen, OpenRouter, OpenAI, Anthropic, and local Ollama. AI features bill to your own model account at the provider's rates — no subscription, no markup from us.
```

### 3.2 功能亮点（Features）

```
Local-first: no account, no cloud — resumes and materials are encrypted on your device
AI resume drafting: import old resumes and work docs, tailor to the target JD, facts only — no fabrication
Privacy Vault: real name/phone/email auto-replaced with aliases before AI calls, restored locally after
ATS check: simulates machine screening, 8 issue categories, score + per-item advice
AI smart fix: rewrite weak verbs in bulk, original vs. suggestion side-by-side, editable before applying
Bilingual resumes: output language independent of UI language — titles, templates, fonts, paper size follow
9 professional templates: Harvard style, ATS-friendly black & white, Chinese standard table with photo
DOCX + PDF export: native Word layout; PDF with selectable, ATS-parseable text
Version history: AI edits auto-snapshotted, roll back anytime
Job target library: save companies and JDs for targeted AI drafting
Bring your own model: DeepSeek/Zhipu/Kimi/Qwen presets, or fully offline with Ollama
```

### 3.3 搜索关键词（Search terms，≤7 个）

```
resume builder,CV maker,ATS resume,resume templates,AI resume,job application
```


### 3.5 版本说明（Release Notes，v1.0.0.0）

```
First stable release:
• AI resume drafting / iteration / smart fix (Pro, one-time purchase)
• ATS check: 8 issue categories, capped scoring, per-item advice
• 9 templates: 6 Chinese-market + 6 international (incl. Harvard style)
• Bilingual: UI language and resume output language, independent
• DOCX / PDF export: selectable, ATS-parseable PDF text
• Privacy Vault: auto-sanitize + leak scan + deterministic restore for AI calls
• Version history: auto-snapshots with one-click rollback
```

---

## 4. Pro Add-on 

### 4.1 zh-CN

**显示名**：`ResumeHero Pro`

**描述**：
```
解锁 ResumeHero 全部 AI 能力：AI 简历生成（按素材与目标 JD 起草）、AI 迭代修改（补充意见增量改稿）、AI 智能修复（ATS 弱动词批量改写）。

一次性买断，永久可用，无订阅、无按月扣费。买断后绑定你的微软账户，换机重装均可恢复。

免费版仍包含：简历编辑、9 套模板、DOCX/PDF 导出、ATS 体检、脱敏保险库、素材库、版本历史。
```

### 4.2 en-US

**显示名**：`ResumeHero Pro`

**描述**：
```
Unlock all AI capabilities in ResumeHero: AI resume drafting (tailored to your materials and target JD), AI iteration (incremental edits from your feedback), and AI smart fix (bulk weak-verb rewriting for ATS).

One-time purchase — yours forever. No subscription, no recurring charges. Licensed to your Microsoft account and restored automatically after reinstall or device change.

The free edition still includes: resume editing, all 9 templates, DOCX/PDF export, ATS check, privacy vault, materials library, and version history.
```

---


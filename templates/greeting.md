# Greeting generation rules

Generate one greeting per JD from resume facts + JD keywords. Never invent experience.

## Inputs

1. `profile.md` + master resume (`resume_path` / `resume_doc_path`)
2. Current JD requirements
3. Optional style overrides in `profile.md` — `Greeting style`

## Algorithm

1. **Extract resume anchors** (facts only):
   - **项目/场景** — one concrete project, product line, or business context from resume (not generic domain fluff)
   - **角色** — title or role on that project (e.g. 负责人 / 核心开发 / 运营)
   - **具体工作** — 1–2 verbs + scope actually done (from bullets), aligned to JD tasks
   - **价值/结果** — strongest quantified or qualitative outcome for that project (numbers only if on resume)
   - **岗位** — JD title (short, as posted)
   - **帮你做的1-2件事** — map resume proof to JD pain points (what you would do for them); no new skills
   - (Legacy fallback only) years in domain, skill1/skill2, one_proof for short skeleton
2. **Pick angle** (one only):
   - project-scenario match (default for Chinese Boss Final)
   - skill match (legacy)
   - industry match (if same vertical)
3. **Write 1 greeting** using **preferred Final** below + optional **short variant** (A/B).
4. If `profile.portfolio` exists, **always append** invite + URL, e.g.:
   ```text
   以下是我的作品集，欢迎查阅：
   {url}
   ```
   Prefer `profile.portfolio_invite_zh` / `portfolio_invite_en` if set. Never only write bare `作品集：`.
5. Save into the unified packet `.txt` (section 二), not a separate md.

### Field extraction (resume + JD)

| Slot | Source | Rules |
|------|--------|--------|
| 项目/场景 | Latest or most JD-relevant resume entry | Named product, campaign, system, or business line; omit if resume has no specific scene → use legacy Final |
| 角色 | Same entry title or bullet lead | Must match resume wording; do not upgrade title |
| 具体工作 | Bullets under that entry | Compress to one clause; verbs from resume |
| 价值/结果 | Same entry metrics or outcome | One proof; no invented numbers |
| 岗位 | JD `role` / 岗位名称 | Use posting title |
| 帮你做的1-2件事 | JD requirements ∩ resume evidence | Two short phrases max, e.g. 「内容策划与数据复盘」「活动落地与转化优化」 |

**Length (Chinese body, before portfolio block):** aim **80–180** characters; **hard max ~220**. Trim 具体工作 or 帮你做的 if over limit; never drop 岗位 or 价值/结果 when both are factual.

## Hard limits

| Constraint | Value |
|------------|--------|
| Chinese body length | 80–180 characters suggested; **hard max ~220**; **exclude** portfolio invite + URL lines |
| English body length | 25–45 words (hard max 50); **exclude** portfolio URL line |
| Sentences | 1–2 only in body (project-scenario format is typically one long sentence) |
| Tone | professional, direct, no flattery |
| Metrics | only if on resume |
| Portfolio | required when profile has `portfolio` |

## Structure (Chinese, Boss) — preferred Final

Primary template (use unless profile forces legacy):

```text
在{项目/场景}中我担任{角色}，负责{具体工作}，帮前司{价值/结果}。看到贵司{岗位}岗，我能把这段经验用在{帮你做的1-2件事}上。
以下是我的作品集，欢迎查阅：
{portfolio}
```

**Filled example (fictional 示例科技 — do not copy as user facts):**

```text
在示例科技「星云」SaaS 增长项目中我担任新媒体运营，负责公众号/短视频内容策划与发布节奏，帮前司把注册转化提升约18%。看到贵司内容运营岗，我能把这段经验用在选题策划与转化复盘上。
以下是我的作品集，欢迎查阅：
https://example.com/portfolio
```

Legacy Final skeleton (fallback when resume lacks a clear 项目/场景, or `profile.md` sets `greeting_format: legacy`):

```text
您好，本人约{years}年{domain}经验，擅长{skill1}/{skill2}，做过{one_proof}。看到贵司{role}岗。{extra}。期待沟通。
以下是我的作品集，欢迎查阅：
{portfolio}
```

Older short skeleton (only if profile explicitly forces minimal length):

```text
您好，申请「{role}」。我{years}年{domain}经验，擅长{skill1}/{skill2}，{one_proof}。方便聊聊吗？
```

`价值/结果` / `one_proof` examples (must be true):

- 做过{系统/业务}，QPS/用户数/降本等有数字则带数字
- 主导过{项目类型}
- 覆盖与 JD 的核心栈：`React/Node` 等

## Structure (English)

```text
Hi — applying for {role}. {years} yrs in {domain}, strong in {skill1}/{skill2}; {one_proof}. Happy to chat.
```

## Anti-patterns (do not)

- Wall of text / paste full resume
- 「非常期待加入贵司」「百忙之中」等套话堆砌
- Fake metrics or titles not on resume
- Listing 5+ skills
- Asking salary in the first message
- Inventing 项目/场景 or 价值/结果 not supported by resume

## Output format (`greeting.md`)

```markdown
# Greeting — {company} / {role}

## Final (use this)
{text}

## Variant B (backup)
{text}

## Evidence used
- …
- …

## Why this angle
One sentence.
```
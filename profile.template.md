# Job application profile

Copy this file to `profile.md` in the same folder and fill it in.
The agent reads `profile.md` only—never invent missing facts.
**Do not commit `profile.md` to git** (see `.gitignore`).

## Identity

- name:
- name_en: (optional)
- phone:
- email:
- city:
- wechat: (optional)

## Links

- resume_path: (absolute path to master resume, e.g. `C:/Users/you/Documents/resume.pdf`)
- resume_doc_path: (optional editable `.docx` / `.md`)
- portfolio:
- github:
- linkedin:

## Target

- roles: (e.g. 新媒体运营, 内容运营)
- level: (应届 / 1-3年 / 3-5年 / 高级)
- cities: (e.g. 深圳, 远程)
- salary_min:
- salary_max:
- job_types: (全职 / 实习 / 兼职)
- min_match_score: 60
- max_apps_per_day: 10

## Preferences

- must_have: (e.g. 双休)
- avoid: (e.g. 纯外包)
- languages: (中文, English)
- work_auth: (e.g. 中国大陆公民)

## Experience summary

For each role, list only true facts:

### Company — Title (YYYY-MM ~ YYYY-MM)

- stack:
- bullets:
  - …
  - …

## Education

- school — degree — major — years

## Skills

- strong: …
- familiar: …
- tools: …

## Default form answers

- expected_salary:
- available_from:
- notice_period:
- willing_to_relocate: yes/no
- highest_education:
- years_of_experience:

## Greeting style

Controls auto-generated 打招呼语 (resume + JD).

- language: auto
- max_chars_zh: 180  # 项目/场景 Final 建议 160–200；硬上限见 templates/greeting.md (~220)
- max_words_en: 45
- tone: professional
- must_include: 作品集邀请语+链接
- must_avoid: 期望薪资
- prefer_metric: yes
- always_ask_user_before_send: yes
- append_portfolio_link: yes
- portfolio_invite_zh: 以下是我的作品集，欢迎查阅：
- portfolio_invite_en: Here is my portfolio — welcome to take a look:
- greeting_format: project-scenario  # project-scenario (default) | legacy

### Final 格式（推荐 — 项目/场景向）

Boss 中文首条默认使用下方结构（字段提取规则见 `templates/greeting.md`）。正文建议 **80–180 字**（不含作品集两行），硬上限约 **220 字**。

```text
在{项目/场景}中我担任{角色}，负责{具体工作}，帮前司{价值/结果}。看到贵司{岗位}岗，我能把这段经验用在{帮你做的1-2件事}上。
以下是我的作品集，欢迎查阅：
{portfolio}
```

**Legacy 备选**（简历无明确项目/场景，或 `greeting_format: legacy`）：

```text
您好，本人约{years}年{domain}经验，擅长{skill1}/{skill2}，做过{one_proof}。看到贵司{role}岗。{extra}。期待沟通。
以下是我的作品集，欢迎查阅：
{portfolio}
```

- zh: （按上方 Final 格式填写；事实仅来自简历+JD）
- en: Hi — {years} yrs in {domain}, strong in {skill1}/{skill2}; {one_proof}. Saw your {role} opening. {extra}. Happy to chat.\nHere is my portfolio — welcome to take a look:\n{portfolio}
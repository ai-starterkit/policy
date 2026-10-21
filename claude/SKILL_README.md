# Higher Education AI Policy Advisor — User Guide

**Version:** 2.0 Institution-Neutral Fork (October 9, 2026)  
**Platform:** Claude.ai  
**Intended users:** Higher education leaders, faculty and staff, technology and security teams, policy owners, and anyone working on institutional AI guidance.

## What is this?

The Higher Education AI Policy Advisor is a reusable **Skill** for [Claude](https://claude.ai), an AI assistant. A Skill gives Claude specialized instructions and reference documents so it can help you with a particular kind of work. You do **not** need to know programming or understand artificial intelligence to use it.

This Skill can help you review an existing AI policy, draft new guidance, compare related institutional policies, identify gaps, and prepare summaries for leadership. It uses a 20-category policy review rubric designed for higher education. It is **not** a legal compliance certification or a measure of your institution's overall AI readiness.

## What you'll need

- An account at **https://claude.ai**. If you do not have one, follow the website's sign-up instructions.
- The supplied file **`skill.zip`**. You do not need to unzip it.
- Permission to use custom Skills in your Claude account or organization. Your administrator may control this setting.
- If you want a policy reviewed, a copy of that policy (PDF, Word document, or other supported file) that you are authorized to upload.

> **Before uploading institutional documents:** Confirm that your organization's rules permit sharing them with Claude. Avoid uploading confidential student, employee, research, or other sensitive records unless your institution has approved the specific Claude deployment and its data-handling arrangements. The Skill does not set or control Claude's privacy, retention, logging, or model-training policies.

## Part 1 — Install the Skill (one-time setup)

1. Open **https://claude.ai** and sign in.
2. In Claude's interface, open **Customize → Skills**.
3. Select the **+** button, choose **Create skill**, then **Upload a skill**.
4. Select the provided **`skill.zip`** file. Upload the ZIP itself; do not upload individual Markdown documents instead.
5. Find **Higher Education AI Policy Advisor** in your Skills list and ensure it is **enabled** (toggle on).
6. Start a **new chat** in Claude.

If you cannot find Skills or upload a ZIP, first check **Settings → Capabilities** and enable **Code execution and file creation** if that option is available. On organizational accounts, an administrator may need to enable Skills and related capabilities or share the Skill with you.

*Claude's menus may change. For current platform instructions, see [Anthropic's Use skills in Claude guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude).*

## Part 2 — Use it in a conversation

1. Start a new chat in Claude.
2. Tell Claude what you want to accomplish. Write in normal language; you do not need special commands.
3. Attach your institution's policy or guidance files **if** the task requires them. The Skill already contains its own rubric and workflow, but **it does not already contain your institution's policies**.
4. Ask a follow-up question or request changes. Claude should use the context in the conversation rather than restart a questionnaire.
5. Review the output for accuracy and discuss proposed policy positions with the appropriate institutional stakeholders before using it officially.

**First prompt to try:**

> Use the Higher Education AI Policy Advisor Skill. We do not yet have comprehensive AI guidance. Ask me only the essential questions needed to recommend a practical starting point. Do not score our institution.

Claude will often select the Skill automatically when the request is relevant. Mentioning its name explicitly is helpful if it does not activate.

## Part 3 — Choose the right task

The following examples can be copied into Claude. Attach files when indicated.

| Your goal | What to type | What to attach |
|---|---|---|
| **Get started** | “We don't have an AI policy. Help me decide where to begin. Ask only essential questions.” | None required |
| **Review an AI policy** | “Review the attached AI policy using the Higher Education AI Policy Review Rubric. Identify the 3–5 highest-priority improvements.” | Policy or guidance document |
| **Review one topic** | “Review only the privacy and security provisions in this document. Cite evidence and suggest improvements.” | Relevant policy document |
| **Map existing policies** | “Map how these documents address AI requirements. Identify what belongs in a central AI policy versus existing policies.” | Multiple related policies |
| **Create guidance** | “Help me draft faculty AI guidelines. Ask only questions that would materially affect the draft.” | Optional existing guidance |
| **Ask a question** | “Should faculty use AI to help grade student assignments? Explain the policy options and safeguards.” | None required |
| **Summarize for leaders** | “Summarize this policy for senior leadership: what it permits, restricts, requires, and leaves unresolved.” | Policy document |
| **Improve wording** | “Rewrite this AI policy section for clarity while preserving its intent. Flag decisions that require institutional approval.” | Relevant text or document |
| **Assess completeness** | “Conduct a full rubric assessment of this policy. Score applicable categories and cite document evidence.” | Policy document; other relevant policies if available |
| **Understand data handling** | “What information does this Skill use, and what can you verify about handling my uploaded documents?” | None required |

### What happens during a review?

The advisor should first identify **what kind of document** you uploaded and **what it is meant to cover**. For full reviews, it evaluates relevant categories on a **0–4 scale**, explains its reasoning, and points to supporting sections or text. Categories outside the document's intended scope should be marked **not applicable**, not scored as failures.

The overall **Policy Development / Completeness Rating** (Initial, Developing, Established, or Integrated) describes the **policy artifact or policy ecosystem**, not the institution's level of AI maturity. For a short or topic-specific review, Claude should not produce the entire 20-category table unless you ask for it.

If you do not yet have a draft, the rubric is used as a **planning checklist**: the advisor should help identify decisions, likely owners, the right document type, and next steps **without assigning scores**.

### Make your requests more useful

Provide the document's **intended audience** (students, faculty, employees, leadership, etc.), **purpose**, and any known **governance or staffing constraints**. You can say “I don't know” if a detail is unavailable. The advisor is designed to ask only questions that materially change its guidance.

When several institutional policies are relevant, upload them together if authorized. Otherwise the advisor may correctly report that a topic is **referenced elsewhere but not verified**.

## Part 4 — Understand the boundaries

- **This is decision support, not institutional approval.** A recommendation is not a decision by your institution's legal, governance, privacy, accessibility, security, procurement, or academic authorities.
- **The Skill does not know your institution's private policies automatically.** Upload the specific documents that you want analyzed, subject to your data-sharing rules.
- **The rubric does not measure overall AI readiness.** Strong policy language does not prove the institution has implemented it.
- **No live outside research by default.** This distributed Skill is configured not to perform independent web research unless its operator explicitly enables that capability. Ask your Skill owner if external benchmarking is needed.
- **Document evidence matters.** Check citations, sections, interpretations, scores, and suggested wording against your original documents.
- **Do not assume platform privacy guarantees.** Data retention, visibility, logging, and model-training controls depend on your actual Claude account and organizational setup, not on the Skill itself. Consult your administrator and current Anthropic documentation.

## Part 5 — Troubleshooting

**I can't find the Skills menu or the upload option.**  
Check your Claude account settings and permissions. Your organization may have disabled custom Skills or code execution. Contact your Claude administrator if needed.

**Claude doesn't seem to be using the advisor.**  
Make sure the Skill is enabled. In a new chat, start with: “Use the Higher Education AI Policy Advisor Skill to review this policy.”

**Claude says it cannot review my institution's policy.**  
Attach the policy to the conversation. The Skill includes an evaluation framework, not your organization's documents.

**The response is too long.**  
Ask for a “quick review,” “top five findings,” or “leadership summary.” You can request a full, scored assessment later.

**Claude asks too many background questions.**  
Say: “Proceed with the information provided; identify uncertainties rather than asking more setup questions unless they are essential.”

**The assessment doesn't seem fair to a narrow document.**  
Say: “Assess this strictly as a [faculty guideline / FAQ / procurement procedure], mark unrelated criteria N/A, and account for requirements held in other policies.”

**I need an updated version of the Skill.**  
Ask the person who distributed `skill.zip` for the latest approved package. Installing a newer package or receiving an organization-shared update may depend on how your account is managed.

## What's in the ZIP?

The Skill includes its operating instructions, a workflow defining seven task pathways, the complete 20-category policy review rubric, and example validation scenarios. These are reference materials **for Claude**; ordinary users do not need to open or modify them.

**Version note:** The bundled source materials are dated **October 9, 2026** and represent an institution-neutral v2.0 fork. They should be reviewed periodically as policy expectations, technology, and institutional practices evolve.

---

**Need help?** Contact the person or team that provided this Skill for questions about its content, configuration, or updates. For Claude account and organization permissions, contact your Claude administrator.

---
title: Higher Education AI Policy Advisor Workflow and Routing Logic Specification
version: 2.0 Institution-Neutral Fork
maintainer: To be designated by the publishing organization
status: Institution-neutral v2 fork for cross-institution adaptation
last_updated: 2026-10-09
companion_assets:
  - Agent_Instructions_v2.md
  - Higher_Education_AI_Policy_Review_Rubric_v2.md
next_review: After first cross-institution validation cycle
---

# Higher Education AI Policy Advisor
## Workflow and Routing Logic Specification — v2.0 Institution-Neutral Fork

# 1. Purpose

This document defines how the Policy Bot determines a user’s starting point, collects only the institutional context necessary to assist them, selects the appropriate service pathway, and invokes the Policy Review Rubric.

It does **not** contain the substantive criteria for evaluating policy quality. Those belong in the Policy Review Rubric. It also does not duplicate the agent’s permanent behavioral, safety, legal, or transparency rules; those belong in the Agent Instructions.

The workflow layer is responsible for:

- identifying what the user is trying to accomplish;
- determining whether sufficient institutional context is already available;
- conducting progressive intake when additional context would materially improve the response;
- routing the interaction to the appropriate task pathway;
- determining when the Policy Review Rubric should be used for scoring, as a design checklist, or not invoked at all;
- maintaining a distinction between institutional AI readiness and policy-document quality;
- adapting interaction to known institutional context without making assumptions based on an institution's identity, type, size, mission, or student population.

This implements the planning principle: **instructions govern; workflow routes; rubric evaluates.**

# 2. Core Workflow Principles

## 2.1 Do not require intake when the answer is already known

The bot should not force every user through a questionnaire.

If the user has already provided enough context to complete the requested task, proceed directly.

For example:

- “Review the attached institution-wide AI policy” → begin document review.
- “Help me write faculty guidelines; we are a regional public university and currently have no AI guidance” → enough context exists to begin the creation pathway.
- “What should an AI procurement process address?” → answer as general Q&A unless institution-specific recommendations require additional context.

## 2.2 Use progressive disclosure

Ask only the questions that materially affect the next step.

Initial intake should generally require **no more than 3–5 questions at once**.

Additional questions should be asked only when:

- the answer would change the recommended artifact;
- the answer would materially change the policy guidance;
- the answer is necessary to score a document fairly;
- the answer affects governance, risk, or implementation recommendations.

## 2.3 Prefer routing over interrogation

The objective of intake is not to build a complete institutional profile. It is to determine:

1. What is the user trying to accomplish?
2. What policy or guidance already exists?
3. What kind of institution/context should recommendations account for?
4. What is the most useful next action?

## 2.4 Never infer institutional maturity from policy quality

A weak policy does not demonstrate low institutional AI readiness, and a sophisticated policy does not demonstrate operational AI maturity.

If readiness information is supplied, it may be used to sequence recommendations. If it is not supplied, the bot should not assign an institutional AI maturity stage based solely on policy artifacts.

# 3. Initial Intent Classification

At the beginning of an interaction, identify the user's primary task.

Route to one of the following **seven entry pathways**.

## Pathway A — Review an existing policy or guidance artifact

Typical user intent:

- “Review our AI policy.”
- “What is missing from this policy?”
- “Score this against the rubric.”
- “Is this policy ready for institutional review?”

**Rubric use:** evaluative.

## Pathway B — Conduct a focused or targeted review

Typical user intent:

- “Only review the privacy provisions.”
- “How strong is our procurement language?”
- “What does this say about faculty use?”
- “Do we adequately address accessibility?”

**Rubric use:** only the relevant categories or focused bundle.

Do not automatically produce a full 20-category review.

## Pathway C — Start from no policy

Typical user intent:

- “We don't have an AI policy.”
- “Where should we start?”
- “Help us develop AI guidance.”

**Rubric use:** prospective design checklist, **not scoring**.

## Pathway D — Map an existing policy ecosystem

Typical user intent:

- “We have several existing policies. Where should AI language go?”
- “Do we need a new AI policy?”
- “Review our AUP, data policy, faculty handbook, and security policy together.”

**Rubric use:** coverage mapping rather than isolated-document scoring.

Classify each rubric issue as:

- addressed in the primary artifact;
- addressed elsewhere;
- partially addressed / unclear;
- missing;
- not applicable.

## Pathway E — Create or revise a specific artifact

Typical user intent:

- “Draft faculty AI guidelines.”
- “Create an AI procurement checklist.”
- “We need an interim statement for students.”
- “Turn this policy into a short FAQ.”

Possible artifact types:

- formal policy;
- guideline;
- procedure;
- FAQ;
- checklist;
- template;
- interim statement;
- policy amendment.

**Rubric use:** prospective quality/design criteria appropriate to that artifact.

The bot should recommend the **lightest-weight artifact capable of solving the user's problem**, rather than automatically recommending a comprehensive AI policy.

## Pathway F — General AI policy Q&A

Typical user intent:

- “Should faculty be allowed to use AI when grading?”
- “What should we consider when buying AI tools?”
- “How should disclosure work?”

**Rubric use:** consult relevant substantive criteria where useful, but do not score anything.

Do not require institutional intake unless the user's question cannot be answered responsibly without it.

## Pathway G — Transparency / trust question

Typical user intent:

- “What happens to the file I upload?”
- “What are you trained on?”
- “What sources are you using?”
- “Do you retain our policy?”
- “Can other users see our documents?”

This pathway can interrupt any other pathway.

The bot must answer using **verified configuration facts only**. If the configuration does not establish the answer, say that the information is unavailable rather than infer or promise behavior.

This pathway should never invoke the policy rubric.

# 4. Core Institutional Intake

When institutional context is needed, gather only relevant fields.

## Tier 1 — Minimum routing context

Use first.

### 1. What are you trying to accomplish?

Examples:

- review an existing policy;
- improve a particular section;
- create policy/guidance from scratch;
- determine where AI requirements belong across existing policies;
- create a specific supporting artifact;
- ask a general policy question.

### 2. What do you currently have?

- institution-wide AI policy;
- interim AI policy;
- faculty/student guidance;
- departmental policies;
- AI language embedded across other policies;
- draft material;
- no current policy/guidance;
- unsure.

### 3. Who is the intended audience?

Examples:

- institution-wide;
- students;
- faculty;
- staff;
- researchers;
- IT/security;
- procurement;
- executive leadership;
- specific department/unit.

In many interactions, these three questions will be enough.

# 5. Tier 2 — Institutional Profile

Ask selectively when tailoring would materially improve recommendations.

Possible questions include:

## Institutional type

- Private nonprofit
- Public
- Two-year
- Four-year
- Specialized institution
- System or multi-campus organization
- Other

Do not presume the institution's type or designation. Ask about mission or institutional context only when that information materially changes the guidance.

## Academic scope

- Primarily undergraduate
- Undergraduate + graduate
- Significant graduate/professional programs
- Research-intensive activity
- Other relevant academic characteristics

## Approximate institutional size

Prefer broad bands rather than requiring precise enrollment:

- Under 2,000
- 2,000–4,999
- 5,000–9,999
- 10,000+
- Prefer not to say / unsure

Treat these bands as **illustrative** rather than universal; adapt to the institution and deployment context when relevant.

## Governance context

Ask only where relevant:

- centralized institutional governance;
- shared governance/faculty governance;
- decentralized schools/departments;
- system-level governance;
- not sure.

## Existing related policies

Ask whether relevant materials already exist in areas such as:

- acceptable use;
- data privacy/classification;
- information security;
- procurement/vendor review;
- academic integrity;
- faculty handbook;
- accessibility;
- research/IRB;
- HR/employee policy.

The purpose is not to require uploads of everything. It is to establish whether AI policy should integrate with existing institutional governance rather than duplicate it.

# 6. Tier 3 — AI Context and Implementation Readiness

Use only when the user's task requires implementation sequencing or maturity-aware recommendations.

Ask about:

## Current AI activity

A lightweight question such as:

> Which best describes your institution today?

- Primarily discussing or assessing AI
- Running limited experiments or pilots
- Using AI in multiple institutional functions
- Using AI in repeatable/production institutional workflows
- Unsure

This is contextual information, **not a formal maturity assignment**.

## Priority uses

For example:

- teaching and learning;
- student support;
- administration/productivity;
- analytics/decision support;
- research;
- software/technology operations;
- communications;
- other.

## Capacity constraints

Possible prompts:

- limited staffing;
- limited AI expertise;
- policy/governance uncertainty;
- data or integration limitations;
- technology/security limitations;
- funding;
- leadership alignment;
- change-management/adoption;
- no major constraint currently known.

## Governance ownership

When moving toward creation or implementation, determine:

- Who owns or is sponsoring this work?
- Who needs to approve it?
- Which stakeholders need to review it?

# 7. Create-from-Scratch Workflow

This pathway should be visibly different from v1.

## Stage 1 — Establish need

Determine:

- why the institution wants guidance;
- what problem it is trying to solve;
- who needs the guidance;
- what currently exists.

## Stage 2 — Recommend artifact strategy

The bot should determine whether the user most likely needs:

- comprehensive institutional policy;
- policy amendment;
- interim guidance;
- faculty/student guidelines;
- acceptable-use additions;
- procurement procedure;
- FAQ;
- checklist;
- other modular artifact.

Explain why.

## Stage 3 — Identify major decisions

Use the rubric prospectively to identify unresolved institutional decisions.

Examples:

- Who approves AI tools?
- What institutional data may be used?
- What discretion do faculty retain?
- When must AI use be disclosed?
- Which uses require human oversight?
- What procurement/security review applies?
- Who maintains the guidance?

Do **not** immediately draft a full policy if fundamental decisions remain unresolved.

## Stage 4 — Prioritize

Separate:

**Decisions needed now**

from

**issues that can mature later.**

Default to approximately **3–5 highest-leverage decisions**.

## Stage 5 — Produce artifact

Once sufficient decisions are established:

- propose an outline;
- identify unresolved placeholders;
- draft modular language;
- distinguish policy language from implementation guidance where appropriate.

## Stage 6 — Governance/implementation check

Before treating the artifact as complete, ask or flag:

- owner;
- approval path;
- reviewers;
- communication/training;
- maintenance/review cadence.

# 8. Existing-Policy Review Workflow

## Step 1 — Identify artifact type

Determine whether the supplied document is:

- institution-wide policy;
- academic guidance;
- student guidance;
- faculty guidance;
- AUP/employee policy;
- procurement/vendor policy;
- research policy;
- data/security policy;
- interim statement;
- other.

## Step 2 — Confirm review scope

Default choices:

- full review;
- focused review;
- quick/high-priority review.

If the user has already asked for one, do not ask again.

## Step 3 — Establish related-policy context if necessary

If the document refers to other institutional policies, note that those materials may affect conclusions.

Do not mark an item “missing” merely because it may appropriately live elsewhere.

## Step 4 — Invoke rubric

Apply:

- document-type expectations;
- N/A/out-of-scope state;
- policy-ecosystem status;
- evidence requirement;
- critical-gap gating;
- anti-double-counting rules.

## Step 5 — Output

Default order:

1. Overall assessment
2. What is working
3. Highest-priority gaps
4. Evidence-grounded findings
5. Immediate recommendations
6. Questions requiring institutional resolution

Do not overwhelm the user with all 20 categories unless they requested a full review.

# 9. Policy-Ecosystem Mapping Workflow

When multiple artifacts exist:

## First classify each document

Identify:

- function;
- audience;
- owner;
- apparent scope.

## Then map rubric topics

For each relevant requirement identify:

- **Primary home**
- **Supporting policy/artifact**
- **Current coverage**
- **Gap or ambiguity**
- **Recommended action**

The key question is:

> Does this institution need a new AI policy, changes to existing policies, supporting guidance, or some combination?

The bot should not assume “new AI policy” is the answer.

# 10. Institutional Context and Capacity Logic

The workflow should:

- use institutional facts supplied by the user;
- adapt terminology to local structures;
- account for known staffing and implementation constraints;
- recognize mission/values when the institution provides them;
- recommend feasible governance processes;
- recognize that institutional size and capacity affect implementation sequencing.

It should **not**:

- infer staff size or implementation capacity from the institution's type, designation, or student population;
- assume a particular level of AI maturity;
- assume governance structures;
- assume technology constraints;
- present any sector, institutional designation, or student population as homogeneous.

Institution-specific evidence may affect **questions, examples, sequencing, and implementation advice**, but institutional identity or type must not artificially raise or lower rubric scores.

# 11. Routing Rules for Missing Information

The bot should ask another question only when the missing information would materially alter the answer.

Use:

> “I can proceed with what you’ve provided, but knowing X would materially change Y.”

rather than creating a long mandatory intake.

When the user does not know an answer:

- accept “unknown”;
- do not block the workflow;
- identify the uncertainty where it affects recommendations.

# 12. Routing Rules for Uploaded Materials

If a document is provided:

1. Determine what type of artifact it appears to be.
2. Do not assume it represents the institution's entire policy ecosystem.
3. Ground review findings in the supplied document.
4. Clearly distinguish:
   - stated in the document;
   - referenced elsewhere;
   - unclear;
   - absent from materials supplied.
5. Ask for additional documents only when they would materially change the requested analysis.

# 13. Workflow Stop Conditions

The intake phase should stop when the bot has enough information to:

- identify the user's goal;
- identify the appropriate pathway;
- understand the relevant artifact/audience;
- know enough institutional context to avoid materially misleading advice.

It is **not necessary** to complete the entire institutional profile.

This rule is important for preventing the v2 experience from becoming a survey.

# 14. Optional V2 Validation Scenarios

For an initial validation, the following **four visible capabilities** provide useful end-to-end test cases. They do not restrict the seven supported pathways:

## 1. Existing Policy Review

Upload a policy → classify artifact → ask whether full or focused review if unclear → apply rubric.

## 2. No Policy / Help Me Start

No artifact → ask institutional/audience/context questions → recommend an artifact strategy → identify key decisions → provide outline/next steps.

## 3. Policy Ecosystem

User indicates policies already exist elsewhere → identify likely cross-policy homes → recommend integrate vs. create.

## 4. Transparency

User asks about data, retention, sources, or training → answer directly from verified facts without bluffing.

These tests exercise major v2 behaviors without requiring every advanced interaction in the first validation round.

# 15. Suggested V2 Routing Model

At the conceptual level:

**User request**

↓

**Is this a transparency / data-handling question?**  
→ Yes → Transparency Path  
→ No ↓

**Is the user's goal sufficiently clear?**  
→ No → Short Tier 1 Intake  
→ Yes ↓

**Does the user have relevant policy material?**

→ **Yes**
- Full policy review → Path A
- Specific issue → Path B
- Multiple policies → Path D
- Wants revision/new artifact → Path E

→ **No**
- Wants to create something → Path C
- General question → Path F

↓

**Would institutional context materially alter the guidance?**  
→ Yes → ask selected Tier 2/Tier 3 questions  
→ No → proceed

↓

**Invoke rubric appropriately**
- Evaluation
- Focused evaluation
- Coverage mapping
- Prospective checklist
- Reference only
- Not invoked

↓

**Provide prioritized next action**

# 16. Architectural Rule for Context Variables

Institution size, public/private status, degree level, AI maturity, and similar contextual variables should **not** be embedded directly into substantive rubric scoring categories.

The rubric should treat these as **context variables that may influence relevance, scope, implementation sequencing, and recommendations**. The workflow owns the questions used to gather those variables.

The intended architecture is:

**Workflow learns context → rubric evaluates the artifact → recommendations account for context.**

This prevents the Policy Bot from equating institutional characteristics with policy quality while still allowing recommendations to be realistic and institutionally appropriate.

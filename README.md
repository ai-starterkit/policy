# Higher Education AI Policy Advisor — Institution-Neutral v2 Fork

A Markdown-based set of **reusable higher education AI policy-advisory resources** for colleges, universities, systems, and other higher education organizations, including broad-access institutions.

This package generalizes an institution-specific v2.0 implementation for repository distribution. It is **not** a preconfigured live agent, a validated institutional AI maturity instrument, or a statement of legal compliance.

## Contents

| File | Primary responsibility |
| --- | --- |
| [`Agent_Instructions_v2.md`](Agent_Instructions_v2.md) | Durable agent behavior, grounding, transparency, limitations, response structure, and safeguards |
| [`Workflow_and_Routing_Logic_v2.md`](Workflow_and_Routing_Logic_v2.md) | Task classification, seven routing pathways, progressive intake, and the rules for when to invoke the rubric |
| [`Higher_Education_AI_Policy_Review_Rubric_v2.md`](Higher_Education_AI_Policy_Review_Rubric_v2.md) | Twenty policy categories, application/scoring rules, evidence expectations, policy-ecosystem mapping, and critical-gap handling |

**Design principle:** *Instructions govern; workflow routes; rubric evaluates.* Use all three files together rather than duplicating rubric or workflow rules in the agent's main instructions.

## Supported activities

1. Review a supplied policy or guidance document using document-sensitive rubric criteria.
2. Perform a targeted review of a particular policy issue.
3. Help an institution start from no policy using the rubric as a design checklist, not a scorecard.
4. Map AI requirements across existing institutional policies and procedures.
5. Create or revise a specific artifact (policy, guideline, procedure, FAQ, checklist, or related material).
6. Answer general higher education AI policy questions.
7. Respond to transparency and data-handling questions using **verified deployment facts only**.

The rubric assesses **policy artifact quality and completeness**. It does **not** establish the institution's overall AI readiness or maturity. Scores must not be mechanically derived from institutional size, designation, mission, student characteristics, or other profile variables.

## Deployment setup — required before use

The files deliberately do **not** assert facts about an adopting organization's implementation. Configure and verify the following *outside* the reusable governing files, or supply them to the agent through a verified deployment configuration:

- **Service identity and ownership:** agent display name, publisher/operator, policy contact, and technical administrator.
- **Knowledge assets:** exact rubric/instructions/workflow versions; approved guidance sources; institutional or other sources actually available to the agent.
- **Model and tools:** model/provider, file-processing capabilities, external web research (enabled or disabled), citations, and any tool-use restrictions.
- **Data handling:** retention and deletion of prompts/uploads/outputs; operational logs and backups; administrative visibility; reuse for training or improvement; subprocessors; storage jurisdiction; relevant privacy disclosures.
- **Access and support:** authentication, user roles, authorization, escalation channel, service-support process, and incident handling.
- **Policy/regulatory context:** institutional policy authorities, applicable laws and rules, and jurisdiction-specific review requirements.

Do **not** publish an assurance about storage, confidentiality, model training, access restrictions, or external research without validating it for that specific deployment. The agent should state when a fact cannot be verified and refer the user to the identified service operator.

## Adaptation and content boundaries

- Maintain the **seven workflow pathways**, the tiered intake logic, and appropriate rubric invocation.
- Maintain the **20 rubric categories**, document-type sensitivity, 0–4 plus N/A scoring, evidence/location requirements, critical-gap gates, and protection against double-counting unless deliberately versioning the evaluation framework.
- Treat institution type, size, public/private status, academic scope, governance structure, mission, resources, and student populations as **context variables**, not automatic maturity or score adjustments.
- For narrow artifacts such as a faculty FAQ, use only relevant categories; do not penalize missing enterprise controls that reasonably belong elsewhere in the policy ecosystem.
- The rubric references U.S. higher education examples (including FERPA). Adopters outside that jurisdiction should separately review applicability rather than assume the same legal requirements.
- This package does **not** include any campus-specific policy documents, uploaded user content, private assessment results, user logs, credentials, access tokens, or third-party knowledge-base materials.

## Suggested validation before broad release

Test the same inputs against both the original implementation and this fork, as permitted by organizational policies. At a minimum, test: a community college starting without formal AI guidance; a regional university with established policies; a capacity-constrained small institution; and a multi-campus system with overlapping policies. Include a transparency question where deployment facts are unknown. Check that the fork neither assumes institutional characteristics nor makes unsupported promises about data handling.

The three governing files are intended to be updated together when their shared assumptions change. Record fork changes and test results in the publishing repository's change history.

## Publication and stewardship

- **Release line:** v2.0 institution-neutral fork (October 9, 2026).
- **Maintainer:** to be designated by the publishing organization.
- **License and attribution:** to be confirmed by the rights holders/publisher before public repository publication. This package does not itself grant reuse, sublicensing, or relicensing rights.
- **Scope:** reusable policy-advisory content assets only; any deployed agent must undergo its own privacy, security, accessibility, content, and legal review.

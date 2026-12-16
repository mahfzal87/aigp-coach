[![AIGP Coach. One case, three perspectives. AIGP, CIPP/E and CIPM study library.](assets/study-map.svg)](https://aigpcoach.com/)

# AIGP Coach | AIGP, CIPP/E and CIPM exam preparation

A hiring tool rejects an applicant who meets every requirement. **Who can reverse the decision? Who decided how the data would be used? How would you prove the appeal process works?**

Each certification asks you to look at a different part of the same problem. Pick your exam below, then [try the hiring case](#the-hiring-case) before opening the answers.

**[Explore AIGP Coach](https://aigpcoach.com/) · [Search the study library](https://aigpcoach.com/resources) · [Try the diagnostic](https://aigpcoach.com/diagnostic)**

## Start with your exam

These free study notes work offline. No sign-up or installation required.

| Exam | Revision notes | Glossary |
| --- | --- | --- |
| AIGP | [Cheat sheet](resources/aigp/cheat-sheet.md) | [18 terms](resources/aigp/glossary.md) |
| CIPP/E | [Cheat sheet](resources/cippe/cheat-sheet.md) | [18 terms](resources/cippe/glossary.md) |
| CIPM | [Cheat sheet](resources/cipm/cheat-sheet.md) | [18 terms](resources/cipm/glossary.md) |

## The hiring case

A retailer buys a tool that ranks applications. The retailer sets the selection criteria. The supplier runs the ranking service on the retailer’s instructions. A recruiter must approve the shortlist but can only click **Accept**. Candidates can appeal by email. The supplier now wants to reuse rejected applications to train its own product.

```mermaid
flowchart LR
    A[Application] --> B[Supplier ranks]
    B --> C[Recruiter accepts]
    C --> D[Shortlist]
    B -. Proposed reuse .-> E[Supplier training]
    D --> F[Appeal inbox]
    F -. Who can reverse a decision? .-> C
    classDef decision fill:#d5f8e2,stroke:#16865c,color:#103932
    classDef gap fill:#fff1ca,stroke:#997221,color:#443409
    class C decision
    class E,F gap
```

### AIGP | Artificial Intelligence Governance Professional

**Does the approval click demonstrate effective oversight?**

<details>
<summary>Show the oversight test</summary>

Ask the recruiter to restore a qualified candidate the tool ranked too low. Watch whether they can see the evidence, challenge the result and change the shortlist before invitations go out. The click records acceptance. It tells you little about the power to intervene.

Change one fact. The recruiter can now override the ranking, but only after invitations go out. What harm can that control still prevent?

</details>

[AI provider vs deployer](guides/ai-provider-vs-deployer.md) · [NIST AI RMF vs ISO/IEC 42001](guides/nist-ai-rmf-vs-iso-42001.md) · [Four-week AIGP study plan](guides/aigp-study-plan-weak-spots.md) · [More AIGP scenarios](https://aigpcoach.com/guides/aigp-scenario-questions)

### CIPP/E | Certified Information Privacy Professional, Europe

**Does the supplier have the same role for ranking and training?**

<details>
<summary>Trace the two purposes</summary>

For the ranking service, the instructions suggest the supplier acts as a processor. For its own training project, ask who decides why the records are reused and the essential means of that use. If the supplier makes those decisions independently, it acts as a controller for that processing.

The proposed reuse still needs a separate assessment. Identifying a controller does not establish that the use is lawful.

</details>

[Controller vs processor](guides/controller-vs-processor.md) · [Consent vs legitimate interests](guides/consent-vs-legitimate-interests.md) · [When to consider a DPIA](guides/dpia-vs-privacy-assessment.md) · [CIPP/E practice questions](https://aigpcoach.com/guides/cippe-practice-questions)

### CIPM | Certified Information Privacy Manager

**The team reports that every appeal received a reply. What would you check next?**

<details>
<summary>Inspect the evidence</summary>

Select a closed appeal and follow it from the inbox to the reviewer, the hiring record and the candidate’s reply. Look for a named owner and a reasoned decision. Where the reviewer upheld the appeal, check whether the corrected outcome reached the shortlist.

An automatic acknowledgement could produce a perfect reply rate while every appeal waits in a queue. Track the age of unresolved appeals alongside the reply rate.

</details>

[Build a privacy programme](guides/privacy-policy-vs-programme.md) · [Privacy metrics](guides/privacy-metrics-that-matter.md) · [Incident response handovers](guides/privacy-incident-response-handoffs.md) · [CIPM practice questions](https://aigpcoach.com/guides/cipm-practice-questions)

## A 15-minute revision session

| Time | Task | What to write down |
| --- | --- | --- |
| 3 minutes | Pick two terms from your glossary. | The difference in one sentence. |
| 5 minutes | Answer one case question before expanding it. | The fact that drove your decision. |
| 5 minutes | Change that fact and answer again. | Why your answer changed or stayed the same. |
| 2 minutes | Check the linked guide. | One point to revisit tomorrow. |

Copy this into your notes for each question you guessed correctly.

```text
My decision
Evidence in the case
Closest alternative
One fact that would change my answer
Source to check
```

## [Practise with AIGP Coach](https://aigpcoach.com/)

Use the guides here for quick revision. For timed mock exams, gap analysis and progress tracking, visit [aigpcoach.com](https://aigpcoach.com/).

| Here on GitHub | On aigpcoach.com |
| --- | --- |
| Readable revision notes and concept comparisons | Integrated study experience |
| Glossaries with fictional examples | Competency mapping and focused practice |
| Guides you can download and read offline | Mock exams and progress tracking |
| Source links and a review date | Account-based learning across devices |

The hosted application, complete exam packs, billing and operational infrastructure are not distributed in this community edition. This repository is a resource library, not a locally runnable version of the current platform.

## What changed?

AIGP Coach started as a personal study simulator. This same repository now carries its community resources, while development of the hosted platform continues separately. Existing stars, issues and commit history stay here. Earlier simulator versions remain in Git history under the terms published with those versions; this change does not revoke those permissions. Older versions are historical and should not be assumed to reflect current law, exam requirements or security maintenance.

## Corrections and contributions

Found an unclear definition or an outdated detail? Open an issue with the affected file, proposed correction and a primary-source link. Original improvements are welcome. Do not submit recalled official exam questions, paid question banks, personal information or credentials. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Content standard

AIGP Coach provides independently authored practice material, including AI-assisted questions reviewed for accuracy. Scenarios are fictional. Public sources are referenced where relevant. We do not reproduce official exam questions. AIGP Coach is not affiliated with or endorsed by IAPP.

This edition contains educational notes rather than an exam question bank. These are selective aids, not complete syllabus coverage, legal advice or a guarantee of passing. Sources last checked 2026-11-07.

## Licence

The current community study notes are shared for personal, non-commercial study use; see [LICENSE](LICENSE). Earlier source-code releases retain their original MIT notices and terms. Third-party source material and trademarks remain subject to their owners' rights.

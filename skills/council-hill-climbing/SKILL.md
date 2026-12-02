---
name: council-hill-climbing
description: Coordinate independent agent reviews and bounded improvement rounds against a shared rubric. Use when asked for a council, multi-model review, or improvement involving independent reviewers; supports a design-only council or an authorized implementation loop.
---

# Council hill climbing

Improve a real outcome through independent assessment, targeted changes, and comparable re-review. Scores guide the work; a higher number alone is not success.

## Set up the episode

Record the user's outcome, authorized scope (review, design, or implementation), exact candidate, constraints, acceptance criteria, and available time or cost budget. Use **rubric-scoring** for the scoring contract, or an explicitly selected domain scoring skill. If no scoring skill is installed, use an existing explicit rubric or obtain one before starting numeric rounds; do not invent an undisclosed grading system.

The selected scoring skill owns the scale, anchors, dimensions, and Overall method. Preserve UI/UX Reviewer or Library Reviewer scoring when selected; the generic rubric uses the same 0.0–10.0 range. The council supplies roles, independence, and convergence; domain workflows still govern how changes are chosen and compared. A request merely to “improve this to 9” stays with the scoring or domain workflow unless independent reviewers were requested.

Freeze the rubric, mandatory gates, and acceptance rule before grading. Default to at most **three improvement rounds after the baseline** when no budget is specified. Stop earlier when acceptance is established or two consecutive rounds show no material user-relevant improvement. Do not exceed the chosen cap to chase a score. At the cap, report remaining work; extend only under a new or already explicit larger user budget. Design-only work stays design-only.

Use a proportional roster. A lead/author plus one independent full-scope reviewer is a valid small council; add reviewers for risk, distinct expertise, or useful diversity. An author's review is self-review; neither it nor one agent role-playing multiple reviewers counts as independent. Prefer reviewers from different providers when available and permitted; competence matters as well as diversity. State the planned roster and round cap before launch.

Honor explicit model and effort requests. Verify model identity from tool receipts where possible; distinguish requested effort from observed effort and model self-report from verified identity. If a requested reviewer is unavailable, continue useful review within the remaining scope but report the incomplete roster. Label any readiness recommendation as based on available reviews, not completed requested-council approval. Do not silently substitute or declare the requested council complete; obtain a fallback choice when needed. If no independent review can run, return a labeled single-agent review or handoff, not fictional consensus.

A council request authorizes relevant review delegation within available tools and existing data constraints. A prompt-only request does not authorize launching. Provider diversity does not independently authorize sending private data to an otherwise unapproved provider. Council approval itself grants no publish, merge, or deploy permission; explicit user authorization for those actions remains valid.

Use [the review packet and round record](references/review-packet.md) when preparing agent prompts and tracking the episode.

## Independently assess the baseline

Give each reviewer the same immutable candidate, rubric, user goals, and raw evidence with read-only access where possible. Ask reviewers to verify decision-relevant claims themselves. Before their initial submissions, withhold other reviewers' scores and the author's proposed verdict. Avoid “get this to 9” framing; provide the acceptance rule without implying the expected score.

Use complementary lenses, such as intent/usability and correctness/architecture, while retaining common acceptance checks. Reviewers score only dimensions they can support; specialist scope must not masquerade as a full independent review. Obtain the original scorecards before discussion. Keep them unchanged in the record.

## Resolve findings and improve

1. **Reconcile evidence.** The lead combines duplicate findings, identifies conflicting observations, and requests reproductions or source evidence. Preserve each reviewer's score and rationale; do not collapse disagreement into an average. Classify remaining disagreement as factual, scope/calibration, or a product trade-off.
2. **Choose a worthwhile change.** Prioritize failed gates, important unknowns, and high-impact weaknesses. State the expected user benefit and the check that would demonstrate it. Avoid cosmetic churn, rubric changes, or removing difficult tests to increase scores.
3. **Assign one writer per artifact.** Give the author the findings, constraints, and verification requirements. Reviewers stay read-only unless assigned a separate implementation scope. Pin the resulting candidate and capture changed files or artifacts and test evidence.
4. **Re-review independently.** Reviewers inspect the new candidate before seeing each other's new scores. Prior findings are useful for closure; do not supply a desired score increase. Verify fixes, relevant unchanged behavior, and regressions. Explain whether changes in score came from implementation, new evidence, or corrected judgment. For clean-agent usability benchmarks, use fresh task agents that have not seen the solution or prior trial outputs; ordinary UI review does not automatically require task-agent trials.
5. **Decide.** Keep changes supported by a worthwhile outcome within the constraints; revise or set aside unhelpful changes while preserving unrelated work. Record every acceptance gate and unresolved finding. Repeat only while another round can materially improve the decision.

Resolve factual disputes with evidence, not majority votes. Discuss calibration using the frozen anchors. If reviewers still disagree on a decision-relevant requirement or trade-off, state the disagreement and the next test or owner decision; do not pressure a reviewer to “agree.” Independent providers reduce some correlated blind spots but do not establish correctness by themselves.

## Finish

Before declaring readiness, independently review the **exact final candidate** against the full acceptance scope, including critical unchanged paths. An existing full-scope independent re-review of the unchanged final candidate satisfies this step; do not repeat it just to close the episode. Use a fresh reviewer when practical, especially after extensive reviewer-author discussion. Record which earlier evidence remains applicable; rerun checks affected by later edits. An edit after acceptance invalidates the affected part of that acceptance.

Readiness requires at least one full-scope independent review of the exact final candidate, mandatory gates met, and no unresolved blocking findings. Self-review and complementary specialist reviews alone cannot satisfy that coverage. By default, each full-scope independent review must also meet any declared score target and dimension floors. Without a numeric target, scores are diagnostic; do not invent a threshold. Any alternative score-aggregation rule must be declared before the baseline and cannot override gates, blockers, or independent coverage. Failing to reach a target within budget is a valid outcome.

Return a concise decision (**ready**, **needs work**, **blocked**, or **plateau/budget reached**), final candidate, scorecards (before/after when applicable), reviewer/model roster, gates, verified improvements, dissent and limitations, and evidence links. Use blocked for missing access, evidence, or an owner decision that prevents further useful progress. Separate council agreement from the lead's recommendation. Report rounds and known cost/time without inventing missing usage data. Capture reusable lessons about the framework or workflow separately from artifact-specific mistakes.

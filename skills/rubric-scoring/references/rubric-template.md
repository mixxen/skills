# Rubric and scorecard template

Use only fields needed for the decision. Replace illustrative dimensions with ones appropriate to the artifact.

## Review contract

- Outcome and intended users:
- Candidate revision or immutable artifact:
- Scope and comparison class:
- Evidence and conditions:
- Rubric version:
- Mandatory gates and verification:
- Acceptance target and dimension floors, if declared:
- Overall method: holistic, or explicit weights and missing-evidence treatment.

## Default anchors

| Score | Meaning within the declared scope |
|---|---|
| 0.0 | Observed complete failure of this dimension in the reviewed scope; never missing evidence. |
| 0.1–2.9 | Severe, pervasive problems obstruct dependable use. |
| 3.0–4.9 | Major gaps require substantial correction or workarounds. |
| 5.0–6.9 | Usable with recurring friction or important weaknesses. |
| 7.0 | Average competent work for the stated comparison class. |
| 7.1–7.9 | Above average in specific, useful ways; material improvements remain. |
| 8.0–8.9 | Strong professional work with limited, identifiable weaknesses. |
| 9.0–9.4 | Excellent; important workflows hold up with only minor weaknesses. |
| 9.5–9.9 | Exceptional and nearly flawless, with demonstrated benefits and very small remaining gaps. |
| 10.0 | Exceptional execution with no known material weakness in scope. Positive evidence establishes standout user benefit, craft, clarity, or robustness. |
| N/O | Evidence does not support a score. |
| N/A | Dimension does not apply; give the reason. |

Use one decimal place. Nearby scores express review judgment, not statistically distinct measurements. Do not round up to 10.0 without meeting its criteria or invent defects to withhold it. “Wow” can mean quiet precision and effortless task completion. When using a domain rubric, retain its own anchors and aggregation rules rather than replacing them with this default.

## Dimension definitions — illustrative, not universal

| Dimension | What 7 means | What 9–10 requires | Evidence |
|---|---|---|---|
| Outcome fit | Ordinary required workflows are served. | Representative workflows and relevant difficult cases meet the stated goals with very little friction. | User tasks and acceptance checks. |
| Correctness | Expected results hold on ordinary cases. | Evidence covers consequential failure paths and invariants. | Reproductions, tests, or independently checked reasoning. |
| Usability | Intended users can complete the work with ordinary effort. | Setup, discovery, errors, and recovery are clear in representative use. | Observed trials, interface evidence, or walkthroughs. |
| Maintainability | A competent contributor can trace and change the artifact. | Representative changes stay local, with appropriate extension boundaries. | Source/design inspection and change exercises. |

## Scorecard

| Dimension | Score / 10 | Evidence | Limitation / next check |
|---|---:|---|---|
| Applicable dimension | | | |
| Overall | | Rationale and scope | |

| Mandatory gate | Met / unmet / unverified | Evidence |
|---|---|---|
| Required behavior | | |

Decision: ready, needs work, or blocked by insufficient evidence. Include remaining findings and strengths to preserve. For comparisons, add baseline and candidate columns and explain each material delta.

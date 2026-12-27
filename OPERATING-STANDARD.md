# Common operating standard

This is my reusable portfolio review checklist, not a certification or a claim that every repository already implements every control. My four-part approach (Skill, Context, Memory, Durability) is inspired by interpretable-context practices; see [Interpretable Context Methodology](https://github.com/RinDig/Interpretable-Context-Methodology) for the original reference. These independent projects have their own scopes and limitations.

| Checkpoint | Minimum expectation |
| --- | --- |
| Skill | State what the tool does, what it does not do, starting instructions and permitted actions. |
| Context | Record owner, scope, exact source/version, expected inputs/outputs, dependencies, required and optional connections, credentials boundary, costs where applicable and verification method. |
| Memory | Keep one private record of the last verified outcome, decision, blocker, next step and receipt; deduplicate stable identifiers. No private data in public history. |
| Test | Run reproducible checks with known input and expected output, report observed failures, distinguish fictional fixtures, real media or live operational evidence, record version and environment. |
| Durability | Preserve the approved source and release reference, checksum artifacts where relevant, make an isolated backup or copy; actually restore and read back before calling recovery verified. |
| Approval | Stage candidates separately; never replace a live approved version or publish an external result solely because a test passes. Use exact human approval and separate native delivery evidence where required. |
| HOLD | Stop only the unsupported step when evidence, tools, rights, permission, credentials or state are missing. Document the blocker and the safe next action. |
| Public handoff | Include README / START HERE, connected-component requirements, test commands or evaluation instructions, limits, source attribution, release/change record when available, and reproducible recovery instructions. Inspect contents for private data before sharing. |

Start from [the demos](START-HERE.md) and [case studies](CASE-STUDIES.md). A clean clone and test result demonstrate the tested version and environment only; they never establish every production condition. Public source is separate from customer, applicant and project records.

## Release-readiness questions

1. Can someone new reopen the exact source and find starting instructions?
2. Can they identify the tools and connections they actually need?
3. Can they run one bounded demonstration and see an expected and observed result?
4. Can they preserve the previous approved release and recover in isolation?
5. Can they tell what remains unverified and who must approve the next action?

If any answer is unknown, record HOLD and the next verification step rather than promising a result.

# Rot audit

Indicators for the audit phase: is a module's structure holding up over time? Read each from history and CI that already exist: `git log`, CI logs, lint and test reports. Create a new tracking file only when nothing existing answers the question, and then give it an owner and a deletion condition.

Read each level and its direction against what the product is doing: a growing product raises some counts legitimately. A worrying trend is a finding for an owner, not an automatic work item.

| Indicator | How to read it |
| --- | --- |
| Suppressions: lint disables, unchecked casts, skipped tests, baseline entries | Should only shrink. Each added entry needs a reason, owner, and removal condition; growth without them is exceptions piling up. |
| Last time each architecture rule was seen failing | A rule that has not failed on a planted violation in a long time may be checking nothing. Plant one (see `verification.md` in this folder). A clean repo does not prove the rule works. |
| Real violations caught | Pressure on the boundary. A long quiet stretch alone is no reason to delete a rule. |
| Public surface growth | Exports, fields, and options added per period, against features delivered. Surface growing faster than features means promises made by accident. |
| Concept count | New services, managers, layers, config keys, against concepts retired. |
| Duplicate truth | One fact editable through two routes, or a declared source of truth that the code no longer writes. A deliberate replica with a reconcile rule is fine. |
| Boundary drift | Code crossing a declared boundary with no contract change behind it. Internal churn behind an unchanged contract is not drift. |
| Bypass rate | How often the governed path is skipped. A rising rate usually means the path costs too much; make it cheaper. |
| Imports against the declared direction | Imports that break the dependency direction or skip a public surface (standard 2). |
| Hand edits to generated files | The generator costs more than editing by hand; fix the generator path. |

For each indicator, say what scope and time window you read and what it cannot see. Indicators describe health; they are not health. Report the findings, the candidates for deletion or no action, each indicator's owner or "no owner", and when to look again.

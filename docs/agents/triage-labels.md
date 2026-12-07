# Triage Labels

Labels used to triage the issues of this repository, so agents and people know when to use each one.

## Triage labels

| Label | Meaning |
|---|---|
| `needs-triage` | The issue has not been triaged yet. |
| `needs-info` | The issue needs clarification from its author before work can go on. |
| `ready-for-agent` | An AFK task, fully specified, that an agent of the development tracker can pick up. |
| `ready-for-human` | The issue needs a human to implement it. |
| `wontfix` | The issue will not be worked on. |

> **Note:** this repository has no `needs-triage` or `ready-for-agent` GitHub labels yet. They must be created (for example with
> `gh label create needs-triage` and `gh label create ready-for-agent`) before they are used.

## Factory labels

| Label | Effect |
|---|---|
| `factory:ready-for-agent` | Hands the issue to the autonomous Software Factory: an AFK task, fully specified, that the factory implements and delivers as a PR, with no human kick-off. |
| `factory:needs-triage` | Asks the Software Factory to triage the issue. |

- The `factory:` prefix keeps the development tracker's own triage (`needs-triage`, `ready-for-agent`) from admitting or triaging an issue in the factory by mistake.
- An issue has `ready-for-agent` or `factory:ready-for-agent`, never both: with both, an agent of the development tracker and the factory could work the same issue at once. Delegating to the factory is swapping `ready-for-agent` for `factory:ready-for-agent`; taking it back is the inverse swap.
- `needs-info`, `ready-for-human` and `wontfix` get no prefix: they only describe state, and a factory Triage publishes them with the same meaning.
- When a skill asks for the AFK-ready label and the user has not said which one, ask before labelling.

# Issue Tracker

Issues of this repository live as GitHub issues in [`Sanmoo/lorebase-design`](https://github.com/Sanmoo/lorebase-design/issues) and are handled with the `gh` CLI.

| Action | Command |
|---|---|
| Create | `gh issue create --title "<title>" --body "<body>"` |
| View, with comments | `gh issue view <number> --comments` |
| List | `gh issue list` (filter with `--label <label>` or `--state <open\|closed\|all>`) |
| Comment | `gh issue comment <number> --body "<comment>"` |
| Add / remove labels | `gh issue edit <number> --add-label <label>` / `gh issue edit <number> --remove-label <label>` |
| Close | `gh issue close <number>` (optionally `--comment "<reason>"`) |

Triage labels, including the Software Factory labels, are documented in [triage-labels.md](triage-labels.md#factory-labels).

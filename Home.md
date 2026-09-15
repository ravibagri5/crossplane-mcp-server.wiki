# crossplane-mcp-server wiki

An MCP server that lets an AI assistant understand a Crossplane control plane.
Every tool is read-only.

## What lives where

This wiki and the repository docs deliberately hold different things. If you are
not sure where to look, use this table.

| You want | Go to | Why there |
| --- | --- | --- |
| Install and client configuration | [README](https://github.com/ravibagri5/crossplane-mcp-server#readme) | Versioned with the code |
| What each tool does and its arguments | [docs/tools.md](https://github.com/ravibagri5/crossplane-mcp-server/blob/main/docs/tools.md) | Must match the binary exactly |
| How the server is built internally | [docs/architecture.md](https://github.com/ravibagri5/crossplane-mcp-server/blob/main/docs/architecture.md) | Changes with the code |
| How to contribute, branch and release | [CONTRIBUTING](https://github.com/ravibagri5/crossplane-mcp-server/blob/main/CONTRIBUTING.md), [docs/branching.md](https://github.com/ravibagri5/crossplane-mcp-server/blob/main/docs/branching.md) | Reviewed through pull requests |
| Where the project is going | [ROADMAP](https://github.com/ravibagri5/crossplane-mcp-server/blob/main/ROADMAP.md) | Agreed in pull requests |
| **Why something is broken** | [Troubleshooting](Troubleshooting) | Grows from real reports, not releases |
| **Common questions** | [FAQ](FAQ) | Answers change as people ask |
| **Which versions work together** | [Compatibility](Compatibility) | Updated between releases |
| **Prompts that work well** | [Prompt cookbook](Prompt-cookbook) | Community-curated |
| **What a word means** | [Glossary](Glossary) | Reference, not code |

The rule: anything that must be true of a specific released binary lives in the
repository, where it is reviewed and versioned. Anything that changes because
people learned something lives here.

## Start here

- New to the project? Read the [FAQ](FAQ).
- Something not working? [Troubleshooting](Troubleshooting).
- Not sure what to ask your assistant? [Prompt cookbook](Prompt-cookbook).
- New to Crossplane or MCP vocabulary? [Glossary](Glossary).

## Getting help

- Questions: [Discussions → Q&A](https://github.com/ravibagri5/crossplane-mcp-server/discussions/categories/q-a)
- Ideas: [Discussions → Ideas](https://github.com/ravibagri5/crossplane-mcp-server/discussions/categories/ideas)
- Bugs: [open an issue](https://github.com/ravibagri5/crossplane-mcp-server/issues/new?template=bug_report.yml)
- Security: [private advisory](https://github.com/ravibagri5/crossplane-mcp-server/security/advisories/new), never a public issue

## Editing this wiki

Corrections are welcome. If you hit a problem that is not in
[Troubleshooting](Troubleshooting), adding it helps the next person more than
almost anything else you could contribute.

Do not copy tool tables or argument lists here from `docs/`. A stale copy is
worse than no copy, because a reader cannot tell which one is current.

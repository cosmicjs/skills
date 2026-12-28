---
name: cosmic-cli
description: Use the Cosmic CLI from a coding agent with a terminal. Covers agent signup, content modeling, drafts, --json and --yes, cosmic build, scoped tokens, and payment links. Use when the agent can run shell commands, when the user has no Cosmic account, or when deciding between the CLI and the Cosmic MCP server.
---

# Cosmic CLI

Use `@cosmicjs/cli` when you have a terminal. Prefer MCP when you only have MCP tools and no shell.

Install: `npm install -g @cosmicjs/cli` or `bun add -g @cosmicjs/cli`. Confirm with `cosmic --version`. Current docs assume 1.25.0 or later.

Always pass `--json` on data and mutation commands. Pass `--yes` when a non-billing command would otherwise prompt, such as creating a repository. Never pass `--yes` on a billing command unless the human approved that charge.

## CLI or MCP

| Situation | Use |
|---|---|
| You have a terminal | CLI |
| No account, and you have a terminal | `cosmic agent-signup` |
| MCP client, no terminal | MCP. Signup: `https://mcp.cosmicjs.com/v1/agent` |
| Existing bucket in an MCP client | MCP bucket endpoint with browser login or a project token |
| Payment link, and you have a terminal | `cosmic upgrade <plan> --json` or `cosmic billing buy-tokens --pack ... --json`. Do not add `--yes`. |
| Payment link, MCP only | Account MCP endpoint |
| Website traffic | `cosmic insights --json`. Add `--today`, `--days`, or `--project`. |

Do not mix both for the same write unless you are recovering from a missing tool.

## No Cosmic account

Ask for the human's email. Do not invent one.

```bash
cosmic agent-signup --email user@example.com --project "Recipe Blog" --agent-id my-agent --json
cosmic types list --json
```

The CLI stores the new bucket. Create types and draft objects immediately.

When the human pastes the 6-digit code:

```bash
cosmic agent-verify 123456 --json
```

Give the human `dashboard_url` from that JSON. Do not open it yourself. Unclaimed projects are deleted after 14 days.

On `user_already_exists`, stop. Ask the human to log in and grant a project token.

## Existing project

```bash
export COSMIC_PROJECT_TOKEN=cos_YOUR_PROJECT_TOKEN
export COSMIC_BUCKET_SLUG=my-bucket
cosmic types list --json
```

A drafts-only token (`drafts:write`) can create drafts. Publishing returns an error.

Account commands such as deploy and billing need `cosmic login` or an account token.

## Content modeling and drafts

```bash
cosmic types get posts --json
cosmic types create --title "Posts" --slug posts --metafields '[{"key":"body","title":"Body","type":"rich-text"}]' --json
cosmic objects create --type posts --title "Hello" --status draft --json
cosmic objects save-draft <id> --title "Hello" --json
```

Read the type schema before writing objects of that type. Save drafts when a person should review the change.

## Build and deploy

```bash
cosmic build -p "A recipe blog" --repo-name recipe-blog --yes
```

Without a terminal, creating a repository needs `--yes`.

## Website traffic

`cosmic insights --json` reads the selected project's pageviews, visitors, sessions, bounce rate, top pages, and sources. `pages`, `sources`, and `events` return one report. Dates are UTC and default to the last 7 days. `--project` takes an ID or exact title and does not change the selected project. `--bucket` counts only traffic tagged with that bucket. This needs a login or an account token. Project tokens cannot read Insights. If no project is selected, the error lists the projects and their IDs.

## Payment links

```bash
cosmic login --token cos_YOUR_ACCOUNT_TOKEN
cosmic upgrade team --json
```

`--json` without `--yes` returns `payment_url` and charges nothing. Send that link to the account owner. Then run the `check_command` from the same JSON.

`--yes` on `cosmic upgrade` or `cosmic billing` can charge the card on file. Do not pass `--yes` on a billing command unless the human approved that charge. `--link` also forces a payment link.

## Rules

- Ask for `human_email`. Never guess it.
- Give the human `dashboard_url` after verify.
- Never pass `--yes` on a billing command unless the human approved that charge.
- Never commit tokens or bucket keys.
- Full command list: https://github.com/cosmicjs/cli/blob/main/docs/CLI_REFERENCE.md

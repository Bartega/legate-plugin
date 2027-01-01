# Legate plugin for Claude Code

Run [Legate](https://legate.social) from Claude Code: study competitors on X, plan, write in each account's voice, ask for review, schedule what was approved, and read how posts did. A person approves every post in Legate. No key can.

It has:

- the **Legate MCP server**, with every tool listed at [legate.social/developers](https://legate.social/developers)
- a **`/legate-draft`** command
- a **drafting-for-legate** skill, so that Claude reads the account's voice guide first and knows where drafts go

## Install

1. In Legate, open **Settings, Team, API keys** and make a key. Choose Read and write. It is shown once.
2. In Claude Code:

```
/plugin marketplace add Bartega/legate-plugin
/plugin install legate@legate
```

It asks for the key when you install it. Claude Code keeps it, and sends it only to legate.social.

## Use

```
/legate-draft a teaser about Arcline 2.0, for @arcline on the Launch week campaign
```

Or ask in your own words: "Read our voice guide for @arcline, see what our competitors posted this week, and draft three posts for Launch week. Ask Maya to review them."

## Without the plugin

```bash
claude mcp add --transport http legate https://legate.social/api/mcp --header "Authorization: Bearer legate_sk_..."
```

## Good to know

- A key works in one space, for as long as the person who made it is in that space. Revoke it in **Settings, Team, API keys**.
- It can't approve a post, delete a draft, a campaign or an account, or touch members, billing or connected accounts.

## Try a change to this plugin

```bash
claude --plugin-dir /path/to/legate-plugin/legate
```

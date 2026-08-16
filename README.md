# evernote-gmail-mcp

Reads emails and creates Evernote notes to organise data.

> The repo name is a leftover — mail now comes from AOL, not Gmail. Renaming is
> a separate step; GitHub redirects the old URL when it happens.

Mail comes from AOL Mail over IMAP, via a read-only fork of
[kubegrind/aol-mcp-server](https://github.com/kubegrind/aol-mcp-server) kept in
a sibling checkout at `../aol-mcp-server`. The fork removes every write path —
send, reply, delete, move — because this project only ever reads mail, and an
agent processing untrusted email should not hold a send tool.

## Setup

The mail server needs an AOL **app password**; account passwords do not work for
IMAP. Generate one at myaccount.aol.com under Security → Manage app passwords.

Put it in `../aol-mcp-server/.env`, which is gitignored:

```bash
cp ../aol-mcp-server/.env.example ../aol-mcp-server/.env
$EDITOR ../aol-mcp-server/.env
```

The server reads that file from its own directory regardless of where it was
launched, so nothing needs exporting into your shell.

`.mcp.json` currently points at the sibling checkout by absolute path, which is
machine-specific. Once the fork is pushed, switch it to a pinned commit —
`uvx --from git+https://github.com/EddBr/aol-mcp-server@<sha> aol-mcp-readonly` —
so the code that runs is the code that was reviewed.

Evernote is configured separately as its own MCP server.

## The skill

`.claude/skills/mail-to-notebook` collates a scattered set of emails about one
topic — a trip, a move, a purchase — into a shelf of Evernote notebooks: a
summary notebook plus one per section, each holding an explainer digest and the
original source emails.

It never writes to Evernote before showing you the matched email list for
approval.

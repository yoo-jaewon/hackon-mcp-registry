# HACK:ON MCP server

Remote MCP server for [HACK:ON](https://hackon.kr/?from=github-mcp), a hackathon platform in Seoul.
Ask Claude (or any MCP client) to find hackathons in Korea, look up HACK:ON events and projects, or draft your own hackathon page.

Endpoint (streamable HTTP, no auth, no login):

```
https://hackon-mcp.tree8727.workers.dev/mcp
```

## Add it

Claude Code:

```
claude mcp add --transport http hackon https://hackon-mcp.tree8727.workers.dev/mcp
```

Claude (web or desktop): Settings, Connectors, Add custom connector, then paste the endpoint above.

## Tools

| Tool | What it does |
|---|---|
| `search_hackathons` | Search hackathons, vibe coding contests and competitions whose deadline, venue, fee and prizes HACK:ON staff checked against the original notice |
| `get_hackathon` | Full details of one listed hackathon, with the official apply link and the date staff last checked it |
| `list_hackon_events` | Events HACK:ON runs, with date, venue, format, seats and apply page |
| `get_hackon_event` | One HACK:ON event: theme, timetable, rules, awards, submission deadline, partners |
| `list_showcase` | Projects participants agreed to publish, with whether each link opens right now |
| `hackon_faq` | Answers from the HACK:ON FAQ for participants, hosts and partners |
| `open_hackathon` | Draft your own hackathon page on hackon.kr (unlisted until you publish it) |
| `draft_work` | Draft a project entry for something you built |
| `host_checkup` | For hosts: sort an event's to-dos by overdue, today, this week and later |

Tool descriptions are in Korean with English summaries; ask in either language.

## Try asking

- "Find online hackathons in Korea I can enter solo before February."
- "What HACK:ON events are coming up, and how do I apply?"
- "Show projects from HACK:ON events whose links still open."
- "Draft a one-day hackathon page for my club on March 14 in Seoul."

## Registry

Listed in the official MCP Registry as `io.github.yoo-jaewon/hackon`. This repository holds the registry listing and the publish workflow.

mcp-name: io.github.yoo-jaewon/hackon

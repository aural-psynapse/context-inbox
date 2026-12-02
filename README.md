<p align="center"><img src="docs/banner.jpg" alt="Context Inbox. Chat in. Approved updates out." width="100%"></p>

<p align="center">
  <b>Your team decides things in chat. Context Inbox gets them into your tracker, CRM and docs.<br>An agent drafts each update. You approve it before anything is written.</b>
</p>

<p align="center">
  <a href="#quickstart">Quickstart</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#integrations">Integrations</a> ·
  <a href="AGENTS.md">Agent instructions</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/aural-psynapse/context-inbox?label=version&color=6e7bff" alt="Version">
  <img src="https://img.shields.io/badge/license-MIT-3fb950" alt="MIT license">
  <img src="https://img.shields.io/badge/runs%20on-Claude%20Code-d97757" alt="Runs on Claude Code">
  <img src="https://img.shields.io/badge/python-3.10%2B-3776ab" alt="Python 3.10+">
</p>

Bug reports, deal news and decisions land in chat. The tracker, the CRM and the docs fall behind, because nobody has time to copy things over.

Context Inbox does the copying. Every day an agent reads the new messages and drafts the updates they call for. Each draft waits on a review page with the exact text and the messages behind it. You approve, reject or edit. The next run writes only what you approved.

![Inbox with items to review](docs/screenshots/inbox.png)

<p align="center"><sub>The review page. Each item shows the exact text it will write and the messages it came from.</sub></p>

## Highlights

- **Nothing is written without a yes.** Every update waits on the review page until a person approves it.
- **The agent never holds the keys.** With the [MCP server](server/mcp.py), the agent reads and proposes, and only the server writes, once a person approved that exact text.
- **Every fact has a source.** Each draft quotes the messages behind it, with author, date and a link to the message.
- **No double writes.** Each written record carries a `ctx:` marker. The agent looks for it before writing, so a repeated run does not write the same record twice.
- **Late replies count.** Readers keep a cursor per channel and pick up new replies in threads of any age.
- **Personal talk stays out.** In channels marked private, the agent takes only work messages and skips the rest.
- **It asks when unsure.** The agent puts a question on the item. Your answer goes into the next run.
- **Works with your tools.** Slack, Linear, Attio and GitHub come built in. A new source takes a short reader. A new destination takes a guide of a few lines.
- **Set up by an agent.** A coding agent does the whole setup from [AGENTS.md](AGENTS.md). Manual setup works too.

## Quickstart

You need Claude Code and Python 3.10+.

Open this repo in a coding agent and tell it what to connect:

```text
Set up context-inbox for project "acme" following AGENTS.md.
Read #sales and #support in our Slack. Write deals to Attio and bugs to Linear.
```

The agent finds the channel IDs, picks a reader and a guide for each tool, checks the config, starts the review page and runs once.

After that, your part is the review page. Approve what is right, and it gets written the moment you click. New messages show up as items every 5 minutes while the page is up.

To set it up by hand, see [Manual setup](#manual-setup).

## How it works

```text
 Slack, email, ...          review page                 Linear, Attio, GitHub, ...
┌──────────────┐   draft   ┌──────────────┐   approved   ┌──────────────┐
│ new messages │ ────────▶ │  you decide  │ ───────────▶ │ next run     │
│ since cursor │  + quotes │ ✓  ✗  edit   │              │ writes once  │
└──────────────┘           └──────────────┘              └──────────────┘
```

1. A **reader** fetches messages newer than each channel's cursor.
2. The agent drafts **items** by the rules in your project's `RULES.md`, each with quotes and links.
3. You **review** them. When the agent is unsure, it asks a question, and your answer goes into the next run.
4. The next run **writes** the approved items, following the destination's **guide**, and saves a link to each record. With the MCP server, the server does this write, with keys the agent never sees.

## The review page

Items wait here until someone decides. You answer the agent's questions, follow each written item to its record, and see what every run did.

- **See the change.** An item with a `look` address shows that page in a frame above the text, such as a website before and after.
- **Watch it go live.** While a destination publishes an approved change, the item shows "Going on your site…" until it is written.
- **Tell pages apart.** `name` in the project's config replaces "Context Inbox" in the browser tab and at the top left.

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/answer.png" alt="An item asking a question"><br><sub>The agent asks when it is unsure.</sub></td>
    <td width="50%"><img src="docs/screenshots/written.png" alt="A written item with its link"><br><sub>Written items link to the record and lock.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/runs.png" alt="Run log"><br><sub>The run log shows what each run read, wrote and proposed.</sub></td>
    <td width="50%"><sub>Keys: <kbd>J</kbd> <kbd>K</kbd> move, <kbd>A</kbd> approve, <kbd>R</kbd> reject, <kbd>E</kbd> edit, <kbd>U</kbd> undo.<br><br>The screenshots use the made-up company Acme.</sub></td>
  </tr>
</table>

## Integrations

| | Built in | Recipes |
|---|---|---|
| **Sources** | [Slack](integrations/slack/reader.py), [Gmail](integrations/gmail/reader.py), [Cal.com bookings](integrations/calcom/reader.py) | [Slack to Linear](integrations/recipes.md) |
| **Destinations** | [Linear](integrations/linear/guide.md), [Attio](integrations/attio/guide.md), [GitHub](integrations/github/guide.md), [Gmail](integrations/gmail/guide.md) | [Slack to Attio](integrations/recipes.md), [Slack to GitHub](integrations/recipes.md) |

**Adding a source** takes a small reader program, or plain instructions telling the agent to read through a connector it already has, such as Gmail. **Adding a destination** takes a guide of a few lines. Both live in your project folder. The formats are in [AGENTS.md](AGENTS.md).

## What's inside

| Part | What it does |
|---|---|
| [MCP server](server/mcp.py) | The agent's one door to the items and the destinations. Reads go through, changes wait for a person, and only approved items get written. |
| [Connector](connector/check.py) | Finds each project folder in `projects/` and checks its config. A mistake stops the run before it reads a message. |
| [Review page](ui/review.html) | Approve, reject, edit and answer. Filters by status and destination. Run log. |
| [Runner](runner/) | [`act.sh`](runner/act.sh) writes an item the moment you approve it. [`read-now.sh`](runner/read-now.sh) reads new messages every few minutes. [`run.sh`](runner/run.sh) runs once while you watch. [`fire.sh`](runner/fire.sh) starts a scheduled cloud run, for the claude.ai page. [`permissions.py`](runner/permissions.py) limits what each run may start and write. `CONTEXT_INBOX_CLAUDE` names another program to start in place of `claude`, with the same arguments. |
| [Agent instructions](AGENTS.md) | Setup and a run, step by step, plus the [proposal rules](RULES.md). |
| [Skills and hook](.claude/) | Claude Code skills for setup and run-now. A hook that refuses the destination writes it lists when they lack a `ctx:` marker, and any chat post. |
| [Example project](projects-example/) | Acme: Slack to Linear and Slack to Attio. |

## Manual setup

You need [Claude Code](https://docs.claude.com/en/docs/claude-code) with a connector or CLI for each destination, and Python 3.10+.

1. **Make a project folder** in `projects/`, copied from [`projects-example/acme/`](projects-example/acme/). Git ignores `projects/`, so your settings stay on your machine. Edit `config.json` and `RULES.md`, then check them:
   ```sh
   cp -R projects-example/acme projects/<project>
   python3 connector/check.py <project>
   ```
   `<project>` is the folder name, such as `acme`. The runner scripts and the MCP server take the same name.
2. **Start the review page.** The default keeps the items in one SQLite file beside your config. Open http://127.0.0.1:47821 once it is up:
   ```sh
   python3 integrations/sqlite/serve.py projects/<project>/review.db \
     --on-decide "runner/act.sh <project>" \
     --every 5 --run "runner/read-now.sh <project>"
   ```
   `--on-decide` writes each item the moment you approve it. `--every 5 --run` reads new messages every 5 minutes while the page is up. The page has no login and answers on your machine only. To review on claude.ai with your team signed in, follow [`integrations/claude-artifact/guide.md`](integrations/claude-artifact/guide.md). To keep the items in a database you already have, see "Review store" in [`AGENTS.md`](AGENTS.md).
3. **Set each source token** in the env var named by its `secret`. The Slack reader needs a user token with `channels:history`, `groups:history`, `im:history`, `mpim:history` and `users:read`.
4. **Optional: keep the keys out of the agent's reach.** Put each destination behind the MCP server, as "MCP server" in [`AGENTS.md`](AGENTS.md) describes: a tools file per destination, pinned by you, and one registration file with the keys.
5. **On the claude.ai page,** step 2's options do not apply. With a Slack source, [`integrations/slack/worker.md`](integrations/slack/worker.md) starts a cloud run within a minute of each message and each approval. Otherwise start each run yourself with `runner/run.sh <project>`.

<details>
<summary><b>Config reference</b></summary>

| Key | Meaning |
|---|---|
| `name` | Optional. The project's name, shown in the browser tab and at the top left of the review page in place of "Context Inbox". |
| `review_page` | The link people open to review. |
| `review_store` | Where the items live: `sqlite`, `claude-artifact`, or a path to your own guide inside the project folder. |
| `routine` | Optional. Id of the scheduled task, such as `trig_01ABC`, so `runner/fire.sh` can start it. |
| `run_connector` | Optional. Name of the claude.ai connector whose `run_now` tool starts a run, so the claude.ai page writes an item within a minute of its approval. See [`integrations/slack/worker.md`](integrations/slack/worker.md). |
| `sources[].id` | Name for the source. Cursors are stored under it. |
| `sources[].type` | Name of the tool, such as `slack`. |
| `sources[].reader` | Integration name, such as `slack`, or a path inside the project folder. |
| `sources[].how` | Instructions for the agent to read through a connector instead. |
| `sources[].secret` | Env var that holds the token. |
| `sources[].channels[].id` | Exact channel ID, case-sensitive. Names like `#general` are not accepted. |
| `sources[].channels[].feeds` | Destination ids this channel may write to. |
| `sources[].channels[].private` | `true` for chats that mix work and personal talk. |
| `destinations[].type` | Name of the tool. The review page colours items by it. |
| `destinations[].guide` | Integration name, such as `attio`, or a path inside the project folder. |

Other keys on a destination, such as `team` or `repo`, are read by its guide. Other keys on a source or a channel are read by its reader. Keys are case-sensitive.

</details>

<details>
<summary><b>Repo layout</b></summary>

```text
AGENTS.md                instructions for the agent: setup and a run
RULES.md                 what a proposal is and its JSON shape
connector/check.py       finds and checks project configs
server/mcp.py            MCP server: reads, proposals, approved writes
integrations/            readers, guides, review stores, recipes
ui/review.html           review page and run log
ui/named.py              the review page with a project's name
runner/                  run prompt, run scripts, permissions.py
.claude/                 skills and the write check
projects/                your project folders, ignored by git
projects-example/        an example project to copy
scripts/release.sh       makes a release
```

</details>

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md), and report security problems as [SECURITY.md](SECURITY.md) describes.

- Keep this repo generic: no real company names, IDs, people or links. Those belong in `projects/`, which git ignores.
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org): `fix:` for a bug fix, `feat:` for a feature, `feat!:` for a change that breaks existing setups.
- Agents working on the repo should read "Changing this repo" in [AGENTS.md](AGENTS.md).

Versions follow [semantic versioning](https://semver.org). [release-please](https://github.com/googleapis/release-please) writes the [changelog](CHANGELOG.md) from the commit messages. `scripts/release.sh` opens the release pull request, and `scripts/release.sh publish` makes the release after it merges.

## License

[MIT](LICENSE)

The banner uses [Andromeda Galaxy (black background)](https://commons.wikimedia.org/wiki/File:Andromeda_Galaxy_(black_background).png) by Andrew Z. Colvin, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). We cropped and blurred it and added text. The banner image (`docs/banner.jpg`) is shared under the same license.

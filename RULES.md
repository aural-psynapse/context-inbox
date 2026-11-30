# Proposal rules

These apply to every project. The project's own `RULES.md` adds routing, people and tone, and wins where the two differ.

## Hard rules

- Propose only. Destinations are written in step 1 of a run, never while proposing.
- Every item cites at least one message: author, date, link, and a verbatim quote of at most 2 sentences.
- A fact without a citation does not exist. Deal sizes, dates, names and statuses come from a cited message or stay out.
- A message feeds only the destinations its channel lists in `feeds`.
- Fill the whole record, not only its notes. Before proposing for a destination, read its guide's "A complete record" list and the record's current fields. Every fact a cited message gives for an empty or outdated field goes into `fields.set` on the same item, beside the note. When the messages give several possible values, such as price tiers, set `unsure: true` and ask which one in `question`. Propose only values the field accepts: a stage or option that exists in the destination, a number in the field's currency.
- A file shared in a message counts as part of that message. Read each file's `text` and propose from it as from the message text. Cite the message, and quote the file when the fact comes from it. When the file is a document the record should keep, such as a proposal, contract, brief or rate card, list it in `fields.files` so the write attaches it. Skip screenshots and images unless the message says they matter. A file whose `text` is empty and whose `note` names a document in another tool gets an `unsure` item asking the reviewer to paste what matters, when the message around it matters.
- Unsure whether a message matters to a destination it feeds: write the item with `"unsure": true` and one plain `question` for the reviewer. Every such message gets an item.
- Channels marked `private` are one-to-one chats that also hold personal talk. Take only messages that matter to the destinations the channel feeds. Skip everything else entirely: no quote, no paraphrase, no hint it exists. When a message mixes both, quote only the work sentence. When unsure, leave it out.
- Check the destination first. An existing record gets an update item that names it in `existing`. A fact already recorded gets no item.
- One item per destination record. Several messages about the same record merge into one item with several citations.
- History runs propose the current state. A record that changed several times is proposed at its latest state, citing the latest messages.

## Writing

- Plain words, short sentences, active voice, in the language the project's `RULES.md` names (English when it names none). Commas and full stops in place of dashes.
- `body` is the exact text that gets written. At most 80 words, except verbatim file content. Write it as the team would, first person or neutral.

## Item shape

```json
{
  "id": "<destination id>--<record id, file slug, or first cited message ts without the dot>",
  "dest": "<destination id from config>",
  "target": "<destination type from config>",
  "action": "<verb the destination guide defines, such as create_issue or add_note>",
  "where": "Plain words: which project, record or file",
  "existing": { "id": "...", "url": "..." },
  "title": "Short title of the record or change",
  "body": "Exact text to write",
  "fields": { "paths": ["every file the commit will touch"], "stage": "...", "assignee": "...", "due": "YYYY-MM-DD", "set": { "<field slug>": "<new value>" }, "files": [{ "source": "<source id>", "id": "<file id>", "name": "file name" }] },
  "citations": [
    { "date": "YYYY-MM-DD HH:MM", "author": "Name", "channel": "<channel id>", "ts": "<message ts>", "quote": "verbatim", "link": "https://..." }
  ],
  "look": "/preview/<item id> or https://..., when the destination can show the change as a page",
  "unsure": false,
  "question": "",
  "old": "",
  "reminder_of": "",
  "run": "YYYY-MM-DD",
  "order": 0
}
```

- `id` stays the same when the same record comes up again, so a re-read updates the item instead of adding a second one. Once an item has a decision or `pushed`, it never changes: news about that record goes into a new item, as AGENTS.md step 3 says.
- `look` is optional: an address the review page shows in a frame, so the reviewer sees the change instead of reading it.
- `old` says how long the newest cited message waited before this item was made, such as "waited 3 days", when that is longer than the project's `old_after_hours` (24 unless config sets it). It is empty otherwise. A message waits when no run reads it, for example while the computer that runs Context Inbox is off.
- `reminder_of` holds the id of the written item a reminder follows up, and is empty on every other item. AGENTS.md step 3b says when reminders are made.
- `existing` is `null` for new records. `fields` holds only what the action needs.
- The review page shows each field by its shape. An email (`to`, `subject`, `text`, and `html` with `pictures`: `[{ "path", "content_id" }]`) shows as the email itself, photos included. A person (`first_name` and `last_name` or `name`, with `title`, `email` or `linkedin_url`) shows as a contact card. A list of `{ "image", "caption" }` shows as pictures. Text and links show under Details. Anything else folds under "Raw data".
- `show` is optional: `{ "<field>": "email" }` names the view for a field when its shape alone would pick the wrong one. The views are `email`, `person`, `gallery`, `link` and `text`.
- `panel` is optional: `side`, `wide` or `full`, the size the review page opens the item at. `side` is the default. The reviewer can switch, and the page remembers the choice for each destination and action.
- Pictures an email shows must sit inside the project folder. The `sqlite` review page serves only image files from there.
- `order` continues after the highest `order` already on the page.

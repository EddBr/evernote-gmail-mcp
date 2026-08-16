---
name: mail-to-notebook
description: Collate a group of related emails from AOL Mail into a structured set of Evernote notebooks — a summary notebook plus one notebook per domain, each holding an explainer digest and the original source emails. Use when the user wants email scattered across their inbox gathered into one place about a topic, trip, project, purchase, event, or move. Triggers on "put my <topic> emails into Evernote", "make me a notebook for <trip>", "collate <topic> from my email".
---

# Mail to Notebook

Turn a scattered set of AOL Mail messages into a small shelf of Evernote notebooks with a navigable summary at the front.

## Output shape

Evernote's only real container is the notebook, and notebooks do not nest. So a topic becomes **several sibling notebooks sharing a name prefix**, which sort adjacently and can be collected into a stack by hand.

```
California Trip 2026 — 📋 Summary            ← the front door, one note
California Trip 2026 — ✈️ Flights             ← explainer + its references
California Trip 2026 — 🎟️ Startup School      ← explainer + its references
California Trip 2026 — 🤝 Meetings & Events   ← explainer + its references
California Trip 2026 — 🚕 Ground              ← explainer + its references
```

Inside each section notebook, two kinds of note:

| Layer | Purpose | Naming |
|---|---|---|
| **Explainer** | One per section. Facts extracted and combined from several emails, plus a list of the references behind it. | `✈️ Flights` — emoji first so it sorts above the references |
| **Reference** | One per source email, or per collapsed reply chain. Verbatim archive, lightly cleaned. | `Source — Delta booking confirmation (2026-01-14)` |

The summary names the section notebooks. Each explainer names its references. Nothing points upward — keeps the graph acyclic and readable.

**Stacks cannot be created over the API.** `create_notebook` takes only a name, `rename_notebook` only renames, and `move_notebook` moves between Spaces, not stacks. The shared prefix is what does the grouping. Tell the user at the end that dragging one notebook onto another in the app makes a real stack — one manual step, and the only one.

**Spaces are usually not an option either.** `create_notebook` accepts a `workspaceId`, but there is no `create_space` tool, so you can only use a Space that already exists. Call `search_spaces` once; if it returns nothing, use plain notebooks and do not mention Spaces again.

## Hard rule: never write before approval

The user approves the email list before *anything* is created in Evernote. Evernote's own MCP guidance says to treat write actions as reviewable automation, and a wrong note is annoying to clean up by hand. No exceptions, even when the match set looks obvious.

## Phase 1 — Scope

Discover the mail tools first — do not assume tool names:

```
ToolSearch("+aol search emails")
```

Turn the user's plain-English topic into **several** searches, not one. A single search always misses things. Sweep from independent angles so a miss on one axis is caught by another:

- **By sender** — `search_in: "FROM"` with airline, hotel, embassy, and aggregator domains as terms
- **By keyword** — `terms: ["booking reference", "confirmation", "itinerary", "appointment"]`, which are OR'd
- **By date window** — omit `terms` entirely and pass only `since`/`before` to see everything in the period
- **By attachment** — `has_attachment: true` narrowed to the window; tickets and visa letters arrive as PDFs

Add `exclude: ["unsubscribe"]` to any keyword sweep. It is the best single noise filter available — transactional mail rarely carries an unsubscribe link, marketing almost always does.

Run the searches in parallel. See `references/domains.md` for per-topic checklists and the full IMAP search grammar.

**Five things about this mailbox that Gmail habits get wrong:**

**`search_in: "ALL"` means from/subject/body — not "every message."** It is a field selector, not a scope. To match everything in a window, omit `terms`.

**Matching is plain substring, with no wildcards or operators.** There is no `from:*.gov`. A domain sweep is `search_in: "FROM"` with `terms: ["embassy.gov"]`, and partial domains match, so `["airline.com"]` catches every subdomain sender.

**`before` is exclusive, `since` is inclusive.** To cover March, pass `since: "2026-03-01", before: "2026-04-01"`.

**Sweep `folder: "*"` at least once.** Unlike Gmail's single archive, AOL scatters mail across folders, and filters may have filed the confirmation you need. This includes Trash and Bulk Mail — worth searching, but if a match surfaces from either, say so in the proposal table. A booking confirmation sitting in Bulk Mail is itself information.

**There are no threads.** Deduplicate on `Message-ID`, which every result block carries. Then collapse near-duplicates by subject: a reply chain arrives as several separate messages, and the last one usually contains all the earlier text quoted. Prefer the latest, and note in the reference note that it supersedes earlier copies.

Results are capped by `count` and the tool says so when it truncates. If you see that, narrow the window rather than blindly raising the cap — a sweep that returns 100 marketing emails is the wrong sweep.

**Capture the handle** (`folder:uid`) for every candidate as you go. Every later phase addresses messages by handle.

## Phase 2 — Propose

Show the candidates as a table before touching Evernote:

```
#   Date        From                      Subject                       Folder      Why matched       Att.
1   2026-01-14  noreply@airline.example   Your trip confirmation NYC    INBOX       flight · booking  2 PDF
2   2026-01-20  no-reply@embassy.example  ESTA application approved     Bulk Mail   visa · keyword    —
3   2026-02-02  deals@airline.example     Save 30% on your next flight  INBOX       sender only ← weak
```

Rules for this table:
- **Flag weak matches explicitly.** Row 3 above is marketing noise. Say so — do not silently include it and do not silently drop it.
- **Show the folder.** Row 2 was filed into Bulk Mail by a filter; the user probably wants to know their embassy mail is being junked.
- **Say what you searched**, so gaps are visible. "I searched the airline and the embassy by sender, swept all folders for 'booking reference', and checked attachments across Jan–Mar. I did not find hotel bookings — is accommodation booked?"
- Ask the user to strike rows by number. Then proceed.

If the sweep found nothing, say that plainly and ask for a sender or date hint. Do not create empty notebooks.

## Phase 3 — Plan

Propose the notebook set and which section each email lands in. Keep it to one screen. The user may rename sections, move rows between them, or drop notes here.

Aim for **three to six sections**. Fewer and the split is pointless; more and the sidebar fills with near-empty notebooks. A section with only one reference should usually be folded into a neighbour.

Check for a prior run before creating anything:

```
search_notebooks(query: "<event prefix>")
search_notes(query: "tag:\"mail2en/<slug>\"")
```

If notebooks already exist, offer three options — **add only new notes** (default), **replace them**, or **create alongside with a suffix**. Never silently duplicate.

## Phase 4 — Write, pass one

Create the containers and the content notes, but **not** the summary yet.

1. `create_notebook` once per section, plus one for the summary — all sharing the prefix.
2. For each source email → `create_note` in its section notebook, then fill it.
3. For each section → `create_note` for the explainer, then fill it.

Four things matter here.

**`create_note` makes an EMPTY note.** It takes no body. Add content with `edit_note(noteId, mode: "append", content: ...)` afterwards. Budget two calls per note.

**Write real ENML, not escaped ENML.** `content` is an XML fragment: send `<p>Hello</p>`, not `&lt;p&gt;Hello&lt;/p&gt;`. Escape only genuine `&` and `<` *inside text* — `Flights &amp; Routing`. Getting this backwards is the single easiest way to ruin a run: every note silently stores your markup as visible text and renders as `<p><b>From:</b>` on screen. The server accepts it without complaint. **Fill one note first, `get_note` it, and confirm the body comes back with real tags before writing the other twenty-six.**

**Capture every returned identifier.** Keep a running map of `title → noteId` as you go. Pass two cannot work without it, and re-creating notes to recover IDs makes a mess.

**Tag every note** with `mail2en/<slug>` (e.g. `mail2en/us-trip-2026-03`). Pass `tagIds` directly to `create_note` rather than tagging afterwards. Because the sections are spread across several notebooks, this tag is the *only* thing that unifies them — it is what makes re-runs safe and lets the user bulk-delete a bad run with one search. Create it once with `create_tag`.

**Attachments** — visa letters, tickets, receipts — transfer in five steps, per file:

1. `list_attachments(handle)` for the exact filenames.
2. `save_attachment(handle, filename)` → returns `path`, `md5`, `sizeBytes`, `mimeType`.
3. `start_attachment_upload(noteId, hash: md5, sizeBytes)`. If it comes back `alreadyUploaded: false`, do the two-step GCS resumable upload reading from `path` — bytes go disk-to-storage and never enter the conversation, which is why `save_attachment` returns a path rather than the file itself.
4. `finalize_attachment(...)` with the same hash and size, plus `mimeType` and `filename`.
5. `edit_note` to splice the returned `<en-media>` tag into the note's ENML.

Step 5 is the one that gets skipped. `finalize_attachment` registers the resource on the note but does **not** put it in the body — miss the `edit_note` and the file is attached yet invisible.

If an attachment cannot be transferred, do not fail the run: note the gap in the note body ("2 PDFs not transferred — see original email") and report it at the end.

**Moving notes** (e.g. reorganising a prior run) is capped at **5 notes per `move_notes` call**. Batch accordingly.

## Phase 5 — Write, pass two: the summary

Only now, with the identifier map complete, create the summary note in the summary notebook.

**Why the ordering is forced:** an Evernote internal link needs the target note's identifier, which only exists after that note is created. A summary written first can only name notes, not link them. That is the whole reason this is a two-pass skill.

**Check what you actually have before writing links.** Inspect `create_note` and `get_note` output. If they return only a GUID and no URL — which is the current behaviour — then **do not fabricate an `evernote:///` or `https://evernote.com/shard/...` link from a guessed scheme.** Reference notes by exact title instead and say so in the report. A title the user can search beats a link that 404s.

Summary note structure:

```markdown
# US Trip — March 2026

**Dates:** 12–24 Mar 2026 · **Route:** LHR → JFK → SFO → LHR
**Status:** ESTA approved · Flights booked · Hotels booked

## At a glance
| | |
|---|---|
| Outbound | <flight>, 12 Mar 09:15 LHR → 12:05 JFK, ref <PNR> |
| Return   | <flight>, 24 Mar 18:40 SFO → 12:30+1 LHR |
| ESTA     | Approved 20 Jan, valid to Jan 2028 |

## How this trip is filed
Five notebooks, all prefixed `US Trip 2026 —`. Each holds one explainer and its references.
- 📋 Summary — this note
- ✈️ Flights — explainer + 6 references
- 🛂 Visa & Entry — explainer + 2 references
- 🏨 Accommodation — explainer + 3 references

All notes carry the tag `mail2en/us-trip-2026-03` — search it to see the whole trip at once.

## Open items
- [ ] No travel insurance found in email — confirm cover
- [ ] Return leg seat not selected
```

If one decision in the correspondence turned out to be load-bearing — a fare rule dodged, a fee declined, a booking rescued — give it its own short section. That is the part worth re-reading in a year.

The **Open items** section is the most valuable part. Populate it from what the sweep *failed* to find — missing insurance, an unbooked leg, a visa with no approval email, a correspondence that stops without an outcome. Gaps are what the user actually needs to see. Never leave it empty just because everything found looked fine; if there genuinely are no gaps, say "nothing outstanding found".

## Phase 6 — Reminders

Open items are prose; they get read once and forgotten. Anything with a **date attached** should become a real Evernote task, so it surfaces in the user's Tasks view long after the notebook is closed.

Add a `⏰ Reminders` section to the summary note and hang the tasks off it.

**What earns a reminder.** Only things that expire, lapse, or need chasing:

- **Credits and vouchers with an expiry** — a cancelled flight held as airline credit, a conference perk, a refundable deposit. Airline credits typically expire 6–12 months from the *original purchase*, not the cancellation; say which basis you used.
- **Unredeemed benefits** — compute credits, subscription grants, membership perks mentioned but never confirmed as claimed.
- **Charges to verify** — a duplicate-looking payment, a "payment failed" mail next to a receipt, a pre-authorisation never settled.
- **Documents with a validity window** — ESTA, visa, passport, insurance. If the sweep found no approval email at all, the reminder is to locate the document *and* diarise its expiry.
- **Anything the correspondence promised but never closed** — a refund "in 10 working days", a reissue quote left open.

**What does not.** A meeting that simply didn't happen, a gap with no deadline, a preference. Those stay in Open items. A reminders list that includes everything is a reminders list nobody opens.

**Mechanics.** `create_task` takes only a `label` and placement — it does **not** accept a due date. Set `dueDate`, `priority`, and `dueDateUIOption` in a follow-up `update_task` call using the returned `taskId`. Create the first task with `mode: "after"` anchored on your Reminders heading to mint the group, capture `taskGroupNoteLevelId` from the response, then pass that id for every subsequent task so they land in the same checklist.

**Create tasks one at a time.** Firing several `create_task` calls at the same group concurrently returns `Internal error` for some of them. They are safe to retry — a failed placement creates nothing — but serialise them and you avoid the problem entirely.

Pick due dates that leave room to act: well before a credit expires, and within days for a charge that needs checking against a statement. Put the deadline in the label where one is known, so the task reads correctly out of context.

## Phase 7 — Verify and report

Verify, but know that **a brand-new notebook or tag may not be searchable for a while** — Evernote's index lags behind writes. If `search_notes(query: "tag:\"mail2en/<slug>\"")` returns zero, do not assume the run failed and do not rebuild anything. Confirm with `get_note` on a sample instead, checking `notebookId`, `tags`, and that `content` holds real ENML. Report the count from your identifier map, say which notes you verified directly, and tell the user the tag search will populate shortly.

Then report:

- The notebook set and note count per section
- The one manual step: drag the notebooks together into a stack
- Anything skipped, and why (attachments not transferred, emails the user struck)
- Whether links are real links or titles
- The reminders you set, with their due dates — and say plainly which deadlines you *inferred* rather than read off an email, so the user can correct a wrong one
- The open items

## Sensitive content

This skill copies passport numbers, visa details, booking references, and addresses into Evernote. That is usually the point — but say so once, at the proposal step, when the emails contain identity documents.

Default to **excluding** scannable credentials even when the user has not asked: entry QR codes, Apple Wallet passes, boarding-pass PDFs and images. They are useless once the date has passed and are the worst thing to leave lying in a synced note. Record that the ticket existed and where the original lives.

This rule has teeth now that attachments genuinely transfer — an unexamined run really will copy a boarding pass into a synced note, so decide per file before calling `save_attachment`, not after.

If the user asks for redaction, keep the note and mask the digits. If they ask you to keep references, keep them. Either way state the decision once in the report — do not make it for them silently in either direction.

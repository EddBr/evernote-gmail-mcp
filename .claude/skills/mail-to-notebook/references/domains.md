# Domain checklists and AOL search grammar

Sweep checklists for the Phase 1 scope step. The point of a checklist is to surface what is *missing* — an unticked line becomes an "Open item" in the summary note.

## Trip

| Domain | Senders to try | Keywords |
|---|---|---|
| Flights | airline domains, `booking.com`, `expedia`, `kayak`, `skyscanner` | booking reference, e-ticket, itinerary, check-in, boarding pass, PNR |
| Visa / entry | `*.gov`, `*.gov.uk`, embassy, consulate, `esta`, `vfsglobal` | ESTA, visa, appointment, biometrics, approved, application number |
| Accommodation | `airbnb`, `booking.com`, hotel chains | reservation, check-in, confirmation number |
| Ground transport | `uber`, rail operators, car hire | pickup, rental agreement, transfer |
| Insurance | insurers, bank (packaged cover) | policy number, certificate, cover |
| Health | clinics, travel health | vaccination, prescription |
| Money | banks, `wise`, `revolut` | travel notification, foreign transaction |

Passport expiry is a classic gap — often no email exists at all. Flag it as an open item when the trip needs a visa.

## House move

Conveyancer, mortgage offer, survey, removals quote, utilities (open + close), council tax, broadband, mail redirection, insurance.

## Major purchase

Order confirmation, payment receipt, delivery/tracking, warranty registration, installation, returns window (note the deadline date explicitly).

## Event / conference

Registration, ticket, schedule, venue and travel, accommodation block, speaker or attendee correspondence.

## AOL search grammar

There is no query string. `search_emails` takes structured arguments and builds
IMAP criteria from them:

```python
search_emails(
    terms=["delta", "united", "american airlines"],  # OR'd together
    search_in="FROM",          # ALL | FROM | SUBJECT | BODY — a field, not a scope
    since="2026-01-01",        # inclusive
    before="2026-04-01",       # exclusive
    exclude=["unsubscribe"],   # each one AND'd as NOT
    has_attachment=True,       # filters after fetch; correct but not cheaper
    folder="*",                # every folder, Trash and Bulk Mail included
    count=50,                  # 1–100; the tool says when it truncates
)
```

Translating the Gmail habits:

| Gmail | Here |
|---|---|
| `from:delta.com` | `terms=["delta.com"], search_in="FROM"` |
| `subject:(booking OR confirmation)` | `terms=["booking", "confirmation"], search_in="SUBJECT"` |
| `has:attachment` | `has_attachment=True` |
| `filename:pdf` | no equivalent — filter by reading `list_attachments` |
| `after:` / `before:` | `since=` / `before=`, ISO dates |
| `{a b c}` | `terms=["a", "b", "c"]` |
| `-unsubscribe` | `exclude=["unsubscribe"]` |
| `in:anywhere` | `folder="*"` |

What has no equivalent at all: wildcards, `list:`, `label:`, `is:read`, and
sorting by relevance. Matching is plain case-insensitive substring, and results
come back newest-first per folder.

Three habits that pay off:

- **`exclude=["unsubscribe"]` cuts most marketing.** Genuine transactional mail rarely carries an unsubscribe link; promotional mail almost always does. Best single noise filter available.
- **Widen the date window past the obvious.** Bookings are often made months ahead, and amendments arrive after. A window that spans only the trip dates misses the booking that created it.
- **Search partial domains.** Substring matching means `terms=["airline.com"]` catches `noreply@mail.airline.com` and `booking@airline.com` alike — no wildcard needed. It also means short terms over-match: `["ba"]` hits every message containing "ba" anywhere.

## Cleaning email bodies for source notes

Strip before writing a source note: tracking pixels, unsubscribe footers, "view in browser" headers, social icon rows, legal boilerplate, repeated quoted reply chains.

Keep: booking tables, reference codes, dates and times with timezones, addresses, contact phone numbers, QR/barcode images (they are often the actual ticket).

When an email is mostly a styled HTML template, extract the facts into a clean table rather than preserving the layout. When it is plain prose, keep it close to verbatim.

# Domain checklists and Gmail query grammar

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

## Gmail query grammar

```
from:delta.com                        sender domain
subject:(booking OR confirmation)     subject terms
has:attachment filename:pdf           attachments by type
after:2026/01/01 before:2026/04/01    date window
{delta united "american airlines"}    OR across braces
-unsubscribe -"special offer"         exclude marketing
list:*                                mailing lists (usually noise)
in:anywhere                           include spam/trash
```

Two habits that pay off:

- **`-unsubscribe` cuts most marketing.** Genuine transactional mail rarely carries an unsubscribe link; promotional mail almost always does. Best single noise filter available.
- **Widen the date window past the obvious.** Bookings are often made months ahead, and amendments arrive after. A window that spans only the trip dates misses the booking that created it.

## Cleaning email bodies for source notes

Strip before writing a source note: tracking pixels, unsubscribe footers, "view in browser" headers, social icon rows, legal boilerplate, repeated quoted reply chains.

Keep: booking tables, reference codes, dates and times with timezones, addresses, contact phone numbers, QR/barcode images (they are often the actual ticket).

When an email is mostly a styled HTML template, extract the facts into a clean table rather than preserving the layout. When it is plain prose, keep it close to verbatim.

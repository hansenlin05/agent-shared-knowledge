# Travel Planning and Travel-Document Production

Set from a cross-border winter city trip (2026-11 planning cycle), after a round of
research on travel-planning industry consensus. Distilled to be reusable for any
city trip, cross-border rail/bus travel, and the documents produced around them.

## 1. Industry consensus (researched 2026-11-28)

Sources: itinerary-planning guides (hetuzhi, people-also-ask), pre-departure
document checklists (yomooo, checklistforge, visaclick). Convergent rules:

- Anchor-first scheduling: lock the most capacity-constrained bookings first
  (fixed-time trains, timed-entry tickets), then schedule everything else around
  those anchors. Fixing sights first and hunting tickets later forces rework.
- One main activity per day, plus light fillers. A full day of distant stops
  burns time in transit, queues and wayfinding.
- Same-area activities on the same day; plan routes with no backtracking.
- Buffers: reserve entry/queue time per segment, keep unallocated slack each day,
  and treat transit times as ranges, not single values. Check each segment:
  previous end + transit + entry preparation must fit inside the reservation
  window. Slack at the end of the day cannot rescue a morning timed slot.
- Re-verify opening hours and closures 1–2 days before each visit; holiday
  schedules override regular weekly schedules (a regular closed weekday may be
  open on a holiday, and vice versa). Do not rely on second-hand guides.
- Prefer transport with high frequency or changeable rules; keep arrival and
  departure days loose; plan luggage storage before the travel day.
- One-page quick-reference itinerary: dates, lodging, transport, bookings,
  order numbers, addresses and phone numbers in one place; printed and digital
  copies stored separately; shared with all travellers.
- Border/customs preparedness: be ready to state purpose of visit, accommodation,
  return transport and funds; carry printed confirmations of bookings.
- Separate the travel authorisations from the entry record. A 10-year B1/B2 visa
  issued to a PRC passport holder needs a valid EVUS enrolment for every mode of
  arrival including land and rail; EVUS is not ESTA and does not replace the visa.
  A separate Form I-94 arrival record is still required at a land border for
  non-US/non-Canadian citizens. Check both, because clearing one does not clear
  the other.
- Advance I-94 enrolment is a 7-day window before arrival, not an arbitrary
  "at least 7 days in advance" deadline. A prepaid provisional I-94 does not
  guarantee admission; CBP finalises the record at the port of entry. After
  entry, retrieve the actual I-94 online and check the admitted-until date and
  class of admission. Land departure may not be recorded automatically for a
  non-Canadian citizen, so keep tickets and entry stamps as exit evidence.

## 2. Itinerary planning practice

- Non-changeable, already-paid transport (e.g. issued train tickets) is the
  skeleton. Cancel-and-rebook is not a plan; schedule around what is paid for.
- Walk-in-only restaurants: arrive shortly before opening; the queue is shortest
  at opening. List same-area backups with addresses in the plan.
- When a timed-entry activity follows an uncontrollable queue (walk-in dining),
  insert a skippable stop between them; it absorbs overrun without moving the
  timed slot. Prefer slightly earlier timed slots over later ones.
- Weather-dependent activities (open-air decks, viewing platforms): do not
  prepay. Mark them "decide on the day by weather/visibility", check same-day
  ticket availability online in the morning, and define where the freed time
  goes if skipped. Note which part of the attraction is outdoor vs indoor —
  an indoor level keeps value in bad weather; only the open-air part depends
  on the sky.
- Holiday opening hours must be read from the venue's official holiday table,
  which overrides the regular weekly table.
- On the departure day of a multi-night stay, do not route back to the hotel:
  check out with luggage, confirm storage at the day's destination in advance,
  and go directly from there to the departure station.
- Late-evening arrivals need the final leg home planned in advance (transit
  cutoffs, taxi availability at the border/after customs).
- Cross-border shopping: keep receipts together for inspection; know the duty
 -free allowance and the length-of-stay threshold that sets it; both directions
  of cannabis transport stay illegal regardless of local legality.
- Keep a working document (not a deliverable) recording final decisions, their
  reasons and excluded options, so a future session can reconstruct why.
- When a multi-round research archive holds decisions later superseded by a paid
  or issued booking, put the current decision record at the top with a clear
  archive declaration, delete the obsolete decision blocks, and keep source
  quotes and audit evidence. A retired conclusion left in the body can be
  revived by a later reader.

## 3. Travel-document production

- Two-layer document set: a detailed version (page count free) for planning, and
  a pocket quick-reference version with a hard print ceiling (count sheets × 2
  for double-sided). The ceiling is a hard constraint; verify after every edit.
- A one-page English overview prepared for border/customs inspection: purpose of
  visit, traveller and visa/passport table with blanks to fill, itinerary
  summary, accommodation with phone, cross-border transport with booking number,
  return plan. Facts only, no revision history, no marketing tone.
- Customs-facing documents may carry project-specific exclusions (topics the
  traveller does not want to present at the border). Record such exclusions in
  the working document and enforce them on every future sync.
- Generate documents from a single markdown source with a script; never edit
  generated docx in place for content changes (see `03_pitfalls/PITFALLS.md`).
  Verify page counts by converting to PDF and counting pages, and spot-check
  rendered pages visually.
- Deliverable travel documents state the current plan as fact: no "removed X",
  "changed from previous plan" annotations (see `00_preferences/PREFERENCES.md`).
- Status fields such as fees paid, tickets issued and bookings confirmed must
  agree across every deliverable and the working document. Scan all versions for
  the status term before finishing: a quick-reference card or a customs overview
  that says a fee was prepaid while the working document still lists it as a
  todo is a live contradiction.
- Put navigation-ready addresses (street addresses, station names, phone numbers)
  in a dedicated table; travellers copy-paste them into maps or dial them.
- Meal plan as a table: slot → first choice with address and hours → backup.
  Mark which bookings are unnecessary (walk-in), optional, or mandatory.

- When someone claims a travel document is "no longer needed", treat it as a hypothesis: enumerate the official changes in the last 12 months that could be misread (fee changes, preclearance, app renames, paper-form removal, stamp policy, nationality exemptions) and check each against first-party sources before accepting or rejecting it.
- Border paperwork has two separate layers: the admission record itself (e.g. I-94) and the proof of it (paper stub, passport stamp, electronic lookup). Retiring the proof does not retire the record; make that distinction explicit in traveller-facing documents.
- State advance-application windows with the authority's original preposition: "within/up to N days before" is not "at least N days before". Quote the exact wording in the source list so a later session can catch a reversed direction.
- For a regenerated document set, proof in three passes: source lines missing from the new file (only planned edits allowed), generated docx versus its markdown unit by unit, and page count plus a policy-specific scan (forbidden topics, status fields). Record the expected diff count so an accidental omission cannot hide among intentional changes.

- Check BOTH ends of a cross-border itinerary. Re-entry into the home country is a separate requirement from admission to the destination: a permanent resident returning by commercial carrier (train, bus, ship, plane) must usually present a valid PR card, while a visitor must hold a valid visitor visa. Private-vehicle rules differ. Do not let a passport-only checklist imply that the return leg needs no document.
- When a traveller's status is written as "PR / visitor" in an existing document, treat the ambiguity as a blocker, not as two acceptable cases. Confirm the status before writing any return-leg requirement into a deliverable.
- Verify the current form number for money declaration, not just the threshold. Currency-reporting forms are renamed over time (e.g. FinCEN 114 to FinCEN 105), and the threshold may apply to the whole group rather than per person; quote the official sentence for both.
- For evidence-first research logs, keep a per-claim table mapping each fact to its exact English quote, URL, publication date and a confidence tag (direct fetch vs search-indexed official page vs third party). A later session can then audit a single line without re-running the whole search.

- A traveller's Canadian status must be identified precisely before writing return-leg requirements: permanent resident, visitor and study permit holder are three different regimes. A study permit is not a travel document; re-entry normally requires a valid passport plus a valid visitor visa or eTA, with a narrow waiver when the traveller only visited the US and returns within the authorized stay. Never fill an ambiguous "PR / visitor" field with a guessed status: ask and then propagate the answer to every deliverable, including the border overview.
- When a traveller confirms a visa is in the new passport, remove the earlier "carry both old and new passports" contingency from all documents rather than leaving both instructions side by side; keep the superseded assumption only as an explicitly marked exclusion in the audit log.

- For a research log that must be auditable, put the source links and verbatim English quotes at the BOTTOM of each claim block, not only in a single consolidated source list at the end. A standard block: `**Sources and English originals**` → bullet with source name, full URL, evidence grade → blockquote with the exact source sentence. Where a table already embeds English quotes in a column, add the links below the table rather than duplicating the quotes.
- Mark blocks that have no external source explicitly ("no English original: source is a user screenshot / booking email / analysis derived from earlier blocks / unverified"). An empty citation section looks like an omission; an explicit reason makes the audit pass.
- Rail baggage planning differs from air: Amtrak allows one personal item plus two carry-ons per passenger with per-item size/weight caps, and checked baggage exists only on equipped trains and stations. Verify the specific train number before recommending checked luggage; a station showing "checked baggage service available" does not prove every train on that route accepts bags. For a short cross-border trip, carry-on-only is usually the lower-risk plan.

- Rail arrival lead time is station- and direction-specific, not one global number. An operator's general rule may be 30 minutes before departure (60 with baggage or ticketing help), while a preclearance station can require 60 minutes and close gates 25 minutes before departure, and another station may close gates 5 minutes before. Read both the border-crossing page and the specific station page, quote both, and state which side performs immigration: if it happens on arrival, the origin station does not need the preclearance buffer. Station pages can add details absent from general guidance (assigned seating, ticket shown at the gate); include them when justifying the buffer.

- When a traveller drops a planned stop, propagate it to every deliverable and to budgets, phone lists, address tables, luggage notes and priority rules, then re-verify generated files unit by unit. In the working research log, retire earlier conclusions with a top-level declaration instead of deleting their source quotes, so the audit trail survives without reading as current guidance.

- Do not anchor the single main activity of a day on a venue whose holiday status is contested between its official page and third-party guides. A contradiction does not decide which side is true, but it does decide risk: if the anchor may be closed, swap to a venue with an unambiguous official "open every day of the year" statement and demote the contested venue to an optional stop pending same-day confirmation. Venue ambiguity is resolved by reading the official page again 1–2 days before, not by betting the day on it.

- Personal pre-requisite actions with a deadline window (e.g. an in-person registration that must be done within 48 hours of the visit) must appear as an explicit row in the day's timeline at the moment the traveller is physically nearby, not only in a separate to-do list. A to-do line without a time slot is routinely skipped on execution day.

- A traveller's recollection of how a venue worked on an earlier trip is a hypothesis about the past, not a current rule. When they say "last time I just walked in / waited a short time", check whether the venue has since remodelled or changed its access model (queue to reservation, walk-in to timed entry, menu or hours changes). Confirm the current mechanism from the venue's own announcement and quote the change date. Keep the old experience in the record as context for why the expectation exists, but write the current procedure into the plan.
- Venues can publish two different advance-booking windows at different times (e.g. an opening announcement says 48 hours while the current merchant page says two weeks). When both require the same in-person action, record the conflict, state the shared invariant that actually drives the plan, and avoid letting one number silently overwrite the other during a later edit.

## 4. Document layers, hard-deadline chains and time effects

Migrated here from `06_design/CREATION_RESEARCH.md`, where travel-document structure had drifted into a design file. This is the single home for this topic.

- Maintain one itinerary in four layers: a decision-and-rationale record (the single source of truth: final decisions, key evidence, rejected options and why), a detailed version (day-by-day timeline plus source index), a quick-reference version (bookings, hard deadlines, daily main line, addresses and phone numbers), and a research archive (verbatim quotes, conflict rulings, missing-evidence list). Deliverables state only the current plan; dropped items leave no trace in deliverables, and their rationale stays in the decision record.
- Build the schedule from the hard-deadline chain first: official minimum arrival time, gate-closing time, last usable transport, opening windows. List "recommended" and "last usable" separately; the last-usable value is a fallback only and does not go into the planned time.
- Tag every item with its action type: must book / walk-in only / self-registration in advance / free with no ticket / weather-dependent same-day decision. "Can be booked" and "must be booked" are different execution meanings and must not be conflated.
- Classify time effects into three kinds: unique window that cannot be dropped, no unique window so droppable, and shrinkable but not removable. "Closed that day" means unavailable, not droppable. Reserve queue and entry buffers for non-droppable items, and name one explicitly skippable item as the flexibility.
- Do not preset weather-dependent items as confirmed. Write both a clear-weather and a rain branch with a budget placeholder, and decide on the day whether to buy tickets.
- Audit luggage dependencies as a separate route check: do not plan a mid-route luggage drop until the drop-off is confirmed by the operator. Carry it and go straight to the next stop instead of doubling back.
- A trimmed version for a specific external audience (e.g. a border-inspection overview showing only part of the itinerary) must record its exclusion rule in the decision record, and every later sync must re-check against that rule so excluded content is not reintroduced from another version.
- Confirm what "page" means before setting a page count: one sheet printed double-sided equals two faces. When maintaining markdown and DOCX as a pair, keep markdown as the single source; after editing, re-render and re-check page count and overflow.

- Corporate-headquarters visits have three different access paths that must not be merged: an official public tour (often exterior and lobby only, explicitly stopping before security), a public open-house slot with timed reservations, and an employee-escort route. When the official page says the tour cannot enter security-controlled areas and the public open day falls outside the trip, an employee escort is the only route into the interior, but its rules usually exist only in internal policy. Treat third-party accounts as corroboration, not a guarantee, and ask the employee to confirm on-duty days, blackout dates, guest count, required guest data, visitor registration deadline, valid ID for foreign nationals, and exactly which areas are accessible. Default the plan to the publicly described space only; never promise office or production-floor access on the strength of the employee's department name.

- When a traveller reverses a stated exclusion (e.g. "we do not want art museums" followed by "let's go to the glass museum"), treat the new instruction as overriding the old one but confirm the placement before editing. If the newly requested venue is already scheduled on a different day and the traveller offers to drop another anchor, enumerate the options explicitly: keep it on the original day with a short visit, move it to the freed day for a longer visit, or attend on both days. Two visits to the same venue on consecutive days is usually a duplicate and should be called out rather than silently accepted.
- When moving a venue between days, check the baggage rule of the new venue on the departure day. A gate that forbids large bags or suitcases but offers complimentary coat check still leaves the rolling-suitcase case unconfirmed; default to hotel storage and state that the coat-check question is unresolved. Also verify the venue's holiday table for the new day before committing: a venue open on a regular weekday may have a shorter holiday window (e.g. 11:00-16:00 on January 1), which must still contain the intended visit plus lunch and the onward transfer.

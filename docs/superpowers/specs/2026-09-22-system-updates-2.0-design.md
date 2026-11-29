# System Updates 2.0 (client document, Sept 2026) — design

Source: `documents/System updates 2.0.pdf` (Swahili). Decisions confirmed with Edward on
2026-09-22: Marketing Staff → RO, Travel → RO, Operations → Administrator; each RO sees only
their own book; university commissions tracked as a per-student ledger.

## Role mapping (labels only — enum values unchanged)

| Enum | New label | Interface |
|---|---|---|
| MARKETING_STAFF | Relations Officer (RO) | RO menu: My Leads, My Students, Follow-ups, Passport & Visa, Enquiries, Communication, My Performance |
| TRAVEL | Relations Officer (Travel) | Same RO menu (+ Applications); still sees every travel record |
| OPERATIONS | Administrator | Company Assets, Company Records, IT Equipment (read-only), Monitoring |
| MARKETING_MANAGER | Marketing Manager | Supervises all ROs (RO Performance, lead distribution) |

## §1 IT: collect and distribute leads
- `POST /leads/distribute {leadIds, officerIds}` (IT, MM, MD). One officer = assign; several =
  round-robin balanced by each officer's open leads. `?unassigned=true` list filter.
- Student Leads page: distribution panel, per-row reassign, status changes, "To student" convert
  (none of these existed in the UI before — leads could only be created).

## §2 Relations Officers
- Own-book scoping (`src/common/scope.ts`): RO → leads where `assignedToId = me`, students where
  `marketingStaffId = me`; detail/update/follow-up endpoints 403 outside the book. RO assistants
  inherit their creator's book. Sub-agent scoping moved server-side too.
- **Bug fixed:** lead conversion wrote the RO into `Student.assignedAgentId` (the sub-agent field).
  Now credits RO → `marketingStaffId`, sub-agent → `assignedAgentId`. Migration `backfill_v2`
  moves existing mis-filed rows.
- Performance: `GET /reports/performance?kind=RO|SUB_AGENT&year=` → leads given, contacted,
  converted students, enrolled (≥ UNIVERSITY_ACCEPTED), travelled. ROs/agents get their own row only.
  `/leads` page = RO Performance; dashboard card for ROs and sub-agents.
- Passport & visa: ROs can edit travel/passport/visa status for their own students.
- `Guardian.occupation`, `Student.previousSchool` / `Lead.previousSchool`; Personal tab editor.
  Website applications already collected these — enquiry → student conversion now carries the
  previous school and creates father/mother guardians with occupation.

## §4 Business Development
- BD (and MM) add sub-agents (`/staff` with role SUB_AGENT, "Add Sub-agent" on /subagents).
  Each sub-agent gets an `agentCode` (AG + 5 chars; existing agents back-filled).
- Website: Agent Code field on /apply, pre-filled from `/apply?agent=CODE`, live-checked via
  `GET /public/agents/:code` (first name only). Enquiry stores `agentCode` + resolved `agentId`;
  conversion credits the sub-agent. Unknown codes are kept and flagged.
- University commissions ledger (`/commissions`, `UniversityCommission`): expected → invoiced →
  received, totals per university and currency. BD + Finance write, MM reads.
- BD may now create/edit MOUs (university contracts); delete stays Finance.

## §5 Administrator
- `CompanyAsset` register (`/assets`, tags AS-YYYY-NNNN). IT hand-outs stay in Equipment,
  which the Administrator can now read.
- `AdminDocument` records (`/records`): company documents + personnel files for employees,
  interns and field workers (with or without a system account), R2 uploads, expiry warnings.

## §6 Admissions
- `/documents` review queue across all students (verify / reject / open).

## Deployment
1. `prisma migrate deploy` — `system_updates_v2`, `backfill_v2` (plus any earlier pending ones).
2. After deploy, on production: move Fanuel Mlumba (MARKETING_STAFF, "Business Development &
   Events") to BUSINESS_DEVELOPMENT if he is the BD officer; create the four RO accounts.
3. Backoffice env (optional): `NEXT_PUBLIC_WEBSITE_URL` for agent application links
   (defaults to https://www.ypitconsultancies.com).

---

## Follow-up: client voice notes, 2026-09-24 (decisions confirmed 2026-09-27)

**1. Four Relations Officers — the Marketing account is one of them.**
`MARKETING_MANAGER` joined `RO_ROLES` (backend `src/common/scope.ts`, frontend `lib/permissions.ts`),
so it gets the RO menu and own-book scoping like Marketing Staff and Travel; label
"Relations Officer (Marketing)". Its manager-only grants were removed — business-dev, partners
(schools/companies), commissions, catalog/universities, sub-agents, monitoring, letters,
applications, payments, invoices, and lead distribution. Documents were opened to every RO instead
(they upload their own students' papers). Overseeing the ROs now sits with IT and the CEO;
`/reports/performance?kind=RO` covers all four RO roles. Sub-agent recruitment is BD-only.

**2. IT captures and hands out leads.** A "Add a lead" row on Student Leads (name, phone, interest,
Relations Officer, source) creates and assigns in one step, keeping the officer selected for a batch.
The existing distribute panel still handles the unassigned queue.

**3. Website CMS (voice note 3).** 118 slots, grouped into per-page tabs:
- **Testimonials** — six stories, each with photo, name, course, university, scholarship badge and quote.
  Data moved to `components/shared/testimonials-data.ts` (a `"use client"` module cannot hand an array
  to a server page — same trap as the programmes list).
- **Site-wide contact details** — address, short address, two phones, email, WhatsApp; read by the
  footer (server) and passed to the Navbar from the root layout.
- **Wording** — homepage About heading/paragraph and the closing call-to-action, so IT/CEO can fix
  copy and punctuation themselves. Long fields render as textareas (`multiline`).
- **Image resizing** (`lib/image-resize.ts`) — every picked image is shrunk to the slot's `maxWidth`
  and cropped to the shape that slot actually renders at (hero 16:9, tiles 4:3, country cards 3:2,
  testimonial photos square, logos uncropped). The uploader shows a preview with before/after size
  and a top/centre/bottom crop choice plus "don't crop", and only uploads on confirmation.

Note: website content changes appear on the next-but-one request after the 60s window
(stale-while-revalidate) — the first request after an edit can still show the old value.

### Relations Officer roster (client, 2026-09-27)

The four ROs are **Faraja Mlumba, Lilian Masine, Yuda Ngao, Elida Nickson**. Wisdom Mwaipape stays
on as a fifth RO (the travel desk). Fanuel Mlumba is *not* Faraja — he becomes the Business
Development officer, matching his department; he owns no leads or students, so nothing needs
reassigning.

| Account | Person | Role | Action |
|---|---|---|---|
| `marketing@` | Lilian Masine | RO (Marketing) | none — becomes an RO on deploy |
| `travel@` | Wisdom Mwaipape | RO (Travel) | none — fifth RO |
| `RO@` | Fanuel Mlumba | Business Development | re-role (plan below) |
| new | Faraja Mlumba | RO | create in Staff → Add Staff |
| new | Yuda Ngao | RO | create in Staff → Add Staff |
| new | Elida Nickson | RO | create in Staff → Add Staff |

`scripts/setup-relations-officers.mjs` audits the roster (no arguments) and applies renames /
re-roles from a plan file (`scripts/ro-roster.json`), dry-run by default. New officers are
deliberately *not* created by the script — make them in the back office so each gets the welcome
email with a temporary password. All three RO role values (MARKETING_STAFF / TRAVEL /
MARKETING_MANAGER) behave identically, so new officers get "Relations Officer (RO)".

Production already had every migration through `system_updates_v2` on 2026-09-22; the
2026-09-24 voice-note work adds no schema changes, so it is a code deploy only.

---

## Finance payment recording — client video feedback, 2026-09-27

Three complaints, all reproducible:

1. **"record not found" when editing fees.** `PaymentsService.update()` read the record with
   `getByStudent()`, which throws 404 when the student has none — and after the finance data reset
   no student had one. It now uses `getOrCreateForStudent()`, so editing bootstraps the record.
2. **Only one fee type per save.** The old form posted a single `{bucket, amount}` to
   `POST :studentId/record`. New endpoint `POST :studentId/record-many` takes
   `{ lines: [{ bucket, fee?, amount? }], receiptNumber?, paymentMethod, paymentDate?, notes? }` —
   `fee` is absolute, `amount` is added to what was already paid. A fee left unset becomes what was
   paid, so the balance never reads negative.
3. **Totals typed by hand.** `totalDue`, `totalPaid`, `balance` and `status` are computed server-side
   on every save, and the new sheet shows them live as Finance types (per-fee balance plus Total
   fees / Total paid / Amount due / resulting status).

Other decisions:
- **One cash-book receipt per payment**, not one per fee type — a line per fee type would read as the
  duplicate entries the client complained about in petty cash. Description lists the split.
- Payment method and date are now on the form (they were hard-coded to bank transfer).
- Guards: paid over an explicit fee → 400 naming the fee type and both amounts; money without a
  receipt number → 422; non-Finance → 403. Fee-only edits need no receipt.
- UI: `PaymentSheet` replaces `RecordPaymentForm`; reachable from "Record Payment" and from a
  per-row "Fees & payments" action (the row passes its record in, so no extra round-trip).

---

## Bank reconciliation rework — finance feedback, 2026-09-29

The backend was already right (the snapshot computes the book balance **up to the statement date**);
the screen was the problem.

| Spec item | What was wrong | Fix |
|---|---|---|
| Date filtering | A confusing Day/Month mode with two inputs; the period table was read-only | **From / To range** + "This month" / "Last month" presets; View re-queries |
| Fetch the period's bank entries | Period rows were fetched unfiltered and filtered in the browser | Server-side `column=bank&from&to`; cash pulled separately for the excluded box |
| Carry over prior months | Unmatched entries sat in a separate all-time list | A second query (`column=bank&reconciled=false&to=<day before From>`) merges them into the register, marked **b/f** |
| Tick off against the statement | Only one-at-a-time buttons, and not on the period table | Checkboxes on every register row, select-all, **bulk** reconcile/undo via `POST /finance/cashbook/reconcile-many`, optional statement ref stored on each line |
| Snapshot the month | The save gate compared the statement against the **all-time** bank balance, so a past month could never reach difference = 0 | Gate now uses the balance **as at the To date** (`summary?to=`), and the statement date defaults to the period end |
| Bank-only | Held, but enforced client-side | Enforced by the query |
| Internal transfers | — | Verified: a petty-cash top-up shows as **one** bank payment in the register (marked "internal transfer (bank side)"); its petty-cash leg appears only in the excluded list |

Verified with June/July/August entries plus a July petty-cash top-up: July filter returned only July
bank rows; the unmatched June receipt carried over; the cash sale stayed out; book balance at 31 July
was 739,950 against an all-time 714,950 (the old comparison), and closing July with 739,950 produced
`difference = 0`; bulk tick-off set and cleared 6-7 rows with the statement ref recorded.

---

## "Record not found" when editing a payment — the *other* edit path, 2026-09-29

The 27 Sept fix addressed the fee-edit endpoint. Finance was hitting a different button: the row
menu ("⋯ → Edit Record") on the payments table, which was wired to `lib/actions/genericActions.ts` —
a leftover **in-memory demo CRUD**. It searched `mockPayments`, so on a live record it always
answered "Record not found.", and where a demo id did match it wrote to a server-memory array that
never reached the database. `/payments/[id]` ("View details") read the same demo array.

The same trap sat on the staff, monitoring, travel, applications, leads and audit-log tables —
which is also what the "can't edit/update names at Staff" report was about.

Fixed:
- `genericActions.ts` and `GenericEditPanel.tsx` **deleted**, so nothing can silently fake a save again.
- `ActionDropdown` now takes real handlers (`viewHref`, `onEdit`, `onDelete`) and renders nothing when
  none are supplied.
- Payments row → View opens the rewritten `/payments/[studentId]` (real record: fee breakdown,
  totals, receipts, notes) and Edit opens the PaymentSheet with its totals computed for you.
- Staff row → View opens `/staff/[id]`; Edit opens the real `EditStaffPanel` (exported for reuse).
- Monitoring / travel / applications rows → View only (their detail pages are real).
- Audit log and lead card → dropdown removed; those detail pages are still demo data.

Verified: `/payments/<studentId>` renders the live record (1,350,000 fee/paid, receipt RCP-EDIT-1),
and saving more fees through the sheet updated totals to fees 5,350,000 / paid 2,350,000 /
due 3,000,000 / PARTIAL.

## Correcting mis-keyed payments + printable finance reports, 2026-09-30

Three items came in: clear/fix wrongly-entered student payments, print invoice / petty cash /
salary slip "kwa kimoja kimoja na kiujumla" (individually and in aggregate), and RO lead
assignment refusing to see newly added officers.

### 1. Correcting payments

The record endpoints only ever *add* money, so a payment typed as 1,350,000 instead of 135,000
could not be walked back — editing the fee left the paid figure standing.

`POST /finance/payments/:studentId/correct` takes **absolute** figures per fee type:

```jsonc
{ "lines": [{ "bucket": "AGENCY", "paid": 135000, "fee": 135000 }],
  "reason": "Typed 1,350,000 instead of 135,000" }
```

- `paid` and `fee` are each optional, but a line needs one of them; `paid: 0` clears the entry
  (and its payment date), `fee` is clamped up to whatever is paid so the balance can't go negative.
- Totals, balance, status and `lastPaymentDate` are recomputed, never typed.
- The **difference** is posted to the cash book as a contra entry (`RECEIPT` when money was
  under-recorded, `PAYMENT` when it was over-recorded) carrying the reason, so the bank
  reconciliation and the audit trail still reconcile. That is why `reason` is required.
- A correction that changes nothing is a 400 with that wording, not a silent no-op.

Front of house: the payment sheet gained a **Correct / clear** tab (hidden until the student has a
saved record) with a "Clear all payments" button, an amber "these figures replace what is saved"
note, a required reason, and live totals. Reachable from the payments row menu and from
`/payments/[id]`.

### 2. Printing

Everything prints through the same letterhead (`app/print/_components/Letterhead.tsx`), with
signature rules where finance signs:

| Document | Single | Aggregate |
|---|---|---|
| Invoice | `/print/invoice/[id]` (existing) | `/print/invoices?from&to` |
| Petty cash | `/print/petty-cash/[id]` (voucher) | `/print/petty-cash?from&to` |
| Salary slip | `/print/payslip/[id]` | `/print/payslip?period=September%202026` (summary + a slip per staff; `&slips=0` for the summary alone) |

Buttons: a period picker in the page header for petty cash and invoices, "Print all slips" /
"Summary only" on payroll, and per-row "Print voucher" / "Print" links.

Dates default to the local month start — `toISOString()` slips a day back in East Africa.

Verified with seeded data: payroll summary totalled 1,880,000 gross / 188,000 NSSF / 215,000 PAYE /
1,477,000 net across two staff with the individual slips behind it; petty cash report walked the
float 676,000 → 1,051,000 with a category breakdown; invoice report showed 600,000 invoiced and
outstanding. Test data removed afterwards.

### 3. RO lead assignment

"Nime add wengine wawili mmoja hajaonekana … inasema RO's hawapo active while status yao ni active":
the distribute panel asks for `/staff?limit=500`, but that endpoint capped `limit` at 100, so the
request 422'd and the officer list came back **empty** — the panel then said "No active Relations
Officers yet" while Staff showed them ACTIVE. The filter also omitted `MARKETING_MANAGER`, which is
now an RO, so one of the two new officers would have been missing even on a good response.

Fixed: staff list cap 100 → 500; recipients include every RO role; a failed officer load now shows a
red banner instead of an empty list; and the backend explains per recipient why an assignment was
refused (`"<name>: account is suspended"`, `"<name>: role X cannot receive leads"`).

## IT change request, 2 Oct 2026 — four items

### 1. "Counseling Complete" button not active

The gate is `ADVANCE_ROLES` in `src/pipeline/core/permissions.ts`, which let only
`MARKETING_STAFF` and `MARKETING_MANAGER` leave COUNSELING. Of the four Relations Officers in
production, **three could not press it**: Faraja and Yuda are `TRAVEL`, and Elida was created as
`MARKETING_STAFF_ASSISTANT`. Only Lilian (`MARKETING_MANAGER`) could.

Since Travel was folded into the RO role, one officer now carries a student from counseling to
departure. So every RO-owned edge takes all RO roles, and each department's assistant joins its
own stage ("the assistant role is just like the main role" — the permission matrix still has to
grant them Edit, which `RolesGuard` checks):

| edge | before | now |
|---|---|---|
| LEAD → COUNSELING | MARKETING_STAFF, SUB_AGENT, MARKETING_MANAGER | all ROs + assistants + SUB_AGENT |
| COUNSELING → PAYMENT_PENDING | MARKETING_STAFF, MARKETING_MANAGER | all ROs + assistants |
| PAYMENT_PENDING → PAYMENT_CONFIRMED | FINANCE | + FINANCE_ASSISTANT |
| PAYMENT_CONFIRMED → … → UNIVERSITY_ACCEPTED | ADMISSIONS | + ADMISSIONS_ASSISTANT |
| UNIVERSITY_ACCEPTED → TRAVEL_PLANNING | TRAVEL, ADMISSIONS | all ROs + Admissions |
| TRAVEL_PLANNING → TRAVELLED | TRAVEL | all ROs |
| TRAVELLED → MONITORING | OPERATIONS, TRAVEL | all ROs + OPERATIONS + assistant |

`STAGE_OWNERS` (MyQueue routing, new-owner notifications) follows, and the frontend mirrors —
`lib/pipeline/transitions.ts`, `lib/pipeline/stageOwnership.ts`. The table's `allowedRoles` is
documentation only; `canAdvance` is the real gate, and both now share one `RO_ROLES` list.

Verified: as the Travel RO, advance returned 200 and the student moved to PAYMENT_PENDING (403
before); as an RO assistant granted `students: EDIT`, likewise; and the button renders as the live
primary variant with no `disabled` attribute on the student page.

### 2. HR activities separated from Administration

Four of the eight listed items did not exist, so this was a build, not only a regrouping:

| HR Activities | |
|---|---|
| Training & Orientations | new — `TrainingSession` (kind, status, facilitator, attendees JSON, objectives) |
| Food Schedule | new — `FoodScheduleEntry`, unique on (date, meal) so re-posting a slot replaces it |
| Monthly Food Budget | new — `FoodBudget`, one row per month, budget vs actual vs variance |
| Staff Documentation | existing — Company Records → Employee |
| Interns & Field Documentation | existing — Company Records → Intern / Field |

| Administration Activities | |
|---|---|
| Appointment Calendar | new — `Appointment` (who is coming, host, window, status), grouped by day |
| Office Documentation | existing — Company Records → Company |
| Office Assets | existing — `/assets` |

Two backend modules (`src/hr`, `src/administration`) and two module keys (`hr`, `administration`)
so assistants can be granted either. Two pages: `/hr` with the three new tabs and links to the
documentation registers, `/administration` with the calendar.

The separation the request is really about is the menu: the sidebar now supports `section` headings
and the Administrator's menu reads **HR Activities** / **Administration** / **Other** instead of one
flat list. Entries that differ only by `?tab=` needed tab-aware highlighting, with each tabbed
page's default tab declared in `PAGE_DEFAULT_TAB`.

A time typed into a form is local: appending `Z` labelled 11:00 EAT as 11:00 UTC and every
appointment displayed three hours late. Both date+time forms now parse the pair in the browser's
zone (`toInstant`) and read it back with `localDate` / `localTime`.

### 3. Universities by country, priority first

`University.priority` (`PRIORITY` | `STANDARD`, default STANDARD). The list orders by
`[country, priority, name]` — the enum is declared PRIORITY-first so `asc` does the right thing —
and the board groups rows under a country header with a star toggle per row and a "Priority · n"
filter. Reads exactly like the request:

```
CHINA      ★ Zhejiang · Other: Hebei Medical
INDIA      ★ Chandigarh · ★ Parul · Other: Amity
```

Note `createUniversity` had to be taught the field as well — the DTO alone silently dropped it.

### 4. CSCA examination follow-up

`CscaExamRecord` (one row per sitting, so a retake is a new row) + `CscaFollowUp` for the dated
notes, under `/business-dev/csca-exams`. A second open sitting for the same student is refused with
a message naming them. A follow-up note can move the status in the same action and records the
status it was logged at. Surfaced as a third tab on the Business Development page with register /
edit / log-follow-up / expandable history.

Migration `20261005072124_system_update_oct_2026` is additive only — six new tables, one new column
with a default, six new enums.

## IT change request, 7 Oct 2026 — travel, finance gate, fee wording, RO assignment

### 1.1 / 1.4 — Passport & Visa scoped to each officer

`TravelService.roScope()` read `if (!actor || actor.role === Role.TRAVEL) return null` — the old
travel desk was deliberately exempt from own-book scoping. Since Travel was folded into the RO
role that exemption showed every officer the whole school. Reproduced before touching it: Wisdom
(TRAVEL) saw all 3 local records, two of which belong to nobody; after, 1.

`getOne(id)` had no scoping at all, so any record was reachable by id — now 403 for a record that
isn't the officer's. `update()` already checked and now shares the same read.

Travel substeps were `ALLOWED_ROLES = [TRAVEL, MANAGING_DIRECTOR]`, so the other three officers
could not work their own students' passport/visa (§1.1). Now every RO role plus their assistants,
with an ownership check so an officer only touches their own.

### 1.2 — Finance verification before travel approval

> Admission → Travel Planning → **Finance Payment Verification** → Travel Approval → Ticket Issued

`TravelRecord` gained `financeVerifiedAt / ById / ByName / financeVerificationNote`
(migration `20261009…_travel_finance_verification`, additive).

- `POST /travel/:id/finance-verify` (Finance) refuses while a balance stands, naming the amount:
  *"E2E Travel Flow still owes 3,000,000 - clear the balance before verifying."*
- `POST /travel/:id/finance-revoke` needs a reason; the audit trail records it.
- `GET /travel/:id/finance-status` gives the officer the state and what is outstanding.

Three gates hang off it, so there is no way round:
1. travel substep `flight` → DONE (the ticket) and `arrival` → DONE,
2. the pipeline's TRAVEL_PLANNING → TRAVELLED advance,
3. Finance itself cannot verify while money is owed.

Verified the whole chain, including revoking clearance mid-flight: the advance was refused again
until Finance re-verified.

Finance joins the travel desk (read access, a *Travel Clearance* sidebar entry, `travel` in its
module list) because it has to see the records it clears. The detail page carries a clearance card
— the amount owed, the workflow line, and Verify / Withdraw for Finance only; the Verify button is
disabled while a balance stands. The list has a Cleared / Awaiting column.

### 1.3 — The counselling fee is the application fee

The payload field, the payment bucket it opens and the in-app message all said *agency fee* while
the SMS body already said *application*. Now `expectedApplicationFee` end to end, opening the
`applicationFee` bucket so Finance and the student see the same figure. `expectedAgencyFee` is
still accepted and mapped across, so a backoffice tab opened before the deploy doesn't 422.

### 2.1 / 2.2 — Offer & Acceptance and Begin Travel Plans land on the respective RO

Two causes, both fixed:

- **The dropdown was demo data.** `AdvanceStageModal` filtered `mockUsers`, a hard-coded list from
  launch, so only "Wisdom Mwaipape" appeared for the travel role — exactly the client's screenshot
  — and officers added since could never be picked. The button now loads real active staff
  (`listActiveStaff`) in its click handler and the modal filters by the *stage's* owner roles, so
  these two steps list all Relations Officers and default to the student's own officer. The
  counselor picker at LEAD → COUNSELING was equally narrow and now lists all ROs.
- **The backend never defaulted.** With no assignee chosen the student was dropped into a role-wide
  queue (`stageOwnerId: null`). For stages an RO owns it now falls back to the student's own
  officer, and choosing an RO here also sets `marketingStaffId` — which is what Passport & Visa
  scopes on, so the student appears in that officer's list straight away.

Verified: Admissions recorded an offer with no assignee → owner became the student's RO; Begin
Travel Plans kept them there; the record then showed up in that officer's Passport & Visa list.

## ypit-issues.pdf, 4 Nov 2026 — Finance checkpoints + the missing legacy students

### 2. Missing legacy student data (diagnosed first — it was urgent)

57 of 63 production students had **no officer on file**, so own-book scoping hid them from the
very people who entered them. The client's description was exact: manually-entered students were
missing, website ones were fine.

| | created | officer |
|---|---|---|
| invisible (57) | 30 Jun – 30 Jul 2026 | none |
| visible (6) | 1 – 12 Oct 2026 | set |

Cause: `createStudent` sets `marketingStaffId` from `roOwnerId(actor)`. Lilian is
`MARKETING_MANAGER`, which only became an RO role in the September update — so everything she
entered in June and July was saved with no officer. Lead conversion sets the officer explicitly,
which is why website students were unaffected.

Two fixes:

- **Data**: all 57 assigned to Lilian in production (she created every one). Production now has
  zero students without an officer. This alone restored them — the live code scopes on
  `marketingStaffId`, so no deploy was needed for the data half.
- **Code**: `ownBookWhere()` / `ownsStudent()` in `common/scope.ts` — an officer also sees
  unassigned students they created, so a gap like this can never hide a student from its author
  again. Applied to the students list, student detail, follow-ups, travel list, travel detail and
  the travel substeps. Verified: the entering officer sees the record, another officer gets 403.

### 1. Finance approval checkpoints

"Finance is prompted to approve funds after every section" → four checkpoints, each blocking the
stage that follows it. `FinanceApproval` (one row per student per checkpoint, unique together) is
raised as the student enters the stage and decided from a queue.

| checkpoint | raised entering | blocks | rule |
|---|---|---|---|
| Initial payment | PAYMENT_PENDING | — | auto-approved when Finance records the first payment |
| Admission funds | PAYMENT_CONFIRMED | submitting the application | note required if a balance stands |
| Travel clearance | TRAVEL_PLANNING | the ticket and travel | strict: balance must be zero |
| Final settlement | TRAVELLED | closing into monitoring | strict: balance must be zero |

The travel checkpoint and the existing `financeVerifiedAt` stamp stay in step in both directions:
verifying on the travel record closes the checkpoint, approving the checkpoint stamps the record.
So the gates that already shipped keep working unchanged.

Raising is idempotent — re-entering a stage never undoes a sign-off.

Surfaces: a Finance **Approvals** queue (`/finance/approvals`, sub-nav and sidebar) with the
outstanding balance per row and approve / hold-back; and a **Finance sign-off** strip on the
student page so the officer sees what they are waiting on before trying to advance.

Verified across a full journey: counselling → first payment (auto-approved) → application blocked
until Admission approved (and refused without a note while 2.6M was owed) → travel clearance
refused while money was owed, then approved and mirrored onto the travel record → travelled →
monitoring blocked until the final settlement was confirmed.

## Client report, 6 Nov 2026 — the checkpoint deadlock and allocating students

### "Finance approved admission but it still blocks"

Finance had never approved anything: zero `FINANCE_APPROVALS` audit entries in production. They
could not have, because **44 students were deadlocked**. Checkpoints were only raised when a
student *entered* a stage, so everyone already sitting in a gated stage when the feature shipped
had no row at all — the pipeline refused to advance them while Finance's queue showed nothing to
approve.

| stage | students | had a row | deadlocked |
|---|---|---|---|
| PAYMENT_CONFIRMED | 43 | 3 | **40** |
| TRAVEL_PLANNING | 3 | 0 | **3** |
| TRAVELLED | 1 | 0 | **1** |

Two fixes:

- **Self-healing gates.** When a gate finds no row it now raises one before refusing, and says so:
  *"…yet - it is now waiting in the Finance approvals queue."* A missing row can never deadlock a
  student again, whatever order things ship in. The travel gate does the same, so the queue shows
  what is blocking even though that gate reads `financeVerifiedAt`.
- **Backfill.** 30 students whose balance was already zero were marked approved with a note saying
  it was a one-off at introduction; the 14 who still owe money went to the queue for a real
  decision. The 3 travel-clearance rows also had to stamp `financeVerifiedAt`, since that is what
  the ticket and travelled gates read — writing the table alone would have left them blocked.

PALMER MARK, the student in the report, already had a row, so the backfill correctly left him
pending: his balance is zero, so Finance clears him with one click. The underlying gap is that
Finance had not yet used the Approvals queue at all.

### Allocating earlier students to officers

The leads board only ever covered **leads**, so the students entered before the officers existed
could not be allocated from anywhere — and IT cannot see the Students page at all (`IT_ADMIN` has
no `students` module). That is why only recently-added people appeared.

Added `POST /students/allocate` (IT, MD, Administrator) — a batch assign that refuses anyone who is
not an active Relations Officer — and an **Allocate students to Relations Officers** panel on the
student-leads board, where IT already works: unassigned-only filter, search, multi-select, and the
officer picker. `GET /students` now admits `IT_ADMIN` so the panel can list them; IT gets no other
student access.

## Client follow-up, 16 Nov 2026 — "both issues still not fixed"

Both fixes were live (backend `2ef2c21`, frontend `5512f73`, deployed 6 Nov; the screenshots are
from 9 Nov). The data says the pipeline is no longer blocked, so the gap was elsewhere.

### Finance approvals — working; the blocker is who is clicking

Finance has used the queue: PALMER MARK approved 6 Nov 09:58, JUSTICE LUCAS 10:14. Production
state for both:

- PALMER MARK — admission approved, balance 0, sitting at PAYMENT_CONFIRMED waiting for Admissions
  to press *Mark Application Submitted*.
- JUSTICE LUCAS — every checkpoint approved, travel verified, all four substeps done, balance 0.

Replicating JUSTICE LUCAS's exact state locally and pressing *Mark as Travelled* as each role:

| role | result |
|---|---|
| RO (Travel) | advances |
| RO (Marketing, the owner) | advances |
| Managing Director | advances |
| **IT_ADMIN** | **403 — cannot advance students from TRAVEL_PLANNING** |
| Administrator / Admissions | 403 (not their stage) |

IT does not get the button at all on the student page, which is correct — but the client is
testing as IT (their dashboard is the first screenshot), so nothing moves for them. Nothing is
broken in the workflow; it needs an RO or the MD to press it.

Worth noting separately: `/students/[id]` has no `pageAllowed` check, so any signed-in user can
open a student by URL even when the role has no students module. Left as-is for now, flagged.

### Student allocation — the panel was there but looked empty

Two reasons the client saw nothing:

1. It lived inside the student-leads board, and **IT has no Students entry anywhere**, so there
   was no obvious route to it.
2. It defaulted to *unassigned only* — and after the 6 Nov backfill every student has an officer,
   so the table was legitimately empty.

Fixed: the panel now defaults to **all students**, and allocation gets its own page,
`/student-allocation`, in IT's sidebar (also MD and Administrator). It shows the totals, the
current split per officer, and the full list with each student's officer, so the 57 sitting with
Lilian can be moved to the right officers.

## Client report, 17 Nov 2026 — "finance says cleared, finalise still blocks"

NOEL GODSON, at TRAVELLED: `TRAVEL_CLEARANCE` approved 6 Nov, `FINAL_SETTLEMENT` pending (raised
that morning by the self-heal), balance 0. The gate was right — final settlement is a separate
sign-off — but every screen the officer could see said *"Cleared for travel"*, so the block looked
like a bug.

Fixed the blindness rather than the gate:

- **The advance button now locks with the reason** instead of failing on click:
  *"Waiting on Finance: final settlement (Finance → Approvals)"*, the same pattern the travel
  substeps already used. `lib/pipeline/financeGates.ts` mirrors `CHECKPOINT_GATES`; the button
  falls back to its old behaviour when approvals aren't loaded, so nothing locks on missing data.
- **The travel page shows all four checkpoints**, not just travel clearance — that single green
  card was what read as "Finance is done".
- Checkpoints a student passed before the feature existed now read **"Passed before this check
  existed"** rather than "Not reached yet", which was plainly wrong for someone who had travelled.
- The refusal message names where to go and what is not enough: *"Finance can clear it under
  Finance → Approvals; travel clearance alone is not enough."*

`FinanceCheckpoints` moved to `components/finance/` so both pages share it.

Verified on a clone of NOEL GODSON's exact state: button locked with the tooltip, strip showing
the pending settlement, Finance approved, officer retried → MONITORING.

## Client voice notes + video, 18 Nov 2026

### Food schedule entries "not displaying"

They were saved. Production had 14 menus, all entered by Lucy Masine; the two from 18 Nov landed on
**1 Oct** and **21 Feb**. The video shows why: with the Day field empty, the date picker opened on
October and one tap set the date there. The list was pinned to the current month, so anything
outside it - including all of October's menus once November began - vanished from view.

- The food schedule is browsed month by month (‹ November 2026 › · This month), via `?month=YYYY-MM`.
- The Day field defaults to **today**, so the common case needs no picking.
- The chosen day is spelled out under the field ("Saturday, 21 February 2026"), in amber when it is
  two or more months from now.
- After saving, the page jumps to the month the menu was saved in, so it can never seem to vanish.

The appointment calendar had the identical current-month trap (nothing booked there yet, so not
reported) and got the same treatment.

The two mis-dated menus were left as they are - their intended dates are not known. Lucy can find
them under October 2026 and February 2026 and correct the day with Edit.

### No per-day cost on the food schedule

The client wants money kept on the monthly food budget, not on each day's menu. The "Est. cost"
field, column and the "TSh … planned" total are gone from the UI. The `estimatedCost` column stays
(nullable) so nothing already stored is lost.

### Mark as Travelled → the student's own officer, not Lucy

The modal offered "Assign next owner (operations): Lucy Masine" because TRAVELLED was owned by
Operations. It is now owned by the Relations Officers - the student stays with their own officer,
who confirms arrival and hands them over on the next step, whose button already reads *"Confirm
Arrival & Hand to Operations"*. MONITORING stays with Operations.

`STAGE_OWNERS.TRAVELLED` → RO roles (backend and frontend); the transition's `newOwnerRole` is an
RO role and it no longer pings the Operations team. With the owner fallback already in place, the
student lands on their `marketingStaffId` when nobody is picked.

The modal's notification preview was still resolving recipients from the demo user list - that is
where "Lucy Masine (in_app)" came from. NEW_OWNER now previews whoever is actually selected from
the real staff list.

Verified: an RO marked a student travelled without choosing anyone → stage owner became that
student's officer, and only that officer was notified.

## Client note, 29 Nov 2026 — "the same RO continues with monitoring, not Lucy (HR)"

The 22 Nov change kept the student with their RO at *Mark as Travelled*. The next step,
*Confirm Arrival & Hand to Operations*, still offered "Assign next owner (operations): Lucy
Masine", because MONITORING was owned by Operations. The client: the same RO carries on with
monitoring; Lucy is HR.

- `STAGE_OWNERS.MONITORING` → RO roles (backend and frontend). With the existing owner fallback the
  student lands on their own `marketingStaffId`; the transition's `newOwnerRole` is an RO role.
- The button now reads **"Confirm Arrival & Start Monitoring"**. The arrival SMS is a client-approved
  template that never mentioned Operations, so it is unchanged.
- ROs could not open Monitoring at all, so ownership alone would have handed them a stage they could
  not work. The monitoring module now admits the RO roles (and their assistants, via the `monitoring`
  module key) for read and write, **scoped to their own students** with the same `ownBookWhere` /
  `ownsStudent` rule as students and travel — list, detail, by-student, check-ins, and every mutation
  (they all load through `getOne(id, actor)`). ROs get a *Monitoring* entry in their sidebar.

Operations/Lucy keeps her existing, unscoped access to the monitoring module - the client asked for
the RO to own the stage, not for her access to be removed. Worth confirming with them.

Verified: RO confirmed arrival with nobody chosen → stage owner stayed the student's officer; the
RO's monitoring list showed only her student, another RO got 403 on the record, and the RO logged
a check-in. The student page button renders the new label.

Testing note: the local dev server hit the OS file-watcher limit (`ENOSPC`) and served 404s; the
frontend was verified with `next build && next start` instead.

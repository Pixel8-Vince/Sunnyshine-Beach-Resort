# SPEC.md — Sunnyshine Beach Resort: Booking & Operations MVP

> **Instructions for Claude Code:** Build this system phase by phase, in order. Do not skip ahead — Phase 1 (booking engine + double-booking prevention) is the reason this system exists. Each phase has a checklist and a Definition of Done. Run and verify the DoD before starting the next phase. Ask before deviating from the schema.

---

## 1. Context

Sunnyshine Beach Resort (Camarines Sur, PH) is an activity resort: day/night swimming sessions, 10 cottages, 5 rooms, a floating cottage, an events place, and pay-as-you-go activities (banana boat, kayak, courts, playground). The floating cottage is both a **reservable unit** (bookable per session like cottages) and available for **walk-up hourly use** via POS when not reserved. Bookings currently come via Facebook Messenger ads and walk-ins, tracked on a handwritten whiteboard.

**Problems this MVP must kill, in priority order:**

1. **Double bookings ("patong-patong")** — no shared source of truth; slots aren't blocked until payment arrives, so two customers get told "available."
2. **Inconsistent pricing** — multiple staff handle the FB page and improvise discounts; customers get quoted different prices.
3. **No visibility** — nobody can see what's reserved without eyeballing the whiteboard.
4. **No records** — no P&L, no customer counts, activity cash is untracked.
5. **No promotion channel** — no website/landing page for activities and rates.

**Hard constraint:** staff are not tech-savvy. Every staff-facing flow must be phone-first, big-button, ≤3 taps for common actions, with color codes over text where possible. Taglish microcopy is welcome on staff screens.

**Timezone:** `Asia/Manila` everywhere. **Currency:** PHP (₱), whole pesos, no centavos in display.

---

## 2. Stack & Conventions

| Layer | Tech |
|-------|------|
| Framework | Next.js 14+ (App Router), TypeScript strict, Tailwind CSS, shadcn/ui |
| Backend | Supabase: Postgres, Auth (email/password for staff), Storage (GCash screenshots), scheduled functions via Vercel Cron hitting API routes |
| Email | **DEFERRED** — Resend (requires verified domain, not available yet). All email sends go through a single `sendNotification()` helper that logs to console in dev. When a domain is ready, wire up Resend in that one helper. No flow should ever block or fail due to email. |
| Deploy | Vercel (app) + Supabase cloud |

**Rules:**
- All mutations go through Next.js server actions using the Supabase service-role client (never exposed to browser).
- Validate every input with `zod`.
- Client-submitted prices are **NEVER** trusted — all pricing is computed server-side.
- Dates: `date-fns` + `date-fns-tz`, always `Asia/Manila`.
- Money: `numeric(10,2)` in DB, integers of pesos in UI.

---

## 3. Domain Model & Business Rules

### 3.1 Sessions (the availability atom)

Every calendar date has exactly two sessions:

| Session | Hours | Entrance fee (seed) |
|---------|-------|---------------------|
| day | 7:00 AM – 6:00 PM | ₱50 adult / ₱30 kid / ₱40 senior |
| night | 7:00 PM – 6:00 AM (+1 day) | ₱100 adult / ₱60 kid / ₱80 senior (demo — see NOTE) |

> **NOTE:** Owner mentioned "₱1,500 per pax" for night — ambiguous (could be an overnight package, not entrance). Seed night entrance with the demo values above and make everything editable in Admin → Rates. **Do not hardcode any price.**

Availability is per `(unit_id, date, session)`. An overnight stay = the night session. A guest staying a full 24h books both sessions of a date (grouped in one booking). This model is what prevents double bookings.

### 3.2 Booking lifecycle

```
pending_payment ──(screenshot uploaded)──▶ pending_verification ──(staff verifies)──▶ confirmed
      │                                            │
      └──(hold_expires_at passes)──▶ expired       └──(staff rejects)──▶ back to pending_payment
                                                                        (hold clock keeps running)

confirmed ──▶ checked_in ──▶ completed
confirmed/pending_* ──▶ cancelled (with cancellation_type)
confirmed, date passed, never checked in ──▶ no_show (auto-flag, staff can correct)
```

**Pending hold:** creating any booking (website or staff-encoded without payment) claims the slots immediately and sets `hold_expires_at = now() + hold_hours` (setting, default 12h). The slot shows **On Hold** (yellow) to everyone. A cron expires stale holds and frees the slots. This replaces the old "no block until downpayment" rule that caused the double bookings.

**Walk-in / staff-encoded with payment in hand:** staff records payment in the same flow → straight to `confirmed`.

**Double-booking prevention** is enforced at the database level (partial unique index, §4), not just in the UI. Two simultaneous requests for the same slot: exactly one wins, the other gets "Slot was just taken."

### 3.3 Payment policy

- **Downpayment** = 50% of total (setting `downpayment_pct`), rounded to nearest peso.
- **Balance** is collected on arrival (cash or GCash), recorded at check-in.
- **GCash only** for remote payment. Customer uploads a screenshot + GCash reference number; staff compares against the resort's GCash and taps **Verify** (records `verified_by`, `verified_at`) or **Reject** (with reason; customer notified).
- Every peso in the system is a row in `payments` or `activity_sales` — the P&L is built only from these.

### 3.4 Cancellation policy (one policy, encoded, no per-staff judgment)

| Case | Outcome |
|------|---------|
| Guest cancels ≥ 7 days before the booked date | Downpayment converted to a **rebooking credit**, valid 60 days, redeemable once |
| Guest cancels < 7 days before, or no-show | Downpayment **forfeited** |
| Resort cancels (weather/closure) | Full refund or free rebooking — guest's choice; refund recorded as negative `payments.kind='refund'` |

Cutoff days and credit validity are settings. Only manager/admin can execute cancellations.

### 3.5 Pricing governance (kills "paiba-iba ang presyo")

- **Rate card** (unit rates + entrance fees) editable by **admin only**. Every change writes to `audit_log`.
- **Promos:** admin-defined named discounts (percent or fixed, validity window, active flag). Staff can only pick from a dropdown of currently-valid promos. The promo name prints on the confirmation and invoice — so what's advertised on the page is exactly what the system charges.
- **Manual override:** any custom discount requires a manager/admin account, a mandatory reason, and is audit-logged with the actor's name. There is a report of overrides per person (§7).
- **Booked prices are snapshotted** onto the booking rows; later rate changes never mutate past bookings or P&L history.

### 3.6 Events place & exclusive bookings

The events place is a unit (`unit_type='events_place'`) booked per date+session with a custom quoted total (`quoted_total` overrides computed pricing; manager+ only). An event booking can be flagged `is_exclusive_event` → a trigger/server action creates `resort_blocks` rows for that date+session, blocking all units (team-building buyouts).

### 3.7 Floating cottage (dual-mode unit)

The floating cottage (`FC1`, `unit_kind='floating_cottage'`) is a **reservable unit** — customers can book it per session (day or night) like any cottage, which blocks it on the calendar. When **not** reserved for a session, it remains available for walk-up hourly use via the Activity POS (₱1,000/hour). The POS screen for the floating cottage should show a warning badge if FC1 is reserved for the current session ("Reserved — not available for walk-up"). The availability calendar treats FC1 identically to other units (same `booking_units` rows, same `uniq_active_slot` protection).

### 3.8 Activities (POS-lite)

On-site, pay-as-you-go. Staff screen = grid of big photo buttons → tap activity → qty → cash/GCash → Save (≤3 taps). Each sale snapshots the price and records `recorded_by`. Optional link to a booking. Feeds P&L directly. No stock/inventory management in MVP. The floating cottage also appears in the activity grid for hourly walk-up sales (see §3.7) — its POS button is disabled/badged when FC1 is reserved for the current session.

### 3.9 Roles

| Role | Can do |
|------|--------|
| staff | View calendar, encode bookings, upload/verify payments, check-in/out, log activity sales, log expenses |
| manager | All staff + cancellations/refunds, price overrides (with reason), reports |
| admin | All manager + rate card, promos, units, users, settings |

Every login is an individual account — every booking, verification, discount, and rate change is tagged to a person.

---

## 4. Database Schema (Supabase / Postgres)

Write as ordered SQL migrations in `supabase/migrations/`. Enable RLS on every table.

```sql
-- ── enums ────────────────────────────────────────────────────────
create type session_type   as enum ('day','night');
create type unit_kind      as enum ('cottage','room','floating_cottage','events_place');
create type booking_status as enum ('pending_payment','pending_verification','confirmed',
                                    'checked_in','completed','expired','cancelled','no_show');
create type booking_source as enum ('website','messenger','walk_in','phone');
create type payment_kind   as enum ('downpayment','balance','refund');
create type payment_method as enum ('gcash','cash');
create type payment_status as enum ('pending','verified','rejected');
create type discount_type  as enum ('percent','fixed');
create type user_role      as enum ('admin','manager','staff');
create type cancel_type    as enum ('guest_forfeit','guest_rebook','resort_refund');

-- ── staff accounts ───────────────────────────────────────────────
create table profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  full_name text not null,
  role user_role not null default 'staff',
  active boolean not null default true,
  created_at timestamptz not null default now()
);

-- ── inventory ────────────────────────────────────────────────────
create table units (
  id smallint generated always as identity primary key,
  code text not null unique,            -- 'C1'..'C10','R1'..'R5','FC1','EV1'
  name text not null,
  kind unit_kind not null,
  capacity int not null,
  description text,
  photo_url text,
  day_rate numeric(10,2) not null default 0,
  night_rate numeric(10,2) not null default 0,
  active boolean not null default true,
  sort_order int not null default 0
);

create table entrance_rates (
  id smallint generated always as identity primary key,
  session session_type not null,
  guest_type text not null check (guest_type in ('adult','kid','senior')),
  price numeric(10,2) not null,
  unique (session, guest_type)
);

-- ── promos (before bookings — FK dependency) ─────────────────────
create table promos (
  id bigint generated always as identity primary key,
  name text not null,
  discount_type discount_type not null,
  value numeric(10,2) not null,
  valid_from date not null,
  valid_to date not null,
  active boolean not null default true,
  created_by uuid references profiles(id),
  created_at timestamptz not null default now()
);

-- ── bookings ─────────────────────────────────────────────────────
create table bookings (
  id uuid primary key default gen_random_uuid(),
  booking_code text not null unique,    -- 'SS-202607-0001'
  customer_name text not null,
  customer_phone text not null,         -- PH mobile, normalized 09XXXXXXXXX
  customer_email text,
  source booking_source not null,
  status booking_status not null default 'pending_payment',
  hold_expires_at timestamptz,
  adults int not null default 0,
  kids int not null default 0,
  seniors int not null default 0,
  entrance_subtotal numeric(10,2) not null default 0,
  units_subtotal numeric(10,2) not null default 0,
  promo_id bigint references promos(id),
  discount_amount numeric(10,2) not null default 0,
  override_by uuid references profiles(id),
  override_reason text,
  quoted_total numeric(10,2),           -- events place custom quote; overrides computation
  total numeric(10,2) not null default 0,
  downpayment_due numeric(10,2) not null default 0,
  is_exclusive_event boolean not null default false,
  notes text,
  rules_accepted_at timestamptz,
  cancellation_type cancel_type,
  cancellation_reason text,
  cancelled_at timestamptz,
  created_by uuid references profiles(id),  -- null = website self-serve
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

-- slots claimed by a booking (one row per unit per date per session)
create table booking_units (
  id bigint generated always as identity primary key,
  booking_id uuid not null references bookings(id) on delete cascade,
  unit_id smallint not null references units(id),
  date date not null,
  session session_type not null,
  price numeric(10,2) not null,         -- snapshot of unit rate at booking time
  is_active boolean not null default true
);

-- THE double-booking killer: only one ACTIVE claim per slot, enforced by Postgres
create unique index uniq_active_slot
  on booking_units (unit_id, date, session)
  where is_active;

-- keep is_active in sync with booking status
create function sync_booking_units_active() returns trigger as $$
begin
  update booking_units set is_active =
    (new.status in ('pending_payment','pending_verification','confirmed','checked_in'))
  where booking_id = new.id;
  return new;
end $$ language plpgsql;

create trigger trg_sync_active after update of status on bookings
  for each row execute function sync_booking_units_active();

-- manual/exclusive blocks (maintenance, resort buyout)
create table resort_blocks (
  id bigint generated always as identity primary key,
  date date not null,
  session session_type not null,
  unit_id smallint references units(id), -- null = ALL units
  reason text not null,
  source_booking_id uuid references bookings(id),
  created_by uuid references profiles(id),
  created_at timestamptz not null default now()
);

-- ── money ────────────────────────────────────────────────────────
create table payments (
  id bigint generated always as identity primary key,
  booking_id uuid not null references bookings(id),
  kind payment_kind not null,
  method payment_method not null,
  amount numeric(10,2) not null,        -- refunds stored negative
  gcash_ref text,
  screenshot_path text,                 -- Supabase Storage path (private bucket)
  status payment_status not null default 'pending',
  verified_by uuid references profiles(id),
  verified_at timestamptz,
  rejected_reason text,
  created_at timestamptz not null default now()
);

create table rebooking_credits (
  id bigint generated always as identity primary key,
  source_booking_id uuid not null references bookings(id),
  amount numeric(10,2) not null,
  expires_at date not null,
  redeemed_booking_id uuid references bookings(id),
  created_at timestamptz not null default now()
);

create table activities (
  id smallint generated always as identity primary key,
  name text not null,
  pricing_unit text not null,           -- 'per ride' | 'per hour' | 'per head'
  price numeric(10,2) not null,
  photo_url text,
  active boolean not null default true,
  sort_order int not null default 0
);

create table activity_sales (
  id bigint generated always as identity primary key,
  sold_at timestamptz not null default now(),
  activity_id smallint not null references activities(id),
  qty int not null check (qty > 0),
  unit_price numeric(10,2) not null,    -- snapshot
  total numeric(10,2) not null,
  method payment_method not null,
  booking_id uuid references bookings(id),
  recorded_by uuid not null references profiles(id),
  note text
);

create table expenses (
  id bigint generated always as identity primary key,
  expense_date date not null,
  category text not null,               -- 'utilities','supplies','wages','maintenance','other'
  description text,
  amount numeric(10,2) not null,
  recorded_by uuid not null references profiles(id),
  created_at timestamptz not null default now()
);

-- ── governance ───────────────────────────────────────────────────
create table audit_log (
  id bigint generated always as identity primary key,
  actor_id uuid references profiles(id),
  action text not null,                 -- 'booking.create','payment.verify','rate.update','booking.override',...
  entity text not null,
  entity_id text not null,
  details jsonb,
  created_at timestamptz not null default now()
);

-- ── notifications (email deferred — logs only for now) ───────────
create table notification_log (
  id bigint generated always as identity primary key,
  type text not null,                   -- 'booking_created','payment_verified','hold_expired', etc.
  booking_id uuid references bookings(id),
  channel text not null default 'log',  -- 'log' now; 'email'/'sms' later
  recipient text,                       -- email or phone when sent
  payload jsonb not null,               -- full notification data for replay when email is wired up
  sent_at timestamptz,                  -- null = logged only, not yet delivered
  created_at timestamptz not null default now()
);

create table settings (
  key text primary key,
  value jsonb not null
);
-- seed: hold_hours=12, downpayment_pct=50, cancel_cutoff_days=7,
--       credit_validity_days=60, gcash_number, gcash_name, resort_phone, resort_email
```

**Availability rule** (single source of truth, implement once in SQL view + reuse everywhere): a slot `(unit, date, session)` is **Available** iff no active `booking_units` row and no matching `resort_blocks` row (unit-specific or all-units). Expose a `public_availability` view returning only `(date, session, unit_id, state)` where state ∈ `available | on_hold | booked | blocked` — no customer PII. `on_hold` = active claim whose booking is `pending_*`; `booked` = `confirmed`/`checked_in`.

**RLS policy summary:**

- **anon:** `SELECT` on `public_availability` view, `units` (active only), `activities` (active only), `entrance_rates`, active promos. Nothing else.
- **authenticated** (staff app): `SELECT` per role; all writes go through server actions (service role) which enforce role checks in code AND rely on RLS as backstop.
- `payments.screenshot_path` bucket `payment-screenshots` is **private**; uploads via server-generated signed upload URL; staff view via short-lived signed read URLs.
- **Public booking creation:** server action with service role + zod validation + basic abuse guard (honeypot field + max 5 requests/phone/day).

---

## 5. App Structure

```
/                      Landing: hero, activities showcase, amenities, rates (from DB), CTA "Book Now"
/activities            Photo grid of activities + prices (from DB)
/rates                 Rate card: entrance fees, cottages, rooms (from DB — never hardcoded)
/rules                 Rules & Regulations page (content from settings/markdown file)
/book                  Booking wizard (public, §6.1)
/booking/[code]        Booking status page: lookup = code + phone; shows status, deadline,
                       upload-screenshot form, amount due, GCash details

/app                   STAFF (auth required) — "Today" screen (§6.2), default landing
/app/calendar          Month + day availability calendar
/app/bookings          List/search + "New Booking" staff wizard
/app/bookings/[id]     Booking detail: verify payment, check-in, record balance, cancel, copy-Messenger
/app/verify            Payment verification queue (badge with pending count)
/app/pos               Activity sales grid
/app/expenses          Expense quick-log
/app/reports           Manager+: P&L, occupancy, overrides (§7)
/app/admin/*           Admin: rates, promos, units, activities, users, settings
/api/cron/expire-holds Vercel Cron target (§8), protected by CRON_SECRET
/api/cron/flag-noshows Vercel Cron target (§8)
```

---

## 6. Feature Specs

### 6.1 Public booking wizard (`/book`)

1. **Pick date + session** — month calendar, per date a green/yellow/red dot per session (from `public_availability` aggregate). Past dates disabled.
2. **Pick unit(s)** — cards with photo, capacity, price for the chosen session; unavailable units shown greyed with state label. Multi-select allowed (big groups). Option "Entrance only (no cottage)" is allowed for day session.
3. **Guests** — steppers for adults / kids / seniors. Warn (don't block) if headcount > combined unit capacity.
4. **Details** — name, mobile (required, PH format), email (optional but needed for email confirmation — say so), notes. Checkbox "I have read the Rules & Regulations" (link) → `rules_accepted_at`.
5. **Review & pay** — server-computed breakdown: entrance × heads, unit prices, promo code field (validates against active promos), total, 50% downpayment due, resort GCash number/name (from settings), hold deadline shown clearly ("Slot held until {time}. No payment by then = auto-release."). Two paths:
   - **Upload GCash screenshot now** (+ GCash ref no.) → `pending_verification`
   - **Pay later** → `pending_payment` + email/status-page link with deadline
6. **Success screen:** booking code, deadline, link to `/booking/[code]`.

**Server action `createBooking`** runs in ONE transaction: recheck availability → insert booking + booking_units → on `uniq_active_slot` violation return friendly "That slot was just taken — pick another." Generate `booking_code` = `SS-YYYYMM-` + zero-padded sequence.

### 6.2 Staff "Today" screen (`/app`) — the whiteboard replacement

Phone-first. Four fat cards:

1. **Arrivals today** — per booking: name, units, heads, balance due → tap → **Check In** (records balance payment: amount + method, 2 taps)
2. **Pending verifications** (count badge) → verification queue
3. **Holds expiring soon** (next 6h)
4. **Quick actions:** ➕ New Booking · 🏄 Activity Sale · 💸 Expense

Color legend everywhere: 🟢 available · 🟡 on hold · 🔴 booked · ⬛ blocked.

### 6.3 Staff booking wizard

Same steps as public but: source picker (messenger/walk_in/phone), promo dropdown (valid promos only), and if payment is in hand → record it inline → booking lands `confirmed` immediately. Manager+ sees an extra "Custom discount (override)" section requiring a reason.

### 6.4 Verification queue (`/app/verify`)

List of `pending_verification` payments: screenshot (signed URL, tap to zoom), GCash ref, expected amount, booking summary. Buttons: ✅ **Verify** / ❌ **Reject** (reason). Verify → booking `confirmed`, confirmation email fires, audit row. Show the resort GCash name/number on-screen so staff compare without leaving the page.

### 6.5 Calendar (`/app/calendar`)

Month grid → tap a date → two session columns listing every unit with color state + booking name (staff only). Long-press/⋯ on an available slot → New Booking prefilled, or Block (reason).

### 6.6 Cancellations

On booking detail, **Cancel** (manager+) → system computes which policy branch applies from days-until-date and displays it (staff can't choose the outcome, only confirm; resort-initiated is an explicit separate button). Guest-rebook creates the credit; credit is applied in the booking wizard as a payment-like line.

### 6.7 Copy-to-Messenger

On every booking: 📋 **Copy message** → clipboard gets a Taglish template with booking code, date/session, units, total, downpayment, GCash details, deadline, status-page link. Staff pastes into Messenger. (No FB API in MVP.)

---

## 7. Reports (`/app/reports`, manager+)

All filterable by date range, default this-month, PHP totals:

1. **P&L** — Revenue (verified payments + activity_sales, grouped: entrance / units / events / activities) − Expenses (by category) = Net. Line chart by day.
2. **Occupancy** — % of unit-slots booked per day/session; top units.
3. **Guests** — adult/kid/senior counts, bookings by source (website/messenger/walk-in).
4. **Payment methods** — GCash vs cash split.
5. **Cancellations & no-shows** — counts, forfeited amounts, credits issued/redeemed/expired.
6. **Discounts & overrides per person** — promo usage + every manual override with actor, reason, amount. (This is the pricing-discipline report.)

CSV export button on each.

---

## 8. Notifications & Jobs

### 8.1 Notification system (email DEFERRED — no domain yet)

Build a single `sendNotification(type, bookingId, data)` helper. For now it **logs to `console.log` and writes a row to a `notification_log` table** (type, booking_id, payload, sent_at) so nothing is lost. When a domain + Resend API key are available later, the only change is wiring Resend inside this one function.

**Planned notification triggers** (implement the call sites now, they just log):

| Trigger | Message summary |
|---------|----------------|
| Booking created (pending) | "Booking received — pay ₱X via GCash by {deadline}" + status link |
| Payment verified | "Confirmed!" + full details + balance due on arrival |
| Payment rejected | Reason + how to retry |
| Hold expired | "Slot released" + rebook link |
| Cancelled | Policy outcome (credit details or forfeit) |
| Checked out / completed | Receipt: all payments listed |

**For MVP, the Copy-to-Messenger button (§6.7) is the primary customer communication channel.** Staff copy the booking summary and paste it into Messenger — this matches the current workflow and doesn't require a domain.

### 8.2 Vercel Cron jobs

Auth via `CRON_SECRET` header:

- `*/15 * * * *` → **expire holds:** `pending_*` past `hold_expires_at` → `expired` (trigger frees slots), log hold-expired notification.
- `0 7 * * *` (Asia/Manila) → yesterday's `confirmed` never checked in → `no_show` (staff can revert on booking detail).

---

## 9. Seed Data

> **Demo — ALL editable in Admin, prices are placeholders.**

> ⚠️ **OPEN ITEM:** Confirm actual cottage/room counts, types, capacities, and pricing with the owner before production deploy. The values below are for development and demo purposes.

- **Entrance** — day: ₱50 / ₱30 / ₱40 (adult/kid/senior); night: ₱100 / ₱60 / ₱80 (see §3.1 NOTE re ₱1,500)
- **Cottages:** C1–C4 "Nipa Cottage" 15 pax — ₱800 day / ₱1,000 night · C5–C8 "Family Cottage" 20 pax — ₱1,200 / ₱1,500 · C9–C10 "Pavilion Cottage" 30 pax — ₱2,000 / ₱2,500
- **Rooms:** R1–R3 "Couple Room" 2 pax — ₱1,200 day / ₱1,500 night · R4–R5 "Family Room" 6 pax — ₱2,500 / ₱3,000
- **Floating Cottage:** FC1 "Floating Cottage" 10 pax — ₱3,000 day / ₱4,000 night (session reservation); also listed in Activities for walk-up hourly use
- **Events Place:** EV1, capacity 150, custom quote
- **Activities:** Banana Boat ₱250/head per ride · Kayak ₱200/hour · Floating Cottage ₱1,000/hour (walk-up only, disabled when FC1 is reserved) · Basketball Court ₱300/hour · Volleyball Court ₱300/hour (playground free — not listed)
- **Promos:** "Weekday Family Promo" −10% (Mon–Thu) · "Balik-Sunnyshine" −₱200
- **Users:** 1 admin, 1 manager, 2 staff (demo credentials in README)
- **Settings:** `hold_hours=12, downpayment_pct=50, cancel_cutoff_days=7, credit_validity_days=60, gcash_number='09XX XXX XXXX', gcash_name='Sunnyshine Beach Resort'`
- ~15 demo bookings across statuses + activity sales + expenses so dashboards/reports render non-empty.

---

## 10. Environment Variables

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=        # server only, never NEXT_PUBLIC
NEXT_PUBLIC_SITE_URL=             # for links in booking status pages
CRON_SECRET=

# DEFERRED — add when domain is available:
# RESEND_API_KEY=
# EMAIL_FROM="Sunnyshine Beach Resort <bookings@yourdomain.com>"

# Phase 2 backlog:
# SEMAPHORE_API_KEY=              # PH SMS
# SEMAPHORE_SENDER_NAME=
```

---

## 11. Phased Build Checklist

### Phase 0 — Scaffold

- [ ] Next.js + TS strict + Tailwind + shadcn/ui; Supabase project, clients (anon/browser, service/server), auth middleware
- [ ] Migrations for full schema (§4) incl. trigger + `uniq_active_slot` + `public_availability` view + RLS
- [ ] Seed script (§9); roles enforced in a shared `requireRole()` helper

**DoD:** seed runs clean; staff login works; anon can query only the allowed views/tables.

### Phase 1 — Booking engine + staff calendar (the double-booking killer)

- [ ] Availability service (one function, used by public + staff), `/app/calendar`, staff booking wizard, holds + booking codes
- [ ] Expire-holds cron; block slots (`resort_blocks`); exclusive-event blocking

**DoD:** acceptance tests #1, #2, #8 pass (§12).

### Phase 2 — Payments

- [ ] Private screenshot bucket + signed upload/read URLs; verification queue; verify/reject flows; balance at check-in; Today screen

**DoD:** tests #5 pass; verify→confirmed→check-in→completed works end-to-end on a phone.

### Phase 3 — Public site + self-serve booking

- [ ] Landing, `/activities`, `/rates`, `/rules` (DB-driven); public wizard (§6.1); `/booking/[code]` status page; abuse guard

**DoD:** a stranger can book + upload GCash on mobile; test #4, #6 pass.

### Phase 4 — Pricing governance + notifications

- [ ] Admin rates/promos/units/users/settings CRUD (audit-logged); promo dropdown; manager override w/ reason; `sendNotification()` helper (logs to console + `notification_log` table — no Resend yet); copy-to-Messenger clipboard button on all bookings

**DoD:** tests #3, #11 pass; changing a rate doesn't alter existing bookings; notification call sites log correctly.

### Phase 5 — Cancellations + credits

- [ ] Policy engine (§3.4), credits issue/redeem/expire, no-show cron

**DoD:** test #7 passes.

### Phase 6 — POS-lite + expenses + reports

- [ ] `/app/pos` (≤3 taps), `/app/expenses`, all six reports + CSV export

**DoD:** tests #9, #10 pass against seeded fixtures.

### Phase 7 — Polish & ship

- [ ] 360px-wide pass on every staff screen; empty states; loading states; error toasts in plain Taglish-friendly wording; favicon/OG tags; README (setup, cron config, demo logins); deploy to Vercel

**DoD:** full walkthrough script in README executed successfully on a real phone.

---

## 12. Definition of Done — Acceptance Tests

1. **Concurrency:** two parallel `createBooking` calls for the same `(unit,date,session)` → exactly one succeeds; the other gets the friendly conflict message. Prove with an automated test hitting the server action concurrently.
2. **Hold expiry:** a `pending_payment` booking past its deadline is expired by cron, its slots become available, hold-expired notification logged; an expired booking cannot be verified.
3. **Governance:** staff cannot edit rates/promos or apply a custom discount (UI hidden AND server rejects); a manager override without a reason is rejected; every override/rate change produces an `audit_log` row.
4. **Server pricing:** totals are computed server-side; tampering with client-submitted prices has no effect.
5. **Privacy:** screenshot bucket is private (direct URL fails); anon cannot select from `bookings`/`payments`; `public_availability` exposes zero PII.
6. **Exclusive event:** flagging one blocks every unit for that date+session and un-cancelling releases correctly.
7. **Cancellation math:** ≥7 days → credit created with correct amount/expiry, redeemable exactly once; <7 days → forfeit, no credit; resort-initiated → refund row (negative amount) allowed.
8. **Availability truth:** calendar states (available/hold/booked/blocked) always match DB after any status transition.
9. **P&L integrity:** report revenue == Σ verified payments + Σ activity sales for the range; expenses subtract; matches a hand-computed fixture.
10. **Ease of use:** activity sale ≤3 taps; check-in ≤3 taps; all staff screens usable at 360px width.
11. **Notifications:** every notification trigger calls `sendNotification()` and writes to `notification_log`; flows never fail because notification failed. (When Resend is wired up later, templates render and send correctly.)
12. **RLS:** automated check that anon/staff/manager/admin each can and cannot touch exactly what §4 says.

---

## 13. Non-Goals (MVP) / Phase 2 Backlog

- **Email sending via Resend** (requires buying a domain + DNS verification; `sendNotification()` helper is ready to wire up — one function change)
- SMS via Semaphore (env vars stubbed, code path behind a flag)
- FB Messenger API auto-replies (copy-paste button only for now)
- GCash API / payment gateway integration (screenshots only)
- Inventory/stock, HR/payroll, housekeeping, multi-property
- Customer accounts/logins (status page lookup is enough)

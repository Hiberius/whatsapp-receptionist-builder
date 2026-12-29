<p><a href="#install"><picture><source media="(max-width: 767px)" srcset=".github/cover-phone.webp"><img src=".github/cover.webp" width="100%" alt="Build your WhatsApp receptionist. An assembly leaflet in two steps shows how to put a reception bell together. The real pink bell and a screwdriver are next to it."></picture></a></p>

# Build a WhatsApp AI receptionist

A skill that teaches your AI coding agent to build an assistant that answers customers on WhatsApp and books their appointments. It knows the four mistakes that make these bots answer twice, book twice or go silent.

<p><picture><source media="(max-width: 767px)" srcset=".github/steps-phone.webp"><img src=".github/steps.webp" width="100%" alt="Three steps: A customer writes on WhatsApp. Your code checks that the message is real, and new. The database books the slot once, even if two people ask together."></picture></p>

```bash
npx skills add Hiberius/whatsapp-receptionist-builder
```

Works with Claude Code, Claude Desktop, Codex, Cursor and any agent that reads a `SKILL.md`. Python 3.8 or later, no dependencies, no network calls, 31 tests, MIT.

## The four traps

**1. The signature is over the raw body.** Parse the JSON before verifying and the digest
never matches. It presents as a wrong secret, and it is not.

**2. The 24-hour window closes on the customer's last message.** Your replies do not
extend it. A reminder sent the next day is outside it, so it must be a template
approved in advance.

**3. Meta retries.** On timeouts too. Without an idempotency table on the message id, one
customer gets two answers and, if the first one booked, two appointments.

**4. Double booking is a race.** Two requests read the same free slot in the same
millisecond. No application-level check wins that; a database exclusion constraint does.

## What it does

| Command | What you get |
|---|---|
| `signature` | Computes or verifies `X-Hub-Signature-256` exactly as Meta does, over the raw bytes |
| `window` | Whether you may send free-form or need an approved template, and how long you have |
| `payload` | Realistic webhook bodies: text, voice note, image, button, delivery status. Reuse a `wamid` and you have an idempotency test |

## How it works inside

<p><picture><source media="(max-width: 767px)" srcset=".github/how-phone.webp"><img src=".github/how.webp" width="100%" alt="Accept in under a second, decide afterwards: meta webhook, verify signature, seen this wamid?, enqueue, return 200, worker, exclude overlap, outbox, human handoff"></picture></p>

## Tools that work without a phone number

```bash
python3 scripts/wa.py window --last-inbound 2026-09-08T09:12:00Z --now 2026-09-08T15:00:00Z
```

```
window closes  2026-09-09T09:12:00+00:00
state          OPEN
remaining      18h 12m
you may send   free-form
```

```bash
python3 scripts/wa.py payload audio --from 393331234567 > voice.json

curl -X POST localhost:3000/api/webhook/whatsapp \
  -H "X-Hub-Signature-256: $(python3 scripts/wa.py signature --secret "$APP_SECRET" --body-file voice.json)" \
  --data-binary @voice.json
```

`--data-binary` matters: `-d` mangles newlines and the signature stops matching.

## Double booking is a race, so the database has to say no

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;
ALTER TABLE appointments ADD CONSTRAINT no_overlap
  EXCLUDE USING gist (
    resource_id WITH =,
    tstzrange(starts_at, ends_at) WITH &&
  ) WHERE (status <> 'cancelled');
```

Then treat the violation as a normal outcome: apologise, offer the next slot. Under real
load it fires regularly and the customer should never see a stack trace.

## A working implementation

[whatsapp-receptionist](https://github.com/Hiberius/whatsapp-receptionist) is the full
thing: Next.js, Supabase, multi-tenant, GDPR-first, 1,057 unit tests and 48 browser tests, MIT.
This skill is the reasoning behind it, usable on any stack.

## Not for

Marketing broadcasts, unofficial WhatsApp clients, or scraping. Those get numbers banned.
The Cloud API is the only path that survives contact with a real business.

## Install

One skill:

```bash
npx skills add Hiberius/whatsapp-receptionist-builder
```

Or all ten, from inside Claude Code:

```
/plugin marketplace add Hiberius/hiberius-skills
```

## Documentation

- [`SKILL.md`](SKILL.md): the skill itself, what the agent reads
- [`references/architecture.md`](references/architecture.md): webhook, idempotency, outbox, retries, escalation, what to monitor
- [`references/whatsapp-api-traps.md`](references/whatsapp-api-traps.md): the window, templates, media ids, opt-out, quality rating, delivery statuses
- [`references/booking-correctness.md`](references/booking-correctness.md): the exclusion constraint, availability subtraction, timezones and DST, Google Calendar
- [`references/gdpr-and-data.md`](references/gdpr-and-data.md): retention, PII redaction, Art. 15 and 17, tenant isolation, credentials

## Related skills

- **[ad-comment-moderation](https://github.com/Hiberius/ad-comment-moderation)**: the other half of a Meta presence: what happens under the ad
- **[always-on-agent](https://github.com/Hiberius/always-on-agent)**: the same queue and approval thinking, on your own machine
- **[invisible-text-forensics](https://github.com/Hiberius/invisible-text-forensics)**: an inbound message is attacker-controlled text

## Who makes this

[Generation L](https://generationl.agency/?utm_source=github&utm_campaign=whatsapp-receptionist-builder) is a lead generation agency in València, run by Christian Calabrò, in design and marketing since 2009. We draw the ads, build the pages and write the code. The finished version is [whatsapp-receptionist](https://github.com/Hiberius/whatsapp-receptionist): if you want it running in your clinic, salon or studio, we install it.

**[Get a proposal](https://generationl.agency/get-a-proposal?utm_source=github&utm_campaign=whatsapp-receptionist-builder)** or write to [christian@generationl.agency](mailto:christian@generationl.agency). Christian answers.

## Contributing

Issues and pull requests are welcome.

## License

MIT.

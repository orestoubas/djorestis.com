# CLAUDE.md — djorestis.com

Four-language marketing site (EN/FR/NL/EL) for Orestis Vasileiadis, "DJ Orestis",
a Brussels-based Greek DJ. Static site built by `build/generate.py` (stdlib only),
deployed to GitHub Pages from a clean-room copy via `tools/deploy.sh`.

## CRM is not optional

Every enquiry that arrives at `info@djorestis.com` is a lead, and HubSpot is
where leads live. The mailbox is not the CRM. If a thread moves and HubSpot
does not, the pipeline is wrong within a week, and nobody notices until a
€2,000 wedding turns out never to have been recorded.

**On every mail handled — received, answered, or chased — do the HubSpot write
in the same turn.** Not later, not "I'll note it". The same turn.

| What happened in the mailbox | What changes in HubSpot |
|---|---|
| New enquiry arrives | Create contact, company (if there is one), and deal. Deal name carries client, event type, venue and date |
| Quote sent | Stage → Send Quote (`presentationscheduled`), set `amount` |
| They replied, still talking | Stage → Follow up (`decisionmakerboughtin`) |
| Date or terms agreed | Stage → Decision (`contractsent`) |
| Booked | Stage → Event Booked (`closedwon`) |
| Declined, or event date passed with no booking | Stage → Event Cancelled (`closedlost`) |
| Reminder sent with no reply | Leave the stage, but log the reminder |

An event date that has passed while the deal sits in an open stage is a lost
deal. It is never still "in progress".

### Portal

HubSpot portal **144419104**, named "Sounds Greek Events". EUR, Europe/Brussels,
`app-eu1.hubspot.com`. The portal is shared with Dynamic Marketing prospecting
data, so a company list returns ~90 roofing and property firms that have nothing
to do with the DJ business. Filter, do not assume.

Pipeline `default` = "Event Booking":

```
appointmentscheduled   First Contact
qualifiedtobuy         Appointment Scheduled
presentationscheduled  Send Quote
decisionmakerboughtin  Follow up
contractsent           Decision
closedwon              Event Booked
closedlost             Event Cancelled
```

Form submissions from the site arrive with the subject `Quote request — <name>
— <event type> — <date>` and carry name, email, phone, event type, date,
location, guest count and budget. Every one of those fields has a home on the
deal or the contact. Test submissions (sender "Test depuis Claude", "Version
check", or Orestis himself) are not leads and must not be created.

## Pricing floor

Published floor is €600 for a Brussels private party. Quotes below that need a
reason — the €400 Open Mind two-hour slot was a one-off and is not a precedent.
On GigHeaven the listed prices are grossed up by ÷0.9 because the platform takes
10%, so the net still clears the floor.

## Facts worth not rediscovering

- VAT BE 0785.520.639 · +32 471 42 44 14 · info@djorestis.com
- Venues actually performed at are in the Wix events calendar
  (`soundsgreekevents.be`), which also carries other DJs' nights — a night is
  only his if the title or short description names him
- Named corporate clients he has cleared for public use: Freshfields,
  Boston Consulting Group
- Google Search Console: the query report hides anonymised queries, so the
  **page** report is authoritative for click totals
- He prefers to conduct business in English, and says so to French-speaking
  clients rather than struggling through

## Hard rules

1. **Never publish an unverified fact about him.** No invented venues, no
   guessed social handles, no client names he has not cleared.
2. **Nothing outward-facing without per-action approval** — no posting as him
   to Google Business Profile, no replying to reviews, no sending mail he has
   not seen.
3. **Secrets never land in this repo.** Cloudflare values are type Secret, not
   Variable. `wrangler.toml` deliberately carries none.
4. **Editing is not deploying.** A commit updates no page. `tools/deploy.sh`
   does, and it pings IndexNow afterwards.

## Commands

- `python3 build/generate.py` — regenerate all 164 pages
- `python3 tools/fetch-events.py` — refresh events from the Wix calendar
  (preserves editorial fields; refuses to write an empty list)
- `tools/deploy.sh` — clean-room copy to the public repo, then IndexNow

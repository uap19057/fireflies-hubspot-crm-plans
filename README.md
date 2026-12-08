# AI meeting notes with CRM integration: what Fireflies.ai writes into HubSpot, what the four plans cost, and which teams should buy something else (full plan table, credit limits, trial and refund rules)

Fireflies.ai is a Premier-tier app in HubSpot's marketplace, with 12,000 installs and a 4.0/5 average across 90 reviews on that listing. The part relevant to CRM integration is narrower than the marketing copy. Meeting notes and transcripts land on contact and company records, action items turn into HubSpot tasks, and HubSpot Dialer calls get recorded and transcribed without anyone pressing a button.

Pricing runs from $0 on Free to $39 per seat per month on Enterprise. Pro is $10 per seat per month billed annually, Business is $19. Both cost noticeably more month to month, and the AI credit system sits on top as a second, separate bill.

Below: the four plans and what each one gates, the exact objects the HubSpot sync touches, the credit rules that add cost after you've chosen a plan, and where tl;dv, Fellow, Avoma or Sembly AI are the better fit.

> **Quick pick:** a team of 3–10 reps running 30–60 minute calls should start on Business at $19 per seat per month billed annually ($228 per seat per year). Pro at $10 only makes sense if every meeting ends inside two hours and you don't need admin analytics. Free is a real test drive, but 400 minutes of storage runs out in a couple of weeks of normal use.
> 👉 [See the current Fireflies plan list and start the 7-day Business trial](https://fireflies.ai/pricing?fpr=li-e41421)

## All four Fireflies plans, side by side

| Plan | Who it's for | What actually changes | Price | Billing | Start |
| --- | --- | --- | --- | --- | --- |
| **Free** | One person testing the workflow | 400 min storage, 2-hour meeting cap, 20 AI credits, 100+ transcription languages, AskFred, API access | $0 | — | [Free plan](https://fireflies.ai/pricing?fpr=li-e41421) |
| **Pro** | Individuals and small teams | Unlimited summaries and downloads, storage above Free, meetings still capped at 2 hours | $10/seat/mo annual, $18/seat/mo monthly | $120/seat/yr or $216/seat/yr | [Pro plan](https://fireflies.ai/pricing?fpr=li-e41421) |
| **Business** | Teams of 3–15 that live in the CRM | Meetings up to 3 hours, 8,000 min storage per seat, admin analytics, private channels, 30 AI credits | $19/seat/mo annual, $29/seat/mo monthly | $228/seat/yr or $348/seat/yr | [Business plan with 7-day trial](https://fireflies.ai/pricing?fpr=li-e41421) |
| **Enterprise** | Compliance-heavy organizations | SSO, SCIM, audit logs via API, HIPAA with BAA, private storage, custom retention, transcript-only mode, super admin, 50 AI credits | $39/seat/mo | Annual only, no monthly option | [Enterprise plan](https://fireflies.ai/pricing?fpr=li-e41421) |

Annual billing saves 44% on Pro and about 34% on Business. The full year is charged up front even though the pricing page displays a monthly figure, so a 5-seat Business team pays $1,140 at once rather than $95 a month. On monthly billing the same five seats cost $1,740 across the year.

Seats are created the moment you add someone to the workspace. Admins count. If you invite a teammate during the trial, they're billed as a paid seat when the trial converts.

Free has one condition worth reading before you plan around it. Accounts created on or after 1 September 2026 get unlimited transcriptions only if the Auto-join calendar setting is switched on. With Auto-join off, Free stops at three meeting transcriptions. The plan also hands out a small one-off pool of transcription credits: three from the web bot, five from the Chrome extension, ten from the mobile app.

## What Fireflies actually writes into HubSpot

The integration pushes data in both directions, and the direction people underestimate is the inbound one. Fireflies reads HubSpot contacts and uses them to populate deals, deal pipelines, owners and companies, which is how a meeting gets attached to the right open opportunity instead of sitting on a contact record nobody checks.

The outbound mapping:

| Fireflies data | Lands in HubSpot as |
| --- | --- |
| AI meeting notes | Contact records |
| AI meeting notes | Companies, deals, notes |
| AI action items | Tasks |
| Meetings | Calls |
| Meetings | CRM associations, webhooks |

Three features sit on top of that table and don't show up in most integration roundups:

**Custom app cards inside contact records.** Soundbites, meeting summaries and engagement metrics render on the contact itself, so a rep checking an account sees the last call's key moments without opening Fireflies.

**HubSpot Dialer transcription.** Calls made through HubSpot's dialer get recorded, transcribed and logged as notes and summaries automatically. If your team makes first-touch calls through the HubSpot dialer rather than Zoom, this removes a manual step that most notetakers don't cover at all.

**Selective sync by keyword, topic and action item.** You can route only certain note types to the contact timeline. The example Fireflies gives is a customer mentioning a competitor, which can be auto-added to that contact's timeline as a flagged event. Teams that don't want every internal standup cluttering a deal record can filter at the source instead of cleaning up afterwards.

## Beyond HubSpot: which CRMs are actually covered

Fireflies lists 13 CRM integrations: Affinity, Attio, Close, Copper, Freshsales, HubSpot, Microsoft Dynamics 365, Pipedrive, Salesflare, Salesforce, Zendesk Sell, StartDeliver and Zoho.

Depth varies by CRM, and that matters more than the length of the list. The HubSpot integration is the one with app cards, dialer transcription and selective sync documented in detail. Salesforce is described as logging calls, transcripts and notes under the appropriate contacts and companies. Zoho and Close are described as receiving transcript data after a meeting. If your CRM is Zoho or Close, confirm what the sync writes before you assume it matches the HubSpot behaviour.

## The second bill: AI credits

Plan prices don't include advanced AI usage. Fireflies meters that separately through AI credits, and the pool is shared across the whole workspace rather than allocated per person. A 10-person Business team shares 30 credits, which works out to three per person for the life of the pool.

Credits pay for AI Skills, the Personal Assistant, Voice Agents, Sales Assist, the Slack Assistant, AskFred during live meetings, Magic Soundbites, and **CRM autofill**. That last one is the item to watch in this context. If you're buying Fireflies specifically to have meeting data populate CRM fields automatically, you're spending from a limited shared pool to do it. Standard transcription, summaries and recap emails don't draw credits.

Running out means buying more: add-ons start at $5 per month for 50 credits and scale to $600 per month for 10,000, with 20% off on annual billing. Fireflies' own documentation notes that credits are charged per query with no fixed exchange rate, so you can't convert a balance into a number of meetings in advance.

One inconsistency to know about: the billing guide describes the starting pool as one-time and non-expiring, while the Free-plan help page calls the 20 credits monthly. Plan your budget on the smaller interpretation and treat a refill as a bonus.

👉 [Check the Business plan's current per-seat price and included credit pool](https://fireflies.ai/pricing?fpr=li-e41421)

## Trial, refunds and discounts

The trial is seven days of Business. A credit card is required, each account gets one trial, and the account converts to a paid Business subscription automatically if you don't cancel. Cancel in Settings → Account → Cancel under Subscriptions. You keep paid features until the end of the cycle and drop to Free with your meetings intact. A separate credits subscription has to be cancelled on its own.

Refunds are narrow and the documentation doesn't fully agree with itself. The refund policy offers a full refund on a monthly plan active for seven days or less with three meetings or fewer, and on an annual plan active for seven days or less with 20 meetings or fewer. Annual plans get no pro-rated refunds. A separate subscription-management page states flatly that no refunds are offered on subscriptions or credit purchases. Get the answer in writing from support before you rely on it.

Students, NGOs and nonprofits get 10% off Pro, Business or Enterprise on monthly and annual billing. The article describing that discount was last updated roughly a year ago, so confirm it still applies.

Treat any price you see on a marketplace listing with suspicion. HubSpot's own Fireflies page carries a disclaimer that its pricing display was last updated 08 August 2025 and that HubSpot takes no responsibility for partner pricing. Prices move; the checkout page is the only source that counts on the day you buy.

## How Fireflies compares to tl;dv, Fellow, Avoma and Sembly AI

Each of these solves the same core problem with a different bias. Only verified details are listed; where a vendor's own documentation doesn't state something, it says so.

| Tool | Where it syncs | The detail that changes the decision |
| --- | --- | --- |
| **Fireflies.ai** | 13 CRMs including HubSpot, Salesforce, Pipedrive, Attio, Zoho, Dynamics 365 | Keyword/topic-filtered sync, action items become tasks, HubSpot Dialer transcription, custom app cards. HubSpot Marketplace rating is 4.0/5 from 90 reviews, with 21% of those at 1–2 stars |
| **tl;dv** | Pipedrive, per its marketplace listing | Auto-creates Pipedrive contacts for attendees who aren't in the CRM yet, updates deal stages and fields based on what was said on the call, maps highlights to custom fields. 30+ languages, free to start |
| **Fellow** | HubSpot, two-way | Notes and AI recap arrive **three hours after the call ends**; creates a new HubSpot meeting if no calendar match exists; action items become tasks assigned by name match. Needs a workspace admin to connect at org level, then available on Solo, Business and Enterprise |
| **Avoma** | CRM sync described in general terms, two-way | Structured summary **within two minutes** of the call ending, Smart Categories, and field mapping for MEDDIC, SPICED and BANT. 60+ languages, 4.8/5 on G2 |
| **Sembly AI** | Attio | Matches participants to Attio records by email, lets you choose summary only, action items only, or full transcript, and filter which meetings sync at all. Version 1.0, released February 2026 |

Two gaps in Fireflies' public documentation are worth flagging. It doesn't state a sync delay, so you can't compare it to Avoma's two minutes or Fellow's three hours on paper. And its HubSpot listing describes CRM data flowing into the meeting record and cards, but not a pre-call panel that briefs a rep on deal stage before the call starts, which is what Fellow documents. If pre-call context is the reason you're buying, ask support directly.

## When Fireflies isn't the right pick

**Your CRM is Pipedrive and you want deal stages updated automatically.** tl;dv documents exactly that, plus automatic creation of contacts who aren't in Pipedrive yet. Fireflies covers Pipedrive, but the automation depth you're describing is tl;dv's pitch.

**Your team is managed on MEDDIC or SPICED and needs those fields written back both ways.** Avoma's field mapping for named sales methodologies is the specific capability here, and its two-minute summary turnaround is the fastest documented in this group.

**You're on Attio and want to share as little as possible.** Sembly AI lets you sync summaries only, matched by participant email, with meeting-level filtering.

**A three-hour wait before notes hit HubSpot breaks your follow-up process.** That's Fellow's documented timing. If a rep sends a follow-up within the hour, the CRM won't reflect it yet.

**You need proof before committing a team.** 21% of the 90 HubSpot Marketplace ratings are one or two stars. That's a rating distribution, not an explanation, and the listing doesn't publish enough review text to say why. Run the seven-day trial with three or four real calls, including one HubSpot Dialer call and one where you want filtered sync, then decide.

👉 [Start with Free, then move to Business when storage runs out](https://fireflies.ai/pricing?fpr=li-e41421)

## FAQ

**Does Fireflies integrate with Salesforce and Pipedrive?** Yes. Both are on the supported CRM list along with Attio, Close, Copper, Freshsales, Dynamics 365, Salesflare, Zendesk Sell, StartDeliver, Zoho and Affinity. Confirm what each sync writes, since documented depth differs from the HubSpot integration.

**Is there a free plan?** Yes. 400 minutes of storage, a two-hour cap per meeting, 20 AI credits, and unlimited transcription only if Auto-join is enabled for accounts created from 1 September 2026.

**How much does it cost for five people?** On Business with annual billing, $1,140 per year. On monthly billing, $1,740 per year. Pro for five seats is $600 annually or $1,080 monthly.

**Can I get a refund?** Only within seven days of activation, and only if usage stays under three meetings on a monthly plan or 20 on an annual plan. Annual plans aren't refunded pro rata.

## Before you enter a card number

Pick by constraint, not by feature list. Meetings longer than two hours or a team that needs admin analytics: Business. One person, short calls, no downloads needed: Pro annually. Compliance requirements around SSO, retention or HIPAA: Enterprise, and talk to sales because it's annual-only.

Three things to confirm at checkout, in this order. The per-seat price shown for your billing cycle, since marketplace listings can lag by more than a year. Whether your CRM's integration writes what you expect, especially if it isn't HubSpot. And the refund window in writing, because the policy page and the subscription page don't say the same thing.

👉 [Open the Fireflies pricing page and confirm the current plan prices](https://fireflies.ai/pricing?fpr=li-e41421)

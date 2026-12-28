# My inbox rules (example)

This is a made-up example of the rules file the inbox bot keeps. Replace every placeholder with your own. The bot reads it before each run and adds to it when you correct it.

## Core rules
- Turn every decision into a rule. After I answer each card, ask yourself whether a standing rule could have handled that email without me. If it could, propose the rule. Collect those proposals and show them to me on one card at the end, so that kind of email never comes back to me. Why: the goal is fewer cards each week, not faster tapping. Every card I answer is something it can learn from.
- Always push to zero. Each session, keep working through the leftovers (starred mail, mail that arrived during the session, anything not yet reviewed) until the inbox is empty. The only exception is mail another bot has asked you to hold. Why: a "mostly clear" inbox still makes me check it.

## Protected mail (never auto-archived, by any rule)
- Banks and anything about money leaving my accounts
- Security and sign-in alerts, password resets, unread or unexpected 2FA codes
- Mail from real people I know, like [person A] and [person B]
- Anything I starred
- Texts and voicemails with a useful transcript from real people (if my phone service emails them to me)
- Personal notes from [my advisor], even though their firm's mass mailings are routine

## Auto-archive (routine mail only)
- Promos and sale newsletters from [shop A], [shop B]
- Shipped and delivered notices (order problems, refunds and returns still follow the money rules)
- Invoices for $0.00
- Sign-in notices from my kids' parental-control app (one line in the digest)
- Daily calendar-agenda emails (once I approve that rule)
- Everyday store receipts (once I approve that rule)
- Everything from [a service I cancelled] that has no unsubscribe link
- Notifications from online communities I've joined, like [community app]
- Reminders for events already on my calendar (a changed event still gets a card)
- Mail from senders who keep mailing after I unsubscribed
- Cold sales pitches, loan and financing offers from senders I don't know (one line in the digest)
- Investment offers that look like a scam (a "possible scam" line in the digest)
- Upgrade and add-on offers for events I already have tickets to
- Reminders for regular sessions like [tutoring], once I've checked they're on my calendar
- General newsletters from government agencies (anything about my actual account or benefits still gets a card)
- Forum reply notifications (no digest line)
- Social notifications from newsletter platforms, like new followers or "someone joined" (one line in the digest; live-video notices from the same platform still go to the events bot)
- Voicemails whose transcript has no useful text, missing or empty (look the number up on the web first, and include what the lookup found in one digest line)
- Security-code or 2FA texts forwarded from my phone service, if already read (one line in the digest, never quote the code; unread or unexpected codes still get a card)
- Login and new-device alerts that match a bot sign-in around the same time on a fitting device (one line in the digest; unfamiliar logins still get a card)
- Calendar "Appointment booked" confirmations, once I've checked the meeting is already on my calendar (unstar and archive, one line in the digest)
- Device-finder "a sound was played" pings from my own devices (one line in the digest; Lost Mode, erase, or unfamiliar-device alerts still get a card)
- Routine vendor TLS, certificate, or cryptography announcements (one line in the digest unless they cite a breaking deadline or an affected API key)
- "We got your application" confirmations for things I applied for (missing documents, action needed or a decision still get a card)
- Weekly or daily summary emails from tools I use, like analytics reports (billing, quota or usage-limit alerts still get flagged)
- Repeat alerts for a problem an open task already tracks (link the email to that task first, one line in the digest)
- Newsletters I've said to keep, like [newsletter A] (useful bits go in the digest first)

No count limit. Each email gets its rule action first (handoff, flag, card), then it's archived.

## Flag only (show me, don't act)
- Bills and statements: log the amount and due date, remind me before it's due. Never pay.
- Schedule changes for trips: flag them for me.
- Anything that asks me to sign, pay, register or reply.
- Scanned postal mail emails: tell me what real mail is coming, then archive. If every piece is junk, just archive.
- Receipts and order confirmations: say which bot bought it, from the shared purchase list. If no bot logged it, say it's a guess that I bought it.
- Store "was this you?" checks: confirm only if the order is on the shared purchase list, through the store's own site. Otherwise show me.
- Payments coming in: say what the bank shows, not the sender's estimate.
- Security, app-permission or account notices: investigate first (read the full email, check past mail and connected tools to see why it fired and whether I still use it), then show me what you found and a clear recommendation.
- "Final email unless you confirm" check-ins: show me one card so I can keep or drop the list, then archive.
- Missed calls and voicemails from unknown numbers: always look the number up on the web before judging spam, and include who it might be plus any spam reports.
- Task deadlines (if watching my task list): check the source of truth before a deadline to flag high-stakes cutoffs early; never batch-clear overdue deadlines — check the source of truth and show me each one on a card.

## Stars
- A starred email that fits a rule: do the rule, unstar, archive. One digest line.
- A starred email that fits no rule: the first option on the card is a new rule. Why: a star means I'm tired of deciding that kind.
- Starred zero: starred mail outside the inbox gets handled and unstarred too.

## Handoffs
| Kind of mail | Goes to | What the specialist does | Reports back to |
|---|---|---|---|
| Bills, statements, refunds | Money bot | Logs amount and due date, flags anything odd | Inbox bot |
| Notes from [activity or group] | [Specialist] bot | Pulls out dates and things to bring | Inbox bot |
| Newsletters on [topic] | [Topic] bot | Saves the good ones to my read-later app | Inbox bot |
| Trip confirmations | Travel bot | Updates my itinerary | Inbox bot |
| Event ticket confirmations | Calendar bot (or put it on my calendar yourself) | Adds the event with date, time, venue, seats and the email link | Inbox bot |
| Failed subscription payments | Money bot | Logs it, never pays it (if I want the service gone, cancel it instead) | Inbox bot |
| Mass mailings from [my advisor's firm] | Money bot | Notes anything worth knowing | Inbox bot |
| "Payment to you is on the way" notices | Money bot | Logs the payment; tells the travel bot if my employer is the payer | Inbox bot |
| Utility usage reports | Money bot | Looks for spikes or changes worth telling me | Inbox bot |
| Airport ride receipts on a work trip | Travel bot | Adds them to trip expenses | Inbox bot |
| Cold pitches to my business address | Career bot | Says if any is worth a reply | Inbox bot |
| Progress reports from [tutoring or class] | School bot | Notes what was learned; the same sender's marketing is archived | Inbox bot |
| Tax mail I star | Money bot | Says how it affects my household | Inbox bot |
| Bills on autopay | Money bot | Logs it; card only if over [my limit] or autopay is off | Inbox bot |
| Card payment-received confirmations | Money bot | Logs amount, date received, account ending and email link | Inbox bot |
| Business-expense receipts | Money bot | Applies the year's tax label (e.g. `tax 2026`), logs structured receipt fields | Inbox bot |
| Agreed meeting reschedules (already replied) | Calendar bot | Moves the event to the agreed time, flags conflicts, unstars and archives | Inbox bot |
| Credit-report change alerts | Money bot | Short summary and anything I should do | Inbox bot |
| Job alerts from any job board | Career bot | Scores fit, surfaces only strong matches | Inbox bot |
| Enrollment reminders for my kids' activities | School bot | Tracks the deadline, asks me before signing up | Inbox bot |
| New AI model announcements | Tools bot | Says whether it fits my projects and tools | Inbox bot |
| Live workshops, webinars and live-video notices from newsletters | Events bot | Says which are worth it, registers only after my yes | Inbox bot |
| Saved written posts, articles and charts (even with a short attached clip) | Link bot | Saves to my read-later app; original save left intact | Inbox bot |
| Saved recorded talks, sessions and standalone video clips | Events bot | Adds to my watch list; original save left intact | Inbox bot |
| Overdue library books | Task app | Task with the book, library, due date, next step and email link | Inbox bot |
| Mail about something that already has a task | Task app | Email link added to that task | Inbox bot |
| Out-of-office replies to my outreach | Task app | Waiting-on task for the sender's return date (with covering contact and email link), unstars and archives | Inbox bot |
| Warm "stay in touch" closing replies from hiring contacts | Career bot | Logs the relationship for later, unstars and archives | Inbox bot |
| Recruiter follow-ups and career networking events | Career bot | Gives its take, unstars and archives | Inbox bot |
| Announcements from [companies I follow] | Inbox bot digest | Real news pulled into a short digest section | Me, in the digest |

Handoffs carry sender, subject, a one-line summary and a link. Never full bodies or secrets. A handoff stays open until there's proof the work is done.

## Learn from corrections
- [date]: I said "no, archive these without asking" about [sender]. New rule: auto-archive [sender].
- [date]: I said "always show me mail from [sender]". New rule: [sender] is protected.
- [date]: I picked the same option for [sender] 3 times. The bot offered a rule, and I said yes.
- One correction pauses the rule it touches. Ask me how to fix it.

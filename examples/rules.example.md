# My inbox rules (example)

This is a made-up example of the rules file the inbox bot keeps. Replace every placeholder with your own. The bot reads it before each run and adds to it when you correct it.

## Protected mail (never auto-archived, by any rule)
- Banks and anything about money leaving my accounts
- Security and sign-in alerts, password resets, 2FA codes
- Mail from real people I know, like [person A] and [person B]
- Anything I starred
- Texts and voicemails from real people (if my phone service emails them to me)
- Personal notes from [my advisor], even though their firm's mass mailings are routine

## Auto-archive (routine mail only)
- Promos and sale newsletters from [shop A], [shop B]
- Delivery updates once the package is marked delivered
- Daily calendar-agenda emails (once I approve that rule)
- Everyday store receipts (once I approve that rule)
- Everything from [a service I cancelled] that has no unsubscribe link

Brake: if one run would auto-archive more than 50 emails, stop and ask once before archiving any of them.

## Flag only (show me, don't act)
- Bills and statements: log the amount and due date, remind me before it's due. Never pay.
- Schedule changes for trips: flag them for me.
- Anything that asks me to sign, pay, register or reply.

## Handoffs
| Kind of mail | Goes to | What the specialist does | Reports back to |
|---|---|---|---|
| Bills, statements, refunds | Money bot | Logs amount and due date, flags anything odd | Inbox bot |
| Notes from [activity or group] | [Specialist] bot | Pulls out dates and things to bring | Inbox bot |
| Newsletters on [topic] | [Topic] bot | Saves the good ones to my read-later app | Inbox bot |
| Trip confirmations | Travel bot | Updates my itinerary | Inbox bot |
| Mass mailings from [my advisor's firm] | Money bot | Notes anything worth knowing | Inbox bot |

Handoffs carry sender, subject, a one-line summary and a link. Never full bodies or secrets. A handoff stays open until there's proof the work is done.

## Learn from corrections
- [date]: I said "no, archive these without asking" about [sender]. New rule: auto-archive [sender].
- [date]: I said "always show me mail from [sender]". New rule: [sender] is protected.
- [date]: I picked the same option for [sender] 3 times. The bot offered a rule, and I said yes.
- One correction pauses the rule it touches. Ask me how to fix it.

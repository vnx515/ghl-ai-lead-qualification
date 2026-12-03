# GHL AI Lead Qualification: Is the $50/Month Native Bot Enough, Why Do Answers Go Missing, and When Is CloseBot Worth Adding?

GoHighLevel's own AI can qualify leads without a third-party tool. Conversation AI runs the SMS and web chat conversation, Voice AI runs the phone call, and the add-on costs $50 a month for 1,000 AI replies plus 100 voice minutes, or $97 for unlimited use under fair use, charged per sub-account on top of your normal call and SMS bill.

Whether you get usable qualification data out of it depends far more on two settings than on the model: whether every question is mapped to a real contact field, and whether the handoff to a human carries the answers with it. What follows covers those two, the real monthly cost at volume, and the point where a separate tool like CloseBot starts earning its subscription.

> **Quick answer:** SMS and web chat at modest volume, the $50 AI Employee Growth add-on covers most sub-accounts. Phone calls in the mix, or more than roughly a thousand AI replies a month, go to $97 Unlimited. Multi-branch conversation logic, personas and per-client re-billing across many sub-accounts, with text-only being acceptable, is where CloseBot fits. 👉 [See CloseBot's plans and free tier](https://app.closebot.com/a?fpr=li87)

## The two AI Employee plans, and what sits outside them

| Plan | What's included | Price | Billing | Fits |
| --- | --- | --- | --- | --- |
| AI Employee Growth | 1,000 Conversation AI replies + 100 Voice AI minutes | $50/month | Per sub-account, monthly | Single location or small agency, SMS and chat first |
| AI Employee Unlimited | Unlimited use under fair use | $97/month | Per sub-account, monthly | Call handling plus messaging, higher lead volume |
| No AI Employee plan | Conversation AI and Voice AI billed by usage | Usage-based | Per sub-account | Testing, or very sporadic volume |

Prices above come from GoHighLevel's own AI pricing documentation as published in October 2026. HighLevel states that AI pricing can change, so confirm the number inside the app before you quote a client. Two costs sit outside both plans: the phone system's call and SMS charges, and any third-party tool you stack on top.

There is also a default that catches people mid-month. When the included quota runs out, extra usage is **paused** rather than billed. The agent simply stops replying until someone in the agency account turns on Extra Usage. If your bot goes quiet on the 22nd of the month, that switch is the first place to look.

## What Conversation AI and Voice AI each handle

|  | Conversation AI | Voice AI |
| --- | --- | --- |
| Channels | SMS, web chat, other connected messaging | Inbound and outbound calls, plus a voice chat widget |
| Where it lives | AI Agents > Conversation AI | AI Agents > Voice AI |
| How answers are saved | Bot Goals map each question to a contact field | Update Contact Field action, during or after the call |
| Booking | Appointment Booking goal on a chosen calendar | Book Appointment action mid-call |
| Handing off | Human Handover action, email notifications, workflows | Call Transfer to a person, or Agent Transfer to another AI agent |
| Number requirement | A2P 10DLC registration for US business texting | LC Phone or Twilio numbers only |
| Metered in | AI agent responses | AI agent minutes |

The split matters for budgeting because the two meters are separate. A text-heavy flow burns replies; a call-heavy flow burns minutes. A sub-account doing both can hit one ceiling while the other sits half-used.

## Off, Suggestive, Auto-Pilot

HighLevel gives the agent three response modes. Off is off. Suggestive means a person approves every reply before it sends. Auto-Pilot lets the bot answer on its own.

Most agencies start in Suggestive and many accounts stay there long after launch, which is a reasonable trade: you catch a wrong answer before a lead sees it, at the cost of the instant response that made you buy the tool. If you're running Suggestive, someone has to be watching the inbox during business hours or the whole speed advantage evaporates.

Bot Goals is what turns a FAQ bot into a qualification tool. Each criterion you care about becomes a question the bot actually asks, and each question gets mapped through "Update Contact Field" to a real contact field. Without goals, the agent answers questions and never collects anything.

## Where GHL AI lead qualification breaks quietly

The useful output of a qualification run is three things on the contact record: the answers written into mapped fields, a tag or status reflecting the outcome, and a matching pipeline stage. A rep opening the contact should see budget, timeline and service need without scrolling a transcript.

The quiet failure sits in the first one. HighLevel's own documentation is explicit that a question left unmapped may still get asked, but the answer won't reliably land on the contact record afterward. The conversation looks fine in the log. The contact is empty. Your smart lists, reports and routing rules all run on a field that never got filled, and nothing errors out to tell you.

Two habits prevent most of it:

- Map every question to a field your sales team already uses, not a new field invented for the bot.
- Turn on **Skip if Already Filled**, or returning leads get re-interrogated about details you've had on file for months.

The handoff has its own failure mode. Human Handover assigns a team member, creates a follow-up task, sends the lead a closing message and pauses the bot so it stops replying over the top of a human. That last part is easy to miss when you're testing, and it's the difference between a clean handover and two voices answering the same thread.

Trigger it on more than success. The conditions worth chaining: qualification completed cleanly, the lead explicitly asks for a person, the bot fails to understand two replies in a row, sentiment reads negative, or the conversation turns toward a complaint or refund. Handing off only on success leaves confused leads stuck in a loop with a bot that has already lost the thread.

A handoff without context isn't a handoff. The rep should open the conversation to filled fields and a task explaining why it landed on their desk, not a blank contact and a transcript to read from the top.

## What $50 actually buys

The Growth quota is 1,000 AI replies and 100 voice minutes. A five-question qualification flow with a greeting, a few clarifications and a wrap-up typically runs 8 to 12 bot replies per conversation, which puts the included quota somewhere around 80 to 125 text conversations a month. On the voice side, calls averaging three to five minutes work out to roughly 20 to 30 calls.

Those are arithmetic on the published quota, not a promise from HighLevel. Flows that answer a lot of off-topic questions burn replies faster.

The practical reading: a single-location business generating under about 100 qualified conversations a month fits Growth comfortably. Past that, or as soon as the phone is part of the flow, the $47 jump to Unlimited costs less than the afternoon you'd spend nursing an overage.

## Who shouldn't turn this on

Three situations where the native stack is the wrong purchase right now.

You only work one channel at trivial volume. Twenty leads a month doesn't need an AI agent, and Suggestive mode at that volume is just a slower inbox.

You want prompt-level control. Conversation AI is configured through Bot Goals, business context and approved actions, not a freeform system prompt you rewrite at will, and how much of that is exposed has shifted as HighLevel has expanded the feature. Teams expecting to paste in a carefully engineered prompt and get exactly that behaviour back will be disappointed. Test the configuration in front of you rather than assuming control the product may not currently give you.

You have no one to do the wiring. The do-it-yourself route beyond Bot Goals means a Private Integration with contacts read/write scopes, custom fields for budget, service, timeline and a numeric score, a webhook to a Node.js backend calling a model API, and a public server to host it. That's a real afternoon for someone comfortable with JavaScript, REST APIs, webhooks and environment variables, and a wall for anyone who isn't.

The same goes for accuracy expectations. Ambiguous input genuinely gets misread: sarcasm, a curt one-word answer, a reply that answers a different question, a message mixing two languages. The fix isn't a better model, it's a cap on consecutive failures that routes a stuck conversation to a human, plus someone spot-checking the leads tagged cold instead of treating that tag as final.

## When the native bot runs out of room

The gap shows up when qualification logic stops being linear. Agency owners running twenty sub-accounts with different intake scripts, reschedule branches and persona-specific tones tend to hit the ceiling of what Bot Goals can express before they hit the ceiling of what the model can understand.

CloseBot connects to a HighLevel sub-account through OAuth as a conversation source, then runs the conversation from its own builder: visual job flows with nodes and personas rather than a goals list. That structure handles multi-branch logic better, and booking queries the connected calendar for real availability instead of relying on times written into instructions. The agency tier is built around re-billing clients at a markup, with a white-label client portal.

The trade-offs are worth stating plainly. CloseBot is **text-only**, so any voice qualification stays with HighLevel's Voice AI. Setup runs several hours for a full build, it's another vendor with its own metered billing on top of your GHL subscription, and you're maintaining a second system. Its free tier exists so you can build one flow and test it before committing.

The honest decision rule: start on native Conversation AI. Move to CloseBot when the conversation logic genuinely outgrows Bot Goals and you're doing it repeatedly across client accounts, not on the first sub-account that feels fiddly. 👉 [Compare CloseBot's plans and start on the free tier](https://app.closebot.com/a?fpr=li87)

## Compliance and number requirements

US business texting on a local number needs A2P 10DLC registration through The Campaign Registry. Unregistered traffic gets filtered or blocked by carriers, and no amount of prompt tuning fixes a message that never arrives. Text only leads who opted in, and honour STOP.

Outbound calls using an AI-generated voice fall under TCPA rules on artificial voice, so get consent before the agent dials. Put the limits in the agent's instructions: no promised prices, no guarantees, no legal or medical advice. Conversation AI and Voice AI keep agent and call logs, and audit logs record when an agent was turned on, off, paused or reassigned, which is what you'll want if a client disputes what the bot said.

One more configuration detail with real revenue attached: instruct the agent to offer times only after the required answers are collected. Otherwise it will happily book poor-fit leads onto a rep's calendar. Use a team calendar with round robin to spread bookings, and trigger confirmations and reminders so qualified leads actually show up.

## Before you switch it on

Run the agent against the inputs it will actually meet: one-word replies, sarcasm, an answer to a different question, a message in two languages. Confirm the handoff still fires and the field mapping still holds. Finding a misread on a test contact costs nothing; finding it across fifty real leads costs the quarter.

Then watch five numbers:

1. **Completion.** Build a smart list of contacts the agent spoke to with qualification fields still empty. A long list means questions are being skipped or never mapped.
2. **Pipeline movement.** Compare the Qualified and Not a fit stages against what reps decide after the first call.
3. **Show rate.** If AI-booked appointments no-show more often than rep-booked ones, the agent is booking too early.
4. **Transcripts.** Read a sample each week for wrong answers, awkward phrasing and missed handoffs.
5. **Prompt Optimizer.** HighLevel ships optimizers for both Conversation AI and Voice AI; use them to iterate rather than rewriting from scratch.

## FAQ

**Can GHL's AI score leads automatically?**
HighLevel has described AI scoring that tracks engagement frequency, channel preference and conversation sentiment, updating as new interactions arrive rather than on a scheduled recalculation. That's a different mechanism from a rule-based score you build yourself, where a model grades each lead 0–100 against service fit, budget and timeline and writes the result to a number field. Both exist; know which one you're relying on before you build routing on top of it.

**Why are my qualification fields empty when the conversation looks fine?**
Almost always an unmapped question, or a mapping to a field your reports don't read. Open the Bot Goals tab and check each question has an Update Contact Field action pointing at the field your sales team actually uses.

**Suggestive or Auto-Pilot?**
Start Suggestive. Move to Auto-Pilot once the answers look right across a couple of dozen real conversations, and keep a human watching the handoff queue either way.

**What's the difference between $50 and $97?**
Growth includes 1,000 Conversation AI replies and 100 Voice AI minutes. Unlimited removes the cap under fair use. Phone system call and SMS charges are separate from both.

**Can I do this without writing code?**
Yes, if Bot Goals and the Workflow AI Builder cover your logic. No, if you want custom scoring through an external model API; that path needs a hosted backend and webhook handling. Treat anything the Workflow AI Builder drafts as a first draft and review the branch conditions before it goes live.

**Does CloseBot replace GoHighLevel?**
No. It connects to a HighLevel sub-account as a conversation source and works on top of the CRM. HighLevel stays the system of record.

## Which one to buy

Text and chat only, under roughly 100 qualified conversations a month, one location: **AI Employee Growth at $50**. The quota covers it and the extra $47 buys headroom you won't use.

Phone calls in the flow, or volume past that threshold: **AI Employee Unlimited at $97**. The overage pause alone justifies it, because a bot that stops answering mid-month is worse than one that costs more.

Qualification logic with real branches, multiple personas, and the same build repeated across client sub-accounts, with text-only acceptable: **CloseBot on top**, starting on its free tier. Budget the setup hours, not just the subscription.

Two things to confirm before either purchase: the current in-app price, since HighLevel states AI pricing can move, and whether your sending numbers are already 10DLC-registered. 👉 [Check CloseBot's current plans before you add a second tool](https://app.closebot.com/a?fpr=li87)

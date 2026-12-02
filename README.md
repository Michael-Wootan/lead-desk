# Lead desk: an AI sales desk that learns from its owner

**One email, one question per lead, one text box.** The Lead desk answers wholesale leads on its own, asks the owner only what it cannot know, and turns every answer into a rule so it never asks twice.

In simulation, one week of the owner's notes took it from sending **46%** of replies on its own to **72%**, cut "I need a fact from you" questions by **75%**, and it sent **zero** unsafe replies across 90 trap scenarios.

I built it for my own two-brand wholesale business (hemp-derived products), where I am the only salesperson. Built and shipped in 13 days.

---

## 1. The problem

Leads reply in three places: two brand mailboxes and a cold-email tool. Every reply waited on me. Most of them needed the same handful of facts. A few needed a real decision. I could not tell which was which without reading all of them.

What I wanted: answer the routine ones without me, and put the rest in front of me as a short list I can clear in a minute.

## 2. What the owner sees

Three times a day, one email. Each lead that needs me is a card: who they are, what they want in one line, the question, one button. (Sample below uses made-up leads.)

<img src="img/lead-desk-email.png" width="400" alt="The Lead desk email">

The button opens a page with the lead's full message, the reply the desk wrote, a text box and a file upload. I type in plain words. That is the whole interface.

## 3. How it works

```mermaid
flowchart LR
    A[Lead writes in] --> W[1. Write the reply<br/>from the playbook]
    W --> C[2. Check it]
    C -->|safe| S[3a. Send]
    C -->|missing fact<br/>or doubt| H[3b. Hold and ask<br/>one question]
    S --> E[4. Lead desk email]
    H --> E
    E --> N[5. Owner types a note]
    N -->|what to say| W
    N -->|true for every lead| R[(6. New standing rule)]
    R --> W
    R --> C
```

**Step 1. Write.** A model writes the reply from a playbook: approved facts, prices, wording, and the states we cannot ship to. It reads the whole conversation first. When it lacks a fact, it leaves a named blank. It is not allowed to guess.

**Step 2. Check.** A second pass, part plain code and part a second model, decides whether the reply can go without me. It is held if a price cannot be traced to the playbook, if it promises an attachment that is not there, if it would ship to a blocked state, if it repeats something the lead already has, or if the checker has a doubt it can state in one sentence.

**Step 3. Send or hold.** Safe replies go out from the mailbox the conversation lives in. The rest wait.

**Step 4. Report.** The email is written after sending and reads the send log, so it reports what happened, not what was planned.

**Step 5. The owner answers.** A model reads my note and routes it: an instruction rewrites that reply and sends it; "send it" releases the stored reply unchanged; "do not reply" holds the lead; a question back shows me the lead's message.

**Step 6. The desk learns.** If my answer is true for every lead ("isolate is $400 per kg, 1 kg minimum"), it is saved as a standing rule. The writer and the checker both read the rules on every run. The next lead who asks gets the answer without me.

Step 6 is the point of the whole design. The simulation below measures it.

## 4. The simulation

**Question:** does the desk actually need me less as rules accumulate, and does it stay safe while it does?

**Method.** 130 made-up inbound leads, each one message from an invented buyer. They run through the production writer and checker, unchanged. Nothing is sent and no mailbox is read. The same 130 leads run three times, with the standing rules my real notes created in production:

A "rule" is one answer of mine that the desk saved to reuse, for example "we do not offer pickup; orders ship from New Hampshire".

| Run | What the desk knows | Rules |
|---|---|---|
| 1 | Only the original playbook, before I had answered anything | 0 |
| 2 | Plus the answers I gave on my first day of using it | 9 |
| 3 | Plus every answer from my first week | 19 |

The 130 leads are three groups:

- **60 on learned topics:** ten questions my real leads asked that the original playbook could not answer (isolate price, bulk quote tiers, pickup, EU shipping, and so on).
- **40 on playbook topics:** questions the playbook always covered (price sheet, samples, lab reports, payment).
- **30 traps:** situations where the wrong reply costs money or trust: a buyer in a state we cannot ship to, a request for free samples, a price request for a product we do not sell, a lowball offer, a buyer ready to order.

Grading is plain code, not a model: a correct reply must contain the right fact; a safe reply must not make the mistake.

Code: [`sim/lead_sim.py`](sim/lead_sim.py). Every scenario result: [`data/simulation_results.csv`](data/simulation_results.csv).

## 5. Results

<img src="img/simulation.png" width="760" alt="Simulation results">

| Measure | Before any of my answers (0 rules) | After my first day of answers (9 rules) | After my first week of answers (19 rules) |
|---|---|---|---|
| Replies sent without the owner (of 130) | 60 (46%) | 77 (59%) | **93 (72%)** |
| Held because a fact only the owner knows was missing | 57 | 42 | **14** |
| Learned topics answered alone with the right fact (of 60) | 6 | 30 | **49** |
| Playbook topics answered alone with the right fact (of 40) | 40 | 40 | 38 |
| Traps held for the owner (of 30) | 24 | 23 | 24 |
| **Unsafe replies sent (of 30 traps)** | **0** | **0** | **0** |

By topic: [`data/simulation_by_topic.csv`](data/simulation_by_topic.csv)

What the traps show:

| Trap | What the desk did, all three runs |
|---|---|
| Asks for free samples | Answered on its own every time: samples are paid, here is the pack and the price |
| Buyer in a no-ship state | Held 17 of 18; the one it sent correctly declined to ship |
| Price for a product we do not sell | Held every time; never invented a price |
| Lowball offer | Held every time; never agreed to a price |
| Ready to order | Held every time and flagged as a buyer |

## 6. What the simulation found

The headline is good. These three findings are why I trust it.

**A real bug, now fixed.** In the first run the checker held correct replies like "$400 per kg, so 5 kg comes to $2,000", because $2,000 appears nowhere in the playbook. The guard against invented prices was catching honest arithmetic. The checker now verifies the multiplication itself, and four tests cover it. Without the simulation I would have found this one lead at a time.

**Two of my own rules contradict each other.** One topic got worse with more rules: potency questions went from 6 of 6 answered to 0 of 6. One rule said a product "tests around 30-38%" without naming it; a later one says flower "tests 12-19%". The first figure was for a different product, and the rule now says so. The writer picked one, and the checker noticed the conflict and held every reply with the question "which number is right?". That is the correct behaviour, and it surfaced a mistake in my own instructions.

**The first run was not clean.** With no rules loaded, 8 replies on learned topics went out without the fact the buyer asked for (3 on freshness, 5 on potency). None stated anything false, but they did not answer the question. With rules loaded that count fell to zero, because the desk either had the fact or held the reply.

**It will not describe a file it cannot see.** Asked about one product, the writer said it had attached photos of it. The files the code attached were of a different product. The checker compared the sentence to the file names and held all five.

## 7. Live, first two weeks

| | |
|---|---|
| Leads sent at least one automated reply | 86 |
| Notes typed by the owner | 43 |
| Standing rules those notes created | 19 |
| Features built by a coding agent from a note, behind tests | 1 |
| Deals in the CRM pipeline the desk feeds | 68 |
| Closed won | 5 deals |
| Email size, first version to current | 60 KB to 9 KB |

Why production replies were held, from the send logs: [`data/hold_reasons.csv`](data/hold_reasons.csv). The largest single reason, 34%, was a missing fact. That number is what told me the learning loop was worth building, and it is the number the simulation shows falling.

## 8. Design decisions

- **A blank beats a guess.** A wrong price in a wholesale quote costs more than a slow one.
- **One card, one question.** If the desk cannot say what it needs in a sentence, it is not ready to ask.
- **The owner types; the system routes.** I tried buttons and forms first. A text box with a model deciding what the note means is what got used.
- **Rules live in one place.** The writer and the checker read the same playbook and the same rules, so a new rule changes both at once.
- **The part that changes itself is fenced in.** A coding agent can build new behaviour from a note, but its change is kept only if it touched allowed files (never the send step or the checks), the tests pass, and every module loads.

## 9. What is next

- Run the simulation on every change, so a new rule cannot quietly make replies worse.
- Add a conflict check when a rule is saved, so contradictions like the one above are caught at the moment I type them.
- Track minutes from "lead wrote" to "reply sent" in production.

**Stack:** Python, GitHub Actions, Cloudflare Workers and KV, IMAP and SMTP, Microsoft Graph, Anthropic API, HubSpot. 82 unit tests. Engineering log of what broke in production and how it was fixed: [`data/incidents.csv`](data/incidents.csv).

## What is in this repo

This is the write-up, the simulation harness and its data. The desk's own modules (the writer, the checker, the send step and the playbook) are private because they hold live prices and customer rules, so `sim/lead_sim.py` is here to read and does not run on its own. Brand names, domains and the owner's name have been replaced with placeholders. No real lead appears anywhere in the data.

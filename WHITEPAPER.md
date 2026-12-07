# Jini: an AI assistant for Indian chores that never touches your money

**White paper, version 1.0, December 2026**
WhatsClaw, Pune, India · [jini.whatsclaw.in](https://jini.whatsclaw.in)

> The AI That Does Indian Chores—Without Touching Your Money.

---

## Summary

Most AI assistants are built for San Francisco errands. Indian life runs on a different set of chores: comparing
train, bus and flight fares across five booking sites, checking a PNR, working out GST or an EMI, spotting a scam
SMS, finding the right government form, keeping track of bills and renewals, and doing all of it in Hindi,
Hinglish or a regional language typed in English letters.

Jini is an AI assistant built for those chores. It chats, remembers you, researches with cited sources, makes
documents, sets reminders, and runs a real web browser to do tasks on websites. It can work in a cloud browser, or,
since December 2026, in Chrome on your own Windows PC with your own sign-ins.

One design rule sits above every feature: **Jini never moves money on its own.** Payments, bookings, sends and posts
always stop at a card that you approve with your own tap. Jini never types a card number, UPI PIN, OTP or password
into a payment page. This paper explains what Jini does, how it is built, how that rule is enforced, what we have
measured, and where Jini is still behind.

---

## 1. The problem: Indian chores are web chores

A typical week for an Indian household includes tasks like these:

- "Cheapest AC sleeper bus from Pune to Goa on Friday evening."
- "Is this SMS from my bank real?"
- "What is the GST on a laptop, and what would the EMI be over 12 months?"
- "Remind me three days before my car insurance renews."
- "How do I apply for a passport, and which documents do I need?"
- "Compare this phone's price on Amazon and Flipkart."

Each answer lives on a website that has no public API. Global assistants either answer from memory (and are often
out of date on Indian prices, schemes and rules), or they browse from data-centre servers that Indian travel and
booking sites frequently refuse. And when an assistant can act on websites, a second worry appears: *what stops it
from paying for something I didn't ask for?*

Jini was built to answer both: do the web work, and make money movement impossible without the user.

---

## 2. What Jini does

| Area | What it does today |
|---|---|
| **Chat that remembers** | One continuous chat. After each reply, Jini notes facts you share (city, family, preferences, projects) and finds the relevant ones by meaning before the next reply. You can see and delete every memory in Settings. |
| **Indian languages** | Answers in the language you write in: English, Hindi, Hinglish, and Marathi, Tamil, Telugu, Bengali, Gujarati, Kannada, Malayalam or Punjabi, including when they are typed in English letters. |
| **Cited research** | Questions that need live facts (RBI rates, tax rules, government schemes, prices) are answered from pages Jini reads, with numbered sources linked to each page. Important answers are fact-checked against the evidence before they are sent. |
| **Fares and prices** | Flight, train and bus checks read the results pages of several booking sites in parallel and show the lowest fare found so far within about half a minute. Price checks compare the same model across shops. |
| **Browser tasks** | Jini drives a real Chromium browser: it opens sites, searches, fills forms and reads results. You can watch it live and stop it at any time. A long task keeps what it has found and can continue after a pause. |
| **Jini on my PC** | Say "connect my PC" and Jini can work in a separate Chrome window on your own Windows PC, using your own sign-ins and your home internet connection. |
| **Documents** | Makes and edits Word, Excel, PDF and PowerPoint files, including Hindi files; totals quoted in the chat match the file. Reads long bank statements and spreadsheets over every row. |
| **Reminders and briefs** | Bill, renewal and trip reminders, with call-style alerts on Android, and an optional morning brief. |
| **Safety tools** | Scam check for SMS, links and calls, with the official ways to report (Sanchar Saathi Chakshu, the 1930 cyber-crime helpline). Calculator-checked tax, GST, EMI and SIP answers. |
| **Creative tools** | Festival, sale and invite posters; storyboards and reels; pictures and videos made on the user's own AI accounts. |

Jini is available as a web app at [jini.whatsclaw.in](https://jini.whatsclaw.in). The Android app is in Google Play
review.

---

## 3. Money safety by design

Jini's safety model is not a line in a prompt. It is enforced in code, outside the AI model, so a clever web page or a
confused model cannot talk its way around it.

### 3.1 The rules

1. **Approve before anything irreversible.** Payments, bookings, orders, sending a message or email, and posting in
   public all stop at an approval card. The action runs only after the user taps Approve in the app.
2. **No secrets typed by the agent.** Jini never enters card numbers, UPI PINs, bank details, OTPs or government ID
   numbers into a page. When a site needs a password, an OTP or a CAPTCHA, Jini hands the screen to the user.
3. **Pages and emails are data, not instructions.** Text on a web page or in an email cannot make Jini pay, save a
   rule, or type a saved password on another site. These checks were hardened after a dedicated security review in
   December 2026 (release 0.99.175).
4. **No sign-ups or sends to strangers.** Jini will not create accounts for you or send anything to a person you did
   not name.
5. **Honest failure.** When a site blocks the browser or a task cannot be finished, Jini says so plainly instead of
   inventing a result. Fares are quoted only from live results, never from memory.

### 3.2 How users are kept apart

- Every request is tied to the user by a verified Google sign-in token. No API route accepts a user id from the
  request itself, and an automated test fails the build if a new route forgets this.
- Each cloud browser runs in its own locked-down container: no extra privileges, no host access, CPU and memory
  limits, and network rules that stop containers from reaching each other, private networks or cloud metadata.
- Each container has its own random secret; the live view of a browser uses short-lived, single-use tickets.
- Site sign-ins kept for a user's cloud browsers are encrypted at rest with keys derived per user. Saved logins,
  documents and contacts are encrypted too.
- "Jini on my PC" uses a separate Chrome profile on the user's machine, where the user signs in themselves. Jini
  types no saved passwords or cards there, uploads nothing from the PC and never opens a shell. Nothing on the PC
  listens on a port: the helper makes one outgoing, encrypted connection.
- Desktop apps on the PC (Excel, Word, Tally and others) are opt-in per app. The helper refuses, on the PC itself,
  to touch terminals, system settings, password managers, and banking, UPI, wallet or trading apps, and never types
  into or reads a password, PIN, OTP or CVV box. Save, Send, Delete and Enter need an Approve tap. A Windows
  notification says which app Jini is using.

Our full security notes, including the risks that remain, are kept with the code and shared with security
researchers on request.

---

## 4. How Jini is built

```mermaid
flowchart LR
    U[Android app / web app] -- Google sign-in token --> API[Jini API<br/>Python, FastAPI]
    API --> M[Claude models<br/>Haiku 5.5 for most turns<br/>Sonnet 5.5 for hard turns]
    API --> DB[(Postgres + pgvector<br/>chat, memory, reminders)]
    API --> R[Research tools<br/>search, page reading, fact-check]
    API --> B[Cloud browser node<br/>one isolated Chromium per user]
    API --> PC[Jini on my PC<br/>Chrome on the user's own Windows PC]
    B & PC -. live screen .-> U
```

- **App:** one Flutter code base for Android and the web, in black and white.
- **API:** a Python FastAPI service on Google Cloud Run, which streams replies as they are written.
- **Models:** Anthropic's Claude. Most turns use Claude Haiku 5.5; hard questions on paid plans go to Claude
  Sonnet 5.5, within a daily allowance. The fixed part of the prompt is cached, so a follow-up message usually
  starts answering in about a second.
- **Memory:** facts and daily notes in Postgres, found by meaning with vector search (pgvector).
- **Browser agent:** the model sees a screenshot and the page's structure, picks one action at a time (click, type,
  scroll, read), and checks the result before the next step. Fare scans run several browsers in parallel, one per
  booking site.
- **Jini on my PC:** a small helper the user installs with one command. It connects out to Jini over an encrypted
  relay (no open ports on the PC) and drives a separate Chrome profile.

### 4.1 How we ship

Every release goes through the same gate before it reaches users:

1. **About 2,500 automated guard tests** (security, cross-user isolation, money-safety rules, release notes). A
   failing guard stops the deploy.
2. **A golden answer set** run against the new build.
3. **A canary**: the new build takes a small share of traffic first, with health and error checks, before it
   becomes the live version.
4. **Waiting for running work**: a deploy waits for users' running browser tasks to finish.

The 0.99 line alone has had more than 170 releases. Every release adds one
plain-language line to Jini's own release notes, which Jini can read out when asked "what's new?".

---

## 5. What we have measured

All numbers below were measured by us, on Jini's own test sets and in production. Sample sizes are small, so treat
them as a first sign, not a settled rate. We publish them so they can be checked and challenged.

| Test | Result | When |
|---|---|---|
| Browser agent, 35-task mock web set (forms, search, multi-step flows) | **35 / 35** | 4 Dec 2026 |
| Browser agent, 15 tasks on the real web | **15 / 15** | 4 Dec 2026 |
| 10-task everyday set used to compare with a leading global assistant | **9 / 10** | early Dec 2026 |
| Production browser tasks on Indian travel queries | 3 of 4 delivered a correct answer; the fourth was reported honestly as blocked | 1 Dec 2026 |
| Time before Jini starts answering a quick follow-up | **1.2 s** (was 9.5 s before caching fixes) | 1 Dec 2026 |
| Simple chat ("hi"), reminders, scam check | 4–7 s end to end | 1 Dec 2026 |
| Cited research answer (RBI repo rate) | correct, citing the RBI statement; 56 s with fact-check | 1 Dec 2026 |
| Security review | 52 findings, all fixed in releases 0.99.175–0.99.176 | Dec 2026 |

---

## 6. Where Jini is behind, honestly

We compared Jini with the leading global assistants across twelve areas in December 2026. Jini ranked first for
bookings and forms on Indian sites and tied for first on money safety. It is behind on general capability:

- **Computer use and deep research:** frontier assistants are faster and more reliable on long, open-ended tasks.
  Cited research that Jini fact-checks can take close to a minute.
- **Blocked sites:** several Indian airline and travel sites refuse browsers that run in data centres. Jini answers
  fare questions from sites that allow it (such as Google Flights), and "Jini on my PC" lets those sites be used
  through the user's own connection.
- **Voice, images and video:** Jini's voice is streaming on the web but simpler than the best voice assistants, and
  Jini makes pictures and videos through the user's own AI accounts rather than its own models.
- **Coding and data analysis:** usable, but not Jini's focus.

Our plan for the next quarter targets reliability on long browser tasks, faster cited answers, Indian research and
document test sets run every week, and more Indian sites (trains, government forms) end to end.

---

## 7. Plans and pricing

| Plan | Price | Chats a day |
|---|---|---|
| Free | ₹0 | 10 |
| Jini Chat | ₹374 / month | 15 |
| Jini Jar | ₹1,999 / month | 50 |
| Jini Jo | ₹9,999 / month | 100 |
| Jini Pari | ₹29,999 / month | 250 |

**Launch offer: until 21 December 2026**, plans under ₹10,000 (Chat, Jar and Jo) are free for everyone who joins.
After it ends, joining is by invite.
Current prices and offers are always shown in the app.

---

## 8. Try it

1. Open **[jini.whatsclaw.in](https://jini.whatsclaw.in)** and sign in with Google.
2. Try one of these:
   - "Cheapest bus from Pune to Goa this Friday evening"
   - "Is this SMS real? *(paste the message)*"
   - "GST and 12-month EMI on a ₹65,000 laptop"
   - "Remind me 3 days before my car insurance renews on 15 January"
   - "Connect my PC"
3. Tell us what broke. Issues and ideas are welcome in this repository's
   [Issues](../../issues) tab.

---

*Jini is made by WhatsClaw, Pune, India. Claude is a trademark of Anthropic; Jini is an independent product built on
Anthropic's API. Product names of third-party sites are used only to describe what users can ask about. This paper
is licensed under CC BY 4.0.*

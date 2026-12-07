# Jini

### The AI That Does Indian Chores—Without Touching Your Money.

**[Try Jini free → jini.whatsclaw.in](https://jini.whatsclaw.in)** · [Read the white paper](WHITEPAPER.md)

> **Launch offer: until 21 December 2026**, the Chat, Jar and Jo plans are free for everyone who joins. After that,
> joining is by invite.

Jini is an AI assistant built for Indian life. Ask in English, Hindi, Hinglish or your own language, and Jini:

- 🚌 **Finds the cheapest bus, train or flight** by reading several booking sites at once
- 🔎 **Answers with sources**: RBI rates, GST, tax rules, government schemes, each claim linked to its page
- 🛡️ **Checks scam SMS, links and calls**, and tells you how to report them (Chakshu, 1930)
- 🧮 **Works out GST, EMI, SIP and tax** with a calculator, not a guess
- ⏰ **Reminds you** before bills, renewals and trips
- 📄 **Makes and edits** Word, Excel, PDF and PowerPoint files, in Hindi too
- 🌐 **Does tasks on websites** in a real browser you can watch live, or in Chrome on your own PC
- 🧠 **Remembers you**, and lets you see and delete every memory

### The one rule: Jini never moves your money

Payments, bookings, orders, messages and posts always stop at an **Approve** card. Jini never types your card
number, UPI PIN, OTP or password into a page. A web page or email can't talk it into paying. This is enforced in
code, outside the AI model. [How it works →](WHITEPAPER.md#3-money-safety-by-design)

### Try these

```
Cheapest AC sleeper bus from Pune to Goa this Friday evening
Is this SMS real? <paste the message>
GST and 12-month EMI on a ₹65,000 laptop
Remind me 3 days before my car insurance renews on 15 January
Connect my PC
```

### Measured, not promised

| Test | Result |
|---|---|
| Browser agent, 35-task mock web set | 35 / 35 |
| Browser agent, 15 real-web tasks | 15 / 15 |
| Quick follow-up, time to first word | ~1.2 s |
| Automated guard tests before every release | ~2,500 |

Small samples, measured by us in December 2026. Details and limits in the [white paper](WHITEPAPER.md#5-what-we-have-measured).

### Built on

Claude (Anthropic) · Flutter · FastAPI on Google Cloud Run · Postgres + pgvector · isolated Chromium containers

### Feedback

Found something Jini got wrong, or a chore it should learn? Open an [issue](../../issues). Every report is read.

---

Made in Pune by [WhatsClaw](https://jini.whatsclaw.in). White paper licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

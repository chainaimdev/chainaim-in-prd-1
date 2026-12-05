# ACTUS Mentor: Financial Modeller for Small Businesses
## 2:00 explainer, voice-over script and shot list

**Runtime:** exactly 120.0 s · 1920×1080 · 30 fps
**Voice:** professional male English voice (en-US Andrew neural voice), confident business delivery
**Music:** original score at 96 BPM; every section cut falls on a bar line
**Provenance labels on screen:** ILLUSTRATIVE (animation) · ACTUAL ACTUS MENTOR SCREEN (real capture) · CHART REDRAWN FROM ACTUS MENTOR OUTPUT

---

### 0:00–0:15 · The small business challenge  *(3D animation, illustrative)*
**Visual:** a low-poly neighbourhood bakery. Green coins flow in from customers; coral coins flow out to Rent, Wages and Suppliers. A "$50,000 loan · for a new oven" card lands, with a strip of months marked "?".
**On screen:** "Money in. Money out." → "What will it ask of my cash, and when?"

> **VO (0:00):** Picture a small bakery. Sales come in every day. Rent, wages and suppliers go out every week.
> **VO (0:07):** Now the owner wants a fifty-thousand-dollar loan for a new oven. The real question isn't, can I borrow? It's, what will this loan ask of my cash, and when?

### 0:15–0:35 · Why financial modelling matters  *(motion graphics, illustrative)*
**Visual:** a loan agreement card unfolds into a dated payment schedule. Then two loans side by side: "Loan A: small payments, one big date" vs "Loan B: bigger payments, steadily down".
**On screen:** "A model turns an agreement into a schedule." → "Same rate. Same term. Very different pressure on your cash." → "See it before you sign."

> **VO (0:16):** That is what financial modelling answers. A model turns an agreement into a schedule: every payment, every date, every amount.
> **VO (0:24):** Two loans can share the same rate and the same term, yet put very different pressure on your cash. Seeing that before you sign is the difference between planning and guessing.

### 0:35–1:15 · Introducing ACTUS Mentor  *(reveal, then REAL app screens)*
**Visual (0:35–0:40):** the ACTUS Mentor wordmark, then the idea taken from the reference video: Contract terms → ACTUS engine → Cash-flow events. "Same contract in, same cash flows out. Every time."
**Visual (0:40–1:15):** a live capture of the ACTUS Mentor app on a 3D-tilted screen:
1. Home screen ("Learning ACTUS, together.")
2. The owner's request typed into the chat
3. Time-lapse of the AI answer streaming in (it took about 70 s; labelled on screen)
4. Generated ACTUS PAM contract (JSON) with "What is a PAM Contract?" and the attribute-by-attribute explanation
5. Financial Summary: $1,000 per quarter, $12,000 total interest, $50,000 repaid at maturity
6. Click "Export as XBRL Report": the contract runs on the ACTUS server, which returns **15 cash-flow events**
7. XBRL compliance report summary, then the cash-flow charts showing the $50,000 balloon

> **VO (0:36):** This is ACTUS Mentor. It's built on ACTUS, the open standard that defines how financial contracts behave, so the same contract always produces the same cash flows.
> **VO (0:46):** The owner describes the loan in plain English.
> **VO (0:50):** ACTUS Mentor generates a standards-ready ACTUS contract, and explains every term: what it means, and why it's there.
> **VO (0:57):** It summarises the deal: twelve quarterly interest payments of one thousand dollars, and the full principal due at maturity.
> **VO (1:05):** Then the contract runs on the ACTUS engine, which returns the actual cash-flow events, date by date, with charts and a compliance report.

### 1:15–1:40 · Practical use case: comparing scenarios  *(redrawn chart + REAL second run)*
**Visual:** "Option 1 · Bullet loan (PAM)": quarterly outflow bars build to a $51,000 spike in Dec 2029 ("$51,000 due on one day"). Then the real second ACTUS Mentor run (LAM, same loan): its contract, 27 ACTUS cash-flow events and charts. The chart comes back with "Option 2 · Amortising loan (LAM)" bars and the engine totals:
- **Bullet:** total interest $12,000 · largest payment $51,000
- **Amortising:** total interest $5,500 · largest payment $5,083

> **VO (1:16):** Now compare scenarios. Option one, a bullet loan: low quarterly payments, but the full fifty thousand falls due on a single day.
> **VO (1:24):** Option two, an amortising loan: higher payments at first, a balance that falls every quarter, and less total interest.
> **VO (1:32):** Same rate, same term, very different commitments. Now the owner can see which one the bakery can actually carry.

### 1:40–1:55 · Business value  *(motion graphics)*
**Visual:** three cards: **Understand** your commitments · **Plan** for the big dates · **Decide** with evidence. "Evidence, not assumptions."

> **VO (1:41):** Structured modelling turns contracts into clear, comparable obligations. You understand your commitments, plan for the big dates, and decide with evidence, not assumptions.

### 1:55–2:00 · Closing
**Visual:** the ACTUS Mentor wordmark. "Financial modelling, made clear for small business." "Describe a contract · see its cash flows · compare your options."

> **VO (1:55):** ACTUS Mentor. Financial modelling, made clear for small business.

---

## Sources and honesty notes
- **Reference video:** the YouTube link is ACTUS Mentor's own explainer ("Natural Language Contract & Risk Modeling for Deterministic Cashflow with AI Tutoring"). YouTube's transcript could not be fetched, so its concepts were taken from the captions of the same talk's local recording (`ACTUS MENTOR -video upload.mp4`). They were adapted, not copied: contract terms → deterministic ACTUS engine → cash-flow events; natural language → valid ACTUS contract with tutoring; AI assists at input and output and never touches the computation.
- **Real screens:** captured from the live hosted app on 5 Dec 2026 with headless Edge through a local pass-through proxy (needed only because the automated browser refused to open the raw IP address). Nothing in the UI was changed. Server IP addresses visible in the app are blurred.
- **Time-lapse:** the AI's answer took about 70 s to stream; it is shown as a labelled time-lapse. Typing, scrolling and the ACTUS run are shown at capture speed.
- **Comparison chart:** redrawn from the cash-flow events the ACTUS engine returned in the two runs. Totals are the engine's figures.
- **LAM caveat:** in the LAM run, the generated contract anchored the first principal instalment on the disbursement date. The ACTUS engine therefore computed $5,500 total interest, while the AI's written summary in that run states $6,500. The video uses the engine figures, footnotes the anchoring, and does not show the AI's LAM summary text.
- **Fictional:** the bakery and its owner. The loan terms are an example typed into the real app.
- **Not mentioned:** ADTI, digital assets, Bitcoin, cryptocurrency.

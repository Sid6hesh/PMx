# PMx
Goal Glidepath

A goal-first planner concept for first-time earners in India. Know on day one if you’ll make your date, and what to do when prices or markets move.

Built for PMx 2027 (UDGAM, IIT Guwahati), Round 1, on the Groww problem statement Goal-First Investing with AI.

Live demo: https://YOUR-USERNAME.github.io/YOUR-REPO-NAME (replace with your link after deploying)

All figures are hypothetical and for this exercise only. They are not forecasts, guarantees or investment advice.

The problem

Young earners save for concrete goals 6 to 36 months away, such as a bike, a laptop or a camera. Prices keep rising, markets fall, and incomes change. Most apps start from products ("which fund?"), not from the goal ("will I make the date?"), so users decide alone, guided by friends and finfluencers.

The idea

One plan per goal, adjusted only with the user’s approval.

Rules decide the money. The allocation logic is fixed, explainable and auditable.
AI handles language. In the full product, an AI model understands the goal in the user’s own words and explains each decision in their language.
Safe first. The safe part of the plan must reach the target on its own. Equity is only an optional extra, and it is wound down as the date nears.
Consent first. Nothing changes until the user taps Approve.
What this demo does

A clickable, phone-style web app with a working allocation engine.

Goal: type a goal in words, for example Bike, ₹1.2 lakh, in 2 years. The demo reads it with simple rules. The product would use an AI model.
Can you make it?: shows the inflation-adjusted target, the safe projection, the gap, and ways to close it (save more, wait, choose a cheaper model). It never suggests taking more market risk.
Your plan: a safe plan, or a safe plan plus a small growth part. Approval needs a consent tick.
My goals: move through time with a slider and run six moments that matter: market falls 15%, market rises 25%, price rises 10%, interest rate cut, 20% raise, job loss.
Plan check and approval: each moment shows what changed, why, what you gain and give up, and asks for approval.
Allocation engine (summary)
Rule	In plain words
Safe core	The debt and savings part alone must reach the target.
Equity caps	Maximum equity falls as the date nears: 20%, 10%, 5%, then 0% in the last 6 months.
Gap ladder	If short: save more, then more time, then a lower target. Never more risk.
Hold steady	If the safe part still reaches the target, do nothing.
Lock gains	If ahead, move the growth part to safe and offer a lower monthly amount.
Consent	No money moves without approval.

Sample user (Aarav, 23, Indore): bike ₹1,20,000 today, buying in 24 months, price rising 5% a year (target ₹1,32,300). Saved ₹40,000, saves ₹3,000 a month.

Result	Value
Safe-only projection (debt fund, 7%)	₹1,22,707
Shortfall	₹9,593
Safe plan	₹3,400 a month reaches ₹1,32,962
Safe plus small growth part	₹3,600 a month; safe part alone reaches ₹1,33,509
Market falls 15% at month 18	Growth part −₹692 (about 0.6% of the plan); goal unaffected
Bike price rises 10%	Target ₹1,38,600; monthly amount to about ₹3,650
Repo rate cut at month 6	Safe part still ₹1,32,818, above the target; hold steady
Job loss for 2 months	Short by ₹6,432; catch-up of about ₹4,250 a month
Assumptions
Returns compound once a year; monthly deposits earn pro-rata interest.
Savings account 3%, debt fund 7%. Equity is assumed at 10% a year for display only; the plan never relies on it.
Growth part: 10% of the starting savings.
Taxes, fees and exit loads are ignored.
The demo’s goal reader uses simple rules, not an AI model.
Run it

No install or build step. It is a single HTML file with no dependencies.

Download index.html.
Open it in any modern browser.
Deploy on GitHub Pages
Create a public repository and upload index.html (and this README.md).
Go to Settings → Pages.
Set the source to the main branch, root folder, and save.
After a minute or two the site is live at https://YOUR-USERNAME.github.io/YOUR-REPO-NAME.
Repository structure
index.html   the whole demo (HTML, CSS and JavaScript in one file)
README.md    this file
Limits of this demo
It is a concept demo with sample data. It does not connect to any real account, fund or market data.
Market moves, price rises and income changes are simulated by buttons, not by live feeds.
Real products need regulatory review (SEBI), data-privacy compliance (DPDP) and a proper AI safety layer before launch.
Team 
SYNAPSE 

Disclaimer

This is an educational project. It is not investment advice, and it does not promise or imply any returns.

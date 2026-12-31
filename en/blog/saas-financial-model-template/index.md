# SaaS Financial Model Template: What to Include, Example

> A SaaS financial model template is a spreadsheet that turns traffic, conversion, price, churn and costs into monthly revenue, cash and runway. Early-stage founders need one sheet with about 10 inputs, each marked as measured or guessed, three scenarios and costed free users. Fuller templates from vendors such as Baremetrics and Aleph fit companies with months of actuals.

## What is a SaaS financial model, and what should a template include?

A SaaS financial model is a spreadsheet that turns acquisition, conversion, price, churn and costs into monthly revenue, cash and runway. The minimum template has five blocks: funnel, pricing and plans, customers and MRR by month, costs split into variable and fixed, and cash with runway.

Each block feeds the next. Visitors become trials, trials become paying customers, customers multiplied by price give MRR, and MRR minus costs gives the monthly change in cash. If one link is missing, the model cannot answer the question a founder with first revenue actually has: will this business make money, and does the cash last until it does?

Vendor templates follow the same logic at a larger scale. Aleph describes the model as an ARR build, a headcount and expense plan, and a rolling forecast. Baremetrics splits revenue into new, expansion, contraction and churn, then adds a hiring plan and a marketing funnel.

Your stage decides how much of this you need.

| | Early-stage model | Investor model |
|---|---|---|
| Who it is for | Founder with 0 to 50 paying customers | Company raising a round or with a finance owner |
| Size | One sheet, about 10 inputs | Three statements, headcount plan, several tabs |
| Horizon | 12 to 18 months, by month | 3 to 5 years |
| Data | Mostly estimates, each one labeled | Months of billing and accounting actuals |
| Main question | Does a customer pay back, and when does cash run out? | How much to raise, when to hire, what the plan is |

With 20 paying customers and no stable churn data, a five-year three-statement model mostly multiplies guesses. The one-sheet version is faster to build and easier to argue with.

## Where can you get a free SaaS financial model template in Excel or Google Sheets?

Baremetrics and Aleph both publish free SaaS financial model templates in Excel and Google Sheets, and Coefficient and Business-in-a-Box offer templates too. Some downloads ask for an email and terms change, so check each page before you rely on it.

These pages come from companies that sell forecasting software (Baremetrics Forecast+, Aleph). That does not make the templates worse. It explains why they assume you already have revenue and expense data to plug in.

| Template | Formats | What is inside | Best fit |
|---|---|---|---|
| Baremetrics | Google Sheets, Excel | Operating model, revenue build (new, expansion, contraction, churn), hiring plan, marketing funnel, Target, Base and Worst scenarios | Operating company with months of revenue and expense data |
| Aleph | Excel, Google Sheets | Sales capacity, headcount planning, rolling forecast, NRR and GRR, CAC payback, Rule of 40, burn | Sales-led company with quota-carrying reps |
| Coefficient, Business-in-a-Box | Check the current page | General SaaS revenue and expense layout | Teams that want a starting structure to adapt |
| One-sheet founder model (this article) | Any spreadsheet | 10 inputs, free-user cost, three scenarios, cash | Pre-revenue or first-revenue founder |

To choose in five minutes, answer three questions. Do you have 6+ months of actuals? Then a vendor template will pay off. Do you have a sales team with quotas? Aleph's sales capacity tab is built for that. Do you have a free plan or trial? Then add a free-user row yourself, because these templates center on paying customers.

If none fits, build the one-sheet model from the sections below. The per-customer part is covered in our [unit economics calculator](/en/blog/unit-economics-calculator/).

## What inputs drive a SaaS startup financial model?

About ten inputs drive an early model: traffic, conversion to trial or free, conversion to paid, price and plan mix, churn, expansion, gross margin, cost of free users, CAC and fixed costs. Label each one as measured, estimated or guessed, because early on most are guesses.

| Input | What it means | Typical status at first revenue | Where the first number comes from |
|---|---|---|---|
| Traffic or leads | Visitors or leads per month, by channel | Measured | Analytics, CRM |
| Conversion to trial or free | Share of visitors who sign up | Measured | Analytics |
| Conversion to paid | Share of trials or free users who pay | Estimated | First cohorts, [SaaS conversion benchmarks](/en/blog/saas-conversion-rate/) |
| Price and plan mix | Average revenue per paying customer | Estimated | Current prices, interviews |
| Monthly churn | Share of payers who leave each month | Guessed | First cohorts, [churn benchmarks](/en/blog/saas-churn-rate-benchmarks/) |
| Expansion | Extra revenue from upgrades and seats | Guessed | Zero in the base case |
| Gross margin | Revenue minus hosting, tokens, payment fees, support | Estimated | Provider invoices |
| Cost of free users | Variable cost per active free or trial user | Estimated | Invoices divided by active free users |
| CAC | Acquisition spend per new paying customer | Estimated | Ad spend plus salaries of people running channels |
| Fixed costs | Team, tools, rent | Measured | Bank statement |

When you have no data, use [customer interviews](/en/blog/customer-development-interview/) for willingness to pay, competitor prices as a sanity check, and a small paid test for conversion. Keep a status column and color the guessed cells. The model is a living document, and every month real numbers should replace some of the guesses.

!!! practice "From getmarket.fit practice"
    An early B2B service, about two weeks old, was buying ads, running a partner program and taking booths at offline events. It had few customers, a CRM still being set up, a sales manager in their first week and no source tracking, so nobody knew where buyers came from. The founder, a marketer by background, said numbers were her weak spot and she was wary of using other projects' data. The real risk was testing channels without knowing how many months a customer must stay to pay back acquisition. Within about a week we built basic unit economics on current assumptions: cost to serve, acquisition spend, cost of a sale and free users. Sales sources were collected by asking customers and logging answers in a simple table, and the model was agreed as something to correct with real data.

### How do annual prepayments change the model?

Annual prepayment brings cash before revenue is recognized, so keep separate rows for revenue and cash collected. Baremetrics gives the standard example: a customer paying $12,000 upfront counts as $1,000 of revenue a month. For a founder with a small check, this is often the only way to pay back acquisition on day one, even if some customers leave after a year.

### How should you treat paid and organic channels?

Evaluate cost per paying customer across the whole channel mix rather than conversion by channel. In one consumer service, organic traffic converted at about 2 to 4% against 5 to 7% from ads, and the founder saw it as a problem. Free traffic costs almost nothing, so any conversion from it is a plus. Some channels can run at zero or below if the mix pays back, and salaries of people running channels belong in acquisition cost.

## How do you model free users and trials in a SaaS financial model?

Add a row for active free users with their variable cost, and a row for free-to-paid conversion. The model should show what each free user costs and at what conversion the free plan pays for itself.

The break-even check is simple. Required conversion is roughly the cost of a free user divided by the sum of a payer's monthly margin and that cost. If a free user costs $0.50 a month and a payer brings $30 of margin, you need about 1.6% of free users to pay. Run the model at 1%, 2% and 5%, and compare with the benchmarks in our [freemium conversion rate guide](/en/blog/freemium-conversion-rate/).

!!! practice "From getmarket.fit practice"
    A young B2B service had a free lifetime plan and a 14-day trial. Many companies tested it, stayed on the free plan with light usage and were satisfied. The founder had doubts about the economics but no paid conversion data to judge them. The diagnosis: a business whose needs are fully covered for free does not convert, and with real token costs even about 10% free-to-paid, which is a good case, might not cover the free base. We suggested limiting the free plan by usage, such as messages or sessions per day, costing every free user in the model, and moving the limits every couple of months as conversion data accumulated.

!!! practice "From getmarket.fit practice"
    A free web tool for small teams and individuals got about 1,500 unique visitors a day from search. It had about 50 paying users and added one or two a month, with payment tied to cloud storage and collaboration. The founder read returning users as proof the product worked. In practice the free part covered almost every scenario, including workarounds like downloading a file and uploading it again to keep editing. We recommended removing the workarounds, defining the scenario people pay for, guiding likely payers to it in onboarding, and setting up analytics before rebuilding the flow.

A third case shows the same pattern. An online platform for private tutors had 300+ registrations in three months and one payer. The free plan covered most needs, and the founder was adding ad spend by feel, without a CAC or a cost per free user.

How you set the limit matters for the model. One founder gave free teams about 100 GB of storage and expected them to hit the limit in six months to a year. That pushes the first payment half a year out, which the cash row will not survive. Limit the number of actions needed to see the value, so the free plan proves the product works but cannot carry a daily workflow.

Large platforms give away a lot for free because they earn on big teams and enterprises. A startup selling to small teams and individuals has different economics, and its free plan has to be justified by numbers in the model.

## How do you model gross margin and variable costs?

Baremetrics notes that SaaS gross margin is typically 70 to 90%, and most templates bake that in. Check that your product can reach it, because tokens, processing minutes or a marketplace take rate can push you far below.

!!! practice "From getmarket.fit practice"
    An AI product for building apps sold packages of tokens from a third-party model. It had payments and a few active, happy customers, each spending tens of thousands a month on tokens. Revenue looked like traction, but almost all of it went to the model provider, and the most engaged customers were the most expensive ones to serve. A friend of the founder running a similar project hit the same wall independently. The founder paused the product and narrowed focus, and the lesson for the model was to cost tokens per customer before scaling anything.

In another AI product, processing cost about one thousandth of the monthly price per minute of recording. A client uploading roughly 15 hours a month would eat the whole subscription. Volume limits in the plan were part of the financial model, along with checking whether customers could buy extra volume without a new procurement round.

Marketplaces hit the same issue through take rate. With a 20% commission and an average order of about 500 in local currency, one-off buyers left about 100 per customer. That is too little for paid acquisition, so the options were segments with repeat purchases or the founders' own higher-margin products.

The rule I use: put the variable cost of a heavy user into the model, not the average. Averages hide the customers who turn a profitable plan into a loss.

## How do you put CAC, churn and payback into the model?

CAC is total acquisition spend divided by new paying customers, churn is the monthly share of payers who leave, and payback is CAC divided by monthly gross margin per customer. Use a conservative lifetime in the base case. Formulas and benchmarks are in our guides to [CAC payback](/en/blog/cac-payback-period/), [monthly churn](/en/blog/monthly-churn-rate/) and [what counts as good churn](/en/blog/good-churn-rate/).

!!! practice "From getmarket.fit practice"
    A founder selling an AI tool to small sales teams called every lead himself after paid ads. Ad spend came to about 10k per customer, and adding a manager and an analyst made it about 40k fully loaded. Customers paid a 35k setup fee plus 6 to 8k a month. He expected payback from a lifetime of a year or more. Over six months a customer brought about 75k against 40k of cost, but a twelve-month lifetime is risky for small businesses, where clients leave fast and annual contracts are rare. We moved the base case to about six months and looked at automating onboarding so managers were used only where needed.

Lifetime assumptions matter even more when revenue comes back slowly. In a car-rental service I saw, customers returned every six months to a year, acquisition cost about 10k, and the first visit brought about 2k. Each new customer froze five times the first-cycle revenue, and scaling meant debt.

Baremetrics estimates lifetime as 1 divided by churn. That works with stable data. For a young small-business product, use six months in the base case and 1 divided by churn only in the upside.

Price and payment terms are model inputs too. At a check of about 5k, expensive channels did not pay back, so we suggested annual prepayment and pricing by usage. Where a large setup fee scared buyers, a second plan without it and with a higher monthly price (35k entry plus 8k a month against 11k a month) spread the cost over time.

Hold a ceiling for acquisition cost. One consumer service had an allowed cost per payer of 350 to 400 and an actual one of about 360 to 370. Raising bids brought more traffic and worse payback, so the ceiling told the founder exactly when to stop and test other channels.

## What does a SaaS financial model example look like?

A founder-level example fits on one sheet: ten inputs, a 12-month table of customers, MRR and cash, and three scenarios. The numbers below are illustrative, made up to show the mechanics.

Inputs for the base case: 1,000 visitors a month, 8% start a trial (80 trials), 15% of trials pay (12 new payers), price $40 a month, 6% monthly churn, variable cost 20% of revenue plus $1 per trial user, $1,500 a month on acquisition (about $125 per new payer across the mix), $4,000 of fixed costs, $50,000 of starting cash.

| Month | Paying customers | MRR | Net cash flow | Cash balance |
|---|---|---|---|---|
| 1 | 12 | $480 | -$5,196 | $44,804 |
| 3 | 34 | $1,355 | -$4,496 | $35,473 |
| 6 | 62 | $2,481 | -$3,595 | $23,824 |
| 9 | 85 | $3,416 | -$2,847 | $14,566 |
| 12 | 105 | $4,193 | -$2,226 | $7,293 |

Now vary the two inputs you know least: trial-to-paid conversion and churn.

| Scenario | Trial to paid | Monthly churn | Customers, month 12 | MRR, month 12 | Cash, month 12 | Cash outcome | Payback |
|---|---|---|---|---|---|---|---|
| Conservative | 8% | 10% | 46 | $1,840 | -$5,600 | Runs out in month 11 | About 8 months |
| Base | 15% | 6% | 105 | $4,190 | $7,300 | Runs out around month 17 | About 4 months |
| Optimistic | 20% | 4% | 155 | $6,200 | $17,700 | Low point about $17,300 in month 14, then grows | About 3 months |

The output answers the founder's question. In the base case a monthly cohort pays back its acquisition in month 5, yet the business still burns cash. Break-even needs about 174 customers, and the ceiling is new payers divided by churn: 12 divided by 0.06, or 200. At that ceiling the business makes only about $820 a month.

Churn sets the ceiling and conversion sets the inflow, so these two move the result most. In the conservative case payback of about 8 months sits against a lifetime of about 10, which leaves almost nothing. The fix is more top of funnel or a higher price, and the model tells you how much of either.

For contrast, the Baremetrics sample company runs at about $700k MRR and adds 14 to 28 new customers a month. Its model works with years of actuals and large contracts. Ours has the same structure and far more uncertainty, which is why the scenarios matter more than the base line.

## How do you check that your model is realistic before you trust it?

Test every target against the channels that must deliver it, and count only active paying customers. Then label inputs and run scenarios before you share the model.

!!! practice "From getmarket.fit practice"
    A consumer AI service had several tens of thousands of registrations, about a thousand payers or fewer, and a goal that implied about 30,000 payers within a year at its target price. Small services in a similar niche get about 300 to 600 sign-ups a day at best, which is unlikely to produce that number. When asked how many registered users were the target audience, the founder did not know, so the bottleneck could not be placed in acquisition or in conversion. We recommended identifying target users in the base first and focusing on one stage of the funnel.

Run the same arithmetic on revenue goals. One founder wanted 1M in revenue and calculated he needed about 20,000 payers. At his 2% payer rate that is about a million users, against 6 or 7 payers out of roughly 500 today.

Count active subscriptions only. In one web service about 100 people had linked a card, but only about 50 were really paying. Failed charges stopped after two weeks of retries, and many users had used virtual cards with a zero balance.

Test price and paywall changes on part of the traffic. In one service a small paywall change shifted conversion to paid by about 1%, and on large traffic the same shift in the wrong direction costs real money.

Aleph's page includes a seven-item pre-share checklist. For an early-stage model I use this one:

- Every input labeled measured, estimated or guessed.
- Three scenarios, with conversion and churn varied.
- A cash row separate from revenue.
- Free and trial users costed.
- Variable cost modeled for a heavy user.
- Customers counted as active paying subscriptions.
- The target checked against channel capacity.

## What mistakes break an early-stage SaaS financial model?

Most broken models I see fail for six reasons: copied prices, a borrowed monetization model, pass-through revenue, registrations counted as customers, the buyer's economics ignored, and no updates.

### Pricing copied from competitors

One founder priced an AI service for small businesses at about 70% of similar products and reasoned that with tens of dollars of monthly costs, one client covered everything. Price has to come from your own economics: cost of a customer, cost of free users, conversion and margin. Without knowing who buys and what they compare you with, you cannot tell if the price is high or low.

### A monetization model borrowed from neighbors

A team building a tool for technical specialists leaned toward enterprise deployments because in a neighboring project two or three deployments brought about 90% of revenue. That was intuition and someone else's example. Interviews about what customers pay today should come before choosing a model.

### Revenue that belongs to someone else

As in the token case above, revenue that goes straight to a technology vendor is not traction. Model it as pass-through and look at the margin that is left.

### Registrations counted as customers

An education service had over a million visitors a semester and ads that covered its hosting, but no payers. Most visitors came to copy homework, and the likely buyer was a parent. Separate target users from everyone else, and expect paid conversion in single-digit percent, around 2%, until tests show otherwise.

### Ignoring the buyer's return

A B2B service at about 15k a month saved clients 15 to 20% of a 500 to 600k monthly spend. Implementing the recommendations took specialist time costing about 10k an hour, which ate a visible share of the savings. Add the customer's ROI to the model, because it drives conversion and churn.

### Never updating it

Aleph notes that pasted data makes templates go stale. Update the model monthly with actuals and move the labels from guessed to measured as data arrives.

A SaaS financial model at the first-revenue stage is a short list of labeled assumptions that you check against reality every month. Start with one sheet, cost your free users and heavy users, keep three scenarios, and switch to a fuller vendor template once you have the actuals to feed it.

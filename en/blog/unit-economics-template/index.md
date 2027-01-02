# Unit Economics Template: Excel, Google Sheets, SaaS

> A unit economics template is a spreadsheet with an input block (price, gross margin, churn, CAC including salaries, free-to-paid conversion, cost per free user, variable cost per use) and an output block (LTV, LTV:CAC, payback, contribution). Fill it with marked assumptions, use a six-month lifetime first, and scale only if payback fits your cash.

## What is a unit economics template and what should it answer?

A unit economics template is a spreadsheet that shows profit per unit, usually one paying customer, after the cost of acquiring and serving that customer. It answers one question: does a customer pay back what you spent to get them, and how fast.

Everything else in the sheet exists to support that verdict. If your template produces ten metrics but you still cannot say whether to put more money into a channel, it is not doing its job.

I ask founders to build this even in the first weeks after launch. Without it, you cannot tell how many months a customer needs to stay for acquisition to pay off, and channel tests turn into spending without a yardstick.

Here is what the public templates offer today:

| Source | What you get | What to check |
|---|---|---|
| Wise | An article with formulas for CAC and LTV, a 3:1 LTV:CAC benchmark and a recap table of metric, formula and purpose | LTV is calculated as average purchase value × purchases × gross margin, which suits e-commerce better than subscriptions |
| SaasRise | A free copy-and-fill Google Sheet covering ARPU, churn, lifespan, LTV and CAC, according to its listing | No rows for free users or usage costs |
| Fuel Finance | A Google Sheets or Excel template sent after an email form | The landing page shows no formulas, inputs or benchmarks, so you see the logic only after download |

All three are reasonable starting points. The layout below adds the rows that usually decide the verdict at an early stage. For each formula in depth, see the [unit economics calculator](/en/blog/unit-economics-calculator/).

## What rows should a unit economics spreadsheet have?

You need two blocks on one tab: inputs you type in and outputs calculated by formulas. Put labels in column A, values in column B and a status in column C, where status is either assumed or measured.

I cannot attach a file to this post, so here is the layout to copy into a blank Google Sheet or Excel file. The example values show a small-business SaaS with a setup fee.

| Row | Input (column A) | Example (column B) | Status (column C) |
|---|---|---|---|
| 2 | Monthly price per customer (ARPA) | 7,000 | measured |
| 3 | Gross margin before usage costs | 85% | assumed |
| 4 | Variable cost per use | 20 | measured |
| 5 | Uses per customer per month | 30 | assumed |
| 6 | Monthly churn | 15% | assumed |
| 7 | Lifetime cap, months | 6 | assumed |
| 8 | One-off setup fee, net of setup cost | 30,000 | measured |
| 9 | Paid acquisition per new customer | 10,000 | measured |
| 10 | Salaries per new customer (sales, marketing, analyst) | 30,000 | assumed |
| 11 | Free-to-paid conversion | 10% | assumed |
| 12 | Cost per free user | 300 | assumed |

The output block starts at row 14:

```
A14 Contribution per customer per month   B14 =B2*B3-B4*B5
A15 Lifetime, months                      B15 =MIN(1/B6, B7)
A16 Free-user cost per payer              B16 =B12/B11
A17 Full CAC                              B17 =B9+B10+B16
A18 LTV                                   B18 =B14*B15+B8
A19 LTV:CAC                               B19 =B18/B17
A20 Payback, months                       B20 =MAX(0,(B17-B8)/B14)
A21 Verdict                               B21 =IF(AND(B19>=3,B20<=B15),"scale","do not scale")
```

These formulas work the same in Excel and Google Sheets. Without usage costs and the lifetime cap, B18 reduces to the familiar LTV = ARPA × gross margin / churn, and B20 reduces to payback = CAC / (ARPA × margin).

With the example values, contribution is 5,350 per month, full CAC is 43,000, LTV is about 62,000, payback is under three months and LTV:CAC is about 1.4. The setup fee makes payback look fast, while the ratio says this customer barely earns more than they cost. That combination is common, and the sheet exists to catch it.

If you have no data yet, fill every cell with your best guess and mark it assumed. The status column shows which number to replace first once real payments arrive.

## How do you add free users and trials to the model?

Free users cost money, so spread that cost over the people who pay: cost per free user × free users ÷ paid users goes into CAC. In the template this is row 16, and at 10% conversion each payer carries the cost of ten free users.

A free tier or trial is justified by the economics, not by goodwill toward the audience. Hosting, support and especially AI calls all have a price per user.

In B2B I rarely see free-to-paid conversion above about 10% even in good cases. If free users have a real cost, such as tokens, the model may not close at that rate. See [freemium conversion rate](/en/blog/freemium-conversion-rate/) for benchmarks.

Limits belong in the model as a lever. A company whose whole need is covered by the free plan will never convert. Limit by actions, for example about 50 messages or 10-15 sessions per day, so the user can check that the product works but cannot run a real workflow on it. A storage cap that runs out after a year means you get paid after a year, if ever.

!!! practice "From getmarket.fit practice"
    An online platform for private tutors had a few hundred signups in its first months and a single paying customer. The founder explained it simply: the free tier was enough, so he planned to tighten limits and add paid-only features. He also had not counted what free users cost or what ad spend produced per payer. Limits mattered, but on their own they would not work: a user has to get a real result and invest time before hitting a limit makes them pay. We built the flow first (signup, first action, first real result, limit, payment), counted the cost per free user and conversion to paid, and only then picked limits and price.

## How do you count variable costs such as AI tokens?

Put the cost per unit of usage in its own row and multiply it by usage per customer. A gross margin percentage hides this cost because it grows with activity, so your best customers become your most expensive ones.

Typical units are per minute of recording processed, per token pack or per generation. On a flat plan in the tens of thousands per month with processing at around thirty per minute, margin disappears after roughly fifteen hours of recordings per month. Margin then holds only because of package limits.

Test the model on your top 10% most active customers, not the average. If the heavy users push contribution below zero, either cap the package, sell top-ups or price by usage.

Revenue that goes almost entirely to the technology vendor is not traction. It looks like growth on the dashboard and produces no profit.

!!! practice "From getmarket.fit practice"
    An AI app builder charged users for packs of tokens from a third-party model. There were payments and a few happy, active customers, each spending tens of thousands on tokens. The founder himself called it a false signal: almost all the money went to the model provider. Once usage cost went into the sheet as its own row, the margin was close to zero and fell further with every active customer. The founder paused that product and narrowed his focus.

## Which customer lifetime should you put in the template?

On the first pass, use about six months for small-business SaaS instead of twelve or more. Small businesses churn quickly, and annual contracts are normal mostly in classic B2B.

If you have a monthly churn figure, the template uses 1 / churn capped by your assumption. To choose a realistic figure, check [monthly churn rate](/en/blog/monthly-churn-rate/) and [good churn rate](/en/blog/good-churn-rate/). Once you have a few months of payments, replace the assumption with real retention from [cohort analysis](/en/blog/cohort-analysis/).

Here is how the lifetime flips the verdict for a product with a setup fee of about 35k, a subscription of 6-8k per month and full acquisition cost of about 40k:

| Lifetime | Revenue per customer | Full acquisition cost | Revenue : CAC | Reading |
|---|---|---|---|---|
| 6 months | about 75k | about 40k | about 1.9 | Below 3:1 even before margin |
| 12 months | about 120k | about 40k | about 3.0 | Looks scalable on paper |

This is a rough result on revenue, not margin, and that is enough for a first decision. Run this flip in your own sheet before showing anyone the twelve-month version.

!!! practice "From getmarket.fit practice"
    An AI service for sales teams bought leads through paid ads, and the founder called every lead himself. He expected customers to stay a year or more and was raising money to scale that process. Ads alone cost a noticeable sum per customer, and adding the sales manager and analyst made full acquisition several times higher. Over a conservative six months, setup fee plus subscription came to only about twice the full acquisition cost, so the business would stay in the red for the whole growth period and need capital. We moved the plan to a six-month lifetime and focused on lowering acquisition cost: automated onboarding, self-serve, and managers only where a deal needs them.

## How do you read the result: LTV:CAC, payback and cash?

Start with the ratio, then check payback against your cash. Wise cites 3:1 LTV:CAC as a solid benchmark, warns that below 1:1 you lose money on every customer and notes that above 5:1 you may be spending too cautiously.

| LTV:CAC | Payback | What it usually means |
|---|---|---|
| Below 1:1 | Longer than lifetime | Each customer loses money, stop paid acquisition |
| 1:1 to 3:1 | Within lifetime | Works, but little room for error; fix price or CAC first |
| 3:1 to 5:1 | Well within lifetime | Scale the channels that hit this |
| Above 5:1 | Very short | Possibly underinvesting in growth (per Wise) |

Payback matters more than the ratio when cash is tight. If acquisition costs around 10k and the customer returns only after six to twelve months, spending a couple of thousand each time, the money is frozen. At a hundred customers you put in roughly five times what comes back in the first round, and that is how startups end up in debt. See [CAC payback period](/en/blog/cac-payback-period/) for benchmarks.

For channels, turn the sheet around: compute the allowable cost of a paying customer and use it as the ceiling. One consumer AI service I worked with had a ceiling of a few hundred per payer, roughly the price of the first month, and its main paid channel ran just under it.

Judge the channel mix by blended cost of a payer, including salaries of the people running each channel. Cheap organic traffic with low conversion can still pay off, and some channels can run at zero if others carry them.

## What to change when the numbers do not work?

Pull the levers in this order: price, payment model, conversion, limits, channel. Each one changes a specific row in the sheet, so you can see the effect before you try it on customers.

| Lever | Row it moves | Watch out for |
|---|---|---|
| Price | ARPA | Test on a share of traffic first |
| Payment model | Setup fee, payback | Some customers dislike large upfront payments |
| Conversion | Free-user cost per payer | Fix the flow before adding features |
| Limits | Free-user cost, usage cost | Limits without a first result do not convert |
| Channel | Paid acquisition, salaries | New channels need months to tune |

Annual prepay recovers acquisition at once, even if some customers leave after a year. For a setup fee that scares buyers, offer a choice: 35k entry plus 8k per month, or 11k per month with no entry fee. The two cost the customer about the same over a year, and the second removes the upfront barrier.

Price response is not linear. I have seen a case where the price tripled and conversion did not drop. Still, change the paywall on a share of traffic only, because a small drop in conversion on large traffic costs a lot.

A low price without fixing the model does not help. At a check of about 5k, customers who need manual onboarding cannot be served profitably, and expensive channels will never pay back.

## What are the common mistakes when filling in a unit economics template?

Most mistakes inflate revenue or shrink cost. Here are the ones I see most often.

### Counting inactive subscriptions as revenue

One product had roughly twice as many attached cards as real payers. Many people use virtual cards with zero balance so the charge fails. Count only subscriptions that actually pay.

### Taking price from competitors

Setting price at about 70% of similar services says nothing about your economics. Price follows from cost per customer, cost of free users, conversion and what the customer compares you with.

### Ignoring retention in one-time-use products

If the task is solved in one session, users leave after the first month. One-off money must cover acquisition on its own. A marketplace keeping around a hundred per order from a 20% commission cannot afford paid acquisition on single purchases.

### Assuming the client's saving justifies the price

A client saving 15-20% of their spend may still refuse if implementation eats expensive specialist hours. Show hours per recommendation and the fact that the saving repeats monthly.

### Counting only ad spend

Add the salaries of the sales manager, the analyst and whoever runs the channels. In one case this took acquisition from about a quarter of full cost to the full figure, and it changed the verdict.

A template is a living document. Build it in an hour on assumptions, mark what is guessed, run the six-month lifetime, and let the sheet tell you whether to scale before the bank account does.

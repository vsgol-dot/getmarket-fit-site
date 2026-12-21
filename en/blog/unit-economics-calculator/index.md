# Unit Economics Calculator: Formulas, Example, Excel

> Unit economics shows the profit or loss on one unit, usually one paying customer. Calculate CAC as sales and marketing spend, including channel salaries, divided by new payers. Calculate LTV as monthly contribution margin times a conservative lifetime. Then compare LTV:CAC and payback. Common benchmarks are 3:1 or better and payback within 12 months.

## What is unit economics (definition)?

Unit economics is the profit or loss you make on one unit of your business, after all the costs tied to that unit. In most startups the unit is one paying customer, and the question is simple: does each new customer bring in more money than it costs to get and serve them?

### Which unit should you choose?

Pick the unit you actually sell and spend money to acquire. The wrong unit hides problems.

- **Subscription product:** one paying customer or one paying account.
- **B2B priced per team or per object:** one team, one company or one object (a vehicle, a location).
- **Ecommerce or one-off sales:** one order, plus the number of repeat orders per customer.
- **Marketplace:** one buyer, where your revenue is the take rate, not the order value.

Count paying customers only. Registered users, trial users and bound cards that no longer charge are inputs to the funnel. They are not units.

### Why do founders with first revenue need it?

Once a few customers pay, the next step is usually to put money into channels. Without unit economics you do not know how much you can spend per customer or how many months it takes to get that money back. Scaling a model that loses money on each unit makes the losses grow with the business.

### Is revenue the same as earnings?

No. Revenue that passes straight through to a supplier looks like traction on a dashboard while the business earns almost nothing.

!!! practice "From getmarket.fit practice"
    An AI tool for building apps had payments and a few active, happy customers. Users bought token packages for a third-party model, and the most active ones spent tens of thousands of rubles each. The founder first read this as traction. When we looked at the margin, almost all of that revenue went to the model provider: the more a loyal customer used the product, the more it cost to serve them. A friend of the founder running a similar project had independently hit the same wall. The founder paused that product and narrowed the focus to something where the margin per customer could be positive.

## How do you calculate unit economics? The formulas

You need five inputs: revenue per paying customer, variable cost per customer, churn, acquisition spend and the number of new paying customers. Everything else is derived from them.

### Margin per customer

- **ARPA** (average revenue per account) = monthly revenue / number of paying customers.
- **Monthly contribution margin** = ARPA - variable cost per customer per month.
- **Gross margin %** = contribution margin / ARPA.

Variable costs are the ones that grow with each customer: AI tokens and API calls, hosting and storage, payment fees, support hours, manual onboarding work.

### Customer acquisition cost

**CAC** = sales and marketing spend / new paying customers in the same period.

Put salaries of the people who run channels into the spend: the person running ads, the social media manager, the salesperson who calls leads. Many early teams count only the ad budget and get a CAC that is two to four times lower than reality.

It also helps to keep two versions:

- **Paid CAC:** spend on paid channels divided by customers from those channels.
- **Blended CAC:** all acquisition spend divided by all new paying customers, including organic.

Paid CAC tells you whether a channel works. Blended CAC tells you whether the business works.

### Lifetime value

**LTV** = monthly contribution margin / monthly churn.

Dividing by churn assumes lifetime = 1 / churn. At 5% monthly churn that gives 20 months. Early on you rarely know your churn, so this formula can quietly promise a lifetime your customers will never reach. I come back to this below. For the churn input itself, see [how to calculate monthly churn](/en/blog/monthly-churn-rate/).

### Ratio and payback

- **LTV:CAC** = LTV / CAC.
- **CAC payback (months)** = CAC / monthly contribution margin.

Payback is the number I check first, because it shows how long your money is frozen. More on it in the [CAC payback period guide](/en/blog/cac-payback-period/).

### Where do you find each input in an early product?

| Input | Formula or source | Where to get it before you have clean data |
|---|---|---|
| ARPA | Revenue / paying customers | Price list and the plan most people pick |
| Variable cost | Tokens, hosting, fees, support per customer | Provider invoices divided by active customers |
| Churn | Customers lost / customers at start of month | First cohorts; until then a conservative assumption |
| Acquisition spend | Ads + tools + channel salaries | Bank statements and payroll |
| New paying customers | Count per month | Payment system, not CRM stages |
| Free-to-paid conversion | Payers / signups in a cohort | Signup and payment exports |

## What does a unit economics calculation example look like?

The examples below show four models: a classic SaaS, a small B2B service with a setup fee, a marketplace and a slow-return service. The formulas stay the same, the conclusions differ a lot.

### Example 1: classic SaaS with round numbers

LaunchRock uses annual figures: ARPA of $10,000, 80% gross margin and 10% annual churn. LTV = 10,000 × 0.8 / 0.1 = $80,000. With $1M of sales and marketing spend bringing 100 customers, CAC is $10,000, so LTV:CAC is 8:1.

By LaunchRock's own scale that is above the excellent mark of 5:1, which they note may mean a company is underinvesting in growth.

### Example 2: B2B service with a setup fee and manual sales

!!! practice "From getmarket.fit practice"
    An AI service for sales teams acquired customers through paid ads, and the founder called every lead personally. Ads alone cost about 10k rubles per customer; with a salesperson and an analyst included it was closer to 40k. Customers paid a setup fee of about 35k and a subscription of 6-8k per month. The founder planned to raise money to scale this process because LTV over a year or more would cover everything. We recalculated on the spot: over six months a customer brings about 75k of revenue against 40k of acquisition cost, before counting the work behind the setup. The year-long assumption was what made the model look comfortable, and small business customers often leave sooner; annual contracts are normal mostly in classic B2B. We moved the calculation to a conservative six-month lifetime and set two goals: cut acquisition cost and automate onboarding, keeping a salesperson only where the deal truly needs one.

### Example 3: marketplace with a low check

A digital goods marketplace had an average check of about 500 rubles and a 20% commission. That leaves about 100 rubles per customer, and most purchases were one-off.

A conversion rate around 10% looked good, but 100 rubles per customer cannot pay for paid acquisition. The options were to grow repeat purchases, focus on segments with a regular need for fresh content, or add the founders' own goods with a higher margin.

### Example 4: service where customers return slowly

I have seen a rental-type service where a customer came back every six months to a year. Acquisition cost about 10k per customer and the first visit brought about 2k of revenue.

That is five return cycles to recover CAC, so for every ten units spent on growth only two came back in the first round. With a model like this you either change the price, the payment model or the conversion before scaling.

| Example | Revenue per unit | CAC | What the calculation showed |
|---|---|---|---|
| SaaS (LaunchRock) | $10,000 ARPA per year | $10,000 | 8:1, healthy or even underinvested |
| B2B with setup fee | 35k + 6-8k per month | ~40k | Works only if customers stay a year |
| Marketplace | ~100 per order | Paid ads | Too little margin for paid channels |
| Slow-return service | ~2k per visit | ~10k | Money frozen for years |

## Is there a unit economics calculator in Excel or Google Sheets?

You can build one in a single sheet in about fifteen minutes. We do not ship a template file; below is the layout and the formulas to copy.

### What blocks should the sheet have?

| Block | What goes there |
|---|---|
| Assumptions | Price, variable cost, churn, spend, salaries, free user cost, lifetime cap |
| Funnel | Signups, free-to-paid conversion, new payers per month |
| Per-customer P&L | Revenue, variable costs, contribution margin per month and per lifetime |
| Outputs | CAC, LTV, LTV:CAC, payback |
| Scenarios | Pessimistic, base and optimistic copies of the assumptions column |

### Which cells and formulas do you need?

Put assumptions in column B:

```
B2  ARPA per month
B3  Variable cost per paying customer per month
B4  Monthly churn of paying customers
B5  Marketing spend per month (ads, tools)
B6  Salaries of people running channels per month
B7  New signups per month
B8  Free-to-paid conversion
B9  Cost of one free user per month
B10 Months a non-paying user stays active
B11 One-off setup fee
B12 Cost of delivering the setup
B13 Lifetime cap in months (conservative)
```

Then the outputs:

```
B15 New payers            = B7*B8
B16 Contribution / month  = B2-B3
B17 Gross margin %        = B16/B2
B18 Free users cost       = B7*(1-B8)*B9*B10
B19 Effective CAC         = (B5+B6+B18)/B15
B20 Lifetime, months      = MIN(1/B4, B13)
B21 LTV                   = B16*B20 + (B11-B12)
B22 LTV:CAC               = B21/B19
B23 Payback, months       = MAX(0, B19-(B11-B12))/B16
```

The lifetime cap in B13 protects you from an optimistic churn number. If 1/churn says 30 months and you have three months of history, the cap keeps the model honest.

### What if you have no data yet?

Start from assumptions and treat the sheet as a living document. Every month replace one assumption with an actual number: first variable cost, then conversion, then churn from your first [cohorts](/en/blog/cohort-analysis/).

Lead source tracking does not need a configured CRM. Ask each new customer where they heard about you, on the first call or in a one-question survey, and log it in a simple table with date, source and whether they paid.

!!! practice "From getmarket.fit practice"
    An early B2B startup was buying traffic through ads, a partner program and offline events with booths. The CRM was still being set up, the salesperson had been on the team for about a week, and for some paying customers nobody knew the source. The founder, strong in marketing and PR, was unsure how to calculate economics without her own data and did not want to rely on other projects' numbers. The real risk was that channels were being tested without knowing how much a customer could cost. We built a basic model on current assumptions, including the cost of free users, in about a week, and set up manual source tracking with a survey and a table. The sheet was then updated as real numbers came in.

## How do free users and variable costs change the calculation?

Free users and usage-based costs are the two things most online calculators leave out, and they are often what breaks an AI or freemium product. Add the cost of free users to acquisition, and model variable cost per active customer, not per average one.

### How do you count the cost of free users?

**Effective CAC per payer** = (acquisition spend + cost of free users) / new paying customers.

If 100 people sign up and 10 pay, the 90 who stay free still use tokens, storage and support. In B2B with real usage costs, free-to-paid conversion of around 10% is already a good outcome, and at that rate the economics may not close. Check your rate against [freemium conversion benchmarks](/en/blog/freemium-conversion-rate/).

### What happens when the free plan covers the need?

A free plan that solves the whole job cannibalizes paid plans. One web tool I worked with had around 1.5k daily visitors, about 50 payers and one or two new payers a month. Users could download a file, upload it again and keep editing for free, so there was no reason to pay.

Limit the free plan so people see the value but cannot run their real workflow on it: a cap on actions, messages or sessions per day works better than a cap that only bites after months.

### How does usage-based cost eat the margin?

!!! practice "From getmarket.fit practice"
    An AI service for research teams sold an annual subscription at about 25k rubles per month. Each minute of processed recording cost the company roughly 27-30 rubles. The founder believed the economics worked on paper. The arithmetic says about 15 hours of recordings a month consume the entire price, and an active team of 5-10 researchers can reach that quickly. The margin depended entirely on package limits, so a small rise in usage or support would break it. We set volume limits per package and checked whether customers could buy extra volume without going through a new tender.

### Should price come from competitors?

Price should come from your economics, then be checked against what customers compare you with. I have seen founders set the price at about 70% of similar services because costs were tiny, around ten dollars a month for AI APIs. That works for one customer. It stops working once free users, conversion and acquisition cost enter the sheet.

## What is a good LTV:CAC ratio and payback period?

The common benchmark is LTV:CAC of 3:1 or higher and CAC payback within 12 months. Both come from established SaaS and depend heavily on stage, ticket size and how reliable your lifetime estimate is.

| LTV:CAC | LaunchRock's reading |
|---|---|
| Below 1:1 | Catastrophic |
| 1:1 to 3:1 | Borderline |
| 3:1 to 5:1 | Healthy |
| Above 5:1 | Excellent, may mean underinvesting in growth |

UserJot uses the same 3:1 and 12-month thresholds. Their example shows LTV of $1,600 against CAC of $1,000: a ratio of 1.6:1 with 12.5 months of payback, below both benchmarks.

### How conservative should the lifetime be?

For small business customers I use six months, not a year. A 3:1 ratio built on a guessed 24-month lifetime is weaker than a 2:1 ratio built on six months of real cohorts. Compare your churn with [stage benchmarks](/en/blog/good-churn-rate/) and track [retention](/en/blog/customer-retention-rate/) before stretching the lifetime.

### How do you shorten payback?

Annual prepayment recovers CAC at once, even if some customers leave after the year. For a B2B tool priced around 5k rubles a month that needed manual onboarding, I suggested annual prepay and pricing by usage instead of one subscription for everyone. At that check, expensive channels never pay back on monthly billing.

A payback of a year means you are in the red for the whole growth period. Each new customer adds cash out today and cash in later, so faster growth means deeper debt.

### What if channels convert very differently?

!!! practice "From getmarket.fit practice"
    A consumer AI service with revenue around a million rubles a month saw organic traffic convert at 2-4% against 5-7% for ads. The founder treated this as a problem, blaming pages that attracted untargeted search traffic. We moved away from conversion as the metric. Free traffic costs almost nothing, so any share of it that pays is profit. The metric became the allowed cost per paying customer across the whole marketing mix, which in that case was around 350-400 rubles. Some channels could run at zero or slightly negative if others compensated. Salaries of the people running ads and social media went into the spend.

## How do you check unit economics from the customer's side?

Run the same calculation for the buyer: what they save or earn, minus the price, minus the time it takes to get the result. If their side does not close, your conversion will stay low whatever your own ratios say.

A B2B service for technical teams charged about 15k a month. Customers spending 500-600k a month on infrastructure typically saved 15-20%, roughly 85-100k. Implementing each recommendation took hours of an expensive specialist, and those hours ate a visible part of the savings. The founder's counterargument was fair: the savings repeat every month. Both facts belong in the offer, with hours per recommendation estimated upfront. Below roughly 300k of monthly spend the product made little sense.

Price also has to be comparable with what the segment already pays. One product cost about 100k a month per team of 5-20 people, while similar tools charged a few thousand per user. That gap needs very clear benefits to justify it.

Entry fees are a trade-off for the customer too. For the setup-fee product above, I suggested two options: 35k entry plus 8k a month, or no entry fee and 11k a month. The two totals meet at about a year, so the customer chooses between capital spend now and a higher bill later.

## Which unit economics examples show a model that does not work?

Most broken models look fine until one input is made honest. Here are cases where the calculation changed the decision.

| Situation | What the calculation showed | Decision |
|---|---|---|
| Free plan with 10 users and ~100 GB, expected to run out in 6-12 months | Payment arrives half a year or more after signup | Limit by actions needed to test the product, not by storage |
| ~100 bound cards, ~50 actually charging | Many failed charges came from virtual cards with zero balance | Count only active subscriptions |
| Enterprise price cut about 3x to stay below the procurement threshold | Margin close to zero, sales cycle still long | Look for mid-size segments where economics close without workarounds |
| Goal of ~30k payers in a year at ~3k per month | Small services in the niche get 300-600 signups a day, which would need 15-25% paid conversion | Check the goal against realistic channel volume |
| 300+ signups in three months, one payer | Free plan covered the need | Build the flow to a first result, then the limit, then payment |
| Token-resold AI product | Revenue went to the model provider | Pause and narrow focus |

## What should you do after you calculate it?

Find the input that moves the result most, change that one, and only then scale. Usually it is price, free-to-paid conversion, CAC, churn or payback terms.

### How do you test price safely?

Test on a share of traffic. The link between price and conversion is not linear: I have seen a price tripled with no drop in conversion. On large traffic, even a small drop costs real money, so keep tests limited and first measure what share of users leave because of price at all.

### Will a new feature fix the economics?

Rarely in multiples. A feature requested by 5-10% of the base can lift revenue by tens of percent, around 20% in one case, through retention and upsell. Growth by a factor of two or more comes from a new channel or a new segment, and each needs its own CAC calculation.

Recalculate monthly. The [churn rate calculator](/en/blog/churn-rate-calculator/) and [cohort analysis](/en/blog/cohort-analysis/) will replace your lifetime assumption with real data faster than any benchmark.

A unit economics calculator is five inputs and a few formulas. The value comes from the honest inputs: channel salaries in CAC, free users in acquisition cost, token costs in margin and a lifetime you have actually observed. Get those right before you scale, and the decision on where to spend the next ruble or dollar becomes much simpler.

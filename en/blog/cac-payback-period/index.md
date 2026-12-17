# CAC Payback Period: Formula, Benchmarks for SaaS

> CAC payback period is the number of months of gross-margin revenue a customer must generate to repay what you spent acquiring them. The formula is CAC divided by monthly ARPA times gross margin. For B2B SaaS, the Aleph x Benchmarkit 2026 median is 16 months. Early startups with small-business customers should aim well under 12.

## What is CAC payback period?

CAC payback period is the number of months a new customer needs to pay you, in gross margin, to cover what you spent winning them. If payback is 10 months, every new customer is a loan you give the business for 10 months.

That is why I treat it as a cash metric first. While the customer is paying back their acquisition cost, your money is frozen. Grow faster with a long payback and you need more capital every month, and if you do not have it, you end up in debt.

It sits next to LTV:CAC, which compares total lifetime margin with acquisition cost. LTV:CAC tells you whether a customer is worth acquiring at all. Payback tells you how long you have to wait for the money and whether you can survive that wait.

## What is the CAC payback period formula?

CAC payback = CAC / (monthly ARPA x gross margin). ChartMogul uses the same formula: acquisition cost divided by the monthly gross profit one account brings.

CAC itself is total sales and marketing spend for a period divided by the number of new paying customers acquired in that period. Count paying customers only, not signups or trial starts.

### A worked example

Say you spent $50,000 on sales and marketing last quarter and won 10 new customers. Average revenue per account is $500 a month, gross margin is 75%.

| Step | Calculation | Result |
|---|---|---|
| CAC | $50,000 / 10 customers | $5,000 |
| Monthly gross profit per account | $500 x 0.75 | $375 |
| CAC payback | $5,000 / $375 | 13.3 months |

Each customer has to stay and pay for more than 13 months before they start making you money.

### Why gross margin goes in the denominator

Only the part of revenue left after delivery costs can repay acquisition. Hosting, support, payment fees and, in AI products, model and token costs come out first. If you divide by revenue, payback looks shorter than the cash reality.

For AI products this matters a lot, because cost grows with usage. I have seen a product priced at tens of thousands of rubles a month where a single active customer processing large files could consume almost the whole subscription in compute. The margin depended entirely on package limits, and a small increase in load or support broke it. Payback in such cases should be calculated per usage tier, with real token cost per heavy user.

### Fully loaded CAC versus ad-only CAC

Fully loaded CAC includes salaries of everyone who acquires and closes customers: salespeople, the marketer running ads, the analyst, and the founder's own sales time if it replaces a hire. ChartMogul warns that ad-only CAC flatters payback, and in early startups the gap is often several times over.

!!! practice "From getmarket.fit practice"
    An AI service for sales teams acquired clients through paid ads, and the founder personally called every lead. Ad spend came to around ten thousand rubles per client, and the founder presented that as CAC. When we added a sales manager and an analyst, the fully loaded figure was about four times higher. The founder planned on clients staying a year or more, so the economics looked fine on paper. We recalculated on a six-month lifetime: setup fee plus subscription brought in less than double the fully loaded CAC, and the model stayed in the red throughout growth. We moved the conversation to cutting acquisition cost through self-serve onboarding, keeping managers only where they are truly needed.

## What is a good CAC payback period for SaaS?

The Aleph x Benchmarkit 2026 report, based on 198 B2B SaaS companies reporting for calendar 2025, puts median CAC payback at 16 months. The top quartile pays back in 6 months or fewer, the bottom quartile takes 24 months or more.

Deal size changes the picture, so compare yourself within your ACV band.

| Segment | Benchmark | Source |
|---|---|---|
| All B2B SaaS, median | 16 months | Aleph x Benchmarkit 2026 |
| Top quartile | 6 months or fewer | Aleph x Benchmarkit 2026 |
| Bottom quartile | 24 months or more | Aleph x Benchmarkit 2026 |
| ACV under $5K, median | 11 months | Aleph x Benchmarkit 2026 |
| ACV $50K to $100K, median | 22 months | Aleph x Benchmarkit 2026 |
| SMB, strong | under about 12 months | ChartMogul |
| Enterprise, normal | 12 to 24 months | ChartMogul |

Aleph frames under 18 months as good and under 12 as top tier. Enterprise companies can tolerate longer payback because contracts are annual, multi-year and churn is low. A small-business product cannot, because its customers rarely stay long enough.

Read benchmarks with care. Sources differ on whether they adjust for gross margin and what goes into CAC, so a 12-month figure from one report and from another may not be the same thing. For an early startup, I would aim shorter than any median: you have less cash and less certainty about retention than the companies in these samples.

## How do you calculate CAC payback with only a few customers?

Build it on current assumptions and update it as data arrives. With a dozen customers the number will be rough, and that is still far better than testing channels with no idea how many months a customer must live to repay acquisition.

Start with what you already know: your price, your cost to deliver, what you spent on ads and events, how much time sales took. Treat the model as a living document. Every month, replace one assumption with real data.

### Track sources by hand

If your CRM is not set up and source tags are not passed through, ask. A one-question survey at signup or a simple sheet where the sales person writes down where each paying customer came from is enough at this stage. Automation can come later.

### Use allowed cost per paying customer

Work backwards: given your margin and a conservative lifetime, what is the maximum you can pay for one paying customer? That number becomes your target for every channel. It also replaces channel-level conversion rates, which tend to mislead.

!!! practice "From getmarket.fit practice"
    A consumer AI service with revenue on the order of a million rubles a month worried that organic traffic converted to payment at roughly half the rate of paid ads. The founder blamed the many search pages that pulled in off-target visitors. We looked at it differently: that traffic costs almost nothing, so any payment from it is profit. We switched the team from conversion rates to cost per paying customer across the whole marketing mix, with salaries of the people running channels included in spend. Some channels can run at break-even or a small loss when others compensate. Later, buying placements in niche messenger communities took about half a year to tune, and in the end a paying customer from there cost less than the first month of subscription.

### Count free users as acquisition cost

Free tiers and trials have real cost, especially when every session burns tokens. Calculate what one free user costs you, multiply by how many free users it takes to get one payer, and add that to CAC. If one payer comes from 300 free users and each free user costs you something, payback gets longer fast. For conversion ranges by model, see the [freemium conversion rate benchmarks](/en/blog/freemium-conversion-rate/).

## How long will a customer actually stay: why churn changes payback?

The payback formula quietly assumes the customer is still paying when payback arrives. ChartMogul makes the same point: payback is only healthy if customers stay past it.

So compare payback with real lifetime, not hoped-for lifetime. For small-business customers I plan around six months, even when founders model a year or more. Annual contracts are normal in classic B2B; small businesses churn quickly and without warning. If your payback is 13 months and median lifetime is six, every customer loses you money. Check your numbers against [good churn rate benchmarks](/en/blog/good-churn-rate/) and track lifetime with [cohort analysis](/en/blog/cohort-analysis/) as soon as you have a few months of data.

Products that solve a one-time task are the hardest case. A consumer service that helps you clean up your subscriptions does its job in the first month, and then the user has no reason to keep paying. Payback that needs three months never arrives. Either build repeat touches (weekly summaries, quarterly reminders, useful content) or price so that the one-time payment covers acquisition on its own.

Also count only revenue that actually arrives. One web service had about twice as many attached cards as real paying users, because many charges simply stopped going through. Some people use virtual cards with zero balance exactly so that renewals fail. Those subscriptions are not revenue and should not sit in ARPA. Your [customer retention rate](/en/blog/customer-retention-rate/) should be based on successful payments.

## How can you shorten CAC payback period?

The fastest lever is collecting more money upfront: annual prepay or a setup fee can bring payback close to zero. After that come price, conversion and acquisition cost.

| Lever | What it changes | Watch out for |
|---|---|---|
| Annual prepay | CAC recovered on day one, even if some leave after a year | Needs a discount that still leaves margin |
| Setup fee | Large first payment offsets CAC | High entry barrier, offer a choice |
| Price increase | Higher monthly gross profit | Test on part of traffic |
| Conversion fixes | Same spend, more payers, lower CAC | Measure on a share of traffic |
| Cheaper channels and self-serve | Lower CAC | Channels need time to tune |
| Tighter free tier | Fewer free users carried per payer | Find the limit where free stops being enough |

### Make the first payment bigger

If buyers resist a big entry fee, give them a choice. One product offered a substantial setup fee plus a lower subscription, or no setup fee and a subscription about a third higher. Many companies dislike capital expenses, and spreading the fee across months removes the objection while keeping payback in reach.

### Test price on part of traffic

The link between price and conversion is not linear. I have seen a price tripled with no drop in conversion. Still, a small conversion drop on large traffic costs real money, so run the test on a share of paid traffic and first check how many people actually leave because of price.

### Remove small barriers to payment

A few changes often move conversion more than a new channel:

- A soft offer screen for users who got their free result and are about to leave: a discount, a promo code, more similar results. In one product, small paywall changes alone shifted payment conversion by about a percentage point.
- A personal message after an abandoned checkout. One founder wrote to a buyer manually after a failed payment and got paid within a quarter of an hour.
- A shorter trial. Trial length should match the time to reach core value. If value is visible in minutes, three days works better than seven, because a longer trial only postpones the decision.

### Lower CAC itself

Replace manual onboarding with self-serve flows where possible, since a salesperson on a cheap subscription rarely pays off. Our [user onboarding best practices](/en/blog/user-onboarding-best-practices/) cover how to do this. Start with cheap channels and build the mix gradually.

### Limit the free tier

If free users are active and still not paying, the limits are too soft. One web tool had heavy daily search traffic and a few dozen paying users, adding one or two a month, because the free version covered nearly every scenario. Cap the free tier at the point where real work needs the paid plan, such as a daily limit on messages or sessions, and adjust after a couple of months of data.

## When does CAC payback tell you not to scale?

When the numbers show payback will never arrive within realistic lifetime, more spend only makes the hole deeper. Do the math before raising the budget.

Several patterns I see repeatedly:

- **Small checks with expensive channels.** A B2B service at a few thousand rubles a month that also needs hands-on implementation cannot repay paid acquisition and sales time. It needs a higher price, annual prepay or usage-based plans.
- **Tiny revenue per one-time customer.** A marketplace keeping around a hundred rubles from a one-off purchase cannot afford paid acquisition at all. The fix is repeat purchases, segments with regular demand or higher-margin own products.
- **Revenue that belongs to someone else.** In an AI product where customers buy token packages, nearly all revenue can flow straight to the model provider. It looks like traction; gross margin is close to zero, so payback is infinite.

!!! practice "From getmarket.fit practice"
    I often recall a rental service where customers came back only every six months to a year. Acquiring a customer cost around ten thousand rubles, and the first visit brought roughly a fifth of that. The team had built a mental model and decided to just try. On paper it is simple: a hundred customers means about ten million invested against two million back in the first round. The money is frozen for a year and the business can slide into debt while waiting. What fixes it is changing the price, the payment model or the conversion before any scaling.

CAC payback is a simple division, and its value comes from being honest about each input: fully loaded CAC, gross margin after real delivery costs, and a lifetime you can defend. Calculate it with whatever data you have today, compare it with how long customers actually stay, and scale only the channels where the money comes back before the customer leaves.

# Freemium Conversion Rate: Benchmarks and What's Good

> For self-serve freemium SaaS, a free-to-paid conversion rate of 3-5% within six months is good and 6-8% is great. With sales assistance, 5-7% is good and 10-15% great. About a fifth of freemium products convert below 2.5%. Judge your rate against free user costs and your target segment, since a benchmark alone is not a goal.

## What is a good freemium conversion rate?

For self-serve freemium SaaS, 3-5% of sign-ups becoming paying customers within six months is good, and 6-8% is great. If a sales team works the free user base, 5-7% is good and 10-15% is great.

These ranges come from two public sources. Lenny's Newsletter surveyed more than 1,000 B2B products and counted a conversion only if the account paid within six months. ChartMogul's 2026 SaaS Conversion Report surveyed 200 products in January 2026 and set a higher bar for great freemium.

| Model | Good | Great | Source |
|---|---|---|---|
| Self-serve freemium | 3-5% | 6-8% | Lenny's Newsletter |
| Sales-assisted freemium | 5-7% | 10-15% | Lenny's Newsletter |
| Freemium, 2026 data | 3-5% | 8-12% | ChartMogul |
| Free trial | 8-12% | 15-25% | Lenny's Newsletter |
| Free trial with credit card | about 30% | | ChartMogul |
| Median free-to-paid, all models | 8% | | ChartMogul |

The distribution matters as much as the averages. According to Lenny's Newsletter, about 20% of freemium products convert below 2.5%, and developer-focused products have a median around 5%.

A benchmark is a reference point, and your target depends on your economics. I have seen an education product with over a million visitors per semester where 2% would mean tens of thousands of payers, a strong result. I have also seen AI products where 10% would barely cover the cost of free users.

## How do you calculate freemium to paid conversion rate?

Take the accounts that signed up in a given period and divide the number that started paying within a fixed window by the total. Multiply by 100.

**Freemium conversion rate = accounts from the cohort that paid within N months / accounts that signed up in the cohort × 100**

Three rules make the number trustworthy:

- **Use cohorts and a fixed window.** Group sign-ups by month and measure paying within, say, six months. Mixing old and new users inflates or hides changes. My guide to [cohort analysis](/en/blog/cohort-analysis/) shows how to set this up.
- **Count accounts in B2B.** A team of five that buys one plan is one conversion.
- **Count only active paid subscriptions.** A bound card is not revenue.

!!! practice "From getmarket.fit practice"
    A web tool for small teams had about a hundred users with cards on file, but only around half of them were really paying. The founder saw the rest as recoverable revenue, since none of them had formally unsubscribed. In reality, many people attach virtual cards with a zero balance so the charge fails, and the billing system stops retrying after a couple of weeks. We removed those accounts from the calculation and focused on real conversion. Anyone who actually uses the product fixes their card on their own.

### What if you have very little data?

Count only your target segment and give the free plan a couple of months before you judge. With a handful of payers, one extra customer moves the rate by whole percentage points, so read early numbers as direction, not verdict.

If you get search traffic, split target and non-target users before computing anything. Otherwise students and hobbyists drag the number down and you end up fixing the wrong part of the funnel.

## Freemium vs free trial: which converts better?

A free trial converts a higher share of sign-ups, while freemium attracts more sign-ups. ChartMogul's 2026 data shows freemium producing about 5 paying customers per 1,000 visitors versus 3.6 for trials, so freemium can win at the top of the funnel even with a lower rate.

| | Freemium | Free trial |
|---|---|---|
| Conversion per sign-up | 3-8% typical | 8-25%, about 30% with card required |
| Sign-up volume | Higher | Lower |
| Paying customers per 1,000 visitors (ChartMogul) | about 5 | about 3.6 |
| Cost of non-payers | Ongoing, for as long as they stay | Ends with the trial |
| Works best when | Value grows with usage and sharing | Value shows within days |

Set the trial length by how quickly the user reaches core value. For a subscription tracker I advised, the founder wanted seven days so people could live with the product. The value appeared right after the first scan, so we moved to three days with a first-month discount. A longer trial would only have delayed the decision.

!!! practice "From getmarket.fit practice"
    A recruiting automation service ran pilots built around showing the process: a handful of automated conversations and a few interviews over two weeks. Pilots rarely converted. The founder believed clients would be impressed by watching screening run on its own. What clients actually wanted was a shortlist of good candidates, and the limits stopped them before they got one. We removed the caps and let each pilot close one vacancy end to end. Conversion to paid rose by roughly 1.7 times.

I have seen the same pattern elsewhere: replacing a feature-based trial with a result-based trial roughly doubled conversion in another product.

## What is a good freemium app conversion rate?

In mobile, a single conversion rate hides too much. Measure install to trial, trial to paid and retention by day, then compare each step with your own previous cohorts.

Here are real funnel numbers from a self-help app with organic traffic. They show what an early-stage app often looks like, and they are not a target.

| Funnel step | Value |
|---|---|
| Install to trial, Android | about 2% |
| Install to trial, iOS | about 4-7% |
| iOS trial to paid | about half |
| Day 1 retention | about 30-40% |
| Day 4 retention | about 17% |
| Day 30 retention | about 5-7% |
| Revenue per installed user | under 10 cents |

With revenue measured in cents per user, buying more installs does not fix the business. The team first tried selling features, then realized people pay for a scenario that solves their problem. They rebuilt onboarding and the paywall and started testing several paid offers against each other. That is the right order: fix [retention](/en/blog/customer-retention-rate/) and the paywall, then scale traffic.

Two more things skew app numbers. Payment behavior differs by country, so a theory like most purchases happen in onboarding needs a test per market. Seasonality matters too: an education product with peaks in May-June, September and December should launch its paid scenario before a peak to avoid losing a whole season of data.

## Why is my freemium conversion rate so low?

Usually because the free tier does the whole job, the limits hit too late, most of the traffic was never going to pay, or users meet the paywall before they see any value. Check these in order before you build new paid features.

### The free tier covers the whole job

If people can do their actual work for free, they will. In B2B this is almost always the case when free users are happy and inactive on upgrades.

!!! practice "From getmarket.fit practice"
    A free web tool pulled over a thousand daily visitors from search but had only a few dozen paying users, growing by one or two a month. The founder read returning visitors as proof the product worked, with cloud storage and collaboration as the paid part. In fact the free version covered almost every scenario: users could download their work, upload it back to edit, or keep the tab open. By my estimate dozens of potential payers came every day, and a few per month paid. We agreed to stop giving away the value the product was meant to charge for, remove re-upload and editing from the free plan, map the scenario people pay for, and set up analytics before rebuilding the flow.

### The limit hits too late

A storage cap that a small team exhausts in six to twelve months means you get paid in six to twelve months, if at all. You cannot build a business on that delay.

### Most of the traffic will never pay

A consumer AI service I looked at had tens of thousands of registrations and a very small paying share. The founder could not say how many registered users were in the target group, so it was unclear whether the problem was acquisition or conversion. If most of your users are students doing homework or hobbyists, they will not convert. Find the people who earn money with your product and design for them.

### Users hit the paywall before the first win

A platform for private teachers had a few hundred sign-ups in three months and one payer. The founder planned to tighten limits. Limits help only after a user has had a strong first result and invested time in the product. Until then, a limit is just a reason to leave.

### The paid value is the wrong value

A job-search service charged for application volume, while applications in a tough market produced few interviews. People pay for an outcome they care about, like being noticed or getting clear feedback. A [value proposition canvas](/en/blog/value-proposition-canvas/) helps you name that outcome.

## How do you design a free tier that converts?

The free tier should prove the product works without letting someone run their regular workflow on it. Limit actions, gate the result or the one feature that carries the core value, and show the limit only after the first win.

Principles I apply:

- **Cap actions, not storage.** Something like a few dozen messages or 10-15 sessions a day lets users test the product and still hit the ceiling during real work.
- **Gate the result, not the process.** If one feature is the whole value, giving it away free kills conversion. If a free teaser shows that the paid version is more convenient, free access helps.
- **Order the flow:** sign-up, first action, first real result, limit, payment. Get this flow right before adding features. My [onboarding checklist](/en/blog/user-onboarding-best-practices/) covers the first steps.
- **Make sure the limit bites.** A cap of five tracked subscriptions means nothing to someone who has three.
- **Change limits as data arrives.** It is fine to adjust tiers early. Raising prices for existing customers is harder, so tighten before the base grows.

!!! practice "From getmarket.fit practice"
    A consumer AI service gave the first generation free and showed the paywall only when users tried to continue. Around three quarters of users downloaded their result and left without paying, and only about 4% paid. The founder deliberately avoided a hard paywall because users fear them, and the referral program brought almost nobody. We kept the soft approach but added an offer screen around the download: similar results, a discount, a promo code. Earlier paywall tweaks had already moved conversion by about a percentage point, so this was worth an A/B test. For non-payers we suggested a referral offer, such as half off or free generations for invited friends.

Small manual steps help at the early stage as well. In one AI research tool, a buyer abandoned checkout, the founder wrote to him personally about the failed payment, and he paid within fifteen minutes.

## Can the economics of free users work at your conversion rate?

Only if the margin from payers covers the cost of every free user they carry. Compute your break-even conversion before you decide whether your rate is good.

Break-even conversion = cost per free user / (margin per payer + cost per free user), with both values over the same period. The table uses illustrative numbers.

| Cost per free user per month | Margin per payer per month | Break-even conversion |
|---|---|---|
| $0.05 (hosting only) | $20 | about 0.25% |
| $0.50 | $20 | about 2.4% |
| $1 (AI tokens) | $9 | 10% |

With real variable costs like AI tokens, you may need around 10% just to break even, which is above most freemium benchmarks. I have seen a product where engaged customers spent large sums on tokens and nearly all of that revenue went to the model provider. The founder paused that product. Revenue that passes straight through to a vendor is not traction.

Look at cost per payer across your whole marketing mix as well. One consumer service saw organic traffic convert at 2-4% against 5-7% from ads. Free non-target traffic costs almost nothing, so any share of it that pays is profit, and cost per payer is the metric that matters there.

Price is the other lever, and the relationship between price and conversion is not linear. I have seen a case where the price tripled and conversion did not drop. Test price changes on a share of traffic, because a small drop on large traffic is expensive. Set prices from this math rather than as a discount to competitors, and once you know who your customer is, check where you stand on [product market fit](/en/blog/product-market-fit/).

A freemium conversion rate is useful only next to the cost of the free users behind it and the segment you actually serve. Measure it by cohort, count real payers, design the free tier around the first win, and then decide whether 2% is a problem or a healthy business.

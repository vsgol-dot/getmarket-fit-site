# Good Churn Rate for SaaS: Benchmarks by Stage and Price

> A good churn rate for SaaS is about 3% of customers or less per month, roughly 31% a year. About 5% monthly, or 46% annually, is typical, and under 2% monthly is best-in-class for higher-priced B2B. Early-stage and low-price products run higher, so compare yourself against your stage and price.

## What is a good churn rate for SaaS?

Monthly customer churn of 3% or less is good, about 5% is typical, and under 2% is excellent, mostly for higher-priced B2B. Paddle calls 5% the average and 3% or less good. ChartMogul puts best-in-class under 2% a month.

Sources disagree, and Paddle says outright that there is no universal average. Many articles also mix monthly and annual figures, or logo churn and revenue churn. Before you compare, check which of these the benchmark measures.

| Level | Monthly customer churn | Annual equivalent |
|---|---|---|
| Best-in-class (ChartMogul) | under 2% | under about 22% |
| Good (Paddle) | 3% or less | about 31% or less |
| Typical (Paddle) | about 5% | about 46% |
| My line to investigate, for a mature product | 7% and above | 58% and above |

## How do you calculate monthly churn rate (and convert it to annual)?

Monthly churn rate is the number of customers lost during the month divided by the number of customers at the start of the month. If you start with 100 customers and end the month with 90 of them, churn is 10%.

Leave out customers who signed up and cancelled within the same month. They were not in the starting base, so counting them inflates churn. Track them separately as an activation or trial metric.

To convert monthly churn to annual, ChartMogul uses 1 - (1 - m)^12. At 5% a month you keep 0.95^12, about 54% of customers, so annual churn is about 46%. At 3% a month, annual churn is about 31%. Multiplying by 12 gives 60% and 36%, which overstates the loss.

Retention rate is 1 minus churn: 5% monthly churn means 95% monthly retention. I cover the retention side in [customer retention rate](/en/blog/customer-retention-rate/).

Logo churn counts lost customers. Revenue churn counts lost MRR, including downgrades. Net negative churn means expansion from existing customers is larger than the revenue you lose, so the base grows without new sales.

## What is a normal churn rate by price, stage and B2B vs B2C?

Normal churn depends mostly on price and company stage: cheap and young products churn much faster. ChartMogul's medians show a gap of almost three times between the lowest and the highest price bands.

| Segment | Median monthly churn | Source |
|---|---|---|
| ARPA under $25 a month | about 6.1% | ChartMogul |
| ARPA over $500 a month | about 2.2% | ChartMogul |
| ARR under $300k | about 6.5% | ChartMogul |
| MRR $1-3M | about 3.7% | ChartMogul |
| SaaS overall (Recurly, 2018, 1,500+ companies) | about 4.8% | Paddle |
| ARPU over $500, target | 2-4% | Paddle |
| First year of the company | often 10-15% | Paddle |

B2C and low-price self-serve products sit in the top rows of this table. Higher-priced B2B with contracts and onboarding calls sits at the bottom. If you are in your first year with a $20 plan, 3% is an unrealistic yardstick. Compare yourself with your stage and your ARPA band.

## Is your churn rate actually a problem, or is the sample too small?

With 10 to 100 customers, a churn percentage is mostly noise: one account moves it by several points. At this size, look at every churned customer individually and ask whether they ever reached the first useful result.

!!! practice "From getmarket.fit practice"
    A B2B tool for small project teams had around a dozen companies connected in its first two months, and two or three left after the free trial. The founder did not want to measure churn yet: he planned to wait until about 50 companies, so the trend would be statistically meaningful. I agreed that the numbers were too small for statistics. But the pattern was visible without them: the people who logged in a couple of times and disappeared never got a quick win, and some may not have been the target customer at all. We decided to check qualitatively whether each new user reached a first useful result, and to build a step-by-step guide to that result into the product.

Small samples can mislead in the optimistic direction too. A B2B HR product with about a dozen clients saw one large client grow from hundreds of seats to roughly one and a half times that. Expansion is a good sign. Still, one deal can outweigh every other account, so I asked the founder to keep calling clients and treat seat growth across many accounts as the real indicator.

Sometimes the numbers look worse than they are. A content platform for authors and readers had a few thousand registrations, with about two thirds still active. The founder wanted to work on retention. For an early product, losing a third is fine. I start worrying when only about 10% of sign-ups stay active. The real gap there was monetization of the audience they already had.

## Why is churn high at the start, and is it really churn?

At the first-revenue stage, high churn is usually an activation failure: people leave before they ever got value. Retention work cannot help someone who never started using the product.

!!! practice "From getmarket.fit practice"
    A B2B service for technical teams collected several hundred sign-ups in a few months without ads, and well under 1% stayed. The founder blamed outside factors: the wrong person at large companies makes the decision, and they need an on-premise setup. He planned cold outreach to get more sign-ups. The funnel was leaking between registration and the first action. The landing page promised results in minutes, while creating your own project was much harder, so most people opened the demo project and left. We paused the traffic plans, walked the path from sign-up to first value, and broke the first project into small steps.

Two more patterns I see often. An analytics product with half a dozen dashboards: users connected their data and never came back, because a non-expert looking at a dashboard does not know what to do with it. Recommendations of the type do this next, or hints next to the key numbers, turn data into a quick win. A self-help app with day-1 retention around 30-40% and day-30 around 5-7% had weak onboarding and revenue of a few cents per user. Onboarding and the paywall came before any growth spending. More on this in [user onboarding best practices](/en/blog/user-onboarding-best-practices/).

## Which churn numbers lie to you?

The most common false number is counting subscribers who never cancelled but no longer pay. Count only active, paying subscriptions.

!!! practice "From getmarket.fit practice"
    A web tool for small teams had on the order of a hundred cards attached, while only about half were actually being charged. The billing system retried for two weeks and then stopped, and those users never formally unsubscribed. The founder saw them as revenue that could be won back. Many people use virtual cards with zero balance precisely so the charge fails. We removed them from the revenue model: if someone uses the product, they will fix their card themselves.

Second-month retention is also misleading when almost nobody converts to paid. A consumer AI bot for students had paying users who ran dozens of tasks in a day and then vanished for a week. Retention there was tomorrow's problem: fix [conversion to paid](/en/blog/freemium-conversion-rate/) first, then study how payers get value.

Executive buy-in hides churn in B2B. An AI tool sold three-month implementations to a few mid-size companies, and managers liked it, yet only about half of them actively used it. The annual contract was not signed. Pilots that run too long have the same effect: in a two-week pilot, the clients who cooled off were the ones whose pilot overlapped with holidays. Make the offer right after the client sees value.

## What if your product is naturally one-off and churn is structural?

If people need your product once, high churn is the product's nature, and comparing it to SaaS benchmarks is pointless. The fix is repeat touchpoints and unit economics that work on the first purchase.

Examples from my practice: a service that cleans up subscriptions, where the user is done after the first month; a download subscription bought for a single trip; a health checkup people repeat every year or year and a half; a one-time website security check.

!!! practice "From getmarket.fit practice"
    A consumer health service had high trust and satisfaction, but clients came back roughly once a year or less. The founder saw this as the natural rhythm: people want to compare results a year later. A year is long enough for a client to forget the service or pick a competitor. We worked on mini-checkups of single markers every few months, reminders and a health diary, and checked in parallel whether the first purchase already pays back acquisition.

Repeat touchpoints that work: weekly emails with upcoming charges, a reminder after 6-12 months that the data is outdated, a referral bonus toward the next check, a discounted re-check. For a service people use once in many years, I would rather look for adjacent tasks of people who already paid than build a personal account just to raise LTV.

## Who leaves, and why? Reading churn by segment and cause

Churn becomes actionable when you split it by who left and why. One average figure mixes customers who never fit with customers who outgrew you.

- **The buyer is not the user.** In a low-ticket SaaS, a contractor bought the tool for a small business. When the contractor changed, the owner did not know the service existed. The founder called this an external cause, but it is a structural risk of the product.
- **A segment that never pays.** A B2B tool had about 500 freelance expert sign-ups and zero paying. They work irregularly and do not need the service. Email chains will not fix that.
- **What keeps the loyal users.** In one product, 2 out of about a dozen users were in it every day, even on Saturdays. They came for one pain: entering the same job in three systems. Position around that scenario. See [product-market fit](/en/blog/product-market-fit/).

Judge feature requests by their effect on churn and revenue, not by the number of requests. A feature wanted by 5-10% of the base can add roughly 20% to revenue. That helps retention and upsell, but it will not multiply your user base.

## How do you lower churn without a big team?

Work in this order: define activation, measure the funnel, talk to churned users, fix the first win, then add reminders. Skipping to reminders before activation is defined usually wastes the effort.

1. **Define activation** as the first valuable action. In a language app, that meant a completed first lesson. Registration alone does not count.
2. **Measure the funnel**, from visit to first action, payment and return. Simple logs in your database are enough to start. Then read it by [cohort](/en/blog/cohort-analysis/).
3. **Talk to people.** An in-product chat works better than a support form, and a desktop app's update channel can carry short questions about why people installed it. Use a [customer development interview](/en/blog/customer-development-interview/) script for churned users.
4. **Fix the first win** so every new user reaches a result in the first session.
5. **Add reminders tied to the user's life.** In a language app for migrants, about 30% came back the next day and about 7% after a week. Notifications about moving, school and documents are part of the product.

Know when to stop. If you have no working conversion to paid, or revenue per user is a few cents, fix monetization first. If retention is already acceptable for your stage, your next gain is in traffic or pricing.

A good churn rate is the one that fits your price, your stage and the way people use your product. Below a hundred customers, read every cancellation. Above that, compare with the benchmark for your ARPA band, and make sure the number counts only real, paying customers who once got value.

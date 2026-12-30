# SaaS Retention Rate Benchmark: What's Good by Stage

> For private B2B SaaS, SaaS Capital's 2025 data puts median annual gross revenue retention at about 91% and net revenue retention at about 101%. Logo retention runs lower: ChartMogul puts best-in-class at roughly 85-87%. Below $1M ARR, the percentages are too noisy to trust, so check activation and repeat usage first.

## What is a good SaaS retention rate?

For private B2B SaaS, a good annual gross revenue retention (GRR) is around 90%, and a good net revenue retention (NRR) is 100% or more. Logo retention, the share of customers who stay, usually runs lower, especially in early-stage and SMB products.

These are three different metrics on three different scales, and founders mix them up all the time:

| Metric | What it measures | Can exceed 100%? | Rough benchmark |
|---|---|---|---|
| Logo retention | Share of customers still paying after a period | No | 80-87% annual for strong companies (ChartMogul) |
| Gross revenue retention (GRR) | Starting revenue kept after churn and downgrades | No | About 90-91% median (SaaS Capital) |
| Net revenue retention (NRR) | GRR plus expansion from the same customers | Yes | About 100-101% median (SaaS Capital) |

Before you compare yourself to anyone, check which metric they are reporting. A 95% NRR and a 95% logo retention describe very different businesses.

One more caveat. Most published benchmarks come from vendors: lenders, billing platforms, analytics tools. Their samples include companies that survived long enough to become customers and share data. Startups that died at 30% retention never appear in them. Treat these numbers as a reference point, and expect them to describe companies that are already doing reasonably well.

## What is the average retention rate for SaaS companies by price and stage?

SaaS Capital's 2025 research puts median NRR at about 101% and median GRR at about 91% for private B2B SaaS in 2024. ChartMogul's data on 2,100+ companies shows lower numbers at smaller ARR, with the widest spread below $1M.

| Metric | Benchmark | Source | Sample |
|---|---|---|---|
| Median NRR, all private B2B | ~101% | SaaS Capital 2025 | Private B2B SaaS, Dec 2024 vs Dec 2023 MRR |
| Median GRR, all private B2B | ~91% | SaaS Capital 2025 | Same |
| GRR for peer parity | ~90% | SaaS Capital 2025 brief | Same |
| NRR at $25-50k ACV | Median 102%, quartiles 97-111% | SaaS Capital 2025 | Same |
| Top-quartile customer retention, $3-8M ARR | 80.4% | ChartMogul | 2,100+ SaaS businesses, mostly 2022 data |
| Top-quartile customer retention, $15-30M ARR | 84.2% | ChartMogul | Same |
| Best-in-class customer retention | ~85-87% | ChartMogul | Same |
| Top-quartile NRR, $1-3M ARR | 94% | ChartMogul | Same |

Two patterns matter more than any single number. First, SaaS Capital finds that higher ACV correlates with higher NRR and GRR. A $50k contract with a mid-market company churns less than a $50 monthly plan sold to a freelancer, so compare yourself only to companies at your price point.

Second, SaaS Capital reports that companies with NRR of 110% or more grew faster than the median. Expansion from existing customers compounds on top of new sales. If your NRR is above 100%, last year's customer base grows on its own, even with zero new deals.

The two sources do not line up perfectly because their samples, years and definitions differ. That is normal. Pick the source closest to your business and track your own trend against it.

## What is a good monthly retention rate (and how does it convert to annual)?

For SMB and self-serve SaaS, 97-98% monthly customer retention is common. For B2B products with larger contracts, aim for 99% or higher. To get annual retention, raise the monthly figure to the 12th power.

Monthly retention is simply 1 minus monthly churn. The trap is that small monthly losses compound:

| Monthly retention | Monthly churn | Approximate annual retention |
|---|---|---|
| 99% | 1% | 89% |
| 98% | 2% | 78% |
| 97% | 3% | 69% |
| 96% | 4% | 61% |
| 95% | 5% | 54% |

A founder of a low-ticket SMB tool usually feels fine about 3-5% monthly churn, because each month only a few customers leave. Over a year, that is losing a third to half of the base. At that rate, a big part of acquisition spend goes into replacing customers you already had.

For the formulas behind this and how to set targets, see [monthly churn rate](/en/blog/monthly-churn-rate/), [SaaS churn rate benchmarks](/en/blog/saas-churn-rate-benchmarks/) and [what counts as a good churn rate](/en/blog/good-churn-rate/).

## How do you calculate SaaS retention rate?

Calculate retention on a fixed group of customers that existed at the start of the period, and exclude anyone who joined during it. The formulas differ by what you count: customers or revenue.

- Logo retention = customers at end who were there at start / customers at start
- GRR = (starting MRR minus churned MRR minus downgrade MRR) / starting MRR
- NRR = (starting MRR minus churned MRR minus downgrade MRR plus expansion MRR) / starting MRR

A worked example: you start the year with 40 customers paying $10,000 MRR. During the year, 4 customers leave ($1,000 MRR), some downgrade ($500), and others add seats ($1,500). Logo retention is 36/40 = 90%. GRR is $8,500 / $10,000 = 85%. NRR is $10,000 / $10,000 = 100%. Same company, three different numbers.

Use cohorts instead of one blended average. A blended number hides the fact that the customers you signed last quarter might behave very differently from the first ones. The [cohort analysis guide](/en/blog/cohort-analysis/) shows how to build the table, and the [churn rate calculator](/en/blog/churn-rate-calculator/) and [customer retention rate](/en/blog/customer-retention-rate/) articles cover the formulas in more detail.

!!! practice "From getmarket.fit practice"
    A web tool for small teams had around a hundred subscribers with a linked card, but only about half were actually being charged. The billing system retried failed cards for about two weeks, then stopped until the user came back. The founder counted the rest as recoverable revenue, since nobody had formally cancelled. In my experience, many of these people use virtual cards with zero balance precisely so the charge fails. We agreed to count only subscriptions that actually pay and to focus on real conversion to payment. If someone uses the product, they fix their card themselves.

## Is your retention rate bad, or is the sample just too small?

Below roughly 50 customers, retention percentages swing too much to read. One large account can make your NRR look excellent or terrible. At this stage, look at behavior one customer at a time instead of percentages.

With 12 customers, losing two means 83% logo retention. Losing one fewer means 92%. Neither number tells you much about the product. What does help is checking, customer by customer, whether each one reached a first meaningful result.

Proxy signals work better than ratios early on. Is the user base inside accounts growing or shrinking? Is a client adding seats? Which modules sit unused, and does anyone ask about them? Who uses the product every day without being reminded?

!!! practice "From getmarket.fit practice"
    A B2B tool for small project teams had about a dozen companies signed up within a couple of months, and two or three left after the trial. The founder wanted to wait for around 50 more companies before looking at retention, since the sample was too small. I agreed the statistics were premature, but the qualitative picture was already clear: the users who logged in twice and vanished never got a quick win. Meanwhile, two users were in the product constantly, even on weekends. They had come for one specific pain: entering the same job in three separate systems. Nobody used the calendar and similar features. We decided to build a step-by-step guide to the first result and position the product around that single recurring scenario.

A different example points the other way. An HR SaaS with about a dozen clients saw its largest client grow from several hundred to roughly one and a half times as many users. That is a good signal: the product solves a real pain. It is still one deal on a short history, so the right move is to keep calling clients, push adoption of unused modules, and track seat expansion as the leading indicator.

## Why is retention low before product-market fit?

Before product-market fit, the biggest leak is usually between sign-up and first value. Most of the users you lose never really started using the product, so they did not churn after paying. Fixing activation moves retention more than any churn program.

I see this pattern constantly. A B2B product for technical teams collected several hundred sign-ups over a few months with no ads, from conferences and launch sites. Retention was well under 1%, and almost nobody paid. The founder blamed decision-makers and planned more cold outreach. Since people were finding and registering on their own, the traffic was clearly relevant. The problem started after registration: the landing page promised results in a few minutes, but building a real project was much harder. Most users ran the demo project and left. Pouring more traffic into that funnel would only have produced more sign-ups that went nowhere.

Other versions of the same leak:

- An analytics product for online sellers had six or seven dashboards and as many reports. Users connected their data and stopped. A non-analyst looking at a dashboard does not feel a win because they do not know what to look at. Recommendations of the type do this next, or tooltips next to key numbers, help more than extra charts.
- A self-help mobile app had roughly 30-40% day-1 retention, about 17% on day 4 and 5-7% by day 30, with revenue of a few cents per user. Growing the audience would not fix that. The team rebuilt onboarding and the paywall around one clear scenario first. For context on these curves, see [mobile app retention rate](/en/blog/mobile-app-retention-rate/).
- A language app saw about 70% of new users start a lesson, but only around 30% came back the next day. The founder treated reminders as a later polish task. In this category, notifications tied to the user's life situations are part of the product, and competitors keep people coming back with them.
- An AI tool was sold to three mid-sized companies with a paid three-month rollout. Managers liked it, but their teams never activated, and the annual contract fell through. Selling to a manager does not mean the team will use the product.

The [user onboarding best practices](/en/blog/user-onboarding-best-practices/) checklist covers how to shorten the path to that first win.

## Which retention problems come from the product's nature?

Some products have low retention because the job is done once. Users get what they needed and leave, even when they are happy. The fix is to design repeat touchpoints or to make the economics work on the first purchase.

| Product pattern | Why users leave | What helps |
|---|---|---|
| Subscription cleanup tool | Subscriptions are sorted after month one | Weekly summaries of upcoming charges, quarterly check reminders |
| Offline maps or guides for trips | Downloaded everything for one trip | Find needs beyond the single download |
| One-time security or health check | Next check feels optional, comes a year later | Reminders, a discounted re-check after a few months, a smaller mini-check |
| Service needed once every several years | No natural reason to return | Adjacent tasks for the same paying user, referrals |
| Low-ticket SMB tool bought by a contractor | Business owner never saw the value | Make value visible to the owner, not only the buyer |

A health-check service had customers coming back roughly once every year or year and a half, with high satisfaction. The founder saw this as the natural rhythm. A year is long enough to forget the service and switch to someone else, so the frequency has to be designed with reminders and smaller interim checks.

For a website security check, we estimated that a customer who returns once for a discounted re-check is worth about one and a half times more. That changes what you can afford to pay for acquisition.

The contractor case deserves attention. A founder of a cheap SMB tool explained churn by clients closing businesses or switching agencies. Often the agency bought the tool, and when the agency changed, the owner had no idea why to keep paying. That is a structural risk, and you cannot solve it with a win-back email.

## When should you NOT work on retention yet?

If almost nobody pays yet, month-2 retention is a problem for later. Fix conversion to payment first, then study how payers get value and return.

A consumer AI bot for students had almost no payments, and the founder planned to track second-month retention anyway. Paying users ran dozens of tasks in a day, then disappeared for a week. Without working conversion, that metric had nothing to measure.

Also check whether your retention is actually bad. A content platform for authors and readers had about two thirds of its few thousand registrations still active, and the founder wanted to work on retention. For an early product, that is fine. I would worry if closer to 10% were active. The real question was how to earn money from the existing base.

Sometimes low retention means the wrong segment. A service had a small paying team using it heavily and hundreds of freelance experts who signed up and never paid, despite email sequences and a free promo period. The experts had too few bookings to need the tool. That calls for a segment decision, and more nurture emails will not change it.

Customer feature requests are another trap. A site builder with a few thousand users wanted to ship what clients asked for. A feature wanted by 5-10% of the base can lift revenue by tens of percent at best. Judge each request by its effect on churn and expansion revenue, and look for the underlying problem. Customers know their problem better than the solution.

## How do you improve retention once you have a baseline?

Define activation as the first valuable action, build a step-by-step funnel, then remove friction at the steps where users drop. After that, shorten the time to value and talk to people who left.

Start with definitions. Registration is not activation, because a person can sign up and leave in a minute. In a language app, a sensible activation event is a completed first lesson, followed by return on day 1 and day 7. For a web tool, the funnel might be: visit, opened editor, first project, left email, paid, returned. Simple logs in your own database are enough to start. Ask for an email early enough that you can bring people back.

Then reduce friction where users get stuck:

- A short guide to a quick win inside the product.
- An in-product chat instead of a separate support form. In one service, a ready-made chat widget inside the interface worked noticeably better because users did not have to leave the screen to ask.
- The product itself as a research channel. A desktop utility with a few hundred installs could ask users directly through the app why they installed it and what problem it solves.

!!! practice "From getmarket.fit practice"
    A B2B service for technical teams ran a two-week pilot in which clients received two or three reports. Some did not buy afterward, and the founder did not see pilot length as an issue. Willingness to pay peaks when the client first sees the value, then cools as other work takes over. The clients who went cold were the ones whose pilot overlapped with holidays. We decided to test a shorter pilot that ends as soon as the value is visible, with the offer made right then.

Finally, check whether retention matters for your economics at all. A digital goods marketplace kept about a fifth of a small average order, mostly from one-time purchases. That leaves too little for paid acquisition unless you find segments with recurring needs or add higher-margin products. Run the numbers in the [unit economics calculator](/en/blog/unit-economics-calculator/) before you decide how much retention you need.

Benchmarks tell you where mature companies land, and that is useful once you have enough customers to measure. Before that, the useful question is simpler: does each new user reach a real result, and do they have a reason to come back? Get that right, and the percentages will have something to measure.

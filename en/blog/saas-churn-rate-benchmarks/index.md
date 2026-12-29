# SaaS Churn Rate Benchmarks: Monthly, Annual, B2B, B2C

> There is no single SaaS churn benchmark. Published figures for B2B SaaS cluster around 3.8-7.5% annual churn, well under 1% a month, while Paddle shows products with ARPU under $100 a month losing 3-16% of revenue monthly. Compare your number only with a benchmark that measures the same thing: logo or revenue, monthly or annual, same segment.

Most founders search for this number after a bad month. The honest answer is a set of ranges that depend on what you measure, who you sell to and how often you bill. Below are the published benchmarks with their sources, how to read them, and when churn is not yet the number to work on.

## What is the average churn rate for SaaS?

There is no single average. Figures quoted for B2B SaaS sit around 3.8-7.5% a year, while broader studies of subscription companies land near 5% a month, which compounds to roughly 45% a year.

Both numbers can be right at the same time. They measure different things: annual or monthly periods, customers or revenue, enterprise contracts or card-paid small-business plans. Before you compare yourself to any of them, check which metric the source reports.

| Source | Figure | What it measures |
|---|---|---|
| Vena Solutions | About 3.8% average, 4.9% for B2B | Annual churn (taken from the page summary, not verified in full) |
| Userjot | 7.5% small business, 5.2% mid-market, 3.8% enterprise | Annual churn by company size, no data source named |
| Recurly 2018 sample, cited by Paddle | About 4.8% for SaaS | Monthly churn, 1,500+ subscription companies |
| Churnkey | 38% B2B, 39% B2C | Annual voluntary churn only |
| Paddle | 3-16% at ARPU under $100, 2-6% over $500 | Monthly gross revenue churn |

Read this table as a set of different rulers. An enterprise vendor with annual contracts and a $30 tool for freelancers will never share a benchmark, and published averages blend both in proportions they rarely disclose.

## What is a good monthly churn rate for SaaS?

A good monthly customer churn rate is under 1% for mid-market and enterprise SaaS and under 3% for small-business SaaS. Before product-market fit, up to 5% a month is usually treated as acceptable.

These bands come from Userjot, which does not name a data source, so treat them as a rule of thumb. They match what I see in practice: the smaller the customer, the faster it leaves, because small businesses close, switch tools cheaply and rarely sign contracts.

Price matters as much as segment. Paddle splits monthly gross revenue churn by ARPU:

| ARPU per month | Monthly gross revenue churn | Median |
|---|---|---|
| Under $100 | 3-16% | 6-9% |
| Over $500 | 2-6% | 3-4% |

Paddle measures revenue, Userjot measures customers. A product can lose 4% of its logos and 2% of its revenue in the same month if the leavers are the smallest accounts.

Low-price B2B churn often has a structural cause. One founder of a cheap tool for small businesses told me clients left because their business closed or they changed contractors. Looking closer, the contractor had usually bought the service, and the owner often did not know it was running on their site. When the contractor left, nobody who stayed could see the value. For targets by stage and price, see [good churn rate for SaaS](/en/blog/good-churn-rate/).

## What is the annual churn rate for SaaS, and how do you convert monthly churn?

Annual churn equals 1 - (1 - monthly churn)^12. A 1% monthly rate becomes 11.4% a year, 3% becomes 30.6%, and 5% becomes 46%.

| Monthly churn | Annual churn (compounded) | Monthly x 12 (wrong) |
|---|---|---|
| 0.5% | 5.8% | 6% |
| 1% | 11.4% | 12% |
| 2% | 21.5% | 24% |
| 3% | 30.6% | 36% |
| 5% | 46% | 60% |
| 7% | 58.1% | 84% |
| 10% | 71.8% | 120% |

Multiplying by 12 assumes each month you lose the same share of the original base. In reality each month's churn applies to a smaller base. At 1% the error is small; at 10% it gives an impossible figure above 100%.

The reverse formula is monthly = 1 - (1 - annual)^(1/12). So 3-5% annual churn equals about 0.25-0.43% a month. This is why under 1% monthly and 3-5% annual describe the same healthy B2B business, and why a source quoting 3-5% monthly for B2B SaaS describes a very different population.

Billing period changes the picture. Userjot reports that monthly billing churns 2-3 times more than annual billing. On an annual book, churn concentrates at renewal: monthly numbers look calm for eleven months and then jump, so track renewal rate by cohort instead. The mechanics are in [monthly churn rate](/en/blog/monthly-churn-rate/), and you can check your own numbers with the [churn rate calculator](/en/blog/churn-rate-calculator/).

## What is the churn rate benchmark for B2B vs B2C SaaS?

B2B SaaS churn is usually lower, because contracts, integrations and team habits make switching expensive. B2C churns faster and loses more to failed payments: Churnkey puts involuntary churn at 24% of annual churn in B2C against 16% in B2B.

Churnkey's voluntary report shows annual voluntary churn of 38% for B2B and 39% for B2C, almost identical. That surprises people who expect B2B to be several times lower. Their sample is subscription businesses using a cancellation tool, mostly self-serve and card-paid, where B2B behaves a lot like B2C. Use any benchmark as a range and pick the source closest to how you sell.

### Why do consumer subscriptions churn after one job is done?

In B2C, churn is often set by the use case itself. I have seen this many times: a health check where people study their results for about three days and then forget the service; a hiking app where people pay once to download maps for one trip; an AI tool that cleans up your subscriptions, after which there is nothing left to do.

The fix is to design a reason to return, or to accept the one-off model and make the economics work on the first purchase. For the health check, that meant a referral bonus at the moment of excitement and reminders when the data goes stale in six to twelve months. A similar service saw customers return once every year or so, which is rare enough to be forgotten; smaller follow-up checks at three months were the proposed answer. For app-specific numbers, see [mobile app retention rate](/en/blog/mobile-app-retention-rate/).

### Why are failed payments churn too?

A subscription that stopped charging is churn, even if the user never pressed cancel.

!!! practice "From getmarket.fit practice"
    A web tool for small teams and freelancers had around a hundred cards attached, but only about half of them were actually paying. The billing system retried failed charges for about two weeks and then stopped. The founder counted the rest as recoverable revenue, since none of them had unsubscribed. It turned out many users sign up with virtual cards that have a zero balance, precisely so the charge fails. We agreed to stop counting these subscriptions in revenue forecasts, measure only subscriptions that actually charged, and put the effort into real conversion to paid. A user who needs the product fixes their card on their own.

Dunning emails recover real customers with expired cards. They will not recover someone who never meant to pay.

## Why do the benchmarks on the web contradict each other?

Because they measure different things on different samples. Most disagreements disappear once you check the metric, the period and who was in the dataset.

| What differs | How it shifts the number |
|---|---|
| Logo vs revenue churn | Revenue churn is lower when small accounts leave, higher when a large one leaves |
| Gross vs net churn | Net churn subtracts expansion and can go below zero |
| Monthly vs annual | 1% monthly and 11.4% annual are the same business |
| Company size mix | Enterprise-heavy samples show 3-4% a year, self-serve samples 30% and more |
| Voluntary vs total | Churnkey reports voluntary churn separately; adding involuntary raises the total |
| Data age and origin | The Recurly sample is from 2018; Userjot names no source |

There is also survivorship bias. Benchmarks come from companies that use a billing or retention vendor, which means they already have paying customers, working payments and enough volume to appear in a dataset. Startups that lost everyone are not in it, and a vendor that sells churn tools naturally attracts companies worried about churn.

None of this makes the data wrong. It describes a specific population. If a source does not say which churn, which period, how many companies and when, use it as a loose orientation only.

## Does my churn rate matter if I have 10-50 customers?

Not as a percentage. At 11 customers, one lost account is 9% churn and two are 18%, so look at each customer individually and ask whether they reached a first useful result.

!!! practice "From getmarket.fit practice"
    A B2B tool for small project teams had about a dozen companies connected two months after launch, all on a free 30-day trial, and two or three had already left. The founder did not want to read anything into it until he had around 50 more companies, since the trend could be sampling noise. I agreed the percentages were meaningless at that size. But the qualitative picture was already clear: the users who logged in a couple of times and vanished never got a quick win, and some of the leavers were probably outside the target segment. We decided to stop waiting for a bigger sample, check by hand whether each new user reached the first result, and build a step-by-step guide to that result into the product.

A single large customer can also mask real retention. In a B2B HR product with about a dozen clients, the largest account grew its seats by roughly half. That is a genuine signal that the product solves someone's pain, but one deal can outweigh everything else. Track expansion and module usage per account, and do not let one account become your retention story.

Sometimes retention is simply not the problem. A content platform six months after launch had about two thirds of its registrations still active, and the founder wanted to work on retention. I would worry at around 10% active. With two thirds, the real question was how to monetize the audience already there.

If nobody pays yet, month-two retention is tomorrow's problem. A consumer AI bot for students had almost no payments, and the founder planned to track month-two retention. We moved the focus to conversion to paid first. Compare an AI service for creators that reached about 9% conversion and around a thousand paying users without knowing how many renewed: there, retention became the right next question. Conversion benchmarks are in [SaaS conversion rate](/en/blog/saas-conversion-rate/), and the retention formula is in [customer retention rate](/en/blog/customer-retention-rate/).

My rule of thumb: treat churn as a percentage once a single lost account moves the rate by no more than a couple of points, which usually means 50 or more paying customers.

## What causes high churn in early-stage SaaS (and is it the benchmark gap you should fix)?

Early churn is usually activation failure: the user never reached value, so there was nothing to keep. Finding the step where people stop matters more than the gap to any benchmark.

| Symptom | What it usually is | First fix |
|---|---|---|
| Most users run only the demo project and leave | The landing page promises results in minutes, real setup is harder | Measure time to first win, split the first project into small steps |
| Users connect data, open dashboards, never return | A non-expert does not know what to look at | Add recommendations and hints next to the main numbers |
| Pilot ends and the client goes quiet | Willingness to pay cooled after the value moment | Shorten the pilot, make the offer right after value appears |
| Executive likes the product, contract not renewed | The buyer is not the user, the team never activated | Activate end users before the renewal conversation |
| Users drop sharply after day one | No return triggers | Reminders and weekly summaries tied to the user's situation |

One B2B tool for technical teams collected several hundred registrations in five months without ads, yet retention was well under 1%. The founder blamed enterprise decision-makers and planned more cold outreach. The traffic was fine, since people came and signed up on their own. The leak was between signup and first action, and more traffic into that funnel would have been wasted.

With a two-week pilot, the clients who went cold were the ones whose pilot overlapped with holidays. If value is visible by the second report, the offer should come then.

!!! practice "From getmarket.fit practice"
    An AI service for research and product teams sold a three-month paid implementation to three mid-sized companies. Revenue jumped quickly, and the founder believed the segment was working. About half of the executives used the product actively and liked it, but their teams never started, and the annual contract worth several times the pilot was not signed. The founder explained it as the clients needing to fix their internal processes first. What we saw was a buyer who was not the user: the clients paid for implementation, not for a result, and selling to the executive did not make the team adopt it. Adding a training partner channel was discussed but never tried, and the team returned to its earlier segment.

Founders often explain churn with outside causes: the business closed, the contractor changed, the client was not ready. Sometimes that is true. Check first whether there is a structural cause behind it, such as the person who pays not being the person who uses.

The users who stay usually point to the real scenario. In a tool for small teams, two of eleven users were in the product every day, Saturdays included, because it replaced entering the same job in three separate systems. The calendar and other extras were barely used. Positioning around that one regular pain does more for retention than adding features.

Return triggers belong in the product from day one. A language app saw 72% of new users start the first lesson, around 30% return the next day and about 7% after a week. Reminders tied to the user's life situation were the first lever there. More on the first session in [user onboarding best practices](/en/blog/user-onboarding-best-practices/).

## How do you use churn benchmarks to decide what to work on?

Compare your churn only with a benchmark from your segment, price band and billing period, then decide whether churn is your bottleneck at all. A blended average tells you very little.

The decision rule I use:

1. No paying customers, or conversion near zero: work on conversion to paid.
2. Fewer than about 50 paying customers: read accounts one by one and ignore percentages.
3. Enough customers and churn above your segment's band: find the activation step where people stop and fix it.
4. Churn within the band: work on acquisition and expansion, and check [CAC payback](/en/blog/cac-payback-period/).

Judge feature requests by their effect on churn and expansion, not by how many people ask.

!!! practice "From getmarket.fit practice"
    An AI website builder had several thousand users and wanted to roughly double the base. The founder's plan was to build what current customers requested: a proper database, catalogs and a cheaper plan for content sites. Customers were leaving, so closing their requests felt like the obvious move. My view was that a feature wanted by 5-10% of the base gives revenue growth in the tens of percent, around a fifth in this case, never multiples. Requests from current customers answer a retention and upsell question, which is worth answering, since those customers stay longer and pay more. Doubling the base needs a separate acquisition channel or a new niche. We split the roadmap by which metric each item moves: retention, upsell or acquisition.

People know their problem better than its solution, and their proposed fixes are often workarounds. Look for the pain behind the request and check whether it really stops them from using the product.

Do not scale traffic while retention is weak. A self-help app earned under ten cents per user, with 30-day retention around 5-7%. Growing the audience did not fix that economics; the team had to rework onboarding and the paywall first. A digital goods marketplace kept about a fifth of a small, mostly one-off purchase, which is too little to pay for ads unless people come back.

Finally, check that you are measuring at all. A web tool asked for email only when people saved or shared their work, so everyone who used it once and downloaded the result stayed anonymous. We set up step-by-step funnel metrics, starting with simple logs in the database, and moved the email request earlier. Cohorts are the next step: see [cohort analysis](/en/blog/cohort-analysis/).

Benchmarks are useful as a sanity check once you know which ruler you are holding. Pick the one that matches your segment and billing, make sure you have enough paying customers for a percentage to mean something, and look for the moment users stop getting value before you try to close the gap.

# Paywall Conversion Rate: Benchmarks and What's Good

> Paywall conversion rate is the number of payers divided by the users who reached the paywall or installed the product. In RevenueCat data, the median download-to-paid rate is about 11-12% for hard paywalls and about 2% for freemium. Treat these as ranges. A good rate is one at which your cost per payer pays back.

## What is paywall conversion rate and how do you measure it?

Paywall conversion rate is the number of payers divided by the number of users who could have paid, over the same period. The formula is simple. The hard part is choosing the denominator and stating it every time you quote the number.

Three denominators are common, and for the same product they can produce numbers that differ by up to ten times.

| Denominator | Formula | Where it is used | What it hides |
|---|---|---|---|
| Paywall views | payers / users who saw the paywall | Testing paywall design, copy and price | Everyone who left before reaching the paywall |
| Installs or signups | payers / new installs or signups | Subscription app reports such as RevenueCat | The mix of target and non-target users |
| Unique visitors | payers / site visitors | Web tools, publishers, SEO-driven products | Everyone who arrived without any intent to buy |

At an early stage I recommend tracking signup to paid as the main number and paywall view to paid as a diagnostic. The first tells you whether the business works. The second tells you whether the paywall itself is the problem. Visitor-level conversion belongs to your [landing page](/en/blog/landing-page-conversion-rate/) analysis.

!!! practice "From getmarket.fit practice"
    A consumer AI service had tens of thousands of signups after a few months and around a thousand payers or fewer, with thousands of people active daily. The founder explained it simply: people ask questions, they are happy with the free version, so they have no reason to pay. When I asked how many of those signups were target users and whether the bottleneck was acquisition or conversion, there was no answer. Without that split the conversion rate meant nothing. We agreed to first estimate the share of target users in the base, then pick one stage of the funnel and work only on it.

## What is a good paywall conversion rate? Benchmarks by paywall type

For subscription apps, a median of about 2% from download to paid across all categories, around 11-12% for hard paywalls and around 2% for freemium. For news publishers, the averages are close to 1% of readers who see the paywall, with a few outliers near 20%.

| Source | Segment | Metric | Value |
|---|---|---|---|
| RevenueCat, State of Subscription Apps 2026 | Hard paywall apps | Download to paid, median | 10.7% (floor 4.2%) |
| RevenueCat, State of Subscription Apps 2026 | Freemium apps | Download to paid, median | 2.1% |
| Airbridge, using RevenueCat 2025 data (75K+ apps) | All categories | Download to paid by day 35, median | 1.9% |
| Airbridge, using RevenueCat 2025 data | Hard paywall | Download to paid by day 35 | 12.1% median, 39.0% at P90 |
| Airbridge, using RevenueCat 2025 data | Freemium | Download to paid by day 35 | 2.2% median |
| The Audiencers, Q3 2023 | News publishers | Paywall click-through among users who saw it | 1.07% average, range 0.04% to 11.90% |
| Press Gazette ranking | Top newsbrands | Subscriber conversion | Above or close to 20% for The Athletic and Barron's |

On trials, Airbridge reports from RevenueCat data that trials of 17-32 days convert to paid at a median of 45.7%, against 26.8% for trials of 3-7 days.

Here are the reference points I see in startups I work with. They are smaller samples, but closer to what an early product faces.

| Product type | Observed or expected rate |
|---|---|
| B2B SaaS with a free plan, free to paid | Around 10% at best |
| Consumer AI service, organic traffic | 2-4% |
| Same service, paid ads traffic | 5-7% |
| Education service with mass student traffic | About 2% expected |
| Service for job seekers | About 2%, against a 10-15% reference the founder had in mind |

### How should you read vendor benchmarks?

Read them as ranges, not targets. These numbers come from vendors whose customers are apps that already monetize, so products that died early are missing from the sample. Users of hard paywall apps also self-select: someone who installs an app that asks for money upfront came with stronger intent.

For B2B, mobile benchmarks are a weak guide. Sales cycles are longer, buyers compare you with what they use today, and a single paying account may equal dozens of consumer subscriptions. More on this in the [freemium conversion rate](/en/blog/freemium-conversion-rate/) guide.

## Hard paywall, freemium or trial: which converts best?

A hard paywall converts best, roughly five times better than freemium in RevenueCat data. It also cuts the top of the funnel, so the right choice depends on how fast users see value and how much traffic you can afford to lose.

The main models:

- **Hard paywall:** payment or trial before any use.
- **Soft or metered paywall:** a fixed number of free actions or articles, then payment.
- **Freemium:** a permanent free plan, with paid features or higher limits.
- **Trial:** full access for a limited time or number of uses.
- **Multistep paywall:** several screens that explain value before the price.

The trade-offs go beyond conversion. Airbridge, citing RevenueCat, reports first-year LTV per payer of $49.30 for hard paywalls against $24.24 for freemium, but refund rates of 5.8% against 3.4%. RevenueCat describes a client whose switch from a hard to a multistep paywall raised LTV per user by 75%, and another whose shift to freemium cut subscriber conversion by over 50%.

My rule of thumb: an acute problem and a need for cash point to a hard paywall or a short trial. A product built on habit, where value accumulates over weeks, fits freemium, provided the free plan stops short of the full job.

!!! practice "From getmarket.fit practice"
    A platform for private tutors had over three hundred signups in about three months and exactly one payer. The founder said the free plan covered what most users needed, and planned to tighten limits and add paid-only features. Limits alone would not help: people first need a real result and some time invested in the product before a limit makes them pay. We rebuilt the flow first: signup, first action, first visible result, limit, payment. New features came later, tied to specific metrics.

!!! practice "From getmarket.fit practice"
    A free web tool drew around one and a half thousand unique visitors a day from search and had around fifty paying users, growing by one or two a month. The founder took returning users as proof the product worked. It turned out the free part closed almost every scenario: users could download their work, re-upload it and keep editing for free. We removed that loophole from the free version, described the scenario people pay for, and added analytics before changing the flow further.

## Where should the paywall go: before or after the first win?

After. Ask for payment once the user has seen the result they came for, and make sure that result is reachable inside the free limits or the trial. A paywall in front of value converts people who already trust you and loses everyone else.

This is also how I reconcile the trial data above. Longer trials convert better on average because in many categories value takes time to show. The trial should last exactly as long as it takes to reach the first win. In a subscription tracker, value appears right after the first scan, so I suggested three days instead of seven, plus a discount on the first month to speed up the decision. A longer trial would only postpone it.

Set free limits in actions, such as messages, sessions or documents, rather than in storage or time. One B2B founder offered a free plan with a storage cap that, by his own estimate, a small team would fill in six to twelve months. That means revenue starts in a year at best. A limit on actions lets the user check that the product works, then stops them from running daily work on it for free.

!!! practice "From getmarket.fit practice"
    A hiring automation service ran pilots built around showing the process: a handful of candidate dialogues and a few interviews over about two weeks. Clients watched the automation work and did not pay. The team saw the working process as the win, while for the client the win was a list of suitable candidates, and the pilot limits never let them reach it. We removed the caps and let the client close one vacancy end to end within two weeks. Pilot-to-paid conversion grew about 1.7 times. In another product, replacing a feature-based trial with a result-based one roughly doubled conversion, and in a third, moving payment after the first value raised activation severalfold.

For the steps before the paywall, see [user onboarding best practices](/en/blog/user-onboarding-best-practices/).

## How do you raise paywall conversion without hurting revenue?

Work on the people who leave without seeing an offer, then on price, and test every change on a share of traffic. Small visual tweaks to the paywall usually move conversion by about one percentage point.

In one consumer AI service, users got a free result first and saw the paywall only when they tried to continue. Tens of percent downloaded the result and left without seeing any offer. Changes to the paywall itself had given about one point. The larger lever was a soft screen before or after the download: more similar results, a discount, a promo code. Retargeting those users can also work, as long as you count its cost so you do not pay twice for one person.

The same service had around 73% of users who got a free result and did not pay, while its referral program brought single digits of people. That group is the natural audience for referrals: a discount or extra free generations for inviting friends. It is also worth finding out what share left because of price and what share was simply satisfied.

Other things that work:

- **Abandoned payments.** In one early product, a personal message sent right after a failed checkout got the buyer to pay within fifteen minutes. At small volumes, write to each one.
- **Price tests on a share of traffic.** The link between price and conversion is not linear. I have seen a threefold price increase with no drop in conversion. On large traffic, though, a small drop costs a lot, so limit tests to a share of users.
- **Package design.** In one service, about 90% of payers chose the same middle package, which tells you where to focus price tests.
- **Honest revenue counts.** One product had about a hundred linked cards and about fifty actually paying. Many users pay with virtual cards that have no balance. Count only subscriptions that charge.

## Is conversion the right metric? Tie it to unit economics

Conversion is an intermediate metric. What decides the business is cost per payer against what the payer brings in, after you include the cost of everyone who never pays.

Free users cost money, especially in AI products where every request burns tokens. For one B2B service with a free plan and real token costs, I estimated that even the best case of about 10% free-to-paid might not cover them. Calculate what a free user costs you per month and find the conversion rate at which they pay back.

Revenue alone can mislead too. A team selling token packages for an app builder had happy clients spending tens of thousands of rubles each, yet almost all of it went to the model provider. The more active the client, the more expensive they became. The founder paused that product.

Traffic channels should be judged the same way. The consumer service above converted organic traffic at half the rate of ads. Free organic traffic costs almost nothing, so any share that pays is profit. The useful metric is cost per payer across the whole marketing mix, with salaries of the people running each channel included. One channel can run at zero if the others cover it.

For B2B with sales calls, set a conservative customer lifetime. A sales automation service spent tens of thousands of rubles per client on ads, calls and analytics, recovered roughly that amount with a one-off setup fee, and charged a monthly fee several times smaller. With small business customers who churn fast, I count about six months of lifetime, not a year. See [CAC payback period](/en/blog/cac-payback-period/) and [good churn rate](/en/blog/good-churn-rate/) for the math.

## What should an early-stage startup do when it has too little data?

With fewer than a few hundred paywall views, a percentage is noise. Instrument the funnel, define who your target user is, and fix the flow you already have before building anything new.

Much of the early traffic will never pay. One education service had over a million visitors a semester, and by our estimate half to 80% came only to finish their homework. A search-driven web tool attracted engineers, small teams, schoolchildren and hobby writers at once. Find the users who can pay, such as small teams and people who earn money with your product, learn why they came, and build the flow around their scenario.

A working order of steps:

1. Define the value moment in one paragraph: what the user sees that makes the product worth paying for.
2. Set the free limit in actions, so the user reaches that moment and then hits the limit.
3. Place the paywall right after the moment.
4. Add a soft screen for those who leave without paying.
5. Test price on a share of traffic.
6. Review after a couple of months of data, using [cohort analysis](/en/blog/cohort-analysis/) by signup week.

Resist the urge to add features. One founder planned nine months of development before the first paid version. Another kept choosing between new features, each taking a developer a week or two, without knowing who pays and for what. Start with one simple paid scenario on the traffic you already have, since it lets you test without spending on ads.

Paywall conversion benchmarks are a useful sanity check, but your own number only makes sense next to its denominator, your target audience and your cost per payer. Put the paywall after the first win, set limits that stop free daily work, and test changes on a share of traffic. Once that flow is in place, a few months of data will tell you more than any vendor median.

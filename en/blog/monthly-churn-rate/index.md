# Monthly Churn Rate: Formula, Calculation, to Annual

> Monthly churn rate is the share of customers who were paying at the start of a month and stopped paying by its end. Divide the customers lost by the customers at the start and multiply by 100. To get annual churn, use 1 - (1 - monthly)^12, not monthly times 12. Below about 50 customers, the number is mostly noise.

## What is monthly churn rate and what does it mean?

Monthly churn rate is the share of your paying customers who stop paying during a month. If you start a month with 100 customers and 4 leave, your monthly churn is 4%.

You will see three versions in reports, and it helps to know which one you are reading:

- **Customer churn:** the share of paying customers who left.
- **Revenue churn:** the share of monthly recurring revenue lost to cancellations and downgrades.
- **Logo churn:** the B2B name for customer churn, counted in accounts rather than seats.

Churn compounds. Before a subscription business can grow, it first has to replace the customers it lost, so every point of monthly churn raises how much acquisition you need. This is why churn is read together with [CAC payback period](/en/blog/cac-payback-period/). A customer who leaves before paying back their acquisition cost is a loss.

Customer churn and revenue churn can disagree. One large account that expands can hide several small accounts that leave, so look at both.

## What is the monthly churn rate formula?

Monthly churn rate = (customers at start + new customers - customers at end) / customers at start × 100. Stripe describes it the same way: customers lost during the month divided by customers at the beginning of the month, times 100.

The part in brackets counts how many customers you lost. Start plus new minus end gives the number who left.

Keep new customers out of the denominator. If you divide by start plus new, churn looks smaller, and in a fast-growing month this hides a real problem.

One edge case: a customer who joins and cancels in the same month counts as lost but never enters the denominator. In most early products this effect is small. If it happens often, treat it as a trial conversion problem and track it separately.

Retention is the mirror image: monthly retention = 100% - monthly churn. At 4% churn you keep 96% of customers each month. More on this in [customer retention rate](/en/blog/customer-retention-rate/).

## How do you calculate monthly churn rate? A worked example

Take a month with 200 customers at the start, 15 new and 190 at the end (illustrative numbers). You lost 200 + 15 - 190 = 25 customers, so churn is 25 / 200 = 12.5%.

| Line | Value |
|---|---|
| Customers at start of month | 200 |
| New customers during month | 15 |
| Customers at end of month | 190 |
| Customers lost | 25 |
| Monthly churn rate | 12.5% |
| Monthly retention rate | 87.5% |

In Excel or Google Sheets, put start in B2, new in C2 and end in D2. Use `=(B2+C2-D2)/B2` in E2 and format it as a percentage. For annual churn, use `=1-(1-E2)^12`.

### Who counts as churned?

Decide this before you calculate, because the answer changes the number:

- **Cancelled:** the customer chose to leave. This is voluntary churn and points to the product or the fit.
- **Failed payment:** the card expired or was declined. This is involuntary churn, and payment retries and reminders fix it, not product changes.
- **Paying but inactive:** this is not churn yet. It is an early warning that it is coming.
- **Card attached but no longer charging:** this is not a paying customer, whatever the billing system says.

!!! practice "From getmarket.fit practice"
    A web service for small teams had about a hundred subscribers with a card attached, but only around half were actually being charged. For the rest, the billing system retried for about two weeks and then stopped. The founder saw these people as revenue he could win back, since none of them had formally cancelled. In practice, many users sign up with virtual cards that have a zero balance precisely so the charge fails. If someone actually uses the product, they fix their card themselves. We stopped counting these subscriptions as revenue, kept only actively charging ones in the base, and put the effort into real conversion to payment.

## How do you convert monthly churn rate to annual?

Annual churn = 1 - (1 - monthly churn)^12. Multiplying by 12 is wrong, because each month you lose a share of a base that has already shrunk.

The table uses Churnkey's conversion figures. The last column shows how far the simple multiplication drifts.

| Monthly churn | Annual churn, compounded | Monthly × 12 (wrong) |
|---|---|---|
| 1% | 11.36% | 12% |
| 2% | 21.53% | 24% |
| 3% | 30.62% | 36% |
| 5% | 45.96% | 60% |
| 10% | 71.76% | 120% |
| 20% | 93.13% | 240% |

To go the other way, use monthly churn = 1 - (1 - annual churn)^(1/12). An annual churn of 30% equals about 2.93% per month. In a spreadsheet: `=1-(1-F2)^(1/12)`.

### What about annual contracts?

On annual plans, monthly churn mostly shows when renewals happen. Most months read zero, then the renewal month spikes. Stripe notes that monthly churn can miss long-term trends when billing is less frequent and that seasonality distorts month-to-month comparisons. For annual plans, track renewal rate by signup cohort instead.

!!! practice "From getmarket.fit practice"
    An AI service for research and product teams sold a paid three-month rollout to three mid-sized companies. Revenue jumped, and the founder concluded the segment worked. During the pilot, churn was zero by definition. Managers liked the product, but only about half of them used it actively, and their teams never adopted it. The annual contract, many times larger than the pilot, was not signed. The founder said the clients first needed to sort out their operations. The real issue was that they had paid for implementation, not for a result, and selling to a manager does not make the team activate. The team considered selling through business coaches, then returned to its previous segment.

## What is a good monthly churn rate for SaaS?

The common rule of thumb is to keep monthly churn under 2-3%, a figure cited by vendors such as Churnkey. Treat it as a rough reference: price, segment and stage move the number a lot. Benchmarks by stage and price are in [good churn rate](/en/blog/good-churn-rate/).

### Why is early-stage churn mostly noise?

With 10 to 50 customers, each cancellation moves churn by 2 to 10 points. One bad month tells you little, and neither does one good month.

!!! practice "From getmarket.fit practice"
    A B2B service for small project teams had about a dozen companies connected two months after launch, all on a free trial month, and a couple had left. The founder did not want to calculate churn until he had around 50 more companies. I agreed that statistics on a dozen accounts are premature. Still, the qualitative picture was clear: people who logged in twice and disappeared had never reached a quick win, and some of them were probably not the target audience. We stopped waiting for a sample and started checking, user by user, whether each one reached a first useful result. We also added a step-by-step guide to that result inside the product.

### What indirect signals can you use?

Account growth and expansion are useful early signals. In one HR SaaS with about a dozen clients, nobody had left in a year and the largest client had grown its seat count by half. That is a real sign the product solves someone's pain. One big deal can still outweigh everything else, so the founder kept calling clients, pushed them toward unused modules, and tracked expansion as a retention indicator.

The ratio of active users to registrations is another early signal. On a content platform with a few thousand registrations, about two thirds were active. That is fine for an early product. Retention would have been the problem if only about a tenth were active. The real question there was monetization.

| Your stage | What monthly churn tells you | What to look at instead |
|---|---|---|
| Nobody pays yet | Nothing | Conversion to payment |
| Under ~50 paying customers | Mostly noise | Did each customer reach a first win |
| Annual contracts | Renewal timing | Renewal rate by cohort, team activation |
| Product used once a year or less | Looks fine, says little | Repeat purchase rate, payback on first sale |
| Monthly plans, 100+ customers | A usable trend | Churn by cohort, voluntary vs involuntary |

## When is monthly churn the wrong metric to look at?

Monthly churn is the wrong focus in three cases: when nobody pays yet, when users leave before getting any value, and when the product is used once a year or less. In each case the number exists, but it points you at the wrong problem.

### No conversion to payment yet

A consumer AI bot for school students had almost no paying users, and the founder planned to track second-month retention. My view was that retention is tomorrow's problem. Without working conversion to payment, there is no paying base to retain. Fix the move to paid first, then study how paying users get value in their first days.

### Users who leave before activation

People who never got a first win are not churned customers. They are a leak in the funnel, and that changes what you fix.

!!! practice "From getmarket.fit practice"
    A B2B tool for technical teams collected several hundred signups in five months without ads, and well under one percent stayed. The landing page promised a result in a couple of minutes, but most people only ran the demo project and left. The founder blamed the wrong decision makers in large companies and planned cold outreach to bring in more people. The traffic was clearly on target, since people came and signed up by themselves. The leak was between signup and the first real action: creating your own project was much harder than the promise suggested. We advised against adding traffic until activation was fixed: walk the path from signup to first value, measure the time to a quick win, break the first project into small steps, and talk to those who left.

### Low-frequency products

When people return once a year or less, monthly churn looks calm because there is nothing to cancel. The problem is structural. I have seen a health service where satisfied clients came back every year or year and a half, a one-time security check for website owners, and a service used roughly once a decade.

The fixes differ from subscription churn work. Add explicit reminders and a reason to come back sooner, such as a smaller follow-up check after three months. Make sure the unit economics work on the first purchase, so repeat sales are a bonus. If repeat use is truly rare, look for adjacent tasks the same paying customers have.

## Why do customers churn, and which reasons are excuses?

Customers churn when they stop getting regular value, or when the person who saw the value is not the person who pays. External reasons are sometimes real, but check them before you accept them.

### Is it really the business closing or the contractor changing?

A founder of a low-priced SMB service told me most churn came from clients closing their businesses or changing contractors, and rarely from competitors. Look at who made the purchase decision. Often a contractor installed the service, so when the contractor changed, the business owner did not even know the tool was there. That is a structural risk of the product, not bad luck.

### Did management like it while the team ignored it?

The pilot above is the typical pattern. A manager buys, the team never activates, and the renewal fails even though the buyer liked the product. In B2B, track activation of end users, not just satisfaction of the buyer.

### What do your most loyal users actually come for?

In one SMB product, two of eleven accounts used it constantly, even on weekends. They came for one pain: entering the same task in a spreadsheet, an invoicing tool and a large CRM. The calendar and other features hardly mattered. Build positioning and onboarding around the scenario that keeps your best users.

### Is the job done after the first month?

Some products solve a one-time task. A consumer service for cleaning up subscriptions or an app for downloading trip materials can lose users after one use, because the job is done. The same applies to a segment that does not need the product regularly: freelance experts with few bookings signed up but had nothing to pay for, and email sequences could not change that.

## How do you reduce monthly churn without guessing?

Fix activation first, build return triggers into the product, judge features by their effect on churn and money, and ask leavers directly. Then read the result by cohort.

### Measure time to first win

An analytics product for online sellers had half a dozen dashboards and as many reports. For a non-expert, looking at a dashboard is not a win, and that much data intimidates more than it helps. Add next-step recommendations or tooltips next to key numbers. [User onboarding best practices](/en/blog/user-onboarding-best-practices/) covers this in detail.

### Make reminders part of the product

In a language app for migrants, most new users started the first lesson, about three in ten returned the next day and fewer than one in ten after a week. The founder had postponed reminders to focus on lesson quality. In this category, next-day return depends heavily on notifications tied to the user's real situation, such as documents, school or a move. Reminders belong in the core product.

### Judge feature requests by churn and money

A website builder with a few thousand users wanted to grow its base and planned to build what current clients asked for. A feature wanted by 5-10% of the base can lift revenue by tens of percent through retention and upsell, but it will not multiply the base. People know their problem better than its solution, so test each request against churn and revenue, not against how often people ask for it.

### Ask the people who leave

An in-product chat worked noticeably better than a separate support form in one service, because people do not want to leave the product to describe a problem. A desktop utility with a few hundred installs had a built-in update channel it could use for short questions to users. Use these channels, and run proper [customer development interviews](/en/blog/customer-development-interview/) with churned customers.

### Read churn by cohort

A single monthly number mixes old and new customers. [Cohort analysis](/en/blog/cohort-analysis/) shows whether recent signups stay longer than earlier ones, which is the real test of your fixes.

Monthly churn is a simple formula. The useful part is knowing when to trust it. Count only real paying customers, convert to annual with compounding, and keep in mind that small samples and annual contracts distort the number. If nobody pays yet or users never reach a first win, work on conversion and activation first.

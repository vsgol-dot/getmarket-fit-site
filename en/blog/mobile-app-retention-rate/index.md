# Mobile App Retention Rate: Benchmarks and What's Good

> A typical mobile app keeps about 25% of installs on day 1, 8% on day 7 and 4% on day 30, according to UXCam medians built on AppsFlyer data. Social and productivity apps sit higher, e-commerce lower, and iOS beats Android. Compare per platform, against your own trend, and check payment conversion before treating retention as the problem.

## What is a mobile app retention rate and how is it calculated?

Mobile app retention rate is the share of users from one install cohort who are still active a given number of days after installing. The standard checkpoints are day 1, day 7 and day 30, written D1, D7 and D30.

The formula:

**Day N retention = users from the cohort active on day N / users who installed on day 0 × 100**

If 1,000 people installed on Monday and 250 of them opened the app on Tuesday, D1 retention is 25%. You calculate it per cohort and then compare cohorts week by week. The [cohort analysis guide](/en/blog/cohort-analysis/) shows how to build the table, and the [churn rate calculator](/en/blog/churn-rate-calculator/) covers the inverse view.

### Why do retention numbers from different sources not match?

Sources often measure different things under the same name. Some count a user as retained only if active exactly on day N, others count anyone who returns on day N or later, and some reports divide monthly active users by installs.

Subscription businesses also use retention to mean renewal rate, which is a separate metric covered in [customer retention rate](/en/blog/customer-retention-rate/). Before you compare yourself to a benchmark, check which definition it uses and which event counts as active.

### What should count as an active user?

Count a user as active after the first valuable action, and leave registration out of the definition. If sign-up counts as activation, your funnel looks healthy while people quietly leave.

!!! practice "From getmarket.fit practice"
    A language-learning app for adults living abroad got about a thousand sign-ups a month, and the founder treated sign-ups as activation, with total registrations as the headline metric. When we broke the funnel down, a registration turned out to say very little: a person could sign up and leave a minute later. We redefined activation as a completed first lesson, which about two thirds of new users reached, and rebuilt the funnel as sign-up, started lesson, completed lesson, return on day 1 and return on day 7. Only after those numbers existed did it make sense to discuss hypotheses.

## What is a good mobile app retention rate? Benchmarks for day 1, 7 and 30

A typical app keeps about 25% of installs on day 1, 8% on day 7 and 4% on day 30. That is the cross-category median published by UXCam, built on AppsFlyer's State of App Marketing 2025.

| Source | Day 1 | Day 7 | Day 30 | What it represents |
|---|---|---|---|---|
| UXCam (AppsFlyer 2025 baseline) | ~25% | ~8% | ~4% | Median across categories |
| OneSignal 2024, cited by Stream | 28.3% | 17.9% | 7.9% | Average across 12 categories |

The OneSignal average is noticeably higher on day 7 and day 30. Averages get pulled up by strong apps, and the samples differ, so I treat UXCam as the middle of the market and OneSignal as the upper reference.

### What are retention benchmarks by app category?

Category matters more than the overall median, because the natural usage frequency differs. UXCam's category medians:

| Category | Day 1 | Day 7 | Day 30 |
|---|---|---|---|
| Social | 40% | 18% | 12% |
| Streaming | 35% | 15% | 7% |
| Gaming | 32% | 8% | 3% |
| Productivity | 30% | 15% | 8% |
| Fintech | 28% | 12% | 7% |
| Health and fitness | 25% | 10% | 5% |
| E-commerce | 18% | 5% | 2% |

Social apps are a daily habit, so they hold. Games start strong and fall fast once the novelty wears off. Shopping apps get opened when people need to buy something, so a low D30 there is normal.

### How should a small app read these benchmarks?

Read them as a range and compare your own cohorts against each other. With a few hundred installs per cohort, a handful of users can move D30 by a point or two, so a single week tells you little.

!!! practice "From getmarket.fit practice"
    A self-help mobile app with organic traffic came to us worried about weak retention. Its curve was around 30-40% on day 1, about 17% on day 4 and 5-7% on day 30, which is at or above the health and fitness median. The founder saw two problems at once: retention and low conversion to payment. The cohort curve was fine; the money was the issue. Revenue per user was measured in cents, and only about 2% of Android installs started a trial. We moved the team's attention to onboarding and the paywall, with several onboarding variants that included a paid step, compared by conversion.

## How do iOS and Android retention rates differ?

iOS retention is higher in nearly every category, often by 1.5 to 2 times at day 30. Braze, using AppsFlyer data, shows the gap clearly:

| Category | iOS D30 | Android D30 | Approximate gap |
|---|---|---|---|
| News | 15.3% | 9.9% | 1.5x |
| Finance | 6.6% | 3.1% | 2x |
| Dating | 4.0% | 2.7% | 1.5x |
| Social | 3.0% | 1.6% | 2x |

Note that social is 3.0% on iOS here, while UXCam's social median for D30 is 12%. That is the definitions problem in one line. Braze itself says there is no universal target, and I agree.

The gap shows up in monetization too. In the self-help app above, install to trial was about 2% on Android against 4-7% on iOS, and about half of iOS trials turned into payments.

A blended number hides all of this. If your traffic mix shifts toward Android, blended retention drops even though nothing changed in the product. Benchmark each platform separately and report them separately.

## What is a good dating app retention rate?

At day 30, dating apps retain about 4.0% of users on iOS and 2.7% on Android, according to Braze using AppsFlyer data. That is below the cross-category median, and for this category it is normal.

Business of Apps reports that average dating retention fell from 4.1% in 2021 to 3.3% in 2024, and that day-1 retention in Adjust data was about 24% in 2024 against 26% in 2023. These figures use different definitions and samples, so the exact values do not line up with Braze. The direction is consistent, though: the category is slowly losing retention.

### Why do successful dating apps lose users?

A dating app that works well produces churn, because a user who finds a partner deletes the app. D30 punishes the outcome the product exists for.

So measure dating products by the job to be done. Useful signals are the share of new users who get a first match within a few days, the share who start a conversation, and for paying users, how many renew while still searching. Watch D30 as a trend against your own past cohorts and give less weight to comparisons with other categories.

### Which other products churn after the job is done?

Any product with a one-time job behaves the same way. I have seen a consumer service that cleans up unwanted subscriptions: the user tidies everything once, and the reason to come back disappears. Another was a subscription where people paid mainly to download materials for one specific trip and never renewed.

In both cases the founder assumed people would return on their own. The honest choices are either to design a repeat reason (covered below) or to build a model where the first purchase alone pays back acquisition.

## Do push notifications improve mobile app retention?

Push can improve retention, but the most cited numbers are vendor correlations, so treat them as a hint and test on your own users.

| Source | Finding | Type of evidence |
|---|---|---|
| Airship | Users who received push in their first 90 days retained at nearly 3x the rate of those who got none | Vendor data, observational |
| Kahuna, reported by MarTech | 90-day retention of 27.6% for opted-in users vs 10.1% without | Vendor data, observational |

Users who opt into push are already more engaged, so some of the gap would exist without a single message. The data still tells you something useful: people who get relevant messages tend to come back. To see the causal effect, hold out part of a new cohort from the notification chain and compare retention between the two groups.

### What does a push chain that works look like?

A working chain ties every message to a situation in the user's life and to the next small step in the product.

!!! practice "From getmarket.fit practice"
    The language app from earlier had a steep first-day drop: about seven in ten new users started the first lesson, but only about 30% came back the next day and about 7% a week later. The founder had put reminders off and spent the effort on lesson quality, explaining the drop by content. In this kind of product, second-day return depends heavily on reminders and return triggers, so they belong in the core product. Competitors in the niche held people with reminders, some of them quite insistent. We set up a chain tied to the user's situation after moving abroad (school, documents, housing), soft in tone with a light sense of urgency, and compared the flow with the market leader's.

### When do push notifications hurt retention?

Push hurts when messages are frequent and generic. People turn notifications off or delete the app, and both outcomes are hard to reverse.

Cap the frequency, make each message relevant to the user's goal, and track opt-outs and uninstalls after every campaign alongside the return rate.

### Which in-product channels work besides push?

Channels inside the product reach users without asking for permission. One founder of a service that matches clients with therapists embedded a ready-made chat into the product, and it worked noticeably better than a separate support form, because users did not have to leave the screen they were on.

A desktop utility with a few hundred installs had an update channel that could carry questions and buttons, but used it only for technical updates. That channel could replace a lot of paid interviews. In a mobile app, in-app messages do the same job and still reach people who declined push.

## Why do users leave after the first session, and how do you find out?

Most users leave after the first session because they did not reach a first win. The leak usually sits between sign-up and the first useful result, and more traffic will not fix it.

!!! practice "From getmarket.fit practice"
    A tool for technical teams collected a few hundred sign-ups in five months without ads, from conferences, channels and launch directories. Retention was well under 1%, and almost nobody paid. The founder pointed to external reasons, such as the wrong decision-maker in large companies, and planned cold outreach to increase the flow. People were signing up on their own, so the traffic was on target. The landing page promised results in a couple of minutes, while creating your own project took far longer, and most users ran only the demo project and left. We advised pausing traffic growth, walking the path from sign-up to first value, measuring time to the first quick win and breaking the first project into small steps.

A few other patterns repeat across products:

- **Data without direction.** An analytics product with half a dozen dashboards and as many reports lost users after they connected their data. For a non-expert, looking at a dashboard is no win. Recommendations of the do-this-next kind, or tooltips next to the main numbers, turn data into a result.
- **The buyer is not the user.** An AI tool was sold to executives at a few mid-sized companies, and the executives liked it, but their teams did not activate and the annual contract was not signed. In consumer apps the same happens when a parent pays and a child uses.
- **Samples too small for statistics.** With about ten clients, waiting for fifty before looking at churn wastes months. Check each new user by hand: did they reach the first useful result or not?

To find the cause, talk to people who left, using a [customer development interview](/en/blog/customer-development-interview/) script, and track time to first win for every cohort. The [user onboarding checklist](/en/blog/user-onboarding-best-practices/) covers how to shorten that path.

## Should you work on retention first, or on conversion and monetization?

If retention is near your category median and few users pay, work on conversion first. Retention becomes the priority when it is far below the range or when paying users leave quickly.

| What you see | What to work on first |
|---|---|
| D30 near or above category median, low payment conversion | Paywall, offer, onboarding into payment |
| Most registered users still active, weak revenue | Monetizing the current base |
| Around one in ten registered users active, or fewer | Activation and the first win |
| Users pay, then leave within a month or two | Retention of paying users and renewal |
| Almost no payments yet | Conversion; month-2 retention can wait |

!!! practice "From getmarket.fit practice"
    A content platform for authors and readers, about six months old, had a few thousand registrations with roughly two thirds of them active. The founder asked how to raise retention for both sides and explained weak monetization by a small audience. Losing around 30% is a decent result for an early product; I would worry if only about one in ten registrations stayed active. We dropped the retention project, kept SEO running and pointed product changes at monetizing the existing base.

The same logic applies when payments are close to zero. A consumer AI bot for school students had a founder planning to track month-2 retention, while paying users ran dozens of tasks in one day and then disappeared for a week. Without working conversion, month-2 retention tells you almost nothing.

Growing the audience does not fix economics either. At under ten cents of revenue per user, the self-help app would only scale its losses with more traffic. Fix onboarding and the paywall first, then buy users. See [paywall conversion rate](/en/blog/paywall-conversion-rate/) and [freemium conversion rate](/en/blog/freemium-conversion-rate/) for benchmarks.

Two traps make retention look better than it is. One big account that grows can outweigh everything else, as in a young B2B product whose largest client expanded by half. That is a good signal, though one deal is not proof. Feature requests are the other trap: a feature wanted by 5-10% of the base usually adds revenue in the tens of percent, not multiples, so judge each request by its effect on churn and upsell. For churn ranges, see [good churn rate](/en/blog/good-churn-rate/) and [monthly churn rate](/en/blog/monthly-churn-rate/).

## How do you build repeat usage into a product that is used rarely?

Design a reason to come back between the main uses, and measure retention against that rhythm instead of daily activity.

A health check service had clients returning once every year or year and a half, with high trust. A year is long enough to forget the brand and try a competitor. The fix was smaller checkups on separate markers about three months later, reminders and a health diary. In a similar product, value peaked in the first three days after results arrived, which made that the moment to ask for a referral, with a bonus on the next check and a reminder 6-12 months later.

A site security check sold once to friends of the founder needed the same mechanics: a reminder and a discount on the repeat check. A client who returns just once was worth about one and a half times more, which changes what you can pay for ads. The subscription cleanup service could send weekly summaries of upcoming charges and a quarterly reminder to review subscriptions.

Anchor this in the one regular scenario your most active users already have. In one small-business tool, two of eleven users worked in it constantly, Saturdays included, because it replaced entering the same task into spreadsheets, invoicing and a CRM. That repeated job is what retains people; the calendar and other extras played no part.

!!! practice "From getmarket.fit practice"
    A web service for small teams and freelancers had about a hundred linked cards, but only around half were really paying. The rest had failed charges: the system retried for about two weeks and then stopped, and the subscriptions stayed formally active. The founder counted these users as recoverable revenue. Many of them were using virtual cards with a zero balance precisely so the charge would fail, and someone who actually uses a product fixes a card problem on their own. We counted only truly active subscriptions and moved the effort to real conversion to payment.

Retention benchmarks are useful as a sanity check: if your D1, D7 and D30 sit near the median for your category and platform, the problem is probably somewhere else in the funnel. Define activation carefully, split by platform, read rare-use and one-time-job products by their own rhythm, and check payment conversion before you spend a quarter on retention.

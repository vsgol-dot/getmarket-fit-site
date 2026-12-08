# Cohort Analysis: Meaning, Example, Chart, Excel Guide

> Cohort analysis groups users by when they started or what they first did, then tracks each group over time to see how many stay active or keep paying. A retention table shows cohorts as rows and time since start as columns. In a healthy product each curve flattens, and newer cohorts hold better than older ones.

## What is cohort analysis (meaning in plain words)?

Cohort analysis means taking a group of users who started at the same time or did the same thing, then following that group over time to see how many keep using or paying. Wikipedia describes it as a kind of behavioral analytics that breaks data into related groups, sharing characteristics within a defined time span, before analyzing it.

The term comes from social science, where a birth cohort is everyone born in the same period, studied as they age. Product teams kept the idea and replaced birth year with signup week.

The reason to bother is that averages hide problems. Total active users can stay flat or even grow while every new cohort retains worse than the one before, because loyal early users and a steady flow of fresh signups prop up the total. You only see the decay when each month's signups sit on their own row.

The opposite happens too. I have seen founders read a growing user base as proof of good retention, when most of the growth came from one large customer adding seats. A cohort view separates two questions: who is staying, and how many people are in the product today.

## What types of cohorts are there, and which should a startup start with?

There are four common types: acquisition, behavioral, segment and time-based cohorts, the same split Amplitude uses in its guide. An early startup should start with acquisition cohorts by signup week, then split them by channel and by whether the user reached first value.

| Cohort type | Grouped by | Question it answers | Example |
|---|---|---|---|
| Acquisition | Signup date (day, week, month) | Do newer users stay better than older ones? | Everyone who signed up in the week of March 2 |
| Behavioral | An action taken within a set window | Which early actions predict staying? | Users who built their own project within 7 days |
| Segment | An attribute such as channel or plan | Which sources bring users who stay? | Signups from paid search vs. from a conference |
| Time-based | Before or after a change | Did the new onboarding or pricing help? | Cohorts before and after an onboarding redesign |

Before you cut any cohort, define what active and activated mean for your product. Registration is not activation. A person who signed up and closed the tab has not experienced the product, so counting them dilutes every number that follows.

In a language-learning app I worked with, the team treated registration as activation and watched total signups as the success metric. We redefined activation as a completed first lesson and laid out the funnel as registration, lesson started, lesson finished, return on day 1, return on day 7. Only after that did the cohorts start telling a story.

A good activation event is the earliest action after which the user would notice the product missing: a first report generated, a first invoice sent, a first project built from scratch. Behavioral cohorts help you find it. Compare users who did the action in their first week with those who did not, and see whose curve flattens higher.

## How do you read a cohort analysis chart?

A cohort chart is a triangular table: rows are cohorts, columns are time since start, and each cell shows the percentage of that cohort still active. Read across a row to see one group's retention curve, and read down a column to see whether newer cohorts do better.

The table is triangular because recent cohorts have not lived long enough to fill the later columns. Period 0 is close to 100% by definition, as Mixpanel notes, since everyone in the cohort was active when they joined.

Here is an illustrative table for a small subscription product. The numbers are invented for the example.

| Signup week | Users | Week 0 | Week 1 | Week 2 | Week 3 | Week 4 |
|---|---|---|---|---|---|---|
| Mar 2 | 120 | 100% | 38% | 27% | 23% | 22% |
| Mar 9 | 140 | 100% | 41% | 30% | 26% | |
| Mar 16 | 95 | 100% | 33% | 24% | | |
| Mar 23 | 160 | 100% | 45% | | | |
| Mar 30 | 150 | 100% | | | | |

Reading across the first row, the biggest loss is between week 0 and week 1, after which the curve flattens at about a fifth of the cohort. That flattening is the signal you want: a core of users found lasting value. A curve that keeps sliding toward zero means nobody did.

Reading down the week 1 column gives 38%, 41%, 33%, 45%. The March 16 dip deserves a question about holidays, channels or a release, and the March 23 jump should be checked against what changed that week. Mixpanel's own sample table shows the same shape: its January 6 cohort reads 41%, 32%, 28% and 26% across the following weeks, losing less each period.

Three things to watch in any table:

- **Cliffs.** One column where retention halves is where to look first.
- **Outliers.** A single cohort much better or worse than its neighbors usually points to a channel or a release.
- **Cohort size.** A ten-point swing in a cohort of 20 users is two people.

### Which period should you use: days, weeks, months or years?

Match the period to how often a person naturally needs the product. Measuring a daily habit monthly hides the first-day drop, and measuring a yearly purchase monthly makes a healthy product look dead.

| Product | Natural rhythm | Period to use | What to watch |
|---|---|---|---|
| Language, fitness, self-help apps | Daily | Day 1, 7, 30 | Day-1 return, the first cliff |
| B2B SaaS, team tools | Weekly | Weeks for activation, then months | Second-month activity, seat expansion |
| Monthly subscriptions | Monthly | Months | Real usage, separately from renewals |
| Checkups, audits, annual tools | Once or twice a year | Quarters or years | Repeat purchase, response to reminders |

For a self-help app I reviewed, about a third of installs came back on day 1, under a fifth on day 4, and single digits by day 30. A monthly view would have folded all of that into one small number and hidden that the steepest loss happened in the first 24 hours.

!!! practice "From getmarket.fit practice"
    A consumer health service saw customers return roughly once every year to year and a half, with high trust and satisfaction. The founder explained this as the natural rhythm: people want to compare their results a year later. On a monthly cohort chart the product looked like near-total churn after the first purchase, which was the wrong reading. The real risk was elsewhere: over twelve months a customer forgets the service and may buy from someone else. We switched to yearly repeat rate as the main retention measure, checked whether unit economics already worked on the first purchase, and designed more frequent touchpoints: small follow-up checks on single markers a few months later, reminders and a simple health diary.

## What does a cohort analysis example look like for an early-stage product?

A useful early example shows one clear cliff in the cohort and links it to a cause you can act on. The same shape of curve, users vanishing early, can come from very different causes, so the example matters less than the reasoning.

Take a language app for migrants with about 1,000 signups a month from free short-video traffic. Of new users, 72% start the first lesson and 63% finish it. About 30% come back the next day, and about 7% after a week.

The cliff sits between finishing a lesson and returning on day 1. Lesson quality matters, but it cannot explain losing more than half of the people who just completed a lesson they liked enough to finish. In this category, day-1 return depends heavily on reminders and triggers, and the founder had postponed notifications as something for later. We treated them as part of the product: a reminder chain tied to the user's real situations, such as documents, school or moving, gentle in tone with a little urgency, and compared it with the flow of the category leader.

Here is how the same symptom led to three different fixes in other early products:

| Case | What the cohort showed | Actual cause | Fix |
|---|---|---|---|
| B2B tool for technical teams | Retention far below 1% of signups | Leak between signup and first action | Fix activation before buying more traffic |
| Same tool, deeper look | Most users ran only the demo project | Landing promised results in minutes; real setup was harder | Split the first project into small steps, measure time to first win |
| B2B tool for small service teams | 2 of 11 companies active, even on weekends | Both came for one pain: entering the same job in three systems | Position around that scenario instead of the feature list |

!!! practice "From getmarket.fit practice"
    A B2B service for technical teams collected several hundred signups over about five months with no advertising, from conferences, communities and launch platforms. Retention was well under one percent, and almost nobody paid after the free period. The founder saw the causes outside the product: in large companies the wrong person signs up, they need an on-premise setup, and cold outreach in January would bring more volume. The cohort data said otherwise. People arrived on their own and registered, so the traffic was relevant; the loss happened between registration and the first meaningful action. Most users launched only the demo project and left, while the homepage promised a result in a couple of minutes. We agreed to hold traffic until activation was fixed, to walk the path from signup to first value and time it, to break the first real project into small steps, and to call the people who left.

When the promise and the first session diverge like this, a [value proposition canvas](/en/blog/value-proposition-canvas/) is a quick way to check what the landing claims against what a new user actually gets.

A related pattern shows up in analytics products. An online-sellers dashboard tool had six or seven dashboards and as many reports; users connected their data and stopped. For a non-analyst, looking at a dashboard is not a win, because they do not know what to look at. Recommendations in the form of do this next, or at least hints next to key numbers, are what turn a connection into activation.

## How do you do cohort analysis in Excel or Google Sheets?

Export one row per user activity with user ID, signup date and activity date, add a cohort column and a period column, then pivot cohorts against periods and count distinct users. For a first look you do not need an analytics platform: activity logs in your own database are enough.

### Step 1: Export the data

You need three columns: `user_id` (A), `signup_date` (B), `activity_date` (C). Filter activity to the action that counts as active for your product, such as a lesson completed or a report generated, rather than any page view. Include one row per user for the signup or activation date so that period 0 exists.

### Step 2: Add cohort and period columns

In column D, the cohort month: `=TEXT(B2,"yyyy-mm")`. In column E, the period index in months: `=(YEAR(C2)-YEAR(B2))*12+MONTH(C2)-MONTH(B2)`. Period 0 is the signup month, period 1 the next one.

For weekly cohorts, use `=B2-WEEKDAY(B2,2)+1` for the Monday of the signup week and `=INT((C2-B2)/7)` for weeks since signup. Calendar months are fine for a small product; if you need precision, use days since signup divided by 30.

### Step 3: Build the pivot table

Put cohort in Rows, period in Columns, and `user_id` in Values summarized as a distinct count. In Excel, tick Add this data to the Data Model when creating the pivot, otherwise Distinct Count is not available. In Google Sheets, choose COUNTUNIQUE.

### Step 4: Turn counts into retention

Copy the pivot values to a new sheet. If period 0 counts sit in column B and later periods start in column C, use `=C2/$B2`, then fill right and down. The dollar sign keeps the cohort size as the denominator for the whole row.

### Step 5: Add the heatmap

Select the percentages and apply Conditional formatting, then Color scale. Leave future periods blank so they do not read as zero.

### The same logic in SQL and BI tools

In SQL it is one query with `GROUP BY cohort_month, period`:

```sql
SELECT
  DATE_TRUNC('month', u.signup_at) AS cohort_month,
  (EXTRACT(YEAR FROM e.event_at) - EXTRACT(YEAR FROM u.signup_at)) * 12
    + EXTRACT(MONTH FROM e.event_at) - EXTRACT(MONTH FROM u.signup_at) AS period,
  COUNT(DISTINCT e.user_id) AS active_users
FROM users u
JOIN events e ON e.user_id = u.user_id
WHERE e.event_type = 'lesson_completed'
GROUP BY 1, 2
ORDER BY 1, 2;
```

Tableau and similar BI tools do the same calculation with a visual builder and suit larger data and recurring reports. For a product with a few thousand users, a spreadsheet is faster to start. In one web tool I reviewed, the funnel already existed but nothing was measured, and emails were collected only when a user saved or shared. Logging each step to a database table was enough to build the first cohorts.

## Cohort analysis vs segmentation: what is the difference?

Segmentation splits users by attributes at one moment in time; cohort analysis follows a fixed group through time. Amplitude draws the line the same way, and Mixpanel describes a cohort as a subset of segmentation.

| | Segmentation | Cohort analysis |
|---|---|---|
| Groups users by | An attribute: channel, plan, country, role | A start date or a first action |
| Time | A snapshot | Tracked across periods |
| Typical question | How do these groups differ today? | Are the users who started in March still here? |
| Typical output | Bar chart or breakdown table | Triangular retention table, curves |
| Main risk | Compares groups of different ages | Small cohorts get noisy |

The two work best together. Segment users by channel or type, then compare cohorts inside each segment.

One B2B tool I saw had two groups: a small paying team that used it actively, and a steady stream of independent freelancers who registered and never paid. Blended into one cohort, retention looked mediocre and pointed toward onboarding emails. Split by segment, the picture was clear: the teams retained, the freelancers had too few clients to need the tool. A video-processing service with three audiences, small creators, institutions with one-off tasks and long-form lecturers, faced the same question: which segment's cohorts come back and pay.

## What if you have too few users for cohort analysis?

With 10 to 50 customers, percentages swing on a single person, so a cohort table is mostly noise. Look at users one by one: did each reach the first useful result, and why did the ones who left stop?

!!! practice "From getmarket.fit practice"
    A B2B service for small project teams had about ten connected companies a couple of months after launch, all on a free trial, all found by the founder through direct outreach. A few early users left, saying features were missing. The founder did not want to compute funnel or churn numbers yet, because the sample was too small, and planned to wait for a few dozen more companies. I agreed that statistics were premature. But even without numbers it was visible that people who logged in twice and disappeared had never reached a quick win, and some of the leavers were probably outside the target audience. Instead of waiting for a bigger sample, we set up a qualitative check of every new account against one question, did they reach the first useful result, and planned a step-by-step in-product guide to that result.

Talk to the people who left. Ten short calls with churned users will tell you more at this stage than any chart, and they often reveal whether the cause is activation, a mismatch with the landing page or the wrong audience.

Indirect signals help, with a caveat. An HR software company with about a dozen clients saw no churn and one large client growing from 500 to 750 seats. That is a good sign that the product solves a real pain. With a small base and a short history, though, one big account can outweigh everything else, so track expansion per account and keep calling clients.

## What mistakes make cohort analysis misleading?

Most misleading cohort charts come from measuring the wrong thing as active, measuring retention at the wrong stage, or mixing groups that behave differently. Amplitude lists cohorts that are too broad, small samples, confusing correlation with causation, and treating the analysis as a one-off exercise. Here are the versions I see most often in early products.

### Measuring retention before anyone pays

A consumer AI tool for students wanted to track second-month retention while almost nobody paid. Paying users ran dozens of tasks in a day and then disappeared for a week. If there is no conversion to payment, second-month retention is tomorrow's problem. Fix the path to the first payment, then study how payers get value and return.

### Counting card-linked subscribers as active

A web service had about 100 linked cards and about 50 people actually paying. Charges on many cards failed, the system retried for a couple of weeks and stopped, and the subscriptions stayed formally active. Many people use zero-balance virtual cards for exactly this reason. Count only subscriptions that pay and users who perform the activation action.

### Expecting a one-off product to come back on its own

Some products solve a task once: cleaning up subscriptions, running a security check on a website. Founders often expect repeat use because the need will come back. It rarely happens without a reminder mechanic, such as weekly summaries, a quarterly prompt or a discounted repeat check. A cohort chart for such a product will show a cliff after the first use, and that cliff describes the product design, not user satisfaction.

### Blaming external causes without looking at cohorts

Budgets, decision makers, competitors and closing businesses are real. A low-ticket B2B tool lost customers when clients changed contractors, because the contractor had bought the service and the owner never saw its value. That is a structural risk worth knowing, and you only separate it from product problems by looking at which cohorts and segments leave.

### Treating healthy activity as a retention problem

A content platform for authors and readers had about 3,000 signups and about 2,000 active users. The founder wanted to work on retention. Losing around 30% is fine for an early product; I would worry if only about 10% were active. The real gap was monetizing the existing base.

### Cohorts that are too broad

Mixing paying teams with free freelancers, or paid-search signups with conference leads, produces an average curve that describes nobody. Split by segment before drawing conclusions.

### Reading correlation as causation

A cohort that retained better after a release may also have come from a different channel. Check what else changed that week before crediting the feature.

## What do you do after you find the leak?

Match the fix to the pattern in the cohort table, and do not scale traffic until the retention curve flattens. More signups into a leaking funnel only make the leak more expensive.

| Pattern in the cohort | Likely cause | First fix |
|---|---|---|
| Steep drop before the activation action | Activation, unclear first step | Shorten the path to a quick win, guide the first steps |
| Good first session, drop on day 1 | No reason to come back | Reminders and triggers tied to the user's situation |
| One use, then nothing | One-off product | Repeat mechanic, referral at the peak of interest |
| Buyers cool off after a trial or pilot | Pilot too long | Shorten the pilot, make the offer right after value is seen |
| Curve flattens, revenue stays tiny | Monetization | Test offers and paywalls on the retained users |

Willingness to pay peaks when the customer sees value. A B2B service ran two-week pilots in which clients received two or three reports; the ones who went quiet were those whose pilot overlapped with holidays. If value is visible by the second report, the offer should come right then.

For one-off products, the peak of interest is the first few days after the result. That is the moment to ask for a referral, with a bonus on the next purchase, and to plan a reminder six to twelve months later when the result goes out of date.

Judge feature requests by their effect on churn and revenue, not by how many people asked. A feature wanted by a small share of the base can improve retention and upsell, which is worth doing, but it will not multiply the user base. People know their problem better than the solution, so dig into the problem behind each request.

Finally, hold back on growth spend. A self-help app earning cents per user could not fix its economics with more installs; onboarding and the paywall had to come first. Once the curve flattens and newer cohorts hold at least as well as older ones, you have the core of [product-market fit](/en/blog/product-market-fit/) and traffic starts paying back.

A cohort table is a diagnostic tool: it shows where users leave and whether things improve, and the cause usually sits in activation, expectations or the product's natural rhythm. Start with weekly signup cohorts in a spreadsheet, define activation before anything else, and when the sample is small, look at each user by hand.

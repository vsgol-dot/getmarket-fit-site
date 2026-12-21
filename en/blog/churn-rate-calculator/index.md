# Churn Rate Calculator: Formula, Excel, Retention Rate

> To calculate churn rate, divide the customers you lost during a period by the customers you had at the start, then multiply by 100. For example, 10 lost out of 200 is 5%. Retention is 100% minus churn. To annualize monthly churn, use 1 minus (1 minus monthly churn) to the 12th power, so 5% monthly is about 46% a year.

## How do you calculate churn rate (and what do you put in the calculator)?

Churn rate is the share of the customers you had at the start of a period who left during that period. The formula is lost customers divided by customers at start, times 100. Every online calculator runs this formula, whether it comes from Eleken, Stripe or a billing tool.

Stripe gives a clean example: a business starts the quarter with 200 customers and loses 10, so churn is 10 / 200 x 100 = 5%.

Before you type anything into a calculator, make two decisions.

**Who belongs in the numerator.** Salesforce advises leaving out customers who were acquired during the period and lost in the same period, because counting them overstates churn. They were never part of the starting base. Track them separately as early drop-off, because that number tells you about onboarding.

**What lost means.** Decide whether lost means cancelled, failed payment, or both, and write the rule down. My rule is that a customer whose card failed and whose payment retries have stopped counts as lost, even if they never pressed cancel.

!!! practice "From getmarket.fit practice"
    A web service for small teams had around a hundred bound cards, and only about half of them were actually being charged. The billing system retried each failed card for a couple of weeks and then stopped. The founder treated the rest as revenue he could win back, since nobody had unsubscribed. Many people use virtual cards with a zero balance precisely so that the charge fails. We agreed to count only subscriptions that actually paid in the period. Someone who uses the product will fix their own card.

Pick the period once and keep it. Monthly works for most SaaS and subscription apps. A quarterly number cannot be compared with a monthly one, so do not mix them on one chart.

## How do you calculate retention rate, and how is it related to churn?

Retention rate is the share of starting customers you kept: (customers at end minus new customers) divided by customers at start, times 100. This is the formula Zendesk uses. As Genroe points out, churn and retention are complements, so churn equals 100% minus retention.

Take the same business. It starts with 200 customers, adds 30 new ones and loses 10, ending at 220. Retention is (220 - 30) / 200 = 95%. Churn is 5%. The two add up to 100%.

That sum is a useful check. Suppose you take the end count from a billing export and the result does not add up. Then the export probably includes something your churn count does not, such as reactivated accounts, phantom subscriptions or test accounts. For the full CRR breakdown with more examples, see [customer retention rate](/en/blog/customer-retention-rate/).

## Churn rate calculator in Excel or Google Sheets: which formulas?

One sheet with four inputs and a handful of formulas covers customer churn, retention, annual churn and revenue churn. Type the end count from your billing system instead of calculating it, so the check in B8 can catch errors.

| Cell | What goes there | Value or formula |
|---|---|---|
| B1 | Customers at start | 200 |
| B2 | New customers still active at end | 30 |
| B3 | Lost customers from the starting base | 10 |
| B4 | Customers at end (from billing) | 220 |
| B5 | Customer churn | =B3/B1 |
| B6 | Retention | =(B4-B2)/B1 |
| B7 | Annual churn from monthly | =1-(1-B5)^12 |
| B8 | Check, should be 100% | =B5+B6 |
| B9 | MRR at start | 20000 |
| B10 | Lost MRR from cancellations | 1000 |
| B11 | Contraction MRR from downgrades | 400 |
| B12 | Expansion MRR | 1500 |
| B13 | Gross revenue churn | =(B10+B11)/B9 |
| B14 | Net revenue churn | =(B10+B11-B12)/B9 |

Format B5 to B8, B13 and B14 as percentages. In this example, gross revenue churn is 7% and net revenue churn is minus 0.5%. Expansion more than covered the losses.

### How do you convert monthly churn to annual?

Use =1-(1-monthly)^12, not monthly x 12. Each month you lose a share of a base that has already shrunk, so the losses compound. To go the other way, use =1-(1-annual)^(1/12).

| Monthly churn | Multiplied by 12 | Compounded annual churn |
|---|---|---|
| 1% | 12% | 11.4% |
| 2% | 24% | 21.5% |
| 3% | 36% | 30.6% |
| 5% | 60% | 46.0% |
| 7% | 84% | 58.1% |
| 10% | 120% | 71.8% |

The naive method breaks completely at high churn: you cannot lose 120% of your customers. For more on the monthly view, see [monthly churn rate](/en/blog/monthly-churn-rate/).

Once the basic sheet works, add one column per signup month and repeat rows B1 to B5 for each. That turns the calculator into a cohort table. The method is explained in [cohort analysis](/en/blog/cohort-analysis/).

## Customer churn or revenue churn: which one should you calculate?

Calculate both, but read them for different things. Customer churn tells you how many accounts leave. Revenue churn tells you how much money leaves, and it gives big accounts more weight.

Gross revenue churn counts cancellations and downgrades. Net revenue churn also subtracts expansion from customers who stayed, so it can go below zero. In a small base, one large account can make the net number look excellent while smaller customers quietly leave.

!!! practice "From getmarket.fit practice"
    An HR software company with about a dozen clients concluded that retention was strong. Nobody had left, and one large client had grown its seat count by about half. The founder explained this by saying clients knew what they were buying. The signals were real: the user base was growing and a client was willing to expand, which means the product solves someone's pain. But with a dozen clients and one year of sales, one big deal outweighs everything else. We kept regular calls with each client and pushed usage of modules they had paid for but not adopted. We also tracked seat expansion as a leading indicator.

By stage, I use a simple rule. With a few dozen customers, look at logos and know the story behind each loss. Once your price points spread out, add gross revenue churn. Add net revenue churn when expansion becomes a real motion.

Keep in mind what each metric answers. Features that a slice of current customers request mostly move retention and expansion. In one case, a feature wanted by 5-10% of a website builder's users was worth tens of percent in revenue, not a multiple. Growing the base itself needed a separate channel or niche.

## Is my churn rate good, or is the number meaningless yet?

Compare it with a benchmark only when your base is large enough for the percentage to be stable. Eleken cites these monthly ranges, and notes that 5% monthly churn is a serious problem while 5% annual churn is not:

| Segment | Monthly churn cited by Eleken |
|---|---|
| Enterprise B2B SaaS | under 1% |
| Mid-market and SMB SaaS | 2-5% |

For a breakdown by stage and price, see [good churn rate](/en/blog/good-churn-rate/).

Base size decides how much the number can tell you:

| Customers in the base | How to read churn |
|---|---|
| Up to about 30 | Read each account; one loss moves the rate by several points |
| About 30 to 100 | Use a rolling three-month average and expect noise |
| 100 and more | Compare monthly churn by cohort and plan |

!!! practice "From getmarket.fit practice"
    A B2B tool for small project teams had about ten companies a couple of months after launch, and a few had left after the free month. The founder did not want to calculate churn until he had around fifty more companies, because the trend could be sampling error. I agreed the percentage was premature. But even without numbers, it was visible that the people who logged in twice and vanished never got a quick win. Some of them may not have been the target audience at all. Instead of waiting, we started checking each new account to see whether it reached a first useful result, and planned a step-by-step guide inside the product to get there.

Stage changes the threshold too. A content platform with about two thirds of its registrations still active was losing around 30%, which is fine for an early product. I would worry if only about 10% were active. In that case the real question was how to make money from the existing audience.

The same goes for order of work. If almost nobody pays yet, month-two retention of paying users is tomorrow's problem. Fix conversion to paid first.

## What can a churn calculator not tell you?

A calculator only sees customers who were counted at the start. Most early losses happen before that point, between signup and the first useful action, and that is an activation problem.

!!! practice "From getmarket.fit practice"
    A B2B service for technical teams collected several hundred signups over a few months without ads, from conferences and launch platforms. Retention was well under 1%, and almost nobody paid. The founder blamed outside factors, such as the wrong decision maker in large companies, and planned more cold outreach. People were signing up on their own, so the traffic was on target. The leak sat between signup and the first action. The landing page promised results in minutes, but most users ran only the demo project and left, because creating a real project was harder. We decided not to add traffic until we had walked the path from signup to first value, broken the first project into small steps and talked to the people who left.

A few other things stay invisible in the churn rate:

- **Registration counted as activation.** In one learning app, the team called signups activation. We redefined it as a finished first lesson, then measured return on day one and day seven.
- **A pilot that runs too long.** Willingness to pay peaks right after the client sees value. In a two-week B2B pilot, value was clear by the second report, and the clients who cooled off were the ones whose pilot overlapped with holidays.
- **Who the product is really for.** In one product, two of eleven users were in it every day, even on Saturdays. They came because one task used to live in three systems. That pain, not the feature list, is what the positioning should describe.

[User onboarding best practices](/en/blog/user-onboarding-best-practices/) covers the activation side in detail.

## Why is my churn high: product problem or structural?

Sometimes churn is high because the job is done once, regardless of product quality. Check this before you rebuild features.

Some typical one-off cases I have seen:

- A service for cleaning up subscriptions: once the cleanup is done, the user has no reason to keep paying.
- An outdoor app where people subscribe for one trip and download the maps.
- A health checkup that people repeat once a year or less.

The fix is repeat touches: a weekly summary of upcoming charges, a quarterly reminder, a small follow-up checkup after a few months. Alternatively, accept the model and make sure the first purchase covers acquisition cost on its own. [CAC payback period](/en/blog/cac-payback-period/) shows how to check that.

Low-ticket B2B has its own structure. When a contractor installed the tool, the business owner may not even know it exists, so the account leaves when the contractor changes. Founders often explain churn with outside reasons like this. Sometimes they are right, and the data should still confirm it.

Apps also have a natural decay curve. In one self-help app, retention was roughly 30-40% on day one and 5-7% on day thirty. In a language app, the drop to about a third on day two was mostly about missing reminders, not lesson quality. Reminders are part of the product.

Finally, rank feature requests by their effect on churn and revenue rather than by how many people ask. Users know their problem better than the solution. And a segment that signs up but never has a reason to pay, such as freelancers with few bookings, will not be fixed by email sequences.

## What should you do after you calculate it?

Split the number by cohort and plan, then talk to the people behind it. An average hides who leaves and why.

1. **Segment.** Break churn down by signup month, plan and acquisition channel.
2. **Call churned customers.** Five honest conversations beat a survey with thirty options.
3. **Use in-product channels.** A ready-made support chat embedded in the product worked noticeably better than a separate contact form in one service I advised. A desktop utility with hundreds of installs had a built-in update channel that could carry short questions about why people installed it.
4. **Hold traffic.** If activation and retention are broken, more traffic only makes the leak bigger. That applies especially when revenue per user is measured in cents.

From here, continue with [monthly churn rate](/en/blog/monthly-churn-rate/), [good churn rate](/en/blog/good-churn-rate/), [customer retention rate](/en/blog/customer-retention-rate/) and [cohort analysis](/en/blog/cohort-analysis/).

The formula takes one cell, and the value is in what goes into that cell: a clean starting base, a written definition of lost, and enough customers for the percentage to mean something. Get those right first. Then use the number to decide where to look, and use conversations with customers to decide what to change.

# Customer Retention Rate: Formula, Meaning, CRR Example

> Customer retention rate (CRR) is the share of customers you had at the start of a period who are still paying at the end. Formula: ((E - N) / S) × 100, where E is customers at the end, N is new customers gained and S is customers at the start. CRR equals 100% minus churn rate.

## What is customer retention rate (CRR)?

Customer retention rate is the share of customers you had at the start of a period who are still customers at the end of it. If 100 accounts paid you on 1 March and 85 of them still pay on 31 March, your monthly CRR is 85%.

Retention is the mirror image of churn: CRR = 100% minus churn rate. So 85% retention means 15% churn. Attrition and turnover describe the same loss, different industries just use different words for it.

Count paying customers. Signups, installs and free trials belong to the funnel, and mixing them into CRR makes the number swing for reasons unrelated to the product. If you want to track free users, call it user retention and keep it on a separate line.

For an early startup, CRR answers one question: does the product keep the people who already chose it? Marketing can fill the top of the funnel for a while. Only the product keeps customers paying in month three.

## What is the customer retention rate formula?

CRR = ((E - N) / S) × 100, where S is the number of customers at the start of the period, E is the number at the end and N is the number of new customers acquired during the period. This is the version Salesforce describes in its guide, and most billing tools use the same logic.

### Two worked examples

| Case | S (start) | Lost | N (new) | E (end) | Calculation | CRR |
|---|---|---|---|---|---|---|
| Simple month | 100 | 15 | 0 | 85 | (85 - 0) / 100 | 85% |
| Quarter with growth | 107 | 8 | 21 | 120 | (120 - 21) / 107 | 92.5% |

The second example also comes from the Salesforce guide. You lost 8 of 107, which is 7.5% churn, and the formula correctly returns 92.5% retention.

### Why subtract new customers?

New customers did not exist at the start, so they cannot be retained. If you skip N in the second example you get 120 / 107, or 112%, a number that says nothing about the 8 customers who left. Growth hides losses, and subtracting N removes that effect.

Before the arithmetic, write down what counts as a customer. I once worked with a language app that treated registration as activation and celebrated total signups. Retention measured from that base mixed people who never opened a lesson with people who studied daily, so the team could not form any useful hypothesis until it redefined the starting point.

### Monthly or annual?

Pick one period and compare like with like: monthly CRR for monthly plans, annual for annual contracts. To estimate annual retention from a monthly rate, compound it. Multiplying by 12 gives nonsense.

| Monthly CRR | Monthly churn | Annual CRR (monthly^12) |
|---|---|---|
| 98% | 2% | about 78% |
| 95% | 5% | about 54% |
| 90% | 10% | about 28% |

Annual plans also distort monthly numbers. A customer on a yearly plan cannot leave in month five, so a base full of annual subscribers shows near-perfect monthly retention until the renewal month arrives. Report monthly and annual subscribers separately, and treat the renewal month as the real test.

### Spreadsheet version

Put start customers in B2, end customers in B3 and new customers in B4. Then:

- CRR: `=(B3-B4)/B2`, formatted as a percentage
- Churn: `=1-C2`, where C2 holds the CRR
- Annual estimate from monthly CRR: `=C2^12`

## What is a good customer retention rate?

For B2B SaaS, about 85% or higher puts you among the best; ChartMogul's retention report, based on more than 2,100 businesses, places best-in-class CRR at about 85 to 87% at any stage. Industry figures are only a starting point, and your own cohorts tell you more.

| Segment | CRR | Source |
|---|---|---|
| Best-in-class SaaS, any stage | about 85-87% | ChartMogul |
| SaaS at $3-8M ARR, typical | about 80% | ChartMogul |
| SaaS at $15-30M ARR, top quartile | about 84% | ChartMogul |
| B2B SMB | 85-90% | Chargebee, directional |
| B2B enterprise | 90-95% | Chargebee, directional |
| B2C subscription | 60-80% | Chargebee, directional |

Check which period each source uses before you compare. Chargebee itself notes that the best benchmark is your own history, and I agree: a rate that improves from one monthly cohort to the next matters more than hitting someone else's average. The [cohort analysis guide](/en/blog/cohort-analysis/) shows how to build that view.

### CRR, gross revenue retention and NRR

CRR counts customers. Gross revenue retention counts revenue kept from existing customers, excluding upsells. Net revenue retention adds expansion on top. A company can report NRR above 100% while losing a third of its logos, as long as a few large accounts grow. Watch all three, and when NRR looks great, check CRR before you relax.

### What early-stage numbers look like

Early products live far below SaaS benchmarks, and that is often fine. A mobile self-help app I advised saw roughly 30 to 40% of users return on day 1, about 17% on day 4 and 5 to 7% on day 30. Those curves are typical for consumer apps with organic traffic.

!!! practice "From getmarket.fit practice"
    A content platform for writers and readers, about six months old, had around 3,000 registrations. The founder was sure retention was the main problem and wanted to raise it for both sides. About 2,000 of those 3,000 were active, so the platform had lost roughly 30%, which is a healthy result for an early product. I would worry if only about 10% of registrations stayed active. We dropped the retention project and pointed product changes at monetizing the audience that was already there.

## Can you trust the rate when you only have 10-50 customers?

Not as a percentage. With 11 customers, one churn moves CRR by 9 points, so the number reflects luck more than product quality.

At this size, check each customer by hand. Did every new account reach a first useful result? People who log in twice and disappear did not get a quick win, and you can see that without any statistics.

!!! practice "From getmarket.fit practice"
    A B2B tool for small project teams had about 11 companies after two months, all on a free 30-day trial, with 2 or 3 already gone. The founder planned to wait until he had about 50 more before looking at churn, because a trend on 11 accounts could be noise. He was right about the statistics. But the companies that left had clearly never reached a result, and only 2 of the 11 were truly active. Those two used it every day, even on Saturdays, because it replaced three tools for one repeated task: tracking work in spreadsheets, invoicing and entering services in a large CRM. We kept the qualitative check for every new account, added a step-by-step guide to the first result and rebuilt the pitch around that one recurring scenario.

Indirect signals help, with a caveat. A founder of an HR tool with a dozen clients told me retention was good because nobody had left and one client had grown from 500 to 750 seats. That expansion is a real sign the product solves someone's pain. With a small sample and one year of sales, though, a single large account can outweigh everything else. I have seen many founders call retention good by default simply because nobody has cancelled yet.

## Is your retention rate lying to you?

Often, yes. The most common distortions come from counting the wrong customers or letting one effect hide another.

| Trap | What it looks like | What to count instead |
|---|---|---|
| Zombie subscriptions | About 100 cards attached, about 50 actually paying | Only subscriptions with a successful recent charge |
| Retention of registrations | Signups treated as customers | Retention from activation, such as a completed first lesson |
| Sub-1% retention | Retention looks like the problem | Activation: people never reached first value |
| Expansion hides churn | Revenue grows while logos leave | CRR and gross revenue retention next to NRR |
| A segment that never pays | Hundreds of signups, zero paid | Retention per segment, paying segments only |

Zombie subscriptions are worth a closer look. Many people sign up with virtual cards that have a zero balance, so the charge fails and the billing system retries for a couple of weeks before giving up. These users never cancelled, but they are not customers. If someone actually uses the product, they fix the card themselves.

When retention sits below 1% of signups, the leak is between registration and first action. One B2B tool collected around 600 registrations in five months without ads, and almost nobody paid. The traffic was clearly relevant, since people came on their own. More traffic would have poured into the same hole, so the right move was to study what happens after signup and talk to the people who left.

## Why is my retention low even when users like the product?

Usually because people like the idea and never get value in practice, or because the product solves a one-time task. Both look like a retention problem and start much earlier.

**No quick win.** An analytics product for online sellers had six or seven dashboards and as many reports. Users connected their data and stopped. For a non-analyst, looking at a dashboard is not a win, because they do not know what to look at. A developer tool promised results in a few minutes, yet most users ran only the demo project and left. Both needed a shorter path to a first result. The [onboarding checklist](/en/blog/user-onboarding-best-practices/) covers how to design that path.

**Sold to the manager, not used by the team.**

!!! practice "From getmarket.fit practice"
    An AI product for research teams sold three-month implementations to three mid-sized companies. Revenue jumped and the founder thought the segment was working. Managers liked the product, but only about half of them used it actively, and their teams barely started. When the time came, none of them signed the annual contract, worth several million in local currency. The founder blamed missing internal processes at the clients. In fact they had paid for implementation, and nothing in the deal tied payment to usage by the people doing the work. We looked at a training partner channel but returned to the previous segment.

**One-off products.** Some products have low retention by design. A subscription cleaner is done in a month. A trip app is needed until the maps are downloaded. A health check happens once a year, a website security audit once, and a service people use every ten years has no repeat purchase to speak of. Here CRR will stay low however good the product is.

**External excuses.** A founder of a low-priced B2B widget explained churn by clients closing their businesses or switching contractors. Partly true, but there was a structural cause underneath: the contractor bought the tool, so the business owner often did not know it was on the site. When the contractor changed, nobody remembered why they paid.

## How do you improve customer retention rate?

Fix activation and payment conversion first, then retention. Looking at month-2 retention when almost nobody pays tells you nothing.

1. **Get the order right.** A consumer AI bot founder wanted to track month-2 retention while paying users ran 20 to 30 tasks in one day and then vanished for a week. Until people convert to paid, retention is tomorrow's problem.
2. **Build return triggers into the product.** In a language app for migrants, 72% started the first lesson and 63% finished it, but only about 30% came back the next day. Lesson quality alone did not explain that drop. Reminders tied to the user's real situation, such as documents, school or moving, are part of the product.
3. **Design repeat touches for one-off products.** For a health check, ask for a referral in the first three days after results, when delight peaks, and remind people 6 to 12 months later that their data is outdated, with a discount on the next check. A website audit can do the same: a customer who returns once is worth about one and a half times more.
4. **Rank features by churn and money.** A website builder with about 4,500 users wanted to ship what customers asked for. A feature that 5 to 10% of the base wants can lift revenue by around 20% through retention and upsell, which is worth doing. It will not double the user base, and the number of requests is a poor proxy for impact.
5. **Open an in-product channel.** An embedded support chat worked noticeably better than a separate contact form in one service. A desktop tool with about 500 installs could ask users questions directly through the app, which also makes it easy to ask departing users why they leave.
6. **Balance supply and demand in marketplaces.** On a side-income marketplace with over 100 agents, only a few earned anything, and the rest burned out. Recruit providers no faster than you have orders for them.

## When does retention rate not matter yet?

When the economics already work on the first purchase. If one sale pays back acquisition, repeat purchases are a bonus.

A health service with yearly returns kept a margin of around 60% on its first check. Reminders and smaller follow-up tests were worth adding, but the business did not depend on them.

The opposite case: a digital goods marketplace with a 20% commission kept about a fifth of a small check per one-time buyer. That is too little to pay for ads, so the founders had to calculate customer economics before spending on acquisition, and look for segments with regular needs or higher-margin products. Likewise, growing an audience that brings in cents per user does not fix the economics; it scales the loss. If you are still unsure whether anyone needs the product enough to come back, start with [product-market fit](/en/blog/product-market-fit/).

The formula for customer retention rate takes a minute to learn. The harder part is counting the right customers, refusing to trust a percentage built on a dozen accounts, and fixing activation and payment before you try to move the number.

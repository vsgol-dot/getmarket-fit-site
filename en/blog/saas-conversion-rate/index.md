# SaaS Conversion Rate: Benchmarks by Funnel Stage

> There is no single SaaS conversion rate. The median free-to-paid rate is about 8% (ChartMogul, 2026). Good freemium conversion is 3-5%, a good no-card trial converts 4-6%, and a card-required trial converts 25-35%. Visitor to signup usually runs 2-5%. Measure each funnel step separately and fix the weakest one before you buy more traffic.

When a founder asks me whether their SaaS conversion rate is good, my first question is: which one? Signup to paid, trial to paid, demo to pilot and visitor to lead are different numbers with different benchmarks. Mixing them up is the most common reason I see teams fix the wrong thing.

Below are the benchmarks by funnel stage and pricing model, the numbers I see in early-stage B2B sales, and a way to find the step worth fixing first.

## What is a SaaS conversion rate, and which one do you mean?

A SaaS conversion rate is the share of people at one funnel step who reach the next step within a fixed window. There are several of them, and a benchmark helps only if it measures the same pair of steps as your number.

A typical chain looks like this:

- Visitor to signup, or visitor to lead in B2B.
- Signup to activated user, meaning the person completed the first meaningful action.
- Activated user or trial to paid.
- For sales-led products: lead to demo, demo to pilot, pilot to paid.
- Lead to customer, which compresses the whole sales path into one number.

### How do you calculate it?

Divide conversions by entrants, counted on the same cohort. If 500 people started a trial in March and 90 of them paid by the end of the window, trial-to-paid conversion is 90 / 500 = 18%. Payers who came from February trials do not belong in the March number.

The window matters as much as the formula. The ChartMogul and Kyle Poyar SaaS Conversion Report counts conversion within six months of signup. If you measure at day 14 and compare yourself with a six-month benchmark, you will look worse than you are. The [cohort analysis guide](/en/blog/cohort-analysis/) covers how to set this up.

### Why does the same term mean different things?

One report divides payers by all signups, another by qualified users, a third by visitors. A freemium product converting 4% of signups and a card-required trial converting 30% of trial starts can bring in a similar number of customers per thousand visitors. Before comparing, check the denominator.

Start with the step your business actually depends on. Self-serve products should watch signup, activation and trial to paid. A founder selling through demos should watch demo to pilot and pilot to paid, and set self-serve averages aside for now.

!!! practice "From getmarket.fit practice"
    A B2B SaaS founder selling to sales teams told me that prospects looked at the product, understood nothing and left. Deals closed only when he offered to do all the work himself, so he concluded that self-serve testing does not work in his market. The real gap was that no funnel existed after acquisition: he tracked only how many conversations he started. We laid out the path as outreach, demo, a one-week pilot and a proposal with an invoice, set ten demo conversations over two weeks as the first test, and began measuring demo to pilot and pilot to paid as separate numbers.

## What is the average SaaS conversion rate?

The median free-to-paid conversion in SaaS is about 8%, according to the ChartMogul and Kyle Poyar report, which surveyed 200 products in January 2026. The median hides a split distribution, so by itself it says little about your product.

The same report found that 20% of trial products convert under 2.5% and 23% convert above 25%. That is two groups with a thin middle, and the 8% sits between them. Userpilot, summarizing several sources, cites a ProductLed survey of 600+ companies with a 9% average free-to-paid rate. It also cites First Page Sage figures for organic trial to paid: 18.2% for opt-in trials without a card and 48.8% for opt-out trials that require one.

Most of the spread comes from the model. A card at signup filters out people who were never going to pay, so the percentage jumps. Compare against the range for your own model, and even better, against your own previous cohorts.

### What does early-stage reality look like?

In my practice I use a rough rule: on targeted traffic, a landing page converting around 10% to signup is fine, while signup to paid around 1% signals a problem worth investigating. These are orientation points for a young product, not industry benchmarks.

Raw volume can also mislead. One product I reviewed had about 1,500 visitors a day and gained one or two new payers a month. Against an 8% median that looks catastrophic, but most of those visitors were never buyers. The useful question was how many potential buyers arrived each day and what share of them paid.

## What is a good SaaS conversion rate by funnel stage and model?

A good free-to-paid rate is 3-5% for freemium, 4-6% for a trial without a card and 25-35% for a trial that requires a card, per ChartMogul. At the top of the funnel, 2-5% of visitors signing up is typical.

| Model | Good | Great | Paying customers per 1,000 visitors |
|---|---|---|---|
| Freemium | 3-5% | 8-12% | about 5 |
| Free trial, no card | 4-6% | 10-15% | about 3.6 |
| Free trial, card required | 25-35% | 50-60% | about 10.5 |
| AI or hybrid models | 6-8% | 15-20% | not reported |

Source: ChartMogul and Kyle Poyar SaaS Conversion Report, February 2026. The report also notes that 62% of trials last 14 days.

Look at the last column. Freemium has a lower percentage than a no-card trial yet produces more payers per thousand visitors, because more people sign up at the top. This is why I ask founders to compare paying customers per visitor, not just the last step.

| Funnel stage | Benchmark | Source |
|---|---|---|
| Visitor to signup | 2-5% for most SaaS | Eleken |
| Visitor to lead, B2B SaaS $10M-$100M ARR | about 1.4% | Powered by Search |
| Visitor to lead, enterprise | about 0.7% | Powered by Search |
| Lead to MQL, B2B SaaS | about 41% | Powered by Search |
| SaaS landing page, median | 3.8% (vs 6.6% across all industries) | Unbounce |
| Landing page traffic from email | 16.9% | Unbounce |
| Landing page traffic from Google search ads | 5.1% | Unbounce |
| Landing page traffic from display | 0.3% | Unbounce |

These sources use different definitions and samples, so treat the figures as ranges. The channel spread in the Unbounce data is a reminder that a landing page conversion number means little until you know where the traffic came from. More on that in the [landing page conversion rate guide](/en/blog/landing-page-conversion-rate/), and on free plans in the [freemium conversion rate guide](/en/blog/freemium-conversion-rate/).

## What are B2B SaaS conversion rate benchmarks when you sell with demos and pilots?

For a founder-led B2B funnel with a handful of customers, self-serve benchmarks do not apply. Measure each transition separately, demo to pilot and pilot to paid, and treat anything based on a few dozen events as a direction, not a verdict.

| Step | What I saw in one early-stage B2B funnel | Where to aim | What usually moves it |
|---|---|---|---|
| Demo to pilot | about 24% | higher, and check that demos pay off | messaging, removing barriers |
| Pilot to paid | about 29% | 50-60% | product, a quick win inside the pilot |
| Lead to customer | 4-5% on about 50 leads | too few events to judge | testing more channels |

!!! practice "From getmarket.fit practice"
    A B2B service for technical teams had about three paying customers and sold through a demo, a two-week pilot and then payment. The founder believed the product was proven and that prospects simply delayed because they lacked time and free specialists. We split the funnel into two transitions: a little under a quarter of demos became pilots, and around 29% of pilots became paid. The first transition is a marketing and messaging task, the second is a product task, so we worked on them separately: removing communication barriers before the demo and getting the user to a quick, visible win inside the pilot, with 50-60% pilot to paid as the target.

### Why can't you A/B test 15 demos?

Because the noise is larger than any effect you could detect. If two demo scripts produce 2 and 4 pilots out of 15 calls each, that difference can easily be chance. In one case a founder wanted to test a live demo where the product is connected during the call. I supported trying it, but as an option: many companies will not connect anything without an NDA, and out of 15 calls maybe two agree.

The same applies to channels. Another founder had tested acquisition on about 50 leads from one channel, with lead to customer at 4-5%, roughly two customers. That is not enough to call the channel good or bad. The next step was to list acquisition hypotheses and test several in turn.

### How should a pilot be designed?

Build the pilot around the moment the customer gets the result, and remove limits that stop them from reaching it. In a hiring automation case, the pilot gave five candidate conversations and three interviews to show the process. Customers did not pay, because for them the win was a shortlist of good candidates, not a working process. The team rebuilt the pilot so one vacancy could be closed in full within two weeks, and conversion to paid rose about 1.7 times.

## Why is your SaaS conversion rate low? Diagnose the step before you optimize

Low conversion is a symptom, and the cure depends on where the funnel breaks. Find the step with the biggest drop before changing anything, because a fix applied to the wrong step changes nothing.

| What you see | Where it breaks | What to work on |
|---|---|---|
| Visitors arrive, few sign up | Positioning, offer, audience | First screen, objections, who the page is for |
| Signups arrive, few take the first action | Activation | Onboarding, time to first result |
| Users are active, few pay | Value proof, pricing, free limits | Aha-moment, offer timing, plan limits |
| Demos happen, few pilots start | Demo messaging | Effort, risk, process change |
| Pilots run, few convert | Pilot design | Pilot built around the customer's result |

!!! practice "From getmarket.fit practice"
    A B2B tool for technical teams collected around 600 signups in five months with no ads, from conferences, communities and launch platforms. Almost nobody used the product and almost nobody paid. The founder pointed to external reasons, such as the wrong decision-maker in large companies, and planned cold outreach to bring in more people. The data said otherwise: people came on their own and signed up, so the audience was right and the leak sat between signup and first action. We agreed to stop adding traffic until activation was fixed and to start by looking at what happened after signup and talking to those who left.

### What if you have no data at all?

Then getting data is the first task. One founder feared that new positioning and ads would fail because of onboarding he already considered clumsy, but the product had no event analytics. Without numbers, a failed launch explains nothing. We started with events for what users do after signup, plus small test traffic, with the rule to pause ads and switch to onboarding if people skip the target action.

The same founder had run search ads for a couple of days and got signups for a dollar or two each. A cheap signup proves nothing until you know how many of those people can pay. If the ads attract frontline employees without a budget, a low cost per signup becomes a high cost per customer. The [onboarding best practices checklist](/en/blog/user-onboarding-best-practices/) is a good starting point once you know activation is the weak step.

## Is your ICP or offer the real reason conversion is low?

Often yes. When conversion is low at every step, the root cause is usually a blurred audience, a product sold to the user instead of the buyer, or an offer that triggers a fear nobody addressed.

I have seen this pattern many times in B2B. A founder builds a universal AI product for companies with distributed sites and sees universality as a strength. But he cannot describe the value in one sentence, so he suggests showing the product instead. Without one buyer and one pain, you cannot choose a channel, an ad, a price or a roadmap. We started with a positioning session and a before-and-after statement with a number: how much time or how many errors the customer saves.

### What if the user is not the buyer?

Then package the value for the person who holds the budget. A frontline worker rarely asks a manager to buy a tool, and a bottom-up path is the least controllable channel. Sell control and savings to the manager, and keep one landing page for that one role, because a page for a line employee and a page for a director look completely different.

The same applies to two audiences. A B2B SaaS for sales documents had heads of sales who grasped the value quickly and marketers who engaged slowly and were hard to find in large companies. We chose sales teams and framed the value in their language: hitting the sales plan, more time for selling, higher deal conversion. The [value proposition canvas](/en/blog/value-proposition-canvas/) helps with this kind of framing.

!!! practice "From getmarket.fit practice"
    A founder of a hiring platform for employers sold through personal messages and got roughly one demo per many people contacted. She explained it by the market: HR specialists feared the product would replace them and kept saying they handled everything manually. Integration took about a day, so implementation was not the barrier, which pointed to the offer and the angle. We reframed the product so it served the HR team's own KPIs and fit their familiar process, and added a test of a different entry point through the technical side of the company.

### What else looks like a conversion problem?

Two cases come up regularly. First, a dependency on the customer's side: a tool that converts website traffic gets switched off when the client has almost no traffic, and price objections are nearly absent. The fix is to target customers who already have traffic or to check readiness before the sale.

Second, traffic without a known buyer. A niche travel services marketplace got 80-120 search visitors a day and made two sales in several months. The founders read the sales as proof of demand, but they did not know who bought or why, and at that conversion paid traffic would have cost far more than the margin. We stepped back to a narrow segment and the unit math before adding more traffic. The [product-market fit guide](/en/blog/product-market-fit/) goes deeper on this stage.

## How do free plans and trial length affect SaaS conversion?

A free plan that covers the whole job converts close to nobody, and a trial that runs past the moment of value lets the urge to pay cool off. Limit free plans by actions that prove the product works, and end the trial right after the value is visible.

I have seen founders treat a free tier as bait that will convert eventually. One B2B product offered up to 10 users and about 100 GB of storage, which by the founder's own estimate a small team would fill in six to twelve months. That means revenue arrives in half a year at best. A better limit is the number of actions needed to check that the product works, so the free user sees value but cannot run a real workflow on it.

Another B2B SaaS had a lifetime free plan and a 14-day trial, and customers happily stayed free with light usage. The product had real token costs, and even at a best case of around 10% free-to-paid the math might not work. We discussed limits like 50 messages or 10-15 sessions a day, then adjusting them after a couple of months of data.

!!! practice "From getmarket.fit practice"
    A free web tool for small teams and individuals got about 1,500 unique visitors a day from search, had around 50 paying users and added one or two a month. The founder took returning users as proof the product worked and saw cloud storage and collaboration as the paid part. The free version covered almost every scenario: users could download a file and upload it again to keep editing, or keep a browser tab open. By my rough estimate, dozens of potential payers arrived each day and only a handful paid per month. The plan was to set up analytics first, then remove re-upload and editing from the free tier and guide likely payers through onboarding to the paid scenario.

### Card or no card, and how long?

The gap between 4-6% for no-card trials and 25-35% for card-required trials in the ChartMogul data mostly reflects who enters the trial. The card filters intent at signup. Per thousand visitors, ChartMogul counts about 10.5 payers for card trials against 3.6 for no-card trials, so the difference is real but smaller than the percentages suggest.

On length, the desire to pay peaks when the customer sees value and then fades. In a two-week B2B pilot, value was visible by the second report, and the prospects who went cold were the ones whose pilot overlapped with holidays. We decided to test a shorter pilot with the offer made right after the value moment. The opposite also happens: in a hiring case the trial was too short to see a shortlist of candidates, and lengthening it raised demo to purchase. Paywall timing is covered in the [paywall conversion rate guide](/en/blog/paywall-conversion-rate/).

## How do you do SaaS conversion rate optimization that actually moves the number?

Change what the buyer hears and sees at the weak step, test risky changes on part of the traffic, and stop optimizing once the unit economics work. These are the changes I have seen move conversion in practice.

**Talk about effort, not architecture.** One B2B founder built demos around how the product works inside. The buyer cared about whether the team would be burdened. The new demo said connection takes about 5 minutes and the client spends about 2 hours a week.

**Find the aha-moment among buyers and amplify it.** For a product that sends regular reports, I suggested asking paying customers what convinced them. The second report should differ from the first, for example by showing the money lost since the last report, because losses feel sharper than potential savings. The numbers must be honest.

**Answer objections in the main text.** On one landing page, the questions that mattered were why it costs several times more than alternatives and how it compares to a lab. Only about 5% of visitors read the FAQ, so these answers belong in the body of the page.

**Split checkout into steps.** Contact details first, then personal data, then payment. People who hesitate at the price have already left their contacts, so you can follow up.

**Show a soft offer to people leaving without paying.** A consumer AI service let users get a free result and showed a paywall only when they continued. Tens of percent downloaded and left. An intermediate screen with similar results, a discount or a promo code avoids a hard paywall, and earlier paywall tweaks there had moved payment conversion by about one percentage point.

**Test price on a share of traffic.** In the same service, around 90% of payers chose one package. Conversion does not fall linearly with price, and I remember a case where price tripled with no drop. But a small dip on large traffic costs real money, so test on part of the traffic.

### When should you stop optimizing?

When the funnel works and the economics hold. A consumer AI service had about 80% activation and about 25% failed payments, which is normal for abandoned checkouts. The founder kept looking for things to polish. I recommended moving effort to new acquisition channels and watching conversion metrics so any later drop is caught early.

## When is conversion not the problem: the economics behind the number

Conversion matters only through cost per paying customer and payback. A low conversion rate can be perfectly profitable, and a high one can still lose money if acquisition is expensive or customers leave early.

A consumer health service feared that search ads would never pay off against large clinics. Clicks turned out to cost well under a dollar, and with a landing page converting about 1%, cost per customer came to tens of dollars, roughly a sixth of the average order. That works, and 1% became something to improve later.

In a consumer AI service, organic traffic converted at 2-4% against 5-7% for ads, and the founder treated that as a problem. Free traffic costs almost nothing, so any share of it that pays adds profit. The right metric was cost per payer across the whole marketing mix, including salaries of people running channels. Some channels can run at break-even if others carry them.

### What if the conversion looks fine but the math does not?

Check the lifetime assumption. A founder selling an AI tool to small businesses called every lead himself, and full acquisition cost, with a manager and an analyst included, came to about five to six months of subscription. A one-time setup fee plus six months of payments brought revenue to roughly twice the acquisition cost, but he planned on a year or more. Small business customers churn fast, so we recalculated on a conservative six-month lifetime and looked at automating onboarding to lower acquisition cost.

Use the [CAC payback period guide](/en/blog/cac-payback-period/) and the [unit economics calculator](/en/blog/unit-economics-calculator/) to run this math, and check [churn benchmarks](/en/blog/good-churn-rate/) before you assume a long lifetime.

Benchmarks tell you whether a number is unusual. They do not tell you what to fix. Name the conversion you mean, measure it on a cohort, find the step with the biggest drop, and judge every change by what one paying customer costs you and how fast that cost comes back.

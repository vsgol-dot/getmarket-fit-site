# Landing Page Conversion Rate: Formula and Benchmarks

> Landing page conversion rate is conversions divided by unique visitors, times 100. Unbounce puts the median across about 41,000 pages at 6.6% and the SaaS median at 3.8%. Use benchmarks only as a sanity check. A free signup page at 10% and a paid page at 1% can both be healthy if the cost per paying customer works.

## What is landing page conversion rate and how do you calculate it?

Landing page conversion rate is the share of unique visitors who complete the target action: conversions divided by visitors, times 100. Unbounce uses a simple example: 50 signups from 1,000 visitors is 5%.

The formula is easy. The hard part is deciding what counts as a conversion. A signup, a demo request and a purchase are different events. The same page can show 10% if you count email signups and 1% if you count payments. I have seen founders compare their purchase rate to someone else's signup rate and panic for nothing.

Write down three things before you calculate:

- **The event.** One action, named the same way every week: signup, demo booked, order paid.
- **The visitor count.** Unique visitors to that page, excluding your team and bots where possible.
- **The source.** Paid search, organic, social and outreach each get their own row. Mixing them hides the real picture.

GA4 or any web analytics will give you visitors and events. For early products, a spreadsheet and simple logs in your database are enough. You need a number you trust more than you need a dashboard.

## What is a good landing page conversion rate in 2026?

The most cited benchmark is Unbounce: a median of 6.6% across about 41,000 landing pages in Q4 2024, built on roughly 464 million visitors and 57 million conversions. Unbounce generally calls 10% or more a good result.

Unbounce uses the median, not the mean. A handful of pages at 40% would pull an average up and tell you little about a typical page. The median is the honest middle.

Other studies give very different averages:

| Source | Reported average | What it tells you |
|---|---|---|
| Wordstream (cited by Leadpages) | 2.35% | Broad ad-driven pages |
| Unbounce, Q4 2024 | 6.6% median | Pages built on Unbounce |
| GetResponse | 7.12% | Pages built on GetResponse |
| Growth Marketing Pro (cited by Leadpages) | 9.7% | Different sample and definitions |
| Leadpages, own data | 5% to 15% common range | Pages built on Leadpages |
| Databox (cited by Leadpages) | 26% | Self-reported, mixed goals |

The spread from 2.35% to 26% does not mean someone is wrong. Each study counts different events, on different pages, from users of different tools. A vendor benchmark is the median of that vendor's customers, and those customers are already somewhat skilled at building landing pages.

My rule of thumb for early-stage products: around 10% is fine for a free signup page, and around 1% can be perfectly healthy for a purchase page of an expensive service. Treat any benchmark as a sanity check. Your target comes from your economics.

## What are landing page conversion rates by industry?

Industry rates vary roughly from 2% to over 20%, and most of the gap comes from what the page asks for and how much it costs. Here are the figures I trust enough to cite.

| Industry or page type | Conversion rate | Source |
|---|---|---|
| All industries | 6.6% (median) | Unbounce, Q4 2024 |
| SaaS | 3.8% (median) | Unbounce |
| Financial services | 8.3% | Unbounce |
| Restaurants | 9.8% | MarketingProfs, 2021 chart (dated) |
| Agencies | 2.4% | MarketingProfs, 2021 chart (dated) |
| Webinars | 22.84% | GetResponse |
| Ecommerce, items $150 or less | about 3% to 5% | Shopify |
| Ecommerce, items $150 to $999 | about 2% to 3% | Shopify |

The 2021 figures are useful as an illustration of spread. Do not use them as a current target.

Four things drive the differences:

- **Price.** Shopify's ranges show it directly: the more expensive the item, the lower the rate.
- **Goal.** A free webinar registration asks for little. A SaaS trial asks for time and data. A demo asks for a meeting.
- **B2B versus B2C.** A B2B visitor often cannot decide alone, so the page converts lower even when it does its job.
- **Page mix.** Categories with many giveaway or contest pages show inflated averages because the offer is free.

## Why does the same page convert so differently by traffic source?

Because visitors arrive with different intent. Someone who clicked an ad for a specific need is closer to buying than someone who found a blog post through a broad search.

In a consumer AI service at the growth stage I worked with, paid traffic converted to payment at about 5% to 7% and organic at about 2% to 4%. The founder saw the organic number as a problem. I did not. Free traffic costs almost nothing, so any share of payers from it is profit. The metric for that channel is the cost of a paying customer across the whole marketing mix. Some channels can run at break-even if others carry them. Just remember to add the salaries of the people running each channel to its costs.

Low organic conversion becomes a real problem in one case: when it is your only signal of demand and you plan to scale with paid traffic.

!!! practice "From getmarket.fit practice"
    A small team built a niche marketplace for local travel services. Content and SEO brought around a hundred unique visitors a day, and over several months they made two sales. The founders read this as proof of demand: the domain was growing and conversion would come with time. My diagnosis was different. Two sales show that someone will buy, but the traffic was random and the team did not know who the buyer was or why they came. At a couple of sales per several thousand visits, paid ads would have produced a cost per customer far above the margin. We stopped working on traffic volume, picked one narrow segment, asked every buyer on sales calls where else they had looked and what budget they had, and only then planned a landing page for that segment.

The same caution applies to cheap early tests. Another founder ran search ads before the product was ready and got a few signups a day for very little money. That proves people click and fill in a form. It says nothing about whether they have the budget or the authority to pay, so check signup quality before you celebrate the price.

## How do you turn a landing rate into cost per customer?

Multiply the funnel back into money: cost per customer equals cost per click divided by landing rate, divided by the rate from signup to payment. If that number fits inside what a customer pays you, the landing rate is good enough for now.

The chain has four links:

1. Cost per click.
2. Landing conversion rate.
3. Conversion from lead or signup to payment.
4. Price or first-year revenue per customer.

!!! practice "From getmarket.fit practice"
    The founder of a consumer health service with a high ticket was afraid to buy search ads. He expected to compete with clinics that have huge budgets. We asked a paid search specialist to check real click prices, and they came out in the tens of rubles. For the clinics this was an entry service, so they were not fighting for it with their full budget. At a landing conversion of about 1%, one customer costs about 100 clicks, which came to a few thousand rubles. That fit comfortably inside the price of the service. So a 1% page, far below any benchmark, was good enough to launch. We started with paid search as the fastest test and planned to improve the page using session recordings.

The budget logic matters too. A few thousand rubles bought about 100 clicks, which at 1% is one customer and tells you nothing. A test budget roughly ten times larger gives about a thousand clicks and around ten customers. That is still small, but enough to see whether there is any response.

## Is the landing page the problem, or is it something else in the funnel?

Split the funnel into steps and look at each one separately. The landing page is the problem only when visitors do not convert on it. If they sign up and then stall, the issue sits further down.

| What you see | Where it breaks | What to work on |
|---|---|---|
| Few signups from relevant traffic | Landing page or offer | Message, audience, objections |
| Many signups, almost nobody acts | Activation | Onboarding and first experience |
| People act, but do not pay | Value or pricing | Proof of value, offer timing |
| Demos happen, pilots fail | Product inside the pilot | Fast first win |

One B2B SaaS team got about 600 signups in five months with no ads, from conferences, channels and launch sites. Retention was well under 1% and almost nobody paid. The founder wanted to add cold outreach. People were registering on their own, which means the traffic was relevant and the landing page was doing its job. The leak was between signup and first action, so more traffic would only pour into the same hole. This is where [user onboarding](/en/blog/user-onboarding-best-practices/) work pays off.

Another B2B service ran demo, then a two-week pilot, then payment. Demo to pilot was about 24%, pilot to paid about 29%. These are two different problems. The first is solved by communication before and during the demo. The second is solved by the product: getting the user to a clear, quick win inside the pilot. A target of 50% to 60% from pilot to paid was realistic for them.

So install event analytics before you redesign anything. Track visit, first key action, contact left, payment, return. Without these numbers, a statement like the launch did not work explains nothing. For free products, compare your later steps with [freemium conversion benchmarks](/en/blog/freemium-conversion-rate/).

## What should you change first on a low-converting landing page?

Start with who the page is for and what they get, then answer their objections in the main text. Button colors and layout tests come much later.

### Write for one buyer

In B2B, the user and the buyer are often different people. An employee will rarely ask a manager to buy a tool for them. The manager holds the budget and cares about savings and control. A page for an employee and a page for a director look completely different, so pick one and stay with it. When outreach or a page gets almost no response, I first suspect the offer and the angle. In one HR tech case, the people receiving messages feared the product would replace them. That barrier had to be removed in the wording before any page tweak could help.

### Rewrite the first screen around the result

The first screen should say what the visitor gets, in their words. Process and technology come later, if at all. One technical B2B service sold on how it works inside, while the buyer only wanted to know whether it would load the team. The answer was strong: setup in minutes and a couple of hours of work a week. That belonged on the first screen. The [value proposition canvas](/en/blog/value-proposition-canvas/) helps find these words.

### Answer objections in the body text

!!! practice "From getmarket.fit practice"
    A consumer health service had a clean landing page with a ticket several times higher than lab tests from competitors. The founder put fear of hospitals and queues in the pain block. The audience, though, had been using private labs for years and never went to public clinics, so the pain was unverified. The real objections were why it costs so much and why it is better than a lab, and the answers sat in the FAQ, which only around 5% of visitors read. We moved those answers into the main text, rewrote the first screen around the question people actually have, whether they are okay, and showed that the result is a full picture with optimal ranges by sex and age. We also removed the founder story: he is not a doctor, and it could lower trust. Cases where visitors could see themselves replaced it.

### Collect contacts before payment

If your form asks for email and then immediately for payment, people who hesitate on price leave with nothing recorded. A multi-step form works better: contacts, personal details, options, then payment last. Save data at every step so you can follow up.

### Give leavers a soft offer

In a consumer AI product, a large share of users got a free result and left without seeing any offer. A hard paywall was not the answer. A soft screen with more similar results, a discount or a promo code gives those visitors a reason to stay. Small paywall changes there moved paid conversion by about a percentage point.

## How do you test changes when you have little traffic?

With a few hundred visits or a dozen calls, A/B tests will not reach significance. Make one change at a time, watch session recordings and talk to people.

One founder wanted to A/B test two demo scripts across about 15 calls. At that volume, two or three outcomes decide the result by chance. We kept the new script as an option and judged it by what we heard on calls.

On a few hundred visits, use these instead of statistics:

- **Session recordings.** Where people stop scrolling, what they click, where they leave the form.
- **Short calls.** Ask recent signups and leavers what they expected. A [customer development interview](/en/blog/customer-development-interview/) script works well here.
- **One change per period.** Otherwise you will not know what moved the number.

When you do have volume, test risky changes on a share of traffic. Price is the classic case: conversion does not respond to price linearly, and I have seen a price tripled with no drop in conversion. On large traffic, though, a small drop costs real money, so limit pricing and paywall tests to part of the audience.

Timing matters as much as copy. Willingness to pay peaks the moment someone sees value and cools after that. If value is visible on day three, a two-week trial gives people time to forget. Make the offer at that moment.

Your landing page conversion rate is a single step in a chain that ends with a paying customer. Measure it by source, compare it to benchmarks once, then judge it by cost per customer and by what happens after signup. Most of the time, the fix that moves money sits in who the page is for and what it promises, and that is also the first evidence of [product market fit](/en/blog/product-market-fit/).

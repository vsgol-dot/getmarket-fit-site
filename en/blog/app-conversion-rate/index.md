# App Conversion Rate: Formula, Benchmarks by Funnel Stage

> App conversion rate is the share of users who move from one funnel step to the next: store page to install, install to trial, trial to paid, or install to paid. Typical mobile benchmarks are about 25% for store page to install, 5-9% for install to trial, 35-40% for trial to paid and about 2% for install to paid.

## What is app conversion rate (and why it is not one number)?

App conversion rate is the share of users who move from one funnel step to the next. In mobile apps, people use the same phrase for at least four different steps, so decide which one you mean before comparing it with anything.

When a founder tells me their app converts at 3%, my first question is: 3% of what? It can be store visitors who installed, installs that started a trial, trials that paid, or installs that paid within a month. These numbers differ by an order of magnitude, and mixing them up leads to the wrong fix.

| Rate | What it shows | Formula | Window used in benchmarks |
|---|---|---|---|
| Store conversion (page to install) | How well the store page persuades | installs / unique product page views x 100 | Store reporting period |
| Install to activation | Whether people reach the first useful result | activated users / installs x 100 | Usually first session or first days |
| Install to trial | Whether onboarding and the paywall start a trial | trial starts / installs x 100 | D30 in RevenueCat |
| Trial to paid | Whether the trial proved the value | first payments / trials that ended x 100 | End of trial |
| Install to paid | The whole in-app funnel at once | paying users / installs x 100 | D35 in RevenueCat |

The time window matters as much as the definition. RevenueCat counts download to trial within 30 days and download to paid within 35 days. If you count payers over 90 days, you will look better than the benchmark for reasons that have nothing to do with your product.

Activation rarely appears in public reports, yet it is the step I most often find broken in early products. Track it even if no benchmark exists for it.

## What is the app conversion rate formula?

Conversion rate = users who did the target action / users who entered the step x 100. Install-to-paid is the product of the step conversions in between.

Here is a simple chain with numbers close to the benchmarks below:

| Step | Users | Step conversion |
|---|---|---|
| Store page views | 1,000 | |
| Installs | 250 | 25% |
| Trial starts | 15 | 6% |
| Paid after trial | 6 | about 38% |

Install to paid here is 6 / 250 = 2.4%, which equals 6% x 38% within rounding. Store view to paid is about 0.6%. Seen this way, a weak final number can come from any step, and the formula tells you where to look.

Count every step for one cohort of users who installed in the same period. If you divide this month's payers by this month's installs, you mix in trials started last month and the number drifts with your ad spend. The [cohort analysis guide](/en/blog/cohort-analysis/) shows how to set this up.

You do not need an analytics platform to start. For an early product, simple event logs in your database work: visit, first open, first result, email left, payment, return.

## What is a good app store conversion rate?

Apple defines store conversion as downloads divided by unique product page views. AppTweak data for the US in H1 2024, cited by Adapty, puts the average at about 25% on the App Store and 27.3% on Google Play.

Do not confuse this with install rate, which runs from search or browse impression to install. The same source gives a US average of 3.8% for that. Adapty also describes typical funnel ranges of 6-12% from impression to page view and 25-27% from page view to install.

Category spread in the same AppTweak H1 2024 data, as reported by Adapty:

| Category (US, App Store) | Page view to install |
|---|---|
| Business | 66.7% |
| Finance | 32.8% |
| Social | 13.1% |
| Navigation | 115% |
| Average, App Store | 25% |
| Average, Google Play | 27.3% |

### Why do store benchmarks disagree so much?

Navigation at 115% tells you the metric counts more than first-time visitors who installed: re-downloads and installs that skip the product page inflate it. A 2025 AppTweak category report is cited at an average of 8.56% for the US App Store and 16.15% for Google Play. I have not seen that report in full, so check its method before relying on it. A drop from 25% to under 10% usually reflects changes in definitions, re-download handling, pre-orders and traffic mix more than a collapse in user behavior.

The practical rule: compare only with the same category, store and country, and track your own trend over time. Your own month-over-month change is a better signal than any industry average.

## What is a good install to trial conversion rate?

RevenueCat's State of Subscription Apps 2026, based on 2025 data, puts typical download-to-trial conversion within 30 days at 5-6%. Airbridge reports a median of 6.2%, with the top 10% of apps at 20.3% or higher.

| Segment (RevenueCat, D30) | Download to trial |
|---|---|
| Business | 9.1% |
| Health & Fitness | 6.9% |
| Gaming | 4.4% |
| North America | 7.1% |
| Western Europe | 5.0% |

If you are well below your category, the problem sits in the first session: onboarding, the moment you show the paywall, and anything that blocks the user before they see value. Airbridge gives the same advice: fix Day 0 onboarding and the paywall before buying more installs.

The most expensive barrier I see is asking for access too early: contacts, inbox, chats, health data. Every permission before the first result costs you users. The [onboarding checklist](/en/blog/user-onboarding-best-practices/) covers how to order these steps.

!!! practice "From getmarket.fit practice"
    An AI service for sales teams built its acquisition funnel around a free analysis that required the client to grant access to their customer chats. Results came in well below expectations, and the founder explained it as a simple lack of trust, since the technical setup took only a minute. I agreed that access to private data is a strong barrier: in another product I worked with, the step to connect email and a messenger cut off around 70% of users. We tested a funnel without access at the entry: the client leaves a request on a landing page with a lead magnet, a manager runs the analysis and sends the result, and access comes later.

## What is a good trial to paid conversion rate?

Airbridge reports a median trial-to-paid conversion of 34.8%, with the top quarter of apps at 51.5% or higher. RevenueCat shows large differences by category and by trial length.

| Segment (RevenueCat) | Trial to paid |
|---|---|
| Travel | 43.5% |
| Health & Fitness | 37.7% |
| Gaming | 25.0% |
| Photo & Video | 22.2% |
| Trials of 4 days or less | 25.5% |
| Trials of 5-9 days | 37.4% |
| Trials of 17-32 days | 42.5% |

Longer trials convert better in this data, but the bigger jump is from very short trials to about a week. My reading: a trial that ends before the user sees the result converts poorly, and anything beyond that point adds less.

Willingness to pay peaks at the moment the user sees value, then cools. Other tasks pile up and the decision gets postponed. So set the trial length to the time it takes to reach the result, and make the offer right after it.

!!! practice "From getmarket.fit practice"
    A B2B service for mid-sized companies sold through a demo, a two-week pilot and then payment. The founder believed value was proven and clients were just short on time. When we split the funnel, roughly a quarter of demos became pilots and a bit under a third of pilots became paying clients. The first step was a messaging problem, the second a product problem. Clients saw the value by the second report, yet the pilot kept running, and the deals that went cold were exactly those whose pilot overlapped with holidays. We set a target of converting more than half of pilots and tested a shorter pilot with the offer made as soon as the value was visible.

The opposite mistake happens too. In a hiring automation product, the pilot showed the process itself and was capped at a handful of conversations and interviews. Clients liked the process but did not pay, because their win was a shortlist of suitable candidates, which the limits never let them reach. The team removed the caps and let each pilot close one vacancy within two weeks. Pilot-to-paid conversion nearly doubled.

## What is a good install to paid conversion rate?

RevenueCat puts the global median download-to-paid conversion within 35 days at 2.0%. Airbridge reports 1.9% at day 35, with the top 10% of apps at 8.5% or higher.

| Segment (RevenueCat, D35) | Download to paid |
|---|---|
| Global median | 2.0% |
| Health & Fitness | 2.9% |
| North America | 2.8% |
| Gaming | 1.0% |
| Hard paywall apps, median | 10.7% |
| Freemium apps, median | 2.1% |

### Hard paywall or freemium?

Hard paywall apps convert installs to paid about five times better at the median, according to RevenueCat, with a wider spread between apps. Freemium apps have other things going for them: a larger active base, word of mouth, later upgrades, ad revenue. Neither model wins by default.

What hurts freemium is a free tier that covers the whole job. If the main value lives in one feature and that feature is free, paid conversion will stay low no matter how good the paywall looks. The [freemium conversion guide](/en/blog/freemium-conversion-rate/) and the [paywall conversion guide](/en/blog/paywall-conversion-rate/) go deeper on both models.

!!! practice "From getmarket.fit practice"
    A free web tool for small teams drew well over a thousand visitors a day from search but had only a few dozen paying users, adding one or two a month. The founder saw returning users and assumed the product worked, with cloud storage and collaboration as the paid part. In reality the free version covered almost every scenario: users could download their work and upload it again to keep editing, or simply keep the tab open. We removed re-upload and editing from the free tier, described the scenario people pay for, guided likely payers there through onboarding, and set up analytics before rebuilding the flow.

In B2B, the ceiling is often lower than founders expect. In one product with a lifetime free plan and real costs per user from AI tokens, about 10% of free users converting to paid was the best case, and that could still fail to cover costs. As a rule of thumb from my practice, sign-up to paid around 1% is weak and needs a diagnosis before you scale.

## Where in the funnel is your app losing users?

Look at where the drop is steepest relative to your category, then work on that stage only. Each stage has its own cause and its own fix.

| What you see | Broken stage | What to work on |
|---|---|---|
| Few installs or sign-ups from visits | Store page or landing | Positioning, first screen, objections |
| Installs or sign-ups, but no first action | Activation | Onboarding, permissions, time to first result |
| Active users, few trials or payments | Value and paywall | Show the result before the paywall, offer timing |
| Trials end without payment | Trial experience | Trial length, the win inside the trial |
| Payers leave after the first period | Retention | See [mobile app retention benchmarks](/en/blog/mobile-app-retention-rate/) |

For landing pages, the [landing page conversion guide](/en/blog/landing-page-conversion-rate/) has benchmarks. In my experience around 10% is a normal landing conversion for an early product.

!!! practice "From getmarket.fit practice"
    A B2B tool for technical teams collected several hundred sign-ups over about five months from conferences, community channels and launch platforms, without paid ads. Retention was well below 1%, and paying users could be counted on one hand. The founder blamed outside factors, such as the wrong person signing up at large companies, and planned cold outreach for more leads. The numbers pointed elsewhere: people came on their own and registered, so traffic was on target and the leak sat between sign-up and first action. We dropped the plan for more traffic, examined what happens after registration and set up calls with users who left.

Two related traps. A cheap sign-up price says nothing on its own: in one test, sign-ups came at about the price of a coffee, but nobody knew whether these people had budget or authority to buy. The opposite case also exists. One consumer AI service had about 80% activation and about 25% failed payments, which is normal for an abandoned cart, and its unit economics worked. There, more funnel polishing would have been wasted effort, and the right move was new acquisition channels with conversion tracked to catch a drop.

## How do you improve app conversion rate?

Improve the stage your diagnosis points to and leave the rest alone. Below are the changes I see working most often, grouped by stage.

### Store page and landing

Match the first screen to the ad or search query that brought the user. Answer the real objections in the main text: why this costs more, how it differs from the obvious alternative. In one consumer health service I reviewed, the FAQ was read by around 5% of visitors, so objections parked there were invisible to almost everyone. For apps, this applies to screenshots and the first lines of the description.

### Onboarding

Cut onboarding down to what personalizes the result and gets the user to a first win. Show the result before the paywall, so the paywall offers more of something the user already values. Move permission requests to the moment they are needed.

### Paywall and checkout

A soft approach works when every user who leaves still sees some offer. One consumer AI service let people get a result for free and showed the paywall only when they tried to continue, so a large share downloaded and left without ever seeing an offer. We added an intermediate screen with more results, a discount or a promo code. In that product, even small paywall changes moved paid conversion by about one percentage point.

Test price on a share of traffic. The link between price and conversion is not linear: I have seen a price tripled with no drop in conversion. On large traffic, a small drop costs a lot of money, so limit paywall tests to part of the audience.

For web checkout, split the form into steps with payment last. People who hesitate at the price will already have left their contact details, so you can follow up.

### Segment the path

Small teams can buy self-serve. Large companies usually need a demo, a pilot and a person guiding them. One trial flow for both will convert neither well. The [SaaS conversion guide](/en/blog/saas-conversion-rate/) covers B2B funnel stages in more detail.

## When are benchmarks useless, and what do you track instead?

Benchmarks stop being useful when your sample is tiny or when a low conversion rate still produces cheap paying users. In those cases, track cost per paying user and payback.

With 15 demos, an A/B test proves nothing; treat changes as qualitative learning. With about 100 ad clicks, you only learn whether there is any response at all. Move on to rates only when each step has enough users to make the percentage stable.

!!! practice "From getmarket.fit practice"
    A consumer AI service with steady revenue converted organic visitors to paid at roughly half the rate of paid ads, low single digits versus mid single digits. The founder saw this as a problem caused by pages built around popular queries that drew untargeted visitors. I suggested looking at it differently: free traffic costs almost nothing, so any payment from it is profit. We switched the main metric from conversion rate to cost per paying user across the whole channel mix, with an allowed level of a few dollars, and added the salaries of the people running each channel to marketing costs.

When you calculate payback, use a conservative customer lifetime of about six months. Small business clients churn fast, and a model built on a year or more can stay negative for the whole growth period. The [unit economics calculator](/en/blog/unit-economics-calculator/) and the [CAC payback guide](/en/blog/cac-payback-period/) show how to run the numbers.

Narrow the segment before you optimize rates. If you cannot state the value in one sentence for one buyer, no conversion tactic will compensate. And a few sales do not prove a business: in one niche marketplace, two purchases over several months from a steady stream of search visitors showed that someone would buy, while the same conversion on paid ads would have produced a customer cost far above the margin.

App conversion rate is useful once you know which step you are measuring, over what window and for which cohort. Find the stage that falls furthest below your category, fix that one, and judge the result by what a paying user costs you.

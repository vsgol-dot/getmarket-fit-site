# How to Determine Product Market Fit: 5 Tests That Work

> To determine product market fit, match the test to your stage: problem interviews before revenue, cohort retention with first users, willingness to pay and the 40% very disappointed survey at first revenue, and spend-to-revenue scaling at growth. You have fit when one defined segment pays, stays, and more marketing spend brings proportionally more revenue.

Almost every founder I work with asks the same question once the product is live: do we have product market fit yet? The honest answer depends on your stage. A survey that is useful with a few hundred active users gives pure noise with twelve, and interviews that are right at zero customers will not tell you whether paid acquisition scales.

This guide gives you five tests, tells you which one to run when, shows the formulas and covers the false signals that fool founders most often. For the broader concept and its history, see the [product market fit overview](/en/blog/product-market-fit/).

## What does product market fit actually mean, and how do you know you don't have it yet?

Product market fit means a clearly defined segment has a painful problem, pays you to solve it, keeps using the product and brings others. If any of those four parts is missing, you have a promising product without fit yet.

The working definition I give founders is more practical: you have product market fit when putting more money into marketing scales revenue roughly in proportion. If doubling spend brings a trickle of extra customers at a much higher price each, the market is not pulling the product yet, and more budget only scales losses.

### Test 1: can you describe the buyer and the pain in one sentence?

Before measuring anything, write down who buys and what pain they pay to remove. For example: operations managers at companies with a few dozen field staff who lose hours every week chasing reports. If you cannot write that sentence, stop measuring and fix this first, because every metric below depends on knowing whose behavior you are looking at.

!!! practice "From getmarket.fit practice"
    A founder had built a universal AI tool for small businesses with distributed sites. After about a month of closed testing, the only users were the founder's own staff. Asked who the customer was, the founder described universality as the advantage and offered to show the product from the inside, because the value did not fit into a sentence. In practice there was no basis for choosing a channel, an ad message, pricing or roadmap priorities. We ran a separate positioning session, picked one buyer and one pain, and rewrote the value as before and after with a number: hours or errors saved per week.

### Why liking is a weak signal

People saying they like the product costs them nothing. Fit shows up in behavior: users return without reminders, pay without long negotiation and complain loudly when something breaks.

## How do you determine product market fit at each stage?

Pick the test by stage: interviews with no customers, retention with first users, willingness to pay and repeatability at first revenue, and spend-to-revenue scaling once you buy growth. The wrong test gives you a confident answer built on bad data.

| Stage | Question to answer | Test to run | Signal you are on track |
|---|---|---|---|
| No customers | Is the pain real and already costing money? | Test 1 (one sentence) and Test 2 (problem interviews) | People describe the pain unprompted and already pay for a workaround |
| First users, dozens | Do they reach value and come back? | Test 3: activation and cohort retention | The retention curve flattens instead of sliding to zero |
| First revenue, a handful of payers | Will similar buyers pay again through the same path? | Test 2 on payers, then Test 4: the 40% survey once you have about 40 active respondents | Payers look alike and arrived through a repeatable route |
| Growth | Does more spend bring proportionally more revenue? | Test 5: spend-to-revenue scaling | Marginal CAC stays close to average CAC as budget grows |

Lenny's Newsletter describes a similar progression based on founder interviews: one company loves it, one company pays, more than one pays, the shift from pushing the product to customers pulling it, then consistent growth. Most founders in those interviews said they felt fit somewhere between 3 and 10 paying customers. Gong's founders felt it when 11 of 12 design partners bought. Another signal from the same piece: users start asking whether they can pay before you bring up price.

The practical rule follows from the table. Do not run a 40% survey on 12 users, and do not judge a product by paid acquisition before you know who the buyer is.

## How do you identify product market fit before you have revenue?

Before revenue, the evidence comes from how people solve the problem today: what they use, what they pay and what they hate about it. Asking whether they would use your product produces polite yeses and no information.

First Round Review recommends talking to around 30 potential buyers before building. I agree with the spirit: keep going until the same patterns repeat. Ask about the last time the problem happened, what they did, what it cost in time or money and what they tried before. The [customer development interview guide](/en/blog/customer-development-interview/) has a full script.

### Test 2 in practice: watch, then write to a few people directly

When you show a prototype, give the person a task and watch them walk through it. People call almost anything convenient. The places where they hesitate, go back or open another tool tell you far more.

Broad posts in professional chats mostly collect opinions about your product. Direct messages to a handful of target users, asking about their current tools, collect facts about their work.

!!! practice "From getmarket.fit practice"
    A two-person technical team building a tool for one professional role spent about a year polishing the product before their first public posts. The founders believed it had to be perfect before anyone saw it. The posts brought little response. What worked was writing personally to three people in the target role and asking what they thought of the tools they used now. Two replied, both conversations went well, and one person brought colleagues in. We made this the default discovery channel: a few direct conversations about current tools every week instead of announcements.

### In B2B, find whose KPI moves and who holds the budget

In B2B the daily user is often not the payer. A field worker will rarely ask the boss to buy a reporting app; the manager who wants control and fewer errors might. So every early conversation needs two questions: which company metric changes if this works, and who owns the budget for that metric. If the product does not move a number someone is measured on, the purchase stalls in internal approvals, however much users like it. The [value proposition canvas](/en/blog/value-proposition-canvas/) helps you work this through for one buyer at a time.

## How do you calculate product market fit? (survey, retention, funnel formulas)

Use three numbers: the share of active users who would be very disappointed without you, the shape of the retention curve, and how new revenue responds to new spend. Each answers a different question, so read them together.

### Test 4: the Sean Ellis survey

Ask one question: how would you feel if you could no longer use this product? The options are very disappointed, somewhat disappointed and not disappointed.

PMF score = very disappointed answers ÷ all answers × 100%

First Round Review describes how Superhuman used it: 40% very disappointed is the benchmark, the survey goes only to users active at least twice in the last two weeks, and around 40 respondents is enough to be directionally useful. ProductPlan suggests a related use: compare scores across segments to find your core market.

The limits I see in practice:

- **Tiny samples.** With 12 respondents, one person changing an answer moves the score by about 8 points. Below roughly 40 answers, treat the result as a prompt for interviews.
- **The wrong segment.** If active users mix hobbyists and businesses, a blended score hides both. Split results by segment and by paying versus free.
- **Enthusiasm without payment.** The most disappointed users can be people who will never pay. Always cross the survey with payment data.

### Test 3: the retention curve

Group users by signup week or month and track what share is still active over time. With fit, the curve drops early and then flattens. A curve that keeps sliding toward zero means people try the product and leave, whatever they say in surveys. The [cohort analysis guide](/en/blog/cohort-analysis/) shows how to build the table, and the [customer retention rate](/en/blog/customer-retention-rate/) and [churn rate calculator](/en/blog/churn-rate-calculator/) articles cover the formulas.

### Funnel and unit economics

With sales-led B2B, track conversion at each step: demo to pilot, pilot to paid. With self-serve, track signup to activation to paid. Then check money: CAC, payback and margin per customer, including what you spend on free users who never convert. A price set at a discount to competitors says nothing about whether the economics work. ProductPlan defines acquisition cost simply as sales and marketing spend divided by new customers, and the [unit economics calculator](/en/blog/unit-economics-calculator/) and [CAC payback period](/en/blog/cac-payback-period/) articles take it further.

### Test 5: spend-to-revenue scaling

This is the test behind my working definition. Compare two periods with different spend on the same channel and segment:

Marginal CAC = (spend in period B minus spend in period A) ÷ (new customers in B minus new customers in A)

Here is an illustrative example:

| | Month A | Month B, scaling | Month B, not scaling |
|---|---|---|---|
| Marketing spend | $2,000 | $4,000 | $4,000 |
| New paying customers | 20 | 38 | 24 |
| Average CAC | $100 | $105 | $167 |
| Marginal CAC | | $111 | $500 |

In the first case each extra dollar buys customers at nearly the same price, so if $111 pays back within your target window, you can keep pushing. In the second, the extra $2,000 bought four customers at $500 each. The first budget was catching people who were already looking, and no broader market is pulling yet.

ProductPlan also mentions the Rule of 40, where growth rate plus profit margin should reach at least 40%. That is a health check for a scaling company, and it has little to say at the stage of first payers.

### How many data points do you need?

A few signups prove nothing in either direction. Five registrations and zero payments do not mean the product is dead, and two quick first sales do not mean the next twenty will follow. Aim for dozens of comparable users in one segment and one channel, and decide in advance which number will count as success.

## Which signals look like product market fit but aren't?

The most common false signals are revenue you do not keep, a few sales from random traffic, loud users who do not pay, competition prizes and one enthusiastic prospect. Each proves something real, just much less than founders hope.

| Signal | What it actually proves | What to check instead |
|---|---|---|
| A couple of sales from organic search | Someone can buy | Who bought, why, and what a customer costs through paid channels |
| Revenue passed to a supplier, such as AI token costs | People value the underlying technology | Gross margin per active customer |
| Very active users sending feedback | The product engages someone | Whether those users pay and have a work task |
| Accelerator rankings and hackathon prizes | Judges liked the idea and the demo | Conversion of real sales attempts |
| One prospect who wants it right now | One use case exists | Whether several similar companies pay |
| Praise in chats and comments | People are polite | How they solve the task today and what they pay |

!!! practice "From getmarket.fit practice"
    A small team built a niche marketplace for local travel guides. Content and SEO brought around a hundred visitors a day, and over several months there were two sales. The founders saw it as proof of demand: the domain was growing and conversion would come on its own. Two sales showed that someone could buy, but the traffic was random and nobody knew who the buyers were. At that conversion rate, a paying customer from ads would cost far more than the margin on a booking. We stopped the plan to scale traffic, defined one narrow segment and started asking every buyer on the sales call where else they had looked, why they chose this destination and what their budget was.

A team behind an AI app builder had payments and a few happy, active clients. The heaviest users spent large sums on model tokens, and almost all of it went to the model provider. The founder saw it himself: the more a client used the product, the more it cost, with no margin left. The decision was to pause that product and narrow the focus.

In a web tool for small teams, the most active users, with bug reports and long feedback, turned out to be schoolgirls drawing a fictional world. A few even bought the paid plan. The only customer using the product as designed was a quiet consultant who sets up business processes. Loud users deserve thanks, and the target segment has to be found by willingness to pay and a real work task.

A solo founder of a security product placed in the top fifty of a large accelerator and won a prize at an international hackathon, with zero sales. Competitions grade the idea and the demo. His own lesson was to find a sales channel first and measure the conversion of every attempt.

Finally, the lone enthusiast. After most of a year of conversations, a head of implementation at a consultancy wanted a new version of a product right away. That is a good case to study and still one data point. The next step is to offer the same scenario to several similar companies and see who pays.

## How do you do a product market fit analysis of your segment?

Split users by who pays, why they came and what they actually use, then find the group where all three line up. Fit usually appears in one segment long before it shows in the whole user base.

### What do paying users actually use?

Start with usage data, not your feature list. In a workspace for tutors I worked with, the team believed the value was the full set: lessons, journals, file storage. Usage showed that the clear majority, around seven in ten, used only the video call and the whiteboard. The market was buying one core feature, and the rest was nice to have, so positioning had to start from the core.

Search traffic brings everyone at once, so separate active users from payers. Look for people who can pay: entrepreneurs, small teams, those who earn money with the product. Build onboarding and the first result around their scenario.

### What is the trigger moment?

In B2B, interest appears when something stops working. Typical triggers are team growth past the point where spreadsheets cope, a new specialist hired to clean up processes, or bills that keep growing. In one tool for technical teams, interest started at around ten people and the pain peaked near a hundred. A rare trigger, like a new hire, cannot carry a strategy by itself, so collect several.

### One buyer, one pain, one landing page

!!! practice "From getmarket.fit practice"
    The founder of a one-time health check service had no users yet and had spoken with a couple of hundred potential customers. He ended up with many segments and planned separate landing pages for each, with professional athletes looking like the most solvent group. We picked the widest paying segment instead: pragmatic people who need a check but do not want to go to a clinic. Other groups got their own ad creatives leading to the same landing page, with separate pages only if search data showed a distinct query. Professional athletes stayed out of the core because many already have their own doctors.

The same logic applies in B2B. In a sales documents tool, heads of sales grasped the value quickly while marketers took much longer. Sales sits closer to money and is measured against a plan, so the value was rewritten in the language of the plan: documents ready faster, more time for selling.

### Large and small customers buy differently

Channels bring different segments. Industry conferences brought large companies that needed a demo, a pilot and support, while small teams could buy on their own. A free trial built for small teams rarely converts large ones, so measure the two separately.

## How do you get to product market fit when the numbers say not yet?

First find the funnel step where people drop, then narrow the segment and the promise until a specific user gets a quick win. Adding features and audiences is the most tempting move and usually the wrong one at this stage.

### Diagnose the step before you spend

!!! practice "From getmarket.fit practice"
    The founder of a B2B tool for technical teams came in convinced he needed to define an audience and fix acquisition. The audience was already clear. The product had several hundred signups without any ads and almost zero activation, so the problem sat after registration. The team kept postponing activation work and building features instead, because that is where they were experts. Support requests were rare, and people who did not pay simply left in silence. We broke the funnel down step by step and agreed that investment goes to the step where users are lost.

### Narrow instead of widening

A broad AI product competing with universal AI platforms is in a weak position: the platforms have more money, and mass users believe they can do the task themselves. Narrow tools that give a specific user a fast win do better. In one case, an agent built for a single task outperformed a general chatbot that lost instructions or hallucinated in roughly a third of cases. When you want to expand into new services, test demand with a simple card or banner on the site before building anything.

### Define the user's quick win

In an HR service that automated candidate search, the team knew it saved time but not where the user's win was. It turned out to be the moment a recruiter received a ready list of suitable candidates. The demo period was too short to reach that moment. The team rebuilt marketing around the result, lengthened the demo, and conversion from demo to purchase grew noticeably. The [onboarding best practices](/en/blog/user-onboarding-best-practices/) article covers how to design that path.

### Filter feature requests and sell early

People know their problem better than the solution, and their proposed fixes are often workarounds. Judge each request by its effect on churn and revenue. I have seen a retailer follow customer wishes about product spacing and watch sales drop sharply.

Do not wait for a finished product to talk to the market. Run interviews, sell demos and low-cost pilots, and use the pilot to collect the list of changes. Otherwise every improvement is made blind.

## How long does it take to find product market fit?

There is no reliable average: it depends on how fast you run cycles of hypothesis, market contact and decision. Be skeptical of any single number that comes without a primary source.

First Round Review says there is no fixed timeframe and notes that Slack and Notion both needed several iterations. Lenny's Newsletter gives a milestone instead of a duration: most founders felt fit at 3 to 10 paying customers.

The slow cases from my practice share a cause. One two-founder team had an idea about a decade old and more than a year of active development before narrowing to one role. The engine was strong, and the niche came years later because nobody defined the pain first. In another project, trade shows did bring large customers, and it took around two years.

What speeds things up:

- **A narrow segment**, so every test reaches the same kind of buyer.
- **Hypothesis cycles measured in weeks**, with a checkpoint and a conversion number for each attempt.
- **Selling before building**, so development follows evidence.
- **One focus at a time.** A solo founder running several directions in parallel rarely gets a clear signal from any of them.

## A weekly checklist to run your PMF test

Set up a hygiene minimum once, then review the same few numbers every week and make one of three decisions: kill, narrow or scale.

The hygiene minimum:

1. ICP: one buyer described in one sentence.
2. Problem: the pain and its trigger moment.
3. Offer: before and after, with a number.
4. A landing page for that buyer only.
5. Analytics on every funnel step.
6. A minimal funnel: visit, signup, activation, payment, or demo, pilot, payment.

The weekly review:

| Number | What it tells you | Decision rule |
|---|---|---|
| New users or leads by segment | Whether the channel reaches the right buyer | Wrong segment dominates: change channel or message |
| Activation rate | Whether people reach the quick win | Flat near zero: fix onboarding before spending more |
| Cohort retention | Whether value lasts | No flattening after several cohorts: narrow |
| Conversion to paid by segment | Willingness to pay | One segment clearly ahead: narrow to it |
| Marginal CAC vs average CAC | Whether spend scales | Close to average with acceptable payback: scale |

Scale when one segment retains, pays and keeps a stable marginal CAC as budget grows. Narrow when one group clearly outperforms the rest. Switch to the next hypothesis or audience when several cycles with enough data show no segment that stays or pays.

Determining product market fit is a sequence of small, honest tests: name the buyer, confirm the pain, watch retention, ask the 40% question at the right moment, then see whether money scales. Run the test that fits your stage, write down what would count as success before you look, and let the numbers decide the next week.

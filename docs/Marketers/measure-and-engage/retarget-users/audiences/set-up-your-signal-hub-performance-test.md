---
title: Set up your Signal Hub performance test
deprecated: false
hidden: false
metadata:
  robots: index
---
---
title: "Set up your Signal Hub performance test"
deprecated: false
hidden: false
metadata:
  robots: index
---

> **At a glance:** Signal Hub builds privacy-safe audiences from real-world purchase signals and activates them on your media platforms. This guide covers testing them on Meta and Google App campaigns, reading the results, and deciding what's next, including when the test doesn't win.

## About the Signal Hub performance test

The Signal Hub performance test is simple, run a campaign on a Signal Hub audience against the targeting you run today (business as usual, or BAU) under the same conditions, and measure the impact on the KPIs that matter to you.

This guide takes you through the test in seven steps: build and activate your audience, define success, set up the test on Meta and on Google App campaigns, set the budget and signal volume, let the test run, and read the results.

<Callout icon="far fa-circle-info" theme="info">

### Note

Android gives you full customer-level visibility into installs, in-app events and revenue, so you can measure value per campaign with confidence. iOS privacy restrictions limit that visibility and make results harder to read. Run the test on Android for the clearest result.

If Android is a small share of your installs, you have three options, in order of preference:

* Run the test on your Android segment. Only if it's large enough to hit the weekly event targets in Step 5 on its own. A smaller, clean test beats a bigger, unreadable one.
* Run it on iOS as a directional read. You'll be working from aggregated, modeled or SKAN-based conversion data rather than customer-level cohorts, so treat the result as a signal to dig into, not a verdict. Widen your success margin accordingly: a 5% lift isn't distinguishable from noise at this resolution; a 30%+ shift is worth acting on.
* Wait. If Android volume is growing, it's often worth waiting until it's large enough to test cleanly rather than spending budget on a read you can't trust.

Signal Hub finds more valuable customers, not cheaper ones. They're often more expensive to reach, so higher CPMs and CPIs are normal. Success is measured by the value they generate over time: higher ROAS or lower cost per purchase (CPA).

</Callout>

## Before you start

1. You can run on Android, or you've got a plan for iOS (see above).
2. You know which countries your data provider covers.
3. You have 4+ weeks and a stable campaign setup you won't touch mid-test.
4. You've written down the success target before launch (Step 2), not after.

## Before launch: in Signal Hub

<Accordion title="Step 1: Build and activate your Signal Hub audience">

1. **Accept the collaboration invite.** You'll get it by email after your AppsFlyer onboarding call, once you've agreed on which purchase signals to include. Log in and accept it.
2. **Build the enriched audience and suppress your existing customers.** Use your data provider's purchase signals to build an audience that matches your goal (for example, people with high spend in your category). In the same audience, exclude customers who already have your app, using your AppsFlyer data or an external source such as your CRM. This keeps the test focused on new customers, so returning payers don't inflate the results. While you build, the **Estimated data pool** shows how many people are available after identity matching. Make sure it's large enough for each version to reach the weekly event targets in Step 5.
3. **Activate.** Send the audience to the platform where you'll run the test: Meta or Google.
4. **Check the matched audience size.** Once the audience syncs, check its matched size in the platform. Meta and Google only match part of the estimated data pool. The matched audience needs to be big enough for each version to reach about 50 optimization events a week (see Step 5). If it isn't, the audience is too small to target directly. On Meta, use it as a lookalike seed instead.
5. **Match the campaign geo.** Target only countries your data provider covers. On Meta, use the same countries in both test and control. On Google, test and control run in separate, matched geos (see Step 4).

<Callout icon="far fa-circle-info" theme="info">

### Note

Because Signal Hub runs on AppsFlyer, you can suppress existing customers from any audience using the install and customer data you already have in AppsFlyer, plus any external sources you connect. Your UA budget goes to new, high-value customers, not to people who already use your app.

</Callout>

For full setup details, see the <Anchor target="_blank" href="/marketers/docs/signal-hub-guide">Signal Hub guide</Anchor> in the AppsFlyer Knowledge Base.

</Accordion>

<Accordion title="Step 2: Check if your audience is big enough to target directly">

Check the matched audience size in the platform. If each version can reach about 50 optimization events a week (see Step 5), target the audience directly. If not, on Meta, use it as a lookalike seed instead.

</Accordion>

<Accordion title="Step 3: Exclude existing customers">

Because Signal Hub runs on AppsFlyer, you can suppress existing customers from any audience using the install and customer data you already have in AppsFlyer, plus any external sources you connect. Your UA budget goes to new, high-value customers, not to people who already use your app.

</Accordion>

<Accordion title="Step 4: Choose a deep-funnel cohort KPI as your main metric">

Decide how you'll judge the test before it starts. Setting the criteria after you see the numbers makes it easy to read the results the way you want them to look. Signal Hub exists to acquire high-value customers, not cheap installs or clicks. Your main metric should reflect value that builds over time:

* Cohort ROAS (for example, D7 ROAS)
* Cost per paying customer, or cost per purchase (CPA)
* Revenue per customer (ARPU) at the same cohort day

Don't use CPI, CPC or same-day event value as your main metric. High-value customers often purchase days after install, and short windows miss that value.

**Set the target and the timing**

* **Target:** what counts as a win (for example, D7 ROAS at least 15% above control).
* **Cohort window:** the cohort day you'll measure (for example, D7), based on when your customers usually pay.
* **Read date:** when you'll make the final call. Leave time after the test ends for the last cohorts to reach that window.

**How confident should you be in the result?**

The event targets in Step 5 are a platform-learning threshold, not a statistical one: they tell you the algorithm has enough data to optimize, not that your result is unlikely to be noise. At the volumes most tests run, treat a gap of a few percent as inconclusive either way. A result that holds and grows across several consecutive weeks is worth far more than one strong week.

**Decide what you'll watch during the test**

CPM, CPI, CTR, CPC and weekly optimization events help you catch setup or creative issues early. Track them, but don't use them to decide the outcome.

<Callout icon="far fa-triangle-exclamation" theme="warn">

### Important

Measure results per campaign or ad set in AppsFlyer. Meta's A/B test report runs on Meta's own attribution, not your MMP attribution, so it won't count every install and purchase the way AppsFlyer does. Treat it as a supporting view only.

</Callout>

</Accordion>

## Before launch: in Meta, Google or TikTok

<Accordion title="Step 1: Set up the test on Meta">

Use Meta's built-in **A/B test** tool. It splits people randomly between the two versions, so no one sees both.

1. Start from your BAU campaign and duplicate it twice: one copy is the control, the other is the test version. Both start learning the same day (see the note below).
2. In the test version, change one thing only: the audience. Target the Signal Hub audience directly, or a lookalike built from it (see below).
3. Keep everything else identical: creative, optimization event, bid strategy, placements, geo and OS.
4. Optimize for value, not volume. Use **Value (ROAS)** or **cost per in-app purchase (CPA)**. Don't optimize for installs or low-intent app events.
5. Turn off audience expansion (Advantage+ audience or similar) in the test version. Left on, Meta treats your audience as a suggestion and may go outside it, which weakens the test.
6. Run the test for at least 4 weeks.

<Callout icon="far fa-circle-info" theme="info">

### Note

You have two options:

* Duplicate your BAU campaign as the control (recommended). Test and control both start learning the same day, so neither has a head start and the comparison is fair. The new control won't carry your BAU campaign's history, so it may run a little below your usual BAU during the test.
* Use your existing BAU campaign as the control. Simpler, and BAU keeps running undisturbed. But the comparison starts uneven: BAU already knows which customers convert, while the test version is learning from scratch. Expect the test to look weaker in weeks 1-2, and judge it mainly on the weeks after learning (see Step 7).

</Callout>

**Direct targeting or lookalike**

* **Direct targeting:** the campaign targets the Signal Hub audience itself. Best when the audience is large.
* **Lookalike:** the Signal Hub audience seeds a Meta lookalike, reaching new people who resemble it at larger scale. Use this when the audience is too small to reach the weekly event targets.

Test one approach at a time. Mixing them makes the results hard to read.

</Accordion>

<Accordion title="Step 2: Set up the test on Google App campaigns">

Google App campaigns (formerly UAC) don't support the custom experiments available in Search, or an A/B test tool like Meta's. Their built-in experiments test creative assets only, not audiences, so you run this test as a geo split instead. Two things work differently from Meta:

* **The audience is a soft signal, not strict targeting.** Google uses your list as a starting point and also reaches people who look similar. You can't build your own lookalike in App campaigns; this expansion happens automatically. Expect a softer effect than on Meta.
* **Overlapping campaigns compete with each other.** If test and BAU can reach the same people, they enter the same auctions. BAU, with its history and stronger predicted performance, usually wins, leaving the test campaign fewer, lower-quality impressions.

**Use a geo split**

To avoid overlap, run test and control in different geos: the test campaign targets the Signal Hub audience in one set of geos, and BAU runs as usual in a matched set. No overlap, no competition.

A geo split only works if the two sets of geos behave alike. Choose them carefully:

* **Similar costs:** comparable CPM, CPI and CPA.
* **Similar value:** comparable ROAS, paying-customer rate and revenue per customer.
* **Similar scale:** enough volume in each set to reach the weekly event targets (see Step 5).
* **Similar market conditions:** language, seasonality, holidays and competitive pressure.
* **Covered by your data provider:** test geos must fall inside your collaboration's coverage.

Geos can be countries, or regions within one country (for example, groups of US states). Before launch, check the last 4-8 weeks of AppsFlyer data for both sets to confirm their KPIs track each other.

**Setup**

1. Pick two matched geo sets: one for test, one for control.
2. Create a new App campaign targeting the test geos, and add the Signal Hub audience to it.
3. Exclude the test geos from your BAU campaign so it runs in the control geos only.
4. Match BAU's goal, bid strategy and creative assets.
5. Bid for value: **Target ROAS** or **Target CPA** on an in-app purchase event.

<Callout icon="far fa-triangle-exclamation" theme="warn">

### Important

Two geo sets are never identical, so compare how each one changed against its own pre-test baseline, not the raw numbers side by side. If the test geos improved more than the control geos, the gap points to the Signal Hub audience. Even then, a geo split is a weaker test design than Meta's randomized A/B: it compares two different populations rather than splitting one, and anything else that differs between regions (a promotion, a competitor move, a local holiday) can confound the read. If Meta and Google disagree, weight the Meta result more heavily, and look for a corroborating trend before changing strategy on Google alone.

</Callout>

</Accordion>

<Accordion title="Step 3: Set budget and signal volume">

Each version needs enough optimization events for the platform to learn.

* **Meta:** each version needs about 50 optimization events a week to exit learning. Aim for 70 or more for a stable comparison.
* **Google:** follow Google's minimum conversion and budget guidance for your bid strategy. Target ROAS and Target CPA both need steady daily conversion volume.

**Budget**

Start with equal budgets for both versions. Because the test version usually runs a higher CPI, equal budgets may leave it short of the event targets above. Give it more budget if so. Hitting the minimum event volume matters more than equal spend; you compare the versions on efficiency (ROAS, CPA), not totals.

A simple starting point: a daily budget per version of at least 10× your target CPA.

<Callout icon="far fa-lightbulb" theme="okay">

### Tip

Say your target CPA is $8, and your historical purchase rate is 5% of installs (1 purchase per 20 installs).

</Callout>

| Daily budget / version | Weekly budget / version | Installs needed / week |
| --- | --- | --- |
| $80 | ~$560 | ~1,400 |

Based on 70 optimization events/week (Meta's stable-comparison target) at a 5% purchase rate.

* Daily budget is 10× target CPA. Check the installs-needed figure against your expected CPI to sanity-check the budget.
* If your test-version CPI runs 30-50% above BAU (common, since Signal Hub audiences are narrower), budget it accordingly to hit the same install volume. That's normal, not a sign the test is failing.

**If you can't reach the event targets**

* Increase the test budget.
* Optimize for an earlier event in the purchase path.
* On Meta only, switch from direct targeting to a lookalike built from the Signal Hub audience.

</Accordion>

## At launch

<Accordion title="Let the test run">

Run the test for at least 4 weeks. The first 1-2 weeks are a learning period for the test version, so a shorter run won't leave enough stable data to judge.

* Avoid unnecessary changes. Edits to budget, bid, creative or targeting can restart learning.
* If you must change a setting, apply the same change to both versions.
* Don't pause one version while the other keeps running.
* Keep the audience as the only difference between the two.

</Accordion>

## Reading the results

<Accordion title="Read the results">

In AppsFlyer (the Performance Analysis dashboard, for example), filter to the test campaigns and test dates, and compare test and control by campaign or ad set name. Judge the outcome on the KPI and target from Step 2, using cohort data.

Use CPM, CPI, CTR and CPC to explain the result, never to judge it.

**How to read common patterns**

| Test vs. control | What it means | Read |
| --- | --- | --- |
| Higher CPM, higher ROAS | The ideal outcome: you're paying more to reach customers who generate more value. | Success |
| Higher CPM, lower CPA | Same outcome for campaigns that skip value bidding. Customers cost more to reach but are more likely to purchase. | Success |
| Higher CPM only (early) | Expected: it shows the campaign is reaching a narrower, more competitive audience, but says nothing yet about value. Wait for ROAS or CPA. | Too early |
| Higher CPI | Not good or bad on its own. Customers may cost more to reach, or the creative may not fit this audience. Check CTR and CPC: worse than control points to the creative or messaging. | Investigate |
| Higher CPM, lower ROAS | A problem, or a test still in learning. Check the week-over-week trend before deciding (see below). | Review |

**When results look weak**

Targeting an enriched audience tells the platform who to reach, which interrupts its normal learning: the audience is narrower, CPMs rise, and the test version enters its own learning period. BAU skips this, since it already optimizes on historical data, so the first 1-2 weeks can show very high CPMs and slower results.

* **Watch the trend week over week.** If ROAS or CPA improves and closes the gap with control, the platform is learning to find these customers.
* **Separate the learning period.** Use the weeks after learning (for example, weeks 3-4) as your main result, and report the full period alongside it.
* **Check signal volume.** Below the weekly event targets in Step 5, the test may be stuck in learning.
* **Check the geo baseline (Google).** If test geos were already weaker than control geos before the test, compare each to its own pre-test baseline before drawing conclusions.

</Accordion>

### If the test doesn't win

Sometimes a test runs cleanly for the full 4+ weeks, clears the learning period, and still doesn't beat your target. That's a real result, not a failed test. It tells you something. Before writing the audience off:

* **Check the setup held.** Confirm there were no mid-test changes, no version got paused, and both sides hit the event targets in Step 5 throughout. A dirty test isn't evidence either way. Rerun it cleanly before concluding anything.
* **Check whether it was close.** A result within a few percent of control is inconclusive, not a loss (see the confidence note in Step 2). Consider a second cycle, ideally larger or longer, before deciding.
* **Try a different signal or audience definition.** One audience definition can underperform while a different cut of your provider's signals does better. This is common, and doesn't mean Signal Hub isn't a fit for your app.
* **Try the other targeting path on Meta:** direct if you tested lookalike, or vice versa. The two can perform differently on the same underlying audience.
* **Reconsider the KPI or cohort window.** If your payers typically convert later than the cohort day you chose, a short window understates real value. Re-run the read at a longer cohort day before concluding the audience underperforms.
* If none of the above explains it, it's a genuine no. That's useful too: it narrows down which signals and audiences are worth testing next, rather than spending budget to learn the same thing twice.

### After a successful test

When the test meets your success criteria, build on it:

* **Bring the audience into BAU.** Keep the winning setup running as part of your regular campaigns, rather than switching it off when the test ends.
* **Raise budget in steps.** Track the KPI from Step 2 at each level. Higher budget often raises CPA or lowers ROAS at some point; find the level that gets you the most volume at a return you're happy with.
* **Expand to more partners.** Activate the same Signal Hub audiences on other supported media platforms, using the same test approach to confirm results on each.
* **Test more audiences.** Try different purchase signals, or combine them with more of your own first-party data, in separate campaigns from your proven setup.

## Go further: measure true lift

This guide compares a Signal Hub audience with your current targeting. To measure the incremental lift these audiences bring, see the <Anchor target="_blank" href="/marketers/docs/incrementality-for-ua-guide">Incrementally for UA guide</Anchor>.

## We're here to help

The AppsFlyer team can support you through the test, from setup to reading your results. Share your test campaign IDs and success criteria once the campaigns are live, and we'll help you read the outcome.

We'd love to hear your feedback and results as you test Signal Hub.

## Traits and limitations

| Trait | Description |
| --- | --- |
| Measurement | Run the test on Android for full visibility; iOS only supports a directional read (SKAN/aggregated data, not customer-level cohorts). |
| Meta | Each version needs roughly 50 optimization events per week minimum to exit learning, with 70+ recommended for a stable comparison. Minimum test duration is 4 weeks. |
| Google App campaigns | No native audience A/B testing is available, so the test runs as a geo split instead, which is a noisier read than Meta's randomized A/B. Minimum test duration is also 4 weeks. |
| Source of truth | Results must be judged using AppsFlyer attribution, not platform-reported numbers (e.g., Meta's own A/B test report), since platform attribution doesn't count installs and purchases the same way AppsFlyer does. |
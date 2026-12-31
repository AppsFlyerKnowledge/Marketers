---
title: >-
  Bulletin: Ad revenue enhancements for Activity and Cohort metrics in My
  Dashboards
deprecated: false
hidden: false
metadata:
  robots: index
edited_at: "2026-12-31T12:01:06Z"
---
<table>
  <thead>
    <tr>
      <th>
        Section
      </th>

      <th>
        Details
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        <strong>What's new</strong>
      </td>

      <td>
        We're moving ad revenue data for Activity and Cohort metrics in My Dashboards to upgraded data infrastructure. You'll get:

        - A more accurate ad revenue event count
        - Cumulative unique users for Cohort metrics
        - Net revenue that includes ad revenue
        - Ad revenue in your app's time zone (for SDK integrations)
        - More dimensions for ad revenue, including **Monetization type** and **Mediation platform**

        The change applies only to daily data: Daily Activity metrics and Cohort dX metrics (such as d1, d7, and d30). At first, it covers past days only, not today's data.
      </td>
    </tr>

    <tr>
      <td>
        <strong>Effective date</strong>
      </td>

      <td>
        January 5, 2027, for My Dashboards, AppsFlyer MCP, and AI Assistant.

        Master API and Pivot will get the same changes later. We'll announce them separately.
      </td>
    </tr>

    <tr>
      <td>
        <strong>Action required</strong>
      </td>

      <td>
        No action is required, unless you use a custom metric that adds ad revenue to Net revenue. In that case, use **Net revenue** instead. Otherwise, ad revenue is counted twice.
      </td>
    </tr>

    <tr>
      <td>
        <strong>What you should know</strong>
      </td>

      <td>
        **Who this affects:** Advertisers who measure ad revenue and use Activity or Cohort metrics in My Dashboards, AppsFlyer MCP, or AI Assistant.

        Changes to event count, Net revenue, dimensions, and time zone apply to dates from November 24, 2026, onward. Earlier dates don't change.

        **Event count now reflects ad impressions**

        The ad revenue event count now shows the number of ad impressions. Previously, each ad revenue event counted once, even when it reported several impressions. Now we add up the impressions in each event, so you'll see higher event counts. This is a correction, not new or duplicated data.

        The event count in My Dashboards can be higher than in raw data reports. This is expected, because some ad revenue raw data reports combine several impressions into one event.

        Two cases work differently:

        - **Aggregate level via server-to-server (S2S) API:** Impression data isn't available, so each revenue record counts as one.
        - **Tapjoy (offerwall):** You might see revenue with no event count when a user completes an offer on a later day than they viewed it.

        **Cumulative unique users for Cohort dX metrics**

        Cumulative unique users for ad revenue in Cohort dX metrics now show actual values instead of zero. "On day" unique users don't change. Cohort unique users data is available from June 2025.

        **Unique users history for Activity**

        Ad revenue unique users in Activity are available for the past three years. For dates before May 6, 2025, daily data shows unique users only when you group by date. Totals across a date range are available from May 6, 2025, onward. Data grouped by month isn't affected.

        **Net revenue now includes ad revenue**

        Net revenue and the metrics based on it (Net ROAS, Net ROI, Net ARPU, and Net Profit) now include net revenue from both in-app purchases and ad revenue. Previously, they included in-app purchases only. For ad revenue, net revenue equals revenue, because there are no store fees or taxes to deduct.

        For dates before November 24, 2026, Net revenue still includes in-app purchases only.

        **More dimensions for ad revenue**

        You can now group and filter ad revenue by these dimensions:

        - **Monetization type:** Shows whether revenue came from in-app purchases or ad monetization. Previously, this dimension supported in-app purchases only.
        - **Mediation platform:** Shows which mediation platform (for example, AppLovin MAX, LevelPlay, or AdMob) reported the revenue. Use it to compare platforms or find the source of a revenue drop. It isn't available for aggregate-level integrations.
        - **Platform** and **Platform group**
        - **Engagement type** and **Engagement destination**
        - **Sub param 1**

        **Time zone**

        If your app's time zone is UTC, nothing changes.

        If your app uses another time zone, My Dashboards previously showed ad revenue in UTC, even when you set the dashboard to your app's time zone. Now the time zone depends on your ad revenue integration type:

        - **Impression level via SDK:** Your app's time zone.
        - **Aggregate level or device level via S2S API:** Always UTC, because partners report this data per UTC day.
        - **Impression level via SDK with device level via S2S API:** Your app's time zone, with SDK data only. To include the later API data, switch the dashboard to UTC.

        **To switch the dashboard to UTC:**

        1. In the top-right corner of the dashboard, next to the time zone and currency, click the **pencil** icon.
        2. Under **Timezone**, select **UTC**.
        3. Click **Apply**.

        This changes only the dashboard, not your app settings. If your app's time zone is UTC, you can't change this option.

        **Today's data**

        At first, the change applies only to past days. Until it also applies to today's data:

        - Today's event count doesn't change, because it already counts every impression.
        - The new dimensions aren't available for today.
        - If your app's time zone isn't UTC, today's ad revenue appears in UTC. SDK data moves to your app's time zone after the day ends, so revenue might shift between neighboring days.

        **What isn't affected**

        The change doesn't affect:

        - Data grouped by week or month
        - Data Locker, including partner and agency reports
        - Cohort API
        - The Cohort & Retention dashboard
        - Lifetime value (LTV) data in My Dashboards, Master API, and Pivot
        - Pull API aggregate reports
      </td>
    </tr>

    <tr>
      <td>
        <strong>About the transition</strong>
      </td>

      <td>
        This change is part of moving Cohort and Activity data to a more modern, scalable infrastructure that's ready for AI-driven analytics. With ad revenue on the same infrastructure, My Dashboards, AppsFlyer MCP, and AI Assistant now measure ad revenue and in-app purchase revenue consistently.
      </td>
    </tr>
  </tbody>
</table>

---
title: Dev Key management
metadata:
  keywords:
    - Marketers
    - Platform essentials
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-negri
    - Marketers
    - Platform essentials
  created_at: '2025-07-14T11:20:11Z'
  edited_at: '2026-11-16T11:13:47Z'
  id: 37139123425809
  locale: en-us
  section: Account security
  section_id: 6551173202065
  url: >-
    https://support.appsflyer.com/hc/en-us/articles/37139123425809-Dev-Key-management
---
> **At a glance:** Control and update your app's Dev Key directly in the App Settings. Giving you greater flexibility and security.

<div id="what-is-a-dev-key" />

## What is a Dev Key?

The Developer Key (Dev Key) is a unique identifier for your app, used to authenticate event data sent from the SDK and server-to-server (S2S) integrations to AppsFlyer. It's essential for enabling attribution, sessions, and in-app event measurement.  
By default, all apps in your account share the same Dev Key. But if needed, you can create a unique Dev Key for each app.  
To give you greater control, the Dev Keys page in your app settings allows admin users to view and manage Dev keys, including updating or replacing an existing Dev Key.

<div id="where-to-find-your-dev-keys" />

## Where to find your Dev Keys

In AppsFlyer, from the side menu, select **Settings** > **App settings**. In the **Dev Keys** section, click **Manage Dev Keys**.

<Image align="center" alt="1.png" src="https://files.readme.io/b9a4017006be0fa5cc21ad5c23911ae01202b7d205d6257778034d6583e4c9df-53063014808337.png" width="3840px" />

<div id="dev-key-management" />

## Dev Key Management

Admins can use the Dev Keys page to:

* Generate a unique Dev Key for a specific app.
* Assign a Dev Key already in use by another app in the account.
* Run up to **2 Dev Keys per app simultaneously**. Once you reach the limit, **+ Add Dev Key** is disabled until you revoke one of the existing keys.

<Image align="center" alt="2.png" src="https://files.readme.io/420fcfd3d580adad8fe0c0469c139cd5c404f7af5baf1ff5aaf6600cf97b177b-53063047725713.png" width="3840px" />

<div id="why-you-might-need-to-change-your-dev-key" />

### Why you might need to change your Dev Key

You may want to change your Dev Key for several reasons:

* **Security**: Rotate the key if it has been exposed, to prevent unauthorized access.
* **Account transfers**: Generate a new Dev Key after moving an app to a different account, to align it with the current account.
* **Granularity**: Assign unique keys per app to simplify monitoring, troubleshooting, or access control.

<div id="how-to-run-two-dev-keys-in-parallel" />

### How to run two Dev Keys in parallel

You can run two Dev Keys in parallel for up to 90 days while you migrate. Both keys work simultaneously, so you don't lose any traffic while your update rolls out to users.

<div id="important" />

> 🚧 **Important**
>
> As soon as you generate a second key, it's immediately ready to accept traffic, with no separate activation step and no waiting period. It won't receive traffic until you implement it, but the readiness is instant. This means generating a new key before you're ready, even if you leave it unimplemented, still starts your existing key's 90-day countdown. So only generate a new key once you're ready to begin the integration.

1. In AppsFlyer, from the side menu, select **Settings > App settings**. In the **Dev Keys** section, click **Manage Dev Keys**.
2. Click **+ Add Dev Key**.

   <Image align="center" alt="3.png" src="https://files.readme.io/28a32a4cff380af8638ce0b39b2272c3bcf68d90674a6ef5a1b7c19406340c27-53063047726993.png" width="3840px" />
3. Choose one:
   * **Generate a new dev key:** creates a new, unique key for this app.
   * **Use an existing dev key:** assigns a key already used by another app in your account.
4. Optionally give the key a label (for example, "Production key Aug 2026"). If you skip this, one is generated automatically. You can change a label at any time, on any key, including revoked ones.

   <Image align="center" alt="4.png" src="https://files.readme.io/2044dc3cfbb9850819d28f293d9f2a3e9f0f765034bc8212070d64c6abc0efc1-53063047728145.png" width="3840px" />
5. Confirm. Both keys are now **Active**. Your previous key immediately shows a countdown, and AppsFlyer automatically revokes it in 90 days unless you revoke it sooner.
6. On the **Send to developer** step, click the copy icon to copy the new key. The key is masked on screen, and each key in the Dev Keys list also has a copy icon.
7. Give the new key to your developer to add to your app's SDK configuration, then release the updated app version.

   <Image align="center" alt="5.png" src="https://files.readme.io/5619650c62d14b5123843491c976aff3e6406f1d23680baa22ed4d5c102d1947-53063047729297.png" width="1920px" />
8. Once the new version is live and traffic has migrated, return to the Dev Keys page and revoke the old key (see "Revoking a Dev Key" below — this step is manual, immediate, and can't be undone).
9. If you don't revoke it manually, AppsFlyer automatically revokes the old key 90 days after you generate the new key.

   <Image align="center" alt="6.png" src="https://files.readme.io/df6c8bc4f40951248dedf1df0a1ff319aadcb0e89027a3824842ffb191fdb423-53063047730449.png" width="3840px" /> <Image align="center" alt="7.png" src="https://files.readme.io/9e2a812183ce7b7a42891fb5ed839833490e40051221dcbb35766085ef82aac1-53063014815889.png" width="3840px" />

<div id="note" />

> 📘 **Note**
>
> * Both keys accept traffic — SDK, server-to-server (S2S), and SDK-less — for the entire parallel period. Users who haven't updated yet keep working normally on the old key. Users on the new app version work on the new key. There's no gap in data collection during this window, including for S2S (API2) integrations: your old key stays valid and keeps accepting traffic until you actually revoke it.
> * A newly generated key can take up to 30 minutes to fully propagate. This doesn't create a gap in your data, both keys already serve traffic in parallel during that window.

<div id="revoking-a-dev-key" />

### Revoking a Dev Key

Revoking a Dev Key is **immediate and permanent**.

<div id="important-1" />

> 🚧 **Important**
>
> Before you revoke your old key, confirm the new key is actually receiving data — check your dashboard or raw data reports for events on it. This is your real safeguard against data loss during the transition. Once you revoke a key, there's no undo.

* The moment you click **Revoke** and confirm, the key stops accepting traffic immediately. AppsFlyer rejects any event, session, or S2S call still using that key from that instant onward.
* You can only revoke a key while two active keys exist.
* You'll see this confirmation before revoking: *"Are you sure you want to revoke this dev key? [Other key label] will remain your active dev key for this app. This takes effect immediately and cannot be undone."*
* **If you revoke the wrong key by mistake:** there's no self-serve way to bring it back. Contact Support, who can escalate to R&D for a manual backend reactivation. However, this can only be done within 90 days of the revocation. After that window, AppsFlyer permanently deletes the key's underlying value, and no one can restore it.

<div id="auto-revocation-reverting-and-limits" />

### Auto-revocation, reverting, and limits

**Auto-revocation at 90 days**

* If you don't manually revoke the old key, AppsFlyer automatically revokes it 90 days from the moment you generated the new key — not from when you integrated it or released your app.
* Auto-revocation behaves exactly like a manual revoke: immediate, no grace period, and the same 90-day post-revocation reactivation rules apply.
* If your app update isn't fully rolled out by day 90, app versions that still use the old key stop reporting data when AppsFlyer auto-revokes it.

**Both keys go live automatically, with no manual activation step**

* The moment you generate a second key, or assign an existing key as a second key, it's active and ready to accept traffic. There's no activation step.
* Your existing key's 90-day countdown starts the moment you generate the new key, even if you haven't implemented it yet. For this reason, generate the second key when you're ready to integrate it.

**Reverting a rotation**

* If something's wrong with your new key's integration, revoke the **new** key. Your old key returns to being your single active key, and its 90-day countdown clears.
* You can do this at any time during the 90-day window, as long as you haven't revoked the old key.
* If you've already revoked the old key, you can't revert it yourself. Contact Support within 90 days of the revocation to request reactivation.

**You can never end up with zero working keys**

AppsFlyer never lets a manual, automatic, or API-triggered revoke leave an app with no working Dev Key. 

<Image align="center" alt="8.png" src="https://files.readme.io/731c6019b3ba643a1ff5ff22281af38f60c8943867718c4e60497c92c68198c2-53063014817169.png" width="3840px" />

<div id="legacy-pending-dev-keys-before-november-2-2026" />

### Legacy Pending Dev Keys (before November 2, 2026)

Before November 2, 2026, a second Dev Key stayed **Pending** until someone activated it. This state no longer exists. New Dev Keys are active as soon as you generate them.

If you had a **Pending** key on November 2, 2026, AppsFlyer canceled it automatically. Your original active key wasn't affected and remains your main Dev Key.

A canceled key stops working and no longer appears in your Dev Keys list. AppsFlyer keeps its record. To restore a canceled key, contact [hello@appsflyer.com](mailto:hello@appsflyer.com), and AppsFlyer Support will coordinate restoring it.

To rotate a key, follow the steps in [How to run two Dev Keys in parallel](#how-to-run-two-dev-keys-in-parallel).

<div data-zendesk-anchors="h_01K04ARS7NRB6H9JVPAZNXE36H=what-is-a-dev-key h_01K0BS18HAZ2QK2ADHEZAH5QNF=where-to-find-your-dev-keys h_01K04ASZEQHRAE4AVS88NMTTC4=dev-key-management h_01K09HM57MXQY4R3MCVB4KCV1G=why-you-might-need-to-change-your-dev-key h_01K1RUN2PAR6LKEY9F87VW0WQB=how-to-run-two-dev-keys-in-parallel h_01K1RUN3D74VZP6XG29MC5JY7T=important h_01K1RUN4E85WYQ7XH39ND6KZ8U=note h_01K1RUN5F96XZR8YJ40OE7LA0V=revoking-a-dev-key h_01K1RUN7H18ZBT0AL62QG9NC2X=important-1 h_01K1RUN6G07YAS9ZK51PF8MB1W=auto-revocation-reverting-and-limits h_01M59SH9GR32BNFYSTZXK6V3JM=legacy-pending-dev-keys-before-november-2-2026" />

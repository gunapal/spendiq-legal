---
title: Data Deletion — SpendIQ
description: How to delete your SpendIQ data.
---

# Delete your SpendIQ data

SpendIQ is designed so that **you stay in control of your data at all times**. All your transactions, budgets, goals, and rules are stored locally on your device — there is no SpendIQ server, no cloud backup, and no user account.

This page explains exactly what gets deleted, how, and when.

---

## 1. The simplest way: uninstall SpendIQ

Uninstalling the SpendIQ app removes **everything** that lives on your device:

- All parsed transaction records
- All budgets, goals, and savings targets
- All custom categorisation rules
- All settings and preferences
- The entire local SQLite database in the app's private sandbox

There is no recovery after uninstall. Re-installing SpendIQ starts you from a fresh, empty state.

**To uninstall on Android:**
- Long-press the SpendIQ icon → **Uninstall**, or
- Settings → Apps → SpendIQ → Uninstall

---

## 2. Deleting individual records inside the app

You don't have to delete everything. Inside SpendIQ you can:

- **Delete a transaction:** Open the transaction → tap the menu (⋮) → Delete.
- **Delete a budget:** Budgets tab → tap the budget → Delete.
- **Delete a goal:** Goals tab → tap the goal → Delete.
- **Delete a category rule:** Settings → Rules → swipe a rule → Delete.
- **Clear all data without uninstalling:** Settings → Data → **Clear All Data**.

---

## 3. Data sent to the AI Insights provider

If you have enabled the optional **AI Insights** feature with your own API key, an aggregated, privacy-filtered monthly summary of your spending may have been sent to a third-party AI service for processing (the current provider is named in our [Privacy Policy](./), Section 3.1).

Because SpendIQ does not operate a server, we cannot delete those records on your behalf. Each provider has its own retention and deletion policy:

- **Current provider (Anthropic Claude):** see [Anthropic's privacy policy](https://www.anthropic.com/legal/privacy) for retention details. To request deletion, contact Anthropic directly via the channels listed in their policy.

If we change providers in a future release, this section will be updated and an in-app notice will be shown before the change takes effect.

---

## 4. Need help, or want to request manual deletion?

Email us at **gunapal.spendiq@gmail.com** with the subject line "**Data deletion request**". We will:

1. Confirm your request within 7 working days.
2. Provide guidance for any on-device data you cannot delete yourself.
3. If you have used AI Insights, point you to the relevant provider's deletion process.

You do not need to provide any identifying information — there is no account to look up. We only need to know which platform (Android) and roughly when you used the app, so we can give the right instructions.

---

## 5. Summary

| Data type | Where it lives | How to delete |
|---|---|---|
| Transactions, budgets, goals, rules, settings | Local SQLite on your device | In-app delete, or uninstall |
| Parsed SMS metadata | Local SQLite on your device | In-app delete, or uninstall |
| AI Insights requests (if enabled) | Third-party AI provider's servers | Contact provider directly (see Section 3) |

That's it. No accounts to close, no databases to scrub server-side. Everything that's "yours" is on your phone.

---

*Last updated: 2 May 2026*

[← Back to Privacy Policy](./)

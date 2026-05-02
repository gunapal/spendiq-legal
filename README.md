# Privacy Policy for SpendIQ

**Last updated:** 2 May 2026
**Effective date:** 2 May 2026

This Privacy Policy describes how SpendIQ ("the App", "we", "us") handles information when you use the SpendIQ mobile application on Android devices.

SpendIQ is built and operated by Gunapal Sripal ("the Developer"), an individual based in Bengaluru, Karnataka, India.

If you have any questions about this Privacy Policy, contact us at: **gunapal.spendiq@gmail.com**

---

## 1. Summary (Plain English)

- **SpendIQ keeps your data on your phone.** Transactions, budgets, goals, income, and parsed SMS data are stored locally in an encrypted SQLite database on your device. We do not have a server. We do not have an account system.
- **No analytics, no advertising, no tracking.** We do not embed advertising SDKs, analytics SDKs, or crash-reporting SDKs.
- **The only optional outbound data flow is to our AI Insights provider.** If you enable AI Insights, an aggregated monthly spending summary is sent to a third-party AI service so it can generate personalised insights. Sensitive categories (e.g. medical, personal care) and any transactions you mark "private" are excluded before sending. Individual SMS content is **never** transmitted. The current provider is named in Section 3 below.
- **Uninstalling the app deletes all your data.** There is no cloud backup of your SpendIQ data; once the app is uninstalled, your data cannot be recovered.

---

## 2. Information We Process

### 2.1 SMS messages
The App requests `READ_SMS` and `RECEIVE_SMS` permissions to detect financial-transaction SMS messages from your bank, credit card, or wallet provider (e.g. HDFC, ICICI, SBI, Axis, Kotak, PayTM, PhonePe, Pluxee).

- We read SMS only to extract transaction details (amount, merchant, date, account suffix).
- Parsed transactions are stored **only on your device**.
- The original SMS body is **never** transmitted off your device by the App.
- The App does **not** read or process SMS that do not come from a recognised financial sender.

### 2.2 Transaction data
Once an SMS is parsed (or you manually enter a transaction), the following is stored locally:
- Amount
- Merchant name
- Date and time
- Bank/card identifier (last 4 digits)
- Category (auto-assigned, editable)
- Whether the transaction is marked "private" (your choice)
- Any notes you add

### 2.3 User-entered data
- Monthly income amount
- Budget amounts per category
- Spending goals (target amount, category, period)
- Custom categorisation rules
- Settings and preferences

### 2.4 Permissions
The App requests these Android permissions:
- `INTERNET` — only used for the optional AI Insights API call (if you enable it)
- `RECEIVE_SMS`, `READ_SMS` — to parse financial transactions
- `POST_NOTIFICATIONS`, `SCHEDULE_EXACT_ALARM`, `VIBRATE`, `WAKE_LOCK` — to deliver budget alerts and reminders
- `RECEIVE_BOOT_COMPLETED` — to keep alerts working after reboot

### 2.5 What we do NOT collect
- We do not collect your name, email, phone number, or contacts.
- We do not collect device identifiers (IMEI, advertising ID, MAC address, IP address).
- We do not collect location data.
- We do not collect photos, videos, audio, calendar, or files.
- We do not have a user account; you do not sign in.

---

## 3. AI Insights (Optional Third-Party Sharing)

SpendIQ includes an optional "AI Insights" feature that sends a privacy-filtered summary of your spending to an AI service to generate personalised monthly insights.

- **Opt-in.** AI Insights is disabled by default and only runs when you explicitly enable it in Settings.
- **What is sent.** A privacy-filtered, aggregated payload containing: month label, total spend, total income (rounded), category-level totals, top 10 merchant names with totals, goal progress, and weekday vs. weekend averages.
- **What is NOT sent.** Individual transactions, raw SMS text, account numbers, dates of specific transactions, or any merchant tied to a sensitive category (medical, personal care, adult content) or marked "private."
- **How it travels.** Directly from your device to the AI Insights provider over HTTPS (TLS 1.2+).
- **Rate-limited.** The App enforces a maximum of 5 AI Insights calls per month.

You can disable AI Insights at any time from Settings; doing so stops all outbound data transmission.

### 3.1 Current AI Insights provider

> **Update this subsection if the provider changes. The rest of Section 3 stays as-is.**

At the date this policy was last updated, AI Insights is powered by **Anthropic's Claude API** (`https://api.anthropic.com`). When this feature is enabled, you supply your own Anthropic API key, and the request goes directly from your device to Anthropic. SpendIQ does not operate a server in the middle.

Anthropic processes the data subject to their own privacy policy and terms: https://www.anthropic.com/legal/privacy. The Developer has no control over Anthropic's processing.

If we change the provider in a future version (for example, switching to a self-hosted model or a different vendor), this section will be updated and you will see an in-app notice before the new provider is used.

---

## 4. Data Storage and Security

- All SpendIQ data is stored in a local SQLite database on your device, in the App's private storage directory, which is sandboxed by Android.
- Data in transit to the AI Insights provider (when AI Insights is enabled) is sent over HTTPS (TLS 1.2+).
- We do not maintain backups, and we cannot recover your data if you uninstall the App.

---

## 5. Data Retention and Deletion

- All your data lives on your device and is retained for as long as the App is installed.
- To delete all your data, uninstall the App. Uninstalling permanently deletes the SQLite database, including all parsed transactions.
- Within the App, you can delete individual transactions, budgets, goals, or rules at any time.
- The AI Insights provider's retention of those requests is governed by their own policies (see Section 3.1 for the current provider).

---

## 6. Children's Privacy

SpendIQ is not directed at children under 18. We do not knowingly collect data from minors. If a parent or guardian believes a minor has used the App, contact us and we will provide guidance on uninstalling.

---

## 7. Your Rights

Because SpendIQ does not collect data on a server, you have full control:
- **Access:** Open the App; all your data is shown in the UI.
- **Deletion:** Delete individual records inside the App, or uninstall to delete everything.
- **Portability:** Future versions will offer CSV export. Until then, you can request guidance via email.

If you are an EU/EEA, UK, or California resident, you may have additional rights under the GDPR / UK GDPR / CCPA. Because we do not collect data centrally, most of these rights are exercised by interacting with the App directly. Email us with any specific request.

---

## 8. Changes to This Policy

We may update this Privacy Policy from time to time. Material changes will be communicated via an in-app notice and an updated "Last updated" date above. Continued use after an update constitutes acceptance.

---

## 9. Contact

Gunapal Sripal
Bengaluru, Karnataka, India
Email: **gunapal.spendiq@gmail.com**

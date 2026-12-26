---
name: "site-legal-check"
description: "Find legal and compliance gaps on a website or app: privacy, cookies, terms, refunds, accessibility, reviews, claims, image rights. Use for \"will my site get sued\", GDPR, DPDP or policy pages."
---

# Site legal check

Find the legal gaps in a site, fix what is a code or copy problem, and prepare drafts for the rest. This is issue-spotting, not legal advice. Say so once, and recommend a lawyer for the cases listed at the end.

A policy that does not match what the site does is worse than none, because it is a false statement. So look at real behaviour first and write second.

## 1. Establish the facts

Get these from the code and the site, and ask only for what is left:

- Who runs it: a person or a company, and where they are based
- Where the users are, which often decides the law more than where the owner is
- What is sold, if anything: goods, digital products, subscriptions, or nothing
- Whether children are likely users
- Whether it handles health, financial, biometric or other sensitive data

Never invent a company name, address, registration number, contact or refund term. Leave a visible `[TO FILL: ...]` and list each one in the report.

## 2. Look up the law

Laws and dates change, so search for the current position for each relevant country and cite official or law-firm sources. Do not rely on memory. Common starting points:

- **India:** Digital Personal Data Protection Act 2023 and Rules 2025. The rules were notified in November 2025, with the main notice, consent and user-rights duties due from mid-May 2027. Check for changes to that date. Also check the Consumer Protection (E-Commerce) Rules and existing IT Act rules.
- **EU and UK:** GDPR and UK GDPR, ePrivacy cookie rules, consumer law, European Accessibility Act
- **US:** FTC rules on reviews and advertising, ADA accessibility claims, state privacy laws such as California's, COPPA for children

Mark each requirement as in force, coming with a date, or good practice. Do not present good practice as law.

## 3. Map the data

Build this table from the code: forms, database fields, cookies, local storage, analytics, embeds, logs, and every third-party API, including AI model providers.

| Data | Collected where | Why | Sent to | Kept how long |
|---|---|---|---|---|

It drives the policy, the cookie decision and the clean-up.

## 4. Run the checks

### Privacy
1. **Privacy policy** matches the data map, names the processors and gives a contact.
2. **Only necessary data.** Flag every field without a clear use. Removing a field is the cheapest compliance fix there is.
3. **Analytics.** Check what loads and what it sends. Consider a cookieless option.
4. **Third-party embeds.** Videos, maps, fonts and chat widgets can send visitor data on load. Use click-to-load or privacy modes.
5. **Cookie policy** listing the real cookies.
6. **Cookie consent, only if needed.** Strictly necessary cookies generally do not need it. If it is needed, non-essential scripts must stay blocked until the user agrees, and declining must be as easy as accepting. Verify in the network tab: a banner over scripts that already ran does nothing.
7. **Form consent.** Marketing boxes are separate and unticked. Do not force consent for something the service needs anyway; explain it instead.
8. **Access and deletion.** Users can get and delete their account and data, and deletion reaches the third parties where required.

### Terms and selling
9. **Terms** that fit the actual service.
10. **Refund policy** if anything is sold, consistent with mandatory consumer rights, which a policy cannot remove. Show full prices, renewals and how to cancel before payment.
11. **Business details** as local law requires.

### Honesty
12. **Reviews and testimonials.** Remove any that are invented, including placeholder ones left by AI. Ask the user to confirm the source of the others. Never write replacements.
13. **Claims.** List each "#1", "trusted by 10,000+", "guaranteed", "bank-level security", customer logo and compliance badge. Keep it with evidence, reword it to something provable, or remove it.

### Rights in content
14. **Images, fonts, icons, music, copy and code.** Record the source and licence. Being found through image search is not a licence. Check brand and name use too, and whether open-source licences need attribution.

### Accessibility
Measure against WCAG 2.2 AA, which many laws refer to directly or through earlier versions.

15. **Alt text** describes meaningful images, and is empty for decorative ones.
16. **Contrast** 4.5:1 for normal text, 3:1 for large text and controls.
17. **Forms** have labels, clear errors, a visible focus state and full keyboard use.
18. **Buttons and links** say what they do.

Automated tools catch only part of this, so also tab through the main flow. Do not suggest an accessibility overlay widget as the fix.

### Anything else
19. **Special cases:** children, AI-generated advice or content, user uploads, email marketing, health or money topics, selling across borders.

## 5. Fix and draft

- Fix code and copy issues directly: consent logic, embeds, labels, alt text, unused fields.
- Remove false claims only after showing the list, since the user may have proof.
- Draft policies in plain language from the data map. Mark them as drafts and put `[TO FILL]` wherever a fact is missing. Do not copy another site's policy.

## Report

- **Highest risks first:** the issue, why it matters, the fix, and the rule with a source
- **Fixed**
- **Drafted, needs your review**, with every `[TO FILL]`
- **Needs a lawyer**
- **Not checked**

Send the user to a lawyer when the site handles children's, health or financial data, takes investment, holds other people's money, has received a legal notice or had a data breach, or sells at scale in several countries.

Never say the site is compliant or cannot be sued.
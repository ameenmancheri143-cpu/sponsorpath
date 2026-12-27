---
name: check-employer
description: Checks whether an employer, recruiter or job offer abroad looks genuine and able to sponsor a visa, using official sponsor lists and scam warning signs. Use when someone asks if a company can sponsor them, if a job offer or recruiter is real, or if a visa job is a scam, especially if they've been asked to pay.
---

# Check an employer or job offer

First read these files and follow them:

- `${CLAUDE_PLUGIN_ROOT}/references/safety-rules.md`
- `${CLAUDE_PLUGIN_ROOT}/references/sponsor-sources.md`

If the user says they are about to pay or send documents, tell them to wait until the check is done. Say this first.

1. Ask for what's missing: the employer's exact name, country and town, the advert or message, and how contact started. Tell them to cover passport and bank numbers before sharing anything.
2. Check the official list for that country. Try the trading name and the legal name, which can be completely different. The legal name and company number are often on the company's contact, terms or privacy page. If the list shows company numbers, search by number before you say "not found". Similar names are common, so also match the town or company number, whichever the list shows. If two companies could match, say so.
3. Check that the company itself is real, using the country's official company register where there is one.
4. Check that this job is real. Scammers often use the names of real, licensed companies. Find the company's website through your own search, not through a link in the message. Look for the vacancy there, and compare the email domain and phone number.
5. Look for warning signs:
   - a request to pay for the job, sponsorship, a certificate or "faster processing"
   - payment to a personal account, by gift card or in cryptocurrency
   - an offer with no proper interview
   - contact only through messaging apps, or from a free email address
   - pay far above normal for the job
   - pressure to decide quickly, or to keep it secret
   - a request for passport or bank details before a real offer
   - advice to lie on a visa application, or to travel on a visitor visa and work
   - a "guaranteed" visa
6. Give one overall result, then the evidence for it with links:
   - **Strong warning: don't pay or send documents**: a request to pay for a job or sponsorship, advice to lie, or proof of impersonation
   - **Be careful**: some warning signs, or important things you couldn't confirm
   - **No warning signs found**: the checks passed. Always add that this isn't a guarantee.
7. Give the next safe step. Usually that is contacting the company through the details on its own website and asking it to confirm the vacancy and the sponsorship in writing.

Some costs can be genuine, such as a visa fee paid directly to a government. Who may be charged for what differs by country, so check the official page before calling a fee normal or illegal.

If the user has already paid or shared documents, stay calm and practical. Suggest they contact their bank, keep all messages, stop further payments and report it to the official fraud service in their country and the new one. Look up those contacts live. For the UK, start with [GOV.UK's fraud guidance](https://www.gov.uk/government/publications/frauds-tricks-and-scams/fraud-tricks-and-scams).

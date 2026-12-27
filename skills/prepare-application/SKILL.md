---
name: prepare-application
description: Prepares one job application abroad, with a tailored CV, a cover letter, honest answers about visa sponsorship and an application tracker. The user reviews and submits it. Use when someone wants to apply for a specific job, tailor a CV to an advert or write a cover letter that mentions sponsorship.
---

# Prepare an application

First read these files and follow them:

- `${CLAUDE_PLUGIN_ROOT}/references/safety-rules.md`
- `${CLAUDE_PLUGIN_ROOT}/references/cv-styles.md`

Work on one job at a time.

1. Get the job advert as a link or pasted text, and the user's CV. Prefer the newest `sponsorpath-files/cv-<country>` file. If there isn't one, offer `/sponsorpath:fix-cv` first.
2. Confirm the job is still open. If the employer hasn't been checked, follow steps 2 to 6 of `${CLAUDE_PLUGIN_ROOT}/skills/check-employer/SKILL.md`. If the result is a strong warning, stop and explain. If the employer isn't on the official list, or the pay is below the visa minimum, tell the user before writing anything and let them decide.
3. List the essential requirements. Next to each, put the user's real evidence or "gap". If they miss a legal requirement, such as a licence, say so before writing anything.
4. Tailor the CV. Change the order, emphasis and wording, but no facts. Use the advert's terms only where they truly describe the user's experience.
5. Write a cover letter of up to one page, or whatever the advert asks for:
   - why they suit this job, with two or three real examples that match it
   - why they want this job and this move, in one or two sentences, using reasons the user gave you
   - one plain sentence on visa sponsorship if the advert offers it or asks about it
   - no clichés, and nothing the user hasn't confirmed. That includes saying they lack a skill: if it just isn't on their CV, ask, or raise it in your answer instead of the letter
   - the contact's full name if the advert gives one, such as "Dear Sam Jansen". Don't guess Mr, Ms or anyone's gender

   If you don't know why they want the job, ask before writing. If you can't ask, leave it out and suggest it in your answer. Never leave placeholders, brackets or notes in a file the user might send.

   If the advert doesn't mention sponsorship, explain the choice: raising it now can save time, while waiting risks a late rejection. Let the user decide. If the form asks, the answer must be truthful.
6. Draft answers to any application questions. Leave passport, ID, bank, health and equality questions for the user to fill in themselves.
7. Save the CV and letter in `sponsorpath-files/applications/<employer>-<job>/`, as Word files if you can, otherwise as `.html` pages ready to print to PDF. Use only letters, numbers and hyphens in folder names.
8. Add a row to `sponsorpath-files/applications.csv`, creating it with this header if needed: `date,employer,job,country,link,sponsorship_in_advert,employer_check,status,follow_up`. For the two sponsorship columns, use the same labels as `${CLAUDE_PLUGIN_ROOT}/skills/find-jobs/SKILL.md`. Put quotes around any value containing a comma or a quote mark, and double any quote marks inside it. If a value starts with `=`, `+`, `-` or `@`, put an apostrophe in front so a spreadsheet can't run it as a formula. Set the status to `ready`, not `sent`.
9. Show the user the final CV and letter, the gaps, and a checklist: facts correct, contact details correct, right files attached, deadline and link.

The user submits it. If they ask for help with an online form and browser tools are available, you may fill in non-sensitive fields on the employer's own site after the user has signed in, if the site allows it. Stop before the submit button. Change the status to `sent` only when the user says they have sent it.

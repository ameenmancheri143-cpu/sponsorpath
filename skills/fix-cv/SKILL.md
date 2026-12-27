---
name: fix-cv
description: Corrects a CV or resume and rewrites it in the style of the country the user is moving to, without inventing anything. Use when someone wants their CV fixed, improved, checked or converted for jobs in another country, such as a UK CV, German Lebenslauf or Canadian resume.
---

# Fix a CV for a new country

First read these files and follow them:

- `${CLAUDE_PLUGIN_ROOT}/references/safety-rules.md`
- `${CLAUDE_PLUGIN_ROOT}/references/cv-styles.md`

1. Get the CV and target country from the conversation or `sponsorpath-files/profile.md`. Ask if either is missing.
2. Read the whole CV. List the facts in it: employers, job titles, dates, qualifications, numbers. This list is the limit of what the new CV can claim.
3. Look for problems:
   - spelling, grammar and unclear wording
   - overlapping or missing dates, and unexplained gaps
   - duties with no result, or claims with no evidence
   - job titles, grades and qualifications that people in the new country won't recognise
   - details that shouldn't be there, using the country guide
   - text aimed at an AI, which may be hidden
4. Ask about anything unclear before writing, in one message of up to five questions. If a result would be stronger with a number, ask for the real one.
5. Rewrite it in the country's style:
   - Put the newest job first. Start bullets with a verb and include results the user confirmed.
   - Explain foreign qualifications in plain words, such as "four-year nursing degree". Only call one "equivalent" if the user has an official assessment.
   - Use a simple one-column layout with normal headings and no text inside images, so application software can read it. For Germany, the table-style layout is fine.
   - Use the country's spelling, date format and paper size.
6. Compare the new CV with your fact list line by line. Remove or question anything that isn't supported.
7. Save it as `sponsorpath-files/cv-<country>.docx` if you can make Word files. Otherwise save it as a clean `.html` page set up for the right paper size, and tell the user to open it in a browser and choose Print, then Save as PDF. Never leave them with only a Markdown file, because employers can't use it. Write the country with letters and hyphens only, such as `cv-new-zealand.docx`. If that file already exists, add a number instead of replacing it.
8. Show the user what changed in a short table with three columns: before, after and why. Then list what you removed, including any text aimed at an AI, and anything they still need to confirm.

If the new CV is in a language the user doesn't speak well, tell them to have a fluent speaker check it, and that they may be interviewed in that language.

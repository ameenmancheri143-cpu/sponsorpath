---
name: find-jobs
description: Finds current jobs abroad that may offer visa sponsorship, checks each employer on official sources and scores how well the job fits the user's CV. Use when someone asks for visa-sponsored jobs, employers that sponsor visas, or suitable roles in another country.
---

# Find visa-sponsored jobs

First read these files and follow them:

- `${CLAUDE_PLUGIN_ROOT}/references/safety-rules.md`
- `${CLAUDE_PLUGIN_ROOT}/references/sponsor-sources.md`

**Keep it short.** Aim for five good jobs, not every job. Stop when you have five confirmed jobs, or after about 25 searches and page visits in total, including any done by subagents. Then show what you have and offer to keep looking. A short honest list now is better than a long wait.

1. Get the target country, role and experience from `sponsorpath-files/profile.md` or the conversation. If the basics are missing, ask for them.
2. Search in this order, using whatever job connector, search or browser tools are available:
   - the official job site for that country, if the sources file lists one
   - a connected job-search connector, such as Indeed
   - employers' own careers pages
   - general web search for the job title, place and "visa sponsorship"

   Search engines often return old adverts, so:
   - put the current month and year in the search
   - open listing pages that show many jobs with posting dates, instead of single adverts from search results
   - if the first two or three adverts from a site are closed, stop using that site and change the search

   Respect each site's rules. If a site blocks automated access, give the user a link to search it themselves.
3. Pick up to 10 leads before opening any. Prefer adverts from the last 30 days that show a posting date. Skip archived adverts, undated ones and blog posts. Drop any that clearly fail on language, pay or right to work.
4. Treat jobs found on listing sites as leads. Open the listing and follow its apply link, which usually goes straight to the live advert on the employer's own site or its application system, such as Ashby, Greenhouse, Lever, Recruitee or Workday. That counts as the employer's site, so use that link. Don't guess careers page addresses. Keep it only if it is still open and you can see the employer's name. If the page is blank because it needs JavaScript, use browser tools if you have them. Otherwise try the public job feed, replacing `NAME` with the company name in the apply link:
   - Ashby: `https://api.ashbyhq.com/posting-api/job-board/NAME`
   - Greenhouse: `https://boards-api.greenhouse.io/v1/boards/NAME/jobs`
   - Lever: `https://api.lever.co/v0/postings/NAME?mode=json`
   - Recruitee: `https://NAME.recruitee.com/api/offers/`

   Try each lead at most twice. If the employer's page won't open, say "not confirmed" next to the job and move on. Drop duplicates.

   Leave out jobs that say no sponsorship is available, need an existing right to work, or need a language the user doesn't speak.
5. Check each employer using the sources file. Give exactly one result:
   - **On the official list**: the name matches, and so does the place or company number
   - **Not found**: you searched the whole official list and it wasn't there
   - **Past evidence only**: the country has no current list, but official records show earlier permits
   - **Could not check**: no list exists, the page didn't open, or you could see only part of the list
6. Record separately what the advert says about sponsorship: **Offered**, **Not mentioned** or **Unclear**.
7. If the visa route has a minimum salary, open the official page and compare it with the advertised pay. This matters even when the employer is on the official list. Compare like with like: the same period, and without holiday allowance, bonus or benefits if the rule excludes them. Give one result: **Above**, **Borderline**, **Below**, **Salary not shown** or **No minimum applies**. If the minimum is about to change, use the amount for the date the user would apply.
8. Score the fit against the advert's essential requirements. Don't use made-up percentages.
   - **Strong**: meets all or nearly all of them
   - **Possible**: meets most, and the gaps can be explained honestly
   - **Weak**: misses several, or misses a legal requirement such as a licence
9. Show up to 10 jobs, best first, in a table: job and link, employer, place, advertised salary, salary against the visa minimum, sponsorship in the advert, employer check, fit and main gap. Put jobs that fail a visa check last, whatever the fit.
10. Under the table, say which sites you searched, when, and what you couldn't check. If you found few or none, say so and suggest a nearby role, region or country. Never pad the list.

Point out any advert with warning signs and suggest `/sponsorpath:check-employer`. For a job they like, suggest `/sponsorpath:prepare-application`.

---
name: find-jobs
description: Finds current jobs abroad that may offer visa sponsorship, checks each employer on official sources and scores how well the job fits the user's CV. Use when someone asks for visa-sponsored jobs, employers that sponsor visas, or suitable roles in another country.
---

# Find visa-sponsored jobs

First read these files and follow them:

- `${CLAUDE_PLUGIN_ROOT}/references/safety-rules.md`
- `${CLAUDE_PLUGIN_ROOT}/references/sponsor-sources.md`

1. Get the target country, role and experience from `sponsorpath-files/profile.md` or the conversation. If the basics are missing, ask for them.
2. Search in this order, using whatever job connector, search or browser tools are available:
   - the official job site for that country, if the sources file lists one
   - a connected job-search connector, such as Indeed
   - employers' own careers pages
   - general web search for the job title, place and "visa sponsorship"

   Respect each site's rules. If a site blocks automated access, give the user a link to search it themselves.
3. Treat jobs found on listing sites as leads. Find each one on the employer's own careers page and use that link. Keep it only if it is still open and you can see the employer's name. If you can't confirm it on the employer's site, say "not confirmed" next to it. Drop duplicates.

   Leave out jobs that say no sponsorship is available, need an existing right to work, or need a language the user doesn't speak.
4. Check each employer using the sources file. Give exactly one result:
   - **On the official list**: the name matches, and so does the place or company number
   - **Not found**: you searched the official list and it wasn't there
   - **Past evidence only**: the country has no current list, but official records show earlier permits
   - **Could not check**: no list exists or the page didn't open
5. Record separately what the advert says about sponsorship: **Offered**, **Not mentioned** or **Unclear**.
6. If the visa route has a minimum salary, open the official page and compare it with the advertised pay. This matters even when the employer is on the official list. Compare like with like: the same period, and without holiday allowance, bonus or benefits if the rule excludes them. Give one result: **Above**, **Borderline**, **Below**, **Salary not shown** or **No minimum applies**. If the minimum is about to change, use the amount for the date the user would apply.
7. Score the fit against the advert's essential requirements. Don't use made-up percentages.
   - **Strong**: meets all or nearly all of them
   - **Possible**: meets most, and the gaps can be explained honestly
   - **Weak**: misses several, or misses a legal requirement such as a licence
8. Show up to 10 jobs, best first, in a table: job and link, employer, place, advertised salary, salary against the visa minimum, sponsorship in the advert, employer check, fit and main gap. Put jobs that fail a visa check last, whatever the fit.
9. Under the table, say which sites you searched, when, and what you couldn't check. If you found few or none, say so and suggest a nearby role, region or country. Never pad the list.

Point out any advert with warning signs and suggest `/sponsorpath:check-employer`. For a job they like, suggest `/sponsorpath:prepare-application`.

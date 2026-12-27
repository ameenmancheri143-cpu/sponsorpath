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
3. Open each advert. Keep it only if it is still open and you can see the employer's name. Drop duplicates. If an advert says no sponsorship is available, leave it out.
4. Check each employer using the sources file. Give exactly one result:
   - **On the official list**: the name matches, and so does the place or company number
   - **Not found**: you searched the official list and it wasn't there
   - **Past evidence only**: the country has no current list, but official records show earlier permits
   - **Could not check**: no list exists or the page didn't open
5. Record separately what the advert says about sponsorship: **Offered**, **Not mentioned** or **Unclear**.
6. Score the fit as Strong, Possible or Weak against the advert's essential requirements. Name the evidence and the biggest gap. Don't use made-up percentages.
7. Show up to 10 jobs, best first, in a table: job and link, employer, place, salary as advertised, sponsorship in the advert, employer check, fit and main gap.
8. Under the table, say which sites you searched, when, and what you couldn't check. If you found few or none, say so and suggest a nearby role, region or country. Never pad the list.

Point out any advert with warning signs and suggest `/sponsorpath:check-employer`. For a job they like, suggest `/sponsorpath:prepare-application`.

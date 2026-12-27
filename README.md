# SponsorPath

A Claude plugin for people moving abroad for work. It rewrites your CV in your new country's style, looks for jobs that may offer visa sponsorship, checks employers against official government lists and prepares honest applications for you to send.

## Install

```
claude plugin marketplace add ameenmancheri143-cpu/sponsorpath
claude plugin install sponsorpath@sponsorpath
```

Then start Claude and type `/sponsorpath:start`.

## What it can do

| Type this | What happens |
|---|---|
| `/sponsorpath:start` | Reads your CV, asks where you want to go and tells you about likely barriers |
| `/sponsorpath:fix-cv` | Corrects your CV and rewrites it for the new country, showing every change |
| `/sponsorpath:find-jobs` | Finds open jobs, checks each employer and shows how well you fit |
| `/sponsorpath:check-employer` | Checks if an employer can sponsor you and looks for scam warning signs |
| `/sponsorpath:prepare-application` | Writes a tailored CV and cover letter for one job and tracks it |

You can also just ask, for example: "Fix my CV for nursing jobs in Ireland."

## Countries

There are built-in guides for the United Kingdom, Ireland, the Netherlands, Germany, Canada, Australia, New Zealand and the United States. For other countries, it looks for official sources while you wait.

Not every country publishes a list of sponsors. When there isn't one, SponsorPath says so instead of guessing.

## What it won't do

- Invent experience, skills or qualifications
- Submit applications, send messages or pay for anything
- Ask for your passport number, bank details or passwords
- Promise you a job or a visa

## Your data

The plugin has no server and collects nothing. It saves its files in a `sponsorpath-files` folder on your computer. Your CV is processed by Claude under your own Claude account and its privacy settings. If Claude searches the web or uses a connector you've added, those services see the search.

## Please note

SponsorPath gives general information, not immigration or legal advice. Visa rules change often, and AI can make mistakes. Check the official government page before you decide anything, and read every application before you send it.

**Never pay anyone for a job offer or a sponsorship certificate.**

## Requirements

Claude Code with web search. Browser access helps a lot, because some official sponsor lists are too long for the normal page reader. Without it, SponsorPath may ask you to search a list yourself. No API keys are needed.

## License

MIT

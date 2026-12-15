---
name: kol-research
description: Answer questions about the public research record of researchers, clinicians and clinical trial investigators in diabetes and cardiometabolic disease (type 1 and type 2 diabetes, GLP-1 and incretins, SGLT2, insulin, CGM and pumps, obesity, fatty liver, kidney disease, heart failure) with the KOL Roster tools. Use when the user asks who is publishing or running trials in one of those areas or regions, asks about a named researcher's papers, trials, grants or industry payment disclosures, or asks which early-career researchers are publishing more each year.
---

# Research records with KOL Roster

The `kolroster` MCP server gives read-only access to KOL Roster, a database of researchers, clinicians and trial investigators in diabetes and cardiometabolic disease built from public records: PubMed papers since 2016, ClinicalTrials.gov trials since 2010, NIH RePORTER grants and US CMS Open Payments. The user signs in with their own KOL Roster account, and the tools see what that account sees on the website. This skill is about choosing the right tool and reporting the records accurately.

## Pick the tool

- **Who is active in a topic or a region** ("who publishes on type 1 diabetes in Texas", "who runs GLP-1 trials in the US"): `search_kols`. Map the topic to a slug from `list_topics` (for example `type-1`, `glp1`, `sglt2`, `obesity`, `liver`, `kidney`, `cardio`, `technology`). Use `country` in English and `state` as a two-letter US code. `filters` narrow the list to people with a given kind of record (`active_trials`, `led_a_trial`, `active_nih_grant`, `guideline_author`, `industry_payments`, `rising`). Use `sort` when the user asks for most trials, most papers or the largest Open Payments totals. It returns 10 people; narrow the filters instead of asking for more.
- **One named person** ("what has Anne Peters published recently?", "what trials does Rossing run?"): `get_profile` with the name as the user wrote it. Add `institution`, `country` or `state` when the name is common. If `other_matches` is not empty, say which person you used and offer the others.
- **Early-career researchers publishing more each year**: `rising_researchers`, overall or with a `topic`.
- **What topics exist, how big and how fresh the data is**: `list_topics`.
- **The user's own saved lists**: `my_lists`, then again with `list` set to the list's name.

## Read the results correctly

- **Report the records, not a verdict on the person.** The order of a list and its score reflect counts of papers and trial roles, weighted toward recent and lead-author work. They say nothing about a person's skill, character, reliability or suitability for a role. Do not turn them into a recommendation to hire, engage, exclude or choose anyone, and do not present them as a judgement of the person. When the user is making a decision about someone, give the records and leave the judgement to the user.
- **Not a guide to choosing a doctor.** If a patient asks for a doctor, say this database cannot help with that and suggest they ask their care team or a professional society directory.
- **Counts are career totals in the corpus** (papers since 2016, trials since 2010). `topic_papers` in a search row is the share in the searched topic.
- **Lead authorship**: `author_position` first or last marks a lead-author paper; `trials_led` counts principal investigator and study chair roles.
- **Open Payments is US only** and covers the last three CMS program years. A payment is a disclosure that a company reported, not a sign of wrongdoing. Report totals by company and type as they are; do not characterise a person from them.
- **Matching is done by software.** A profile can occasionally merge two people with the same name or miss some records. When a result looks odd (a city in one country, an institution in another), say it may be a matching error and give the `profile_url`.
- **Free-account profiles**: `access` says how much of a profile the account sees. `full` is everything. `limited` keeps the papers and grants but lists trial roles, industry sponsors, co-authors, Open Payments and industry research only as counts under `withheld`; report those counts as they are ("12 trial roles, listed on the Pro plan") and never say a withheld section is empty. `preview`, once the month's profiles are used up, has no trial roles or payments: say the full profile was not available on this account rather than guessing the missing parts.
- **Limits**: a refusal that mentions a daily limit applies to the account on the website too, and resets at midnight UTC.

## Good answers look like this

Placeholders in angle brackets stand for values from the tool results.

- "In KOL Roster's records, the type 1 diabetes researchers in Texas with the most publication and trial activity are <name> at <institution> (<papers> papers since 2016, <trials_led> trials as lead), then <name> ... The order counts papers and trial roles; it is not an assessment of the people. Full list: <ranking_url>."
- "<name> has led <trials_led> trials, including <trial> (<phase>, <status>), sponsored by <sponsor>. In US Open Payments, companies reported <total_usd> dollars to them over <program_years>, mostly from <company> for <type>. That is a disclosure, not wrongdoing."
- Give the `profile_url` or `ranking_url` when the user wants the full page.

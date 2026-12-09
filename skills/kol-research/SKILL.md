---
name: kol-research
description: Answer questions about key opinion leaders, researchers, clinicians and clinical trial investigators in diabetes and cardiometabolic disease (type 1 and type 2 diabetes, GLP-1 and incretins, SGLT2, insulin, CGM and pumps, obesity, fatty liver, kidney disease, heart failure) with the KOL Roster tools, and report the rankings honestly. Use whenever the user asks who the experts or KOLs are in one of those areas or regions, wants a shortlist for an advisory board, speaker program or trial sites, asks about a named researcher's papers, trials or industry payments, or wants the rising names in a field.
---

# KOL research with KOL Roster

The `kolroster` MCP server gives read-only access to KOL Roster, a database of researchers, clinicians and trial investigators in diabetes and cardiometabolic disease built from public records: PubMed papers since 2016, ClinicalTrials.gov trials since 2010, and US CMS Open Payments. The user signs in with their own KOL Roster account, and the tools see what that account sees on the website. This skill is about choosing the right tool and reporting what it says honestly.

## Pick the tool

- **Who leads a topic or a region** ("top type 1 diabetes researchers in Texas", "GLP-1 trial leaders in the US"): `search_kols`. Map the topic to a slug from `list_topics` (for example `type-1`, `glp1`, `sglt2`, `obesity`, `liver`, `kidney`, `cardio`, `technology`). Use `country` in English and `state` as a two-letter US code. Add `filters` for the job:
  - trial sites or investigators: `active_trials`, `led_a_trial`
  - speaker or advisor vetting: `industry_payments`
  - new names: `rising`
  Use `sort` when the user asks for most trials, most papers or the most industry payments. It returns the top 10; narrow the filters instead of asking for more.
- **One named person** ("tell me about Anne Peters", "what trials does Rossing run?"): `get_profile` with the name as the user wrote it. Add `institution`, `country` or `state` when the name is common. If `other_matches` is not empty, say which person you used and offer the others.
- **Early-career researchers growing fastest**: `rising_researchers`, overall or with a `topic`.
- **What topics exist, how big and how fresh the data is**: `list_topics`.
- **The user's own saved lists** ("who is on my advisory board list?"): `my_lists`, then again with `list` set to the list's name.

## Read the results correctly

- **The score measures activity, not quality.** It weighs papers and trial roles, favouring recent and lead-author work. It is not a measure of clinical skill or reputation, and it is never a guide to choosing a doctor. If a patient asks for a doctor, say so plainly and suggest they ask their care team or a professional society directory.
- **Counts are career totals in the corpus** (papers since 2016, trials since 2010). `topic_papers` in a search row is the share in the searched topic.
- **Lead authorship**: `author_position` first or last marks a lead-author paper; `trials_led` counts principal investigator and study chair roles.
- **Open Payments is US only** and covers the last three CMS program years. A payment is a disclosure that a company reported, not a sign of wrongdoing. Report totals by company and type as they are; do not characterise a person from them.
- **Matching is done by software.** A profile can occasionally merge two people with the same name or miss some records. When a result looks odd (a city in one country, an institution in another), say it may be a matching error and give the `profile_url`.
- **Free-account profiles**: `access` says how much of a profile the account sees. `full` is everything. `limited` keeps the papers, ranks and grants but lists trial roles, industry sponsors, co-authors, Open Payments and industry research only as counts under `withheld`; report those counts as they are ("12 trial roles, listed on the Pro plan") and never say a withheld section is empty. `preview`, once the month's profiles are used up, has no ranks, scores, trial roles or payments: say the full profile was not available on this account rather than guessing the missing parts.
- **Limits**: a refusal that mentions a daily limit applies to the account on the website too, and resets at midnight UTC.

## Good answers look like this

Placeholders in angle brackets stand for values from the tool results.

- "The most active type 1 diabetes researchers in Texas in KOL Roster are <name> at <institution> (<papers> papers since 2016, <trials_led> trials as lead), then <name> ... These rankings count publication and trial activity; they are not a judgement of clinical skill. Full ranking: <ranking_url>."
- "<name> has led <trials_led> trials, including <trial> (<phase>, <status>), sponsored by <sponsor>. In US Open Payments, companies reported <total_usd> dollars to them over <program_years>, mostly from <company> for <type>. That is a disclosure, not wrongdoing."
- Give the `profile_url` or `ranking_url` when the user wants the full page.

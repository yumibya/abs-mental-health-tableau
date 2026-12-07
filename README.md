# Mental health in Australia: who is affected, and who is not reached?

An interactive Tableau dashboard built from the ABS National Study of Mental Health and Wellbeing 2020–22 (people aged 16–85).

**[View the live dashboard on Tableau Public](https://public.tableau.com/app/profile/yu.mi.buon.ya4762/viz/MentalHealth_AU_2020-2022/MentalhealthinAustralia)**

<img width="2398" height="4798" alt="Mental health in Australia" src="https://github.com/user-attachments/assets/7f2cb940-354c-4733-bcc0-ebaa2889f8d1" />

## Questions the dashboard answers
- Who has a 12-month mental disorder, by sex and age?
- Which life circumstances go with higher rates?
- How severe is psychological distress across age groups?
- Who consulted a health professional?
- Who gets help after suicidal thoughts or plans?
- What help is still needed, and was the need met?

## Key findings
Each finding below is descriptive. "Larger than the margin of error" means the 95% intervals do not overlap.

**Who is affected**
- 21.5% of people aged 16–85 had a mental disorder in the last 12 months.
- Women were higher than men in all 7 age bands. The gap is larger than the margin of error in 5 of 7 (not at 55–64 or 75–85). The peak is women aged 16–24 at 45.5%, against 32.4% for men.
- The rate is about 7 times as high at ages 16–24 (38.8%) as at ages 75–85 (5.4%).
- Of 35 life-circumstance groups, 21 differ from the overall rate (16 higher, 5 lower). The highest are bisexual people (64.4%, about 3 times the overall rate), gay or lesbian people (42.8%), people who have ever been without a permanent place to live (39.1%), unemployed people (36.1%) and group households (34.9%).
- Area and disadvantage do not separate groups: all 8 groups (Major Cities, Inner and Outer Regional, and the five disadvantage quintiles) overlap the overall rate.

**How severe**
- High or very high psychological distress is most common in women aged 16–24 (34.2%, against 18.0% for men) and falls with age. By 75–85 the two sexes are close (10.8% and 9.5%).

**Who is not reached**
- 45.1% of people with a disorder consulted a health professional, so about 2.3 million (54.8%) did not.
- Men consulted less than women (36.4% vs 51.1%), a gap larger than the margins of error (±4.6 and ±4.3).
- Even at ages 16–34, 53.8% of people with a disorder did not consult.
- Among people with suicidal thoughts or plans, women were more likely than men to have used a health service (50.4% vs 37.6%). Confiding in someone was similar (51.4% vs 48.3%, intervals overlap). Confiding falls with age: 63.3% at 16–34, against 33.8% at 65–85.

**What help is still needed**
- Counselling is the most-needed help (1,553.2k people). 65.7% had the need fully met, so about 531k people (34.2%) got it only partly or not at all.
- Medication is the best-met need (85.2% fully met).
- Practical supports are the least met: 75.1% of people needing housing or money help, 62.6% needing social intervention and 56.4% needing help to meet people for support got none at all. These groups are smaller (271k, 465k and 301k people).

## Implications (my reading, for discussion)
These are interpretations of descriptive data, not causal conclusions.
- Men are the clearest engagement gap: the consultation difference is larger than the margin of error.
- Young adults combine the highest prevalence with a majority not consulting, so they are a priority for outreach.
- The least-met needs are practical and social, not clinical. Services focused on treatment alone may miss them.
- Counselling has the largest absolute shortfall, so capacity and access there matter most in numbers.
- Groups with the highest rates (for example bisexual, gay or lesbian and transgender people, unemployed people, and people who have experienced homelessness) are candidates for targeted, inclusive outreach.

## Limitations
- Cross-sectional survey: every pattern is an association, not a cause.
- Published tables are aggregated, so I cannot link consultation or unmet need to an individual's circumstances, or cross sex by age in the help-seeking chart.
- "Within the margin of error" is judged by visual overlap of intervals, a conservative check. Overlap does not prove there is no difference.
- Some estimates have a relative standard error of 25–50% and should be used with caution (for example several "partly met" shares).
- Age bands differ between charts (16–24 style bands vs 16–34), so the age filter works on each chart separately.

## Next steps
- Replace the visual interval check with a formal test on published standard errors.
- Compare with earlier ABS survey results if comparable tables exist.
- Add state or territory breakdowns if the ABS tables allow.
- Explore ABS microdata access to link help-seeking and unmet need to circumstances.
- Add an age-band filter, a phone layout and an accessibility check (colour contrast, alt text).

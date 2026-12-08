---
name: company-review
description: Research a company for a job seeker. Given a company name, finds when it was founded, what it does, Glassdoor/AmbitionBox ratings and reviews, employee size, work culture, and tech salaries (Developer, SDE-1/2/3/4, Senior, Lead). Use when the user types /company-review <company>, or asks "review <company>", "is <company> good to join", "salary at <company>", or wants company research before applying or interviewing.
---

# Company review

The user gives a company name. Produce a short, sourced research brief. If the name is ambiguous (several companies share it), pick the likeliest tech employer and say which one you chose.

## User profile (optional)

If `~/.job-search/profile.json` exists (created by the `job-search-init` skill), read it first. Use it to:

- default the region and currency: salaries in INR and LPA unless the user says otherwise, and focus on the user's `preferred_locations` when a company has several offices;
- focus the salary table on the levels that match the user's `years_experience` and `target_roles`;
- write the fit line at the end (see below).

Do not repeat the profile back to the user, and do not put any of it into search queries. If the file does not exist, carry on without it: default to India (INR, LPA) unless the user names another country or currency, and mention once that `/job-search-init` can set up a profile for a better fit check.

## How to research

1. Run these web searches in parallel (a normal-depth search is enough; go deeper only if results come back thin):
   - `<company> company founded headquarters about`
   - `<company> employees headcount LinkedIn`
   - `<company> AmbitionBox reviews rating`
   - `<company> Glassdoor reviews rating`
   - `<company> AmbitionBox salary software engineer SDE`
   - `<company> work culture work life balance reviews`
2. Glassdoor, AmbitionBox and LinkedIn block most automated page fetches. Prefer the figures shown in search-result snippets. Fetch a page only when a snippet is clearly cut off, and do not retry a page that returns a block or login wall.
3. Cross-check headcount and founding year against at least two sources when possible (company site, Wikipedia, LinkedIn, Crunchbase, Tracxn).

## Rules

- Never invent a number. If a figure was not found, write "Not found" and say where the user can look.
- Attach a source name to every rating, headcount and salary figure, and give the date or "as of" period when the source shows one.
- Salaries are self-reported and noisy. Give a range and the number of reports when shown, not a single figure. Say clearly that they are user-submitted.
- Separate fact (founding year, size) from opinion (culture, reviews). For culture, report patterns that repeat across several reviews and note common complaints as well as praise. Do not quote one angry or glowing review as the whole story.
- Sources often disagree or show stale snapshots. Say so and give the most recent figure first.
- Keep it concise. No filler, no marketing language copied from the company's own pages.

## Output format

**<Company> (HQ, country)**

1. **Established:** year, founder(s) if known.
2. **What they do:** core business and domain in one or two lines; what the engineering teams likely build.
3. **Ratings:**
   | Source | Rating | Reviews | Recommend % |
   |---|---|---|---|
   AmbitionBox and Glassdoor rows. "Not found" where unavailable.
4. **Employee size:** total headcount, regional and tech headcount if known, plus growth trend (hiring or layoffs) if visible.
5. **Work culture:** 3-5 bullets: work-life balance, growth, management, on-site/hybrid policy, plus the top recurring complaint.
6. **Tech salaries (annual CTC):**
   | Role | Range | Typical | Reports |
   |---|---|---|---|
   Rows for Software Developer / SDE-1, SDE-2, SDE-3, SDE-4 or Staff, Senior Developer, Lead where data exists; skip rows with no data and say so.
7. **Verdict:** two or three lines: who this company suits, the main risk, and one question worth asking in the interview.

End with the list of source links used.

If the profile or the conversation gives the user's expected CTC, experience, skills or locations, finish with a **Fit** line: does the pay range reach their expected CTC at their level, does the domain match their skills, and does the company have an office in a preferred location. Otherwise leave it out.

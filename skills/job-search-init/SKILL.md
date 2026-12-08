---
name: job-search-init
description: Set up the user's job-search profile. Asks for a resume path (reads and understands it) or collects details manually, then asks what role they want next, current vs expected CTC in lakhs per annum (INR) and preferred job locations, and saves a local profile that other job-search skills (like company-review) read. Use when the user types /job-search-init, says "set up my job profile", "start job search", "update my profile", or when another job-search skill finds no saved profile.
---

# Job search init

Build a small profile of the user, then save it where other job-search skills can read it. Be conversational and brief. Never invent a value: if the user did not say it and the resume does not show it, ask.

## Profile file

Save to `~/.job-search/profile.json` (create the folder if needed). Set the file to owner-only access (`chmod 600`). This holds salary figures, so never write it inside a git repository, the current working directory or any shared folder, and never print it into a public place.

```json
{
  "version": 1,
  "updated": "YYYY-MM-DD",
  "name": "",
  "resume_path": "",
  "current_role": "",
  "years_experience": 0,
  "domain": "",
  "key_skills": [],
  "current_location": "",
  "target_roles": [],
  "current_ctc_lpa": 0,
  "expected_ctc_lpa": 0,
  "preferred_locations": []
}
```

Store only these fields. Do not store the resume text, phone number, email address or employer-confidential details. `resume_path` is just the file's location (empty if there is no resume).

## Steps

### 0. Existing profile

If `~/.job-search/profile.json` exists, read it and show a short summary. Ask whether to keep it, update specific fields, or start over. Only continue with the steps the user wants.

### 1. Understand the person

Ask: "Do you have a resume file? Give me its path (PDF, Word or text), or say 'no' and I'll ask a few questions instead."

**If a path is given:** open and read the file. If it cannot be read (wrong path, scanned image with no text, unsupported format), say so plainly and ask for a corrected path or switch to manual questions. From the resume work out:

- **Name**
- **Current role:** the most recent title at the most recent employer (or the top entry if marked present).
- **Years of experience:** from the start of the first full-time job to today, excluding internships. Round to one decimal. Say how you counted it.
- **Domain:** the area of the current work, in a few words (for example "payments and fintech backend" or "ML platform").
- **Current location:** from the resume header.
- **Key skills:** up to 8 main languages, tools and areas.

Show the user what you understood in a short list and ask them to correct anything wrong. Resumes are often out of date, so confirm the current role and location in particular.

**If there is no resume:** ask for name, current role, total years of experience, current domain of work, current location and main skills, in one message, not one at a time.

### 2. Understand what they want next

Ask these four in one message:

1. **Next profile:** what role or roles are they looking for (for example "Senior Backend Engineer, Go")? Accept more than one.
2. **Current CTC** in lakhs per annum (INR).
3. **Expected CTC** in lakhs per annum (INR).
4. **Preferred job locations:** cities, 
5. **Work preference:** :remote, hybrid or on-site also fulltime/parttime

Handle the numbers carefully:

- Store CTC as a number of lakhs per annum, for example 17 or 17.5. Convert if the user gives a monthly figure, a figure in rupees, or "1.7 million" (1 lakh = 100,000 rupees).
- If the figure is in another currency, ask for the INR equivalent instead of guessing a rate.
- If expected CTC is lower than current CTC, ask once to confirm it is not a typo.
- If the user prefers not to share current CTC, store `null` and carry on.

### 3. Confirm and save

Show the full profile as a short readable summary (not raw JSON), ask "Save this?", and apply any corrections. Then write `~/.job-search/profile.json`, set `updated` to today's date, and confirm the file location.

### 4. Finish

Tell the user in two lines what is now possible: other job-search skills (such as `/company-review <company>`) will read this profile to judge fit, salary against their expectation and location. Suggest running `/company-review` on a company they are considering.

## Rules

- Questions should be few and grouped. Do not interrogate.
- Do not judge the user's expectations here (for example, whether their expected CTC is realistic). Just record them.
- Keep the profile local. Do not send its contents to any outside service or search query.
- If asked to delete the profile, delete `~/.job-search/profile.json` after confirming.

# Job Search Skills

Agent skills for job hunting. Each skill is a folder with a `SKILL.md`, so it works with Claude Code and with other agents that read the same format (such as Codex).

## Skills

| Skill | What it does |
|---|---|
| [`job-search-init`](skills/job-search-init/SKILL.md) | Run this first. Reads your resume (or asks questions), then asks what role you want, current vs expected CTC (LPA, INR) and preferred locations. Saves a private profile at `~/.job-search/profile.json` that the other skills read. |
| [`company-review`](skills/company-review/SKILL.md) | Give it a company name. It researches when the company was founded, what it does, Glassdoor and AmbitionBox ratings, headcount, work culture and tech salaries (SDE-1 to SDE-4, Senior, Lead), then gives a short verdict. |

Examples: `/job-search-init`, then `/company-review Razorpay`

## Install

### Claude Code (plugin, one command)

```
/plugin marketplace add mkundanjha/Job-search-skill
/plugin install job-search-skills@job-search-skills
```

### Claude Code (manual)

```
git clone https://github.com/mkundanjha/Job-search-skill
cp -r Job-search-skill/skills/* ~/.claude/skills/
```

### Codex and other agents

Copy the skill folder into the agent's skills directory. For Codex that is `~/.codex/skills/` (check the current Codex docs for the exact path):

```
cp -r Job-search-skill/skills/* ~/.codex/skills/
```

## Notes

- Your profile (name, role, CTC, locations) is saved only on your own machine in `~/.job-search/profile.json`, with owner-only permissions. It is never part of this repository or sent to any service.
- Ratings and salaries come from web search snippets. Glassdoor and AmbitionBox block automated page reads, so some figures may show as "Not found". Salaries are user-submitted and approximate.
- Defaults to India (INR, LPA). Say another country or currency in your request to change that.

## License

MIT

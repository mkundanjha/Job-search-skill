<div align="center">

# 🎯 Job Search Skills

**Research a company before you apply. Get a straight answer on pay, culture and fit, in one command.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-orange)
![Skills](https://img.shields.io/badge/skills-2-green)

</div>

Agent skills for job hunting. Tell the agent who you are once, then research any company and see how it fits your experience, pay target and preferred cities.

Each skill is a plain folder with a `SKILL.md`, so it works with Claude Code and with other agents that read the same format, such as Codex.

---

## ⚡ Quick start

```text
/job-search-init              # once: tell it about you (resume or a few questions)
/company-review Razorpay      # any company, any time
```

## 📦 Install

### Claude Code (plugin, two commands)

```text
/plugin marketplace add mkundanjha/Job-search-skill
/plugin install job-search-skills@job-search-skills
```

### Claude Code (manual copy)

```bash
git clone https://github.com/mkundanjha/Job-search-skill
cp -r Job-search-skill/skills/* ~/.claude/skills/
```

### Codex and other agents

Copy the skill folders into the agent's skills directory. For Codex that is `~/.codex/skills/` (check the current Codex docs for the exact path):

```bash
cp -r Job-search-skill/skills/* ~/.codex/skills/
```

---

## 🧰 Skills

### `/job-search-init` — set up your profile

Run this first. It builds a small profile that the other skills use.

- **Reads your resume** (PDF, Word or text) and works out your current role, years of experience, domain, location and key skills. No resume? It asks the same things instead.
- **Asks what you want next:** target roles, current vs expected CTC (lakhs per annum, INR) and preferred locations, including remote or hybrid.
- **Shows you what it understood** and saves only after you confirm.

### `/company-review <company>` — research before you apply

Give it a company name and get a short, sourced brief:

| | |
|---|---|
| 📅 **Established** | Founding year and founders |
| 🏢 **What they do** | Core business, domain and what engineers likely build |
| ⭐ **Ratings** | Glassdoor and AmbitionBox, with review counts |
| 👥 **Size** | Total and regional headcount, plus hiring or layoff trend |
| 🌱 **Culture** | Work-life balance, growth, management, top recurring complaint |
| 💰 **Tech salaries** | SDE-1 to SDE-4, Senior and Lead ranges with report counts |
| ✅ **Verdict + Fit** | Who it suits, the main risk, and how it matches *your* profile |

With a profile saved, salaries are shown in INR and LPA, matched to your experience level and checked against your expected CTC and preferred locations.

---

## 🔍 How it works

```text
 /job-search-init                      /company-review <company>
        │                                        │
        ▼                                        ▼
 resume or questions            web search: founding, size, ratings,
        │                       culture, salaries
        ▼                                        │
 ~/.job-search/profile.json  ───────────────────►│  reads your profile
   (stays on your machine)                       ▼
                                      sourced brief + Fit line
```

## 🔒 Privacy

- Your profile (name, role, CTC, locations) is saved **only on your machine** at `~/.job-search/profile.json`, with owner-only permissions.
- It is never part of this repository and is never put into search queries.
- Only these fields are stored. Resume text, phone numbers and email addresses are not.

## ⚠️ Good to know

- Glassdoor and AmbitionBox block most automated page reads, so figures come from search-result snippets and some may show as **"Not found"**.
- Salaries are user-submitted and approximate. The skill gives ranges and report counts, never a single number.
- When sources disagree, the skill says so and leads with the most recent figure.
- It defaults to India (INR, LPA). Name another country or currency in your request to change that.

## 🗂️ Repository layout

```text
Job-search-skill/
├── .claude-plugin/
│   ├── marketplace.json
│   └── plugin.json
└── skills/
    ├── job-search-init/SKILL.md
    └── company-review/SKILL.md
```

## 🤝 Contributing

Issues and pull requests are welcome, especially for new job-search skills (resume tailoring, interview prep, offer comparison) and for install notes for other agents.

## 📄 License

[MIT](LICENSE)

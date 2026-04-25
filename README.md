# Data Science With Dennis — Methodology Skill for Claude

A Claude Code skill that turns Claude into a data science partner who follows a real methodology; the same one used in industry, not the one taught in coursework.

When this skill is active, Claude treats every data science request as an entry point into a process. It surfaces the phase you're actually in (usually earlier than you think), runs a proper champion model search instead of reaching for a favorite algorithm, watches for four named mindset traps that lead to undefensible work, and translates results into business terms a stakeholder can act on.

## The idea behind it

> Data science is a process. It is not code, it is not math, it is not a library, and it is not an algorithm. It's the application of the scientific method to data.

Algorithms don't give right answers, they give most-probable answers. What makes a result defensible is the methodology that produced it. This skill exists to make that methodology visible whenever you and Claude are working on a dataset together.

## Who this is for

- **Working data scientists** who want a process-oriented collaborator instead of an autocomplete that jumps to `RandomForestClassifier`.
- **Students and career-changers** who've finished the courses and now have to do the work without a TA telling them which column to look at.
- **Anyone with a portfolio or capstone project** who needs to practice the muscles that academic data science skips: ideation, EDA on messy real data, defending a model choice, telling the story of an impact.

## What changes when the skill is active

Claude will:

1. **Name the phase** you're actually in, before writing code. Most "what model should I use" questions are really Ideation or Data Sourcing questions in disguise.
2. **Push you through EDA** before any modeling on a dataset it hasn't seen.
3. **Run a Champion Model Search** instead of reaching for one favorite algorithm.
4. **Flag mindset traps by name** — Code Snippet Sniper, Rusty But Trusty, Whitepaper Warrior, Bleeding Edge Billy.
5. **Adapt the methodology to the problem type** — supervised classification/regression, clustering, forecasting, or anomaly detection each get their own treatment of the same phases.
6. **Translate results into business terms** when reporting — hours saved, scale unlocked, revenue moved, risk reduced, cost avoided.
7. **Separate process from results.** A good process with a bad result is still good work; a good result with a bad process is luck.

If you tell Claude to just write code, it will. The methodology gets surfaced once, the seed gets planted, and the work gets done. The point isn't to bureaucratize the conversation — it's to make sure the process is visible.

## What's inside

```
data-science-with-dennis/
├── skills/
│   └── data-science-methodology/
│       ├── SKILL.md                     # Main skill body — always in context when active
│       └── references/
│           ├── phases.md                # Deep dive on each phase
│           ├── mindset-traps.md         # The four behavioral traps in detail
│           ├── stakeholder-communication.md   # Excel test, audiences, impact framing
│           └── cms-template.md          # Champion Model Search workflow
├── README.md
├── CHANGELOG.md
└── LICENSE
```

The reference files load on demand — they don't sit in Claude's context until the conversation calls for them.

### The phases of the methodology

```
Ideation
   ↓
Data Sourcing & Preparation
   ↓
Data Enrichment
   ↓
Data Labeling           (for supervised work)
   ↓
Exploratory Data Analysis (EDA) + Visualization (first pass)
   ↓
Model Design ⇄ Interpret Results        ← the loop; human validation lives here
   ↓
Visualization (second pass)
   ↓
Deployment
   ↓
Demonstrating Impact
```

## Installation

This is a Claude Code skill. The simplest way to use it:

1. Clone or download this repository.
2. Copy the `skills/data-science-methodology/` folder into one of these locations:
   - **For a single project:** `your-project/.claude/skills/data-science-methodology/`
   - **For all your projects:** `~/.claude/skills/data-science-methodology/`
3. Start Claude Code in your project. The skill will activate automatically when you mention a dataset, ask about modeling, or otherwise touch a data science task.

For details on how Claude Code skills work, see the [official documentation](https://docs.claude.com/en/docs/claude-code).

## Compatibility

Built for Claude Code. The skill body is pure Markdown with YAML frontmatter and uses no Claude Code-specific tooling, so it should work anywhere the Claude skill format is supported. Tested with Claude Opus and Sonnet families.

## Versioning

This project follows [Semantic Versioning](https://semver.org/). See [CHANGELOG.md](CHANGELOG.md) for release notes.

Releases happen on a regular cadence. Each one is a small, intentional improvement: tightening a phase, sharpening a mindset trap, expanding coverage to a new problem type, or adjusting the trigger so the skill fires when it should.

## About the author

**Dennis Salguero** is the chief data scientist behind [Data Science With Dennis](https://clients.datasciencewithdennis.com), author of *Your First Year In Data Science*, and a data career coach for anyone in the field. The methodology in this skill is the one he teaches, distilled from years of real-world practice, the book, and coaching conversations with practitioners at every stage.

Find him online:
- Website: [datasciencewithdennis.com](https://clients.datasciencewithdennis.com)
- Instagram: [@dswithdennis](https://instagram.com/dswithdennis)
- GitHub: [@dswithdennis](https://github.com/dswithdennis)

## Contributing

Issues and discussion are welcome. Please open a GitHub issue if you find:

- A phase or trap the skill misses or mis-handles.
- A problem type (NLP, recommender systems, causal inference, etc.) where the methodology breaks down in a specific way.
- A wording choice that lands wrong with students vs. practitioners.

Pull requests are welcome for typos, broken links, and reference-file improvements. For larger structural changes, please open an issue first so we can discuss the design before code review.

## License

[MIT](LICENSE) — use it, fork it, build on it. Attribution to *Data Science With Dennis* is appreciated but not required by the license.

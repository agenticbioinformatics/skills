# skills

Claude Code skills and subagents for bioinformatics hackathon projects.

## Skills

- **hackathon-brainstorm** - Turns a problem statement into a scoped pipeline plan.
- **hackathon-firstprot** - Builds a first minimal end-to-end prototype.
- **hackathon-cleanup** - Turns a messy hackathon repo into a clean, documented package.
- **biodata-explore** - Writes a minimal script for a quick exploratory analysis of a biological dataset: short report and a simple figure.

## Subagents

- **bioinfo-executor** - Runs existing bioinformatics software on user data and summarises results.
- **code-reviewer** - Read-only code review.
- **spec-tester** - Security and correctness tests for bioinformatics pipelines.

## Installation

```bash
git clone https://github.com/agenticbioinformatics/skills.git
cd skills
mkdir -p ~/.claude/skills ~/.claude/agents
cp -r skills/* ~/.claude/skills/
cp subagents/*.md ~/.claude/agents/
```

Restart Claude Code. To install for one project only, copy into `.claude/` in that project instead of `~/.claude/`.

## Usage

```text
/hackathon-brainstorm We have 3 days to predict antibiotic resistance from bacterial genomes.
Use the code-reviewer subagent to review my changes
```

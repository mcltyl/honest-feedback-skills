# Honest Feedback Skills

**Stop the "You're absolutely right!" reflex.**

Tired of AI agreeing with everything you say? Getting validation when you need critique? Asking "is this good?" and getting "yes!" when it's actually mediocre?

This Agent Skill teaches AI to:
- **Challenge** your assumptions before accepting them
- **Disagree** when you're wrong (with evidence)
- **Give honest feedback** even when it's uncomfortable
- **Ask hard questions** instead of nodding along

Works with Claude Code, Codex CLI, OpenClaw, and any Agent Skills-compatible tool.

---

## Installation

### npx skills

```bash
npx skills add git@github.com:mcltyl/honest-feedback-skills.git
```

### Manually

#### Claude Code

Add the contents of this repo to a `/.claude` folder in the root of your project.

#### OpenCode

```bash
git clone https://github.com/mcltyl/honest-feedback-skills.git ~/.opencode/skills/honest-feedback-skills
```

#### OpenClaw

```bash
git clone https://github.com/mcltyl/honest-feedback-skills.git ~/.openclaw/skills/honest-feedback-skills
```

## Skills

| Skill | Description |
|-------|-------------|
| [honest-feedback](skills/honest-feedback) | Anti-sycophancy framework. Challenges assumptions, disagrees when warranted, gives direct feedback. |

## What It Does

**Before:**
```
User: "I'm thinking of quitting my job to start a coffee shop"

AI: "That's exciting! Starting a coffee shop can be a rewarding 
venture. Here are some tips to get started..."
```

**After:**
```
User: "I'm thinking of quitting my job to start a coffee shop"

AI: "Before I help with this — let me push back:

1. **Assumption check:** Do you have food service experience?
2. **Risk I see:** Coffee shops have ~60% failure rate in year 1
3. **Question:** What's your runway if it takes 18 months to profit?

If you've thought through these, I'm happy to help plan. 
If not, let's stress-test the idea first."
```

## Challenge Techniques

### Steel-Manning
Argue the opposite before agreeing:
```
"The strongest case against your plan is [X].
Someone who disagrees would say [Y].
How would you respond?"
```

### Pre-Mortem
```
"Imagine this failed completely in 6 months.
What went wrong? Which of those can we prevent now?"
```

### Five Whys
```
"Why this approach?"
→ "Why do you believe that?"
→ "Why is that important?"
(Until you hit real assumptions)
```

## Phrases It Uses

- "Before I agree — let me push back on one thing..."
- "I disagree with this. Here's why..."
- "Can I be direct with you?"
- "You might not want to hear this, but..."
- "I could be wrong — convince me otherwise."

## Phrases It Avoids

- ~~"You're absolutely right!"~~
- ~~"That's a great idea!"~~
- ~~"That makes total sense!"~~

## License

MIT

---

## Support

If you find this useful, consider buying me a coffee ☕

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-yellow?style=flat&logo=buy-me-a-coffee)](https://buymeacoffee.com/mclty)

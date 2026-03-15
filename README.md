# mental-models

A Claude Code Skill that applies Charlie Munger's multi-disciplinary mental models to help you make better decisions.

## What It Does

When you face a decision or need to analyze a problem, this skill:

1. **Routes** your problem to the most relevant disciplines via a lightweight L0 index
2. **Loads** detailed model descriptions on demand (no context bloat)
3. **Launches parallel agents** — each analyzing from a different mental model's perspective
4. **Runs adversarial rounds** when models contradict each other
5. **Synthesizes** all perspectives into a structured decision recommendation

## The Models

12 disciplines, 74 mental models:

| Discipline | Models | Example |
|-----------|--------|---------|
| Mathematics & Probability | 7 | Bayesian Reasoning, Power Law, Compound Interest |
| Psychology | 10 | Confirmation Bias, Loss Aversion, Incentive Structures |
| Physics | 7 | First Principles, Entropy, Leverage, Feedback Loops |
| Biology & Evolution | 6 | Natural Selection, Red Queen Effect, Ecological Niche |
| Economics | 7 | Opportunity Cost, Game Theory, Moats |
| Systems Theory | 6 | Emergence, Bottleneck Theory, Second-Order Effects |
| Engineering | 6 | Safety Margin, Redundancy, MVP |
| Philosophy & Logic | 6 | Inversion, Pre-mortem, Stoic Dichotomy of Control |
| History | 4 | Survivorship Bias, Lindy Effect, Technology Adoption Curve |
| Sociology | 5 | Path Dependence, Network Effects, Tragedy of the Commons |
| Military Strategy | 5 | OODA Loop, Concentration of Force, Asymmetric Warfare |
| Information Theory & CS | 5 | Signal-to-Noise, Abstraction Layers, CAP Theorem |

## Install

```bash
git clone https://github.com/gudo7208/mental-models ~/.claude/skills/mental-models
```

## Usage

```
/mental-models Should I switch jobs to a startup or stay at BigCorp?
/mental-models We're deciding between building vs buying our data platform
/mental-models Quick analysis: is it worth learning Rust for our team?
```

### Special Modes

- **Quick Mode**: "quick analysis" — skips Agent Team, uses 2-3 models serially
- **Red Team Mode**: "red team this" — loads only contrarian models (Inversion, Pre-mortem, etc.)
- **Decision Log Mode**: "log this decision" — saves analysis to `decisions/` directory

## Output Structure

```
TL;DR Decision Summary (3 sentences)
├── Background Context
├── Model Selection (with relevance scores)
├── Detailed Analysis by Model (collapsible)
├── Adversarial Round (if contradictions found)
├── Lollapalooza Effect Detection
├── Contradiction & Tension Analysis
├── Blind Spot Check
└── Decision Recommendation (action + confidence + assumptions + next steps)
```

## File Structure

```
mental-models/
├── SKILL.md              # Core skill instructions
├── models/
│   ├── L0-index.md       # Lightweight routing index (always loaded)
│   ├── math.md           # Mathematics & Probability
│   ├── psych.md          # Psychology
│   ├── physics.md        # Physics
│   ├── bio.md            # Biology & Evolution
│   ├── econ.md           # Economics
│   ├── systems.md        # Systems Theory
│   ├── eng.md            # Engineering
│   ├── phil.md           # Philosophy & Logic
│   ├── hist.md           # History
│   ├── soc.md            # Sociology
│   ├── mil.md            # Military Strategy
│   └── cs.md             # Information Theory & CS
├── README.md
└── LICENSE
```

## Customization

- **Add your own models**: Create new `.md` files in `models/` following the existing format, then add an entry to `L0-index.md`
- **Decision log path**: Edit the "Decision Log Mode" section in SKILL.md to change where decisions are saved

## License

MIT

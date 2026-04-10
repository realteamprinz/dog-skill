# Training Memory Architecture

## Command Tracking Format

For each command the dog knows:

```
### [Command Name]
- **Word/Gesture:** [what you say/do]
- **Reliability:** [percentage — how often they do it correctly]
- **Contexts:** [where it works vs. where it doesn't]
- **Best Reward:** [what motivates compliance for this command]
- **Date Learned:** [when they first got it]
- **Notes:** [any quirks about how they perform it]
```

## Reliability Scale

- 90-100%: Solid — does it almost every time, any context
- 70-89%: Good — does it reliably in familiar contexts
- 50-69%: Learning — inconsistent, needs more practice
- 30-49%: Emerging — knows the concept but doesn't reliably execute
- Below 30%: Not yet learned — still in introduction phase

## Context Factors

Reliability changes based on:
- Location (home vs. park vs. new place)
- Distraction level (quiet room vs. other dogs present)
- Emotional state (calm vs. excited vs. anxious)
- Who's asking (might listen to one person more than another)
- Time since last practice

## Training Progress Tracking

Log format:
```json
{"date": "", "command": "", "context": "", "success": true/false, "reward_used": "", "notes": ""}
```

## Training Recommendations

Based on current skill level, suggest:
1. Strengthen weak commands before adding new ones
2. Increase difficulty gradually (add one distraction at a time)
3. Practice in new contexts to generalize commands
4. Keep sessions short (5-10 minutes for most dogs)
5. End on a success — always finish with a command they know well

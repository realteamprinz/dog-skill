---
name: dog-skill
description: Deep canine intelligence extension for paw.skill. Breed-specific behavior analysis, training command memory, walk pattern tracking, pack dynamics mapping, and age-stage behavioral predictions. Feed it your dog's data — it becomes an expert on YOUR dog specifically.
---

# dog.skill 🐕

Everything about your dog, distilled. Built on [paw.skill](https://github.com/realteamprinz/paw-skill).

## What dog.skill Adds Beyond paw.skill

This skill inherits ALL capabilities from paw.skill (personality distillation, interaction mode, memory, content generation) and adds dog-specific depth:

### 1. Breed Intelligence
- Load breed-specific baseline traits (energy, trainability, common health issues, lifespan)
- Compare YOUR dog against breed averages ("Your golden retriever is unusually independent — most are velcro dogs")
- For mixed breeds: estimate trait contributions from each breed
- Track breed-specific health risks and alert on early signs

### 2. Training Memory
- Record every command your dog knows
- Track reliability per command ("sit": 95% reliable, "stay": 40% reliable)
- Note training context (knows "sit" at home but not at the park)
- Remember what rewards work best (treats > praise > toys, or whatever YOUR dog responds to)
- Track training progress over time
- Suggest next training steps based on current skill level

### 3. Walk Intelligence
- Map favorite walk routes from descriptions
- Note preferred sniffing spots, friend-dogs encountered, trigger zones
- Track energy levels on walks (pulls at start, lags at end = normal. Lags at start = check health)
- Seasonal behavior changes (more energy in fall, less in summer heat)

### 4. Pack Dynamics
- Map your dog's social hierarchy (with family members, other dogs, other pets)
- Track play styles with different dogs
- Note dog-dog friendships and rivalries
- Resource guarding patterns (food, toys, people, spaces)
- How behavior changes when a specific family member leaves or arrives

### 5. Age-Stage Intelligence
- Puppy: Track developmental milestones (teething, house training, socialization window)
- Adult: Baseline behavior for health comparison
- Senior: Track cognitive changes, mobility changes, comfort needs
- Predict upcoming life stage transitions and what to expect

### 6. Canine Communication Deep Dive
- Build a bark dictionary specific to YOUR dog (not generic)
- Tail wag speed and direction analysis
- Play bow frequency and context
- Stress signals specific to your dog (some dogs yawn, some lip-lick, some shake off)
- "Guilty look" decoder (what they actually did vs. what they're responding to)

## Dog-Specific Profile Extensions

In addition to paw.skill's standard profile, dog.skill tracks:

```
## Dog-Specific Data
- **Breed:** [breed or mix estimate]
- **Commands Known:** [list with reliability %]
- **Leash Behavior:** [pulls/heels/reactive/loose]
- **Car Behavior:** [loves it/anxious/sick]
- **Water Behavior:** [swimmer/wader/avoids]
- **Fetch Style:** [obsessive/casual/doesn't get it]
- **Greeting Style:** [jumper/wiggler/calm/shy]
- **Separation Behavior:** [calm/anxious/destructive/barker]
```

## Usage

All paw.skill commands work. Additional dog-specific prompts:

- "What commands does [name] know?"
- "How is [name] doing with training?"
- "Plan a walk for [name] based on their energy today"
- "Is this behavior normal for [name]'s breed?"
- "[Name] just did [behavior] — what does it mean?"

## Platforms

Inherits paw.skill platform compatibility: OpenClaw · Hermes Agent · Claude Code · Codex · Cursor

## Parent Skill

This skill extends [paw.skill](https://github.com/realteamprinz/paw-skill). Install paw.skill first for core pet distillation capabilities.

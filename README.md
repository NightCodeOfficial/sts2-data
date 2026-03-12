# STS2 JSON Dataset

This repository contains structured JSON data for **Slay the Spire / Slay the Spire 2 cards** organized by character.

The goal of this project is to provide a **machine-readable dataset** that can be used for:

- deck analysis
- card search tools
- simulators
- AI / statistical analysis
- modding tools
- automation projects

---

# Repository Structure

```
cards/
    defect.json
    ironclad.json
    necrobinder.json
    regent.json
    silent.json

README.md
```

Each file contains all cards belonging to a specific **character/class**.

---

# Data Format

Each JSON file contains an **array of card objects**.

Example:

```json
[
    {
        "card_name": "Acrobatics",
        "class": "common",
        "character": "silent",
        "card_type": "skill",
        "effect": "Draw 3 cards. Discard 1 card."
    }
]
```

---

# Field Definitions

| Field | Description |
|-----|-----|
| `card_name` | Name of the card |
| `class` | Card rarity (common, uncommon, rare, etc.) |
| `character` | Character the card belongs to |
| `card_type` | Type of card (attack, skill, power, etc.) |
| `effect` | Full text description of the card's effect |

---

# Example Entry

```
{
    "card_name": "Acrobatics",
    "class": "common",
    "character": "silent",
    "card_type": "skill",
    "effect": "Draw 3 cards. Discard 1 card."
}
```

---

# Possible Future Additions

The dataset may later include additional metadata such as:

- energy cost
- damage values
- block values
- tags / keywords
- upgrade effects
- other data formats such as csv



---

# Usage

The JSON files can be easily loaded in most languages.

Example (Python):

```python
import json

with open("cards/silent.json") as f:
    cards = json.load(f)

for card in cards:
    print(card["card_name"])
```

---

# Disclaimer

Slay the Spire and Slay the Spire 2 are property of **Mega Crit Games**.  
This repository is an unofficial dataset created for analysis and tooling purposes.
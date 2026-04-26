# Plonk It Claude Skill

A Claude Code skill that encodes the **Plonk It** GeoGuessr country
identification guide (https://www.plonkit.net/guide) so Claude can
help you identify countries from Google Street View imagery.

## What it does

When you ask Claude something like "where was this taken?", "help me
identify this country", "what GeoGuessr clues are in this image", or
"plonk this", Claude will use the Plonk It clue hierarchy:

1. **Camera generation & Google car** body
2. **Driving side** (left vs right)
3. **Language & script** on signs
4. **Bollards** (roadside marker posts)
5. **Utility poles**
6. **Road markings**
7. **Road signs**
8. **License plates**
9. **Architecture & infrastructure**
10. **Vegetation & landscape**

It walks the hierarchy and stops as soon as a country is uniquely
fixed, citing specific clues (the Plonk It "Step 1" tip for that
country) and naming the tie-breaker when two countries share most
features.

## Files

```
plonkit/
├── SKILL.md                         # entry point + instructions
├── README.md                        # this file
└── references/
    ├── clue-hierarchy.md            # the layered method
    ├── camera-meta.md               # Gen 1/2/3/4 + Google car bodies
    ├── driving-side.md              # left vs right country lists
    ├── language-script.md           # 25+ scripts → countries
    ├── bollards.md                  # roadside posts by country
    ├── utility-poles.md             # poles by country
    ├── road-markings.md             # road lines & paint
    ├── road-signs.md                # sign families
    ├── license-plates.md            # plates by country
    ├── architecture.md              # built environment
    ├── landscape.md                 # vegetation & climate
    ├── quick-reference.md           # in-game cheat sheet
    ├── beginners-guide.md           # path to learning
    └── countries/                   # per-country pages
        ├── INDEX.md                 # full country index
        ├── spillover-countries.md   # cross-border coverage
        └── <country>.md             # one per country
```

## Installation

This skill lives at `.claude/skills/plonkit/SKILL.md` in this
repository. Anywhere Claude Code is run with this repo as the working
directory, the skill is auto-discovered.

To use it as a personal/global skill, copy or symlink the `plonkit/`
directory into `~/.claude/skills/`:

```bash
mkdir -p ~/.claude/skills
cp -r .claude/skills/plonkit ~/.claude/skills/plonkit
```

## How to invoke

The skill is auto-invoked when you ask GeoGuessr-style questions. If
auto-detection misses, you can explicitly invoke it:

> Use the plonkit skill to identify this country: <description or screenshot>

## Source

All content distilled from **plonkit.net/guide** (the Plonk It community
guide), supplemented by widely-known GeoGuessr meta knowledge.

Plonk It is a community-driven, free guide; this skill is a derivative
encoding for use with Claude. It is not affiliated with or endorsed by
the Plonk It team.

## License

The encoding (the markdown structure and Claude instructions) is MIT-
licensed. The underlying GeoGuessr-meta knowledge is community
knowledge; please credit Plonk It (https://www.plonkit.net) when using
this skill's content elsewhere.

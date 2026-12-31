# how_to_train_calisthenics

A skill for Claude Code that helps plan, review and generate calisthenics training: weekly structure, session order, sets, reps, holds, rest, skill progressions, front lever pull-up and planche technique, and correct form for 38 skills with original 3D muscle pictures.

![Planche form](assets/form/planche.png)

The training advice is distilled from twelve YouTube videos by calisthenics athletes and coaches, and the form guide compares more than 120 more ([list](references/form-sources.md)). The videos, timestamps, disagreements between the coaches, and claims to treat with care are listed in [references/sources.md](references/sources.md). Anything marked **[added]** does not come from the videos. This project is not affiliated with the video authors.

## Install

Clone it into your personal skills folder:

```
git clone https://github.com/salsaepicante/how-to-train-calisthenics-skill.git ~/.claude/skills/how_to_train_calisthenics
```

Then start a new Claude Code session and type `/how_to_train_calisthenics`, or just ask a training question.

## Contents

- `SKILL.md`: principles, weekly and session structure, mistakes, example session, rules for apps
- `references/form.md`: correct form, common mistakes and pictures for 14 skills
- `references/form-advanced.md`: the same for 24 advanced skills
- `references/balance-math.md`: calculated arm angles and relative shoulder load
- `assets/form/`: the pictures (PNG)
- `references/front-lever.md`: front lever and front lever pull-up
- `references/planche.md`: planche progressions, position, weekly split, handstand notes
- `references/sources.md`: sources and disagreements

## Limits

It does not cover leg programs, complete beginner programs, mobility or rehab. It is general training information, not medical advice.

## Pictures

Rendered in Blender from a [MakeHuman/MPFB](https://static.makehumancommunity.org/) base body (CC0), posed and coloured for this project.

## License

[MIT](LICENSE)

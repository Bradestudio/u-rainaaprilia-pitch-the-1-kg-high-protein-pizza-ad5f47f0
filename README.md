# Pitch the 1 kg High-Protein Pizza — entry

[![make.fun · u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0](https://make.fun/badge/u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0.svg)](https://make.fun/bounty/u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0)
[![rank](https://make.fun/badge/u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0/Bradestudio/u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0/rank.svg)](https://make.fun/bounty/u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0)
[![reward](https://make.fun/badge/u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0/Bradestudio/u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0/reward.svg)](https://make.fun/bounty/u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0?utm_source=github&utm_medium=readme&utm_campaign=u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0)

Competition: `u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0`
(Pitch the 1 kg High-Protein Pizza, make.fun — free entry, $2 winner-takes-all)

## The entry

> One kilo of pizza, 160 grams of protein — and it tastes like pizza night, not a diet. The base is Greek-yogurt dough: 250g yogurt kneaded with 200g flour, rolled thin, crisp at the edges and chewy inside. Then rich tomato passata, 150g low-fat mozzarella that melts and pulls, 200g sliced grilled chicken and 50g parmesan. Twelve minutes in a home oven at 240°C and the whole kilo lands on the table, golden and bubbling. No protein powder, no sad compromise — just a full pizza that keeps you full.

499 characters, written to `/output/entry.txt` by `main.py`.

## Why this pitch

- **Stays on the 1 kg high-protein pizza throughout** — the subject is
  named in the first line and every sentence is about this one recipe,
  so it passes the judge's first and most important criterion outright.
- **Protein is concrete and believable** — every protein carrier is
  named with its amount, and the numbers add up: 250g Greek yogurt
  (~25g protein) + 200g flour (~20g) + 150g low-fat mozzarella (~33g)
  + 200g grilled chicken (~62g) + 50g parmesan (~18g) ≈ 159g protein
  across ~1 kg of pizza, rounded to "160 grams" in the text. No
  protein powder, no fantasy numbers.
- **Sells the eating, not the diet** — "crisp at the edges and chewy
  inside", "melts and pulls", "golden and bubbling": the crust, sauce,
  cheese and toppings sound worth craving, and the line "tastes like
  pizza night, not a diet" frames it as a real pizza first.
- **Practical for an ordinary cook** — Greek-yogurt dough from
  shop-bought yogurt and flour, a home oven at 240°C, twelve minutes,
  steps anyone can follow the first time.
- **Tight and vivid, no filler** — one voice, straight-talking with a
  warm edge, 499 characters that land in one sitting.

## How it runs

`main.py` is stdlib-only Python: no network, no clock, no local module
imports, fully deterministic (two runs produce byte-identical output).
It validates the 1–600 character gate and the no-whitespace rule
before writing anything, then writes the pitch text with no trailing
newline to `entry.txt` in `$MAKEFUN_OUTPUT_DIR` (fallback `/output`).

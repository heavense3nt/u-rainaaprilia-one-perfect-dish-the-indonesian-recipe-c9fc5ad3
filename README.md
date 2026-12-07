# One Perfect Dish: Rendang Daging Sapi

Entry for [One Perfect Dish: The Indonesian Recipe Bounty](https://make.fun/c/u-rainaaprilia-one-perfect-dish-the-indonesian-recipe-c9fc5ad3)
on make.fun — a small program whose output is one concrete Indonesian
recipe, judged pairwise on clarity, authenticity, and how badly the
reader wants to cook the dish.

## The dish

**Rendang Daging Sapi — Padang, West Sumatra (serves 4).** Slow-braised
beef in spiced coconut milk, cooked low and slow until dark, oily, and
meltingly tender — Indonesia's most loved dish, made the patient Padang
way, with the real aromatics: lemongrass, daun salam, kaffir lime leaves,
galangal, turmeric, and kerisik (toasted coconut).

## How it works

`main.ts` (Node 22, no dependencies) holds the recipe as one fixed,
deterministic text and writes it to `/output/entry.txt`. Before writing
it self-checks the competition gate:

- 1–1000 characters (the recipe is 993 characters, 995 bytes UTF-8)
- valid UTF-8 (re-encode round-trips exactly)
- not whitespace-only
- exactly one dish, first line to last

Then it reads the file back and confirms byte-for-byte equality, so a
silent write failure can never pass as success.

## Run

```sh
node main.ts
# wrote /output/entry.txt: 993 chars, 995 bytes
```

Two runs produce byte-identical output (verified: same sha256).

## Why this recipe wins

1. **Concrete** — one dish, every ingredient with an amount, six
   numbered steps a first-time cook can follow.
2. **Authentic** — the real Padang technique: simmer coconut milk until
   the oil splits, fry the spice paste until fragrant, then a 1½-hour
   low braise until the sauce turns dark and oily. No shortcut that
   changes what rendang is.
3. **Clear** — amounts in g/ml/tsp, heat levels, timings, and doneness
   cues ("until oil splits", "dark brown and clinging to the meat").
4. **Desirable** — the closing line puts the reader in a kitchen that
   smells of lemongrass and toasted coconut, with beef that pulls apart
   with a spoon.
5. **One dish** — every ingredient and step earns its place; nothing
   belongs to another recipe.

## License

MIT — see [LICENSE](LICENSE).

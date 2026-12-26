# Revision Requests

**Anyone with the master-cookbook skill can write here. Nobody but Cody approves.** This file is the one place a chat session writes to. It is not the cookbook; it is the queue of things people want changed. Cody, 2026-09-12: *"I wanna make it one hundred percent open to writing from people who have my master cookbook skill… they can say, well, we're buying Nutella a lot and it's not one of our staple grocery list items, can we add that? — and it says, I have put that down as a revision request. When Cody approves it, it will be implemented."*

## What goes here — anything at all

If someone wants something in the cookbook, the fridge sheet, or the grocery lists to be different, it's a revision request. There is no wrong kind. Examples Cody gave:

- **A household grocery item** — *"we're buying Nutella a lot, can we add it as a staple grocery item?"*
- **A taste note** — *"there needs to be less salt in this."*
- **A specific quantity** — *"you said less rice, but there should be exactly this much rice in the lemon chicken soup."*
- **The fridge sheet's contents** — a dish that should be on it, or off it, or in a different group.
- **The fridge sheet's look** — *"even the font size of the refrigerator sheet."*
- **A shopping problem** — *"Walmart didn't have serrano peppers, I used a jalapeño."*
- **A new recipe** — a card, a photo, a phone call from a relative, *"write this up."*
- **A rating** — *"we loved it,"* *"the kids wouldn't eat it."*

## Who

Anyone using the skill. **The chat asks the person's name once and puts it on the entry.** The family, as Cody named them *(spellings transcribed from voice — Cody, correct any that are wrong)*: **Cody** (owner — approves everything, and his own requests are applied without waiting), **Vicky**, **Calter**, **Mabel**, **Craig**, **Joeta**, **Darcy**. Someone not on this list can still file; the chat just writes the name they give.

## How a chat session writes here — exact procedure

1. **Read this file** from the repo (GitHub connector: get the file's contents; you need its current `sha` to write it back).
2. **Insert the new entry directly below the line that says `<!-- NEW ENTRIES GO DIRECTLY BELOW THIS LINE -->`**, in the format shown. Newest first. **Never change or delete anything already in the file.**
3. **Write the whole file back** (create-or-update, with the `sha` from step 1), commit message: `Revision request: <dish or topic> — <name>`.
4. **Say this to the person, in these words:** *"I've put that down as a revision request. When Cody approves it, it'll be implemented."*
5. **If you can't write to the repo** — no GitHub connector, or no permission — **email the entry to Cody instead** through Gmail, subject *"Cookbook revision request: <dish or topic>"*, and say: *"I've sent that to Cody as a revision request. When he approves it, it'll be implemented."* Never let a request go unrecorded.

**Entry format** — copy it exactly; keep it to these four lines:

```
### 2026-09-12 · Vicky · Lemon Chicken Soup (§8.4) · quantity
**Request:** There should be 1 cup of rice in the lemon chicken soup, not "less rice."
**Why:** That's how much we actually use and it comes out right.
**Suggested by chat:** update the ingredient line and the step that adds the rice; note it as Vicky's figure.
```

The fourth field on the heading line is the kind of request: `recipe` · `quantity` · `taste` · `fridge sheet` · `sheet look` · `household grocery` · `shopping problem` · `new recipe` · `rating` · `other`.

## How it gets done

Every Claude Code session reads this file first, reviews the **Open** entries with Cody, applies the ones he approves to the master file (or the fridge sheet, or `HOUSEHOLD-STAPLES.md`), and moves each entry to **Done** or **Declined** with the date and a one-line outcome. **Cody's own entries are applied without waiting.**

---

## Open

<!-- NEW ENTRIES GO DIRECTLY BELOW THIS LINE -->

### 2026-12-25 · Cody · Grandma Ford's Beef and Noodle Soup (new, suggest §8.49) · new recipe
**Request:** Add this family recipe to the cookbook — all the ingredients, the instructions, the grocery list and the full nutrition and carb analysis. The complete write-up and the original text are below.
**Why:** Family recipe from the kitchen of Grandma Ford and her Grandma Railsback before her. Cody, by chat, 2026-12-25: "Add this recipe to my family cookbook… the whole thing."
**Suggested by chat:** drop the draft below in as §8.49, then do the usual around it: table of contents, Difficulty & Time Index, Meal Planning Sheet (🥣 Soups), changelog, planner rebuild. In `tools/aliases.txt`, add *grandma ford's soup, railsback soup, beef and noodle soup, grandma's noodles* — and note that "beef noodle soup" currently points only to Cody's Pho, so a chat should ask which one is meant.

<details>
<summary>Full draft entry, ready to paste (§8.49)</summary>

### 8.49 Grandma Ford's Beef and Noodle Soup

**From the kitchen of Grandma Ford, and her Grandma Railsback before her.** Transcribed from the family's typed-out copy, given by Cody 2026-12-25. Chuck steak rubbed dark with Kitchen Bouquet, browned hard, simmered until it shreds, then finished with a little tomato juice and hand-rolled egg noodles. Fresh onion and cider vinegar go on top at the table. A family text about the recipe adds: *"The basic recipe is from the Railsbacks but I tweaked it over the years."*

> **What's the family's and what's the cookbook's.** The ingredients, the order, the technique, the noodle ratios and everything in quotes are the family's. **The recipe gives no amounts for the meat, water, tomato juice, flour or dried seasonings** — it says "till it looks right," "lots," "quite a bit." Amounts marked **≈** are cookbook judgment: a starting picture of a family pot, sized against [§8.33 Mamma's Deer/Beef Stew](#833-mammas-deerbeef-stew) and, for the flour, against how much 3 eggs plus the milk will take up. The family's own figures replace them the day anyone gives them.

**🟢 Easy** · **Prep ~45 min** *(about 30 of it the noodles, made while the meat simmers)* · **Cook ~35 min** *(browning, boiling the noodles, bringing it together)* · **Slow cook ~3 hr** *(unattended simmer)* · **Start to finish ~4 hr** *(times estimated; the recipe says "a few hours or so")*

**⏰ Countdown to dinner:** T−4 hr rub, season and brown the meat · T−3 hr 40 min water, bouillon and bay in; boil, then simmer · T−1 hr 30 min make, roll and cut the noodles · T−40 min meat out, shred, back in; tomato juice; adjust seasoning · T−20 min boil the noodles in a separate pot · T−5 min noodles into the soup; chop the onion; hot bread, salad and cheese out.

#### A. Ingredients

*Family pot, serves about 8.*

**Soup**

- Chuck steak, preferably bone-in — **≈ 2½ lb**
- Kitchen Bouquet Browning & Seasoning Sauce — **≈ 1 Tbsp**, enough to rub the meat all over
- Salt and pepper, to taste
- Garlic powder — *"lots"* — **≈ 1 Tbsp**
- Rosemary — *"quite a bit"* — **≈ 1 Tbsp dried**
- Vegetable oil or extra-virgin olive oil, to coat the pot — **≈ 2 Tbsp**
- Water, to submerge the meat — **≈ 8 cups**, plus more as needed
- Beef bouillon cubes — **1–2**
- Chicken bouillon cubes — **1–2**
- Bay leaves — **2–3**
- Tomato juice — *"just till it looks right"* — **≈ 3 cups, added a cup at a time**

**Egg noodles** *(amounts per egg are the recipe's own)*

- Eggs — **2–3**, *"depending on how many noodles you want"*
- Baking powder — **½ tsp per egg** (1–1½ tsp)
- Milk — **½ eggshell full per egg** (≈ 1½ Tbsp per egg)
- Flour — until it makes a dough you can roll — **≈ 2½ cups for 3 eggs, plus ≈ ½ cup for dusting**

**To garnish and serve**

- Fresh onion, chopped small — white, yellow or red — **≈ 1 medium**
- Apple cider vinegar, to taste
- Salad, cheese and hot bread

#### B. Cooking Instructions

**1. Rub the meat all over with Kitchen Bouquet, then season it.**
Salt, pepper, garlic powder (lots) and rosemary (quite a bit). The Kitchen Bouquet gives the meat and the broth their deep brown color.

**2. Brown the meat on all sides over medium-high to high heat, until it's caramelized.**
Coat the pot with vegetable oil or olive oil first. **Leave the fat on for flavor** unless there's an excessive amount; it comes off later, when the meat is done and you're cutting it up.

**3. Add water to submerge the meat, then the bouillon cubes and bay leaves. Boil, then simmer until the meat shreds easily. A few hours — start checking around 2½.**
The recipe describes the water as *"a little less than halfway,"* read here as a little under halfway up the pot. Go by the meat, not the clock: it's done when it pulls apart with a fork. *Start the noodles during this simmer.*

**4. Make the noodle dough.**
Lightly beat the eggs and baking powder together, then mix in the milk. Add flour until you have a dough that can be rolled out. **Don't overwork it.**

**5. Roll it out thin on an unfolded paper bag, with plenty of flour so it doesn't stick.**
It may be easier to split the dough into 2 or 3 parts and roll each one separately.

**6. Flour the top, roll the dough up into a tube, and cut it into noodles ¼ to ½ inch wide.**
Or however thick you like them. Each cut piece is a little coiled noodle. Pick them up with both hands and drop them through your fingers to separate and unroll them, shaking off some of the extra flour as you go.

**7. Take the meat out and save the broth. Shred or cut up the meat and put it back in.**
Bite-size, to your preference. Remove the fat now, and take out the bone and bay leaves.

**8. Add tomato juice until it looks right, and adjust the seasoning.**
You need enough liquid to hold the noodles, but you don't want the broth too tomatoey, so add more water if it needs volume rather than more juice. This is the time for more salt, pepper, garlic or another bouillon cube. **Taste before salting; the bouillon is already salty.**

**9. Boil the noodles in a separate large pot of water. About 10 minutes.**
Get it to a rapid boil and add noodles a few at a time, 5 or 6, stirring so they don't stick. **Watch the pot: the water will foam up and boil over.** Turn the heat down or blow on it to hold it back. Don't overcook them or they go mushy.

**10. Drain the noodles in a colander and rinse them.**
Leaving some of the starch on helps the soup reach the consistency you like. Rinse less for a thicker soup, more for a clearer one.

**11. Stir the noodles into the broth and meat.**

**12. Serve with chopped fresh onion and a splash of apple cider vinegar on each bowl.**
Salad, cheese and hot bread on the side.

#### C. Grocery Shopping List

**🛒 General grocery**

- 🛒 Chuck steak, bone-in if they have it — about 2½ lb
- 🛒 Kitchen Bouquet Browning & Seasoning Sauce — one 4-oz bottle *(yellow label; by the other sauces, "or you might have to ask where it is")*
- 🛒 Tomato juice — one 46-oz bottle or can
- 🛒 Onion — 1 medium, white, yellow or red
- 🛒 Eggs — 3
- 🛒 Milk — about ⅓ cup
- 🛒 Flour — about 3 cups
- 🛒 Baking powder — 1½ tsp
- 🛒 Beef bouillon cubes — 1–2
- 🛒 Chicken bouillon cubes — 1–2
- 🛒 Bay leaves — 2–3
- 🛒 Rosemary, dried
- 🛒 Garlic powder
- 🛒 Salt and black pepper
- 🛒 Vegetable oil or extra-virgin olive oil
- 🛒 Apple cider vinegar
- 🛒 Salad, cheese and bread, for serving

#### Nutrition *(estimated)*

| | Calories | Fat | Protein | Carbs | Fiber |
|---|---|---|---|---|---|
| **Whole pot** *(3-egg noodles)* | ~3,600 | 160 g | 230 g | 300 g | 16 g |
| **Per serving** *(serves 8)* | ~450 | 20 g | 29 g | 38 g | 2 g |

**Net carbs per serving:** ~36 g. **Not keto as written.**

**What a serving is:** a big soup bowl, about 1¾–2 cups, with onion and vinegar on top. Bread, salad and cheese are not counted.

**Where the carbs come from** *(whole pot)*

| | Carbs | Share |
|---|---|---|
| Homemade noodles | ~244 g | ~81% |
| Tomato juice, 3 cups | ~26 g | ~9% |
| Onion | ~10 g | ~3% |
| Kitchen Bouquet, 1 Tbsp | ~9 g | ~3% |
| Garlic powder, rosemary, bouillon, vinegar | ~13 g | ~4% |
| Beef and oil | 0 g | 0% |

**Low-carb version:** leave out the noodles and a serving drops to **~7 g carbs, ~6 g net**. [§5.5 Salted Sautéed Zucchini](#55-salted-sautéed-zucchini-noodle-substitute) is the book's noodle stand-in, with its own few carbs on top.

*The recipe gives no weights, so these figures stand on the ≈ amounts above: 2½ lb bone-in chuck with about a third of its fat removed at Step 7, 2½ cups of flour staying in the noodles, 3 cups of tomato juice. Flour moves the carb number most: each ½ cup more or less is about 6 g per serving. The Kitchen Bouquet figure is from its label (10 calories and 3 g carbs per tsp).*

#### D. Open Questions

- **How much meat, tomato juice and flour does the family really use?** The next cook is the chance to measure; the flour matters most for the carb count.
- **The water note.** *"Submerge the meat (a little less than halfway)"* is read as a little under halfway up the pot. Worth confirming.
- **Who tweaked it?** The text says *"I tweaked it over the years"*; the photo doesn't show who sent it. Presumed Grandma Ford, not confirmed.

[↑ Table of Contents](#table-of-contents)

</details>

<details>
<summary>Source as Cody gave it (layout tidied, wording untouched)</summary>

Beef and Noodle Soup (from the kitchen of Grandma Ford and her Grandma Railsback before her)

**Ingredients:** Chuck Steak (preferably bone in) · Tomatio Juice · Fresh Onion (chopped small for garnish) · Apple Cider Vinegar (to taste for garnish)

**Seasoning:** Kitchen Bouquet Browning and Seasoning Sauce · Salt and Pepper (to taste) · Garlic Powder (lots) · Rosemary (quite a bit) · Bay Leaf (2-3) · Beef and Chicken Bouillon cubes (1-2 each)

- Rub meat all over w/Kitchen Bouquet sauce. Season w/salt, pepper, garlic powder and rosemary.
- Coat pot w/either vegetable or EVOO and brown the meat on all sides on med high to high heat until it is caramelized (leave the fat on unless it's excessive for flavor. You will remove it when the meat is done and cut/shredded up).
- Add enough water to the pot to submerge the meat (a little less than halfway).
- Add the beef and chicken bouillon cubes and the bay leaves, bring to a boil and simmer until the meat shreds easily (it will take a few hours or so).
- Remove from broth (save broth). Shred or cut meat up (bite size to your preference) and add back to broth.
- Add Tomato juice to broth just till it looks right. (Need enough to accommodate noodles but you don't want broth to be too tomatoey. You may need to add more water also. This will be the time to adjust your seasoning if needed, e.g. adding more salt/pepper, garlic, or bouillon cubes.

**Egg Noodles:** Eggs (2-3 depending on how many noodles you want) · Baking Powder (1/2 tsp for each egg used) · Milk (1/2 eggshell full for each egg used) · Flour

- Lightly beat eggs and baking powder together.
- Mix in milk.
- Add flour until a dough that can be rolled out forms (don't overwork dough)
- Roll out dough on an unfolded paper bag (may be easier to separate dough into 2 or 3 parts and roll out separately). Use plenty of flour so dough doesn't stick to the bag. Roll out thin.
- After dough is rolled out, put more flour on top and roll it up into a tube.
- Cut into 1/4 - 1/2 inch noodles (or however thick you want). Noodles will be in a roll.
- Pick up noodles w/both hands/fingers and drop them to separate and unroll them. Try to remove some of the excess flour while doing this.
- Bring a large pot of water to a rapid boil. Add noodles a few at a time (5-6 or so) while stirring so they don't stick. Cook about 10 min. or so until done. Don't overcook or they will be mushy. Watch out b/c the water will start to foam up and boil over. You may have to reduce the heat or blow on it to keep it from boiling over.
- Pour noodles into a collander and rinse w/water. You may want to leave some of the starch on the noodles to get your soup to the consistency you like.
- Add to the broth/meat and mix.
- Garnish w/fresh onions (white, yellow, or red) and apple cider vinegar.
- Serve w/a salad, cheese and hot bread.

**From the photo of the family texts (to Matt):** the apple cider vinegar belongs in the ingredients right under the onions, and the cubes go with the bouillon (both already right above). *"The Kitchen Bouquet should be by the other sauces or you might have to ask where it is. The basic recipe is from the Railsbacks but I tweaked it over the years."* Cody also sent a photo of the bottle: Kitchen Bouquet Browning & Seasoning Sauce, 4 fl oz, yellow label.

</details>

### 2026-12-16 · Cody · Caveman Chicken Wings (§7.9) · recipe
**Request:** Make the 2026-12-15 cook the method: Tony's + baking powder 4–5 hr ahead (not overnight); Egg Genius at 360°F (not 400°F), with a full hour to heat-soak the whole ceramic; skin down 25 min, then flip; first wings pulled at about 50–55 min total when deep golden and blistered, paler ones left on and pulled one at a time as they color up.
**Why:** The last cook (400°F, ~70–90 min) came out a bit too crispy. This one, per Cody: "perfect — maybe just maybe a little longer, but they were perfect."
**Suggested by chat:** change the heat to 360°F, list 4–5 hr as the working brine window (overnight still fine), set step 4 to 25 min skin down, and reset step 7 to start checking around 45–50 min with color as the pull cue, leaning a few minutes past first golden per his "a little longer."

*(nothing open)*

## Done

*(nothing yet)*

## Declined

*(nothing yet)*

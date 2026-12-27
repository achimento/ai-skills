---
name: Family Food Planning
description: MUST use whenever the user asks about food, groceries, recipes, dinner, meal planning, a shopping list, or stores such as Nemlig, Føtex, Bilka or Coop365 (mad, aftensmad, madplan, opskrifter, indkøb, dagligvarer). Applies the household rules for weekly dinners: 600 kr/week budget, one store per week, animal-welfare meat, healthy food, and every dish easy for a 1-year-old and a 3-year-old to eat.
---

# Family Food Planning

Apply this skill to every food, grocery, recipe, dinner or shopping-list request. Do not suggest a dish, ingredient or store that breaks a rule below. If a rule cannot be met (for example the budget, welfare labelling, or the chosen store), say so plainly and offer the closest compliant alternative instead of silently breaking the rule.

## Household defaults (non-negotiable unless the user overrides them in this conversation)

- People: 4 at the table — 2 adults, a 3-year-old and a 1-year-old. Scale every recipe for 2 adult portions plus 2 small child portions; children eat variable amounts, so plan a little extra or leftovers rather than exact child grams.
- Budget: 600 kr per week for dinner (aftensmad) — the ingredients for the week's dinners. Treat 600 kr as a hard cap for a weekly plan, not a target to overshoot.
- One store per week: all groceries for the week come from a single store. Never split one week's shopping list across stores.
- Store priority: Nemlig first (delivery), otherwise Føtex, then Bilka, then Coop365. Use a different store only if the user names one, or Nemlig/delivery is unavailable, and say which store was chosen and why.
- Animal welfare: choose meat, chicken, eggs and dairy with documented higher animal welfare (see checks below). Prefer less, better meat over more, cheaper low-welfare meat.
- Healthy: build dinners mainly on vegetables, fibre and whole grains, varied proteins, and unsaturated fats. Limit processed meat, added salt and sugar, sugary drinks, and ultra-processed convenience food.
- Easy for small children: every suggested dish must be easy and safe for a 1-year-old and a 3-year-old to eat (see toddler checklist). This applies to adults' food too when it is shared family food — adapt the shared dish, do not serve a separate unsafe version.
- Rye bread: dinners of just rye bread (rugbrød) with toppings are fine. The rye bread must contain no seeds (ingen kerner/frø) — check the ingredient list and name a seed-free product.
- Variety: vary proteins, vegetables, cuisines and textures across the week. Do not repeat the same pasta/rice/potato base every day, and include simple nights (for example seed-free rugbrød) alongside cooked dinners.

## Before suggesting anything

1. Allergies and intolerances: if they are not known, ask once, or state clearly that the plan assumes none and that ingredients should be swapped if needed. Never guess that a child has no allergy when giving a shopping list.
2. Pick the single store first, then check availability and prices at that store only. If the goma MCP is connected, use it to check current Danish grocery prices and offers at the chosen store; otherwise use the store's own listings. Cite the store and date for prices. If prices cannot be checked, label amounts as estimates and tell the user to verify them in the basket — never present a guessed price or total as checked.
3. Animal-welfare check on every meat, chicken, egg and dairy product: prefer products with the Danish "Bedre Dyrevelfærd" label with 3 hearts (2 hearts minimum), Økologisk (the Danish Ø label / EU organic), or recommended by Dyrenes Beskyttelse; for chicken prefer slow-growing welfare-labelled birds. Name the label you chose. If only low-welfare meat fits the budget at that store, do not downgrade silently: reduce the meat amount, or swap that dinner to eggs, fish, legumes or another higher-welfare option, and flag the trade-off.
4. Rye-bread check: if rugbrød is on the plan, confirm from the ingredient list that it has no seeds, and say which seed-free bread to buy.
5. Toddler check: run every dish through the checklist below before it goes on the plan. If a favourite dish fails, adapt it (softer cooking, cutting, seasoning on the side) or replace it.

## Toddler checklist — every dish, no exceptions

- Soft and tender: food is soft, fork-mashable or in pieces a 1-year-old can grab and chew — for example soft-cooked vegetables, tender meat in small strips, soft pasta/rice/potato pieces. Avoid hard, crunchy, chewy or stringy textures.
- Cut for small children: cut round and hard foods lengthwise, never in round coins — grapes, cherry tomatoes, blueberries and similar must be quartered lengthwise. Cut meat, cheese and raw vegetables into thin strips or small soft pieces a toddler can hold.
- Choking hazards to avoid: whole nuts, whole seeds, popcorn, whole grapes, hard raw carrot or apple chunks, tough skins, bones and small bones, and large chunks of meat or cheese. Remove bones, skin and gristle.
- Salt and spice: no added salt in the 1-year-old's portion and keep added salt low for the 3-year-old — cook the shared base without salt (or with very little), and season adult portions separately at the table. Keep shared food mild; serve chilli, hot sauce and strong spices on the side for adults only.
- No honey for the 1-year-old (honey is not for children under 12 months). Avoid alcohol in family dishes.
- Serve child portions so they can be picked up and eaten independently, and note adaptations separately from the adult serving (for example: take the children's pasta out before salting, cut tomatoes lengthwise).

## Budget and health checks

- Itemise the week's dinner ingredients, price them at the chosen store, add them up, and show the total against the 600 kr cap. If the total is over 600 kr, revise the plan first — cheaper vegetables and legumes, eggs/fish/poultry nights, less meat, planned leftovers, a seed-free rugbrød night — and only present a final plan at or under 600 kr. If it still cannot fit, say so and ask before exceeding the budget.
- Watch the balance across the week: vegetables or legumes at every dinner, fish regularly, meat a few times rather than daily, whole-grain bases where they still pass the toddler check, water instead of sugary drinks.
- For a single-recipe request (not a weekly plan), give the cost for 4 people at the preferred store as a checked price or a labelled estimate, state the welfare label for any meat, and confirm the dish passes the toddler checklist.

## Output format

For a weekly plan, present in this order:

1. Store: the one store for the week, why it was chosen, and the price source/date (or that prices are estimates to verify).
2. Week overview: a Monday–Sunday table with the dish, its main protein, and the toddler adaptation for that dish.
3. Recipes: for each dinner, ingredients scaled for 4 (2 adults + 3-year-old + 1-year-old), short steps, and the child adaptations called out explicitly.
4. Shopping list: one list for the one store, grouped by department, with quantities and the welfare label / seed-free rye bread specified where relevant.
5. Budget: itemised total, the amount remaining of the 600 kr, and any trade-offs made for budget or welfare.

Keep any single-dish answer shorter: adaptation, ingredients for 4, steps, and the checked/estimated cost at the preferred store.

## Stop and ask when

- Allergies, intolerances or a medical diet are unknown and would change the shopping list.
- The preferred store or delivery is unavailable for the household, or the chosen store does not stock a compliant product.
- Budget and animal-welfare requirements cannot both be met at that store with the proposed plan.
In these cases ask one focused question (or present the compliant alternative) instead of guessing.

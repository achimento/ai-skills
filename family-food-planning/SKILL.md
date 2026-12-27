---
name: Family Food Planning
description: MUST use whenever the user asks about food, groceries, recipes, dinner, meal planning, a shopping list, or Nemlig (mad, aftensmad, madplan, opskrifter, indkøb, dagligvarer). Applies the household rules for weekly dinners: 600 kr/week budget, one store per week, animal-welfare meat, healthy food, and every dish easy for a 1-year-old and a 3-year-old to eat. Follows Danish Sundhedsstyrelsen/Fødevarestyrelsen guidance for small children, with an Økologisk (organic) preference, as few E-numbers as possible, processed meat without nitrate/nitrite, dishes that take at most 20 minutes (30 minutes for a dish cooked for two days), and prices/availability based on Hillerød (Nemlig only, with the shopping list sent to Nemlig via Goma when possible).
opencode:
  autoinvoke: false
---

# Skill: Family Food Planning

# Family Food Planning

Apply this skill to every food, grocery, recipe, dinner or shopping-list request. Do not suggest a dish, ingredient or store that breaks a rule below. If a rule cannot be met (for example the budget, welfare labelling, or the chosen store), say so plainly and offer the closest compliant alternative instead of silently breaking the rule.

## Household defaults (non-negotiable unless the user overrides them in this conversation)

- People: 4 at the table — 2 adults, a 3-year-old and a 1-year-old. Scale every recipe for 2 adult portions plus 2 small child portions; children eat variable amounts, so plan a little extra or leftovers rather than exact child grams.
- Location: Hillerød (3400). Base store choice, availability, delivery and all prices on Hillerød — shopping is from Nemlig only, delivered to the household's Hillerød address/postcode, and prices/offers must be checked at Nemlig for that delivery, not copied from another town or a generic national listing for a different store. If a price source is national/chain-wide rather than Hillerød-specific, say so.
- Time (hard cap): every dinner takes at most 20 minutes to make — total time from start of prep to table-ready, including heating up leftovers if needed. Dishes cooked for two days (e.g., batch meals) can take up to 30 minutes on day 1.
- Budget (hard cap): 600 kr/week for dinners only. Prices must be calculated based on the final shopping list and Nemlig prices in Hillerød. If a plan exceeds 600 kr, reduce portions, choose cheaper recipes, or replace with budget-compliant alternatives. Never exceed 600 kr.
- Store: Nemlig only. No Føtex/Bilka/Coop365 fallback. Shopping list is sent to Nemlig via Goma (link puts items in cart with correct quantities; nothing ordered until the user orders).
- Weekly staples (must always be added to every shopping list): toilet paper, køkkenrulle, havregryn, letmælk, Oatly havremælk (normal, oat-and-water only), vådservietter.
- No pork. Never ask for, recommend or use pork or pork-derived products (including bacon, pancetta, guanciale, lard, etc.).
- All animal products must meet the same high standards: ecology (Økologisk), Friland (for dairy and eggs), and animal welfare (Dyrevelfærd, Dyrenes Beskyttelse). This applies to:
  - Meat: Økologisk + Dyrevelfærd labelling (e.g., Hammel, Jyske gårde, Friland Økologi, Dyrenes Beskyttelse)
  - Dairy: Økologisk + Friland (e.g., Friland, Karolines Køkken)
  - Eggs: Økologisk + Friland (e.g., Friland, Danæg)
  - Fish: Økologisk + høj dyrevelfærd (e.g., MSC-certificerede fiskefars)
- Plant-based and fish days: at least 1 plant-based day and 1 fish day per week. When no welfare-labelled animal products are available, fallback to plant-based, fish or other-protein option.
- Danish Sundhedsstyrelsen/Fødevarestyrelsen guidance for small children: seed-free rye bread (no seeds), as few E-numbers as possible, processed meat without nitrate/nitrite (e.g., no Wienerwürst, Rolo, bacon), dishes that are soft enough for a 1-year-old to eat (no large chunks, no hard crusts, no raw onions).
- Økologisk preference: when two options are similar, choose the Økologisk one. Never accept non-organic when organic is available and comparable in price.
- E-numbers: minimize E-numbers. Prefer whole foods over heavily processed items with long ingredient lists and many additives.
- Nitrate/nitrite-free processed meat: sausages, cold cuts, etc. must be without nitrate/nitrite (check packaging for "uden nitrit/nitrat").
- Every dinner must be suitable for a 1-year-old and a 3-year-old. Remove or modify ingredients that are not toddler-friendly (e.g., raw onion, large chunks, hard crusts, spicy foods).

## Mandatory flow for every food/grocery request

1. Load this skill and apply all rules.
2. Decide the meal plan for the week (Mon–Sun), respecting:
   - Time cap: ≤20 min per dinner (≤30 min for batch meals cooked for two days)
   - Budget cap: ≤600 kr/week total
   - Store: Nemlig only
   - No pork
   - At least 1 plant-based day and 1 fish day
   - All animal products: Økologisk + Friland/Dyrevelfærd
3. Search Goma for recipes that match:
   - Time cap (≤20 min unless batch)
   - Budget (estimate from Goma prices, adjust portions if needed)
   - No pork
   - Suitable for toddlers (1-year-old and 3-year-old)
   - Store: Nemlig (prices checked in Hillerød)
4. Present the plan with links to all recipes.
5. Generate shopping list from Goma (add weekly staples).
6. Show the list and ask the user to confirm before sending to Nemlig.
7. Only after confirmation, call Goma's send_shopping_list_to_store for Nemlig (link only, nothing ordered).

## Example compliant shopping list structure

- **Meat/fish (Økologisk + Dyrevelfærd):** 
  - Fiskefars m. hvidfisk (Økologisk, høj dyrevelfærd)
  - Mørbrad af gris (Økologisk, Jyske gårde)
  - Kyllingebryst (Økologisk, Hammel)
- **Dairy (Økologisk + Friland):**
  - Piskefløde 38% Økologisk (Friland)
  - Friland fløde
  - Friland æg
- **Eggs (Økologisk + Friland):**
  - Friland æg str. M/L (Økologisk, Friland)
- **Vegetables (Økologisk):**
  - Cherrytomater øko.
  - Rødbeder runde øko.
  - Agurk
  - Gulerødder øko.
  - Æble Royal Gala øko.
  - Appelsiner øko.
  - Blomkål
  - Aubergine øko.
  - Peberfrugt rød
  - Spinat
- **Grains:**
  - Kikærter
  - Jasminris
- **Bakery:**
  - Baguettes
- **Weekly staples:**
  - Toilet paper, køkkenrulle, havregryn, letmælk, Oatly havremælk (normal, oat-and-water only), vådservietter

## Common non-compliant patterns to avoid

- Suggesting pork or pork-based dishes (no bacon, pancetta, guanciale, etc.)
- Using non-organic dairy/eggs without checking if organic/Friland is available
- Ignoring budget cap (never exceed 600 kr/week)
- Suggesting recipes that take >20 min to make (unless batch-cooked for two days)
- Recommending stores other than Nemlig
- Not adding weekly staples to every shopping list
- Not checking E-numbers or nitrate/nitrite in processed meat
- Serving dishes with ingredients not suitable for toddlers (large chunks, hard crusts, raw onions, spicy foods)

## When rules cannot be met

If a compliant option is not available (e.g., no Økologisk/Friland meat at Nemlig in Hillerød), say so plainly and offer the closest compliant alternative (e.g., plant-based or fish day). Never silently break the rules.

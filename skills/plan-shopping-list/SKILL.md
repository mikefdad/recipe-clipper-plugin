---
name: plan-shopping-list
description: Use when the person wants a shopping list or grocery list from their saved recipes, or asks to add, remove or clear items on their Recipe-Clipper shopping list.
---

# Shopping list from saved recipes

The shopping list needs a paid Recipe-Clipper plan. If a tool refuses because of the plan, pass on its message as it is.

1. Find the recipes with `search_recipes` and `get_recipe`.
2. Add their ingredients with `add_to_shopping_list`.
3. Show the list with `get_shopping_list`. Remove items with `remove_from_shopping_list`; clear it with `clear_shopping_list` only when the person asks to clear the whole list.

Use the quantities from the recipes as the tools return them; do not guess amounts.

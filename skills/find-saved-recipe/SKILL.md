---
name: find-saved-recipe
description: Use when the person asks about recipes they have saved, wants to find one again ("that chicken thing I saved"), asks what to cook from their collection, or wants to edit, file or delete a saved recipe in Recipe-Clipper.
---

# Find and manage saved recipes

1. Search first with `search_recipes`, using the words the person used (a dish, an ingredient, a cuisine). Try a shorter or different word before saying nothing matched.
2. Open the one they want with `get_recipe` and give the ingredients and steps from the tool's result, not from memory.
3. Folders: `list_folders`, `create_folder`, `add_recipe_to_folder`, `remove_recipe_from_folder`.
4. Changes: `edit_recipe` for corrections the person asks for. Use `delete_recipe` only when the person clearly asks to delete that recipe, and name it back to them first.
5. Sharing (paid plans): `share_recipe` makes a link; `stop_sharing` turns it off.

Answer only from what the tools return. If a recipe is not in their collection, say so and offer to save one from a link.

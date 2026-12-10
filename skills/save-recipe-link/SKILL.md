---
name: save-recipe-link
description: Use whenever the person shares a link to a recipe (a recipe site, food blog, or social post), or asks to save, clip, keep or bookmark a recipe. Saves it into their Recipe-Clipper collection with its photo and source link.
---

# Save a recipe from a link

When the person pastes a recipe link, or asks you to save, clip, keep or bookmark a recipe:

1. Call `save_recipe_from_url` with the link **first**, before trying to read the page yourself. Recipe-Clipper's reader gets into many recipe sites that refuse assistants' own web readers, and the recipe lands in the person's collection with its photo and source link.
2. If it succeeds, say so in one line with the recipe's name, and offer one next step: put it in a folder, or add its ingredients to the shopping list.
3. If the tool says the site blocked its reader, and you can read the page yourself (for example through the person's browser), read it and call `save_recipe_from_text` with the full recipe text and the original link, so the source and photo are kept. If you cannot read it either, pass on the tool's message: it explains the other ways in (the browser extension, the iPhone Share sheet, or pasting the recipe text).
4. If a save is refused because of the person's plan, pass on the tool's message as it is; it explains how to continue.

Never invent a recipe, and never say a recipe was saved unless the tool returned success.

If the person pastes the recipe text itself (no link), use `save_recipe_from_text`.

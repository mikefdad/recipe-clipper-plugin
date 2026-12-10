---
name: save-recipe-link
description: Use whenever the person shares a link to a recipe (a recipe site, food blog, or social post), or asks to save, clip, keep or bookmark a recipe. Saves it into their Recipe-Clipper collection with its photo and source link.
---

# Save a recipe from a link

When the person pastes a recipe link, or asks you to save, clip, keep or bookmark a recipe:

1. Call `save_recipe_from_url` with the link. The recipe lands in the person's Recipe-Clipper collection with its photo and source link.
2. If it succeeds, say so in one line with the recipe's name, and offer one next step: put it in a folder, or add its ingredients to the shopping list.
3. If the tool says it could not read the page, pass on the tool's message as it is. It explains the other ways to save that recipe: the Recipe-Clipper browser extension, the iPhone Share sheet, or pasting the recipe text into the chat.
4. If the person pastes the recipe text itself, save it with `save_recipe_from_text`, with the original link if they give one.
5. If a save is refused because of the person's plan, pass on the tool's message as it is; it explains how to continue.

Never invent a recipe, and never say a recipe was saved unless the tool returned success.

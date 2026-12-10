# Recipe-Clipper for Claude

Save recipes from any link into your own Recipe-Clipper collection, find them again, sort them into folders and build a shopping list, all from a chat with Claude.

Paste a recipe link and Claude saves it to Recipe-Clipper with its photo and the link back to the original site, without the ads and life stories. Ask "what was that soup I saved?" and Claude finds it in your collection. Ask for a shopping list for this week's recipes and Claude builds it.

## What's inside

- **Connector:** the Recipe-Clipper MCP server at `https://www.recipe-clipper.com/api/mcp`. You sign in to your Recipe-Clipper account when you connect (OAuth); Claude never sees your password.
- **Skills:**
  - `save-recipe-link`: saves a pasted recipe link (or recipe text) to your collection.
  - `find-saved-recipe`: searches, opens, files, edits and shares your saved recipes.
  - `plan-shopping-list`: turns saved recipes into a shopping list.

## What it sends, and where

Only to Recipe-Clipper (`www.recipe-clipper.com`): the recipe links or recipe text you ask Claude to save, your searches of your own collection, and folder and shopping-list changes you ask for. Nothing runs on your computer: there are no hooks, scripts or local programs in this plugin. Privacy policy: https://www.recipe-clipper.com/privacy

## Plans

New accounts get everything free for 48 hours; after that, free accounts keep a few saves, and the shopping list and share links need a paid plan. See https://www.recipe-clipper.com/pricing

## Support

support@recipe-clipper.com · https://www.recipe-clipper.com

## License

MIT. See LICENSE.

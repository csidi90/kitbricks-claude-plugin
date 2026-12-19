---
name: kitbricks-products
description: Use when creating or improving a digital product on KitBricks (course, e-book, workbook, planner, calculator, quiz, prompt pack) so it is useful, clear and ready for its sales page.
---

# Building good KitBricks products

## Before writing
- Ask who the product is for and what result the buyer gets. One clear promise beats a long list.
- Check `search_templates` first: a matching template is a tested structure. Read it with `get_template`.
- Call `get_product_format` once before `create_product` and follow its JSON schema exactly.

## Structure
- 3–12 sections, each useful on its own, with short unique ids (a-z, 0-9, -).
- `visibility`: the first section is usually `demo` (free preview on the sales page), the rest `buyers`. Ask the user if unsure.
- Use interactive blocks where they help: checklists and progress for planners, inputs and calculations for calculators, quiz blocks for quizzes, prompt and copytext blocks for prompt packs.
- No filler, no invented facts, numbers or quotes. Health, money and legal topics stay general and say so.

## Sales texts
- `title`: the promise in plain words (max 120 characters).
- `benefit`: one line about the buyer's result.
- `description`: who it is for, what is inside, how it is used.
- `price` in the product's currency (major units). Suggest a price, the user decides.

## Changing products
- Read the product with `get_product` first and pass its `revision` to `update_product`.
- Change only what the user asked for; use `replace_sections` for single sections.
- If a call returns `invalid_spec`, fix exactly the listed paths and call again.

## Finishing
- Give the editor link after every change.
- `check_publish_readiness` lists what is missing (for example the imprint) and returns the publish page link. The user confirms publishing there.

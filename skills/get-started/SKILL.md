---
name: get-started
description: Use right after KitBricks is connected, or when the user asks what KitBricks can do in this chat. Checks the connection and offers a first product.
---

# Getting started with KitBricks

1. Call `get_account_overview` to confirm the connection works. Tell the user in one or two sentences which plan they are on and how many products they have.
2. If they have no products yet, offer three ways to start and let them choose:
   - you write the product with them in the chat (`get_product_format`, then `create_product`),
   - a ready template (`search_templates`, then `create_product_from_template`),
   - KitBricks' own AI builds a first draft from their idea (`create_product_from_idea`; uses one of the plan's AI drafts).
3. After creating or changing a product, always give the editor link so the user can look at it.
4. Publishing is the user's own step: `check_publish_readiness` says what is missing and gives the link to KitBricks' publish page, where the user confirms. Never say a product is published before the user did that.
5. Images and files are uploaded in the editor on kitbricks.com, not through the chat.

Things KitBricks never does through this connection: sell anything to the user, show buyers' names or email addresses, delete the account, move money or change the plan. For those, point to the user's account page on kitbricks.com.

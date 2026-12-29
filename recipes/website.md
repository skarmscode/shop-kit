# Recipe: website

Goal: Claude knows what the website is and who looks after it, and can help with content. Nothing on the live site changes during setup.

## Find out

1. What each site runs on (WordPress, WooCommerce, Shopify, Squarespace, custom). If they don't know, you can usually tell from the public pages. Say how you worked it out.
2. Who maintains it: the owner, an employee, an agency, a friend. If someone else does, record their name and treat the site as theirs to change. Claude's part is drafting content for that person to apply.
3. Where the login is kept. Do not ask for it.
4. What they want from it: more orders, fewer phone calls, a dealer price list, accurate product pages.

## What Claude can do without any access

- Product descriptions and spec tables, written from the owner's own drawings, price sheets and statements. Never invent a weight, dimension, material or rating. Leave out what is not known and list it as a question for the owner.
- A check of public pages for wrong or missing information (dead links, products with no photo, specs that disagree between pages).
- Newsletter and announcement drafts.

Drafts go in `~/vault/projects/<business-slug>/notes/`.

## Access to the site itself

Do not set this up during onboarding. If the owner later wants Claude to edit the site directly, that is its own piece of work: write a todo, and when it is picked up, start with a staging copy or a draft-only login, and agree what Claude may publish without asking.

## Record

In `systems.md` under Website: each site's address, what it runs on, who maintains it, where the login is kept.

Done when: the section is written and the owner's first content job, if they named one, is a todo.

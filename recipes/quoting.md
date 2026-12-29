# Recipe: quoting

Goal: capture how this shop prices work, from the owner's own words and past quotes, so a later session can build a quote the way they would.

Do not build a quoting tool during onboarding. Build it after seeing real quotes.

## Find out

1. How a quote gets made today, start to finish: what comes in (a drawing, an email, a phone call), what they work out, what goes back to the customer and in what form.
2. What it is built from: shop rate, machine time, setup, material and markup, tooling, outside processes (heat treat, coating, engraving), minimums, lead time. Record each number exactly as they state it. If they are not ready to state a number, leave it blank. Never fill in a typical rate.
3. Where past quotes live, and how quotes and invoices are numbered.
4. Whether dealers get a price sheet, and where the current one is.

## Collect examples

Ask for three to five past quotes that they consider well priced, ideally of different kinds. Quotes name customers, so copy them to `~/vault/private/quotes-examples/`, not into the main vault.

## Write down the rules

Create `~/vault/projects/<business-slug>/reference/quoting-rules.md`: the steps, the rates and markups as stated, and the judgment calls ("rush jobs get...", "repeat customers get..."). Mark each line as stated by the owner or worked out from an example, with the date.

## Then

Write a todo (owner: claude): "Build a /quote skill from the quoting rules and examples". When it is picked up, the skill should produce a draft in the owner's existing format, show the working, and flag anything it had to assume. The owner approves every quote before it goes out.

Done when: `quoting-rules.md` exists, examples are in `private/`, and the todo is written.

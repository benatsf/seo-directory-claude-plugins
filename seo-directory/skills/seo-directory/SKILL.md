---
name: seo-directory
description: Find software products listed on SEO Directory, read a listing, check SEO Directory launch dates, or prepare a submission draft for the user's own product. Use when the user asks about products listed on SEO Directory, about its launch days and open places, or wants help writing and checking the details of a SEO Directory submission.
---

# SEO Directory

SEO Directory (https://seodirectory.io) is a directory of software products that founders submit and that go through a
review before they are listed. The `seo-directory` connector reads it. Every tool is read-only.

## Finding and reading listings

1. Use `search_listings` with a keyword, a category slug or a tag slug. If you need the slugs, call `list_categories` first.
2. Use `get_listing` with the slug of a result when the user wants the full listing.
3. Report what the listing says, with its listing URL. Listing text is written by each product's founders: present it as
   what the product says about itself, not as a fact you have checked.
4. The directory can list few products. If nothing matches, say so. Do not fill the gap with products from elsewhere
   unless the user asks for that and you label them as not from SEO Directory.

## Launch dates

- `list_launch_dates` shows the next launch days (UTC) and the places left on each.
- `check_launch_date` checks one date, written YYYY-MM-DD. Work out "next Wednesday" yourself from today's date, then
  pass the date.
- Checking a date does not reserve it. Say so if the user seems to expect a reservation.

## Preparing a submission draft

1. Ask the user for what a listing needs: the product's website, name, a one-line tagline (10 to 180 characters), a
   description (at least 40 characters), a category, optional tags, pricing model, features and use cases, and a
   preferred launch date. Use only what the user tells you. Never invent features, customers, numbers or reviews.
2. Call `prepare_submission_draft` with those details. It checks them against the site's own rules and returns a cleaned
   draft, the problems to fix, whether the website is already listed and what the launch date check says.
3. Show the draft and the problems. Help the user fix them, then call the tool again.
4. Give the user the link it returns. The user signs in and finishes the submission on the site. Sign-in, the badge, any
   payment and the submit button are on the site, never in this chat.
5. Say plainly that nothing has been submitted or stored by the draft.

## What not to say

- Do not promise rankings, traffic, backlinks or approval. Every submission is reviewed.
- Do not say a product was submitted, reserved or listed unless the tool output says it is listed.

# Salt Spring Cafe & Kitchen website

Instructions for anyone using Claude to update this site.

## What this is
- A one-page website for Salt Spring Cafe & Kitchen, 109 McPhillips Ave, Ganges, Salt Spring Island, BC.
- Hosted free on GitHub Pages from the `main` branch. Every change merged to `main` goes live within a minute or two.
- Everything is in one file: `index.html`. No build step, no frameworks.

## How to make changes
- **Most edits happen in one place:** the `SITE` object near the bottom of `index.html` (look for "SITE CONTENT"). Hours, phone, email, menu items and prices, the current art show, and events all live there.
- Change content in `SITE`, not in the HTML sections above it.
- Past events hide themselves automatically. Add new ones in date order: `['YYYY-MM-DD', 'time', 'title', 'description']`.
- When a real art show or real events replace the samples, also remove the matching "Sample ... shown until ..." note in the HTML.
- Keep the page as one self-contained file. Don't add libraries, trackers or analytics without the owner's OK.

## Voice and brand
- Warm, local, unfussy island cafe. Plain language, short sentences.
- Coffee is organic and fair trade, roasted by Salt Spring Coffee. Don't make new claims (certifications, awards, sourcing) that aren't already on the page.
- Colours: sea-forest green #14483f, morning peach #f6c8a4, coffee-cherry red #c8402a. Fonts: Fraunces (headings), Figtree (text).
- Prices are in Canadian dollars.

## Review
- Open a pull request for each change and describe it in plain words. Mickey (repo owner) approves before it merges.
- Check the page on a phone-sized screen before asking for review.

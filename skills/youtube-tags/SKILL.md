---
name: youtube-tags
description: "Decide what goes in the YouTube Studio Tags box (separate from description hashtags). Defaults to blank and adds only real misspellings or spelling variants within the 500-character limit."
argument-hint: "[title or topic] [optional: channel name, product/person names, existing tags to audit]"
---

# YouTube Tags

Input: video title or topic, plus any channel, person, or product names (or existing Studio tags to audit). Output: `leave blank` or a paste-ready comma list for the YouTube Studio Tags box, with the API character count.

Based on the [tag research](../../RESEARCH.md#youtube-tags) (YouTube Help, Creator Insider, 24 popular videos across 8 channels).

## Steps

1. Check every channel, person, brand, or technical term in the video: do viewers commonly misspell it or write it another way?
2. If not, return `leave blank` and stop.
3. If yes, list only those real misspellings or spelling variants (and the canonical name only if it helps disambiguate). Check total length against YouTube's 500-character limit, counting commas and quotes around multi-word tags.
4. If auditing existing tags, cut generic filler, hashtags, and unrelated keywords; keep only useful spelling variants or clear the box.

## Rules

- Default is blank. YouTube states tags play a minimal role in discovery unless content is commonly misspelled.
- Studio Tags only. Never put `#hashtags` here — topic hashtags belong in the description.
- No padding to hit a count. Zero tags is normal (MrBeast and 3Blue1Brown use 0; sampled median was 4).
- No ordering tricks. Evidence shows no ranking gain from tag order; put the main variant first for readability only.
- 60 seconds max. Put the rest of your time into title, thumbnail, and description.

## Template

```text
Studio tags: [leave blank | tag1, tag2, ...]
API length: [n]/500 chars
Why: [one line]
```

## Examples

Input: `"Why 16GB VRAM Is Not Enough for Local LLMs"`

```text
Studio tags: leave blank
API length: 0/500 chars
Why: No commonly misspelled names or terms; title and description cover the topic.
```

Input: `"How Ali Abdaal Runs His Studio"; channel name often misspelled "Ali abdal"`

```text
Studio tags: Ali abdal, Ali Abdaal
API length: 24/500 chars
Why: Covers the common spelling variant viewers type in search.
```

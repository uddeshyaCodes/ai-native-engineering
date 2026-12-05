---
name: menti-quiz-extractor
description: Extract the real quiz questions and answer options from Mentimeter (menti.com) links shared for a lecture. Use when the user pastes menti.com links, asks for the in-lecture poll questions, or when quiz.md needs real stems instead of transcript-reconstructed ones.
disable-model-invocation: true
---

# Menti quiz extractor

Pulls poll stems and options from a Menti link through the public audience API. No login is needed.

## Input

One or more links such as `https://www.menti.com/<key>?source=qr-widget`. The key is the path segment after `menti.com/` (letters and digits, before any `?`).

## Steps

1. **Extract the key** from each link. Ignore the query string.
2. **Fetch the slide deck with curl.** Do not use WebFetch on the plain menti.com page; it returns only the first stem.

   ```bash
   KEY="<key>"
   curl -s "https://www.menti.com/core/audience/slide-deck/$KEY" -o "/tmp/menti-$KEY.json" -w "%{http_code}\n"
   ```

   Expect HTTP 200. If it is not 200, report the code and the link, and carry on with the other links.
3. **Parse stems and options.** The data is at `slide_deck.slides[]`, with the stem in `.title` and the options in `.interactive_contents[0].choices[].title`. Some slides (intro, results, text slides) have no choices, so guard for that:

   ```bash
   jq -r '.slide_deck.slides[] | "Q: \(.title // "(no title)")\n" + ((.interactive_contents[0].choices // []) | to_entries | map("  \(.key + 1). \(.value.title)") | join("\n")) + "\n"' "/tmp/menti-$KEY.json"
   ```

   If the structure differs from this, inspect the JSON with `jq 'keys'` and adapt. Do not guess fields.
4. **Handle the quirks:**
   - The API has **no correct-answer field**. Never present an answer as coming from Menti.
   - Slides without choices may be open-ended, word-cloud, scale or text slides. List them as non-multiple-choice and say so.
   - Titles can contain HTML entities or line breaks. Clean them for display but keep the wording.
5. **Deduce the correct answers** from the lecture transcript and any existing `quiz.md`. For each question, give the answer, the evidence (where the lecturer said it) and a confidence level:
   - **Stated:** the lecturer or TA announced the answer in the transcript.
   - **Deduced:** the lecture content clearly implies it.
   - **Unknown:** no basis; say so and ask the user instead of guessing.
6. **Report** a table per link: question number, stem, options, answer, confidence, and the evidence source. Keep the original option order.

## Output

Return the extracted questions in the structure the notes expect, so the `lecture-study-notes` skill can drop them into `quiz.md`. When run on its own, show them to the user and ask where to write them.

## Rules

- Never fabricate options. Only use what the API returned.
- Do not send anything about the user or the project to the Menti API. The request is just the key.
- The key identifies a poll, so treat the links as lecture material, not secrets, but do not publish them anywhere.
- Delete the temp files in `/tmp/menti-*.json` when done.

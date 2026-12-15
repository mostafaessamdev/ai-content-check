# Signal, an AI content evidence report

A single static page that measures whether a piece of text or an image file carries signs of AI generation, and shows the reasoning behind every number.

Live: https://mostafaessamdev.github.io/ai-content-check/

## What it does

**Text.** Eight measurements run in the browser, each with its own weight, its own reference range and its own stated failure mode:

1. Sentence-length variation (burstiness)
2. Sentences sitting at the average length
3. Stock AI phrasing, from a fixed list of 110 phrases
4. Repeated four-word sequences
5. Repeated sentence openers
6. Punctuation and formatting habits
7. Vocabulary spread (MATTR-50)
8. Position against a bundled reference set

The weighted result is combined with a second opinion from a language model asked to judge the same text against a strict rubric. Both contributions are printed separately, and the combined number changes its band when the two disagree.

**Image.** EXIF and camera tags, C2PA / Content Credentials (JUMBF), PNG text chunks, XMP, generator signatures, container structure and dimension fingerprints. When a file carries no provenance data the report says so and refuses to guess from pixels.

## Running it

Open `index.html`. There is no build step, no dependency and no server. Everything except the optional model call runs offline.

The model judge posts the text to `text.pollinations.ai`, a free public endpoint that needs no key. It can be switched off; the local measurements then stand alone. Nothing else leaves the browser, and there is no analytics of any kind.

## Reference set

`BASELINE` in the page carries six human-written samples (public-domain prose from Project Gutenberg, plus Wikipedia text under CC BY-SA) and six AI-written samples produced by an AI assistant during the build. The Method tab prints each sample with the metrics measured on it. n = 6 per class: enough to show direction, not enough to support an accuracy claim.

## What it cannot do

- It is a heuristic index, not a calibrated probability.
- Formal, translated or grammar-polished human writing scores high; hand-edited AI writing scores low.
- The stock-phrase list is English-only.
- Pixel watermarks such as SynthID are invisible to it.
- Stripped images (screenshots, messaging apps) cannot be judged at all.

A high score is a reason to ask a question, never a finding.

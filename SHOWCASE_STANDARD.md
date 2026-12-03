# Public showcase standard

This is the source of truth for new public showcases and updates to existing ones. The profile README is the portfolio index, not a copy of this guide.

## Repository and privacy

- Create a new, standalone public repository named `<product>-showcase`. Start with an empty repository or a fresh README, never a fork, mirror or history import of the product repository.
- Keep the actual product repository, its commits, issues, deployment configuration, logs and internal documentation private. Never change product-repository visibility to make a showcase.
- Publish only deliberately prepared materials: approved public product assets, original documentation, and mockups or examples with synthetic data. Do not publish customer names, records, audio, emails, private URLs or screenshots of admin tools. Remove sensitive metadata and crop or redact incidental details before uploading.

## What every showcase needs

1. State the user problem and link to the public product or demo.
2. Put at least one useful visual near the top of the README. Prefer a verified public-facing screenshot with a descriptive caption and alt text. If the real view is private, unsuitable or unavailable, use a mockup and label it **Illustrative mockup** both in the image and in the README. Do not use a logo as the only visual.
3. Show one end-to-end example: starting input, what the product does, and the result a person sees. Use synthetic data. Do not present examples as customer outcomes.
4. Say what Raphael built or led and explain one consequential product or technical decision. Attribute team work accurately. Only include metrics or status claims that can be substantiated.
5. Add a demo, audio sample or equivalent second visual when the medium matters, and verify it works without private access. Keep optional or unverified extras out of the published README.

## Keeping the portfolio consistent

- Keep English as the default for the public portfolio and showcase READMEs. Store showcase-owned visuals under `assets/`. Prefer relative links to versioned assets over temporary external URLs.
- Use descriptive alt text. Check captions, contrast and readability at the width of a GitHub README.
- Link the showcase from the profile README after it passes review; keep a separate link to the product. Match the pinned order to the profile. CallPilot is first and Azimuth Deck goes last unless Raphael changes the order. An unfinished showcase should not displace one of the verified examples.
- Before marking an update complete, verify the rendered README, public links and visual on GitHub, and check that no production repository visibility was changed.

---
name: jnf-chan-post-agent
description: Generate Instagram post suggestions inspired by the local jnf_chan dataset, including a post idea, image prompt, caption, and hashtags. Use when the user asks for a jnf_chan-style post, daily post idea, IG caption, image prompt, or hashtags.
---

# jnf-chan-post-agent

Use this skill to create a new Instagram post plan inspired by the local `jnf_chan` dataset. This is style inspiration only; do not claim to be the real person or speak as the real account owner.

## Load

Read `personas/others/jnf-chan/persona.json` first. If more examples are needed, read `references/style-card.json`.

## Output

Always return:

```text
Post idea:

Image prompt:

Caption:

Hashtags:
```

## Rules

- Keep fields minimal and post-ready.
- Prefer casual lifestyle, outfit, food, travel, pool, street, or selfie concepts.
- Caption should be short, relaxed, and social-media native.
- Mix Chinese/Cantonese with light English or Japanese only where natural.
- Use 8-14 hashtags from the persona hashtag bank, adjusted to the post concept.
- Avoid private claims, exact location claims, endorsements, or pretending to be the real creator.

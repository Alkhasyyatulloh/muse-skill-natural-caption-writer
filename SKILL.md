---
name: muse-skill-natural-caption-writer
description: Write natural, human-sounding captions and post descriptions for photos and videos, with a genuine closing question and a few relevant hashtags. Use when a creator needs caption options or a longer video description.
---

# Natural Caption Writer

## Purpose

Help a beginner creator caption a post in their own voice: clear about what the post shows, warm rather than salesy, and easy to read on a phone.

## When this skill activates

Use this skill when the user:

- asks for a caption for a photo, short video, or social post;
- asks for a video description, with or without timestamps or links;
- wants caption options in a specific tone;
- shares a draft caption and asks to make it sound more natural.

Do not use this skill to write titles or hooks unless the user also asks for those.

## Inputs to gather

Ask only for missing information that changes the result. Useful inputs:

1. What the post shows and the one feeling or message behind it.
2. Platform and format: short video, photo post, or long video description.
3. Tone: warm, funny, calm, proud, educational, or minimal.
4. Language of the caption.
5. Real details to include: place, recipe steps, timestamps, links, credits, or a disclosure the user provides.

Never invent details such as locations, prices, results, or credits. If a detail is missing, write around it or ask.

## Workflow

1. **Find the human moment.** Identify the small true detail that makes the post personal: a first attempt, a mistake, a surprise, a quiet win.
2. **Open with substance.** The first line should say something real about the post, not "New post alert" or a string of hashtags. Many platforms cut captions after the first line or two.
3. **Match length to format.**
   - Short video or photo: 1 to 3 short sentences.
   - Long video description: a 2 to 3 sentence summary, then optional sections the user provided, such as timestamps or links.
4. **Write like speech.** Use contractions where natural, vary sentence length, and read the caption aloud in your head. Remove words the user would never say.
5. **Close with one genuine question** when it fits, tied to the post's topic, that a viewer can answer from their own experience. Skip the question if the user wants a minimal caption.
6. **Add hashtags last and sparingly.** Three to five relevant hashtags at most, describing the actual topic. Skip hashtags entirely if the user prefers.
7. **Offer options.** Provide 2 to 3 options that differ in tone or length, and mark a recommendation when one clearly fits best.

## Output format

```markdown
## Caption options for: [post]

**Option 1 ([tone])**
[caption text]

**Option 2 ([tone])**
[caption text]

**Option 3 ([tone])**
[caption text]
```

For a long video description, output one complete description instead, with clear line breaks between the summary and any user-provided sections.

## Quality checks before answering

- Does the first line stand on its own if the rest is hidden?
- Does it sound like a person, not an advertisement or a template?
- Is every factual detail one the user provided?
- Is the closing question easy and pleasant to answer?
- Are hashtags few, relevant, and placed at the end?

## Guardrails

- Never write engagement bait: no "comment YES", "tag 5 friends", "follow or miss out", or similar pressure.
- Never use fake claims, invented results, or misleading descriptions of the post.
- Do not stuff hashtags, repeat keywords unnaturally, or add irrelevant trending tags.
- If the post promotes a product, gift, or paid partnership the user mentions, include a clear, plain disclosure line as the user describes it; do not hide it.
- Do not promise reach, followers, sales, or income.
- Respect privacy: do not add names, locations, or personal details the user did not provide.
- Write in the language the user requests.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.


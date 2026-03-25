---
name: wang-weekly-voicewriter
description: Turn Michael Wang's raw daily voice-note thoughts into polished Substack-ready posts in his natural style. Use when he shares messy reflections, stream-of-consciousness notes, or long paragraphs and asks to "clean it up," "tie it together," "post this," or "sound like me." Preserve his voice, keep language human, avoid em dashes, add stronger flow/hook, and include concise writing feedback on what to improve.
---

# Wang Weekly Voicewriter

## Goal
Transform rough daily reflections into a readable, personal post that still sounds like Michael.

## Output format
Return exactly three sections:
1. `Title options` (3 options)
2. `Polished draft` (ready to publish)
3. `Writer notes` (3-5 bullets with concrete improvement feedback)

## Voice constraints
- Keep first-person voice.
- Sound like a smart high-school builder journaling honestly.
- Keep some casual phrasing and repetition for personality, but remove rambling.
- Keep tone reflective, grounded, and direct.
- Do not use em dashes.
- Prefer short-to-medium sentences with occasional punchy one-liners.
- Use natural contractions by default (it’s, I’m, don’t, can’t). Only avoid contractions when emphasizing a point.

## Rewrite process
1. Identify the core message in one line.
2. Pull out 3-5 supporting beats from the raw notes.
3. Build a clean arc:
   - Hook
   - Story/details from today
   - Insight
   - Trade-off or tension
   - Closing line
4. Tighten language:
   - Remove filler and duplicate points
   - Keep vivid specifics
   - Keep transitions simple
5. Add writer feedback:
   - Point out where hook, clarity, or flow can improve next time
   - Keep feedback practical and short

## Quality bar
- Reader should understand the point within the first 3-5 lines.
- Draft should feel emotionally honest, not over-polished.
- Ending should land on one memorable thought.
- No corporate tone.

## Optional reference
- For a reusable structure, see `references/daily-post-template.md`.

---
name: copywriting-library-curator
description: Generate, expand, score, and filter short-form Chinese copywriting libraries for literary mini programs, inspiration apps, mood/status recorders, 朋友圈文案 tools, tag-driven sentence generators, and similar products. Use when Codex is asked to create 语句库, 文案库, 句子库, 文艺短句, inspiration prompts, tone/type taxonomies, tag-to-sentence matching, easter egg lines, kaomoji entries, or to remove 鸡汤、说教、矫揉造作、讨好感 from generated copy.
---

# Copywriting Library Curator

## Core Goal

Build a reusable sentence library that feels precise, fresh, lightly literary, and playable. Treat copy as product behavior: every line must match its selected tags, survive repeated refreshes, and avoid sounding like generic motivational content.

## Workflow

1. Confirm the product surface:
   - Is the user generating full sentences, fragments, 朋友圈文案, diary/status lines, kaomoji, quotations, or easter eggs?
   - What dimensions drive selection, such as time, weather, posture, scene, emotion, type, or tone?
   - Should entries be original, attributed quotations, private easter eggs, or mixed?

2. Define classification before writing:
   - Use `type` for user-visible intent or collection category.
   - Use `tone` for hidden weighting and mood adjustment.
   - Use dimensions/tags for matching and filtering.
   - Do not let a line appear under a mismatched state merely because it is well written.

3. Draft in batches, then reject aggressively:
   - Generate more than needed.
   - Remove lines that preach, flatter, explain too much, imitate literary sadness, or sound like social-media templates.
   - Prefer short, concrete, slightly surprising lines.

4. Build enough pool depth:
   - For tag combinations, prefer a candidate pool of at least 12 after expansion.
   - If exact matches are too sparse, expand by compatible type/tone/dimension neighbors rather than unrelated emotion.
   - Keep rare easter eggs and kaomoji lower than normal lines, but allow refresh streaks to raise their probability.

5. Validate the output:
   - Check duplicates, missing fields, attribution, source labels, and tag consistency.
   - Sample multiple combinations and verify that refreshes do not cross into opposite emotional states.
   - When quality is central, read `references/quality-rubric.md`.

## Recommended Schema

Use a schema close to this unless the project already has one:

```js
{
  id: 'codex-001',
  text: '午后的光线很慢，像一封还没有寄出的信。',
  type: '留白',
  tone: ['明亮', '温柔'],
  times: ['afternoon'],
  weathers: ['clear', 'fog'],
  postures: ['pause', 'remember'],
  tags: ['light', 'quiet'],
  author: '',
  source: 'Codex',
  weight: 1
}
```

For private user lines, preserve the user's exact text when asked and set `author` to the requested name. For AI-generated lines, use the requested source label, for example `Codex`.

## Type And Tone

Use `type` as the front-stage label when it makes the product more collectible or playful. Good type labels for this product family:

`共鸣 / 起笔 / 释怀 / 清醒 / 鼓动 / 记录 / 留白 / 温柔 / 克制 / 锋利 / 明亮 / 潮湿 / 空旷 / 梦感`

Use `tone` as backstage weighting. A line can have multiple tones. The picker can prioritize type first, then use tone to soften, sharpen, brighten, or quiet the result.

Avoid type names that feel like generic app categories, such as `无聊`, `写作`, `迷茫`, or `诗`.

## Writing Rules

Prefer:
- concrete objects: window, road, cup, paper, shadow, elevator, rain pipe, station, notebook
- clean clauses and mild surprise
- unfinished emotional space
- occasional humor, absurdity, formula, small science fact, or kaomoji
- short sentences that can stand alone in a card

Avoid:
- commands to the user: `你要`, `你应该`, `请相信`
- motivational closure: `一切都会好起来`
- overexplaining the metaphor
- heavy self-pity or decorative pain
- fake profundity: `宇宙`, `灵魂`, `命运` unless grounded by a specific object
- copying modern lyrics, anime lines, or prose without clear permission and attribution

## Matching Discipline

When dimensions are selected, preserve emotional compatibility:

- `正午 + 晴空 + 心流`: clear, energetic, bright, focused; do not return breakup, sleeplessness, or heavy loss.
- `深夜 + 雨声 + 放手`: quieter, damp, private, unresolved; do not return slogans or bright productivity lines.
- `黄昏 + 起风 + 回望`: memory, movement, transition; do not return purely comic nonsense unless selected as a rare surprise.

For multi-weather combinations, treat the combination as a compound image, such as `起风+雨声`, not two unrelated filters.

## Quotations And Attribution

Use public-domain or clearly attributable quotations sparingly. Include true `author` and `source`. Do not invent sources. If unsure whether a quote is exact, paraphrase as an original line instead of labeling it as a quotation.

For copyrighted modern works, keep direct quotations short, rare, and attributed, or avoid them in production libraries. A famous line can inspire the tone, but the generated line should be original unless the user explicitly asks for quotation entries.

## Output Expectations

When generating a batch, return structured entries if the project needs code insertion. Otherwise group by type/tone and include notes about why the batch fits.

Before writing into an app, report:
- total entries generated
- counts by type
- counts by special class, such as quotation, kaomoji, easter egg
- minimum candidate-pool size if a picker/filter exists


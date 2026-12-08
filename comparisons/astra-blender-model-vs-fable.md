# Blender Model vs Fable 5.2

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/astra-blender-model-vs-fable

A 3D model built and animated by driving Blender, compared with Fable 5.2 on the same task using far fewer tokens.

| | |
|---|---|
| Models | [GPT-6.2 Astra](../README.md) vs [Claude Fable 5.2](https://github.com/evalcases/awesome-claude-fable-5-2-cases) |
| Category | [Comparisons](https://www.evalcases.com/categories/comparison), [3D objects](https://www.evalcases.com/categories/object-3d) |
| Tags | Blender |
| Author | [@AmirMushich](https://x.com/AmirMushich) |
| Original post | 139k views · 809 likes · 45 reposts · 55 replies (as of 2026-12-07) |

## Side-by-side output

[![Blender Model vs Fable 5.2 — play on EvalCases](https://files.evalcases.com/cases/astra-blender-model-vs-fable/video-1-poster-a9e7cdc1c42b.jpg)](https://www.evalcases.com/cases/astra-blender-model-vs-fable)

▶ [Watch on EvalCases](https://www.evalcases.com/cases/astra-blender-model-vs-fable) · [Video file](https://files.evalcases.com/cases/astra-blender-model-vs-fable/video-1-fec11133475c.mp4)

## What the author said

> GPT-6.2 Astra vs Claude Fable 5.2
> 
> I asked both models to create and animate the same 3D model using my Blender on my RTX 4070 laptop
> 
> → Modelling: 
> Fable's model looks way worse, though the movement logic looks a bit better. 
> → Render: 
> I like Fable's output a bit more (not much though)
> 
> Tokens
> → Astra: 3.5M tokens, 26K output
> → Fable: 21.2M tokens, 236K output
> 
> API cost (approx):
> → Astra: ~3.12$
> → Fable: ~19$
> 
> / 98% of Fable's tokens are cached context (re-read on every step)
> / 236K output went into code - every PCB, actuator etc. is procedural (+ additional checks)
> It spent way more tokens on the result I'd refuse even on the first still frame (as this hand looks awful)
> 
> Full picture: 
> Astra is faster and it's just cheaper by its logic (sent me its draft before building the whole system)
> 
> Important:
> I ran a 2nd iteration on Astra, and its 2 sessions cost me 31,3M tokens total. So, the gap between their iterations isn't that huge anymore. 
> 
> Funny thing - 2nd iteration in Astra made the render quality better and the animation - a complete trash..

---
[Original post](https://x.com/AmirMushich/status/2122815524124152216) by @AmirMushich · added to EvalCases on 2026-11-17 · [View on evalcases.com](https://www.evalcases.com/cases/astra-blender-model-vs-fable)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-gpt-6-2-astra-cases/issues/new)._

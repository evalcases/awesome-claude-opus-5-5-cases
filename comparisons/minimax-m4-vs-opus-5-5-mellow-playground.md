# Mellow Character Playground: MiniMax M4 vs Claude Opus 5.5

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/minimax-m4-vs-opus-5-5-mellow-playground

Both models received the same Three.js prompt at their highest reasoning effort. MiniMax M4 (MAX) is on top and Claude Opus 5.5 (MAX) is on the bottom.

| | |
|---|---|
| Models | [MiniMax M4](https://github.com/evalcases/awesome-minimax-m4-cases) vs [Claude Opus 5.5](../README.md) |
| Category | [Comparisons](https://www.evalcases.com/categories/comparison), [3D objects](https://www.evalcases.com/categories/object-3d) |
| Tags | Three.js |
| Author | [@marcthecreatorr](https://x.com/marcthecreatorr) |
| Original post | 17k views · 237 likes · 13 reposts · 49 bookmarks · 27 replies (as of 2026-12-11) |

## Prompt

```text
create a polished interactive 3D character playground in Three js, delivered as one working index.html file. the character is called Mellow.

the reference image is cropped at the shoulders, but Mellow is a FULL-BODY character, like Finn from Adventure Time: a complete little person standing on their own two feet, not a floating head and not a big head with stub limbs. recreate the head's charming proportions: a big pale yellow rounded-box head with two round bear ears on top (like Finn's hat), a recessed peach-colored face panel with stepped "pixel" corners, simple black oval eyes and a small expressive mouth. below the head, build the whole body with procedural geometry and code:
- torso: a light-blue short-sleeve shirt, about two-thirds the width of the head, sitting directly under the head (no visible neck).
- a green backpack on the back, with straps that go over the shoulders and run down the front of the shirt.
- two arms: short puffy sleeves, peach forearms and rounded mitten hands. the arms hang at hip height and bend at the elbow.
- darker blue shorts, two peach legs, white crew socks and dark shoes.
- proportions: the head is roughly half of the total height. the torso, arms, legs and shoes must all be clearly visible from the default camera, with the character standing on its feet.
invent any details hidden in the reference, present it on a clean white studio background with soft contact shadows.

the character should feel beautifully designed, expressive and fun to touch. prioritize its shape, materials, personality and satisfying interaction. choose the exact composition and interface design yourself.

add two body modes:
Box / Bubble

Box gives the character a rounded box-shaped HEAD inspired by the reference, with soft corners and a recessed face panel, on top of the soft-toy body described above (shirt, backpack, arms, shorts, legs, shoes).
Bubble reimagines the same full-body character as a soft, translucent jelly creature. the head, torso, arms and legs all turn to jelly, preserving its recognizable face, colors and full-body silhouette.

animate the transition between both forms. keep the eyes and mouth attached to the head, and keep the arms, legs and backpack attached to the body, as it changes shape.

let the user interact directly with the character:
- grab and drag any part of it (head, torso, arms or legs), then release it to bounce and settle.
- the whole body is one soft character: head and torso squish, stretch and wobble together, not just the head.
- pull its cheeks, stretch its face and squash its whole body from head to feet.
- when it is lifted, its arms and legs should dangle and flail.
- make deformation follow the exact point being held, with visible resistance and natural spring-back.
- let the eyes follow the pointer, blink naturally and react to being touched.
- make the mouth and expression respond to stretching, squeezing and sudden movement.

add emotion controls:
Happy / Sad / Angry / Surprised / Sleepy

each emotion should change the eyes, mouth and full-body language together: head tilt, shoulders, and arm and leg poses (for example waving when happy, slumped with drooping arms when sad, fists forward when angry, arms thrown up when surprised, limp arms and a nodding head when sleepy). give each one a distinct, readable personality and smooth transitions.

add a compact interaction toolbar:
Grab / Squash / Stretch / Poke / Bounce / Reset

each tool should visibly affect the character. poking should create a local dent and a facial reaction, anywhere on the body (poking the belly should tickle). bouncing should launch it slightly above the surface before it lands on its feet, squashes and recovers. reset restores its original shape, pose, position and expression.

include a few coordinated color options (hat, face, shirt, shorts and backpack change together as a matching outfit) and a softness slider. changing softness should visibly change how much the character deforms and how quickly it settles.

use beautiful lighting, rounded geometry, subtle surface detail and convincing materials (soft fabric for the shirt and shorts, a toy finish on the head, rubbery shoes). the box form should feel like a carefully crafted toy; the bubble form should have believable thickness, light transmission and glossy reflections.

keep the interface minimal and neatly arranged around the character. by default, frame the full character from the tips of the ears down to the shoes. support orbiting and zooming, with a reset-view button. distinguish camera dragging from grabbing the character so both interactions work reliably.

make the experience responsive on desktop and mobile, with touch support and smooth animation. generate the character in code rather than displaying the reference as a flat image. all controls must work.

final check before delivering: the default view must show the whole character from ears to shoes, with a big head and a clearly visible torso, arms, legs and feet. If it looks like a head with stubs attached, it is wrong. fix it before finishing.
```

## Side-by-side output

[![Mellow Character Playground: MiniMax M4 vs Claude Opus 5.5 — watch on EvalCases](../assets/minimax-m4-vs-opus-5-5-mellow-playground.jpg)](https://www.evalcases.com/cases/minimax-m4-vs-opus-5-5-mellow-playground)

▶ [Watch the video on EvalCases](https://www.evalcases.com/cases/minimax-m4-vs-opus-5-5-mellow-playground)

## What the author said

> minimax cooked with m4, it’s clearly a big jump from their previous model and looks great at 3D and frontend design.
> 
> Opus 5.5 is still a pretty tough model but which one do you prefer here?

---
[Original post](https://x.com/marcthecreatorr/status/2128541614973043103) by @marcthecreatorr · added to EvalCases on 2026-12-03 · [View on evalcases.com](https://www.evalcases.com/cases/minimax-m4-vs-opus-5-5-mellow-playground)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-claude-opus-5-5-cases/issues/new)._

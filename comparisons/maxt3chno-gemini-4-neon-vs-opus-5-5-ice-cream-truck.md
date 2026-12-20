# Gemini 4 Neon vs Opus 5.5 Post-Apocalyptic Ice Cream Truck

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/maxt3chno-gemini-4-neon-vs-opus-5-5-ice-cream-truck

maxt3chno ran the same 3D post-apocalyptic prompt through Blender CLI on Gemini 4 Neon x-high and Opus 5.5 x-high, showing both ice-cream-truck results in one labeled video, and asked how Opus can look worse for twice the time and cost.

| | |
|---|---|
| Models | [Gemini 4 Neon](https://github.com/evalcases/awesome-gemini-4-neon-cases) vs [Claude Opus 5.5](../README.md) |
| Category | [Comparisons](https://www.evalcases.com/categories/comparison), [3D objects](https://www.evalcases.com/categories/object-3d) |
| Tags | Blender |
| Author | [@maxt3chno](https://x.com/maxt3chno) |
| Original post | 6k views · 80 likes · 6 reposts · 30 bookmarks · 9 replies (as of 2026-12-20) |

## Prompt

```text
Build the post-apocalyptic armoured ice-cream truck scene from the attached reference image in Blender. Match the image's shapes, colours and mood. Where the image shows nothing (far side, rear, roof top, underside), continue the same design.

HOW TO WORK
- There is no MCP connection. Drive Blender directly: find the locally installed Blender executable, check its version and Python API, then write Python (bpy) scripts and run them with it from the command line.
- Keep everything in one .blend file in the working folder. Each stage is its own script that opens the file, does its work and saves. Keep the scripts next to the file so a stage can be rerun.
- Set the render engine to Eevee in the very first script and judge everything in Eevee. Cycles is allowed only for one-time bakes (curvature/AO masks, decal artwork and the final texture maps), never for rendering.
- No external assets: no downloaded textures, HDRIs, models, fonts or asset libraries. Everything is modelled, procedural or baked inside Blender, including the sky. Pack the baked images into the .blend.
- No real brand names, badges or logos. The only lettering is the generic "Ice Cream" sign and the menu board described below.
- It must run smoothly in the Eevee Rendered viewport on a mid-range GPU: no volumetrics, ray tracing and screen-space reflections off, one shadow-casting sun, about 600k triangles in total, the four wheels instanced, and baked image textures in the final materials.
- The finished file has no camera and untouched render settings. I will open it and record the viewport myself.

TRUCK: FORM
A boxy step-van ice-cream truck on a lifted off-road chassis, at real scale: about 6.2 m long, 2.3 m wide, 2.9 m to the roof, with a 3.6 m wheelbase and 0.5 m of ground clearance.
- Body: a tall, slab-sided box with slightly rounded edges and a short, sloping hood in front of an upright cab.
- Windshield: two flat panes, each covered by a rusty riveted steel frame filled with heavy wire mesh. The cab side windows have the same mesh. A large armoured rectangular mirror hangs on each door.
- Front: two big round headlights inside cage guards, lit warm. Between them is a grille of horizontal bars behind two upright bull-bar posts.
- Ram plow: a wide riveted steel plate below the grille, angled forward, with a row of long blade-like teeth along its lower edge.
- Spikes: rows of cone spikes along the hood edges, the roof edges and the top of the cab.
- Armour: bolted plates over the fenders, the sills and the lower doors, with visible rivets, weld seams and step plates.
- Wheels: four oversized mud tyres about 1.15 m across with chunky tread blocks, on rusted spoked rims with a long cone spike on each hub.
- Serving side (the right side): a large serving hatch in the rear half with a counter shelf, under a propped-open, tattered pink-and-white striped awning. Inside are a warm lamp, a stack of waffle cones and metal tubs. A framed chalkboard hangs between the hatch and the cab door.
- Rear corner: a strapped-on fuel can and heavy hanging chains.
- Far side and rear: no hatch on the far side, more armour plates and a spare wheel. The rear has an armoured door, a roof ladder and caged tail lights.
- Roof, inside a tubular rack:
  - a giant ice-cream cone sign lying at an angle, about 2.4 m long, with a waffle cone embossed in a diamond grid and a pink-and-white soft-serve swirl ending in a curled tip;
  - three round caged spotlights along the front edge, lit warm;
  - a six-barrel rotary gun prop on a pintle mount with an ammo box, at the front corner;
  - two upright exhaust stacks behind the cab;
  - a cluster of three horizontal tubes, a canvas bedroll and a metal jerry can toward the rear;
  - a tall mast at the rear with a tattered magenta flag.
- Model clean, bevelled edges, panel gaps, rivets and seams. They drive the wear masks and catch the light in close-ups.

TRUCK: PAINT AND DECALS
- Base paint is white enamel with hot-pink trim: a pink hood top, a pink band along the bottom of the body, and a pink-and-white striped band along the roof edge.
- Painted "melting" drips: pink drips run down from the roof line and hood onto the white, and turquoise and cream drips run down under the side sign.
- Side sign, about 2.4 m wide, low on the body between the wheels: "Ice Cream" in bold, slanted, retro script lettering in deep pink-red, with a swoosh underline, on a cream-yellow cloud-shaped badge with a turquoise outline.
- Mascot, about 1.1 m tall, on the cab door: a smiling ice-cream scoop on a waffle cone, wearing sunglasses and giving a thumbs-up, inside a pink circle.
- Emblem: a skull-faced ice-cream scoop on a waffle cone with drips. It is stencilled in pale pink on the plow plate and printed in white on the magenta flag.
- Chalkboard, hand-written chalk in white, with the last line in pink: "ICE CREAM!" with a small heart, then "CONES", "SUNDAES", "SHAKES" and "SURVIVAL SPECIAL!", each with a star in front.
- The far side gets its own variation of the sign, not a mirror copy.
- Lettering uses Blender's built-in font or hand-built curves, reshaped to fit the style. Draw the lettering, mascot and emblem as flat artwork in Blender and bake them to decal images there.
- Every motif is a real decal. Each has its own local projection (its own Empty or its own UV map) and is sized and placed to sit completely on its panel. Clamp each one to its projector bounds so it never tiles, stretches or bleeds through to the other side.
- Composite all decals into the paint colour layer first, then apply wear to paint and decals together. Chips, rust and dirt cross the motifs naturally, but each one stays whole and readable, with at least 70% of its area intact and all lettering legible. Never break a motif up with a noise threshold.

TRUCK: WEAR (the top priority)
Dense, layered and physically motivated, never one flat noise. Layers from the bottom up:
1. Bare steel.
2. Rust with dark, orange and pale variation, and pitting in the normal map.
3. Primer.
4. Chipped, sun-faded enamel and decals, with a visible paint-thickness edge at every chip.
5. Rust streaks running down from rivets, seams, spikes and rack feet.
6. Soot around the exhaust stacks and the gun barrels, and oil stains under the hatches and hubs.
7. Pale desert dust on upward-facing surfaces and in the crevices.
8. Dried mud and dust thrown up over the arches, sills, plow and lower body.

- Drive the chips and rust with baked curvature and AO plus multi-scale noise. Concentrate them on edges, rivets, seams and lower panels.
- Roughness and normal must vary with every layer.
- The armour plates, plow, spikes and mesh are almost entirely rusted raw steel, with scratches and bright worn edges.
- The cone sign is chipped, glossy painted fibreglass with small sprinkles, grime in the swirl grooves and rust stains.
- Tyres are cracked and caked with dried mud. The awning, flag and bedroll are weathered cloth with a visible weave, stains and torn edges.
- Window mesh is real geometry where the budget allows, otherwise a hard-edged alpha cutout.
- Headlights, spotlights and the hatch lamp are emissive. Add a few small warm point lights for their spill, with shadows off.
- Bake the result to image maps (base colour, roughness, metallic, normal, emission): two 4K sets for the body, one 4K set for armour and chassis, and 2K for everything else. Add a small tiling detail layer (fine rust grain and micro-chips) so extreme close-ups stay crisp. The final Eevee materials use only these maps.

SCENE
- Ground: a desert wasteland about 80 m in radius. A cracked two-lane asphalt road with a worn double yellow centre line crosses it, and the truck stands at its broken edge, half on the dusty shoulder. Add gentle dunes, scattered rocks and sparse dry scrub with geometry nodes, denser near the truck.
- Sky: a procedural sunset baked once to a world image. A burning orange glow sits low on one side, and heavy purple-grey clouds, lit orange from below near the sun, cover the rest.
- Light: a low, deep-orange sun behind and to the side of the truck as a rim light, as in the image, with a cool purple ambient fill from the world.
- Haze, faked without volumes: one shared node group in every material fades the surface to the haze colour by camera distance, starting near 15 m and almost complete by 70 m. The haze colour shifts from orange toward the sun to dusty purple away from it, so the ground dissolves into the sky with no visible edge.
- Background: a ruined highway overpass on thick pillars on the sun side, 45 to 60 m away, and a few low ruin silhouettes on the other side, all low-poly and half lost in the haze.
- Reflections: one Sphere light probe at the truck.
- The truck must hold up from every angle and at close range. Leave no unfinished far side, rear, roof or underside.

LOOP
- The truck stands still with the engine idling.
- A seamless 240-frame loop at 24 fps, where frame 241 would equal frame 1. Use only periodic motion: whole numbers of sine cycles, or noise sampled along a closed circle in 4D.
- Black smoke rises from the two exhaust stacks, and low dust drifts across the ground. Build both from soft, rounded puffs whose opacity falls off toward their edges by viewing angle, so they look right from any side. Use Blended mode, with shadows off.
- The flag waves from the mast. The awning's torn edge flutters, the chains swing slightly and the scrub sways. Pin all attachment points, and let the amplitude grow toward the free ends. Do this in geometry nodes.
- The Rendered viewport must stay stable during playback, because it cannot accumulate samples while things move. Use no jittered or soft-sampled shadows and no Dithered transparency on anything large. Set shadow resolution high enough that the moving shadows don't crawl. Reflections come from the probe only.

WORKFLOW
- Work in stages: truck model, UVs and mask bake, paint with decals and wear, final bake, scene, loop.
- After each stage, make one small Eevee preview image (about 960x540) from a low three-quarter front view like the reference, look at it, compare it with the reference and fix what is off. Use a temporary camera for these previews and delete it before the end. Do no other testing or reporting.
- At the end, save the file so it opens with the 3D viewport in Rendered shading, looking at the truck from that same view. Then launch Blender with its interface, wait for the viewport to finish loading, and save one screenshot of that Rendered viewport next to the .blend file.
- Tell me the path to the .blend file and the screenshot.
```

## Side-by-side output

[![Gemini 4 Neon vs Opus 5.5 Post-Apocalyptic Ice Cream Truck — watch on EvalCases](https://files.evalcases.com/cases/maxt3chno-gemini-4-neon-vs-opus-5-5-ice-cream-truck/x-image-0859b370334a.jpg)](https://www.evalcases.com/cases/maxt3chno-gemini-4-neon-vs-opus-5-5-ice-cream-truck)

▶ [Watch the video on EvalCases](https://www.evalcases.com/cases/maxt3chno-gemini-4-neon-vs-opus-5-5-ice-cream-truck)

## What the author said

> How many more nerfs can Opus 5.5 take??
> 
> it already drains more, quality dropped, but making it THIS slow...
> 
> HOW does it even look worse for 2x the time and cost?

---
[Original post](https://x.com/maxt3chno/status/2129581565843824872) by @maxt3chno · added to EvalCases on 2026-12-06 · [View on evalcases.com](https://www.evalcases.com/cases/maxt3chno-gemini-4-neon-vs-opus-5-5-ice-cream-truck)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-claude-opus-5-5-cases/issues/new)._

# MiniMax M4 vs Opus 5.5 vs Gemini 4 Neon vs GPT-6.2 Astra: Light Park

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/rezait00-minimax-m4-vs-opus-5-5-light-park

RezAIT00 用同一份 light park 提示词，对比 MiniMax M4、Claude Opus 5.5、Gemini 4 Neon 和 GPT-6.2 Astra 做的夜间体素灯光乐园。

| | |
|---|---|
| Models | [MiniMax M4](https://github.com/evalcases/awesome-minimax-m4-cases) vs [Claude Opus 5.5](../README.md) vs [Gemini 4 Neon](https://github.com/evalcases/awesome-gemini-4-neon-cases) vs [GPT-6.2 Astra](https://github.com/evalcases/awesome-gpt-6-2-astra-cases) |
| Category | [Animation & video](https://www.evalcases.com/categories/animation-music), [Comparisons](https://www.evalcases.com/categories/comparison) |
| Tags | Three.js, Voxel |
| Author | [@RezAIT00](https://x.com/RezAIT00) |
| Original post | 13k views · 112 likes · 9 reposts · 23 bookmarks · 18 replies (as of 2026-12-08) |

## Prompt

```text
Build a single self-contained three.js HTML page that renders a 14-second animation (1280x720, 30fps, deterministic: expose window.renderAt(t) so every frame can be captured).

Scene: a floating voxel diorama island at night - a light park, a whole garden given over to light installations in every colour. It opens dark under a full moon, and in the first two seconds the park switches on: a wave of light races out from the light tower at the centre, and every installation flickers on as the wave passes it. Even before the switch-on, the water, the moonlit crowds and the fireflies are already moving on frame 1.

Island:
- a floating slab of parkland: lawns, winding paths, hedges and trees on top; layered soil and rock on the underside with glowing crystal veins, tapering into jagged rock spikes, and vines strung with fairy lights hanging over the rim
- a lake in the middle with a still, mirror-like surface that reflects every light, a stream with a little footbridge feeding it, and a waterfall pouring off the rim, lit from inside so the falling water cycles through colours, with glowing mist below
- 3-4 small floating islets drifting around the island, each with one tiny light of its own: a glowing lantern tree, a lighthouse with a turning beam, a bench under a lamp post, a swing hung with neon

Light installations (the hero; each one must cast real coloured light onto the ground, trees, water and people around it, not just glow):
- the light tower at the centre: a tall lattice spire crowned with a crystal that sweeps searchlight and laser beams through the haze over the park
- the tunnel of light: a long avenue of arches strung with thousands of bulbs, with colour chases rippling along it while visitors walk through
- the field of light: thousands of small glowing orbs on thin stems across a hillside, shifting colour in slow waves like wind through grass
- the dancing fountains: jets on the lake leaping in sequence, lit from below in changing colours, their spray catching the light
- giant lantern sculptures: a whale made of glowing panels drifting over the lake, a school of lantern koi, huge glowing flowers that open and close, and jellyfish lanterns floating among the trees
- a Ferris wheel with chasing LED patterns on its spokes, and a carousel ringed with warm bulbs, both turning
- a canopy walk through the treetops hung with paper lanterns, and trees wrapped from trunk to tip in fairy lights
- a small light train with lit windows looping through the park on its own track
- paper sky lanterns rising off the lake and drifting up past the camera, and fireflies in the reeds
- a fireworks finale over the island in the last three seconds, with the bursts reflected in the lake and lighting up their own smoke

Life (hundreds of tiny voxel people, ~3 voxels tall):
- crowds strolling the paths and through the tunnel, families with glowing balloons, kids waving glow sticks, couples on the footbridge, people silhouetted against the installations, a crowd on the lakeshore watching the fountains, rowboats with lanterns on the lake, a row of food stalls under string lights with steam rising
- swans on the lake, an owl in a tree, moths circling the lamp posts

Camera and look:
- wide view of the whole island, slow orbit (~30 degrees) with a gentle push-in toward the light tower and the lake
- night: deep blue-violet sky with stars and a full moon, cool moonlight on everything the installations don't reach, light haze in the air so the beams and lamps show volume, rounded voxels, soft shadows, ambient occlusion, ACES tone mapping, strong but controlled bloom (no blown-out white blobs), reflections in the lake

---

## Delivery

Work ONLY inside `{{FOLDER}}` (create it if missing); apart from tool installs and caches, touch nothing outside it. If you need a local HTTP server, use a random high port (4xxxx).

1. `light-park.html`: the single self-contained file. The only external dependency allowed is three.js (core plus `examples/jsm` addons) from an exact pinned version on jsdelivr or unpkg via an import map. No downloaded models, image textures, HDRIs or fonts: everything is generated in code. Opened normally it plays the animation live. `window.renderAt(t)` (t in seconds) poses everything for time t and renders exactly one frame, with no dependence on wall-clock time, so re-rendering a frame gives the identical image.
2. `light-park.mp4`: rendered from that same file. 1280x720, 30 fps, exactly 14.0 s (420 frames), H.264 High, yuv420p, CRF 18 or lower, `-movflags +faststart`, no audio, no text or UI in frame.
 - Capture deterministically frame by frame through `renderAt` with a locally installed `playwright-core` or `puppeteer-core` driving the machine's Chrome or Edge, and pipe the frames into ffmpeg. Never screen-record in real time.
 - Make sure WebGL runs on the real GPU (`WEBGL_debug_renderer_info` must not report SwiftShader), e.g. `--use-angle=d3d11 --enable-gpu --ignore-gpu-blocklist` on Windows, or run headed.
 - Render supersampled (e.g. 2x) and downscale for crisp edges. Verify with ffprobe.
3. `stills/`: 3-4 PNG frames from the video.
4. `NOTES.md`: what you built, key techniques, the exact render command, how long it took.

Quality bar: look at your renders (open the PNGs with your image-reading tool) again and again while you build and critique them harshly. Does it read instantly as a light park at night, with the installations actually lighting the scene (coloured pools of light on the grass, the water, the trees and the crowds) rather than glowing dots on a black island? Is the switch-on wave clearly visible in the first two seconds? Are the beams, fountains, Ferris wheel, carousel, train, sky lanterns and fireworks visibly moving? Any muddy darkness, blown-out bloom, flat lighting, z-fighting, holes, aliasing, floating objects or dead, static areas? Fix and re-render. Before calling it done, extract and review frames from the finished MP4 (start, every ~2 s, end).

Final reply: absolute paths to `light-park.html` and `light-park.mp4`, the ffprobe stats (resolution, fps, frame count, duration, file size), and a 3-5 line summary.
```

## Side-by-side output

[![MiniMax M4 vs Opus 5.5 vs Gemini 4 Neon vs GPT-6.2 Astra: Light Park — play on EvalCases](https://files.evalcases.com/cases/rezait00-minimax-m4-vs-opus-5-5-light-park/x-image-d820ece296c1.jpg)](https://www.evalcases.com/cases/rezait00-minimax-m4-vs-opus-5-5-light-park)

▶ [Watch on EvalCases](https://www.evalcases.com/cases/rezait00-minimax-m4-vs-opus-5-5-light-park) · [Video file](https://files.evalcases.com/cases/rezait00-minimax-m4-vs-opus-5-5-light-park/x-video-33514395964a.mp4)

## What the author said

> Minimax actually performed really well, opus is the most detailed, neon has a nice balance between time and details, and astra was just insanely fast.

---
[Original post](https://x.com/RezAIT00/status/2128520591854428449) by @RezAIT00 · added to EvalCases on 2026-12-08 · [View on evalcases.com](https://www.evalcases.com/cases/rezait00-minimax-m4-vs-opus-5-5-light-park)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-claude-opus-5-5-cases/issues/new)._

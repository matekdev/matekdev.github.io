---
title: 'VKDriven #13 - FXAA'
description: 'Fast approximate anti-aliasing'
date: '2026-12-28'
hidden: false
---

Let's go ahead and implement FXAA which is a fast form of anti-aliasing. Anti-aliasing basically just smooths out edges by blending the edge pixels. FXAA is just a post-processing effect which we've already previously implemented when doing [tonemapping](https://matek.dev/blog/vkdriven-5/).

1. We'll add in a new FXAA renderpass towards the end, again, we draw a massive triangle over the screen and then begin to work on the frame's pixel data
2. Run [Timothy Lottes's FXAA](https://developer.download.nvidia.com/assets/gamedev/files/sdk/11/FXAA_WhitePaper.pdf) 3.11 (quality version) algorithm in the shader
3. Done!

<ImgCompare before="fxaa-off.webp" after="fxaa-on.webp" beforeLabel="FXAA off" afterLabel="FXAA on" caption="Drag to compare FXAA off and on" alt="Looking down the Sponza atrium with banners on both sides and sunlight on the floor" />

It's pretty subtle at full size, so here's the flower pot on the left zoomed in 6x.

<ImgCompare before="fxaa-off-zoom.webp" after="fxaa-on-zoom.webp" beforeLabel="FXAA off" afterLabel="FXAA on" caption="Zoomed in 6x: the jagged edges on the pot, leaves and shadow get smoothed out" alt="Close-up of a flower pot in Sponza with individual pixels visible" />

# The Algorithm

It always feels weird to implement functionality developed at NVIDIA since I previously worked there... but I guess it's not too shocking since NVIDIA did invent the GPU.

Here's the general idea of how the algorithm works

1. Check the contrast between the pixel and its neighbours, skip it if it's low (i.e minimal brightness difference)
2. Check whether the edge runs horizontally or vertically
3. Walk along the edge both ways to find where the staircase step ends
    - Staircase: On screen, a diagonal edge turns into a staircase, a flat run of pixels, then a one-pixel step, then another flat run
4. Blend the pixel with its neighbours across the edge, more strongly near the end of the step
5. Soften tiny details that are too small to have an edge to follow

# Pros

- Fast (only a single full-screen pass)
- Little to no memory

# Cons

- Blurs fine texture detail
- Shimmering (tiny details like wires pop in and out since it sometimes might get blurred, other times skipped)
    - FXAA doesn't cause this but it doesn't fix it either

<YoutubeMusic src="Lc-26SnSmok" />
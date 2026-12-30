---
title: 'VKDriven #14 - MSAA'
description: 'Multisample anti-aliasing'
date: '2026-12-30'
hidden: false
---

Another anti-aliasing technique to cover... in this case we'll be talking about Multisample anti-aliasing (MSAA).

<Img src="no-msaa.webp" caption="One sample per pixel: a pixel is either fully covered or not covered at all" alt="A triangle over a pixel grid with one sample in the center of each pixel, next to the result: every pixel whose sample is inside the triangle is fully filled, leaving jagged edges" />

See the image above, this is by default how a renderer behaves with no anti-aliasing. If the pixel's sample is inside the triangle, then we colour the entire pixel on the screen.

<Img src="msaa-2x.webp" caption="Two samples per pixel (2x MSAA): pixels with only one sample covered end up half shaded" alt="The same triangle with two samples per pixel, next to the result: pixels with both samples covered are fully filled, and edge pixels with one sample covered are half shaded" />

Now, if we set the sampling to 2x you'll notice that for each pixel we have two samples.

- If 0% of the samples are in a triangle we don't draw the pixel
- If 50% of the samples are in a triangle we show a slightly filled in pixel
- If 100% of the samples are in a triangle we show a fully drawn pixel

The trick is that only the coverage and depth are tested per sample. The pixel shader still runs once per pixel for each triangle, and its colour gets written to every sample that triangle covers. That's why 8x MSAA doesn't cost 8x the shading, and it's also why it only smooths the edges of triangles. Inside a triangle, every sample gets the same colour, so there's nothing to blend.

At the end, each pixel's samples get averaged into one colour, which is called the resolve.

That's basically it, you have the typical options of having either 1x (off), 2x, 4x, or 8x samples per pixel.

# Alpha to Coverage

One thing that needs changing is our alpha test. Previously, our alpha test would test the opacity of the pixel and discard it if it was below a certain threshold. With MSAA, those discards leave hard, jaggy edges, since the whole pixel is either kept or thrown out. We need to turn on `alphaToCoverage`, which uses the alpha to decide how many samples to keep.

# HDR Weighted Resolve

Since we have HDR implemented we have an extra case to cover. With HDR, it could be the case that we have a REALLY bright sample, which means it could win the whole average, leaving the pixel fully bright and jaggy. Therefore, we need to tone down each sample (so bright ones can't dominate), average them, then undo the toning down, so we don't lose the original purpose of HDR.

# FXAA vs. MSAA (8x)

<ImgCompare before="fxaa.webp" after="msaa-8x.webp" beforeLabel="FXAA" afterLabel="MSAA 8x" caption="Drag to compare FXAA and MSAA (8x)" alt="A flower pot in Sponza next to a stone pillar and hanging banners, with sunlight across the floor" />

Again, it's pretty subtle at full size, so here's the flower pot zoomed in 6x.

<ImgCompare before="fxaa-zoom.webp" after="msaa-8x-zoom.webp" beforeLabel="FXAA" afterLabel="MSAA 8x" caption="Zoomed in 6x: FXAA softens the leaves and the pot, while MSAA keeps them sharper" alt="Close-up of a flower pot in Sponza with individual pixels visible" />

# Pros

- Sampling happens in the scene pass
- Simple (in a forward renderer)
- Sharp (no blurring, no ghosting)

# Cons

- Memory cost (increases as you increase samples)
- Awful to use in deferred rendering (Each g-buffer attachment requires a sample increase count)
- Only smooths triangle edges, not shimmer inside them

<YoutubeMusic src="uxPN-apN9X4" />
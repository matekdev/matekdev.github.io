---
title: 'VKDriven #12 - SSAO'
description: 'Implementing screen space ambient occlusion'
date: '2026-12-28'
hidden: false
---

Today we'll be talking about screen space ambient occlusion (SSAO). Basically, SSAO darkens spots that ambient light would have a hard time reaching, like corners, crevices, and the places where objects touch. The "screen space" means that this effect only uses what is visible on our screen.

<ImgCompare before="ssao-off.webp" after="ssao-on.webp" beforeLabel="SSAO off" afterLabel="SSAO on" caption="Drag to compare SSAO off and on" alt="A dim corner of Sponza with a lion head relief on the wall" />

You'll notice it makes a huge difference. This is because previously in areas that were completely in shadows, we applied nothing other than ambient lighting, now, we actually add some depth to these parts by darkening the ambient light. It's no longer one flat value.

# The Hemisphere Solution

Here's the rough idea, we create a hemisphere that sits on a surface and points along its normal. Inside of the hemisphere we generate a random selection of points that are spread across its area. If any of these points are occluded, then the sample is blocked, which means we should decrease the lighting for the surface. The way we figure out whether or not a sample is blocked: we project the sample onto the screen to find its pixel, then read the depth stored there. If the depth is closer than the sample, it's blocked.

The fraction of samples that are open is our AO value: 1 is fully open, 0 is fully blocked. We then multiply the ambient light by it.

<Img src="hemisphere.webp" caption="Half of the samples land inside the box, so this point gets an AO of 0.50" alt="Side view of a hemisphere sitting on the floor next to a box: 12 of 24 samples are blocked because they are inside the box, and the other 12 are open, giving an AO of 0.50" />

Now the original implementation of this [problem used a sphere instead of a hemisphere](https://en.wikipedia.org/wiki/Screen_space_ambient_occlusion). It wasn't the greatest idea because on flat surfaces you'd end up with parts of the samples occluded which would darken completely flat walls.

<Img src="sphere.webp" caption="With a full sphere, half of the samples end up inside the surface, even though nothing is blocking it" alt="Side view of a full sphere centered on the flat top of a box: the 12 samples above the surface are open and the 12 below it are blocked, giving an AO of 0.50" />

# 2D to 3D

Earlier we mentioned that this technique works within what is visible on our screen. This means that we have to take our 2D view and decompose it back into 3D when we do our calculations for the specific surface with the hemisphere.

The good news is we already know how to go the other way. When we draw anything, we multiply its 3D position by the projection matrix and divide by `w`, which gives us a 2D position on the screen plus a depth. To get back to 3D, we just do the reverse: take the pixel's 2D position and its value in the depth buffer, multiply by the inverse of the projection matrix, and divide by `w` again. That gives us the 3D point (in view space) that the pixel came from, and that's where we place our hemisphere.

<Img src="depth-to-position.webp" caption="The pixel tells us which direction to go, and the depth tells us how far" alt="A camera at (0, 0, 0) with a ray going through a pixel on the screen and hitting a surface at point P: the pixel gives the direction and the depth gives the distance" />

# Noise and Blur

## Noise

We don't want every single pixel to use the same hemisphere pattern, otherwise you'll see bands. So we need to use a tiny noise texture to rotate the hemisphere by a random amount at each pixel. This trades the banding for noise, which we can then clean up with a small blur.

## Blur

We take the grain and then apply a blur which averages each pixel's AO with its neighbors.

# Issues

We run into a few issues and limitations of this approach

## Missing Information

Since this technique works within our screen, we don't have access to any data outside of the screen. For example, consider if your camera was perfectly lined up so the left side was about to hit the corner of a wall. Well, we don't have the information of the corner (even though it exists just outside of our view). This means that we won't calculate the SSAO for it since it's not in our depth texture.

## Haloing

The next is called "haloing" which occurs when there is an object in between the camera and your sample point. The best example would be think of a pillar. So even if your sample point is out in the open, if a pillar is blocking it, then our calculation would consider it occluded, darkening the wall around the pillar. We can fix this by adding a range check: we compare the depth of our surface to the depth stored at the sample's pixel, and if they're further apart than the radius of our hemisphere, we ignore that sample, since something that far away shouldn't be darkening our surface.

## Self occlusion (SSAO acne)

We've covered shadow acne before in previous blog posts. The same thing happens again when a surface wrongly samples itself. The fix is the same as for shadow maps, add a small bias.

# Conclusion

<ImgCompare before="vkdriven.webp" after="vkdriven-ssao.webp" beforeLabel="Final render" afterLabel="SSAO only" start={60} caption="Drag to compare the final render with the SSAO on its own" alt="VKDriven rendering the Sponza courtyard, with curtains and hanging planters along the walls" />

<YoutubeMusic src="0lI_KzhfIBk" />

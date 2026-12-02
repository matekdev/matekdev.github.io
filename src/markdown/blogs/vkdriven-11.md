---
title: 'VKDriven #11 - GPU Driven Rendering'
description: 'GPU driven rendering with frustum culling'
date: '2026-11-30'
hidden: false
---

In this post we'll be finishing up GPU driven rendering. 

We've already partially started on this: all of my vertex and index data is stored in a single large buffer. However, the CPU still loops over and issues a draw call for each glTF primitive. This is not ideal. So instead we want to move towards a single indirect draw call per pass with the appropriate data stored in a buffer. We can then determine what we want to draw on the GPU.

You get quite a lot of benefits from this, the main one being that we can cull objects on the GPU. Since the data for every glTF primitive lives in a buffer on the GPU, a compute shader can go through them and decide which ones are visible. When loading the scene, I compute an AABB (axis-aligned bounding box) for each primitive. The compute shader moves each box into world space and tests it against the camera's frustum, and anything outside it gets skipped.

This is really fast because...

1. We perform the frustum culling on the GPU (across many threads)
2. We eliminate a bunch of data before we even geet to the vertex shader.

<Img src="culling.webp" caption="Normal view: 54 of 103 draws pass the frustum test" alt="Sponza with banners hanging between the arches, with 54 of 103 draws visible" />
<Img src="culling-frozen.webp" caption="Culling frozen, camera turned around: the curtains on the far wall were culled from the first view" alt="The same scene with culling frozen and the camera turned around: the curtain rods on the far wall have no curtains, because those draws were culled from the first view" />

Another benefit of this is we can perform culling on each shadow cascade. We follow the same process, except the frustum is now the box around that cascade, and anything outside it gets culled. Objects the camera can't see still cast shadows, since the box reaches back toward the light.

<Img src="renderdoc-cascade.webp" caption="A shadow cascade in RenderDoc: one indirect draw per cascade, and anything outside its shadow map is culled" alt="RenderDoc capture showing a compute dispatch followed by one vkCmdDrawIndexedIndirectCount per shadow cascade, with the cascade's depth attachment on the right" />

<YoutubeMusic src="SZP0NFRKBbs" />

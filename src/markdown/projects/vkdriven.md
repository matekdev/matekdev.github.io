---
name: 'VKDriven'
git: 'https://github.com/matekdev/vkdriven'
skills: 'C++, Vulkan, Slang, ImGui'
---

VKDriven is a Vulkan 1.3 renderer written in modern C++, built up one feature at a time. It's my third attempt at graphics programming after [Lean Engine](/projects/lean-engine/) and [Based Engine](/projects/based-engine/), and this time the end goal is GPU-driven rendering.

I'm writing about the progress in the [VKDriven](/blog/vkdriven-1/) blog series.

## Done so far

- Vulkan core following [How to Vulkan](https://www.howtovulkan.com/): dynamic rendering and synchronization2
- PBR lighting: Cook-Torrance BRDF with metallic-roughness materials and normal mapping
- glTF 2.0 scene loading (Sponza)
- Shaders read per-frame, material and transform data through buffer device address pointers in push constants, with one bindless texture array, so there are no per-draw descriptor sets
- Reverse-Z depth buffer for better depth precision at a distance
- HDR rendering with a tonemapping pass (AgX, ACES, Reinhard, Khronos PBR Neutral) and adjustable exposure
- Cascaded shadow maps: four stable cascades (bounding-sphere fit and texel snapping to stop shimmering), practical split scheme, normal-offset bias and PCF
- Slang shaders compiled to SPIR-V at runtime, with hot-reload
- GPU-driven rendering: a compute shader frustum culls every draw for the camera and each shadow cascade, and each pass is a single indirect draw call
- Screen space ambient occlusion (SSAO): hemisphere sampling with a range check, a noise texture to hide banding, and a blur
- Fast approximate anti-aliasing (FXAA): FXAA 3.11 (quality version) as a full-screen post-processing pass
- Multisample anti-aliasing (MSAA): 2x, 4x or 8x, with alpha to coverage for alpha-tested materials and an HDR weighted resolve
- ImGui debug UI and a fly camera

This video only showcases features up until December 30th, 2026:

<Youtube id="wVpR54lSi-8" />

<Img src="ex1.webp" alt="VKDriven rendering Sponza with SSAO enabled" />

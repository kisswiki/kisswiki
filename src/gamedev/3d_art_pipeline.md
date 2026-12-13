# 3D art: what game studios do, and what a small custom engine takes from it

Notes from 2026-12-14. Search-result level unless a source says otherwise.

## Lighting

| Technique | What it gives | What it costs | When |
|---|---|---|---|
| Sun + sky/ground ambient, tone curve | less flat shapes | a few shader instructions | always, first |
| Contact (blob) shadows | objects stop floating | a few blended quads | cheap stand-in for shadows |
| Shadow maps (cascaded outdoors) | real shadows | an extra depth pass, several texture reads a pixel | standard in outdoor games |
| Baked lightmaps and light probes (GI) | soft bounced light, very cheap at run time | a baker, UVs for every surface, memory, slow rebakes | standard for static interiors and fixed light; poor fit for a moving sun |
| SSAO | darkened corners | a full-screen pass | common; often switched off on weak hardware |
| Volumetric shafts, planar reflections, volumetric clouds | mood, mirrors, sky | full-screen or second-scene passes | when a shot is built around them |

None of these is exotic: they are normal tools. They are chosen by what the
camera sees and by the frame budget. Godot's documentation on baked lightmaps:
<https://docs.godotengine.org/en/stable/tutorials/3d/global_illumination/using_lightmap_gi.html>.

## Characters and cars

Good-looking characters and cars are modelled in a tool, not written as boxes:

1. model (Blender), by hand or generated from an image and then cleaned up;
2. retopology to a low triangle count, UVs;
3. textures (PBR: colour, normal, roughness, metal), often baked from a dense model;
4. for characters a skeleton, skinning and animation clips (hand-made or motion capture);
5. export as glTF, which an own engine loads.

The engine then needs: a mesh loader, textures with mipmaps, a material shader,
levels of detail, and skeletal animation for characters.

## Tools and licences

- Blender is free (GPL covers the program, not what you make with it:
  <https://www.blender.org/support/faq/>). It runs without a window
  (`blender -b -P script.py`), so an agent can script it.
- Unreal Engine: 5 % royalty only on a game's lifetime gross revenue above
  1 M USD (<https://www.unrealengine.com/license>). It is an engine: using it
  means building the game in it, not adding a part to another renderer.
- Image-to-3D services and models cost money or need a strong GPU (often
  NVIDIA), and their results usually need cleaning up. Check each one's terms
  for commercial use.
- Animation libraries (for example Mixamo): check the current terms.
- A repository without a licence file may be read for ideas, not copied.

## Order for a small driving game

Light and contact shadows, then car silhouettes, then sun shadows, then a glTF
loader with one car made in Blender as a trial, then characters.

# ADR-017: Claude-scripted environment assets allowed; text-to-3D still banned

- **Status:** Accepted
- **Date:** 2026-12-23
- **Amends:** ADR-009 and ADR-011 (their "no AI-generated final assets" wording)

## Context
Progress on the art side is too slow for one developer learning every discipline by hand. Blender Lab's official MCP server now lets Claude run Python inside Blender. ADR-009 and ADR-011 banned AI-generated final assets but did not say whether geometry built by a script that Claude writes counts.

## Decision
- **Allowed in the shipped game:** props, buildings and environment pieces built by scripts Claude writes, once Kingsley has reviewed and approved each one.
- **Still not allowed:** text-to-3D and image-to-3D generators (Tripo, Meshy, Hyper3D, Hunyuan3D and similar), and AI-generated images or textures.
- **Characters:** still start from CC0 human-made base meshes (ADR-009). Claude may automate cleanup, rigging steps and export.
- **Code:** Claude may write it. Kingsley reviews and tests it, and nothing is merged that he cannot explain.

## Alternatives considered
- **Keep the original rule (Kingsley builds everything by hand):** slowest route; the world is mostly repeated props and buildings.
- **Allow text-to-3D generators:** messy topology, licence uncertainty and generic-looking results.

## Consequences
- One script produces many variants of a prop, so districts fill faster.
- The script is the source for these assets and is versioned next to the .blend file.
- Scripted assets are logged in `provenance.md` as Claude-scripted.
- Store AI-disclosure rules (Steam, Google Play) must be checked before release; assume disclosure may be needed.
- Blender's MCP server runs code without safeguards, so tool approval stays on and work is committed before each session.

## Revisit if
Store rules or player reaction make scripted assets a problem, or an artist joins the project.

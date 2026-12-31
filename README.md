# roblox-vfx-claude

Help Claude Desktop create polished Roblox visual effects, preview them in Roblox Studio, and improve them through a quality-check loop.

> **Status: early project scaffold.** The plugin, MCP server, and effect recipes are not implemented yet.

## The idea

Instead of asking Claude to write a generic particle script, give it a focused workflow:

1. Describe an effect or provide a visual reference.
2. Claude plans a readable silhouette and its anticipation, impact, and residue phases.
3. A Roblox Studio plugin builds a layered effect for preview.
4. The plugin reports visual and performance issues so Claude can revise it.

The goal is effects that read clearly in gameplay, combine particles, beams, trails, and motion intentionally, and stay mindful of mobile performance.

## First milestone

- Define a small, validated format for effect recipes.
- Build a Studio plugin that applies a recipe to a preview scene without overwriting unrelated project content.
- Add checks for common setup mistakes and particle budgets.
- Connect the plugin to Claude Desktop through an MCP server, then support an iterative preview-and-revise workflow.

Nothing in this repository can modify a Roblox project yet. The initial implementation should make every change previewable and easy to undo.

## Why this approach

Roblox already has particle and VFX editors, and there are guides for Claude-assisted VFX. This project aims to connect design guidance to actual Studio previews and actionable checks, rather than duplicate another parameter editor. Roblox's [particle emitter documentation](https://create.roblox.com/docs/effects/particle-emitters) also emphasizes performance: particle overdraw matters, and the maximum emission rate is lower on mobile than desktop.

## References

- [Roblox Creator Hub: Particle emitters](https://create.roblox.com/docs/effects/particle-emitters)
- [Roblox VFX design skill and guide](https://github.com/Wongsakorn-krub/SKILL_AI_VFXROBLOX)
- [Prometheus FX, a Roblox Studio VFX editor](https://github.com/HappyWizardRTFX/prometheus-fx)

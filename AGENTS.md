# Agent Instructions

## Scope

These instructions apply to the entire Drain The Ocean repository. Read `DESIGN.md` before working and follow the current goal: a bare-bones single-player prototype for validating mechanics.

Future systems listed in DESIGN.md are not authorization to implement them now. Complete the current task and its necessary supporting changes. Do not add content, dependencies, abstractions, or systems without a practical need.

## Language

- **English is the only permitted language for the interface, all UI, and all player-facing text.** This includes buttons, menus, HUD labels, prompts, tooltips, notifications, errors, equipment statuses, tutorials, and text displayed in the game world.
- **All permitted code comments must be written exclusively in English.** The restriction on unnecessary comments below still applies.
- Do not copy Russian example labels from DESIGN.md directly into the game. Express their meaning in clear, natural English.
- Keep this AGENTS.md entirely in English.

## Code

- **Unnecessary code comments are prohibited.** Do not restate variable names, obvious operations, signatures, or the sequence of actions.
- A comment is allowed only to explain a non-obvious reason, important constraint, or invariant that cannot be expressed clearly enough through code. Try improving names and structure first.
- Do not add decorative separators, banners, author signatures, or commented-out blocks of old code.
- Write simple, readable code with explicit dependencies. Do not build a general-purpose framework for a single mechanic.
- Keep balance parameters and research dependencies in clear, centralized data.
- Validate changes to water, money, purchases, and buildings on the side that owns the game state. UI is not the source of truth.
- Prevent duplicate rewards, negative volumes, lost contents during relocation, and inconsistent state.
- Verify the affected gameplay scenario. Do not substitute tests that merely repeat the implementation for actual behavioral verification.
- Do not claim that an unverified mechanic works. Briefly report what changed, what was actually checked, and any remaining limitations.

## UI

- Use a simple, compact, tidy interface. Usability and readability are required even in a prototype.
- **Neon and bright, highly saturated palettes are prohibited**, including the typical bright blue, cyan, and bright yellow accents. This applies to UI, materials, lighting, and effects.
- Use muted neutral colors and restrained accents. Maintain sufficient text contrast.
- **Default fonts are prohibited.** Explicitly select one readable, non-default font available in the project or Roblox. Do not leave individual elements using the default font or mix decorative typefaces.
- **Frames and panels occupying half the screen are prohibited**, as are oversized empty backgrounds and unnecessarily stretched menus. The Frame type itself is allowed for compact layouts.
- Do not overload the interface with gradients, glow, outlines, rounded corners, animations, or decorative icons.
- **Pervasive, poorly placed hints are prohibited:** scattered BillboardGui labels, persistent instructions, duplicate labels, irrelevant tooltips, and banners covering gameplay.
- Keep hints short, relevant, and contextual. Do not compensate for an unclear mechanic by adding more text.
- Prevent overlapping text, clipped labels, unreadable sizes, broken buttons, and inconsistent styling for equivalent actions.
- Keep only essential information permanently visible. Show additional information when requested by the player.
- Do not communicate important states through color alone; include short text or a clear symbol.

## Project Workflow

- Do not delete or overwrite other people's changes unless necessary for the current task.
- Do not add monetization, multiplayer, offline income, or complex production chains without a separate task.
- When gameplay rules change, update the relevant section of DESIGN.md. Distinguish accepted decisions from hypotheses awaiting playtesting.
- When details are ambiguous, choose the smallest reversible solution that enables mechanic validation. Agree on substantial changes to the concept with the user first.

## Final Requirement for the Current Stage: No Polished Models

**Creating beautiful, detailed, or decorative models is prohibited at this stage. UI and assets must use a simple design while maintaining acceptable execution quality.**

Use primitives, simple silhouettes, and placeholder tools and equipment. Objects must be distinguishable by shape, scale, and purpose. Maintain tidy proportions, consistent dimensions, working collisions, and clear interaction points.

Do not spend time on artistic polish, complex textures, decorative props, or cinematic effects. A simple prototype does not excuse broken UI, careless object placement, or awkward controls. This restriction remains in effect until the user explicitly changes the development stage.

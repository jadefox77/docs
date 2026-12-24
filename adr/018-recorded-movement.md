# ADR-018: Recorded human movement is allowed in the finished game

- **Status:** Accepted
- **Date:** 2026-12-24
- **Amends:** ADR-009, which allowed licensed animations only as placeholders

## Context
Movement written as maths looked stiff in playtests, and the game needs a cinematic feel. Hand-animating every person is not possible for one developer.

## Decision
Movement recorded from real people may ship in the game when its licence allows commercial use. Each source is logged in `provenance.md` and credited in the game where the licence asks for it. Our own scripts fit the recordings to our shared skeleton.

## Alternatives considered
- **Movement made only by our scripts:** no licence to manage, but it does not look human enough.
- **Recording our own actors:** best for key scenes and for the main characters later; still open.

## Consequences
- 100STYLE (CC BY 4.0) must be credited on the credits screen.
- One actor performed all of 100STYLE, so people need different styles, speeds and builds to look like different people.
- AI-generated final assets are still not allowed.

## Revisit if
We record our own actors, or a licence changes.

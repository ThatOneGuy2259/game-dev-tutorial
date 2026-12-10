# Game Dev Tutorial

A learning hub for building a voxel game, and the engine underneath it, from scratch.

## Why this exists

I'm a software developer with essentially no game dev experience. I've always wanted to make games, and I want to understand how the whole process works rather than only learning how to drive an existing engine.

So the plan is to build a voxel game in the spirit of Minecraft or Hytale, along with the engine that runs it. That is a massive undertaking and it will take a long time. This repo is where the learning gets written down along the way.

## What this repo is

A living guide that grows as I do. Expect it to change often, get reorganized, and occasionally be wrong before it gets corrected.

Over time it should collect:

- A roadmap of what to learn and build, in what order
- Notes explaining the concepts behind each step (rendering, math, world generation, physics, and so on)
- Decisions made along the way and the reasoning behind them
- Links to the resources that actually helped

## Status

The first decisions are made: a custom engine, written in Rust, rendering with wgpu. The reasoning is in [Decision 001](decisions/001-engine-language-and-graphics.md), and the research behind it is in [`reports/`](reports/) and [`research_notes/`](research_notes/).

Next is a short Rust warm-up, then the first milestone: a fly-around view of a small procedurally generated block world.

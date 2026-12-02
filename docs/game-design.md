# Twilight Imperium: 3D Tabletop and Strategy Lab

## Purpose

Build a playable digital tabletop adaptation of Twilight Imperium with a navigable 3D
galaxy, clear layered controls for the game's cards and tokens, and a simulation lab for
comparing faction strategies. Zephyr coordinates the coding work. The game itself and its
simulation engine live in this repository.

The first release should prove a complete, deterministic game loop for a deliberately
small rules slice. It should not attempt to encode every expansion, card, faction, and
exception before the board can be played from setup to a winner.

## Product decisions

- **Browser-first playable game.** Use React and TypeScript for game screens and controls,
  with Three.js for the 3D board. Use Blender to author models and export runtime assets as
  glTF/GLB. The browser renderer consumes game state; it does not own game rules.
- **One rules engine for humans and bots.** Put rules in a deterministic TypeScript package
  that validates commands and emits state transitions. The UI, network play, replay viewer,
  and tournament simulator all call the same rules code.
- **Reproducible strategy experiments.** Every game records a seed, ruleset version, map,
  faction lineup, and policy versions. A result must be replayable from those inputs.
- **Faction bots are policies, not coding-agent sessions.** In-process policies play games
  quickly. Codex (and later Claude) coding tasks implement and improve those policies; an
  LLM may be evaluated as a separately budgeted player policy.
- **Asset creation uses Blender MCP.** A dedicated Blender workspace is exposed to the
  asset-generation workflow. Full Blender Python access is enabled there so the model can
  create and refine scenes, meshes, materials, and animations. This is a powerful local code
  execution capability: use a separate Blender profile and project, keep unrelated private
  files and credentials out of reach, and save generated files only under this repository's
  asset workspace. Exported game assets are checked into the repository with provenance and
  license notes.
- **MCP use is configured in Zephyr.** A connection can be added in Zephyr as a remote
  Streamable HTTP server or a local stdio process. The current opt-in exposes it to all
  headless board tasks in that Zephyr instance; use a dedicated Zephyr instance for this
  project until finer project and runner scoping is available. Each task gets a snapshot of
  enabled connections and calls remain visible in Zephyr's run evidence. The same connection
  contract works with Codex and Claude so changing runners does not change the game architecture.

## Runtime architecture

```text
apps/web (React)
  ├── game screens, player hand, cards, tokens, logs, and action panels
  └── Three.js board scene: tiles, planets, units, highlights, camera, picking

packages/game (TypeScript; proposed)
  ├── state model and content registry
  ├── legal-action generation and command validation
  ├── deterministic state reducer and seeded random source
  └── event log, snapshots, and replay

packages/simulator (TypeScript; proposed)
  ├── faction policies and policy versions
  ├── seeded tournament runner and matchup matrix
  └── reports with uncertainty and replay seeds

assets/blender (proposed)
  ├── source .blend files and Blender generation scripts
  └── exported glTF/GLB models and asset manifests
```

The initial board is a top-down/oblique hex galaxy, not a first-person 3D world. Planets
and fleets need recognizable silhouettes, clear ownership colors, and readable stack counts
at normal zoom. Selecting a tile or unit opens contextual React panels. The camera can
orbit, zoom, and pan, but the interface must preserve a fast board overview and clear turn
state. The 3D layer is presentation: legal moves and selection state come from the rules
engine.

## Game model

Represent faction, system tile, planet, unit, technology, action card, objective, token,
leader, and ability definitions as typed content records with stable IDs. Keep player state,
map state, public information, and hidden information separate. A command includes the
acting player and a typed action payload; the engine validates it against the current phase
and state before applying it.

The event log is canonical. Each accepted command creates a deterministic event sequence.
Snapshots accelerate loading, while replays rebuild state from the initial seed and event
log. Random events use an injected seeded random source; no rules code calls ambient
`Math.random()` or reads the clock directly.

The first vertical slice should support:

1. Create a local game with a small faction set and a compact map.
2. Choose a strategy card and take a legal action.
3. Move units between adjacent systems and resolve a bounded combat flow.
4. Claim a planet, spend/refresh a basic token, and update public objectives.
5. End the game through one explicit victory condition and show a replayable result.

Expand the rules in independently reviewable content and engine increments. Keep each
implemented rule tied to a rules reference and scenario fixture. Do not silently fill gaps
with an agent's interpretation; unresolved interactions should be marked unsupported until
specified.

## Strategy simulator

Define a `PlayerPolicy` contract that receives a sanitized observation and a list of legal
actions, then returns one action. Start with a legal random baseline and transparent
heuristic policies. Add faction-specific policies behind the same interface. Do not let a
policy mutate game state or invent illegal actions.

Run games with fixed seeds and record game length, winner, final placement, objective
progress, and policy versions. Compare policies over the same seed sets and seating
positions. Report per-faction win rate, average placement, matchup results, and uncertainty;
avoid ranking a strategy from a small or unbalanced sample. Preserve failing game seeds as
regression scenarios.

LLM-backed policies are optional experiments. Give them a strict action schema, bounded
observations, a timeout, a budget, and a legal fallback. Compare their output to the
heuristics with the same seeded suite. The default tournament runner should use local
policies so hundreds or thousands of games are inexpensive and repeatable.

## In-house play and strategy learning

Generate games locally through the project's rules engine and record every run as a replay. The
engine applies actions and records outcomes. Policies choose from the actions the engine exposes
for their seat, using only the information visible to that seat. The same event stream feeds
the browser replay and the strategy report. Use project-supplied rules and content for the
study fixture, with original models and graphics for the 3D scene.

1. **Baseline play.** Start with legal-random and hand-authored heuristic policies. Run a
   small local tournament spanning preset maps and lineups. Record the engine and policy
   versions, seed, seats, map, observations, legal actions, chosen actions, and outcomes.
2. **Agent policies.** Use a bounded local agent behind the same policy interface. Log its
   selected action, latency, and fallback. Run it against the baselines and preserve
   strategically interesting turns so they can be inspected in the 3D replay.
3. **Learned policies.** Train locally from trajectories generated by the baseline policies.
   Try imitation learning first, then self-play against a rotating pool of opponents. Keep
   training seeds, maps, and opponents separate from evaluation. Apply the legal-action mask
   at both training and inference. Pin policy checkpoints and evaluate them under the same
   turn budget as the baselines.
4. **Strategy evaluation.** Rotate seats and factions across matched seeds, vary opponents,
   and compare win rate, placement, and objective progress. Report sample size and uncertainty.
   Keep the ranking specific to the rules slice, scenarios, and opponent pool exercised.

The strategy lab earns its first milestone when it can generate a match locally, reopen the
result in the 3D scene, and reproduce the outcome and board state from a saved trace. Start
with the baseline tournament. Treat learned policy quality as a follow-up experiment so
training compute and variance stay outside the first Zephyr comparison.

### 3D benchmark walkthrough

Give both Zephyr arms the same asset brief, Blender and browser tool access, scenario inputs,
and acceptance criteria. Have each arm build and export a small original GLB asset set and
integrate it into the live Three.js scene. Assess the complete path from the Blender source
through export, asset loading, placement, camera controls, object picking, and UI state.

In the browser, generate a seeded match, orbit and zoom, pick a system and a unit, seek
backward and forward in the replay, and reopen the saved run. Check that positions,
ownership, selection, and on-screen details agree with the recorded state after each seek.
Grade replay determinism, information boundaries, and renderer state against held-out
fixtures. Review visual clarity and the 3D workflow separately through the same walkthrough
for both arms.

## Blender and asset workflow

Keep editable `.blend` sources and deterministic export scripts under `assets/blender/`.
Export GLB files into `apps/web/public/assets/` (or the eventual web asset package) with a
manifest listing source file, generation prompt/recipe, Blender version, export settings,
scale, and license/provenance. Use reusable low-poly or stylized models for ships and
planets; represent large repeated unit counts with instancing or shared geometry. Produce
small renders/contact sheets for visual review before integrating a new asset set.

Blender MCP is for authoring and inspecting these source assets. The web runtime loads the
exported GLB files; it never depends on Blender being installed or running. Configure the MCP
tool from Zephyr's UI for the asset-generation work. Enable its board access only in a Zephyr
instance dedicated to this project, because the current switch applies to every headless board
task in that instance. Give Blender its own project/profile and keep unrelated private files
and credentials outside the process's reach.

## Zephyr workflow

Use the existing GitHub repository as the board root. Keep tasks small and assign explicit
write scopes, for example:

- game state and command contracts;
- deterministic reducer and seeded RNG;
- one narrow rules slice and scenarios;
- React game shell and action panel;
- Three.js board scene and picking;
- Blender MCP connection and asset-export pipeline;
- one baseline policy and tournament report.

Land a playable vertical slice before broad parallel expansion. Use concurrency two at first;
increase it only when tasks own separate modules and merge cleanly. Ask Codex to implement
and verify repository changes. Switch or add Claude through Zephyr's runner configuration,
without changing task contracts or the simulation harness.

## Non-goals for the first milestone

- A complete implementation of every official faction, expansion, card, and rules edge case.
- Real-time action gameplay, physics-heavy ship control, or a first-person camera.
- LLM calls for every decision in large tournament batches.
- Blender scenes rendered in the live game or a runtime dependency on an MCP server.
- Publishing proprietary board-game art or text without permission.

## First milestone acceptance

- A committed repo can install dependencies and launch a local browser game.
- A human can complete the initial supported game loop to a winner.
- The rules engine rejects illegal actions and produces deterministic replays for a fixed
  seed and command sequence.
- The Three.js board renders a generated tile/planet/unit asset set and selects a system to
  open its React detail panel.
- A seeded simulator can run baseline policies and export a matchup report with replay
  seeds.
- Zephyr can configure the Blender MCP for the asset task while keeping it out of unrelated
  coding tasks, with tool calls represented in the run trace.

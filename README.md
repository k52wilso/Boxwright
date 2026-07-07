# Boxwright

An AI-agent-driven storage room simulation. A small SVG character lives in a
warehouse room, and an AI agent decides what he does next — move boxes,
climb the ladder, leave the room, come back. It's a real product, scoped
medium — a full-stack + system design learning exercise, but built with
the same care as a shippable app, not a throwaway backend demo.

## Why this project exists

The point isn't the warehouse — it's practicing:
- Designing a clean contract between an untrusted AI planner and a
  deterministic simulation/render layer
- Backend state management + validation of AI-generated actions
- Frontend animation driven by a queue of discrete actions
- The plumbing that connects an agent loop, a backend API, and a live UI

Scope target: **medium** — the agent generates varied tasks, the character
carries them out, state persists, and there's a visible log of what the
agent decided and why.

## High-level architecture

Three layers, deliberately decoupled:

1. **Frontend (character + room renderer)**
   Renders the SVG room and character. Consumes a queue of *actions* and
   animates them. Has zero knowledge of *why* an action was chosen — only
   *what* to render. Sprite state machine: `idle`, `walk`, `climb`,
   `carry_idle`, `carry_walk` (walking while holding an item combines
   stride legs + held box).
2. **Backend (world state + orchestration)**
   Owns the source of truth for room state (character position, item
   locations, task history). Exposes an API. Runs the agent loop. Validates
   and repairs anything the agent proposes that doesn't make sense in the
   current world state before it's ever sent to the frontend.
3. **Agent (the "brain")**
   Given the current world state, decides what happens next and returns a
   plan — a sequence of actions from a fixed vocabulary (see below). Runs
   as a call from the backend to the Claude API. The agent never talks to
   the frontend directly.

This separation is the actual point of the project: a stable action
contract between layers means you can redo the art, swap the agent model,
or change the animation engine without the other layers caring.

## Action vocabulary (the contract)

The agent must only ever emit actions from this fixed set. This is the API
between backend and frontend:

```
MOVE_TO      { target: slot_id }   // e.g. "shelf1_slot_a", "loft_slot_b", "door", "ladder"
PICK_UP      { item_id }
PUT_DOWN     { item_id, target: slot_id }
CLIMB        { target: "loft" }
DESCEND
EXIT_ROOM
ENTER_ROOM
IDLE         { duration_ms }
```

Locations are fixed, named **slots** with limited capacity, not freeform
arrays — matching the room layout from Claude Design: `shelf1_slot_a/b`
(single-tier), `shelf2_slot_a-d` (two-tier), `loft_slot_a/b`, and `door`.
Each slot holds at most one item.

Extend this list deliberately and update both frontend + backend together
when you do — don't let the frontend infer new action types on its own.

## Item types

Six items, each a rounded box with a distinct lid-stripe color + icon so
color and silhouette both disambiguate at a glance:

| item_id         | color      | icon           |
|------------------|-----------|----------------|
| `gear_box`       | blue      | gear/notch     |
| `bolt_crate`     | gray      | hex-bolt       |
| `wire_spool`     | amber     | zigzag         |
| `produce_crate`  | sage green| circle + stem  |
| `chem_drum`      | rust      | diamond        |
| `fabric_bale`    | plum      | wave           |

## World state (rough shape)

```json
{
  "character": {
    "location": "shelf2_slot_b",
    "holding": "gear_box",
    "state": "idle"
  },
  "slots": {
    "shelf1_slot_a": "bolt_crate",
    "shelf1_slot_b": null,
    "shelf2_slot_a": null,
    "shelf2_slot_b": null,
    "shelf2_slot_c": "wire_spool",
    "shelf2_slot_d": "chem_drum",
    "loft_slot_a": "fabric_bale",
    "loft_slot_b": null,
    "door": null
  },
  "outside": ["produce_crate"],
  "history": [
    { "action": "MOVE_TO", "target": "shelf2_slot_c", "reasoning": "..." }
  ]
}
```

Keep this in something simple (SQLite is plenty) — the goal is modeling
state and transitions cleanly, not picking infrastructure.

## Agent loop

```
1. Serialize current world state into a prompt
2. Call Claude API with the state + action vocabulary as the expected
   output schema
3. Parse the response into a plan (ordered list of actions)
4. Validate the plan against current world rules; repair or reject
   anything invalid (e.g. "climb" with no ladder nearby)
5. Apply state changes and push the plan to the frontend
6. Log the plan + agent's stated reasoning for the debug/agent-log panel
```

Two decisions to make deliberately rather than defaulting into:

- **Polling vs. websocket** to push new plans to the frontend. Start with
  polling — simplest thing that works. Websocket is a good v2 stretch
  goal once the rest is solid.
- **Optimistic vs. confirm-then-apply** state updates — does the backend
  consider a box "moved" the instant the agent decides, or only after the
  frontend confirms the animation finished? Pick one and be consistent;
  this is the same shape of problem as distributed systems' "did the
  write actually happen" question, just shrunk down.

## v1 feature scope

- One room: a single-tier shelf, a two-tier shelf, a loft (reached by
  ladder), and a door
- 6 distinct item types that can be moved around (see Item types)
- Agent generates one task at a time (e.g. "bring gear_box from
  shelf2_slot_c to the door"), it gets carried out, then the agent is
  consulted again
- Floating "agent log" card overlapping the room (bottom-right), newest
  entry on top, decoupled from the room canvas so it scrolls independently
- Polling-based sync between backend and frontend

## Explicit non-goals for v1

- Multiple rooms
- Persistent long-term agent memory/goals across sessions
- Websocket real-time sync (fine as a stretch goal, not required for v1)
- Any kind of user login/auth — single local world state is enough

## Suggested build sequence

1. Mock the room layout and character sprite states in Claude Design first
   — the UX drives what actions and states actually need to exist.
2. Nail the spec — action vocabulary + state shape — based on that design,
   before writing code.
3. Scaffold backend and frontend as separate concerns in Claude Code:
   - Backend: state store, validation layer, API endpoints
   - Frontend: animation queue consumer, SVG character state machine
4. Wire them together with a **fake agent** that just cycles through a
   few hardcoded plans. Get the full pipe working end to end first.
5. Swap the fake agent for a real Claude API call last. This isolates
   "does my plumbing work" from "does my agent behave well."

## Tech notes

- Frontend: SVG + a small JS/TS state machine for character animation
- Backend: any lightweight service (Node/Express, FastAPI, etc. — pick
  whatever you want more practice with)
- Storage: SQLite is enough for v1
- Agent: Claude API call from the backend, using the action vocabulary
  above as the expected structured output

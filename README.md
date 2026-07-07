# Boxwright

An AI-agent-driven storage room simulation. A small SVG character lives in a
warehouse room, and an AI agent decides what he does next — move boxes,
climb the ladder, leave the room, come back. The project exists primarily
as a full-stack + system design learning exercise, not a production app.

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
   *what* to render. State machine: idle / walking / climbing / carrying.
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
MOVE_TO      { target: "shelf_1" | "shelf_2" | ... | "door" | "ladder" }
PICK_UP      { item_id }
PUT_DOWN     { item_id, location }
CLIMB        { target: "ladder_top" }
DESCEND
EXIT_ROOM
ENTER_ROOM
IDLE         { duration_ms }
```

Extend this list deliberately and update both frontend + backend together
when you do — don't let the frontend infer new action types on its own.

## World state (rough shape)

```json
{
  "character": {
    "location": "shelf_2",
    "holding": "box_a",
    "state": "idle"
  },
  "shelves": {
    "shelf_1": ["box_b"],
    "shelf_2": [],
    "shelf_3": ["box_c", "box_d"]
  },
  "outside": ["box_e"],
  "history": [
    { "action": "MOVE_TO", "target": "shelf_3", "reasoning": "..." }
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

- One room: a handful of shelves, a door, a ladder
- 5–8 distinct item types that can be moved around
- Agent generates one task at a time (e.g. "bring box_a from shelf_2 to
  the door"), it gets carried out, then the agent is consulted again
- Simple "agent log" panel showing recent decisions + reasoning
- Polling-based sync between backend and frontend

## Explicit non-goals for v1

- Multiple rooms
- Persistent long-term agent memory/goals across sessions
- Websocket real-time sync (fine as a stretch goal, not required for v1)
- Any kind of user login/auth — single local world state is enough

## Suggested build sequence

1. Nail this spec — action vocabulary + state shape — before writing code.
2. Mock the room layout and character sprite states in Claude Design,
   since that clarifies which actions actually need to exist.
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

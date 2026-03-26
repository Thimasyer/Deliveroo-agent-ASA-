# Deliveroo-agent-ASA-
Deliveroo projet for the course Autonomous software agent. Architecture BDI

# Workflow quotidien
git status                        # voir les fichiers modifiés
git add .                         # stager tous les changements
git add index.ts                  # ou un fichier précis
git commit -m "Description"       # commit local
git push   


## Game Rules

### Environment

**Grid** — M×N Tiles
- `0`: none — non walkable
- `1`: green — parcel-spawning
- `2`: red — delivery
- `3`: white — walkable

**Parcel**
- Located in a tile (x, y)
- Appears in the grid with a timer
- More than one parcel at a time can appear during the game
- Disappears when the timer expires or when it has been delivered
- Can be picked up or put down in any free tile by a player
- Can be carried by a player

---

### Players

**Actions:** `move_right`, `move_left`, `move_down`, `move_up`, `pick_up`, `put_down`

- A player can pick up and carry more than one parcel at a time
- **Sensing:** acquiring information within a limited range (`x_offset + y_offset < sensing_distance`)
  - Parcel sensing: `{ id, x, y, carriedBy, reward }`
  - Player sensing: `{ id, name, x, y, score }`
  - Me: `{ id, name, x, y, score, penalty }`

**Objective**
- Gain points by picking up and delivering parcels
- Each delivered parcel counts as much as its remaining time
- A **Game Clock** is used to update parcels' timer and duration of actions

---

### Actions

**Moving**
- Moving actions are NOT instantaneous — they have a fixed duration
  - When a move starts, the player's coordinate (X or Y) is updated by `0.6`
  - When the move ends, the player is moved to the target tile by `0.4`
  - It is possible to know whether a player is moving in one direction or another
- During execution, starting and ending tiles are **locked** (cannot be occupied by other players)
- A player **cannot** move into a tile occupied by another player
  - The action will fail and a **penalty** is assigned
- Direction from `(x, y)`: right: `x+1`, left: `x-1`, up: `y+1`, down: `y-1`

**Pick up / Put down**
- Pick up and put down are **instantaneous**
- A player can pick up or put down a **single parcel at a time**
- To pick up a parcel, the player must be on the **same tile** as the parcel
- A player can put down a parcel **everywhere**
  - Points are gained **only** when putting down a parcel in a **delivery area**

---

### Sensing

- On connection, the client receives the game map as a list of tiles:
  - `tile: { x, y, type }`
- Every time something happens (parcel timer ticks, player moves, etc.), the client receives sensing info for each observable tile
  - Parcel sensing: `{ x, y, parcel: { id, carriedBy, reward } }`
  - Agent sensing: `{ x, y, agent: { id, name, score } }`
  - You: `{ id, name, x, y, score }`
- Sensing is limited to: `x_offset + y_offset < 5`
- Everything outside the sensed area **cannot be known**
  - Position of previously observed players can be guessed
  - Reward timer of parcels can be computed locally





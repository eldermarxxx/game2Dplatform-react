# Paladino — 2D Platform Game

A 2D side-scrolling platformer built with React and Canvas. Features tile-based levels with procedural parallax rendering and a freeform collision editor for custom dungeon layouts.

## How It Works

### Game Engine
- **Canvas-based rendering** with requestAnimationFrame game loop
- **Two collision modes**: tilemap (2D grid) or collisionBoxes (freeform AABB list) — auto-detected per level
- **Tile renderer** with spritesheet support, procedural wall tile variation, and tile categories (solid, platform, hazard, ladder)
- **Entity system**: player with whip attack, enemy AI (patrol/fly), particle effects, fog system, camera shake
- **Level progression** via exit zones — player reaches the exit to advance to the next level

### Editors

#### `/editor` — Tile Grid Editor
- Div-based tile grid with layer system (background, solid, ladder, decoration)
- Tile palette with spritesheet thumbnails, category tabs
- Paint, erase, fill, flip X/Y, undo/redo
- Decorations layer with sprite frame selection

#### `/editor2` — Freeform Collision Editor
- Load a pre-drawn dungeon background image
- Draw, select, move, resize collision rectangles (solid, platform, ladder, hazard)
- Entity markers: player spawn (entrada), exit (saída), enemies
- Zoom/pan with mouse wheel, arrow keys, right-click drag
- Export to JSON + download background image for use in new levels

### Level Format
```js
{
  name: 'Level Name',
  backgroundImage: dungeonImg,  // imported image
  width: 1536,
  height: 1024,
  collisionBoxes: [{ x, y, width, height, type }],
  playerSpawn: { x, y },
  exit: { x, y },
  enemies: [{ type, x, y, hp, damage, ... }],
  bgColor: '#0a0a2e',
  fogDensity: 0.3,
}
```

## Architecture

The game runs **outside React's render cycle**. React owns the screens (menu, HUD, game over) and the editors; the engine owns the frame.

```mermaid
flowchart TB
  subgraph React["React (UI layer)"]
    App[App.jsx<br/>screens + transitions] --> HUD
    Router["HashRouter<br/>/ · /editor · /editor2"]
  end
  Store[(zustand store<br/>hp · score · level · screen)]
  subgraph Engine["src/engine (plain JS classes)"]
    Loop["GameLoop<br/>requestAnimationFrame, dt capped at 1/20 s"]
    Phys[physics + collision<br/>AABB, tilemap or freeform boxes]
    Render[TileRenderer · Spritesheet<br/>ParticleSystem · FogSystem · Camera]
    Assets[AssetManager]
  end
  Entities[Player · Enemy]
  Levels[(levels/*.js<br/>data only)]

  GameCanvas[GameCanvas.jsx] -->|start / stop| Loop
  Loop --> Entities --> Phys
  Loop --> Render
  Levels --> GameCanvas
  GameCanvas -->|setHp / setScore / ...| Store --> HUD
  Editors[EditorPage / Editor2Page] -->|export JSON| Levels
```

### Design decisions
- **Engine separate from React.** The loop, physics and rendering are plain JS classes driven by `requestAnimationFrame`. React only mounts the canvas and reads a small zustand store for the HUD, so a frame never waits on a re-render.
- **Delta time with a cap.** `dt` is clamped to 1/20 s, so a stalled tab doesn't make the player tunnel through walls on the next frame.
- **Levels are data.** Each level is a plain object (tilemap or collision boxes, spawn, exit, enemies). The collision mode is picked per level, and both editors export the same format.
- **Asset pipeline as scripts.** `scripts/` holds Node tools (using `sharp`) to slice spritesheets, remove backgrounds, detect tilesets, add offsets and generate/validate decoration placement, so art changes don't mean hand-editing coordinates.
- **Static deploy.** Multi-stage Dockerfile: Node builds with Vite, nginx serves the bundle.

### Tech Stack
- **React 19** with Vite
- **Canvas 2D API** for game rendering
- **zustand** for HUD and game state
- **react-router** (HashRouter) for the game and the two editors
- **framer-motion** for screen transitions
- **sharp** for the asset scripts
- **Oxc** for JS transformation

## Getting Started

```bash
npm install
npm run dev

# or with Docker
docker build -t paladino . && docker run -p 8080:80 paladino
```

Open `http://localhost:5173` to play. Open `/#/editor` or `/#/editor2` for level editing.

---

Created by **Elder Marx** — game developer building a Castlevania-inspired platformer with custom tooling.

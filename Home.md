# 🧭 NUSCompass Wiki

**NUSCompass** is an indoor navigation web app for **NUS COM1**.

The goal is simple: help students find rooms faster, especially when they only know a room code like `PL6`, `LT19`, or `SR1`.

---

## 1. Project Overview

### 1.1 Problem

Students often receive room information such as:

```txt
COM1, PL6
```

But they may not know:

- which floor the room is on
- which corridor to take
- whether they should use stairs or lift
- how to get there quickly before class, exam, or consultation

NUSCompass solves this by giving a simple indoor navigation experience.

### 1.2 MVP Goal

The MVP flow is:

```txt
User searches for a room
        ↓
App finds the matching room
        ↓
App calculates the shortest route
        ↓
App draws the route on an SVG map
        ↓
App shows step-by-step directions
```

### 1.3 Current Scope

The current MVP is **frontend-only**.

For now, we do **not** need:

- backend
- API
- database
- WebSocket
- admin panel
- login system
- real-time user reports

These are future improvements after the basic navigation demo works.

---

## 2. Current Repository Status

The repository now has a working **React + Vite scaffold**.

This means:

| Feature | Status |
|---|---|
| `npm install` | ✅ Works |
| `npm run dev` | ✅ Works |
| `npm run build` | ✅ Works |
| React app setup | ✅ Done |
| `graph.json` / `rooms.json` | ✅ Added |
| Real SearchBar | 🚧 Not finished |
| Real FloorMap | 🚧 Not finished |
| A* integration | 🚧 Not finished |
| Step-by-step directions | 🚧 Not finished |
| Vercel deploy | ⏳ Later |

Current `App.jsx` is mainly a **data-check screen**.  
It is not the final app UI yet.

---

## 3. Tech Stack

```txt
Frontend:
├── React
├── Vite
├── JavaScript
├── CSS
└── SVG

Data:
├── graph.json
└── rooms.json

Deploy:
├── GitHub
└── Vercel later
```

### Why no backend yet?

Because the MVP can work fully in the browser:

```txt
rooms.json      → room search
graph.json      → map data
astar.js        → route calculation
FloorMap.jsx    → SVG rendering
StepPanel.jsx   → text directions
```

Backend/API/database will only be needed later for features like admin updates, user reports, real-time rerouting, or live indoor location.

---

## 4. Team Roles

| Member | Role | Main Responsibility |
|---|---|---|
| Minh | Logic + Integration + Deploy | A* algorithm, graph data, room data, App.jsx, GitHub/Vercel |
| Tuấn | UI + SVG | SearchBar, FloorMap, StepPanel, FloorSelector, CSS, map assets |

### Minh mainly works on

```txt
src/data/
src/utils/
src/App.jsx
integration
deploy
```

### Tuấn mainly works on

```txt
src/components/
src/styles/app.css
public/maps/
```

### Important rule

Tuấn should avoid editing these unless discussed first:

```txt
src/data/
src/utils/
src/App.jsx
```

This prevents UI work and logic work from accidentally breaking each other.

---

## 5. How the App Should Work

### 5.1 High-level data flow

```txt
SearchBar.jsx
    ↓ user selects room
App.jsx
    ↓ calls astar()
astar.js
    ↓ returns route
App.jsx
    ↓ passes route as props
FloorMap.jsx + StepPanel.jsx
```

### 5.2 Core React rule

```txt
Data goes down through props.
Events go up through callback functions.
```

Example:

```txt
App.jsx
→ passes rooms to SearchBar
→ SearchBar calls onRoomSelect(room)
→ App.jsx receives selected room
→ App.jsx calculates route
→ App.jsx passes route to FloorMap and StepPanel
```

This is the main architecture rule for the project.

---

## 6. Quick Start

Clone the repository:

```bash
git clone https://github.com/Duckmannnn/NUSCompass.git
cd NUSCompass
```

Install dependencies:

```bash
npm install
```

Run the development server:

```bash
npm run dev
```

Open the URL printed by Vite.

Usually:

```txt
http://localhost:5173
```

If port `5173` is busy, Vite may use another port, for example:

```txt
http://localhost:5174
```

---

## 7. Git Workflow

Do **not** push directly to `main` unless the team has agreed.

### 7.1 Before coding

```bash
git checkout main
git pull origin main
```

### 7.2 Create a branch

For Tuấn working on UI:

```bash
git checkout -b tuan-ui
```

For Minh working on logic:

```bash
git checkout -b minh-logic
```

### 7.3 Before pushing

Always test build first:

```bash
npm run build
```

If build passes:

```bash
git add .
git commit -m "feat: describe your change"
git push -u origin your-branch-name
```

Then open a Pull Request into `main`.

---

## 8. Recommended Wiki Reading Order

New contributors should read the wiki in this order:

1. **Home** — project summary and current status
2. **Development Guide** — how to clone, run, branch, build, and push
3. **Architecture** — how files interact with each other
4. **Component Guide** — what each UI component receives and outputs
5. **Data Structure** — how `graph.json` and `rooms.json` should be designed

---

## 9. Main Pages

| Page | Purpose |
|---|---|
| **Development Guide** | How to run and contribute to the project |
| **Architecture** | How files interact and how data flows |
| **Component Guide** | UI component contracts for Tuấn |
| **Data Structure** | JSON structure for rooms, floors, nodes, and edges |

---

## 10. Immediate Next Steps

### For Minh

1. Clean up repo setup
2. Prepare placeholder component files
3. Implement A* route logic
4. Integrate `SearchBar → astar → FloorMap → StepPanel`
5. Set up Vercel later

### For Tuấn

1. Clone the repo
2. Run `npm install`
3. Run `npm run dev`
4. Create branch `tuan-ui`
5. Start working on UI components

Tuấn should begin with:

```txt
src/components/
src/styles/app.css
public/maps/
```

---

## 11. Final Reminder

The current goal is not to build a perfect full product immediately.

The first goal is:

```txt
Search room
→ calculate route
→ draw route on map
→ show directions
→ deploy demo
```

Once this works, extra features like real-time rerouting, admin confirmation, WebSocket, database, and BLE positioning can be considered later.
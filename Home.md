NUSCompass is an indoor navigation web app for NUS COM1.

The MVP goal:

```txt
User searches for a room
→ app finds the room
→ app calculates the shortest route
→ app draws the route on an SVG map
→ app shows step-by-step directions
```

## Current Status

The repository now has a working React + Vite scaffold.

This means:

- `npm install` works
- `npm run dev` works
- `npm run build` works
- `graph.json` and `rooms.json` already exist
- React can import and display data from the JSON files

Current `App.jsx` is still a simple data-check screen.

Real navigation components are still under development.

## Current MVP Scope

The current MVP is frontend-only.

For now, we do not need:

- backend
- API
- database
- WebSocket
- admin panel
- login system
- real-time user reports

These can be future improvements after the basic demo works.

## Team

| Member | Role | Main Responsibility |
|---|---|---|
| Minh | Logic + Integration + Deploy | A* algorithm, graph data, room data, App.jsx, GitHub/Vercel |
| Tuấn | UI + SVG | SearchBar, FloorMap, StepPanel, FloorSelector, CSS, map assets |

## Quick Start

Clone the repository:

```bash
git clone https://github.com/Duckmannnn/NUSCompass.git
cd NUSCompass
```

Install dependencies:

```bash
npm install
```

Run the local development server:

```bash
npm run dev
```

Open the URL printed by Vite in the terminal.

Usually:

```txt
http://localhost:5173
```

If port 5173 is busy, Vite may use another port, for example:

```txt
http://localhost:5174
```

## Recommended Reading Order

New contributors should read the wiki in this order:

1. **Home**
2. **Development Guide**
3. **Architecture**
4. **Component Guide**
5. **Data Structure**

## Main Pages

- **Development Guide** — how to clone, run, branch, build, and push
- **Architecture** — how files interact with each other
- **Component Guide** — what each UI component receives and outputs
- **Data Structure** — how `graph.json` and `rooms.json` should be designed

## Core Rule

Data goes down from `App.jsx` to components through props.

Events go up from components to `App.jsx` through callback functions.

```txt
App.jsx
→ passes data to components
→ receives events from components
→ calls logic functions
→ updates state
```

## What Tuấn Should Focus On

Tuấn should mainly work in:

```txt
src/components/
src/styles/app.css
public/maps/
```

Tuấn should avoid editing these unless discussed first:

```txt
src/data/
src/utils/
src/App.jsx
```

## What Minh Should Focus On

Minh should mainly work in:

```txt
src/data/
src/utils/
src/App.jsx
integration
deploy
```

## Git Rule

Do not push directly to `main` unless the team has agreed.

Use branch + Pull Request.

Example:

```bash
git checkout main
git pull origin main
git checkout -b tuan-ui
npm run build
git add .
git commit -m "feat: add initial UI"
git push -u origin tuan-ui
```

Then open a Pull Request into `main`.
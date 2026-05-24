# 🧩 Component Guide

This page explains the UI components of **NUSCompass**.

Main idea:

```txt
Each component has one clear job.
Each component receives data through props.
Each component reports user actions through callbacks.
```

---

## 1. Component Overview

The MVP UI will be built from these main components:

```txt
src/components/
├── SearchBar.jsx
├── FloorMap.jsx
├── StepPanel.jsx
└── FloorSelector.jsx
```

| Component | Main Job |
|---|---|
| `SearchBar.jsx` | Let user search and select a room |
| `FloorMap.jsx` | Render SVG map and route |
| `StepPanel.jsx` | Show text directions |
| `FloorSelector.jsx` | Let user switch floors |

---

## 2. Important Rule

Components should stay simple.

```txt
Components render UI.
App.jsx controls state.
utils/ contains logic.
data/ contains JSON data.
```

Bad pattern:

```txt
SearchBar.jsx directly edits graph.json
FloorMap.jsx directly runs A*
StepPanel.jsx calculates route
```

Good pattern:

```txt
SearchBar.jsx tells App.jsx which room was selected
App.jsx calls astar()
FloorMap.jsx receives route and renders it
StepPanel.jsx receives route and explains it
```

---

## 3. Tuấn's Working Area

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

Reason:

```txt
src/data/      → map/search data
src/utils/     → route/search logic
src/App.jsx    → integration and state management
```

This keeps UI work and logic work separated.

---

## 4. SearchBar.jsx

### 4.1 Responsibility

`SearchBar.jsx` handles room search UI.

It should:

```txt
show search input
show autocomplete suggestions
let user select a room
call onRoomSelect(room)
```

It should **not**:

```txt
calculate route
draw map
change graph data
change room data
```

---

### 4.2 Expected Props

```jsx
<SearchBar
  rooms={roomsData.rooms}
  onRoomSelect={handleRoomSelect}
/>
```

| Prop | Type | Meaning |
|---|---|---|
| `rooms` | array | List of rooms from `rooms.json` |
| `onRoomSelect` | function | Callback to tell `App.jsx` which room was selected |

---

### 4.3 Expected Room Object

Example room:

```js
{
  id: 'F3-PL6',
  name: 'PL6',
  displayName: 'Programming Lab 6',
  floor: 3,
  searchTerms: ['pl6', 'programming lab', 'lab 6']
}
```

---

### 4.4 Expected Output

When user clicks a room, SearchBar should call:

```js
onRoomSelect(room);
```

Then `App.jsx` will handle the rest.

---

### 4.5 Simple Mental Model

```txt
SearchBar does not decide the route.
SearchBar only says:
"User selected this room."
```

---

## 5. FloorMap.jsx

### 5.1 Responsibility

`FloorMap.jsx` renders the visual map.

It should:

```txt
show current floor
draw map background
draw nodes
draw route path
highlight selected room
```

It should **not**:

```txt
search rooms
calculate route
change current floor by itself
edit graph.json
```

---

### 5.2 Expected Props

```jsx
<FloorMap
  currentFloor={currentFloor}
  floors={graph.floors}
  nodes={graph.nodes}
  route={route}
  selectedRoom={selectedRoom}
/>
```

| Prop | Type | Meaning |
|---|---|---|
| `currentFloor` | number/string | Floor currently being displayed |
| `floors` | array | Floor metadata from `graph.json` |
| `nodes` | array | Node list from `graph.json` |
| `route` | array | Array of node IDs returned by `astar.js` |
| `selectedRoom` | object/null | Room selected by user |

---

### 5.3 Expected Node Object

Example node:

```js
{
  id: 'F3-PL6',
  name: 'Programming Lab 6',
  floor: 3,
  x: 420,
  y: 160,
  type: 'room'
}
```

---

### 5.4 Expected Route

Example route:

```js
[
  'F1-ENTRANCE',
  'F1-CORRIDOR-1',
  'F1-STAIR-A',
  'F3-STAIR-A',
  'F3-PL6'
]
```

`FloorMap.jsx` should convert this route into an SVG path.

Example idea:

```txt
F1-ENTRANCE → F1-CORRIDOR-1 → F1-STAIR-A
```

Only nodes on the current floor should be drawn for the current floor view.

---

### 5.5 Simple Mental Model

```txt
FloorMap receives route.
FloorMap draws route.
FloorMap does not calculate route.
```

---

## 6. StepPanel.jsx

### 6.1 Responsibility

`StepPanel.jsx` shows text directions.

It should:

```txt
read route
read nodes
generate simple walking instructions
render ordered list
```

It should **not**:

```txt
calculate shortest path
search rooms
edit route
edit graph data
```

---

### 6.2 Expected Props

```jsx
<StepPanel
  route={route}
  nodes={graph.nodes}
/>
```

| Prop | Type | Meaning |
|---|---|---|
| `route` | array | Array of node IDs |
| `nodes` | array | Node list from `graph.json` |

---

### 6.3 Expected Output

Example:

```txt
1. Walk from Entrance to Main Corridor.
2. Walk from Main Corridor to Staircase A.
3. Take stairs from Floor 1 to Floor 3.
4. Walk from Staircase A to PL6.
```

At MVP level, directions can be simple.

They do not need to be perfect natural language yet.

---

### 6.4 Simple Mental Model

```txt
StepPanel explains the route.
It does not create the route.
```

---

## 7. FloorSelector.jsx

### 7.1 Responsibility

`FloorSelector.jsx` lets user switch visible floor.

It should:

```txt
show floor buttons
highlight active floor
call onFloorChange(floorId)
```

It should **not**:

```txt
calculate route
change route
search rooms
edit graph data
```

---

### 7.2 Expected Props

```jsx
<FloorSelector
  floors={graph.floors}
  currentFloor={currentFloor}
  onFloorChange={setCurrentFloor}
/>
```

| Prop | Type | Meaning |
|---|---|---|
| `floors` | array | List of floors from `graph.json` |
| `currentFloor` | number/string | Current visible floor |
| `onFloorChange` | function | Callback to update current floor in `App.jsx` |

---

### 7.3 Expected Output

When user clicks a floor button:

```js
onFloorChange(floor.id);
```

Then `App.jsx` updates `currentFloor`.

---

## 8. Suggested UI Build Order

Tuấn should build UI in this order:

```txt
1. FloorSelector.jsx
2. SearchBar.jsx
3. StepPanel.jsx
4. FloorMap.jsx
5. app.css polish
```

Why this order?

```txt
FloorSelector is easiest.
SearchBar is simple and useful.
StepPanel can render mock route.
FloorMap is hardest because SVG/map rendering takes more work.
```

---

## 9. How To Use Mock Data

Tuấn can build components before the real logic is finished by using mock data.

Example:

```js
const mockRoute = [
  'F1-ENTRANCE',
  'F1-CORRIDOR-1',
  'F1-STAIR-A'
];
```

Example:

```js
const mockSelectedRoom = {
  id: 'F3-PL6',
  name: 'PL6',
  displayName: 'Programming Lab 6',
  floor: 3
};
```

This allows UI development without waiting for full A* integration.

---

## 10. When To Ask Minh

Ask Minh before changing:

```txt
props structure
room object fields
node object fields
route format
graph.json format
rooms.json format
App.jsx state logic
```

Because these affect integration.

---

## 11. Final Component Rule

Each component should answer these questions clearly:

```txt
What does this component do?
What props does it receive?
What state does it keep?
What callback does it call?
What UI does it render?
```

If a component starts doing too many jobs, split the logic or move it back to `App.jsx` / `utils/`.
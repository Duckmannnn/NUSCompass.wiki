# 🏗️ Architecture

This page explains how the main files in **NUSCompass** interact with each other.

The key idea:

```txt
App.jsx is the controller.
Data files provide information.
Utility files calculate results.
Component files render UI.
```

---

## 1. Current Repo Structure

Current project structure:

```txt
NUSCompass/
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
├── public/
│   └── maps/
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── data/
    │   ├── graph.json
    │   └── rooms.json
    ├── components/
    ├── utils/
    └── styles/
        └── app.css
```

Current status:

| Part | Status |
|---|---|
| React + Vite scaffold | ✅ Ready |
| `npm run dev` | ✅ Works |
| `npm run build` | ✅ Works |
| JSON data files | ✅ Added |
| Real components | 🚧 In progress |
| A* integration | 🚧 In progress |
| Final UI | 🚧 In progress |

---

## 2. High-Level System Flow

The final MVP should work like this:

```txt
User searches for a room
        ↓
SearchBar.jsx finds matching room
        ↓
User selects a room
        ↓
App.jsx receives selected room
        ↓
App.jsx calls astar()
        ↓
astar.js calculates route from graph.json
        ↓
App.jsx stores route in state
        ↓
FloorMap.jsx draws route on SVG map
        ↓
StepPanel.jsx shows text directions
```

In short:

```txt
SearchBar
→ App
→ A*
→ App
→ FloorMap + StepPanel
```

---

## 3. Main Architecture Rule

React data flow should stay simple:

```txt
Data goes down.
Events go up.
```

Meaning:

```txt
App.jsx
→ passes data to child components through props

Child components
→ report user actions back to App.jsx through callback functions
```

Example:

```txt
App.jsx passes rooms to SearchBar.jsx

SearchBar.jsx does not calculate route.
SearchBar.jsx only tells App.jsx:
"User selected this room."

App.jsx then calculates the route.
```

This keeps each file simple and prevents logic/UI from getting mixed together.

---

## 4. File Responsibility Overview

| File / Folder | Responsibility |
|---|---|
| `index.html` | HTML root page |
| `src/main.jsx` | Starts React app |
| `src/App.jsx` | Main controller and state manager |
| `src/data/graph.json` | Logical map data |
| `src/data/rooms.json` | Search/autocomplete data |
| `src/utils/astar.js` | Route calculation |
| `src/utils/search.js` | Room search helper |
| `src/components/SearchBar.jsx` | Search UI |
| `src/components/FloorMap.jsx` | SVG map and route rendering |
| `src/components/StepPanel.jsx` | Text directions |
| `src/components/FloorSelector.jsx` | Floor switching UI |
| `src/styles/app.css` | Global styling |
| `public/maps/` | Static map assets |

---

## 5. Entry Point

### 5.1 `index.html`

`index.html` is the root HTML file.

It contains the root element where React is mounted:

```html
<div id="root"></div>
```

Vite loads the React app into this page.

---

### 5.2 `src/main.jsx`

`main.jsx` starts the React app.

Expected role:

```txt
Find #root in index.html
→ render App.jsx inside it
→ load global CSS
```

Example structure:

```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App.jsx';
import './styles/app.css';

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
);
```

`main.jsx` should stay small.

Do not put app logic here.

---

## 6. Main Controller

### 6.1 `src/App.jsx`

`App.jsx` is the main controller of the app.

It should handle:

```txt
current selected room
current floor
current route
calling astar()
passing props to components
```

Later, `App.jsx` should roughly manage this state:

```jsx
const [currentFloor, setCurrentFloor] = useState(1);
const [selectedRoom, setSelectedRoom] = useState(null);
const [route, setRoute] = useState([]);
```

When user selects a room:

```txt
1. App receives selected room
2. App calls astar(startId, room.id, graph)
3. App saves route using setRoute()
4. App passes route to FloorMap and StepPanel
```

Important rule:

```txt
App.jsx coordinates logic.
Components render UI.
Utilities calculate results.
```

---

## 7. Data Layer

### 7.1 `src/data/graph.json`

`graph.json` is the logical map.

It stores:

```txt
floors
nodes
edges
```

Example:

```json
{
  "floors": [],
  "nodes": [],
  "edges": []
}
```

It is used by:

```txt
astar.js
FloorMap.jsx
StepPanel.jsx
```

Purpose:

```txt
astar.js uses it to calculate route
FloorMap.jsx uses it to know where nodes are
StepPanel.jsx uses it to convert route into directions
```

---

### 7.2 `src/data/rooms.json`

`rooms.json` is the search index.

It stores room information for autocomplete.

Example:

```json
{
  "rooms": [
    {
      "id": "F3-PL6",
      "name": "PL6",
      "displayName": "Programming Lab 6",
      "floor": 3,
      "searchTerms": ["pl6", "programming lab", "lab 6"]
    }
  ]
}
```

It is mainly used by:

```txt
SearchBar.jsx
search.js
```

Important:

```txt
Room id in rooms.json must match a node id in graph.json.
```

If the IDs do not match, search may work but routing will fail.

---

## 8. Utility Layer

### 8.1 `src/utils/search.js`

`search.js` should handle room search logic.

Input:

```js
searchRooms(query, rooms)
```

Output:

```js
[
  {
    id: 'F3-PL6',
    name: 'PL6',
    displayName: 'Programming Lab 6',
    floor: 3
  }
]
```

Responsibility:

```txt
Take user input
→ compare with room id/name/searchTerms
→ return matching rooms
```

SearchBar should use this helper instead of putting all search logic directly inside the component.

---

### 8.2 `src/utils/astar.js`

`astar.js` should handle route calculation.

Input:

```js
astar(startId, endId, graph)
```

Output:

```js
['F1-ENTRANCE', 'F1-CORRIDOR-1', 'F1-STAIR-A', 'F3-STAIR-A', 'F3-PL6']
```

Responsibility:

```txt
Take start node
Take target node
Read graph.json
Calculate shortest route
Return route as node ID array
```

Important:

```txt
astar.js should not render UI.
astar.js should not know about React.
astar.js only calculates route.
```

---

## 9. Component Layer

### 9.1 `SearchBar.jsx`

Responsibility:

```txt
show input
show suggestions
let user select a room
tell App.jsx which room was selected
```

Input props:

```jsx
<SearchBar
  rooms={roomsData.rooms}
  onRoomSelect={handleRoomSelect}
/>
```

Output:

```txt
calls onRoomSelect(room)
```

Important:

```txt
SearchBar does not calculate route.
SearchBar does not draw map.
```

---

### 9.2 `FloorMap.jsx`

Responsibility:

```txt
show current floor
draw nodes
draw route
highlight selected room
```

Input props:

```jsx
<FloorMap
  currentFloor={currentFloor}
  floors={graph.floors}
  nodes={graph.nodes}
  route={route}
  selectedRoom={selectedRoom}
/>
```

Output:

```txt
SVG map UI
```

Important:

```txt
FloorMap does not search rooms.
FloorMap does not run A*.
FloorMap only renders what App.jsx gives it.
```

---

### 9.3 `StepPanel.jsx`

Responsibility:

```txt
convert route into readable directions
show ordered list of steps
```

Input props:

```jsx
<StepPanel
  route={route}
  nodes={graph.nodes}
/>
```

Output example:

```txt
1. Walk from Entrance to Main Corridor
2. Take stairs from Floor 1 to Floor 3
3. Walk to PL6
```

Important:

```txt
StepPanel does not calculate the route.
It only explains the route.
```

---

### 9.4 `FloorSelector.jsx`

Responsibility:

```txt
show floor buttons
highlight active floor
allow user to switch visible floor
```

Input props:

```jsx
<FloorSelector
  floors={graph.floors}
  currentFloor={currentFloor}
  onFloorChange={setCurrentFloor}
/>
```

Output:

```txt
calls onFloorChange(floorId)
```

---

## 10. Expected Final Data Flow

When everything is connected, the data flow should look like this:

```txt
rooms.json
    ↓
SearchBar.jsx
    ↓ onRoomSelect(room)
App.jsx
    ↓ astar(startId, room.id, graph)
astar.js
    ↓ route
App.jsx
    ↓ props
FloorMap.jsx
StepPanel.jsx
```

Visual version:

```txt
              ┌──────────────┐
              │  rooms.json  │
              └──────┬───────┘
                     ↓
              ┌──────────────┐
              │ SearchBar.jsx│
              └──────┬───────┘
                     ↓ selected room
              ┌──────────────┐
              │   App.jsx    │
              └──────┬───────┘
                     ↓ calls
              ┌──────────────┐
              │   astar.js   │
              └──────┬───────┘
                     ↓ route
              ┌──────────────┐
              │   App.jsx    │
              └──────┬───────┘
            ┌────────┴────────┐
            ↓                 ↓
      ┌──────────────┐  ┌──────────────┐
      │ FloorMap.jsx │  │ StepPanel.jsx│
      └──────────────┘  └──────────────┘
```

---

## 11. What Should Not Happen

Avoid these mistakes:

### 11.1 SearchBar directly calls A*

Bad:

```txt
SearchBar.jsx → astar()
```

Why bad?

```txt
SearchBar should only handle search UI.
Route calculation belongs to App.jsx + astar.js.
```

---

### 11.2 FloorMap calculates route

Bad:

```txt
FloorMap.jsx → astar()
```

Why bad?

```txt
FloorMap should only render route.
It should not decide what the route is.
```

---

### 11.3 Components directly edit JSON data

Bad:

```txt
SearchBar.jsx modifies rooms.json
FloorMap.jsx modifies graph.json
```

Why bad?

```txt
JSON files are static data.
Components should only read data through props.
```

---

## 12. Summary

The architecture should stay simple:

```txt
Data:
graph.json, rooms.json

Logic:
astar.js, search.js

Controller:
App.jsx

UI:
SearchBar.jsx, FloorMap.jsx, StepPanel.jsx, FloorSelector.jsx

Styling:
app.css
```

Main rule:

```txt
Keep logic and UI separated.
Keep App.jsx as the coordinator.
Keep components focused on rendering.
```
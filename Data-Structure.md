# 🗂️ Data Structure

This page explains how data should be organized in **NUSCompass**.

The MVP uses static JSON files.

There is currently:

```txt
No backend
No API
No database
```

All data lives inside:

```txt
src/data/
├── graph.json
└── rooms.json
```

---

## 1. Why We Need Two JSON Files

NUSCompass separates data into two files:

| File | Purpose |
|---|---|
| `graph.json` | Used for route calculation and map rendering |
| `rooms.json` | Used for search/autocomplete |

Simple idea:

```txt
rooms.json = what users search
graph.json = where things are and how they connect
```

Example:

```txt
User searches "PL6"
        ↓
SearchBar finds PL6 in rooms.json
        ↓
PL6 has id "F3-PL6"
        ↓
App.jsx asks astar.js to route to "F3-PL6"
        ↓
astar.js finds "F3-PL6" in graph.json
```

---

## 2. graph.json

`graph.json` is the logical map of the building.

It should contain:

```txt
floors
nodes
edges
```

Basic structure:

```json
{
  "floors": [],
  "nodes": [],
  "edges": []
}
```

---

## 3. floors

`floors` describes each floor that the app can display.

Example:

```json
{
  "id": 1,
  "name": "Floor 1",
  "width": 1200,
  "height": 800,
  "backgroundImage": "/maps/com1_f1.svg"
}
```

### Field Meaning

| Field | Meaning |
|---|---|
| `id` | Floor ID, such as `1`, `2`, `3` |
| `name` | Display name shown in UI |
| `width` | SVG/map width |
| `height` | SVG/map height |
| `backgroundImage` | Optional map image path |

### Important

The `id` field must match the `floor` field in nodes.

Example:

```json
{
  "id": 1,
  "name": "Floor 1"
}
```

matches:

```json
{
  "id": "F1-ENTRANCE",
  "floor": 1
}
```

---

## 4. nodes

`nodes` are important points on the map.

A node can be:

```txt
room
corridor point
entrance
staircase
lift
landmark
```

Example:

```json
{
  "id": "F3-PL6",
  "name": "Programming Lab 6",
  "floor": 3,
  "x": 420,
  "y": 160,
  "type": "room"
}
```

### Field Meaning

| Field | Meaning |
|---|---|
| `id` | Unique node ID |
| `name` | Human-readable name |
| `floor` | Floor where the node is located |
| `x` | X coordinate on SVG map |
| `y` | Y coordinate on SVG map |
| `type` | Node type, such as `room`, `corridor`, `staircase`, `lift`, `entrance` |

---

## 5. Node ID Convention

Use clear and consistent node IDs.

Recommended format:

```txt
FLOOR-TYPE-NAME
```

Examples:

```txt
F1-ENTRANCE
F1-CORRIDOR-1
F1-STAIR-A
F2-STAIR-A
F3-PL6
F3-PL1
F2-LT19
```

Recommended pattern:

```txt
F1 = Floor 1
F2 = Floor 2
F3 = Floor 3
```

Examples:

```txt
F3-PL6 = PL6 on Floor 3
F2-LT19 = LT19 on Floor 2
F1-SR1 = SR1 on Floor 1
```

---

## 6. edges

`edges` describe walkable connections between nodes.

Example:

```json
{
  "from": "F1-ENTRANCE",
  "to": "F1-CORRIDOR-1",
  "distance": 100,
  "floor": 1
}
```

### Field Meaning

| Field | Meaning |
|---|---|
| `from` | Starting node ID |
| `to` | Ending node ID |
| `distance` | Cost/distance between two nodes |
| `floor` | Floor of the edge |
| `penalty` | Optional extra cost, useful for floor changes |

---

## 7. Important Edge Rule

For the MVP, write edges in both directions directly in `graph.json`.

If users can walk from A to B and from B to A, write both:

```json
{
  "from": "A",
  "to": "B",
  "distance": 100,
  "floor": 1
},
{
  "from": "B",
  "to": "A",
  "distance": 100,
  "floor": 1
}
```

### Why?

Because it makes the data easier to debug.

If only one direction is written:

```json
{
  "from": "A",
  "to": "B",
  "distance": 100,
  "floor": 1
}
```

then the app may know how to go from A to B, but not from B back to A.

For beginners, explicit two-way edges are easier to understand.

---

## 8. Floor Change Edges

Stairs or lifts connect nodes across floors.

Example:

```json
{
  "from": "F1-STAIR-A",
  "to": "F3-STAIR-A",
  "distance": 20,
  "floor": "vertical",
  "penalty": 100
}
```

And the reverse direction:

```json
{
  "from": "F3-STAIR-A",
  "to": "F1-STAIR-A",
  "distance": 20,
  "floor": "vertical",
  "penalty": 100
}
```

### Why use penalty?

Changing floors should usually feel more costly than walking a short horizontal distance.

So we can add:

```json
"penalty": 100
```

This helps the route algorithm avoid unnecessary floor changes.

---

## 9. rooms.json

`rooms.json` is used for search and autocomplete.

Basic structure:

```json
{
  "rooms": []
}
```

Example room:

```json
{
  "id": "F3-PL6",
  "name": "PL6",
  "displayName": "Programming Lab 6",
  "floor": 3,
  "searchTerms": ["pl6", "programming lab", "lab 6"]
}
```

### Field Meaning

| Field | Meaning |
|---|---|
| `id` | Must match a node ID in `graph.json` |
| `name` | Short room name/code |
| `displayName` | Full display name |
| `floor` | Floor where the room is located |
| `searchTerms` | Keywords used for search/autocomplete |

---

## 10. Critical ID Rule

The `id` in `rooms.json` must match a node `id` in `graph.json`.

Correct:

```txt
rooms.json:
id = F3-PL6

graph.json:
node id = F3-PL6
```

Wrong:

```txt
rooms.json:
id = PL6

graph.json:
node id = F3-PL6
```

Why this matters:

```txt
SearchBar may find the room,
but astar.js cannot calculate route
if the room ID does not exist in graph.json.
```

---

## 11. Example Mini Dataset

This is a tiny example of how the two files should match.

### graph.json

```json
{
  "floors": [
    {
      "id": 1,
      "name": "Floor 1",
      "width": 1200,
      "height": 800
    },
    {
      "id": 3,
      "name": "Floor 3",
      "width": 1200,
      "height": 800
    }
  ],
  "nodes": [
    {
      "id": "F1-ENTRANCE",
      "name": "Entrance",
      "floor": 1,
      "x": 100,
      "y": 300,
      "type": "entrance"
    },
    {
      "id": "F1-STAIR-A",
      "name": "Staircase A",
      "floor": 1,
      "x": 500,
      "y": 300,
      "type": "staircase"
    },
    {
      "id": "F3-STAIR-A",
      "name": "Staircase A",
      "floor": 3,
      "x": 500,
      "y": 300,
      "type": "staircase"
    },
    {
      "id": "F3-PL6",
      "name": "Programming Lab 6",
      "floor": 3,
      "x": 750,
      "y": 250,
      "type": "room"
    }
  ],
  "edges": [
    {
      "from": "F1-ENTRANCE",
      "to": "F1-STAIR-A",
      "distance": 400,
      "floor": 1
    },
    {
      "from": "F1-STAIR-A",
      "to": "F1-ENTRANCE",
      "distance": 400,
      "floor": 1
    },
    {
      "from": "F1-STAIR-A",
      "to": "F3-STAIR-A",
      "distance": 20,
      "floor": "vertical",
      "penalty": 100
    },
    {
      "from": "F3-STAIR-A",
      "to": "F1-STAIR-A",
      "distance": 20,
      "floor": "vertical",
      "penalty": 100
    },
    {
      "from": "F3-STAIR-A",
      "to": "F3-PL6",
      "distance": 250,
      "floor": 3
    },
    {
      "from": "F3-PL6",
      "to": "F3-STAIR-A",
      "distance": 250,
      "floor": 3
    }
  ]
}
```

### rooms.json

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

---

## 12. Data Checklist

Before testing route calculation, check:

```txt
Every room in rooms.json has matching node in graph.json
Every node has id, name, floor, x, y
Every useful path has edges
Walkable paths have two-way edges
Stair/lift nodes connect across floors
Floor IDs match between floors and nodes
Distances are reasonable
No duplicate node IDs
```

---

## 13. Common Data Mistakes

### 13.1 Room exists in rooms.json but not graph.json

Problem:

```txt
Search works, but route fails.
```

Fix:

```txt
Add matching node to graph.json.
```

---

### 13.2 Edge only goes one way

Problem:

```txt
Route works from A to B but not from B to A.
```

Fix:

```txt
Add reverse edge.
```

---

### 13.3 Wrong floor number

Problem:

```txt
Room appears on wrong floor.
Route may be drawn on wrong map.
```

Fix:

```txt
Make floor value consistent in graph.json and rooms.json.
```

---

### 13.4 Coordinates are wrong

Problem:

```txt
Route is calculated but drawn in the wrong place.
```

Fix:

```txt
Adjust x/y values in graph.json.
```

---

## 14. Summary

Use this mental model:

```txt
rooms.json answers:
"What can the user search?"

graph.json answers:
"Where is it, and how do we get there?"
```

The most important rule:

```txt
rooms.json room id must match graph.json node id.
```
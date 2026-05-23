# Architecture

## 1. Cấu trúc Folder

```
NUSCompass/
├── public/
│   └── maps/               ← Ảnh bản đồ từng tầng (Tuấn cung cấp)
│       ├── floor1.png
│       ├── floor2.png
│       ├── floor3.png
│       └── floor4.png
│
├── src/
│   ├── components/         ← Tuấn phụ trách
│   │   ├── SearchBar.jsx
│   │   ├── FloorMap.jsx
│   │   ├── StepPanel.jsx
│   │   └── FloorSelector.jsx
│   │
│   ├── utils/              ← Minh phụ trách
│   │   ├── astar.js
│   │   └── search.js
│   │
│   ├── data/               ← Minh phụ trách
│   │   ├── graph.json
│   │   └── rooms.json
│   │
│   ├── styles/             ← Tuấn phụ trách
│   │   └── app.css
│   │
│   ├── App.jsx             ← Minh phụ trách
│   └── main.jsx
│
├── index.html
├── package.json
└── vite.config.js
```

---

## 2. Data Flow (Luồng dữ liệu)

```
index.html
   ↓
main.jsx
   ↓
App.jsx
   ├── import graph.json
   ├── import rooms.json
   ├── gọi astar.js
   │
   ├── props → SearchBar.jsx
   │        ↓ user chọn phòng
   │        ↓ onRoomSelect(room)
   │        ↓
   │   App.jsx nhận room
   │
   ├── props (route + nodes + currentFloor) → FloorMap.jsx
   │        ↓ vẽ SVG map + đường đi
   │
   ├── props (route + nodes) → StepPanel.jsx
   │        ↓ hiện hướng dẫn từng bước
   │
   └── props (currentFloor) → FloorSelector.jsx
            ↓ user đổi tầng
            ↓ onFloorChange(floorId)
```

---

## 3. State trong App.jsx

```jsx
const [currentFloor, setCurrentFloor] = useState(1);
// Tầng user đang xem (1, 2, 3, 4)

const [selectedRoom, setSelectedRoom] = useState(null);
// Phòng user đã chọn (object từ rooms.json)

const [route, setRoute] = useState([]);
// Mảng node ID từ A* (đường đi ngắn nhất)
```

---

## 4. Full Flow Example

```
1. User gõ "301" vào SearchBar
   └─ SearchBar state: input = "301"

2. SearchBar lọc rooms.json
   └─ suggestions = [{ id: "F3-301", name: "Room 301", floor: 3 }]

3. User click "Room 301"
   └─ SearchBar gọi: onRoomSelect({ id: "F3-301", floor: 3, ... })

4. App.jsx nhận event
   └─ setSelectedRoom({ id: "F3-301", ... })
   └─ setCurrentFloor(3)

5. App.jsx gọi astar('F1-ENTRANCE', 'F3-301', graph)
   └─ Trả về: ['F1-ENTRANCE', 'F1-CORRIDOR-1', 'F1-STAIR-A', 'F3-STAIR-A', 'F3-CORRIDOR-1', 'F3-301']

6. App.jsx: setRoute([...])

7. FloorMap.jsx re-render
   └─ Lọc route theo currentFloor = 3
   └─ Vẽ đường đỏ từ F3-STAIR-A → F3-CORRIDOR-1 → F3-301

8. StepPanel.jsx re-render
   └─ Parse route → show:
      1. Start at Entrance (Floor 1)
      2. Walk to Corridor
      3. Take staircase to Floor 3
      4. Walk to Room 301 ✅
```

---

## 5. Nguyên tắc quan trọng

```
✅ Data đi từ App.jsx XUỐNG component bằng props
✅ Event đi từ component LÊN App.jsx bằng callback
✅ A* chỉ tính route, không vẽ UI
✅ FloorMap chỉ vẽ route, không tính đường
✅ SearchBar chỉ chọn phòng, không biết A*
✅ Tuấn dùng mock data để code UI trước, không cần chờ Minh
```

---

## 6. Ranh giới công việc

```
Minh:                          Tuấn:
├─ src/utils/astar.js          ├─ src/components/SearchBar.jsx
├─ src/utils/search.js         ├─ src/components/FloorMap.jsx
├─ src/data/graph.json         ├─ src/components/StepPanel.jsx
├─ src/data/rooms.json         ├─ src/components/FloorSelector.jsx
└─ src/App.jsx                 └─ src/styles/app.css
```
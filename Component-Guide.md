# Component Guide

> Trang này dành cho **Tuấn**. Tuấn không cần hiểu A* hay graph.json — chỉ cần biết props nào nhận vào và output là gì.

---

## Mock Data để test UI (Tuấn dùng tạm)

Tuấn paste mock data này vào component để test UI trước khi Minh xong logic:

```javascript
const mockRoute = ["F1-ENTRANCE", "F1-CORRIDOR-1", "F1-101"];

const mockNodes = [
  { id: "F1-ENTRANCE",   name: "Entrance",   floor: 1, x: 400, y: 500, type: "entrance" },
  { id: "F1-CORRIDOR-1", name: "Corridor 1", floor: 1, x: 400, y: 350, type: "corridor" },
  { id: "F1-101",        name: "Room 101",   floor: 1, x: 150, y: 150, type: "room" }
];

const mockFloors = [
  { id: 1, name: "Floor 1", width: 800, height: 600 },
  { id: 2, name: "Floor 2", width: 800, height: 600 },
  { id: 3, name: "Floor 3", width: 800, height: 600 },
  { id: 4, name: "Floor 4", width: 800, height: 600 }
];

const mockRooms = [
  { id: "F1-101", name: "Room 101", displayName: "Eusoff Block C Room 101", floor: 1 },
  { id: "F1-102", name: "Room 102", displayName: "Eusoff Block C Room 102", floor: 1 },
  { id: "F2-201", name: "Room 201", displayName: "Eusoff Block C Room 201", floor: 2 },
  { id: "F3-301", name: "Room 301", displayName: "Eusoff Block C Room 301", floor: 3 }
];
```

---

## SearchBar.jsx

### Nhận props gì?
```jsx
<SearchBar
  rooms={rooms.rooms}             // Array phòng từ rooms.json
  onRoomSelect={handleRoomSelect} // Callback khi user chọn phòng
/>
```

### Làm gì?
```
1. Hiện input field để user gõ
2. Lọc rooms theo text user gõ
3. Hiện dropdown suggestions (tối đa 5)
4. User click phòng → gọi onRoomSelect(room)
```

### Output (callback):
```javascript
onRoomSelect({
  id: "F3-301",
  name: "Room 301",
  displayName: "Eusoff Block C Room 301",
  floor: 3
})
```

### Lưu ý:
```
✅ SearchBar KHÔNG tính đường
✅ SearchBar KHÔNG biết A*
✅ SearchBar chỉ báo cho App biết user chọn phòng nào
```

---

## FloorMap.jsx

### Nhận props gì?
```jsx
<FloorMap
  currentFloor={currentFloor}     // Số tầng đang xem (1, 2, 3, 4)
  floors={graph.floors}           // Danh sách tầng
  nodes={graph.nodes}             // Danh sách tất cả node
  route={route}                   // Mảng node ID từ A* (hoặc [] nếu chưa có)
  selectedRoom={selectedRoom}     // Phòng đích (hoặc null)
/>
```

### Làm gì?
```
1. Tìm floor hiện tại từ floors array
2. Load ảnh bản đồ (backgroundImage)
3. Lọc nodes thuộc currentFloor
4. Lọc route thuộc currentFloor
5. Convert route thành SVG path
6. Vẽ:
   - Background map
   - Các node (hình tròn xanh)
   - Đường đi (đường đỏ nét đứt)
   - selectedRoom (highlight màu cam)
```

### SVG Path từ route:
```javascript
// route = ["F1-ENTRANCE", "F1-CORRIDOR-1", "F1-101"]
// Lọc chỉ lấy node thuộc currentFloor
// Convert thành SVG path:
// "M400,500 L400,350 L150,150"

const pathData = routeOnFloor
  .map((nodeId, idx) => {
    const node = nodes.find(n => n.id === nodeId);
    return `${idx === 0 ? 'M' : 'L'}${node.x},${node.y}`;
  })
  .join(' ');
```

### Lưu ý:
```
✅ FloorMap KHÔNG tính đường
✅ FloorMap KHÔNG gọi A*
✅ Nếu route = [] thì không vẽ đường (không bị lỗi)
✅ Chỉ vẽ nodes và route thuộc currentFloor
```

---

## StepPanel.jsx

### Nhận props gì?
```jsx
<StepPanel
  route={route}               // Mảng node ID từ A*
  nodes={graph.nodes}         // Danh sách tất cả node
  currentFloor={currentFloor} // Tầng đang xem
/>
```

### Làm gì?
```
1. Duyệt qua từng cặp node liên tiếp trong route
2. Nếu cùng tầng → "Walk to [tên node]"
3. Nếu khác tầng → "Take staircase to Floor [số]"
4. Render thành danh sách bước
```

### Output (UI):
```
1. Start at Main Entrance
2. Walk to Corridor 1
3. Take staircase to Floor 3
4. Walk to Corridor 1 (Floor 3)
5. Arrive at Room 301 ✅
```

### Lưu ý:
```
✅ Nếu route = [] thì hiện "No route found"
✅ Không cần highlight bước hiện tại (optional, làm sau)
```

---

## FloorSelector.jsx

### Nhận props gì?
```jsx
<FloorSelector
  floors={graph.floors}             // Danh sách tầng
  currentFloor={currentFloor}       // Tầng đang xem
  onFloorChange={handleFloorChange} // Callback khi user click tầng khác
/>
```

### Làm gì?
```
1. Render các button: Floor 1, Floor 2, Floor 3, Floor 4
2. Highlight button của currentFloor
3. User click button → gọi onFloorChange(floorId)
```

### Output (UI):
```
[Floor 1] [Floor 2*] [Floor 3] [Floor 4]
          (* đang active)
```

### Lưu ý:
```
✅ FloorSelector KHÔNG thay đổi state trực tiếp
✅ Chỉ gọi callback, App.jsx sẽ xử lý
```
# Data Structure

## 1. graph.json

"Bản đồ logic" của app. Không phải bản đồ đẹp — chỉ mô tả các điểm có thể đi qua và đường nối giữa chúng.

### Cấu trúc tổng quát

```json
{
  "floors": [...],
  "nodes": [...],
  "edges": [...]
}
```

---

### floors — Danh sách tầng

```json
{
  "id": 1,
  "name": "Floor 1",
  "width": 800,
  "height": 600,
  "backgroundImage": "/maps/floor1.png"
}
```

| Field | Ý nghĩa |
|-------|---------|
| `id` | Số tầng (1, 2, 3, 4) |
| `name` | Tên hiển thị |
| `width` | Chiều rộng SVG (pixel) |
| `height` | Chiều cao SVG (pixel) |
| `backgroundImage` | Đường dẫn ảnh bản đồ |

---

### nodes — Danh sách điểm

```json
{
  "id": "F3-301",
  "name": "Room 301",
  "floor": 3,
  "x": 100,
  "y": 150,
  "type": "room"
}
```

| Field | Ý nghĩa |
|-------|---------|
| `id` | ID duy nhất (format: `F{floor}-{tên}`) |
| `name` | Tên hiển thị |
| `floor` | Thuộc tầng nào |
| `x` | Tọa độ X trên bản đồ (pixel) |
| `y` | Tọa độ Y trên bản đồ (pixel) |
| `type` | Loại node: `room`, `corridor`, `staircase`, `common`, `entrance` |
| `isSpecial` | `true` nếu là staircase/lift |

### Quy tắc đặt ID node

```
F1-101          → Floor 1, Room 101
F1-CORRIDOR-1   → Floor 1, Corridor 1
F1-STAIR-A      → Floor 1, Staircase A
F1-COMMON       → Floor 1, Common Area
F1-ENTRANCE     → Floor 1, Entrance
```

---

### edges — Đường nối giữa các node

#### Edge cùng tầng:
```json
{
  "from": "F1-CORRIDOR-1",
  "to": "F1-101",
  "distance": 150,
  "floor": 1
}
```

#### Edge khác tầng (qua cầu thang):
```json
{
  "from": "F1-STAIR-A",
  "to": "F2-STAIR-A",
  "distance": 20,
  "floor": "vertical",
  "penalty": 100
}
```

| Field | Ý nghĩa |
|-------|---------|
| `from` | Node ID xuất phát |
| `to` | Node ID đích |
| `distance` | Khoảng cách (pixel) |
| `floor` | Tầng của edge (hoặc `"vertical"` nếu khác tầng) |
| `penalty` | Chi phí phạt khi đổi tầng (để A* ưu tiên cùng tầng) |

---

## 2. rooms.json

Danh sách phòng phục vụ Search/Autocomplete. Nhẹ hơn graph.json, chỉ chứa thông tin cần thiết để search.

```json
{
  "id": "F3-301",
  "name": "Room 301",
  "displayName": "Eusoff Block C Room 301",
  "floor": 3,
  "searchTerms": ["301", "room 301", "f3-301"]
}
```

| Field | Ý nghĩa |
|-------|---------|
| `id` | Phải khớp với node ID trong graph.json |
| `name` | Tên ngắn gọn |
| `displayName` | Tên đầy đủ (hiện trong dropdown) |
| `floor` | Thuộc tầng nào |
| `searchTerms` | Các từ khóa user có thể gõ để tìm |

---

## 3. Lưu ý quan trọng

```
✅ ID trong rooms.json PHẢI khớp với ID trong graph.json
✅ Mỗi node staircase cần có pair: F1-STAIR-A ↔ F2-STAIR-A
✅ Edge là 2 chiều: nếu có F1-101 → F1-102 thì cũng cần F1-102 → F1-101
✅ Tọa độ x, y phải khớp với ảnh bản đồ thực tế
```

# Development Guide

## 1. Setup lần đầu

### Yêu cầu
- Node.js v18+ → kiểm tra: `node -v`
- npm v9+ → kiểm tra: `npm -v`
- Git

### Clone và chạy
```bash
git clone https://github.com/Duckmannnn/NUSCompass.git
cd NUSCompass
npm install
npm run dev
```

Mở browser: `http://localhost:5173`

---

## 2. Setup Vite (Minh làm 1 lần)

```bash
cd NUSCompass
npm create vite@latest . -- --template react
# Hỏi "Current directory is not empty" → chọn: Ignore files and continue
# Framework → React
# Variant → JavaScript

npm install
npm run dev
```

---

## 3. Git Workflow hàng ngày

### Bắt đầu ngày mới:
```bash
git pull origin main
```

### Sau khi code xong:
```bash
git add .
git commit -m "feat: mô tả ngắn gọn"
git push origin main
```

### Ví dụ commit message tốt:
```bash
git commit -m "feat: add SearchBar with autocomplete"
git commit -m "feat: implement A* algorithm"
git commit -m "fix: route not showing on floor 2"
git commit -m "style: update FloorMap CSS"
git commit -m "docs: update README"
```

---

## 4. Quy ước đặt tên

### File:
```
Components → PascalCase:  SearchBar.jsx, FloorMap.jsx
Utils      → camelCase:   astar.js, search.js
Data       → kebab-case:  graph.json, rooms.json
```

### Variable:
```javascript
const currentFloor = 1;        // camelCase
const FLOOR_PENALTY = 100;     // UPPER_CASE cho constant
function SearchBar() {}        // PascalCase cho component
```

### Node ID trong graph.json:
```
F1-101          → Floor 1, Room 101
F1-CORRIDOR-1   → Floor 1, Corridor 1
F1-STAIR-A      → Floor 1, Staircase A
F1-COMMON       → Floor 1, Common Area
F1-ENTRANCE     → Floor 1, Entrance
```

---

## 5. Phân chia công việc

```
Minh:
  src/utils/astar.js
  src/utils/search.js
  src/data/graph.json
  src/data/rooms.json
  src/App.jsx

Tuấn:
  src/components/SearchBar.jsx
  src/components/FloorMap.jsx
  src/components/StepPanel.jsx
  src/components/FloorSelector.jsx
  src/styles/app.css
  public/maps/ (ảnh bản đồ)
```

---

## 6. Test A* (Minh)

```javascript
import graph from '../data/graph.json';
import { astar } from './astar';

// Case 1: Cùng tầng
console.log(astar('F1-ENTRANCE', 'F1-101', graph));
// Expected: ['F1-ENTRANCE', ..., 'F1-101']

// Case 2: Khác tầng
console.log(astar('F1-ENTRANCE', 'F3-301', graph));
// Expected: ['F1-ENTRANCE', ..., 'F1-STAIR-A', 'F3-STAIR-A', ..., 'F3-301']

// Case 3: Cùng điểm
console.log(astar('F1-101', 'F1-101', graph));
// Expected: ['F1-101']

// Case 4: Không có đường
console.log(astar('F1-101', 'F4-999', graph));
// Expected: []
```

---

## 7. Checklist trước khi commit

### Minh:
```
[ ] graph.json có đủ nodes + edges chưa?
[ ] A* test pass 4 case?
[ ] App.jsx state flow đúng chưa?
[ ] Xóa console.log chưa?
```

### Tuấn:
```
[ ] Component nhận đúng props chưa?
[ ] UI không lỗi khi route = []?
[ ] SVG path vẽ đúng không?
[ ] Responsive mobile chưa?
[ ] Xóa console.log chưa?
```

---

## 8. Deploy lên Vercel

```bash
# Bước 1: Build
npm run build

# Bước 2: Push GitHub
git add .
git commit -m "deploy: production build"
git push origin main

# Bước 3: Vào vercel.com
# → Import GitHub repo NUSCompass
# → Vercel tự detect Vite → Deploy
# → Nhận live URL
```

---

## 9. Timeline

```
Ngày 1-2: graph.json + rooms.json (Minh)
Ngày 3-4: astar.js + test (Minh)
Ngày 5-6: SearchBar + FloorMap + StepPanel + FloorSelector (Tuấn)
Ngày 7:   App.jsx integrate (Minh)
Ngày 8:   Bug fix + polish (cả 2)
Ngày 9:   Deploy Vercel (Minh)
Ngày 10:  Video demo + poster → Submit
```
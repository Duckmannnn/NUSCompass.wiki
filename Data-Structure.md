<html><head></head><body><h1>Data Structure</h1>
<h2>1. graph.json</h2>
<p>"Bản đồ logic" của app. Không phải bản đồ đẹp — chỉ mô tả các điểm có thể đi qua và đường nối giữa chúng.</p>
<h3>Cấu trúc tổng quát</h3>
<pre><code class="language-json">{
  "floors": [...],
  "nodes": [...],
  "edges": [...]
}
</code></pre>
<hr>
<h3>floors — Danh sách tầng</h3>
<pre><code class="language-json">{
  "id": 1,
  "name": "Floor 1",
  "width": 800,
  "height": 600,
  "backgroundImage": "/maps/floor1.png"
}
</code></pre>

Field | Ý nghĩa
-- | --
id | Số tầng (1, 2, 3, 4)
name | Tên hiển thị
width | Chiều rộng SVG (pixel)
height | Chiều cao SVG (pixel)
backgroundImage | Đường dẫn ảnh bản đồ


<hr>
<h2>3. Lưu ý quan trọng</h2>
<pre><code>✅ ID trong rooms.json PHẢI khớp với ID trong graph.json
✅ Mỗi node staircase cần có pair: F1-STAIR-A ↔ F2-STAIR-A
✅ Edge là 2 chiều: nếu có F1-101 → F1-102 thì cũng cần F1-102 → F1-101
✅ Tọa độ x, y phải khớp với ảnh bản đồ thực tế
</code></pre></body></html>
<html><head></head><body><h1>🧭 NUSCompass Wiki</h1>
<p>Chào mừng đến với Wiki của <strong>NUSCompass</strong> — Indoor Navigation Web App cho NUS, xây dựng trong khuôn khổ <strong>NUS Orbital 2026 (Apollo 11)</strong>.</p>
<hr>
<h2>📌 Dự án là gì?</h2>
<p>NUSCompass giúp sinh viên và khách thăm quan <strong>tìm phòng và chỉ đường</strong> bên trong tòa nhà NUS. User chỉ cần search tên phòng, app sẽ tính đường đi ngắn nhất và hiển thị trực tiếp trên bản đồ tầng tương ứng.</p>
<pre><code>User search "Room 301"
        ↓
App tính đường bằng A* algorithm
        ↓
Vẽ đường đỏ trên bản đồ SVG
        ↓
Hiện hướng dẫn từng bước
</code></pre>
<hr>
<h2>👥 Team</h2>

## Team

| Người | Role | Phụ trách |
|---|---|---|
| Minh | Logic + Integration + Deploy | A* algorithm, graph.json, rooms.json, App.jsx, GitHub/Vercel |
| Tuấn | UI + SVG | SearchBar, FloorMap, StepPanel, FloorSelector, CSS, map assets |


<hr>
<h2>📅 Deadline</h2>
<p><strong>Submission: 1/6/2026</strong></p>
<hr>
<h2>📚 Các trang Wiki</h2>
<ul>
<li>[[Architecture]] — Kiến trúc hệ thống + data flow</li>
<li>[[Data-Structure]] — Cấu trúc graph.json + rooms.json</li>
<li>[[Component-Guide]] — Hướng dẫn từng component (cho Tuấn)</li>
<li>[[Development-Guide]] — Setup + git workflow + checklist</li>
</ul>
<hr>
<h2>🚀 Quick Start</h2>
<pre><code class="language-bash">git clone https://github.com/Duckmannnn/NUSCompass.git
cd NUSCompass
npm install
npm run dev
</code></pre>
<p>Mở browser: <code>http://localhost:5173</code></p></body></html>
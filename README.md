/harshita-furniture-app
 ├── index.html          (main site with inventory + export)
 ├── manifest.json       (PWA manifest file)
 ├── sw.js               (service worker for offline use)
 └── icons/
     ├── icon-192.png    (app icon small)
     └── icon-512.png    (app icon large)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Harshita Furniture</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  
  <!-- Manifest & Theme -->
  <link rel="manifest" href="manifest.json">
  <meta name="theme-color" content="#4CAF50">

  <style>
    body { font-family: Arial, sans-serif; margin: 20px; background: #f9f9f9; }
    h1, h2 { color: #333; }
    .list-container { margin-bottom: 30px; }
    ul { list-style: none; padding: 0; }
    li { background: #fff; padding: 10px; margin: 5px 0; display: flex; justify-content: space-between; border-radius: 5px; box-shadow: 0 1px 3px rgba(0,0,0,0.1);}
    button { margin-left: 10px; padding: 5px 10px; }
    .actions { display: flex; }
  </style>
</head>
<body>
  <h1>🪑 Harshita Furniture</h1>
  <p>Manage your <b>Almirah</b> and <b>Sleepwell Mattress</b> inventory.</p>

  <!-- Almirah Section -->
  <div class="list-container">
    <h2>Almirah Models</h2>
    <input type="text" id="almirahInput" placeholder="Add new almirah">
    <button onclick="addItem('almirah')">Add</button>
    <ul id="almirahList"></ul>
  </div>

  <!-- Mattress Section -->
  <div class="list-container">
    <h2>Sleepwell Mattress</h2>
    <input type="text" id="mattressInput" placeholder="Add new mattress">
    <button onclick="addItem('mattress')">Add</button>
    <ul id="mattressList"></ul>
  </div>

  <button onclick="exportPPT()">Export to PowerPoint</button>
  <button onclick="exportExcel()">Export to Excel</button>

  <!-- JS Libraries -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/PptxGenJS/3.11.0/pptxgen.bundle.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>

  <script>
    let almirahs = ["Almirah A1", "Almirah B2"];
    let mattresses = ["Sleepwell Soft", "Sleepwell Ortho"];

    function renderLists() {
      const almirahList = document.getElementById("almirahList");
      almirahList.innerHTML = "";
      almirahs.forEach((item, index) => {
        almirahList.innerHTML += `<li>${item}
          <div class="actions">
            <button onclick="editItem('almirah', ${index})">✏️ Edit</button>
            <button onclick="deleteItem('almirah', ${index})">🗑 Delete</button>
          </div></li>`;
      });

      const mattressList = document.getElementById("mattressList");
      mattressList.innerHTML = "";
      mattresses.forEach((item, index) => {
        mattressList.innerHTML += `<li>${item}
          <div class="actions">
            <button onclick="editItem('mattress', ${index})">✏️ Edit</button>
            <button onclick="deleteItem('mattress', ${index})">🗑 Delete</button>
          </div></li>`;
      });
    }

    function addItem(type) {
      const input = document.getElementById(type + "Input");
      if (input.value.trim() !== "") {
        if (type === "almirah") almirahs.push(input.value.trim());
        else mattresses.push(input.value.trim());
        input.value = "";
        renderLists();
      }
    }

    function editItem(type, index) {
      let newName = prompt("Enter new name:");
      if (newName) {
        if (type === "almirah") almirahs[index] = newName;
        else mattresses[index] = newName;
        renderLists();
      }
    }

    function deleteItem(type, index) {
      if (type === "almirah") almirahs.splice(index, 1);
      else mattresses.splice(index, 1);
      renderLists();
    }

    // Export to PPT
    function exportPPT() {
      let pptx = new PptxGenJS();
      let slide1 = pptx.addSlide();
      slide1.addText("Almirah Models", { x:1, y:0.5, fontSize:24, bold:true });
      almirahs.forEach((item, i) => slide1.addText((i+1)+". "+item, { x:1, y:1+(i*0.4), fontSize:18 }));

      let slide2 = pptx.addSlide();
      slide2.addText("Sleepwell Mattress", { x:1, y:0.5, fontSize:24, bold:true });
      mattresses.forEach((item, i) => slide2.addText((i+1)+". "+item, { x:1, y:1+(i*0.4), fontSize:18 }));

      pptx.writeFile({ fileName: "Harshita_Furniture_Inventory.pptx" });
    }

    // Export to Excel
    function exportExcel() {
      let wb = XLSX.utils.book_new();
      let wsData = [
        ["Almirah Models"], ...almirahs.map(a => [a]),
        [],
        ["Sleepwell Mattress"], ...mattresses.map(m => [m])
      ];
      let ws = XLSX.utils.aoa_to_sheet(wsData);
      XLSX.utils.book_append_sheet(wb, ws, "Inventory");
      XLSX.writeFile(wb, "Harshita_Furniture_Inventory.xlsx");
    }

    renderLists();

    // Register service worker (PWA)
    if ("serviceWorker" in navigator) {
      navigator.serviceWorker.register("sw.js")
        .then(() => console.log("✅ Service Worker Registered"))
        .catch(err => console.error("SW failed:", err));
    }
  </script>
</body>
</html>
{
  "name": "Harshita Furniture",
  "short_name": "Furniture",
  "start_url": "index.html",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#4CAF50",
  "icons": [
    { "src": "icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "icons/icon-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
self.addEventListener("install", (e) => {
  e.waitUntil(
    caches.open("harshita-furniture-cache").then((cache) => {
      return cache.addAll(["/", "/index.html", "/manifest.json"]);
    })
  );
});

self.addEventListener("fetch", (e) => {
  e.respondWith(
    caches.match(e.request).then((response) => {
      return response || fetch(e.request);
    })
  );
});

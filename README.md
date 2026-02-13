<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>OKEN Scanner Pro</title>
    <!-- Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- PDF Library -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

    <style>
        :root { --primary: #00897b; --bg: #f8f9fa; --text: #333; }
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', sans-serif; }
        body { background: var(--bg); height: 100vh; overflow: hidden; color: var(--text); }

        /* Screen System */
        .screen { position: absolute; top: 0; left: 0; width: 100%; height: 100%; display: none; flex-direction: column; background: var(--bg); }
        .active { display: flex; }

        /* Header */
        header { background: #fff; padding: 15px; display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid #eee; }
        .logo { font-size: 22px; font-weight: bold; color: var(--primary); letter-spacing: 1px; }
        .profile-icon { width: 35px; height: 35px; border-radius: 50%; background: #e0e0e0; overflow: hidden; }
        .profile-icon img { width: 100%; }

        /* Document List */
        .doc-list { flex: 1; overflow-y: auto; padding: 15px; }
        .doc-item { background: #fff; padding: 12px; border-radius: 12px; display: flex; align-items: center; margin-bottom: 12px; box-shadow: 0 2px 5px rgba(0,0,0,0.05); }
        .doc-thumb { width: 55px; height: 70px; background: #eee; border-radius: 4px; margin-right: 15px; overflow: hidden; }
        .doc-thumb img { width: 100%; height: 100%; object-fit: cover; }
        .doc-info { flex: 1; }
        .doc-info h4 { font-size: 15px; margin-bottom: 4px; }
        .doc-info p { font-size: 12px; color: #888; }

        /* Search Bar */
        .search-box { padding: 10px 15px; display: none; background: #fff; }
        .search-box input { width: 100%; padding: 10px; border-radius: 8px; border: 1px solid #ddd; outline: none; }

        /* Floating Action Button */
        .fab { position: fixed; bottom: 80px; left: 50%; transform: translateX(-50%); width: 70px; height: 70px; background: var(--primary); border-radius: 50%; display: flex; align-items: center; justify-content: center; color: #fff; font-size: 28px; box-shadow: 0 4px 15px rgba(0,0,0,0.2); cursor: pointer; z-index: 100; }

        /* Bottom Nav */
        nav { height: 65px; background: #fff; border-top: 1px solid #eee; display: flex; justify-content: space-around; align-items: center; }
        .nav-item { text-align: center; color: #999; font-size: 12px; cursor: pointer; }
        .nav-item.active { color: var(--primary); }
        .nav-item i { font-size: 20px; display: block; margin-bottom: 3px; }

        /* Camera View */
        #camera-screen { background: #000; }
        #video { width: 100%; height: 80%; object-fit: cover; }
        .cam-controls { flex: 1; display: flex; justify-content: space-around; align-items: center; padding: 0 30px; }
        .shutter { width: 75px; height: 75px; border-radius: 50%; border: 5px solid #fff; background: transparent; cursor: pointer; }

        /* Filter Screen */
        #filter-screen { background: #fff; }
        canvas { width: 90%; max-height: 60%; margin: 20px auto; display: block; box-shadow: 0 5px 15px rgba(0,0,0,0.2); }
        .filter-bar { display: flex; overflow-x: auto; padding: 15px; gap: 15px; border-top: 1px solid #eee; }
        .f-item { min-width: 80px; padding: 10px; text-align: center; border: 1px solid #ddd; border-radius: 8px; font-size: 12px; }
        .f-item.selected { border-color: var(--primary); background: #e0f2f1; }

        /* Tool Screen */
        #tools-screen { padding: 20px; }
        .tool-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; }
        .tool-card { background: #fff; padding: 20px; border-radius: 15px; text-align: center; box-shadow: 0 2px 8px rgba(0,0,0,0.05); }
        .tool-card i { font-size: 30px; color: var(--primary); margin-bottom: 10px; }

        .hidden { display: none; }
    </style>
</head>
<body>

    <!-- Main List Screen -->
    <div id="home-screen" class="screen active">
        <header>
            <div class="profile-icon"><img src="https://cdn-icons-png.flaticon.com/512/147/147144.png"></div>
            <div class="logo">OKEN</div>
            <i class="fas fa-search" onclick="toggleSearch()" style="font-size: 18px; color: #555;"></i>
        </header>

        <div class="search-box" id="search-container">
            <input type="text" placeholder="दस्तावेज़ खोजें..." oninput="searchDocs(this.value)">
        </div>

        <div class="doc-list" id="doc-container">
            <div style="text-align: center; margin-top: 100px; color: #bbb;">
                <i class="fas fa-file-invoice" style="font-size: 60px; margin-bottom: 15px; opacity: 0.3;"></i>
                <p>यहाँ कोई दस्तावेज नहीं है।</p>
            </div>
        </div>

        <div class="fab" onclick="startCamera()"><i class="fas fa-camera"></i></div>

        <nav>
            <div class="nav-item active" onclick="switchScreen('home-screen')"><i class="fas fa-file-alt"></i>दस्तावेज़</div>
            <div class="nav-item" onclick="switchScreen('tools-screen')"><i class="fas fa-th-large"></i>टूल्स</div>
        </nav>
    </div>

    <!-- Camera Screen -->
    <div id="camera-screen" class="screen">
        <div style="padding: 20px; position: absolute; color: #fff; width: 100%; display: flex; justify-content: space-between;">
            <i class="fas fa-times" onclick="switchScreen('home-screen')"></i>
            <i class="fas fa-bolt"></i>
        </div>
        <video id="video" autoplay playsinline></video>
        <div class="cam-controls">
            <i class="fas fa-images" onclick="triggerFile()" style="color: #fff; font-size: 24px;"></i>
            <div class="shutter" onclick="capture()"></div>
            <div style="color: #fff; font-size: 14px;">बैच मोड</div>
        </div>
        <input type="file" id="fileInput" class="hidden" accept="image/*" onchange="handleFile(event)">
    </div>

    <!-- Filter Screen -->
    <div id="filter-screen" class="screen">
        <header>
            <i class="fas fa-arrow-left" onclick="switchScreen('camera-screen')"></i>
            <span>HD फ़िल्टर</span>
            <button onclick="saveDoc()" style="border:none; background:none; color:var(--primary); font-weight:bold;">सेव करें</button>
        </header>
        <canvas id="canvas"></canvas>
        <div class="filter-bar" id="filters">
            <div class="f-item selected" onclick="applyFilter('original', this)">Original</div>
            <div class="f-item" onclick="applyFilter('auto', this)">Auto</div>
            <div class="f-item" onclick="applyFilter('hd', this)">HD Clear</div>
            <div class="f-item" onclick="applyFilter('bw', this)">B&W</div>
        </div>
    </div>

    <!-- Tools Screen -->
    <div id="tools-screen" class="screen">
        <header><div class="logo">टूल्स</div></header>
        <div class="tool-grid">
            <div class="tool-card"><i class="fas fa-qrcode"></i><p>QR स्कैन</p></div>
            <div class="tool-card"><i class="fas fa-id-card"></i><p>ID कार्ड</p></div>
            <div class="tool-card"><i class="fas fa-file-pdf"></i><p>PDF टूल</p></div>
            <div class="tool-card"><i class="fas fa-language"></i><p>अनुवाद</p></div>
        </div>
        <nav style="position: absolute; bottom: 0; width: 100%;">
            <div class="nav-item" onclick="switchScreen('home-screen')"><i class="fas fa-file-alt"></i>दस्तावेज़</div>
            <div class="nav-item active" onclick="switchScreen('tools-screen')"><i class="fas fa-th-large"></i>टूल्स</div>
        </nav>
    </div>

    <script>
        const video = document.getElementById('video');
        const canvas = document.getElementById('canvas');
        const ctx = canvas.getContext('2d');
        let originalImage = null;
        let documents = JSON.parse(localStorage.getItem('oken_docs') || '[]');

        function switchScreen(id) {
            document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
            document.getElementById(id).classList.add('active');
            if (id !== 'camera-screen') stopCamera();
            if (id === 'home-screen') renderDocs();
        }

        async function startCamera() {
            switchScreen('camera-screen');
            try {
                const stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: 'environment' } });
                video.srcObject = stream;
            } catch (err) {
                alert("कैमरा एक्सेस नहीं हो सका। कृपया फाइल अपलोड (Gallery) बटन का उपयोग करें।");
            }
        }

        function stopCamera() {
            if (video.srcObject) {
                video.srcObject.getTracks().forEach(track => track.stop());
            }
        }

        function triggerFile() { document.getElementById('fileInput').click(); }

        function handleFile(e) {
            const reader = new FileReader();
            reader.onload = (event) => loadToCanvas(event.target.result);
            reader.readAsDataURL(e.target.files[0]);
        }

        function capture() {
            canvas.width = video.videoWidth;
            canvas.height = video.videoHeight;
            ctx.drawImage(video, 0, 0);
            loadToCanvas(canvas.toDataURL());
        }

        function loadToCanvas(dataUrl) {
            const img = new Image();
            img.onload = () => {
                canvas.width = img.width;
                canvas.height = img.height;
                ctx.drawImage(img, 0, 0);
                originalImage = img;
                switchScreen('filter-screen');
            };
            img.src = dataUrl;
        }

        function applyFilter(type, el) {
            document.querySelectorAll('.f-item').forEach(f => f.classList.remove('selected'));
            el.classList.add('selected');
            
            ctx.drawImage(originalImage, 0, 0);
            if (type === 'original') return;

            const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
            const data = imageData.data;

            for (let i = 0; i < data.length; i += 4) {
                if (type === 'bw') {
                    const avg = (data[i] + data[i+1] + data[i+2]) / 3;
                    data[i] = data[i+1] = data[i+2] = avg;
                } else if (type === 'hd') {
                    data[i] = Math.min(255, data[i] * 1.2);
                    data[i+1] = Math.min(255, data[i+1] * 1.2);
                } else if (type === 'auto') {
                    data[i] = (data[i] - 128) * 1.5 + 128;
                    data[i+1] = (data[i+1] - 128) * 1.5 + 128;
                }
            }
            ctx.putImageData(imageData, 0, 0);
        }

        function saveDoc() {
            const doc = {
                id: Date.now(),
                name: "Doc_" + new Date().toLocaleTimeString(),
                date: new Date().toLocaleDateString(),
                img: canvas.toDataURL('image/jpeg', 0.6)
            };
            documents.unshift(doc);
            localStorage.setItem('oken_docs', JSON.stringify(documents));
            switchScreen('home-screen');
        }

        function renderDocs(filter = "") {
            const container = document.getElementById('doc-container');
            container.innerHTML = "";
            const filtered = documents.filter(d => d.name.toLowerCase().includes(filter.toLowerCase()));
            
            if (filtered.length === 0) {
                container.innerHTML = '<p style="text-align:center; margin-top:50px; color:#aaa;">कोई फाइल नहीं मिली।</p>';
                return;
            }

            filtered.forEach(doc => {
                const div = document.createElement('div');
                div.className = 'doc-item';
                div.innerHTML = `
                    <div class="doc-thumb"><img src="${doc.img}"></div>
                    <div class="doc-info"><h4>${doc.name}</h4><p>${doc.date}</p></div>
                    <i class="fas fa-download" onclick="exportPDF(${doc.id})" style="color:var(--primary); padding:10px;"></i>
                `;
                container.appendChild(div);
            });
        }

        function toggleSearch() {
            const box = document.getElementById('search-container');
            box.style.display = box.style.display === 'block' ? 'none' : 'block';
        }

        function searchDocs(val) { renderDocs(val); }

        function exportPDF(id) {
            const doc = documents.find(d => d.id === id);
            const { jsPDF } = window.jspdf;
            const pdf = new jsPDF();
            pdf.addImage(doc.img, 'JPEG', 10, 10, 190, 250);
            pdf.save(doc.name + ".pdf");
        }

        renderDocs();
    </script>
</body>
</html>

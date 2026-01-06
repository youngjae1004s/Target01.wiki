<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <title>관리자 실시간 관제 모니터 (무료지도)</title>
    <script src="https://www.gstatic.com/firebasejs/8.10.0/firebase-app.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.0/firebase-database.js"></script>
    <link rel="stylesheet" href="https://unpkg.com/leaflet/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet/dist/leaflet.js"></script>
    
    <style>
        body { display: flex; height: 100vh; margin: 0; font-family: 'Malgun Gothic', sans-serif; overflow: hidden; }
        /* 사이드바 스타일 */
        #side { width: 350px; background: #2c3e50; color: white; display: flex; flex-direction: column; z-index: 1000; }
        .tabs { display: flex; background: #34495e; cursor: pointer; }
        .tab { flex: 1; padding: 15px; text-align: center; border-bottom: 3px solid transparent; transition: 0.3s; }
        .tab:hover { background: #1a252f; }
        .tab.active { border-bottom: 3px solid #3498db; background: #1a252f; }
        #list { flex: 1; overflow-y: auto; padding: 15px; background: #34495e; }
        .car-card { background: white; color: #333; margin-bottom: 10px; padding: 12px; border-radius: 8px; box-shadow: 0 2px 5px rgba(0,0,0,0.2); }
        .status-on { color: #27ae60; font-weight: bold; }
        /* 지도 영역 */
        #map { flex: 1; background: #eee; }
    </style>
</head>
<body>

<div id="side">
    <div style="padding: 20px; background: #1abc9c;"><h2 style="margin:0;">실시간 위치 관제</h2></div>
    <div class="tabs">
        <div id="tab-all" class="tab active" onclick="filterTask('all')">전체</div>
        <div id="tab-1" class="tab" onclick="filterTask('1')">1업무</div>
        <div id="tab-2" class="tab" onclick="filterTask('2')">2업무</div>
    </div>
    <div id="list">
        </div>
</div>
<div id="map"></div>

<script>
    // 1. Firebase 설정 (제공해주신 정보 입력)
    const firebaseConfig = {
        apiKey: "AIzaSyBX2ieZnauY9diJgbIFJWLqnyvxoj9V-mU",
        authDomain: "planning-with-ai-375ee.firebaseapp.com",
        projectId: "planning-with-ai-375ee",
        databaseURL: "https://planning-with-ai-375ee-default-rtdb.firebaseio.com", // 주소 확인 필수
        storageBucket: "planning-with-ai-375ee.firebasestorage.app",
        messagingSenderId: "910018296712",
        appId: "1:910018296712:web:f708bcde9467a2ffea583d"
    };
    firebase.initializeApp(firebaseConfig);
    const db = firebase.database();

    // 2. 오픈소스 지도 초기화 (Key 없이 작동)
    const map = L.map('map').setView([37.5665, 126.9780], 13);
    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
        attribution: '© OpenStreetMap contributors'
    }).addTo(map);

    const markers = {}; // 차량별 마커 관리
    let currentFilter = 'all';

    // 3. 실시간 데이터 수신 및 UI 업데이트
    db.ref('locations').on('value', (snapshot) => {
        const data = snapshot.val();
        const listDiv = document.getElementById('list');
        listDiv.innerHTML = ''; 

        if (!data) return;

        for (let id in data) {
            const user = data[id];
            
            // 필터링 적용 (전체 혹은 업무번호 일치 시)
            if (currentFilter !== 'all' && user.task !== currentFilter) {
                if(markers[id]) map.removeLayer(markers[id]); // 필터링 시 지도에서 숨김
                continue;
            }

            // 리스트 추가
            const card = `<div class="car-card">
                <span class="status-on">● 운행중</span><br>
                <b>번호: ${user.carInfo}</b><br>
                <small>업무구분: ${user.task}업무</small>
            </div>`;
            listDiv.innerHTML += card;

            // 지도 마커 업데이트
            if (markers[id]) {
                markers[id].setLatLng([user.lat, user.lng]);
            } else {
                markers[id] = L.marker([user.lat, user.lng]).addTo(map)
                              .bindPopup(`<b>${user.carInfo}</b><br>${user.task}업무`);
            }
        }
    });

    // 업무 필터링 함수
    function filterTask(task) {
        currentFilter = task;
        // 탭 UI 변경
        document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
        document.getElementById('tab-' + task).classList.add('active');
        // 필터링된 리스트/지도 갱신을 위해 데이터 재수신 유도(Firebase 특성상 자동 갱신됨)
    }
</script>
</body>
</html>
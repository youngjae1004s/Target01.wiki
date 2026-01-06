<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>업무 지원 접속</title>
    <script src="https://www.gstatic.com/firebasejs/8.10.0/firebase-app.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.0/firebase-database.js"></script>
    <style>
        body { padding: 30px; font-family: sans-serif; text-align: center; background: #f9f9f9; }
        .container { max-width: 400px; margin: auto; background: white; padding: 20px; border-radius: 15px; box-shadow: 0 4px 10px rgba(0,0,0,0.1); }
        input { width: 100%; padding: 15px; margin: 15px 0; font-size: 1.1rem; border: 1px solid #ddd; border-radius: 8px; box-sizing: border-box; }
        button { width: 100%; padding: 18px; font-size: 1.2rem; border: none; border-radius: 10px; margin-top: 10px; font-weight: bold; cursor: pointer; }
        .btn-start { background: #2ecc71; color: white; }
        .btn-stop { background: #e74c3c; color: white; }
        .btn-data { background: #3498db; color: white; width: 48%; font-size: 1rem; }
    </style>
</head>
<body>
    <div class="container">
        <h2>위치 정보 공유</h2>
        <p style="color:#666;">차량번호와 성함을 입력해주세요.</p>
        <input type="text" id="carInfo" placeholder="예: 12가3456 홍길동">
        
        <button id="startBtn" class="btn-start" onclick="toggleShare(true)">위치 전송 시작</button>
        <button id="stopBtn" class="btn-stop" onclick="toggleShare(false)" style="display:none;">접속 차단 (종료)</button>

        <div style="display:flex; justify-content: space-between; margin-top: 20px;">
            <button class="btn-data" onclick="alert('카메라 앱을 호출합니다.')">📷 사진</button>
            <button class="btn-data" onclick="alert('음성 녹음을 시작합니다.')">🎤 음성</button>
        </div>
        <p id="msg" style="margin-top:20px; color:#2980b9; font-weight:bold;"></p>
    </div>

<script>
    // Firebase 설정 (관리자와 동일)
    const firebaseConfig = {
        apiKey: "AIzaSyBX2ieZnauY9diJgbIFJWLqnyvxoj9V-mU",
        authDomain: "planning-with-ai-375ee.firebaseapp.com",
        projectId: "planning-with-ai-375ee",
        databaseURL: "https://planning-with-ai-375ee-default-rtdb.firebaseio.com",
        storageBucket: "planning-with-ai-375ee.firebasestorage.app",
        messagingSenderId: "910018296712",
        appId: "1:910018296712:web:f708bcde9467a2ffea583d"
    };
    firebase.initializeApp(firebaseConfig);
    const db = firebase.database();

    let watchId = null;
    let userId = Date.now(); 
    const urlParams = new URLSearchParams(window.location.search);
    const myTask = urlParams.get('task') || "1"; // URL에 ?task=2 가 없으면 기본 1로 설정

    function toggleShare(isStart) {
        const info = document.getElementById('carInfo').value;
        if (isStart) {
            if (!info) return alert("정보를 입력해주세요.");
            
            if (navigator.geolocation) {
                document.getElementById('msg').innerText = "📍 실시간 위치 전송중...";
                watchId = navigator.geolocation.watchPosition(pos => {
                    db.ref('locations/' + userId).set({
                        carInfo: info,
                        lat: pos.coords.latitude,
                        lng: pos.coords.longitude,
                        task: myTask,
                        timestamp: Date.now()
                    });
                }, err => {
                    alert("GPS를 사용할 수 없습니다. 권한을 허용해주세요.");
                }, { enableHighAccuracy: true });

                document.getElementById('startBtn').style.display = 'none';
                document.getElementById('stopBtn').style.display = 'block';
            }
        } else {
            navigator.geolocation.clearWatch(watchId);
            db.ref('locations/' + userId).remove(); // DB에서 내 정보 삭제
            alert("공유가 종료되었습니다.");
            location.reload();
        }
    }
</script>
</body>
</html>
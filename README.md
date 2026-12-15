# grammer-arena
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <title>우당탕 영문법 아레나 3D</title>
  <style>
    body { margin: 0; overflow: hidden; font-family: 'Malgun Gothic', sans-serif; background: #1a1a2e; color: white; }
    #lobby { position: absolute; inset: 0; background: linear-gradient(135deg, #16213e, #0f3460); display: flex; flex-direction: column; align-items: center; justify-content: center; z-index: 20; }
    .lobby-box { background: rgba(0,0,0,0.65); padding: 35px; border-radius: 16px; text-align: center; width: 340px; border: 2px solid #e94560; }
    .lobby-box input { width: 90%; padding: 12px; margin: 8px 0; border-radius: 8px; border: none; font-size: 16px; text-align: center; }
    .btn-primary { width: 98%; padding: 14px; margin-top: 10px; font-size: 17px; font-weight: bold; background: #e94560; color: white; border: none; border-radius: 8px; cursor: pointer; }
    .btn-secondary { width: 98%; padding: 12px; margin-top: 8px; font-size: 15px; font-weight: bold; background: #00adb5; color: white; border: none; border-radius: 8px; cursor: pointer; }
    #hud { display: none; position: absolute; top: 15px; left: 15px; background: rgba(0,0,0,0.65); padding: 15px; border-radius: 10px; }
    #quiz-btn { display: none; position: absolute; bottom: 20px; left: 50%; transform: translateX(-50%); padding: 14px 28px; font-size: 17px; font-weight: bold; background: #e94560; color: #fff; border: none; border-radius: 8px; cursor: pointer; }
    #quiz-modal { display: none; position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); width: 430px; background: #16213e; padding: 25px; border-radius: 12px; border: 2px solid #e94560; box-shadow: 0 0 25px rgba(0,0,0,0.85); z-index: 10; }
    .choice-btn { display: block; width: 100%; margin: 8px 0; padding: 12px; font-size: 15px; text-align: left; background: #0f3460; color: white; border: 1px solid #e94560; border-radius: 6px; cursor: pointer; }
    .choice-btn:hover { background: #e94560; font-weight: bold; }
  </style>
</head>
<body>
  <div id="lobby">
    <div class="lobby-box">
      <h1 style="margin-top:0; color:#ff9a9e;">⚔️ 우당탕 영문법 아레나</h1>
      <p style="color:#ccc; font-size:14px;">중3 영어 문법 퀴즈 3D 배틀</p>
      <input type="text" id="player-name" placeholder="내 닉네임 입력 (예: 홍길동)" maxlength="10" />
      <input type="text" id="room-input" placeholder="방 번호 4자리 (예: 6351)" maxlength="4" />
      <button class="btn-primary" onclick="enterGame(false)">🚩 방 번호로 입장하기</button>
      <button class="btn-secondary" onclick="enterGame(true)">✨ 새 방 만들기 (랜덤 번호)</button>
    </div>
  </div>

  <div id="hud">
    <div>🚩 방 번호: <strong id="room-display" style="color:#ffeb3b; font-size:18px;"></strong></div>
    <div>👤 이름: <strong id="name-display"></strong></div>
    <div>❤️ 체력: <strong id="hp-display">100</strong> / 100</div>
    <div>⚡ 기력: <strong id="mp-display">5</strong>발</div>
    <div style="margin-top:8px; font-size:13px; color:#ddd;">WASD: 이동 | Space: 검기 발사 | T: 영어 퀴즈</div>
  </div>

  <button id="quiz-btn" onclick="openQuiz()">📘 [T] 중3 문법 퀴즈 풀고 회복/충전</button>

  <div id="quiz-modal">
    <h3 id="q-category" style="color:#ff9a9e; margin-top:0;">중3 핵심 문법</h3>
    <p id="q-text" style="font-size:17px; line-height:1.5;"></p>
    <div id="q-choices"></div>
    <p id="q-feedback" style="font-weight:bold; margin-top:10px;"></p>
  </div>

  <script src="/socket.io/socket.io.js"></script>
  <script src="https://cloudflare.com"></script>
  <script>
    const grammarQuizzes = [
      { cat: "관계대명사 what", q: "빈칸에 알맞은 말은? <br><b>_____ surprised me most was his honesty.</b>", choices: ["That", "What", "Which", "Who"], ans: 1 },
      { cat: "가정법 과거", q: "어법상 알맞은 형태는? <br><b>If I _____ enough money, I would buy that bike.</b>", choices: ["have", "had", "will have", "having"], ans: 1 },
      { cat: "현재완료 (계속)", q: "빈칸에 알맞은 말은? <br><b>We have lived in Seoul _____ ten years.</b>", choices: ["since", "for", "during", "ago"], ans: 1 },
      { cat: "분사구문", q: "빈칸에 알맞은 형태는? <br><b>_____ tired, she went to bed early.</b>", choices: ["Feel", "Felt", "Feeling", "To feel"], ans: 2 },
      { cat: "간접의문문 어순", q: "빈칸에 알맞은 어순은? <br><b>Do you know ________________?</b>", choices: ["where does he live", "where he lives", "where lives he", "he lives where"], ans: 1 },
      { cat: "지각동사", q: "어법상 올바른 것은? <br><b>I saw him _____ the street yesterday.</b>", choices: ["to cross", "crossed", "crossing", "crosses"], ans: 2 }
    ];

    const urlParams = new URLSearchParams(window.location.search);
    if (urlParams.get('code')) {
      document.getElementById('room-input').value = urlParams.get('code');
    }

    const socket = io();
    let roomCode = '';
    let myHp = 100;
    let myMp = 5;
    let isQuizOpen = false;
    let isGameStarted = false;

    function enterGame(createNew) {
      const nameVal = document.getElementById('player-name').value.trim() || '전사';
      let codeVal = document.getElementById('room-input').value.trim();

      if (createNew || !codeVal) {
        codeVal = Math.floor(1000 + Math.random() * 9000).toString();
      }

      roomCode = codeVal;
      window.history.replaceState({}, '', `?code=${roomCode}`);

      document.getElementById('lobby').style.display = 'none';
      document.getElementById('hud').style.display = 'block';
      document.getElementById('quiz-btn').style.display = 'block';
      document.getElementById('room-display').innerText = roomCode;
      document.getElementById('name-display').innerText = nameVal;

      socket.emit('joinRoom', { roomCode, name: nameVal });
      isGameStarted = true;
    }

    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb);
    const camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 1000);
    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    document.body.appendChild(renderer.domElement);

    const light = new THREE.DirectionalLight(0xffffff, 1.1);
    light.position.set(15, 25, 15);
    scene.add(light);
    scene.add(new THREE.AmbientLight(0x555555));

    const ground = new THREE.Mesh(new THREE.PlaneGeometry(70, 70), new THREE.MeshStandardMaterial({ color: 0x3b7a57 }));
    ground.rotation.x = -Math.PI / 2;
    scene.add(ground);

    function createHumanMesh(shirtColor) {
      const group = new THREE.Group();
      const head = new THREE.Mesh(new THREE.BoxGeometry(0.8, 0.8, 0.8), new THREE.MeshStandardMaterial({ color: 0xffcc99 }));
      head.position.y = 2.6;
      const body = new THREE.Mesh(new THREE.BoxGeometry(1.0, 1.2, 0.5), new THREE.MeshStandardMaterial({ color: shirtColor }));
      body.position.y = 1.6;
      const leftArm = new THREE.Mesh(new THREE.BoxGeometry(0.35, 1.0, 0.35), new THREE.MeshStandardMaterial({ color: 0xffcc99 }));
      leftArm.position.set(-0.7, 1.6, 0);

      const rightArmGroup = new THREE.Group();
      rightArmGroup.position.set(0.7, 2.0, 0);
      const rightArm = new THREE.Mesh(new THREE.BoxGeometry(0.35, 1.0, 0.35), new THREE.MeshStandardMaterial({ color: 0xffcc99 }));
      rightArm.position.y = -0.4;
      const sword = new THREE.Mesh(new THREE.BoxGeometry(0.12, 0.12, 1.6), new THREE.MeshStandardMaterial({ color: 0xe0e0e0 }));
      sword.position.set(0, -0.8, 0.7);
      rightArmGroup.add(rightArm, sword);

      const leftLeg = new THREE.Mesh(new THREE.BoxGeometry(0.4, 1.0, 0.4), new THREE.MeshStandardMaterial({ color: 0x222233 }));
      leftLeg.position.set(-0.28, 0.5, 0);
      const rightLeg = new THREE.Mesh(new THREE.BoxGeometry(0.4, 1.0, 0.4), new THREE.MeshStandardMaterial({ color: 0x222233 }));
      rightLeg.position.set(0.28, 0.5, 0);

      group.add(head, body, leftArm, rightArmGroup, leftLeg, rightLeg);
      group.userData = { leftLeg, rightLeg, leftArm, rightArmGroup, walkTime: 0, swingTime: 0 };
      return group;
    }

    const playersMesh = {};
    const slashes = [];

    socket.on('initPlayers', (players) => {
      for (let id in players) {
        const p = players[id];
        const mesh = createHumanMesh(p.color);
        mesh.position.set(p.x, 0, p.z);
        scene.add(mesh);
        playersMesh[id] = mesh;
      }
    });

    socket.on('playerJoined', (p) => {
      const mesh = createHumanMesh(p.color);
      mesh.position.set(p.x, 0, p.z);
      scene.add(mesh);
      playersMesh[p.id] = mesh;
    });

    socket.on('playerMoved', (data) => {
      const target = playersMesh[data.id];
      if (target) {
        target.position.set(data.x, 0, data.z);
        target.rotation.y = data.rot;
        target.userData.walkTime += 0.25;
      }
    });

    socket.on('playerLeft', (id) => {
      if (playersMesh[id]) { scene.remove(playersMesh[id]); delete playersMesh[id]; }
    });

    socket.on('hpUpdated', ({ id, hp }) => {
      if (id === socket.id) {
        myHp = hp;
        document.getElementById('hp-display').innerText = myHp;
        if (myHp <= 0) alert('쓰러졌습니다! T키를 눌러 중3 문법 퀴즈를 풀고 부활하세요!');
      }
    });

    function spawnSlash(x, z, rot, owner) {
      if (playersMesh[owner]) playersMesh[owner].userData.swingTime = 10;
      const slash = new THREE.Mesh(new THREE.BoxGeometry(1.4, 0.2, 0.4), new THREE.MeshBasicMaterial({ color: 0x00ffff }));
      slash.position.set(x, 1.5, z);
      slash.rotation.y = rot;
      slash.userData = { rot, owner, life: 45 };
      scene.add(slash);
      slashes.push(slash);
    }

    socket.on('playerAttacked', (data) => spawnSlash(data.x, data.z, data.rot, data.owner));

    const keys = {};
    window.addEventListener('keydown', (e) => {
      if (!isGameStarted) return;
      keys[e.code] = true;
      if (e.code === 'KeyT' && !isQuizOpen) openQuiz();
      if (e.code === 'Space' && !isQuizOpen && myMp > 0 && myHp > 0 && playersMesh[socket.id]) {
        myMp--;
        document.getElementById('mp-display').innerText = myMp;
        const me = playersMesh[socket.id];

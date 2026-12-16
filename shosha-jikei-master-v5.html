<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>字形マスター｜中学書写 AI字形分析アプリ</title>
  <style>
    :root {
      --primary: #2c5e4f;
      --primary-light: #e8f1ee;
      --accent: #d96b43;
      --bg: #f7f6f2;
      --card: #ffffff;
      --text: #2b2b2b;
      --border: #dcdad3;
    }
    * { box-sizing: border-box; font-family: "Hiragino Kaku Gothic ProN", "Yu Gothic", sans-serif; }
    body { margin: 0; padding: 0; background: var(--bg); color: var(--text); }
    header { background: var(--primary); color: #fff; padding: 14px 20px; text-align: center; }
    header h1 { margin: 0; font-size: 1.25rem; letter-spacing: 0.05em; }
    header p { margin: 4px 0 0; font-size: 0.8rem; opacity: 0.9; }
    .container { max-width: 800px; margin: 0 auto; padding: 16px; }
    
    .tabs { display: flex; gap: 8px; margin-bottom: 16px; }
    .tab-btn {
      flex: 1; padding: 12px; border: none; border-radius: 8px;
      background: #e0ded7; color: var(--text); font-weight: bold; cursor: pointer; font-size: 0.95rem;
    }
    .tab-btn.active { background: var(--primary); color: #fff; }
    .tab-content { display: none; }
    .tab-content.active { display: block; }

    .card {
      background: var(--card); border-radius: 12px; padding: 18px;
      margin-bottom: 16px; box-shadow: 0 2px 6px rgba(0,0,0,0.06); border: 1px solid var(--border);
    }
    .card h2 { margin-top: 0; font-size: 1.05rem; border-left: 4px solid var(--primary); padding-left: 10px; }

    .step-badge {
      display: inline-block; background: var(--primary); color: #fff;
      font-size: 0.75rem; padding: 2px 8px; border-radius: 4px; margin-right: 6px;
    }

    input[type="text"], select {
      width: 100%; padding: 10px; border: 1px solid var(--border); border-radius: 6px; font-size: 1rem; margin-bottom: 10px;
    }
    .file-box {
      border: 2px dashed var(--primary);
      background: var(--primary-light);
      border-radius: 10px;
      padding: 14px;
      margin-bottom: 10px;
    }
    .file-box label {
      display: block;
      font-weight: bold;
      color: var(--primary);
      margin-bottom: 6px;
      font-size: 0.95rem;
    }
    .file-box input[type="file"] {
      width: 100%;
      font-size: 0.95rem;
    }

    .btn {
      display: inline-block; width: 100%; padding: 12px; border: none; border-radius: 8px;
      background: var(--primary); color: #fff; font-size: 1rem; font-weight: bold; cursor: pointer; text-align: center;
    }
    .btn:hover { opacity: 0.92; }
    .btn-accent { background: var(--accent); }
    .btn-outline { background: #fff; color: var(--primary); border: 2px solid var(--primary); }
    .btn-small { padding: 6px 12px; font-size: 0.85rem; width: auto; }

    .status-msg {
      margin-top: 8px; padding: 8px 12px; border-radius: 6px;
      background: #eef3f1; color: #1f4439; font-size: 0.85rem; display: none;
      word-break: break-all;
    }

    .camera-wrapper {
      position: relative; width: 100%; max-width: 360px; aspect-ratio: 1 / 1;
      margin: 12px auto; background: #000; border-radius: 8px; overflow: hidden;
    }
    #video { width: 100%; height: 100%; object-fit: cover; }
    #guideOverlay {
      position: absolute; top: 0; left: 0; width: 100%; height: 100%;
      pointer-events: none; opacity: 0.35; object-fit: contain;
    }
    .grid-lines {
      position: absolute; top: 0; left: 0; width: 100%; height: 100%;
      pointer-events: none; border: 2px solid rgba(255,255,255,0.7);
      background-image:
        linear-gradient(to right, rgba(255,255,255,0.4) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(255,255,255,0.4) 1px, transparent 1px);
      background-size: 33.33% 33.33%;
    }

    .result-box { display: none; }
    .score-display {
      text-align: center; padding: 16px; background: var(--primary-light); border-radius: 10px; margin-bottom: 16px;
    }
    .score-num { font-size: 2.8rem; font-weight: bold; color: var(--primary); line-height: 1.1; }
    .compare-grid { display: flex; gap: 12px; justify-content: center; margin: 14px 0; flex-wrap: wrap; }
    .compare-item { text-align: center; }
    .compare-item canvas { border: 1px solid var(--border); border-radius: 6px; background: #fff; width: 140px; height: 140px; }
    .compare-item span { display: block; font-size: 0.8rem; margin-top: 4px; color: #555; }

    .advice-list { background: #fff9f5; border: 1px solid #f2d5c4; border-radius: 8px; padding: 14px; }
    .advice-list h3 { margin: 0 0 8px; font-size: 0.95rem; color: var(--accent); }
    .advice-list ul { margin: 0; padding-left: 20px; }
    .advice-list li { margin-bottom: 6px; line-height: 1.5; font-size: 0.95rem; }

    .slider-box { margin: 10px 0; font-size: 0.85rem; }
    .slider-box input { width: 100%; }

    .log-item {
      display: flex; gap: 12px; border-bottom: 1px solid var(--border); padding: 12px 0; align-items: flex-start;
    }
    .log-item:last-child { border-bottom: none; }
    .log-thumb { width: 72px; height: 72px; border: 1px solid var(--border); border-radius: 6px; object-fit: contain; background: #fff; }
    .log-info { flex: 1; }
    .log-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 4px; }
    .log-title { font-weight: bold; font-size: 1rem; }
    .log-score { font-weight: bold; color: var(--primary); font-size: 1.1rem; }
    .log-date { font-size: 0.75rem; color: #777; }
    .log-advice { font-size: 0.85rem; margin: 6px 0 0; color: #444; background: #f4f4f4; padding: 6px 10px; border-radius: 6px; }
  </style>
</head>
<body>

<header>
  <h1>字形マスター（書写学習アプリ）</h1>
  <p>お手本との「字形」の一致率を分析し、バランスの整え方をアドバイスします</p>
</header>

<div class="container">
  <div class="tabs">
    <button class="tab-btn active" onclick="switchTab('practice')">練習・字形診断</button>
    <button class="tab-btn" onclick="switchTab('logs')">学習の記録（ログ）</button>
  </div>

  <div id="tab-practice" class="tab-content active">
    <div class="card">
      <h2><span class="step-badge">STEP 1</span>お手本を用意する</h2>
      <label style="font-size:0.85rem; display:block; margin-bottom:4px;">練習する文字（課題名）</label>
      <input type="text" id="charName" placeholder="例：天地、平和、行書「光」など" value="青春">
      
      <div class="file-box">
        <label for="exemplarInput">お手本画像を選択（写真ライブラリ・ファイル）</label>
        <input type="file" id="exemplarInput" accept="image/*">
      </div>
      <div style="font-size:0.8rem; color:#666;">※白い紙に黒い文字が書かれた画像を選んでください（未選択時はサンプル文字「永」を使用します）。</div>
      <div id="exemplarStatus" class="status-msg"></div>
      <div style="text-align:center; margin-top:10px;">
        <canvas id="exemplarPreview" width="120" height="120" style="border:1px solid #ccc; border-radius:6px;"></canvas>
      </div>
    </div>

    <div class="card">
      <h2><span class="step-badge">STEP 2</span>自分の作品を撮影・選択する</h2>
      <p style="font-size:0.85rem; color:#555; margin-top:0;">
        下の「ファイルを選択」をタップすると、<strong>カメラで撮影</strong>または<strong>写真ライブラリから選択</strong>ができます。
      </p>
      
      <div class="file-box">
        <label for="userPhotoInput">書いた作品の写真を選ぶ（またはカメラで撮る）</label>
        <input type="file" id="userPhotoInput" accept="image/*">
      </div>

      <div id="userPhotoStatus" class="status-msg"></div>

      <div style="margin-top:10px; display:flex; gap:8px; flex-wrap:wrap;">
        <button type="button" class="btn btn-outline btn-small" onclick="startCamera()">（HTTPS環境用）画面内カメラを起動する</button>
        <button type="button" class="btn btn-accent btn-small" onclick="runDiagnosisNow()">選択済みの写真で診断する</button>
      </div>

      <div class="camera-wrapper" id="cameraBox" style="display:none;">
        <video id="video" autoplay playsinline></video>
        <img id="guideOverlay" alt="お手本ガイド">
        <div class="grid-lines"></div>
      </div>
      <button type="button" class="btn btn-accent" id="captureBtn" style="display:none; margin-bottom:10px;" onclick="capturePhoto()">この位置で撮影して診断する</button>

      <div class="slider-box" id="thresholdControl" style="display:none;">
        <label>文字の抽出感度（紙の影が黒く反応する場合は左へ調整）：<span id="threshVal">120</span></label>
        <input type="range" id="thresholdSlider" min="50" max="200" value="120" oninput="reanalyze()">
      </div>
    </div>

    <div class="card result-box" id="resultBox">
      <h2><span class="step-badge">STEP 3</span>字形診断の結果</h2>
      
      <div class="score-display">
        <div style="font-size:0.9rem; color:#555;">お手本との字形一致率</div>
        <div class="score-num"><span id="matchScore">0</span><span style="font-size:1.3rem;">%</span></div>
      </div>

      <div class="compare-grid">
        <div class="compare-item">
          <canvas id="normExemplarCanvas" width="120" height="120"></canvas>
          <span>お手本（正規化）</span>
        </div>
        <div class="compare-item">
          <canvas id="normUserCanvas" width="120" height="120"></canvas>
          <span>あなたの字（正規化）</span>
        </div>
        <div class="compare-item">
          <canvas id="overlayDiffCanvas" width="120" height="120"></canvas>
          <span>重ね合わせ比較<br><small>(黒:一致 / 赤:不足 / 青:はみ出し)</small></span>
        </div>
      </div>

      <div class="advice-list">
        <h3>字形を良くするための具体的アドバイス</h3>
        <ul id="adviceList"></ul>
      </div>

      <div style="margin-top:16px;">
        <button type="button" class="btn" onclick="saveLog()">この結果を学習ログに保存する</button>
      </div>
    </div>
  </div>

  <div id="tab-logs" class="tab-content">
    <div class="card">
      <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px;">
        <h2 style="margin:0;">これまでの学習記録</h2>
        <select id="filterChar" style="width:auto; margin:0; padding:6px;" onchange="renderLogs()">
          <option value="ALL">すべての文字</option>
        </select>
      </div>
      <div id="logListContainer">
        <p style="color:#777; font-size:0.9rem;">まだ記録がありません。「練習・字形診断」から結果を保存してください。</p>
      </div>
      <div style="margin-top:16px; text-align:right;">
        <button type="button" class="btn btn-outline btn-small" onclick="exportCSV()">CSVで書き出す</button>
        <button type="button" class="btn btn-outline btn-small" style="color:#c0392b; border-color:#c0392b;" onclick="clearLogs()">履歴を全削除</button>
      </div>
    </div>
  </div>
</div>

<script>
  const SIZE = 120;
  let exemplarBinary = null;
  let exemplarAspect = 1.0;
  let lastUserImage = null;
  let currentResult = null;
  let stream = null;
  let lastExemplarFileSig = '';
  let lastUserFileSig = '';

  window.addEventListener('error', (event) => {
    const msg = `画面エラー: ${event.message || '不明なエラー'}`;
    showStatus('userPhotoStatus', msg, true);
    showStatus('exemplarStatus', msg, true);
  });

  function initApp() {
    createDefaultExemplar();
    renderLogs();
    setupFileListeners();
    setInterval(pollFileInputs, 400);
  }

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', initApp);
  } else {
    initApp();
  }

  function showStatus(id, text, isError) {
    const el = document.getElementById(id);
    if (!el) return;
    el.style.display = 'block';
    el.style.background = isError ? '#fdecea' : '#eef3f1';
    el.style.color = isError ? '#9b2c2c' : '#1f4439';
    el.textContent = text;
  }

  function createDefaultExemplar() {
    const canvas = document.getElementById('exemplarPreview');
    const ctx = canvas.getContext('2d');
    ctx.fillStyle = '#ffffff';
    ctx.fillRect(0, 0, SIZE, SIZE);
    ctx.fillStyle = '#000000';
    ctx.font = 'bold 96px "Yu Mincho", "Hiragino Mincho ProN", serif';
    ctx.textAlign = 'center';
    ctx.textBaseline = 'middle';
    ctx.fillText('永', SIZE / 2, SIZE / 2 + 4);
    
    const processed = processImageToNormalizedBinary(canvas, 130);
    exemplarBinary = processed.binary;
    exemplarAspect = processed.aspect;
    updateGuideOverlay();
  }

  function switchTab(tabName) {
    document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
    document.querySelectorAll('.tab-content').forEach(c => c.classList.remove('active'));
    if (tabName === 'practice') {
      document.querySelectorAll('.tab-btn')[0].classList.add('active');
      document.getElementById('tab-practice').classList.add('active');
    } else {
      document.querySelectorAll('.tab-btn')[1].classList.add('active');
      document.getElementById('tab-logs').classList.add('active');
      renderLogs();
    }
  }

  function loadImageFromFile(file, onSuccess, statusId) {
    if (!file) return;
    const finishWithImage = (img) => {
      try {
        onSuccess(img);
      } catch (e) {
        showStatus(statusId, '画像処理中にエラーが発生しました: ' + (e.message || e), true);
      }
    };

    const tryObjectUrl = () => {
      try {
        const url = URL.createObjectURL(file);
        const img = new Image();
        img.onload = () => {
          finishWithImage(img);
          setTimeout(() => URL.revokeObjectURL(url), 2000);
        };
        img.onerror = () => {
          URL.revokeObjectURL(url);
          tryDataUrl();
        };
        img.src = url;
      } catch (e) {
        tryDataUrl();
      }
    };

    const tryDataUrl = () => {
      try {
        const reader = new FileReader();
        reader.onload = (ev) => {
          const img = new Image();
          img.onload = () => finishWithImage(img);
          img.onerror = () => showStatus(statusId, '画像を読み込めませんでした。別の画像をお試しください。', true);
          img.src = ev.target.result;
        };
        reader.onerror = () => showStatus(statusId, 'ファイルの読み込みに失敗しました。', true);
        reader.readAsDataURL(file);
      } catch (e) {
        showStatus(statusId, 'ファイルを読み込めませんでした。', true);
      }
    };

    tryObjectUrl();
  }

  function handleExemplarFile(file) {
    if (!file) return;
    showStatus('exemplarStatus', `「${file.name}」を読み込み中...`, false);
    loadImageFromFile(file, (img) => {
      const processed = processImageToNormalizedBinary(img, 130);
      exemplarBinary = processed.binary;
      exemplarAspect = processed.aspect;
      drawBinaryToCanvas(exemplarBinary, document.getElementById('exemplarPreview'));
      updateGuideOverlay();
      showStatus('exemplarStatus', `お手本「${file.name}」を読み込みました。`, false);
      if (lastUserImage) {
        analyzeUserImage();
      }
    }, 'exemplarStatus');
  }

  function handleUserPhotoFile(file) {
    if (!file) return;
    showStatus('userPhotoStatus', `「${file.name}」を読み込み中...`, false);
    loadImageFromFile(file, (img) => {
      lastUserImage = img;
      document.getElementById('thresholdControl').style.display = 'block';
      showStatus('userPhotoStatus', `写真「${file.name}」を読み込みました。診断結果を表示します。`, false);
      analyzeUserImage();
    }, 'userPhotoStatus');
  }

  function pollFileInputs() {
    const exInput = document.getElementById('exemplarInput');
    if (exInput && exInput.files && exInput.files[0]) {
      const f = exInput.files[0];
      const sig = `${f.name}_${f.size}_${f.lastModified || 0}`;
      if (sig !== lastExemplarFileSig) {
        lastExemplarFileSig = sig;
        handleExemplarFile(f);
      }
    }

    const usrInput = document.getElementById('userPhotoInput');
    if (usrInput && usrInput.files && usrInput.files[0]) {
      const f = usrInput.files[0];
      const sig = `${f.name}_${f.size}_${f.lastModified || 0}`;
      if (sig !== lastUserFileSig) {
        lastUserFileSig = sig;
        handleUserPhotoFile(f);
      }
    }
  }

  function runDiagnosisNow() {
    pollFileInputs();
    const exInput = document.getElementById('exemplarInput');
    if (exInput && exInput.files && exInput.files[0]) {
      handleExemplarFile(exInput.files[0]);
    }
    const usrInput = document.getElementById('userPhotoInput');
    if (usrInput && usrInput.files && usrInput.files[0]) {
      handleUserPhotoFile(usrInput.files[0]);
      return;
    }
    if (lastUserImage) {
      document.getElementById('thresholdControl').style.display = 'block';
      analyzeUserImage();
    } else {
      showStatus('userPhotoStatus', 'まだ写真ファイルが選択されていません。「ファイルを選択」から写真を選んでから押してください。', true);
    }
  }

  function setupFileListeners() {
    const exInput = document.getElementById('exemplarInput');
    const usrInput = document.getElementById('userPhotoInput');

    if (exInput && !exInput.dataset.bound) {
      exInput.dataset.bound = '1';
      const onExChange = (e) => {
        if (e.target.files && e.target.files[0]) {
          const f = e.target.files[0];
          lastExemplarFileSig = `${f.name}_${f.size}_${f.lastModified || 0}`;
          handleExemplarFile(f);
        }
      };
      exInput.addEventListener('change', onExChange);
      exInput.addEventListener('input', onExChange);
    }

    if (usrInput && !usrInput.dataset.bound) {
      usrInput.dataset.bound = '1';
      const onUsrChange = (e) => {
        if (e.target.files && e.target.files[0]) {
          const f = e.target.files[0];
          lastUserFileSig = `${f.name}_${f.size}_${f.lastModified || 0}`;
          handleUserPhotoFile(f);
        }
      };
      usrInput.addEventListener('change', onUsrChange);
      usrInput.addEventListener('input', onUsrChange);
    }
  }

  function updateGuideOverlay() {
    const previewCanvas = document.getElementById('exemplarPreview');
    document.getElementById('guideOverlay').src = previewCanvas.toDataURL();
  }

  async function startCamera() {
    try {
      if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
        throw new Error('getUserMedia unavailable');
      }
      stream = await navigator.mediaDevices.getUserMedia({
        video: { facingMode: 'environment' }, audio: false
      });
      const video = document.getElementById('video');
      video.srcObject = stream;
      document.getElementById('cameraBox').style.display = 'block';
      document.getElementById('captureBtn').style.display = 'block';
      showStatus('userPhotoStatus', 'カメラを起動しました。枠内に文字を入れて撮影してください。', false);
    } catch (err) {
      showStatus('userPhotoStatus', '画面内カメラは使えない環境のため、上の「ファイルを選択」から撮影または写真選択を行ってください。', true);
    }
  }

  function capturePhoto() {
    const video = document.getElementById('video');
    const tempCanvas = document.createElement('canvas');
    tempCanvas.width = video.videoWidth;
    tempCanvas.height = video.videoHeight;
    tempCanvas.getContext('2d').drawImage(video, 0, 0);
    
    lastUserImage = tempCanvas;
    document.getElementById('thresholdControl').style.display = 'block';
    analyzeUserImage();
  }

  function reanalyze() {
    const val = document.getElementById('thresholdSlider').value;
    document.getElementById('threshVal').innerText = val;
    if (lastUserImage) analyzeUserImage();
  }

  function processImageToNormalizedBinary(sourceElement, threshold) {
    const workSize = 300;
    const c = document.createElement('canvas');
    c.width = workSize;
    c.height = workSize;
    const ctx = c.getContext('2d');
    ctx.fillStyle = '#ffffff';
    ctx.fillRect(0, 0, workSize, workSize);

    const sw = Math.max(1, sourceElement.videoWidth || sourceElement.naturalWidth || sourceElement.width || 1);
    const sh = Math.max(1, sourceElement.videoHeight || sourceElement.naturalHeight || sourceElement.height || 1);
    const scale = Math.min(workSize / sw, workSize / sh);
    const dw = sw * scale;
    const dh = sh * scale;
    ctx.drawImage(sourceElement, (workSize - dw) / 2, (workSize - dh) / 2, dw, dh);

    const imgData = ctx.getImageData(0, 0, workSize, workSize).data;
    let minX = workSize, minY = workSize, maxX = 0, maxY = 0;
    let hasInk = false;

    const rawGrid = new Uint8Array(workSize * workSize);
    for (let y = 0; y < workSize; y++) {
      for (let x = 0; x < workSize; x++) {
        const idx = (y * workSize + x) * 4;
        const brightness = (imgData[idx] * 0.299 + imgData[idx+1] * 0.587 + imgData[idx+2] * 0.114);
        if (brightness < threshold) {
          rawGrid[y * workSize + x] = 1;
          if (x < minX) minX = x;
          if (x > maxX) maxX = x;
          if (y < minY) minY = y;
          if (y > maxY) maxY = y;
          hasInk = true;
        }
      }
    }

    if (!hasInk) {
      return { binary: new Uint8Array(SIZE * SIZE), aspect: 1.0 };
    }

    const boxW = Math.max(1, maxX - minX);
    const boxH = Math.max(1, maxY - minY);
    const aspect = boxW / boxH;

    const normCanvas = document.createElement('canvas');
    normCanvas.width = SIZE;
    normCanvas.height = SIZE;
    const nCtx = normCanvas.getContext('2d');
    nCtx.fillStyle = '#ffffff';
    nCtx.fillRect(0, 0, SIZE, SIZE);

    const binCanvas = document.createElement('canvas');
    binCanvas.width = workSize;
    binCanvas.height = workSize;
    const bCtx = binCanvas.getContext('2d');
    const bImg = bCtx.createImageData(workSize, workSize);
    for (let i = 0; i < rawGrid.length; i++) {
      const val = rawGrid[i] === 1 ? 0 : 255;
      bImg.data[i*4] = val;
      bImg.data[i*4+1] = val;
      bImg.data[i*4+2] = val;
      bImg.data[i*4+3] = 255;
    }
    bCtx.putImageData(bImg, 0, 0);

    const pad = 6;
    const targetArea = SIZE - pad * 2;
    nCtx.drawImage(binCanvas, minX, minY, boxW, boxH, pad, pad, targetArea, targetArea);

    const finalData = nCtx.getImageData(0, 0, SIZE, SIZE).data;
    const binary = new Uint8Array(SIZE * SIZE);
    for (let i = 0; i < SIZE * SIZE; i++) {
      binary[i] = finalData[i * 4] < 128 ? 1 : 0;
    }

    return { binary, aspect };
  }

  function drawBinaryToCanvas(binary, canvas) {
    const ctx = canvas.getContext('2d');
    const imgData = ctx.createImageData(SIZE, SIZE);
    for (let i = 0; i < binary.length; i++) {
      const v = binary[i] === 1 ? 20 : 255;
      imgData.data[i*4] = v;
      imgData.data[i*4+1] = v;
      imgData.data[i*4+2] = v;
      imgData.data[i*4+3] = 255;
    }
    ctx.putImageData(imgData, 0, 0);
  }

  function analyzeUserImage() {
    if (!exemplarBinary || !lastUserImage) return;
    const threshold = parseInt(document.getElementById('thresholdSlider').value, 10);
    const userProcessed = processImageToNormalizedBinary(lastUserImage, threshold);
    const userBinary = userProcessed.binary;

    let matchCount = 0;
    let totalActive = 0;
    const diffCanvas = document.getElementById('overlayDiffCanvas');
    const diffCtx = diffCanvas.getContext('2d');
    const diffImg = diffCtx.createImageData(SIZE, SIZE);

    for (let y = 0; y < SIZE; y++) {
      for (let x = 0; x < SIZE; x++) {
        const idx = y * SIZE + x;
        const e = exemplarBinary[idx];
        const u = userBinary[idx];

        let nearE = e, nearU = u;
        for (let dy = -2; dy <= 2; dy++) {
          for (let dx = -2; dx <= 2; dx++) {
            const ny = y + dy, nx = x + dx;
            if (ny >= 0 && ny < SIZE && nx >= 0 && nx < SIZE) {
              if (exemplarBinary[ny * SIZE + nx] === 1) nearE = 1;
              if (userBinary[ny * SIZE + nx] === 1) nearU = 1;
            }
          }
        }

        if (e === 1 || u === 1) {
          totalActive++;
          if ((e === 1 && nearU === 1) || (u === 1 && nearE === 1)) {
            matchCount++;
          }
        }

        if (e === 1 && u === 1) {
          diffImg.data[idx*4] = 30; diffImg.data[idx*4+1] = 30; diffImg.data[idx*4+2] = 30;
        } else if (e === 1 && u === 0) {
          diffImg.data[idx*4] = 220; diffImg.data[idx*4+1] = 60; diffImg.data[idx*4+2] = 60;
        } else if (e === 0 && u === 1) {
          diffImg.data[idx*4] = 50; diffImg.data[idx*4+1] = 120; diffImg.data[idx*4+2] = 220;
        } else {
          diffImg.data[idx*4] = 255; diffImg.data[idx*4+1] = 255; diffImg.data[idx*4+2] = 255;
        }
        diffImg.data[idx*4+3] = 255;
      }
    }

    const rawScore = totalActive > 0 ? Math.round((matchCount / totalActive) * 100) : 0;
    const aspectDiff = Math.abs(exemplarAspect - userProcessed.aspect);
    const finalScore = Math.max(0, Math.min(100, Math.round(rawScore - aspectDiff * 15)));

    drawBinaryToCanvas(exemplarBinary, document.getElementById('normExemplarCanvas'));
    drawBinaryToCanvas(userBinary, document.getElementById('normUserCanvas'));
    diffCtx.putImageData(diffImg, 0, 0);

    const advices = generateShapeAdvice(exemplarBinary, userBinary, exemplarAspect, userProcessed.aspect, finalScore);

    document.getElementById('matchScore').innerText = finalScore;
    const ul = document.getElementById('adviceList');
    ul.innerHTML = advices.map(a => `<li>${a}</li>`).join('');
    const resultBox = document.getElementById('resultBox');
    resultBox.style.display = 'block';
    resultBox.scrollIntoView({ behavior: 'smooth', block: 'nearest' });

    currentResult = {
      charName: document.getElementById('charName').value.trim() || '無題',
      score: finalScore,
      advices: advices,
      thumb: diffCanvas.toDataURL('image/png'),
      date: new Date().toLocaleString('ja-JP', { month: 'short', day: 'numeric', hour: '2-digit', minute: '2-digit' })
    };
  }

  function generateShapeAdvice(expBin, usrBin, expAsp, usrAsp, score) {
    const tips = [];

    if (usrAsp > expAsp + 0.14) {
      tips.push('【全体の外形】お手本に比べて少し「横長」になっています。横画を少し控えめにするか、縦画を上下に長く伸ばすと字形が引き締まります。');
    } else if (usrAsp < expAsp - 0.14) {
      tips.push('【全体の外形】お手本に比べて少し「縦長（細身）」になっています。左右への広がりをもう少し大きくとると安定感が出ます。');
    }

    const zoneNames = [
      '左上', '上の中央', '右上',
      '左側', '中心部', '右側',
      '左下', '下の中央', '右下'
    ];
    const expZones = new Array(9).fill(0);
    const usrZones = new Array(9).fill(0);
    let expTotal = 0, usrTotal = 0;

    for (let y = 0; y < SIZE; y++) {
      for (let x = 0; x < SIZE; x++) {
        const zx = Math.min(2, Math.floor(x / (SIZE / 3)));
        const zy = Math.min(2, Math.floor(y / (SIZE / 3)));
        const zIdx = zy * 3 + zx;
        const idx = y * SIZE + x;
        if (expBin[idx]) { expZones[zIdx]++; expTotal++; }
        if (usrBin[idx]) { usrZones[zIdx]++; usrTotal++; }
      }
    }

    let maxDeficitZone = -1;
    let maxDeficitVal = 0.025;
    let maxExcessZone = -1;
    let maxExcessVal = 0.025;

    for (let i = 0; i < 9; i++) {
      const eRatio = expTotal ? expZones[i] / expTotal : 0;
      const uRatio = usrTotal ? usrZones[i] / usrTotal : 0;
      const diff = eRatio - uRatio;
      if (diff > maxDeficitVal) {
        maxDeficitVal = diff;
        maxDeficitZone = i;
      }
      if (-diff > maxExcessVal) {
        maxExcessVal = -diff;
        maxExcessZone = i;
      }
    }

    if (maxDeficitZone !== -1) {
      tips.push(`【部分の大きさ】「${zoneNames[maxDeficitZone]}」の部分がお手本よりコンパクトになっています。このエリアの画をもう少し外側へ広げて配置してみましょう。`);
    }
    if (maxExcessZone !== -1) {
      tips.push(`【部分のバランス】「${zoneNames[maxExcessZone]}」の部分が大きく広がりすぎています。このエリアの画を少し内側に収めると全体のバランスが整います。`);
    }

    let eSumX = 0, eSumY = 0, uSumX = 0, uSumY = 0;
    for (let y = 0; y < SIZE; y++) {
      for (let x = 0; x < SIZE; x++) {
        const idx = y * SIZE + x;
        if (expBin[idx]) { eSumX += x; eSumY += y; }
        if (usrBin[idx]) { uSumX += x; uSumY += y; }
      }
    }
    if (expTotal > 0 && usrTotal > 0) {
      const dx = (uSumX / usrTotal) - (eSumX / expTotal);
      const dy = (uSumY / usrTotal) - (eSumY / expTotal);
      if (Math.abs(dx) > 6) {
        tips.push(dx > 0
          ? '【文字の重心】文字全体の重心が少し「右」に寄っています。左側のパーツを少し広めにとるか、右側の張り出しを抑えてみましょう。'
          : '【文字の重心】文字全体の重心が少し「左」に寄っています。右側のパーツの空間をもう少し広く使うと中心が揃います。');
      }
      if (Math.abs(dy) > 6) {
        tips.push(dy > 0
          ? '【上下の配置】重心が少し「下」に下がっています。上のパーツをもう少しゆったり大きく書くと、足長で整った字形になります。'
          : '【上下の配置】重心が少し「上」に上がっています。下半分のパーツを下に伸ばして土台を安定させましょう。');
      }
    }

    if (tips.length === 0) {
      if (score >= 85) {
        tips.push('【素晴らしい字形】全体の縦横比・パーツの配置・重心のすべてがお手本と非常に良く一致しています！この字形のバランスを覚えておきましょう。');
      } else {
        tips.push('【微調整のポイント】大きなバランスの崩れはありません。比較画像の「赤い部分（お手本にあって不足している箇所）」の角度や長さを意識してなぞるように書いてみましょう。');
      }
    }

    return tips.slice(0, 3);
  }

  function saveLog() {
    if (!currentResult) return;
    const logs = JSON.parse(localStorage.getItem('shosha_logs') || '[]');
    logs.unshift({ id: Date.now(), ...currentResult });
    localStorage.setItem('shosha_logs', JSON.stringify(logs));
    alert('学習ログに保存しました！「学習の記録（ログ）」タブから確認できます。');
  }

  function renderLogs() {
    const logs = JSON.parse(localStorage.getItem('shosha_logs') || '[]');
    const filterSelect = document.getElementById('filterChar');
    const currentFilter = filterSelect.value;

    const chars = [...new Set(logs.map(l => l.charName))];
    filterSelect.innerHTML = '<option value="ALL">すべての文字</option>' +
      chars.map(c => `<option value="${c}" ${c === currentFilter ? 'selected' : ''}>${c}</option>`).join('');

    const filtered = currentFilter === 'ALL' ? logs : logs.filter(l => l.charName === currentFilter);
    const container = document.getElementById('logListContainer');

    if (filtered.length === 0) {
      container.innerHTML = '<p style="color:#777; font-size:0.9rem;">記録がありません。「練習・字形診断」から結果を保存してください。</p>';
      return;
    }

    container.innerHTML = filtered.map(item => `
      <div class="log-item">
        <img src="${item.thumb}" class="log-thumb" alt="比較画像">
        <div class="log-info">
          <div class="log-header">
            <span class="log-title">課題：「${item.charName}」</span>
            <span class="log-score">一致率 ${item.score}%</span>
          </div>
          <div class="log-date">${item.date}</div>
          <div class="log-advice">${item.advices.join('<br>')}</div>
        </div>
      </div>
    `).join('');
  }

  function exportCSV() {
    const logs = JSON.parse(localStorage.getItem('shosha_logs') || '[]');
    if (logs.length === 0) return alert('書き出すデータがありません。');
    let csv = '﻿日時,課題文字,一致率(%),アドバイス
';
    logs.forEach(l => {
      const adv = l.advices.join(' / ').replace(/"/g, '""');
      csv += `"${l.date}","${l.charName}",${l.score},"${adv}"
`;
    });
    const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
    const a = document.createElement('a');
    a.href = URL.createObjectURL(blob);
    a.download = '書写学習ログ.csv';
    a.click();
  }

  function clearLogs() {
    if (confirm('保存されている学習記録をすべて削除しますか？')) {
      localStorage.removeItem('shosha_logs');
      renderLogs();
    }
  }
</script>
</body>
</html>

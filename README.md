# Sheba
Zeiss lens
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>ZEISS Lens Simulator</title>
  <script src="https://telegram.org/js/telegram-web-app.js"></script>
  <style>
    :root {
      --bg: #0c0f14;
      --panel: rgba(18, 22, 30, 0.92);
      --accent: #0078d7;
      --text: #f3f6fa;
      --muted: #9aa7b8;
    }
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    body {
      margin: 0;
      background: var(--bg);
      color: var(--text);
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      overflow: hidden;
      height: 100dvh;
      display: flex;
      flex-direction: column;
    }
    .viewport {
      position: relative;
      flex: 1;
      width: 100%;
      overflow: hidden;
      background: #000;
    }
    video, canvas {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
    }
    /* Шторка сравнения */
    .split-line {
      position: absolute;
      top: 0; bottom: 0;
      width: 2px;
      background: #fff;
      box-shadow: 0 0 10px rgba(0,0,0,0.8);
      z-index: 5;
      touch-action: none;
    }
    .split-knob {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      width: 38px; height: 38px;
      border-radius: 50%;
      background: var(--panel);
      border: 2px solid #fff;
      display: grid;
      place-items: center;
      font-size: 14px;
      font-weight: 700;
    }
    .hud-top {
      position: absolute;
      top: 12px; left: 12px; right: 12px;
      z-index: 6;
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 8px;
      pointer-events: none;
    }
    .badge {
      background: var(--panel);
      border: 1px solid rgba(255,255,255,0.12);
      border-radius: 12px;
      padding: 8px 12px;
      font-size: 12px;
      line-height: 1.35;
      max-width: 78%;
      backdrop-filter: blur(8px);
    }
    .badge strong { display: block; font-size: 13px; margin-bottom: 2px; }
    .btn-icon {
      pointer-events: auto;
      background: var(--panel);
      color: var(--text);
      border: 1px solid rgba(255,255,255,0.18);
      border-radius: 12px;
      padding: 8px 10px;
      font-size: 12px;
      cursor: pointer;
    }
    .controls {
      background: var(--panel);
      border-top: 1px solid rgba(255,255,255,0.1);
      padding: 10px 12px 14px;
      z-index: 7;
    }
    .modes {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 6px;
      margin-bottom: 10px;
    }
    .mode-btn {
      background: rgba(255,255,255,0.06);
      color: var(--text);
      border: 1px solid rgba(255,255,255,0.12);
      border-radius: 10px;
      padding: 8px 4px;
      font-size: 11px;
      font-weight: 600;
      cursor: pointer;
      text-align: center;
    }
    .mode-btn.active {
      background: var(--accent);
      border-color: #4da3ff;
    }
    .row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      font-size: 12px;
      color: var(--muted);
    }
    input[type="range"] { flex: 1; }
    .toggle-split {
      background: rgba(255,255,255,0.08);
      color: var(--text);
      border: 1px solid rgba(255,255,255,0.16);
      border-radius: 8px;
      padding: 5px 9px;
      font-size: 11px;
      cursor: pointer;
    }
    .toggle-split.active { border-color: #4da3ff; color: #fff; }
  </style>
</head>
<body>
  <div class="viewport" id="viewport">
    <video id="video" playsinline autoplay muted></video>
    <canvas id="canvas"></canvas>

    <div class="hud-top">
      <div class="badge" id="infoBadge">
        <strong>ZEISS ClearView FreeForm</strong>
        Четкое зрение по всей линзе (700 точек оптимизации)
      </div>
      <button class="btn-icon" id="switchCam">Камера</button>
    </div>

    <div class="split-line" id="splitLine" style="left: 50%; display: none;">
      <div class="split-knob">↔</div>
    </div>
  </div>

  <div class="controls">
    <div class="modes">
      <button class="mode-btn" data-mode="sph">Сфера</button>
      <button class="mode-btn" data-mode="as">Асферика</button>
      <button class="mode-btn active" data-mode="clearview">ClearView</button>
      <button class="mode-btn" data-mode="office">Office Room</button>
    </div>
    <div class="row">
      <span>Сила</span>
      <input type="range" id="strength" min="0.3" max="1.6" step="0.1" value="1.0" />
      <button class="toggle-split" id="splitToggle">Шторка 50/50</button>
    </div>
  </div>

  <script>
    const tg = window.Telegram?.WebApp;
    if (tg) { tg.ready(); tg.expand(); }

    const video = document.getElementById('video');
    const canvas = document.getElementById('canvas');
    const ctx = canvas.getContext('2d');
    const offCanvas = document.createElement('canvas');
    const offCtx = offCanvas.getContext('2d');

    const badge = document.getElementById('infoBadge');
    const splitLine = document.getElementById('splitLine');
    const splitToggle = document.getElementById('splitToggle');
    const strengthInput = document.getElementById('strength');

    let facingMode = 'environment';
    let currentMode = 'clearview';
    let splitEnabled = false;
    let splitRatio = 0.5;
    let stream = null;

    const DESCRIPTIONS = {
      sph: ['Сферическая линза', 'Резкий только узкий центр; по бокам — аберрации и размытие'],
      as: ['Асферическая линза', 'Зона четкости шире, но края и углы все еще теряют резкость'],
      clearview: ['ZEISS ClearView FreeForm', 'Четкое зрение по всей поверхности линзы без боковых провалов'],
      office: ['ZEISS Office Lens (Room)', 'Низ — текст, центр — монитор, верх — кабинет/собеседник (до 4 м)']
    };

    async function startCamera() {
      if (stream) stream.getTracks().forEach(t => t.stop());
      try {
        stream = await navigator.mediaDevices.getUserMedia({
          video: { facingMode, width: { ideal: 1280 }, height: { ideal: 720 } },
          audio: false
        });
        video.srcObject = stream;
      } catch (e) {
        badge.innerHTML = '<strong>Ошибка камеры</strong>Разрешите доступ к камере по HTTPS';
      }
    }

    function drawSimulated(targetCtx, w, h, mode, strength) {
      targetCtx.clearRect(0, 0, w, h);
      targetCtx.drawImage(video, 0, 0, w, h);

      if (mode === 'clearview') {
        // Легчайшая виньетка по самому краю оправы
        const grad = targetCtx.createRadialGradient(w/2, h/2, Math.min(w,h)*0.42, w/2, h/2, Math.max(w,h)*0.72);
        grad.addColorStop(0, 'rgba(0,0,0,0)');
        grad.addColorStop(1, `rgba(0,0,0,${0.12 * strength})`);
        targetCtx.fillStyle = grad;
        targetCtx.fillRect(0, 0, w, h);
        return;
      }

      // Размытый слой для периферии / зон расфокуса
      offCanvas.width = w;
      offCanvas.height = h;
      const blurPx = mode === 'sph' ? 12 * strength : mode === 'as' ? 7 * strength : 6 * strength;
      offCtx.filter = `blur(${blurPx.toFixed(1)}px)`;
      offCtx.drawImage(video, 0, 0, w, h);
      offCtx.filter = 'none';

      targetCtx.save();
      if (mode === 'sph' || mode === 'as') {
        const innerR = mode === 'sph' ? Math.min(w, h) * 0.18 : Math.min(w, h) * 0.30;
        const outerR = Math.max(w, h) * (mode === 'sph' ? 0.52 : 0.68);
        const mask = targetCtx.createRadialGradient(w/2, h/2, innerR, w/2, h/2, outerR);
        mask.addColorStop(0, 'rgba(0,0,0,0)');
        mask.addColorStop(0.65, `rgba(0,0,0,${0.65 * Math.min(1, strength)})`);
        mask.addColorStop(1, `rgba(0,0,0,${0.95 * Math.min(1, strength)})`);

        offCtx.globalCompositeOperation = 'destination-in';
        offCtx.fillStyle = mask;
        offCtx.fillRect(0, 0, w, h);
        offCtx.globalCompositeOperation = 'source-over';
        targetCtx.drawImage(offCanvas, 0, 0);
      } else if (mode === 'office') {
        // Имитация «офисной талии»: легкое размытие только в узких переходных полосах
        const g = targetCtx.createLinearGradient(0, 0, 0, h);
        g.addColorStop(0.0, 'rgba(0,0,0,0.15)');
        g.addColorStop(0.22, 'rgba(0,0,0,0.0)');
        g.addColorStop(0.78, 'rgba(0,0,0,0.0)');
        g.addColorStop(1.0, `rgba(0,0,0,${0.35 * Math.min(1, strength)})`);
        offCtx.globalCompositeOperation = 'destination-in';
        offCtx.fillStyle = g;
        offCtx.fillRect(0, 0, w, h);
        offCtx.globalCompositeOperation = 'source-over';
        targetCtx.drawImage(offCanvas, 0, 0);

        // Тонкие подсказки зон для консультации
        targetCtx.strokeStyle = 'rgba(255,255,255,0.22)';
        targetCtx.setLineDash([6, 6]);
        targetCtx.beginPath();
        targetCtx.moveTo(0, h * 0.25); targetCtx.lineTo(w, h * 0.25);
        targetCtx.moveTo(0, h * 0.72); targetCtx.lineTo(w, h * 0.72);
        targetCtx.stroke();
        targetCtx.setLineDash([]);
      }
      targetCtx.restore();
    }

    const leftCanvas = document.createElement('canvas');
    const leftCtx = leftCanvas.getContext('2d');

    function render() {
      const rect = canvas.getBoundingClientRect();
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      const w = Math.max(1, Math.floor(rect.width * dpr));
      const h = Math.max(1, Math.floor(rect.height * dpr));
      if (canvas.width !== w || canvas.height !== h) {
        canvas.width = w; canvas.height = h;
        leftCanvas.width = w; leftCanvas.height = h;
      }

      if (video.readyState >= 2) {
        const s = parseFloat(strengthInput.value);
        drawSimulated(ctx, w, h, currentMode, s);

        if (splitEnabled) {
          drawSimulated(leftCtx, w, h, 'sph', s);
          const cutX = Math.floor(w * splitRatio);
          ctx.drawImage(leftCanvas, 0, 0, cutX, h, 0, 0, cutX, h);
        }
      }
      requestAnimationFrame(render);
    }

    document.querySelectorAll('.mode-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.mode-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        currentMode = btn.dataset.mode;
        const [title, desc] = DESCRIPTIONS[currentMode];
        badge.innerHTML = `<strong>${title}</strong>${desc}`;
      });
    });

    splitToggle.addEventListener('click', () => {
      splitEnabled = !splitEnabled;
      splitToggle.classList.toggle('active', splitEnabled);
      splitLine.style.display = splitEnabled ? 'block' : 'none';
    });

    function updateSplitFromClientX(clientX) {
      const rect = canvas.getBoundingClientRect();
      splitRatio = Math.max(0.1, Math.min(0.9, (clientX - rect.left) / rect.width));
      splitLine.style.left = `${splitRatio * 100}%`;
    }

    splitLine.addEventListener('pointerdown', e => {
      e.preventDefault();
      const onMove = ev => updateSplitFromClientX(ev.clientX);
      const onUp = () => {
        window.removeEventListener('pointermove', onMove);
        window.removeEventListener('pointerup', onUp);
      };
      window.addEventListener('pointermove', onMove);
      window.addEventListener('pointerup', onUp);
    });

    document.getElementById('switchCam').addEventListener('click', () => {
      facingMode = facingMode === 'environment' ? 'user' : 'environment';
      startCamera();
    });

    startCamera();
    render();
  </script>
</body>
</html>
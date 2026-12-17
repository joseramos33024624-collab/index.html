<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="theme-color" content="#0f0f13">
<title>ProCut Studio v3</title>
<link rel="manifest" href="./manifest.json">
<style>
  :root {
    --bg: #0f0f13;
    --panel: #1a1a22;
    --accent: #00e5ff;
    --accent2: #7000ff;
    --text: #ffffff;
    --muted: #8e8e9e;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
  body { background: var(--bg); color: var(--text); display: flex; flex-direction: column; height: 100dvh; overflow: hidden; }

  /* Barra Superior */
  header {
    display: flex; justify-content: space-between; align-items: center;
    padding: 8px 12px; background: var(--panel); border-bottom: 1px solid #2a2a35;
  }
  .brand { font-weight: 800; font-size: 14px; display: flex; align-items: center; gap: 6px; }
  .badge { font-size: 9px; background: #1e3a2f; color: #00ff88; padding: 2px 6px; border-radius: 4px; }
  .btn-export {
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    color: #fff; border: none; padding: 7px 12px; border-radius: 8px;
    font-weight: 700; font-size: 12px; cursor: pointer;
  }
  .btn-export:disabled { opacity: 0.4; }

  /* Lienzo 9:16 */
  .preview-area {
    flex: 1; display: flex; justify-content: center; align-items: center;
    padding: 6px; position: relative; overflow: hidden; background: #08080a;
  }
  canvas {
    height: 100%; max-height: 100%; aspect-ratio: 9 / 16;
    background: #141419; border-radius: 10px; box-shadow: 0 8px 25px rgba(0,0,0,0.7);
    touch-action: none;
  }

  /* Controles de Reproducción */
  .playback-bar {
    display: flex; justify-content: space-between; align-items: center;
    padding: 5px 12px; background: var(--panel); border-top: 1px solid #2a2a35; gap: 6px;
  }
  .play-btn {
    background: #2b2b36; color: #fff; border: none; width: 32px; height: 32px;
    border-radius: 50%; font-size: 13px; cursor: pointer; flex-shrink: 0;
  }
  .time-display { font-size: 10px; color: var(--muted); font-variant-numeric: tabular-nums; }
  .drag-selector {
    background: #252530; color: var(--accent); border: 1px solid #3a3a4a;
    font-size: 10px; padding: 4px 6px; border-radius: 6px; max-width: 145px;
  }

  /* Línea de Tiempo */
  .timeline {
    padding: 6px 12px; background: #14141b; border-top: 1px solid #252530;
  }
  .track-row { display: flex; flex-direction: column; gap: 3px; margin-bottom: 4px; }
  .track-label { font-size: 10px; color: var(--muted); display: flex; justify-content: space-between; }
  input[type="range"] { width: 100%; accent-color: var(--accent); height: 5px; }

  /* Panel de Herramientas */
  .tools-panel {
    background: var(--panel); padding: 8px 10px; border-top: 1px solid #2a2a35;
    display: flex; flex-direction: column; gap: 7px;
  }
  .tool-tabs {
    display: flex; gap: 5px; overflow-x: auto; padding-bottom: 2px;
    scrollbar-width: none;
  }
  .tool-tabs::-webkit-scrollbar { display: none; }
  .tool-btn {
    min-width: 62px; flex: 1; background: #252530; border: 1px solid #323240; color: #fff;
    padding: 6px 4px; border-radius: 8px; font-size: 10px; font-weight: 600;
    display: flex; flex-direction: column; align-items: center; gap: 2px; cursor: pointer;
  }
  .tool-btn.active { border-color: var(--accent); background: #1a2d36; color: var(--accent); }

  .sub-controls {
    display: none; background: #131319; padding: 8px 10px; border-radius: 8px;
    font-size: 11px; max-height: 155px; overflow-y: auto;
  }
  .sub-controls.show { display: flex; flex-direction: column; gap: 7px; }
  .row-inline { display: flex; justify-content: space-between; align-items: center; gap: 8px; }
  select, input[type="color"], input[type="text"] {
    background: #252530; color: #fff; border: 1px solid #3a3a4a;
    padding: 4px 7px; border-radius: 6px; font-size: 11px;
  }
  input[type="text"] { flex: 1; }
  .pill-group { display: flex; gap: 5px; flex-wrap: wrap; }
  .pill-btn {
    flex: 1; min-width: 52px; background: #252530; border: 1px solid #3a3a4a; color: #fff;
    padding: 5px 4px; border-radius: 6px; font-size: 10px; font-weight: 700; cursor: pointer; text-align: center;
  }
  .pill-btn.active { background: var(--accent); color: #000; border-color: var(--accent); }

  /* Cuadrícula de Emojis */
  .emoji-grid { display: flex; gap: 6px; overflow-x: auto; padding: 2px 0; }
  .emoji-item {
    font-size: 22px; background: #252530; border: 1px solid #353545;
    border-radius: 8px; padding: 4px 8px; cursor: pointer; flex-shrink: 0;
  }

  /* Modal Exportar */
  #exportOverlay {
    position: fixed; inset: 0; background: rgba(0,0,0,0.88);
    display: none; flex-direction: column; justify-content: center; align-items: center;
    z-index: 99; padding: 20px; text-align: center; gap: 14px;
  }
  .loader {
    width: 42px; height: 42px; border: 4px solid #2a2a35;
    border-top-color: var(--accent); border-radius: 50%; animation: spin 1s linear infinite;
  }
  @keyframes spin { to { transform: rotate(360deg); } }
</style>
</head>
<body>

<header>
  <div class="brand">🎬 ProCut v3 <span class="badge" id="netStatus">OFFLINE</span></div>
  <button class="btn-export" id="exportBtn" disabled>Exportar MP4</button>
</header>

<div class="preview-area">
  <canvas id="canvas" width="720" height="1280"></canvas>
</div>

<div class="playback-bar">
  <span class="time-display" id="curTime">00:00.0</span>
  <button class="play-btn" id="playBtn">▶</button>
  <select class="drag-selector" id="dragTarget">
    <option value="overlay">Mover: Capa Croma</option>
    <option value="text">Mover: Texto</option>
    <option value="sticker">Mover: Sticker/Emoji</option>
  </select>
  <span class="time-display" id="durTime">00:00.0</span>
</div>

<div class="timeline">
  <div class="track-row">
    <div class="track-label"><span>Línea de Tiempo</span><span id="trimInfo">Recorte: 0% - 100%</span></div>
    <input type="range" id="seekBar" min="0" max="100" value="0" step="0.1">
  </div>
  <div class="row-inline">
    <span style="font-size:10px;color:#8e8e9e;">Inicio:</span>
    <input type="range" id="trimStart" min="0" max="95" value="0" step="1">
    <span style="font-size:10px;color:#8e8e9e;">Fin:</span>
    <input type="range" id="trimEnd" min="5" max="100" value="100" step="1">
  </div>
</div>

<div class="tools-panel">
  <div class="tool-tabs">
    <label class="tool-btn">
      <span>📹</span><span>Video</span>
      <input type="file" id="videoInput" accept="video/*" hidden>
    </label>
    <label class="tool-btn">
      <span>🟩</span><span>Croma</span>
      <input type="file" id="overlayInput" accept="image/*,video/*" hidden>
    </label>
    <button class="tool-btn" data-panel="panelFilters">
      <span>🎨</span><span>Filtros</span>
    </button>
    <button class="tool-btn" data-panel="panelStickers">
      <span>😎</span><span>Stickers</span>
    </button>
    <button class="tool-btn" data-panel="panelText">
      <span>🔤</span><span>Texto</span>
    </button>
    <button class="tool-btn" data-panel="panelAnim">
      <span>💫</span><span>Animación</span>
    </button>
    <button class="tool-btn" data-panel="panelSpeed">
      <span>⚡</span><span>Velocidad</span>
    </button>
    <button class="tool-btn" data-panel="panelAudio">
      <span>🎵</span><span>Audio</span>
    </button>
    <button class="tool-btn" data-panel="panelChroma">
      <span>✨</span><span>Ajuste Croma</span>
    </button>
    <button class="tool-btn" data-panel="panelFormat">
      <span>📱</span><span>9:16</span>
    </button>
  </div>

  <!-- 1. Subpanel Filtros y Ajustes de Imagen -->
  <div class="sub-controls" id="panelFilters">
    <div class="pill-group" id="filterPresets">
      <button class="pill-btn active" data-preset="normal">Normal</button>
      <button class="pill-btn" data-preset="vivid">Vívid</button>
      <button class="pill-btn" data-preset="bw">B&N</button>
      <button class="pill-btn" data-preset="vintage">Vintage</button>
      <button class="pill-btn" data-preset="cold">Frío</button>
    </div>
    <div class="row-inline">
      <span>Brillo:</span><input type="range" id="fBrightness" min="50" max="160" value="100">
      <span>Contraste:</span><input type="range" id="fContrast" min="50" max="170" value="100">
    </div>
    <div class="row-inline">
      <span>Saturación:</span><input type="range" id="fSaturate" min="0" max="200" value="100">
      <span>Nitidez:</span><input type="range" id="fSharpness" min="0" max="100" value="0">
    </div>
  </div>

  <!-- 2. Subpanel Stickers y Emojis -->
  <div class="sub-controls" id="panelStickers">
    <div class="emoji-grid" id="emojiList">
      <button class="emoji-item">🔥</button>
      <button class="emoji-item">😂</button>
      <button class="emoji-item">😱</button>
      <button class="emoji-item">💀</button>
      <button class="emoji-item">👑</button>
      <button class="emoji-item">⚡</button>
      <button class="emoji-item">💯</button>
      <button class="emoji-item">🎯</button>
      <button class="emoji-item">🚀</button>
      <button class="emoji-item">❤️‍🔥</button>
      <button class="emoji-item">⚠️</button>
      <button class="emoji-item">👀</button>
    </div>
    <div class="row-inline">
      <label class="pill-btn" style="padding:6px;">
        <span>🖼️ Pegatina de Galería</span>
        <input type="file" id="stickerImgInput" accept="image/*" hidden>
      </label>
      <span>Tamaño:</span>
      <input type="range" id="stickerSize" min="30" max="350" value="130">
      <button class="pill-btn" id="clearSticker" style="max-width:60px;background:#3a1d24;">Quitar</button>
    </div>
  </div>

  <!-- 3. Subpanel Texto y Subtítulos -->
  <div class="sub-controls" id="panelText">
    <div class="row-inline">
      <input type="text" id="textContent" placeholder="Escribe tu texto o subtítulo...">
      <input type="color" id="textColor" value="#ffffff">
    </div>
    <div class="row-inline">
      <span>Tamaño:</span>
      <input type="range" id="textSize" min="24" max="110" value="54">
      <select id="textStyle">
        <option value="stroke">Con Borde (TikTok)</option>
        <option value="box">Fondo Negro (Subtítulo)</option>
        <option value="clean">Limpio</option>
      </select>
    </div>
  </div>

  <!-- 4. Subpanel Animaciones de Entrada -->
  <div class="sub-controls" id="panelAnim">
    <div class="row-inline">
      <span>Animación Texto:</span>
      <select id="textAnim">
        <option value="none">Sin animación</option>
        <option value="fade">Aparición Suave (Fade)</option>
        <option value="zoom">Zoom In</option>
        <option value="bounce">Rebote (Bounce)</option>
        <option value="slideUp">Deslizar Arriba</option>
      </select>
    </div>
    <div class="row-inline">
      <span>Animación Capa Croma:</span>
      <select id="overlayAnim">
        <option value="none">Sin animación</option>
        <option value="fade">Aparición Suave (Fade)</option>
        <option value="zoom">Zoom In</option>
        <option value="bounce">Rebote (Bounce)</option>
        <option value="slideUp">Deslizar Arriba</option>
      </select>
    </div>
  </div>

  <!-- 5. Subpanel Velocidad -->
  <div class="sub-controls" id="panelSpeed">
    <div class="track-label"><span>Velocidad del Video:</span><span id="speedVal">1.0x</span></div>
    <div class="pill-group" id="speedPills">
      <button class="pill-btn" data-speed="0.5">0.5x</button>
      <button class="pill-btn active" data-speed="1">1.0x</button>
      <button class="pill-btn" data-speed="1.5">1.5x</button>
      <button class="pill-btn" data-speed="2">2.0x</button>
    </div>
  </div>

  <!-- 6. Subpanel Audio -->
  <div class="sub-controls" id="panelAudio">
    <div class="row-inline">
      <label class="pill-btn" style="padding:6px;">
        <span>📂 Cargar MP3 / Sonido</span>
        <input type="file" id="audioInput" accept="audio/*" hidden>
      </label>
      <span id="audioName" style="font-size:10px;color:#00e5ff;max-width:110px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;">Sin música</span>
    </div>
    <div class="row-inline">
      <span>Vol. Video:</span>
      <input type="range" id="videoVol" min="0" max="1" step="0.05" value="1">
      <span>Vol. Música:</span>
      <input type="range" id="musicVol" min="0" max="1" step="0.05" value="0.8">
    </div>
  </div>

  <!-- 7. Subpanel Chroma Key -->
  <div class="sub-controls" id="panelChroma">
    <div class="row-inline">
      <label><input type="checkbox" id="chromaEnabled" checked> Eliminar Fondo Verde</label>
      <input type="color" id="chromaColor" value="#00ff00">
    </div>
    <div class="row-inline">
      <span>Tolerancia:</span>
      <input type="range" id="chromaThreshold" min="10" max="180" value="95">
      <span>Tamaño:</span>
      <input type="range" id="overlayScale" min="10" max="150" value="65">
    </div>
  </div>

  <!-- 8. Subpanel Formato 9:16 -->
  <div class="sub-controls" id="panelFormat">
    <div class="row-inline">
      <span>Ajuste Lienzo Vertical 9:16:</span>
      <select id="fitMode">
        <option value="cover">Rellenar Pantalla (Zoom)</option>
        <option value="contain">Ajustar Completo (Con bordes)</option>
      </select>
    </div>
  </div>
</div>

<div id="exportOverlay">
  <div class="loader"></div>
  <h3>Exportando Video en MP4...</h3>
  <p style="font-size:12px;color:#aaa;">Renderizando filtros, stickers, animaciones y audio.</p>
</div>

<video id="baseVideo" playsinline crossorigin="anonymous" hidden></video>
<video id="overlayVideo" playsinline loop muted crossorigin="anonymous" hidden></video>
<audio id="bgAudio" loop crossorigin="anonymous" hidden></audio>

<script>
  const canvas = document.getElementById('canvas');
  const ctx = canvas.getContext('2d', { willReadFrequently: true });
  const offCanvas = document.createElement('canvas');
  const offCtx = offCanvas.getContext('2d', { willReadFrequently: true });

  const baseVideo = document.getElementById('baseVideo');
  const overlayVideo = document.getElementById('overlayVideo');
  const bgAudio = document.getElementById('bgAudio');
  let overlayImg = null, isOverlayVideo = false, stickerImg = null;

  const state = {
    chromaEnabled: true,
    chromaColor: { r: 0, g: 255, b: 0 },
    threshold: 95,
    fitMode: 'cover',
    overlayScale: 0.65,
    overlayX: 360,
    overlayY: 580,
    overlayAnim: 'none',
    text: '',
    textColor: '#ffffff',
    textSize: 54,
    textStyle: 'stroke',
    textX: 360,
    textY: 1020,
    textAnim: 'none',
    stickerEmoji: '',
    stickerSize: 130,
    stickerX: 360,
    stickerY: 320,
    brightness: 100,
    contrast: 100,
    saturate: 100,
    sepia: 0,
    hue: 0,
    sharpness: 0,
    speed: 1,
    trimStartPct: 0,
    trimEndPct: 100,
    isExporting: false
  };

  // Navegación pestañas
  document.querySelectorAll('.tool-btn[data-panel]').forEach(btn => {
    btn.onclick = () => {
      const target = btn.dataset.panel;
      document.querySelectorAll('.tool-btn[data-panel]').forEach(b => b.classList.remove('active'));
      document.querySelectorAll('.sub-controls').forEach(p => { if (p.id !== target) p.classList.remove('show'); });
      const panel = document.getElementById(target);
      panel.classList.toggle('show');
      if (panel.classList.contains('show')) btn.classList.add('active');
    };
  });

  // Video Principal
  document.getElementById('videoInput').onchange = (e) => {
    const file = e.target.files[0];
    if (!file) return;
    baseVideo.src = URL.createObjectURL(file);
    baseVideo.onloadedmetadata = () => {
      document.getElementById('exportBtn').disabled = false;
      baseVideo.playbackRate = state.speed;
      updateTimeLabels();
      renderFrame();
    };
  };

  // Capa Croma
  document.getElementById('overlayInput').onchange = (e) => {
    const file = e.target.files[0];
    if (!file) return;
    const url = URL.createObjectURL(file);
    document.getElementById('dragTarget').value = 'overlay';
    if (file.type.startsWith('video/')) {
      isOverlayVideo = true; overlayImg = null;
      overlayVideo.src = url; overlayVideo.play();
    } else {
      isOverlayVideo = false; overlayVideo.pause();
      overlayImg = new Image(); overlayImg.src = url; overlayImg.onload = renderFrame;
    }
    document.querySelector('[data-panel="panelChroma"]').click();
  };

  // Filtros Presets y Manuales
  document.querySelectorAll('#filterPresets .pill-btn').forEach(btn => {
    btn.onclick = () => {
      document.querySelectorAll('#filterPresets .pill-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      const p = btn.dataset.preset;
      state.sepia = 0; state.hue = 0;
      if (p === 'normal') { state.brightness = 100; state.contrast = 100; state.saturate = 100; }
      if (p === 'vivid') { state.brightness = 105; state.contrast = 122; state.saturate = 145; }
      if (p === 'bw') { state.brightness = 105; state.contrast = 125; state.saturate = 0; }
      if (p === 'vintage') { state.brightness = 105; state.contrast = 95; state.saturate = 85; state.sepia = 45; }
      if (p === 'cold') { state.brightness = 102; state.contrast = 110; state.saturate = 110; state.hue = 190; }
      document.getElementById('fBrightness').value = state.brightness;
      document.getElementById('fContrast').value = state.contrast;
      document.getElementById('fSaturate').value = state.saturate;
      renderFrame();
    };
  });
  document.getElementById('fBrightness').oninput = (e) => { state.brightness = +e.target.value; renderFrame(); };
  document.getElementById('fContrast').oninput = (e) => { state.contrast = +e.target.value; renderFrame(); };
  document.getElementById('fSaturate').oninput = (e) => { state.saturate = +e.target.value; renderFrame(); };
  document.getElementById('fSharpness').oninput = (e) => { state.sharpness = +e.target.value; renderFrame(); };

  // Stickers y Emojis
  document.querySelectorAll('.emoji-item').forEach(btn => {
    btn.onclick = () => {
      stickerImg = null;
      state.stickerEmoji = btn.textContent;
      document.getElementById('dragTarget').value = 'sticker';
      renderFrame();
    };
  });
  document.getElementById('stickerImgInput').onchange = (e) => {
    const file = e.target.files[0];
    if (!file) return;
    state.stickerEmoji = '';
    stickerImg = new Image();
    stickerImg.src = URL.createObjectURL(file);
    stickerImg.onload = () => {
      document.getElementById('dragTarget').value = 'sticker';
      renderFrame();
    };
  };
  document.getElementById('stickerSize').oninput = (e) => { state.stickerSize = +e.target.value; renderFrame(); };
  document.getElementById('clearSticker').onclick = () => { state.stickerEmoji = ''; stickerImg = null; renderFrame(); };

  // Texto y Animaciones
  document.getElementById('textContent').oninput = (e) => {
    state.text = e.target.value;
    document.getElementById('dragTarget').value = 'text';
    renderFrame();
  };
  document.getElementById('textColor').oninput = (e) => { state.textColor = e.target.value; renderFrame(); };
  document.getElementById('textSize').oninput = (e) => { state.textSize = +e.target.value; renderFrame(); };
  document.getElementById('textStyle').onchange = (e) => { state.textStyle = e.target.value; renderFrame(); };
  document.getElementById('textAnim').onchange = (e) => { state.textAnim = e.target.value; renderFrame(); };
  document.getElementById('overlayAnim').onchange = (e) => { state.overlayAnim = e.target.value; renderFrame(); };

  // Audio y Velocidad
  document.getElementById('audioInput').onchange = (e) => {
    const file = e.target.files[0];
    if (!file) return;
    bgAudio.src = URL.createObjectURL(file);
    bgAudio.volume = +document.getElementById('musicVol').value;
    doc

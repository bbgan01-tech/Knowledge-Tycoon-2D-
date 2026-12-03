<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>เส้นทางเศรษฐีความรู้ (Knowledge Tycoon 2D) - คอมพิวเตอร์และการบำรุงรักษา</title>

  <!-- ฟอนต์ภาษาไทยอ่านง่ายสไตล์เกมน่ารักสดใส -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@400;500;600;700;800&family=Prompt:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <!-- ไลบรารี PeerJS (WebRTC) สำหรับเชื่อมต่อเครื่องนักเรียนกับจอกลางแบบเรียลไทม์ -->
  <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>

  <style>
    :root {
      --ocean: #00B4D8;
      --ocean-dark: #0077B6;
      --sky: #90E0EF;
      --sand: #FAF0CA;
      --sand-dark: #F2DF9B;
      --coral: #FF6B6B;
      --coral-dark: #D94848;
      --palm: #2EC4B6;
      --palm-dark: #1E9E92;
      --gold: #FFD166;
      --gold-dark: #E6A924;
      --ink: #123443;
      --ink-soft: #426777;
      --white: #FFFFFF;
      --shadow-soft: 0 10px 28px rgba(18, 52, 67, 0.16);
      --shadow-pop: 0 14px 36px rgba(18, 52, 67, 0.24);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      font-family: 'Prompt', sans-serif;
      color: var(--ink);
      background: linear-gradient(180deg, #48CAE4 0%, #90E0EF 55%, #FAF0CA 100%);
      user-select: none;
    }

    h1, h2, h3, h4, .font-display {
      font-family: 'Kanit', sans-serif;
    }

    /* ==================== FULLSCREEN INLINE SVG SCENERY ==================== */
    #beach-scenery-layer {
      position: fixed;
      inset: 0;
      z-index: 0;
      pointer-events: none;
      overflow: hidden;
    }

    #beach-scenery-svg {
      width: 100%;
      height: 100%;
      display: block;
    }

    @keyframes cloudDrift {
      0% { transform: translateX(-60px); }
      50% { transform: translateX(60px); }
      100% { transform: translateX(-60px); }
    }
    @keyframes sunSpin {
      0% { transform: rotate(0deg); }
      100% { transform: rotate(360deg); }
    }
    @keyframes waveSway {
      0%, 100% { transform: translateX(0px); }
      50% { transform: translateX(-28px); }
    }
    @keyframes palmSway {
      0%, 100% { transform: rotate(-2deg); }
      50% { transform: rotate(3deg); }
    }
    @keyframes boatFloat {
      0%, 100% { transform: translate(0px, 0px) rotate(-1.5deg); }
      50% { transform: translate(18px, -5px) rotate(1.5deg); }
    }

    .svg-cloud-1 { animation: cloudDrift 26s ease-in-out infinite; }
    .svg-cloud-2 { animation: cloudDrift 34s ease-in-out infinite reverse; }
    .svg-sun-rays { transform-origin: 140px 115px; animation: sunSpin 45s linear infinite; }
    .svg-wave-1 { animation: waveSway 9s ease-in-out infinite; }
    .svg-wave-2 { animation: waveSway 12s ease-in-out infinite reverse; }
    .svg-palm { transform-origin: bottom center; animation: palmSway 6s ease-in-out infinite; }
    .svg-boat { animation: boatFloat 11s ease-in-out infinite; }

    /* ==================== GAME CANVAS LAYER ==================== */
    #board-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 1;
      display: block;
    }

    /* ==================== BUTTONS ==================== */
    .btn {
      font-family: 'Kanit', sans-serif;
      font-weight: 700;
      border: none;
      border-radius: 16px;
      padding: 11px 20px;
      font-size: 1rem;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      transition: transform 0.14s ease, box-shadow 0.14s ease, filter 0.14s ease;
    }
    .btn:active:not(:disabled) {
      transform: translateY(3px);
    }
    .btn:disabled {
      opacity: 0.48;
      cursor: not-allowed;
    }

    .btn-primary {
      background: linear-gradient(180deg, #FFE08A 0%, #FFD166 60%, #F5B82E 100%);
      color: #5A3700;
      box-shadow: 0 5px 0 #C98D12, 0 10px 20px rgba(201, 141, 18, 0.28);
      border: 2px solid #FFF4C7;
    }
    .btn-ocean {
      background: linear-gradient(180deg, #38CCF0 0%, #00B4D8 65%, #008BB3 100%);
      color: #FFFFFF;
      box-shadow: 0 5px 0 #006685, 0 10px 20px rgba(0, 119, 182, 0.26);
      border: 2px solid #ADE8F4;
    }
    .btn-palm {
      background: linear-gradient(180deg, #4FE0D1 0%, #2EC4B6 65%, #1E9E92 100%);
      color: #FFFFFF;
      box-shadow: 0 5px 0 #14736A, 0 10px 20px rgba(30, 158, 146, 0.26);
      border: 2px solid #B8F5EE;
    }
    .btn-coral {
      background: linear-gradient(180deg, #FF8E8E 0%, #FF6B6B 65%, #E04848 100%);
      color: #FFFFFF;
      box-shadow: 0 5px 0 #A82424, 0 10px 20px rgba(224, 72, 72, 0.26);
      border: 2px solid #FFD1D1;
    }
    .btn-ghost {
      background: rgba(255, 255, 255, 0.9);
      color: var(--ink);
      border: 2px solid #CBEAF4;
      box-shadow: 0 4px 10px rgba(18, 52, 67, 0.1);
    }
    .btn-sm {
      padding: 7px 13px;
      font-size: 0.86rem;
      border-radius: 12px;
    }

    /* ==================== TITLE SCREEN ==================== */
    #title-screen {
      position: fixed;
      inset: 0;
      z-index: 30;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      background: radial-gradient(circle at 50% 35%, rgba(255, 255, 255, 0.28), rgba(0, 119, 182, 0.18));
      backdrop-filter: blur(2px);
    }

    .title-card {
      width: 100%;
      max-width: 780px;
      background: rgba(255, 255, 255, 0.94);
      border-radius: 34px;
      border: 5px solid #FFFFFF;
      box-shadow: var(--shadow-pop);
      padding: 28px 24px 30px;
      text-align: center;
      display: flex;
      flex-direction: column;
      gap: 16px;
      max-height: 94vh;
      overflow-y: auto;
    }

    .title-badge {
      display: inline-block;
      margin: 0 auto;
      background: linear-gradient(90deg, #00B4D8, #2EC4B6);
      color: #FFFFFF;
      font-family: 'Kanit', sans-serif;
      font-weight: 700;
      font-size: 0.92rem;
      padding: 6px 18px;
      border-radius: 999px;
      box-shadow: 0 4px 12px rgba(0, 180, 216, 0.3);
    }

    .title-main {
      font-size: clamp(2rem, 5vw, 3.1rem);
      font-weight: 800;
      line-height: 1.12;
      color: var(--ocean-dark);
      text-shadow: 0 3px 0 #CAF0F8;
    }

    .title-sub {
      font-size: clamp(1rem, 2.5vw, 1.25rem);
      font-weight: 700;
      color: var(--coral-dark);
      margin-top: -6px;
    }

    .title-cast-row {
      display: grid;
      grid-template-columns: repeat(8, minmax(0, 1fr));
      gap: 8px;
      background: linear-gradient(180deg, #E8FAFF 0%, #FAF0CA 100%);
      border: 2.5px solid #BCEBF7;
      border-radius: 22px;
      padding: 12px 10px;
    }

    .cast-item {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 4px;
      min-width: 0;
    }
    .cast-item svg {
      width: 52px;
      height: 52px;
      filter: drop-shadow(0 4px 6px rgba(18, 52, 67, 0.16));
    }
    .cast-item span {
      font-family: 'Kanit', sans-serif;
      font-size: 0.72rem;
      font-weight: 700;
      color: var(--ink);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      max-width: 100%;
    }

    .title-rules-pills {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 8px;
      font-size: 0.85rem;
      font-weight: 600;
      color: var(--ink-soft);
    }
    .title-rules-pills span {
      background: #F0FAFD;
      border: 1.5px solid #CBEAF4;
      padding: 5px 12px;
      border-radius: 999px;
    }

    .btn-start-hero {
      font-size: 1.22rem;
      padding: 15px 28px;
      border-radius: 20px;
    }

    /* ==================== LOBBY SETUP SCREEN ==================== */
    #lobby-screen {
      position: fixed;
      inset: 0;
      z-index: 25;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 14px;
      background: rgba(18, 52, 67, 0.24);
      backdrop-filter: blur(4px);
    }

    .lobby-window {
      width: 100%;
      max-width: 1180px;
      max-height: 94vh;
      background: rgba(255, 255, 255, 0.96);
      border-radius: 30px;
      border: 4px solid #FFFFFF;
      box-shadow: var(--shadow-pop);
      display: flex;
      flex-direction: column;
      overflow: hidden;
    }

    .lobby-header {
      background: linear-gradient(90deg, #0077B6 0%, #00B4D8 55%, #2EC4B6 100%);
      color: #FFFFFF;
      padding: 14px 22px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
    }

    .lobby-body {
      padding: 16px 20px 20px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    /* แผงรหัสห้องและ QR Code */
    .room-connect-panel {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      flex-wrap: wrap;
      background: linear-gradient(135deg, #E8FAFF 0%, #FFF9E6 100%);
      border: 2.5px dashed #00B4D8;
      border-radius: 18px;
      padding: 12px 16px;
    }

    .room-connect-left {
      display: flex;
      align-items: center;
      gap: 14px;
      flex-wrap: wrap;
    }

    .qr-box {
      width: 82px;
      height: 82px;
      background: #FFFFFF;
      border: 2.5px solid #00B4D8;
      border-radius: 14px;
      padding: 5px;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 4px 10px rgba(0, 119, 182, 0.12);
      flex-shrink: 0;
    }
    .qr-box svg {
      width: 100%;
      height: 100%;
      display: block;
    }

    .room-code-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: #123443;
      color: #FFD166;
      font-family: 'Kanit', sans-serif;
      font-size: 1.42rem;
      font-weight: 800;
      letter-spacing: 3px;
      padding: 4px 16px;
      border-radius: 12px;
      border: 2px solid #FFD166;
      box-shadow: 0 4px 10px rgba(18, 52, 67, 0.2);
    }

    .device-status-tag {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      font-family: 'Kanit', sans-serif;
      font-size: 0.68rem;
      font-weight: 700;
      padding: 2px 8px;
      border-radius: 999px;
      background: #E2FBF7;
      color: #13766C;
      border: 1.5px solid #2EC4B6;
    }
    .device-status-tag.host-only {
      background: #F1F5F9;
      color: #64748B;
      border-color: #CBD5E1;
    }

    /* ตั้งค่ากติกาเกม */
    .settings-bar {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 12px;
      background: #F4FBFE;
      border: 2px solid #D3EFF8;
      border-radius: 18px;
      padding: 12px 14px;
    }

    .setting-group {
      display: flex;
      flex-direction: column;
      gap: 5px;
    }
    .setting-group label {
      font-family: 'Kanit', sans-serif;
      font-size: 0.85rem;
      font-weight: 700;
      color: var(--ocean-dark);
    }
    .setting-select {
      font-family: 'Prompt', sans-serif;
      font-size: 0.92rem;
      font-weight: 600;
      color: var(--ink);
      background: #FFFFFF;
      border: 2px solid #90E0EF;
      border-radius: 12px;
      padding: 8px 10px;
      outline: none;
      cursor: pointer;
    }

    .players-toolbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 10px;
    }

    .board-size-pill {
      background: #FFF4D2;
      border: 2px solid #FFD166;
      color: #6B4400;
      font-family: 'Kanit', sans-serif;
      font-weight: 700;
      font-size: 0.88rem;
      padding: 5px 14px;
      border-radius: 999px;
    }

    .lobby-players-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(265px, 1fr));
      gap: 12px;
    }

    .player-setup-card {
      background: #FFFFFF;
      border: 3px solid #00B4D8;
      border-radius: 20px;
      padding: 12px;
      display: flex;
      flex-direction: column;
      gap: 10px;
      min-width: 0;
      overflow: hidden;
      cursor: pointer;
      transition: transform 0.14s ease, box-shadow 0.14s ease;
      box-shadow: 0 4px 12px rgba(18, 52, 67, 0.08);
    }
    .player-setup-card.selected-card {
      box-shadow: 0 0 0 3px rgba(255, 209, 102, 0.75), 0 8px 20px rgba(18, 52, 67, 0.14);
      transform: translateY(-2px);
    }

    .player-setup-top {
      display: flex;
      align-items: center;
      gap: 10px;
      min-width: 0;
    }

    .char-preview-box {
      width: 62px;
      height: 62px;
      border-radius: 16px;
      background: #F4FBFE;
      border: 2.5px solid #00B4D8;
      padding: 4px;
      flex-shrink: 0;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .char-preview-box svg {
      width: 100%;
      height: 100%;
    }

    .card-top-actions {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      margin-bottom: 3px;
    }

    .btn-delete-player {
      background: #FFE8E8;
      color: #C92A2A;
      border: 1.5px solid #FFA8A8;
      border-radius: 8px;
      font-family: 'Kanit', sans-serif;
      font-size: 0.72rem;
      font-weight: 700;
      padding: 2px 8px;
      cursor: pointer;
      flex-shrink: 0;
    }
    .btn-delete-player:disabled {
      opacity: 0.35;
      cursor: not-allowed;
    }

    .player-name-input {
      width: 100%;
      min-width: 0;
      font-family: 'Kanit', sans-serif;
      font-size: 0.96rem;
      font-weight: 700;
      color: var(--ink);
      background: #F4FBFE;
      border: 2px solid #CBEAF4;
      border-radius: 11px;
      padding: 6px 10px;
      outline: none;
    }
    .player-name-input:focus {
      border-color: var(--ocean);
      background: #FFFFFF;
    }

    .char-selector-grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 5px;
      width: 100%;
    }

    .char-mini-btn {
      min-width: 0;
      background: #F8FDFF;
      border: 2px solid #D9F1F8;
      border-radius: 11px;
      padding: 4px 2px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 2px;
      cursor: pointer;
      transition: all 0.12s ease;
    }
    .char-mini-btn svg {
      width: 28px;
      height: 28px;
    }
    .char-mini-btn span {
      font-family: 'Kanit', sans-serif;
      font-size: 0.64rem;
      font-weight: 700;
      color: var(--ink);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      max-width: 100%;
    }
    .char-mini-btn.selected {
      background: #FFF4D2;
      border-color: var(--gold-dark);
      transform: scale(1.03);
    }

    .color-palette {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 4px;
      padding-top: 2px;
    }
    .color-swatch {
      width: 22px;
      height: 22px;
      border-radius: 50%;
      border: 2.5px solid #FFFFFF;
      box-shadow: 0 2px 5px rgba(0, 0, 0, 0.18);
      cursor: pointer;
      transition: transform 0.12s ease;
    }
    .color-swatch.selected {
      transform: scale(1.22);
      outline: 2.5px solid var(--ink);
    }

    /* ==================== GAME HUD LAYER ==================== */
    #hud-layer {
      position: fixed;
      inset: 0;
      z-index: 10;
      pointer-events: none;
      display: none;
    }
    #hud-layer.active {
      display: block;
    }

    .hud-top-bar {
      position: absolute;
      top: 10px;
      left: 12px;
      right: 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
      pointer-events: none;
    }

    .hud-pill-group {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
      pointer-events: auto;
    }

    .hud-pill {
      background: rgba(255, 255, 255, 0.94);
      border: 2.5px solid #FFFFFF;
      border-radius: 16px;
      padding: 6px 13px;
      font-family: 'Kanit', sans-serif;
      font-weight: 700;
      font-size: 0.92rem;
      box-shadow: var(--shadow-soft);
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .hud-turn-banner {
      background: rgba(255, 255, 255, 0.96);
      border: 3px solid var(--ocean);
      border-radius: 18px;
      padding: 5px 14px;
      display: flex;
      align-items: center;
      gap: 8px;
      box-shadow: var(--shadow-soft);
      pointer-events: auto;
    }
    .hud-turn-avatar {
      width: 34px;
      height: 34px;
    }
    .hud-turn-avatar svg { width: 100%; height: 100%; }

    .hud-side-col {
      position: absolute;
      top: 66px;
      bottom: 78px;
      width: 215px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      gap: 8px;
      pointer-events: none;
    }
    .hud-side-left { left: 12px; }
    .hud-side-right { right: 12px; }

    .hud-player-card {
      position: relative;
      background: rgba(255, 255, 255, 0.93);
      border: 3px solid #00B4D8;
      border-radius: 18px;
      padding: 8px 10px;
      display: flex;
      align-items: center;
      gap: 8px;
      box-shadow: var(--shadow-soft);
      pointer-events: auto;
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }
    .hud-player-card.active-turn {
      transform: scale(1.04);
      background: #FFFDF5;
      box-shadow: 0 0 0 3px #FFD166, var(--shadow-pop);
    }

    .turn-dot {
      position: absolute;
      top: -9px;
      right: 10px;
      background: var(--gold);
      color: #5A3700;
      font-family: 'Kanit', sans-serif;
      font-size: 0.68rem;
      font-weight: 800;
      padding: 1px 8px;
      border-radius: 999px;
      border: 1.5px solid #FFFFFF;
    }

    .hud-p-avatar {
      width: 42px;
      height: 42px;
      border-radius: 12px;
      border: 2px solid #00B4D8;
      background: #F4FBFE;
      padding: 2px;
      flex-shrink: 0;
    }
    .hud-p-avatar svg { width: 100%; height: 100%; }

    .hud-p-info {
      min-width: 0;
      flex: 1;
    }
    .hud-p-name {
      font-family: 'Kanit', sans-serif;
      font-size: 0.85rem;
      font-weight: 700;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }
    .hud-p-stats {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 0.78rem;
      font-weight: 700;
      margin-top: 2px;
    }
    .stat-coin { color: #B47800; }
    .stat-prop { color: #0077B6; }

    .hud-bottom-bar {
      position: absolute;
      bottom: 12px;
      left: 12px;
      right: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
      flex-wrap: wrap;
      pointer-events: none;
    }

    .status-banner {
      background: rgba(255, 255, 255, 0.95);
      border: 2.5px solid #90E0EF;
      border-radius: 16px;
      padding: 9px 18px;
      font-family: 'Kanit', sans-serif;
      font-weight: 700;
      font-size: 0.96rem;
      color: var(--ink);
      box-shadow: var(--shadow-soft);
      pointer-events: auto;
    }

    .btn-roll-main {
      pointer-events: auto;
      font-size: 1.15rem;
      padding: 12px 26px;
      border-radius: 20px;
    }

    /* Toast แจ้งแต้มลูกเต๋า */
    #roll-toast {
      position: fixed;
      top: 78px;
      left: 50%;
      transform: translateX(-50%) scale(0.8);
      z-index: 22;
      background: linear-gradient(135deg, #123443, #0077B6);
      color: #FFD166;
      font-family: 'Kanit', sans-serif;
      font-size: 1.35rem;
      font-weight: 800;
      padding: 10px 26px;
      border-radius: 999px;
      border: 3px solid #FFD166;
      box-shadow: var(--shadow-pop);
      opacity: 0;
      pointer-events: none;
      transition: all 0.24s cubic-bezier(0.22, 1, 0.36, 1);
    }
    #roll-toast.show {
      opacity: 1;
      transform: translateX(-50%) scale(1);
    }

    /* ==================== POPUP MODAL SYSTEM ==================== */
    #modal-backdrop {
      position: fixed;
      inset: 0;
      z-index: 40;
      background: rgba(18, 52, 67, 0.52);
      backdrop-filter: blur(4px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }
    #modal-backdrop.open {
      display: flex;
    }

    .modal-card {
      width: 100%;
      max-width: 600px;
      max-height: 92vh;
      overflow-y: auto;
      background: #FFFFFF;
      border-radius: 28px;
      border: 4px solid #FFFFFF;
      box-shadow: var(--shadow-pop);
      animation: modalPop 0.22s cubic-bezier(0.22, 1, 0.36, 1);
    }

    @keyframes modalPop {
      from { transform: scale(0.88) translateY(14px); opacity: 0; }
      to { transform: scale(1) translateY(0); opacity: 1; }
    }

    .modal-header {
      background: linear-gradient(135deg, #0077B6 0%, #00B4D8 100%);
      color: #FFFFFF;
      padding: 16px 20px;
      display: flex;
      align-items: center;
      gap: 14px;
    }
    .modal-header.coral { background: linear-gradient(135deg, #D94848 0%, #FF6B6B 100%); }
    .modal-header.palm { background: linear-gradient(135deg, #1E9E92 0%, #2EC4B6 100%); }
    .modal-header.gold { background: linear-gradient(135deg, #D9910D 0%, #FFD166 100%); color: #4A2C00; }

    .modal-svg-icon {
      width: 58px;
      height: 58px;
      background: rgba(255, 255, 255, 0.94);
      border-radius: 16px;
      padding: 5px;
      flex-shrink: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.14);
    }
    .modal-svg-icon svg { width: 100%; height: 100%; }

    .modal-badge {
      display: inline-block;
      font-family: 'Kanit', sans-serif;
      font-size: 0.76rem;
      font-weight: 700;
      background: rgba(255, 255, 255, 0.24);
      padding: 2px 10px;
      border-radius: 999px;
      margin-bottom: 3px;
    }

    .modal-body {
      padding: 18px 20px 22px;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .q-timer-wrap {
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .q-timer-bar-bg {
      flex: 1;
      height: 12px;
      background: #E6F6FA;
      border-radius: 999px;
      overflow: hidden;
      border: 1.5px solid #BCEBF7;
    }
    .q-timer-bar-fill {
      width: 100%;
      height: 100%;
      background: linear-gradient(90deg, #2EC4B6, #00B4D8);
      transition: width 0.95s linear;
    }
    .q-timer-bar-fill.danger {
      background: linear-gradient(90deg, #FF6B6B, #D94848);
    }
    .q-timer-num {
      font-family: 'Kanit', sans-serif;
      font-weight: 800;
      font-size: 1rem;
      color: var(--ocean-dark);
      min-width: 52px;
      text-align: right;
    }
    .q-timer-num.danger { color: var(--coral-dark); }

    .q-text-box {
      background: #F4FBFE;
      border: 2px solid #CBEAF4;
      border-radius: 18px;
      padding: 14px 16px;
      font-family: 'Kanit', sans-serif;
      font-size: 1.1rem;
      font-weight: 700;
      line-height: 1.45;
      color: var(--ink);
    }

    .choices-list {
      display: flex;
      flex-direction: column;
      gap: 9px;
    }

    .choice-btn {
      width: 100%;
      text-align: left;
      background: #FFFFFF;
      border: 2.5px solid #CBEAF4;
      border-radius: 15px;
      padding: 11px 14px;
      font-family: 'Prompt', sans-serif;
      font-size: 0.94rem;
      font-weight: 600;
      line-height: 1.4;
      color: var(--ink);
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 11px;
      transition: all 0.14s ease;
    }
    .choice-btn:hover:not(:disabled) {
      background: #F0FAFD;
      border-color: var(--ocean);
    }
    .choice-letter {
      width: 30px;
      height: 30px;
      border-radius: 10px;
      background: #E0F5FB;
      color: var(--ocean-dark);
      font-family: 'Kanit', sans-serif;
      font-weight: 800;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }
    .choice-btn.correct {
      background: #E2FBF7;
      border-color: #1E9E92;
      color: #0E5C54;
    }
    .choice-btn.correct .choice-letter {
      background: #1E9E92;
      color: #FFFFFF;
    }
    .choice-btn.wrong {
      background: #FFECEC;
      border-color: #D94848;
      color: #8C1D1D;
    }
    .choice-btn.wrong .choice-letter {
      background: #D94848;
      color: #FFFFFF;
    }

    .modal-actions {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
      flex-wrap: wrap;
      margin-top: 4px;
    }

    /* การ์ดโอกาสพลิก */
    .event-flip-card {
      background: linear-gradient(135deg, #FFF9E6 0%, #E8FAFF 100%);
      border: 3px solid #FFD166;
      border-radius: 22px;
      padding: 20px 18px;
      text-align: center;
      animation: cardFlipIn 0.5s ease;
    }
    @keyframes cardFlipIn {
      0% { transform: perspective(600px) rotateY(90deg) scale(0.9); opacity: 0; }
      100% { transform: perspective(600px) rotateY(0deg) scale(1); opacity: 1; }
    }

    /* โหมดชิงไหวพริบ Buzzer */
    .buzzer-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 8px;
    }
    .buzzer-team-btn {
      background: #FFFFFF;
      border: 2.5px solid #00B4D8;
      border-radius: 14px;
      padding: 8px 10px;
      font-family: 'Kanit', sans-serif;
      font-weight: 700;
      font-size: 0.88rem;
      display: flex;
      align-items: center;
      gap: 8px;
      cursor: pointer;
    }
    .buzzer-team-btn svg { width: 32px; height: 32px; flex-shrink: 0; }
    .buzzer-team-btn.selected {
      background: #FFF4D2;
      box-shadow: 0 0 0 3px #FFD166;
    }
    .buzzer-team-btn:disabled {
      opacity: 0.35;
      cursor: not-allowed;
    }

    /* ==================== WINNER PODIUM SCREEN ==================== */
    #podium-screen {
      position: fixed;
      inset: 0;
      z-index: 45;
      background: rgba(18, 52, 67, 0.66);
      backdrop-filter: blur(6px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }
    #podium-screen.open {
      display: flex;
    }

    .podium-card {
      width: 100%;
      max-width: 760px;
      max-height: 94vh;
      overflow-y: auto;
      background: #FFFFFF;
      border-radius: 30px;
      border: 5px solid #FFD166;
      box-shadow: var(--shadow-pop);
      padding: 24px 20px 28px;
      text-align: center;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .podium-stage {
      display: flex;
      align-items: flex-end;
      justify-content: center;
      gap: 14px;
      margin-top: 10px;
    }
    .podium-col {
      flex: 1;
      max-width: 190px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 6px;
    }
    .podium-avatar {
      width: 72px;
      height: 72px;
    }
    .podium-avatar svg { width: 100%; height: 100%; }
    .podium-block {
      width: 100%;
      border-radius: 18px 18px 8px 8px;
      color: #FFFFFF;
      font-family: 'Kanit', sans-serif;
      font-weight: 800;
      padding: 12px 8px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
    }
    .podium-1 { height: 125px; background: linear-gradient(180deg, #FFD166, #E6A924); color: #523200; }
    .podium-2 { height: 96px;  background: linear-gradient(180deg, #90E0EF, #0096C7); }
    .podium-3 { height: 78px;  background: linear-gradient(180deg, #FF9E7D, #E76F51); }

    /* ==================== STUDENT REMOTE CONTROLLER SCREEN ==================== */
    #student-screen {
      position: fixed;
      inset: 0;
      z-index: 50;
      display: none;
      flex-direction: column;
      background: linear-gradient(180deg, #00B4D8 0%, #90E0EF 45%, #FAF0CA 100%);
      overflow-y: auto;
    }
    #student-screen.active {
      display: flex;
    }

    .stu-container {
      width: 100%;
      max-width: 540px;
      margin: 0 auto;
      padding: 14px 14px 28px;
      display: flex;
      flex-direction: column;
      gap: 14px;
      flex: 1;
    }

    .stu-header {
      background: rgba(255, 255, 255, 0.95);
      border-radius: 22px;
      border: 3px solid #FFFFFF;
      padding: 12px 14px;
      box-shadow: var(--shadow-soft);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .stu-team-pill {
      display: flex;
      align-items: center;
      gap: 10px;
      min-width: 0;
    }
    .stu-team-avatar {
      width: 44px;
      height: 44px;
      border-radius: 14px;
      background: #F0FBFF;
      border: 2.5px solid #00B4D8;
      padding: 2px;
      flex-shrink: 0;
    }
    .stu-team-avatar svg { width: 100%; height: 100%; }

    .stu-tabs {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      background: rgba(255, 255, 255, 0.72);
      padding: 6px;
      border-radius: 18px;
      border: 2px solid #FFFFFF;
    }

    .stu-tab-btn {
      font-family: 'Kanit', sans-serif;
      font-size: 0.98rem;
      font-weight: 700;
      padding: 10px 12px;
      border-radius: 14px;
      border: none;
      background: transparent;
      color: var(--ink-soft);
      cursor: pointer;
      transition: all 0.15s ease;
    }
    .stu-tab-btn.active {
      background: linear-gradient(180deg, #00B4D8 0%, #008BB3 100%);
      color: #FFFFFF;
      box-shadow: 0 4px 10px rgba(0, 139, 179, 0.3);
    }

    .stu-card {
      background: rgba(255, 255, 255, 0.96);
      border-radius: 26px;
      border: 4px solid #FFFFFF;
      padding: 20px 18px;
      box-shadow: var(--shadow-pop);
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .stu-code-input {
      width: 100%;
      text-align: center;
      font-family: 'Kanit', sans-serif;
      font-size: 1.85rem;
      font-weight: 800;
      letter-spacing: 6px;
      color: var(--ink);
      background: #F0FAFD;
      border: 3px solid #90E0EF;
      border-radius: 18px;
      padding: 12px;
      outline: none;
    }
    .stu-code-input:focus {
      border-color: var(--ocean);
      background: #FFFFFF;
    }

    .stu-roll-big-btn {
      width: 100%;
      min-height: 132px;
      border-radius: 26px;
      border: 4px solid #FFF4C7;
      background: linear-gradient(180deg, #FFE08A 0%, #FFD166 55%, #F5B82E 100%);
      color: #5C3900;
      font-family: 'Kanit', sans-serif;
      font-size: 1.65rem;
      font-weight: 800;
      box-shadow: 0 8px 0 #C98D12, 0 16px 28px rgba(201, 141, 18, 0.36);
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }
    .stu-roll-big-btn:active:not(:disabled) {
      transform: translateY(5px);
      box-shadow: 0 3px 0 #C98D12;
    }

    .stu-buzzer-big-btn {
      width: 100%;
      min-height: 126px;
      border-radius: 26px;
      border: 4px solid #FFD1D1;
      background: linear-gradient(180deg, #FF8787 0%, #FF6B6B 55%, #E04848 100%);
      color: #FFFFFF;
      font-family: 'Kanit', sans-serif;
      font-size: 1.55rem;
      font-weight: 800;
      box-shadow: 0 8px 0 #A82424, 0 16px 28px rgba(224, 72, 72, 0.38);
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }

    .stu-choice-btn {
      width: 100%;
      min-height: 56px;
      text-align: left;
      font-family: 'Prompt', sans-serif;
      font-size: 0.96rem;
      font-weight: 600;
      line-height: 1.4;
      color: var(--ink);
      background: #FFFFFF;
      border: 3px solid #CBEAF4;
      border-radius: 16px;
      padding: 11px 14px;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 12px;
    }
    .stu-choice-btn.picked {
      background: #FFF4D2;
      border-color: var(--gold-dark);
    }
    .stu-choice-btn.correct {
      background: #E2FBF7;
      border-color: #1E9E92;
    }
    .stu-choice-btn.wrong {
      background: #FFECEC;
      border-color: #E04848;
    }

    .stu-rank-row {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 10px 12px;
      border-radius: 16px;
      background: #F8FDFF;
      border: 2px solid #D9F1F8;
    }
    .stu-rank-row.me {
      background: #FFF9E6;
      border-color: var(--gold-dark);
      box-shadow: 0 4px 12px rgba(230, 169, 36, 0.2);
    }
    .stu-rank-row svg {
      width: 38px;
      height: 38px;
      flex-shrink: 0;
    }

    @media (max-width: 920px) {
      .hud-side-col {
        position: static;
        width: 100%;
        flex-direction: row;
        flex-wrap: wrap;
        padding: 4px 10px;
      }
      .hud-player-card {
        flex: 1 1 150px;
        padding: 6px 8px;
      }
      .title-cast-row {
        grid-template-columns: repeat(4, minmax(0, 1fr));
      }
    }
  </style>
</head>
<body>

  <!-- ==================== 1. FULL-SCREEN INLINE SVG BEACH SCENERY ==================== -->
  <div id="beach-scenery-layer">
    <svg id="beach-scenery-svg" viewBox="0 0 1440 900" preserveAspectRatio="xMidYMid slice" xmlns="http://www.w3.org/2000/svg">
      <defs>
        <linearGradient id="skyGrad" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="#0096C7" />
          <stop offset="48%" stop-color="#48CAE4" />
          <stop offset="100%" stop-color="#CAF0F8" />
        </linearGradient>
        <linearGradient id="seaGrad" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="#00B4D8" />
          <stop offset="65%" stop-color="#0096C7" />
          <stop offset="100%" stop-color="#0077B6" />
        </linearGradient>
        <linearGradient id="sandGrad" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0%" stop-color="#FFF5D6" />
          <stop offset="100%" stop-color="#F4D58D" />
        </linearGradient>
      </defs>

      <!-- ท้องฟ้า -->
      <rect width="1440" height="900" fill="url(#skyGrad)" />

      <!-- ดวงอาทิตย์ยิ้มแย้ม + รัศมีหมุน -->
      <g class="svg-sun-rays">
        <g stroke="#FFD166" stroke-width="8" stroke-linecap="round" opacity="0.85">
          <line x1="140" y1="35" x2="140" y2="62" />
          <line x1="140" y1="168" x2="140" y2="195" />
          <line x1="60" y1="115" x2="87" y2="115" />
          <line x1="193" y1="115" x2="220" y2="115" />
          <line x1="83" y1="58" x2="102" y2="77" />
          <line x1="178" y1="153" x2="197" y2="172" />
          <line x1="197" y1="58" x2="178" y2="77" />
          <line x1="102" y1="153" x2="83" y2="172" />
        </g>
      </g>
      <circle cx="140" cy="115" r="46" fill="#FFD166" stroke="#FFF3B0" stroke-width="5" />
      <circle cx="126" cy="108" r="4.5" fill="#5A3700" />
      <circle cx="154" cy="108" r="4.5" fill="#5A3700" />
      <path d="M126 123 Q140 135 154 123" fill="none" stroke="#5A3700" stroke-width="4" stroke-linecap="round" />

      <!-- ก้อนเมฆเคลื่อนไหว -->
      <g class="svg-cloud-1" fill="#FFFFFF" opacity="0.92">
        <circle cx="380" cy="115" r="28" />
        <circle cx="412" cy="105" r="35" />
        <circle cx="448" cy="115" r="27" />
        <rect x="378" y="114" width="72" height="28" rx="14" />
      </g>
      <g class="svg-cloud-2" fill="#FFFFFF" opacity="0.88">
        <circle cx="1040" cy="95" r="24" />
        <circle cx="1068" cy="86" r="31" />
        <circle cx="1100" cy="96" r="23" />
        <rect x="1038" y="95" width="64" height="24" rx="12" />
      </g>

      <!-- ผืนน้ำทะเล -->
      <rect x="0" y="450" width="1440" height="450" fill="url(#seaGrad)" />

      <!-- คลื่นทะเลเป็นชั้นๆ -->
      <path class="svg-wave-1" d="M-60 470 Q120 448 300 470 T660 470 T1020 470 T1380 470 T1560 470 L1560 900 L-60 900 Z" fill="#00A8CC" opacity="0.65" />
      <path class="svg-wave-2" d="M-60 560 Q140 538 340 560 T740 560 T1140 560 T1540 560 L1540 900 L-60 900 Z" fill="#48CAE4" opacity="0.38" />

      <!-- เรือใบแล่นเบาๆ -->
      <g class="svg-boat">
        <path d="M1190 455 L1275 455 L1260 478 L1205 478 Z" fill="#FF6B6B" stroke="#FFFFFF" stroke-width="2.5" />
        <line x1="1232" y1="392" x2="1232" y2="455" stroke="#5A3700" stroke-width="4" />
        <polygon points="1235,396 1272,446 1235,446" fill="#FFFFFF" />
        <polygon points="1229,404 1198,446 1229,446" fill="#FFD166" />
      </g>

      <!-- เกาะทรายซ้าย-ขวา + รีสอร์ต + ต้นมะพร้าว + ร่มชายหาด -->
      <ellipse cx="140" cy="830" rx="280" ry="120" fill="url(#sandGrad)" />
      <ellipse cx="1310" cy="835" rx="290" ry="125" fill="url(#sandGrad)" />

      <!-- ร่มชายหาดซ้าย -->
      <line x1="115" y1="715" x2="115" y2="795" stroke="#FFFFFF" stroke-width="5" />
      <path d="M62 720 Q115 675 168 720 Z" fill="#FF6B6B" stroke="#FFFFFF" stroke-width="2.5" />
      <path d="M88 720 Q115 678 142 720 Z" fill="#FFD166" />

      <!-- ต้นมะพร้าวขวา -->
      <g class="svg-palm">
        <path d="M1345 790 Q1325 710 1350 645" fill="none" stroke="#8D5B2C" stroke-width="14" stroke-linecap="round" />
        <path d="M1350 645 Q1300 625 1278 658" fill="none" stroke="#2EC4B6" stroke-width="12" stroke-linecap="round" />
        <path d="M1350 645 Q1398 625 1422 658" fill="none" stroke="#2EC4B6" stroke-width="12" stroke-linecap="round" />
        <path d="M1350 645 Q1315 602 1292 618" fill="none" stroke="#1E9E92" stroke-width="11" stroke-linecap="round" />
        <path d="M1350 645 Q1385 602 1408 618" fill="none" stroke="#1E9E92" stroke-width="11" stroke-linecap="round" />
      </g>
    </svg>
  </div>

  <!-- ==================== 2. 2D GAME BOARD CANVAS ==================== -->
  <canvas id="board-canvas"></canvas>

  <!-- ==================== 3. WELCOME TITLE SCREEN ==================== -->
  <div id="title-screen">
    <div class="title-card">
      <div class="title-badge">🏖️ เกมการเรียนการสอน 2D • รายวิชาคอมพิวเตอร์และการบำรุงรักษา</div>
      <h1 class="title-main">🏝️ เส้นทางเศรษฐีความรู้</h1>
      <div class="title-sub">Knowledge Tycoon — Beachside Hardware Edition</div>

      <div class="title-cast-row" id="title-cast-preview"></div>

      <div class="title-rules-pills">
        <span>💰 ทุนเริ่มต้น 1,000 เหรียญ</span>
        <span>🗺️ กระดานปรับขนาดอัตโนมัติตามจำนวนทีม</span>
        <span>📱 รองรับเชื่อมต่อเครื่องนักเรียน (ทอยเต๋า • ตอบคำถาม • ดูคะแนน)</span>
        <span>🏆 คำนวณทรัพย์สินสุทธิขึ้นโพเดียม</span>
      </div>

      <div style="display:flex; gap:12px; justify-content:center; flex-wrap:wrap; margin-top:4px;">
        <button type="button" class="btn btn-primary btn-start-hero" onclick="GameApp.enterLobbyFromTitle()">
          🖥️ จอกลาง / ห้องครู
        </button>
        <button type="button" class="btn btn-ocean btn-start-hero" onclick="StudentClient.openJoinScreen()">
          📱 เชื่อมต่อเครื่องนักเรียน
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== 4. PRE-GAME LOBBY SETUP SCREEN ==================== -->
  <div id="lobby-screen">
    <div class="lobby-window">
      <div class="lobby-header">
        <div>
          <h2 style="font-size:1.35rem; font-weight:800;">🏖️ ตั้งค่าห้องแข่งขัน — เส้นทางเศรษฐีความรู้</h2>
          <div style="font-size:0.84rem; opacity:0.92;">จัดทีมผู้เข้าแข่งขัน เลือกตัวละคร สีประจำตัว และกติกาเวลา</div>
        </div>
        <div style="display:flex; gap:8px; flex-wrap:wrap;">
          <button type="button" class="btn btn-ghost btn-sm" onclick="GameApp.backToTitle()">⬅️ หน้าหลัก</button>
          <button type="button" class="btn btn-primary" onclick="GameApp.startGame()">🚀 เริ่มเกมเลย!</button>
        </div>
      </div>

      <div class="lobby-body">
        <!-- แผงเชื่อมต่อเครื่องนักเรียน (QR Code + รหัสห้อง 6 หลัก) -->
        <div class="room-connect-panel">
          <div class="room-connect-left">
            <div class="qr-box" id="lobby-qr-box" title="สแกน QR Code เพื่อเชื่อมต่อจากเครื่องนักเรียน"></div>
            <div>
              <div style="font-size:0.84rem; font-weight:700; color:var(--ocean-dark); margin-bottom:5px;">
                📱 ให้นักเรียนสแกน QR หรือเปิดเว็บเกมนี้แล้วกรอกรหัสห้อง (ทำได้เฉพาะทอยเต๋า ตอบคำถาม และดูตารางคะแนน)
              </div>
              <div style="display:flex; align-items:center; gap:10px; flex-wrap:wrap;">
                <span class="room-code-badge" id="lobby-room-code">------</span>
                <button type="button" class="btn btn-ocean btn-sm" id="btn-copy-room-link" onclick="HostNetwork.copyJoinLink()">
                  📋 คัดลอกลิงก์ห้องเรียน
                </button>
                <span id="host-net-status" style="font-size:0.8rem; font-weight:700; color:#13766C;">
                  🟡 กำลังเปิดห้องออนไลน์...
                </span>
              </div>
            </div>
          </div>
        </div>

        <!-- ตั้งค่ากติกาเกม -->
        <div class="settings-bar">
          <div class="setting-group">
            <label for="sel-difficulty">🧠 ระดับความยากคำถาม</label>
            <select id="sel-difficulty" class="setting-select">
              <option value="easy">🟢 ง่าย (พื้นฐานอุปกรณ์และหน้าที่)</option>
              <option value="medium" selected>🟡 ปานกลาง (การติดตั้งและการเลือกใช้งาน)</option>
              <option value="hard">🔴 ยาก (วิเคราะห์ปัญหาและเทคนิคเชิงลึก)</option>
              <option value="random">🎲 สุ่มทุกระดับ (ง่าย / ปานกลาง / ยาก)</option>
            </select>
          </div>
          <div class="setting-group">
            <label for="sel-duration">⏱️ กำหนดเวลาการเล่น</label>
            <select id="sel-duration" class="setting-select">
              <option value="20" selected>20 นาที</option>
              <option value="25">25 นาที</option>
              <option value="30">30 นาที</option>
              <option value="35">35 นาที</option>
              <option value="40">40 นาที</option>
              <option value="45">45 นาที</option>
              <option value="50">50 นาที</option>
              <option value="60">60 นาที</option>
              <option value="0">♾️ ไม่จำกัดเวลา (มีปุ่มจบเกมมุมจอ)</option>
            </select>
          </div>
          <div class="setting-group">
            <label for="sel-qtimer">⏳ จับเวลาตอบคำถาม</label>
            <select id="sel-qtimer" class="setting-select">
              <option value="10">10 วินาที</option>
              <option value="15" selected>15 วินาที</option>
              <option value="20">20 วินาที</option>
            </select>
          </div>
        </div>

        <!-- แถบจัดการทีม -->
        <div class="players-toolbar">
          <div style="display:flex; align-items:center; gap:10px; flex-wrap:wrap;">
            <strong style="font-family:'Kanit',sans-serif; font-size:1.05rem;">
              👥 ทีมผู้เข้าแข่งขัน (<span id="player-count-label">3</span> / 8 ทีม)
            </strong>
            <span class="board-size-pill" id="board-size-badge">🗺️ กระดาน 5×5 (16 ช่อง • 12 สถานี)</span>
          </div>
          <div style="display:flex; gap:8px; flex-wrap:wrap;">
            <button type="button" class="btn btn-palm btn-sm" id="btn-add-player" onclick="GameApp.addPlayer()">
              ➕ เพิ่มทีม
            </button>
            <button type="button" class="btn btn-coral btn-sm" id="btn-remove-player" onclick="GameApp.removeSelectedPlayer()">
              🗑️ ลบทีมที่เลือก
            </button>
          </div>
        </div>

        <div class="lobby-players-grid" id="lobby-players-grid"></div>
      </div>
    </div>
  </div>

  <!-- ==================== 5. IN-GAME HUD OVERLAY ==================== -->
  <div id="hud-layer">
    <div class="hud-top-bar">
      <div class="hud-pill-group">
        <div class="hud-pill">⏱️ <span id="hud-clock">20:00</span></div>
        <div class="hud-turn-banner" id="hud-turn-banner">
          <div class="hud-turn-avatar" id="hud-turn-avatar"></div>
          <div>
            <div style="font-size:0.68rem; font-weight:700; color:var(--ink-soft);">ตาเดินปัจจุบัน</div>
            <div style="font-family:'Kanit',sans-serif; font-weight:800; font-size:0.95rem;" id="hud-turn-name">ทีมที่ 1</div>
          </div>
        </div>
      </div>

      <div class="hud-pill-group">
        <button type="button" class="btn btn-ghost btn-sm" id="btn-toggle-bgm" onclick="AudioEngine.toggleBGM()">🎵 BGM: เปิด</button>
        <button type="button" class="btn btn-ghost btn-sm" id="btn-toggle-sfx" onclick="AudioEngine.toggleSFX()">🔊 SFX: เปิด</button>
        <button type="button" class="btn btn-coral btn-sm" id="btn-end-game" onclick="GameApp.requestEndGame()">🏁 จบเกมและสรุปผล</button>
      </div>
    </div>

    <div class="hud-side-col hud-side-left" id="hud-players-left"></div>
    <div class="hud-side-col hud-side-right" id="hud-players-right"></div>

    <div class="hud-bottom-bar">
      <div class="status-banner" id="hud-status-text">พร้อมเริ่มการผจญภัย!</div>
      <button type="button" class="btn btn-primary btn-roll-main" id="btn-roll-dice" onclick="GameApp.triggerRollFromBoard()">
        🎲 ทอยลูกเต๋า
      </button>
    </div>
  </div>

  <div id="roll-toast">🎲 ทอยได้ 6 แต้ม!</div>

  <!-- ==================== 6. POPUP MODAL CONTAINER ==================== -->
  <div id="modal-backdrop">
    <div class="modal-card" id="modal-content"></div>
  </div>

  <!-- ==================== 7. WINNER PODIUM SCREEN ==================== -->
  <div id="podium-screen">
    <div class="podium-card" id="podium-content"></div>
  </div>

  <!-- ==================== 8. STUDENT REMOTE CONTROLLER SCREEN ==================== -->
  <div id="student-screen">
    <div class="stu-container" id="student-root"></div>
  </div>

  <script>
    // =========================================================================
    // SECTION 1: CHARACTERS, COLORS & INLINE SVG GENERATORS
    // =========================================================================

    const CHARACTERS = [
      { id: "cpu",    short: "กัปตัน CPU",   name: "กัปตัน CPU (หมวกกัปตัน + แว่นชิปเซ็ต)" },
      { id: "ram",    short: "โต้คลื่น RAM",  name: "นักโต้คลื่น RAM (ผมแผงวงจร + บอร์ดทองแดง)" },
      { id: "gpu",    short: "เชฟ GPU",      name: "เชฟ GPU (หมวกเชฟสูง + พัดลมคู่)" },
      { id: "psu",    short: "ประดาน้ำ PSU", name: "นักประดาน้ำ PSU (หน้ากากกล่อง + ถังสายไฟถัก)" },
      { id: "bios",   short: "ไลฟ์การ์ด BIOS", name: "ไลฟ์การ์ด BIOS (หมวกชายหาด + ห่วงยาง CMOS)" },
      { id: "ssd",    short: "ช่างกล SSD",   name: "ช่างกล SSD (แว่นช่าง + ประแจยักษ์ + เอี๊ยม)" },
      { id: "sound",  short: "ดีเจ Sound",    name: "ดีเจ SoundCard (หูฟังใหญ่ + แว่นนีออน)" },
      { id: "cooler", short: "หุ่น Cooler",   name: "หุ่นยนต์ Cooler (หัวฮีตซิงก์ + ใบพัดหมุน)" }
    ];

    const PLAYER_COLORS = [
      { name: "แดงปะการัง", hex: "#FF6B6B" },
      { name: "ฟ้ามหาสมุทร", hex: "#00B4D8" },
      { name: "เหลืองทองคำ", hex: "#F59F00" },
      { name: "เขียวใบปาล์ม", hex: "#2EC4B6" },
      { name: "ม่วงอเมทิสต์", hex: "#845EF7" },
      { name: "ชมพูฟลามิงโก", hex: "#F06595" },
      { name: "น้ำเงินรอยัล", hex: "#339AF0" },
      { name: "ส้มซันเซ็ต",   hex: "#FF7B00" }
    ];

    // สร้าง Inline SVG ตัวละครสไตล์ Brawl Stars Chibi Hero แยกดีไซน์ทั้ง 8 ตัวชัดเจน
    function getCharacterSVG(charId, mood = "normal") {
      const mouthNormal = `<path d="M43 66 Q50 72 57 66" fill="none" stroke="#123443" stroke-width="3" stroke-linecap="round"/>`;
      const mouthHappy  = `<path d="M41 64 Q50 76 59 64 Z" fill="#FF6B6B" stroke="#123443" stroke-width="2.5" stroke-linejoin="round"/>`;
      const mouthSad    = `<path d="M43 70 Q50 63 57 70" fill="none" stroke="#123443" stroke-width="3" stroke-linecap="round"/>`;
      const mouth = mood === "happy" ? mouthHappy : mood === "sad" ? mouthSad : mouthNormal;

      const cheeks = `
        <ellipse cx="35" cy="61" rx="4.5" ry="2.6" fill="#FF8FA3" opacity="0.72"/>
        <ellipse cx="65" cy="61" rx="4.5" ry="2.6" fill="#FF8FA3" opacity="0.72"/>
      `;

      const stdEyes = mood === "sad"
        ? `<path d="M37 52 L44 56 M44 52 L37 56" stroke="#123443" stroke-width="2.8" stroke-linecap="round"/>
           <path d="M56 52 L63 56 M63 52 L56 56" stroke="#123443" stroke-width="2.8" stroke-linecap="round"/>`
        : `<circle cx="40.5" cy="54" r="4.3" fill="#123443"/>
           <circle cx="59.5" cy="54" r="4.3" fill="#123443"/>
           <circle cx="42" cy="52.4" r="1.6" fill="#FFFFFF"/>
           <circle cx="61" cy="52.4" r="1.6" fill="#FFFFFF"/>
           <path d="M35 47 Q40.5 44 45 47" fill="none" stroke="#123443" stroke-width="2.6" stroke-linecap="round"/>
           <path d="M55 47 Q59.5 44 65 47" fill="none" stroke="#123443" stroke-width="2.6" stroke-linecap="round"/>`;

      switch (charId) {
        case "cpu": // 1. กัปตัน CPU: หมวกกัปตันเรือสีขาว-ทอง + แว่นกันแดดทรงชิปเซ็ต
          return `<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
            <rect x="26" y="75" width="48" height="20" rx="10" fill="#FFFFFF" stroke="#123443" stroke-width="3"/>
            <polygon points="46,77 54,77 52,93 48,93" fill="#0077B6"/>
            <rect x="27" y="74" width="12" height="6" rx="2" fill="#FFD166" stroke="#123443" stroke-width="2"/>
            <rect x="61" y="74" width="12" height="6" rx="2" fill="#FFD166" stroke="#123443" stroke-width="2"/>
            <circle cx="50" cy="54" r="24" fill="#FFE0BD" stroke="#123443" stroke-width="3"/>
            ${cheeks}
            <!-- แว่นกันแดดทรงชิปเซ็ต -->
            <rect x="30" y="47" width="17" height="12" rx="3" fill="#123443" stroke="#FFD166" stroke-width="2"/>
            <rect x="53" y="47" width="17" height="12" rx="3" fill="#123443" stroke="#FFD166" stroke-width="2"/>
            <line x1="47" y1="52" x2="53" y2="52" stroke="#FFD166" stroke-width="2.5"/>
            <line x1="33" y1="50" x2="38" y2="55" stroke="#48CAE4" stroke-width="2"/>
            <line x1="56" y1="50" x2="61" y2="55" stroke="#48CAE4" stroke-width="2"/>
            ${mouth}
            <!-- หมวกกัปตันเรือ -->
            <path d="M21 36 Q50 22 79 36 L73 20 Q50 11 27 20 Z" fill="#FFFFFF" stroke="#123443" stroke-width="3"/>
            <rect x="24" y="33" width="52" height="7" rx="3" fill="#123443"/>
            <path d="M26 39 Q50 44 74 39" fill="#123443"/>
            <circle cx="50" cy="25" r="5" fill="#FFD166" stroke="#123443" stroke-width="2"/>
          </svg>`;

        case "ram": // 2. นักโต้คลื่น RAM: ทรงผมตั้งแหลมแผงวงจรสีเขียว + กระดานโต้คลื่นลายทองแดง
          return `<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
            <!-- กระดานโต้คลื่นลายแผงวงจรทองแดงด้านหลัง -->
            <g transform="rotate(24 76 52)">
              <ellipse cx="76" cy="52" rx="12" ry="38" fill="#2EC4B6" stroke="#123443" stroke-width="3"/>
              <line x1="76" y1="22" x2="76" y2="82" stroke="#FFD166" stroke-width="3"/>
              <circle cx="76" cy="36" r="3" fill="#FFD166"/>
              <circle cx="76" cy="68" r="3" fill="#FFD166"/>
            </g>
            <rect x="27" y="75" width="44" height="20" rx="10" fill="#FF6B6B" stroke="#123443" stroke-width="3"/>
            <circle cx="49" cy="55" r="23" fill="#FFE0BD" stroke="#123443" stroke-width="3"/>
            ${cheeks}${stdEyes}${mouth}
            <!-- ทรงผมตั้งแหลมแบบแผงวงจร PCB สีเขียว -->
            <polygon points="24,45 27,20 38,33 49,14 60,33 71,20 74,45 64,39 49,37 34,39" fill="#1E9E92" stroke="#123443" stroke-width="3" stroke-linejoin="round"/>
            <line x1="49" y1="22" x2="49" y2="33" stroke="#FFD166" stroke-width="2.5"/>
            <circle cx="49" cy="21" r="2.2" fill="#FFD166"/>
          </svg>`;

        case "gpu": // 3. เชฟ GPU: หมวกเชฟทรงสูง + พัดลมระบายความร้อนคู่
          return `<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
            <!-- พัดลมระบายความร้อนคู่ด้านข้าง -->
            <circle cx="20" cy="64" r="12" fill="#343A40" stroke="#123443" stroke-width="3"/>
            <circle cx="20" cy="64" r="4" fill="#FFD166"/>
            <path d="M13 64 L27 64 M20 57 L20 71" stroke="#90E0EF" stroke-width="2.5"/>
            <circle cx="80" cy="64" r="12" fill="#343A40" stroke="#123443" stroke-width="3"/>
            <circle cx="80" cy="64" r="4" fill="#FFD166"/>
            <path d="M73 64 L87 64 M80 57 L80 71" stroke="#90E0EF" stroke-width="2.5"/>
            <rect x="27" y="75" width="46" height="20" rx="10" fill="#FFFFFF" stroke="#123443" stroke-width="3"/>
            <circle cx="44" cy="83" r="2.2" fill="#FF6B6B"/>
            <circle cx="56" cy="83" r="2.2" fill="#FF6B6B"/>
            <circle cx="50" cy="56" r="22" fill="#FFE0BD" stroke="#123443" stroke-width="3"/>
            ${cheeks}${stdEyes}${mouth}
            <!-- หมวกเชฟทรงสูง -->
            <path d="M30 37 L30 24 Q22 18 32 11 Q42 5 50 11 Q58 5 68 11 Q78 18 70 24 L70 37 Z" fill="#FFFFFF" stroke="#123443" stroke-width="3" stroke-linejoin="round"/>
            <rect x="30" y="33" width="40" height="6" rx="2" fill="#FF6B6B" stroke="#123443" stroke-width="2"/>
          </svg>`;

        case "psu": // 4. นักประดาน้ำ PSU: หน้ากากดำน้ำทรงกล่อง + ถังออกซิเจนสายไฟถัก
          return `<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
            <!-- ถังออกซิเจน PSU + สายไฟถัก -->
            <rect x="68" y="42" width="16" height="36" rx="6" fill="#FFD166" stroke="#123443" stroke-width="3"/>
            <path d="M76 42 Q85 26 67 28" fill="none" stroke="#FF6B6B" stroke-width="4" stroke-linecap="round"/>
            <rect x="26" y="75" width="48" height="20" rx="10" fill="#212529" stroke="#123443" stroke-width="3"/>
            <path d="M36 76 L36 94 M64 76 L64 94" stroke="#FFD166" stroke-width="3"/>
            <circle cx="48" cy="53" r="24" fill="#FFE0BD" stroke="#123443" stroke-width="3"/>
            ${cheeks}${stdEyes}${mouth}
            <!-- หน้ากากดำน้ำทรงกล่อง -->
            <rect x="27" y="43" width="42" height="19" rx="6" fill="rgba(144,224,239,0.45)" stroke="#FFD166" stroke-width="3.5"/>
            <rect x="44" y="31" width="8" height="12" rx="3" fill="#FF6B6B" stroke="#123443" stroke-width="2"/>
          </svg>`;

        case "bios": // 5. ไลฟ์การ์ด BIOS: หมวกปีกกว้างชายหาด + ห่วงยางถ่านกระดุม CMOS
          return `<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
            <!-- ห่วงยางลายถ่านกระดุม CMOS CR2032 -->
            <ellipse cx="50" cy="82" rx="34" ry="13" fill="#DEE2E6" stroke="#123443" stroke-width="3"/>
            <ellipse cx="50" cy="82" rx="22" ry="7" fill="#00B4D8" stroke="#123443" stroke-width="2.5"/>
            <text x="50" y="92" font-size="7" font-weight="800" text-anchor="middle" fill="#123443" font-family="Kanit,sans-serif">CR2032</text>
            <circle cx="50" cy="53" r="22" fill="#FFE0BD" stroke="#123443" stroke-width="3"/>
            ${cheeks}${stdEyes}${mouth}
            <!-- หมวกปีกกว้างชายหาด -->
            <ellipse cx="50" cy="36" rx="36" ry="8" fill="#FFD166" stroke="#123443" stroke-width="3"/>
            <path d="M31 35 Q50 13 69 35 Z" fill="#FFE08A" stroke="#123443" stroke-width="3"/>
            <path d="M31 33 Q50 37 69 33" fill="none" stroke="#FF6B6B" stroke-width="4"/>
          </svg>`;

        case "ssd": // 6. ช่างกล SSD: แว่นช่างบนหน้าผาก + ประแจยักษ์ + ชุดเอี๊ยม
          return `<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
            <!-- ประแจยักษ์ด้านหลัง -->
            <g transform="rotate(-28 24 54)">
              <rect x="20" y="25" width="8" height="58" rx="3" fill="#ADB5BD" stroke="#123443" stroke-width="2.5"/>
              <path d="M15 20 A10 10 0 1 1 33 20 L29 27 L19 27 Z" fill="#ADB5BD" stroke="#123443" stroke-width="2.5"/>
            </g>
            <!-- ชุดเอี๊ยมช่าง -->
            <rect x="27" y="74" width="46" height="21" rx="10" fill="#0077B6" stroke="#123443" stroke-width="3"/>
            <rect x="35" y="75" width="30" height="19" rx="4" fill="#339AF0" stroke="#123443" stroke-width="2"/>
            <circle cx="38" cy="79" r="2.2" fill="#FFD166"/>
            <circle cx="62" cy="79" r="2.2" fill="#FFD166"/>
            <circle cx="50" cy="54" r="23" fill="#FFE0BD" stroke="#123443" stroke-width="3"/>
            ${cheeks}${stdEyes}${mouth}
            <!-- แว่นช่างสีส้มบนหน้าผาก -->
            <rect x="28" y="34" width="44" height="7" rx="3" fill="#495057"/>
            <rect x="32" y="30" width="15" height="12" rx="4" fill="#FF922B" stroke="#123443" stroke-width="2.5"/>
            <rect x="53" y="30" width="15" height="12" rx="4" fill="#FF922B" stroke="#123443" stroke-width="2.5"/>
          </svg>`;

        case "sound": // 7. ดีเจ SoundCard: หูฟังครอบหูขนาดใหญ่ + แว่นนีออน
          return `<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
            <rect x="27" y="75" width="46" height="20" rx="10" fill="#845EF7" stroke="#123443" stroke-width="3"/>
            <circle cx="50" cy="55" r="23" fill="#FFE0BD" stroke="#123443" stroke-width="3"/>
            <!-- ที่คาดหูฟัง + หูฟังครอบหูขนาดใหญ่ -->
            <path d="M23 52 Q23 21 50 21 Q77 21 77 52" fill="none" stroke="#F06595" stroke-width="6" stroke-linecap="round"/>
            <rect x="15" y="43" width="12" height="22" rx="6" fill="#F06595" stroke="#123443" stroke-width="3"/>
            <rect x="73" y="43" width="12" height="22" rx="6" fill="#F06595" stroke="#123443" stroke-width="3"/>
            ${cheeks}
            <!-- แว่นนีออน -->
            <rect x="31" y="47" width="38" height="12" rx="6" fill="#2EC4B6" stroke="#123443" stroke-width="2.8"/>
            <line x1="36" y1="53" x2="64" y2="53" stroke="#FFFFFF" stroke-width="2.2" stroke-dasharray="4 3"/>
            ${mouth}
          </svg>`;

        default: // 8. หุ่นยนต์ Cooler: หัวครีบฮีตซิงก์อะลูมิเนียม + ใบพัดหมุนบนหัว
          return `<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
            <!-- ใบพัดระบายความร้อนบนหัว -->
            <rect x="46" y="18" width="8" height="11" fill="#495057" stroke="#123443" stroke-width="2"/>
            <ellipse cx="50" cy="17" rx="28" ry="5.5" fill="#00B4D8" stroke="#123443" stroke-width="2.5"/>
            <circle cx="50" cy="17" r="4" fill="#FFD166" stroke="#123443" stroke-width="2"/>
            <!-- ลำตัวหุ่นยนต์ -->
            <rect x="28" y="75" width="44" height="20" rx="9" fill="#ADB5BD" stroke="#123443" stroke-width="3"/>
            <circle cx="50" cy="85" r="5" fill="#48CAE4" stroke="#123443" stroke-width="2"/>
            <!-- หัวครีบฮีตซิงก์อะลูมิเนียม -->
            <rect x="26" y="28" width="48" height="45" rx="13" fill="#CED4DA" stroke="#123443" stroke-width="3"/>
            <line x1="34" y1="28" x2="34" y2="38" stroke="#123443" stroke-width="2.5"/>
            <line x1="44" y1="28" x2="44" y2="38" stroke="#123443" stroke-width="2.5"/>
            <line x1="56" y1="28" x2="56" y2="38" stroke="#123443" stroke-width="2.5"/>
            <line x1="66" y1="28" x2="66" y2="38" stroke="#123443" stroke-width="2.5"/>
            <!-- หน้าจอ LED แสดงอารมณ์ -->
            <rect x="32" y="42" width="36" height="25" rx="7" fill="#123443"/>
            <circle cx="42" cy="52" r="3.5" fill="#48CAE4"/>
            <circle cx="58" cy="52" r="3.5" fill="#48CAE4"/>
            <path d="M43 60 Q50 65 57 60" fill="none" stroke="#2EC4B6" stroke-width="2.8" stroke-linecap="round"/>
          </svg>`;
      }
    }

    // สร้าง Inline SVG ประจำสถานีทั้ง 20 สถานี + จุดเริ่มต้น + หีบการ์ดโอกาส
    function getStationSVG(stationId) {
      switch (stationId) {
        case "start":
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <rect x="10" y="48" width="60" height="12" rx="4" fill="#D4A373" stroke="#123443" stroke-width="3"/>
            <rect x="18" y="60" width="8" height="12" fill="#8D5B2C"/>
            <rect x="54" y="60" width="8" height="12" fill="#8D5B2C"/>
            <line x1="28" y1="14" x2="28" y2="48" stroke="#123443" stroke-width="3.5"/>
            <polygon points="28,15 58,24 28,33" fill="#FF6B6B" stroke="#123443" stroke-width="2.5"/>
          </svg>`;
        case "chest":
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <rect x="14" y="26" width="52" height="38" rx="8" fill="#FFD166" stroke="#123443" stroke-width="3.5"/>
            <line x1="14" y1="42" x2="66" y2="42" stroke="#123443" stroke-width="3.5"/>
            <rect x="34" y="36" width="12" height="13" rx="3" fill="#FF6B6B" stroke="#123443" stroke-width="2.5"/>
          </svg>`;
        case "cpu":
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <g stroke="#F59F00" stroke-width="3.5" stroke-linecap="round">
              <line x1="26" y1="10" x2="26" y2="70"/><line x1="40" y1="10" x2="40" y2="70"/><line x1="54" y1="10" x2="54" y2="70"/>
              <line x1="10" y1="26" x2="70" y2="26"/><line x1="10" y1="40" x2="70" y2="40"/><line x1="10" y1="54" x2="70" y2="54"/>
            </g>
            <rect x="18" y="18" width="44" height="44" rx="8" fill="#2EC4B6" stroke="#123443" stroke-width="3.5"/>
            <rect x="27" y="27" width="26" height="26" rx="4" fill="#CED4DA" stroke="#123443" stroke-width="2.5"/>
            <text x="40" y="44" font-size="11" font-weight="800" text-anchor="middle" fill="#123443" font-family="Kanit,sans-serif">CPU</text>
          </svg>`;
        case "ram":
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <rect x="10" y="24" width="60" height="30" rx="5" fill="#2EC4B6" stroke="#123443" stroke-width="3.5"/>
            <rect x="16" y="30" width="10" height="14" rx="2" fill="#123443"/>
            <rect x="30" y="30" width="10" height="14" rx="2" fill="#123443"/>
            <rect x="44" y="30" width="10" height="14" rx="2" fill="#123443"/>
            <rect x="58" y="30" width="8" height="14" rx="2" fill="#123443"/>
            <rect x="14" y="54" width="52" height="6" fill="#FFD166"/>
          </svg>`;
        case "mainboard":
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <rect x="14" y="12" width="52" height="56" rx="7" fill="#0077B6" stroke="#123443" stroke-width="3.5"/>
            <rect x="22" y="20" width="20" height="20" rx="3" fill="#CED4DA" stroke="#123443" stroke-width="2"/>
            <line x1="50" y1="20" x2="50" y2="44" stroke="#FFD166" stroke-width="4"/>
            <line x1="57" y1="20" x2="57" y2="44" stroke="#FFD166" stroke-width="4"/>
            <rect x="22" y="49" width="34" height="7" rx="2" fill="#FF6B6B"/>
          </svg>`;
        case "gpu":
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <rect x="10" y="22" width="60" height="34" rx="7" fill="#343A40" stroke="#123443" stroke-width="3.5"/>
            <circle cx="27" cy="39" r="11" fill="#00B4D8" stroke="#FFFFFF" stroke-width="2.5"/>
            <circle cx="53" cy="39" r="11" fill="#00B4D8" stroke="#FFFFFF" stroke-width="2.5"/>
            <rect x="16" y="56" width="38" height="5" fill="#FFD166"/>
          </svg>`;
        case "psu":
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <rect x="14" y="20" width="52" height="40" rx="7" fill="#495057" stroke="#123443" stroke-width="3.5"/>
            <circle cx="34" cy="40" r="13" fill="#FFD166" stroke="#123443" stroke-width="2.5"/>
            <path d="M35 32 L29 41 L35 41 L33 49 L41 39 L35 39 Z" fill="#123443"/>
            <rect x="52" y="28" width="8" height="12" rx="2" fill="#FF6B6B"/>
          </svg>`;
        case "ssd":
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <g transform="rotate(-18 40 40)">
              <rect x="12" y="28" width="56" height="24" rx="4" fill="#123443" stroke="#00B4D8" stroke-width="3"/>
              <rect x="22" y="33" width="14" height="14" rx="2" fill="#2EC4B6"/>
              <rect x="42" y="33" width="14" height="14" rx="2" fill="#2EC4B6"/>
              <rect x="12" y="31" width="6" height="18" fill="#FFD166"/>
            </g>
          </svg>`;
        case "hdd":
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <rect x="18" y="12" width="44" height="56" rx="7" fill="#CED4DA" stroke="#123443" stroke-width="3.5"/>
            <circle cx="40" cy="34" r="14" fill="#90E0EF" stroke="#123443" stroke-width="2.5"/>
            <circle cx="40" cy="34" r="4" fill="#123443"/>
            <line x1="26" y1="56" x2="42" y2="42" stroke="#FF6B6B" stroke-width="4" stroke-linecap="round"/>
          </svg>`;
        case "cooler":
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <rect x="16" y="16" width="48" height="48" rx="10" fill="#ADB5BD" stroke="#123443" stroke-width="3.5"/>
            <circle cx="40" cy="40" r="17" fill="#00B4D8" stroke="#123443" stroke-width="2.5"/>
            <path d="M40 25 L40 55 M25 40 L55 40" stroke="#FFFFFF" stroke-width="4" stroke-linecap="round"/>
          </svg>`;
        case "case":
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <rect x="20" y="12" width="40" height="56" rx="7" fill="#212529" stroke="#123443" stroke-width="3.5"/>
            <rect x="26" y="20" width="28" height="36" rx="4" fill="#48CAE4" opacity="0.8"/>
            <circle cx="40" cy="62" r="3" fill="#FFD166"/>
          </svg>`;
        case "cmos":
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <circle cx="40" cy="40" r="25" fill="#DEE2E6" stroke="#123443" stroke-width="3.5"/>
            <circle cx="40" cy="40" r="18" fill="none" stroke="#868E96" stroke-width="2" stroke-dasharray="4 3"/>
            <text x="40" y="44" font-size="13" font-weight="800" text-anchor="middle" fill="#123443" font-family="Kanit,sans-serif">+3V</text>
          </svg>`;
        case "frontpanel":
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <rect x="14" y="22" width="52" height="36" rx="8" fill="#FFF3BF" stroke="#123443" stroke-width="3.5"/>
            <rect x="20" y="30" width="18" height="10" rx="2" fill="#FF6B6B"/>
            <rect x="42" y="30" width="18" height="10" rx="2" fill="#2EC4B6"/>
            <rect x="20" y="44" width="18" height="8" rx="2" fill="#00B4D8"/>
            <rect x="42" y="44" width="18" height="8" rx="2" fill="#FFD166"/>
          </svg>`;
        case "io":
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <rect x="16" y="14" width="48" height="52" rx="7" fill="#CED4DA" stroke="#123443" stroke-width="3.5"/>
            <rect x="24" y="22" width="14" height="8" rx="2" fill="#0077B6"/>
            <rect x="42" y="22" width="14" height="8" rx="2" fill="#FF6B6B"/>
            <circle cx="28" cy="48" r="5" fill="#2EC4B6"/>
            <circle cx="40" cy="48" r="5" fill="#F06595"/>
            <circle cx="52" cy="48" r="5" fill="#339AF0"/>
          </svg>`;
        case "bios_cfg":
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <rect x="12" y="18" width="56" height="44" rx="7" fill="#0077B6" stroke="#123443" stroke-width="3.5"/>
            <text x="40" y="45" font-size="15" font-weight="800" text-anchor="middle" fill="#FFD166" font-family="Kanit,sans-serif">UEFI</text>
          </svg>`;
        case "nic":
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <rect x="14" y="22" width="52" height="36" rx="7" fill="#2EC4B6" stroke="#123443" stroke-width="3.5"/>
            <rect x="26" y="30" width="28" height="20" rx="3" fill="#123443"/>
            <rect x="33" y="34" width="14" height="10" fill="#FFD166"/>
          </svg>`;
        case "esd":
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <circle cx="40" cy="40" r="24" fill="none" stroke="#00B4D8" stroke-width="7"/>
            <rect x="28" y="13" width="24" height="12" rx="3" fill="#FFD166" stroke="#123443" stroke-width="2.5"/>
            <path d="M40 28 L33 41 L40 41 L37 53 L47 39 L40 39 Z" fill="#FF6B6B"/>
          </svg>`;
        case "paste":
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <g transform="rotate(-35 40 40)">
              <rect x="33" y="16" width="14" height="42" rx="4" fill="#90E0EF" stroke="#123443" stroke-width="3"/>
              <polygon points="36,58 44,58 40,70" fill="#CED4DA" stroke="#123443" stroke-width="2.5"/>
              <rect x="37" y="8" width="6" height="8" fill="#FF6B6B"/>
            </g>
          </svg>`;
        case "cable":
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <path d="M18 58 Q18 22 40 40 T62 22" fill="none" stroke="#FF6B6B" stroke-width="6" stroke-linecap="round"/>
            <path d="M18 64 Q24 30 44 46 T64 30" fill="none" stroke="#FFD166" stroke-width="5" stroke-linecap="round"/>
          </svg>`;
        case "post":
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <circle cx="40" cy="40" r="25" fill="#2EC4B6" stroke="#123443" stroke-width="3.5"/>
            <path d="M28 41 L36 49 L53 31" fill="none" stroke="#FFFFFF" stroke-width="6" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>`;
        case "power_pin":
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <rect x="18" y="24" width="44" height="32" rx="6" fill="#FFD166" stroke="#123443" stroke-width="3.5"/>
            <circle cx="28" cy="34" r="3" fill="#123443"/><circle cx="40" cy="34" r="3" fill="#123443"/><circle cx="52" cy="34" r="3" fill="#123443"/>
            <circle cx="28" cy="46" r="3" fill="#123443"/><circle cx="40" cy="46" r="3" fill="#123443"/><circle cx="52" cy="46" r="3" fill="#123443"/>
          </svg>`;
        default: // dust
          return `<svg viewBox="0 0 80 80" xmlns="http://www.w3.org/2000/svg">
            <rect x="22" y="28" width="22" height="38" rx="6" fill="#48CAE4" stroke="#123443" stroke-width="3"/>
            <rect x="28" y="18" width="10" height="10" fill="#FF6B6B" stroke="#123443" stroke-width="2.5"/>
            <path d="M38 22 L62 16 M38 24 L64 26" stroke="#90E0EF" stroke-width="3.5" stroke-linecap="round"/>
          </svg>`;
      }
    }

    // =========================================================================
    // SECTION 2: 45-QUESTION BANK (STRICT ANTI-LENGTH BIAS RULE)
    // =========================================================================

    const QUESTION_BANK = {
      easy: [
        {
          id: "E01",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "อุปกรณ์ใดทำหน้าที่เปรียบเสมือนสมองของคอมพิวเตอร์ในการคำนวณและประมวลผลคำสั่งหลักทั้งหมด?",
          choices: [
            "หน่วยประมวลผลกลางหรือซีพียูที่ทำหน้าที่คำนวณคำสั่งต่างๆ ของระบบ",
            "หน่วยความจำสำรองแบบจานแม่เหล็กที่ใช้บันทึกไฟล์ข้อมูลขนาดใหญ่",
            "แหล่งจ่ายไฟหลักที่แปลงไฟฟ้ากระแสสลับให้เป็นไฟฟ้ากระแสตรง",
            "แผงวงจรแสดงผลภาพกราฟิกที่ส่งสัญญาณออกไปยังหน้าจอมอนิเตอร์"
          ],
          answerIndex: 0,
          explanation: "CPU (Central Processing Unit) คือหน่วยประมวลผลกลางที่ทำหน้าที่คำนวณและควบคุมการทำงานหลักของระบบ"
        },
        {
          id: "E02",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "หน่วยความจำหลักชนิดใดที่เก็บข้อมูลชั่วคราวขณะเปิดโปรแกรม และข้อมูลจะหายไปทันทีเมื่อปิดเครื่อง?",
          choices: [
            "หน่วยความจำแบบโซลิดสเตตที่บันทึกข้อมูลถาวรด้วยชิปหน่วยความจำ",
            "หน่วยความจำหลักแบบแรมที่พักข้อมูลชั่วคราวระหว่างการประมวลผล",
            "หน่วยความจำแบบรอมที่เก็บเฟิร์มแวร์พื้นฐานของแผงวงจรเมนบอร์ด",
            "ฮาร์ดดิสก์แบบจานหมุนที่เก็บรวบรวมไฟล์ระบบปฏิบัติการและเอกสาร"
          ],
          answerIndex: 1,
          explanation: "RAM เป็นหน่วยความจำชั่วคราว (Volatile Memory) ข้อมูลจะถูกลบเมื่อไม่มีกระแสไฟฟ้าเลี้ยง"
        },
        {
          id: "E03",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "ถ่านกระดุมขนาดเล็กเบอร์ CR2032 ที่ติดตั้งอยู่บนเมนบอร์ดมีหน้าที่สำคัญอย่างไร?",
          choices: [
            "จ่ายพลังงานสำรองให้พัดลมระบายความร้อนหมุนต่อเนื่องหลังปิดเครื่อง",
            "เพิ่มแรงดันไฟฟ้าให้การ์ดจอทำงานได้เต็มประสิทธิภาพขณะเล่นเกม",
            "จ่ายไฟเลี้ยงชิปหน่วยความจำไบออสเพื่อรักษาค่าวันที่และเวลาของระบบ",
            "สำรองไฟฟ้าให้เครื่องคอมพิวเตอร์ทำงานต่อได้เมื่อเกิดเหตุไฟฟ้าดับ"
          ],
          answerIndex: 2,
          explanation: "ถ่าน CMOS (CR2032) จ่ายไฟเลี้ยงให้หน่วยความจำ CMOS เพื่อรักษาค่าตั้งค่า BIOS และนาฬิกาของระบบ"
        },
        {
          id: "E04",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "อุปกรณ์ใดทำหน้าที่แปลงไฟฟ้ากระแสสลับ (AC) จากปลั๊กบ้านให้เป็นไฟฟ้ากระแสตรง (DC) เลี้ยงชิ้นส่วนต่างๆ?",
          choices: [
            "ชุดระบายความร้อนด้วยน้ำแบบปิดที่ติดตั้งอยู่เหนือกระดองซีพียู",
            "แผงวงจรเมนบอร์ดที่ทำหน้าที่เชื่อมต่ออุปกรณ์ทุกชิ้นเข้าด้วยกัน",
            "การ์ดขยายสัญญาณเครือข่ายที่รับส่งข้อมูลผ่านสายแลนความเร็วสูง",
            "พาวเวอร์ซัพพลายที่แปลงแรงดันไฟฟ้าให้เหมาะสมกับอุปกรณ์แต่ละชิ้น"
          ],
          answerIndex: 3,
          explanation: "Power Supply Unit (PSU) แปลงไฟบ้าน AC ให้เป็นไฟกระแสตรง DC (+12V, +5V, +3.3V) เลี้ยงอุปกรณ์ในเครื่อง"
        },
        {
          id: "E05",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "เหตุใดจึงต้องทาซิลิโคน (Thermal Paste) ลงบนกระดองซีพียูก่อนติดตั้งชุดระบายความร้อน?",
          choices: [
            "ทาซิลิโคนบางๆ บนกระดองซีพียูเพื่อช่วยถ่ายเทความร้อนสู่ฮีตซิงก์",
            "ทาซิลิโคนบริเวณขาพินของซีพียูเพื่อเพิ่มการนำไฟฟ้าให้เสถียรขึ้น",
            "ทาซิลิโคนลงบนช่องสล็อตแรมเพื่อลดการเกิดคราบออกไซด์และฝุ่นละออง",
            "ทาซิลิโคนรอบขั้วต่อสายไฟเมนบอร์ดเพื่อป้องกันการลัดวงจรไฟฟ้า"
          ],
          answerIndex: 0,
          explanation: "ซิลิโคนช่วยเติมเต็มช่องว่างระดับจุลภาคระหว่างผิวหน้าซีพียูกับฐานฮีตซิงก์ ทำให้ถ่ายเทความร้อนได้ดีขึ้น"
        },
        {
          id: "E06",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "ก่อนจับต้องแผงวงจรเมนบอร์ดหรือแรม ควรปฏิบัติอย่างไรเพื่อป้องกันความเสียหายจากไฟฟ้าสถิต (ESD)?",
          choices: [
            "สวมถุงมือผ้าฝ้ายหนาแล้วถูมือกับพรมก่อนหยิบจับแผงวงจรทุกครั้ง",
            "สวมสายรัดข้อมือป้องกันไฟฟ้าสถิตหรือแตะโลหะที่ต่อลงดินก่อนทำงาน",
            "เปิดสวิตช์พาวเวอร์ซัพพลายทิ้งไว้เพื่อให้กระแสไฟฟ้าไหลเวียนตลอด",
            "ใช้ผ้าขนหนูแห้งเช็ดทำความสะอาดหน้าสัมผัสสีทองของแรมก่อนติดตั้ง"
          ],
          answerIndex: 1,
          explanation: "การสวมสายรัดข้อมือ ESD หรือสัมผัสโครงโลหะที่ต่อลงดินช่วยคายประจุไฟฟ้าสถิตออกจากร่างกายก่อนสัมผัสอุปกรณ์"
        },
        {
          id: "E07",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "ช่องติดตั้งบนเมนบอร์ดที่ใช้สำหรับวางตัวซีพียูและล็อกให้อยู่กับที่เรียกว่าอะไร?",
          choices: [
            "สล็อตเชื่อมต่อการ์ดจอความเร็วสูงแบบพีซีไอเอกซ์เพรสสิบหกเลน",
            "พอร์ตเชื่อมต่ออุปกรณ์เก็บข้อมูลความเร็วสูงแบบเอ็มดอททูเอ็นวีเอ็มอี",
            "ซ็อกเก็ตซีพียูที่มีรูปแบบและจำนวนขาพินตรงกับรุ่นของหน่วยประมวลผล",
            "ชุดหัวต่อสายไฟหน้าเคสสำหรับปุ่มเปิดเครื่องและไฟแสดงสถานะระบบ"
          ],
          answerIndex: 2,
          explanation: "CPU Socket คือฐานรองรับและเชื่อมต่อสัญญาณระหว่างซีพียูกับเมนบอร์ด ซึ่งต้องเลือกรุ่นให้ตรงกัน"
        },
        {
          id: "E08",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "อุปกรณ์เก็บข้อมูลชนิดใดไม่มีชิ้นส่วนจานแม่เหล็กหมุนภายใน ทำให้ทนแรงสั่นสะเทือนและอ่านเขียนข้อมูลได้เร็วกว่า?",
          choices: [
            "ฮาร์ดดิสก์ไดรฟ์แบบจานหมุนขนาดสามจุดห้านิ้วสำหรับเครื่องตั้งโต๊ะ",
            "เครื่องอ่านแผ่นดิสก์แบบแสงที่อ่านข้อมูลด้วยหัวเลเซอร์ความแม่นยำ",
            "เทปแม่เหล็กสำรองข้อมูลความจุสูงสำหรับระบบเซิร์ฟเวอร์องค์กร",
            "โซลิดสเตตไดรฟ์ที่ใช้ชิปหน่วยความจำแฟลชในการบันทึกข้อมูลถาวร"
          ],
          answerIndex: 3,
          explanation: "SSD (Solid State Drive) ใช้ชิปหน่วยความจำแฟลช ไม่มีชิ้นส่วนเคลื่อนไหว จึงเร็วและทนแรงกระแทกกว่า HDD"
        },
        {
          id: "E09",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "อุปกรณ์ใดทำหน้าที่หลักในการประมวลผลภาพสามมิติและส่งสัญญาณภาพออกไปยังหน้าจอแสดงผล?",
          choices: [
            "การ์ดแสดงผลหรือจีพียูที่ประมวลผลกราฟิกและส่งสัญญาณภาพออกจอ",
            "การ์ดเสียงระบบดิจิทัลที่แปลงสัญญาณเสียงออกสู่ลำโพงและหูฟัง",
            "ชุดจ่ายไฟสำรองฉุกเฉินที่ป้องกันความเสียหายจากเหตุไฟตกไฟกระชาก",
            "ชิปควบคุมพอร์ตยูเอสบีและอุปกรณ์ต่อพ่วงบริเวณด้านหลังเมนบอร์ด"
          ],
          answerIndex: 0,
          explanation: "GPU (Graphics Processing Unit) หรือการ์ดจอ ทำหน้าที่ประมวลผลกราฟิกและสร้างสัญญาณภาพส่งไปยังมอนิเตอร์"
        },
        {
          id: "E10",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "ตัวถังภายนอกของเครื่องคอมพิวเตอร์ที่ช่วยยึดอุปกรณ์ทั้งหมดและจัดทิศทางลมระบายความร้อนเรียกว่าอะไร?",
          choices: [
            "แผงวงจรหลักที่ติดตั้งชิปเซ็ตและสล็อตเชื่อมต่ออุปกรณ์ต่อพ่วงต่างๆ",
            "เคสคอมพิวเตอร์ที่ช่วยปกป้องอุปกรณ์ภายในและจัดระบบการไหลเวียนลม",
            "ชุดหม้อน้ำระบายความร้อนที่ติดตั้งพัดลมเป่าอากาศออกจากตัวเครื่อง",
            "รางปลั๊กไฟนิรภัยที่ช่วยกรองสัญญาณรบกวนทางไฟฟ้าให้กับอุปกรณ์"
          ],
          answerIndex: 1,
          explanation: "Case คอมพิวเตอร์ทำหน้าที่โครงสร้างยึดชิ้นส่วน ปกป้องฝุ่นและความเสียหาย รวมถึงจัดทิศทางลมระบายความร้อน"
        },
        {
          id: "E11",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "ข้อใดคือวิธีทำความสะอาดฝุ่นละอองที่สะสมอยู่ภายในเคสและครีบฮีตซิงก์ได้อย่างปลอดภัยที่สุด?",
          choices: [
            "ใช้ผ้าชุบน้ำหมาดๆ เช็ดลงบนแผงวงจรเมนบอร์ดและสล็อตแรมโดยตรง",
            "ใช้เครื่องดูดฝุ่นกำลังแรงสูงดูดสัมผัสบนชิปอิเล็กทรอนิกส์โดยตรง",
            "ใช้สเปรย์ลมอัดหรือเครื่องเป่าลมกำลังเหมาะสมเป่าฝุ่นออกนอกเคส",
            "ใช้แปรงลวดโลหะขัดคราบฝุ่นที่เกาะแน่นอยู่ตามซอกครีบระบายความร้อน"
          ],
          answerIndex: 2,
          explanation: "การเป่าลมด้วยสเปรย์ลมอัดหรือเครื่องเป่าลม (พร้อมจับใบพัดไม่ให้หมุนฟรี) เป็นวิธีที่ปลอดภัยต่อแผงวงจร"
        },
        {
          id: "E12",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "สายไฟเส้นเล็กๆ จากปุ่ม Power Switch และปุ่ม Reset หน้าเคส ต้องนำไปเสียบเข้ากับจุดใดบนเมนบอร์ด?",
          choices: [
            "ช่องเสียบสายไฟเลี้ยงหลักแบบยี่สิบสี่พินบริเวณขอบขวาของเมนบอร์ด",
            "ช่องเสียบสายสัญญาณซาต้าสำหรับเชื่อมต่อฮาร์ดดิสก์และไดรฟ์ดีวีดี",
            "ช่องเสียบพัดลมระบายความร้อนซีพียูแบบสี่พินบริเวณด้านบนเมนบอร์ด",
            "กลุ่มเข็มสัญญาณฟรอนต์พาเนลเฮดเดอร์บริเวณมุมล่างขวาของเมนบอร์ด"
          ],
          answerIndex: 3,
          explanation: "Front Panel Headers (F_PANEL) คือกลุ่มพินสำหรับเชื่อมต่อปุ่ม Power, Reset และไฟ LED หน้าเคส"
        },
        {
          id: "E13",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "ในการประกอบเครื่องคอมพิวเตอร์ใหม่ ควรติดตั้งอุปกรณ์หลักอย่าง CPU, RAM และ SSD M.2 ตอนใดจึงสะดวกที่สุด?",
          choices: [
            "ติดตั้งลงบนเมนบอร์ดให้เรียบร้อยก่อนนำเมนบอร์ดยึดเข้ากับตัวเคส",
            "ยึดเมนบอร์ดเข้ากับเคสและต่อสายไฟทุกเส้นให้ครบก่อนจึงค่อยใส่ซีพียู",
            "ติดตั้งพาวเวอร์ซัพพลายและการ์ดจอเข้าเคสก่อนแล้วจึงสอดเมนบอร์ดตาม",
            "เสียบปลั๊กไฟบ้านเปิดเครื่องทดสอบเมนบอร์ดเปล่าก่อนใส่แรมและซีพียู"
          ],
          answerIndex: 0,
          explanation: "การติดตั้ง CPU, ซิลิโคน, ซิงก์ลม และ RAM ลงบนเมนบอร์ดภายนอกเคสก่อนช่วยให้ทำงานได้สะดวกและปลอดภัย"
        },
        {
          id: "E14",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "พอร์ตเชื่อมต่อด้านหลังเมนบอร์ดชนิดใดที่รองรับการส่งทั้งภาพความละเอียดสูงและเสียงดิจิทัลผ่านสายเส้นเดียว?",
          choices: [
            "พอร์ตแสดงผลแบบวีจีเอหัวสีน้ำเงินสิบห้าเข็มที่ส่งสัญญาณภาพแอนะล็อก",
            "พอร์ตเชื่อมต่อแบบเอชดีเอ็มไอที่ส่งทั้งสัญญาณภาพและเสียงดิจิทัล",
            "พอร์ตเชื่อมต่อแบบพีเอสทูสีม่วงและสีเขียวสำหรับเมาส์และคีย์บอร์ด",
            "พอร์ตแจ็กเสียงขนาดสามจุดห้ามิลลิเมตรสำหรับเชื่อมต่อไมโครโฟน"
          ],
          answerIndex: 1,
          explanation: "HDMI (High-Definition Multimedia Interface) ส่งสัญญาณภาพและเสียงดิจิทัลความคมชัดสูงในสายเส้นเดียว"
        },
        {
          id: "E15",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "เฟิร์มแวร์ตัวแรกที่ทำงานทันทีเมื่อกดปุ่มเปิดเครื่องคอมพิวเตอร์เพื่อตรวจสอบฮาร์ดแวร์และเริ่มบูตระบบคือข้อใด?",
          choices: [
            "โปรแกรมประมวลผลคำและตารางคำนวณที่ติดตั้งไว้ในโฟลเดอร์ผู้ใช้งาน",
            "โปรแกรมป้องกันไวรัสที่คอยตรวจสอบไฟล์ดาวน์โหลดจากเครือข่ายอินเทอร์เน็ต",
            "ไบออสหรือยูอีเอฟไอที่ฝังอยู่ในชิปหน่วยความจำบนแผงวงจรเมนบอร์ด",
            "ไดรเวอร์ควบคุมเครื่องพิมพ์เลเซอร์ที่เชื่อมต่อผ่านพอร์ตยูเอสบี"
          ],
          answerIndex: 2,
          explanation: "BIOS/UEFI คือเฟิร์มแวร์พื้นฐานบนเมนบอร์ดที่ทำหน้าที่ตรวจสอบอุปกรณ์ (POST) และส่งต่อการบูตให้ระบบปฏิบัติการ"
        }
      ],

      medium: [
        {
          id: "M01",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "หากเมนบอร์ดมีสล็อตแรม 4 ช่อง (A1, A2, B1, B2) และมีแรม 2 แถว ควรติดตั้งช่องใดเพื่อให้ทำงานแบบ Dual Channel?",
          choices: [
            "ติดตั้งลงในช่องที่สองและช่องที่สี่ตามคู่มือเพื่อให้ทำงานแบบคู่",
            "ติดตั้งติดกันในช่องที่หนึ่งและช่องที่สองเพื่อลดระยะทางเดินสัญญาณ",
            "ติดตั้งสลับฟันปลาในช่องที่หนึ่งและช่องที่สี่เพื่อให้ระบายความร้อนดี",
            "ติดตั้งเฉพาะช่องที่สามและช่องที่สี่เพื่อให้ใกล้กับพอร์ตจ่ายไฟหลัก"
          ],
          answerIndex: 0,
          explanation: "เมนบอร์ดส่วนใหญ่กำหนดให้ใส่แรม 2 แถวที่ช่อง A2 และ B2 (ช่องที่ 2 และ 4 นับจากซีพียู) เพื่อเปิดใช้งาน Dual Channel"
        },
        {
          id: "M02",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "นอตรองเมนบอร์ดสีทองเหลือง (Standoff) ที่ขันติดกับถาดรองในเคสมีประโยชน์สำคัญอย่างไร?",
          choices: [
            "ช่วยเพิ่มความเร็วในการรับส่งข้อมูลระหว่างซีพียูกับหน่วยความจำหลัก",
            "ช่วยยกเมนบอร์ดให้ลอยจากพื้นโลหะของเคสเพื่อป้องกันการลัดวงจรไฟฟ้า",
            "ช่วยยึดพาวเวอร์ซัพพลายให้ติดแน่นกับด้านล่างของเคสไม่ให้สั่นสะเทือน",
            "ช่วยเป็นตัวนำความร้อนจากชิปเซ็ตส่งผ่านไปยังฝาข้างกระจกนิรภัย"
          ],
          answerIndex: 1,
          explanation: "Standoff ช่วยเว้นระยะห่างระหว่างจุดบัดกรีใต้เมนบอร์ดกับแผ่นเหล็กของเคส ป้องกันไฟช็อตลัดวงจร"
        },
        {
          id: "M03",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "มาตรฐานฉลากรับรอง \"80 Plus\" ที่ติดอยู่บนตัวพาวเวอร์ซัพพลายบ่งบอกถึงคุณสมบัติใด?",
          choices: [
            "พาวเวอร์ซัพพลายสามารถจ่ายกำลังไฟเกินพิกัดได้อีกแปดสิบเปอร์เซ็นต์",
            "พัดลมระบายความร้อนในตัวเครื่องจะเริ่มหมุนเมื่ออุณหภูมิเกินแปดสิบองศา",
            "ประสิทธิภาพการแปลงพลังงานไฟฟ้าไม่ต่ำกว่าแปดสิบเปอร์เซ็นต์เมื่อใช้งาน",
            "รับประกันอายุการใช้งานต่อเนื่องยาวนานอย่างน้อยแปดสิบเดือนเต็ม"
          ],
          answerIndex: 2,
          explanation: "80 Plus รับรองว่า PSU มีประสิทธิภาพการแปลงไฟ AC เป็น DC อย่างน้อย 80% ลดการสูญเสียพลังงานเป็นความร้อน"
        },
        {
          id: "M04",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "เมื่อประกอบเครื่องเสร็จแล้วกดปุ่มเปิดเครื่องพบว่าพัดลมหมุนปกติแต่หน้าจอไม่มีภาพและไม่มีเสียง Beep ควรตรวจจุดใดก่อน?",
          choices: [
            "ถอดสายสัญญาณเสียงหน้าเคสออกแล้วเปลี่ยนสายแลนเส้นใหม่ทันที",
            "ฟอร์แมตฮาร์ดดิสก์ลูกใหม่แล้วติดตั้งระบบปฏิบัติการซ้ำอีกครั้ง",
            "เปลี่ยนความละเอียดหน้าจอมอนิเตอร์ให้ต่ำลงผ่านเมนูตั้งค่าบนตัวจอ",
            "ตรวจสอบการเสียบสายไฟเลี้ยงซีพียูแปดพินและลองถอดใส่แรมใหม่อีกครั้ง"
          ],
          answerIndex: 3,
          explanation: "อาการไฟเข้าพัดลมหมุนแต่ไม่ขึ้นภาพ มักเกิดจากลืมเสียบสายไฟ 8-pin CPU หรือหน้าสัมผัสแรม/การ์ดจอไม่แน่น"
        },
        {
          id: "M05",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "SSD แบบ M.2 NVMe แตกต่างจาก SSD แบบ M.2 SATA อย่างไรในด้านการเชื่อมต่อและความเร็ว?",
          choices: [
            "แบบเอ็นวีเอ็มอีสื่อสารผ่านเลนพีซีไอเอกซ์เพรสจึงทำความเร็วได้สูงกว่ามาก",
            "แบบซาต้าใช้ไฟเลี้ยงแรงดันสูงกว่าจึงถ่ายโอนไฟล์ขนาดใหญ่ได้เร็วกว่า",
            "แบบเอ็นวีเอ็มอีต้องต่อสายแพเพิ่มเข้ากับพอร์ตซาต้าบนเมนบอร์ดเสมอ",
            "แบบซาต้าสามารถติดตั้งแทนที่ช่องสล็อตแรมดีดีอาร์โฟร์ได้โดยตรง"
          ],
          answerIndex: 0,
          explanation: "SSD M.2 NVMe เชื่อมต่อผ่านบัส PCIe โดยตรง ทำให้มีความเร็วอ่านเขียนสูงกว่า M.2 SATA ที่วิ่งผ่านบัส SATA หลายเท่า"
        },
        {
          id: "M06",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "การต่อสายไฟจากพาวเวอร์ซัพพลายเข้ากับเมนบอร์ดและซีพียู ข้อใดจับคู่หัวต่อได้ถูกต้อง?",
          choices: [
            "ใช้หัวต่อหกพินเสียบเข้าช่องเมนบอร์ดและใช้หัวต่อซาต้าเสียบเข้าช่องซีพียู",
            "ใช้หัวต่อยี่สิบสี่พินเสียบเข้าเมนบอร์ดและใช้หัวต่อแปดพินเสียบเลี้ยงซีพียู",
            "ใช้หัวต่อโมเล็กซ์สี่พินเสียบเข้าช่องการ์ดจอและใช้หัวต่อแปดพินเสียบพัดลม",
            "ใช้หัวต่อพัดลมสามพินเสียบเข้าช่องไฟเลี้ยงซีพียูบริเวณมุมบนซ้ายบอร์ด"
          ],
          answerIndex: 1,
          explanation: "เมนบอร์ดใช้สายไฟหลัก 24-pin ATX และภาคจ่ายไฟซีพียูใช้สาย 8-pin (หรือ 4+4 pin) EPS/CPU"
        },
        {
          id: "M07",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "การจัดทิศทางลมไหลเวียนภายในเคส (Case Airflow) ตามหลักมาตรฐานควรจัดวางพัดลมอย่างไร?",
          choices: [
            "ตั้งพัดลมทุกตัวในเคสให้เป่าลมร้อนพุ่งเข้าหาศูนย์กลางเมนบอร์ดพร้อมกัน",
            "ตั้งพัดลมด้านหน้าและด้านล่างดูดลมออก ส่วนด้านหลังและด้านบนดูดลมเข้า",
            "ตั้งพัดลมด้านหน้าและด้านล่างดูดลมเย็นเข้า ส่วนด้านหลังและด้านบนเป่าลมออก",
            "ปิดช่องระบายอากาศด้านบนทั้งหมดเพื่อไม่ให้ฝุ่นละอองตกลงบนการ์ดจอ"
          ],
          answerIndex: 2,
          explanation: "อากาศร้อนลอยตัวขึ้นสูง จึงควรดูดลมเย็นเข้าจากด้านหน้า/ล่าง และระบายลมร้อนออกทางด้านหลัง/ด้านบน"
        },
        {
          id: "M08",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "หน่วยความจำ RAM ชนิด DDR5 มีจุดเด่นที่พัฒนาขึ้นจาก DDR4 อย่างไร?",
          choices: [
            "สามารถนำไปเสียบใช้งานร่วมกับสล็อตเมนบอร์ดรุ่นเก่าดีดีอาร์ทรีได้ทันที",
            "ลดจำนวนขาหน้าสัมผัสลงเหลือครึ่งหนึ่งเพื่อให้ติดตั้งง่ายขึ้นกว่าเดิม",
            "ตัดระบบจัดการพลังงานบนแผงแรมออกเพื่อลดต้นทุนการผลิตให้ถูกลง",
            "เพิ่มแบนด์วิดท์ความเร็วรับส่งข้อมูลและมีวงจรจัดการไฟบนตัวแรมเอง"
          ],
          answerIndex: 3,
          explanation: "DDR5 มีความเร็วสัญญาณนาฬิกาและแบนด์วิดท์สูงกว่า DDR4 พร้อมมีชิปจัดการพลังงาน (PMIC) บนโมดูลแรมโดยตรง"
        },
        {
          id: "M09",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "กระบวนการ POST (Power-On Self-Test) ที่เกิดขึ้นหลังเปิดเครื่องคอมพิวเตอร์มีวัตถุประสงค์ใด?",
          choices: [
            "ตรวจสอบความพร้อมของฮาร์ดแวร์พื้นฐานก่อนเริ่มโหลดระบบปฏิบัติการ",
            "สแกนหาไฟล์ขยะในถังรีไซเคิลและจัดเรียงข้อมูลบนฮาร์ดดิสก์อัตโนมัติ",
            "อัปเดตเวอร์ชันโปรแกรมเว็บเบราว์เซอร์และไดรเวอร์เครื่องพิมพ์ผ่านคลาวด์",
            "สำรองข้อมูลรูปภาพทั้งหมดของผู้ใช้ขึ้นสู่ระบบจัดเก็บข้อมูลออนไลน์"
          ],
          answerIndex: 0,
          explanation: "POST คือการทดสอบตัวเองของฮาร์ดแวร์หลัก (CPU, RAM, VGA) ทันทีที่เปิดเครื่อง หากผิดปกติจะแจ้งผ่าน Beep Code หรือไฟ LED"
        },
        {
          id: "M10",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "ชิปเซ็ต (Chipset) บนแผงวงจรเมนบอร์ดทำหน้าที่สำคัญต่อระบบคอมพิวเตอร์อย่างไร?",
          choices: [
            "ทำหน้าที่เก็บไฟล์ภาพยนตร์และเกมขนาดใหญ่แทนฮาร์ดดิสก์หลักของเครื่อง",
            "ทำหน้าที่ควบคุมการสื่อสารข้อมูลระหว่างซีพียู แรม สล็อต และพอร์ตต่างๆ",
            "ทำหน้าที่แปลงกระแสไฟฟ้าสลับจากปลั๊กผนังให้เป็นไฟฟ้าแรงดันต่ำ",
            "ทำหน้าที่ระบายความร้อนออกจากตัวการ์ดจอด้วยท่อนำความร้อนทองแดง"
          ],
          answerIndex: 1,
          explanation: "Chipset เปรียบเสมือนศูนย์ควบคุมการจราจรข้อมูล เชื่อมโยง CPU เข้ากับอุปกรณ์ต่อพ่วง สล็อต PCIe และพอร์ต I/O"
        },
        {
          id: "M11",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "เมื่อต้องการเปลี่ยนซิลิโคนระบายความร้อนซีพียูใหม่ ควรทำความสะอาดคราบซิลิโคนเก่าออกด้วยวิธีใด?",
          choices: [
            "ใช้น้ำยาล้างจานผสมน้ำอุ่นเทราดลงบนกระดองซีพียูขณะที่ยังอยู่ในซ็อกเก็ต",
            "ใช้กระดาษทรายละเอียดขัดหน้าสัมผัสโลหะจนเงาวับเพื่อลบรอยขีดข่วน",
            "ใช้ผ้าไร้ขนหรือสำลีชุบไอโซโพรพิลแอลกอฮอล์เช็ดคราบเก่าออกอย่างเบามือ",
            "ใช้ไขควงปากแบนขูดเนื้อซิลิโคนที่แห้งแข็งออกจนถึงเนื้อทองแดงด้านใน"
          ],
          answerIndex: 2,
          explanation: "ใช้ผ้าไร้ขนหรือคอตตอนบัดชุบ Isopropyl Alcohol (90% ขึ้นไป) เช็ดทำความสะอาดซิลิโคนเก่าเพราะระเหยไวและไม่ทิ้งคราบ"
        },
        {
          id: "M12",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "เหตุใดในการประกอบคอมพิวเตอร์จึงควรจัดเก็บสายไฟ (Cable Management) ไว้ด้านหลังถาดรองเมนบอร์ด?",
          choices: [
            "เพื่อเพิ่มความจุของหน่วยความจำสำรองให้สามารถเก็บข้อมูลได้มากขึ้น",
            "เพื่อป้องกันไม่ให้ระบบปฏิบัติการเกิดความผิดพลาดขณะอัปเดตซอฟต์แวร์",
            "เพื่อลดแรงดันไฟฟ้าที่จ่ายเข้าสู่การ์ดจอและพัดลมระบายความร้อน",
            "เพื่อไม่ให้สายไฟกีดขวางทางเดินลมเย็นและช่วยให้ตรวจซ่อมได้สะดวก"
          ],
          answerIndex: 3,
          explanation: "การจัดสายไฟให้เป็นระเบียบช่วยเปิดทางลมเย็นในเคส ลดความร้อนสะสม และง่ายต่อการบำรุงรักษาในอนาคต"
        },
        {
          id: "M13",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "หากเครื่องคอมพิวเตอร์เปิดติดแล้วแสดงข้อความ \"CMOS Checksum Error\" และเวลาของระบบรีเซ็ตเป็นค่าเริ่มต้น ควรแก้ปัญหาอย่างไร?",
          choices: [
            "เปลี่ยนถ่านกระดุมซีมอสก้อนใหม่บนเมนบอร์ดแล้วตั้งค่าวันที่เวลาใหม่",
            "ถอดการ์ดจอแยกออกแล้วเปลี่ยนไปใช้พอร์ตแสดงผลบนเมนบอร์ดแทน",
            "เพิ่มความจุของหน่วยความจำแรมให้มากกว่าสิบหกกิกะไบต์ขึ้นไป",
            "เปลี่ยนสายไฟเลี้ยงพาวเวอร์ซัพพลายเส้นใหม่ที่มีขนาดใหญ่กว่าเดิม"
          ],
          answerIndex: 0,
          explanation: "อาการวันที่รีเซ็ตและแจ้งเตือน CMOS Checksum Error เกิดจากถ่านกระดุม CR2032 บนเมนบอร์ดหมดอายุ"
        },
        {
          id: "M14",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "การติดตั้งการ์ดจอแยกประสิทธิภาพสูงรุ่นใหม่ควรเสียบลงในสล็อตใดบนเมนบอร์ดเพื่อให้ได้แบนด์วิดท์สูงสุด?",
          choices: [
            "สล็อตพีซีไอเอกซ์เพรสหนึ่งเลนขนาดสั้นบริเวณด้านล่างสุดของบอร์ด",
            "สล็อตพีซีไอเอกซ์เพรสสิบหกเลนช่องบนสุดที่เชื่อมต่อตรงกับซีพียู",
            "สล็อตสำหรับติดตั้งโมดูลไวไฟและบลูทูธขนาดเล็กบริเวณใกล้พอร์ตเสียง",
            "สล็อตหน่วยความจำหลักช่องริมขวาสุดที่อยู่ใกล้กับสายไฟเมนบอร์ด"
          ],
          answerIndex: 1,
          explanation: "สล็อต PCIe x16 ช่องแรกที่อยู่ใกล้ซีพียูมากที่สุดจะต่อตรงเข้ากับเลนของ CPU ให้ความเร็วสูงสุดในการส่งข้อมูลกราฟิก"
        },
        {
          id: "M15",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "หากประกอบคอมพิวเตอร์เสร็จแล้วเปิดเครื่องได้ยินเสียง Beep ยาว 1 ครั้ง สั้น 2 ครั้ง (รหัส AMI BIOS) มักเกิดจากอุปกรณ์ใด?",
          choices: [
            "พัดลมระบายความร้อนด้านหลังเคสหมุนช้ากว่าเกณฑ์ที่ระบบกำหนดไว้",
            "สายสัญญาณคีย์บอร์ดหรือเมาส์หลุดหลวมออกจากพอร์ตยูเอสบีด้านหลัง",
            "ระบบตรวจพบความผิดปกติของการ์ดจอหรือสายสัญญาณแสดงผลไม่แน่น",
            "ฮาร์ดดิสก์ลูกสำรองยังไม่ได้ทำการแบ่งพาร์ติชันและฟอร์แมตข้อมูล"
          ],
          answerIndex: 2,
          explanation: "ในรหัสเสียง AMI BIOS เสียงยาว 1 สั้น 2 มักแจ้งเตือนปัญหาเกี่ยวกับระบบแสดงผล/การ์ดจอ"
        }
      ],

      hard: [
        {
          id: "H01",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "ผู้ใช้งานประกอบเครื่องใหม่ด้วยซีพียูเจนเนอเรชันล่าสุดบนเมนบอร์ดรุ่นก่อนหน้าซึ่งรองรับซ็อกเก็ตเดียวกัน แต่เปิดไม่ติด ควรแก้ปัญหาอย่างไร?",
          choices: [
            "อัปเดตเฟิร์มแวร์ไบออสของเมนบอร์ดให้เป็นเวอร์ชันล่าสุดที่รองรับซีพียู",
            "ลดจำนวนแถวของหน่วยความจำแรมให้เหลือเพียงหนึ่งแถวในช่องริมสุด",
            "เปลี่ยนสายเชื่อมต่อจอภาพจากพอร์ตดิสเพลย์พอร์ตเป็นพอร์ตวีจีเอแทน",
            "สลับตำแหน่งการเสียบสายไฟเลี้ยงพัดลมซีพียูไปที่ช่องพัดลมตัวเคส"
          ],
          answerIndex: 0,
          explanation: "เมนบอร์ดรุ่นเก่าที่ผลิตก่อนซีพียูเจนใหม่ออกวางจำหน่าย จำเป็นต้อง Flash/Update BIOS (เช่นผ่าน BIOS Flashback) จึงจะรู้จักซีพียู"
        },
        {
          id: "H02",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "เครื่องคอมพิวเตอร์ทำงานปกติขณะใช้งานทั่วไป แต่เมื่อเปิดเกมกราฟิกหนักๆ เครื่องกลับดับวูบและรีสตาร์ตเองทันที สาเหตุใดเป็นไปได้มากที่สุด?",
          choices: [
            "ถ่านกระดุมซีมอสบนเมนบอร์ดเสื่อมสภาพทำให้ค่าเวลาของระบบคลาดเคลื่อน",
            "พาวเวอร์ซัพพลายจ่ายกำลังไฟไม่เพียงพอหรือเสื่อมสภาพขณะโหลดสูงสุด",
            "สายสัญญาณซาต้าของฮาร์ดดิสก์สำรองหลวมทำให้โปรแกรมเกมค้างชั่วคราว",
            "ความเร็วพอร์ตการ์ดเครือข่ายแลนลดลงเหลือหนึ่งร้อยเมกะบิตต่อวินาที"
          ],
          answerIndex: 1,
          explanation: "เมื่อ GPU และ CPU ทำงาน Full Load จะดึงกระแสไฟสูงขึ้นมาก หาก PSU จ่ายไฟไม่พอหรือแรงดันตก เครื่องจะดับรีสตาร์ตทันที"
        },
        {
          id: "H03",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "ภาคจ่ายไฟ VRM (Voltage Regulator Module) บนเมนบอร์ดที่มีคุณภาพสูงและมีฮีตซิงก์ขนาดใหญ่ส่งผลดีต่อระบบอย่างไร?",
          choices: [
            "ช่วยเพิ่มความจุของหน่วยความจำแคชระดับสามภายในซีพียูให้มากขึ้น",
            "ช่วยเร่งความเร็วในการอ่านเขียนข้อมูลของแฟลชไดรฟ์พอร์ตหน้าเคส",
            "ช่วยให้การจ่ายแรงดันไฟเลี้ยงซีพียูมีความนิ่งเสถียรและไม่ร้อนสะสม",
            "ช่วยลดเสียงรบกวนของลำโพงภายนอกเมื่อเปิดระดับเสียงสูงสุด"
          ],
          answerIndex: 2,
          explanation: "VRM แปลงไฟ +12V ให้เป็นแรงดันต่ำที่แม่นยำสำหรับ CPU หากภาคจ่ายไฟแข็งแรงและเย็นจะรองรับซีพียูรุ่นสูงได้เสถียรไม่ลดคล็อก"
        },
        {
          id: "H04",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "หากติดตั้งชุดระบายความร้อนด้วยน้ำแบบปิด (AIO Liquid Cooler) ตำแหน่งการวางหม้อน้ำแบบใดที่ควรหลีกเลี่ยงเพื่อป้องกันฟองอากาศสะสมในปั๊ม?",
          choices: [
            "ติดตั้งหม้อน้ำไว้บริเวณด้านบนสุดของเคสโดยให้พัดลมเป่าลมออกด้านบน",
            "ติดตั้งหม้อน้ำไว้บริเวณด้านหน้าเคสโดยให้จุดสูงสุดอยู่เหนือระดับปั๊ม",
            "ติดตั้งหม้อน้ำไว้บริเวณด้านข้างเคสโดยให้ท่อน้ำอยู่ด้านล่างของหม้อน้ำ",
            "ติดตั้งหม้อน้ำไว้บริเวณพื้นล่างสุดของเคสให้ปั๊มน้ำอยู่จุดสูงสุดของระบบ"
          ],
          answerIndex: 3,
          explanation: "ฟองอากาศจะลอยสู่จุดสูงสุดเสมอ หากวางหม้อน้ำไว้ต่ำกว่าปั๊ม ฟองอากาศจะไปค้างที่ปั๊มทำให้เกิดเสียงดังและระบายความร้อนแย่ลง"
        },
        {
          id: "H05",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "เมื่อเปิดใช้งานโปรไฟล์ XMP หรือ EXPO ในหน้าตั้งค่า BIOS/UEFI จะเกิดการเปลี่ยนแปลงใดกับระบบคอมพิวเตอร์?",
          choices: [
            "หน่วยความจำแรมจะทำงานที่ความเร็วบัสและค่าไทม์มิงตามสเปกที่โฆษณาไว้",
            "ความเร็วรอบของพัดลมการ์ดจอจะถูกปรับให้หมุนเต็มร้อยเปอร์เซ็นต์ตลอด",
            "ระบบปฏิบัติการจะถูกย้ายจากฮาร์ดดิสก์ไปยังหน่วยความจำแรมโดยอัตโนมัติ",
            "พอร์ตยูเอสบีทั้งหมดจะจ่ายกระแสไฟเพิ่มขึ้นเพื่อชาร์จอุปกรณ์พกพา"
          ],
          answerIndex: 0,
          explanation: "หากไม่เปิด XMP/EXPO แรมจะวิ่งที่ความเร็วพื้นฐาน JEDEC (เช่น 2133/4800 MHz) การเปิดโปรไฟล์นี้จะทำให้แรมวิ่งเต็มสเปก"
        },
        {
          id: "H06",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "เครื่องคอมพิวเตอร์เกิดอาการ Thermal Throttling (ลดความเร็วสัญญาณนาฬิกาอัตโนมัติ) ขณะประมวลผลหนัก ควรตรวจสอบและแก้ไขอย่างไร?",
          choices: [
            "เพิ่มความจุของฮาร์ดดิสก์สำรองและลบไฟล์ชั่วคราวออกจากหน้าเดสก์ท็อป",
            "ตรวจเช็กการแนบสนิทของฐานฮีตซิงก์ การทาซิลิโคน และรอบหมุนพัดลมซีพียู",
            "เปลี่ยนสายสัญญาณจอภาพเส้นใหม่และปรับอัตรารีเฟรชหน้าจอให้ลดลง",
            "รีเซ็ตค่าการเชื่อมต่อเครือข่ายไร้สายและอัปเดตไดรเวอร์การ์ดเสียง"
          ],
          answerIndex: 1,
          explanation: "Thermal Throttling คือกลไกป้องกันซีพียูไหม้เมื่ออุณหภูมิสูงเกินกำหนด เกิดจากซิลิโคนแห้ง ซิงก์ไม่แนบ หรือพัดลมระบายความร้อนไม่ทำงาน"
        },
        {
          id: "H07",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "เหตุใดเมนบอร์ดบางรุ่นเมื่อติดตั้ง SSD M.2 ลงในช่องที่สองแล้ว พอร์ต SATA บางช่องบนเมนบอร์ดจึงไม่สามารถใช้งานได้?",
          choices: [
            "เนื่องจากพาวเวอร์ซัพพลายตัดการจ่ายไฟให้พอร์ตซาต้าเพื่อประหยัดพลังงาน",
            "เนื่องจากระบบปฏิบัติการจำกัดจำนวนไดรฟ์เก็บข้อมูลไว้ไม่เกินสองลูก",
            "เนื่องจากช่องเชื่อมต่อดังกล่าวใช้เลนสัญญาณร่วมกันบนชิปเซ็ตเมนบอร์ด",
            "เนื่องจากความร้อนจากเอสเอสดีทำให้หัวต่อซาต้าขยายตัวจนหลุดหลวม"
          ],
          answerIndex: 2,
          explanation: "ชิปเซ็ตมีจำนวนเลน PCIe/SATA จำกัด เมนบอร์ดหลายรุ่นจึงออกแบบให้สล็อต M.2 รอง แชร์แบนด์วิดท์กับพอร์ต SATA บางพอร์ต"
        },
        {
          id: "H08",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "ในการต่อสายไฟเลี้ยงการ์ดจอระดับสูงที่ต้องการหัวต่อ 8-pin จำนวน 2 ช่อง วิธีใดปลอดภัยและเสถียรที่สุด?",
          choices: [
            "ใช้สายแยกสัญญาณจากหัวต่อโมเล็กซ์สี่พินมาแปลงเป็นหัวต่อแปดพินสองเส้น",
            "ใช้สายไฟเส้นเดียวที่มีหัวแยกพ่วงปลายทางเสียบเข้าทั้งสองช่องพร้อมกัน",
            "เสียบสายไฟเลี้ยงเพียงช่องเดียวแล้วลดความสว่างหน้าจอลงครึ่งหนึ่ง",
            "ใช้สายไฟพีซีไอเอกซ์เพรสแยกอิสระสองเส้นตรงจากพาวเวอร์ซัพพลาย"
          ],
          answerIndex: 3,
          explanation: "การใช้สาย PCIe 2 เส้นแยกอิสระจาก PSU ช่วยกระจายภาระกระแสไฟฟ้า ลดความร้อนสะสมที่สายไฟและขั้วต่อ"
        },
        {
          id: "H09",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "กรณีติดตั้งวินโดวส์รุ่นใหม่บน SSD NVMe แล้วตั้งค่าไบออสเป็นโหมด UEFI พร้อมเปิด Secure Boot จะต้องแบ่งพาร์ติชันดิสก์เป็นรูปแบบใด?",
          choices: [
            "รูปแบบจีพีทีที่รองรับการบูตแบบยูอีเอฟไอและดิสก์ขนาดเกินสองเทราไบต์",
            "รูปแบบเอ็มบีอาร์แบบดั้งเดิมที่รองรับระบบปฏิบัติการรุ่นเก่าสิบหกบิต",
            "รูปแบบแฟตสามสิบสองที่จำกัดขนาดไฟล์เดี่ยวไม่เกินสี่กิกะไบต์เท่านั้น",
            "รูปแบบซีดีเอฟเอสที่ใช้สำหรับการบันทึกข้อมูลลงแผ่นออปติคัลดิสก์"
          ],
          answerIndex: 0,
          explanation: "การบูตในโหมด UEFI จำเป็นต้องใช้ตารางพาร์ติชันแบบ GPT (GUID Partition Table)"
        },
        {
          id: "H10",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "บนเมนบอร์ดรุ่นใหม่มีไฟสถานะ EZ Debug LED 4 ดวง (CPU, DRAM, VGA, BOOT) หากเปิดเครื่องแล้วไฟสีขาวค้างที่ดวง VGA แสดงว่าเกิดอะไรขึ้น?",
          choices: [
            "ซ็อกเก็ตซีพียูมีขาพินโค้งงอทำให้ระบบไม่สามารถเริ่มต้นทำงานได้",
            "ระบบตรวจไม่พบการ์ดแสดงผลหรือการเชื่อมต่อการ์ดจอมีปัญหา",
            "ไม่พบระบบปฏิบัติการในอุปกรณ์เก็บข้อมูลจึงไม่สามารถบูตเข้าหน้าหลัก",
            "หน่วยความจำแรมทำงานผิดพลาดเนื่องจากตั้งค่าความเร็วบัสสูงเกินไป"
          ],
          answerIndex: 1,
          explanation: "ไฟ EZ Debug LED ค้างที่ตำแหน่ง VGA แสดงว่าขั้นตอน POST หยุดชะงักที่การตรวจสอบการ์ดจอหรือสัญญาณภาพ"
        },
        {
          id: "H11",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "หากเผลอตั้งค่า Overclock แรมใน BIOS สูงเกินไปจนเครื่องเปิดไม่ติดและไม่สามารถกดเข้าหน้า BIOS ได้ ควรแก้ไขด้วยวิธีใด?",
          choices: [
            "ถอดฮาร์ดดิสก์และเอสเอสดีทั้งหมดออกแล้วเสียบสลับช่องกันใหม่",
            "เปลี่ยนสายไฟเอซีเส้นใหม่ที่ต่อจากปลั๊กผนังเข้าพาวเวอร์ซัพพลาย",
            "ทำการเคลียร์ซีมอสด้วยการลัดวงจรพินจัมเปอร์หรือถอดถ่านไบออสออกชั่วคราว",
            "เป่าลมร้อนลงบนตัวชิปเซ็ตเมนบอร์ดเพื่อให้ค่าที่บันทึกไว้คลายตัว"
          ],
          answerIndex: 2,
          explanation: "การ Clear CMOS (ผ่านปุ่ม Clear CMOS, จัมเปอร์ JBAT1 หรือถอดถ่าน CR2032 2-3 นาที) จะคืนค่า BIOS กลับสู่ค่าโรงงาน"
        },
        {
          id: "H12",
          category: "อุปกรณ์ภายในคอมพิวเตอร์",
          question: "เหตุใดซีพียูตระกูลที่มีรหัสลงท้ายด้วยตัวอักษร \"F\" (เช่น Intel Core i5-14400F) จึงจำเป็นต้องติดตั้งการ์ดจอแยกเสมอ?",
          choices: [
            "เนื่องจากซีพียูรุ่นดังกล่าวตัดชุดคำสั่งการประมวลผลเสียงดิจิทัลออก",
            "เนื่องจากซีพียูรุ่นดังกล่าวไม่รองรับการเชื่อมต่อกับหน่วยความจำแรม",
            "เนื่องจากพอร์ตแสดงผลบนเมนบอร์ดจะถูกปิดใช้งานเมื่อใส่ฮาร์ดดิสก์",
            "เนื่องจากซีพียูรุ่นดังกล่าวไม่มีหน่วยประมวลผลกราฟิกในตัวติดตั้งมาให้"
          ],
          answerIndex: 3,
          explanation: "รหัสลงท้าย F หมายถึงไม่มี Integrated Graphics (iGPU) ในตัวซีพียู จึงต้องใช้การ์ดจอแยกจึงจะมีสัญญาณภาพออกจอ"
        },
        {
          id: "H13",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "การใช้เครื่องสำรองไฟ (UPS) ชนิด Pure Sine Wave มีความสำคัญอย่างไรต่อพาวเวอร์ซัพพลายที่มีวงจร Active PFC?",
          choices: [
            "ให้รูปคลื่นไฟฟ้าใกล้เคียงไฟบ้านจริงทำให้พาวเวอร์ซัพพลายทำงานเสถียรไม่ตัดดับ",
            "ช่วยเพิ่มความเร็วอินเทอร์เน็ตผ่านสายแลนให้ดาวน์โหลดไฟล์ได้เร็วขึ้น",
            "ช่วยลดอุณหภูมิของชิปหน่วยความจำการ์ดจอลงได้มากกว่าสิบองศาเซลเซียส",
            "ทำให้สามารถถอดเปลี่ยนแรมขณะเปิดเครื่องทำงานอยู่ได้โดยไม่ค้าง"
          ],
          answerIndex: 0,
          explanation: "PSU แบบ Active PFC ต้องการรูปคลื่นไซน์บริสุทธิ์ (Pure Sine Wave) เมื่อ UPS สำรองไฟ เพื่อไม่ให้วงจรเพาเวอร์ซัพพลายตัดการทำงาน"
        },
        {
          id: "H14",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "หากหน้าจอคอมพิวเตอร์ขึ้นจอฟ้า (BSOD) พร้อมรหัสข้อผิดพลาด \"MEMORY_MANAGEMENT\" บ่อยครั้ง เครื่องมือใดของ Windows ใช้ตรวจสอบแรมเบื้องต้นได้ทันที?",
          choices: [
            "เครื่องมือจัดเรียงข้อมูลบนจานแม่เหล็กและลบไฟล์ขยะในระบบ",
            "เครื่องมือวินโดวส์เมมโมรีไดแอกนอสติกที่รีสตาร์ตเพื่อสแกนหน่วยความจำ",
            "เครื่องมือปรับแต่งความละเอียดหน้าจอและตั้งค่าโปรไฟล์สีมอนิเตอร์",
            "เครื่องมือสำรองรายชื่อผู้ติดต่อและประวัติการเข้าชมเว็บไซต์"
          ],
          answerIndex: 1,
          explanation: "Windows Memory Diagnostic (mdsched.exe) ใช้ทดสอบข้อผิดพลาดของโมดูล RAM เบื้องต้นได้โดยไม่ต้องลงโปรแกรมเพิ่ม"
        },
        {
          id: "H15",
          category: "ขั้นตอนการประกอบและบำรุงรักษา",
          question: "ในการขันสกรูยึดชุดระบายความร้อนซีพียูที่มีนอต 4 มุม ควรขันนอตตามลำดับและลักษณะใดเพื่อไม่ให้หน้าสัมผัสเอียงหรือกระดองร้าว?",
          choices: [
            "ขันนอตตัวแรกให้แน่นสุดทีเดียวแล้วจึงไล่ขันตัวที่เหลือเรียงตามเข็มนาฬิกา",
            "ขันเฉพาะนอตสองตัวด้านบนให้แน่นเพื่อให้น้ำหนักกดลงด้านล่างเอง",
            "ขันนอตสลับมุมทแยงทีละน้อยสลับกันไปจนกระทั่งตึงมือครบทั้งสี่มุม",
            "ใช้สว่านไฟฟ้าปรับแรงบิดสูงสุดขันอัดนอตทุกตัวพร้อมกันอย่างรวดเร็ว"
          ],
          answerIndex: 2,
          explanation: "การขันนอตแบบไขว้ทแยงมุมทีละน้อย (X-pattern) ช่วยให้แรงกดกระจายสม่ำเสมอ ซิลิโคนแผ่ตัวเรียบ และไม่ทำให้ซ็อกเก็ตเสียหาย"
        }
      ]
    };

    // =========================================================================
    // SECTION 3: PROCEDURAL WEB AUDIO ENGINE (BGM + SFX)
    // =========================================================================

    const AudioEngine = (() => {
      let ctx = null;
      let bgmEnabled = true;
      let sfxEnabled = true;
      let bgmTimer = null;
      let noteStep = 0;

      // ทำนอง Tropical Marimba สนุกสนาน ผ่อนคลาย
      const MELODY = [
        523.25, 659.25, 783.99, 659.25,
        880.00, 783.99, 659.25, 587.33,
        523.25, 587.33, 659.25, 783.99,
        659.25, 523.25, 587.33, 0
      ];

      function init() {
        if (!ctx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (AudioCtx) ctx = new AudioCtx();
        }
        if (ctx && ctx.state === "suspended") {
          ctx.resume().catch(() => {});
        }
        if (bgmEnabled && !bgmTimer) {
          startBGM();
        }
      }

      function playTone(freq, duration = 0.18, type = "sine", vol = 0.12, delay = 0) {
        if (!ctx || !freq) return;
        const now = ctx.currentTime + delay;
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = type;
        osc.frequency.setValueAtTime(freq, now);
        gain.gain.setValueAtTime(0.0001, now);
        gain.gain.exponentialRampToValueAtTime(vol, now + 0.015);
        gain.gain.exponentialRampToValueAtTime(0.0001, now + duration);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start(now);
        osc.stop(now + duration + 0.02);
      }

      function startBGM() {
        if (bgmTimer) clearInterval(bgmTimer);
        bgmTimer = setInterval(() => {
          if (!bgmEnabled || !ctx || ctx.state !== "running") return;
          const freq = MELODY[noteStep % MELODY.length];
          if (freq > 0) {
            playTone(freq, 0.24, "triangle", 0.045, 0);
            if (noteStep % 4 === 0) {
              playTone(freq * 0.5, 0.3, "sine", 0.035, 0);
            }
          }
          noteStep++;
        }, 310);
      }

      function toggleBGM() {
        init();
        bgmEnabled = !bgmEnabled;
        document.getElementById("btn-toggle-bgm").textContent = `🎵 BGM: ${bgmEnabled ? "เปิด" : "ปิด"}`;
        if (bgmEnabled) startBGM();
      }

      function toggleSFX() {
        init();
        sfxEnabled = !sfxEnabled;
        document.getElementById("btn-toggle-sfx").textContent = `🔊 SFX: ${sfxEnabled ? "เปิด" : "ปิด"}`;
      }

      return {
        init,
        toggleBGM,
        toggleSFX,
        sfxRoll() {
          if (!sfxEnabled) return;
          init();
          [260, 340, 420, 520, 640].forEach((f, i) => playTone(f, 0.07, "square", 0.07, i * 0.055));
        },
        sfxHop() {
          if (!sfxEnabled) return;
          init();
          playTone(390, 0.09, "sine", 0.11, 0);
          playTone(540, 0.11, "sine", 0.09, 0.05);
        },
        sfxCoin() {
          if (!sfxEnabled) return;
          init();
          playTone(987.77, 0.12, "sine", 0.13, 0);
          playTone(1318.51, 0.26, "sine", 0.13, 0.08);
        },
        sfxCorrect() {
          if (!sfxEnabled) return;
          init();
          [523.25, 659.25, 783.99, 1046.5].forEach((f, i) => playTone(f, 0.18, "triangle", 0.13, i * 0.07));
        },
        sfxWrong() {
          if (!sfxEnabled) return;
          init();
          playTone(230, 0.22, "sawtooth", 0.11, 0);
          playTone(175, 0.32, "sawtooth", 0.11, 0.14);
        },
        sfxTick(urgent = false) {
          if (!sfxEnabled) return;
          init();
          playTone(urgent ? 880 : 660, 0.06, "sine", 0.09, 0);
        },
        sfxFanfare() {
          if (!sfxEnabled) return;
          init();
          const notes = [523.25, 659.25, 783.99, 1046.5, 783.99, 1046.5];
          notes.forEach((f, i) => playTone(f, 0.24, "triangle", 0.15, i * 0.12));
        }
      };
    })();

    // =========================================================================
    // SECTION 4: DYNAMIC BOARD DEFINITION & 2D CANVAS ENGINE
    // =========================================================================

    const ALL_STATIONS = [
      { id: "cpu",        name: "สถานีซีพียู (CPU)",            short: "CPU",        category: "อุปกรณ์ภายในคอมพิวเตอร์", color: "#00B4D8" },
      { id: "ram",        name: "สถานีแรม (RAM)",              short: "RAM",        category: "อุปกรณ์ภายในคอมพิวเตอร์", color: "#2EC4B6" },
      { id: "mainboard",  name: "สถานีเมนบอร์ด (Mainboard)",   short: "Mainboard",  category: "อุปกรณ์ภายในคอมพิวเตอร์", color: "#0077B6" },
      { id: "gpu",        name: "สถานีการ์ดจอ (GPU)",          short: "GPU",        category: "อุปกรณ์ภายในคอมพิวเตอร์", color: "#FF6B6B" },
      { id: "esd",        name: "สถานีป้องกัน ESD",            short: "ป้องกัน ESD", category: "ขั้นตอนการประกอบและบำรุงรักษา", color: "#F59F00" },
      { id: "psu",        name: "สถานีพาวเวอร์ซัพพลาย (PSU)", short: "PSU",        category: "อุปกรณ์ภายในคอมพิวเตอร์", color: "#495057" },
      { id: "ssd",        name: "สถานีเอสเอสดี (SSD M.2)",     short: "SSD M.2",    category: "อุปกรณ์ภายในคอมพิวเตอร์", color: "#0096C7" },
      { id: "hdd",        name: "สถานีฮาร์ดดิสก์ (HDD)",       short: "HDD",        category: "อุปกรณ์ภายในคอมพิวเตอร์", color: "#48CAE4" },
      { id: "cooler",     name: "สถานีฮีตซิงก์ & พัดลม",        short: "Heatsink",   category: "อุปกรณ์ภายในคอมพิวเตอร์", color: "#2EC4B6" },
      { id: "paste",      name: "สถานีซิลิโคนซีพียู",          short: "ซิลิโคน",    category: "ขั้นตอนการประกอบและบำรุงรักษา", color: "#FF7B00" },
      { id: "case",       name: "สถานีเคสและทิศทางลม",         short: "Case",       category: "อุปกรณ์ภายในคอมพิวเตอร์", color: "#339AF0" },
      { id: "cmos",       name: "สถานีถ่าน CMOS CR2032",       short: "CMOS",       category: "อุปกรณ์ภายในคอมพิวเตอร์", color: "#845EF7" },
      { id: "frontpanel", name: "สถานี Front Panel",          short: "F_PANEL",    category: "อุปกรณ์ภายในคอมพิวเตอร์", color: "#F06595" },
      { id: "io",         name: "สถานีพอร์ต I/O ด้านหลัง",      short: "I/O Ports",  category: "อุปกรณ์ภายในคอมพิวเตอร์", color: "#00B4D8" },
      { id: "cable",      name: "สถานีจัดสายไฟลงเคส",         short: "จัดสายไฟ",   category: "ขั้นตอนการประกอบและบำรุงรักษา", color: "#E6A924" },
      { id: "post",       name: "สถานีตรวจ POST & Beep",      short: "POST/Beep",  category: "ขั้นตอนการประกอบและบำรุงรักษา", color: "#1E9E92" },
      { id: "bios_cfg",   name: "สถานีตั้งค่า BIOS / UEFI",    short: "BIOS/UEFI",  category: "อุปกรณ์ภายในคอมพิวเตอร์", color: "#0077B6" },
      { id: "nic",        name: "สถานีการ์ดเครือข่าย LAN",      short: "LAN Card",   category: "อุปกรณ์ภายในคอมพิวเตอร์", color: "#2EC4B6" },
      { id: "power_pin",  name: "สถานีต่อสายไฟ ATX/PCIe",      short: "สาย ATX",    category: "ขั้นตอนการประกอบและบำรุงรักษา", color: "#FF6B6B" },
      { id: "dust",       name: "สถานีเป่าฝุ่น & บำรุงรักษา",    short: "เป่าฝุ่น",    category: "ขั้นตอนการประกอบและบำรุงรักษา", color: "#F59F00" }
    ];

    function getBoardSpecForPlayers(playerCount) {
      if (playerCount <= 3) {
        return { gridN: 5, totalTiles: 16, stationCount: 12, label: "5×5 (16 ช่อง • 12 สถานี)", tierText: "เหมาะสำหรับ 2–3 ทีม" };
      }
      if (playerCount <= 5) {
        return { gridN: 6, totalTiles: 20, stationCount: 16, label: "6×6 (20 ช่อง • 16 สถานี)", tierText: "เหมาะสำหรับ 4–5 ทีม" };
      }
      return { gridN: 7, totalTiles: 24, stationCount: 20, label: "7×7 (24 ช่อง • 20 สถานี)", tierText: "เหมาะสำหรับ 6–8 ทีม" };
    }

    function generateBoardTiles(playerCount) {
      const spec = getBoardSpecForPlayers(playerCount);
      const N = spec.gridN;
      const total = spec.totalTiles;
      const chestIndices = new Set([
        Math.floor(total * 0.25),
        Math.floor(total * 0.5),
        Math.floor(total * 0.75)
      ]);

      // ไล่พิกัดรอบนอกสี่เหลี่ยมจัตุรัสขนาด N x N ทวนเข็มนาฬิกาเริ่มจากมุมล่างซ้าย (0, N-1)
      const coords = [];
      for (let c = 0; c < N; c++) coords.push({ col: c, row: N - 1 });
      for (let r = N - 2; r >= 0; r--) coords.push({ col: N - 1, row: r });
      for (let c = N - 2; c >= 0; c--) coords.push({ col: c, row: 0 });
      for (let r = 1; r <= N - 2; r++) coords.push({ col: 0, row: r });

      const tiles = [];
      let stPtr = 0;
      for (let i = 0; i < total; i++) {
        const pos = coords[i];
        if (i === 0) {
          tiles.push({
            index: 0,
            type: "start",
            id: "start",
            name: "จุดเริ่มต้น (Beach Pier)",
            short: "START +200",
            color: "#FFD166",
            ...pos
          });
        } else if (chestIndices.has(i)) {
          tiles.push({
            index: i,
            type: "chest",
            id: "chest",
            name: "การ์ดโอกาส (Event Chest)",
            short: "การ์ดโอกาส",
            color: "#FF6B6B",
            ...pos
          });
        } else {
          const st = ALL_STATIONS[stPtr % ALL_STATIONS.length];
          stPtr++;
          tiles.push({
            index: i,
            type: "station",
            ...st,
            ...pos
          });
        }
      }
      return { spec, tiles };
    }

    const Board2D = (() => {
      let canvas, ctx;
      let width = 800, height = 600;
      let gridN = 5;
      let tiles = [];
      let tokens = [];
      let tileOwners = {};
      let playerColors = [];
      let activeTokenIdx = 0;
      let highlightedTileIdx = 0;
      let iconCache = {};
      let charCache = {};
      let particles = [];
      let floatingTexts = [];
      let diceState = {
        value: 6,
        rolling: false,
        angle: 0,
        scale: 1,
        yOffset: 0,
        cx: 0,
        cy: 0,
        size: 64
      };

      function cacheSVGImage(key, svgStr) {
        if (iconCache[key]) return iconCache[key];
        const img = new Image();
        const blob = new Blob([svgStr], { type: "image/svg+xml;charset=utf-8" });
        const url = URL.createObjectURL(blob);
        img.onload = () => URL.revokeObjectURL(url);
        img.src = url;
        iconCache[key] = img;
        return img;
      }

      function getCharImg(charId, mood = "normal") {
        const key = `${charId}_${mood}`;
        if (charCache[key]) return charCache[key];
        const img = new Image();
        const blob = new Blob([getCharacterSVG(charId, mood)], { type: "image/svg+xml;charset=utf-8" });
        const url = URL.createObjectURL(blob);
        img.onload = () => URL.revokeObjectURL(url);
        img.src = url;
        charCache[key] = img;
        return img;
      }

      function init() {
        canvas = document.getElementById("board-canvas");
        ctx = canvas.getContext("2d");
        resize();
        window.addEventListener("resize", resize);

        canvas.addEventListener("click", (ev) => {
          const rect = canvas.getBoundingClientRect();
          const mx = ev.clientX - rect.left;
          const my = ev.clientY - rect.top;
          if (Math.hypot(mx - diceState.cx, my - diceState.cy) <= diceState.size * 0.95) {
            GameApp.triggerRollFromBoard();
          }
        });

        requestAnimationFrame(loop);
      }

      function resize() {
        if (!canvas) return;
        const dpr = Math.min(window.devicePixelRatio || 1, 2);
        width = window.innerWidth;
        height = window.innerHeight;
        canvas.width = Math.floor(width * dpr);
        canvas.height = Math.floor(height * dpr);
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      }

      function buildBoard(playerCount) {
        const built = generateBoardTiles(playerCount);
        gridN = built.spec.gridN;
        tiles = built.tiles;
        tileOwners = {};
        tiles.forEach(t => cacheSVGImage(t.id, getStationSVG(t.id)));
        return tiles;
      }

      function spawnTokens(players) {
        playerColors = players.map(p => p.color);
        tokens = players.map((p, idx) => ({
          id: idx,
          charId: p.charId,
          color: p.color,
          tileIdx: 0,
          visualX: null,
          visualY: null,
          hopArc: 0,
          scaleX: 1,
          scaleY: 1,
          mood: "normal",
          idlePhase: idx * 0.9
        }));
        activeTokenIdx = 0;
        highlightedTileIdx = 0;
      }

      function setOwners(ownersObj) {
        tileOwners = { ...ownersObj };
      }

      function highlightActiveToken(idx) {
        activeTokenIdx = idx;
      }

      function highlightTile(idx) {
        highlightedTileIdx = idx;
      }

      function setTokenMood(idx, mood, durationMs = 1500) {
        if (!tokens[idx]) return;
        tokens[idx].mood = mood;
        if (mood !== "normal") {
          setTimeout(() => {
            if (tokens[idx]) tokens[idx].mood = "normal";
          }, durationMs);
        }
      }

      function getBoardMetrics() {
        const sideMargin = width > 920 ? 460 : 28;
        const topBottomMargin = width > 920 ? 156 : 210;
        const availW = Math.max(260, width - sideMargin);
        const availH = Math.max(260, height - topBottomMargin);
        const boardSize = Math.min(availW, availH, 680);
        const left = (width - boardSize) / 2;
        const top = (height - boardSize) / 2 + (width > 920 ? 2 : 12);
        const cellSize = boardSize / gridN;
        return { boardSize, left, top, cellSize };
      }

      function getTileCenter(tileIdx) {
        const m = getBoardMetrics();
        const t = tiles[tileIdx] || tiles[0];
        return {
          x: m.left + (t.col + 0.5) * m.cellSize,
          y: m.top + (t.row + 0.5) * m.cellSize,
          cellSize: m.cellSize
        };
      }

      function spawnBurst(x, y, color = "#FFD166", count = 14) {
        for (let i = 0; i < count; i++) {
          const ang = (Math.PI * 2 * i) / count + Math.random() * 0.4;
          const spd = 1.6 + Math.random() * 3.2;
          particles.push({
            x, y,
            vx: Math.cos(ang) * spd,
            vy: Math.sin(ang) * spd - 1.5,
            r: 3 + Math.random() * 4,
            color,
            life: 1
          });
        }
      }

      function spawnFloatingText(tileIdx, text, color = "#1E9E92") {
        const c = getTileCenter(tileIdx);
        floatingTexts.push({
          x: c.x,
          y: c.y - 24,
          text,
          color,
          life: 1
        });
        spawnBurst(c.x, c.y, color, 16);
      }

      function hopTokenStep(tokenIdx, fromTile, toTile) {
        return new Promise(resolve => {
          const tok = tokens[tokenIdx];
          if (!tok) { resolve(); return; }
          const p0 = getTileCenter(fromTile);
          const p1 = getTileCenter(toTile);
          const dur = 230;
          const t0 = performance.now();

          function step(now) {
            const p = Math.min(1, (now - t0) / dur);
            tok.visualX = p0.x + (p1.x - p0.x) * p;
            tok.visualY = p0.y + (p1.y - p0.y) * p;
            tok.hopArc = Math.sin(p * Math.PI) * 28;
            tok.scaleX = 1 - Math.sin(p * Math.PI) * 0.14;
            tok.scaleY = 1 + Math.sin(p * Math.PI) * 0.18;

            if (p < 1) {
              requestAnimationFrame(step);
            } else {
              tok.tileIdx = toTile;
              tok.visualX = null;
              tok.visualY = null;
              tok.hopArc = 0;
              tok.scaleX = 1.18;
              tok.scaleY = 0.84;
              spawnBurst(p1.x, p1.y + 10, "#90E0EF", 8);
              setTimeout(() => {
                tok.scaleX = 1;
                tok.scaleY = 1;
              }, 90);
              resolve();
            }
          }
          requestAnimationFrame(step);
        });
      }

      function rollDice2D(targetValue) {
        return new Promise(resolve => {
          diceState.rolling = true;
          const dur = 680;
          const t0 = performance.now();
          let lastFaceTick = 0;

          function step(now) {
            const p = Math.min(1, (now - t0) / dur);
            diceState.angle = p * Math.PI * 6;
            diceState.yOffset = -Math.abs(Math.sin(p * Math.PI * 2.5)) * 42 * (1 - p * 0.4);
            diceState.scale = 1 + Math.sin(p * Math.PI) * 0.32;

            if (now - lastFaceTick > 65 && p < 0.88) {
              diceState.value = 1 + Math.floor(Math.random() * 6);
              lastFaceTick = now;
            }

            if (p < 1) {
              requestAnimationFrame(step);
            } else {
              diceState.rolling = false;
              diceState.angle = 0;
              diceState.yOffset = 0;
              diceState.scale = 1;
              diceState.value = targetValue;
              spawnBurst(diceState.cx, diceState.cy, "#FFD166", 18);
              resolve();
            }
          }
          requestAnimationFrame(step);
        });
      }

      function drawRoundRect(x, y, w, h, r) {
        ctx.beginPath();
        ctx.moveTo(x + r, y);
        ctx.arcTo(x + w, y, x + w, y + h, r);
        ctx.arcTo(x + w, y + h, x, y + h, r);
        ctx.arcTo(x, y + h, x, y, r);
        ctx.arcTo(x, y, x + w, y, r);
        ctx.closePath();
      }

      function drawDiceFace(cx, cy, size, val, angle) {
        ctx.save();
        ctx.translate(cx, cy);
        ctx.rotate(angle);

        // เงาใต้ลูกเต๋า
        ctx.fillStyle = "rgba(18, 52, 67, 0.22)";
        drawRoundRect(-size / 2 + 4, -size / 2 + 7, size, size, 16);
        ctx.fill();

        // ตัวลูกเต๋า
        const grad = ctx.createLinearGradient(-size / 2, -size / 2, size / 2, size / 2);
        grad.addColorStop(0, "#FFFFFF");
        grad.addColorStop(1, "#F1F5F9");
        ctx.fillStyle = grad;
        ctx.strokeStyle = "#123443";
        ctx.lineWidth = 3.5;
        drawRoundRect(-size / 2, -size / 2, size, size, 16);
        ctx.fill();
        ctx.stroke();

        // จุดแต้ม 1-6
        const d = size * 0.25;
        const pips = {
          1: [[0, 0]],
          2: [[-d, -d], [d, d]],
          3: [[-d, -d], [0, 0], [d, d]],
          4: [[-d, -d], [d, -d], [-d, d], [d, d]],
          5: [[-d, -d], [d, -d], [0, 0], [-d, d], [d, d]],
          6: [[-d, -d], [d, -d], [-d, 0], [d, 0], [-d, d], [d, d]]
        };

        (pips[val] || pips[1]).forEach(([px, py]) => {
          ctx.beginPath();
          ctx.arc(px, py, size * 0.088, 0, Math.PI * 2);
          ctx.fillStyle = val === 1 || val === 6 ? "#FF6B6B" : "#123443";
          ctx.fill();
        });

        ctx.restore();
      }

      function loop(now) {
        ctx.clearRect(0, 0, width, height);
        if (!tiles.length) {
          requestAnimationFrame(loop);
          return;
        }

        const m = getBoardMetrics();
        const pad = 4;

        // 1. วาดฐานเกาะกระดาน
        ctx.save();
        ctx.fillStyle = "rgba(255, 255, 255, 0.42)";
        drawRoundRect(m.left - 12, m.top - 12, m.boardSize + 24, m.boardSize + 24, 28);
        ctx.fill();

        // เกาะรีสอร์ตตรงกลาง
        const innerLeft = m.left + m.cellSize;
        const innerTop = m.top + m.cellSize;
        const innerSize = m.boardSize - m.cellSize * 2;
        const islandGrad = ctx.createRadialGradient(
          innerLeft + innerSize * 0.5, innerTop + innerSize * 0.5, 16,
          innerLeft + innerSize * 0.5, innerTop + innerSize * 0.5, innerSize * 0.72
        );
        islandGrad.addColorStop(0, "#FFF9E2");
        islandGrad.addColorStop(0.75, "#FAF0CA");
        islandGrad.addColorStop(1, "#90E0EF");
        ctx.fillStyle = islandGrad;
        drawRoundRect(innerLeft + 4, innerTop + 4, innerSize - 8, innerSize - 8, 22);
        ctx.fill();

        // อนุสาวรีย์ชื่อเกมตรงกลางเกาะ
        const centerX = m.left + m.boardSize / 2;
        const centerY = m.top + m.boardSize / 2;
        ctx.fillStyle = "#0077B6";
        ctx.font = `800 ${Math.max(14, Math.floor(innerSize * 0.085))}px Kanit, sans-serif`;
        ctx.textAlign = "center";
        ctx.fillText("🏝️ เส้นทางเศรษฐีความรู้", centerX, innerTop + innerSize * 0.22);
        ctx.fillStyle = "#426777";
        ctx.font = `600 ${Math.max(11, Math.floor(innerSize * 0.052))}px Prompt, sans-serif`;
        ctx.fillText("กดลูกเต๋าตรงกลางเพื่อทอย!", centerX, innerTop + innerSize * 0.86);

        // 2. วาดช่องกระดานทั้ง 16 / 20 / 24 ช่อง
        tiles.forEach((t, idx) => {
          const x = m.left + t.col * m.cellSize + pad;
          const y = m.top + t.row * m.cellSize + pad;
          const w = m.cellSize - pad * 2;
          const h = m.cellSize - pad * 2;

          ctx.fillStyle = t.type === "start" ? "#FFF3BF" : t.type === "chest" ? "#FFE8E8" : "#FFFFFF";
          ctx.strokeStyle = idx === highlightedTileIdx ? "#FFD166" : "#123443";
          ctx.lineWidth = idx === highlightedTileIdx ? 4 : 2.5;
          drawRoundRect(x, y, w, h, 14);
          ctx.fill();
          ctx.stroke();

          // แถบสีด้านบนของช่อง
          ctx.fillStyle = t.color;
          drawRoundRect(x + 3, y + 3, w - 6, Math.max(14, h * 0.22), 9);
          ctx.fill();

          // ชื่อช่องย่อ
          ctx.fillStyle = "#FFFFFF";
          ctx.font = `700 ${Math.max(9, Math.floor(w * 0.145))}px Kanit, sans-serif`;
          ctx.textAlign = "center";
          ctx.fillText(t.short, x + w / 2, y + Math.max(13, h * 0.175), w - 10);

          // ไอคอน SVG ของช่อง
          const img = iconCache[t.id];
          if (img && img.complete) {
            const iconSize = w * 0.48;
            ctx.drawImage(img, x + (w - iconSize) / 2, y + h * 0.27, iconSize, iconSize);
          }

          // ธงเจ้าของสถานี
          const ownerIdx = tileOwners[idx];
          if (ownerIdx !== undefined && playerColors[ownerIdx]) {
            const flagCol = playerColors[ownerIdx];
            ctx.fillStyle = flagCol;
            ctx.strokeStyle = "#FFFFFF";
            ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.arc(x + w - 13, y + h - 13, 9, 0, Math.PI * 2);
            ctx.fill();
            ctx.stroke();

            ctx.fillStyle = "#FFFFFF";
            ctx.font = "800 9px Kanit, sans-serif";
            ctx.fillText(`P${ownerIdx + 1}`, x + w - 13, y + h - 10);
          }
        });

        // 3. วาดลูกเต๋า 2D ตรงกลางเกาะ
        diceState.cx = centerX;
        diceState.cy = centerY + 6;
        diceState.size = Math.min(72, innerSize * 0.28);
        drawDiceFace(
          diceState.cx,
          diceState.cy + diceState.yOffset,
          diceState.size * diceState.scale,
          diceState.value,
          diceState.angle
        );

        // 4. วาดตัวละคร Chibi Hero ทั้งหมด
        const byTile = {};
        tokens.forEach(tok => {
          if (!byTile[tok.tileIdx]) byTile[tok.tileIdx] = [];
          byTile[tok.tileIdx].push(tok);
        });

        tokens.forEach(tok => {
          const group = byTile[tok.tileIdx] || [tok];
          const slot = group.indexOf(tok);
          const count = group.length;
          const c = getTileCenter(tok.tileIdx);

          let offsetX = 0, offsetY = 0;
          if (count > 1 && tok.visualX === null) {
            const ang = (Math.PI * 2 * slot) / count;
            offsetX = Math.cos(ang) * (c.cellSize * 0.17);
            offsetY = Math.sin(ang) * (c.cellSize * 0.15);
          }

          const idleBob = tok.visualX === null ? Math.abs(Math.sin(now * 0.005 + tok.idlePhase)) * 4 : 0;
          const tx = (tok.visualX !== null ? tok.visualX : c.x) + offsetX;
          const ty = (tok.visualY !== null ? tok.visualY : c.y) + offsetY - tok.hopArc - idleBob;
          const tokSize = Math.min(54, c.cellSize * 0.62);

          ctx.save();
          ctx.translate(tx, ty);

          // วงแหวนสีประจำตัวใต้เท้า
          ctx.fillStyle = tok.color;
          ctx.strokeStyle = "#FFFFFF";
          ctx.lineWidth = 2.5;
          ctx.beginPath();
          ctx.ellipse(0, tokSize * 0.36 + tok.hopArc * 0.3, tokSize * 0.36, tokSize * 0.14, 0, 0, Math.PI * 2);
          ctx.fill();
          ctx.stroke();

          if (tok.id === activeTokenIdx) {
            ctx.strokeStyle = "#FFD166";
            ctx.lineWidth = 3;
            ctx.beginPath();
            ctx.ellipse(0, tokSize * 0.36 + tok.hopArc * 0.3, tokSize * 0.45, tokSize * 0.19, 0, 0, Math.PI * 2);
            ctx.stroke();
          }

          ctx.scale(tok.scaleX, tok.scaleY);
          const cImg = getCharImg(tok.charId, tok.mood);
          if (cImg && cImg.complete) {
            ctx.drawImage(cImg, -tokSize / 2, -tokSize * 0.56, tokSize, tokSize);
          }
          ctx.restore();
        });

        // 5. วาดละอองน้ำ/ทราย Particles และตัวเลขเหรียญลอย Floating Texts
        particles = particles.filter(pt => pt.life > 0);
        particles.forEach(pt => {
          pt.x += pt.vx;
          pt.y += pt.vy;
          pt.vy += 0.12;
          pt.life -= 0.035;
          ctx.globalAlpha = Math.max(0, pt.life);
          ctx.fillStyle = pt.color;
          ctx.beginPath();
          ctx.arc(pt.x, pt.y, pt.r, 0, Math.PI * 2);
          ctx.fill();
        });
        ctx.globalAlpha = 1;

        floatingTexts = floatingTexts.filter(ft => ft.life > 0);
        floatingTexts.forEach(ft => {
          ft.y -= 0.85;
          ft.life -= 0.018;
          ctx.globalAlpha = Math.max(0, ft.life);
          ctx.font = "800 18px Kanit, sans-serif";
          ctx.textAlign = "center";
          ctx.strokeStyle = "#FFFFFF";
          ctx.lineWidth = 4;
          ctx.strokeText(ft.text, ft.x, ft.y);
          ctx.fillStyle = ft.color;
          ctx.fillText(ft.text, ft.x, ft.y);
        });
        ctx.globalAlpha = 1;

        ctx.restore();
        requestAnimationFrame(loop);
      }

      return {
        init,
        buildBoard,
        spawnTokens,
        setOwners,
        highlightActiveToken,
        highlightTile,
        setTokenMood,
        hopTokenStep,
        rollDice2D,
        spawnFloatingText
      };
    })();

    // =========================================================================
    // SECTION 5: MAIN GAME CONTROLLER (GAME LOOP, RULES, POPUPS, PODIUM)
    // =========================================================================

    const STARTING_COINS = 1000;
    const START_BONUS = 200;
    const STATION_PRICE = 200;
    const STATION_TOLL = 300;

    const EVENT_CARDS = [
      {
        id: "buzzer",
        title: "⚡ ระบบล่ม! คำถามชิงไหวพริบทุกทีม",
        desc: "ทุกกลุ่มต้องตอบคำถามชิงไหวพริบ ใครกดปุ่มยกมือและตอบถูกก่อนรับโบนัส 200 เหรียญ!"
      },
      {
        id: "surge",
        title: "🔌 ไฟกระชากฉับพลัน!",
        desc: "เครื่องคอมพิวเตอร์เกิดไฟกระชาก ต้องจ่ายค่าซ่อมบำรุงอุปกรณ์ 150 เหรียญ",
        delta: -150
      },
      {
        id: "grant",
        title: "🚀 อัปเกรดฮาร์ดแวร์สำเร็จ!",
        desc: "ได้รับทุนสนับสนุนห้องปฏิบัติการคอมพิวเตอร์ +250 เหรียญ",
        delta: 250
      },
      {
        id: "clean",
        title: "💨 ทำความสะอาดฝุ่นในเคส!",
        desc: "เป่าฝุ่นและจัดสายไฟเรียบร้อย เครื่องทำงานเย็นลง รับโบนัส +150 เหรียญ",
        delta: 150
      },
      {
        id: "drypaste",
        title: "🌡️ ลืมทาซิลิโคนซีพียู!",
        desc: "อุณหภูมิซีพียูพุ่งสูง ต้องจ่ายค่าซิลิโคนระบายความร้อนใหม่ 100 เหรียญ",
        delta: -100
      },
      {
        id: "boost",
        title: "⚡ โอเวอร์คล็อกระบบเสถียร!",
        desc: "บูสต์ความเร็วสำเร็จ เดินหน้าเพิ่มอีก 2 ช่องทันที!",
        moveExtra: 2
      }
    ];

    const GameApp = (() => {
      const setupState = {
        players: [
          { name: "ทีมสายฟ้า CPU",   charId: "cpu",  color: "#FF6B6B" },
          { name: "ทีมโต้คลื่น RAM", charId: "ram",  color: "#00B4D8" },
          { name: "ทีมเชฟ GPU",      charId: "gpu",  color: "#F59F00" }
        ],
        selectedPlayerIndex: 0,
        difficulty: "medium",
        durationMinutes: 20,
        questionSeconds: 15
      };

      const state = {
        running: false,
        busy: false,
        currentTurn: 0,
        players: [],
        tiles: [],
        tileOwners: {},
        remainSeconds: 1200,
        unlimitedTime: false,
        clockHandle: null,
        qTimerHandle: null,
        usedQuestionIds: new Set(),
        pendingEndGame: false
      };

      function escapeHTML(str) {
        return String(str).replace(/[&<>"']/g, m => ({
          "&": "&amp;", "<": "&lt;", ">": "&gt;", "\"": "&quot;", "'": "&#39;"
        }[m]));
      }

      function initLobby() {
        const castPreview = document.getElementById("title-cast-preview");
        if (castPreview) {
          castPreview.innerHTML = CHARACTERS.map(c => `
            <div class="cast-item">
              ${getCharacterSVG(c.id)}
              <span>${c.short}</span>
            </div>
          `).join("");
        }
        renderLobbyPlayers();
      }

      function enterLobbyFromTitle() {
        AudioEngine.init();
        AudioEngine.sfxCorrect();
        document.getElementById("title-screen").style.display = "none";
        document.getElementById("lobby-screen").style.display = "flex";
        HostNetwork.ensureStarted();
        renderLobbyPlayers();
      }

      function backToTitle() {
        document.getElementById("lobby-screen").style.display = "none";
        document.getElementById("title-screen").style.display = "flex";
      }

      function addPlayer() {
        AudioEngine.init();
        if (setupState.players.length >= 8) return;
        const idx = setupState.players.length;
        const charObj = CHARACTERS[idx % CHARACTERS.length];
        const colObj = PLAYER_COLORS[idx % PLAYER_COLORS.length];
        setupState.players.push({
          name: `ทีม${charObj.short}`,
          charId: charObj.id,
          color: colObj.hex
        });
        setupState.selectedPlayerIndex = idx;
        renderLobbyPlayers();
      }

      function removePlayerAt(idx) {
        AudioEngine.init();
        if (setupState.players.length <= 2) return;
        setupState.players.splice(idx, 1);
        if (setupState.selectedPlayerIndex >= setupState.players.length) {
          setupState.selectedPlayerIndex = setupState.players.length - 1;
        }
        renderLobbyPlayers();
      }

      function removeSelectedPlayer() {
        removePlayerAt(setupState.selectedPlayerIndex);
      }

      function renderLobbyPlayers() {
        const grid = document.getElementById("lobby-players-grid");
        const count = setupState.players.length;
        if (setupState.selectedPlayerIndex >= count) {
          setupState.selectedPlayerIndex = Math.max(0, count - 1);
        }

        document.getElementById("player-count-label").textContent = count;
        const spec = getBoardSpecForPlayers(count);
        const sizeBadge = document.getElementById("board-size-badge");
        if (sizeBadge) {
          sizeBadge.textContent = `🗺️ กระดาน ${spec.label} (${spec.tierText})`;
        }

        const removeHeaderBtn = document.getElementById("btn-remove-player");
        removeHeaderBtn.disabled = count <= 2;
        removeHeaderBtn.textContent = `🗑️ ลบทีมที่เลือก (#${setupState.selectedPlayerIndex + 1})`;
        document.getElementById("btn-add-player").disabled = count >= 8;

        grid.innerHTML = setupState.players.map((p, idx) => {
          const isSelected = idx === setupState.selectedPlayerIndex;
          const isConnected = typeof HostNetwork !== "undefined" && HostNetwork.isTeamConnected(idx);

          const charButtons = CHARACTERS.map(c => `
            <button type="button" class="char-mini-btn ${p.charId === c.id ? "selected" : ""}"
              onclick="event.stopPropagation(); GameApp.setSetupChar(${idx}, '${c.id}')" title="${c.name}">
              ${getCharacterSVG(c.id)}
              <span>${c.short}</span>
            </button>
          `).join("");

          const colorButtons = PLAYER_COLORS.map(col => `
            <button type="button" class="color-swatch ${p.color === col.hex ? "selected" : ""}"
              style="background:${col.hex};" title="${col.name}"
              onclick="event.stopPropagation(); GameApp.setSetupColor(${idx}, '${col.hex}')"></button>
          `).join("");

          return `
            <div class="player-setup-card ${isSelected ? "selected-card" : ""}"
              style="border-color:${p.color};"
              onclick="GameApp.selectSetupPlayer(${idx})">
              <div class="player-setup-top">
                <div class="char-preview-box" style="border-color:${p.color};">
                  ${getCharacterSVG(p.charId)}
                </div>
                <div style="flex:1; min-width:0;">
                  <div class="card-top-actions">
                    <div style="font-size:0.74rem; font-weight:700; color:${p.color}; white-space:nowrap; overflow:hidden; text-overflow:ellipsis;">
                      ${isSelected ? "✅ " : ""}ทีมที่ ${idx + 1} • ${CHARACTERS.find(c => c.id === p.charId).short}
                    </div>
                    <button type="button" class="btn-delete-player"
                      ${count <= 2 ? "disabled" : ""}
                      title="${count <= 2 ? "ต้องมีอย่างน้อย 2 ทีม" : "ลบทีมนี้ออก"}"
                      onclick="event.stopPropagation(); GameApp.removePlayerAt(${idx})">
                      ✕ ลบ
                    </button>
                  </div>
                  <div style="margin-bottom:4px;">
                    ${isConnected
                      ? `<span class="device-status-tag">📱 เชื่อมต่อเครื่องนักเรียนแล้ว</span>`
                      : `<span class="device-status-tag host-only">🖥️ ควบคุมบนจอกลาง</span>`}
                  </div>
                  <input type="text" class="player-name-input" maxlength="20"
                    value="${escapeHTML(p.name)}"
                    onclick="event.stopPropagation(); GameApp.selectSetupPlayer(${idx}, true)"
                    oninput="GameApp.setSetupName(${idx}, this.value)"
                    placeholder="กรอกชื่อทีม..." />
                </div>
              </div>
              <div class="char-selector-grid">${charButtons}</div>
              <div class="color-palette">${colorButtons}</div>
            </div>
          `;
        }).join("");

        if (typeof HostNetwork !== "undefined") {
          HostNetwork.broadcastLobbyState();
        }
      }

      function startGame() {
        AudioEngine.init();
        AudioEngine.sfxCorrect();

        setupState.difficulty = document.getElementById("sel-difficulty").value;
        setupState.durationMinutes = Number(document.getElementById("sel-duration").value);
        setupState.questionSeconds = Number(document.getElementById("sel-qtimer").value);

        state.running = true;
        state.busy = false;
        state.currentTurn = 0;
        state.tileOwners = {};
        state.usedQuestionIds.clear();
        state.pendingEndGame = false;
        state.unlimitedTime = setupState.durationMinutes === 0;
        state.remainSeconds = setupState.durationMinutes * 60;

        state.players = setupState.players.map((p, idx) => ({
          id: idx,
          name: p.name.trim() || `ทีมที่ ${idx + 1}`,
          charId: p.charId,
          color: p.color,
          coins: STARTING_COINS,
          pos: 0,
          stations: 0
        }));

        state.tiles = Board2D.buildBoard(state.players.length);
        Board2D.spawnTokens(state.players);

        document.getElementById("lobby-screen").style.display = "none";
        document.getElementById("hud-layer").classList.add("active");

        updateHUD();
        startGameClock();
        setStatus(`ตาของ ${state.players[0].name} — กดปุ่มหรือคลิกลูกเต๋า 2D!`);
        HostNetwork.broadcastGameState("WAIT_ROLL");
      }

      function startGameClock() {
        if (state.clockHandle) clearInterval(state.clockHandle);
        const clockEl = document.getElementById("hud-clock");
        if (state.unlimitedTime) {
          clockEl.textContent = "ไม่จำกัดเวลา";
          return;
        }
        const renderClock = () => {
          const m = Math.floor(state.remainSeconds / 60);
          const s = state.remainSeconds % 60;
          clockEl.textContent = `${String(m).padStart(2, "0")}:${String(s).padStart(2, "0")}`;
        };
        renderClock();
        state.clockHandle = setInterval(() => {
          if (!state.running) return;
          state.remainSeconds--;
          renderClock();
          if (state.remainSeconds <= 0) {
            clearInterval(state.clockHandle);
            state.clockHandle = null;
            if (state.busy) {
              state.pendingEndGame = true;
            } else {
              finishGame();
            }
          }
        }, 1000);
      }

      function setStatus(text) {
        const el = document.getElementById("hud-status-text");
        if (el) el.textContent = text;
      }

      function showRollToast(text) {
        const el = document.getElementById("roll-toast");
        if (!el) return;
        el.textContent = text;
        el.classList.add("show");
        setTimeout(() => el.classList.remove("show"), 1600);
      }

      function updateHUD() {
        const cur = state.players[state.currentTurn];
        if (!cur) return;

        state.players.forEach(pl => { pl.stations = 0; });
        Object.values(state.tileOwners).forEach(ownerIdx => {
          if (state.players[ownerIdx]) state.players[ownerIdx].stations++;
        });

        const banner = document.getElementById("hud-turn-banner");
        banner.style.borderColor = cur.color;
        document.getElementById("hud-turn-avatar").innerHTML = getCharacterSVG(cur.charId);
        document.getElementById("hud-turn-name").textContent = cur.name;

        const half = Math.ceil(state.players.length / 2);
        document.getElementById("hud-players-left").innerHTML = state.players.slice(0, half).map(renderHUDPlayerCard).join("");
        document.getElementById("hud-players-right").innerHTML = state.players.slice(half).map(renderHUDPlayerCard).join("");

        document.getElementById("btn-roll-dice").disabled = state.busy || !state.running;
      }

      function renderHUDPlayerCard(p) {
        const isActive = p.id === state.currentTurn;
        const isMobile = typeof HostNetwork !== "undefined" && HostNetwork.isTeamConnected(p.id);
        return `
          <div class="hud-player-card ${isActive ? "active-turn" : ""}" style="border-color:${p.color};">
            ${isActive ? `<span class="turn-dot">ตาเดิน</span>` : ""}
            <div class="hud-p-avatar" style="border-color:${p.color};">
              ${getCharacterSVG(p.charId)}
            </div>
            <div class="hud-p-info">
              <div class="hud-p-name">${isMobile ? "📱 " : ""}P${p.id + 1}: ${escapeHTML(p.name)}</div>
              <div class="hud-p-stats">
                <span class="stat-coin">🪙 ${p.coins.toLocaleString()}</span>
                <span class="stat-prop">🚩 ${p.stations}</span>
              </div>
            </div>
          </div>
        `;
      }

      function openModal(html) {
        document.getElementById("modal-content").innerHTML = html;
        document.getElementById("modal-backdrop").classList.add("open");
      }

      function closeModal() {
        document.getElementById("modal-backdrop").classList.remove("open");
      }

      function showNoticeModal({ headerClass = "", svgId = "start", badge = "", title = "", bodyHTML = "", btnText = "ตกลง" }) {
        return new Promise(resolve => {
          openModal(`
            <div class="modal-header ${headerClass}">
              <div class="modal-svg-icon">${getStationSVG(svgId)}</div>
              <div>
                ${badge ? `<span class="modal-badge">${badge}</span>` : ""}
                <h3>${title}</h3>
              </div>
            </div>
            <div class="modal-body">
              ${bodyHTML}
              <div class="modal-actions">
                <button type="button" class="btn btn-primary" id="btn-modal-ok">${btnText}</button>
              </div>
            </div>
          `);
          document.getElementById("btn-modal-ok").onclick = () => {
            closeModal();
            resolve();
          };
        });
      }

      function pickQuestion(preferredCategory = null) {
        let pool = [];
        if (setupState.difficulty === "random") {
          pool = [...QUESTION_BANK.easy, ...QUESTION_BANK.medium, ...QUESTION_BANK.hard];
        } else {
          pool = [...(QUESTION_BANK[setupState.difficulty] || QUESTION_BANK.medium)];
        }

        let candidates = pool.filter(q => !state.usedQuestionIds.has(q.id));
        if (candidates.length === 0) {
          state.usedQuestionIds.clear();
          candidates = [...pool];
        }

        const catMatches = preferredCategory ? candidates.filter(q => q.category === preferredCategory) : [];
        const finalPool = catMatches.length > 0 ? catMatches : candidates;
        const chosen = finalPool[Math.floor(Math.random() * finalPool.length)];
        state.usedQuestionIds.add(chosen.id);
        return chosen;
      }

      function showQuestionModal({ tile, question, badge, subtitle, targetPlayerIdx = null }) {
        return new Promise(resolve => {
          const totalSec = setupState.questionSeconds;
          let remain = totalSec;
          let answered = false;
          const letters = ["ก", "ข", "ค", "ง"];

          openModal(`
            <div class="modal-header">
              <div class="modal-svg-icon">${getStationSVG(tile.id)}</div>
              <div>
                <span class="modal-badge">${badge} • ${question.category}</span>
                <h3>${tile.name}</h3>
                ${subtitle ? `<div style="font-size:0.84rem; opacity:0.95; margin-top:2px;">${subtitle}</div>` : ""}
              </div>
            </div>
            <div class="modal-body">
              <div class="q-timer-wrap">
                <div class="q-timer-bar-bg">
                  <div class="q-timer-bar-fill" id="q-bar-fill"></div>
                </div>
                <div class="q-timer-num" id="q-time-num">${remain} วิ</div>
              </div>
              <div class="q-text-box">${escapeHTML(question.question)}</div>
              <div class="choices-list" id="q-choices">
                ${question.choices.map((ch, idx) => `
                  <button type="button" class="choice-btn" data-idx="${idx}">
                    <span class="choice-letter">${letters[idx]}</span>
                    <span>${escapeHTML(ch)}</span>
                  </button>
                `).join("")}
              </div>
            </div>
          `);

          const finish = (isCorrect, timedOut, pickedIdx = -1) => {
            if (answered) return;
            answered = true;
            HostNetwork.clearActiveQuestionHandler();
            if (state.qTimerHandle) {
              clearInterval(state.qTimerHandle);
              state.qTimerHandle = null;
            }
            const btns = document.querySelectorAll("#q-choices .choice-btn");
            btns.forEach((b, i) => {
              b.disabled = true;
              if (i === question.answerIndex) b.classList.add("correct");
            });
            HostNetwork.broadcastQuestionResult({
              targetPlayerIdx,
              correct: isCorrect,
              timedOut,
              pickedIdx,
              correctIdx: question.answerIndex
            });
            setTimeout(() => {
              closeModal();
              resolve({ correct: isCorrect, timedOut, question });
            }, 850);
          };

          const submitChoice = (picked) => {
            if (answered) return;
            const btns = document.querySelectorAll("#q-choices .choice-btn");
            const btn = btns[picked];
            const isCorrect = picked === question.answerIndex;
            if (btn) btn.classList.add(isCorrect ? "correct" : "wrong");
            if (isCorrect) AudioEngine.sfxCorrect();
            else AudioEngine.sfxWrong();
            finish(isCorrect, false, picked);
          };

          HostNetwork.setActiveQuestionHandler(targetPlayerIdx, submitChoice);
          HostNetwork.broadcastQuestionPrompt({
            targetPlayerIdx,
            stationName: tile.name,
            category: question.category,
            badge,
            question: question.question,
            choices: question.choices,
            timeLimit: totalSec
          });

          document.querySelectorAll("#q-choices .choice-btn").forEach(btn => {
            btn.addEventListener("click", () => {
              submitChoice(Number(btn.dataset.idx));
            });
          });

          state.qTimerHandle = setInterval(() => {
            remain--;
            const pct = Math.max(0, (remain / totalSec) * 100);
            const bar = document.getElementById("q-bar-fill");
            const num = document.getElementById("q-time-num");
            if (bar) {
              bar.style.width = `${pct}%`;
              bar.classList.toggle("danger", remain <= 5);
            }
            if (num) {
              num.textContent = `${Math.max(0, remain)} วิ`;
              num.classList.toggle("danger", remain <= 5);
            }
            if (remain > 0 && remain <= 5) AudioEngine.sfxTick(remain <= 2);
            if (remain <= 0) {
              AudioEngine.sfxWrong();
              finish(false, true, -1);
            }
          }, 1000);
        });
      }

      async function handleRollClick() {
        if (!state.running || state.busy) return;
        AudioEngine.init();
        state.busy = true;
        updateHUD();

        const pIdx = state.currentTurn;
        const player = state.players[pIdx];
        const rolled = 1 + Math.floor(Math.random() * 6);

        setStatus(`🎲 ${player.name} กำลังทอยลูกเต๋า...`);
        HostNetwork.broadcastGameState("ROLLING", `${player.name} กำลังทอยลูกเต๋า...`);
        AudioEngine.sfxRoll();

        await Board2D.rollDice2D(rolled);

        showRollToast(`🎲 ${player.name} ทอยได้ ${rolled} แต้ม!`);
        setStatus(`🏃 ${player.name} เดินหน้า ${rolled} ช่อง!`);
        HostNetwork.broadcastGameState("MOVING", `${player.name} ทอยได้ ${rolled} แต้ม กำลังเดิน...`);
        await delay(300);

        await movePlayerSteps(pIdx, rolled);
        await resolveCurrentTile(pIdx);

        if (state.pendingEndGame) {
          finishGame();
          return;
        }

        state.currentTurn = (state.currentTurn + 1) % state.players.length;
        state.busy = false;
        Board2D.highlightActiveToken(state.currentTurn);
        Board2D.highlightTile(state.players[state.currentTurn].pos);
        updateHUD();
        setStatus(`ตาของ ${state.players[state.currentTurn].name} — กดปุ่มหรือคลิกลูกเต๋า 2D!`);
        HostNetwork.broadcastGameState("WAIT_ROLL");
      }

      async function movePlayerSteps(pIdx, steps) {
        const player = state.players[pIdx];
        const totalTiles = state.tiles.length;

        for (let s = 0; s < steps; s++) {
          const prev = player.pos;
          const next = (prev + 1) % totalTiles;
          AudioEngine.sfxHop();
          await Board2D.hopTokenStep(pIdx, prev, next);
          player.pos = next;
          Board2D.highlightTile(next);

          if (next === 0) {
            player.coins += START_BONUS;
            AudioEngine.sfxCoin();
            Board2D.spawnFloatingText(0, `+${START_BONUS} 🪙`, "#1E9E92");
            updateHUD();
            await showNoticeModal({
              headerClass: "gold",
              svgId: "start",
              badge: "โบนัสผ่านจุดเริ่มต้น",
              title: "🏖️ ผ่านจุดเริ่มต้น Beach Pier!",
              bodyHTML: `<p style="font-size:1.05rem; text-align:center;">
                <strong>${escapeHTML(player.name)}</strong> เดินผ่านจุดเริ่มต้น รับเงินสนับสนุนทันที <strong style="color:#1E9E92;">+${START_BONUS} เหรียญ</strong>!
              </p>`,
              btnText: "รับเหรียญและเดินต่อ!"
            });
          }
        }
      }

      async function resolveCurrentTile(pIdx) {
        const player = state.players[pIdx];
        const tile = state.tiles[player.pos];

        if (tile.type === "start") {
          return;
        }

        if (tile.type === "chest") {
          await handleEventChest(pIdx);
          return;
        }

        const ownerIdx = state.tileOwners[tile.index];
        if (ownerIdx === undefined) {
          await handleUnownedStation(pIdx, tile);
        } else if (ownerIdx === pIdx) {
          Board2D.setTokenMood(pIdx, "happy", 1400);
          await showNoticeModal({
            headerClass: "palm",
            svgId: tile.id,
            badge: "สถานีของคุณเอง",
            title: `🏝️ ยินดีต้อนรับกลับ ${tile.name}`,
            bodyHTML: `<p style="text-align:center; font-size:1rem;">
              <strong>${escapeHTML(player.name)}</strong> พักผ่อนริมทะเลในสถานีของตนเองอย่างสบายใจ ไม่มีค่าผ่านทาง!
            </p>`,
            btnText: "เยี่ยมเลย!"
          });
        } else {
          await handleOwnedStation(pIdx, ownerIdx, tile);
        }
      }

      async function handleUnownedStation(pIdx, tile) {
        const player = state.players[pIdx];
        const q = pickQuestion(tile.category);

        const res = await showQuestionModal({
          tile,
          question: q,
          badge: "สถานีว่าง • ตอบถูกเพื่อรับสิทธิ์ซื้อ",
          subtitle: `ผู้ตอบ: ${player.name}`,
          targetPlayerIdx: pIdx
        });

        if (res.correct) {
          Board2D.setTokenMood(pIdx, "happy", 1800);
          const canBuy = player.coins >= STATION_PRICE;
          const wantBuy = await new Promise(resolve => {
            openModal(`
              <div class="modal-header palm">
                <div class="modal-svg-icon">${getStationSVG(tile.id)}</div>
                <div>
                  <span class="modal-badge">ตอบคำถามถูกต้อง!</span>
                  <h3>🎉 ยินดีด้วย ${escapeHTML(player.name)}!</h3>
                </div>
              </div>
              <div class="modal-body">
                <p style="font-size:1rem; text-align:center;">
                  คุณตอบคำถามประจำ <strong>${tile.name}</strong> ได้ถูกต้อง!<br/>
                  ต้องการซื้อสถานีนี้ในราคา <strong>${STATION_PRICE} เหรียญ</strong> หรือไม่?
                  <br/><span style="font-size:0.86rem; color:var(--ink-soft);">(เงินคงเหลือปัจจุบัน: ${player.coins.toLocaleString()} เหรียญ)</span>
                </p>
                <div class="modal-actions">
                  <button type="button" class="btn btn-primary" id="btn-buy-yes" ${canBuy ? "" : "disabled"}>
                    🚩 ซื้อสถานี (${STATION_PRICE} เหรียญ)
                  </button>
                  <button type="button" class="btn btn-ghost" id="btn-buy-no">ผ่าน</button>
                </div>
              </div>
            `);
            document.getElementById("btn-buy-yes").onclick = () => { closeModal(); resolve(true); };
            document.getElementById("btn-buy-no").onclick = () => { closeModal(); resolve(false); };
          });

          if (wantBuy && canBuy) {
            player.coins -= STATION_PRICE;
            state.tileOwners[tile.index] = pIdx;
            Board2D.setOwners(state.tileOwners);
            AudioEngine.sfxCoin();
            Board2D.spawnFloatingText(tile.index, `-${STATION_PRICE} 🪙`, "#D94848");
            updateHUD();
            await showNoticeModal({
              headerClass: "gold",
              svgId: tile.id,
              badge: "ปักธงเจ้าของสถานีสำเร็จ",
              title: `🚩 ${escapeHTML(player.name)} เป็นเจ้าของ ${tile.name}!`,
              bodyHTML: `<p style="text-align:center;">
                หักเงิน <strong>${STATION_PRICE} เหรียญ</strong> และปักธงประจำทีมเรียบร้อย!<br/>
                หากทีมอื่นเดินตกช่องนี้และตอบคำถามไม่ผ่าน จะต้องจ่ายค่าผ่านทาง <strong>${STATION_TOLL} เหรียญ</strong>
              </p>`,
              btnText: "ดำเนินการต่อ"
            });
          }
        } else {
          Board2D.setTokenMood(pIdx, "sad", 1600);
          await showNoticeModal({
            headerClass: "coral",
            svgId: tile.id,
            badge: res.timedOut ? "⏰ หมดเวลาตอบคำถาม" : "❌ ตอบไม่ถูกต้อง",
            title: "เสียดายจัง! ยังไม่มีสิทธิ์ซื้อสถานีนี้",
            bodyHTML: `<div class="q-text-box" style="font-size:0.95rem;">
              <strong>💡 เฉลย:</strong> ${escapeHTML(q.explanation)}
            </div>`,
            btnText: "จบเทิร์น"
          });
        }
      }

      async function handleOwnedStation(visitorIdx, ownerIdx, tile) {
        const visitor = state.players[visitorIdx];
        const owner = state.players[ownerIdx];

        await new Promise(resolve => {
          openModal(`
            <div class="modal-header coral">
              <div class="modal-svg-icon">${getStationSVG(tile.id)}</div>
              <div>
                <span class="modal-badge">สถานีมีเจ้าของแล้ว • ค่าผ่านทาง ${STATION_TOLL} เหรียญ</span>
                <h3>🚩 พื้นที่ของ ${escapeHTML(owner.name)}</h3>
              </div>
            </div>
            <div class="modal-body">
              <p style="font-size:1rem; text-align:center; line-height:1.5;">
                <strong>${escapeHTML(visitor.name)}</strong> เดินตกช่อง <strong>${tile.name}</strong> ของ <strong>${escapeHTML(owner.name)}</strong>!<br/>
                ขอเชิญ <strong>เจ้าของสถานี (${escapeHTML(owner.name)})</strong> กดปุ่มด้านล่างเพื่อเปิดคำถามให้ผู้มาเยือนตอบ
              </p>
              <div class="modal-actions">
                <button type="button" class="btn btn-primary" id="btn-owner-open-q">
                  📢 เจ้าของสถานีกดเปิดคำถาม
                </button>
              </div>
            </div>
          `);
          document.getElementById("btn-owner-open-q").onclick = () => {
            closeModal();
            resolve();
          };
        });

        const q = pickQuestion(tile.category);
        const res = await showQuestionModal({
          tile,
          question: q,
          badge: `ท้าประลองเจ้าของสถานี • ${owner.name}`,
          subtitle: `ผู้มาเยือนที่ต้องตอบ: ${visitor.name}`,
          targetPlayerIdx: visitorIdx
        });

        if (res.correct) {
          Board2D.setTokenMood(visitorIdx, "happy", 1600);
          await showNoticeModal({
            headerClass: "palm",
            svgId: tile.id,
            badge: "🛡️ ป้องกันตัวสำเร็จ!",
            title: "🎉 รอดตัว! ตอบคำถามถูกต้อง ไม่ต้องเสียค่าผ่านทาง",
            bodyHTML: `<p style="text-align:center;">
              <strong>${escapeHTML(visitor.name)}</strong> ตอบคำถามประจำสถานีได้อย่างแม่นยำ รอดพ้นการจ่ายค่าผ่านทาง <strong>${STATION_TOLL} เหรียญ</strong>!
            </p>`,
            btnText: "ยอดเยี่ยม!"
          });
        } else {
          Board2D.setTokenMood(visitorIdx, "sad", 1600);
          Board2D.setTokenMood(ownerIdx, "happy", 1600);
          const paid = Math.min(visitor.coins, STATION_TOLL);
          visitor.coins -= paid;
          owner.coins += paid;
          AudioEngine.sfxCoin();
          Board2D.spawnFloatingText(tile.index, `-${paid} 🪙 / +${paid} 🪙`, "#FF6B6B");
          updateHUD();

          await showNoticeModal({
            headerClass: "coral",
            svgId: tile.id,
            badge: res.timedOut ? "⏰ หมดเวลา!" : "❌ ตอบผิด!",
            title: `💸 เสียค่าผ่านทาง ${paid} เหรียญ!`,
            bodyHTML: `
              <p style="text-align:center;">
                โอนเงิน <strong>${paid} เหรียญ</strong> จาก <strong>${escapeHTML(visitor.name)}</strong> ให้แก่เจ้าของสถานี <strong>${escapeHTML(owner.name)}</strong> เรียบร้อย!
              </p>
              <div class="q-text-box" style="font-size:0.92rem;">
                <strong>💡 เฉลย:</strong> ${escapeHTML(q.explanation)}
              </div>
            `,
            btnText: "รับทราบ"
          });
        }
      }

      async function handleEventChest(pIdx) {
        const player = state.players[pIdx];
        const card = EVENT_CARDS[Math.floor(Math.random() * EVENT_CARDS.length)];
        AudioEngine.sfxCoin();

        await new Promise(resolve => {
          openModal(`
            <div class="modal-header gold">
              <div class="modal-svg-icon">${getStationSVG("chest")}</div>
              <div>
                <span class="modal-badge">ช่องการ์ดโอกาส • ${escapeHTML(player.name)}</span>
                <h3>🎁 เปิดหีบสมบัติความรู้!</h3>
              </div>
            </div>
            <div class="modal-body">
              <div class="event-flip-card">
                <h3 style="font-size:1.25rem; color:var(--ocean-dark); margin-bottom:8px;">${card.title}</h3>
                <p style="font-size:1rem; line-height:1.5;">${card.desc}</p>
              </div>
              <div class="modal-actions">
                <button type="button" class="btn btn-primary" id="btn-event-go">ดำเนินการตามการ์ด!</button>
              </div>
            </div>
          `);
          document.getElementById("btn-event-go").onclick = () => {
            closeModal();
            resolve();
          };
        });

        if (card.id === "buzzer") {
          await runBuzzerChallenge();
        } else if (typeof card.delta === "number") {
          const actual = card.delta < 0 ? -Math.min(player.coins, Math.abs(card.delta)) : card.delta;
          player.coins += actual;
          if (actual >= 0) {
            AudioEngine.sfxCoin();
            Board2D.setTokenMood(pIdx, "happy", 1400);
            Board2D.spawnFloatingText(player.pos, `+${actual} 🪙`, "#1E9E92");
          } else {
            AudioEngine.sfxWrong();
            Board2D.setTokenMood(pIdx, "sad", 1400);
            Board2D.spawnFloatingText(player.pos, `${actual} 🪙`, "#D94848");
          }
          updateHUD();
        } else if (card.moveExtra) {
          await movePlayerSteps(pIdx, card.moveExtra);
          await resolveCurrentTile(pIdx);
        }
      }

      async function runBuzzerChallenge() {
        const q = pickQuestion();
        const rewardAmount = 200;
        const letters = ["ก", "ข", "ค", "ง"];
        let selectedTeamIdx = null;
        const eliminated = new Set();

        const winnerIdx = await new Promise(resolve => {
          const selectBuzzerTeam = (teamIdx) => {
            if (eliminated.has(teamIdx) || selectedTeamIdx !== null) return;
            AudioEngine.sfxTick(true);
            selectedTeamIdx = teamIdx;
            HostNetwork.broadcastBuzzerState({
              question: q.question,
              choices: q.choices,
              selectedTeamIdx,
              eliminated: Array.from(eliminated)
            });
            renderBuzzerModal();
          };

          const submitBuzzerChoice = (picked) => {
            if (selectedTeamIdx === null) return;
            const btns = document.querySelectorAll("#buzzer-choices .choice-btn");
            const btn = btns[picked];
            if (picked === q.answerIndex) {
              if (btn) btn.classList.add("correct");
              AudioEngine.sfxCorrect();
              const win = selectedTeamIdx;
              HostNetwork.clearBuzzerHandlers();
              setTimeout(() => { closeModal(); resolve(win); }, 700);
            } else {
              if (btn) btn.classList.add("wrong");
              AudioEngine.sfxWrong();
              eliminated.add(selectedTeamIdx);
              selectedTeamIdx = null;
              if (eliminated.size >= state.players.length) {
                HostNetwork.clearBuzzerHandlers();
                setTimeout(() => { closeModal(); resolve(-1); }, 650);
              } else {
                HostNetwork.broadcastBuzzerState({
                  question: q.question,
                  choices: q.choices,
                  selectedTeamIdx: null,
                  eliminated: Array.from(eliminated)
                });
                setTimeout(renderBuzzerModal, 500);
              }
            }
          };

          HostNetwork.setBuzzerHandlers(selectBuzzerTeam, submitBuzzerChoice);
          HostNetwork.broadcastBuzzerState({
            question: q.question,
            choices: q.choices,
            selectedTeamIdx: null,
            eliminated: []
          });

          const renderBuzzerModal = () => {
            openModal(`
              <div class="modal-header coral">
                <div class="modal-svg-icon">${getStationSVG("chest")}</div>
                <div>
                  <span class="modal-badge">โหมดชิงไหวพริบทุกทีม • โบนัส +${rewardAmount} เหรียญ</span>
                  <h3>⚡ ระบบล่ม! ใครยกมือและตอบถูกก่อนรับรางวัล!</h3>
                </div>
              </div>
              <div class="modal-body">
                <div class="q-text-box">${escapeHTML(q.question)}</div>
                <div>
                  <div style="font-size:0.86rem; font-weight:700; color:#0077B6; margin-bottom:6px;">
                    1️⃣ เลือกทีมที่กดยกมือเร็วที่สุด (หรือนักเรียนกดยกมือจากเครื่องตนเอง):
                  </div>
                  <div class="buzzer-grid" id="buzzer-teams">
                    ${state.players.map((pl, idx) => `
                      <button type="button" class="buzzer-team-btn ${selectedTeamIdx === idx ? "selected" : ""}"
                        style="border-color:${pl.color};"
                        data-team="${idx}" ${eliminated.has(idx) ? "disabled" : ""}>
                        ${getCharacterSVG(pl.charId)}
                        <span style="overflow:hidden; text-overflow:ellipsis; white-space:nowrap;">
                          ✋ ${escapeHTML(pl.name)}
                        </span>
                      </button>
                    `).join("")}
                  </div>
                </div>
                <div>
                  <div style="font-size:0.86rem; font-weight:700; color:#0077B6; margin-bottom:6px;">
                    ${selectedTeamIdx === null
                      ? "2️⃣ (กรุณากดเลือกทีมที่ยกมือก่อน จึงจะกดเลือกคำตอบได้)"
                      : `2️⃣ ทีม <strong>${escapeHTML(state.players[selectedTeamIdx].name)}</strong> เลือกคำตอบเลย!`}
                  </div>
                  <div class="choices-list" id="buzzer-choices">
                    ${q.choices.map((ch, i) => `
                      <button type="button" class="choice-btn" data-idx="${i}" ${selectedTeamIdx === null ? "disabled" : ""}>
                        <span class="choice-letter">${letters[i]}</span>
                        <span>${escapeHTML(ch)}</span>
                      </button>
                    `).join("")}
                  </div>
                </div>
                <div class="modal-actions">
                  <button type="button" class="btn btn-ghost btn-sm" id="btn-buzzer-skip">ข้าม (ไม่มีทีมตอบถูก)</button>
                </div>
              </div>
            `);

            document.querySelectorAll("#buzzer-teams .buzzer-team-btn").forEach(btn => {
              btn.addEventListener("click", () => selectBuzzerTeam(Number(btn.dataset.team)));
            });
            document.querySelectorAll("#buzzer-choices .choice-btn").forEach(btn => {
              btn.addEventListener("click", () => submitBuzzerChoice(Number(btn.dataset.idx)));
            });
            document.getElementById("btn-buzzer-skip").onclick = () => {
              HostNetwork.clearBuzzerHandlers();
              closeModal();
              resolve(-1);
            };
          };

          renderBuzzerModal();
        });

        if (winnerIdx >= 0 && state.players[winnerIdx]) {
          const winTeam = state.players[winnerIdx];
          winTeam.coins += rewardAmount;
          AudioEngine.sfxCoin();
          Board2D.setTokenMood(winnerIdx, "happy", 1800);
          Board2D.spawnFloatingText(winTeam.pos, `+${rewardAmount} 🪙`, "#1E9E92");
          updateHUD();

          await showNoticeModal({
            headerClass: "gold",
            svgId: "chest",
            badge: "ผู้ชนะรอบชิงไหวพริบ!",
            title: `🏆 ทีม ${escapeHTML(winTeam.name)} รับโบนัส +${rewardAmount} เหรียญ!`,
            bodyHTML: `<div class="q-text-box" style="font-size:0.94rem;"><strong>💡 เฉลย:</strong> ${escapeHTML(q.explanation)}</div>`,
            btnText: "ยอดเยี่ยม!"
          });
        }
      }

      function requestEndGame() {
        if (!state.running) return;
        openModal(`
          <div class="modal-header coral">
            <div class="modal-svg-icon">${getStationSVG("start")}</div>
            <div>
              <span class="modal-badge">ยืนยันการสรุปผล</span>
              <h3>🏁 ต้องการจบเกมและคำนวณคะแนนเลยหรือไม่?</h3>
            </div>
          </div>
          <div class="modal-body">
            <p style="text-align:center;">
              ระบบจะรวม <strong>เงินสดคงเหลือ + มูลค่าสถานีที่ครอบครอง (สถานีละ ${STATION_PRICE} เหรียญ)</strong> เพื่อจัดอันดับผู้ชนะ
            </p>
            <div class="modal-actions">
              <button type="button" class="btn btn-primary" id="btn-confirm-end">🏆 สรุปผลผู้ชนะทันที</button>
              <button type="button" class="btn btn-ghost" id="btn-cancel-end">เล่นต่อ</button>
            </div>
          </div>
        `);
        document.getElementById("btn-confirm-end").onclick = () => {
          closeModal();
          finishGame();
        };
        document.getElementById("btn-cancel-end").onclick = closeModal;
      }

      function finishGame() {
        state.running = false;
        state.busy = false;
        if (state.clockHandle) {
          clearInterval(state.clockHandle);
          state.clockHandle = null;
        }
        closeModal();
        AudioEngine.sfxFanfare();

        state.players.forEach(pl => { pl.stations = 0; });
        Object.values(state.tileOwners).forEach(ownerIdx => {
          if (state.players[ownerIdx]) state.players[ownerIdx].stations++;
        });

        const ranked = state.players.map(p => ({
          ...p,
          stationValue: p.stations * STATION_PRICE,
          netWorth: p.coins + p.stations * STATION_PRICE
        })).sort((a, b) => b.netWorth - a.netWorth || b.coins - a.coins);

        const p1 = ranked[0];
        const p2 = ranked[1];
        const p3 = ranked[2];

        const podHTML = [
          p2 ? `<div class="podium-col">
            <div class="podium-avatar">${getCharacterSVG(p2.charId, "happy")}</div>
            <div style="font-family:'Kanit',sans-serif; font-weight:700; font-size:0.9rem;">${escapeHTML(p2.name)}</div>
            <div class="podium-block podium-2"><div style="font-size:1.3rem;">🥈 อันดับ 2</div><div>${p2.netWorth.toLocaleString()} 🪙</div></div>
          </div>` : "",
          p1 ? `<div class="podium-col">
            <div style="font-size:1.6rem;">👑</div>
            <div class="podium-avatar">${getCharacterSVG(p1.charId, "happy")}</div>
            <div style="font-family:'Kanit',sans-serif; font-weight:800; font-size:1rem;">${escapeHTML(p1.name)}</div>
            <div class="podium-block podium-1"><div style="font-size:1.45rem;">🥇 แชมป์!</div><div>${p1.netWorth.toLocaleString()} 🪙</div></div>
          </div>` : "",
          p3 ? `<div class="podium-col">
            <div class="podium-avatar">${getCharacterSVG(p3.charId, "happy")}</div>
            <div style="font-family:'Kanit',sans-serif; font-weight:700; font-size:0.9rem;">${escapeHTML(p3.name)}</div>
            <div class="podium-block podium-3"><div style="font-size:1.2rem;">🥉 อันดับ 3</div><div>${p3.netWorth.toLocaleString()} 🪙</div></div>
          </div>` : ""
        ].join("");

        document.getElementById("podium-content").innerHTML = `
          <h2 style="font-size:1.8rem; color:var(--ocean-dark);">🏆 สรุปผลผู้ชนะ — เส้นทางเศรษฐีความรู้</h2>
          <div class="podium-stage">${podHTML}</div>
          <div style="display:flex; flex-direction:column; gap:8px; text-align:left;">
            ${ranked.map((r, i) => `
              <div class="stu-rank-row" style="border-color:${r.color};">
                <strong style="font-family:'Kanit',sans-serif; min-width:34px;">#${i + 1}</strong>
                ${getCharacterSVG(r.charId)}
                <div style="flex:1;">
                  <strong style="font-family:'Kanit',sans-serif;">${escapeHTML(r.name)}</strong>
                  <div style="font-size:0.8rem; color:var(--ink-soft);">
                    เงินสด ${r.coins.toLocaleString()} + มูลค่าสถานี ${r.stationValue.toLocaleString()} (${r.stations} แห่ง)
                  </div>
                </div>
                <strong style="font-family:'Kanit',sans-serif; font-size:1.1rem; color:#0077B6;">
                  ${r.netWorth.toLocaleString()} 🪙
                </strong>
              </div>
            `).join("")}
          </div>
          <div class="modal-actions">
            <button type="button" class="btn btn-primary" onclick="GameApp.backToLobby()">🔄 เล่นใหม่อีกครั้ง</button>
          </div>
        `;

        document.getElementById("podium-screen").classList.add("open");
        HostNetwork.broadcastGameOver(ranked);
      }

      function backToLobby() {
        document.getElementById("podium-screen").classList.remove("open");
        document.getElementById("hud-layer").classList.remove("active");
        document.getElementById("lobby-screen").style.display = "flex";
        renderLobbyPlayers();
      }

      function delay(ms) {
        return new Promise(res => setTimeout(res, ms));
      }

      return {
        initLobby,
        enterLobbyFromTitle,
        backToTitle,
        backToLobby,
        addPlayer,
        removeSelectedPlayer,
        removePlayerAt,
        startGame,
        requestEndGame,
        getSetupState() { return setupState; },
        getGameState() { return state; },
        renderLobbyPlayers,
        updateHUD,
        triggerRemoteRoll(teamIdx) {
          if (!state.running || state.busy) return;
          if (state.currentTurn !== teamIdx) return;
          handleRollClick();
        },
        claimOrCreateTeamFromStudent(payload) {
          if (state.running) return -1;
          if (payload.mode === "claim" && typeof payload.teamIdx === "number" && setupState.players[payload.teamIdx]) {
            if (payload.customName && payload.customName.trim()) {
              setupState.players[payload.teamIdx].name = payload.customName.trim().slice(0, 20);
            }
            renderLobbyPlayers();
            return payload.teamIdx;
          }
          if (payload.mode === "create" && setupState.players.length < 8) {
            const idx = setupState.players.length;
            const charObj = CHARACTERS.find(c => c.id === payload.charId) || CHARACTERS[idx % CHARACTERS.length];
            const colObj = PLAYER_COLORS[idx % PLAYER_COLORS.length];
            setupState.players.push({
              name: (payload.customName || `ทีม${charObj.short}`).trim().slice(0, 20),
              charId: charObj.id,
              color: payload.color || colObj.hex
            });
            renderLobbyPlayers();
            return idx;
          }
          return -1;
        },
        selectSetupPlayer(idx, silent = false) {
          if (setupState.selectedPlayerIndex === idx) return;
          setupState.selectedPlayerIndex = idx;
          if (!silent) renderLobbyPlayers();
        },
        triggerRollFromBoard() {
          handleRollClick();
        },
        setSetupName(idx, val) {
          if (setupState.players[idx]) {
            setupState.players[idx].name = val;
            HostNetwork.broadcastLobbyState();
          }
        },
        setSetupChar(idx, charId) {
          AudioEngine.init();
          if (setupState.players[idx]) {
            setupState.players[idx].charId = charId;
            setupState.selectedPlayerIndex = idx;
            renderLobbyPlayers();
          }
        },
        setSetupColor(idx, hex) {
          AudioEngine.init();
          if (setupState.players[idx]) {
            setupState.players[idx].color = hex;
            setupState.selectedPlayerIndex = idx;
            renderLobbyPlayers();
          }
        }
      };
    })();

    // =========================================================================
    // SECTION 6: PURE JS QR CODE SVG GENERATOR (OFFLINE-SAFE)
    // =========================================================================

    const QRGenerator = (() => {
      const EXP = new Uint8Array(512);
      const LOG = new Uint8Array(256);
      let v = 1;
      for (let i = 0; i < 255; i++) {
        EXP[i] = v;
        LOG[v] = i;
        v = (v << 1) ^ (v & 128 ? 0x11d : 0);
      }
      for (let i = 255; i < 512; i++) EXP[i] = EXP[i - 255];

      function gfMul(a, b) {
        return a === 0 || b === 0 ? 0 : EXP[LOG[a] + LOG[b]];
      }

      function rsGeneratorPoly(ecLen) {
        let poly = [1];
        for (let i = 0; i < ecLen; i++) {
          const next = new Array(poly.length + 1).fill(0);
          const root = EXP[i];
          for (let j = 0; j < poly.length; j++) {
            next[j] ^= poly[j];
            next[j + 1] ^= gfMul(poly[j], root);
          }
          poly = next;
        }
        return poly;
      }

      function rsComputeEC(data, ecLen) {
        const gen = rsGeneratorPoly(ecLen);
        const res = new Uint8Array(ecLen);
        for (let i = 0; i < data.length; i++) {
          const factor = data[i] ^ res[0];
          res.copyWithin(0, 1);
          res[ecLen - 1] = 0;
          if (factor !== 0) {
            for (let j = 0; j < ecLen; j++) {
              res[j] ^= gfMul(gen[j + 1], factor);
            }
          }
        }
        return res;
      }

      const VERSIONS = [
        null,
        { size: 21, dataBytes: 19,  ecBytes: 7,  align: [] },
        { size: 25, dataBytes: 34,  ecBytes: 10, align: [6, 18] },
        { size: 29, dataBytes: 55,  ecBytes: 15, align: [6, 22] },
        { size: 33, dataBytes: 80,  ecBytes: 20, align: [6, 26] },
        { size: 37, dataBytes: 108, ecBytes: 26, align: [6, 30] }
      ];

      function createSVG(text) {
        const bytes = new TextEncoder().encode(text);
        let ver = 1;
        while (ver <= 5 && bytes.length + 2 > VERSIONS[ver].dataBytes) ver++;
        if (ver > 5) return "";

        const spec = VERSIONS[ver];
        const size = spec.size;

        const bits = [];
        const pushBits = (val, len) => {
          for (let i = len - 1; i >= 0; i--) bits.push((val >> i) & 1);
        };
        pushBits(0b0100, 4);
        pushBits(bytes.length, 8);
        bytes.forEach(b => pushBits(b, 8));
        const maxBits = spec.dataBytes * 8;
        pushBits(0, Math.min(4, maxBits - bits.length));
        while (bits.length % 8 !== 0) bits.push(0);

        const dataCW = [];
        for (let i = 0; i < bits.length; i += 8) {
          let byteVal = 0;
          for (let b = 0; b < 8; b++) byteVal = (byteVal << 1) | bits[i + b];
          dataCW.push(byteVal);
        }
        const pads = [0xec, 0x11];
        let padIdx = 0;
        while (dataCW.length < spec.dataBytes) {
          dataCW.push(pads[padIdx++ % 2]);
        }

        const ecCW = rsComputeEC(dataCW, spec.ecBytes);
        const allCW = [...dataCW, ...ecCW];

        const modules = Array.from({ length: size }, () => new Int8Array(size));
        const isFunc = Array.from({ length: size }, () => new Uint8Array(size));

        const setFunc = (r, c, dark) => {
          if (r >= 0 && r < size && c >= 0 && c < size) {
            modules[r][c] = dark ? 1 : 0;
            isFunc[r][c] = 1;
          }
        };

        const placeFinder = (r0, c0) => {
          for (let dr = -1; dr <= 7; dr++) {
            for (let dc = -1; dc <= 7; dc++) {
              const inOuter = dr >= 0 && dr <= 6 && dc >= 0 && dc <= 6;
              const inInner = dr >= 2 && dr <= 4 && dc >= 2 && dc <= 4;
              const onBorder = dr === 0 || dr === 6 || dc === 0 || dc === 6;
              setFunc(r0 + dr, c0 + dc, inOuter && (onBorder || inInner));
            }
          }
        };

        placeFinder(0, 0);
        placeFinder(0, size - 7);
        placeFinder(size - 7, 0);

        if (spec.align.length > 0) {
          const centers = spec.align;
          for (const r of centers) {
            for (const c of centers) {
              if (isFunc[r][c]) continue;
              for (let dr = -2; dr <= 2; dr++) {
                for (let dc = -2; dc <= 2; dc++) {
                  const dark = Math.max(Math.abs(dr), Math.abs(dc)) !== 1;
                  setFunc(r + dr, c + dc, dark);
                }
              }
            }
          }
        }

        for (let i = 8; i < size - 8; i++) {
          setFunc(6, i, i % 2 === 0);
          setFunc(i, 6, i % 2 === 0);
        }

        for (let i = 0; i <= 8; i++) {
          setFunc(8, i, 0);
          setFunc(i, 8, 0);
        }
        for (let i = 0; i < 8; i++) setFunc(8, size - 1 - i, 0);
        for (let i = 0; i < 7; i++) setFunc(size - 1 - i, 8, 0);
        setFunc(size - 8, 8, 1);

        let bitPtr = 0;
        const totalBits = allCW.length * 8;
        let upward = true;
        for (let right = size - 1; right >= 1; right -= 2) {
          if (right === 6) right = 5;
          for (let step = 0; step < size; step++) {
            const r = upward ? size - 1 - step : step;
            for (let dx = 0; dx < 2; dx++) {
              const c = right - dx;
              if (isFunc[r][c]) continue;
              let bit = 0;
              if (bitPtr < totalBits) {
                bit = (allCW[bitPtr >> 3] >> (7 - (bitPtr & 7))) & 1;
                bitPtr++;
              }
              const mask = (r + c) % 2 === 0 ? 1 : 0;
              modules[r][c] = bit ^ mask;
            }
          }
          upward = !upward;
        }

        const fmt = 0x77c4;
        for (let i = 0; i <= 5; i++) setFunc(8, i, (fmt >> (14 - i)) & 1);
        setFunc(8, 7, (fmt >> 8) & 1);
        setFunc(8, 8, (fmt >> 7) & 1);
        setFunc(7, 8, (fmt >> 6) & 1);
        for (let i = 9; i <= 14; i++) setFunc(14 - i, 8, (fmt >> (14 - i)) & 1);

        for (let i = 0; i <= 7; i++) setFunc(size - 1 - i, 8, (fmt >> (14 - i)) & 1);
        for (let i = 8; i <= 14; i++) setFunc(8, size - 15 + i, (fmt >> (14 - i)) & 1);

        const pad = 2;
        const full = size + pad * 2;
        let rects = "";
        for (let r = 0; r < size; r++) {
          for (let c = 0; c < size; c++) {
            if (modules[r][c]) {
              rects += `<rect x="${c + pad}" y="${r + pad}" width="1" height="1"/>`;
            }
          }
        }
        return `<svg viewBox="0 0 ${full} ${full}" xmlns="http://www.w3.org/2000/svg" shape-rendering="crispEdges">
          <rect width="${full}" height="${full}" fill="#FFFFFF"/>
          <g fill="#123443">${rects}</g>
        </svg>`;
      }

      return { createSVG };
    })();

    // =========================================================================
    // SECTION 7: HOST NETWORK MANAGER (PEERJS WEBRTC + BROADCASTCHANNEL)
    // =========================================================================

    const HostNetwork = (() => {
      let roomCode = "";
      let peer = null;
      let bc = null;
      const connections = new Map();
      const teamToClient = new Map();
      let activeQuestionHandler = null;
      let activeQuestionTargetTeam = null;
      let lastQuestionPayload = null;
      let buzzerSelectHandler = null;
      let buzzerAnswerHandler = null;
      let lastBuzzerPayload = null;
      let lastGamePhase = "WAIT_ROLL";
      let lastStatusMsg = "";

      function generateRoomCode() {
        return String(Math.floor(100000 + Math.random() * 900000));
      }

      function getJoinURL() {
        try {
          const base = window.location.href.split("?")[0].split("#")[0];
          if (base.startsWith("http://") || base.startsWith("https://")) {
            return `${base}?room=${roomCode}`;
          }
        } catch (e) {}
        return `?room=${roomCode}`;
      }

      function ensureStarted() {
        if (roomCode) return;
        roomCode = generateRoomCode();
        document.getElementById("lobby-room-code").textContent = roomCode;

        const qrBox = document.getElementById("lobby-qr-box");
        const joinUrl = getJoinURL();
        const svg = QRGenerator.createSVG(joinUrl.length <= 100 ? joinUrl : `ROOM:${roomCode}`);
        if (qrBox && svg) qrBox.innerHTML = svg;

        try {
          bc = new BroadcastChannel(`kt2d-room-${roomCode}`);
          bc.onmessage = (ev) => {
            if (ev.data && ev.data.__fromStudent) {
              handleStudentMessage(ev.data.clientId, ev.data.msg, (reply) => {
                bc.postMessage({ __fromHost: true, targetClientId: ev.data.clientId, msg: reply });
              });
            }
          };
        } catch (e) {}

        const statusEl = document.getElementById("host-net-status");
        if (typeof Peer === "undefined") {
          if (statusEl) statusEl.textContent = "🟡 โหมดเชื่อมต่อภายในเบราว์เซอร์";
          return;
        }

        try {
          peer = new Peer(`kt2d-host-${roomCode}`, { debug: 0 });
          peer.on("open", () => {
            if (statusEl) statusEl.textContent = "🟢 ห้องออนไลน์พร้อมให้นักเรียนเชื่อมต่อแล้ว";
          });
          peer.on("connection", (conn) => {
            const clientId = conn.peer;
            conn.on("open", () => {
              connections.set(clientId, { conn, teamIdx: null });
              sendLobbySnapshotTo((reply) => conn.send(reply));
            });
            conn.on("data", (data) => {
              handleStudentMessage(clientId, data, (reply) => {
                if (conn.open) conn.send(reply);
              });
            });
            conn.on("close", () => {
              const info = connections.get(clientId);
              if (info && info.teamIdx !== null) {
                teamToClient.delete(info.teamIdx);
              }
              connections.delete(clientId);
              GameApp.renderLobbyPlayers();
              if (GameApp.getGameState().running) GameApp.updateHUD();
            });
          });
          peer.on("error", () => {
            if (statusEl) statusEl.textContent = "🟡 พร้อมเชื่อมต่อในวงแลน/เบราว์เซอร์";
          });
        } catch (e) {
          if (statusEl) statusEl.textContent = "🟡 โหมดเชื่อมต่อภายในเบราว์เซอร์";
        }
      }

      function sendToAll(msg) {
        connections.forEach(({ conn }) => {
          if (conn && conn.open) {
            try { conn.send(msg); } catch (e) {}
          }
        });
        if (bc) {
          try { bc.postMessage({ __fromHost: true, targetClientId: "*", msg }); } catch (e) {}
        }
      }

      function buildLobbySnapshot() {
        const setup = GameApp.getSetupState();
        const game = GameApp.getGameState();
        return {
          type: "LOBBY_STATE",
          roomCode,
          gameRunning: game.running,
          teams: (game.running ? game.players : setup.players).map((p, idx) => ({
            id: idx,
            name: p.name,
            charId: p.charId,
            color: p.color,
            connected: teamToClient.has(idx)
          }))
        };
      }

      function sendLobbySnapshotTo(sendFn) {
        sendFn(buildLobbySnapshot());
        const game = GameApp.getGameState();
        if (game.running) {
          sendFn(buildGameSnapshot(lastGamePhase, lastStatusMsg));
          if (lastQuestionPayload) sendFn(lastQuestionPayload);
          if (lastBuzzerPayload) sendFn(lastBuzzerPayload);
        }
      }

      function buildGameSnapshot(phase, customStatus = "") {
        const game = GameApp.getGameState();
        const curPlayer = game.players[game.currentTurn];
        const statusText = customStatus || (curPlayer ? `ตาเดินของ ${curPlayer.name}` : "");
        const ranked = game.players.map(p => ({
          id: p.id,
          name: p.name,
          charId: p.charId,
          color: p.color,
          coins: p.coins,
          stations: p.stations,
          netWorth: p.coins + p.stations * STATION_PRICE
        })).sort((a, b) => b.netWorth - a.netWorth || b.coins - a.coins);

        return {
          type: "GAME_STATE",
          phase,
          currentTurn: game.currentTurn,
          statusText,
          leaderboard: ranked
        };
      }

      function handleStudentMessage(clientId, msg, replyFn) {
        if (!msg || typeof msg !== "object") return;
        if (!connections.has(clientId)) {
          connections.set(clientId, { conn: null, teamIdx: null });
        }

        if (msg.type === "HELLO") {
          sendLobbySnapshotTo(replyFn);
          return;
        }

        if (msg.type === "JOIN_TEAM") {
          const teamIdx = GameApp.claimOrCreateTeamFromStudent(msg);
          if (teamIdx >= 0) {
            const prev = connections.get(clientId)?.teamIdx;
            if (prev !== null && prev !== undefined && prev !== teamIdx) {
              teamToClient.delete(prev);
            }
            connections.get(clientId).teamIdx = teamIdx;
            teamToClient.set(teamIdx, clientId);
            replyFn({ type: "JOIN_CONFIRMED", teamIdx });
            broadcastLobbyState();
            const game = GameApp.getGameState();
            if (game.running) {
              GameApp.updateHUD();
              sendLobbySnapshotTo(replyFn);
            }
          } else {
            replyFn({ type: "JOIN_REJECTED", reason: "ไม่สามารถเข้าร่วมทีมนี้ได้ (เกมเริ่มแล้วหรือทีมเต็ม)" });
          }
          return;
        }

        if (msg.type === "STUDENT_ROLL") {
          const assignedTeam = connections.get(clientId)?.teamIdx;
          if (typeof assignedTeam === "number") {
            GameApp.triggerRemoteRoll(assignedTeam);
          }
          return;
        }

        if (msg.type === "STUDENT_ANSWER") {
          const assignedTeam = connections.get(clientId)?.teamIdx;
          if (activeQuestionHandler && assignedTeam === activeQuestionTargetTeam) {
            activeQuestionHandler(Number(msg.choiceIndex));
          }
          return;
        }

        if (msg.type === "STUDENT_BUZZER_PRESS") {
          const assignedTeam = connections.get(clientId)?.teamIdx;
          if (buzzerSelectHandler && typeof assignedTeam === "number") {
            buzzerSelectHandler(assignedTeam);
          }
          return;
        }

        if (msg.type === "STUDENT_BUZZER_ANSWER") {
          if (buzzerAnswerHandler) {
            buzzerAnswerHandler(Number(msg.choiceIndex));
          }
        }
      }

      function broadcastLobbyState() {
        if (!roomCode) return;
        sendToAll(buildLobbySnapshot());
      }

      function broadcastGameState(phase = "WAIT_ROLL", customStatus = "") {
        if (!roomCode) return;
        lastGamePhase = phase;
        lastStatusMsg = customStatus;
        sendToAll(buildGameSnapshot(phase, customStatus));
      }

      function broadcastQuestionPrompt(payload) {
        if (!roomCode) return;
        lastQuestionPayload = { type: "QUESTION_PROMPT", ...payload };
        sendToAll(lastQuestionPayload);
      }

      function broadcastQuestionResult(payload) {
        if (!roomCode) return;
        lastQuestionPayload = null;
        sendToAll({ type: "QUESTION_RESULT", ...payload });
      }

      function broadcastBuzzerState(payload) {
        if (!roomCode) return;
        lastBuzzerPayload = { type: "BUZZER_STATE", ...payload };
        sendToAll(lastBuzzerPayload);
      }

      function broadcastGameOver(ranked) {
        if (!roomCode) return;
        lastQuestionPayload = null;
        lastBuzzerPayload = null;
        sendToAll({ type: "GAME_OVER", leaderboard: ranked });
      }

      function copyJoinLink() {
        const url = getJoinURL();
        const ta = document.createElement("textarea");
        ta.value = url;
        document.body.appendChild(ta);
        ta.select();
        try { document.execCommand("copy"); } catch (e) {}
        document.body.removeChild(ta);

        const btn = document.getElementById("btn-copy-room-link");
        if (btn) {
          const orig = btn.textContent;
          btn.textContent = "✅ คัดลอกลิงก์แล้ว!";
          setTimeout(() => { btn.textContent = orig; }, 2000);
        }
      }

      return {
        ensureStarted,
        copyJoinLink,
        isTeamConnected(teamIdx) { return teamToClient.has(teamIdx); },
        broadcastLobbyState,
        broadcastGameState,
        broadcastQuestionPrompt,
        broadcastQuestionResult,
        broadcastBuzzerState,
        broadcastGameOver,
        setActiveQuestionHandler(targetTeamIdx, fn) {
          activeQuestionTargetTeam = targetTeamIdx;
          activeQuestionHandler = fn;
        },
        clearActiveQuestionHandler() {
          activeQuestionTargetTeam = null;
          activeQuestionHandler = null;
        },
        setBuzzerHandlers(selectFn, answerFn) {
          buzzerSelectHandler = selectFn;
          buzzerAnswerHandler = answerFn;
        },
        clearBuzzerHandlers() {
          buzzerSelectHandler = null;
          buzzerAnswerHandler = null;
          lastBuzzerPayload = null;
        }
      };
    })();

    // =========================================================================
    // SECTION 8: STUDENT REMOTE CLIENT (ROLL, ANSWER QUESTIONS, LEADERBOARD ONLY)
    // =========================================================================

    const StudentClient = (() => {
      const clientId = "stu-" + Math.random().toString(36).slice(2, 9);
      let roomCode = "";
      let peer = null;
      let hostConn = null;
      let bc = null;
      let connected = false;
      let myTeamIdx = null;
      let activeTab = "control";
      let selectedNewChar = "cpu";
      let customTeamName = "";
      let errorMsg = "";

      let lobbyTeams = [];
      let gameRunning = false;
      let gamePhase = "WAIT_ROLL";
      let currentTurn = 0;
      let statusText = "";
      let leaderboard = [];
      let activeQuestion = null;
      let pickedChoiceIdx = null;
      let lastResult = null;
      let activeBuzzer = null;
      let qRemainSec = 0;
      let qInterval = null;

      function escapeHTML(str) {
        return String(str).replace(/[&<>"']/g, m => ({
          "&": "&amp;", "<": "&lt;", ">": "&gt;", "\"": "&quot;", "'": "&#39;"
        }[m]));
      }

      function openJoinScreen(prefillRoom = "") {
        AudioEngine.init();
        if (prefillRoom) roomCode = prefillRoom;
        document.getElementById("title-screen").style.display = "none";
        document.getElementById("lobby-screen").style.display = "none";
        document.getElementById("student-screen").classList.add("active");
        render();
        if (roomCode.length === 6) {
          connectToRoom(roomCode);
        }
      }

      function exitToTitle() {
        if (qInterval) clearInterval(qInterval);
        if (hostConn) { try { hostConn.close(); } catch (e) {} }
        if (peer) { try { peer.destroy(); } catch (e) {} }
        if (bc) { try { bc.close(); } catch (e) {} }
        connected = false;
        myTeamIdx = null;
        document.getElementById("student-screen").classList.remove("active");
        document.getElementById("title-screen").style.display = "flex";
      }

      function sendToHost(msg) {
        if (hostConn && hostConn.open) {
          try { hostConn.send(msg); } catch (e) {}
        }
        if (bc) {
          try { bc.postMessage({ __fromStudent: true, clientId, msg }); } catch (e) {}
        }
      }

      function connectToRoom(codeInput) {
        const clean = String(codeInput || "").replace(/\D/g, "").slice(0, 6);
        if (clean.length !== 6) {
          errorMsg = "กรุณากรอกรหัสห้องตัวเลข 6 หลักให้ครบถ้วน";
          render();
          return;
        }
        roomCode = clean;
        errorMsg = "กำลังค้นหาและเชื่อมต่อห้องเรียน...";
        render();

        try {
          if (bc) bc.close();
          bc = new BroadcastChannel(`kt2d-room-${roomCode}`);
          bc.onmessage = (ev) => {
            if (ev.data && ev.data.__fromHost) {
              if (ev.data.targetClientId === "*" || ev.data.targetClientId === clientId) {
                if (!connected) {
                  connected = true;
                  errorMsg = "";
                }
                handleHostMessage(ev.data.msg);
              }
            }
          };
          bc.postMessage({ __fromStudent: true, clientId, msg: { type: "HELLO" } });
        } catch (e) {}

        if (typeof Peer !== "undefined") {
          try {
            if (peer) peer.destroy();
            peer = new Peer(undefined, { debug: 0 });
            peer.on("open", () => {
              hostConn = peer.connect(`kt2d-host-${roomCode}`, { reliable: true });
              hostConn.on("open", () => {
                connected = true;
                errorMsg = "";
                sendToHost({ type: "HELLO" });
                render();
              });
              hostConn.on("data", (data) => handleHostMessage(data));
              hostConn.on("close", () => {
                connected = false;
                errorMsg = "การเชื่อมต่อกับจอกลางขาดหาย กรุณากดเชื่อมต่อใหม่";
                render();
              });
            });
            peer.on("error", () => {
              if (!connected) {
                errorMsg = "ไม่พบห้องรหัสนี้ กรุณาตรวจสอบรหัสห้อง 6 หลักบนจอกลางอีกครั้ง";
                render();
              }
            });
          } catch (e) {}
        }
      }

      function handleHostMessage(msg) {
        if (!msg || typeof msg !== "object") return;

        if (msg.type === "LOBBY_STATE") {
          lobbyTeams = msg.teams || [];
          gameRunning = Boolean(msg.gameRunning);
          render();
          return;
        }

        if (msg.type === "JOIN_CONFIRMED") {
          myTeamIdx = msg.teamIdx;
          errorMsg = "";
          AudioEngine.sfxCorrect();
          render();
          return;
        }

        if (msg.type === "JOIN_REJECTED") {
          errorMsg = msg.reason || "ไม่สามารถเข้าร่วมทีมนี้ได้";
          render();
          return;
        }

        if (msg.type === "GAME_STATE") {
          gameRunning = true;
          gamePhase = msg.phase;
          currentTurn = msg.currentTurn;
          statusText = msg.statusText || "";
          leaderboard = msg.leaderboard || [];
          if (gamePhase === "WAIT_ROLL") {
            activeQuestion = null;
            activeBuzzer = null;
            lastResult = null;
            pickedChoiceIdx = null;
            if (qInterval) { clearInterval(qInterval); qInterval = null; }
          }
          render();
          return;
        }

        if (msg.type === "QUESTION_PROMPT") {
          activeBuzzer = null;
          lastResult = null;
          pickedChoiceIdx = null;
          activeQuestion = msg;
          qRemainSec = msg.timeLimit || 15;
          if (msg.targetPlayerIdx === myTeamIdx) {
            activeTab = "control";
            if (navigator.vibrate) { try { navigator.vibrate([120, 60, 120]); } catch (e) {} }
          }
          if (qInterval) clearInterval(qInterval);
          qInterval = setInterval(() => {
            qRemainSec = Math.max(0, qRemainSec - 1);
            const el = document.getElementById("stu-q-timer");
            if (el) el.textContent = `⏳ เหลือเวลา ${qRemainSec} วินาที`;
            if (qRemainSec <= 0 && qInterval) {
              clearInterval(qInterval);
              qInterval = null;
            }
          }, 1000);
          render();
          return;
        }

        if (msg.type === "QUESTION_RESULT") {
          if (qInterval) { clearInterval(qInterval); qInterval = null; }
          lastResult = msg;
          if (msg.targetPlayerIdx === myTeamIdx) {
            if (msg.correct) AudioEngine.sfxCorrect();
            else AudioEngine.sfxWrong();
          }
          render();
          return;
        }

        if (msg.type === "BUZZER_STATE") {
          activeQuestion = null;
          lastResult = null;
          pickedChoiceIdx = null;
          activeBuzzer = msg;
          activeTab = "control";
          render();
          return;
        }

        if (msg.type === "GAME_OVER") {
          gamePhase = "GAME_OVER";
          leaderboard = msg.leaderboard || leaderboard;
          activeTab = "leaderboard";
          AudioEngine.sfxFanfare();
          render();
        }
      }

      function pressRoll() {
        if (myTeamIdx === null || currentTurn !== myTeamIdx || gamePhase !== "WAIT_ROLL") return;
        AudioEngine.init();
        AudioEngine.sfxRoll();
        if (navigator.vibrate) { try { navigator.vibrate(100); } catch (e) {} }
        gamePhase = "ROLLING";
        sendToHost({ type: "STUDENT_ROLL" });
        render();
      }

      function pickQuestionChoice(idx) {
        if (pickedChoiceIdx !== null) return;
        AudioEngine.init();
        pickedChoiceIdx = idx;
        sendToHost({ type: "STUDENT_ANSWER", choiceIndex: idx });
        render();
      }

      function pressBuzzer() {
        AudioEngine.init();
        AudioEngine.sfxTick(true);
        if (navigator.vibrate) { try { navigator.vibrate(150); } catch (e) {} }
        sendToHost({ type: "STUDENT_BUZZER_PRESS" });
      }

      function pickBuzzerChoice(idx) {
        if (pickedChoiceIdx !== null) return;
        AudioEngine.init();
        pickedChoiceIdx = idx;
        sendToHost({ type: "STUDENT_BUZZER_ANSWER", choiceIndex: idx });
        render();
      }

      function render() {
        const root = document.getElementById("student-root");
        if (!root) return;

        if (!connected) {
          root.innerHTML = `
            <div class="stu-header">
              <strong style="font-family:'Kanit',sans-serif; font-size:1.1rem; color:var(--ocean-dark);">
                📱 โหมดเครื่องนักเรียน
              </strong>
              <button type="button" class="btn btn-ghost btn-sm" onclick="StudentClient.exitToTitle()">🏠 กลับหน้าหลัก</button>
            </div>
            <div class="stu-card" style="text-align:center;">
              <div style="font-size:2.8rem;">🏝️🎲</div>
              <h2 style="font-size:1.4rem; color:var(--ink);">เชื่อมต่อเข้าห้องเรียน</h2>
              <p style="font-size:0.9rem; color:var(--ink-soft);">
                กรอกรหัสห้อง 6 หลักที่แสดงบนหน้าจอของคุณครู<br/>
                (ทำได้เฉพาะ <strong>กดทอยเต๋า • ตอบคำถาม • ดูตารางคะแนน</strong>)
              </p>
              <input type="tel" maxlength="6" class="stu-code-input" id="stu-room-input"
                value="${escapeHTML(roomCode)}" placeholder="000000"
                oninput="StudentClient.setRoomInput(this.value)" />
              ${errorMsg ? `<div style="color:#E04848; font-size:0.88rem; font-weight:700;">${escapeHTML(errorMsg)}</div>` : ""}
              <button type="button" class="btn btn-primary" style="width:100%; font-size:1.15rem; padding:14px;"
                onclick="StudentClient.connectToRoom(document.getElementById('stu-room-input').value)">
                🔗 เชื่อมต่อห้องเรียน
              </button>
            </div>
          `;
          return;
        }

        if (myTeamIdx === null) {
          const canCreateNew = !gameRunning && lobbyTeams.length < 8;
          root.innerHTML = `
            <div class="stu-header">
              <div>
                <span style="font-size:0.76rem; font-weight:700; color:#13766C;">🟢 เชื่อมต่อห้อง #${roomCode} สำเร็จ</span>
                <div style="font-family:'Kanit',sans-serif; font-weight:800; font-size:1.05rem;">เลือกทีมของคุณ</div>
              </div>
              <button type="button" class="btn btn-ghost btn-sm" onclick="StudentClient.exitToTitle()">ออก</button>
            </div>

            <div class="stu-card">
              ${errorMsg ? `<div style="color:#E04848; font-size:0.86rem; font-weight:700; text-align:center;">${escapeHTML(errorMsg)}</div>` : ""}

              <div style="font-family:'Kanit',sans-serif; font-weight:700; color:var(--ocean-dark);">
                1️⃣ กดเลือกทีมที่มีอยู่ในห้อง:
              </div>
              <div style="display:flex; flex-direction:column; gap:8px;">
                ${lobbyTeams.map((t, idx) => `
                  <button type="button" class="stu-choice-btn" style="border-color:${t.color}; justify-content:space-between;"
                    onclick="StudentClient.claimTeam(${idx})">
                    <div style="display:flex; align-items:center; gap:10px;">
                      <div style="width:36px; height:36px;">${getCharacterSVG(t.charId)}</div>
                      <div>
                        <div style="font-family:'Kanit',sans-serif; font-weight:800;">ทีม ${idx + 1}: ${escapeHTML(t.name)}</div>
                        <div style="font-size:0.75rem; color:${t.connected ? "#13766C" : "#64748B"};">
                          ${t.connected ? "📱 มีเครื่องเชื่อมต่ออยู่แล้ว (กดเพื่อเข้าแทนที่)" : "ว่าง • กดเพื่อเข้าคุมทีมนี้"}
                        </div>
                      </div>
                    </div>
                    <span style="font-weight:800; color:var(--ocean-dark);">เลือก ➤</span>
                  </button>
                `).join("")}
              </div>

              ${canCreateNew ? `
                <hr style="border:none; border-top:2px dashed #CBEAF4; margin:4px 0;" />
                <div style="font-family:'Kanit',sans-serif; font-weight:700; color:var(--ocean-dark);">
                  2️⃣ หรือสร้างทีมใหม่เพิ่มเข้าห้อง (สูงสุด 8 ทีม):
                </div>
                <input type="text" maxlength="20" class="player-name-input"
                  value="${escapeHTML(customTeamName)}"
                  oninput="StudentClient.setCustomName(this.value)"
                  placeholder="ตั้งชื่อทีมของคุณ..." />
                <div style="display:grid; grid-template-columns:repeat(4, minmax(0, 1fr)); gap:6px;">
                  ${CHARACTERS.map(c => `
                    <button type="button" class="char-mini-btn ${selectedNewChar === c.id ? "selected" : ""}"
                      onclick="StudentClient.setNewChar('${c.id}')">
                      ${getCharacterSVG(c.id)}
                      <span>${c.short}</span>
                    </button>
                  `).join("")}
                </div>
                <button type="button" class="btn btn-palm" style="width:100%;" onclick="StudentClient.createNewTeam()">
                  ➕ สร้างและเข้าร่วมทีมใหม่
                </button>
              ` : ""}
            </div>
          `;
          return;
        }

        const myTeam = (gameRunning ? leaderboard.find(x => x.id === myTeamIdx) : null) || lobbyTeams[myTeamIdx] || {
          name: `ทีมที่ ${myTeamIdx + 1}`,
          charId: "cpu",
          color: "#00B4D8",
          coins: STARTING_COINS,
          stations: 0
        };

        const topHeader = `
          <div class="stu-header" style="border-color:${myTeam.color};">
            <div class="stu-team-pill">
              <div class="stu-team-avatar" style="border-color:${myTeam.color};">
                ${getCharacterSVG(myTeam.charId)}
              </div>
              <div style="min-width:0;">
                <div style="font-size:0.72rem; font-weight:700; color:#13766C;">
                  🟢 ห้อง #${roomCode} • ทีมที่ ${myTeamIdx + 1}
                </div>
                <div style="font-family:'Kanit',sans-serif; font-weight:800; font-size:1.05rem; white-space:nowrap; overflow:hidden; text-overflow:ellipsis;">
                  ${escapeHTML(myTeam.name)}
                </div>
                ${gameRunning ? `
                  <div style="font-size:0.78rem; font-weight:700; color:#B47800;">
                    🪙 ${(myTeam.coins ?? STARTING_COINS).toLocaleString()} เหรียญ • 🚩 ${myTeam.stations ?? 0} สถานี
                  </div>
                ` : ""}
              </div>
            </div>
            <button type="button" class="btn btn-ghost btn-sm" onclick="StudentClient.switchTeam()">เปลี่ยนทีม</button>
          </div>

          <div class="stu-tabs">
            <button type="button" class="stu-tab-btn ${activeTab === "control" ? "active" : ""}"
              onclick="StudentClient.setTab('control')">
              🎲 ทอยเต๋า & ตอบคำถาม
            </button>
            <button type="button" class="stu-tab-btn ${activeTab === "leaderboard" ? "active" : ""}"
              onclick="StudentClient.setTab('leaderboard')">
              🏆 ตารางคะแนน
            </button>
          </div>
        `;

        if (activeTab === "leaderboard") {
          const list = leaderboard.length > 0
            ? leaderboard
            : lobbyTeams.map((t, i) => ({
                id: i, name: t.name, charId: t.charId, color: t.color,
                coins: STARTING_COINS, stations: 0, netWorth: STARTING_COINS
              }));

          root.innerHTML = `
            ${topHeader}
            <div class="stu-card">
              <h3 style="font-size:1.2rem; color:var(--ocean-dark); text-align:center;">
                🏆 ตารางคะแนนเรียลไทม์
              </h3>
              <div style="display:flex; flex-direction:column; gap:8px;">
                ${list.map((p, rankIdx) => `
                  <div class="stu-rank-row ${p.id === myTeamIdx ? "me" : ""}" style="border-color:${p.color};">
                    <div style="font-family:'Kanit',sans-serif; font-size:1.15rem; font-weight:800; min-width:32px; color:var(--ocean-dark);">
                      ${rankIdx === 0 ? "👑" : `#${rankIdx + 1}`}
                    </div>
                    ${getCharacterSVG(p.charId)}
                    <div style="flex:1; min-width:0;">
                      <div style="font-family:'Kanit',sans-serif; font-weight:700; font-size:0.95rem; white-space:nowrap; overflow:hidden; text-overflow:ellipsis;">
                        ${escapeHTML(p.name)} ${p.id === myTeamIdx ? "(คุณ)" : ""}
                      </div>
                      <div style="font-size:0.76rem; color:var(--ink-soft); font-weight:600;">
                        🪙 ${p.coins.toLocaleString()} • 🚩 ${p.stations} สถานี
                      </div>
                    </div>
                    <div style="text-align:right;">
                      <div style="font-size:0.68rem; color:var(--ink-soft);">ทรัพย์สินสุทธิ</div>
                      <div style="font-family:'Kanit',sans-serif; font-weight:800; font-size:1rem; color:#0077B6;">
                        ${p.netWorth.toLocaleString()}
                      </div>
                    </div>
                  </div>
                `).join("")}
              </div>
            </div>
          `;
          return;
        }

        let mainBodyHTML = "";

        if (!gameRunning) {
          mainBodyHTML = `
            <div class="stu-card" style="text-align:center; padding:28px 18px;">
              <div style="font-size:3rem;">⏳</div>
              <h3 style="font-size:1.25rem; color:var(--ocean-dark);">เชื่อมต่อสำเร็จ! รอคุณครูกดเริ่มเกม</h3>
              <p style="font-size:0.9rem; color:var(--ink-soft);">
                เมื่อเกมเริ่มแล้ว หน้าจอนี้จะใช้สำหรับ <strong>กดทอยลูกเต๋า</strong> และ <strong>ตอบคำถาม</strong> ของทีมคุณโดยอัตโนมัติ
              </p>
            </div>
          `;
        } else if (activeBuzzer) {
          const letters = ["ก", "ข", "ค", "ง"];
          const isEliminated = (activeBuzzer.eliminated || []).includes(myTeamIdx);
          const isSelectedTeam = activeBuzzer.selectedTeamIdx === myTeamIdx;
          const someoneElseSelected = activeBuzzer.selectedTeamIdx !== null && !isSelectedTeam;

          mainBodyHTML = `
            <div class="stu-card">
              <div style="text-align:center;">
                <span style="background:#FF6B6B; color:#FFFFFF; font-size:0.78rem; font-weight:700; padding:3px 12px; border-radius:999px;">
                  ⚡ คำถามชิงไหวพริบทุกทีม!
                </span>
              </div>
              <div class="q-text-box">${escapeHTML(activeBuzzer.question)}</div>
              ${isEliminated ? `
                <div style="text-align:center; color:#E04848; font-weight:700; padding:12px;">
                  ❌ ทีมของคุณตอบผิดในรอบนี้แล้ว รอลุ้นทีมอื่นบนจอกลาง
                </div>
              ` : isSelectedTeam ? `
                <div style="text-align:center; color:#13766C; font-weight:800;">
                  ✋ คุณยกมือทัน! รีบกดเลือกคำตอบเลย:
                </div>
                <div style="display:flex; flex-direction:column; gap:8px;">
                  ${activeBuzzer.choices.map((ch, idx) => `
                    <button type="button" class="stu-choice-btn ${pickedChoiceIdx === idx ? "picked" : ""}"
                      ${pickedChoiceIdx !== null ? "disabled" : ""}
                      onclick="StudentClient.pickBuzzerChoice(${idx})">
                      <span class="choice-letter">${letters[idx]}</span>
                      <span>${escapeHTML(ch)}</span>
                    </button>
                  `).join("")}
                </div>
              ` : someoneElseSelected ? `
                <div style="text-align:center; color:var(--ink-soft); font-weight:700; padding:14px;">
                  ⏳ มีทีมอื่นกดยกมือก่อนแล้ว กำลังรอคำตอบ...
                </div>
              ` : `
                <button type="button" class="stu-buzzer-big-btn" onclick="StudentClient.pressBuzzer()">
                  <span style="font-size:2.4rem;">✋</span>
                  <span>กดยกมือตอบคำถาม!</span>
                </button>
              `}
            </div>
          `;
        } else if (activeQuestion) {
          const letters = ["ก", "ข", "ค", "ง"];
          const isMyQuestion = activeQuestion.targetPlayerIdx === myTeamIdx;

          if (isMyQuestion) {
            mainBodyHTML = `
              <div class="stu-card">
                <div style="display:flex; justify-content:space-between; align-items:center; gap:8px; flex-wrap:wrap;">
                  <span style="background:#00B4D8; color:#FFFFFF; font-size:0.76rem; font-weight:700; padding:3px 10px; border-radius:999px;">
                    ❓ ตอบคำถาม • ${escapeHTML(activeQuestion.stationName)}
                  </span>
                  <span id="stu-q-timer" style="font-family:'Kanit',sans-serif; font-weight:800; color:#E04848;">
                    ⏳ เหลือเวลา ${qRemainSec} วินาที
                  </span>
                </div>

                <div class="q-text-box">${escapeHTML(activeQuestion.question)}</div>

                <div style="display:flex; flex-direction:column; gap:9px;">
                  ${activeQuestion.choices.map((ch, idx) => {
                    let cls = "";
                    if (lastResult) {
                      if (idx === lastResult.correctIdx) cls = "correct";
                      else if (idx === lastResult.pickedIdx) cls = "wrong";
                    } else if (pickedChoiceIdx === idx) {
                      cls = "picked";
                    }
                    return `
                      <button type="button" class="stu-choice-btn ${cls}"
                        ${pickedChoiceIdx !== null || lastResult ? "disabled" : ""}
                        onclick="StudentClient.pickQuestionChoice(${idx})">
                        <span class="choice-letter">${letters[idx]}</span>
                        <span>${escapeHTML(ch)}</span>
                      </button>
                    `;
                  }).join("")}
                </div>

                ${lastResult ? `
                  <div style="text-align:center; font-family:'Kanit',sans-serif; font-size:1.15rem; font-weight:800; color:${lastResult.correct ? "#13766C" : "#E04848"};">
                    ${lastResult.correct ? "🎉 ตอบถูกต้อง! ดูผลบนจอกลางได้เลย" : lastResult.timedOut ? "⏰ หมดเวลาตอบคำถาม!" : "❌ ตอบไม่ถูกต้อง!"}
                  </div>
                ` : pickedChoiceIdx !== null ? `
                  <div style="text-align:center; font-weight:700; color:var(--ocean-dark);">
                    ✅ ส่งคำตอบแล้ว! รอตรวจผล...
                  </div>
                ` : ""}
              </div>
            `;
          } else {
            mainBodyHTML = `
              <div class="stu-card" style="text-align:center; padding:26px 18px;">
                <div style="font-size:2.6rem;">🤔</div>
                <h3 style="font-size:1.15rem; color:var(--ocean-dark);">เพื่อนกำลังตอบคำถามบนจอกลาง</h3>
                <p style="font-size:0.88rem; color:var(--ink-soft);">
                  สถานี: <strong>${escapeHTML(activeQuestion.stationName)}</strong><br/>
                  สามารถกดสลับไปดู <strong>🏆 ตารางคะแนน</strong> ระหว่างรอได้
                </p>
              </div>
            `;
          }
        } else if (currentTurn === myTeamIdx && gamePhase === "WAIT_ROLL") {
          mainBodyHTML = `
            <div class="stu-card" style="text-align:center;">
              <div style="font-family:'Kanit',sans-serif; font-size:1.25rem; font-weight:800; color:var(--ocean-dark);">
                🎯 ถึงตาเดินของทีมคุณแล้ว!
              </div>
              <button type="button" class="stu-roll-big-btn" onclick="StudentClient.pressRoll()">
                <span style="font-size:3.1rem;">🎲</span>
                <span>กดทอยลูกเต๋า!</span>
              </button>
              <div style="font-size:0.84rem; color:var(--ink-soft);">
                กดปุ่มด้านบนเพื่อทอยลูกเต๋าบนจอกลาง
              </div>
            </div>
          `;
        } else {
          mainBodyHTML = `
            <div class="stu-card" style="text-align:center; padding:28px 18px;">
              <div style="font-size:2.8rem;">${currentTurn === myTeamIdx ? "🎲" : "⏳"}</div>
              <h3 style="font-size:1.18rem; color:var(--ocean-dark);">
                ${currentTurn === myTeamIdx ? "กำลังทอยเต๋าและเดินบนจอกลาง..." : "รอตาเดินของทีมอื่น"}
              </h3>
              <p style="font-size:0.92rem; color:var(--ink-soft); font-weight:600;">
                ${escapeHTML(statusText || "ดูความเคลื่อนไหวบนจอกลางได้เลย")}
              </p>
            </div>
          `;
        }

        root.innerHTML = `${topHeader}${mainBodyHTML}`;
      }

      return {
        openJoinScreen,
        exitToTitle,
        connectToRoom,
        pressRoll,
        pickQuestionChoice,
        pressBuzzer,
        pickBuzzerChoice,
        setRoomInput(val) { roomCode = val; },
        setCustomName(val) { customTeamName = val; },
        setNewChar(id) { selectedNewChar = id; render(); },
        setTab(tab) { activeTab = tab; render(); },
        claimTeam(idx) {
          AudioEngine.init();
          sendToHost({ type: "JOIN_TEAM", mode: "claim", teamIdx: idx });
        },
        createNewTeam() {
          AudioEngine.init();
          sendToHost({
            type: "JOIN_TEAM",
            mode: "create",
            customName: customTeamName,
            charId: selectedNewChar
          });
        },
        switchTeam() {
          myTeamIdx = null;
          render();
        }
      };
    })();

    // =========================================================================
    // SECTION 9: BOOTSTRAP ON WINDOW LOAD
    // =========================================================================

    window.onload = function () {
      Board2D.init();
      Board2D.buildBoard(3);
      GameApp.initLobby();

      const params = new URLSearchParams(window.location.search);
      const roomParam = params.get("room");
      if (roomParam && /^\d{6}$/.test(roomParam)) {
        StudentClient.openJoinScreen(roomParam);
      }
    };
  </script>
</body>
</html>

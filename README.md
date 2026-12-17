<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <title>S.U.W.O.N // Personal AI Virtual System</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Orbitron, Rajdhani, Noto Sans KR, JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;700&family=Noto+Sans+KR:wght@300;400;500;700&family=Orbitron:wght@500;700;900&family=Rajdhani:wght@400;500;600;700&display=swap" rel="stylesheet">
  <!-- Font Awesome -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            void: '#05080d',
            panel: '#0a111c',
            skycore: '#38bdf8',
            skylight: '#bae6fd',
            neoncyan: '#00f0ff',
          },
          fontFamily: {
            orbitron: ['Orbitron', 'sans-serif'],
            rajdhani: ['Rajdhani', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
            sans: ['Noto Sans KR', 'sans-serif'],
          }
        }
      }
    }
  </script>

  <style>
    :root {
      --bg-void: #05080d;
      --sky-primary: #38bdf8;
      --sky-bright: #e0f2fe;
      --white-pure: #ffffff;
    }

    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    button, a, .pin-btn, .filter-chip, .side-wing-left, .side-wing-right, input[type="checkbox"] {
      touch-action: manipulation;
    }

    input, textarea, select {
      user-select: text;
      touch-action: manipulation;
    }

    /* Prevent mobile auto-zoom on input focus */
    @media (max-width: 768px) {
      input, textarea, select {
        font-size: 16px !important;
      }
    }

    body, html {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      background-color: var(--bg-void);
      color: var(--white-pure);
      font-family: 'Noto Sans KR', sans-serif;
      overflow: hidden;
      overscroll-behavior: none;
    }

    /* Subtle cybernetic grid background */
    .cyber-grid {
      background-size: 48px 48px;
      background-image:
        linear-gradient(to right, rgba(56, 189, 248, 0.045) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(56, 189, 248, 0.045) 1px, transparent 1px);
    }

    /* Scanline overlay */
    .scanlines {
      background: linear-gradient(
        rgba(18, 16, 16, 0) 50%,
        rgba(0, 0, 0, 0.22) 50%
      );
      background-size: 100% 4px;
      pointer-events: none;
    }

    /* Glowing text & borders */
    .glow-text-sky {
      text-shadow: 0 0 18px rgba(56, 189, 248, 0.75), 0 0 40px rgba(56, 189, 248, 0.35);
    }

    .glow-text-white {
      text-shadow: 0 0 16px rgba(255, 255, 255, 0.65), 0 0 32px rgba(56, 189, 248, 0.45);
    }

    .hud-card-bright {
      background: linear-gradient(145deg, rgba(255, 255, 255, 0.06) 0%, rgba(56, 189, 248, 0.05) 100%);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border: 1px solid rgba(186, 230, 253, 0.26);
      box-shadow: 0 8px 32px rgba(0, 0, 0, 0.6), inset 0 0 20px rgba(255, 255, 255, 0.03);
    }

    /* Frosted dark-blue/sky-blue glassmorphism notebook surface */
    .frosted-notebook {
      background: linear-gradient(155deg, rgba(16, 30, 49, 0.78) 0%, rgba(9, 19, 34, 0.88) 100%);
      backdrop-filter: blur(22px);
      -webkit-backdrop-filter: blur(22px);
      border: 1px solid rgba(125, 211, 252, 0.35);
      box-shadow: 0 12px 40px rgba(0, 0, 0, 0.55), inset 0 0 24px rgba(56, 189, 248, 0.08);
    }

    /* Horizontal 3-screen viewport slider */
    #workspace-track {
      display: flex;
      width: 300vw;
      height: 100dvh;
      transition: transform 0.72s cubic-bezier(0.22, 1, 0.36, 1);
      will-change: transform;
    }

    .workspace-pane {
      width: 100vw;
      height: 100dvh;
      flex-shrink: 0;
      position: relative;
      overflow: hidden;
    }

    /* Rotating HUD rings in center */
    @keyframes spinSlow {
      0% { transform: translate(-50%, -50%) rotate(0deg); }
      100% { transform: translate(-50%, -50%) rotate(360deg); }
    }
    @keyframes spinReverseSlow {
      0% { transform: translate(-50%, -50%) rotate(360deg); }
      100% { transform: translate(-50%, -50%) rotate(0deg); }
    }
    @keyframes pulseAura {
      0%, 100% { opacity: 0.4; transform: translate(-50%, -50%) scale(0.98); }
      50% { opacity: 0.8; transform: translate(-50%, -50%) scale(1.03); }
    }

    .hud-ring-1 { animation: spinSlow 48s linear infinite; }
    .hud-ring-2 { animation: spinReverseSlow 36s linear infinite; }
    .hud-aura { animation: pulseAura 5s ease-in-out infinite; }

    /* PIN shake animation */
    @keyframes shakeError {
      0%, 100% { transform: translateX(0); }
      20% { transform: translateX(-10px); }
      40% { transform: translateX(10px); }
      60% { transform: translateX(-7px); }
      80% { transform: translateX(7px); }
    }
    .animate-shake { animation: shakeError 0.4s ease-in-out; }

    /* Custom sleek scrollbar */
    ::-webkit-scrollbar { width: 5px; height: 5px; }
    ::-webkit-scrollbar-track { background: rgba(5, 8, 13, 0.4); }
    ::-webkit-scrollbar-thumb { background: rgba(56, 189, 248, 0.4); border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: rgba(56, 189, 248, 0.8); }

    /* Side trigger panels hover effect */
    .side-wing-left {
      background: linear-gradient(90deg, rgba(56, 189, 248, 0.22) 0%, rgba(255, 255, 255, 0.08) 100%);
      border: 1.5px solid rgba(125, 211, 252, 0.72);
      box-shadow: 0 0 24px rgba(56, 189, 248, 0.25), inset 0 0 16px rgba(255, 255, 255, 0.06);
      transition: all 0.3s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .side-wing-left:hover {
      transform: translateY(-50%) translateX(5px) scale(1.03);
      background: linear-gradient(90deg, rgba(56, 189, 248, 0.38) 0%, rgba(255, 255, 255, 0.16) 100%);
      border-color: #ffffff;
      box-shadow: 0 0 34px rgba(56, 189, 248, 0.55), inset 0 0 20px rgba(255, 255, 255, 0.15);
    }

    .side-wing-right {
      background: linear-gradient(270deg, rgba(56, 189, 248, 0.22) 0%, rgba(255, 255, 255, 0.08) 100%);
      border: 1.5px solid rgba(125, 211, 252, 0.72);
      box-shadow: 0 0 24px rgba(56, 189, 248, 0.25), inset 0 0 16px rgba(255, 255, 255, 0.06);
      transition: all 0.3s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .side-wing-right:hover {
      transform: translateY(-50%) translateX(-5px) scale(1.03);
      background: linear-gradient(270deg, rgba(56, 189, 248, 0.38) 0%, rgba(255, 255, 255, 0.16) 100%);
      border-color: #ffffff;
      box-shadow: 0 0 34px rgba(56, 189, 248, 0.55), inset 0 0 20px rgba(255, 255, 255, 0.15);
    }

    /* Typing dots */
    @keyframes dotBounce {
      0%, 80%, 100% { transform: scale(0.6); opacity: 0.4; }
      40% { transform: scale(1); opacity: 1; }
    }
    .typing-dot { animation: dotBounce 1.2s infinite ease-in-out both; }
    .typing-dot:nth-child(1) { animation-delay: -0.32s; }
    .typing-dot:nth-child(2) { animation-delay: -0.16s; }
  </style>
</head>
<body class="bg-void text-white cyber-grid selection:bg-skycore selection:text-void">

  <!-- Ambient Particle Background -->
  <canvas id="particle-canvas" class="fixed inset-0 pointer-events-none z-0 opacity-60"></canvas>
  <div class="fixed inset-0 scanlines z-50 opacity-25"></div>

  <!-- Global Top-Right Compact Control Bar (VISIBLE ON CENTER HUB ONLY) -->
  <div id="global-controls" class="fixed top-3.5 right-4 z-40 flex items-center gap-1.5 opacity-0 pointer-events-none transition-opacity duration-400">
    <button id="btn-sound-toggle" onclick="toggleAudio()" title="시스템 효과음 켜기/끄기"
      class="px-2 py-1 rounded-full bg-white/5 hover:bg-skycore/20 border border-skycore/35 text-skylight text-[11px] font-mono flex items-center gap-1 transition">
      <i id="sound-icon" class="fa-solid fa-volume-high text-skycore text-[10px]"></i>
      <span id="sound-label" class="hidden sm:inline">SFX</span>
    </button>
    <button onclick="openSettingsModal()" title="시스템 설정 (PIN 변경 / API 연결)"
      class="px-2 py-1 rounded-full bg-white/5 hover:bg-skycore/20 border border-skycore/35 text-skylight text-[11px] font-mono flex items-center gap-1 transition">
      <i class="fa-solid fa-sliders text-skycore text-[10px]"></i>
      <span class="hidden sm:inline">SYS_CFG</span>
    </button>
    <button onclick="lockSystem()" title="시스템 잠금"
      class="px-2 py-1 rounded-full bg-white/5 hover:bg-red-500/20 border border-skycore/35 hover:border-red-400/50 text-skylight hover:text-red-200 text-[11px] font-mono flex items-center gap-1 transition">
      <i class="fa-solid fa-lock text-skycore text-[10px]"></i>
      <span class="hidden sm:inline">LOCK</span>
    </button>
  </div>

  <!-- ===================================================================== -->
  <!-- 1. PIN CODE LOCK SCREEN (ENTRY GATE)                                  -->
  <!-- ===================================================================== -->
  <div id="lock-screen" class="fixed inset-0 z-30 bg-void/95 backdrop-blur-xl flex flex-col items-center justify-center p-6 transition-all duration-700">
    <!-- Decorative HUD Corner Brackets -->
    <div class="fixed top-6 left-6 w-10 h-10 border-t-2 border-l-2 border-skycore/60 rounded-tl-lg pointer-events-none"></div>
    <div class="fixed top-6 right-6 w-10 h-10 border-t-2 border-r-2 border-skycore/60 rounded-tr-lg pointer-events-none"></div>
    <div class="fixed bottom-6 left-6 w-10 h-10 border-b-2 border-l-2 border-skycore/60 rounded-bl-lg pointer-events-none"></div>
    <div class="fixed bottom-6 right-6 w-10 h-10 border-b-2 border-r-2 border-skycore/60 rounded-br-lg pointer-events-none"></div>

    <!-- Header -->
    <div class="text-center mb-8">
      <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-skycore/10 border border-skycore/40 text-skycore font-mono text-[11px] tracking-widest mb-4">
        <span class="w-1.5 h-1.5 rounded-full bg-skycore animate-ping"></span>
        <span>PERSONAL VIRTUAL OS</span>
      </div>
      <h1 class="font-orbitron text-4xl sm:text-5xl font-black tracking-[0.25em] text-white glow-text-white pl-[0.25em]">
        S.U.W.O.N
      </h1>
      <p id="lock-status-text" class="font-mono text-xs tracking-[0.2em] text-skylight/80 mt-3 uppercase">
        SYSTEM ACCESS REQUIRED
      </p>
    </div>

    <!-- PIN Indicator Dots -->
    <div id="pin-display-box" class="flex items-center justify-center gap-4 mb-7 px-8 py-4 rounded-2xl hud-card-bright">
      <div class="pin-dot w-4 h-4 rounded-full border-2 border-skycore/60 transition-all duration-200"></div>
      <div class="pin-dot w-4 h-4 rounded-full border-2 border-skycore/60 transition-all duration-200"></div>
      <div class="pin-dot w-4 h-4 rounded-full border-2 border-skycore/60 transition-all duration-200"></div>
      <div class="pin-dot w-4 h-4 rounded-full border-2 border-skycore/60 transition-all duration-200"></div>
    </div>

    <!-- Numeric Keypad -->
    <div class="grid grid-cols-3 gap-3 w-full max-w-[280px]">
      <button onclick="pressPinDigit('1')" class="pin-btn h-14 sm:h-15 rounded-2xl bg-white/[0.04] hover:bg-skycore/20 active:bg-skycore/40 border border-skycore/30 hover:border-white/70 font-orbitron text-xl font-bold text-white transition flex items-center justify-center shadow-lg">1</button>
      <button onclick="pressPinDigit('2')" class="pin-btn h-14 sm:h-15 rounded-2xl bg-white/[0.04] hover:bg-skycore/20 active:bg-skycore/40 border border-skycore/30 hover:border-white/70 font-orbitron text-xl font-bold text-white transition flex items-center justify-center shadow-lg">2</button>
      <button onclick="pressPinDigit('3')" class="pin-btn h-14 sm:h-15 rounded-2xl bg-white/[0.04] hover:bg-skycore/20 active:bg-skycore/40 border border-skycore/30 hover:border-white/70 font-orbitron text-xl font-bold text-white transition flex items-center justify-center shadow-lg">3</button>
      <button onclick="pressPinDigit('4')" class="pin-btn h-14 sm:h-15 rounded-2xl bg-white/[0.04] hover:bg-skycore/20 active:bg-skycore/40 border border-skycore/30 hover:border-white/70 font-orbitron text-xl font-bold text-white transition flex items-center justify-center shadow-lg">4</button>
      <button onclick="pressPinDigit('5')" class="pin-btn h-14 sm:h-15 rounded-2xl bg-white/[0.04] hover:bg-skycore/20 active:bg-skycore/40 border border-skycore/30 hover:border-white/70 font-orbitron text-xl font-bold text-white transition flex items-center justify-center shadow-lg">5</button>
      <button onclick="pressPinDigit('6')" class="pin-btn h-14 sm:h-15 rounded-2xl bg-white/[0.04] hover:bg-skycore/20 active:bg-skycore/40 border border-skycore/30 hover:border-white/70 font-orbitron text-xl font-bold text-white transition flex items-center justify-center shadow-lg">6</button>
      <button onclick="pressPinDigit('7')" class="pin-btn h-14 sm:h-15 rounded-2xl bg-white/[0.04] hover:bg-skycore/20 active:bg-skycore/40 border border-skycore/30 hover:border-white/70 font-orbitron text-xl font-bold text-white transition flex items-center justify-center shadow-lg">7</button>
      <button onclick="pressPinDigit('8')" class="pin-btn h-14 sm:h-15 rounded-2xl bg-white/[0.04] hover:bg-skycore/20 active:bg-skycore/40 border border-skycore/30 hover:border-white/70 font-orbitron text-xl font-bold text-white transition flex items-center justify-center shadow-lg">8</button>
      <button onclick="pressPinDigit('9')" class="pin-btn h-14 sm:h-15 rounded-2xl bg-white/[0.04] hover:bg-skycore/20 active:bg-skycore/40 border border-skycore/30 hover:border-white/70 font-orbitron text-xl font-bold text-white transition flex items-center justify-center shadow-lg">9</button>
      <button onclick="clearPin()" class="pin-btn h-14 sm:h-15 rounded-2xl bg-white/[0.02] hover:bg-red-500/20 border border-skycore/20 hover:border-red-400/50 font-mono text-xs tracking-wider text-skylight/70 hover:text-red-200 transition flex items-center justify-center">CLR</button>
      <button onclick="pressPinDigit('0')" class="pin-btn h-14 sm:h-15 rounded-2xl bg-white/[0.04] hover:bg-skycore/20 active:bg-skycore/40 border border-skycore/30 hover:border-white/70 font-orbitron text-xl font-bold text-white transition flex items-center justify-center shadow-lg">0</button>
      <button onclick="backspacePin()" class="pin-btn h-14 sm:h-15 rounded-2xl bg-white/[0.02] hover:bg-skycore/20 border border-skycore/20 hover:border-skycore/60 text-skylight/80 hover:text-white transition flex items-center justify-center"><i class="fa-solid fa-delete-left"></i></button>
    </div>
  </div>

  <!-- Unlock Flash Overlay -->
  <div id="unlock-flash" class="fixed inset-0 z-40 bg-skycore/30 pointer-events-none opacity-0 transition-opacity duration-500"></div>

  <!-- ===================================================================== -->
  <!-- 2. HORIZONTAL 3-SCREEN WORKSPACE TRACK (LEFT | CENTER | RIGHT)        -->
  <!-- ===================================================================== -->
  <main id="workspace-track" style="transform: translateX(-100vw);">

    <!-- =================================================================== -->
    <!-- PANE 0 (LEFT): ARCHIVE // DIGITAL PROJECT & NOTE WORKSPACE          -->
    <!-- =================================================================== -->
    <section id="pane-left" class="workspace-pane flex flex-col p-2.5 sm:p-5 md:p-6 pr-10 sm:pr-20 md:pr-24 h-[100dvh] overflow-hidden">
      <!-- Top Header -->
      <header class="flex flex-wrap items-center justify-between gap-2 pb-2 border-b border-skycore/25 shrink-0">
        <div class="flex items-center gap-2.5">
          <div class="w-8 h-8 sm:w-9 sm:h-9 rounded-xl bg-skycore/15 border border-skycore/50 flex items-center justify-center text-skycore shadow-[0_0_15px_rgba(56,189,248,0.3)] shrink-0">
            <i class="fa-solid fa-folder-open text-sm sm:text-base"></i>
          </div>
          <div>
            <div class="flex items-center gap-2 flex-wrap">
              <span class="font-orbitron text-sm sm:text-lg font-bold tracking-wider text-white">ARCHIVE // NOTES</span>
              <span id="cloud-sync-badge" class="inline-flex items-center gap-1 px-2 py-0.5 rounded text-[10px] font-mono bg-amber-500/15 text-amber-300 border border-amber-400/40">
                <span class="w-1.5 h-1.5 rounded-full bg-amber-400"></span>
                <span>LOCAL ONLY</span>
              </span>
            </div>
            <p class="hidden sm:block text-[11px] text-skylight/70">진행 중인 프로젝트 데이터, 할 일 목록 및 파일 보관소</p>
          </div>
        </div>

        <button onclick="createNewNote()" class="px-3 py-1.5 rounded-xl bg-skycore text-void hover:bg-white font-semibold text-xs sm:text-sm flex items-center gap-1.5 transition shadow-[0_0_18px_rgba(56,189,248,0.4)]">
          <i class="fa-solid fa-plus"></i>
          <span>새 노트</span>
        </button>
      </header>

      <!-- Body (Mobile: Top Compact Strip + Bottom Editor / Desktop: Left Sidebar + Right Editor) -->
      <div class="flex-1 flex flex-col md:grid md:grid-cols-12 gap-2 sm:gap-3.5 my-2 overflow-hidden min-h-0">
        <!-- Notes List & Storage Gauge -->
        <aside class="md:col-span-4 xl:col-span-3 flex flex-col hud-card-bright rounded-2xl p-2 sm:p-2.5 shrink-0 md:shrink md:min-h-0 md:overflow-hidden">
          <!-- Storage Space Indicator Gauge -->
          <div class="mb-2 px-2 py-1.5 rounded-xl bg-void/60 border border-skycore/25 shrink-0">
            <div class="flex items-center justify-between text-[10px] font-mono mb-1">
              <span class="text-skylight/80 flex items-center gap-1">
                <i class="fa-solid fa-hard-drive text-skycore"></i>
                <span>STORAGE</span>
              </span>
              <span id="storage-text" class="text-skycore font-bold">0 KB / 5.0 MB (0%)</span>
            </div>
            <div class="w-full h-1.5 rounded-full bg-white/10 overflow-hidden">
              <div id="storage-bar" class="h-full rounded-full bg-gradient-to-r from-skycore to-cyan-300 transition-all duration-300" style="width: 0%;"></div>
            </div>
            <div id="storage-remaining" class="text-[9px] font-mono text-skylight/55 mt-0.5 text-right">
              남은 공간: 5.0 MB
            </div>
          </div>

          <!-- 4 Category Tabs in a single row -->
          <div class="grid grid-cols-4 gap-1.5 shrink-0">
            <button type="button" onclick="selectCategoryTab('TO-DO')" data-cat="TO-DO"
              class="cat-tab-btn py-2 px-1 rounded-xl border text-center transition bg-white/5 border-skycore/25 text-skylight hover:bg-white/10">
              <div class="text-[10px] font-mono font-bold">TO-DO</div>
            </button>
            <button type="button" onclick="selectCategoryTab('PROJECT')" data-cat="PROJECT"
              class="cat-tab-btn py-2 px-1 rounded-xl border text-center transition bg-skycore text-void border-skycore font-bold">
              <div class="text-[10px] font-mono font-bold">PROJECT</div>
            </button>
            <button type="button" onclick="selectCategoryTab('IDEA')" data-cat="IDEA"
              class="cat-tab-btn py-2 px-1 rounded-xl border text-center transition bg-white/5 border-skycore/25 text-skylight hover:bg-white/10">
              <div class="text-[10px] font-mono font-bold">IDEA</div>
            </button>
            <button type="button" onclick="selectCategoryTab('LOG')" data-cat="LOG"
              class="cat-tab-btn py-2 px-1 rounded-xl border text-center transition bg-white/5 border-skycore/25 text-skylight hover:bg-white/10">
              <div class="text-[10px] font-mono font-bold">LOG</div>
            </button>
          </div>
        </aside>

        <!-- Right Panel Container: Switches between Category Note List, Note Editor & Dedicated To-Do View -->
        <div class="flex-1 md:col-span-8 xl:col-span-9 flex flex-col rounded-2xl frosted-notebook text-slate-100 overflow-hidden min-h-0">
          <!-- CATEGORY NOTE LIST VIEW -->
          <div id="category-list-view" class="flex-1 flex flex-col min-h-0 overflow-hidden">
            <div class="px-3 sm:px-5 py-2.5 bg-white/[0.05] border-b border-skycore/25 flex items-center justify-between gap-2 shrink-0">
              <div class="flex items-center gap-2">
                <span id="cat-list-badge" class="px-2 py-0.5 rounded-lg bg-skycore text-void font-mono text-[10px] font-bold tracking-wider">PROJECT</span>
                <h3 class="text-sm sm:text-base font-bold text-white">노트 목록</h3>
              </div>
              <span id="cat-list-count" class="text-[10px] font-mono text-skylight/70">0개의 노트</span>
            </div>
            <div class="px-3 sm:px-5 pt-2.5 shrink-0">
              <div class="relative">
                <i class="fa-solid fa-magnifying-glass absolute left-3 top-1/2 -translate-y-1/2 text-skycore/70 text-[10px]"></i>
                <input id="note-search" type="text" oninput="renderNotesList()" placeholder="이 항목에서 검색..."
                  class="w-full pl-8 pr-3 py-1.5 rounded-xl bg-void/65 border border-skycore/30 focus:border-white text-xs text-white placeholder-skylight/40 focus:outline-none transition" />
              </div>
            </div>
            <div id="notes-list-container" class="flex-1 overflow-y-auto p-3 sm:p-5 space-y-2 min-h-0">
              <!-- Populated via JS -->
            </div>
          </div>

          <!-- REGULAR NOTE EDITOR VIEW -->
          <div id="note-editor-view" class="flex-1 hidden flex-col min-h-0 overflow-hidden">
            <!-- Toolbar -->
            <div class="px-3 sm:px-4 py-2 bg-white/[0.05] border-b border-skycore/25 flex flex-wrap items-center justify-between gap-2 shrink-0">
              <div class="flex items-center gap-2 flex-1 min-w-[140px]">
                <button type="button" onclick="backToCategoryList()" title="목록으로 돌아가기"
                  class="px-2 py-1 rounded-lg bg-white/10 hover:bg-skycore/30 border border-white/15 text-skylight text-[11px] font-mono flex items-center gap-1 shrink-0 transition">
                  <i class="fa-solid fa-chevron-left text-[9px]"></i>
                  <span>목록</span>
                </button>
                <select id="editor-tag" onchange="saveCurrentNote()" class="px-2 py-1 rounded-lg bg-skycore/20 border border-skycore/50 text-skylight font-mono text-[11px] font-bold focus:outline-none">
                  <option value="PROJECT" class="bg-panel text-white">PROJECT</option>
                  <option value="IDEA" class="bg-panel text-white">IDEA</option>
                  <option value="LOG" class="bg-panel text-white">LOG</option>
                </select>
                <input id="editor-title" type="text" oninput="saveCurrentNote()" placeholder="프로젝트 제목..."
                  class="w-full bg-transparent text-sm sm:text-base font-bold text-white placeholder-skylight/35 focus:outline-none" />
              </div>

              <div class="flex items-center gap-1.5">
                <span id="save-indicator" class="hidden sm:inline-flex items-center text-[10px] font-mono text-skycore bg-skycore/10 px-2 py-1 rounded-md border border-skycore/30">
                  <i class="fa-solid fa-check-circle mr-1"></i>SYNCED
                </span>
                <input id="file-attachment-input" type="file" multiple accept="image/*,.pdf,.txt,.md,.json,.csv,.doc,.docx,.zip" class="hidden" onchange="handleFileAttachments(event)" />
                <button type="button" onclick="triggerAttachmentPicker()"
                  class="px-2.5 py-1 rounded-xl bg-skycore/25 hover:bg-skycore text-white hover:text-void border border-skycore/60 text-xs font-medium flex items-center gap-1.5 transition cursor-pointer">
                  <i class="fa-solid fa-paperclip"></i>
                  <span>첨부</span>
                </button>
                <button type="button" onclick="sendNoteToAI()" title="AI에게 분석 요청"
                  class="px-2.5 py-1 rounded-xl bg-white/10 hover:bg-white/20 border border-white/20 text-skylight text-xs font-medium flex items-center gap-1.5 transition">
                  <i class="fa-solid fa-wand-magic-sparkles text-skycore"></i>
                  <span class="hidden sm:inline">AI 분석</span>
                </button>
                <button type="button" onclick="deleteCurrentNote()" title="노트 삭제"
                  class="p-1.5 rounded-xl text-skylight/50 hover:text-red-400 hover:bg-red-500/15 transition">
                  <i class="fa-solid fa-trash-can text-xs sm:text-sm"></i>
                </button>
              </div>
            </div>

            <!-- Editor Area (Cleanly fitted to screen, zero checklist clutter) -->
            <div class="flex-1 flex flex-col p-3 sm:p-4 overflow-hidden min-h-0 gap-2">
              <div class="text-[10px] font-mono text-skylight/50 flex items-center justify-between shrink-0">
                <span id="editor-meta-date">LAST UPDATED: --</span>
                <span>FROSTED VAULT</span>
              </div>

              <textarea id="editor-content" oninput="saveCurrentNote()" placeholder="여기에 자유롭게 프로젝트 기획, 메모, 아이디어를 기록하십시오..."
                class="w-full flex-1 min-h-0 resize-none bg-transparent text-sky-50 text-sm sm:text-base leading-relaxed focus:outline-none placeholder-skylight/30 overflow-y-auto"></textarea>

              <!-- Attachments Section (Compact scrollable strip when populated) -->
              <div id="attachments-section" class="pt-2 border-t border-skycore/25 hidden shrink-0 max-h-[26vh] overflow-y-auto">
                <div class="flex items-center justify-between mb-1.5">
                  <span class="text-[11px] font-mono font-bold text-skylight flex items-center gap-1.5">
                    <i class="fa-solid fa-paperclip text-skycore"></i>
                    ATTACHMENTS (<span id="attachment-count">0</span>)
                  </span>
                </div>
                <div id="attachments-grid" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-2">
                  <!-- Attachment cards rendered here -->
                </div>
              </div>
            </div>
          </div>

          <!-- DEDICATED FULL-PANEL TO-DO LIST VIEW -->
          <div id="todo-panel-view" class="flex-1 hidden flex-col min-h-0 overflow-hidden">
            <!-- To-Do Header -->
            <div class="px-3 sm:px-5 py-2.5 bg-white/[0.05] border-b border-skycore/25 flex flex-wrap items-center justify-between gap-2 shrink-0">
              <div class="flex items-center gap-2.5">
                <span class="px-2 py-0.5 rounded-lg bg-skycore text-void font-mono text-[10px] font-bold tracking-wider">TO-DO</span>
                <h3 class="text-sm sm:text-base font-bold text-white">할 일 목록 (TO-DO LIST)</h3>
              </div>
              <div class="flex items-center gap-2">
                <span id="checklist-counter" class="text-[10px] font-mono text-skycore bg-skycore/15 px-2.5 py-1 rounded-full border border-skycore/35 font-bold">
                  0 / 0
                </span>
                <button type="button" onclick="clearCompletedTodos()"
                  class="px-2.5 py-1 rounded-xl bg-white/10 hover:bg-red-500/20 border border-white/15 hover:border-red-400/50 text-[11px] font-mono text-skylight hover:text-red-200 transition">
                  완료 정리
                </button>
              </div>
            </div>

            <!-- To-Do Progress Bar & Body -->
            <div class="flex-1 flex flex-col p-3 sm:p-5 overflow-hidden min-h-0 gap-3">
              <!-- Progress Bar -->
              <div class="shrink-0">
                <div class="flex items-center justify-between text-[10px] font-mono text-skylight/70 mb-1">
                  <span>TASK COMPLETION</span>
                  <span id="todo-progress-pct" class="text-skycore font-bold">0%</span>
                </div>
                <div class="w-full h-2 rounded-full bg-void/70 border border-skycore/25 overflow-hidden">
                  <div id="todo-progress-bar" class="h-full rounded-full bg-gradient-to-r from-skycore to-cyan-300 transition-all duration-300" style="width: 0%;"></div>
                </div>
              </div>

              <!-- Add Task Input -->
              <form onsubmit="addChecklistItem(event)" class="flex items-center gap-2 shrink-0">
                <input id="checklist-input" type="text" placeholder="새 할 일을 입력하고 Enter 또는 추가..."
                  class="flex-1 px-3.5 py-2 rounded-xl bg-void/65 border border-skycore/35 focus:border-white text-xs sm:text-sm text-white placeholder-skylight/35 focus:outline-none transition" />
                <button type="submit"
                  class="px-4 py-2 rounded-xl bg-skycore hover:bg-white text-void font-semibold text-xs sm:text-sm flex items-center gap-1.5 transition shrink-0 shadow-[0_0_15px_rgba(56,189,248,0.3)]">
                  <i class="fa-solid fa-plus"></i>
                  <span>추가</span>
                </button>
              </form>

              <!-- Scrollable Full-Height Checklist Items -->
              <div id="checklist-items" class="flex-1 overflow-y-auto space-y-2 pr-1 min-h-0">
                <!-- Populated via JS -->
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Right-Edge Return Button to Main Hub -->
      <button onclick="navigateTo('center')" title="메인 허브로 돌아가기"
        class="side-wing-right absolute right-1.5 sm:right-5 top-1/2 -translate-y-1/2 z-20 px-1.5 sm:px-3.5 py-4 sm:py-8 rounded-xl sm:rounded-2xl backdrop-blur-md flex flex-col items-center justify-center gap-2 text-white cursor-pointer group">
        <i class="fa-solid fa-chevron-right text-skycore group-hover:text-white group-hover:translate-x-1 transition-all text-xs sm:text-lg"></i>
        <span class="font-orbitron text-[9px] sm:text-xs tracking-[0.18em] text-white font-bold" style="writing-mode: vertical-rl;">MAIN HUB</span>
        <span class="hidden sm:inline text-[10px] text-skylight font-medium">메인 복귀</span>
        <div class="w-1.5 h-1.5 rounded-full bg-skycore animate-pulse"></div>
      </button>
    </section>

    <!-- =================================================================== -->
    <!-- PANE 1 (CENTER): MAIN FLOATING HUD (S.U.W.O.N + REALTIME CLOCK)     -->
    <!-- =================================================================== -->
    <section id="pane-center" class="workspace-pane flex flex-col items-center justify-center relative">
      <!-- Ambient HUD Rings -->
      <div class="hud-aura absolute left-1/2 top-1/2 w-[250px] h-[250px] sm:w-[430px] sm:h-[430px] rounded-full bg-skycore/10 blur-3xl pointer-events-none"></div>
      <div class="hud-ring-1 absolute left-1/2 top-1/2 w-[230px] h-[230px] sm:w-[410px] sm:h-[410px] rounded-full border border-dashed border-skycore/25 pointer-events-none"></div>
      <div class="hud-ring-2 absolute left-1/2 top-1/2 w-[280px] h-[280px] sm:w-[490px] sm:h-[490px] rounded-full border border-skycore/15 pointer-events-none"></div>

      <!-- Top-Left Status Line -->
      <div class="absolute top-4 left-4 sm:left-6 flex items-center gap-2 text-[10px] sm:text-xs font-mono text-skylight/70">
        <span class="inline-block w-1.5 h-1.5 rounded-full bg-skycore shadow-[0_0_8px_#38bdf8]"></span>
        <span>CORE_ONLINE</span>
      </div>

      <!-- LEFT WING: ARCHIVE / NOTES -->
      <button onclick="navigateTo('left')" aria-label="프로젝트 노트 열기"
        class="side-wing-left absolute left-2 sm:left-6 md:left-10 top-1/2 -translate-y-1/2 z-20 w-11 sm:w-32 md:w-36 py-4 sm:py-8 px-1 sm:px-3.5 rounded-xl sm:rounded-2xl backdrop-blur-md flex flex-col items-center justify-between gap-2.5 sm:gap-4 text-white cursor-pointer group">
        <div class="hidden sm:flex w-full items-center justify-between text-[10px] font-mono text-skylight/80">
          <span class="w-1.5 h-1.5 rounded-full bg-skycore shadow-[0_0_8px_#38bdf8]"></span>
          <span>MOD_01</span>
        </div>

        <div class="flex flex-col items-center text-center gap-1.5 sm:gap-2">
          <div class="w-7 h-7 sm:w-12 sm:h-12 rounded-lg sm:rounded-xl bg-skycore/20 border border-white/40 flex items-center justify-center text-white group-hover:bg-skycore group-hover:text-void transition">
            <i class="fa-solid fa-folder-open text-xs sm:text-lg"></i>
          </div>
          <span class="hidden sm:inline font-orbitron text-xs font-bold tracking-wider text-white">◀ ARCHIVE</span>
          <span class="sm:hidden font-orbitron text-[9px] font-bold tracking-widest text-white" style="writing-mode: vertical-rl; transform: rotate(180deg);">NOTES</span>
          <span class="hidden sm:inline text-xs font-medium text-skylight leading-tight">프로젝트 노트</span>
        </div>

        <div class="w-full pt-1.5 sm:pt-2 border-t border-skycore/30 flex items-center justify-center gap-1 text-[10px] font-mono text-skycore group-hover:text-white">
          <i class="fa-solid fa-angles-left group-hover:-translate-x-1 transition-transform"></i>
          <span class="hidden sm:inline">OPEN</span>
        </div>
      </button>

      <!-- CENTERPIECE -->
      <div class="relative z-10 flex flex-col items-center justify-center text-center px-14 sm:px-44 select-none">
        <div class="flex items-center gap-2 sm:gap-3 mb-3 sm:mb-4 opacity-85">
          <span class="w-4 sm:w-12 h-[1px] bg-gradient-to-r from-transparent to-skycore"></span>
          <span id="hub-subtitle" data-orig="AUTONOMOUS ASSISTANT" class="font-mono text-[9px] sm:text-xs tracking-[0.22em] sm:tracking-[0.35em] text-skycore uppercase">AUTONOMOUS ASSISTANT</span>
          <span class="w-4 sm:w-12 h-[1px] bg-gradient-to-l from-transparent to-skycore"></span>
        </div>

        <h1 id="hub-title" data-orig="S.U.W.O.N" class="font-orbitron text-3xl sm:text-6xl md:text-7xl lg:text-8xl font-black tracking-[0.18em] sm:tracking-[0.22em] text-white glow-text-white pl-[0.18em] sm:pl-[0.22em]">
          S.U.W.O.N
        </h1>

        <div class="w-20 sm:w-36 h-[2px] bg-gradient-to-r from-transparent via-skycore to-transparent my-4 sm:my-6"></div>

        <div class="flex flex-col items-center">
          <div id="hud-clock-time" class="font-orbitron text-xl sm:text-4xl font-semibold tracking-[0.15em] sm:tracking-[0.18em] text-skylight glow-text-sky">
            00:00:00
          </div>
          <div id="hud-clock-date" class="font-mono text-[10px] sm:text-sm tracking-[0.2em] sm:tracking-[0.25em] text-white/65 mt-1.5 sm:mt-2 uppercase">
            YYYY.MM.DD // DAY
          </div>
        </div>
      </div>

      <!-- RIGHT WING: AI CORE -->
      <button onclick="navigateTo('right')" aria-label="S.U.W.O.N AI 비서 열기"
        class="side-wing-right absolute right-2 sm:right-6 md:right-10 top-1/2 -translate-y-1/2 z-20 w-11 sm:w-32 md:w-36 py-4 sm:py-8 px-1 sm:px-3.5 rounded-xl sm:rounded-2xl backdrop-blur-md flex flex-col items-center justify-between gap-2.5 sm:gap-4 text-white cursor-pointer group">
        <div class="hidden sm:flex w-full items-center justify-between text-[10px] font-mono text-skylight/80">
          <span>MOD_02</span>
          <span class="w-1.5 h-1.5 rounded-full bg-skycore shadow-[0_0_8px_#38bdf8]"></span>
        </div>

        <div class="flex flex-col items-center text-center gap-1.5 sm:gap-2">
          <div class="w-7 h-7 sm:w-12 sm:h-12 rounded-lg sm:rounded-xl bg-skycore/20 border border-white/40 flex items-center justify-center text-white group-hover:bg-skycore group-hover:text-void transition">
            <i class="fa-solid fa-microchip text-xs sm:text-lg"></i>
          </div>
          <span class="hidden sm:inline font-orbitron text-xs font-bold tracking-wider text-white">AI CORE ▶</span>
          <span class="sm:hidden font-orbitron text-[9px] font-bold tracking-widest text-white" style="writing-mode: vertical-rl;">AI CORE</span>
          <span class="hidden sm:inline text-xs font-medium text-skylight leading-tight">AI 비서</span>
        </div>

        <div class="w-full pt-1.5 sm:pt-2 border-t border-skycore/30 flex items-center justify-center gap-1 text-[10px] font-mono text-skycore group-hover:text-white">
          <span class="hidden sm:inline">OPEN</span>
          <i class="fa-solid fa-angles-right group-hover:translate-x-1 transition-transform"></i>
        </div>
      </button>

      <!-- BOTTOM MINI MUSIC PLAYER (LOCAL AUDIO FILES) -->
      <div id="music-player-bar" onclick="event.stopPropagation()" class="absolute bottom-3 sm:bottom-5 left-1/2 -translate-x-1/2 z-20 w-[92%] max-w-md hud-card-bright rounded-2xl px-3.5 py-2.5 flex flex-col gap-2 border border-skycore/35 shadow-[0_0_24px_rgba(56,189,248,0.18)]">
        <input id="local-audio-input" type="file" accept="audio/*,.mp3,.wav,.m4a,.aac,.ogg,.flac" multiple class="hidden" onclick="event.stopPropagation()" onchange="handleLocalAudioFiles(event)" />
        <audio id="local-audio-el" preload="metadata"></audio>

        <!-- Track Info & File Upload -->
        <div class="flex items-center justify-between gap-2">
          <div class="flex items-center gap-2 min-w-0">
            <div class="w-7 h-7 rounded-lg bg-skycore/20 border border-skycore/40 flex items-center justify-center text-skycore shrink-0">
              <i class="fa-solid fa-music text-xs"></i>
            </div>
            <div class="min-w-0">
              <div id="music-track-title" class="text-[11px] font-mono font-bold text-white truncate">LOCAL AUDIO DECK</div>
              <div id="music-track-status" class="text-[9px] font-mono text-skylight/60 truncate">음악 파일을 추가해 주세요 (0 / 0)</div>
            </div>
          </div>
          <label for="local-audio-input" onclick="event.stopPropagation();" title="음악 파일 추가"
            class="px-2.5 py-1 rounded-lg bg-skycore/20 hover:bg-skycore text-white hover:text-void border border-skycore/40 text-[10px] font-mono font-bold flex items-center gap-1 shrink-0 transition cursor-pointer">
            <i class="fa-solid fa-plus"></i>
            <span>파일 추가</span>
          </label>
        </div>

        <!-- Progress Bar -->
        <div class="flex items-center gap-2">
          <span id="music-time-cur" class="text-[9px] font-mono text-skylight/70 w-7 text-right">0:00</span>
          <input id="music-seek-bar" type="range" min="0" max="100" value="0" oninput="seekLocalAudio(this.value)"
            class="flex-1 h-1 accent-sky-400 cursor-pointer bg-white/15 rounded-lg" />
          <span id="music-time-dur" class="text-[9px] font-mono text-skylight/70 w-7">0:00</span>
        </div>

        <!-- Center Controls: Playlist | Prev | Play/Pause | Next | Shuffle -->
        <div class="flex items-center justify-center gap-4 pt-0.5">
          <button type="button" id="music-playlist-toggle" onclick="event.stopPropagation(); togglePlaylistDrawer();" title="플레이리스트 열기/닫기"
            class="w-8 h-8 rounded-full bg-white/5 hover:bg-skycore/25 border border-skycore/25 text-skylight/80 hover:text-white flex items-center justify-center text-xs transition">
            <i id="music-playlist-icon" class="fa-solid fa-list-ul"></i>
          </button>
          <button type="button" onclick="event.stopPropagation(); playPrevTrack();" title="이전 곡"
            class="w-8 h-8 rounded-full bg-white/5 hover:bg-skycore/25 border border-skycore/25 text-skylight hover:text-white flex items-center justify-center text-xs transition">
            <i class="fa-solid fa-backward-step"></i>
          </button>
          <button type="button" id="music-play-btn" onclick="event.stopPropagation(); toggleLocalPlay();" title="재생 / 일시정지"
            class="w-10 h-10 rounded-full bg-skycore hover:bg-white text-void flex items-center justify-center text-sm shadow-[0_0_16px_rgba(56,189,248,0.45)] transition">
            <i id="music-play-icon" class="fa-solid fa-play ml-0.5"></i>
          </button>
          <button type="button" onclick="event.stopPropagation(); playNextTrack();" title="다음 곡"
            class="w-8 h-8 rounded-full bg-white/5 hover:bg-skycore/25 border border-skycore/25 text-skylight hover:text-white flex items-center justify-center text-xs transition">
            <i class="fa-solid fa-forward-step"></i>
          </button>
          <button type="button" id="music-shuffle-btn" onclick="event.stopPropagation(); toggleShuffleMode();" title="셔플 켜기/끄기"
            class="w-8 h-8 rounded-full bg-white/5 hover:bg-skycore/25 border border-skycore/25 text-skylight/60 hover:text-white flex items-center justify-center text-xs transition">
            <i class="fa-solid fa-shuffle"></i>
          </button>
        </div>

        <!-- Expandable Playlist Drawer (View, Play, Reorder, Delete) -->
        <div id="music-playlist-drawer" class="hidden flex-col gap-1.5 pt-2 mt-1 border-t border-skycore/25 max-h-44 overflow-y-auto pr-0.5">
          <div class="flex items-center justify-between text-[9px] font-mono text-skylight/60 px-1">
            <span>PLAYLIST ORDER</span>
            <span id="playlist-count-label">0 TRACKS</span>
          </div>
          <div id="music-playlist-items" class="flex flex-col gap-1">
            <!-- Populated via JS -->
          </div>
        </div>
      </div>
    </section>

    <!-- =================================================================== -->
    <!-- PANE 2 (RIGHT): S.U.W.O.N // AI CORE ASSISTANT TERMINAL             -->
    <!-- =================================================================== -->
    <section id="pane-right" class="workspace-pane flex flex-col p-2.5 sm:p-5 md:p-6 pl-10 sm:pl-20 md:pl-24 h-[100dvh] overflow-hidden">
      <!-- Left-Edge Return Button to Main Hub -->
      <button onclick="navigateTo('center')" title="메인 허브로 돌아가기"
        class="side-wing-left absolute left-1.5 sm:left-5 top-1/2 -translate-y-1/2 z-20 px-1.5 sm:px-3.5 py-4 sm:py-8 rounded-xl sm:rounded-2xl backdrop-blur-md flex flex-col items-center justify-center gap-2 text-white cursor-pointer group">
        <i class="fa-solid fa-chevron-left text-skycore group-hover:text-white group-hover:-translate-x-1 transition-all text-xs sm:text-lg"></i>
        <span class="font-orbitron text-[9px] sm:text-xs tracking-[0.18em] text-white font-bold" style="writing-mode: vertical-rl; transform: rotate(180deg);">MAIN HUB</span>
        <span class="hidden sm:inline text-[10px] text-skylight font-medium">메인 복귀</span>
        <div class="w-1.5 h-1.5 rounded-full bg-skycore animate-pulse"></div>
      </button>

      <!-- Header -->
      <header class="flex flex-wrap items-center justify-between gap-2 pb-2 border-b border-skycore/25 shrink-0">
        <div class="flex items-center gap-2.5">
          <div class="w-8 h-8 sm:w-9 sm:h-9 rounded-xl bg-skycore/15 border border-skycore/50 flex items-center justify-center text-skycore shadow-[0_0_15px_rgba(56,189,248,0.3)] shrink-0">
            <i class="fa-solid fa-microchip text-sm sm:text-base"></i>
          </div>
          <div>
            <div class="flex items-center gap-2 flex-wrap">
              <span class="font-orbitron text-sm sm:text-lg font-bold tracking-wider text-white">S.U.W.O.N // AI CORE</span>
              <span id="ai-mode-badge" class="inline-flex items-center gap-1 px-2 py-0.5 rounded text-[10px] font-mono bg-skycore/15 text-skycore border border-skycore/40">
                LOCAL_CORE
              </span>
            </div>
            <p class="hidden sm:block text-[11px] text-skylight/70">개인 전담 AI 비서 터미널</p>
          </div>
        </div>
        <button onclick="clearChatHistory()" title="대화 로그 초기화"
          class="px-3 py-1.5 rounded-xl bg-white/5 hover:bg-red-500/20 border border-skycore/30 hover:border-red-400/50 text-skylight hover:text-red-200 text-xs font-mono flex items-center gap-1.5 transition">
          <i class="fa-solid fa-rotate-left"></i>
          <span>초기화</span>
        </button>
      </header>

      <!-- Chat Terminal Body -->
      <div class="flex-1 flex flex-col hud-card-bright rounded-2xl my-2 overflow-hidden min-h-0">
        <!-- Quick Commands -->
        <div class="px-3 py-2 border-b border-skycore/20 flex items-center gap-1.5 overflow-x-auto shrink-0">
          <button type="button" onclick="triggerQuickCommand('현재 프로젝트 노트 브리핑해줘')"
            class="px-2.5 py-1 rounded-full bg-skycore/15 hover:bg-skycore text-skylight hover:text-void border border-skycore/35 text-[11px] font-mono whitespace-nowrap transition">
            노트 브리핑
          </button>
          <button type="button" onclick="triggerQuickCommand('시스템 상태 점검해줘')"
            class="px-2.5 py-1 rounded-full bg-white/5 hover:bg-skycore text-skylight hover:text-void border border-white/15 text-[11px] font-mono whitespace-nowrap transition">
            상태 점검
          </button>
          <button type="button" onclick="triggerQuickCommand('오늘 할 일 정리 방법 제안해줘')"
            class="px-2.5 py-1 rounded-full bg-white/5 hover:bg-skycore text-skylight hover:text-void border border-white/15 text-[11px] font-mono whitespace-nowrap transition">
            할 일 정리
          </button>
        </div>

        <!-- Messages -->
        <div id="chat-messages" class="flex-1 overflow-y-auto p-3 sm:p-4 space-y-3 min-h-0"></div>

        <!-- Input Form -->
        <form onsubmit="handleChatSubmit(event)" class="p-2.5 sm:p-3 border-t border-skycore/25 bg-void/40 flex items-center gap-2 shrink-0">
          <input id="chat-input" type="text" placeholder="S.U.W.O.N에게 명령을 입력하세요..."
            class="flex-1 px-3.5 py-2 rounded-xl bg-void/70 border border-skycore/35 focus:border-white text-xs sm:text-sm text-white placeholder-skylight/40 focus:outline-none transition min-w-0" />
          <button type="submit"
            class="px-4 py-2 rounded-xl bg-skycore hover:bg-white text-void font-semibold text-xs sm:text-sm flex items-center gap-1.5 transition shrink-0 shadow-[0_0_15px_rgba(56,189,248,0.3)]">
            <i class="fa-solid fa-paper-plane"></i>
            <span class="hidden sm:inline">전송</span>
          </button>
        </form>
      </div>
    </section>

  </main>

  <!-- ===================================================================== -->
  <!-- SYSTEM SETTINGS MODAL (PIN CHANGE & OPTIONAL GEMINI API KEY)          -->
  <!-- ===================================================================== -->
  <div id="settings-modal" class="fixed inset-0 z-50 bg-void/85 backdrop-blur-md hidden items-center justify-center p-4">
    <div class="w-full max-w-md rounded-2xl hud-card-bright p-6 border border-skycore/50 shadow-2xl">
      <div class="flex items-center justify-between pb-3 border-b border-skycore/30 mb-5">
        <div class="flex items-center gap-2">
          <i class="fa-solid fa-sliders text-skycore"></i>
          <h3 class="font-orbitron text-sm sm:text-base font-bold tracking-wider text-white">SYSTEM CONFIGURATION</h3>
        </div>
        <button onclick="closeSettingsModal()" class="text-skylight/70 hover:text-white">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>

      <div class="space-y-4">
        <div>
          <label class="block font-mono text-xs text-skylight mb-1.5">ACCESS PIN CODE (4자리 숫자)</label>
          <input id="setting-pin-input" type="password" maxlength="4" inputmode="numeric" pattern="[0-9]*" placeholder="새 4자리 PIN"
            class="w-full px-3.5 py-2.5 rounded-xl bg-void/80 border border-skycore/40 focus:border-white text-white font-mono tracking-widest text-sm focus:outline-none" />
          <p class="text-[11px] text-skylight/60 mt-1">접속 시 사용할 본인만의 4자리 보안 코드입니다.</p>
        </div>

        <div>
          <label class="block font-mono text-xs text-skylight mb-1.5">GEMINI API KEY (선택 사항 — 실시간 AI 연동)</label>
          <input id="setting-apikey-input" type="password" placeholder="비워두면 내장 S.U.W.O.N 엔진 작동"
            class="w-full px-3.5 py-2.5 rounded-xl bg-void/80 border border-skycore/40 focus:border-white text-white font-mono text-xs focus:outline-none" />
        </div>
      </div>

      <div class="mt-6 flex items-center justify-end gap-2">
        <button onclick="closeSettingsModal()" class="px-4 py-2 rounded-xl bg-white/5 hover:bg-white/10 text-skylight text-xs font-mono">CANCEL</button>
        <button onclick="saveSettings()" class="px-5 py-2 rounded-xl bg-skycore hover:bg-white text-void font-bold text-xs font-mono transition">APPLY & SAVE</button>
      </div>
    </div>
  </div>

  <!-- Image Preview Lightbox Modal -->
  <div id="image-modal" onclick="closeImageModal()" class="fixed inset-0 z-50 bg-void/90 backdrop-blur-lg hidden items-center justify-center p-4 cursor-zoom-out">
    <img id="image-modal-src" src="" alt="Preview" class="max-w-full max-h-[88vh] rounded-2xl border border-skycore/50 shadow-[0_0_50px_rgba(56,189,248,0.3)]" />
  </div>

  <!-- Non-Blocking Toast -->
  <div id="hud-toast" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 px-4 py-2 rounded-full bg-panel/95 border border-skycore text-white font-mono text-[11px] tracking-wider shadow-[0_0_25px_rgba(56,189,248,0.4)] opacity-0 pointer-events-none transition-all duration-300">
    NOTIFICATION
  </div>

  <!-- ===================================================================== -->
  <!-- FIREBASE CLOUD SYNC MODULE                                            -->
  <!-- ===================================================================== -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import { getFirestore, collection, doc, setDoc, deleteDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    const appId = typeof __app_id !== 'undefined' ? __app_id : 'suwon-personal-os';
    let db = null;
    let auth = null;
    let currentUser = null;
    let cloudAvailable = false;

    function updateCloudBadge(isOnline, label) {
      const badge = document.getElementById('cloud-sync-badge');
      if (!badge) return;
      if (isOnline) {
        badge.className = 'inline-flex items-center gap-1 px-2 py-0.5 rounded text-[10px] font-mono bg-emerald-500/15 text-emerald-300 border border-emerald-400/40';
        badge.innerHTML = `<span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse"></span><span>${label || 'CLOUD SYNCED'}</span>`;
      } else {
        badge.className = 'inline-flex items-center gap-1 px-2 py-0.5 rounded text-[10px] font-mono bg-amber-500/15 text-amber-300 border border-amber-400/40';
        badge.innerHTML = `<span class="w-1.5 h-1.5 rounded-full bg-amber-400"></span><span>${label || 'LOCAL ONLY'}</span>`;
      }
    }

    async function initCloudSync() {
      try {
        if (typeof __firebase_config === 'undefined' || !__firebase_config) {
          updateCloudBadge(false, 'LOCAL ONLY');
          return;
        }
        const firebaseConfig = JSON.parse(__firebase_config);
        const app = initializeApp(firebaseConfig);
        db = getFirestore(app);
        auth = getAuth(app);

        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }

        currentUser = auth.currentUser;
        if (!currentUser) {
          updateCloudBadge(false, 'LOCAL ONLY');
          return;
        }

        cloudAvailable = true;
        updateCloudBadge(true, 'CLOUD SYNCED');

        const notesCol = collection(db, 'artifacts', appId, 'users', currentUser.uid, 'notes');
        onSnapshot(notesCol, (snapshot) => {
          const cloudNotes = [];
          snapshot.forEach(d => {
            const data = d.data();
            cloudNotes.push({ id: d.id, ...data });
          });
          cloudNotes.sort((a, b) => (b.updatedMs || 0) - (a.updatedMs || 0));
          if (cloudNotes.length > 0 && typeof window.onCloudNotesReceived === 'function') {
            window.onCloudNotesReceived(cloudNotes);
          }
        }, (err) => {
          console.error('Firestore snapshot error:', err);
          updateCloudBadge(false, 'LOCAL ONLY');
        });
      } catch (err) {
        console.warn('Cloud sync unavailable, using local fallback:', err);
        updateCloudBadge(false, 'LOCAL ONLY');
      }
    }

    window.cloudSaveNote = async function (note) {
      if (!cloudAvailable || !db || !currentUser) return;
      try {
        const ref = doc(db, 'artifacts', appId, 'users', currentUser.uid, 'notes', note.id);
        await setDoc(ref, {
          tag: note.tag || 'PROJECT',
          title: note.title || '',
          content: note.content || '',
          updatedAt: note.updatedAt || '',
          updatedMs: note.updatedMs || Date.now(),
          todos: note.todos || [],
          attachments: note.attachments || []
        });
      } catch (err) {
        console.error('Cloud save error:', err);
      }
    };

    window.cloudDeleteNote = async function (noteId) {
      if (!cloudAvailable || !db || !currentUser) return;
      try {
        const ref = doc(db, 'artifacts', appId, 'users', currentUser.uid, 'notes', noteId);
        await deleteDoc(ref);
      } catch (err) {
        console.error('Cloud delete error:', err);
      }
    };

    window.cloudSaveTodos = async function (todosArray) {
      if (!cloudAvailable || !db || !currentUser) return;
      try {
        const ref = doc(db, 'artifacts', appId, 'users', currentUser.uid, 'notes', 'suwon_todo_list');
        await setDoc(ref, {
          isTodoDoc: true,
          todos: todosArray || [],
          updatedMs: Date.now()
        });
      } catch (err) {
        console.error('Cloud save todos error:', err);
      }
    };

    window.cloudSavePlaylist = async function (playlistArray) {
      if (!cloudAvailable || !db || !currentUser) return;
      try {
        const ref = doc(db, 'artifacts', appId, 'users', currentUser.uid, 'notes', 'suwon_playlist_doc');
        await setDoc(ref, {
          isPlaylistDoc: true,
          tracks: (playlistArray || []).map(t => ({
            id: t.id || ('trk-' + Math.random().toString(36).slice(2, 9)),
            name: t.name || 'Untitled Track'
          })),
          updatedMs: Date.now()
        });
      } catch (err) {
        console.error('Cloud save playlist error:', err);
      }
    };

    initCloudSync();
  </script>

  <script>
    /* ---------------------------------------------------------------------
       0. STORAGE KEYS
    --------------------------------------------------------------------- */
    const STORAGE_KEYS = {
      PIN: 'suwon_pin_code',
      API_KEY: 'suwon_gemini_api_key',
      NOTES: 'suwon_notes',
      TODOS: 'suwon_todos',
      CHAT: 'suwon_chat_history',
      SOUND: 'suwon_sound_enabled',
      FONT: 'suwon_obfuscated_font'
    };

    /* ---------------------------------------------------------------------
       1. CORE STATE, AUDIO & TOAST UTILITIES
    --------------------------------------------------------------------- */
    let currentPinInput = '';
    let soundEnabled = localStorage.getItem(STORAGE_KEYS.SOUND) !== 'false';
    let obfuscatedFontEnabled = true;
    let notes = [];
    let todos = [];
    let activeNoteId = null;
    let currentFilter = 'PROJECT';
    let isTodoView = false;
    let isNoteEditorOpen = false;
    let chatMessages = [];
    let toastTimer = null;

    function playKeyBeep() {
      if (!soundEnabled) return;
      try {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (!AudioCtx) return;
        const ctx = new AudioCtx();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(640, ctx.currentTime);
        gain.gain.setValueAtTime(0.03, ctx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.0001, ctx.currentTime + 0.06);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start();
        osc.stop(ctx.currentTime + 0.06);
      } catch (e) {}
    }

    function showToast(msg) {
      const el = document.getElementById('hud-toast');
      if (!el) return;
      el.textContent = msg;
      el.classList.remove('opacity-0');
      el.classList.add('opacity-100');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        el.classList.remove('opacity-100');
        el.classList.add('opacity-0');
      }, 2200);
    }

    function toggleAudio() {
      soundEnabled = !soundEnabled;
      localStorage.setItem(STORAGE_KEYS.SOUND, soundEnabled ? 'true' : 'false');
      const icon = document.getElementById('sound-icon');
      if (icon) icon.className = soundEnabled ? 'fa-solid fa-volume-high text-skycore text-[10px]' : 'fa-solid fa-volume-xmark text-skylight/50 text-[10px]';
      showToast(soundEnabled ? 'SFX ON' : 'SFX OFF');
    }

    function toggleObfuscatedFont() {
      // De-obfuscation animation is now always active by default
      obfuscatedFontEnabled = true;
      triggerPaneDeobfuscate(currentPane);
    }

    function applyGlobalFontMode() {
      // Keep original fonts intact; de-obfuscation runs as default animation
      document.body.classList.remove('obfuscated-mode');
    }

    function triggerPaneDeobfuscate(pane) {
      const paneEl = document.getElementById(`pane-${pane}`);
      if (!paneEl) return;
      const targets = paneEl.querySelectorAll('h1, h2, h3, span, p, button > div');
      const seen = new Set();
      targets.forEach((el) => {
        if (seen.has(el)) return;
        if (el.children.length > 0) return;
        const txt = (el.getAttribute('data-orig') || el.textContent || '').trim();
        if (!txt || txt.length > 36) return;
        if (el.id === 'hud-clock-time' || el.id === 'hud-clock-date' || el.id === 'music-time-cur' || el.id === 'music-time-dur') return;
        if (!el.getAttribute('data-orig')) el.setAttribute('data-orig', txt);
        seen.add(el);
        deobfuscateElement(el);
      });
    }

    function deobfuscateElement(el) {
      const orig = el.getAttribute('data-orig') || el.textContent;
      const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789@#$%&*';
      let iter = 0;
      if (el._deobTimer) clearInterval(el._deobTimer);
      el._deobTimer = setInterval(() => {
        el.textContent = orig.split('').map((c, idx) => {
          if (c === ' ' || c === '.' || c === '/' || c === ':') return c;
          if (idx < iter) return orig[idx];
          return chars[Math.floor(Math.random() * chars.length)];
        }).join('');
        iter += Math.max(0.28, orig.length / 28);
        if (iter >= orig.length) {
          el.textContent = orig;
          clearInterval(el._deobTimer);
          el._deobTimer = null;
        }
      }, 38);
    }

    function triggerDeobfuscate(elId) {
      const el = document.getElementById(elId);
      if (!el) return;
      if (!el.getAttribute('data-orig')) el.setAttribute('data-orig', el.textContent);
      deobfuscateElement(el);
    }

    let currentPane = 'center';

    function updatePinDots() {
      const dots = document.querySelectorAll('.pin-dot');
      dots.forEach((dot, idx) => {
        if (idx < currentPinInput.length) {
          dot.classList.add('bg-skycore', 'border-white', 'shadow-[0_0_12px_rgba(56,189,248,0.85)]');
          dot.classList.remove('border-skycore/60');
        } else {
          dot.classList.remove('bg-skycore', 'border-white', 'shadow-[0_0_12px_rgba(56,189,248,0.85)]');
          dot.classList.add('border-skycore/60');
        }
      });
    }

    function pressPinDigit(digit) {
      if (currentPinInput.length >= 4) return;
      playKeyBeep();
      currentPinInput += digit;
      updatePinDots();
      if (currentPinInput.length === 4) {
        const savedPin = localStorage.getItem(STORAGE_KEYS.PIN) || '0000';
        if (currentPinInput === savedPin) {
          const lock = document.getElementById('lock-screen');
          const flash = document.getElementById('unlock-flash');
          const controls = document.getElementById('global-controls');
          if (flash) {
            flash.classList.remove('opacity-0');
            flash.classList.add('opacity-100');
            setTimeout(() => {
              flash.classList.remove('opacity-100');
              flash.classList.add('opacity-0');
            }, 350);
          }
          if (lock) lock.classList.add('opacity-0', 'pointer-events-none');
          if (controls) controls.classList.remove('opacity-0', 'pointer-events-none');
          currentPinInput = '';
          updatePinDots();
          updateClock();
          setInterval(updateClock, 1000);
          if (obfuscatedFontEnabled) {
            triggerPaneDeobfuscate('center');
          }
          showToast('ACCESS GRANTED');
        } else {
          const box = document.getElementById('pin-display-box');
          if (box) {
            box.classList.add('animate-shake');
            setTimeout(() => box.classList.remove('animate-shake'), 400);
          }
          currentPinInput = '';
          updatePinDots();
          showToast('ACCESS DENIED');
        }
      }
    }

    function clearPin() { currentPinInput = ''; updatePinDots(); playKeyBeep(); }
    function backspacePin() { currentPinInput = currentPinInput.slice(0, -1); updatePinDots(); playKeyBeep(); }

    function lockSystem() {
      const lock = document.getElementById('lock-screen');
      const controls = document.getElementById('global-controls');
      if (lock) lock.classList.remove('opacity-0', 'pointer-events-none');
      if (controls) controls.classList.add('opacity-0', 'pointer-events-none');
      currentPinInput = '';
      updatePinDots();
    }

    function navigateTo(pane) {
      playKeyBeep();
      currentPane = pane;
      const track = document.getElementById('workspace-track');
      const controls = document.getElementById('global-controls');
      if (!track) return;
      if (pane === 'left') track.style.transform = 'translateX(0vw)';
      else if (pane === 'right') track.style.transform = 'translateX(-200vw)';
      else track.style.transform = 'translateX(-100vw)';

      if (controls) {
        if (pane === 'center') {
          controls.classList.remove('opacity-0', 'pointer-events-none');
        } else {
          controls.classList.add('opacity-0', 'pointer-events-none');
        }
      }

      // Hide side wing buttons on inactive panes so they don't bleed in during slide transitions
      ['left', 'center', 'right'].forEach((p) => {
        const paneEl = document.getElementById(`pane-${p}`);
        if (!paneEl) return;
        const wings = paneEl.querySelectorAll('.side-wing-left, .side-wing-right');
        wings.forEach((btn) => {
          if (p === pane) {
            btn.classList.remove('opacity-0', 'pointer-events-none');
          } else {
            btn.classList.add('opacity-0', 'pointer-events-none');
          }
        });
      });

      triggerPaneDeobfuscate(pane);
    }

    function updateClock() {
      const now = new Date();
      const timeEl = document.getElementById('hud-clock-time');
      const dateEl = document.getElementById('hud-clock-date');
      const days = ['SUN', 'MON', 'TUE', 'WED', 'THU', 'FRI', 'SAT'];
      if (timeEl) {
        timeEl.textContent = now.toTimeString().slice(0, 8);
      }
      if (dateEl) {
        const y = now.getFullYear();
        const m = String(now.getMonth() + 1).padStart(2, '0');
        const d = String(now.getDate()).padStart(2, '0');
        dateEl.textContent = `${y}.${m}.${d} // ${days[now.getDay()]}`;
      }
    }

    /* ---------------------------------------------------------------------
       3. NOTES, STORAGE GAUGE & TO-DO LIST
    --------------------------------------------------------------------- */
    function loadNotes() {
      try {
        notes = JSON.parse(localStorage.getItem(STORAGE_KEYS.NOTES) || '[]');
        todos = JSON.parse(localStorage.getItem(STORAGE_KEYS.TODOS) || '[]');
      } catch (e) {
        notes = [];
        todos = [];
      }
      if (!Array.isArray(notes) || notes.length === 0) {
        notes = [{
          id: 'note-' + Date.now(),
          tag: 'PROJECT',
          title: 'S.U.W.O.N 초기 노트',
          content: '여기에 프로젝트 내용과 아이디어를 기록하세요.',
          updatedAt: new Date().toLocaleString(),
          updatedMs: Date.now(),
          attachments: []
        }];
      }
      activeNoteId = notes[0].id;
      selectCategoryTab('PROJECT');
      renderTodos();
      updateStorageGauge();
    }

    window.onCloudNotesReceived = function (cloudDocs) {
      const todoDoc = cloudDocs.find(d => d.id === 'suwon_todo_list' || d.isTodoDoc);
      if (todoDoc && Array.isArray(todoDoc.todos)) {
        todos = todoDoc.todos;
        localStorage.setItem(STORAGE_KEYS.TODOS, JSON.stringify(todos));
        renderTodos();
      }
      const playlistDoc = cloudDocs.find(d => d.id === 'suwon_playlist_doc' || d.isPlaylistDoc);
      if (playlistDoc && Array.isArray(playlistDoc.tracks)) {
        syncPlaylistFromCloud(playlistDoc.tracks);
      }
      const regularNotes = cloudDocs.filter(d => d.id !== 'suwon_todo_list' && !d.isTodoDoc && d.id !== 'suwon_playlist_doc' && !d.isPlaylistDoc);
      if (regularNotes.length > 0) {
        notes = regularNotes;
        localStorage.setItem(STORAGE_KEYS.NOTES, JSON.stringify(notes));
        renderNotesList();
        renderActiveNote();
        updateStorageGauge();
      }
    };

    function updateStorageGauge() {
      const maxBytes = 5 * 1024 * 1024;
      const usedBytes = new Blob([JSON.stringify(notes), JSON.stringify(todos)]).size;
      const pct = Math.min(100, (usedBytes / maxBytes) * 100);
      const textEl = document.getElementById('storage-text');
      const barEl = document.getElementById('storage-bar');
      const remEl = document.getElementById('storage-remaining');
      if (textEl) textEl.textContent = `${(usedBytes / 1024).toFixed(1)} KB / 5.0 MB (${pct.toFixed(1)}%)`;
      if (barEl) barEl.style.width = `${pct}%`;
      if (remEl) remEl.textContent = `남은 공간: ${((maxBytes - usedBytes) / (1024 * 1024)).toFixed(2)} MB`;
    }

    function setNoteFilter(f) {
      selectCategoryTab(f);
    }

    function selectCategoryTab(cat) {
      currentFilter = cat;
      playKeyBeep();
      document.querySelectorAll('.cat-tab-btn').forEach(btn => {
        if (btn.dataset.cat === cat) {
          btn.className = 'cat-tab-btn py-2 px-1 rounded-xl border text-center transition bg-skycore text-void border-skycore font-bold shadow-[0_0_12px_rgba(56,189,248,0.35)]';
        } else {
          btn.className = 'cat-tab-btn py-2 px-1 rounded-xl border text-center transition bg-white/5 border-skycore/25 text-skylight hover:bg-white/10';
        }
      });

      const listView = document.getElementById('category-list-view');
      const editorView = document.getElementById('note-editor-view');
      const todoView = document.getElementById('todo-panel-view');

      if (cat === 'TO-DO') {
        isTodoView = true;
        isNoteEditorOpen = false;
        listView?.classList.add('hidden');
        editorView?.classList.add('hidden');
        editorView?.classList.remove('flex');
        todoView?.classList.remove('hidden');
        todoView?.classList.add('flex');
        renderTodos();
      } else {
        isTodoView = false;
        isNoteEditorOpen = false;
        todoView?.classList.add('hidden');
        todoView?.classList.remove('flex');
        editorView?.classList.add('hidden');
        editorView?.classList.remove('flex');
        listView?.classList.remove('hidden');
        listView?.classList.add('flex');
        renderNotesList();
      }
    }

    function backToCategoryList() {
      selectCategoryTab(currentFilter === 'TO-DO' ? 'PROJECT' : currentFilter);
    }

    function renderNotesList() {
      const container = document.getElementById('notes-list-container');
      const badge = document.getElementById('cat-list-badge');
      const countEl = document.getElementById('cat-list-count');
      if (badge) badge.textContent = currentFilter;
      if (!container) return;

      const query = (document.getElementById('note-search')?.value || '').toLowerCase();
      const filtered = notes
        .filter(n => n.tag === currentFilter)
        .filter(n => !query || (n.title || '').toLowerCase().includes(query) || (n.content || '').toLowerCase().includes(query));

      if (countEl) countEl.textContent = `${filtered.length}개의 노트`;

      if (filtered.length === 0) {
        container.innerHTML = `<div class="text-center text-xs font-mono text-skylight/45 py-10">이 항목에 저장된 노트가 없습니다.<br/>우측 상단 <strong>+ 새 노트</strong> 버튼으로 추가해 보세요.</div>`;
        return;
      }

      container.innerHTML = filtered.map(n => `
        <button type="button" onclick="selectNote('${n.id}')"
          class="w-full p-3 rounded-xl border border-skycore/25 bg-void/45 hover:bg-skycore/15 hover:border-skycore text-left transition flex flex-col gap-1">
          <div class="flex items-center justify-between gap-2">
            <span class="text-sm font-bold text-white truncate">${n.title || '제목 없음'}</span>
            <span class="text-[9px] font-mono text-skylight/50 shrink-0">${(n.updatedAt || '').split(' ')[0] || ''}</span>
          </div>
          <p class="text-[11px] text-skylight/65 truncate">${n.content || '내용 없음'}</p>
        </button>
      `).join('');
    }

    function openTodoView() {
      selectCategoryTab('TO-DO');
    }

    function selectNote(id) {
      isTodoView = false;
      isNoteEditorOpen = true;
      activeNoteId = id;
      document.getElementById('category-list-view')?.classList.add('hidden');
      document.getElementById('category-list-view')?.classList.remove('flex');
      document.getElementById('todo-panel-view')?.classList.add('hidden');
      document.getElementById('todo-panel-view')?.classList.remove('flex');
      document.getElementById('note-editor-view')?.classList.remove('hidden');
      document.getElementById('note-editor-view')?.classList.add('flex');
      renderActiveNote();
    }

    function renderActiveNote() {
      const note = notes.find(n => n.id === activeNoteId);
      if (!note) return;
      const tagEl = document.getElementById('editor-tag');
      const titleEl = document.getElementById('editor-title');
      const contentEl = document.getElementById('editor-content');
      const dateEl = document.getElementById('editor-meta-date');
      if (tagEl) tagEl.value = note.tag || 'PROJECT';
      if (titleEl) titleEl.value = note.title || '';
      if (contentEl) contentEl.value = note.content || '';
      if (dateEl) dateEl.textContent = `LAST UPDATED: ${note.updatedAt || '--'}`;
    }

    function createNewNote() {
      const targetTag = (currentFilter === 'TO-DO' || !currentFilter) ? 'PROJECT' : currentFilter;
      const newNote = {
        id: 'note-' + Date.now(),
        tag: targetTag,
        title: '새 프로젝트',
        content: '',
        updatedAt: new Date().toLocaleString(),
        updatedMs: Date.now(),
        attachments: []
      };
      notes.unshift(newNote);
      localStorage.setItem(STORAGE_KEYS.NOTES, JSON.stringify(notes));
      if (window.cloudSaveNote) window.cloudSaveNote(newNote);
      currentFilter = targetTag;
      document.querySelectorAll('.cat-tab-btn').forEach(btn => {
        if (btn.dataset.cat === targetTag) {
          btn.className = 'cat-tab-btn py-2 px-1 rounded-xl border text-center transition bg-skycore text-void border-skycore font-bold shadow-[0_0_12px_rgba(56,189,248,0.35)]';
        } else {
          btn.className = 'cat-tab-btn py-2 px-1 rounded-xl border text-center transition bg-white/5 border-skycore/25 text-skylight hover:bg-white/10';
        }
      });
      selectNote(newNote.id);
      updateStorageGauge();
    }

    function saveCurrentNote() {
      const note = notes.find(n => n.id === activeNoteId);
      if (!note) return;
      note.tag = document.getElementById('editor-tag')?.value || 'PROJECT';
      note.title = document.getElementById('editor-title')?.value || '';
      note.content = document.getElementById('editor-content')?.value || '';
      note.updatedAt = new Date().toLocaleString();
      note.updatedMs = Date.now();
      localStorage.setItem(STORAGE_KEYS.NOTES, JSON.stringify(notes));
      if (window.cloudSaveNote) window.cloudSaveNote(note);
      renderNotesList();
      updateStorageGauge();
    }

    function deleteCurrentNote() {
      if (notes.length <= 1) { showToast('최소 1개의 노트가 필요합니다.'); return; }
      const targetId = activeNoteId;
      notes = notes.filter(n => n.id !== targetId);
      activeNoteId = notes[0].id;
      localStorage.setItem(STORAGE_KEYS.NOTES, JSON.stringify(notes));
      if (window.cloudDeleteNote) window.cloudDeleteNote(targetId);
      backToCategoryList();
      updateStorageGauge();
      showToast('노트가 삭제되었습니다.');
    }

    function triggerAttachmentPicker() { document.getElementById('file-attachment-input')?.click(); }
    function handleFileAttachments() { showToast('첨부 기능이 준비되었습니다.'); }
    function sendNoteToAI() {
      const note = notes.find(n => n.id === activeNoteId);
      if (!note) return;
      navigateTo('right');
      triggerQuickCommand(`다음 노트를 요약해줘: [${note.title}] ${note.content}`);
    }

    function renderTodos() {
      const container = document.getElementById('checklist-items');
      const counter = document.getElementById('checklist-counter');
      const pctEl = document.getElementById('todo-progress-pct');
      const barEl = document.getElementById('todo-progress-bar');
      const done = todos.filter(t => t.done).length;
      const pct = todos.length ? Math.round((done / todos.length) * 100) : 0;
      if (counter) counter.textContent = `${done} / ${todos.length}`;
      if (pctEl) pctEl.textContent = `${pct}%`;
      if (barEl) barEl.style.width = `${pct}%`;
      if (!container) return;
      container.innerHTML = todos.map((t, idx) => `
        <div class="flex items-center justify-between gap-2 px-3 py-2 rounded-xl bg-void/50 border border-skycore/25">
          <label class="flex items-center gap-2.5 flex-1 min-w-0 cursor-pointer">
            <input type="checkbox" ${t.done ? 'checked' : ''} onchange="toggleTodoItem(${idx})" class="accent-sky-400" />
            <span class="text-xs sm:text-sm truncate ${t.done ? 'line-through text-skylight/40' : 'text-white'}">${t.text}</span>
          </label>
          <button type="button" onclick="deleteTodoItem(${idx})" class="text-skylight/40 hover:text-red-400 text-xs">
            <i class="fa-solid fa-xmark"></i>
          </button>
        </div>
      `).join('');
    }

    function addChecklistItem(e) {
      e.preventDefault();
      const input = document.getElementById('checklist-input');
      const text = (input?.value || '').trim();
      if (!text) return;
      todos.unshift({ text, done: false });
      input.value = '';
      localStorage.setItem(STORAGE_KEYS.TODOS, JSON.stringify(todos));
      if (window.cloudSaveTodos) window.cloudSaveTodos(todos);
      renderTodos();
      renderNotesList();
      updateStorageGauge();
    }

    function toggleTodoItem(idx) {
      if (!todos[idx]) return;
      todos[idx].done = !todos[idx].done;
      localStorage.setItem(STORAGE_KEYS.TODOS, JSON.stringify(todos));
      if (window.cloudSaveTodos) window.cloudSaveTodos(todos);
      renderTodos();
      renderNotesList();
    }

    function deleteTodoItem(idx) {
      todos.splice(idx, 1);
      localStorage.setItem(STORAGE_KEYS.TODOS, JSON.stringify(todos));
      if (window.cloudSaveTodos) window.cloudSaveTodos(todos);
      renderTodos();
      renderNotesList();
      updateStorageGauge();
    }

    function clearCompletedTodos() {
      todos = todos.filter(t => !t.done);
      localStorage.setItem(STORAGE_KEYS.TODOS, JSON.stringify(todos));
      if (window.cloudSaveTodos) window.cloudSaveTodos(todos);
      renderTodos();
      renderNotesList();
      updateStorageGauge();
    }

    /* ---------------------------------------------------------------------
       4. AI CORE CHAT TERMINAL
    --------------------------------------------------------------------- */
    function initChat() {
      try {
        chatMessages = JSON.parse(localStorage.getItem(STORAGE_KEYS.CHAT) || '[]');
      } catch (e) {
        chatMessages = [];
      }
      if (!Array.isArray(chatMessages) || chatMessages.length === 0) {
        chatMessages = [{ role: 'ai', text: 'S.U.W.O.N AI 코어가 온라인 상태입니다. 무엇을 도와드릴까요?' }];
      }
      renderChatMessages();
    }

    function renderChatMessages() {
      const container = document.getElementById('chat-messages');
      if (!container) return;
      container.innerHTML = chatMessages.map(m => {
        const isUser = m.role === 'user';
        return `
          <div class="flex ${isUser ? 'justify-end' : 'justify-start'}">
            <div class="max-w-[85%] px-3.5 py-2.5 rounded-2xl text-xs sm:text-sm whitespace-pre-wrap leading-relaxed ${
              isUser
                ? 'bg-skycore text-void font-medium rounded-br-sm'
                : 'bg-white/10 text-sky-50 border border-skycore/30 rounded-bl-sm'
            }">${m.text}</div>
          </div>
        `;
      }).join('');
      container.scrollTop = container.scrollHeight;
    }

    function handleChatSubmit(e) {
      e.preventDefault();
      const input = document.getElementById('chat-input');
      const text = (input?.value || '').trim();
      if (!text) return;
      input.value = '';
      triggerQuickCommand(text);
    }

    async function triggerQuickCommand(text) {
      chatMessages.push({ role: 'user', text });
      localStorage.setItem(STORAGE_KEYS.CHAT, JSON.stringify(chatMessages));
      renderChatMessages();

      const apiKey = (localStorage.getItem(STORAGE_KEYS.API_KEY) || '').trim();
      if (!apiKey) {
        chatMessages.push({
          role: 'ai',
          text: `명령을 수신했습니다: "${text}" (현재 저장된 노트 ${notes.length}개, 할 일 ${todos.length}개)\n※ 실시간 AI 답변을 받으려면 우측 상단 SYS_CFG에 Gemini API 키를 입력해 주세요.`
        });
        localStorage.setItem(STORAGE_KEYS.CHAT, JSON.stringify(chatMessages));
        renderChatMessages();
        return;
      }

      // Show temporary loading message
      const loadingIdx = chatMessages.push({ role: 'ai', text: '응답 생성 중...' }) - 1;
      renderChatMessages();

      try {
        const systemPrompt = `당신은 개인용 가상 비서 시스템 S.U.W.O.N의 AI 코어입니다. 현재 사용자의 노트 수: ${notes.length}개, 할 일 수: ${todos.length}개. 간결하고 친절하게 한국어로 답변하세요.`;
        const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${encodeURIComponent(apiKey)}`;
        const payload = {
          contents: [{ parts: [{ text }] }],
          systemInstruction: { parts: [{ text: systemPrompt }] }
        };

        const response = await fetch(apiUrl, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(payload)
        });

        const result = await response.json();
        const reply = result?.candidates?.[0]?.content?.parts?.[0]?.text;
        if (reply) {
          chatMessages[loadingIdx] = { role: 'ai', text: reply };
        } else {
          chatMessages[loadingIdx] = { role: 'ai', text: '응답을 받지 못했습니다. API 키와 네트워크 상태를 확인해 주세요.' };
        }
      } catch (err) {
        chatMessages[loadingIdx] = { role: 'ai', text: 'API 호출 중 오류가 발생했습니다. API 키를 다시 확인해 주세요.' };
      }

      localStorage.setItem(STORAGE_KEYS.CHAT, JSON.stringify(chatMessages));
      renderChatMessages();
    }

    function clearChatHistory() {
      chatMessages = [{ role: 'ai', text: '대화 로그가 초기화되었습니다.' }];
      localStorage.setItem(STORAGE_KEYS.CHAT, JSON.stringify(chatMessages));
      renderChatMessages();
    }

    function openSettingsModal() {
      document.getElementById('settings-modal')?.classList.remove('hidden');
      document.getElementById('settings-modal')?.classList.add('flex');
    }
    function closeSettingsModal() {
      document.getElementById('settings-modal')?.classList.add('hidden');
      document.getElementById('settings-modal')?.classList.remove('flex');
    }
    function saveSettings() {
      const pin = (document.getElementById('setting-pin-input')?.value || '').trim();
      const apiKey = (document.getElementById('setting-apikey-input')?.value || '').trim();
      if (pin && /^\d{4}$/.test(pin)) localStorage.setItem(STORAGE_KEYS.PIN, pin);
      if (apiKey) localStorage.setItem(STORAGE_KEYS.API_KEY, apiKey);
      const aiBadge = document.getElementById('ai-mode-badge');
      if (aiBadge) {
        aiBadge.textContent = localStorage.getItem(STORAGE_KEYS.API_KEY) ? 'GEMINI_LIVE' : 'LOCAL_CORE';
      }
      closeSettingsModal();
      showToast('설정이 저장되었습니다.');
    }
    function closeImageModal() {
      document.getElementById('image-modal')?.classList.add('hidden');
      document.getElementById('image-modal')?.classList.remove('flex');
    }

    /* ---------------------------------------------------------------------
       8.5. LOCAL AUDIO MINI PLAYER (PREV / PLAY / NEXT / SHUFFLE)
    --------------------------------------------------------------------- */
    let localPlaylist = [];
    let currentTrackIdx = -1;
    let isShuffleOn = false;
    let isPlaylistOpen = false;

    function togglePlaylistDrawer() {
      playKeyBeep();
      isPlaylistOpen = !isPlaylistOpen;
      const drawer = document.getElementById('music-playlist-drawer');
      const btn = document.getElementById('music-playlist-toggle');
      if (drawer) {
        if (isPlaylistOpen) {
          drawer.classList.remove('hidden');
          drawer.classList.add('flex');
          renderPlaylistDrawer();
        } else {
          drawer.classList.add('hidden');
          drawer.classList.remove('flex');
        }
      }
      if (btn) {
        if (isPlaylistOpen) {
          btn.classList.remove('bg-white/5', 'border-skycore/25', 'text-skylight/80');
          btn.classList.add('bg-skycore/30', 'border-skycore', 'text-skycore');
        } else {
          btn.classList.add('bg-white/5', 'border-skycore/25', 'text-skylight/80');
          btn.classList.remove('bg-skycore/30', 'border-skycore', 'text-skycore');
        }
      }
    }

    function renderPlaylistDrawer() {
      const container = document.getElementById('music-playlist-items');
      const countLabel = document.getElementById('playlist-count-label');
      if (countLabel) countLabel.textContent = `${localPlaylist.length} TRACKS`;
      if (!container) return;

      if (localPlaylist.length === 0) {
        container.innerHTML = `<div class="text-center text-[10px] font-mono text-skylight/40 py-3">추가된 노래가 없습니다.</div>`;
        return;
      }

      container.innerHTML = localPlaylist.map((track, idx) => {
        const isCurrent = idx === currentTrackIdx;
        const hasAudio = !!track.url;
        return `
          <div class="flex items-center justify-between gap-1.5 px-2 py-1.5 rounded-lg border text-[11px] transition ${isCurrent ? 'bg-skycore/20 border-skycore text-white' : 'bg-void/50 border-white/10 text-skylight/80 hover:bg-white/5'}">
            <button type="button" onclick="event.stopPropagation(); loadLocalTrack(${idx}, true);" class="flex items-center gap-2 flex-1 min-w-0 text-left">
              <span class="font-mono text-[9px] text-skycore w-4 shrink-0">${idx + 1}</span>
              <span class="truncate font-medium">${track.name}</span>
              ${!hasAudio ? `<span class="text-[8px] font-mono px-1.5 py-0.5 rounded bg-amber-500/20 text-amber-300 border border-amber-400/30 shrink-0">CLOUD</span>` : ''}
            </button>
            <div class="flex items-center gap-1 shrink-0">
              <button type="button" onclick="event.stopPropagation(); moveTrackOrder(${idx}, -1);" title="위로 이동"
                ${idx === 0 ? 'disabled' : ''}
                class="w-5 h-5 rounded bg-white/5 hover:bg-skycore/30 disabled:opacity-25 flex items-center justify-center text-[9px]">
                <i class="fa-solid fa-chevron-up"></i>
              </button>
              <button type="button" onclick="event.stopPropagation(); moveTrackOrder(${idx}, 1);" title="아래로 이동"
                ${idx === localPlaylist.length - 1 ? 'disabled' : ''}
                class="w-5 h-5 rounded bg-white/5 hover:bg-skycore/30 disabled:opacity-25 flex items-center justify-center text-[9px]">
                <i class="fa-solid fa-chevron-down"></i>
              </button>
              <button type="button" onclick="event.stopPropagation(); removeTrackFromPlaylist(${idx});" title="삭제"
                class="w-5 h-5 rounded bg-white/5 hover:bg-red-500/30 hover:text-red-300 flex items-center justify-center text-[9px]">
                <i class="fa-solid fa-xmark"></i>
              </button>
            </div>
          </div>
        `;
      }).join('');
    }

    function syncPlaylistFromCloud(cloudTracks) {
      const existingByName = new Map();
      localPlaylist.forEach(t => {
        if (t.name) existingByName.set(t.name, t);
      });
      localPlaylist = cloudTracks.map(ct => {
        const existing = existingByName.get(ct.name);
        return {
          id: ct.id || ('trk-' + Math.random().toString(36).slice(2, 9)),
          name: ct.name,
          url: existing ? existing.url : null
        };
      });
      if (currentTrackIdx >= localPlaylist.length) currentTrackIdx = localPlaylist.length - 1;
      updateMusicUI();
      renderPlaylistDrawer();
    }

    function savePlaylistToCloud() {
      if (typeof window.cloudSavePlaylist === 'function') {
        window.cloudSavePlaylist(localPlaylist);
      }
    }

    function moveTrackOrder(index, direction) {
      const target = index + direction;
      if (target < 0 || target >= localPlaylist.length) return;
      playKeyBeep();
      const temp = localPlaylist[index];
      localPlaylist[index] = localPlaylist[target];
      localPlaylist[target] = temp;

      if (currentTrackIdx === index) currentTrackIdx = target;
      else if (currentTrackIdx === target) currentTrackIdx = index;

      updateMusicUI();
      renderPlaylistDrawer();
      savePlaylistToCloud();
    }

    function removeTrackFromPlaylist(index) {
      playKeyBeep();
      const audioEl = document.getElementById('local-audio-el');
      const [removed] = localPlaylist.splice(index, 1);
      if (removed && removed.url) URL.revokeObjectURL(removed.url);

      if (localPlaylist.length === 0) {
        currentTrackIdx = -1;
        if (audioEl) {
          audioEl.pause();
          audioEl.removeAttribute('src');
        }
      } else if (index === currentTrackIdx) {
        const nextIdx = index >= localPlaylist.length ? 0 : index;
        loadLocalTrack(nextIdx, !audioEl?.paused);
      } else if (index < currentTrackIdx) {
        currentTrackIdx -= 1;
      }

      updateMusicUI();
      renderPlaylistDrawer();
      savePlaylistToCloud();
    }

    function moveTrackOrder(index, direction) {
      const target = index + direction;
      if (target < 0 || target >= localPlaylist.length) return;
      playKeyBeep();
      const temp = localPlaylist[index];
      localPlaylist[index] = localPlaylist[target];
      localPlaylist[target] = temp;

      if (currentTrackIdx === index) currentTrackIdx = target;
      else if (currentTrackIdx === target) currentTrackIdx = index;

      updateMusicUI();
      renderPlaylistDrawer();
    }

    function removeTrackFromPlaylist(index) {
      playKeyBeep();
      const audioEl = document.getElementById('local-audio-el');
      const [removed] = localPlaylist.splice(index, 1);
      if (removed && removed.url) URL.revokeObjectURL(removed.url);

      if (localPlaylist.length === 0) {
        currentTrackIdx = -1;
        if (audioEl) {
          audioEl.pause();
          audioEl.removeAttribute('src');
        }
      } else if (index === currentTrackIdx) {
        const nextIdx = index >= localPlaylist.length ? 0 : index;
        loadLocalTrack(nextIdx, !audioEl?.paused);
      } else if (index < currentTrackIdx) {
        currentTrackIdx -= 1;
      }

      updateMusicUI();
      renderPlaylistDrawer();
    }

    function formatAudioTime(sec) {
      if (!isFinite(sec) || sec < 0) return '0:00';
      const m = Math.floor(sec / 60);
      const s = Math.floor(sec % 60);
      return `${m}:${String(s).padStart(2, '0')}`;
    }

    function updateMusicUI() {
      const titleEl = document.getElementById('music-track-title');
      const statusEl = document.getElementById('music-track-status');
      const playIcon = document.getElementById('music-play-icon');
      const audioEl = document.getElementById('local-audio-el');

      if (localPlaylist.length === 0 || currentTrackIdx < 0) {
        if (titleEl) titleEl.textContent = 'LOCAL AUDIO DECK';
        if (statusEl) statusEl.textContent = '음악 파일을 추가해 주세요 (0 / 0)';
        if (playIcon) playIcon.className = 'fa-solid fa-play ml-0.5';
        return;
      }

      const track = localPlaylist[currentTrackIdx];
      if (titleEl) titleEl.textContent = track.name;
      if (statusEl) statusEl.textContent = `${isShuffleOn ? 'SHUFFLE ON · ' : ''}${currentTrackIdx + 1} / ${localPlaylist.length}`;
      if (playIcon && audioEl) {
        playIcon.className = audioEl.paused ? 'fa-solid fa-play ml-0.5' : 'fa-solid fa-pause';
      }
      if (isPlaylistOpen) renderPlaylistDrawer();
    }

    function handleLocalAudioFiles(event) {
      const files = Array.from(event.target.files || []);
      if (!files.length) return;

      const wasEmpty = localPlaylist.length === 0;
      files.forEach(file => {
        const cleanName = file.name.replace(/\.[^/.]+$/, '');
        const existing = localPlaylist.find(t => t.name === cleanName && !t.url);
        const blobUrl = URL.createObjectURL(file);
        if (existing) {
          existing.url = blobUrl;
        } else {
          localPlaylist.push({
            id: 'trk-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6),
            name: cleanName,
            url: blobUrl
          });
        }
      });

      event.target.value = '';
      playKeyBeep();
      if (wasEmpty) {
        loadLocalTrack(0, true);
      } else {
        updateMusicUI();
      }
      savePlaylistToCloud();
      showToast(`${files.length}곡이 재생목록에 추가/연결되었습니다.`);
    }

    function loadLocalTrack(index, autoPlay = true) {
      const audioEl = document.getElementById('local-audio-el');
      if (!audioEl || localPlaylist.length === 0) return;

      currentTrackIdx = (index + localPlaylist.length) % localPlaylist.length;
      const track = localPlaylist[currentTrackIdx];
      if (!track.url) {
        updateMusicUI();
        showToast(`"${track.name}" 음원 파일을 '파일 추가'로 연결해 주세요.`);
        return;
      }
      audioEl.src = track.url;
      if (autoPlay) {
        audioEl.play().catch(() => {});
      }
      updateMusicUI();
    }

    function toggleLocalPlay() {
      const audioEl = document.getElementById('local-audio-el');
      if (!audioEl) return;
      if (localPlaylist.length === 0) {
        document.getElementById('local-audio-input').click();
        return;
      }
      playKeyBeep();
      if (audioEl.paused) {
        if (!audioEl.src) loadLocalTrack(0, true);
        else audioEl.play().catch(() => {});
      } else {
        audioEl.pause();
      }
      updateMusicUI();
    }

    function playNextTrack() {
      if (localPlaylist.length === 0) return;
      playKeyBeep();
      if (isShuffleOn && localPlaylist.length > 1) {
        let next = currentTrackIdx;
        while (next === currentTrackIdx) {
          next = Math.floor(Math.random() * localPlaylist.length);
        }
        loadLocalTrack(next, true);
      } else {
        loadLocalTrack(currentTrackIdx + 1, true);
      }
    }

    function playPrevTrack() {
      if (localPlaylist.length === 0) return;
      playKeyBeep();
      const audioEl = document.getElementById('local-audio-el');
      if (audioEl && audioEl.currentTime > 3) {
        audioEl.currentTime = 0;
        return;
      }
      loadLocalTrack(currentTrackIdx - 1, true);
    }

    function toggleShuffleMode() {
      playKeyBeep();
      isShuffleOn = !isShuffleOn;
      const btn = document.getElementById('music-shuffle-btn');
      if (btn) {
        if (isShuffleOn) {
          btn.classList.remove('bg-white/5', 'border-skycore/25', 'text-skylight/60');
          btn.classList.add('bg-skycore/30', 'border-skycore', 'text-skycore', 'shadow-[0_0_12px_rgba(56,189,248,0.4)]');
        } else {
          btn.classList.add('bg-white/5', 'border-skycore/25', 'text-skylight/60');
          btn.classList.remove('bg-skycore/30', 'border-skycore', 'text-skycore', 'shadow-[0_0_12px_rgba(56,189,248,0.4)]');
        }
      }
      updateMusicUI();
      showToast(isShuffleOn ? 'SHUFFLE ON' : 'SHUFFLE OFF');
    }

    function seekLocalAudio(pct) {
      const audioEl = document.getElementById('local-audio-el');
      if (!audioEl || !isFinite(audioEl.duration)) return;
      audioEl.currentTime = (pct / 100) * audioEl.duration;
    }

    function bindLocalAudioEvents() {
      const audioEl = document.getElementById('local-audio-el');
      const seekBar = document.getElementById('music-seek-bar');
      const curEl = document.getElementById('music-time-cur');
      const durEl = document.getElementById('music-time-dur');
      if (!audioEl) return;

      audioEl.addEventListener('timeupdate', () => {
        if (curEl) curEl.textContent = formatAudioTime(audioEl.currentTime);
        if (durEl) durEl.textContent = formatAudioTime(audioEl.duration);
        if (seekBar && isFinite(audioEl.duration) && audioEl.duration > 0) {
          seekBar.value = (audioEl.currentTime / audioEl.duration) * 100;
        }
      });
      audioEl.addEventListener('play', updateMusicUI);
      audioEl.addEventListener('pause', updateMusicUI);
      audioEl.addEventListener('ended', playNextTrack);
    }

    /* ---------------------------------------------------------------------
       9. AMBIENT PARTICLES & INIT
    --------------------------------------------------------------------- */
    function initParticles() {
      const canvas = document.getElementById('particle-canvas');
      const ctx = canvas.getContext('2d');
      let width = canvas.width = window.innerWidth;
      let height = canvas.height = window.innerHeight;
      window.addEventListener('resize', () => {
        width = canvas.width = window.innerWidth;
        height = canvas.height = window.innerHeight;
      });
      const particles = Array.from({ length: 34 }, () => ({
        x: Math.random() * width,
        y: Math.random() * height,
        r: Math.random() * 1.8 + 0.5,
        vx: (Math.random() - 0.5) * 0.25,
        vy: (Math.random() - 0.5) * 0.25,
        alpha: Math.random() * 0.45 + 0.15
      }));
      function draw() {
        ctx.clearRect(0, 0, width, height);
        particles.forEach(p => {
          p.x += p.vx; p.y += p.vy;
          if (p.x < 0) p.x = width; if (p.x > width) p.x = 0;
          if (p.y < 0) p.y = height; if (p.y > height) p.y = 0;
          ctx.beginPath();
          ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
          ctx.fillStyle = `rgba(56, 189, 248, ${p.alpha})`;
          ctx.fill();
        });
        requestAnimationFrame(draw);
      }
      draw();
    }

    window.onload = function () {
      const aiBadge = document.getElementById('ai-mode-badge');
      if (aiBadge && localStorage.getItem(STORAGE_KEYS.API_KEY)) {
        aiBadge.textContent = 'GEMINI_LIVE';
      }
      applyGlobalFontMode();
      navigateTo('center');
      loadNotes();
      initChat();
      initParticles();
      bindLocalAudioEvents();
    };
  </script>
</body>
</html>

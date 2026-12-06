<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Shop Cat Food & Mini Game - The Battle Cats</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=M+PLUS+Rounded+1c:wght@700;800;900&display=swap" rel="stylesheet">
  <style>
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
      -webkit-touch-callout: none;
    }

    input, textarea {
      user-select: text;
      -webkit-user-select: text;
    }

    body {
      font-family: 'M PLUS Rounded 1c', sans-serif;
      background-color: #1e1b18;
      background-image: 
        radial-gradient(#3b332b 2px, transparent 2px),
        radial-gradient(#2c2620 2px, #1e1b18 2px);
      background-size: 32px 32px;
      background-position: 0 0, 16px 16px;
      min-height: 100vh;
      overflow-x: hidden;
    }

    .bc-box {
      border: 4px solid #000000;
      box-shadow: 0 6px 0 #000000;
    }

    .bc-box-sm {
      border: 3px solid #000000;
      box-shadow: 0 4px 0 #000000;
    }

    .bc-btn {
      border: 4px solid #000000;
      box-shadow: 0 5px 0 #000000;
      transition: transform 0.08s ease, box-shadow 0.08s ease, filter 0.15s ease;
    }

    .bc-btn:hover:not(:disabled) {
      filter: brightness(1.05);
      transform: translateY(-1px);
      box-shadow: 0 6px 0 #000000;
    }

    .bc-btn:active:not(:disabled) {
      transform: translateY(4px);
      box-shadow: 0 1px 0 #000000;
    }

    .bc-btn:disabled {
      opacity: 0.55;
      cursor: not-allowed;
      filter: grayscale(0.4);
    }

    .bc-text-outline {
      text-shadow:
        -2px -2px 0 #000,
         2px -2px 0 #000,
        -2px  2px 0 #000,
         2px  2px 0 #000,
         0px  3px 0 #000;
    }

    .ticket-bg {
      background: repeating-conic-gradient(
        from 0deg at 50% 58%,
        #ffd43b 0deg 15deg,
        #fcc419 15deg 30deg
      );
      position: relative;
    }

    .bio-sunburst {
      background: repeating-conic-gradient(
        from 0deg at 50% 50%,
        #f59f00 0deg 18deg,
        #fab005 18deg 36deg
      );
    }

    .ticket-notch-left, .ticket-notch-right {
      position: absolute;
      top: 44%;
      width: 28px;
      height: 28px;
      background-color: #1e1b18;
      border: 4px solid #000;
      border-radius: 50%;
      z-index: 20;
    }
    .ticket-notch-left { left: -18px; }
    .ticket-notch-right { right: -18px; }

    .scratch-slot {
      position: relative;
      border: 4px solid #000000;
      box-shadow: inset 0 4px 8px rgba(0,0,0,0.25), 0 4px 0 #000000;
      background: radial-gradient(circle at 30% 30%, #ffffff, #fff3bf);
      overflow: hidden;
      touch-action: none;
    }

    .scratch-canvas {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      cursor: crosshair;
      z-index: 10;
      transition: opacity 0.25s ease-out;
    }

    @keyframes winPulse {
      0%, 100% {
        transform: scale(1);
        box-shadow: 0 0 0 0 rgba(255, 59, 48, 0.8), 0 4px 0 #000;
      }
      50% {
        transform: scale(1.06);
        box-shadow: 0 0 20px 6px rgba(255, 215, 0, 0.95), 0 4px 0 #000;
      }
    }

    .slot-winner {
      animation: winPulse 0.85s infinite ease-in-out;
      border-color: #e03131 !important;
      background: radial-gradient(circle, #fff9db 0%, #ffe066 100%) !important;
    }

    @keyframes floatCat {
      0%, 100% { transform: translateY(0px) rotate(-2deg); }
      50% { transform: translateY(-5px) rotate(2deg); }
    }
    .animate-float-cat {
      animation: floatCat 2.8s ease-in-out infinite;
    }

    @keyframes screenFadeIn {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .screen-active {
      animation: screenFadeIn 0.24s ease-out forwards;
    }

    @keyframes stampSlam {
      0% { transform: scale(2.2) rotate(-12deg); opacity: 0; }
      70% { transform: scale(0.95) rotate(-2deg); opacity: 1; }
      100% { transform: scale(1) rotate(0deg); opacity: 1; }
    }
    .stamp-animate {
      animation: stampSlam 0.35s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
    }

    @keyframes toastFade {
      0% { opacity: 0; transform: translate(-50%, 10px); }
      15% { opacity: 1; transform: translate(-50%, 0); }
      85% { opacity: 1; transform: translate(-50%, 0); }
      100% { opacity: 0; transform: translate(-50%, -10px); }
    }
    .toast-popup {
      animation: toastFade 2.2s ease forwards;
    }

    #confettiCanvas {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 60;
    }
  </style>
</head>
<body class="flex flex-col items-center justify-center py-4 px-3 sm:py-6">

  <canvas id="confettiCanvas"></canvas>

  <div id="globalToast" class="hidden fixed bottom-6 left-1/2 -translate-x-1/2 bg-black text-yellow-300 border-2 border-yellow-300 px-4 py-2 rounded-full text-xs font-black z-50 shadow-lg whitespace-nowrap">
    Thông báo
  </div>

  <!-- =========================================================
       MÀN HÌNH 1: TRANG LINK BIO CHÍNH
       ========================================================= -->
  <section id="bioScreen" class="w-full max-w-md screen-active z-10">
    <div class="bc-box bg-amber-50 rounded-3xl overflow-hidden mb-4">
      <div class="bio-sunburst h-24 sm:h-28 border-b-4 border-black relative flex items-start justify-between p-3">
        <span class="bg-black/85 text-yellow-300 text-[10px] font-black px-2.5 py-1 rounded-full border border-yellow-300/60 tracking-wider uppercase">
          🐾 Nyanko Official Bio
        </span>
        <button id="bioSoundBtn" aria-label="Bật/Tắt âm thanh" class="bc-box-sm bg-white text-black w-8 h-8 rounded-xl flex items-center justify-center text-sm font-black active:translate-y-0.5">
          🔊
        </button>
      </div>

      <div class="px-4 pb-5 pt-0 text-center relative">
        <div id="secretBioAvatar" class="w-24 h-24 sm:w-28 sm:h-28 mx-auto -mt-12 sm:-mt-14 rounded-full bg-white bc-box flex items-center justify-center p-2.5 animate-float-cat cursor-pointer relative" title="Chạm 7 lần để mở Cài đặt Admin">
          <svg viewBox="0 0 100 100" class="w-full h-full">
            <path d="M18 42 L22 14 L40 28 Q50 26 60 28 L78 14 L82 42 Q90 58 84 74 Q74 88 50 88 Q26 88 16 74 Q10 58 18 42 Z" fill="#ffffff" stroke="#000000" stroke-width="6" stroke-linejoin="round"/>
            <circle cx="36" cy="54" r="4.8" fill="#000000"/>
            <circle cx="64" cy="54" r="4.8" fill="#000000"/>
            <ellipse cx="27" cy="62" rx="4.5" ry="2.5" fill="#fca5a5"/>
            <ellipse cx="73" cy="62" rx="4.5" ry="2.5" fill="#fca5a5"/>
            <path d="M41 64 Q45.5 71 50 64 Q54.5 71 59 64" fill="none" stroke="#000000" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
          <span class="absolute bottom-0 right-0 w-7 h-7 bg-sky-400 border-3 border-black rounded-full flex items-center justify-center text-xs font-black text-black shadow">
            ✓
          </span>
        </div>

        <h1 id="displayShopName" class="mt-3 text-xl sm:text-2xl font-black text-neutral-900 tracking-tight uppercase leading-tight">
          SHOP CAT FOOD & MINI GAME
        </h1>
        <p id="displayShopBio" class="mt-1 text-xs sm:text-sm font-extrabold text-amber-800 bg-amber-200/80 border-2 border-black/15 inline-block px-3 py-1 rounded-full">
          Uy tín • Nhanh chóng • Hỗ trợ 24/7
        </p>
      </div>
    </div>

    <div class="space-y-3.5 mb-4">
      <button id="openTopupBtn" class="w-full bc-btn bg-gradient-to-b from-amber-300 via-yellow-400 to-amber-500 rounded-2xl p-3.5 sm:p-4 flex items-center justify-between text-left group">
        <div class="flex items-center gap-3">
          <div class="w-12 h-12 sm:w-14 sm:h-14 bg-white border-3 border-black rounded-xl flex items-center justify-center p-1.5 flex-shrink-0 shadow-sm">
            <svg viewBox="0 0 64 64" class="w-full h-full">
              <ellipse cx="32" cy="48" rx="24" ry="9" fill="#d97706" stroke="#000" stroke-width="4"/>
              <rect x="8" y="20" width="48" height="28" fill="#fbbf24" stroke="#000" stroke-width="4"/>
              <ellipse cx="32" cy="20" rx="24" ry="9" fill="#fde047" stroke="#000" stroke-width="4"/>
              <path d="M21 31 L24 25 L28 30 Q32 29 36 30 L40 25 L43 31 Q45 36 42 40 Q32 43 22 40 Q19 36 21 31 Z" fill="#fff" stroke="#000" stroke-width="2.5"/>
              <circle cx="28" cy="34" r="1.6" fill="#000"/>
              <circle cx="36" cy="34" r="1.6" fill="#000"/>
              <path d="M29.5 37 Q31 39 32 37 Q33 39 34.5 37" fill="none" stroke="#000" stroke-width="1.8" stroke-linecap="round"/>
            </svg>
          </div>
          <div>
            <div class="inline-block bg-black text-yellow-300 text-[10px] font-black px-2 py-0.5 rounded uppercase tracking-wider mb-0.5">
              ⚡ Nạp Siêu Tốc • Bảo Hành
            </div>
            <div class="text-base sm:text-lg font-black text-black leading-tight">
              🥫 NẠP CAT FOOD GIÁ RẺ
            </div>
            <div class="text-xs font-extrabold text-neutral-800 mt-0.5">
              Xem bảng giá & Liên hệ Ad ngay
            </div>
          </div>
        </div>
        <div class="w-8 h-8 bg-black text-yellow-300 rounded-full flex items-center justify-center font-black text-sm flex-shrink-0">
          ➜
        </div>
      </button>

      <!-- Đã tắt nút event cào thẻ -->
      <button id="openMiniGameBtn" class="hidden w-full bc-btn bg-gradient-to-b from-red-500 to-red-600 rounded-2xl p-3.5 sm:p-4 flex items-center justify-between text-left relative overflow-visible">
        <span class="absolute -top-2.5 right-3 bg-lime-400 text-black text-[11px] font-black px-2.5 py-0.5 rounded-full border-2 border-black shadow uppercase tracking-wider animate-bounce">
          🔥 HOT • MIỄN PHÍ
        </span>

        <div class="flex items-center gap-3">
          <div class="w-12 h-12 sm:w-14 sm:h-14 bg-yellow-300 border-3 border-black rounded-xl flex items-center justify-center text-2xl sm:text-3xl flex-shrink-0 shadow-sm">
            🎟️
          </div>
          <div>
            <div class="inline-block bg-yellow-300 text-black text-[10px] font-black px-2 py-0.5 rounded border border-black uppercase tracking-wider mb-0.5">
              1 Lượt / Người
            </div>
            <div class="text-base sm:text-lg font-black text-white bc-text-outline leading-tight">
              MINI GAME: CÀO THẺ TRÚNG 666K CAT FOOD
            </div>
            <div id="bioGameStatusHint" class="text-xs font-extrabold text-yellow-200 mt-0.5">
              Chạm để cào 3 ô may mắn ngay!
            </div>
          </div>
        </div>
        <div class="w-8 h-8 bg-yellow-300 border-2 border-black text-black rounded-full flex items-center justify-center font-black text-sm flex-shrink-0">
          ➜
        </div>
      </button>
    </div>

    <div class="bc-box-sm bg-neutral-900 rounded-2xl p-3">
      <div class="text-center text-[11px] font-extrabold text-neutral-400 uppercase tracking-wider mb-2.5">
        Kênh Chính Thức & Hỗ Trợ Khách Hàng
      </div>
      <div class="grid grid-cols-3 gap-2">
        <a id="socialTiktokLink" href="https://www.tiktok.com/@shopthebattlecatreal?_r=1&_t=ZS-9Bzqpn6ozmH" target="_blank" rel="noopener noreferrer" class="bc-btn bg-white text-black font-black text-xs py-2.5 px-2 rounded-xl flex items-center justify-center gap-1.5">
          <span>🎵</span>
          <span>TikTok</span>
        </a>
        <a id="socialFacebookLink" href="https://www.tiktok.com/@shopthebattlecatreal?_r=1&_t=ZS-9Bzqpn6ozmH" target="_blank" rel="noopener noreferrer" class="bc-btn bg-blue-600 text-white font-black text-xs py-2.5 px-2 rounded-xl flex items-center justify-center gap-1.5">
          <span>📘</span>
          <span>Facebook</span>
        </a>
        <a id="socialZaloLink" href="https://zalo.me/0357754073" target="_blank" rel="noopener noreferrer" class="bc-btn bg-sky-500 text-white font-black text-xs py-2.5 px-2 rounded-xl flex items-center justify-center gap-1.5">
          <span>💬</span>
          <span>Zalo Ad</span>
        </a>
      </div>
    </div>
  </section>

  <!-- =========================================================
       MÀN HÌNH 2: MINI GAME CÀO THẺ CAT FOOD (ĐÃ TẮT)
       ========================================================= -->
  <section id="gameScreen" class="hidden w-full max-w-lg z-10">
    <header class="w-full flex items-center justify-between gap-2 mb-3">
      <button id="backToBioBtn" class="bc-btn bg-white text-black font-black text-xs sm:text-sm px-3 py-2 rounded-xl flex items-center gap-1.5 flex-shrink-0">
        <span>⬅</span>
        <span>Quay lại Bio</span>
      </button>

      <div class="bc-box-sm bg-neutral-900 text-white rounded-xl px-2.5 py-1 flex items-center gap-2">
        <div class="w-6 h-6 flex-shrink-0">
          <svg viewBox="0 0 64 64" class="w-full h-full">
            <ellipse cx="32" cy="48" rx="24" ry="9" fill="#d97706" stroke="#000" stroke-width="4"/>
            <rect x="8" y="20" width="48" height="28" fill="#fbbf24" stroke="#000" stroke-width="4"/>
            <ellipse cx="32" cy="20" rx="24" ry="9" fill="#fde047" stroke="#000" stroke-width="4"/>
          </svg>
        </div>
        <div>
          <div class="text-[9px] font-extrabold uppercase text-amber-300 leading-none">Trúng Thưởng</div>
          <div id="totalCatFood" class="text-sm sm:text-base font-black text-white leading-tight">0</div>
        </div>
      </div>

      <button id="soundToggleBtn" aria-label="Bật/Tắt âm thanh" class="bc-btn bg-white text-black font-black w-9 h-9 rounded-xl flex items-center justify-center text-base flex-shrink-0">
        🔊
      </button>
    </header>

    <main class="w-full">
      <div class="ticket-bg bc-box rounded-3xl p-4 sm:p-5 relative overflow-visible">
        <div class="ticket-notch-left hidden sm:block"></div>
        <div class="ticket-notch-right hidden sm:block"></div>

        <div id="secretTitleHeader" class="bg-red-600 bc-box-sm rounded-2xl px-3 py-2.5 mb-3.5 relative flex items-center justify-between cursor-pointer">
          <div class="flex items-center gap-2.5">
            <div class="w-12 h-12 sm:w-14 sm:h-14 animate-float-cat flex-shrink-0">
              <svg viewBox="0 0 100 100" class="w-full h-full">
                <path d="M18 42 L22 14 L40 28 Q50 26 60 28 L78 14 L82 42 Q90 58 84 74 Q74 88 50 88 Q26 88 16 74 Q10 58 18 42 Z" fill="#ffffff" stroke="#000000" stroke-width="6" stroke-linejoin="round"/>
                <circle cx="36" cy="54" r="4.5" fill="#000000"/>
                <circle cx="64" cy="54" r="4.5" fill="#000000"/>
                <path d="M41 64 Q45.5 71 50 64 Q54.5 71 59 64" fill="none" stroke="#000000" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </div>
            <div>
              <div class="inline-block bg-yellow-300 text-black text-[10px] sm:text-xs font-black px-2 py-0.5 rounded-md border-2 border-black uppercase tracking-wider mb-0.5">
                ★ Sự Kiện Giới Hạn ★
              </div>
              <h2 class="text-xl sm:text-2xl font-black text-white bc-text-outline tracking-tight leading-none">
                VÉ CÀO CAT FOOD
              </h2>
            </div>
          </div>

          <div class="bg-amber-100 border-2 border-black rounded-xl px-2.5 py-1 text-right shadow-sm">
            <div class="text-[9px] font-extrabold text-neutral-600 uppercase">Lượt Chơi</div>
            <div id="turnStatusText" class="text-xs font-black text-red-600">1 LẦN</div>
          </div>
        </div>

        <div class="bg-amber-50/95 bc-box-sm rounded-2xl p-2.5 sm:p-3 mb-4">
          <div class="flex items-center justify-between mb-2 px-1">
            <span class="text-xs font-black uppercase text-neutral-800 tracking-wide">
              🎯 Trúng 3 hình giống nhau để nhận quà!
            </span>
            <span class="text-[11px] font-extrabold text-red-600 bg-red-100 border border-red-400 px-2 py-0.5 rounded-full">
              9 Giải Lớn
            </span>
          </div>

          <div class="grid grid-cols-3 gap-2">
            <div class="bg-gradient-to-b from-yellow-200 to-amber-300 border-2 border-black rounded-xl p-1.5 sm:p-2 text-center relative shadow-sm">
              <div class="bg-red-600 text-white text-[10px] font-black rounded-md py-0.5 px-1 border border-black mb-1">
                1 GIẢI NHẤT
              </div>
              <div class="w-10 h-10 mx-auto my-0.5" id="legendIcon1"></div>
              <div class="text-xs sm:text-sm font-black text-red-700 leading-tight">666,000</div>
              <div class="text-[9px] font-extrabold text-neutral-800">CAT FOOD</div>
            </div>

            <div class="bg-gradient-to-b from-slate-100 to-slate-200 border-2 border-black rounded-xl p-1.5 sm:p-2 text-center relative shadow-sm">
              <div class="bg-blue-600 text-white text-[10px] font-black rounded-md py-0.5 px-1 border border-black mb-1">
                3 GIẢI NHÌ
              </div>
              <div class="w-10 h-10 mx-auto my-0.5" id="legendIcon2"></div>
              <div class="text-xs sm:text-sm font-black text-blue-800 leading-tight">222,000</div>
              <div class="text-[9px] font-extrabold text-neutral-800">CAT FOOD</div>
            </div>

            <div class="bg-gradient-to-b from-orange-100 to-orange-200 border-2 border-black rounded-xl p-1.5 sm:p-2 text-center relative shadow-sm">
              <div class="bg-emerald-600 text-white text-[10px] font-black rounded-md py-0.5 px-1 border border-black mb-1">
                5 GIẢI BA
              </div>
              <div class="w-10 h-10 mx-auto my-0.5" id="legendIcon3">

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
              <div class="w-10 h-10 mx-auto my-0.5" id="legendIcon3"></div>
              <div class="text-xs sm:text-sm font-black text-emerald-800 leading-tight">66,000</div>
              <div class="text-[9px] font-extrabold text-neutral-800">CAT FOOD</div>
            </div>
          </div>
        </div>

        <div class="bg-amber-900/15 border-2 border-dashed border-black/40 rounded-2xl p-3 sm:p-4 mb-4 relative">
          <div class="text-center mb-2.5">
            <span id="scratchInstructionBadge" class="bg-black text-yellow-300 text-xs font-black px-3 py-1 rounded-full uppercase tracking-wider">
              🐾 Chạm & Vuốt Nhẹ Để Cào 3 Ô 🐾
            </span>
          </div>

          <div class="grid grid-cols-3 gap-2.5 sm:gap-4 place-items-center" id="scratchGrid">
            <div class="scratch-slot w-24 h-24 sm:w-28 sm:h-28 rounded-full flex flex-col items-center justify-center p-2" id="slot-0">
              <div class="slot-content flex flex-col items-center justify-center text-center" id="content-0"></div>
              <canvas class="scratch-canvas rounded-full" id="canvas-0"></canvas>
            </div>

            <div class="scratch-slot w-24 h-24 sm:w-28 sm:h-28 rounded-full flex flex-col items-center justify-center p-2" id="slot-1">
              <div class="slot-content flex flex-col items-center justify-center text-center" id="content-1"></div>
              <canvas class="scratch-canvas rounded-full" id="canvas-1"></canvas>
            </div>

            <div class="scratch-slot w-24 h-24 sm:w-28 sm:h-28 rounded-full flex flex-col items-center justify-center p-2" id="slot-2">
              <div class="slot-content flex flex-col items-center justify-center text-center" id="content-2"></div>
              <canvas class="scratch-canvas rounded-full" id="canvas-2"></canvas>
            </div>
          </div>

          <div id="resultBanner" class="hidden mt-3.5 rounded-2xl p-3 border-3 border-black text-center shadow-md transition-all">
            <div id="resultTitle" class="text-base sm:text-lg font-black uppercase tracking-tight"></div>
            <div id="resultSubtitle" class="text-xs sm:text-sm font-extrabold mt-0.5"></div>
            <div class="mt-2 pt-2 border-t border-white/25 text-[11px] font-bold text-amber-200">
              📸 Chụp ảnh màn hình này & gửi Ad để nhận giải nếu trúng thưởng!
            </div>
          </div>
        </div>

        <div>
          <button id="scratchAllBtn" class="w-full bc-btn bg-sky-400 text-black font-black text-sm sm:text-base py-3 px-4 rounded-2xl flex items-center justify-center gap-2">
            <span>✨</span>
            <span id="scratchAllBtnText">Mở Nhanh Tất Cả Ô</span>
          </button>
        </div>
      </div>
    </main>
  </section>

  <!-- =========================================================
       MODAL 1: BẢNG GIÁ NẠP CAT FOOD & LIÊN HỆ AD
       ========================================================= -->
  <div id="topupModal" class="hidden fixed inset-0 bg-black/75 backdrop-blur-xs z-40 flex items-center justify-center p-3">
    <div class="bg-amber-50 bc-box rounded-3xl w-full max-w-md max-h-[90vh] overflow-y-auto p-4 sm:p-5 relative screen-active">
      <div class="flex items-center justify-between border-b-3 border-black pb-3 mb-3.5">
        <div class="flex items-center gap-2">
          <span class="text-2xl">🥫</span>
          <div>
            <h3 class="text-lg sm:text-xl font-black text-neutral-900 leading-none">BẢNG GIÁ NẠP CAT FOOD</h3>
            <p class="text-[11px] font-extrabold text-amber-800 mt-0.5">Nạp sạch • An toàn • Không khóa acc</p>
          </div>
        </div>
        <button id="closeTopupModalBtn" class="bc-box-sm bg-red-500 text-white w-8 h-8 rounded-xl font-black flex items-center justify-center active:translate-y-0.5">
          ✕
        </button>
      </div>

      <div id="priceListContainer" class="space-y-2.5 mb-4"></div>

      <div class="bg-yellow-200 border-3 border-black rounded-2xl p-3 text-center">
        <div class="text-xs font-black text-neutral-900 uppercase mb-2 leading-snug">
          👇 CHỌN KÊNH NHẮN TIN CHO AD ĐỂ LÊN ĐƠN 👇
        </div>
        <div class="grid grid-cols-3 gap-2">
          <a id="modalZaloBtn" href="https://zalo.me/0357754073" target="_blank" rel="noopener noreferrer" class="bc-btn bg-sky-500 text-white font-black text-xs py-2.5 px-2 rounded-xl flex items-center justify-center gap-1">
            <span>💬</span>
            <span>Zalo</span>
          </a>
          <a id="modalFacebookBtn" href="https://www.tiktok.com/@shopthebattlecatreal?_r=1&_t=ZS-9Bzqpn6ozmH" target="_blank" rel="noopener noreferrer" class="bc-btn bg-blue-600 text-white font-black text-xs py-2.5 px-2 rounded-xl flex items-center justify-center gap-1">
            <span>📘</span>
            <span>Facebook</span>
          </a>
          <a id="modalTiktokBtn" href="https://www.tiktok.com/@shopthebattlecatreal?_r=1&_t=ZS-9Bzqpn6ozmH" target="_blank" rel="noopener noreferrer" class="bc-btn bg-neutral-900 text-white font-black text-xs py-2.5 px-2 rounded-xl flex items-center justify-center gap-1">
            <span>🎵</span>
            <span>TikTok</span>
          </a>
        </div>
      </div>
    </div>
  </div>

  <!-- =========================================================
       MODAL 2: BẢNG CÀI ĐẶT ADMIN BÍ MẬT (BẤM 7 LẦN LOGO)
       ========================================================= -->
  <div id="adminModal" class="hidden fixed inset-0 bg-black/80 z-50 flex items-center justify-center p-3">
    <div class="bg-neutral-900 text-white border-4 border-yellow-400 rounded-3xl w-full max-w-md max-h-[90vh] overflow-y-auto p-4 sm:p-5 shadow-2xl">
      <div class="flex items-center justify-between border-b-2 border-neutral-700 pb-3 mb-3.5">
        <h3 class="text-base sm:text-lg font-black text-yellow-300 flex items-center gap-2">
          <span>⚙️</span>
          <span>CÀI ĐẶT ADMIN (CHỦ SHOP)</span>
        </h3>
        <button id="closeAdminModalBtn" class="bg-neutral-700 hover:bg-neutral-600 text-white w-8 h-8 rounded-xl font-black">
          ✕
        </button>
      </div>

      <div class="space-y-3 text-xs">
        <div class="bg-neutral-800 border border-neutral-700 rounded-2xl p-3 flex items-center justify-between gap-2">
          <div>
            <div class="font-black text-white">Reset Lượt Cào Thẻ</div>
            <div class="text-neutral-400 text-[11px]">Xóa trạng thái đã cào để test lại game</div>
          </div>
          <button id="adminResetGameBtn" class="bg-lime-400 text-black font-black px-3 py-2 rounded-xl border-2 border-black active:translate-y-0.5 flex-shrink-0">
            🔄 Reset Vé
          </button>
        </div>

        <div>
          <label class="block font-extrabold text-yellow-300 mb-1">Tên Shop / Kênh Bio:</label>
          <input id="adminShopName" type="text" class="w-full bg-neutral-800 border-2 border-neutral-600 rounded-xl px-3 py-2 text-white font-bold focus:border-yellow-400 outline-none" />
        </div>

        <div>
          <label class="block font-extrabold text-yellow-300 mb-1">Mô tả ngắn:</label>
          <input id="adminShopBio" type="text" class="w-full bg-neutral-800 border-2 border-neutral-600 rounded-xl px-3 py-2 text-white font-bold focus:border-yellow-400 outline-none" />
        </div>

        <div>
          <label class="block font-extrabold text-sky-400 mb-1">Link / Số Zalo (VD: https://zalo.me/0357754073):</label>
          <input id="adminZaloUrl" type="text" class="w-full bg-neutral-800 border-2 border-neutral-600 rounded-xl px-3 py-2 text-white font-bold focus:border-sky-400 outline-none" />
        </div>

        <div>
          <label class="block font-extrabold text-blue-400 mb-1">Link Facebook / Messenger:</label>
          <input id="adminFbUrl" type="url" class="w-full bg-neutral-800 border-2 border-neutral-600 rounded-xl px-3 py-2 text-white font-bold focus:border-blue-400 outline-none" />
        </div>

        <div>
          <label class="block font-extrabold text-pink-400 mb-1">Link TikTok:</label>
          <input id="adminTiktokUrl" type="url" class="w-full bg-neutral-800 border-2 border-neutral-600 rounded-xl px-3 py-2 text-white font-bold focus:border-pink-400 outline-none" />
        </div>

        <div>
          <label class="block font-extrabold text-amber-300 mb-1">
            Bảng giá nạp (Mỗi dòng: Tên gói | Giá tiền | Ghi chú):
          </label>
          <textarea id="adminPricesText" rows="6" class="w-full bg-neutral-800 border-2 border-neutral-600 rounded-xl px-3 py-2 text-white font-bold focus:border-amber-400 outline-none leading-relaxed"></textarea>
        </div>

        <button id="saveAdminSettingsBtn" class="w-full bg-yellow-400 text-black font-black text-sm py-3 rounded-2xl border-2 border-black shadow-lg active:translate-y-0.5">
          💾 LƯU CÀI ĐẶT
        </button>
      </div>
    </div>
  </div>

  <script>
    const SCRATCH_EVENT_ENABLED = false;
    const BIO_CONFIG_KEY = 'bc_bio_shop_config_v2';
    const ZALO_PHONE = '0357754073';
    const ZALO_DEFAULT_URL = `https://zalo.me/${ZALO_PHONE}`;
    const TIKTOK_DEFAULT_URL = 'https://www.tiktok.com/@shopthebattlecatreal?_r=1&_t=ZS-9Bzqpn6ozmH';

    const DEFAULT_BIO_CONFIG = {
      shopName: 'SHOP CAT FOOD & MINI GAME',
      shopBio: 'Uy tín • Nhanh chóng • Hỗ trợ 24/7',
      zaloUrl: ZALO_DEFAULT_URL,
      fbUrl: TIKTOK_DEFAULT_URL,
      tiktokUrl: TIKTOK_DEFAULT_URL,
      prices: [
        { pack: 'Gói 45k Cat Food', price: '5.000đ', tag: 'Phổ biến' },
        { pack: 'Gói 100k Cat Food', price: '10.000đ', tag: 'Tiết kiệm' },
        { pack: 'Gói 150k Cat Food', price: '15.000đ', tag: 'Best Seller 🔥' },
        { pack: 'Gói 222k Cat Food', price: '20.000đ', tag: 'ưu đãi' },
        { pack: 'Gói 666k cat Food', price: '50.000đ', tag: 'siu rẻ' },
        { pack: '1111k Cat Food + 99tr XP', price: '100.000đ', tag: 'VIP 👑' }
      ]
    };

    let bioConfig = {
      ...DEFAULT_BIO_CONFIG,
      prices: DEFAULT_BIO_CONFIG.prices.map(p => ({ ...p }))
    };

    function normalizeZaloHref(val) {
      const trimmed = (val || '').trim();
      if (!trimmed) return ZALO_DEFAULT_URL;
      const digitsOnly = trimmed.replace(/\D/g, '');
      if (/^0\d{8,11}$/.test(digitsOnly) && !trimmed.startsWith('http')) {
        return `https://zalo.me/${digitsOnly}`;
      }
      return trimmed;
    }

    function loadBioConfig() {
      try {
        const raw = localStorage.getItem(BIO_CONFIG_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          bioConfig = {
            ...DEFAULT_BIO_CONFIG,
            ...parsed,
            prices: Array.isArray(parsed.prices) && parsed.prices.length > 0
              ? parsed.prices
              : DEFAULT_BIO_CONFIG.prices.map(p => ({ ...p }))
          };
        }
      } catch (e) {
        console.warn('Lỗi đọc cấu hình Bio:', e);
      }
      applyBioConfigToUI();
    }

    function saveBioConfig() {
      try {
        localStorage.setItem(BIO_CONFIG_KEY, JSON.stringify(bioConfig));
      } catch (e) {
        console.warn('Lỗi lưu cấu hình Bio:', e);
      }
      applyBioConfigToUI();
    }

    function applyBioConfigToUI() {
      document.getElementById('displayShopName').textContent = bioConfig.shopName;
      document.getElementById('displayShopBio').textContent = bioConfig.shopBio;

      const zaloHref = normalizeZaloHref(bioConfig.zaloUrl);
      const fbHref = (bioConfig.fbUrl || '').trim() || TIKTOK_DEFAULT_URL;
      const tiktokHref = (bioConfig.tiktokUrl || '').trim() || TIKTOK_DEFAULT_URL;

      ['socialZaloLink', 'modalZaloBtn'].forEach(id => {
        document.getElementById(id).href = zaloHref;
      });
      ['socialFacebookLink', 'modalFacebookBtn'].forEach(id => {
        document.getElementById(id).href = fbHref;
      });
      ['socialTiktokLink', 'modalTiktokBtn'].forEach(id => {
        document.getElementById(id).href = tiktokHref;
      });

      const listContainer = document.getElementById('priceListContainer');
      listContainer.innerHTML = bioConfig.prices.map(item => `
        <div class="bg-white border-3 border-black rounded-2xl px-3.5 py-2.5 flex items-center justify-between gap-3 shadow-[0_3px_0_#000]">
          <div class="min-w-0">
            <div class="text-sm sm:text-[15px] font-black text-neutral-900 leading-snug">${escapeHtml(item.pack)}</div>
            ${item.tag ? `<span class="inline-block bg-amber-200 text-amber-950 text-[11px] font-black px-2.5 py-0.5 rounded-md border border-amber-500/50 mt-1">${escapeHtml(item.tag)}</span>` : ''}
          </div>
          <div class="bg-red-600 text-white font-black text-sm sm:text-[15px] px-3.5 py-1.5 rounded-xl border-2 border-black flex-shrink-0 shadow-[0_2px_0_#000]">
            ${escapeHtml(item.price)}
          </div>
        </div>
      `).join('');
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    function showToast(msg) {
      const toast = document.getElementById('globalToast');
      toast.textContent = msg;
      toast.classList.remove('hidden', 'toast-popup');
      void toast.offsetWidth;
      toast.classList.add('toast-popup');
    }

    const ICONS = {
      PRIZE_1: {
        id: 'PRIZE_1',
        name: 'Giải Nhất',
        amount: 666000,
        shortLabel: '666K',
        colorClass: 'text-red-600',
        svg: `
          <svg viewBox="0 0 100 100" class="w-full h-full drop-shadow">
            <circle cx="50" cy="54" r="40" fill="#fef08a" stroke="#f59e0b" stroke-width="3" stroke-dasharray="6 4"/>
            <path d="M30 26 L35 12 L50 22 L65 12 L70 26 Z" fill="#facc15" stroke="#000" stroke-width="4" stroke-linejoin="round"/>
            <circle cx="35" cy="11" r="3" fill="#ef4444" stroke="#000" stroke-width="2"/>
            <circle cx="50" cy="10" r="3.5" fill="#3b82f6" stroke="#000" stroke-width="2"/>
            <circle cx="65" cy="11" r="3" fill="#ef4444" stroke="#000" stroke-width="2"/>
            <path d="M22 46 L26 24 L42 35 Q50 33 58 35 L74 24 L78 46 Q85 60 80 74 Q71 86 50 86 Q29 86 20 74 Q15 60 22 46 Z" fill="#fde047" stroke="#000" stroke-width="5" stroke-linejoin="round"/>
            <circle cx="38" cy="56" r="4" fill="#000"/>
            <circle cx="62" cy="56" r="4" fill="#000"/>
            <ellipse cx="30" cy="63" rx="4.5" ry="2.5" fill="#f87171"/>
            <ellipse cx="70" cy="63" rx="4.5" ry="2.5" fill="#f87171"/>
            <path d="M42 64 Q46 70 50 64 Q54 70 58 64" fill="none" stroke="#000" stroke-width="4" stroke-linecap="round"/>
          </svg>
        `
      },
      PRIZE_2: {
        id: 'PRIZE_2',
        name: 'Giải Nhì',
        amount: 222000,
        shortLabel: '222K',
        colorClass: 'text-blue-700',
        svg: `
          <svg viewBox="0 0 100 100" class="w-full h-full drop-shadow">
            <path d="M28 24 L31 10 L43 20 Q50 19 57 20 L69 10 L72 24 L74 82 Q74 88 50 88 Q26 88 26 82 Z" fill="#ffffff" stroke="#000" stroke-width="5" stroke-linejoin="round"/>
            <circle cx="40" cy="40" r="3.8" fill="#000"/>
            <circle cx="60" cy="40" r="3.8" fill="#000"/>
            <path d="M43 48 Q46.5 53 50 48 Q53.5 53 57 48" fill="none" stroke="#000" stroke-width="3.8" stroke-linecap="round"/>
            <rect x="33" y="59" width="34" height="20" rx="3" fill="#fbbf24" stroke="#000" stroke-width="3.5"/>
            <ellipse cx="50" cy="59" rx="17" ry="5" fill="#fde047" stroke="#000" stroke-width="3"/>
          </svg>
        `
      },
      PRIZE_3: {
        id: 'PRIZE_3',
        name: 'Giải Ba',
        amount: 66000,
        shortLabel: '66K',
        colorClass: 'text-emerald-700',
        svg: `
          <svg viewBox="0 0 100 100" class="w-full h-full drop-shadow">
            <path d="M20 44 L24 18 L41 31 Q50 29 59 31 L76 18 L80 44 Q87 59 81 74 Q72 86 50 86 Q28 86 19 74 Q13 59 20 44 Z" fill="#ffffff" stroke="#000" stroke-width="5" stroke-linejoin="round"/>
            <circle cx="37" cy="55" r="4.2" fill="#000"/>
            <circle cx="63" cy="55" r="4.2" fill="#000"/>
            <path d="M41 64 Q45.5 70 50 64 Q54.5 70 59 64" fill="none" stroke="#000" stroke-width="4" stroke-linecap="round"/>
          </svg>
        `
      },
      MISS_DOGE: {
        id: 'MISS_DOGE',
        name: 'Trượt',
        amount: 0,
        shortLabel: 'Hụt Rồi',
        colorClass: 'text-neutral-500',
        svg: `
          <svg viewBox="0 0 100 100" class="w-full h-full opacity-85">
            <path d="M24 34 L16 20 L34 26 Q50 23 66 26 L84 20 L76 34 Q84 52 78 72 Q68 85 50 85 Q32 85 22 72 Q16 52 24 34 Z" fill="#e5e7eb" stroke="#000" stroke-width="5" stroke-linejoin="round"/>
            <path d="M31 44 L43 49" stroke="#000" stroke-width="4" stroke-linecap="round"/>
            <path d="M69 44 L57 49" stroke="#000" stroke-width="4" stroke-linecap="round"/>
            <circle cx="38" cy="53" r="3.5" fill="#000"/>
            <circle cx="62" cy="53" r="3.5" fill="#000"/>
            <ellipse cx="50" cy="65" rx="11" ry="8" fill="#fff" stroke="#000" stroke-width="3.5"/>
            <circle cx="50" cy="62" r="3" fill="#000"/>
          </svg>
        `
      }
    };

    document.getElementById('legendIcon1').innerHTML = ICONS.PRIZE_1.svg;
    document.getElementById('legendIcon2').innerHTML = ICONS.PRIZE_2.svg;
    document.getElementById('legendIcon3').innerHTML = ICONS.PRIZE_3.svg;

    class SoundManager {
      constructor() {
        this.enabled = true;
        this.ctx = null;
        this.lastScratchTime = 0;
      }

      init() {
        if (!this.ctx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (AudioCtx) this.ctx = new AudioCtx();
        }
        if (this.ctx && this.ctx.state === 'suspended') {
          this.ctx.resume();
        }
      }

      playScratch() {
        if (!this.enabled) return;
        this.init();
        if (!this.ctx) return;

        const now = this.ctx.currentTime;
        if (now - this.lastScratchTime < 0.055) return;
        this.lastScratchTime = now;

        const bufferSize = this.ctx.sampleRate * 0.045;
        const buffer = this.ctx.createBuffer(1, bufferSize, this.ctx.sampleRate);
        const data = buffer.getChannelData(0);
        for (let i = 0; i < bufferSize; i++) {
          data[i] = Math.random() * 2 - 1;
        }

        const noise = this.ctx.createBufferSource();
        noise.buffer = buffer;

        const filter = this.ctx.createBiquadFilter();
        filter.type = 'bandpass';
        filter.frequency.value = 2600 + Math.random() * 900;
        filter.Q.value = 2.5;

        const gain = this.ctx.createGain();
        gain.gain.setValueAtTime(0.14, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.045);

        noise.connect(filter);
        filter.connect(gain);
        gain.connect(this.ctx.destination);
        noise.start(now);
      }

      playPop() {
        if (!this.enabled) return;
        this.init();
        if (!this.ctx) return;

        const now = this.ctx.currentTime;
        const osc = this.ctx.createOscillator();
        const gain = this.ctx.createGain();
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(420, now);
        osc.frequency.exponentialRampToValueAtTime(840, now + 0.09);

        gain.gain.setValueAtTime(0.2, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.09);

        osc.connect(gain);
        gain.connect(this.ctx.destination);
        osc.start(now);
        osc.stop(now + 0.09);
      }

      playWinFanfare(tier) {
        if (!this.enabled) return;
        this.init();
        if (!this.ctx) return;

        const now = this.ctx.currentTime;
        const notes = tier === 'PRIZE_1'
          ? [523.25, 659.25, 783.99, 1046.50, 783.99, 1046.50]
          : [523.25, 659.25, 783.99, 1046.50];

        notes.forEach((freq, idx) => {
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = 'square';
          const startTime = now + idx * 0.11;
          osc.frequency.setValueAtTime(freq, startTime);

          gain.gain.setValueAtTime(0.14, startTime);
          gain.gain.exponentialRampToValueAtTime(0.001, startTime + 0.22);

          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(startTime);
          osc.stop(startTime + 0.22);
        });
      }

      playLose() {
        if (!this.enabled) return;
        this.init();
        if (!this.ctx) return;

        const now = this.ctx.currentTime;
        const notes = [330, 293.66, 261.63];
        notes.forEach((freq, idx) => {
          const osc = this.ctx.createOscillator();
          const gain = this.ctx.createGain();
          osc.type = 'sawtooth';
          const startTime = now + idx * 0.14;
          osc.frequency.setValueAtTime(freq, startTime);

          gain.gain.setValueAtTime(0.1, startTime);
          gain.gain.exponentialRampToValueAtTime(0.001, startTime + 0.2);

          osc.connect(gain);
          gain.connect(this.ctx.destination);
          osc.start(startTime);
          osc.stop(startTime + 0.2);
        });
      }
    }

    const sound = new SoundManager();
    const STORAGE_KEY = 'bc_catfood_scratch_v1';

    const state = {
      slotIds: [],
      revealed: [false, false, false],
      completed: false,
      prizeId: null
    };

    function loadSavedState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return false;
        const parsed = JSON.parse(raw);
        if (parsed && Array.isArray(parsed.slotIds) && parsed.slotIds.length === 3) {
          state.slotIds = parsed.slotIds;
          state.revealed = parsed.revealed || [false, false, false];
          state.completed = Boolean(parsed.completed);
          state.prizeId = parsed.prizeId || null;
          return true;
        }
      } catch (e) {
        console.warn('Không thể đọc dữ liệu lưu trữ:', e);
      }
      return false;
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify({
          slotIds: state.slotIds,
          revealed: state.revealed,
          completed: state.completed,
          prizeId: state.prizeId
        }));
      } catch (e) {
        console.warn('Không thể lưu trạng thái:', e);
      }
    }

    function generateNewTicketOutcome() {
      const roll = Math.random() * 100;
      let outcomeType = 'MISS';

      if (roll < 8) outcomeType = 'PRIZE_1';
      else if (roll < 26) outcomeType = 'PRIZE_2';
      else if (roll < 58) outcomeType = 'PRIZE_3';
      else outcomeType = 'MISS';

      if (outcomeType !== 'MISS') {
        state.prizeId = outcomeType;
        state.slotIds = [outcomeType, outcomeType, outcomeType];
      } else {
        state.prizeId = null;
        const pool = ['PRIZE_1', 'PRIZE_2', 'PRIZE_3', 'MISS_DOGE'];
        const first = pool[Math.floor(Math.random() * pool.length)];
        const second = pool[Math.floor(Math.random() * pool.length)];
        let third;
        do {
          third = pool[Math.floor(Math.random() * pool.length)];
        } while (third === first && third === second);

        state.slotIds = [first, second, third].sort(() => Math.random() - 0.5);
      }

      state.revealed = [false, false, false];
      state.completed = false;
      saveState();
    }

    const SCRATCH_RADIUS = 38;
    const AUTO_REVEAL_THRESHOLD = 0.26;
    const scratchControllers = [];

    function setupScratchSlot(index) {
      const slotEl = document.getElementById(`slot-${index}`);
      const contentEl = document.getElementById(`content-${index}`);
      const oldCanvas = document.getElementById(`canvas-${index}`);
      const item = ICONS[state.slotIds[index]];

      slotEl.classList.remove('slot-winner');

      contentEl.innerHTML = `
        <div class="w-12 h-12 sm:w-14 sm:h-14">${item.svg}</div>
        <div class="text-[11px] sm:text-xs font-black ${item.colorClass} leading-none mt-0.5">${item.shortLabel}</div>
      `;

      const canvas = oldCanvas.cloneNode(true);
      oldCanvas.parentNode.replaceChild(canvas, oldCanvas);

      if (state.revealed[index]) {
        canvas.style.opacity = '0';
        canvas.style.pointerEvents = 'none';
        scratchControllers[index] = { reveal: () => {} };
        return;
      }

      canvas.style.opacity = '1';
      canvas.style.pointerEvents = 'auto';

      const rect = slotEl.getBoundingClientRect();
      const dpr = window.devicePixelRatio || 1;
      const size = Math.max(rect.width, 96);
      canvas.width = size * dpr;
      canvas.height = size * dpr;

      const ctx = canvas.getContext('2d');
      ctx.scale(dpr, dpr);

      const grad = ctx.createLinearGradient(0, 0, size, size);
      grad.addColorStop(0, '#e2e8f0');
      grad.addColorStop(0.3, '#94a3b8');
      grad.addColorStop(0.5, '#f1f5f9');
      grad.addColorStop(0.75, '#64748b');
      grad.addColorStop(1, '#cbd5e1');

      ctx.globalCompositeOperation = 'source-over';
      ctx.fillStyle = grad;
      ctx.fillRect(0, 0, size, size);

      ctx.strokeStyle = 'rgba(255,255,255,0.28)';
      ctx.lineWidth = 4;
      for (let i = -size; i < size * 2; i += 14) {
        ctx.beginPath();
        ctx.moveTo(i, 0);
        ctx.lineTo(i + size, size);
        ctx.stroke();
      }

      ctx.fillStyle = 'rgba(30, 41, 59, 0.45)';
      const cx = size / 2;
      const cy = size / 2 + 4;
      ctx.beginPath();
      ctx.ellipse(cx, cy + 5, 11, 8, 0, 0, Math.PI * 2);
      ctx.fill();
      [
        { x: cx - 11, y: cy - 6 },
        { x: cx, y: cy - 10 },
        { x: cx + 11, y: cy - 6 }
      ].forEach(t => {
        ctx.beginPath();
        ctx.arc(t.x, t.y, 4.5, 0, Math.PI * 2);
        ctx.fill();
      });

      let isDrawing = false;
      let moveCounter = 0;
      let lastPoint = null;

      const getCoords = (e) => {
        const bounds = canvas.getBoundingClientRect();
        const clientX = e.touches ? e.touches[0].clientX : e.clientX;
        const clientY = e.touches ? e.touches[0].clientY : e.clientY;
        return {
          x: clientX - bounds.left,
          y: clientY - bounds.top
        };
      };

      const checkProgress = () => {
        if (state.revealed[index]) return;
        const imgData = ctx.getImageData(0, 0, size * dpr, size * dpr).data;
        let transparentPixels = 0;
        let totalSampled = 0;
        const step = 16;

        for (let i = 3; i < imgData.length; i += step) {
          totalSampled++;
          if (imgData[i] < 128) transparentPixels++;
        }

        if (transparentPixels / totalSampled >= AUTO_REVEAL_THRESHOLD) {
          revealSlot(index, canvas);
        }
      };

      const scratchTo = (x, y) => {
        if (state.revealed[index]) return;

        ctx.globalCompositeOperation = 'destination-out';
        ctx.lineCap = 'round';
        ctx.lineJoin = 'round';
        ctx.lineWidth = SCRATCH_RADIUS * 2;

        ctx.beginPath();
        if (lastPoint) {
          ctx.moveTo(lastPoint.x, lastPoint.y);
          ctx.lineTo(x, y);
          ctx.stroke();
        } else {
          ctx.arc(x, y, SCRATCH_RADIUS, 0, Math.PI * 2);
          ctx.fill();
        }
        lastPoint = { x, y };

        sound.playScratch();

        moveCounter++;
        if (moveCounter % 2 === 0) {
          checkProgress();
        }
      };

      const onStart = (e) => {
        if (state.revealed[index]) return;
        isDrawing = true;
        lastPoint = null;
        const { x, y } = getCoords(e);
        scratchTo(x, y);
      };

      const onMove = (e) => {
        if (!isDrawing || state.revealed[index]) return;
        if (e.cancelable) e.preventDefault();
        const { x, y } = getCoords(e);
        scratchTo(x, y);
      };

      const onEnd = () => {
        if (!isDrawing) return;
        isDrawing = false;
        lastPoint = null;
        if (!state.revealed[index]) {
          checkProgress();
        }
      };

      canvas.addEventListener('mousedown', onStart);
      canvas.addEventListener('mousemove', onMove);
      window.addEventListener('mouseup', onEnd);

      canvas.addEventListener('touchstart', onStart, { passive: false });
      canvas.addEventListener('touchmove', onMove, { passive: false });
      window.addEventListener('touchend', onEnd);

      scratchControllers[index] = {
        reveal: () => revealSlot(index, canvas)
      };
    }

    function revealSlot(index, canvasEl) {
      if (state.revealed[index]) return;
      state.revealed[index] = true;
      saveState();

      canvasEl.style.opacity = '0';
      canvasEl.style.pointerEvents = 'none';
      sound.playPop();

      if (state.revealed.every(Boolean) && !state.completed) {
        completeTicket(true);
      }
    }

    function completeTicket(isFreshReveal) {
      state.completed = true;
      saveState();

      const banner = document.getElementById('resultBanner');
      const titleEl = document.getElementById('resultTitle');
      const subEl = document.getElementById('resultSubtitle');
      const statusText = document.getElementById('turnStatusText');
      const scratchAllBtn = document.getElementById('scratchAllBtn');
      const scratchAllBtnText = document.getElementById('scratchAllBtnText');
      const instructionBadge = document.getElementById('scratchInstructionBadge');
      const bioGameStatusHint = document.getElementById('bioGameStatusHint');

      statusText.textContent = 'HẾT LƯỢT';
      scratchAllBtn.disabled = true;
      scratchAllBtnText.textContent = 'Đã Hoàn Thành Vé Cào';
      instructionBadge.textContent = '🔒 Bạn Đã Sử Dụng 1 Lượt Cào';

      banner.classList.remove('hidden', 'bg-red-600', 'bg-neutral-800', 'text-white', 'stamp-animate');
      void banner.offsetWidth;
      banner.classList.add('stamp-animate');

      const prizeObj = state.prizeId ? ICONS[state.prizeId] : null;

      if (prizeObj) {
        [0, 1, 2].forEach(i => {
          document.getElementById(`slot-${i}`).classList.add('slot-winner');
        });

        banner.classList.add('bg-red-600', 'text-white');
        titleEl.innerHTML = `🎉 TRÚNG ${prizeObj.name.toUpperCase()}! 🎉`;
        subEl.innerHTML = `Bạn nhận được <span class="text-yellow-300 underline">+${prizeObj.amount.toLocaleString('vi-VN')} Cat Food</span>!`;
        bioGameStatusHint.textContent = `🎉 Bạn đã trúng ${prizeObj.shortLabel} Cat Food! (Xem lại)`;

        if (isFreshReveal) {
          sound.playWinFanfare(prizeObj.id);
          launchConfetti();
          animateCatFoodCounter(prizeObj.amount);
        } else {
          document.getElementById('totalCatFood').textContent = prizeObj.amount.toLocaleString('vi-VN');
        }
      } else {
        banner.classList.add('bg-neutral-800', 'text-white');
        titleEl.textContent = '😿 CHƯA TRÚNG RỒI!';
        subEl.textContent = '3 hình chưa giống nhau. Chúc bạn may mắn lần sau!';
        document.getElementById('totalCatFood').textContent = '0';
        bioGameStatusHint.textContent = 'Đã tham gia (Xem lại kết quả)';

        if (isFreshReveal) {
          sound.playLose();
        }
      }
    }

    function animateCatFoodCounter(targetValue) {
      const el = document.getElementById('totalCatFood');
      const duration = 650;
      const startTime = performance.now();

      function step(now) {
        const progress = Math.min((now - startTime) / duration, 1);
        const eased = 1 - Math.pow(1 - progress, 3);
        const current = Math.floor(targetValue * eased);
        el.textContent = current.toLocaleString('vi-VN');
        if (progress < 1) requestAnimationFrame(step);
      }
      requestAnimationFrame(step);
    }

    function launchConfetti() {
      const canvas = document.getElementById('confettiCanvas');
      const ctx = canvas.getContext('2d');
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;

      const colors = ['#facc15', '#ef4444', '#3b82f6', '#22c55e', '#f97316', '#ffffff'];
      const particles = Array.from({ length: 85 }, () => ({
        x: Math.random() * canvas.width,
        y: -20 - Math.random() * 120,
        size: 7 + Math.random() * 7,
        color: colors[Math.floor(Math.random() * colors.length)],
        vx: (Math.random() - 0.5) * 5,
        vy: 3 + Math.random() * 5,
        rot: Math.random() * 360,
        vRot: (Math.random() - 0.5) * 12
      }));

      let frame = 0;
      function draw() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        let active = false;

        particles.forEach(p => {
          p.x += p.vx;
          p.y += p.vy;
          p.rot += p.vRot;
          if (p.y < canvas.height + 30) active = true;

          ctx.save();
          ctx.translate(p.x, p.y);
          ctx.rotate((p.rot * Math.PI) / 180);
          ctx.fillStyle = p.color;
          ctx.strokeStyle = '#000';
          ctx.lineWidth = 1.5;
          ctx.fillRect(-p.size / 2, -p.size / 2, p.size, p.size * 0.65);
          ctx.strokeRect(-p.size / 2, -p.size / 2, p.size, p.size * 0.65);
          ctx.restore();
        });

        frame++;
        if (active && frame < 180) {
          requestAnimationFrame(draw);
        } else {
          ctx.clearRect(0, 0, canvas.width, canvas.height);
        }
      }
      requestAnimationFrame(draw);
    }

    function initGameState() {
      if (!SCRATCH_EVENT_ENABLED) return;
      const hasSaved = loadSavedState();
      if (!hasSaved) {
        generateNewTicketOutcome();
      }

      document.getElementById('turnStatusText').textContent = '1 LẦN';
      const scratchAllBtn = document.getElementById('scratchAllBtn');
      scratchAllBtn.disabled = false;
      document.getElementById('scratchAllBtnText').textContent = 'Mở Nhanh Tất Cả Ô';
      document.getElementById('scratchInstructionBadge').textContent = '🐾 Chạm & Vuốt Nhẹ Để Cào 3 Ô 🐾';
      document.getElementById('resultBanner').classList.add('hidden');
      document.getElementById('totalCatFood').textContent = '0';
      document.getElementById('bioGameStatusHint').textContent = 'Chạm để cào 3 ô may mắn ngay!';

      [0, 1, 2].forEach(idx => setupScratchSlot(idx));

      if (state.completed || state.revealed.every(Boolean)) {
        completeTicket(false);
      }
    }

    const bioScreen = document.getElementById('bioScreen');
    const gameScreen = document.getElementById('gameScreen');
    const topupModal = document.getElementById('topupModal');
    const adminModal = document.getElementById('adminModal');

    function switchToGameScreen() {
      if (!SCRATCH_EVENT_ENABLED) {
        showToast('Sự kiện cào thẻ đang tạm tắt!');
        return;
      }
      sound.playPop();
      bioScreen.classList.add('hidden');
      gameScreen.classList.remove('hidden');
      gameScreen.classList.add('screen-active');

      requestAnimationFrame(() => {
        [0, 1, 2].forEach(idx => setupScratchSlot(idx));
        if (state.completed || state.revealed.every(Boolean)) {
          completeTicket(false);
        }
      });
    }

    function switchToBioScreen() {
      sound.playPop();
      gameScreen.classList.add('hidden');
      bioScreen.classList.remove('hidden');
      bioScreen.classList.add('screen-active');
    }

    document.getElementById('openMiniGameBtn').addEventListener('click', switchToGameScreen);
    document.getElementById('backToBioBtn').addEventListener('click', switchToBioScreen);

    document.getElementById('openTopupBtn').addEventListener('click', () => {
      sound.playPop();
      topupModal.classList.remove('hidden');
    });

    document.getElementById('closeTopupModalBtn').addEventListener('click', () => {
      topupModal.classList.add('hidden');
    });

    topupModal.addEventListener('click', (e) => {
      if (e.target === topupModal) topupModal.classList.add('hidden');
    });

    document.getElementById('scratchAllBtn').addEventListener('click', () => {
      if (!SCRATCH_EVENT_ENABLED || state.completed) return;
      [0, 1, 2].forEach((idx, i) => {
        setTimeout(() => {
          if (scratchControllers[idx] && !state.revealed[idx]) {
            scratchControllers[idx].reveal();
          }
        }, i * 100);
      });
    });

    function toggleSound() {
      sound.enabled = !sound.enabled;
      const icon = sound.enabled ? '🔊' : '🔇';
      document.getElementById('soundToggleBtn').textContent = icon;
      document.getElementById('bioSoundBtn').textContent = icon;
      if (sound.enabled) sound.playPop();
    }

    document.getElementById('soundToggleBtn').addEventListener('click', toggleSound);
    document.getElementById('bioSoundBtn').addEventListener('click', toggleSound);

    function openAdminModal() {
      document.getElementById('adminShopName').value = bioConfig.shopName;
      document.getElementById('adminShopBio').value = bioConfig.shopBio;
      document.getElementById('adminZaloUrl').value = bioConfig.zaloUrl;
      document.getElementById('adminFbUrl').value = bioConfig.fbUrl;
      document.getElementById('adminTiktokUrl').value = bioConfig.tiktokUrl;
      document.getElementById('adminPricesText').value = bioConfig.prices
        .map(p => `${p.pack} | ${p.price} | ${p.tag || ''}`)
        .join('\n');

      adminModal.classList.remove('hidden');
    }

    document.getElementById('closeAdminModalBtn').addEventListener('click', () => {
      adminModal.classList.add('hidden');
    });

    document.getElementById('adminResetGameBtn').addEventListener('click', () => {
      localStorage.removeItem(STORAGE_KEY);
      sound.playPop();
      initGameState();
      showToast('🔄 Đã làm mới lượt cào thẻ!');
    });

    document.getElementById('saveAdminSettingsBtn').addEventListener('click', () => {
      bioConfig.shopName = document.getElementById('adminShopName').value.trim() || DEFAULT_BIO_CONFIG.shopName;
      bioConfig.shopBio = document.getElementById('adminShopBio').value.trim() || DEFAULT_BIO_CONFIG.shopBio;
      bioConfig.zaloUrl = normalizeZaloHref(document.getElementById('adminZaloUrl').value);
      bioConfig.fbUrl = document.getElementById('adminFbUrl').value.trim() || TIKTOK_DEFAULT_URL;
      bioConfig.tiktokUrl = document.getElementById('adminTiktokUrl').value.trim() || TIKTOK_DEFAULT_URL;

      const rawLines = document.getElementById('adminPricesText').value.split('\n').map(l => l.trim()).filter(Boolean);
      if (rawLines.length > 0) {
        bioConfig.prices = rawLines.map(line => {
          const parts = line.split('|').map(s => s.trim());
          return {
            pack: parts[0] || 'Gói Cat Food',
            price: parts[1] || 'Liên hệ',
            tag: parts[2] || ''
          };
        });
      }

      saveBioConfig();
      sound.playPop();
      adminModal.classList.add('hidden');
      showToast('✅ Đã lưu thông tin Bio & Bảng giá!');
    });

    let secretTapCount = 0;
    let secretTapTimer = null;

    function registerSecretTap() {
      secretTapCount++;
      clearTimeout(secretTapTimer);
      secretTapTimer = setTimeout(() => {
        secretTapCount = 0;
      }, 2000);

      if (secretTapCount >= 7) {
        secretTapCount = 0;
        sound.playPop();
        openAdminModal();
      }
    }

    document.getElementById('secretBioAvatar').addEventListener('click', registerSecretTap);
    document.getElementById('secretTitleHeader').addEventListener('click', registerSecretTap);

    window.addEventListener('keydown', (e) => {
      if (e.altKey && (e.key === 'r' || e.key === 'R')) {
        e.preventDefault();
        openAdminModal();
      }
    });

    window.addEventListener('load', () => {
      loadBioConfig();
      initGameState();
    });
  </script>
</body>
</html>

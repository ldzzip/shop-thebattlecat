<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Shop Cat Food</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-neutral-900 min-h-screen flex items-center justify-center p-4">
  <div class="w-full max-w-md bg-amber-50 border-4 border-black rounded-3xl p-5 shadow-[0_6px_0_#000]">
    <h1 class="text-xl font-black text-center text-neutral-900 uppercase">SHOP CAT FOOD</h1>
    <p class="text-xs font-bold text-center text-amber-800 mt-1 mb-4">Zalo: 0357754073 • Hỗ trợ nhanh</p>

    <button id="openPriceBtn" type="button" class="w-full bg-yellow-400 hover:bg-yellow-300 text-black font-black py-3.5 px-4 rounded-2xl border-4 border-black shadow-[0_4px_0_#000] active:translate-y-1">
      🥫 XEM BẢNG GIÁ NẠP CAT FOOD
    </button>

    <div class="grid grid-cols-3 gap-2 mt-4 text-center text-xs font-black">
      <a href="https://www.tiktok.com/@shopthebattlecatreal?_r=1&_t=ZS-9Bzqpn6ozmH" target="_blank" rel="noopener noreferrer" class="bg-white text-black py-2.5 rounded-xl border-2 border-black">TikTok</a>
      <a href="https://www.tiktok.com/@shopthebattlecatreal?_r=1&_t=ZS-9Bzqpn6ozmH" target="_blank" rel="noopener noreferrer" class="bg-blue-600 text-white py-2.5 rounded-xl border-2 border-black">Facebook</a>
      <a href="https://zalo.me/0357754073" target="_blank" rel="noopener noreferrer" class="bg-sky-500 text-white py-2.5 rounded-xl border-2 border-black">Zalo Ad</a>
    </div>
  </div>

  <div id="priceModal" class="hidden fixed inset-0 bg-black/75 z-50 flex items-center justify-center p-3">
    <div class="w-full max-w-md bg-amber-50 border-4 border-black rounded-3xl p-4 shadow-[0_6px_0_#000]">
      <div class="flex items-center justify-between border-b-2 border-black pb-2.5 mb-3">
        <span class="font-black text-base text-neutral-900">BẢNG GIÁ NẠP CAT FOOD</span>
        <button id="closePriceBtn" type="button" class="bg-red-500 text-white font-black w-8 h-8 rounded-xl border-2 border-black">✕</button>
      </div>

      <div id="priceList" class="space-y-2 mb-4"></div>

      <div class="grid grid-cols-3 gap-2 text-center text-xs font-black">
        <a href="https://zalo.me/0357754073" target="_blank" rel="noopener noreferrer" class="bg-sky-500 text-white py-2.5 rounded-xl border-2 border-black">Zalo</a>
        <a href="https://www.tiktok.com/@shopthebattlecatreal?_r=1&_t=ZS-9Bzqpn6ozmH" target="_blank" rel="noopener noreferrer" class="bg-blue-600 text-white py-2.5 rounded-xl border-2 border-black">Facebook</a>
        <a href="https://www.tiktok.com/@shopthebattlecatreal?_r=1&_t=ZS-9Bzqpn6ozmH" target="_blank" rel="noopener noreferrer" class="bg-neutral-900 text-white py-2.5 rounded-xl border-2 border-black">TikTok</a>
      </div>
    </div>
  </div>

  <script>
    const PRICES = [
      { pack: 'Gói 45k Cat Food', price: '5.000đ', tag: 'Phổ biến' },
      { pack: 'Gói 100k Cat Food', price: '10.000đ', tag: 'Tiết kiệm' },
      { pack: 'Gói 150k Cat Food', price: '15.000đ', tag: 'Best Seller 🔥' },
      { pack: 'Gói 222k Cat Food', price: '20.000đ', tag: 'ưu đãi' },
      { pack: 'Gói 666k cat Food', price: '50.000đ', tag: 'siu rẻ' },
      { pack: '1111k Cat Food + 99tr XP', price: '100.000đ', tag: 'VIP 👑' }
    ];

    document.getElementById('priceList').innerHTML = PRICES.map(item => `
      <div class="bg-white border-2 border-black rounded-2xl px-3 py-2 flex items-center justify-between gap-2">
        <div>
          <div class="text-sm font-black text-neutral-900">${item.pack}</div>
          <div class="inline-block bg-amber-200 text-amber-950 text-[11px] font-black px-2 py-0.5 rounded mt-0.5">${item.tag}</div>
        </div>
        <div class="bg-red-600 text-white font-black text-sm px-3 py-1 rounded-xl border-2 border-black">${item.price}</div>
      </div>
    `).join('');

    const priceModal = document.getElementById('priceModal');
    document.getElementById('openPriceBtn').addEventListener('click', () => priceModal.classList.remove('hidden'));
    document.getElementById('closePriceBtn').addEventListener('click', () => priceModal.classList.add('hidden'));
    priceModal.addEventListener('click', (e) => {
      if (e.target === priceModal) priceModal.classList.add('hidden');
    });
  </script>
</body>
</html>

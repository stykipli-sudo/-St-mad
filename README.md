# -St-mad<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#1b4332" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-title" content="ST Madu Murni" />
  <title>ST Madu Murni - Katalog & Pemesanan Resmi</title>
  <style>
    :root { --primary: #1b4332; --secondary: #d97706; --accent: #fef3c7; --text-dark: #1f2937; --text-light: #6b7280; --bg: #fffbeb; }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Tahoma, sans-serif; }
    body { background-color: var(--bg); color: var(--text-dark); padding-bottom: 95px; }
    header { background: linear-gradient(135deg, var(--primary), #2d6a4f); color: white; padding: 24px 16px 28px; text-align: center; border-radius: 0 0 26px 26px; box-shadow: 0 4px 14px rgba(0,0,0,0.15); position: relative; }
    .btn-share { position: absolute; top: 14px; right: 14px; background: rgba(255,255,255,0.18); color: white; border: 1px solid rgba(255,255,255,0.35); padding: 6px 12px; border-radius: 20px; font-size: 0.78rem; font-weight: bold; cursor: pointer; }
    .logo-badge { display: inline-block; background: var(--secondary); color: white; font-weight: bold; padding: 5px 14px; border-radius: 20px; font-size: 0.82rem; margin-bottom: 8px; }
    header h1 { font-size: 1.8rem; color: #fde68a; margin-bottom: 4px; }
    header p { font-size: 0.88rem; opacity: 0.92; }
    .container { max-width: 600px; margin: 0 auto; padding: 16px; }
    .promo-banner { background: linear-gradient(90deg, #b45309, #d97706); color: white; padding: 12px 16px; border-radius: 14px; margin-bottom: 16px; display: flex; align-items: center; justify-content: space-between; box-shadow: 0 3px 10px rgba(217,119,6,0.25); }
    .promo-banner strong { display: block; font-size: 0.95rem; }
    .promo-banner span { font-size: 0.78rem; opacity: 0.95; }
    .features { display: flex; justify-content: space-between; gap: 8px; margin-bottom: 20px; }
    .feature-item { flex: 1; background: white; padding: 10px 6px; border-radius: 12px; text-align: center; font-size: 0.76rem; font-weight: 600; color: var(--primary); border: 1px solid #fde68a; }
    .section-title { font-size: 1.12rem; font-weight: 700; color: var(--primary); margin-bottom: 12px; }
    .product-grid { display: grid; gap: 14px; }
    .product-card { background: white; border-radius: 16px; padding: 14px; display: flex; align-items: center; gap: 14px; box-shadow: 0 3px 10px rgba(0,0,0,0.06); border: 1px solid #fef3c7; }
    .product-icon { width: 68px; height: 68px; background: var(--accent); border-radius: 14px; display: flex; align-items: center; justify-content: center; font-size: 2rem; flex-shrink: 0; }
    .product-info { flex: 1; }
    .badge-best { background: #dc2626; color: white; font-size: 0.68rem; padding: 2px 8px; border-radius: 10px; font-weight: bold; display: inline-block; margin-bottom: 4px; }
    .product-info h3 { font-size: 1rem; margin-bottom: 2px; }
    .product-info p { font-size: 0.8rem; color: var(--text-light); margin-bottom: 6px; }
    .price { font-size: 1.05rem; font-weight: 700; color: var(--secondary); }
    .qty-control { display: flex; align-items: center; gap: 8px; }
    .btn-qty { width: 32px; height: 32px; border: none; border-radius: 8px; background: var(--primary); color: white; font-size: 1.1rem; font-weight: bold; cursor: pointer; }
    .qty-val { font-weight: bold; min-width: 18px; text-align: center; }
    .order-form { background: white; padding: 16px; border-radius: 16px; margin-top: 20px; box-shadow: 0 3px 10px rgba(0,0,0,0.06); }
    .form-group { margin-bottom: 12px; }
    .form-group label { display: block; font-size: 0.85rem; font-weight: 600; margin-bottom: 4px; color: var(--primary); }
    .form-group input, .form-group textarea { width: 100%; padding: 10px 12px; border: 1px solid #d1d5db; border-radius: 10px; font-size: 0.9rem; }
    .checkout-bar { position: fixed; bottom: 0; left: 0; right: 0; background: white; padding: 12px 16px; box-shadow: 0 -4px 12px rgba(0,0,0,0.1); display: flex; justify-content: space-between; align-items: center; z-index: 100; }
    .total-box span { font-size: 0.78rem; color: var(--text-light); display: block; }
    .total-box strong { font-size: 1.15rem; color: var(--primary); }
    .btn-wa { background: #16a34a; color: white; border: none; padding: 12px 20px; border-radius: 12px; font-weight: bold; font-size: 0.95rem; cursor: pointer; }
  </style>
</head>
<body>
  <header>
    <button class="btn-share" onclick="shareApp()">📤 Bagikan</button>
    <div class="logo-badge">🍯 100% ASLI & ALAMI</div>
    <h1>ST Madu Murni</h1>
    <p>Terjamin Kemurniannya • Langsung dari Peternakan Lebah</p>
  </header>

  <div class="container">
    <div class="promo-banner">
      <div>
        <strong>🎉 PROMO HARI INI!</strong>
        <span>Pesan Paket 2 Botol 420ml lebih hemat Rp 10.000</span>
      </div>
      <div style="font-size:1.6rem;">🏷️</div>
    </div>

    <div class="features">
      <div class="feature-item">🌿 Tanpa Campuran</div>
      <div class="feature-item">🐝 Nektar Alami</div>
      <div class="feature-item">🛡️ Segel Higienis</div>
    </div>

    <div class="section-title">🛍️ Pilih Varian & Kemasan</div>
    <div class="product-grid" id="product-list"></div>

    <div class="order-form">
      <div class="section-title">📝 Data Pengiriman</div>
      <div class="form-group">
        <label>Nama Pemesan</label>
        <input type="text" id="cust-name" placeholder="Contoh: Budi Santoso" />
      </div>
      <div class="form-group">
        <label>Alamat Lengkap / Catatan</label>
        <textarea id="cust-address" rows="2" placeholder="Masukkan alamat pengiriman atau catatan pesanan..."></textarea>
      </div>
    </div>
  </div>

  <div class="checkout-bar">
    <div class="total-box">
      <span>Total Pembayaran (<span id="total-items">0</span> botol)</span>
      <strong id="total-price">Rp 0</strong>
    </div>
    <button class="btn-wa" onclick="checkoutWA()">💬 Pesan via WA</button>
  </div>

  <script>
    const WA_NUMBER = "6281290377749";

    const products = [
      { id: 1, name: "ST Madu Murni - Botol 420ml", desc: "Kemasan favorit keluarga, segel rapat & higienis.", price: 85000, icon: "🍯", bestSeller: true, qty: 0 },
      { id: 2, name: "ST Madu Murni - Botol 250ml", desc: "Ukuran praktis mudah dibawa bepergian.", price: 55000, icon: "🐝", bestSeller: false, qty: 0 },
      { id: 3, name: "ST Madu Murni - Jerigen 1 Liter", desc: "Lebih hemat untuk stok kesehatan rutin di rumah.", price: 175000, icon: "🏺", bestSeller: false, qty: 0 },
      { id: 4, name: "Paket Hemat 2 Botol (2 x 420ml)", desc: "Beli 2 botol 420ml lebih hemat Rp 10.000!", price: 160000, icon: "🎁", bestSeller: true, qty: 0 }
    ];

    function formatRupiah(angka) {
      return "Rp " + angka.toLocaleString("id-ID");
    }

    function renderProducts() {
      const container = document.getElementById("product-list");
      container.innerHTML = "";
      products.forEach((p, index) => {
        const badge = p.bestSeller ? '<span class="badge-best">🔥 TERLARIS</span><br>' : '';
        container.innerHTML +=
          '<div class="product-card">' +
            '<div class="product-icon">' + p.icon + '</div>' +
            '<div class="product-info">' + badge + '<h3>' + p.name + '</h3><p>' + p.desc + '</p><div class="price">' + formatRupiah(p.price) + '</div></div>' +
            '<div class="qty-control">' +
              '<button class="btn-qty" onclick="updateQty(' + index + ', -1)">-</button>' +
              '<span class="qty-val">' + p.qty + '</span>' +
              '<button class="btn-qty" onclick="updateQty(' + index + ', 1)">+</button>' +
            '</div>' +
          '</div>';
      });
      updateSummary();
    }

    function updateQty(index, change) {
      if (products[index].qty + change >= 0) {
        products[index].qty += change;
        renderProducts();
      }
    }

    function updateSummary() {
      let totalItems = 0, totalPrice = 0;
      products.forEach(p => { totalItems += p.qty; totalPrice += p.qty * p.price; });
      document.getElementById("total-items").innerText = totalItems;
      document.getElementById("total-price").innerText = formatRupiah(totalPrice);
    }

    function shareApp() {
      const shareText = "Cek katalog & promo *ST Madu Murni* (100% Asli & Alami). Pesan praktis langsung di sini:";
      if (navigator.share) {
        navigator.share({ title: "ST Madu Murni", text: shareText, url: window.location.href });
      } else {
        alert("Salin link halaman ini dari browser Anda untuk dibagikan ke pembeli!");
      }
    }

    function checkoutWA() {
      const selected = products.filter(p => p.qty > 0);
      if (selected.length === 0) { alert("Silakan pilih minimal 1 produk madu terlebih dahulu!"); return; }
      const name = document.getElementById("cust-name").value.trim() || "-";
      const address = document.getElementById("cust-address").value.trim() || "-";
      let message = "Halo *ST Madu Murni*, saya ingin memesan:\n\n", total = 0;
      selected.forEach(p => {
        const subtotal = p.qty * p.price;
        total += subtotal;
        message += "• " + p.name + " (" + p.qty + "x) = " + formatRupiah(subtotal) + "\n";
      });
      message += "\n*Total: " + formatRupiah(total) + "*\n\n*Data Pemesan:*\nNama: " + name + "\nAlamat: " + address + "\n\nMohon info ongkir & pembayarannya. Terima kasih!";
      const url = "https:/" + "/wa.me/" + WA_NUMBER + "?text=" + encodeURIComponent(message);
      window.open(url, "_blank");
    }

    renderProducts();
  </script>
</body>
</html>

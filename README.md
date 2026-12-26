<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Mohan Mobile — Official Online Store</title>
<style>
  :root {
    --bg: #f4f6fb;
    --card: #ffffff;
    --text: #0f172a;
    --muted: #64748b;
    --primary: #1d4ed8;
    --primary-dark: #1e3a8a;
    --accent: #ea580c;
    --border: #e2e8f0;
    --success: #15803d;
    --shadow: 0 8px 24px rgba(15, 23, 42, 0.06);
  }
  * { box-sizing: border-box; margin: 0; padding: 0; font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
  body { background: var(--bg); color: var(--text); min-height: 100vh; padding-bottom: 56px; }

  header {
    position: sticky; top: 0; z-index: 50;
    background: linear-gradient(135deg, var(--primary-dark), var(--primary));
    color: #fff; padding: 14px 16px; box-shadow: 0 6px 20px rgba(29, 78, 216, 0.22);
  }
  .header-inner { max-width: 1240px; margin: 0 auto; display: flex; flex-direction: column; gap: 12px; }
  .header-top { display: flex; align-items: center; justify-content: space-between; gap: 12px; }
  .logo-wrap { cursor: pointer; user-select: none; display: flex; flex-direction: column; }
  .logo-title { font-size: 1.35rem; font-weight: 800; letter-spacing: -0.02em; }
  .logo-sub { font-size: 0.74rem; color: rgba(255,255,255,0.85); }
  .header-actions { display: flex; align-items: center; gap: 8px; }
  .btn-icon {
    background: rgba(255,255,255,0.14); backdrop-filter: blur(8px);
    border: 1px solid rgba(255,255,255,0.28); color: #fff;
    padding: 8px 12px; border-radius: 10px; font-size: 0.85rem; font-weight: 600;
    cursor: pointer; display: inline-flex; align-items: center; gap: 6px; text-decoration: none;
    transition: background 0.15s ease;
  }
  .btn-icon:hover { background: rgba(255,255,255,0.24); }
  .owner-only { display: none; }
  body.owner-unlocked .owner-only { display: inline-flex; }
  .cart-badge {
    background: var(--accent); color: #fff; font-size: 0.72rem;
    padding: 2px 7px; border-radius: 999px; font-weight: 800;
  }
  .search-wrap input {
    width: 100%; padding: 12px 16px; border: none; border-radius: 12px;
    font-size: 0.95rem; background: #fff; color: var(--text); outline: none;
    box-shadow: 0 4px 12px rgba(0,0,0,0.08);
  }

  .trust-strip {
    background: #fff; border-bottom: 1px solid var(--border);
    padding: 9px 16px; font-size: 0.8rem; color: #334155;
  }
  .trust-inner {
    max-width: 1240px; margin: 0 auto; display: flex; gap: 16px;
    justify-content: center; flex-wrap: wrap; font-weight: 600;
  }
  .trust-pill { color: #9a3412; background: #fff7ed; border: 1px solid #fed7aa; padding: 3px 10px; border-radius: 999px; }

  .container { max-width: 1240px; margin: 0 auto; padding: 16px; }
  .filters { display: flex; gap: 8px; overflow-x: auto; padding-bottom: 10px; scrollbar-width: none; }
  .chip {
    background: var(--card); border: 1px solid var(--border); color: var(--text);
    padding: 7px 15px; border-radius: 999px; font-size: 0.83rem; font-weight: 600;
    cursor: pointer; white-space: nowrap; transition: all 0.15s ease;
  }
  .chip.active { background: var(--primary); color: #fff; border-color: var(--primary); box-shadow: 0 4px 10px rgba(29,78,216,0.25); }

  .toolbar { display: flex; justify-content: space-between; align-items: center; margin: 6px 0 16px; font-size: 0.88rem; color: var(--muted); }
  .toolbar select {
    padding: 8px 12px; border-radius: 10px; border: 1px solid var(--border);
    background: var(--card); color: var(--text); font-weight: 600; font-size: 0.85rem;
  }

  .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(170px, 1fr)); gap: 14px; }
  @media (min-width: 768px) { .grid { grid-template-columns: repeat(auto-fill, minmax(225px, 1fr)); gap: 18px; } }

  .card {
    background: var(--card); border-radius: 16px; border: 1px solid var(--border);
    overflow: hidden; display: flex; flex-direction: column; box-shadow: var(--shadow);
    transition: transform 0.18s ease, box-shadow 0.18s ease;
  }
  .card:hover { transform: translateY(-4px); box-shadow: 0 14px 28px rgba(15, 23, 42, 0.1); }
  .img-box {
    background: radial-gradient(circle at top, #f8fafc, #e2e8f0);
    height: 175px; display: flex; align-items: center; justify-content: center;
    position: relative; padding: 14px;
  }
  .img-box img { max-height: 100%; max-width: 100%; object-fit: contain; border-radius: 10px; }
  .badge-off {
    position: absolute; top: 10px; left: 10px; background: var(--success);
    color: #fff; font-size: 0.7rem; font-weight: 700; padding: 3px 8px; border-radius: 6px;
  }
  .card-body { padding: 12px 14px 14px; display: flex; flex-direction: column; flex: 1; }
  .brand-tag { font-size: 0.7rem; color: var(--primary); font-weight: 800; text-transform: uppercase; letter-spacing: 0.04em; }
  .title { font-size: 0.96rem; font-weight: 700; margin: 4px 0; line-height: 1.25; }
  .specs { font-size: 0.76rem; color: var(--muted); margin-bottom: 10px; line-height: 1.35; }
  .price-row { display: flex; align-items: baseline; gap: 7px; margin-top: auto; margin-bottom: 10px; flex-wrap: wrap; }
  .price { font-size: 1.12rem; font-weight: 800; color: var(--text); }
  .mrp { font-size: 0.8rem; color: var(--muted); text-decoration: line-through; }
  .btn-group { display: flex; gap: 6px; }
  .btn-add {
    flex: 1; padding: 9px 10px; border: none; border-radius: 10px;
    background: var(--primary); color: #fff; font-weight: 700; font-size: 0.84rem; cursor: pointer;
  }
  .btn-add:hover { background: var(--primary-dark); }
  .btn-buy {
    padding: 9px 10px; border: none; border-radius: 10px;
    background: var(--accent); color: #fff; font-weight: 700; font-size: 0.84rem; cursor: pointer;
  }
  .btn-add:disabled, .btn-buy:disabled { background: #cbd5e1; cursor: not-allowed; }

  .modal-bg {
    display: none; position: fixed; inset: 0; background: rgba(15,23,42,0.62);
    backdrop-filter: blur(3px); z-index: 100; align-items: center; justify-content: center; padding: 14px;
  }
  .modal-bg.open { display: flex; }
  .modal {
    background: var(--card); color: var(--text); border-radius: 18px;
    width: 100%; max-width: 540px; max-height: 90vh; overflow-y: auto;
    padding: 18px; box-shadow: 0 24px 48px rgba(0,0,0,0.28);
  }
  .modal-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 14px; border-bottom: 1px solid var(--border); padding-bottom: 10px; }
  .modal-head h2 { font-size: 1.12rem; }
  .close-btn { background: none; border: none; font-size: 1.5rem; cursor: pointer; color: var(--muted); }

  .cart-item { display: flex; justify-content: space-between; align-items: center; gap: 10px; padding: 10px 0; border-bottom: 1px solid var(--border); }
  .qty-ctrl { display: flex; align-items: center; gap: 6px; }
  .qty-btn { width: 28px; height: 28px; border: 1px solid var(--border); background: var(--bg); border-radius: 8px; font-weight: 700; cursor: pointer; }
  .total-row { display: flex; justify-content: space-between; font-size: 1.1rem; font-weight: 800; margin: 14px 0; }
  .btn-block {
    width: 100%; padding: 12px; border: none; border-radius: 12px;
    font-weight: 700; font-size: 0.95rem; cursor: pointer; margin-top: 8px; display: block; text-align: center; text-decoration: none;
  }
  .btn-orange { background: var(--accent); color: #fff; }
  .btn-green { background: var(--success); color: #fff; }
  .btn-blue { background: var(--primary); color: #fff; }
  .btn-gray { background: #e2e8f0; color: #0f172a; }

  .field { margin-bottom: 11px; }
  .field label { display: block; font-size: 0.82rem; font-weight: 700; margin-bottom: 4px; }
  .field input, .field textarea, .field select {
    width: 100%; padding: 9px 12px; border: 1px solid var(--border); border-radius: 10px; font-size: 0.92rem;
    background: var(--card); color: var(--text);
  }
  .qr-box {
    text-align: center; background: #f8fafc; border: 1.5px dashed #cbd5e1;
    border-radius: 14px; padding: 14px; margin: 12px 0;
  }
  .qr-box img { max-width: 225px; width: 100%; border-radius: 10px; border: 3px solid #fff; box-shadow: 0 4px 14px rgba(0,0,0,0.12); }
  .theme-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; margin-bottom: 12px; }
  .theme-btn { padding: 11px; border-radius: 10px; border: 1px solid var(--border); cursor: pointer; font-weight: 700; font-size: 0.86rem; }

  .admin-item { display: flex; flex-direction: column; gap: 6px; padding: 10px; border: 1px solid var(--border); border-radius: 10px; margin-bottom: 8px; }
  .admin-row { display: flex; gap: 6px; align-items: center; flex-wrap: wrap; }
  .admin-row input { flex: 1; min-width: 90px; padding: 7px; border: 1px solid var(--border); border-radius: 8px; font-size: 0.82rem; }
  .tabs { display: flex; gap: 6px; margin-bottom: 12px; }
  .tab-btn { flex: 1; padding: 9px; border: 1px solid var(--border); background: var(--bg); border-radius: 10px; font-weight: 700; font-size: 0.84rem; cursor: pointer; }
  .tab-btn.active { background: var(--primary); color: #fff; border-color: var(--primary); }

  footer {
    max-width: 1240px; margin: 28px auto 0; padding: 18px 16px;
    text-align: center; color: var(--muted); font-size: 0.82rem; border-top: 1px solid var(--border);
  }
  .toast {
    position: fixed; bottom: 20px; left: 50%; transform: translateX(-50%);
    background: #0f172a; color: #fff; padding: 10px 18px; border-radius: 999px;
    font-size: 0.86rem; font-weight: 600; z-index: 200; display: none;
  }
</style>
</head>
<body>

<header>
  <div class="header-inner">
    <div class="header-top">
      <div class="logo-wrap" id="logoTap" title="Mohan Mobile">
        <div class="logo-title" id="shopNameDisplay">Mohan Mobile</div>
        <div class="logo-sub">Authorized-Style Smartphone Store • Online Checkout</div>
      </div>
      <div class="header-actions">
        <button class="btn-icon owner-only" onclick="openTheme()">🎨 Theme</button>
        <button class="btn-icon owner-only" onclick="openAdminAuth()">⚙️ Admin</button>
        <button class="btn-icon" onclick="openCart()">🛒 Cart <span class="cart-badge" id="cartCount">0</span></button>
      </div>
    </div>
    <div class="search-wrap">
      <input type="text" id="searchInput" placeholder="Search iPhone, Samsung, OnePlus, Vivo, Redmi, Nothing..." oninput="renderProducts()" />
    </div>
  </div>
</header>

<div class="trust-strip">
  <div class="trust-inner">
    <span class="trust-pill">🔒 Online Payment Only (No COD)</span>
    <span>✓ Sealed Box Warranty</span>
    <span>✓ Instant WhatsApp Order Support</span>
  </div>
</div>

<div class="container">
  <div class="filters" id="brandFilters"></div>
  <div class="toolbar">
    <span id="productCount">50 Phones</span>
    <select id="sortSelect" onchange="renderProducts()">
      <option value="default">Sort: Featured</option>
      <option value="low">Price: Low to High</option>
      <option value="high">Price: High to Low</option>
    </select>
  </div>
  <div class="grid" id="productGrid"></div>
</div>

<footer>
  <strong id="footerShopName">Mohan Mobile</strong> • Online UPI / QR Orders Only • WhatsApp: <span id="footerWa">+1 (973) 750-4491</span>
</footer>

<!-- Cart Modal -->
<div class="modal-bg" id="cartModal">
  <div class="modal">
    <div class="modal-head">
      <h2>🛒 Your Cart</h2>
      <button class="close-btn" onclick="closeModal('cartModal')">&times;</button>
    </div>
    <div id="cartItems"></div>
    <div class="total-row">
      <span>Total Payable</span>
      <span id="cartTotal">₹0</span>
    </div>
    <button class="btn-block btn-orange" onclick="openCheckout()">Proceed to Online Checkout</button>
  </div>
</div>

<!-- Checkout Modal -->
<div class="modal-bg" id="checkoutModal">
  <div class="modal">
    <div class="modal-head">
      <h2>💳 Online Payment Checkout</h2>
      <button class="close-btn" onclick="closeModal('checkoutModal')">&times;</button>
    </div>
    <div class="field">
      <label>Full Name *</label>
      <input type="text" id="custName" placeholder="Enter your name" />
    </div>
    <div class="field">
      <label>Mobile Number *</label>
      <input type="tel" id="custPhone" placeholder="Enter your mobile number" />
    </div>
    <div class="field">
      <label>Delivery Address *</label>
      <textarea id="custAddress" rows="2" placeholder="House/Street, City, Pincode"></textarea>
    </div>
    <div class="qr-box">
      <p style="font-size:0.88rem;font-weight:700;margin-bottom:8px;">Scan & Pay: <span id="payAmountLabel" style="color:var(--primary);">₹0</span></p>
      <img id="checkoutQrImg" src="1000018759.jpg" alt="Mohan Mobile Payment QR" onerror="this.style.display='none';document.getElementById('qrFallback').style.display='block';" />
      <p id="qrFallback" style="display:none;font-size:0.78rem;color:#b91c1c;margin-top:8px;">
        QR image (<code>1000018759.jpg</code>) not found next to <code>index.html</code>. Upload it to your repo or Admin Settings.
      </p>
      <div style="margin-top:10px;display:flex;gap:8px;justify-content:center;flex-wrap:wrap;">
        <a id="downloadQrBtn" href="1000018759.jpg" download="Mohan-Mobile-QR.jpg" class="btn-icon" style="background:var(--primary);color:#fff;">⬇️ Save QR</a>
        <a id="upiDeepLink" href="#" class="btn-icon" style="background:var(--success);color:#fff;display:none;">📲 Pay via UPI App</a>
      </div>
    </div>
    <div class="field">
      <label>UTR / Transaction ID (Optional)</label>
      <input type="text" id="custUtr" placeholder="Paste UTR after completing payment" />
    </div>
    <button class="btn-block btn-green" onclick="sendWhatsAppOrder()">✅ Confirm & Send Order on WhatsApp</button>
    <p style="text-align:center;font-size:0.76rem;color:var(--muted);margin-top:8px;">
      Order confirmation sent to <span id="waDisplay">+1 (973) 750-4491</span>
    </p>
  </div>
</div>

<!-- Theme Modal (Owner Only) -->
<div class="modal-bg" id="themeModal">
  <div class="modal">
    <div class="modal-head">
      <h2>🎨 Theme & Background</h2>
      <button class="close-btn" onclick="closeModal('themeModal')">&times;</button>
    </div>
    <div class="theme-grid">
      <button class="theme-btn" style="background:#f4f6fb;color:#0f172a;" onclick="applyPreset('light')">Clean Light</button>
      <button class="theme-btn" style="background:#0f172a;color:#f8fafc;" onclick="applyPreset('dark')">Midnight Dark</button>
      <button class="theme-btn" style="background:#eff6ff;color:#1e3a8a;" onclick="applyPreset('royal')">Royal Blue</button>
      <button class="theme-btn" style="background:#fffbeb;color:#78350f;" onclick="applyPreset('gold')">Sunset Gold</button>
    </div>
    <div class="field">
      <label>Custom Background Color</label>
      <input type="color" id="customBgColor" value="#f4f6fb" onchange="applyCustomColors()" />
    </div>
    <div class="field">
      <label>Custom Primary Color</label>
      <input type="color" id="customPrimaryColor" value="#1d4ed8" onchange="applyCustomColors()" />
    </div>
    <button class="btn-block btn-gray" onclick="resetTheme()">Reset Default Theme</button>
  </div>
</div>

<!-- Admin Login Modal -->
<div class="modal-bg" id="adminAuthModal">
  <div class="modal" style="max-width:360px;">
    <div class="modal-head">
      <h2>🔐 Admin Login</h2>
      <button class="close-btn" onclick="closeModal('adminAuthModal')">&times;</button>
    </div>
    <div class="field">
      <label>Enter Admin PIN</label>
      <input type="password" id="adminPinInput" placeholder="Enter PIN" />
    </div>
    <button class="btn-block btn-blue" onclick="verifyAdminPin()">Unlock Admin Panel</button>
  </div>
</div>

<!-- Admin Panel Modal -->
<div class="modal-bg" id="adminModal">
  <div class="modal" style="max-width:620px;">
    <div class="modal-head">
      <h2>⚙️ Admin Dashboard</h2>
      <button class="close-btn" onclick="closeModal('adminModal')">&times;</button>
    </div>
    <div class="tabs">
      <button class="tab-btn active" id="tabPhones" onclick="switchAdminTab('phones')">📱 Products (50)</button>
      <button class="tab-btn" id="tabSettings" onclick="switchAdminTab('settings')">🏪 Shop & QR Settings</button>
    </div>
    <div id="adminPhonesPane">
      <div id="adminProductList"></div>
    </div>
    <div id="adminSettingsPane" style="display:none;">
      <div class="field">
        <label>Shop Name</label>
        <input type="text" id="setShopName" />
      </div>
      <div class="field">
        <label>WhatsApp Number (digits with country code)</label>
        <input type="text" id="setWa" />
      </div>
      <div class="field">
        <label>UPI ID (optional)</label>
        <input type="text" id="setUpi" placeholder="e.g. yourname@okicici" />
      </div>
      <div class="field">
        <label>Upload Custom QR Scanner Image</label>
        <input type="file" accept="image/*" onchange="uploadCustomQr(event)" />
      </div>
      <div class="field">
        <label>Change Admin PIN</label>
        <input type="text" id="setPin" placeholder="New PIN" />
      </div>
      <button class="btn-block btn-blue" onclick="saveSettings()">Save Settings</button>
      <button class="btn-block btn-gray" onclick="resetAllDefaults()">Reset All to Defaults</button>
    </div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
const DEFAULT_SETTINGS = {
  shopName: "Mohan Mobile",
  waNumber: "19737504491",
  waDisplay: "+1 (973) 750-4491",
  upiId: "",
  qrData: "1000018759.jpg",
  pin: "1234"
};

const DEFAULT_PRODUCTS = [
  { id: 1, brand: "Apple", name: "iPhone 15 Pro Max", specs: "8GB/256GB • 6.7\" OLED • 48MP", price: 148900, mrp: 159900, stock: true },
  { id: 2, brand: "Apple", name: "iPhone 15 Pro", specs: "8GB/128GB • 6.1\" OLED • Titanium", price: 127990, mrp: 134900, stock: true },
  { id: 3, brand: "Apple", name: "iPhone 15", specs: "6GB/128GB • 6.1\" • 48MP Camera", price: 69999, mrp: 79900, stock: true },
  { id: 4, brand: "Apple", name: "iPhone 14", specs: "6GB/128GB • 6.1\" Super Retina", price: 58999, mrp: 69900, stock: true },
  { id: 5, brand: "Apple", name: "iPhone 13", specs: "4GB/128GB • A15 Bionic", price: 48999, mrp: 59900, stock: true },
  { id: 6, brand: "Samsung", name: "Galaxy S24 Ultra 5G", specs: "12GB/256GB • 200MP • S-Pen", price: 129999, mrp: 134999, stock: true },
  { id: 7, brand: "Samsung", name: "Galaxy S24+ 5G", specs: "12GB/256GB • 6.7\" AMOLED", price: 99999, mrp: 109999, stock: true },
  { id: 8, brand: "Samsung", name: "Galaxy S24 5G", specs: "8GB/128GB • 6.2\" 120Hz", price: 74999, mrp: 79999, stock: true },
  { id: 9, brand: "Samsung", name: "Galaxy S23 FE 5G", specs: "8GB/128GB • 50MP OIS", price: 37999, mrp: 79999, stock: true },
  { id: 10, brand: "Samsung", name: "Galaxy A55 5G", specs: "8GB/128GB • Metal Frame", price: 36999, mrp: 42999, stock: true },
  { id: 11, brand: "Samsung", name: "Galaxy A35 5G", specs: "8GB/128GB • 5000mAh", price: 27999, mrp: 33999, stock: true },
  { id: 12, brand: "Samsung", name: "Galaxy M34 5G", specs: "6GB/128GB • 6000mAh", price: 14999, mrp: 24499, stock: true },
  { id: 13, brand: "Samsung", name: "Galaxy F15 5G", specs: "4GB/128GB • sAMOLED", price: 11999, mrp: 15999, stock: true },
  { id: 14, brand: "OnePlus", name: "OnePlus 12 5G", specs: "12GB/256GB • SD 8 Gen 3", price: 64999, mrp: 69999, stock: true },
  { id: 15, brand: "OnePlus", name: "OnePlus 12R 5G", specs: "8GB/128GB • 5500mAh", price: 39999, mrp: 42999, stock: true },
  { id: 16, brand: "OnePlus", name: "OnePlus Nord 4 5G", specs: "8GB/256GB • 100W Charge", price: 29999, mrp: 32999, stock: true },
  { id: 17, brand: "OnePlus", name: "OnePlus Nord CE4 5G", specs: "8GB/128GB • SD 7 Gen 3", price: 24999, mrp: 26999, stock: true },
  { id: 18, brand: "OnePlus", name: "OnePlus Nord CE3 Lite", specs: "8GB/128GB • 108MP", price: 17499, mrp: 19999, stock: true },
  { id: 19, brand: "Vivo", name: "Vivo X100 Pro 5G", specs: "16GB/512GB • ZEISS Camera", price: 89999, mrp: 96999, stock: true },
  { id: 20, brand: "Vivo", name: "Vivo V30 Pro 5G", specs: "8GB/256GB • Aura Light", price: 41999, mrp: 46999, stock: true },
  { id: 21, brand: "Vivo", name: "Vivo V30 5G", specs: "8GB/128GB • 50MP Selfie", price: 31999, mrp: 38999, stock: true },
  { id: 22, brand: "Vivo", name: "Vivo T3 5G", specs: "8GB/128GB • Dimensity 7200", price: 19999, mrp: 22999, stock: true },
  { id: 23, brand: "Vivo", name: "Vivo T3x 5G", specs: "6GB/128GB • 6000mAh", price: 13999, mrp: 18999, stock: true },
  { id: 24, brand: "Vivo", name: "Vivo Y200 5G", specs: "8GB/128GB • AMOLED", price: 21999, mrp: 27999, stock: true },
  { id: 25, brand: "Oppo", name: "Oppo Reno 11 Pro 5G", specs: "12GB/256GB • 80W Charge", price: 37999, mrp: 44999, stock: true },
  { id: 26, brand: "Oppo", name: "Oppo Reno 11 5G", specs: "8GB/128GB • 50MP Telephoto", price: 27999, mrp: 38999, stock: true },
  { id: 27, brand: "Oppo", name: "Oppo F25 Pro 5G", specs: "8GB/128GB • IP65 Rated", price: 23999, mrp: 28999, stock: true },
  { id: 28, brand: "Oppo", name: "Oppo A79 5G", specs: "8GB/128GB • 5000mAh", price: 17499, mrp: 22999, stock: true },
  { id: 29, brand: "Oppo", name: "Oppo A59 5G", specs: "4GB/128GB • 90Hz Display", price: 13999, mrp: 17999, stock: true },
  { id: 30, brand: "Realme", name: "Realme GT 6T 5G", specs: "8GB/128GB • SD 7+ Gen 3", price: 30999, mrp: 35999, stock: true },
  { id: 31, brand: "Realme", name: "Realme 12 Pro+ 5G", specs: "8GB/256GB • Periscope Zoom", price: 29999, mrp: 34999, stock: true },
  { id: 32, brand: "Realme", name: "Realme 12 Pro 5G", specs: "8GB/128GB • Curved OLED", price: 23999, mrp: 29999, stock: true },
  { id: 33, brand: "Realme", name: "Realme Narzo 70 Pro", specs: "8GB/128GB • Air Gestures", price: 18999, mrp: 24999, stock: true },
  { id: 34, brand: "Realme", name: "Realme P1 5G", specs: "6GB/128GB • 120Hz AMOLED", price: 14999, mrp: 20999, stock: true },
  { id: 35, brand: "Realme", name: "Realme C65 5G", specs: "4GB/64GB • 50MP AI Cam", price: 10499, mrp: 13999, stock: true },
  { id: 36, brand: "Redmi", name: "Redmi Note 13 Pro+ 5G", specs: "8GB/256GB • 200MP • 120W", price: 30999, mrp: 33999, stock: true },
  { id: 37, brand: "Redmi", name: "Redmi Note 13 Pro 5G", specs: "8GB/128GB • 1.5K AMOLED", price: 24999, mrp: 28999, stock: true },
  { id: 38, brand: "Redmi", name: "Redmi Note 13 5G", specs: "6GB/128GB • 108MP Camera", price: 16999, mrp: 20999, stock: true },
  { id: 39, brand: "Redmi", name: "Redmi 13C 5G", specs: "4GB/128GB • 50MP Dual", price: 10499, mrp: 13999, stock: true },
  { id: 40, brand: "Redmi", name: "Redmi 12 5G", specs: "6GB/128GB • Glass Back", price: 12499, mrp: 17999, stock: true },
  { id: 41, brand: "Motorola", name: "Moto Edge 50 Pro 5G", specs: "8GB/256GB • 144Hz pOLED", price: 31999, mrp: 36999, stock: true },
  { id: 42, brand: "Motorola", name: "Moto Edge 50 Fusion", specs: "8GB/128GB • IP68 Rated", price: 22999, mrp: 25999, stock: true },
  { id: 43, brand: "Motorola", name: "Moto G84 5G", specs: "12GB/256GB • Vegan Leather", price: 17999, mrp: 22999, stock: true },
  { id: 44, brand: "Motorola", name: "Moto G64 5G", specs: "8GB/128GB • 6000mAh", price: 13999, mrp: 17999, stock: true },
  { id: 45, brand: "Motorola", name: "Moto G34 5G", specs: "8GB/128GB • SD 695 5G", price: 11999, mrp: 14999, stock: true },
  { id: 46, brand: "Nothing", name: "Nothing Phone (2) 5G", specs: "12GB/256GB • Glyph Interface", price: 36999, mrp: 49999, stock: true },
  { id: 47, brand: "Nothing", name: "Nothing Phone (2a) 5G", specs: "8GB/128GB • 50MP Dual", price: 23999, mrp: 25999, stock: true },
  { id: 48, brand: "iQOO", name: "iQOO Neo 9 Pro 5G", specs: "8GB/256GB • SD 8 Gen 2", price: 35999, mrp: 39999, stock: true },
  { id: 49, brand: "iQOO", name: "iQOO Z9 5G", specs: "8GB/128GB • Sony IMX882", price: 19999, mrp: 24999, stock: true },
  { id: 50, brand: "Poco", name: "Poco X6 Pro 5G", specs: "8GB/256GB • Dimensity 8300U", price: 24999, mrp: 30999, stock: true }
];

let settings = JSON.parse(localStorage.getItem("mm_settings")) || { ...DEFAULT_SETTINGS };
let products = JSON.parse(localStorage.getItem("mm_products")) || DEFAULT_PRODUCTS.map(p => ({ ...p }));
let cart = JSON.parse(localStorage.getItem("mm_cart")) || [];
let activeBrand = "All";

if (new URLSearchParams(window.location.search).get("owner") === "1") {
  document.body.classList.add("owner-unlocked");
}
let tapCount = 0, tapTimer = null;
document.getElementById("logoTap").addEventListener("click", () => {
  tapCount++;
  clearTimeout(tapTimer);
  tapTimer = setTimeout(() => { tapCount = 0; }, 3000);
  if (tapCount >= 5) {
    document.body.classList.add("owner-unlocked");
    showToast("Owner controls unlocked!");
    tapCount = 0;
  }
});

function phoneSVG(brand, id) {
  const colors = {
    Apple: ["#1e293b", "#475569"],
    Samsung: ["#0f172a", "#2563eb"],
    OnePlus: ["#115e59", "#0d9488"],
    


<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>Azlan Cell - Pencatatan Penjualan Harian</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }
    html, body {
      height: 100%;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: #f1f5f9;
      color: #1e293b;
      user-select: none;
    }
    .hidden {
      display: none !important;
    }
    input::-webkit-outer-spin-button,
    input::-webkit-inner-spin-button {
      -webkit-appearance: none;
      margin: 0;
    }

    /* HALAMAN LOGIN */
    #login-screen {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      background: linear-gradient(135deg, #1e293b 0%, #0f172a 100%);
    }
    .login-card {
      background: #ffffff;
      width: 100%;
      max-width: 380px;
      border-radius: 16px;
      box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.25);
      padding: 24px;
    }
    .login-header {
      text-align: center;
      margin-bottom: 24px;
    }
    .login-header h1 {
      font-size: 24px;
      font-weight: 800;
      color: #1e293b;
      letter-spacing: -0.5px;
    }
    .login-header p {
      font-size: 13px;
      color: #64748b;
      margin-top: 4px;
    }
    .form-group {
      margin-bottom: 16px;
    }
    .form-label {
      display: block;
      font-size: 11px;
      font-weight: 700;
      text-transform: uppercase;
      color: #475569;
      margin-bottom: 6px;
    }
    .form-input, .form-select {
      width: 100%;
      padding: 12px 14px;
      border-radius: 12px;
      border: 1px solid #cbd5e1;
      font-size: 15px;
      font-weight: 500;
      color: #0f172a;
      background-color: #ffffff;
      outline: none;
      transition: border-color 0.15s, box-shadow 0.15s;
    }
    .form-input:focus, .form-select:focus {
      border-color: #2563eb;
      box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.2);
    }
    .login-error {
      text-align: center;
      font-size: 13px;
      font-weight: 600;
      color: #dc2626;
      background-color: #fef2f2;
      padding: 8px;
      border-radius: 8px;
      margin-bottom: 14px;
    }
    .btn-primary {
      width: 100%;
      padding: 14px;
      background-color: #2563eb;
      color: #ffffff;
      font-weight: 700;
      border: none;
      border-radius: 12px;
      font-size: 15px;
      cursor: pointer;
      box-shadow: 0 4px 6px -1px rgba(37, 99, 235, 0.3);
      transition: background-color 0.15s;
    }
    .btn-primary:hover {
      background-color: #1d4ed8;
    }
    .btn-primary:active {
      background-color: #1e40af;
    }
    .db-status {
      margin-top: 16px;
      text-align: center;
      font-size: 11px;
      color: #64748b;
    }

    /* HALAMAN CREW (AZLAN CELL 1 & 2) */
    #crew-screen {
      height: 100vh;
      display: flex;
      flex-direction: column;
      background-color: #f1f5f9;
      overflow: hidden;
    }
    .app-header {
      background-color: #0f172a;
      color: #ffffff;
      padding: 12px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.15);
      flex-shrink: 0;
    }
    .header-title-wrap {
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .status-dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background-color: #34d399;
      display: inline-block;
    }
    .app-header h1 {
      font-size: 18px;
      font-weight: 800;
      letter-spacing: 0.3px;
    }
    .app-header p {
      font-size: 11px;
      color: #94a3b8;
    }
    .btn-logout {
      font-size: 12px;
      font-weight: 700;
      background-color: #334155;
      color: #ffffff;
      border: none;
      padding: 7px 14px;
      border-radius: 8px;
      cursor: pointer;
    }
    .btn-logout:hover {
      background-color: #dc2626;
    }
    .btn-logout-owner {
      background-color: #dc2626;
    }
    .btn-logout-owner:hover {
      background-color: #b91c1c;
    }

    .crew-input-box {
      padding: 10px 12px;
      background-color: #ffffff;
      box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);
      flex-shrink: 0;
    }
    #sales-input {
      width: 100%;
      padding: 14px 16px;
      font-size: 26px;
      font-weight: 800;
      text-align: center;
      letter-spacing: 1px;
      border-radius: 12px;
      border: 2px solid #3b82f6;
      background-color: #eff6ff;
      color: #0f172a;
      outline: none;
    }
    #sales-input:focus {
      box-shadow: 0 0 0 4px rgba(59, 130, 246, 0.2);
    }
    .crew-alert {
      margin-top: 8px;
      text-align: center;
      font-size: 12px;
      font-weight: 700;
      color: #dc2626;
      background-color: #fee2e2;
      padding: 6px 8px;
      border-radius: 8px;
    }

    .crew-columns {
      flex: 1;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      padding: 10px;
      min-height: 0;
      overflow: hidden;
    }
    .history-col {
      display: flex;
      flex-direction: column;
      border-radius: 12px;
      overflow: hidden;
      min-height: 0;
      box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);
    }
    .col-fisik {
      background-color: #f0f9ff;
      border: 2px solid #bae6fd;
    }
    .col-virtual {
      background-color: #fffbeb;
      border: 2px solid #fde68a;
    }
    .col-header {
      color: #ffffff;
      text-align: center;
      padding: 8px;
      font-weight: 700;
      font-size: 13px;
      letter-spacing: 0.4px;
      flex-shrink: 0;
    }
    .col-fisik .col-header {
      background-color: #0284c7;
    }
    .col-virtual .col-header {
      background-color: #d97706;
    }
    .history-list {
      flex: 1;
      overflow-y: auto;
      padding: 8px;
    }
    .history-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 6px 8px;
      border-radius: 6px;
      border-bottom: 1px solid rgba(0, 0, 0, 0.05);
    }
    .history-item.neg {
      background-color: #fee2e2;
      color: #b91c1c;
    }
    .history-time {
      font-size: 11px;
      color: #64748b;
      font-weight: 500;
    }
    .history-amount {
      font-size: 16px;
      font-weight: 800;
    }
    .col-footer {
      padding: 8px 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-shrink: 0;
    }
    .col-fisik .col-footer {
      background-color: #e0f2fe;
      border-top: 2px solid #bae6fd;
      color: #075985;
    }
    .col-virtual .col-footer {
      background-color: #fef3c7;
      border-top: 2px solid #fde68a;
      color: #92400e;
    }
    .total-label {
      font-size: 11px;
      font-weight: 800;
      text-transform: uppercase;
    }
    .total-value {
      font-size: 18px;
      font-weight: 900;
    }

    /* HALAMAN OWNER */
    #owner-screen {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      background-color: #f1f5f9;
    }
    .owner-main {
      flex: 1;
      padding: 12px;
      max-width: 820px;
      width: 100%;
      margin: 0 auto;
    }
    .owner-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      margin-bottom: 16px;
    }
    .counter-card {
      background-color: #ffffff;
      border-radius: 16px;
      overflow: hidden;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
    }
    .card-c1 {
      border: 2px solid #c7d2fe;
    }
    .card-c2 {
      border: 2px solid #a7f3d0;
    }
    .card-header {
      color: #ffffff;
      text-align: center;
      padding: 10px;
      font-weight: 800;
      font-size: 15px;
    }
    .card-c1 .card-header {
      background-color: #4f46e5;
    }
    .card-c2 .card-header {
      background-color: #059669;
    }
    .card-body {
      padding: 12px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    .stat-box {
      border-radius: 12px;
      padding: 10px;
      text-align: center;
    }
    .stat-fisik {
      background-color: #f0f9ff;
      border: 1px solid #bae6fd;
    }
    .stat-virtual {
      background-color: #fffbeb;
      border: 1px solid #fde68a;
    }
    .stat-title {
      font-size: 11px;
      font-weight: 700;
      text-transform: uppercase;
    }
    .stat-fisik .stat-title {
      color: #0369a1;
    }
    .stat-virtual .stat-title {
      color: #b45309;
    }
    .stat-num {
      font-size: 28px;
      font-weight: 900;
      margin-top: 2px;
    }
    .stat-fisik .stat-num {
      color: #0c4a6e;
    }
    .stat-virtual .stat-num {
      color: #78350f;
    }

    .owner-menu-btns {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 14px;
    }
    .menu-btn {
      color: #ffffff;
      font-weight: 700;
      padding: 11px 8px;
      border: none;
      border-radius: 12px;
      font-size: 12px;
      cursor: pointer;
      box-shadow: 0 1px 2px rgba(0, 0, 0, 0.1);
    }
    .btn-amber { background-color: #f59e0b; }
    .btn-amber:hover { background-color: #d97706; }
    .btn-rose { background-color: #e11d48; }
    .btn-rose:hover { background-color: #be123c; }
    .btn-slate { background-color: #334155; }
    .btn-slate:hover { background-color: #1e293b; }

    .owner-toast {
      padding: 12px;
      border-radius: 12px;
      text-align: center;
      font-size: 13px;
      font-weight: 700;
      margin-bottom: 14px;
    }
    .toast-ok {
      background-color: #d1fae5;
      color: #065f46;
    }
    .toast-err {
      background-color: #fee2e2;
      color: #b91c1c;
    }

    .menu-panel {
      background-color: #ffffff;
      padding: 16px;
      border-radius: 16px;
      border: 1px solid #e2e8f0;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
      margin-bottom: 16px;
    }
    .menu-panel h2 {
      font-size: 13px;
      font-weight: 800;
      text-transform: uppercase;
      color: #1e293b;
      border-bottom: 1px solid #e2e8f0;
      padding-bottom: 8px;
      margin-bottom: 12px;
    }
    .panel-grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-bottom: 12px;
    }
  </style>
</head>
<body>

  <!-- HALAMAN LOGIN -->
  <div id="login-screen">
    <div class="login-card">
      <div class="login-header">
        <h1>AZLAN CELL</h1>
        <p>Sistem Pemantau Penjualan Harian</p>
      </div>

      <form id="login-form">
        <div class="form-group">
          <label class="form-label" for="login-username">Username</label>
          <input type="text" id="login-username" class="form-input" autocomplete="off" required placeholder="Masukkan username">
        </div>

        <div class="form-group">
          <label class="form-label" for="login-password">Password</label>
          <input type="password" id="login-password" class="form-input" required placeholder="Masukkan password">
        </div>

        <div id="login-error" class="login-error hidden">
          Username atau password salah!
        </div>

        <button type="submit" class="btn-primary">MASUK</button>
      </form>

      <div id="db-status" class="db-status">
        Siap digunakan (Penyimpanan Browser / Siap Sinkronisasi)
      </div>
    </div>
  </div>

  <!-- HALAMAN CREW (AZLAN CELL 1 & 2) -->
  <div id="crew-screen" class="hidden">
    <header class="app-header">
      <div class="header-title-wrap">
        <span class="status-dot"></span>
        <h1 id="crew-title">Azlan cell 1</h1>
      </div>
      <button type="button" onclick="logout()" class="btn-logout">Keluar</button>
    </header>

    <div class="crew-input-box">
      <input type="text" id="sales-input" inputmode="decimal" autocomplete="off" autofocus>
      <div id="crew-alert" class="crew-alert hidden"></div>
    </div>

    <div class="crew-columns">
      <!-- Kolom Kiri: Fisik -->
      <div class="history-col col-fisik">
        <div class="col-header">FISIK (.)</div>
        <div id="list-fisik" class="history-list"></div>
        <div class="col-footer">
          <span class="total-label">Total</span>
          <span id="crew-total-fisik" class="total-value">0</span>
        </div>
      </div>

      <!-- Kolom Kanan: Virtual -->
      <div class="history-col col-virtual">
        <div class="col-header">VIRTUAL (,)</div>
        <div id="list-virtual" class="history-list"></div>
        <div class="col-footer">
          <span class="total-label">Total</span>
          <span id="crew-total-virtual" class="total-value">0</span>
        </div>
      </div>
    </div>
  </div>

  <!-- HALAMAN OWNER -->
  <div id="owner-screen" class="hidden">
    <header class="app-header">
      <div>
        <h1>DASHBOARD OWNER</h1>
        <p>Pantauan Penjualan Azlan Cell</p>
      </div>
      <button type="button" onclick="logout()" class="btn-logout btn-logout-owner">Keluar</button>
    </header>

    <main class="owner-main">
      <!-- Kartu Perbandingan Berdampingan Kiri & Kanan -->
      <div class="owner-grid">
        <!-- Azlan cell 1 -->
        <div class="counter-card card-c1">
          <div class="card-header">Azlan cell 1</div>
          <div class="card-body">
            <div class="stat-box stat-fisik">
              <div class="stat-title">Penjualan Fisik</div>
              <div id="owner-c1-fisik" class="stat-num">0</div>
            </div>
            <div class="stat-box stat-virtual">
              <div class="stat-title">Penjualan Virtual</div>
              <div id="owner-c1-virtual" class="stat-num">0</div>
            </div>
          </div>
        </div>

        <!-- Azlan cell 2 -->
        <div class="counter-card card-c2">
          <div class="card-header">Azlan cell 2</div>
          <div class="card-body">
            <div class="stat-box stat-fisik">
              <div class="stat-title">Penjualan Fisik</div>
              <div id="owner-c2-fisik" class="stat-num">0</div>
            </div>
            <div class="stat-box stat-virtual">
              <div class="stat-title">Penjualan Virtual</div>
              <div id="owner-c2-virtual" class="stat-num">0</div>
            </div>
          </div>
        </div>
      </div>

      <!-- Tombol Menu -->
      <div class="owner-menu-btns">
        <button type="button" onclick="toggleMenu('menu-kurangi')" class="menu-btn btn-amber">Kurangi Penjualan</button>
        <button type="button" onclick="toggleMenu('menu-reset')" class="menu-btn btn-rose">Reset Harian</button>
        <button type="button" onclick="toggleMenu('menu-password')" class="menu-btn btn-slate">Ubah Password</button>
      </div>

      <!-- Notifikasi Owner -->
      <div id="owner-toast" class="owner-toast hidden"></div>

      <!-- Menu 1: Kurangi Penjualan -->
      <div id="menu-kurangi" class="menu-panel hidden">
        <h2>Koreksi / Kurangi Penjualan</h2>
        <div class="panel-grid-2">
          <div>
            <label class="form-label" for="deduct-counter">Pilih Konter</label>
            <select id="deduct-counter" class="form-select">
              <option value="crew1">Azlan cell 1</option>
              <option value="crew2">Azlan cell 2</option>
            </select>
          </div>
          <div>
            <label class="form-label" for="deduct-type">Jenis Penjualan</label>
            <select id="deduct-type" class="form-select">
              <option value="fisik">Fisik</option>
              <option value="virtual">Virtual</option>
            </select>
          </div>
        </div>
        <div class="form-group">
          <label class="form-label" for="deduct-amount">Nominal Pengurangan (Angka Murni)</label>
          <input type="number" id="deduct-amount" step="any" class="form-input" placeholder="Masukkan angka yang dikurangi">
        </div>
        <button type="button" onclick="handleDeduct()" class="btn-primary" style="background-color:#d97706;">Simpan Pengurangan</button>
      </div>

      <!-- Menu 2: Reset Penjualan -->
      <div id="menu-reset" class="menu-panel hidden">
        <h2>Reset Penjualan Harian</h2>
        <div class="form-group">
          <label class="form-label" for="reset-target">Target Reset</label>
          <select id="reset-target" class="form-select">
            <option value="all">Semua Konter (Azlan cell 1 & 2)</option>
            <option value="crew1">Azlan cell 1 Saja</option>
            <option value="crew2">Azlan cell 2 Saja</option>
          </select>
        </div>
        <button type="button" onclick="handleReset()" class="btn-primary" style="background-color:#e11d48;">Reset Data Penjualan Sekarang</button>
      </div>

      <!-- Menu 3: Ubah Password -->
      <div id="menu-password" class="menu-panel hidden">
        <h2>Ubah Password Login</h2>
        <div class="form-group">
          <label class="form-label" for="pass-account">Pilih Akun</label>
          <select id="pass-account" class="form-select">
            <option value="owner">Owner (owner)</option>
            <option value="crew1">Azlan cell 1 (crew1)</option>
            <option value="crew2">Azlan cell 2 (crew2)</option>
          </select>
        </div>
        <div class="form-group">
          <label class="form-label" for="new-password">Password Baru</label>
          <input type="text" id="new-password" class="form-input" autocomplete="off" placeholder="Ketik password baru">
        </div>
        <button type="button" onclick="handleChangePassword()" class="btn-primary" style="background-color:#1e293b;">Perbarui Password</button>
      </div>
    </main>
  </div>

  <script>
    // =========================================================================
    // KONFIGURASI SINKRONISASI ONLINE (FIREBASE REST API - TANPA LIBRARY LUAR)
    // Ganti FIREBASE_DB_URL dengan URL Realtime Database Anda jika ingin online
    // Contoh: "https://azlan-cell-default-rtdb.asia-southeast1.firebasedatabase.app"
    // =========================================================================
    const FIREBASE_DB_URL = "";

    const defaultData = {
      passwords: {
        owner: "131313",
        crew1: "112233",
        crew2: "123123"
      },
      sales: {
        crew1: { fisik: [], virtual: [] },
        crew2: { fisik: [], virtual: [] }
      }
    };

    let appState = JSON.parse(JSON.stringify(defaultData));
    let currentUser = null;
    let syncInterval = null;

    function normalizeSales(rawSales) {
      const s = rawSales || {};
      return {
        crew1: {
          fisik: Array.isArray(s.crew1?.fisik) ? s.crew1.fisik : (s.crew1?.fisik ? Object.values(s.crew1.fisik) : []),
          virtual: Array.isArray(s.crew1?.virtual) ? s.crew1.virtual : (s.crew1?.virtual ? Object.values(s.crew1.virtual) : [])
        },
        crew2: {
          fisik: Array.isArray(s.crew2?.fisik) ? s.crew2.fisik : (s.crew2?.fisik ? Object.values(s.crew2.fisik) : []),
          virtual: Array.isArray(s.crew2?.virtual) ? s.crew2.virtual : (s.crew2?.virtual ? Object.values(s.crew2.virtual) : [])
        }
      };
    }

    async function loadData() {
      const cleanUrl = FIREBASE_DB_URL.trim().replace(/\/+$/, "");
      if (cleanUrl) {
        try {
          const res = await fetch(cleanUrl + "/azlan_cell_data.json");
          if (res.ok) {
            const val = await res.json();
            if (val) {
              appState.passwords = val.passwords || defaultData.passwords;
              appState.sales = normalizeSales(val.sales);
            } else {
              await saveData();
            }
            document.getElementById("db-status").textContent = "Terhubung ke Cloud Real-Time";
            renderActiveView();
            return;
          }
        } catch (err) {
          document.getElementById("db-status").textContent = "Gagal terhubung ke Cloud, memakai mode lokal";
        }
      }

      const saved = localStorage.getItem("azlan_cell_local");
      if (saved) {
        try {
          const parsed = JSON.parse(saved);
          appState.passwords = parsed.passwords || defaultData.passwords;
          appState.sales = normalizeSales(parsed.sales);
        } catch (e) {
          appState = JSON.parse(JSON.stringify(defaultData));
        }
      } else {
        localStorage.setItem("azlan_cell_local", JSON.stringify(appState));
      }
      renderActiveView();
    }

    async function saveData() {
      localStorage.setItem("azlan_cell_local", JSON.stringify(appState));
      renderActiveView();

      const cleanUrl = FIREBASE_DB_URL.trim().replace(/\/+$/, "");
      if (cleanUrl) {
        try {
          await fetch(cleanUrl + "/azlan_cell_data.json", {
            method: "PUT",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify(appState)
          });
        } catch (err) {
          console.error("Gagal menyimpan ke cloud:", err);
        }
      }
    }

    // Sinkronisasi otomatis antar tab / perangkat setiap 2.5 detik
    window.addEventListener("storage", function(e) {
      if (e.key === "azlan_cell_local" && e.newValue) {
        const parsed = JSON.parse(e.newValue);
        appState.passwords = parsed.passwords || defaultData.passwords;
        appState.sales = normalizeSales(parsed.sales);
        renderActiveView();
      }
    });

    loadData();
    if (FIREBASE_DB_URL.trim()) {
      syncInterval = setInterval(loadData, 2500);
    }

    // LOGIN & LOGOUT
    document.getElementById("login-form").addEventListener("submit", function(e) {
      e.preventDefault();
      const user = document.getElementById("login-username").value.trim().toLowerCase();
      const pass = document.getElementById("login-password").value.trim();
      const errorBox = document.getElementById("login-error");

      if (appState.passwords[user] && appState.passwords[user] === pass) {
        errorBox.classList.add("hidden");
        currentUser = user;
        document.getElementById("login-username").value = "";
        document.getElementById("login-password").value = "";
        showScreen(user);
      } else {
        errorBox.classList.remove("hidden");
      }
    });

    function showScreen(role) {
      document.getElementById("login-screen").classList.add("hidden");
      document.getElementById("crew-screen").classList.add("hidden");
      document.getElementById("owner-screen").classList.add("hidden");

      if (role === "owner") {
        document.getElementById("owner-screen").classList.remove("hidden");
      } else if (role === "crew1" || role === "crew2") {
        document.getElementById("crew-screen").classList.remove("hidden");
        document.getElementById("crew-title").textContent = role === "crew1" ? "Azlan cell 1" : "Azlan cell 2";
        setTimeout(() => document.getElementById("sales-input").focus(), 100);
      }
      renderActiveView();
    }

    function logout() {
      currentUser = null;
      document.getElementById("crew-screen").classList.add("hidden");
      document.getElementById("owner-screen").classList.add("hidden");
      document.getElementById("login-screen").classList.remove("hidden");
    }

    // INPUT OTOMATIS CREW (. DAN ,)
    const salesInput = document.getElementById("sales-input");
    const crewAlert = document.getElementById("crew-alert");
    let alertTimeout = null;

    function showCrewAlert(msg) {
      crewAlert.textContent = msg;
      crewAlert.classList.remove("hidden");
      clearTimeout(alertTimeout);
      alertTimeout = setTimeout(() => {
        crewAlert.classList.add("hidden");
      }, 2500);
    }

    salesInput.addEventListener("input", function() {
      const val = this.value;
      if (!val) return;

      const lastChar = val.slice(-1);
      if (lastChar === "." || lastChar === ",") {
        const rawNumberStr = val.slice(0, -1).trim();
        const num = Number(rawNumberStr);

        if (!rawNumberStr || isNaN(num) || num <= 0) {
          showCrewAlert("Masukkan angka yang valid sebelum tanda " + lastChar);
          this.value = "";
          return;
        }

        if (lastChar === ".") {
          if (num > 1000) {
            showCrewAlert("Maksimal input penjualan Fisik adalah 1000!");
            this.value = "";
            return;
          }
          addTransaction(currentUser, "fisik", num);
        } else if (lastChar === ",") {
          if (num > 30) {
            showCrewAlert("Maksimal input penjualan Virtual adalah 30!");
            this.value = "";
            return;
          }
          addTransaction(currentUser, "virtual", num);
        }

        this.value = "";
      }
    });

    function addTransaction(crewKey, type, amount) {
      if (!appState.sales[crewKey]) {
        appState.sales[crewKey] = { fisik: [], virtual: [] };
      }
      if (!Array.isArray(appState.sales[crewKey][type])) {
        appState.sales[crewKey][type] = [];
      }

      const now = new Date();
      const timeStr = now.getHours().toString().padStart(2, "0") + ":" + now.getMinutes().toString().padStart(2, "0");

      appState.sales[crewKey][type].push({
        amount: amount,
        time: timeStr
      });

      saveData();
    }

    // RENDER TAMPILAN
    function calculateTotal(list) {
      if (!Array.isArray(list)) return 0;
      const sum = list.reduce((acc, item) => acc + Number(item.amount || 0), 0);
      return Number(sum.toFixed(2));
    }

    function renderActiveView() {
      if (currentUser === "crew1" || currentUser === "crew2") {
        renderCrewView(currentUser);
      } else if (currentUser === "owner") {
        renderOwnerView();
      }
    }

    function renderCrewView(crewKey) {
      const data = appState.sales[crewKey] || { fisik: [], virtual: [] };
      const fisikList = Array.isArray(data.fisik) ? data.fisik : [];
      const virtualList = Array.isArray(data.virtual) ? data.virtual : [];

      const elFisik = document.getElementById("list-fisik");
      const elVirtual = document.getElementById("list-virtual");

      elFisik.innerHTML = fisikList.slice().reverse().map(item => {
        const isNeg = item.amount < 0;
        return `<div class="history-item ${isNeg ? 'neg' : ''}">
          <span class="history-time">${item.time || ''}</span>
          <span class="history-amount">${item.amount}</span>
        </div>`;
      }).join("");

      elVirtual.innerHTML = virtualList.slice().reverse().map(item => {
        const isNeg = item.amount < 0;
        return `<div class="history-item ${isNeg ? 'neg' : ''}">
          <span class="history-time">${item.time || ''}</span>
          <span class="history-amount">${item.amount}</span>
        </div>`;
      }).join("");

      document.getElementById("crew-total-fisik").textContent = calculateTotal(fisikList);
      document.getElementById("crew-total-virtual").textContent = calculateTotal(virtualList);
    }

    function renderOwnerView() {
      const c1 = appState.sales.crew1 || { fisik: [], virtual: [] };
      const c2 = appState.sales.crew2 || { fisik: [], virtual: [] };

      document.getElementById("owner-c1-fisik").textContent = calculateTotal(c1.fisik);
      document.getElementById("owner-c1-virtual").textContent = calculateTotal(c1.virtual);
      document.getElementById("owner-c2-fisik").textContent = calculateTotal(c2.fisik);
      document.getElementById("owner-c2-virtual").textContent = calculateTotal(c2.virtual);
    }

    // MENU MANAGEMENT OWNER
    function toggleMenu(menuId) {
      const menus = ["menu-kurangi", "menu-reset", "menu-password"];
      menus.forEach(id => {
        const el = document.getElementById(id);
        if (id === menuId) {
          el.classList.toggle("hidden");
        } else {
          el.classList.add("hidden");
        }
      });
    }

    function showOwnerToast(msg, isSuccess = true) {
      const toast = document.getElementById("owner-toast");
      toast.textContent = msg;
      toast.className = "owner-toast " + (isSuccess ? "toast-ok" : "toast-err");
      toast.classList.remove("hidden");
      setTimeout(() => toast.classList.add("hidden"), 3000);
    }

    function handleDeduct() {
      const crewKey = document.getElementById("deduct-counter").value;
      const type = document.getElementById("deduct-type").value;
      const amount = Number(document.getElementById("deduct-amount").value);

      if (!amount || amount <= 0) {
        showOwnerToast("Masukkan nominal pengurangan yang valid!", false);
        return;
      }

      const currentList = appState.sales[crewKey]?.[type] || [];
      const currentTotal = calculateTotal(currentList);

      if (amount > currentTotal) {
        showOwnerToast("Pengurangan melebihi total penjualan saat ini (" + currentTotal + ")!", false);
        return;
      }

      addTransaction(crewKey, type, -amount);
      document.getElementById("deduct-amount").value = "";
      const namaKonter = crewKey === "crew1" ? "Azlan cell 1" : "Azlan cell 2";
      showOwnerToast(`Berhasil mengurangi ${amount} pada penjualan ${type} ${namaKonter}.`);
    }

    function handleReset() {
      const target = document.getElementById("reset-target").value;
      if (target === "all") {
        appState.sales.crew1 = { fisik: [], virtual: [] };
        appState.sales.crew2 = { fisik: [], virtual: [] };
        showOwnerToast("Seluruh penjualan harian Azlan cell 1 & 2 berhasil direset.");
      } else {
        appState.sales[target] = { fisik: [], virtual: [] };
        const namaKonter = target === "crew1" ? "Azlan cell 1" : "Azlan cell 2";
        showOwnerToast(`Penjualan harian ${namaKonter} berhasil direset.`);
      }
      saveData();
    }

    function handleChangePassword() {
      const account = document.getElementById("pass-account").value;
      const newPass = document.getElementById("new-password").value.trim();

      if (!newPass) {
        showOwnerToast("Password baru tidak boleh kosong!", false);
        return;
      }

      appState.passwords[account] = newPass;
      saveData();
      document.getElementById("new-password").value = "";
      showOwnerToast(`Password untuk akun ${account} berhasil diperbarui!`);
    }
  </script>
</body>
</html>

<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Azlan Cell - Pencatatan Penjualan Harian</title>
  <style>
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body { margin: 0; background: #0f172a; color: #f8fafc; padding: 16px; }
    .container { max-width: 480px; margin: 0 auto; }
    .card { background: #1e293b; border-radius: 12px; padding: 20px; margin-bottom: 16px; box-shadow: 0 4px 12px rgba(0,0,0,0.3); }
    h1, h2, h3 { margin-top: 0; }
    input, select, button { width: 100%; padding: 12px; margin-top: 8px; margin-bottom: 12px; border-radius: 8px; border: 1px solid #334155; font-size: 16px; }
    input, select { background: #0f172a; color: #fff; }
    button { background: #2563eb; color: #fff; font-weight: bold; border: none; cursor: pointer; }
    button:hover { background: #1d4ed8; }
    .btn-danger { background: #dc2626; }
    .btn-secondary { background: #475569; }
    .hidden { display: none; }
    .header-bar { display: flex; justify-content: space-between; align-items: center; margin-bottom: 16px; }
    .header-bar button { width: auto; padding: 8px 14px; margin: 0; font-size: 14px; }
    .stat-box { background: #0f172a; padding: 14px; border-radius: 8px; margin-bottom: 10px; border: 1px solid #334155; }
    .stat-title { font-size: 13px; color: #94a3b8; }
    .stat-val { font-size: 24px; font-weight: bold; color: #38bdf8; margin-top: 4px; }
    .error-msg { color: #f87171; font-size: 14px; margin-bottom: 10px; }
    .status-badge { font-size: 12px; color: #4ade80; text-align: center; margin-top: 8px; }
    .tab-btns { display: flex; gap: 6px; margin-bottom: 12px; }
    .tab-btns button { font-size: 13px; padding: 10px 6px; margin: 0; }
  </style>
</head>
<body>
<div class="container">

  <!-- HALAMAN LOGIN -->
  <div id="login-view" class="card">
    <h1 style="text-align:center;">AZLAN CELL</h1>
    <p style="text-align:center; color:#94a3b8;">Sistem Pemantau Penjualan Harian</p>
    <div id="login-error" class="error-msg hidden">Username atau password salah!</div>
    <input type="text" id="username" placeholder="Username" />
    <input type="password" id="password" placeholder="Password" />
    <button onclick="login()">MASUK</button>
    <div id="sync-status" class="status-badge">Menghubungkan ke server...</div>
  </div>

  <!-- HALAMAN KASIR (CELL 1 / CELL 2) -->
  <div id="kasir-view" class="hidden">
    <div class="header-bar">
      <h2 id="kasir-title" style="margin:0;">Azlan cell</h2>
      <button class="btn-secondary" onclick="logout()">Keluar</button>
    </div>

    <div class="card">
      <div class="stat-title">FISIK (.)</div>
      <div class="stat-val" id="kasir-fisik-total">0</div>
      <input type="number" id="input-fisik" placeholder="Nominal penjualan fisik" />
      <button onclick="tambahPenjualan('fisik')">Simpan Fisik</button>
    </div>

    <div class="card">
      <div class="stat-title">VIRTUAL (,)</div>
      <div class="stat-val" id="kasir-virtual-total">0</div>
      <input type="number" id="input-virtual" placeholder="Nominal penjualan virtual" />
      <button onclick="tambahPenjualan('virtual')">Simpan Virtual</button>
    </div>
  </div>

  <!-- HALAMAN DASHBOARD OWNER -->
  <div id="owner-view" class="hidden">
    <div class="header-bar">
      <div>
        <h2 style="margin:0;">DASHBOARD OWNER</h2>
        <small style="color:#94a3b8;">Pantauan Penjualan Azlan Cell</small>
      </div>
      <button class="btn-secondary" onclick="logout()">Keluar</button>
    </div>

    <div class="card">
      <h3>Azlan cell 1</h3>
      <div class="stat-box">
        <div class="stat-title">Penjualan Fisik</div>
        <div class="stat-val" id="own-c1-fisik">0</div>
      </div>
      <div class="stat-box">
        <div class="stat-title">Penjualan Virtual</div>
        <div class="stat-val" id="own-c1-virtual">0</div>
      </div>
    </div>

    <div class="card">
      <h3>Azlan cell 2</h3>
      <div class="stat-box">
        <div class="stat-title">Penjualan Fisik</div>
        <div class="stat-val" id="own-c2-fisik">0</div>
      </div>
      <div class="stat-box">
        <div class="stat-title">Penjualan Virtual</div>
        <div class="stat-val" id="own-c2-virtual">0</div>
      </div>
    </div>

    <div class="tab-btns">
      <button class="btn-secondary" onclick="showTab('tab-kurang')">Kurangi Penjualan</button>
      <button class="btn-secondary" onclick="showTab('tab-reset')">Reset Harian</button>
      <button class="btn-secondary" onclick="showTab('tab-pass')">Ubah Password</button>
    </div>

    <!-- KOREKSI / KURANGI -->
    <div id="tab-kurang" class="card">
      <h3>Koreksi / Kurangi Penjualan</h3>
      <label>Pilih Konter</label>
      <select id="kurang-konter">
        <option value="cell1">Azlan cell 1</option>
        <option value="cell2">Azlan cell 2</option>
      </select>
      <label>Jenis Penjualan</label>
      <select id="kurang-jenis">
        <option value="fisik">Fisik</option>
        <option value="virtual">Virtual</option>
      </select>
      <label>Nominal Pengurangan (Angka Murni)</label>
      <input type="number" id="kurang-nominal" placeholder="Contoh: 50000" />
      <button onclick="kurangiPenjualan()">Simpan Pengurangan</button>
    </div>

    <!-- RESET HARIAN -->
    <div id="tab-reset" class="card hidden">
      <h3>Reset Penjualan Harian</h3>
      <label>Target Reset</label>
      <select id="reset-target">
        <option value="all">Semua Konter (Azlan cell 1 & 2)</option>
        <option value="cell1">Azlan cell 1 Saja</option>
        <option value="cell2">Azlan cell 2 Saja</option>
      </select>
      <button class="btn-danger" onclick="resetPenjualan()">Reset Data Penjualan Sekarang</button>
    </div>

    <!-- UBAH PASSWORD -->
    <div id="tab-pass" class="card hidden">
      <h3>Ubah Password Login</h3>
      <label>Pilih Akun</label>
      <select id="pass-akun">
        <option value="owner">Owner (owner)</option>
        <option value="crew1">Azlan cell 1 (crew1)</option>
        <option value="crew2">Azlan cell 2 (crew2)</option>
      </select>
      <label>Password Baru</label>
      <input type="text" id="pass-baru" placeholder="Masukkan password baru" />
      <button onclick="ubahPassword()">Perbarui Password</button>
    </div>
  </div>

</div>

<script type="module">
  import { initializeApp } from "https://gstatic.com";
  import { getDatabase, ref, onValue, set, update } from "https://gstatic.com";

  const firebaseConfig = {
    apiKey: "AIzaSyDWw8dbAJV6Yirg915B724AbHc43cQMNBw",
    authDomain: "azlan-cell-10996.firebaseapp.com",
    // GANTI BARIS DI BAWAH INI DENGAN URL REALTIME DATABASE ANDA:
    databaseURL: "https://firebasedatabase.app",
    projectId: "azlan-cell-10996",
    storageBucket: "azlan-cell-10996.firebasestorage.app",
    messagingSenderId: "25185227520",
    appId: "1:25185227520:web:b8fa80c361e5eb274259e5"
  };

  const app = initializeApp(firebaseConfig);
  const db = getDatabase(app);

  let currentUser = null;
  let liveData = {
    penjualan: {
      cell1: { fisik: 0, virtual: 0 },
      cell2: { fisik: 0, virtual: 0 }
    },
    users: {
      owner: "1234",
      crew1: "1234",
      crew2: "1234"
    }
  };

  const formatRp = (num) => Number(num || 0).toLocaleString("id-ID");

  // Sinkronisasi Realtime dari Firebase
  onValue(ref(db, "azlanCell"), (snapshot) => {
    const val = snapshot.val();
    if (!val) {
      // Inisialisasi data awal di server jika masih kosong
      set(ref(db, "azlanCell"), liveData);
    } else {
      liveData = {
        penjualan: {
          cell1: val.penjualan?.cell1 || { fisik: 0, virtual: 0 },
          cell2: val.penjualan?.cell2 || { fisik: 0, virtual: 0 }
        },
        users: val.users || { owner: "1234", crew1: "1234", crew2: "1234" }
      };
    }
    document.getElementById("sync-status").innerText = "Siap digunakan (Tersambung Online & Realtime)";
    renderTampilan();
  });

  function renderTampilan() {
    // Update layar Owner
    document.getElementById("own-c1-fisik").innerText = formatRp(liveData.penjualan.cell1.fisik);
    document.getElementById("own-c1-virtual").innerText = formatRp(liveData.penjualan.cell1.virtual);
    document.getElementById("own-c2-fisik").innerText = formatRp(liveData.penjualan.cell2.fisik);
    document.getElementById("own-c2-virtual").innerText = formatRp(liveData.penjualan.cell2.virtual);

    // Update layar Kasir aktif
    if (currentUser === "crew1") {
      document.getElementById("kasir-fisik-total").innerText = formatRp(liveData.penjualan.cell1.fisik);
      document.getElementById("kasir-virtual-total").innerText = formatRp(liveData.penjualan.cell1.virtual);
    } else if (currentUser === "crew2") {
      document.getElementById("kasir-fisik-total").innerText = formatRp(liveData.penjualan.cell2.fisik);
      document.getElementById("kasir-virtual-total").innerText = formatRp(liveData.penjualan.cell2.virtual);
    }
  }

  window.login = function() {
    const u = document.getElementById("username").value.trim().toLowerCase();
    const p = document.getElementById("password").value.trim();
    if (liveData.users[u] && liveData.users[u] === p) {
      currentUser = u;
      document.getElementById("login-error").classList.add("hidden");
      document.getElementById("login-view").classList.add("hidden");
      if (u === "owner") {
        document.getElementById("owner-view").classList.remove("hidden");
      } else {
        document.getElementById("kasir-view").classList.remove("hidden");
        document.getElementById("kasir-title").innerText = u === "crew1" ? "Azlan cell 1" : "Azlan cell 2";
      }
      renderTampilan();
    } else {

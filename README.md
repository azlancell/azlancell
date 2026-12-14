<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Azlan Cell - Online</title>
  <style>
    * { box-sizing: border-box; font-family: system-ui, sans-serif; }
    body { margin: 0; background: #0f172a; color: #f8fafc; padding: 16px; }
    .box { max-width: 460px; margin: 0 auto; background: #1e293b; border-radius: 12px; padding: 20px; margin-bottom: 14px; }
    input, select, button { width: 100%; padding: 12px; margin: 8px 0; border-radius: 8px; border: 1px solid #334155; font-size: 16px; }
    input, select { background: #0f172a; color: #fff; }
    button { background: #2563eb; color: #fff; font-weight: bold; border: none; }
    .danger { background: #dc2626; }
    .sec { background: #475569; }
    .hide { display: none; }
    .row { display: flex; justify-content: space-between; align-items: center; gap: 8px; }
    .stat { background: #0f172a; padding: 12px; border-radius: 8px; margin: 8px 0; }
    .val { font-size: 24px; font-weight: bold; color: #38bdf8; }
  </style>
  <script>
    const sdkBase = "https://www.gstatic" + ".com/firebasejs/10.7.1/";
    document.write('<script src="' + sdkBase + 'firebase-app-compat.js"><\/script>');
    document.write('<script src="' + sdkBase + 'firebase-database-compat.js"><\/script>');
  </script>
</head>
<body>
<div id="v-login" class="box">
  <h2 style="text-align:center;margin-top:0">AZLAN CELL</h2>
  <p style="text-align:center;color:#94a3b8;font-size:14px">Sistem Pencatatan Penjualan Harian</p>
  <input id="u" placeholder="Username (owner / crew1 / crew2)" />
  <input id="p" type="password" placeholder="Password" />
  <button onclick="login()">MASUK</button>
  <div id="st" style="text-align:center;font-size:12px;color:#facc15;margin-top:8px">Menghubungkan ke server...</div>
</div>

<div id="v-kasir" class="hide">
  <div class="box row">
    <h3 id="k-title" style="margin:0">Azlan cell</h3>
    <button class="sec" style="width:auto;padding:8px 14px" onclick="logout()">Keluar</button>
  </div>
  <div class="box">
    <div>FISIK (.)</div>
    <div class="val" id="k-fisik">0</div>
    <input id="in-fisik" type="number" placeholder="Nominal fisik" />
    <button onclick="tambah('fisik')">Simpan Fisik</button>
  </div>
  <div class="box">
    <div>VIRTUAL (,)</div>
    <div class="val" id="k-virtual">0</div>
    <input id="in-virtual" type="number" placeholder="Nominal virtual" />
    <button onclick="tambah('virtual')">Simpan Virtual</button>
  </div>
</div>

<div id="v-owner" class="hide">
  <div class="box row">
    <h3 style="margin:0">DASHBOARD OWNER</h3>
    <button class="sec" style="width:auto;padding:8px 14px" onclick="logout()">Keluar</button>
  </div>
  <div class="box">
    <b>Azlan cell 1</b>
    <div class="stat">Fisik: <div class="val" id="o-c1f">0</div></div>
    <div class="stat">Virtual: <div class="val" id="o-c1v">0</div></div>
  </div>
  <div class="box">
    <b>Azlan cell 2</b>
    <div class="stat">Fisik: <div class="val" id="o-c2f">0</div></div>
    <div class="stat">Virtual: <div class="val" id="o-c2v">0</div></div>
  </div>
  <div class="box">
    <b>Koreksi / Kurangi Penjualan</b>
    <select id="kr-konter"><option value="cell1">Azlan cell 1</option><option value="cell2">Azlan cell 2</option></select>
    <select id="kr-jenis"><option value="fisik">Fisik</option><option value="virtual">Virtual</option></select>
    <input id="kr-nom" type="number" placeholder="Nominal pengurangan" />
    <button onclick="kurang()">Simpan Pengurangan</button>
  </div>
  <div class="box">
    <b>Reset Penjualan Harian</b>
    <select id="rs-target"><option value="all">Semua Konter</option><option value="cell1">Azlan cell 1</option><option value="cell2">Azlan cell 2</option></select>
    <button class="danger" onclick="resetData()">Reset Sekarang</button>
  </div>
  <div class="box">
    <b>Ubah Password</b>
    <select id="pw-akun"><option value="owner">owner</option><option value="crew1">crew1</option><option value="crew2">crew2</option></select>
    <input id="pw-baru" placeholder="Password baru" />
    <button onclick="ubahPass()">Perbarui Password</button>
  </div>
</div>

<script>
  const dbHost = "https://azlan-cell-10996-default-rtdb" + ".asia-southeast1.firebasedatabase.app";
  const authHost = "azlan-cell-10996" + ".firebaseapp.com";

  firebase.initializeApp({
    apiKey: "AIzaSyDWw8dbAJV6Yirg915B724AbHc43cQMNBw",
    authDomain: authHost,
    databaseURL: dbHost,
    projectId: "azlan-cell-10996",
    storageBucket: "azlan-cell-10996.firebasestorage.app",
    messagingSenderId: "25185227520",
    appId: "1:25185227520:web:b8fa80c361e5eb274259e5"
  });
  const db = firebase.database();

  let user = null;
  let data = {
    penjualan: { cell1: { fisik: 0, virtual: 0 }, cell2: { fisik: 0, virtual: 0 } },
    users: { owner: "1234", crew1: "1234", crew2: "1234" }
  };
  const rp = (n) => Number(n || 0).toLocaleString("id-ID");

  db.ref("azlanCell").on("value", (snap) => {
    const v = snap.val();
    if (!v) db.ref("azlanCell").set(data);
    else data = {
      penjualan: { cell1: v.penjualan?.cell1 || { fisik: 0, virtual: 0 }, cell2: v.penjualan?.cell2 || { fisik: 0, virtual: 0 } },
      users: v.users || { owner: "1234", crew1: "1234", crew2: "1234" }
    };
    const stEl = document.getElementById("st");
    stEl.style.color = "#4ade80";
    stEl.innerText = "Tersambung Online & Realtime";
    render();
  });

  function render() {
    document.getElementById("o-c1f").innerText = rp(data.penjualan.cell1.fisik);
    document.getElementById("o-c1v").innerText = rp(data.penjualan.cell1.virtual);
    document.getElementById("o-c2f").innerText = rp(data.penjualan.cell2.fisik);
    document.getElementById("o-c2v").innerText = rp(data.penjualan.cell2.virtual);
    if (user === "crew1" || user === "crew2") {
      const c = user === "crew1" ? "cell1" : "cell2";
      document.getElementById("k-fisik").innerText = rp(data.penjualan[c].fisik);
      document.getElementById("k-virtual").innerText = rp(data.penjualan[c].virtual);
    }
  }

  function login() {
    const u = document.getElementById("u").value.trim().toLowerCase();
    const p = document.getElementById("p").value.trim();
    if (data.users[u] && data.users[u] === p) {
      user = u;
      document.getElementById("v-login").classList.add("hide");
      if (u === "owner") document.getElementById("v-owner").classList.remove("hide");
      else {
        document.getElementById("v-kasir").classList.remove("hide");
        document.getElementById("k-title").innerText = u === "crew1" ? "Azlan cell 1" : "Azlan cell 2";
      }
      render();
    } else alert("Username atau password salah!");
  }

  function logout() {
    user = null;
    document.getElementById("v-kasir").classList.add("hide");
    document.getElementById("v-owner").classList.add("hide");
    document.getElementById("v-login").classList.remove("hide");
  }

  function tambah(j) {
    const c = user === "crew1" ? "cell1" : "cell2";
    const el = document.getElementById("in-" + j);
    const nom = Number(el.value);
    if (nom > 0) {
      db.ref(`azlanCell/penjualan/${c}/${j}`).set((data.penjualan[c][j] || 0) + nom);
      el.value = "";
    }
  }

  function kurang() {
    const c = document.getElementById("kr-konter").value;
    const j = document.getElementById("kr-jenis").value;
    const nom = Number(document.getElementById("kr-nom").value);
    if (nom > 0) {
      db.ref(`azlanCell/penjualan/${c}/${j}`).set(Math.max(0, (data.penjualan[c][j] || 0) - nom));
      document.getElementById("kr-nom").value = "";
      alert("Berhasil dikurangi!");
    }
  }

  function resetData() {
    if (!confirm("Reset penjualan?")) return;
    const t = document.getElementById("rs-target").value;
    if (t === "all") db.ref("azlanCell/penjualan").set({ cell1: { fisik: 0, virtual: 0 }, cell2: { fisik: 0, virtual: 0 } });
    else db.ref(`azlanCell/penjualan/${t}`).set({ fisik: 0, virtual: 0 });
  }

  function ubahPass() {
    const a = document.getElementById("pw-akun").value;
    const b = document.getElementById("pw-baru").value.trim();
    if (b) { db.ref(`azlanCell/users/${a}`).set(b); document.getElementById("pw-baru").value = ""; alert("Password diganti!"); }
  }
</script>
</body>
</html>

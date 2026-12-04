<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dashboard Operasional EO Bimbel (Prototype)</title>
  <style>
    /* =========================================
       BAGIAN 1: STYLING DASAR (BISA DIUBAH)
       ========================================= */
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --border: #334155;
      --accent: #38bdf8;
      --ok: #22c55e;
      --warn: #eab308;
      --bad: #ef4444;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--text);
      padding: 16px;
      line-height: 1.5;
    }

    .container { max-width: 960px; margin: 0 auto; }

    header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 16px;
      padding-bottom: 12px;
      border-bottom: 1px solid var(--border);
    }

    header h1 { font-size: 1.25rem; }
    header p { color: var(--muted); font-size: 0.875rem; }

    /* Kartu Metrik Utama */
    .grid-kpi {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 12px;
      margin-bottom: 18px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 14px;
    }

    .card .label { font-size: 0.8rem; color: var(--muted); }
    .card .value { font-size: 1.4rem; font-weight: 700; margin-top: 4px; }
    .card .sub { font-size: 0.75rem; color: var(--accent); margin-top: 4px; }

    /* Kontrol Filter */
    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 14px;
    }

    select, input {
      background: var(--card);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 8px 10px;
      font-size: 0.875rem;
    }

    /* Tabel Data Operasional */
    .table-wrap {
      overflow-x: auto;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 10px;
    }

    table { width: 100%; border-collapse: collapse; font-size: 0.875rem; }
    th, td {
      padding: 10px 12px;
      text-align: left;
      border-bottom: 1px solid var(--border);
      white-space: nowrap;
    }

    th { color: var(--muted); font-size: 0.78rem; text-transform: uppercase; }

    .badge {
      display: inline-block;
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 0.75rem;
      font-weight: 600;
    }

    .selesai { background: rgba(34, 197, 94, 0.15); color: var(--ok); }
    .proses { background: rgba(234, 179, 8, 0.15); color: var(--warn); }
    .tertunda { background: rgba(239, 68, 68, 0.15); color: var(--bad); }

    footer {
      margin-top: 16px;
      font-size: 0.78rem;
      color: var(--muted);
    }
  </style>
</head>
<body>
  <div class="container">
    <!-- =========================================
         BAGIAN 2: JUDUL EVENT / PROGRAM
         ========================================= -->
    <header>
      <div>
        <h1 id="judul-event">EO Dashboard — Program Bootcamp &amp; Tryout</h1>
        <p id="subjudul-event">Prototype tampilan awal (dummy data) — jangan masukkan data rahasia asli</p>
      </div>
      <div id="info-update" style="font-size: 0.8rem; color: var(--muted);">Mode: Prototype</div>
    </header>

    <!-- =========================================
         BAGIAN 3: 3 KARTU METRIK UTAMA
         ========================================= -->
    <section class="grid-kpi">
      <div class="card">
        <div class="label">Total Peserta Terdaftar</div>
        <div class="value" id="kpi-peserta">0</div>
        <div class="sub" id="kpi-peserta-sub">Target awal: 100 peserta</div>
      </div>
      <div class="card">
        <div class="label">Total Budget Tercatat</div>
        <div class="value" id="kpi-budget">Rp0</div>
        <div class="sub" id="kpi-budget-sub">Rekap pengeluaran &amp; alokasi</div>
      </div>
      <div class="card">
        <div class="label">Progress Checklist EO</div>
        <div class="value" id="kpi-progress">0%</div>
        <div class="sub" id="kpi-progress-sub">Item selesai vs total item</div>
      </div>
    </section>

    <!-- Filter -->
    <div class="toolbar">
      <select id="filter-kategori">
        <option value="ALL">Semua Kategori</option>
        <option value="Peserta">Peserta</option>
        <option value="Budget">Budget</option>
        <option value="Operasional">Operasional</option>
      </select>

      <select id="filter-status">
        <option value="ALL">Semua Status</option>
        <option value="Selesai">Selesai</option>
        <option value="Proses">Proses</option>
        <option value="Tertunda">Tertunda</option>
      </select>

      <input type="text" id="cari-item" placeholder="Cari nama item / PIC..." />
    </div>

    <!-- Tabel -->
    <div class="table-wrap">
      <table>
        <thead>
          <tr>
            <th>Item / Aktivitas</th>
            <th>Kategori</th>
            <th>PIC</th>
            <th>Nominal / Jumlah</th>
            <th>Status</th>
          </tr>
        </thead>
        <tbody id="tabel-body"></tbody>
      </table>
    </div>

    <footer>
      Catatan: Data di bawah ini hanya contoh simulasi untuk uji tampilan di GitHub Pages.
    </footer>
  </div>

  <script>
    /* =========================================
       BAGIAN 4: DATA DUMMY (GANTI SESUAI KEBUTUHAN)
       ========================================= */
    const totalPesertaDummy = 84;

    const dataOperasional = [
      { item: "DP Venue & Ruang Kelas", kategori: "Budget", pic: "Keuangan", nominal: 8500000, status: "Selesai" },
      { item: "Paid Promote Akun Edukasi", kategori: "Budget", pic: "Marketing", nominal: 2400000, status: "Proses" },
      { item: "Cetak Modul & Name Tag", kategori: "Operasional", pic: "Logistik", nominal: 3100000, status: "Proses" },
      { item: "Konfirmasi Rundown & Tutor", kategori: "Operasional", pic: "Acara", nominal: 0, status: "Selesai" },
      { item: "Verifikasi Pembayaran Gelombang 2", kategori: "Peserta", pic: "Admin", nominal: 0, status: "Tertunda" }
    ];

    /* =========================================
       BAGIAN 5: LOGIKA HITUNG & TAMPIL (JANGAN DIUBAH DULU)
       ========================================= */
    const formatRupiah = (angka) =>
      new Intl.NumberFormat("id-ID", {
        style: "currency",
        currency: "IDR",
        maximumFractionDigits: 0
      }).format(angka);

    function renderKPI() {
      const totalBudget = dataOperasional
        .filter((d) => d.kategori === "Budget" || d.kategori === "Operasional")
        .reduce((acc, d) => acc + (Number(d.nominal) || 0), 0);

      const selesaiCount = dataOperasional.filter((d) => d.status === "Selesai").length;
      const persen = dataOperasional.length
        ? Math.round((selesaiCount / dataOperasional.length) * 100)
        : 0;

      document.getElementById("kpi-peserta").textContent = `${totalPesertaDummy} Org`;
      document.getElementById("kpi-budget").textContent = formatRupiah(totalBudget);
      document.getElementById("kpi-progress").textContent = `${persen}%`;
      document.getElementById("kpi-progress-sub").textContent = `${selesaiCount} dari ${dataOperasional.length} item selesai`;
    }

    function renderTabel() {
      const kat = document.getElementById("filter-kategori").value;
      const st = document.getElementById("filter-status").value;
      const q = document.getElementById("cari-item").value.trim().toLowerCase();

      const filtered = dataOperasional.filter((row) => {
        const matchKat = kat === "ALL" || row.kategori === kat;
        const matchSt = st === "ALL" || row.status === st;
        const matchQ =
          !q ||
          row.item.toLowerCase().includes(q) ||
          row.pic.toLowerCase().includes(q);
        return matchKat && matchSt && matchQ;
      });

      const tbody = document.getElementById("tabel-body");
      if (!filtered.length) {
        tbody.innerHTML = `<tr><td colspan="5" style="text-align:center; color:#94a3b8;">Tidak ada data yang cocok.</td></tr>`;
        return;
      }

      tbody.innerHTML = filtered
        .map((row) => {
          const badgeClass =
            row.status === "Selesai"
              ? "selesai"
              : row.status === "Proses"
              ? "proses"
              : "tertunda";

          const nominalTampil = row.nominal > 0 ? formatRupiah(row.nominal) : "-";

          return `
            <tr>
              <td>${row.item}</td>
              <td>${row.kategori}</td>
              <td>${row.pic}</td>
              <td>${nominalTampil}</td>
              <td><span class="badge ${badgeClass}">${row.status}</span></td>
            </tr>
          `;
        })
        .join("");
    }

    document.getElementById("filter-kategori").addEventListener("change", renderTabel);
    document.getElementById("filter-status").addEventListener("change", renderTabel);
    document.getElementById("cari-item").addEventListener("input", renderTabel);

    renderKPI();
    renderTabel();
  </script>
</body>
</html>

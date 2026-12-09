<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Admin CMS & Visual Customizer — KUA Kecamatan Lembeyan</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=Poppins:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

  <style>
    :root {
      --kua-primary: #065f46;
      --kua-secondary: #047857;
      --kua-accent: #d97706;
      --kua-bg: #f8fafc;
      --kua-text: #0f172a;
      --kua-hf: #022c22;
      --kua-font: 'Plus Jakarta Sans', sans-serif;
      --kua-font-size: 16px;
      --kua-radius: 1rem;
    }

    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
    }

    #lp-root {
      font-family: var(--kua-font);
      font-size: var(--kua-font-size);
      background-color: var(--kua-bg);
      color: var(--kua-text);
    }

    .lp-primary-bg { background-color: var(--kua-primary); }
    .lp-secondary-bg { background-color: var(--kua-secondary); }
    .lp-accent-bg { background-color: var(--kua-accent); }
    .lp-hf-bg { background-color: var(--kua-hf); }
    .lp-primary-text { color: var(--kua-primary); }
    .lp-accent-text { color: var(--kua-accent); }
    .lp-accent-border { border-color: var(--kua-accent); }
    .lp-radius { border-radius: var(--kua-radius); }

    /* Gaya Kartu Dinamis */
    .lp-card-elevated {
      background-color: #ffffff;
      box-shadow: 0 10px 25px -5px rgba(15, 23, 42, 0.08), 0 4px 10px -6px rgba(15, 23, 42, 0.05);
      border: 1px solid rgba(226, 232, 240, 0.7);
    }
    .lp-card-bordered {
      background-color: #ffffff;
      border: 2px solid #cbd5e1;
      box-shadow: none;
    }
    .lp-card-glass {
      background-color: rgba(255, 255, 255, 0.85);
      backdrop-filter: blur(10px);
      border: 1px solid rgba(255, 255, 255, 0.9);
      box-shadow: 0 4px 16px rgba(15, 23, 42, 0.06);
    }

    /* Pola Latar Hero */
    .hero-pattern-islamic {
      background-image: radial-gradient(rgba(255, 255, 255, 0.14) 1.2px, transparent 1.2px),
                        radial-gradient(rgba(251, 191, 36, 0.15) 1.2px, transparent 1.2px);
      background-size: 28px 28px;
      background-position: 0 0, 14px 14px;
    }
    .hero-pattern-gradient {
      background-image: linear-gradient(135deg, rgba(255,255,255,0.08) 0%, rgba(0,0,0,0.22) 100%);
    }

    /* Ticker Marquee */
    @keyframes marqueeScroll {
      0% { transform: translateX(0%); }
      100% { transform: translateX(-50%); }
    }
    .lp-marquee {
      display: inline-flex;
      white-space: nowrap;
      animation: marqueeScroll var(--ticker-speed, 30s) linear infinite;
    }
    .lp-marquee:hover {
      animation-play-state: paused;
    }

    ::-webkit-scrollbar { width: 7px; height: 7px; }
    ::-webkit-scrollbar-track { background: #f1f5f9; }
    ::-webkit-scrollbar-thumb { background: #94a3b8; border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: #64748b; }
  </style>
</head>
<body class="bg-slate-100 text-slate-800 antialiased overflow-x-hidden">

  <!-- TOAST CONTAINER -->
  <div id="toast-box" class="fixed bottom-5 right-5 z-[100] flex flex-col gap-2 pointer-events-none"></div>

  <!-- ==================== 1. LAYAR LOGIN ADMIN ==================== -->
  <div id="login-view" class="min-h-screen flex items-center justify-center p-4 bg-gradient-to-br from-emerald-950 via-emerald-900 to-slate-900">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-8 shadow-2xl border border-amber-400/40 space-y-5">
      <div class="text-center space-y-2">
        <div class="w-16 h-16 mx-auto rounded-2xl bg-gradient-to-br from-emerald-800 to-emerald-600 text-amber-300 flex items-center justify-center text-3xl shadow-lg border-2 border-amber-400/60">
          <i class="fa-solid fa-mosque"></i>
        </div>
        <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-amber-100 text-amber-900 text-[11px] font-extrabold uppercase tracking-wider">
          <i class="fa-solid fa-shield-halved text-amber-600"></i> Kementerian Agama RI
        </span>
        <h1 class="text-xl sm:text-2xl font-extrabold text-emerald-950">Admin CMS KUA Lembeyan</h1>
        <p class="text-xs text-slate-500">Visual Page Customizer & Pengelola Konten<br/>kualembeyan-magetan.vercel.app</p>
      </div>

      <form onsubmit="submitLogin(event)" class="space-y-3.5">
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">Username Administrator</label>
          <input type="text" id="login-user" value="admin" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-600" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">Kata Sandi</label>
          <input type="password" id="login-pass" value="lembeyan2026" required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-600" />
        </div>
        <p id="login-err" class="hidden text-xs font-bold text-red-600 bg-red-50 border border-red-200 p-2.5 rounded-xl"></p>
        <button type="submit" class="w-full py-3 rounded-xl bg-emerald-800 hover:bg-emerald-900 text-white font-extrabold text-sm shadow-md transition flex items-center justify-center gap-2">
          <i class="fa-solid fa-right-to-bracket text-amber-300"></i>
          <span>Masuk ke Studio Admin</span>
        </button>
      </form>

      <div class="pt-3 border-t border-slate-100 space-y-2">
        <button onclick="quickDemoLogin()" class="w-full py-2.5 px-4 rounded-xl bg-gradient-to-r from-amber-400 to-amber-500 hover:from-amber-300 hover:to-amber-400 text-emerald-950 font-extrabold text-xs shadow-xs flex items-center justify-center gap-2 transition">
          <i class="fa-solid fa-bolt"></i>
          <span>Masuk Cepat Demo (Otomatis)</span>
        </button>
        <p class="text-[11px] text-center text-slate-400">
          Akun bawaan: <strong>admin</strong> / <strong>lembeyan2026</strong>
        </p>
      </div>
    </div>
  </div>

  <!-- ==================== 2. WORKSPACE UTAMA CMS ==================== -->
  <div id="cms-view" class="hidden flex-col h-screen overflow-hidden">

    <!-- TOPBAR ADMIN -->
    <header class="bg-slate-900 text-white px-3 sm:px-5 py-2.5 border-b border-slate-700 flex flex-wrap items-center justify-between gap-2 shrink-0 z-40">
      <!-- Brand & Status Autosave -->
      <div class="flex items-center gap-2.5">
        <div class="w-8 h-8 rounded-xl bg-emerald-600 text-amber-300 flex items-center justify-center font-bold text-sm shadow-xs">
          <i class="fa-solid fa-mosque"></i>
        </div>
        <div>
          <div class="flex items-center gap-2">
            <span class="font-extrabold text-xs sm:text-sm tracking-tight">KUA Lembeyan CMS</span>
            <span id="autosave-status" class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[10px] font-bold bg-emerald-500/20 text-emerald-300 border border-emerald-500/30">
              <span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span> Tersimpan Otomatis
            </span>
          </div>
          <p class="text-[10px] text-slate-400 hidden sm:block">Visual Customizer • kualembeyan-magetan.vercel.app</p>
        </div>
      </div>

      <!-- Tombol Mode Tampilan -->
      <div class="flex items-center gap-1 bg-slate-800 p-1 rounded-xl border border-slate-700">
        <button onclick="setViewMode('editor')" id="vbtn-editor" class="px-2.5 sm:px-3 py-1.5 rounded-lg text-xs font-bold bg-emerald-600 text-white flex items-center gap-1.5 transition">
          <i class="fa-solid fa-pen-to-square"></i>
          <span>Editor Saja</span>
        </button>
        <button onclick="setViewMode('split')" id="vbtn-split" class="hidden lg:inline-flex px-3 py-1.5 rounded-lg text-xs font-bold text-slate-300 hover:text-white items-center gap-1.5 transition">
          <i class="fa-solid fa-table-columns"></i>
          <span>Split-View Live Preview</span>
        </button>
        <button onclick="setViewMode('full')" id="vbtn-full" class="px-2.5 sm:px-3 py-1.5 rounded-lg text-xs font-bold text-slate-300 hover:text-white flex items-center gap-1.5 transition">
          <i class="fa-solid fa-eye"></i>
          <span>Full Preview</span>
        </button>
      </div>

      <!-- Tombol Ekspor / Unduh index.html / Reset / Logout -->
      <div class="flex items-center gap-1.5">
        <button onclick="downloadStandaloneIndexHtml()" class="px-3 py-1.5 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 font-extrabold text-xs shadow-sm flex items-center gap-1.5 transition" title="Unduh file index.html lengkap siap deploy ke Vercel">
          <i class="fa-solid fa-file-code"></i>
          <span class="hidden sm:inline">Unduh index.html Terupdate</span>
          <span class="sm:hidden">index.html</span>
        </button>

        <button onclick="exportJsonConfig()" class="px-2.5 py-1.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-600 text-xs font-bold flex items-center gap-1 transition" title="Export JSON">
          <i class="fa-solid fa-download"></i>
          <span class="hidden md:inline">Export JSON</span>
        </button>

        <label class="cursor-pointer px-2.5 py-1.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-600 text-xs font-bold flex items-center gap-1 transition" title="Import JSON">
          <i class="fa-solid fa-upload"></i>
          <span class="hidden md:inline">Import JSON</span>
          <input type="file" accept=".json" onchange="importJsonConfig(event)" class="hidden" />
        </label>

        <button onclick="openResetModal()" class="px-2.5 py-1.5 rounded-xl bg-red-950/60 hover:bg-red-700 text-red-300 hover:text-white border border-red-800/60 text-xs font-bold transition" title="Reset Default">
          <i class="fa-solid fa-rotate-left"></i>
        </button>

        <button onclick="logoutCms()" class="px-2.5 py-1.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300 text-xs font-bold transition" title="Keluar">
          <i class="fa-solid fa-right-from-bracket"></i>
        </button>
      </div>
    </header>

    <!-- BODY WORKSPACE: SIDEBAR + EDITOR + LIVE PREVIEW -->
    <div class="flex-1 flex overflow-hidden">

      <!-- EDITOR AREA (Sidebar + Form) -->
      <div id="editor-pane" class="flex-1 flex flex-col lg:flex-row overflow-hidden bg-slate-100">
        <!-- Sidebar 9 Modul -->
        <aside class="w-full lg:w-64 bg-white border-b lg:border-b-0 lg:border-r border-slate-200 shrink-0 overflow-x-auto lg:overflow-y-auto p-2.5 sm:p-3">
          <div class="text-[10px] font-extrabold uppercase tracking-wider text-slate-400 px-3 mb-2 hidden lg:block">
            9 Modul Pengaturan Website
          </div>
          <nav id="sidebar-nav" class="flex lg:flex-col gap-1 min-w-max lg:min-w-0"></nav>
        </aside>

        <!-- Form Workspace -->
        <main class="flex-1 overflow-y-auto p-4 sm:p-6">
          <div class="max-w-3xl mx-auto space-y-5 pb-16">
            <!-- Banner Judul Modul & Tombol Simpan -->
            <div class="bg-white rounded-2xl p-4 sm:p-5 border border-slate-200 shadow-2xs flex flex-wrap items-center justify-between gap-3">
              <div>
                <h2 id="module-title" class="text-base sm:text-lg font-extrabold text-slate-900">Modul Pengaturan</h2>
                <p id="module-desc" class="text-xs text-slate-500">Deskripsi modul pengaturan.</p>
              </div>
              <button onclick="manualSaveAndApply()" class="px-4 py-2.5 rounded-xl bg-emerald-800 hover:bg-emerald-900 text-white font-bold text-xs shadow-sm flex items-center gap-2 transition">
                <i class="fa-solid fa-floppy-disk text-amber-300"></i>
                <span>Simpan & Terapkan ke Preview</span>
              </button>
            </div>

            <!-- Form Konten Dinamis -->
            <div id="module-form-container" class="space-y-4"></div>
          </div>
        </main>
      </div>

      <!-- LIVE PREVIEW PANE -->
      <div id="preview-pane" class="hidden flex-1 overflow-y-auto bg-white border-l-2 border-slate-300 relative">
        <div id="lp-root"></div>
      </div>

    </div>
  </div>

  <!-- MODAL KONFIRMASI RESET DEFAULT -->
  <div id="reset-modal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-sm w-full p-6 shadow-2xl border border-slate-200 text-center space-y-4">
      <div class="w-12 h-12 mx-auto rounded-2xl bg-red-100 text-red-600 flex items-center justify-center text-xl">
        <i class="fa-solid fa-triangle-exclamation"></i>
      </div>
      <h3 class="text-lg font-extrabold text-slate-900">Reset Semua Pengaturan?</h3>
      <p class="text-xs text-slate-600 leading-relaxed">
        Semua perubahan warna, urutan section, profil petugas, statistik, dan konten akan dikembalikan ke setelan awal KUA Kecamatan Lembeyan.
      </p>
      <div class="flex gap-2 pt-2">
        <button onclick="closeResetModal()" class="flex-1 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-xs">Batal</button>
        <button onclick="confirmResetDefault()" class="flex-1 py-2.5 rounded-xl bg-red-600 hover:bg-red-700 text-white font-bold text-xs">Ya, Reset Default</button>
      </div>
    </div>
  </div>

  <!-- MODAL PERSYARATAN LAYANAN DI PREVIEW -->
  <div id="lp-detail-modal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-lg w-full p-6 shadow-2xl border border-slate-200 relative space-y-4">
      <button onclick="closeLpDetailModal()" class="absolute top-4 right-4 w-9 h-9 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-600 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <span class="inline-block px-3 py-1 rounded-full bg-emerald-100 text-emerald-800 text-xs font-bold">Standar Pelayanan KUA Lembeyan</span>
      <h3 id="lp-modal-title" class="text-xl font-extrabold text-slate-900">Judul Layanan</h3>
      <div id="lp-modal-content" class="text-xs sm:text-sm text-slate-600 bg-slate-50 p-4 rounded-2xl border border-slate-200 whitespace-pre-line leading-relaxed max-h-[55vh] overflow-y-auto"></div>
      <div class="flex justify-end gap-2 pt-2">
        <button onclick="closeLpDetailModal()" class="px-4 py-2 rounded-xl bg-slate-100 text-slate-700 font-bold text-xs">Tutup</button>
        <a id="lp-modal-wa" href="#" target="_blank" rel="noopener noreferrer" class="px-4 py-2 rounded-xl lp-primary-bg text-white font-bold text-xs flex items-center gap-1.5">
          <i class="fa-brands fa-whatsapp"></i> Tanya Petugas via WA
        </a>
      </div>
    </div>
  </div>

  <!-- ==================== JAVASCRIPT CMS ENGINE ==================== -->
  <script>
    const CONFIG_KEY = 'kua_lembeyan_site_config';
    const SESSION_KEY = 'kua_lembeyan_cms_logged_in';

    // DATA KONFIGURASI DEFAULT LENGKAP
    const DEFAULT_SITE_CONFIG = {
      account: {
        username: 'admin',
        password: 'lembeyan2026'
      },
      theme: {
        primaryColor: '#065f46',
        secondaryColor: '#047857',
        accentColor: '#d97706',
        bgColor: '#f8fafc',
        textColor: '#0f172a',
        headerFooterColor: '#022c22',
        fontFamily: "'Plus Jakarta Sans', sans-serif",
        baseFontSize: '16px',
        borderRadius: '1rem',
        cardStyle: 'elevated', // elevated | bordered | glass
        heroPattern: 'islamic', // islamic | gradient | minimal
        sectionsOrder: [
          { id: 'ticker', name: 'Ticker Pengumuman Berjalan', visible: true },
          { id: 'quickBar', name: 'Quick Shortcut Bar', visible: true },
          { id: 'hero', name: 'Hero & 4 Kartu Layanan Utama', visible: true },
          { id: 'petugas', name: 'Profil Petugas KUA', visible: true },
          { id: 'statistik', name: 'Statistik Pernikahan & Grafik', visible: true },
          { id: 'mandiri', name: 'Layanan Mandiri (Konsultasi/Zakat/Waris/Wakaf)', visible: true },
          { id: 'materi', name: 'Materi Bimwin & Arsip Digital', visible: true },
          { id: 'testimoni', name: 'Testimoni Masyarakat', visible: true },
          { id: 'kontak', name: 'Info Kantor & Peta Lokasi', visible: true },
          { id: 'footer', name: 'Footer & 9 Daftar Layanan', visible: true }
        ]
      },
      identity: {
        logoUrl: '',
        instansiTitle: 'KUA Kecamatan Lembeyan',
        instansiSubtitle: 'Kabupaten Magetan • Kementerian Agama RI',
        officialBadge: 'Resmi — Kementerian Agama RI',
        tickerEnabled: true,
        tickerSpeed: 30,
        tickers: [
          { text: 'Selamat datang di website resmi KUA Kecamatan Lembeyan, Kabupaten Magetan', active: true },
          { text: 'Pendaftaran nikah online melalui SIMKAH Web (simkah4.kemenag.go.id)', active: true },
          { text: 'Jam operasional pelayanan: Senin–Jumat pukul 07.30 – 16.00 WIB', active: true },
          { text: 'Layanan konsultasi & pengaduan resmi WhatsApp: 0851-9662-7113', active: true }
        ],
        navMenus: [
          { label: 'Beranda', href: '#sec-hero' },
          { label: 'Petugas', href: '#sec-petugas' },
          { label: 'Statistik', href: '#sec-statistik' },
          { label: 'Konsultasi', href: '#sec-mandiri' },
          { label: 'Zakat & Wakaf', href: '#sec-mandiri' },
          { label: 'Arsip & Materi', href: '#sec-materi' },
          { label: 'Kontak', href: '#sec-kontak' }
        ],
        quickShortcuts: [
          { icon: '💍', label: 'Daftar Nikah (SIMKAH)', href: 'https://simkah4.kemenag.go.id/' },
          { icon: '🧮', label: 'Kalkulator Zakat & Waris', href: '#sec-mandiri' },
          { icon: '📂', label: 'Formulir N1–N6', href: '#sec-materi' },
          { icon: '📜', label: 'Legalisasi Buku Nikah', href: '#sec-footer' }
        ]
      },
      hero: {
        greeting: 'Selamat Datang di Portal Layanan Digital',
        title: 'KUA Kecamatan Lembeyan',
        description: 'Melayani masyarakat Kecamatan Lembeyan, Kabupaten Magetan dengan sepenuh hati dalam pencatatan pernikahan, bimbingan keluarga sakinah, konsultasi keagamaan, serta pengelolaan zakat dan wakaf yang transparan.',
        cta1Text: 'Konsultasi Sekarang',
        cta1Href: '#sec-mandiri',
        cta2Text: 'Lihat Layanan',
        cta2Href: '#hero-cards-grid',
        statusBadge: 'Layanan Aktif • Senin–Jumat (07:30–16:00 WIB)',
        cards: [
          {
            icon: '💍',
            title: 'Pencatatan Nikah',
            subtitle: 'Pendaftaran kehendak nikah di kantor KUA (Rp 0) maupun bedol melalui SIMKAH Web.',
            requirements: '1. Surat Pengantar Nikah (Model N1) dari Desa/Kelurahan.\n2. Permohonan Kehendak Nikah (N2) & Persetujuan Mempelai (N4).\n3. Fotokopi KTP, KK, Akta Kelahiran/Ijazah Catin.\n4. Fotokopi KTP Wali Nikah & 2 orang saksi.\n5. Pas foto latar biru 2x3 (4 lembar) & 4x6 (2 lembar).\n6. Pendaftaran minimal 10 hari kerja sebelum akad via SIMKAH.'
          },
          {
            icon: '🤝',
            title: 'Bimbingan Pra Nikah',
            subtitle: 'Pembekalan calon pengantin (Bimwin) menuju keluarga sakinah, mawaddah, warahmah.',
            requirements: '1. Terdaftar sebagai calon pengantin di SIMKAH KUA Kec. Lembeyan.\n2. Mengikuti sesi Bimbingan Perkawinan (Bimwin) bersama Penghulu & Penyuluh Agama.\n3. Melampirkan surat keterangan kesehatan catin dari Puskesmas Lembeyan.\n4. Mendapatkan Sertifikat Bimwin setelah selesai.'
          },
          {
            icon: '📜',
            title: 'Legalisasi Dokumen',
            subtitle: 'Pengesahan salinan Kutipan Akta Nikah, duplikat buku nikah, dan rekomendasi nikah.',
            requirements: '1. Membawa Kutipan Akta Nikah (Buku Nikah) asli.\n2. Fotokopi Buku Nikah yang akan dilegalisasi (maks. 5 lembar).\n3. Fotokopi KTP pemohon.\n4. Untuk duplikat buku nikah hilang, lampirkan Surat Keterangan Kehilangan dari Kepolisian & pengantar Desa.'
          },
          {
            icon: '🕌',
            title: 'Konsultasi Agama',
            subtitle: 'Bimbingan keluarga sakinah, hukum waris, zakat, ikrar wakaf (AIW), & kemasjidan.',
            requirements: '1. Konsultasi Keluarga Sakinah dilayani gratis oleh Penyuluh Agama Islam.\n2. Pembuatan Akta Ikrar Wakaf (AIW) dilayani Kepala KUA selaku PPAIW dengan berkas SHM/Letter C asli, KTP Wakif, Nazhir, dan 2 saksi.'
          }
        ]
      },
      petugas: [
        {
          nama: "H. Muhammad Syafi'i, S.Ag., M.H.",
          jabatan: "Kepala KUA & PPAIW",
          nip: "NIP. 19740512 200003 1 002",
          tugas: "Pimpinan KUA, Penghulu Madya, & Pejabat Pembuat Akta Ikrar Wakaf",
          fotoUrl: "",
          visible: true
        },
        {
          nama: "Ahmad Fauzan, S.H.I.",
          jabatan: "Penghulu Ahli Muda",
          nip: "NIP. 19830918 200901 1 005",
          tugas: "Pemeriksaan Berkas Nikah, Pencatatan Akad Nikah & Bimbingan Catin",
          fotoUrl: "",
          visible: true
        },
        {
          nama: "Siti Nurjanah, S.Sos.I.",
          jabatan: "Penyuluh Agama Islam",
          nip: "NIP. 19861104 201101 2 008",
          tugas: "Bimbingan Keluarga Sakinah, Pembinaan Majelis Taklim & Konsultasi",
          fotoUrl: "",
          visible: true
        },
        {
          nama: "Dwi Prasetyo, S.Kom.",
          jabatan: "Staf Administrasi & SIMKAH",
          nip: "NIP. 19920421 201903 1 004",
          tugas: "Layanan Front Office, Verifikasi SIMKAH Web, & Legalisasi Dokumen",
          fotoUrl: "",
          visible: true
        }
      ],
      statistik: {
        selectedYear: '2026',
        summary: {
          totalNikah: 248,
          rataBulan: '20,7',
          rujuk: 4,
          pesertaBimwin: 496,
          ikm: '98,4%'
        },
        years: {
          '2024': {
            nikah: [22, 18, 12, 31, 28, 25, 24, 21, 23, 24, 22, 24],
            rujukCerai: [1, 0, 1, 1, 1, 0, 1, 0, 1, 0, 1, 0]
          },
          '2025': {
            nikah: [20, 17, 10, 30, 27, 24, 23, 20, 22, 23, 22, 23],
            rujukCerai: [0, 1, 0, 1, 0, 1, 0, 1, 0, 1, 0, 0]
          },
          '2026': {
            nikah: [19, 16, 11, 29, 25, 22, 21, 19, 21, 22, 21, 22],
            rujukCerai: [1, 0, 0, 1, 0, 1, 0, 0, 1, 0, 0, 0]
          }
        }
      },
      mandiri: {
        waNumber: '6285196627113',
        topics: [
          'Pendaftaran & Syarat Pernikahan',
          'Rekomendasi / Pindah Nikah',
          'Duplikat / Legalisasi Buku Nikah',
          'Konsultasi Keluarga Sakinah',
          'Zakat & Akta Ikrar Wakaf (AIW)',
          'Konsultasi Hukum Waris Islam'
        ],
        waTemplate: "Assalamu'alaikum Wr. Wb. Admin KUA Kecamatan Lembeyan.\n\nSaya ingin berkonsultasi:\n• Nama: {nama}\n• Desa/Kelurahan: {desa}\n• Topik: {topik}\n• Uraian: {pesan}\n\nTerima kasih.",
        goldPricePerGram: 1450000,
        wakafTitle: 'Prosedur Pembuatan Akta Ikrar Wakaf (AIW)',
        wakafDesc: 'Kepala KUA Kecamatan Lembeyan bertindak sebagai Pejabat Pembuat Akta Ikrar Wakaf (PPAIW) untuk pengamanan aset tanah wakaf masjid, mushola, madrasah, maupun pemakaman umum.',
        wakafSteps: [
          'Fotokopi KTP & KK Wakif (pemberi wakaf), Nazhir (pengelola), dan 2 orang saksi.',
          'Sertifikat Hak Milik (SHM) asli atau Letter C / SPPT PBB terakhir yang sah.',
          'Surat Keterangan Tidak Sengketa dari Kepala Desa/Kelurahan setempat.',
          'Pengucapan ikrar wakaf di hadapan PPAIW KUA Lembeyan untuk penerbitan AIW & sertifikasi BPN.'
        ]
      },
      materi: [
        {
          kategori: 'Arsip Digital',
          judul: 'Formulir Model N1 – N6 Pendaftaran Nikah',
          deskripsi: 'Paket format pengantar nikah dari Kelurahan/Desa, permohonan kehendak nikah, dan persetujuan mempelai.',
          meta: 'PDF / DOCX • 420 KB',
          url: 'https://simkah4.kemenag.go.id/'
        },
        {
          kategori: 'Modul PDF',
          judul: 'Modul Fondasi Keluarga Sakinah (Bimwin)',
          deskripsi: 'Buku pegangan resmi Kementerian Agama RI bagi calon pengantin untuk membangun ketahanan keluarga.',
          meta: 'Modul PDF • 2,4 MB',
          url: 'https://bimasislam.kemenag.go.id/'
        },
        {
          kategori: 'Video',
          judul: 'Video Panduan Pendaftaran Nikah via SIMKAH',
          deskripsi: 'Tutorial langkah demi langkah membuat akun, memilih jadwal akad di KUA Lembeyan, dan cetak bukti daftar.',
          meta: 'Video • 06:45 Menit',
          url: 'https://simkah4.kemenag.go.id/'
        }
      ],
      testimoni: [
        {
          nama: 'Rizky Febrian & Nisa',
          desa: 'Kel. Lembeyan Kulon',
          layanan: 'Pencatatan Nikah',
          rating: 5,
          isi: 'Pelayanan pendaftaran nikah di KUA Lembeyan sangat cepat dan transparan. Petugas membantu mengarahkan input SIMKAH dengan sabar hingga buku nikah terbit tepat waktu.'
        },
        {
          nama: 'Siti Aisyah',
          desa: 'Desa Lembeyan Wetan',
          layanan: 'Bimbingan Pra Nikah',
          rating: 5,
          isi: 'Materi Bimbingan Perkawinan (Bimwin) sangat bermanfaat bagi kami pasangan muda. Penyampaian dari penghulu dan penyuluh mudah dipahami dan aplikatif.'
        },
        {
          nama: 'H. Mulyono',
          desa: 'Desa Tunggur',
          layanan: 'Akta Ikrar Wakaf',
          rating: 5,
          isi: 'Pengurusan Akta Ikrar Wakaf untuk mushola di desa kami dilayani dengan sangat tertib dan jelas alurnya. Terima kasih KUA Kecamatan Lembeyan.'
        }
      ],
      footerServices: [
        {
          title: 'Persyaratan Pernikahan',
          detail: '1. Surat Pengantar Nikah (Model N1) dari Desa/Kelurahan.\n2. Permohonan Kehendak Nikah (N2) & Persetujuan Mempelai (N4).\n3. Fotokopi KTP, KK, Akta Kelahiran/Ijazah Catin.\n4. Fotokopi KTP Wali Nikah & 2 saksi.\n5. Pas foto biru 2x3 (4 lbr) dan 4x6 (2 lbr).'
        },
        {
          title: 'Rekomendasi / Pindah Nikah',
          detail: '1. Surat Pengantar Nikah (Model N1) dari Desa/Kelurahan di Kec. Lembeyan.\n2. Fotokopi KTP dan KK pemohon.\n3. Fotokopi KTP calon pasangan & alamat KUA tujuan nikah.'
        },
        {
          title: 'Duplikat Buku Nikah',
          detail: '1. Surat Keterangan Kehilangan dari Kepolisian (jika hilang) atau buku nikah fisik yang rusak.\n2. Surat pengantar Desa/Kelurahan.\n3. Fotokopi KTP & KK suami istri serta pas foto 2x3 latar biru (2 lbr).'
        },
        {
          title: 'Legalisasi Buku Nikah',
          detail: '1. Membawa Kutipan Akta Nikah (Buku Nikah) asli.\n2. Fotokopi Buku Nikah yang akan dilegalisasi.\n3. Fotokopi KTP pemohon.'
        },
        {
          title: 'Taukil Wali Bilkitabah',
          detail: '1. Wali nikah berhalangan hadir langsung karena jarak jauh/uzur syar\'i.\n2. Surat pernyataan Taukil Wali ditandatangani wali di hadapan Kepala KUA domisili wali dengan 2 saksi.'
        },
        {
          title: 'Perubahan Data Buku Nikah',
          detail: '1. Kutipan Akta Nikah asli suami & istri.\n2. Fotokopi KTP & KK terbaru dari Disdukcapil.\n3. Putusan Pengadilan Agama (jika perubahan identitas substansial) atau Akta Kelahiran/Ijazah.'
        },
        {
          title: 'Pencatatan Perjanjian Perkawinan',
          detail: '1. Akta Perjanjian Perkawinan yang dibuat oleh Notaris.\n2. Kutipan Akta Nikah asli suami & istri.\n3. Fotokopi KTP dan KK kedua belah pihak.'
        },
        {
          title: 'Pendaftaran Bukti Nikah di Luar Negeri',
          detail: '1. Bukti perkawinan negara setempat yang diterjemahkan resmi ke Bahasa Indonesia.\n2. Surat Keterangan dari KBRI/KJRI setempat.\n3. Fotokopi Paspor, KTP, dan KK WNI.'
        },
        {
          title: 'Itsbat Nikah',
          detail: '1. Salinan Penetapan Itsbat Nikah berkekuatan hukum tetap dari Pengadilan Agama Magetan.\n2. Fotokopi KTP & KK suami istri.\n3. Pas foto 2x3 latar biru (3 lbr).'
        }
      ],
      office: {
        address: 'Setugu I, Lembeyan Kulon, Kecamatan Lembeyan, Kabupaten Magetan, Jawa Timur 63372',
        phoneWa: '085196627113',
        email: 'kualembeyan.magetan@kemenag.go.id',
        hours: 'Senin – Jumat, 07:30 – 16:00 WIB',
        mapsEmbedUrl: 'https://www.google.com/maps?q=Setugu+I,+Lembeyan+Kulon,+Kecamatan+Lembeyan,+Kabupaten+Magetan,+Jawa+Timur+63372&output=embed',
        kemenagUrl: 'https://kemenag.go.id/',
        simkahUrl: 'https://simkah4.kemenag.go.id/',
        instagramUrl: 'https://instagram.com',
        facebookUrl: 'https://facebook.com',
        youtubeUrl: 'https://youtube.com',
        copyright: '© 2026 KUA Kecamatan Lembeyan, Kabupaten Magetan — Kementerian Agama RI.'
      }
    };

    let siteConfig = loadSiteConfig();
    let activeModuleId = 'theme';
    let currentViewMode = 'split'; // 'editor' | 'split' | 'full'
    let lpChart = null;
    let lpMateriFilter = 'Semua';

    function loadSiteConfig() {
      try {
        const raw = localStorage.getItem(CONFIG_KEY);
        if (raw) {
          return mergeDeep(structuredClone(DEFAULT_SITE_CONFIG), JSON.parse(raw));
        }
      } catch (err) {
        console.error('Error membaca localStorage:', err);
      }
      return structuredClone(DEFAULT_SITE_CONFIG);
    }

    function mergeDeep(target, source) {
      for (const k in source) {
        if (source[k] && typeof source[k] === 'object' && !Array.isArray(source[k])) {
          if (!target[k]) target[k] = {};
          mergeDeep(target[k], source[k]);
        } else {
          target[k] = source[k];
        }
      }
      return target;
    }

    function saveSiteConfig(notify = false) {
      try {
        localStorage.setItem(CONFIG_KEY, JSON.stringify(siteConfig));
        applyCssTheme();
        renderLandingPreview();
        const badge = document.getElementById('autosave-status');
        if (badge) {
          const now = new Date().toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit', second: '2-digit' });
          badge.innerHTML = `<span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span> Tersimpan (${now})`;
        }
        if (notify) {
          showToast('Pengaturan tersimpan & diterapkan ke Live Preview!');
        }
      } catch (err) {
        showToast('Gagal menyimpan: ukuran gambar terlalu besar untuk localStorage.', 'error');
      }
    }

    function manualSaveAndApply() {
      saveSiteConfig(true);
    }

    function showToast(msg, type = 'success') {
      const box = document.getElementById('toast-box');
      const el = document.createElement('div');
      el.className = `${type === 'error' ? 'bg-red-700' : 'bg-emerald-800'} text-white px-4 py-3 rounded-2xl shadow-xl text-xs font-bold flex items-center gap-2 border border-white/20 transition-all`;
      el.innerHTML = `<i class="fa-solid ${type === 'error' ? 'fa-circle-exclamation' : 'fa-circle-check'} text-amber-300"></i><span>${msg}</span>`;
      box.appendChild(el);
      setTimeout(() => {
        el.style.opacity = '0';
        setTimeout(() => el.remove(), 300);
      }, 2800);
    }

    function applyCssTheme() {
      const t = siteConfig.theme;
      const root = document.documentElement;
      root.style.setProperty('--kua-primary', t.primaryColor);
      root.style.setProperty('--kua-secondary', t.secondaryColor);
      root.style.setProperty('--kua-accent', t.accentColor);
      root.style.setProperty('--kua-bg', t.bgColor);
      root.style.setProperty('--kua-text', t.textColor);
      root.style.setProperty('--kua-hf', t.headerFooterColor);
      root.style.setProperty('--kua-font', t.fontFamily);
      root.style.setProperty('--kua-font-size', t.baseFontSize);
      root.style.setProperty('--kua-radius', t.borderRadius);
      root.style.setProperty('--ticker-speed', `${siteConfig.identity.tickerSpeed}s`);
    }

    // ==================== LOGIN & SESSION ====================
    function submitLogin(e) {
      e.preventDefault();
      const u = document.getElementById('login-user').value.trim();
      const p = document.getElementById('login-pass').value.trim();
      const err = document.getElementById('login-err');
      if (u === siteConfig.account.username && p === siteConfig.account.password) {
        sessionStorage.setItem(SESSION_KEY, '1');
        err.classList.add('hidden');
        enterCms();
        showToast('Berhasil masuk ke Studio Admin KUA Lembeyan!');
      } else {
        err.textContent = 'Username atau kata sandi salah!';
        err.classList.remove('hidden');
      }
    }

    function quickDemoLogin() {
      document.getElementById('login-user').value = siteConfig.account.username;
      document.getElementById('login-pass').value = siteConfig.account.password;
      sessionStorage.setItem(SESSION_KEY, '1');
      enterCms();
      showToast('Masuk cepat berhasil sebagai Admin Demo.');
    }

    function logoutCms() {
      sessionStorage.removeItem(SESSION_KEY);
      document.getElementById('cms-view').classList.add('hidden');
      document.getElementById('cms-view').classList.remove('flex');
      document.getElementById('login-view').classList.remove('hidden');
    }

    function enterCms() {
      document.getElementById('login-view').classList.add('hidden');
      document.getElementById('cms-view').classList.remove('hidden');
      document.getElementById('cms-view').classList.add('flex');
      renderSidebar();
      renderModuleForm();
      // Default ke Split-View di layar besar, Editor Saja di layar kecil
      if (window.innerWidth >= 1024) {
        setViewMode('split');
      } else {
        setViewMode('editor');
      }
    }

    // ==================== VIEW MODE SWITCHER ====================
    function setViewMode(mode) {
      currentViewMode = mode;
      const editorPane = document.getElementById('editor-pane');
      const previewPane = document.getElementById('preview-pane');

      const activeBtn = 'px-2.5 sm:px-3 py-1.5 rounded-lg text-xs font-bold bg-emerald-600 text-white flex items-center gap-1.5 transition';
      const normalBtn = 'px-2.5 sm:px-3 py-1.5 rounded-lg text-xs font-bold text-slate-300 hover:text-white flex items-center gap-1.5 transition';

      document.getElementById('vbtn-editor').className = mode === 'editor' ? activeBtn : normalBtn;
      document.getElementById('vbtn-split').className = mode === 'split'
        ? 'hidden lg:inline-flex px-3 py-1.5 rounded-lg text-xs font-bold bg-emerald-600 text-white items-center gap-1.5 transition'
        : 'hidden lg:inline-flex px-3 py-1.5 rounded-lg text-xs font-bold text-slate-300 hover:text-white items-center gap-1.5 transition';
      document.getElementById('vbtn-full').className = mode === 'full' ? activeBtn : normalBtn;

      if (mode === 'editor') {
        editorPane.classList.remove('hidden', 'lg:w-1/2');
        previewPane.classList.add('hidden');
      } else if (mode === 'split') {
        editorPane.classList.remove('hidden');
        editorPane.classList.add('lg:w-1/2');
        previewPane.classList.remove('hidden');
        renderLandingPreview();
      } else {
        editorPane.classList.add('hidden');
        previewPane.classList.remove('hidden');
        renderLandingPreview();
      }
    }

    // ==================== 9 MODUL SIDEBAR ADMIN ====================
    const MODULES = [
      { id: 'theme', title: '1. Tampilan, Warna & Tata Letak', icon: 'fa-palette', desc: 'Preset tema instan, custom color picker, tipografi, radius sudut, gaya kartu, & urutan section.' },
      { id: 'identity', title: '2. Identitas, Header & Ticker', icon: 'fa-bullhorn', desc: 'Logo kustom, nama instansi, ticker pengumuman berjalan, menu navigasi, & quick shortcut bar.' },
      { id: 'hero', title: '3. Hero & 4 Kartu Layanan', icon: 'fa-panorama', desc: 'Salam pembuka, judul utama hero, tombol CTA, badge status, dan detail 4 kartu layanan utama.' },
      { id: 'petugas', title: '4. Profil Petugas KUA', icon: 'fa-users-gear', desc: 'Tambah, ubah, urutkan, upload foto, dan kelola daftar petugas KUA Kecamatan Lembeyan.' },
      { id: 'statistik', title: '5. Statistik & Grafik Bulanan', icon: 'fa-chart-column', desc: 'Ringkasan angka dan data bulanan multi-tahun (Jan–Des) untuk grafik Chart.js.' },
      { id: 'mandiri', title: '6. Layanan Mandiri & Zakat', icon: 'fa-scale-balanced', desc: 'Nomor WA konsultasi, topik pilihan, template pesan, harga emas nisab zakat, & prosedur wakaf AIW.' },
      { id: 'materi', title: '7. Materi Bimwin & Arsip', icon: 'fa-folder-open', desc: 'Kelola modul PDF Bimwin, video edukasi, dan arsip formulir digital N1–N6.' },
      { id: 'testimoni', title: '8. Testimoni & 9 Layanan Footer', icon: 'fa-star', desc: 'Kelola testimoni masyarakat Lembeyan dan rincian persyaratan 9 layanan KUA di footer.' },
      { id: 'office', title: '9. Info Kantor, Tautan & Akun', icon: 'fa-building-shield', desc: 'Alamat kantor, kontak WA, jam operasional, Google Maps, tautan resmi, & sandi admin.' }
    ];

    function renderSidebar() {
      const nav = document.getElementById('sidebar-nav');
      nav.innerHTML = MODULES.map(m => {
        const isActive = m.id === activeModuleId;
        return `
          <button onclick="selectModule('${m.id}')" class="text-left px-3 py-2.5 rounded-xl text-xs font-bold flex items-center gap-2.5 transition ${isActive ? 'bg-emerald-800 text-white shadow-xs' : 'text-slate-600 hover:bg-slate-100'}">
            <i class="fa-solid ${m.icon} w-4 text-center ${isActive ? 'text-amber-300' : 'text-slate-400'}"></i>
            <span>${m.title}</span>
          </button>
        `;
      }).join('');
    }

    function selectModule(id) {
      activeModuleId = id;
      renderSidebar();
      renderModuleForm();
    }

    function readImageAsBase64(event, cb) {
      const file = event.target.files[0];
      if (!file) return;
      if (file.size > 650 * 1024) {
        showToast('Ukuran gambar maksimal 650KB agar penyimpanan tetap optimal.', 'error');
        return;
      }
      const reader = new FileReader();
      reader.onload = e => cb(e.target.result);
      reader.readAsDataURL(file);
    }

    function esc(s) {
      return String(s ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    function renderModuleForm() {
      const mod = MODULES.find(m => m.id === activeModuleId);
      document.getElementById('module-title').textContent = mod.title;
      document.getElementById('module-desc').textContent = mod.desc;
      const box = document.getElementById('module-form-container');

      // ---------------- MODUL 1: THEME & LAYOUT BUILDER ----------------
      if (activeModuleId === 'theme') {
        const t = siteConfig.theme;
        const presets = [
          { name: 'Hijau Zamrud Kemenag', p: '#065f46', s: '#047857', a: '#d97706', bg: '#f8fafc', txt: '#0f172a', hf: '#022c22' },
          { name: 'Hijau Zaitun Klasik', p: '#3f6212', s: '#4d7c0f', a: '#ca8a04', bg: '#fafaf9', txt: '#1c1917', hf: '#1a2e05' },
          { name: 'Biru Nusantara', p: '#1e40af', s: '#1d4ed8', a: '#f59e0b', bg: '#f8fafc', txt: '#0f172a', hf: '#172554' },
          { name: 'Teal Modern', p: '#0f766e', s: '#0d9488', a: '#ea580c', bg: '#f0fdfa', txt: '#0f172a', hf: '#042f2e' },
          { name: 'Emas Elegan', p: '#78350f', s: '#92400e', a: '#059669', bg: '#fffbeb', txt: '#1c1917', hf: '#451a03' }
        ];

        box.innerHTML = `
          <div class="bg-white rounded-2xl p-5 border border-slate-200 space-y-3">
            <h3 class="text-sm font-extrabold text-slate-800">Preset Tema Instan (1 Klik)</h3>
            <div class="grid grid-cols-2 sm:grid-cols-3 gap-2.5">
              ${presets.map((pr, i) => `
                <button onclick="applyThemePreset(${i})" class="p-3 rounded-xl border border-slate-200 hover:border-emerald-600 text-left space-y-1.5 transition">
                  <div class="flex gap-1.5">
                    <span class="w-4 h-4 rounded-full" style="background:${pr.p}"></span>
                    <span class="w-4 h-4 rounded-full" style="background:${pr.a}"></span>
                    <span class="w-4 h-4 rounded-full" style="background:${pr.hf}"></span>
                  </div>
                  <div class="text-xs font-bold text-slate-800">${pr.name}</div>
                </button>
              `).join('')}
            </div>
          </div>

          <div class="bg-white rounded-2xl p-5 border border-slate-200 space-y-4">
            <h3 class="text-sm font-extrabold text-slate-800">Custom Color Picker</h3>
            <div class="grid grid-cols-2 sm:grid-cols-3 gap-4 text-xs">
              ${[
                ['primaryColor', 'Warna Utama (Primary)'],
                ['secondaryColor', 'Warna Sekunder'],
                ['accentColor', 'Warna Aksen Emas'],
                ['bgColor', 'Warna Latar Halaman'],
                ['textColor', 'Warna Teks Utama'],
                ['headerFooterColor', 'Warna Header / Footer']
              ].map(([key, label]) => `
                <div>
                  <label class="block font-bold text-slate-600 mb-1">${label}</label>
                  <div class="flex items-center gap-2">
                    <input type="color" value="${t[key]}" onchange="siteConfig.theme['${key}']=this.value; saveSiteConfig();" class="w-9 h-9 rounded-lg border border-slate-300 cursor-pointer" />
                    <span class="font-mono text-slate-600">${t[key]}</span>
                  </div>
                </div>
              `).join('')}
            </div>
          </div>

          <div class="bg-white rounded-2xl p-5 border border-slate-200 grid sm:grid-cols-2 gap-4 text-xs">
            <div>
              <label class="block font-bold text-slate-700 mb-1">Pilihan Font</label>
              <select onchange="siteConfig.theme.fontFamily=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white font-semibold">
                <option value="'Plus Jakarta Sans', sans-serif" ${t.fontFamily.includes('Plus Jakarta') ? 'selected' : ''}>Plus Jakarta Sans</option>
                <option value="'Inter', sans-serif" ${t.fontFamily.includes('Inter') ? 'selected' : ''}>Inter</option>
                <option value="'Poppins', sans-serif" ${t.fontFamily.includes('Poppins') ? 'selected' : ''}>Poppins</option>
              </select>
            </div>
            <div>
              <label class="block font-bold text-slate-700 mb-1">Ukuran Teks Dasar</label>
              <select onchange="siteConfig.theme.baseFontSize=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white font-semibold">
                <option value="14px" ${t.baseFontSize === '14px' ? 'selected' : ''}>Kecil / Kompak (14px)</option>
                <option value="16px" ${t.baseFontSize === '16px' ? 'selected' : ''}>Standar (16px)</option>
                <option value="17px" ${t.baseFontSize === '17px' ? 'selected' : ''}>Besar / Ramah Lansia (17px)</option>
              </select>
            </div>
            <div>
              <label class="block font-bold text-slate-700 mb-1">Border Radius Sudut Kartu</label>
              <select onchange="siteConfig.theme.borderRadius=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white font-semibold">
                <option value="0.25rem" ${t.borderRadius === '0.25rem' ? 'selected' : ''}>Tajam (4px)</option>
                <option value="1rem" ${t.borderRadius === '1rem' ? 'selected' : ''}>Sedang (16px)</option>
                <option value="1.75rem" ${t.borderRadius === '1.75rem' ? 'selected' : ''}>Membulat (28px)</option>
              </select>
            </div>
            <div>
              <label class="block font-bold text-slate-700 mb-1">Gaya Kartu (Card Style)</label>
              <select onchange="siteConfig.theme.cardStyle=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white font-semibold">
                <option value="elevated" ${t.cardStyle === 'elevated' ? 'selected' : ''}>Elevated Shadow</option>
                <option value="bordered" ${t.cardStyle === 'bordered' ? 'selected' : ''}>Bordered Tegas</option>
                <option value="glass" ${t.cardStyle === 'glass' ? 'selected' : ''}>Glass / Transparan Halus</option>
              </select>
            </div>
            <div class="sm:col-span-2">
              <label class="block font-bold text-slate-700 mb-1">Pola Latar Hero</label>
              <select onchange="siteConfig.theme.heroPattern=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white font-semibold">
                <option value="islamic" ${t.heroPattern === 'islamic' ? 'selected' : ''}>Geometris Islami (Dots & Emas)</option>
                <option value="gradient" ${t.heroPattern === 'gradient' ? 'selected' : ''}>Gradasi Halus</option>
                <option value="minimal" ${t.heroPattern === 'minimal' ? 'selected' : ''}>Minimalis Polos</option>
              </select>
            </div>
          </div>

          <div class="bg-white rounded-2xl p-5 border border-slate-200 space-y-3">
            <h3 class="text-sm font-extrabold text-slate-800">Section Manager (Visibilitas & Urutan Tampil)</h3>
            <div class="space-y-2">
              ${t.sectionsOrder.map((sec, idx) => `
                <div class="flex items-center justify-between p-3 rounded-xl bg-slate-50 border border-slate-200 text-xs">
                  <div class="flex items-center gap-2.5">
                    <span class="w-6 h-6 rounded-lg bg-emerald-100 text-emerald-800 font-extrabold flex items-center justify-center">${idx + 1}</span>
                    <span class="font-bold text-slate-800">${esc(sec.name)}</span>
                  </div>
                  <div class="flex items-center gap-1.5">
                    <label class="inline-flex items-center gap-1 mr-2 font-bold text-slate-600 cursor-pointer">
                      <input type="checkbox" ${sec.visible ? 'checked' : ''} onchange="siteConfig.theme.sectionsOrder[${idx}].visible=this.checked; saveSiteConfig();" class="accent-emerald-700" />
                      <span>Tampil</span>
                    </label>
                    <button onclick="moveSection(${idx}, -1)" class="p-1.5 rounded-lg bg-white border border-slate-200 hover:bg-slate-100" title="Naik"><i class="fa-solid fa-arrow-up"></i></button>
                    <button onclick="moveSection(${idx}, 1)" class="p-1.5 rounded-lg bg-white border border-slate-200 hover:bg-slate-100" title="Turun"><i class="fa-solid fa-arrow-down"></i></button>
                  </div>
                </div>
              `).join('')}
            </div>
          </div>
        `;
      }

      // ---------------- MODUL 2: IDENTITAS, HEADER & TICKER ----------------
      else if (activeModuleId === 'identity') {
        const idn = siteConfig.identity;
        box.innerHTML = `
          <div class="bg-white rounded-2xl p-5 border border-slate-200 space-y-3 text-xs">
            <h3 class="text-sm font-extrabold text-slate-800">Identitas Instansi & Logo</h3>
            <div class="grid sm:grid-cols-2 gap-3">
              <div>
                <label class="block font-bold text-slate-700 mb-1">Judul Instansi</label>
                <input type="text" value="${esc(idn.instansiTitle)}" oninput="siteConfig.identity.instansiTitle=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold" />
              </div>
              <div>
                <label class="block font-bold text-slate-700 mb-1">Subjudul Instansi</label>
                <input type="text" value="${esc(idn.instansiSubtitle)}" oninput="siteConfig.identity.instansiSubtitle=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300" />
              </div>
              <div>
                <label class="block font-bold text-slate-700 mb-1">Teks Badge Resmi</label>
                <input type="text" value="${esc(idn.officialBadge)}" oninput="siteConfig.identity.officialBadge=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300" />
              </div>
              <div>
                <label class="block font-bold text-slate-700 mb-1">URL Logo atau Upload Logo Kustom</label>
                <div class="flex gap-1.5">
                  <input type="text" value="${esc(idn.logoUrl)}" oninput="siteConfig.identity.logoUrl=this.value; saveSiteConfig();" placeholder="https://..." class="flex-1 px-2.5 py-2 rounded-xl border border-slate-300" />
                  <label class="cursor-pointer px-3 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 font-bold shrink-0">
                    Upload
                    <input type="file" accept="image/*" onchange="readImageAsBase64(event, b => { siteConfig.identity.logoUrl=b; saveSiteConfig(true); renderModuleForm(); })" class="hidden" />
                  </label>
                </div>
              </div>
            </div>
          </div>

          <div class="bg-white rounded-2xl p-5 border border-slate-200 space-y-3 text-xs">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <h3 class="text-sm font-extrabold text-slate-800">Ticker Pengumuman Berjalan</h3>
              <div class="flex items-center gap-3">
                <label class="inline-flex items-center gap-1.5 font-bold">
                  <input type="checkbox" ${idn.tickerEnabled ? 'checked' : ''} onchange="siteConfig.identity.tickerEnabled=this.checked; saveSiteConfig();" class="accent-emerald-700" />
                  Aktifkan Ticker
                </label>
                <div class="flex items-center gap-1">
                  <span>Kecepatan (dtk):</span>
                  <input type="number" min="10" max="90" value="${idn.tickerSpeed}" oninput="siteConfig.identity.tickerSpeed=Number(this.value)||30; saveSiteConfig();" class="w-16 px-2 py-1 rounded-lg border border-slate-300" />
                </div>
                <button onclick="siteConfig.identity.tickers.push({text:'Info pengumuman baru KUA Lembeyan...', active:true}); saveSiteConfig(true); renderModuleForm();" class="px-3 py-1.5 rounded-xl bg-emerald-700 text-white font-bold">+ Tambah</button>
              </div>
            </div>
            <div class="space-y-2">
              ${idn.tickers.map((tk, i) => `
                <div class="flex items-center gap-2">
                  <input type="checkbox" ${tk.active ? 'checked' : ''} onchange="siteConfig.identity.tickers[${i}].active=this.checked; saveSiteConfig();" class="accent-emerald-700" title="Aktif/Nonaktif" />
                  <input type="text" value="${esc(tk.text)}" oninput="siteConfig.identity.tickers[${i}].text=this.value; saveSiteConfig();" class="flex-1 px-3 py-2 rounded-xl border border-slate-300" />
                  <button onclick="siteConfig.identity.tickers.splice(${i},1); saveSiteConfig(true); renderModuleForm();" class="p-2 rounded-lg bg-red-50 text-red-600"><i class="fa-solid fa-trash"></i></button>
                </div>
              `).join('')}
            </div>
          </div>

          <div class="bg-white rounded-2xl p-5 border border-slate-200 space-y-3 text-xs">
            <div class="flex items-center justify-between">
              <h3 class="text-sm font-extrabold text-slate-800">Menu Navigasi & Quick Shortcut Bar</h3>
              <button onclick="siteConfig.identity.quickShortcuts.push({icon:'⭐', label:'Pintasan Baru', href:'#sec-hero'}); saveSiteConfig(true); renderModuleForm();" class="px-3 py-1.5 rounded-xl bg-emerald-700 text-white font-bold">+ Pintasan</button>
            </div>
            <div class="space-y-2">
              ${idn.quickShortcuts.map((qs, i) => `
                <div class="grid grid-cols-12 gap-2 items-center">
                  <input type="text" value="${esc(qs.icon)}" oninput="siteConfig.identity.quickShortcuts[${i}].icon=this.value; saveSiteConfig();" class="col-span-2 px-2.5 py-2 rounded-xl border border-slate-300 text-center" />
                  <input type="text" value="${esc(qs.label)}" oninput="siteConfig.identity.quickShortcuts[${i}].label=this.value; saveSiteConfig();" class="col-span-5 px-2.5 py-2 rounded-xl border border-slate-300 font-bold" />
                  <input type="text" value="${esc(qs.href)}" oninput="siteConfig.identity.quickShortcuts[${i}].href=this.value; saveSiteConfig();" class="col-span-4 px-2.5 py-2 rounded-xl border border-slate-300" />
                  <button onclick="siteConfig.identity.quickShortcuts.splice(${i},1); saveSiteConfig(true); renderModuleForm();" class="col-span-1 p-2 rounded-lg bg-red-50 text-red-600 text-center"><i class="fa-solid fa-trash"></i></button>
                </div>
              `).join('')}
            </div>
          </div>
        `;
      }

      // ---------------- MODUL 3: HERO & 4 KARTU LAYANAN ----------------
      else if (activeModuleId === 'hero') {
        const hr = siteConfig.hero;
        box.innerHTML = `
          <div class="bg-white rounded-2xl p-5 border border-slate-200 space-y-3 text-xs">
            <h3 class="text-sm font-extrabold text-slate-800">Teks Utama Hero Section</h3>
            <div class="grid sm:grid-cols-2 gap-3">
              <div>
                <label class="block font-bold text-slate-700 mb-1">Salam Pembuka</label>
                <input type="text" value="${esc(hr.greeting)}" oninput="siteConfig.hero.greeting=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300" />
              </div>
              <div>
                <label class="block font-bold text-slate-700 mb-1">Badge Status Layanan Hari Ini</label>
                <input type="text" value="${esc(hr.statusBadge)}" oninput="siteConfig.hero.statusBadge=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300" />
              </div>
            </div>
            <div>
              <label class="block font-bold text-slate-700 mb-1">Judul Utama Hero</label>
              <input type="text" value="${esc(hr.title)}" oninput="siteConfig.hero.title=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold" />
            </div>
            <div>
              <label class="block font-bold text-slate-700 mb-1">Deskripsi Singkat Pelayanan</label>
              <textarea rows="3" oninput="siteConfig.hero.description=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300">${esc(hr.description)}</textarea>
            </div>
            <div class="grid sm:grid-cols-2 gap-3">
              <div>
                <label class="block font-bold text-slate-700 mb-1">Teks Tombol CTA 1</label>
                <input type="text" value="${esc(hr.cta1Text)}" oninput="siteConfig.hero.cta1Text=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300" />
              </div>
              <div>
                <label class="block font-bold text-slate-700 mb-1">Link Tombol CTA 1</label>
                <input type="text" value="${esc(hr.cta1Href)}" oninput="siteConfig.hero.cta1Href=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300" />
              </div>
              <div>
                <label class="block font-bold text-slate-700 mb-1">Teks Tombol CTA 2</label>
                <input type="text" value="${esc(hr.cta2Text)}" oninput="siteConfig.hero.cta2Text=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300" />
              </div>
              <div>
                <label class="block font-bold text-slate-700 mb-1">Link Tombol CTA 2</label>
                <input type="text" value="${esc(hr.cta2Href)}" oninput="siteConfig.hero.cta2Href=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300" />
              </div>
            </div>
          </div>

          <div class="bg-white rounded-2xl p-5 border border-slate-200 space-y-4 text-xs">
            <h3 class="text-sm font-extrabold text-slate-800">4 Kartu Layanan Utama Hero</h3>
            ${hr.cards.map((c, idx) => `
              <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 space-y-2.5">
                <div class="font-extrabold text-emerald-900">Kartu #${idx + 1}</div>
                <div class="grid grid-cols-12 gap-2.5">
                  <div class="col-span-3 sm:col-span-2">
                    <label class="block font-bold text-slate-600 mb-1">Ikon</label>
                    <input type="text" value="${esc(c.icon)}" oninput="siteConfig.hero.cards[${idx}].icon=this.value; saveSiteConfig();" class="w-full px-2.5 py-1.5 rounded-lg border border-slate-300 text-center" />
                  </div>
                  <div class="col-span-9 sm:col-span-10">
                    <label class="block font-bold text-slate-600 mb-1">Judul Layanan</label>
                    <input type="text" value="${esc(c.title)}" oninput="siteConfig.hero.cards[${idx}].title=this.value; saveSiteConfig();" class="w-full px-3 py-1.5 rounded-lg border border-slate-300 font-bold" />
                  </div>
                </div>
                <div>
                  <label class="block font-bold text-slate-600 mb-1">Subjudul / Ringkasan</label>
                  <input type="text" value="${esc(c.subtitle)}" oninput="siteConfig.hero.cards[${idx}].subtitle=this.value; saveSiteConfig();" class="w-full px-3 py-1.5 rounded-lg border border-slate-300" />
                </div>
                <div>
                  <label class="block font-bold text-slate-600 mb-1">Daftar Detail Persyaratan (Modal Klik)</label>
                  <textarea rows="3" oninput="siteConfig.hero.cards[${idx}].requirements=this.value; saveSiteConfig();" class="w-full px-3 py-1.5 rounded-lg border border-slate-300">${esc(c.requirements)}</textarea>
                </div>
              </div>
            `).join('')}
          </div>
        `;
      }

      // ---------------- MODUL 4: PROFIL PETUGAS KUA ----------------
      else if (activeModuleId === 'petugas') {
        box.innerHTML = `
          <div class="bg-white rounded-2xl p-5 border border-slate-200 space-y-4 text-xs">
            <div class="flex items-center justify-between">
              <h3 class="text-sm font-extrabold text-slate-800">Daftar Petugas KUA Kec. Lembeyan (${siteConfig.petugas.length})</h3>
              <button onclick="siteConfig.petugas.push({nama:'Petugas Baru, S.Ag.', jabatan:'Penyuluh Agama Islam', nip:'NIP. 19900101 202012 1 001', tugas:'Bimbingan masyarakat & konsultasi keagamaan', fotoUrl:'', visible:true}); saveSiteConfig(true); renderModuleForm();" class="px-3.5 py-2 rounded-xl bg-emerald-700 text-white font-bold">+ Tambah Petugas</button>
            </div>
            <div class="space-y-3">
              ${siteConfig.petugas.map((p, idx) => `
                <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200 space-y-2.5">
                  <div class="flex items-center justify-between">
                    <span class="font-extrabold text-emerald-900">Petugas #${idx + 1}</span>
                    <div class="flex items-center gap-1.5">
                      <label class="inline-flex items-center gap-1 mr-2 font-bold text-slate-600 cursor-pointer">
                        <input type="checkbox" ${p.visible ? 'checked' : ''} onchange="siteConfig.petugas[${idx}].visible=this.checked; saveSiteConfig();" class="accent-emerald-700" /> Tampil
                      </label>
                      <button onclick="moveArrayItem(siteConfig.petugas, ${idx}, -1)" class="p-1.5 rounded-lg bg-white border border-slate-200"><i class="fa-solid fa-arrow-up"></i></button>
                      <button onclick="moveArrayItem(siteConfig.petugas, ${idx}, 1)" class="p-1.5 rounded-lg bg-white border border-slate-200"><i class="fa-solid fa-arrow-down"></i></button>
                      <button onclick="siteConfig.petugas.splice(${idx},1); saveSiteConfig(true); renderModuleForm();" class="p-1.5 rounded-lg bg-red-50 text-red-600"><i class="fa-solid fa-trash"></i></button>
                    </div>
                  </div>
                  <div class="grid sm:grid-cols-2 gap-2.5">
                    <div>
                      <label class="block font-bold text-slate-600 mb-1">Nama & Gelar</label>
                      <input type="text" value="${esc(p.nama)}" oninput="siteConfig.petugas[${idx}].nama=this.value; saveSiteConfig();" class="w-full px-3 py-1.5 rounded-xl border border-slate-300 font-bold" />
                    </div>
                    <div>
                      <label class="block font-bold text-slate-600 mb-1">Jabatan</label>
                      <input type="text" value="${esc(p.jabatan)}" oninput="siteConfig.petugas[${idx}].jabatan=this.value; saveSiteConfig();" class="w-full px-3 py-1.5 rounded-xl border border-slate-300" />
                    </div>
                    <div>
                      <label class="block font-bold text-slate-600 mb-1">NIP / Keterangan</label>
                      <input type="text" value="${esc(p.nip)}" oninput="siteConfig.petugas[${idx}].nip=this.value; saveSiteConfig();" class="w-full px-3 py-1.5 rounded-xl border border-slate-300" />
                    </div>
                    <div>
                      <label class="block font-bold text-slate-600 mb-1">Foto URL / Upload Avatar</label>
                      <div class="flex gap-1.5">
                        <input type="text" value="${esc(p.fotoUrl)}" oninput="siteConfig.petugas[${idx}].fotoUrl=this.value; saveSiteConfig();" placeholder="Kosong = Inisial Otomatis" class="flex-1 px-2.5 py-1.5 rounded-xl border border-slate-300" />
                        <label class="cursor-pointer px-2.5 py-1.5 rounded-xl bg-white border border-slate-300 font-bold shrink-0">
                          Upload
                          <input type="file" accept="image/*" onchange="readImageAsBase64(event, b => { siteConfig.petugas[${idx}].fotoUrl=b; saveSiteConfig(true); renderModuleForm(); })" class="hidden" />
                        </label>
                      </div>
                    </div>
                  </div>
                  <div>
                    <label class="block font-bold text-slate-600 mb-1">Bidang Tugas</label>
                    <input type="text" value="${esc(p.tugas)}" oninput="siteConfig.petugas[${idx}].tugas=this.value; saveSiteConfig();" class="w-full px-3 py-1.5 rounded-xl border border-slate-300" />
                  </div>
                </div>
              `).join('')}
            </div>
          </div>
        `;
      }

      // ---------------- MODUL 5: STATISTIK PERNIKAHAN & GRAFIK ----------------
      else if (activeModuleId === 'statistik') {
        const st = siteConfig.statistik;
        const years = Object.keys(st.years);
        const yr = years.includes(st.selectedYear) ? st.selectedYear : years[0];
        const yObj = st.years[yr];
        const months = ['Januari', 'Februari', 'Maret', 'April', 'Mei', 'Juni', 'Juli', 'Agustus', 'September', 'Oktober', 'November', 'Desember'];

        box.innerHTML = `
          <div class="bg-white rounded-2xl p-5 border border-slate-200 space-y-3 text-xs">
            <h3 class="text-sm font-extrabold text-slate-800">Ringkasan Angka Statistik</h3>
            <div class="grid grid-cols-2 sm:grid-cols-3 gap-3">
              <div>
                <label class="block font-bold text-slate-600 mb-1">Total Nikah</label>
                <input type="number" value="${st.summary.totalNikah}" oninput="siteConfig.statistik.summary.totalNikah=Number(this.value); saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold" />
              </div>
              <div>
                <label class="block font-bold text-slate-600 mb-1">Rata-rata / Bulan</label>
                <input type="text" value="${esc(st.summary.rataBulan)}" oninput="siteConfig.statistik.summary.rataBulan=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold" />
              </div>
              <div>
                <label class="block font-bold text-slate-600 mb-1">Peristiwa Rujuk</label>
                <input type="number" value="${st.summary.rujuk}" oninput="siteConfig.statistik.summary.rujuk=Number(this.value); saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold" />
              </div>
              <div>
                <label class="block font-bold text-slate-600 mb-1">Peserta Bimwin</label>
                <input type="number" value="${st.summary.pesertaBimwin}" oninput="siteConfig.statistik.summary.pesertaBimwin=Number(this.value); saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold" />
              </div>
              <div>
                <label class="block font-bold text-slate-600 mb-1">Indeks Kepuasan (IKM)</label>
                <input type="text" value="${esc(st.summary.ikm)}" oninput="siteConfig.statistik.summary.ikm=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold" />
              </div>
            </div>
          </div>

          <div class="bg-white rounded-2xl p-5 border border-slate-200 space-y-4 text-xs">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <h3 class="text-sm font-extrabold text-slate-800">Input Data Grafik Bulanan (Januari – Desember)</h3>
              <div class="flex items-center gap-2">
                <select onchange="siteConfig.statistik.selectedYear=this.value; saveSiteConfig(); renderModuleForm();" class="px-3 py-1.5 rounded-xl border border-slate-300 font-bold bg-white">
                  ${years.map(y => `<option value="${y}" ${y === yr ? 'selected' : ''}>Tahun ${y}</option>`).join('')}
                </select>
                <button onclick="addNewStatYear()" class="px-3 py-1.5 rounded-xl bg-emerald-700 text-white font-bold">+ Tambah Tahun Baru</button>
              </div>
            </div>
            <div class="overflow-x-auto border border-slate-200 rounded-xl">
              <table class="w-full text-left border-collapse">
                <thead class="bg-slate-100 text-slate-700">
                  <tr>
                    <th class="p-2.5 font-bold">Bulan (${yr})</th>
                    <th class="p-2.5 font-bold text-emerald-800">Jumlah Pernikahan</th>
                    <th class="p-2.5 font-bold text-amber-700">Rujuk / Cerai</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-200">
                  ${months.map((m, i) => `
                    <tr>
                      <td class="p-2 font-bold text-slate-700">${m}</td>
                      <td class="p-2"><input type="number" min="0" value="${yObj.nikah[i]}" oninput="siteConfig.statistik.years['${yr}'].nikah[${i}]=Number(this.value); saveSiteConfig();" class="w-24 px-2.5 py-1 rounded-lg border border-slate-300" /></td>
                      <td class="p-2"><input type="number" min="0" value="${yObj.rujukCerai[i]}" oninput="siteConfig.statistik.years['${yr}'].rujukCerai[${i}]=Number(this.value); saveSiteConfig();" class="w-24 px-2.5 py-1 rounded-lg border border-slate-300" /></td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          </div>
        `;
      }

      // ---------------- MODUL 6: LAYANAN MANDIRI & ZAKAT ----------------
      else if (activeModuleId === 'mandiri') {
        const md = siteConfig.mandiri;
        box.innerHTML = `
          <div class="bg-white rounded-2xl p-5 border border-slate-200 space-y-3 text-xs">
            <h3 class="text-sm font-extrabold text-slate-800">Pengaturan WhatsApp Konsultasi</h3>
            <div>
              <label class="block font-bold text-slate-700 mb-1">Nomor WhatsApp Tujuan (628...)</label>
              <input type="text" value="${esc(md.waNumber)}" oninput="siteConfig.mandiri.waNumber=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-mono" />
            </div>
            <div>
              <label class="block font-bold text-slate-700 mb-1">Daftar Topik Pilihan Konsultasi (1 topik per baris)</label>
              <textarea rows="4" oninput="siteConfig.mandiri.topics=this.value.split('\\n').filter(Boolean); saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300">${esc(md.topics.join('\n'))}</textarea>
            </div>
            <div>
              <label class="block font-bold text-slate-700 mb-1">Template Format Pesan Otomatis ({nama}, {desa}, {topik}, {pesan})</label>
              <textarea rows="4" oninput="siteConfig.mandiri.waTemplate=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300">${esc(md.waTemplate)}</textarea>
            </div>
          </div>

          <div class="bg-white rounded-2xl p-5 border border-slate-200 space-y-3 text-xs">
            <h3 class="text-sm font-extrabold text-slate-800">Kalkulator Zakat & Panduan Akta Ikrar Wakaf (AIW)</h3>
            <div>
              <label class="block font-bold text-slate-700 mb-1">Harga Emas per Gram (Rp) — Nisab 85 Gram Otomatis</label>
              <input type="number" value="${md.goldPricePerGram}" oninput="siteConfig.mandiri.goldPricePerGram=Number(this.value); saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold" />
              <p class="text-[11px] text-emerald-700 mt-1">
                Nisab Tahunan: <strong>Rp ${(md.goldPricePerGram * 85).toLocaleString('id-ID')}</strong> | Nisab Bulanan: <strong>Rp ${Math.round((md.goldPricePerGram * 85) / 12).toLocaleString('id-ID')}</strong>
              </p>
            </div>
            <div>
              <label class="block font-bold text-slate-700 mb-1">Judul Panduan Wakaf (AIW)</label>
              <input type="text" value="${esc(md.wakafTitle)}" oninput="siteConfig.mandiri.wakafTitle=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold" />
            </div>
            <div>
              <label class="block font-bold text-slate-700 mb-1">Deskripsi Singkat Wakaf</label>
              <textarea rows="2" oninput="siteConfig.mandiri.wakafDesc=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300">${esc(md.wakafDesc)}</textarea>
            </div>
            <div>
              <label class="block font-bold text-slate-700 mb-1">Syarat & Langkah Akta Ikrar Wakaf (1 poin per baris)</label>
              <textarea rows="4" oninput="siteConfig.mandiri.wakafSteps=this.value.split('\\n').filter(Boolean); saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300">${esc(md.wakafSteps.join('\n'))}</textarea>
            </div>
          </div>
        `;
      }

      // ---------------- MODUL 7: MATERI BIMWIN & ARSIP DIGITAL ----------------
      else if (activeModuleId === 'materi') {
        box.innerHTML = `
          <div class="bg-white rounded-2xl p-5 border border-slate-200 space-y-4 text-xs">
            <div class="flex items-center justify-between">
              <h3 class="text-sm font-extrabold text-slate-800">Daftar Materi Bimwin & Arsip Digital (${siteConfig.materi.length})</h3>
              <button onclick="siteConfig.materi.unshift({kategori:'Modul PDF', judul:'Materi Bimbingan Baru', deskripsi:'Deskripsi singkat materi atau formulir digital.', meta:'PDF • 1,2 MB', url:'https://bimasislam.kemenag.go.id/'}); saveSiteConfig(true); renderModuleForm();" class="px-3.5 py-2 rounded-xl bg-emerald-700 text-white font-bold">+ Tambah Item</button>
            </div>
            <div class="space-y-3">
              ${siteConfig.materi.map((m, idx) => `
                <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200 space-y-2.5">
                  <div class="flex items-center justify-between">
                    <span class="font-extrabold text-emerald-900">Materi #${idx + 1}</span>
                    <button onclick="siteConfig.materi.splice(${idx},1); saveSiteConfig(true); renderModuleForm();" class="px-2.5 py-1 rounded-lg bg-red-50 text-red-600 font-bold">Hapus</button>
                  </div>
                  <div class="grid sm:grid-cols-3 gap-2.5">
                    <div>
                      <label class="block font-bold text-slate-600 mb-1">Kategori</label>
                      <select onchange="siteConfig.materi[${idx}].kategori=this.value; saveSiteConfig();" class="w-full px-3 py-1.5 rounded-xl border border-slate-300 bg-white">
                        <option value="Modul PDF" ${m.kategori === 'Modul PDF' ? 'selected' : ''}>Modul PDF</option>
                        <option value="Video" ${m.kategori === 'Video' ? 'selected' : ''}>Video</option>
                        <option value="Arsip Digital" ${m.kategori === 'Arsip Digital' ? 'selected' : ''}>Arsip Digital</option>
                      </select>
                    </div>
                    <div class="sm:col-span-2">
                      <label class="block font-bold text-slate-600 mb-1">Judul Materi / Dokumen</label>
                      <input type="text" value="${esc(m.judul)}" oninput="siteConfig.materi[${idx}].judul=this.value; saveSiteConfig();" class="w-full px-3 py-1.5 rounded-xl border border-slate-300 font-bold" />
                    </div>
                  </div>
                  <div>
                    <label class="block font-bold text-slate-600 mb-1">Deskripsi Ringkas</label>
                    <input type="text" value="${esc(m.deskripsi)}" oninput="siteConfig.materi[${idx}].deskripsi=this.value; saveSiteConfig();" class="w-full px-3 py-1.5 rounded-xl border border-slate-300" />
                  </div>
                  <div class="grid sm:grid-cols-3 gap-2.5">
                    <div>
                      <label class="block font-bold text-slate-600 mb-1">Ukuran / Durasi</label>
                      <input type="text" value="${esc(m.meta)}" oninput="siteConfig.materi[${idx}].meta=this.value; saveSiteConfig();" class="w-full px-3 py-1.5 rounded-xl border border-slate-300" />
                    </div>
                    <div class="sm:col-span-2">
                      <label class="block font-bold text-slate-600 mb-1">Tautan Unduh / Tonton</label>
                      <input type="text" value="${esc(m.url)}" oninput="siteConfig.materi[${idx}].url=this.value; saveSiteConfig();" class="w-full px-3 py-1.5 rounded-xl border border-slate-300" />
                    </div>
                  </div>
                </div>
              `).join('')}
            </div>
          </div>
        `;
      }

      // ---------------- MODUL 8: TESTIMONI & 9 LAYANAN FOOTER ----------------
      else if (activeModuleId === 'testimoni') {
        box.innerHTML = `
          <div class="bg-white rounded-2xl p-5 border border-slate-200 space-y-4 text-xs">
            <div class="flex items-center justify-between">
              <h3 class="text-sm font-extrabold text-slate-800">Testimoni Warga Kecamatan Lembeyan (${siteConfig.testimoni.length})</h3>
              <button onclick="siteConfig.testimoni.unshift({nama:'Warga Lembeyan', desa:'Desa Kediren', layanan:'Pencatatan Nikah', rating:5, isi:'Pelayanan ramah, cepat, dan memuaskan.'}); saveSiteConfig(true); renderModuleForm();" class="px-3.5 py-2 rounded-xl bg-emerald-700 text-white font-bold">+ Tambah Testimoni</button>
            </div>
            <div class="space-y-3">
              ${siteConfig.testimoni.map((tm, idx) => `
                <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200 space-y-2.5">
                  <div class="flex items-center justify-between">
                    <span class="font-extrabold text-emerald-900">Testimoni #${idx + 1}</span>
                    <button onclick="siteConfig.testimoni.splice(${idx},1); saveSiteConfig(true); renderModuleForm();" class="px-2.5 py-1 rounded-lg bg-red-50 text-red-600 font-bold">Hapus</button>
                  </div>
                  <div class="grid sm:grid-cols-4 gap-2">
                    <div>
                      <label class="block font-bold text-slate-600 mb-1">Nama</label>
                      <input type="text" value="${esc(tm.nama)}" oninput="siteConfig.testimoni[${idx}].nama=this.value; saveSiteConfig();" class="w-full px-2.5 py-1.5 rounded-xl border border-slate-300 font-bold" />
                    </div>
                    <div>
                      <label class="block font-bold text-slate-600 mb-1">Desa/Kelurahan</label>
                      <input type="text" value="${esc(tm.desa)}" oninput="siteConfig.testimoni[${idx}].desa=this.value; saveSiteConfig();" class="w-full px-2.5 py-1.5 rounded-xl border border-slate-300" />
                    </div>
                    <div>
                      <label class="block font-bold text-slate-600 mb-1">Jenis Layanan</label>
                      <input type="text" value="${esc(tm.layanan)}" oninput="siteConfig.testimoni[${idx}].layanan=this.value; saveSiteConfig();" class="w-full px-2.5 py-1.5 rounded-xl border border-slate-300" />
                    </div>
                    <div>
                      <label class="block font-bold text-slate-600 mb-1">Rating (1–5)</label>
                      <select onchange="siteConfig.testimoni[${idx}].rating=Number(this.value); saveSiteConfig();" class="w-full px-2.5 py-1.5 rounded-xl border border-slate-300 bg-white">
                        ${[5, 4, 3, 2, 1].map(r => `<option value="${r}" ${tm.rating === r ? 'selected' : ''}>${r} Bintang</option>`).join('')}
                      </select>
                    </div>
                  </div>
                  <div>
                    <label class="block font-bold text-slate-600 mb-1">Isi Testimoni</label>
                    <textarea rows="2" oninput="siteConfig.testimoni[${idx}].isi=this.value; saveSiteConfig();" class="w-full px-3 py-1.5 rounded-xl border border-slate-300">${esc(tm.isi)}</textarea>
                  </div>
                </div>
              `).join('')}
            </div>
          </div>

          <div class="bg-white rounded-2xl p-5 border border-slate-200 space-y-3 text-xs">
            <h3 class="text-sm font-extrabold text-slate-800">Edit 9 Daftar Layanan KUA di Footer</h3>
            ${siteConfig.footerServices.map((srv, idx) => `
              <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 space-y-2">
                <input type="text" value="${esc(srv.title)}" oninput="siteConfig.footerServices[${idx}].title=this.value; saveSiteConfig();" class="w-full px-3 py-1.5 rounded-lg border border-slate-300 font-bold text-emerald-900" />
                <textarea rows="3" oninput="siteConfig.footerServices[${idx}].detail=this.value; saveSiteConfig();" class="w-full px-3 py-1.5 rounded-lg border border-slate-300">${esc(srv.detail)}</textarea>
              </div>
            `).join('')}
          </div>
        `;
      }

      // ---------------- MODUL 9: INFO KANTOR, KONTAK, TAUTAN & AKUN ----------------
      else if (activeModuleId === 'office') {
        const off = siteConfig.office;
        box.innerHTML = `
          <div class="bg-white rounded-2xl p-5 border border-slate-200 space-y-3 text-xs">
            <h3 class="text-sm font-extrabold text-slate-800">Informasi Kantor & Jam Operasional</h3>
            <div>
              <label class="block font-bold text-slate-700 mb-1">Alamat Lengkap Kantor</label>
              <textarea rows="2" oninput="siteConfig.office.address=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300">${esc(off.address)}</textarea>
            </div>
            <div class="grid sm:grid-cols-2 gap-3">
              <div>
                <label class="block font-bold text-slate-700 mb-1">Telepon / WhatsApp</label>
                <input type="text" value="${esc(off.phoneWa)}" oninput="siteConfig.office.phoneWa=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300" />
              </div>
              <div>
                <label class="block font-bold text-slate-700 mb-1">Email Resmi</label>
                <input type="email" value="${esc(off.email)}" oninput="siteConfig.office.email=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300" />
              </div>
              <div>
                <label class="block font-bold text-slate-700 mb-1">Jam Operasional (WIB)</label>
                <input type="text" value="${esc(off.hours)}" oninput="siteConfig.office.hours=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300" />
              </div>
              <div>
                <label class="block font-bold text-slate-700 mb-1">Teks Hak Cipta Footer</label>
                <input type="text" value="${esc(off.copyright)}" oninput="siteConfig.office.copyright=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300" />
              </div>
            </div>
            <div>
              <label class="block font-bold text-slate-700 mb-1">URL Embed Google Maps</label>
              <input type="text" value="${esc(off.mapsEmbedUrl)}" oninput="siteConfig.office.mapsEmbedUrl=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-mono" />
            </div>
          </div>

          <div class="bg-white rounded-2xl p-5 border border-slate-200 space-y-3 text-xs">
            <h3 class="text-sm font-extrabold text-slate-800">Tautan Resmi & Media Sosial</h3>
            <div class="grid sm:grid-cols-2 gap-3">
              <div>
                <label class="block font-bold text-slate-700 mb-1">Portal Kemenag RI</label>
                <input type="text" value="${esc(off.kemenagUrl)}" oninput="siteConfig.office.kemenagUrl=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300" />
              </div>
              <div>
                <label class="block font-bold text-slate-700 mb-1">SIMKAH Web</label>
                <input type="text" value="${esc(off.simkahUrl)}" oninput="siteConfig.office.simkahUrl=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300" />
              </div>
              <div>
                <label class="block font-bold text-slate-700 mb-1">Instagram</label>
                <input type="text" value="${esc(off.instagramUrl)}" oninput="siteConfig.office.instagramUrl=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300" />
              </div>
              <div>
                <label class="block font-bold text-slate-700 mb-1">Facebook</label>
                <input type="text" value="${esc(off.facebookUrl)}" oninput="siteConfig.office.facebookUrl=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300" />
              </div>
              <div class="sm:col-span-2">
                <label class="block font-bold text-slate-700 mb-1">YouTube</label>
                <input type="text" value="${esc(off.youtubeUrl)}" oninput="siteConfig.office.youtubeUrl=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300" />
              </div>
            </div>
          </div>

          <div class="bg-white rounded-2xl p-5 border border-slate-200 space-y-3 text-xs">
            <h3 class="text-sm font-extrabold text-slate-800">Pengaturan Keamanan Akun Admin</h3>
            <div class="grid sm:grid-cols-2 gap-3">
              <div>
                <label class="block font-bold text-slate-700 mb-1">Username Admin</label>
                <input type="text" value="${esc(siteConfig.account.username)}" oninput="siteConfig.account.username=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold" />
              </div>
              <div>
                <label class="block font-bold text-slate-700 mb-1">Password Baru</label>
                <input type="text" value="${esc(siteConfig.account.password)}" oninput="siteConfig.account.password=this.value; saveSiteConfig();" class="w-full px-3 py-2 rounded-xl border border-slate-300 font-bold" />
              </div>
            </div>
          </div>
        `;
      }
    }

    // ==================== HELPER AKSI EDITOR ====================
    function applyThemePreset(idx) {
      const presets = [
        { p: '#065f46', s: '#047857', a: '#d97706', bg: '#f8fafc', txt: '#0f172a', hf: '#022c22' },
        { p: '#3f6212', s: '#4d7c0f', a: '#ca8a04', bg: '#fafaf9', txt: '#1c1917', hf: '#1a2e05' },
        { p: '#1e40af', s: '#1d4ed8', a: '#f59e0b', bg: '#f8fafc', txt: '#0f172a', hf: '#172554' },
        { p: '#0f766e', s: '#0d9488', a: '#ea580c', bg: '#f0fdfa', txt: '#0f172a', hf: '#042f2e' },
        { p: '#78350f', s: '#92400e', a: '#059669', bg: '#fffbeb', txt: '#1c1917', hf: '#451a03' }
      ];
      const pr = presets[idx];
      siteConfig.theme.primaryColor = pr.p;
      siteConfig.theme.secondaryColor = pr.s;
      siteConfig.theme.accentColor = pr.a;
      siteConfig.theme.bgColor = pr.bg;
      siteConfig.theme.textColor = pr.txt;
      siteConfig.theme.headerFooterColor = pr.hf;
      saveSiteConfig(true);
      renderModuleForm();
    }

    function moveSection(idx, dir) {
      const arr = siteConfig.theme.sectionsOrder;
      const target = idx + dir;
      if (target < 0 || target >= arr.length) return;
      [arr[idx], arr[target]] = [arr[target], arr[idx]];
      saveSiteConfig();
      renderModuleForm();
    }

    function moveArrayItem(arr, idx, dir) {
      const target = idx + dir;
      if (target < 0 || target >= arr.length) return;
      [arr[idx], arr[target]] = [arr[target], arr[idx]];
      saveSiteConfig();
      renderModuleForm();
    }

    function addNewStatYear() {
      const yrs = Object.keys(siteConfig.statistik.years).map(Number);
      const next = String(Math.max(...yrs) + 1);
      siteConfig.statistik.years[next] = {
        nikah: [18, 16, 12, 25, 22, 20, 19, 18, 20, 21, 19, 20],
        rujukCerai: [0, 1, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0]
      };
      siteConfig.statistik.selectedYear = next;
      saveSiteConfig(true);
      renderModuleForm();
    }

    // ==================== EXPORT / IMPORT / RESET ====================
    function exportJsonConfig() {
      const blob = new Blob([JSON.stringify(siteConfig, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `kua-lembeyan-config-${new Date().toISOString().slice(0, 10)}.json`;
      a.click();
      URL.revokeObjectURL(url);
      showToast('Konfigurasi JSON berhasil diunduh!');
    }

    function importJsonConfig(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = e => {
        try {
          const parsed = JSON.parse(e.target.result);
          siteConfig = mergeDeep(structuredClone(DEFAULT_SITE_CONFIG), parsed);
          saveSiteConfig(true);
          renderModuleForm();
        } catch (err) {
          showToast('File JSON tidak valid!', 'error');
        }
      };
      reader.readAsText(file);
    }

    function openResetModal() { document.getElementById('reset-modal').classList.remove('hidden'); }
    function closeResetModal() { document.getElementById('reset-modal').classList.add('hidden'); }
    function confirmResetDefault() {
      siteConfig = structuredClone(DEFAULT_SITE_CONFIG);
      saveSiteConfig(true);
      closeResetModal();
      renderModuleForm();
    }

    // ==================== BUILD LANDING PAGE HTML GENERATOR ====================
    function buildLandingPageInnerHtml(cfg) {
      const { theme: t, identity: idn, hero: hr, petugas, statistik: st, mandiri: md, materi, testimoni, footerServices, office: off } = cfg;
      const cardCls = t.cardStyle === 'bordered' ? 'lp-card-bordered' : t.cardStyle === 'glass' ? 'lp-card-glass' : 'lp-card-elevated';
      const heroPatCls = t.heroPattern === 'islamic' ? 'hero-pattern-islamic' : t.heroPattern === 'gradient' ? 'hero-pattern-gradient' : '';

      const activeTickers = idn.tickers.filter(x => x.active).map(x => x.text).join('   •   ');
      const visiblePetugas = petugas.filter(p => p.visible);
      const nisabTahun = md.goldPricePerGram * 85;
      const nisabBulan = Math.round(nisabTahun / 12);

      const sectionRenderers = {
        ticker: () => (idn.tickerEnabled && activeTickers) ? `
          <div class="lp-hf-bg text-white text-xs py-2 overflow-hidden border-b border-white/10">
            <div class="max-w-7xl mx-auto px-4 flex items-center gap-3">
              <span class="shrink-0 lp-accent-bg text-slate-950 font-extrabold px-2.5 py-0.5 rounded-full text-[10px] uppercase">Info Terkini</span>
              <div class="overflow-hidden w-full">
                <div class="lp-marquee font-medium">
                  <span class="mx-6">${esc(activeTickers)}</span>
                  <span class="mx-6" aria-hidden="true">${esc(activeTickers)}</span>
                </div>
              </div>
            </div>
          </div>
        ` : '',

        quickBar: () => `
          <header class="sticky top-0 z-30 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-2xs">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 py-3 flex items-center justify-between gap-3">
              <a href="#sec-hero" class="flex items-center gap-3">
                ${idn.logoUrl
                  ? `<img src="${idn.logoUrl}" alt="Logo" class="w-11 h-11 object-contain lp-radius border border-slate-200 bg-white p-1" />`
                  : `<div class="w-11 h-11 lp-radius lp-primary-bg text-amber-300 flex items-center justify-center text-xl shadow-sm"><i class="fa-solid fa-mosque"></i></div>`
                }
                <div>
                  <div class="font-extrabold text-base sm:text-lg text-slate-900 leading-tight">${esc(idn.instansiTitle)}</div>
                  <div class="text-xs text-slate-500 font-medium">${esc(idn.instansiSubtitle)}</div>
                </div>
              </a>
              <nav class="hidden xl:flex items-center gap-1 text-xs font-bold text-slate-700">
                ${idn.navMenus.map(m => `<a href="${esc(m.href)}" class="px-3 py-2 rounded-xl hover:bg-slate-100">${esc(m.label)}</a>`).join('')}
              </nav>
            </div>
            <div class="bg-slate-50 border-t border-slate-200/80 py-2 px-4 overflow-x-auto">
              <div class="max-w-7xl mx-auto flex items-center justify-between gap-2 min-w-max sm:min-w-0 text-xs font-semibold">
                <div class="flex items-center gap-2">
                  ${idn.quickShortcuts.map(qs => `
                    <a href="${esc(qs.href)}" ${qs.href.startsWith('http') ? 'target="_blank" rel="noopener noreferrer"' : ''} class="px-3 py-1 rounded-full bg-white border border-slate-200 hover:border-amber-400 text-slate-700 flex items-center gap-1.5">
                      <span>${esc(qs.icon)}</span><span>${esc(qs.label)}</span>
                    </a>
                  `).join('')}
                </div>
                <a href="https://wa.me/${esc(md.waNumber)}" target="_blank" rel="noopener noreferrer" class="px-3 py-1 rounded-full lp-primary-bg text-white font-bold flex items-center gap-1.5">
                  <i class="fa-brands fa-whatsapp text-amber-300"></i> ${esc(off.phoneWa)}
                </a>
              </div>
            </div>
          </header>
        `,

        hero: () => `
          <section id="sec-hero" class="lp-primary-bg ${heroPatCls} text-white py-12 sm:py-16 px-4 sm:px-6">
            <div class="max-w-7xl mx-auto">
              <div class="grid lg:grid-cols-12 gap-8 items-center">
                <div class="lg:col-span-7 space-y-4">
                  <span class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-black/25 border border-white/20 text-amber-300 text-xs font-bold">
                    <i class="fa-solid fa-certificate"></i> ${esc(idn.officialBadge)}
                  </span>
                  <p class="text-xs sm:text-sm font-bold uppercase tracking-widest text-amber-200">${esc(hr.greeting)}</p>
                  <h1 class="text-3xl sm:text-5xl font-extrabold tracking-tight leading-tight">${esc(hr.title)}</h1>
                  <p class="text-sm sm:text-base text-white/90 leading-relaxed max-w-2xl">${esc(hr.description)}</p>
                  <div class="flex flex-wrap gap-3 pt-2">
                    <a href="${esc(hr.cta1Href)}" class="px-6 py-3 lp-radius lp-accent-bg text-slate-950 font-extrabold text-sm shadow-lg flex items-center gap-2">
                      <i class="fa-solid fa-comments"></i> ${esc(hr.cta1Text)}
                    </a>
                    <a href="${esc(hr.cta2Href)}" class="px-6 py-3 lp-radius bg-white/15 hover:bg-white/25 border border-white/25 text-white font-bold text-sm flex items-center gap-2">
                      <i class="fa-solid fa-layer-group"></i> ${esc(hr.cta2Text)}
                    </a>
                  </div>
                </div>
                <div class="lg:col-span-5">
                  <div class="bg-black/25 backdrop-blur-md border border-white/20 lp-radius p-5 sm:p-6 space-y-4">
                    <div class="flex items-center justify-between border-b border-white/15 pb-3">
                      <span class="text-xs font-extrabold uppercase tracking-wider text-amber-300">Ringkasan Layanan ${esc(st.selectedYear)}</span>
                      <span class="px-2.5 py-0.5 rounded-full bg-emerald-500/20 text-emerald-200 text-[11px] font-bold">${esc(hr.statusBadge)}</span>
                    </div>
                    <div class="grid grid-cols-2 gap-3">
                      <div class="bg-white/10 lp-radius p-4">
                        <div class="text-2xl sm:text-3xl font-extrabold">${st.summary.totalNikah}</div>
                        <div class="text-xs text-white/80 mt-0.5">Peristiwa Nikah</div>
                      </div>
                      <div class="bg-white/10 lp-radius p-4">
                        <div class="text-2xl sm:text-3xl font-extrabold text-amber-300">${esc(st.summary.ikm)}</div>
                        <div class="text-xs text-white/80 mt-0.5">Kepuasan Masyarakat</div>
                      </div>
                      <div class="bg-white/10 lp-radius p-4">
                        <div class="text-2xl sm:text-3xl font-extrabold">${st.summary.pesertaBimwin}</div>
                        <div class="text-xs text-white/80 mt-0.5">Peserta Bimwin</div>
                      </div>
                      <div class="bg-white/10 lp-radius p-4">
                        <div class="text-2xl sm:text-3xl font-extrabold">${st.summary.rujuk}</div>
                        <div class="text-xs text-white/80 mt-0.5">Peristiwa Rujuk</div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>

              <div id="hero-cards-grid" class="mt-10 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                ${hr.cards.map((c, idx) => `
                  <div onclick="openDetailModal('hero', ${idx})" class="cursor-pointer ${cardCls} text-slate-800 lp-radius p-5 border-b-4 lp-accent-border hover:-translate-y-1 transition-all">
                    <div class="w-11 h-11 lp-radius lp-primary-bg text-white flex items-center justify-center text-xl mb-3">${esc(c.icon)}</div>
                    <h3 class="font-extrabold text-base text-slate-900 mb-1">${esc(c.title)}</h3>
                    <p class="text-xs text-slate-600 leading-relaxed mb-3">${esc(c.subtitle)}</p>
                    <span class="text-xs font-bold lp-primary-text flex items-center gap-1">Cek Persyaratan <i class="fa-solid fa-arrow-right text-[10px]"></i></span>
                  </div>
                `).join('')}
              </div>
            </div>
          </section>
        `,

        petugas: () => `
          <section id="sec-petugas" class="py-14 px-4 sm:px-6 bg-white border-b border-slate-200">
            <div class="max-w-7xl mx-auto">
              <div class="text-center max-w-2xl mx-auto mb-10">
                <span class="px-3 py-1 rounded-full bg-slate-100 lp-primary-text text-xs font-extrabold uppercase">SDM KUA Lembeyan</span>
                <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 mt-2">Profil Petugas KUA Kecamatan Lembeyan</h2>
              </div>
              <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
                ${visiblePetugas.map(p => {
                  const initials = p.nama.split(' ').slice(0, 2).map(w => w[0]).join('').toUpperCase();
                  return `
                    <div class="${cardCls} lp-radius p-5 text-center space-y-3">
                      ${p.fotoUrl
                        ? `<img src="${p.fotoUrl}" alt="${esc(p.nama)}" class="w-20 h-20 mx-auto object-cover lp-radius border-2 lp-accent-border" />`
                        : `<div class="w-20 h-20 mx-auto lp-radius lp-primary-bg text-amber-300 font-extrabold text-2xl flex items-center justify-center border-2 lp-accent-border">${initials}</div>`
                      }
                      <div>
                        <span class="inline-block px-2.5 py-0.5 rounded-full bg-amber-100 text-amber-900 text-[11px] font-bold mb-1">${esc(p.jabatan)}</span>
                        <h3 class="font-extrabold text-sm text-slate-900">${esc(p.nama)}</h3>
                        <p class="text-[11px] text-slate-500 mt-0.5">${esc(p.nip)}</p>
                      </div>
                      <p class="text-xs text-slate-600 pt-2 border-t border-slate-100">${esc(p.tugas)}</p>
                    </div>
                  `;
                }).join('')}
              </div>
            </div>
          </section>
        `,

        statistik: () => `
          <section id="sec-statistik" class="py-14 px-4 sm:px-6 border-b border-slate-200">
            <div class="max-w-7xl mx-auto space-y-6">
              <div class="flex flex-wrap items-end justify-between gap-3">
                <div>
                  <span class="px-3 py-1 rounded-full bg-amber-100 text-amber-900 text-xs font-extrabold uppercase">Transparansi Data</span>
                  <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 mt-2">Statistik Pernikahan & Layanan</h2>
                </div>
                <div class="flex items-center gap-1.5 bg-white p-1.5 rounded-xl border border-slate-200">
                  ${Object.keys(st.years).map(y => `
                    <button onclick="changeChartYear('${y}')" class="px-3 py-1.5 rounded-lg text-xs font-bold ${y === st.selectedYear ? 'lp-primary-bg text-white' : 'text-slate-600 hover:bg-slate-100'}">${y}</button>
                  `).join('')}
                </div>
              </div>
              <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
                <div class="${cardCls} lp-radius p-5">
                  <div class="text-xs font-bold text-slate-500 uppercase">Total Nikah</div>
                  <div class="text-2xl sm:text-3xl font-extrabold lp-primary-text mt-1">${st.summary.totalNikah}</div>
                </div>
                <div class="${cardCls} lp-radius p-5">
                  <div class="text-xs font-bold text-slate-500 uppercase">Rata-rata / Bulan</div>
                  <div class="text-2xl sm:text-3xl font-extrabold text-slate-900 mt-1">${esc(st.summary.rataBulan)}</div>
                </div>
                <div class="${cardCls} lp-radius p-5">
                  <div class="text-xs font-bold text-slate-500 uppercase">Peristiwa Rujuk</div>
                  <div class="text-2xl sm:text-3xl font-extrabold text-slate-900 mt-1">${st.summary.rujuk}</div>
                </div>
                <div class="${cardCls} lp-radius p-5">
                  <div class="text-xs font-bold text-slate-500 uppercase">Peserta Bimwin</div>
                  <div class="text-2xl sm:text-3xl font-extrabold lp-accent-text mt-1">${st.summary.pesertaBimwin}</div>
                </div>
              </div>
              <div class="${cardCls} lp-radius p-5 sm:p-6">
                <h3 class="font-bold text-sm sm:text-base text-slate-800 mb-4">Grafik Bulanan Pernikahan & Rujuk/Cerai (Tahun ${esc(st.selectedYear)})</h3>
                <div class="h-72 w-full">
                  <canvas id="lp-stats-chart"></canvas>
                </div>
              </div>
            </div>
          </section>
        `,

        mandiri: () => `
          <section id="sec-mandiri" class="py-14 px-4 sm:px-6 bg-white border-b border-slate-200">
            <div class="max-w-7xl mx-auto space-y-8">
              <div class="text-center max-w-2xl mx-auto">
                <span class="px-3 py-1 rounded-full bg-slate-100 lp-primary-text text-xs font-extrabold uppercase">Layanan Digital Mandiri</span>
                <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 mt-2">Konsultasi Online, Kalkulator Zakat & Wakaf</h2>
              </div>
              <div class="grid lg:grid-cols-2 gap-6">
                <div class="${cardCls} lp-radius p-6 space-y-4">
                  <h3 class="font-extrabold text-lg text-slate-900 flex items-center gap-2">
                    <i class="fa-brands fa-whatsapp lp-primary-text text-xl"></i> Konsultasi Online KUA Lembeyan
                  </h3>
                  <form onsubmit="sendKonsultasiWa(event)" class="space-y-3">
                    <input type="text" id="k-nama" required placeholder="Nama Lengkap Anda" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs bg-white" />
                    <div class="grid sm:grid-cols-2 gap-3">
                      <select id="k-desa" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs bg-white">
                        <option value="Kel. Lembeyan Kulon">Kel. Lembeyan Kulon</option>
                        <option value="Desa Lembeyan Wetan">Desa Lembeyan Wetan</option>
                        <option value="Desa Dukuh">Desa Dukuh</option>
                        <option value="Desa Kediren">Desa Kediren</option>
                        <option value="Desa Kedungpanji">Desa Kedungpanji</option>
                        <option value="Desa Krowe">Desa Krowe</option>
                        <option value="Desa Nguri">Desa Nguri</option>
                        <option value="Desa Pupus">Desa Pupus</option>
                        <option value="Desa Tapen">Desa Tapen</option>
                        <option value="Desa Tunggur">Desa Tunggur</option>
                      </select>
                      <select id="k-topik" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs bg-white">
                        ${md.topics.map(tp => `<option value="${esc(tp)}">${esc(tp)}</option>`).join('')}
                      </select>
                    </div>
                    <textarea id="k-pesan" rows="3" required placeholder="Tuliskan pertanyaan atau jadwal konsultasi..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs bg-white"></textarea>
                    <button type="submit" class="w-full py-3 rounded-xl lp-primary-bg text-white font-bold text-xs sm:text-sm flex items-center justify-center gap-2">
                      <i class="fa-brands fa-whatsapp text-amber-300"></i> Kirim ke WhatsApp (${esc(off.phoneWa)})
                    </button>
                  </form>
                </div>

                <div class="space-y-4">
                  <div class="${cardCls} lp-radius p-6 space-y-3">
                    <h3 class="font-extrabold text-lg text-slate-900 flex items-center gap-2">
                      <i class="fa-solid fa-calculator lp-accent-text"></i> Kalkulator Zakat (2,5%)
                    </h3>
                    <div class="grid sm:grid-cols-2 gap-3">
                      <select id="z-tipe" onchange="hitungZakatLp()" class="px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white">
                        <option value="bulan">Zakat Penghasilan (Per Bulan)</option>
                        <option value="tahun">Zakat Maal (Per Tahun)</option>
                      </select>
                      <input type="number" id="z-val" oninput="hitungZakatLp()" placeholder="Nominal (Rp)" class="px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
                    </div>
                    <div class="bg-slate-50 p-3.5 rounded-xl border border-slate-200 flex items-center justify-between text-xs">
                      <div>
                        <div class="text-slate-500">Nisab 85gr Emas: <strong id="z-nisab">Rp ${nisabBulan.toLocaleString('id-ID')}/bln</strong></div>
                        <div id="z-status" class="font-bold text-slate-600 mt-0.5">Masukkan nominal harta/penghasilan</div>
                      </div>
                      <div id="z-hasil" class="text-lg font-extrabold lp-primary-text">Rp 0</div>
                    </div>
                  </div>

                  <div class="lp-hf-bg text-white lp-radius p-5 space-y-2">
                    <h4 class="font-bold text-sm text-amber-300">${esc(md.wakafTitle)}</h4>
                    <p class="text-xs text-white/85">${esc(md.wakafDesc)}</p>
                    <ul class="text-xs text-white/90 space-y-1 pt-1">
                      ${md.wakafSteps.map(s => `<li>• ${esc(s)}</li>`).join('')}
                    </ul>
                  </div>
                </div>
              </div>
            </div>
          </section>
        `,

        materi: () => `
          <section id="sec-materi" class="py-14 px-4 sm:px-6 border-b border-slate-200">
            <div class="max-w-7xl mx-auto space-y-6">
              <div class="flex flex-wrap items-end justify-between gap-3">
                <div>
                  <span class="px-3 py-1 rounded-full bg-amber-100 text-amber-900 text-xs font-extrabold uppercase">Edukasi & Dokumen</span>
                  <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 mt-2">Materi Bimwin & Arsip Digital</h2>
                </div>
                <div class="flex flex-wrap gap-1.5">
                  ${['Semua', 'Modul PDF', 'Video', 'Arsip Digital'].map(cat => `
                    <button onclick="setMateriFilter('${cat}')" class="px-3.5 py-1.5 rounded-xl text-xs font-bold ${lpMateriFilter === cat ? 'lp-primary-bg text-white' : 'bg-white border border-slate-200 text-slate-700'}">${cat}</button>
                  `).join('')}
                </div>
              </div>
              <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-5">
                ${materi.filter(m => lpMateriFilter === 'Semua' || m.kategori === lpMateriFilter).map(m => `
                  <div class="${cardCls} lp-radius p-5 flex flex-col justify-between">
                    <div>
                      <div class="flex items-center justify-between text-[11px] font-bold mb-2">
                        <span class="px-2.5 py-0.5 rounded-lg bg-slate-100 lp-primary-text">${esc(m.kategori)}</span>
                        <span class="text-slate-400">${esc(m.meta)}</span>
                      </div>
                      <h3 class="font-extrabold text-base text-slate-900 mb-1.5">${esc(m.judul)}</h3>
                      <p class="text-xs text-slate-600 leading-relaxed mb-4">${esc(m.deskripsi)}</p>
                    </div>
                    <a href="${esc(m.url)}" target="_blank" rel="noopener noreferrer" class="text-xs font-extrabold lp-primary-text hover:underline flex items-center gap-1.5 pt-3 border-t border-slate-100">
                      <span>Buka Dokumen / Materi</span> <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
                    </a>
                  </div>
                `).join('')}
              </div>
            </div>
          </section>
        `,

        testimoni: () => `
          <section id="sec-testimoni" class="py-14 px-4 sm:px-6 bg-white border-b border-slate-200">
            <div class="max-w-7xl mx-auto space-y-8">
              <div class="text-center max-w-2xl mx-auto">
                <span class="px-3 py-1 rounded-full bg-slate-100 lp-primary-text text-xs font-extrabold uppercase">Indeks Kepuasan</span>
                <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 mt-2">Apa Kata Mereka?</h2>
              </div>
              <div class="grid md:grid-cols-3 gap-5">
                ${testimoni.map(tm => `
                  <div class="${cardCls} lp-radius p-5 space-y-3">
                    <div class="flex items-center justify-between">
                      <span class="text-amber-400 text-xs">${'<i class="fa-solid fa-star"></i>'.repeat(tm.rating || 5)}</span>
                      <span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-slate-100 text-slate-600">${esc(tm.layanan)}</span>
                    </div>
                    <p class="text-xs text-slate-600 italic leading-relaxed">“${esc(tm.isi)}”</p>
                    <div class="pt-2 border-t border-slate-100">
                      <div class="font-extrabold text-xs text-slate-900">${esc(tm.nama)}</div>
                      <div class="text-[11px] text-slate-500">${esc(tm.desa)}</div>
                    </div>
                  </div>
                `).join('')}
              </div>
            </div>
          </section>
        `,

        kontak: () => `
          <section id="sec-kontak" class="py-14 px-4 sm:px-6">
            <div class="max-w-7xl mx-auto lp-hf-bg text-white lp-radius overflow-hidden grid lg:grid-cols-12 shadow-lg">
              <div class="lg:col-span-6 p-6 sm:p-8 space-y-4">
                <span class="px-3 py-1 rounded-full bg-white/10 text-amber-300 text-xs font-bold">Kontak & Lokasi</span>
                <h2 class="text-2xl font-extrabold">${esc(idn.instansiTitle)}</h2>
                <div class="space-y-3 text-xs sm:text-sm text-white/90">
                  <p><strong class="text-amber-300 block text-xs">Alamat Kantor:</strong> ${esc(off.address)}</p>
                  <p><strong class="text-amber-300 block text-xs">Telepon / WhatsApp:</strong> ${esc(off.phoneWa)}</p>
                  <p><strong class="text-amber-300 block text-xs">Email:</strong> ${esc(off.email)}</p>
                  <p><strong class="text-amber-300 block text-xs">Jam Operasional:</strong> ${esc(off.hours)}</p>
                </div>
              </div>
              <div class="lg:col-span-6 min-h-[260px]">
                <iframe title="Peta KUA Lembeyan" src="${esc(off.mapsEmbedUrl)}" class="w-full h-full min-h-[260px] border-0" loading="lazy"></iframe>
              </div>
            </div>
          </section>
        `,

        footer: () => `
          <footer id="sec-footer" class="lp-hf-bg text-white/85 pt-12 pb-8 px-4 sm:px-6 border-t border-white/10">
            <div class="max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-white/15">
              <div class="space-y-2.5">
                <h3 class="font-extrabold text-white text-base">${esc(idn.instansiTitle)}</h3>
                <p class="text-xs leading-relaxed">${esc(off.address)}</p>
                <p class="text-xs">WA: ${esc(off.phoneWa)} | ${esc(off.hours)}</p>
              </div>
              <div class="lg:col-span-2">
                <h4 class="font-bold text-xs uppercase tracking-wider text-amber-300 mb-3">9 Layanan KUA Kecamatan Lembeyan</h4>
                <div class="grid sm:grid-cols-2 gap-1.5 text-xs">
                  ${footerServices.map((s, idx) => `
                    <button onclick="openDetailModal('footer', ${idx})" class="text-left hover:text-amber-300 flex items-center gap-1.5">
                      <i class="fa-solid fa-chevron-right text-[9px] text-amber-400"></i>
                      <span>${esc(s.title)}</span>
                    </button>
                  `).join('')}
                </div>
              </div>
              <div class="space-y-2 text-xs">
                <h4 class="font-bold uppercase tracking-wider text-amber-300 mb-3">Tautan Resmi</h4>
                <div><a href="${esc(off.kemenagUrl)}" target="_blank" rel="noopener noreferrer" class="hover:text-amber-300">Kementerian Agama RI</a></div>
                <div><a href="${esc(off.simkahUrl)}" target="_blank" rel="noopener noreferrer" class="hover:text-amber-300">SIMKAH Web</a></div>
                <div class="flex gap-3 pt-2 text-base">
                  <a href="${esc(off.instagramUrl)}" target="_blank" rel="noopener noreferrer" class="hover:text-amber-300"><i class="fa-brands fa-instagram"></i></a>
                  <a href="${esc(off.facebookUrl)}" target="_blank" rel="noopener noreferrer" class="hover:text-amber-300"><i class="fa-brands fa-facebook"></i></a>
                  <a href="${esc(off.youtubeUrl)}" target="_blank" rel="noopener noreferrer" class="hover:text-amber-300"><i class="fa-brands fa-youtube"></i></a>
                </div>
              </div>
            </div>
            <div class="max-w-7xl mx-auto pt-6 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-white/70">
              <p>${esc(off.copyright)}</p>
              <a href="#sec-hero" class="px-3.5 py-1.5 rounded-xl bg-white/10 hover:bg-white/20 text-amber-300 font-bold">
                Kembali ke Atas <i class="fa-solid fa-arrow-up ml-1"></i>
              </a>
            </div>
          </footer>
        `
      };

      return t.sectionsOrder
        .filter(s => s.visible && sectionRenderers[s.id])
        .map(s => sectionRenderers[s.id]())
        .join('');
    }

    function renderLandingPreview() {
      const root = document.getElementById('lp-root');
      if (!root) return;
      root.innerHTML = buildLandingPageInnerHtml(siteConfig);
      initLpChart();
    }

    function initLpChart() {
      const canvas = document.getElementById('lp-stats-chart');
      if (!canvas) return;
      if (lpChart) lpChart.destroy();
      const st = siteConfig.statistik;
      const yrObj = st.years[st.selectedYear] || Object.values(st.years)[0];
      lpChart = new Chart(canvas.getContext('2d'), {
        type: 'bar',
        data: {
          labels: ['Jan', 'Feb', 'Mar', 'Apr', 'Mei', 'Jun', 'Jul', 'Agu', 'Sep', 'Okt', 'Nov', 'Des'],
          datasets: [
            { label: 'Pernikahan', data: yrObj.nikah, backgroundColor: siteConfig.theme.primaryColor, borderRadius: 6 },
            { label: 'Rujuk / Cerai', data: yrObj.rujukCerai, backgroundColor: siteConfig.theme.accentColor, borderRadius: 6 }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          scales: { y: { beginAtZero: true } }
        }
      });
    }

    // ==================== INTERAKSI DI PREVIEW ====================
    function changeChartYear(y) {
      siteConfig.statistik.selectedYear = y;
      saveSiteConfig();
    }

    function setMateriFilter(cat) {
      lpMateriFilter = cat;
      renderLandingPreview();
    }

    function sendKonsultasiWa(e) {
      e.preventDefault();
      const nama = document.getElementById('k-nama').value.trim();
      const desa = document.getElementById('k-desa').value;
      const topik = document.getElementById('k-topik').value;
      const pesan = document.getElementById('k-pesan').value.trim();

      const text = siteConfig.mandiri.waTemplate
        .replace('{nama}', nama)
        .replace('{desa}', desa)
        .replace('{topik}', topik)
        .replace('{pesan}', pesan);

      window.open(`https://wa.me/${siteConfig.mandiri.waNumber}?text=${encodeURIComponent(text)}`, '_blank', 'noopener,noreferrer');
    }

    function hitungZakatLp() {
      const tipe = document.getElementById('z-tipe').value;
      const val = parseFloat(document.getElementById('z-val').value) || 0;
      const nisabTahun = siteConfig.mandiri.goldPricePerGram * 85;
      const nisab = tipe === 'bulan' ? Math.round(nisabTahun / 12) : nisabTahun;

      document.getElementById('z-nisab').textContent = `Rp ${nisab.toLocaleString('id-ID')}/${tipe === 'bulan' ? 'bln' : 'thn'}`;
      const stEl = document.getElementById('z-status');
      const resEl = document.getElementById('z-hasil');

      if (val <= 0) {
        stEl.textContent = 'Masukkan nominal harta/penghasilan';
        resEl.textContent = 'Rp 0';
        return;
      }
      if (val >= nisab) {
        stEl.textContent = 'Wajib Zakat (Mencapai Nisab)';
        resEl.textContent = `Rp ${Math.round(val * 0.025).toLocaleString('id-ID')}`;
      } else {
        stEl.textContent = 'Belum Mencapai Nisab';
        resEl.textContent = 'Rp 0';
      }
    }

    function openDetailModal(type, idx) {
      const item = type === 'hero' ? siteConfig.hero.cards[idx] : siteConfig.footerServices[idx];
      document.getElementById('lp-modal-title').textContent = item.title;
      document.getElementById('lp-modal-content').textContent = type === 'hero' ? item.requirements : item.detail;
      document.getElementById('lp-modal-wa').href = `https://wa.me/${siteConfig.mandiri.waNumber}?text=${encodeURIComponent(`Assalamu'alaikum KUA Lembeyan, saya ingin bertanya mengenai ${item.title}.`)}`;
      document.getElementById('lp-detail-modal').classList.remove('hidden');
    }

    function closeLpDetailModal() {
      document.getElementById('lp-detail-modal').classList.add('hidden');
    }

    // ==================== UNDUH FILE index.html MANDIRI SIAP DEPLOY VERCEL ====================
    function downloadStandaloneIndexHtml() {
      const t = siteConfig.theme;
      const bodyHtml = buildLandingPageInnerHtml(siteConfig);
      const serializedCfg = JSON.stringify(siteConfig);

      const fullHtml = `<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>${esc(siteConfig.identity.instansiTitle)} — ${esc(siteConfig.identity.instansiSubtitle)}</title>
  <script src="https://cdn.tailwindcss.com"><\/script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=Poppins:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <script src="https://cdn.jsdelivr.net/npm/chart.js"><\/script>
  <style>
    :root {
      --kua-primary: ${t.primaryColor};
      --kua-secondary: ${t.secondaryColor};
      --kua-accent: ${t.accentColor};
      --kua-bg: ${t.bgColor};
      --kua-text: ${t.textColor};
      --kua-hf: ${t.headerFooterColor};
      --kua-font: ${t.fontFamily};
      --kua-font-size: ${t.baseFontSize};
      --kua-radius: ${t.borderRadius};
      --ticker-speed: ${siteConfig.identity.tickerSpeed}s;
    }
    body { font-family: var(--kua-font); font-size: var(--kua-font-size); background-color: var(--kua-bg); color: var(--kua-text); }
    .lp-primary-bg { background-color: var(--kua-primary); }
    .lp-secondary-bg { background-color: var(--kua-secondary); }
    .lp-accent-bg { background-color: var(--kua-accent); }
    .lp-hf-bg { background-color: var(--kua-hf); }
    .lp-primary-text { color: var(--kua-primary); }
    .lp-accent-text { color: var(--kua-accent); }
    .lp-accent-border { border-color: var(--kua-accent); }
    .lp-radius { border-radius: var(--kua-radius); }
    .lp-card-elevated { background-color: #ffffff; box-shadow: 0 10px 25px -5px rgba(15, 23, 42, 0.08); border: 1px solid rgba(226, 232, 240, 0.7); }
    .lp-card-bordered { background-color: #ffffff; border: 2px solid #cbd5e1; }
    .lp-card-glass { background-color: rgba(255, 255, 255, 0.88); backdrop-filter: blur(10px); border: 1px solid rgba(255, 255, 255, 0.9); }
    .hero-pattern-islamic { background-image: radial-gradient(rgba(255, 255, 255, 0.14) 1.2px, transparent 1.2px), radial-gradient(rgba(251, 191, 36, 0.15) 1.2px, transparent 1.2px); background-size: 28px 28px; background-position: 0 0, 14px 14px; }
    .hero-pattern-gradient { background-image: linear-gradient(135deg, rgba(255,255,255,0.08) 0%, rgba(0,0,0,0.22) 100%); }
    @keyframes marqueeScroll { 0% { transform: translateX(0%); } 100% { transform: translateX(-50%); } }
    .lp-marquee { display: inline-flex; white-space: nowrap; animation: marqueeScroll var(--ticker-speed) linear infinite; }
    .lp-marquee:hover { animation-play-state: paused; }
  </style>
</head>
<body class="antialiased">
  <div id="app">${bodyHtml}</div>

  <div id="lp-detail-modal" class="hidden fixed inset-0 z-50 bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-lg w-full p-6 shadow-2xl border border-slate-200 relative space-y-4">
      <button onclick="closeDetailModal()" class="absolute top-4 right-4 w-9 h-9 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-600 flex items-center justify-center"><i class="fa-solid fa-xmark"></i></button>
      <span class="inline-block px-3 py-1 rounded-full bg-emerald-100 text-emerald-800 text-xs font-bold">Standar Pelayanan KUA Lembeyan</span>
      <h3 id="lp-modal-title" class="text-xl font-extrabold text-slate-900"></h3>
      <div id="lp-modal-content" class="text-xs sm:text-sm text-slate-600 bg-slate-50 p-4 rounded-2xl border border-slate-200 whitespace-pre-line leading-relaxed max-h-[55vh] overflow-y-auto"></div>
      <div class="flex justify-end gap-2 pt-2">
        <button onclick="closeDetailModal()" class="px-4 py-2 rounded-xl bg-slate-100 text-slate-700 font-bold text-xs">Tutup</button>
        <a id="lp-modal-wa" href="#" target="_blank" rel="noopener noreferrer" class="px-4 py-2 rounded-xl lp-primary-bg text-white font-bold text-xs flex items-center gap-1.5"><i class="fa-brands fa-whatsapp"></i> Tanya Petugas via WA</a>
      </div>
    </div>
  </div>

  <script>
    const CFG = ${serializedCfg};
    let chartInst = null;
    function renderChart() {
      const c = document.getElementById('lp-stats-chart');
      if (!c) return;
      if (chartInst) chartInst.destroy();
      const yObj = CFG.statistik.years[CFG.statistik.selectedYear] || Object.values(CFG.statistik.years)[0];
      chartInst = new Chart(c.getContext('2d'), {
        type: 'bar',
        data: {
          labels: ['Jan', 'Feb', 'Mar', 'Apr', 'Mei', 'Jun', 'Jul', 'Agu', 'Sep', 'Okt', 'Nov', 'Des'],
          datasets: [
            { label: 'Pernikahan', data: yObj.nikah, backgroundColor: CFG.theme.primaryColor, borderRadius: 6 },
            { label: 'Rujuk / Cerai', data: yObj.rujukCerai, backgroundColor: CFG.theme.accentColor, borderRadius: 6 }
          ]
        },
        options: { responsive: true, maintainAspectRatio: false, scales: { y: { beginAtZero: true } } }
      });
    }
    function changeChartYear(y) { CFG.statistik.selectedYear = y; renderChart(); }
    function setMateriFilter(cat) {
      document.querySelectorAll('#sec-materi .grid > div').forEach(el => {
        const badge = el.querySelector('span')?.textContent?.trim();
        el.style.display = (cat === 'Semua' || badge === cat) ? '' : 'none';
      });
    }
    function sendKonsultasiWa(e) {
      e.preventDefault();
      const msg = CFG.mandiri.waTemplate
        .replace('{nama}', document.getElementById('k-nama').value.trim())
        .replace('{desa}', document.getElementById('k-desa').value)
        .replace('{topik}', document.getElementById('k-topik').value)
        .replace('{pesan}', document.getElementById('k-pesan').value.trim());
      window.open('https://wa.me/' + CFG.mandiri.waNumber + '?text=' + encodeURIComponent(msg), '_blank', 'noopener,noreferrer');
    }
    function hitungZakatLp() {
      const tipe = document.getElementById('z-tipe').value;
      const val = parseFloat(document.getElementById('z-val').value) || 0;
      const nisabTahun = CFG.mandiri.goldPricePerGram * 85;
      const nisab = tipe === 'bulan' ? Math.round(nisabTahun / 12) : nisabTahun;
      document.getElementById('z-nisab').textContent = 'Rp ' + nisab.toLocaleString('id-ID') + (tipe === 'bulan' ? '/bln' : '/thn');
      const stEl = document.getElementById('z-status');
      const resEl = document.getElementById('z-hasil');
      if (val <= 0) { stEl.textContent = 'Masukkan nominal harta/penghasilan'; resEl.textContent = 'Rp 0'; return; }
      if (val >= nisab) { stEl.textContent = 'Wajib Zakat (Mencapai Nisab)'; resEl.textContent = 'Rp ' + Math.round(val * 0.025).toLocaleString('id-ID'); }
      else { stEl.textContent = 'Belum Mencapai Nisab'; resEl.textContent = 'Rp 0'; }
    }
    function openDetailModal(type, idx) {
      const item = type === 'hero' ? CFG.hero.cards[idx] : CFG.footerServices[idx];
      document.getElementById('lp-modal-title').textContent = item.title;
      document.getElementById('lp-modal-content').textContent = type === 'hero' ? item.requirements : item.detail;
      document.getElementById('lp-modal-wa').href = 'https://wa.me/' + CFG.mandiri.waNumber + '?text=' + encodeURIComponent("Assalamu'alaikum KUA Lembeyan, saya ingin bertanya mengenai " + item.title + ".");
      document.getElementById('lp-detail-modal').classList.remove('hidden');
    }
    function closeDetailModal() { document.getElementById('lp-detail-modal').classList.add('hidden'); }
    window.addEventListener('DOMContentLoaded', renderChart);
  <\/script>
</body>
</html>`;

      const blob = new Blob([fullHtml], { type: 'text/html;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'index.html';
      a.click();
      URL.revokeObjectURL(url);
      showToast('File index.html terupdate berhasil diunduh & siap deploy ke Vercel!');
    }

    // ==================== INISIALISASI HALAMAN ====================
    window.addEventListener('DOMContentLoaded', () => {
      applyCssTheme();
      if (sessionStorage.getItem(SESSION_KEY) === '1') {
        enterCms();
      } else {
        // Otomatis masuk ke demo agar siap langsung digunakan
        quickDemoLogin();
      }
    });
  </script>
</body>
</html>

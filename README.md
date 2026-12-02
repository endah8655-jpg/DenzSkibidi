<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#071326">
  <meta name="description" content="DenzSkibidi — katalog layanan digital dan jasa kreatif.">
  <title>DenzSkibidi — Digital Service</title>
  <style>
    :root{
      --bg:#071326; --bg2:#0a1c35; --panel:#102744; --panel2:#0d213b;
      --line:#24466c; --blue:#2697ff; --cyan:#69d5ff; --text:#f2f8ff;
      --muted:#a9bfd6; --shadow:0 12px 28px rgba(0,0,0,.25);
    }
    *{box-sizing:border-box}
    html{scroll-behavior:smooth}
    body{margin:0;background:radial-gradient(ellipse at 50% -20%,#123b68 0%,var(--bg) 48%);color:var(--text);font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif}
    a{color:inherit;text-decoration:none}
    button,input,select,textarea{font:inherit}
    .wrap{width:min(1120px,calc(100% - 36px));margin:auto}
    header{position:sticky;top:0;z-index:20;background:rgba(7,19,38,.88);backdrop-filter:blur(14px);border-bottom:1px solid rgba(105,213,255,.2)}
    .nav{height:72px;display:flex;align-items:center;justify-content:space-between}
    .brand{display:flex;align-items:center;gap:11px;font-size:20px;font-weight:850;letter-spacing:.2px}
    .brand-mark{width:39px;height:39px;border-radius:13px;display:grid;place-items:center;background:linear-gradient(145deg,#54c9ff,#1269d9);box-shadow:0 5px 18px #168bff55;font-weight:950;color:#06162b}
    .navlinks{display:flex;gap:26px;color:var(--muted);font-size:14px}
    .navlinks a:hover{color:var(--cyan)}
    .menu-btn{display:none;background:transparent;color:white;border:1px solid var(--line);border-radius:12px;padding:9px 12px}
    .hero{padding:64px 0 40px;display:grid;grid-template-columns:1.15fr .85fr;gap:30px;align-items:center}
    .eyebrow{display:inline-flex;gap:8px;align-items:center;border:1px solid #2a659b;background:#0b2a4b;color:#8bdcff;padding:8px 13px;border-radius:99px;font-size:12px;font-weight:750;letter-spacing:1px}
    h1{font-size:clamp(38px,6vw,66px);line-height:1.02;letter-spacing:-2px;margin:20px 0 16px}
    h1 span{background:linear-gradient(90deg,#5acaff,#318cff 60%,#a2e9ff);-webkit-background-clip:text;background-clip:text;color:transparent}
    .lead{color:var(--muted);font-size:17px;line-height:1.8;max-width:590px}
    .actions{display:flex;gap:12px;flex-wrap:wrap;margin-top:25px}
    .btn{border:0;border-radius:13px;padding:13px 19px;font-weight:800;cursor:pointer;display:inline-flex;align-items:center;justify-content:center;gap:10px;transition:.2s}
    .btn-primary{background:linear-gradient(100deg,#2b9bff,#1672e6);color:white;box-shadow:0 7px 20px #1672e644}
    .btn-primary:hover{transform:translateY(-2px);filter:brightness(1.08)}
    .btn-ghost{border:1px solid #31577e;background:#102944;color:#dceeff}
    .hero-card{border:1px solid #28547c;background:linear-gradient(145deg,#12365a,#0c1e36);border-radius:25px;padding:25px;box-shadow:var(--shadow);position:relative;overflow:hidden}
    .hero-card:before{content:"";position:absolute;width:230px;height:230px;border-radius:50%;background:#168cff22;filter:blur(12px);right:-60px;top:-80px}
    .orb{width:100%;aspect-ratio:1.35;border-radius:20px;background:radial-gradient(circle at 50% 35%,#2b9bff55,transparent 48%),linear-gradient(135deg,#102d4d,#07172d);display:grid;place-items:center;border:1px solid #2a5279;position:relative}
    .orb-logo{font-size:clamp(42px,7vw,74px);font-weight:1000;letter-spacing:-5px;color:#eaf8ff;text-shadow:0 0 28px #36aaff99}
    .orb-logo b{color:#55c9ff}
    .hero-stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-top:15px}
    .stat{background:#0b2038;border:1px solid #23496e;border-radius:13px;padding:13px 10px;text-align:center}
    .stat strong{display:block;font-size:18px;color:#8cdbff}.stat small{color:var(--muted);font-size:11px}
    section{padding:38px 0}
    .section-head{display:flex;align-items:end;justify-content:space-between;gap:15px;margin-bottom:20px}
    h2{font-size:clamp(25px,4vw,34px);margin:0;letter-spacing:-.8px}
    .section-head p{margin:7px 0 0;color:var(--muted)}
    .text-link{color:#7ed7ff;font-weight:750}
    .quick-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}
    .quick{background:linear-gradient(145deg,#102b49,#0b1d34);border:1px solid var(--line);border-radius:18px;padding:20px;display:flex;align-items:center;gap:15px;transition:.2s}
    .quick:hover,.service-card:hover,.package:hover{transform:translateY(-3px);border-color:#4aaeff}
    .quick-icon{width:48px;height:48px;border-radius:15px;background:#123d68;color:#75d4ff;display:grid;place-items:center;font-size:22px}
    .quick strong{display:block}.quick small{color:var(--muted)}
    .service-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:17px}
    .service-card,.package{background:linear-gradient(150deg,#112b48,#0b1d33);border:1px solid #294d70;border-radius:19px;overflow:hidden;box-shadow:var(--shadow);transition:.2s}
    .service-art{height:150px;display:grid;place-items:center;background:radial-gradient(circle at 50% 45%,#258fe855,transparent 45%),linear-gradient(135deg,#173e65,#0a1b31);border-bottom:1px solid #294d70}
    .service-art span{font-size:54px;filter:drop-shadow(0 5px 10px #0008)}
    .service-body{padding:17px}
    .service-body h3,.package h3{margin:0 0 8px;font-size:18px}
    .muted{color:var(--muted);line-height:1.65}
    .price{font-size:23px;font-weight:900;color:#82d9ff;margin:13px 0}
    .btn-wide{width:100%}
    .package-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
    .package{padding:21px}
    .package p{margin:0 0 15px}
    .features{list-style:none;padding:0;margin:15px 0;color:#c4d7e9;display:grid;gap:9px;font-size:14px}
    .features li:before{content:"✓";color:#69d2ff;font-weight:900;margin-right:9px}
    .tag{display:inline-block;background:#123c65;color:#8bdcff;border:1px solid #28649a;padding:5px 9px;border-radius:30px;font-size:11px;font-weight:800;margin-bottom:12px}
    .notice{border:1px solid #6c5b37;background:#332b1b;color:#ffe2a3;padding:13px 15px;border-radius:13px;margin-bottom:17px;font-size:13px}
    .track-grid{display:grid;grid-template-columns:1fr 1fr;gap:16px}
    .panel{border:1px solid var(--line);background:#102740;border-radius:19px;padding:22px}
    .panel h3{margin:0 0 10px}
    .field{display:grid;gap:7px;margin:13px 0}
    label{font-size:13px;color:#c5d9eb;font-weight:700}
    input,select,textarea{width:100%;border:1px solid #345a7e;background:#091c31;color:white;border-radius:11px;padding:12px 13px;outline:none}
    input:focus,select:focus,textarea:focus{border-color:#54baff;box-shadow:0 0 0 3px #258fff22}
    .steps{display:grid;gap:15px}
    .step{display:flex;gap:13px;align-items:flex-start}
    .step-no{width:34px;height:34px;flex:none;border-radius:11px;background:#174a78;color:#8cddff;display:grid;place-items:center;font-weight:900}
    .step p{margin:4px 0 0;color:var(--muted);font-size:14px;line-height:1.55}
    .testimonial{border:1px dashed #315879;border-radius:16px;padding:25px;text-align:center;color:var(--muted)}
    footer{margin-top:35px;border-top:1px solid #285078;background:#061225;padding:30px 0;color:var(--muted)}
    .footer-row{display:flex;justify-content:space-between;gap:20px;align-items:center;flex-wrap:wrap}
    .footer-row strong{color:white;font-size:19px}
    .modal-backdrop{position:fixed;inset:0;background:#020914cc;display:none;align-items:center;justify-content:center;padding:18px;z-index:50}
    .modal-backdrop.show{display:flex}
    .modal{width:min(500px,100%);background:#102944;border:1px solid #3a6b97;border-radius:20px;padding:22px;box-shadow:0 20px 60px #0009;max-height:90vh;overflow:auto}
    .modal-top{display:flex;justify-content:space-between;align-items:center;gap:10px}
    .close{border:1px solid #345c80;background:#0a1d32;color:white;border-radius:10px;padding:7px 11px;cursor:pointer}
    .toast{display:none;margin-top:12px;color:#9be4ff;font-size:13px}
    @media(max-width:800px){.hero{grid-template-columns:1fr;padding-top:42px}.quick-grid{grid-template-columns:repeat(2,1fr)}.service-grid,.package-grid{grid-template-columns:repeat(2,1fr)}.track-grid{grid-template-columns:1fr}}
    @media(max-width:560px){.wrap{width:min(100% - 26px,1120px)}.nav{height:64px}.menu-btn{display:block}.navlinks{display:none;position:absolute;top:64px;left:0;right:0;background:#081a30;padding:18px 22px;border-bottom:1px solid var(--line);flex-direction:column;gap:17px}.navlinks.open{display:flex}.hero{gap:22px;padding-top:35px}h1{letter-spacing:-1.5px}.lead{font-size:15px}.quick-grid{grid-template-columns:repeat(2,1fr);gap:9px}.quick{padding:13px;gap:10px}.quick-icon{width:39px;height:39px}.service-grid,.package-grid{grid-template-columns:1fr}.service-art{height:130px}.section-head{align-items:flex-start;flex-direction:column}.hero-stats{gap:6px}.stat{padding:10px 5px}.stat strong{font-size:16px}}
  </style>
</head>
<body>
<header>
  <div class="wrap nav">
    <a class="brand" href="#home"><span class="brand-mark">DS</span><span>DENZ<span style="color:#66cfff">SKIBIDI</span></span></a>
    <button class="menu-btn" id="menuBtn" aria-label="Buka menu">☰</button>
    <nav class="navlinks" id="navLinks">
      <a href="#home">Beranda</a><a href="#layanan">Layanan</a><a href="#paket">Paket</a><a href="#pembayaran">Pembayaran</a><a href="#pesanan">Cek Pesanan</a><a href="#tentang">Tentang</a>
    </nav>
  </div>
</header>

<main>
  <div class="wrap hero" id="home">
    <div>
      <span class="eyebrow">✦ DIGITAL SERVICE • DENZSKIBIDI</span>
      <h1>Solusi digital<br><span>lebih praktis.</span></h1>
      <p class="lead">Selamat datang di DenzSkibidi! Temukan berbagai layanan digital dan jasa kreatif dengan proses pemesanan yang mudah, informasi paket yang jelas, serta pemantauan pesanan.</p>
      <div class="actions"><a class="btn btn-primary" href="#layanan">Jelajahi Layanan <span>→</span></a><a class="btn btn-ghost" href="#pesanan">Cek Pesanan</a></div>
    </div>
    <div class="hero-card">
      <div class="orb"><div class="orb-logo">DENZ<b>SKIBIDI</b></div></div>
      <div class="hero-stats">
        <div class="stat"><strong>Fast</strong><small>Respon admin</small></div>
        <div class="stat"><strong>Easy</strong><small>Order online</small></div>
        <div class="stat"><strong>Clear</strong><small>Info layanan</small></div>
      </div>
    </div>
  </div>

  <section class="wrap">
    <div class="quick-grid">
      <a class="quick" href="#paket"><span class="quick-icon">▣</span><span><strong>Joki Kontak</strong><small>Mulai Rp5.000</small></span></a>
      <a class="quick" href="#layanan"><span class="quick-icon">▻</span><span><strong>Video FS</strong><small>Mulai Rp5.000</small></span></a>
      <a class="quick" href="#layanan"><span class="quick-icon">◈</span><span><strong>Jasa Post Akun</strong><small>Mulai Rp1.000</small></span></a>
      <a class="quick" href="#layanan"><span class="quick-icon">▧</span><span><strong>Produk Digital</strong><small>Lihat katalog</small></span></a>
      <a class="quick" href="#pesanan"><span class="quick-icon">⌕</span><span><strong>Cek Pesanan</strong><small>Pantau progres</small></span></a>
      <a class="quick" href="#tentang"><span class="quick-icon">ⓘ</span><span><strong>Tentang</strong><small>Info DenzSkibidi</small></span></a>
    </div>
  </section>

  <section class="wrap" id="layanan">
    <div class="section-head"><div><h2>Pilih Layanan</h2><p>Temukan layanan yang sesuai dengan kebutuhanmu.</p></div><a class="text-link" href="#paket">Lihat paket →</a></div>
    <div class="service-grid">
      <article class="service-card"><div class="service-art"><span>📇</span></div><div class="service-body"><h3>Joki Kontak</h3><p class="muted">Layanan promosi kontak sesuai detail dan ketentuan yang disepakati.</p><div class="price">Rp5.000</div><button class="btn btn-primary btn-wide order-btn" data-service="Joki Kontak" data-price="Rp5.000">Lihat Paket →</button></div></article>
      <article class="service-card"><div class="service-art"><span>🎬</span></div><div class="service-body"><h3>Video FS</h3><p class="muted">Pembuatan video singkat sesuai konsep dan bahan yang kamu kirim.</p><div class="price">Rp5.000</div><button class="btn btn-primary btn-wide order-btn" data-service="Video FS" data-price="Rp5.000">Pesan Layanan →</button></div></article>
      <article class="service-card"><div class="service-art"><span>📣</span></div><div class="service-body"><h3>Jasa Post Akun</h3><p class="muted">Bantuan publikasi/posting akun sesuai kesepakatan.</p><div class="price">Rp1.000</div><button class="btn btn-primary btn-wide order-btn" data-service="Jasa Post Akun" data-price="Rp1.000">Lihat Paket →</button></div></article>
      <article class="service-card"><div class="service-art"><span>📦</span></div><div class="service-body"><h3>Produk Digital</h3><p class="muted">Katalog produk digital DenzSkibidi. Detail produk dapat ditambahkan.</p><div class="price">Cek katalog</div><button class="btn btn-primary btn-wide order-btn" data-service="Produk Digital" data-price="Hubungi admin">Lihat Produk →</button></div></article>
      <article class="service-card"><div class="service-art"><span>📱</span></div><div class="service-body"><h3>Tutor FYP TikTok</h3><p class="muted">Panduan dan bantuan sesuai paket yang tersedia.</p><div class="price">Rp25.000</div><button class="btn btn-primary btn-wide order-btn" data-service="Tutor FYP TikTok" data-price="Rp25.000">Pesan Produk →</button></div></article>
      <article class="service-card"><div class="service-art"><span>💬</span></div><div class="service-body"><h3>Konsultasi</h3><p class="muted">Tanyakan detail layanan dan ketersediaan slot kepada admin.</p><div class="price">Hubungi admin</div><button class="btn btn-ghost btn-wide order-btn" data-service="Konsultasi" data-price="Hubungi admin">Hubungi Admin →</button></div></article>
    </div>
  </section>

  <section class="wrap" id="paket">
    <div class="section-head"><div><h2>Paket Joki Kontak</h2><p>Pilih durasi layanan yang kamu butuhkan.</p></div></div>
    <div class="notice">⚠ Gunakan layanan promosi hanya untuk kontak yang kamu miliki izin untuk menghubunginya. Hindari pesan berulang yang tidak diminta.</div>
    <div class="package-grid" id="packageGrid"></div>
  </section>


  <section class="wrap" id="pembayaran">
    <div class="section-head"><div><h2>Pembayaran QRIS</h2><p>Scan QRIS DANA Bisnis untuk menyelesaikan pembayaran.</p></div></div>
    <div class="track-grid">
      <div class="panel" style="text-align:center">
        <span class="tag">PEMBAYARAN MANUAL</span><h3>QRIS DENZSKIBIDI</h3>
        <div style="margin:16px auto;padding:18px;max-width:290px;aspect-ratio:1;background:#f5f8fc;border:5px solid #68cfff;border-radius:18px;color:#18324d;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px">
          <div style="font-size:58px">▦</div><strong style="font-size:18px">QRIS KAMU DI SINI</strong>
          <small style="line-height:1.5">Ganti kotak ini dengan gambar QRIS DANA Bisnis milikmu.</small>
        </div>
        <p class="muted" style="font-size:13px">Pastikan nama merchant dan nominal sudah benar sebelum membayar.</p>
      </div>
      <div class="panel"><h3>Petunjuk pembayaran</h3>
        <div class="field"><label for="paymentAmount">Nominal tagihan (Rp)</label><input id="paymentAmount" type="number" min="1" placeholder="Contoh: 15000"></div>
        <button class="btn btn-ghost btn-wide" id="copyAmount">Salin Nominal</button>
        <div class="steps" style="margin-top:20px">
          <div class="step"><span class="step-no">1</span><div><strong>Buka aplikasi pembayaran</strong><p>Gunakan DANA atau aplikasi lain yang mendukung QRIS.</p></div></div>
          <div class="step"><span class="step-no">2</span><div><strong>Scan QRIS</strong><p>Masukkan nominal sesuai tagihan jika QRIS statis meminta nominal.</p></div></div>
          <div class="step"><span class="step-no">3</span><div><strong>Konfirmasi ke admin</strong><p>Kirim bukti pembayaran untuk diperiksa secara manual.</p></div></div>
        </div>
        <a class="btn btn-primary btn-wide" style="margin-top:18px" id="paymentWhatsapp" href="https://wa.me/" target="_blank" rel="noopener">Konfirmasi Pembayaran via WhatsApp →</a>
        <p class="toast" id="paymentToast" role="status"></p>
        <p class="muted" style="font-size:12px;margin-top:12px">Pembayaran belum diverifikasi otomatis. Jangan menganggap pesanan lunas sebelum admin memeriksa transaksi.</p>
      </div>
    </div>
  </section>

  <section class="wrap" id="pesanan">
    <div class="section-head"><div><h2>Pantau Pesanan</h2><p>Masukkan nomor pesanan untuk melihat informasi status.</p></div></div>
    <div class="track-grid">
      <div class="panel">
        <h3>Sudah pesan?</h3><p class="muted">Masukkan nomor pesanan yang diberikan admin.</p>
        <div class="field"><label for="orderCode">Nomor pesanan</label><input id="orderCode" placeholder="Contoh: DS-12345"></div>
        <button class="btn btn-primary" id="trackBtn">⌕ Cari Pesanan</button>
        <p class="toast" id="trackResult" role="status"></p>
      </div>
      <div class="panel">
        <h3>Tahap pesanan</h3>
        <div class="steps">
          <div class="step"><span class="step-no">1</span><div><strong>Konfirmasi</strong><p>Admin memeriksa detail pesanan dan pembayaran.</p></div></div>
          <div class="step"><span class="step-no">2</span><div><strong>Antrean</strong><p>Pesanan menunggu giliran pengerjaan.</p></div></div>
          <div class="step"><span class="step-no">3</span><div><strong>Diproses</strong><p>Pesanan sedang dikerjakan.</p></div></div>
          <div class="step"><span class="step-no">4</span><div><strong>Selesai</strong><p>Periksa hasil atau catatan akhir dari admin.</p></div></div>
        </div>
      </div>
    </div>
  </section>

  <section class="wrap">
    <div class="section-head"><div><h2>Cara Memesan</h2><p>Hanya beberapa langkah sederhana.</p></div></div>
    <div class="quick-grid">
      <div class="panel"><div class="quick-icon">▣</div><h3>Pilih paket</h3><p class="muted">Lihat harga, cakupan, dan estimasi pengerjaan.</p></div>
      <div class="panel"><div class="quick-icon">▤</div><h3>Buat pesanan</h3><p class="muted">Isi kebutuhanmu dan periksa ringkasannya sebelum dikirim.</p></div>
      <div class="panel"><div class="quick-icon">⌕</div><h3>Pantau progres</h3><p class="muted">Simpan nomor pesanan untuk menanyakan status kepada admin.</p></div>
    </div>
  </section>

  <section class="wrap" id="tentang">
    <div class="section-head"><div><h2>Tentang DenzSkibidi</h2><p>Layanan digital dan jasa kreatif.</p></div></div>
    <div class="panel"><p class="muted">DenzSkibidi menyediakan katalog layanan digital, jasa kreatif, dan bantuan promosi. Pilih layanan yang tersedia, baca detail paket, lalu hubungi admin untuk konfirmasi pesanan. Informasi harga dan ketersediaan dapat diperbarui oleh pemilik website.</p><div class="testimonial">“Terima kasih sudah mengunjungi DenzSkibidi!”</div></div>
  </section>
</main>

<footer><div class="wrap footer-row"><div><strong>DENZ<span style="color:#68cfff">SKIBIDI</span></strong><div style="font-size:13px;margin-top:5px">Digital Service • Simple, Fast, Blue.</div></div><div style="font-size:13px">© <span id="year"></span> DenzSkibidi. All rights reserved.</div></div></footer>

<div class="modal-backdrop" id="modalBackdrop">
  <div class="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
    <div class="modal-top"><h3 id="modalTitle">Buat Pesanan</h3><button class="close" id="closeModal" aria-label="Tutup">✕</button></div>
    <p class="muted" id="selectedInfo">Pilih layanan.</p>
    <div class="field"><label for="customerName">Nama</label><input id="customerName" placeholder="Nama kamu"></div>
    <div class="field"><label for="customerContact">Kontak aktif</label><input id="customerContact" placeholder="Nomor WhatsApp / username"></div>
    <div class="field"><label for="packageSelect">Paket</label><select id="packageSelect"></select></div>
    <div class="field"><label for="notes">Catatan kebutuhan</label><textarea id="notes" rows="3" placeholder="Tuliskan detail pesanan..."></textarea></div>
    <button class="btn btn-primary btn-wide" id="submitOrder">Buat Ringkasan Pesanan →</button>
    <p class="toast" id="orderSummary"></p>
    <p class="muted" style="font-size:12px">Catatan: formulir ini membuat ringkasan di browser. Hubungkan nomor WhatsApp atau sistem pembayaran milikmu sebelum website dipublikasikan.</p>
  </div>
</div>

<script>
  const packages = [
    {name:"Joki 1 Hari",days:1,price:5000,desc:"Layanan selama 1 hari."},
    {name:"Joki 2 Hari",days:2,price:10000,desc:"Layanan selama 2 hari."},
    {name:"Joki 3 Hari",days:3,price:15000,desc:"Layanan selama 3 hari."},
    {name:"Joki 4 Hari",days:4,price:20000,desc:"Layanan selama 4 hari."},
    {name:"Joki 5 Hari",days:5,price:25000,desc:"Layanan selama 5 hari."},
    {name:"Joki 6 Hari",days:6,price:30000,desc:"Layanan selama 6 hari."},
    {name:"Joki 7 Hari",days:7,price:35000,desc:"Layanan selama 7 hari."},
    {name:"Joki Bulanan",days:30,price:80000,desc:"Promosi berkala, antrean normal."},
    {name:"Joki Bulanan VIP",days:30,price:120000,desc:"Prioritas antrean dan video facecam."},
    {name:"Joki Permanen",days:0,price:500000,desc:"Promosi jangka panjang sesuai kapasitas admin."}
  ];
  const rupiah = n => "Rp" + n.toLocaleString("id-ID");
  const packageGrid = document.getElementById("packageGrid");
  packages.forEach((p,i)=>{
    const card=document.createElement("article"); card.className="package";
    card.innerHTML=`<span class="tag">${p.days ? (p.days+" HARI") : "JANGKA PANJANG"}</span><h3>${p.name}</h3><p class="muted">${p.desc}</p><ul class="features"><li>Estimasi ${p.days ? p.days+" hari" : "sesuai kesepakatan"}</li><li>Pesan melalui admin</li><li>Pantau status pesanan</li></ul><div class="price">${rupiah(p.price)}</div><button class="btn btn-primary btn-wide order-btn" data-service="Joki Kontak" data-package="${i}">Pesan Paket →</button>`;
    packageGrid.appendChild(card);
  });
  const backdrop=document.getElementById("modalBackdrop"), select=document.getElementById("packageSelect");
  let activeService="Joki Kontak";
  function openOrder(service,price,pkgIndex){
    activeService=service;
    document.getElementById("selectedInfo").textContent=service+" • Harga mulai "+price;
    select.innerHTML="";
    if(service==="Joki Kontak"){
      packages.forEach((p,i)=>{const o=document.createElement("option");o.value=i;o.textContent=p.name+" — "+rupiah(p.price);select.appendChild(o)});
      if(pkgIndex!==undefined)select.value=pkgIndex;
    }else{
      const o=document.createElement("option");o.value="custom";o.textContent=price;select.appendChild(o);
    }
    document.getElementById("orderSummary").style.display="none";
    backdrop.classList.add("show");
  }
  document.addEventListener("click",e=>{
    const b=e.target.closest(".order-btn");
    if(b) openOrder(b.dataset.service,b.dataset.price,b.dataset.package===undefined?undefined:Number(b.dataset.package));
  });
  document.getElementById("closeModal").onclick=()=>backdrop.classList.remove("show");
  backdrop.addEventListener("click",e=>{if(e.target===backdrop)backdrop.classList.remove("show")});
  document.getElementById("submitOrder").onclick=()=>{
    const name=document.getElementById("customerName").value.trim();
    const contact=document.getElementById("customerContact").value.trim();
    if(!name||!contact){alert("Isi nama dan kontak aktif terlebih dahulu.");return}
    const chosen=select.value==="custom"?"Sesuai kesepakatan":packages[Number(select.value)]?.name+" ("+rupiah(packages[Number(select.value)]?.price)+")";
    const summary=`Ringkasan pesanan DenzSkibidi\nNama: ${name}\nKontak: ${contact}\nLayanan: ${activeService}\nPaket: ${chosen}\nCatatan: ${document.getElementById("notes").value.trim()||"-"}`;
    const el=document.getElementById("orderSummary");el.textContent=summary;el.style.display="block";el.style.whiteSpace="pre-line";
    if(navigator.clipboard?.writeText) navigator.clipboard.writeText(summary).catch(()=>{});
  };
  document.getElementById("trackBtn").onclick=()=>{
    const code=document.getElementById("orderCode").value.trim();
    const result=document.getElementById("trackResult");result.style.display="block";
    result.textContent=code ? "Nomor "+code+" sudah dimasukkan. Untuk status terbaru, konfirmasi langsung kepada admin DenzSkibidi." : "Masukkan nomor pesanan terlebih dahulu.";
  };
  document.getElementById("menuBtn").onclick=()=>document.getElementById("navLinks").classList.toggle("open");
  document.querySelectorAll(".navlinks a").forEach(a=>a.addEventListener("click",()=>document.getElementById("navLinks").classList.remove("open")));

  document.getElementById("copyAmount").onclick=()=>{
    const amount=document.getElementById("paymentAmount").value.trim();
    const toast=document.getElementById("paymentToast"); toast.style.display="block";
    if(!amount || Number(amount)<=0){toast.textContent="Masukkan nominal tagihan terlebih dahulu.";return}
    if(navigator.clipboard?.writeText) navigator.clipboard.writeText(String(amount)).catch(()=>{});
    toast.textContent="Nominal Rp"+Number(amount).toLocaleString("id-ID")+" siap disalin.";
  };
  document.getElementById("paymentWhatsapp").onclick=(e)=>{
    const adminNumber="628xxxxxxxxxx";
    if(adminNumber==="628xxxxxxxxxx"){e.preventDefault();alert("Edit index.html dan ganti 628xxxxxxxxxx dengan nomor WhatsApp admin.");return}
    const amount=document.getElementById("paymentAmount").value.trim();
    e.currentTarget.href="https://wa.me/"+adminNumber+"?text="+encodeURIComponent("Halo admin DenzSkibidi, saya ingin konfirmasi pembayaran QRIS. Nominal: Rp"+(Number(amount)||0).toLocaleString("id-ID")+". Saya akan mengirim bukti pembayaran.");
  };

  document.getElementById("year").textContent=new Date().getFullYear();
</script>
</body>
</html>

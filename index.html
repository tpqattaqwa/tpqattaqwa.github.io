<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="icon" type="image/png" href="logo.png">
<link rel="apple-touch-icon" href="logo.png">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<script src="config.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/exceljs/4.4.0/exceljs.min.js"></script>
<script>
function showErr(m){var d=document.getElementById('dbg');if(!d){d=document.createElement('pre');d.id='dbg';d.style.cssText='position:fixed;z-index:99;left:8px;right:8px;top:8px;background:#fff3f2;color:#8a1f17;border:2px solid #b3392f;border-radius:10px;padding:12px;font:12px/1.4 monospace;white-space:pre-wrap;max-height:60vh;overflow:auto';d.onclick=function(){d.remove()};(document.body||document.documentElement).appendChild(d);}d.textContent+=m+'\n';}
window.addEventListener('error',function(e){showErr('Error: '+e.message+' (baris '+(e.lineno||'?')+')')});
window.addEventListener('unhandledrejection',function(e){var r=e.reason;showErr('Error: '+((r&&(r.stack||r.message))||r))});
</script>
<style>
:root{--ink:#0f3d33;--ink2:#0a2b24;--ink3:#17594a;--gold:#d4a24c;--goldsoft:#f6ecd6;--bg:#f0f4f2;--card:#fff;--tx:#14231f;--mut:#6a7d77;--line:#e1e8e5;--bad:#b3392f;--r:14px;
--sh:0 1px 2px rgba(15,61,51,.06),0 10px 28px -14px rgba(15,61,51,.22)}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html{-webkit-text-size-adjust:100%}
body{margin:0;font-family:"Plus Jakarta Sans",system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;background:var(--bg);color:var(--tx);font-size:14.5px;line-height:1.5}
button,input,select,textarea{font:inherit;color:inherit}
svg.i{width:18px;height:18px;fill:none;stroke:currentColor;stroke-width:2;stroke-linecap:round;stroke-linejoin:round;flex:none}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:7px;border:0;background:var(--ink);color:#fff;padding:9px 16px;border-radius:10px;cursor:pointer;font-weight:600;transition:background .15s,transform .05s}
.btn:hover{background:var(--ink3)}.btn:active{transform:scale(.98)}.btn:disabled{opacity:.6}
.btn.acc{background:var(--gold);color:#3a2705}.btn.acc:hover{background:#c8932f}
.btn.ghost{background:#fff;color:var(--ink);border:1px solid var(--line)}.btn.ghost:hover{background:#f4f7f6}
.btn.bad{background:#fbeceb;color:var(--bad)}.btn.bad:hover{background:#f6d9d6}
.btn.sm{padding:6px 10px;font-size:13px;border-radius:8px}.btn.sm svg.i{width:15px;height:15px}
:focus-visible{outline:2px solid var(--gold);outline-offset:2px}
input,select,textarea{width:100%;padding:10px 12px;border:1px solid var(--line);border-radius:10px;background:#fff;transition:border .15s,box-shadow .15s}
input:focus,select:focus,textarea:focus{outline:0;border-color:var(--ink3);box-shadow:0 0 0 3px rgba(23,89,74,.14)}
label{display:block;font-size:13px;font-weight:500;color:var(--mut);margin:14px 0 5px}
.hide{display:none!important}
/* ===== login ===== */
#login{min-height:100vh;min-height:100dvh;display:grid;grid-template-columns:1.1fr 1fr}
#login .side{position:relative;overflow:hidden;background:linear-gradient(160deg,var(--ink) 0%,var(--ink2) 100%);color:#fff;display:flex;flex-direction:column;justify-content:center;padding:56px}
#login .side::before{content:"";position:absolute;inset:0;opacity:.09;background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='64' height='64' viewBox='0 0 64 64'%3E%3Cpath d='M32 4l6 14 14-6-6 14 14 6-14 6 6 14-14-6-6 14-6-14-14 6 6-14-14-6 14-6-6-14 14 6z' fill='none' stroke='%23fff' stroke-width='1.2'/%3E%3C/svg%3E")}
#login .side>*{position:relative}
#login .side h1{font-size:40px;line-height:1.12;margin:22px 0 12px;max-width:13ch;font-weight:800;letter-spacing:-.02em}
#login .side p{color:#a9c9bf;max-width:36ch;margin:0}
#login .form{display:flex;align-items:center;justify-content:center;padding:32px;background:#fff}
#login form{width:100%;max-width:350px}
#login h2{margin:0 0 4px;font-size:26px;letter-spacing:-.01em}
.lgwrap{width:76px;height:76px;border-radius:20px;background:#ffffff1c;display:grid;place-items:center;overflow:hidden;color:var(--gold)}
.lgwrap img{width:100%;height:100%;object-fit:cover}.lgwrap svg.i{width:38px;height:38px}
.pw{position:relative}.pw button{position:absolute;right:6px;top:50%;transform:translateY(-50%);border:0;background:none;color:var(--mut);padding:8px;cursor:pointer;font-size:13px}
/* ===== app shell ===== */
#app{display:grid;grid-template-columns:260px 1fr;min-height:100vh;min-height:100dvh}
nav{background:linear-gradient(180deg,var(--ink) 0%,var(--ink2) 100%);color:#fff;padding:26px 14px 16px;position:sticky;top:0;height:100vh;height:100dvh;display:flex;flex-direction:column;overflow-y:auto}
.brand{display:flex;flex-direction:column;align-items:center;text-align:center;gap:12px;padding:0 8px 22px;margin-bottom:14px;border-bottom:1px solid #ffffff1c}
.brand .lgwrap{width:84px;height:84px;border-radius:24px;box-shadow:0 0 0 3px #ffffff14}
.brand b{font-size:16px;line-height:1.3;font-weight:700;letter-spacing:-.01em}
nav .lbl{font-size:11.5px;color:#7fa89b;margin:14px 12px 6px;font-weight:600}
nav a{position:relative;display:flex;align-items:center;gap:12px;padding:11px 14px;border-radius:11px;color:#c6ddd5;cursor:pointer;margin-bottom:3px;font-weight:500;transition:background .15s}
nav a:hover{background:#ffffff12}
nav a.on{background:#d4a24c26;color:#f6dca5;font-weight:600}
nav a.on::before{content:"";position:absolute;left:-14px;top:9px;bottom:9px;width:4px;border-radius:0 4px 4px 0;background:var(--gold)}
nav .me{margin-top:auto;padding-top:14px;border-top:1px solid #ffffff1c}
nav .me .who{display:flex;gap:10px;align-items:center;padding:6px 8px 10px}
.av{width:36px;height:36px;border-radius:50%;background:var(--gold);color:#3a2705;display:grid;place-items:center;font-weight:700;flex:none}
.who small{display:block;color:#8fb5a8}.who div{min-width:0}.who b{display:block;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
main{padding:30px 34px 40px;min-width:0}
.top{display:flex;justify-content:space-between;align-items:center;gap:14px;margin-bottom:22px;flex-wrap:wrap}
.top h2{margin:0;font-size:26px;font-weight:800;letter-spacing:-.02em}
.top .sub{color:var(--mut);font-size:13.5px;margin-top:2px}
.acts{display:flex;gap:8px;flex-wrap:wrap}
#burger{display:none;padding:9px}
#scrim{position:fixed;inset:0;background:#06201a8c;z-index:9;backdrop-filter:blur(2px)}
/* ===== content ===== */
.card{background:var(--card);border-radius:var(--r);padding:20px;box-shadow:var(--sh);border:1px solid #ffffff}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:16px;margin-bottom:16px}
.stat{display:flex;gap:14px;align-items:center}
.chip{width:46px;height:46px;border-radius:13px;display:grid;place-items:center;background:#e4f0ec;color:var(--ink3);flex:none}
.chip svg.i{width:22px;height:22px}.chip.g{background:var(--goldsoft);color:#9a6a12}
.stat b{display:block;font-size:26px;line-height:1.1;font-weight:800;letter-spacing:-.02em}.stat span{color:var(--mut);font-size:12.5px}
.two{display:grid;grid-template-columns:repeat(auto-fit,minmax(300px,1fr));gap:16px;align-items:start}
.card h3{margin:0 0 4px;font-size:15.5px}
.wrap{overflow:auto;border-radius:var(--r);background:#fff;box-shadow:var(--sh);max-height:calc(100vh - 170px);max-height:calc(100dvh - 170px)}
table{border-collapse:separate;border-spacing:0;width:100%;font-size:14px}
th,td{padding:11px 13px;border-bottom:1px solid var(--line);text-align:left;white-space:nowrap}
thead th{background:#f6f9f8;font-weight:600;color:#3d524b;position:sticky;top:0;z-index:2}
tbody tr:hover td{background:#fafcfb}tbody tr:last-child td{border-bottom:0}
th.c,td.c{text-align:center}
th.m,td.m{border-left:2px solid var(--line)}
td.avg{font-weight:700;background:var(--goldsoft)!important;color:#7a5200}
td input.n{width:66px;padding:6px;text-align:center;border-radius:8px}
.pmt th:nth-child(2),.pmt td:nth-child(2){position:sticky;left:0;background:#fff;z-index:1;box-shadow:2px 0 0 var(--line)}
.pmt thead th:nth-child(2){z-index:3;background:#f6f9f8}
.tabs{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:16px}
.tabs button{border:1px solid var(--line);background:#fff;padding:9px 16px;border-radius:999px;cursor:pointer;font-weight:500}
.tabs button.on{background:var(--ink);color:#fff;border-color:var(--ink)}
.row{display:flex;gap:8px;align-items:center}.sp{justify-content:space-between}
.empty{padding:34px 16px;text-align:center;color:var(--mut)}
.bar{height:8px;background:#e8eeec;border-radius:4px;overflow:hidden;margin-top:6px}.bar i{display:block;height:100%;background:linear-gradient(90deg,var(--ink3),var(--gold));border-radius:4px}
.hint{color:var(--mut);font-size:13px;margin:12px 2px 0}
.tag{display:inline-block;padding:2px 9px;border-radius:99px;font-size:12px;font-weight:600;background:#e4f0ec;color:var(--ink3)}.tag.p{background:#f7e6ee;color:#98366a}
.drop{border:2px dashed #c5d4cf;border-radius:12px;padding:22px;text-align:center;background:#f8fbfa}
/* ===== modal & toast ===== */
#modal{position:fixed;inset:0;background:#06201a99;display:flex;align-items:center;justify-content:center;padding:16px;z-index:20;backdrop-filter:blur(2px)}
#modal .box{background:#fff;border-radius:18px;padding:24px;width:100%;max-width:500px;max-height:92vh;max-height:92dvh;overflow:auto;box-shadow:0 30px 60px -20px #0006}
#modal h3{margin:0;font-size:19px}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:0 14px}
#toast{position:fixed;bottom:calc(20px + env(safe-area-inset-bottom));left:50%;transform:translateX(-50%);background:var(--ink);color:#fff;padding:11px 20px;border-radius:12px;z-index:30;box-shadow:var(--sh);max-width:90vw;text-align:center}
#toast.err{background:var(--bad)}
/* ===== ponsel ===== */
@media(max-width:860px){
 body{font-size:15px}
 #login{grid-template-columns:1fr;grid-template-rows:auto 1fr}
 #login .side{padding:30px 24px;align-items:center;text-align:center}
 #login .side h1{font-size:26px;max-width:none;margin:14px 0 6px}
 #login .side p{font-size:13.5px}.lgwrap{width:64px;height:64px;border-radius:18px}
 #login .form{align-items:flex-start;padding:26px 22px;border-radius:24px 24px 0 0;margin-top:-18px;position:relative}
 #app{grid-template-columns:1fr}
 nav{position:fixed;left:0;top:0;z-index:10;width:280px;max-width:84vw;transform:translateX(-102%);transition:transform .22s ease;padding-top:max(26px,env(safe-area-inset-top))}
 nav.open{transform:none;box-shadow:12px 0 40px #0005}
 #burger{display:inline-flex}
 main{padding:calc(14px + env(safe-area-inset-top)) 14px calc(30px + env(safe-area-inset-bottom))}
 .top{margin-bottom:16px}.top h2{font-size:21px}
 .acts{width:100%}.acts .btn{flex:1 1 auto}
 .grid2{grid-template-columns:1fr}
 .stats{grid-template-columns:1fr 1fr;gap:12px}.stat{flex-direction:column;align-items:flex-start;gap:10px}.stat b{font-size:22px}
 .card{padding:16px}
 input,select,textarea{font-size:16px}
 #modal{align-items:flex-end;padding:0}
 #modal .box{border-radius:20px 20px 0 0;max-width:none;padding:20px 18px calc(20px + env(safe-area-inset-bottom))}
 .wrap{max-height:none}
 /* tabel santri jadi kartu */
 .rt{background:none}.rt thead{display:none}.rt,.rt tbody{display:block}
 .wrap.rtw{background:none;box-shadow:none;overflow:visible}
 .rt tr{display:block;background:#fff;border-radius:14px;box-shadow:var(--sh);padding:8px 14px;margin-bottom:12px}
 .rt td{display:flex;justify-content:space-between;gap:16px;white-space:normal;text-align:right;border-bottom:1px dashed var(--line);padding:8px 0}
 .rt td::before{content:attr(data-l);color:var(--mut);font-size:12.5px;text-align:left;flex:none}
 .rt td:last-child{border:0;justify-content:flex-end;padding-top:12px}.rt td:last-child::before{display:none}
 .rt td.nm{font-size:16px;font-weight:700;text-align:left;justify-content:flex-start}.rt td.nm::before{display:none}
 .rt tbody tr:hover td{background:none}
 td input.n{width:58px}
}
/* ===== penilaian per materi ===== */
.pmtabs{display:flex;gap:8px;overflow-x:auto;padding:2px 2px 10px;scrollbar-width:thin}
.pmtabs button{flex:none;display:flex;align-items:center;gap:8px;border:1px solid var(--line);background:#fff;padding:9px 14px;border-radius:12px;cursor:pointer;font-weight:600;font-size:13.5px;position:relative;white-space:nowrap}
.pmtabs .pn{width:22px;height:22px;border-radius:50%;background:#e4f0ec;color:var(--ink3);display:grid;place-items:center;font-size:12px}
.pmtabs small{color:var(--mut);font-weight:500}
.pmtabs button.on{background:var(--ink);color:#fff;border-color:var(--ink)}
.pmtabs button.on .pn{background:var(--gold);color:#3a2705}.pmtabs button.on small{color:#a9c9bf}
.dot{width:8px;height:8px;border-radius:50%;background:var(--gold);position:absolute;top:6px;right:6px}
.pmbar{display:flex;gap:14px;align-items:center;justify-content:space-between;flex-wrap:wrap;margin:4px 0 14px}
.srch{flex:1 1 240px;max-width:360px}.srch input{padding:9px 12px}
.pmhint{color:var(--mut);font-size:13px}
.acc{background:#fff;border-radius:12px;box-shadow:var(--sh);margin-bottom:8px;overflow:hidden;border:1px solid transparent}
.acc.open{border-color:#bcd5cd}
.acc-h{width:100%;display:flex;align-items:center;gap:12px;padding:11px 14px;border:0;background:none;cursor:pointer;text-align:left}
.acc-h:hover{background:#fafcfb}
.acc-h .no{width:26px;height:26px;border-radius:8px;background:#eef3f1;color:var(--mut);display:grid;place-items:center;font-size:12px;font-weight:600;flex:none}
.acc-h .nm{flex:1;font-size:13.5px;font-weight:600;min-width:0;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.chip2{font-size:12px;font-weight:600;padding:2px 9px;border-radius:99px;background:#eef3f1;color:var(--mut)}
.chip2.part{background:var(--goldsoft);color:#9a6a12}.chip2.ok{background:#dcefe8;color:var(--ink3)}
.avb{min-width:40px;text-align:center;font-size:13px;font-weight:700;color:#7a5200;background:var(--goldsoft);border-radius:8px;padding:2px 8px}
.acc-h svg.i{transition:transform .2s;color:var(--mut)}.acc.open .acc-h svg.i{transform:rotate(180deg)}
.acc-b{padding:6px 14px 16px 52px;border-top:1px dashed var(--line)}
.agrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:2px 14px}
.agrid label{margin:10px 0 5px}
.pin{text-align:center;font-weight:600;padding:10px}
.acc-f{display:flex;justify-content:space-between;align-items:center;gap:10px;margin-top:16px;flex-wrap:wrap;color:var(--mut);font-size:13px}.acc-f b{color:var(--tx)}
.pmfoot{display:flex;justify-content:space-between;align-items:center;gap:14px;flex-wrap:wrap;background:#fff;border-radius:14px;box-shadow:var(--sh);padding:16px 18px;margin-top:16px}
.pmfoot .k{color:var(--mut);font-size:12.5px}.pmfoot .big{font-size:24px;font-weight:800;letter-spacing:-.02em;margin-right:10px}
.dirty{display:inline-block;font-size:12.5px;font-weight:600;color:#9a6a12;background:var(--goldsoft);padding:2px 10px;border-radius:99px}
.clean{display:inline-block;font-size:12.5px;color:var(--ink3);background:#e4f0ec;padding:2px 10px;border-radius:99px}
@media(max-width:860px){
 .acc-b{padding:4px 14px 16px}.agrid{grid-template-columns:1fr 1fr}
 .pmfoot{flex-direction:column;align-items:stretch}.pmfoot .row{justify-content:stretch!important}.pmfoot .row .btn{flex:1}
 .acc-f .btn{width:100%}.pmhint{display:none}.srch{max-width:none}
}
/* ===== top 10 & simpan per santri ===== */
.cardhead{display:flex;align-items:center;gap:14px;flex-wrap:wrap}
.cardhead .grow{flex:1;min-width:200px}.cardhead h3{margin:0;font-size:17px}.cardhead small{color:var(--mut);font-size:12.5px}
.pill{font-size:12px;font-weight:600;padding:4px 12px;border-radius:99px;background:var(--goldsoft);color:#9a6a12}
.top10{list-style:none;margin:16px 0 0;padding:0;display:grid;gap:10px 28px}
.rk{display:flex;align-items:center;gap:12px;padding:10px 14px 10px 12px;border-radius:12px;background:#f7faf9;border:1px solid var(--line)}
.rk.r1{background:linear-gradient(135deg,#fdf5df,#fff 70%);border-color:#ecd9a8}
.rk .rb{width:36px;height:36px;border-radius:50%;display:grid;place-items:center;font-weight:700;font-size:13px;background:#e8eeec;color:var(--mut);flex:none}
.rk.r1 .rb{background:var(--gold);color:#3a2705}.rk.r2 .rb{background:#d3dcd9;color:#34423e}.rk.r3 .rb{background:#e8bc8c;color:#4a2c0c}
.rk .rb svg.i{width:18px;height:18px}
.rinfo{flex:1;min-width:0}.rinfo b{display:block;font-size:13.5px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.rinfo small{color:var(--mut);font-size:12px}.rinfo .bar{height:6px;margin-top:6px}
.rs{font-size:18px;font-weight:800;color:var(--ink);min-width:50px;text-align:right;letter-spacing:-.02em}.rk.r1 .rs{color:#9a6a12}
@media(min-width:900px){.top10{grid-template-columns:1fr 1fr;grid-auto-flow:column;grid-template-rows:repeat(5,auto)}}
.dot2{width:8px;height:8px;border-radius:50%;background:var(--gold);flex:none}.dot2[hidden]{display:none}
.acc-f .row{flex-wrap:wrap}
@media(max-width:860px){.acc-f .row{width:100%}.acc-f .row .btn{flex:1}}
@media(prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
</head>
<body>

<section id="login">
  <div class="side">
    <div class="lgwrap"><img id="lgLogo" class="hide" alt=""><span id="lgDef"></span></div>
    <h1 id="lgName">Penilaian Santri</h1>
    <p>Catat nilai pra munaqosah dan munaqosah santri dalam satu tempat.</p>
  </div>
  <div class="form">
    <form onsubmit="doLogin(event)">
      <h2>Masuk</h2>
      <div style="color:var(--mut)">Gunakan akun yang diberikan admin.</div>
      <label for="u">Username</label><input id="u" autocomplete="username" autocapitalize="none" required>
      <label for="p">Password</label>
      <div class="pw"><input id="p" type="password" autocomplete="current-password" required><button type="button" onclick="const p=$('#p');p.type=p.type=='password'?'text':'password'">Lihat</button></div>
      <button class="btn" style="width:100%;margin-top:22px;padding:12px" id="lgBtn">Masuk</button>
    </form>
  </div>
</section>

<section id="app" class="hide">
  <nav id="nav">
    <div class="brand"><div class="lgwrap"><img id="nvLogo" class="hide" alt=""><span id="nvDef"></span></div><b id="nvName"></b></div>
    <div id="menu"></div>
    <div class="me">
      <div class="who"><div class="av" id="meAv"></div><div><b id="meNm"></b><small id="meRl"></small></div></div>
      <a onclick="logout()" id="outBtn"></a>
    </div>
  </nav>
  <div id="scrim" class="hide" onclick="closeNav()"></div>
  <main>
    <div class="top">
      <div class="row"><button class="btn ghost" id="burger" onclick="openNav()" aria-label="Buka menu"></button><div><h2 id="title"></h2><div class="sub" id="sub"></div></div></div>
      <div class="acts" id="actions"></div>
    </div>
    <div id="view"></div>
  </main>
</section>

<div id="modal" class="hide"><div class="box" id="mbox"></div></div>
<div id="toast" class="hide"></div>

<script>
const $ = s => document.querySelector(s);
const MATERI = ["Baca Alqur'an", 'Praktik Sholat Shubuh', 'Hafalan Surat Pendek', "Hafalan Do'a Harian"];
const IC = {
  dashboard: '<rect x="3" y="3" width="7" height="9" rx="1"/><rect x="14" y="3" width="7" height="5" rx="1"/><rect x="14" y="12" width="7" height="9" rx="1"/><rect x="3" y="16" width="7" height="5" rx="1"/>',
  santri: '<path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M22 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/>',
  materi: '<path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"/><path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z"/>',
  pm1: '<rect x="8" y="2" width="8" height="4" rx="1"/><path d="M16 4h2a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h2"/><path d="m9 14 2 2 4-4"/>',
  pm2: '<rect x="8" y="2" width="8" height="4" rx="1"/><path d="M16 4h2a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h2"/><path d="M9 12h6M9 16h4"/>',
  mun: '<circle cx="12" cy="8" r="6"/><path d="M15.48 12.89 17 22l-5-3-5 3 1.52-9.11"/>',
  setting: '<path d="M4 21v-7M4 10V3M12 21v-9M12 8V3M20 21v-5M20 12V3M1 14h6M9 8h6M17 16h6"/>',
  out: '<path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><path d="m16 17 5-5-5-5M21 12H9"/>',
  down: '<path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><path d="m7 10 5 5 5-5M12 15V3"/>',
  up: '<path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><path d="m17 8-5-5-5 5M12 3v12"/>',
  plus: '<path d="M12 5v14M5 12h14"/>',
  menu: '<path d="M4 6h16M4 12h16M4 18h16"/>',
  save: '<path d="M19 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11l5 5v11a2 2 0 0 1-2 2z"/><path d="M17 21v-8H7v8M7 3v5h8"/>',
  edit: '<path d="M12 20h9"/><path d="M16.5 3.5a2.1 2.1 0 0 1 3 3L7 19l-4 1 1-4z"/>',
  trash: '<path d="M3 6h18M8 6V4h8v2M19 6l-1 14H6L5 6"/>',
  logo: '<path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"/><path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z"/>'
};
const ic = n => `<svg class="i" viewBox="0 0 24 24" aria-hidden="true">${IC[n]}</svg>`;
const MENU = [
  ['dashboard', 'Dashboard', 'Ringkasan nilai dan jumlah santri'],
  ['santri', 'Data Santri', 'Kelola data identitas santri'],
  ['materi', 'Materi & Aspek', 'Atur aspek penilaian tiap materi'],
  ['pm1', 'Pra Munaqosah 1', 'Input nilai tahap pertama'],
  ['pm2', 'Pra Munaqosah 2', 'Input nilai tahap kedua'],
  ['mun', 'Munaqosah', 'Nilai akhir munaqosah'],
  ['setting', 'Setting', 'Nama aplikasi, logo, dan pengguna']
];
const ST = (() => { const m = {}; let ok = true; try { sessionStorage.setItem('_x', '1'); sessionStorage.removeItem('_x'); } catch (e) { ok = false; }
  return { get: k => { try { return ok ? sessionStorage.getItem(k) : (m[k] ?? null); } catch (e) { return m[k] ?? null; } },
           set: (k, v) => { m[k] = v; try { if (ok) sessionStorage.setItem(k, v); } catch (e) { } },
           clear: () => { Object.keys(m).forEach(k => delete m[k]); try { if (ok) sessionStorage.clear(); } catch (e) { } } }; })();
let S = {}, N = {}, MU = {}, token = ST.get('t'), me = null;
try { me = JSON.parse(ST.get('u') || 'null'); } catch (e) { me = null; }
let page = ST.get('pg') || 'dashboard', tabMateri = MATERI[0], pend = null, started = false;

const esc = s => String(s == null ? '' : s).replace(/[&<>"']/g, c => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));
const avg = a => { a = a.filter(x => x !== '' && x != null && !isNaN(x)); return a.length ? a.reduce((s, x) => s + +x, 0) / a.length : null; };
const fmt = x => x == null ? '-' : (Math.round(x * 100) / 100).toString().replace('.', ',');
function toast(m, err) { const t = $('#toast'); t.textContent = m; t.className = err ? 'err' : ''; clearTimeout(t._t); t._t = setTimeout(() => t.className = 'hide', 3000); }
$('#burger').innerHTML = ic('menu'); $('#outBtn').innerHTML = ic('out') + 'Keluar'; $('#lgDef').innerHTML = ic('logo'); $('#nvDef').innerHTML = ic('logo');

const CFG = window.APP_CONFIG || {};
/** Panggil Web App Apps Script. text/plain dipakai agar tidak ada preflight CORS. */
function gas(fn, args) {
  if (!CFG.API_URL || /GANTI_DENGAN/.test(CFG.API_URL)) return Promise.reject(new Error('API_URL belum diisi di config.js'));
  return fetch(CFG.API_URL, { method: 'POST', headers: { 'Content-Type': 'text/plain;charset=utf-8' }, body: JSON.stringify({ fn: fn, args: args }) })
    .then(r => r.json())
    .then(j => { if (!j.ok) throw new Error(j.error || 'Terjadi kesalahan.'); return j.data; });
}
function call(fn, a) {
  return gas('api', [token, fn, a === undefined ? null : a]).catch(e => {
    toast(e.message.replace(/^Error: /, ''), 1); if (/Sesi/.test(e.message)) logout(); throw e;
  });
}

/* ---------- Riwayat browser (tombol back) ---------- */
const hs = (m, o) => { try { history[m](o, ''); return true; } catch (e) { return false; } };
addEventListener('popstate', e => {
  const s = e.state || {};
  if (!$('#modal').classList.contains('hide')) { $('#modal').classList.add('hide'); const f = pend; pend = null; if (f) f(); return; }
  if (!$('#scrim').classList.contains('hide')) { hideNav(); return; }
  if (token && me && s.p && s.p !== page) go(s.p, false);
});
function openNav() { $('#nav').classList.add('open'); $('#scrim').classList.remove('hide'); hs('pushState', { p: page, n: 1 }); }
function hideNav() { $('#nav').classList.remove('open'); $('#scrim').classList.add('hide'); }
function closeNav() { if (history.state && history.state.n) history.back(); else hideNav(); }
function openM(html) {
  $('#mbox').innerHTML = html; $('#modal').classList.remove('hide');
  if (!hs('pushState', { p: page, m: 1 })) pend = null;
}
function closeM(cb) {
  if (history.state && history.state.m) { pend = cb || null; history.back(); }
  else { $('#modal').classList.add('hide'); if (cb) cb(); }
}
$('#modal').addEventListener('mousedown', e => { if (e.target.id === 'modal') closeM(); });

/* ---------- Login ---------- */
function brand(s) {
  const name = s.appName || 'Penilaian Santri';
  $('#lgName').textContent = name; $('#nvName').textContent = name; document.title = name;
  [['#lgLogo', '#lgDef'], ['#nvLogo', '#nvDef']].forEach(([i, d]) => { const el = $(i); if (s.logo) { el.src = s.logo; el.classList.remove('hide'); $(d).classList.add('hide'); } else { el.classList.add('hide'); $(d).classList.remove('hide'); } });
}
gas('getPublic', []).then(brand).catch(e => console.warn(e.message));

function doLogin(e) {
  e.preventDefault();
  const b = $('#lgBtn'); b.disabled = true; b.textContent = 'Memeriksa...';
  gas('login', [$('#u').value, $('#p').value]).then(r => {
    token = r.token; me = r.user; ST.set('t', token); ST.set('u', JSON.stringify(me));
    page = 'dashboard'; b.disabled = false; b.textContent = 'Masuk'; start();
  }).catch(er => { b.disabled = false; b.textContent = 'Masuk'; toast(er.message.replace(/^Error: /, ''), 1); });
}
function logout() {
  ST.clear(); try { DR = {}; } catch (e) { } token = null; me = null; started = false; hideNav(); $('#modal').classList.add('hide');
  $('#app').classList.add('hide'); $('#login').classList.remove('hide'); $('#p').value = ''; hs('replaceState', { l: 1 });
}
async function start() { try { await start_(); } catch (e) { showErr('Gagal memulai: ' + (e.stack || e.message || e)); } }
async function start_() {
  $('#login').classList.add('hide'); $('#app').classList.remove('hide');
  $('#meAv').textContent = me.nama.charAt(0).toUpperCase(); $('#meNm').textContent = me.nama; $('#meRl').textContent = me.role === 'admin' ? 'Administrator' : 'Guru';
  $('#title').textContent = 'Memuat...'; $('#view').innerHTML = '<div class="card empty">Memuat data, mohon tunggu...</div>';
  try { await load(); } catch (e) {
    if (!token) return;
    $('#title').textContent = 'Gagal memuat'; $('#view').innerHTML = '<div class="card empty">Data tidak bisa dimuat. Pastikan Code.gs sudah diperbarui dan di-deploy sebagai versi baru.<br><br><button class="btn" onclick="start()">Coba lagi</button> <button class="btn ghost" onclick="logout()">Keluar</button></div>'; return;
  }
  if (!MENU.find(m => m[0] === page)) page = 'dashboard';
  hs('replaceState', { p: page }); started = true; go(page, false);
}
async function load() {
  S = await call('all');
  N = {}; S.nilai.forEach(r => N[r.santriId + '|' + r.tahap + '|' + r.aspekId] = r.nilai);
  MU = {}; S.mun.forEach(r => MU[r.santriId] = r.nilai);
  brand(S.setting);
}

function go(p, push) {
  if (p === 'setting' && me.role !== 'admin') p = 'dashboard';
  const drawer = !$('#scrim').classList.contains('hide');
  if (push !== false && p !== page) hs(drawer ? 'replaceState' : 'pushState', { p });
  hideNav(); page = p; ST.set('pg', p);
  const items = MENU.filter(m => m[0] !== 'setting' || me.role === 'admin');
  $('#menu').innerHTML = items.map(m => `<a class="${m[0] === p ? 'on' : ''}" onclick="go('${m[0]}')">${ic(m[0])}${m[1]}</a>`).join('');
  const cur = MENU.find(m => m[0] === p);
  $('#title').textContent = cur[1]; $('#sub').textContent = cur[2]; $('#actions').innerHTML = '';
  scrollTo(0, 0);
  try { ({ dashboard, santri, materi, pm1: () => pm('PM1'), pm2: () => pm('PM2'), mun, setting })[p](); }
  catch (e) { showErr('Gagal menampilkan halaman ' + p + ': ' + e.message); $('#view').innerHTML = '<div class="card empty">Halaman gagal ditampilkan. Lihat pesan error di atas.</div>'; }
}
const refresh = async () => { await load(); go(page, false); };

/* ---------- Helpers nilai ---------- */
const aspekOf = m => S.aspek.filter(a => a.materi === m);
const val = (sid, t, aid) => N[sid + '|' + t + '|' + aid];
const avgMateri = (sid, t, m) => avg(aspekOf(m).map(a => val(sid, t, a.id)));
const avgAll = (sid, t) => avg(S.aspek.map(a => val(sid, t, a.id)));
const santriSorted = () => [...S.santri].sort((a, b) => a.nama.localeCompare(b.nama));
window.__ok_core = true;
</script>
<script>
/* ---------- Dashboard ---------- */
IC.trophy = '<path d="M6 9H4.5a2.5 2.5 0 0 1 0-5H6"/><path d="M18 9h1.5a2.5 2.5 0 0 0 0-5H18"/><path d="M4 22h16"/><path d="M10 14.66V17c0 .55-.47.98-1.97 1.21C7.85 18.75 7 20.24 7 22"/><path d="M14 14.66V17c0 .55.47.98 1.97 1.21C16.15 18.75 17 20.24 17 22"/><path d="M18 2H6v7a6 6 0 0 0 12 0V2Z"/>';
IC.crown = '<path d="m2 4 3 12h14l3-12-6 7-4-7-4 7-6-7zM5 20h14"/>';
const finalAvg = sid => { const m = MU[sid], pr = avgAll(sid, 'PM2'); return pr != null && isF(m) ? (pr + +m) / 2 : null; };
function dashboard() {
  const L = S.santri.filter(s => s.jk === 'L').length, P = S.santri.filter(s => s.jk === 'P').length;
  const a1 = avg(S.santri.map(s => avgAll(s.id, 'PM1'))), a2 = avg(S.santri.map(s => avgAll(s.id, 'PM2')));
  const am = avg(S.santri.map(s => finalAvg(s.id)));
  const ranked = santriSorted().map(s => ({ s, f: finalAvg(s.id), p: avgAll(s.id, 'PM2'), m: MU[s.id] })).filter(x => x.f != null).sort((x, y) => y.f - x.f || x.s.nama.localeCompare(y.s.nama));
  const top = ranked.slice(0, 10);
  $('#view').innerHTML = `
  <div class="stats">
    <div class="card stat"><div class="chip">${ic('santri')}</div><div><b>${S.santri.length}</b><span>Santri (${L} putra, ${P} putri)</span></div></div>
    <div class="card stat"><div class="chip">${ic('pm1')}</div><div><b>${fmt(a1)}</b><span>Rata-rata Pra Munaqosah 1</span></div></div>
    <div class="card stat"><div class="chip">${ic('pm2')}</div><div><b>${fmt(a2)}</b><span>Rata-rata Pra Munaqosah 2</span></div></div>
    <div class="card stat"><div class="chip g">${ic('mun')}</div><div><b>${fmt(am)}</b><span>Rata-rata akhir Munaqosah</span></div></div>
  </div>
  <div class="card" style="margin-bottom:16px">
    <div class="cardhead"><div class="chip g">${ic('trophy')}</div>
      <div class="grow"><h3>10 Santri Terbaik</h3><small>Berdasarkan rata-rata akhir (Pra Munaqosah 2 &amp; Munaqosah)</small></div>
      <span class="pill">${ranked.length} dari ${S.santri.length} santri dinilai</span></div>
    ${top.length ? `<ol class="top10">${top.map((x, i) => `<li class="rk ${i < 3 ? 'r' + (i + 1) : ''}">
        <span class="rb">${i === 0 ? ic('crown') : i + 1}</span>
        <div class="rinfo"><b>${esc(x.s.nama)}</b><small>Pra Munaqosah 2: ${fmt(x.p)} &middot; Munaqosah: ${fmt(+x.m)}</small><div class="bar"><i style="width:${Math.min(100, x.f)}%"></i></div></div>
        <span class="rs">${fmt(x.f)}</span></li>`).join('')}</ol>`
    : '<div class="empty">Belum ada santri dengan rata-rata akhir.<br>Isi nilai Pra Munaqosah 2 dan nilai Munaqosah terlebih dahulu.</div>'}
  </div>
  <div class="card"><h3>Rata-rata per materi</h3><span style="color:var(--mut);font-size:13px">Pra Munaqosah 2</span>
    <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:4px 32px">
    ${MATERI.map(m => { const v = avg(S.santri.map(s => avgMateri(s.id, 'PM2', m))); return `<div style="margin-top:14px"><div class="row sp"><span>${esc(m)}</span><b>${fmt(v)}</b></div><div class="bar"><i style="width:${v || 0}%"></i></div></div>`; }).join('')}
    </div>
  </div>`;
}

/* ---------- Modal form ---------- */
function form(title, fields, data, onSave) {
  data = data || {};
  openM(`<h3>${title}</h3><form id="mf">
   <div class="grid2">${fields.map(f => `<div style="${f.full ? 'grid-column:1/-1' : ''}"><label for="f_${f.k}">${f.l}</label>${
     f.t === 'select' ? `<select id="f_${f.k}">${f.o.map(o => `<option value="${o[0]}" ${data[f.k] === o[0] ? 'selected' : ''}>${o[1]}</option>`).join('')}</select>`
     : f.t === 'textarea' ? `<textarea id="f_${f.k}" rows="3">${esc(data[f.k])}</textarea>`
     : `<input id="f_${f.k}" type="${f.t || 'text'}" value="${f.t === 'password' ? '' : esc(data[f.k])}" ${f.r ? 'required' : ''}>`}</div>`).join('')}</div>
   <div class="row" style="justify-content:flex-end;margin-top:22px"><button type="button" class="btn ghost" onclick="closeM()">Batal</button><button class="btn">${ic('save')}Simpan</button></div></form>`);
  $('#mf').onsubmit = async e => {
    e.preventDefault();
    const o = { ...data }; fields.forEach(f => o[f.k] = $('#f_' + f.k).value);
    try { await onSave(o); closeM(async () => { await refresh(); toast('Tersimpan.'); }); } catch (er) { }
  };
}
async function hapus(fn, id, label) { if (!confirm('Hapus ' + label + '?')) return; try { await call(fn, id); await refresh(); toast('Terhapus.'); } catch (e) { } }

/* ---------- Data Santri ---------- */
const FS = [
  { k: 'nama', l: 'Nama lengkap', r: 1, full: 1 },
  { k: 'jk', l: 'Jenis kelamin', t: 'select', o: [['L', 'Laki-laki'], ['P', 'Perempuan']] },
  { k: 'anakke', l: 'Anak ke', t: 'number' },
  { k: 'tempat', l: 'Tempat lahir' }, { k: 'tgl', l: 'Tanggal lahir', t: 'date' },
  { k: 'ayah', l: 'Nama ayah' }, { k: 'ibu', l: 'Nama ibu' },
  { k: 'alamat', l: 'Alamat', t: 'textarea', full: 1 }
];
const tglIndo = s => s ? new Date(s + 'T00:00:00').toLocaleDateString('id-ID', { day: 'numeric', month: 'long', year: 'numeric' }) : '';
function santri() {
  $('#actions').innerHTML = `<button class="btn ghost" onclick="dlTemplate()">${ic('down')}Template Excel</button><button class="btn ghost" onclick="importUI()">${ic('up')}Impor Excel</button><button class="btn" onclick="editSantri()">${ic('plus')}Tambah santri</button>`;
  const rows = santriSorted();
  $('#view').innerHTML = `<div class="wrap rtw"><table class="rt"><thead><tr><th>No</th><th>Nama</th><th>L/P</th><th>Tempat, tanggal lahir</th><th class="c">Anak ke</th><th>Ayah</th><th>Ibu</th><th>Alamat</th><th></th></tr></thead><tbody>${
    rows.length ? rows.map((s, i) => `<tr><td data-l="No">${i + 1}</td><td class="nm" data-l="Nama"><b>${esc(s.nama)}</b></td><td data-l="Jenis kelamin"><span class="tag ${s.jk === 'P' ? 'p' : ''}">${s.jk === 'P' ? 'Perempuan' : 'Laki-laki'}</span></td><td data-l="Tempat, tgl lahir">${esc(s.tempat)}${s.tempat && s.tgl ? ', ' : ''}${tglIndo(s.tgl)}</td><td class="c" data-l="Anak ke">${esc(s.anakke)}</td><td data-l="Ayah">${esc(s.ayah)}</td><td data-l="Ibu">${esc(s.ibu)}</td><td data-l="Alamat" style="white-space:normal;min-width:180px">${esc(s.alamat)}</td>
    <td><div class="row"><button class="btn ghost sm" onclick="editSantri('${s.id}')">${ic('edit')}Ubah</button><button class="btn bad sm" onclick="hapus('delSantri','${s.id}','santri ini')">${ic('trash')}Hapus</button></div></td></tr>`).join('')
    : '<tr><td colspan="9" class="empty">Belum ada santri. Tambahkan satu per satu, atau impor dari Excel.</td></tr>'}</tbody></table></div>`;
}
const editSantri = id => form(id ? 'Ubah santri' : 'Tambah santri', FS, S.santri.find(s => s.id === id), o => call('saveSantri', o));

/* ---------- Template & Impor Excel ---------- */
const HEAD = ['Nama', 'Jenis Kelamin (L/P)', 'Tempat Lahir', 'Tanggal Lahir (YYYY-MM-DD)', 'Anak Ke', 'Nama Ayah', 'Nama Ibu', 'Alamat'];
function dlTemplate() {
  if (typeof XLSX === 'undefined') return toast('Pustaka Excel belum termuat. Periksa koneksi internet.', 1);
  const ws = XLSX.utils.aoa_to_sheet([HEAD,
    ['Ahmad Fauzi', 'L', 'Kediri', '2015-03-21', '2', 'Abdullah', 'Siti Aminah', 'Jl. Melati No. 5, Kediri'],
    ['Aisyah Putri', 'P', 'Nganjuk', '2014-11-02', '1', 'Muhammad Ali', 'Fatimah', 'Dsn. Sukorejo RT 02/01']]);
  ws['!cols'] = [26, 20, 18, 26, 9, 22, 22, 40].map(w => ({ wch: w }));
  const info = XLSX.utils.aoa_to_sheet([['Petunjuk pengisian'], ['1. Isi data mulai baris ke-2 pada sheet "Data Santri". Hapus dua baris contoh.'], ['2. Kolom Nama wajib diisi.'], ['3. Jenis kelamin: L atau P (boleh juga Laki-laki / Perempuan).'], ['4. Tanggal lahir: format YYYY-MM-DD (contoh 2015-03-21) atau DD/MM/YYYY.'], ['5. Jangan mengubah urutan atau nama kolom.']]);
  info['!cols'] = [{ wch: 80 }];
  const wb = XLSX.utils.book_new(); XLSX.utils.book_append_sheet(wb, ws, 'Data Santri'); XLSX.utils.book_append_sheet(wb, info, 'Petunjuk');
  XLSX.writeFile(wb, 'template-data-santri.xlsx');
  toast('Template diunduh.');
}
function importUI() {
  openM(`<h3>Impor data santri</h3><p style="color:var(--mut);margin:4px 0 14px">Pilih file Excel (.xlsx) atau CSV sesuai template. Santri dengan nama yang sudah ada akan dilewati.</p>
  <div class="drop"><input id="imf" type="file" accept=".xlsx,.xls,.csv" onchange="readImport(this)"></div>
  <div id="imres" style="margin-top:14px"></div>
  <div class="row" style="justify-content:space-between;margin-top:18px;flex-wrap:wrap"><button class="btn ghost" onclick="dlTemplate()">${ic('down')}Template</button><div class="row"><button class="btn ghost" onclick="closeM()">Batal</button><button class="btn" id="imgo" disabled>${ic('up')}Impor</button></div></div>`);
}
const pad = n => String(n).padStart(2, '0');
function toDate(v) {
  if (v instanceof Date) return isNaN(v) ? '' : new Date(v.getTime() + 12 * 36e5).toISOString().slice(0, 10);
  v = String(v == null ? '' : v).trim(); let m;
  if ((m = v.match(/^(\d{4})-(\d{1,2})-(\d{1,2})/))) return `${m[1]}-${pad(m[2])}-${pad(m[3])}`;
  if ((m = v.match(/^(\d{1,2})[\/\-.](\d{1,2})[\/\-.](\d{4})/))) return `${m[3]}-${pad(m[2])}-${pad(m[1])}`;
  return '';
}
function readImport(inp) {
  const f = inp.files[0]; if (!f) return;
  const res = $('#imres'), go_ = $('#imgo'); go_.disabled = true; res.textContent = 'Membaca file...';
  if (typeof XLSX === 'undefined') { res.textContent = 'Pustaka Excel belum termuat. Periksa koneksi internet.'; return; }
  const r = new FileReader();
  r.onload = () => {
    try {
      const wb = XLSX.read(r.result, { type: 'array', cellDates: true });
      const rows = XLSX.utils.sheet_to_json(wb.Sheets[wb.SheetNames[0]], { defval: '' });
      const key = k => String(k).toLowerCase().replace(/\(.*?\)/g, '').replace(/[^a-z]/g, '');
      const pick = (o, names) => { for (const k in o) if (names.includes(key(k))) return o[k]; return ''; };
      const have = new Set(S.santri.map(s => s.nama.trim().toLowerCase())), seen = new Set(), ok = []; let dup = 0, bad = 0;
      rows.forEach(o => {
        const nama = String(pick(o, ['nama', 'namasantri', 'namalengkap'])).trim();
        if (!nama) { if (Object.values(o).some(v => v !== '')) bad++; return; }
        if (have.has(nama.toLowerCase()) || seen.has(nama.toLowerCase())) { dup++; return; }
        seen.add(nama.toLowerCase());
        const j = String(pick(o, ['jeniskelamin', 'jk', 'lp'])).trim().toLowerCase();
        ok.push({
          nama, jk: /^(p|perempuan|wanita|female)/.test(j) ? 'P' : 'L',
          tempat: String(pick(o, ['tempatlahir', 'tempat'])).trim(), tgl: toDate(pick(o, ['tanggallahir', 'tgllahir', 'tgl', 'ttl'])),
          anakke: String(pick(o, ['anakke', 'anak'])).trim(), ayah: String(pick(o, ['namaayah', 'ayah'])).trim(),
          ibu: String(pick(o, ['namaibu', 'ibu'])).trim(), alamat: String(pick(o, ['alamat'])).trim()
        });
      });
      res.innerHTML = `<div class="card" style="box-shadow:none;background:#f6f9f8"><b>${ok.length}</b> santri siap diimpor${dup ? `<br><span style="color:var(--mut)">${dup} dilewati (nama sudah ada atau ganda)</span>` : ''}${bad ? `<br><span style="color:var(--bad)">${bad} baris dilewati (nama kosong)</span>` : ''}${ok.length ? `<div style="margin-top:8px;color:var(--mut);font-size:13px">Contoh: ${ok.slice(0, 3).map(x => esc(x.nama)).join(', ')}${ok.length > 3 ? ', ...' : ''}</div>` : ''}</div>`;
      go_.disabled = !ok.length;
      go_.onclick = async () => { go_.disabled = true; try { const n = await call('importSantri', ok); closeM(async () => { await refresh(); toast(n + ' santri berhasil diimpor.'); }); } catch (e) { go_.disabled = false; } };
    } catch (e) { res.innerHTML = '<span style="color:var(--bad)">File tidak bisa dibaca. Gunakan file sesuai template.</span>'; }
  };
  r.readAsArrayBuffer(f);
}

/* ---------- Materi & Aspek ---------- */
function materi() {
  const list = aspekOf(tabMateri);
  $('#view').innerHTML = `<div class="tabs">${MATERI.map(m => `<button class="${m === tabMateri ? 'on' : ''}" onclick="tabMateri=this.dataset.m;materi()" data-m="${esc(m)}">${esc(m)}</button>`).join('')}</div>
  <div class="card"><div class="row sp" style="margin-bottom:10px;flex-wrap:wrap"><h3 style="margin:0">Aspek penilaian: ${esc(tabMateri)}</h3><button class="btn sm" onclick="editAspek()">${ic('plus')}Tambah aspek</button></div>
  <table><tbody>${list.length ? list.map((a, i) => `<tr><td style="width:36px;color:var(--mut)">${i + 1}</td><td style="width:100%;white-space:normal">${esc(a.aspek)}</td><td><div class="row"><button class="btn ghost sm" onclick="editAspek('${a.id}')" aria-label="Ubah">${ic('edit')}</button><button class="btn bad sm" onclick="hapus('delAspek','${a.id}','aspek ini beserta nilainya')" aria-label="Hapus">${ic('trash')}</button></div></td></tr>`).join('') : '<tr><td class="empty">Belum ada aspek untuk materi ini.</td></tr>'}</tbody></table></div>`;
}
const editAspek = id => form(id ? 'Ubah aspek' : 'Tambah aspek', [{ k: 'aspek', l: 'Nama aspek (contoh: Tajwid)', r: 1, full: 1 }],
  id ? S.aspek.find(a => a.id === id) : { materi: tabMateri }, o => call('saveAspek', { ...o, materi: o.materi || tabMateri }));

/* ---------- Pra Munaqosah 1 & 2 (per materi, per santri) ---------- */
IC.right = '<path d="M5 12h14M13 5l7 7-7 7"/>'; IC.chev = '<path d="m6 9 6 6 6-6"/>';
let DR = {}, PMS = { t: null, m: null, open: null, q: '' };
const dkey = (sid, t, aid) => sid + '|' + t + '|' + aid;
const dv = (sid, t, aid) => { const k = dkey(sid, t, aid); return k in DR ? DR[k] : N[k]; };
const isF = v => v !== '' && v != null && !isNaN(v);
const nFilled = (sid, t, m) => aspekOf(m).filter(a => isF(dv(sid, t, a.id))).length;
const mAvg = (sid, t, m) => avg(aspekOf(m).map(a => dv(sid, t, a.id)));
const dirtyCount = (t, m) => aspekOf(m).reduce((n, a) => n + S.santri.filter(s => dkey(s.id, t, a.id) in DR).length, 0);
const pmMaterials = () => MATERI.filter(m => aspekOf(m).length);

function pm(t) {
  const tbl = pmMaterials();
  $('#actions').innerHTML = `<button class="btn ghost" onclick="exportNilai('${t}')">${ic('down')}Download Excel</button>`;
  if (!S.santri.length || !tbl.length) { $('#view').innerHTML = '<div class="card empty">Tambahkan data santri dan aspek materi terlebih dahulu.</div>'; return; }
  if (PMS.t !== t) { PMS.t = t; PMS.open = null; }
  if (!tbl.includes(PMS.m)) PMS.m = tbl[0];
  $('#view').innerHTML = `<div id="pmtabs" class="pmtabs" role="tablist"></div>
   <div class="pmbar"><div class="srch"><input id="pmq" type="search" placeholder="Cari nama santri..." value="${esc(PMS.q)}" oninput="PMS.q=this.value;pmList()" aria-label="Cari santri"></div><div class="pmhint">Ketuk nama santri untuk membuka form penilaian.</div></div>
   <div id="pmlist"></div><div id="pmfoot"></div>`;
  pmTabs(); pmList();
}
function pmTabs() {
  const t = PMS.t;
  $('#pmtabs').innerHTML = pmMaterials().map((m, i) => {
    const n = aspekOf(m).length, done = S.santri.filter(s => nFilled(s.id, t, m) === n).length;
    return `<button role="tab" aria-selected="${m === PMS.m}" class="${m === PMS.m ? 'on' : ''}" onclick="pmTab(${i})"><span class="pn">${i + 1}</span><span>${esc(m)}</span><small>${done}/${S.santri.length}</small>${dirtyCount(t, m) ? '<i class="dot" title="Ada nilai belum disimpan"></i>' : ''}</button>`;
  }).join('');
}
function pmTab(i) { PMS.m = pmMaterials()[i]; PMS.open = null; pm(PMS.t); scrollTo(0, 0); }
const pmFiltered = () => { const q = PMS.q.trim().toLowerCase(); return santriSorted().filter(s => !q || s.nama.toLowerCase().includes(q)); };
const sDirty = sid => aspekOf(PMS.m).some(a => dkey(sid, PMS.t, a.id) in DR);
function pmList() {
  const t = PMS.t, m = PMS.m, as = aspekOf(m), all = santriSorted(), list = pmFiltered();
  $('#pmlist').innerHTML = list.length ? list.map(s => {
    const open = PMS.open === s.id, f = nFilled(s.id, t, m), av = fmt(mAvg(s.id, t, m)), d = sDirty(s.id);
    return `<div class="acc ${open ? 'open' : ''}" id="ac_${s.id}">
     <button class="acc-h" onclick="pmOpen('${s.id}')" aria-expanded="${open}">
      <span class="no">${all.indexOf(s) + 1}</span><span class="nm">${esc(s.nama)}</span><i class="dot2" id="dt_${s.id}" ${d ? '' : 'hidden'} title="Belum disimpan"></i>
      <span class="chip2 ${f === as.length ? 'ok' : f ? 'part' : ''}" id="st_${s.id}">${f}/${as.length}</span><span class="avb" id="av_${s.id}">${av}</span>${ic('chev')}
     </button>${open ? `<div class="acc-b"><div class="agrid">${as.map(x => { const v = dv(s.id, t, x.id); return `<div><label for="in_${s.id}_${x.id}">${esc(x.aspek)}</label><input class="pin" id="in_${s.id}_${x.id}" type="number" inputmode="decimal" min="0" max="100" step="any" placeholder="0-100" value="${isF(v) ? esc(v) : ''}" oninput="pmIn(this,'${s.id}','${x.id}')" onkeydown="pmKey(event,'${s.id}')"></div>`; }).join('')}</div>
      <div class="acc-f"><span>Rata-rata ${esc(m)}: <b id="avb_${s.id}">${av}</b> <span id="sv_${s.id}" class="${d ? 'dirty' : 'clean'}">${d ? 'Belum disimpan' : 'Tersimpan'}</span></span>
       <div class="row"><button class="btn sm acc" onclick="pmSaveS('${s.id}',false)">${ic('save')}Simpan</button><button class="btn sm" onclick="pmSaveS('${s.id}',true)">Simpan &amp; berikutnya ${ic('right')}</button></div></div></div>` : ''}</div>`;
  }).join('') : '<div class="card empty">Santri tidak ditemukan.</div>';
  pmFoot();
}
function pmOpen(id) {
  PMS.open = PMS.open === id ? null : id; pmList();
  if (PMS.open) {
    const el = document.getElementById('ac_' + id); if (el) el.scrollIntoView({ block: 'nearest', behavior: 'smooth' });
    if (matchMedia('(hover:hover)').matches) { const i = el && el.querySelector('input'); if (i) i.focus({ preventScroll: true }); }
  }
}
function pmNext(id) {
  const list = pmFiltered(), i = list.findIndex(s => s.id === id), nx = list[i + 1];
  PMS.open = nx ? nx.id : null; pmList();
  const el = document.getElementById(nx ? 'ac_' + nx.id : 'pmfoot'); if (el) el.scrollIntoView({ block: 'nearest', behavior: 'smooth' });
  if (nx && matchMedia('(hover:hover)').matches) { const f = el.querySelector('input'); if (f) f.focus({ preventScroll: true }); }
}
function pmKey(e, sid) {
  if (e.key !== 'Enter') return; e.preventDefault();
  const ins = [...document.querySelectorAll('#ac_' + sid + ' input.pin')], i = ins.indexOf(e.target);
  if (i < ins.length - 1) ins[i + 1].focus(); else pmSaveS(sid, true);
}
function pmIn(el, sid, aid) {
  let v = el.value;
  if (v !== '') { v = Math.min(100, Math.max(0, +v)); if (+el.value !== v) el.value = v; }
  DR[dkey(sid, PMS.t, aid)] = v;
  const m = PMS.m, n = aspekOf(m).length, f = nFilled(sid, PMS.t, m), av = fmt(mAvg(sid, PMS.t, m));
  const st = $('#st_' + sid); st.textContent = f + '/' + n; st.className = 'chip2 ' + (f === n ? 'ok' : f ? 'part' : '');
  $('#av_' + sid).textContent = av; $('#avb_' + sid).textContent = av;
  $('#dt_' + sid).hidden = false; const sv = $('#sv_' + sid); sv.className = 'dirty'; sv.textContent = 'Belum disimpan';
  pmTabs(); pmFoot();
}
function pmFoot() {
  const t = PMS.t, tbl = pmMaterials(), i = tbl.indexOf(PMS.m), d = dirtyCount(t, PMS.m);
  $('#pmfoot').innerHTML = `<div class="pmfoot"><div><div class="k">Rata-rata kelas &middot; ${esc(PMS.m)}</div><b class="big">${fmt(avg(S.santri.map(s => mAvg(s.id, t, PMS.m))))}</b>${d ? `<span class="dirty">${d} nilai belum disimpan (simpan di tiap santri)</span>` : '<span class="clean">Semua nilai tersimpan</span>'}</div>
   ${i < tbl.length - 1 ? `<button class="btn ghost" onclick="pmTab(${i + 1})">Materi berikutnya ${ic('right')}</button>` : ''}</div>`;
}
async function pmSaveS(sid, next) {
  const t = PMS.t, m = PMS.m, list = [], keys = [];
  aspekOf(m).forEach(a => { const k = dkey(sid, t, a.id); if (k in DR) { list.push({ santriId: sid, tahap: t, aspekId: a.id, nilai: DR[k] }); keys.push(k); } });
  const after = () => { if (next) pmNext(sid); };
  if (!list.length) { toast('Tidak ada perubahan untuk santri ini.'); after(); return; }
  try {
    await call('saveNilai', list); keys.forEach(k => delete DR[k]); await load();
    const s = S.santri.find(x => x.id === sid); toast('Nilai ' + (s ? s.nama : '') + ' tersimpan.');
    pmTabs(); pmList(); after();
  } catch (e) { }
}

/* ---------- Munaqosah ---------- */
function mun() {
  $('#actions').innerHTML = `<button class="btn ghost" onclick="exportNilai('MUN')">${ic('down')}Download Excel</button><button class="btn acc" onclick="saveMun()">${ic('save')}Simpan nilai</button>`;
  if (!S.santri.length) { $('#view').innerHTML = '<div class="card empty">Belum ada data santri.</div>'; return; }
  $('#view').innerHTML = `<div class="wrap"><table><thead><tr><th>No</th><th>Nama santri</th><th class="c">Rata-rata Pra Munaqosah 2</th><th class="c">Nilai Munaqosah</th><th class="c">Rata-rata akhir</th></tr></thead><tbody>${
    santriSorted().map((s, i) => `<tr data-s="${s.id}" data-p="${avgAll(s.id, 'PM2') ?? ''}"><td>${i + 1}</td><td><b>${esc(s.nama)}</b></td><td class="c">${fmt(avgAll(s.id, 'PM2'))}</td>
    <td class="c"><input class="n" type="number" inputmode="decimal" min="0" max="100" step="any" value="${esc(MU[s.id] ?? '')}" oninput="recMun(this.closest('tr'))" aria-label="Nilai munaqosah ${esc(s.nama)}"></td><td class="c avg"></td></tr>`).join('')}</tbody></table></div>`;
  document.querySelectorAll('#view tbody tr').forEach(recMun);
}
function recMun(tr) {
  const p = tr.dataset.p, m = tr.querySelector('input').value;
  tr.querySelector('.avg').textContent = p !== '' && m !== '' ? fmt((+p + +m) / 2) : '-';
}
async function saveMun() {
  const list = [...document.querySelectorAll('#view tbody tr')].map(tr => ({ santriId: tr.dataset.s, nilai: tr.querySelector('input').value === '' ? '' : Math.min(100, Math.max(0, +tr.querySelector('input').value)) }))
    .filter(x => x.nilai !== '' || MU[x.santriId] !== undefined);
  try { await call('saveMun', list); await refresh(); toast('Nilai munaqosah tersimpan.'); } catch (e) { }
}

/* ---------- Setting ---------- */
function setting() {
  $('#view').innerHTML = `
  <div class="two">
   <div class="card"><h3>Tampilan aplikasi</h3>
     <label for="an">Nama aplikasi / lembaga (judul KOP)</label><input id="an" value="${esc(S.setting.appName)}">
     <label for="al">Alamat lembaga (baris kedua KOP)</label><input id="al" value="${esc(S.setting.alamat)}" placeholder="Contoh: Jl. Melati No. 5, Kediri">
     <button class="btn" style="margin-top:12px" onclick="saveName()">${ic('save')}Simpan</button>
     <label for="lg" style="margin-top:24px">Logo (PNG/JPG, maks. 1 MB)</label>
     ${S.setting.logo ? `<img src="${esc(S.setting.logo)}" style="width:72px;height:72px;border-radius:18px;object-fit:cover;background:#eee;margin-bottom:10px;display:block" alt="Logo saat ini">` : ''}
     <input id="lg" type="file" accept="image/*" onchange="upLogo(this)">
   </div>
   <div class="card"><div class="row sp" style="margin-bottom:8px"><h3 style="margin:0">Pengguna</h3><button class="btn sm" onclick="editUser()">${ic('plus')}Tambah</button></div>
     <table><tbody>${S.users.map(u => `<tr><td style="white-space:normal"><b>${esc(u.nama)}</b><br><span style="color:var(--mut);font-size:13px">${esc(u.username)} &middot; ${u.role}</span></td><td><div class="row"><button class="btn ghost sm" onclick="editUser('${u.id}')" aria-label="Ubah">${ic('edit')}</button><button class="btn bad sm" onclick="hapus('delUser','${u.id}','user ini')" aria-label="Hapus">${ic('trash')}</button></div></td></tr>`).join('')}</tbody></table>
   </div>
  </div>`;
}
async function saveName() { try { await call('saveSetting', { appName: $('#an').value.trim() || 'Penilaian Santri', alamat: $('#al').value.trim() }); await refresh(); toast('Pengaturan disimpan.'); } catch (e) { } }
function upLogo(inp) {
  const f = inp.files[0]; if (!f) return;
  if (f.size > 1048576) { toast('Ukuran logo maksimal 1 MB.', 1); inp.value = ''; return; }
  const r = new FileReader();
  r.onload = async () => { try { toast('Mengunggah logo...'); await call('uploadLogo', { data: r.result.split(',')[1], type: f.type, name: f.name }); await refresh(); toast('Logo diperbarui.'); } catch (e) { } };
  r.readAsDataURL(f);
}
const editUser = id => form(id ? 'Ubah user' : 'Tambah user', [
  { k: 'nama', l: 'Nama', r: 1 }, { k: 'username', l: 'Username', r: 1 },
  { k: 'role', l: 'Peran', t: 'select', o: [['guru', 'Guru (input nilai)'], ['admin', 'Admin (semua akses)']] },
  { k: 'password', l: id ? 'Password baru (kosongkan jika tidak diubah)' : 'Password', t: 'password', r: !id }
], S.users.find(u => u.id === id), o => call('saveUser', o));

/* ---------- Download Excel nilai (dengan KOP + logo) ---------- */
let LOGO = { url: null, img: null };
async function getLogo() {
  const url = S.setting.logo || '';
  if (!url) return null;
  if (LOGO.url !== url) { try { LOGO = { url, img: await call('logoData') }; } catch (e) { LOGO = { url, img: null }; } }
  return LOGO.img;
}
const colL = n => { let s = ''; while (n > 0) { const m = (n - 1) % 26; s = String.fromCharCode(65 + m) + s; n = Math.floor((n - 1) / 26); } return s; };
const rd = x => Math.round(x * 100) / 100;
const EXP = { PM1: 'Rekap Nilai Pra Munaqosah 1', PM2: 'Rekap Nilai Pra Munaqosah 2', MUN: 'Rekap Nilai Munaqosah' };

async function exportNilai(kind) {
  if (typeof ExcelJS === 'undefined') return toast('Pustaka Excel belum termuat. Periksa koneksi internet.', 1);
  if (!S.santri.length) return toast('Belum ada data santri.', 1);
  toast('Menyiapkan file Excel...');
  try {
    const wb = new ExcelJS.Workbook(), ws = wb.addWorksheet(EXP[kind].replace(/[\\\/?*\[\]:]/g, ''));
    const rows = santriSorted(), thin = { style: 'thin', color: { argb: 'FF9DB3AC' } };
    const border = { top: thin, left: thin, bottom: thin, right: thin };
    const inp = (sid, aid) => { const v = dv(sid, kind, aid); return isF(v) ? +v : null; };
    const avgCols = [], colVals = {}; const push = (c, v) => { if (v !== '' && v != null) (colVals[c] = colVals[c] || []).push(v); };
    let total, HR, D, groups = [];

    if (kind === 'MUN') {
      total = 5; HR = 6; D = 7;
      ['No', 'Nama santri', 'Rata-rata Pra Munaqosah 2', 'Nilai Munaqosah', 'Rata-rata akhir'].forEach((t, i) => ws.getCell(HR, i + 1).value = t);
      avgCols.push(5);
      rows.forEach((s, i) => {
        const r = D + i, tr = document.querySelector(`#view tr[data-s="${s.id}"]`);
        const p = tr && tr.dataset.p !== '' ? +tr.dataset.p : null, mv = tr && tr.querySelector('input').value !== '' ? +tr.querySelector('input').value : null;
        ws.getCell(r, 1).value = i + 1; ws.getCell(r, 2).value = s.nama;
        ws.getCell(r, 3).value = p == null ? null : rd(p); ws.getCell(r, 4).value = mv;
        const res = p != null && mv != null ? rd((p + mv) / 2) : '';
        ws.getCell(r, 5).value = { formula: `IF(AND(ISNUMBER(C${r}),ISNUMBER(D${r})),AVERAGE(C${r}:D${r}),"")`, result: res };
        push(3, p == null ? null : rd(p)); push(4, mv); push(5, res);
      });
    } else {
      const tbl = MATERI.filter(m => aspekOf(m).length);
      if (!tbl.length) return toast('Belum ada aspek penilaian.', 1);
      let c = 3;
      tbl.forEach(m => { const as = aspekOf(m); groups.push({ m, as, from: c, to: c + as.length - 1, avg: c + as.length }); c += as.length + 1; });
      total = c; HR = 6; D = 8;
      ws.getCell(HR, 1).value = 'No'; ws.getCell(HR, 2).value = 'Nama santri'; ws.getCell(HR, total).value = 'Rata-rata akhir';
      ws.mergeCells(HR, 1, HR + 1, 1); ws.mergeCells(HR, 2, HR + 1, 2); ws.mergeCells(HR, total, HR + 1, total);
      groups.forEach(g => {
        ws.getCell(HR, g.from).value = g.m; ws.mergeCells(HR, g.from, HR, g.avg);
        g.as.forEach((a, k) => ws.getCell(HR + 1, g.from + k).value = a.aspek);
        ws.getCell(HR + 1, g.avg).value = 'Rata-rata'; avgCols.push(g.avg);
      });
      avgCols.push(total);
      rows.forEach((s, i) => {
        const r = D + i, all = [], parts = [];
        ws.getCell(r, 1).value = i + 1; ws.getCell(r, 2).value = s.nama;
        groups.forEach(g => {
          const vs = [];
          g.as.forEach((a, k) => { const v = inp(s.id, a.id); ws.getCell(r, g.from + k).value = v; if (v != null) { vs.push(v); all.push(v); push(g.from + k, v); } });
          const rng = `${colL(g.from)}${r}:${colL(g.to)}${r}`, res = vs.length ? rd(avg(vs)) : '';
          ws.getCell(r, g.avg).value = { formula: `IFERROR(AVERAGE(${rng}),"")`, result: res }; push(g.avg, res); parts.push(rng);
        });
        const fr = all.length ? rd(avg(all)) : '';
        ws.getCell(r, total).value = { formula: `IFERROR(AVERAGE(${parts.join(',')}),"")`, result: fr }; push(total, fr);
      });
    }

    // baris rata-rata kelas
    const last = D + rows.length - 1, F = last + 1;
    ws.getCell(F, 1).value = 'Rata-rata semua santri'; ws.mergeCells(F, 1, F, 2);
    for (let c = 3; c <= total; c++) {
      const L = colL(c), vs = colVals[c] || [];
      ws.getCell(F, c).value = { formula: `IFERROR(AVERAGE(${L}${D}:${L}${last}),"")`, result: vs.length ? rd(avg(vs)) : '' };
    }

    // gaya tabel
    const hdrEnd = D - 1;
    for (let r = HR; r <= F; r++) for (let c = 1; c <= total; c++) {
      const cell = ws.getCell(r, c); cell.border = border;
      const isH = r <= hdrEnd, isF = r === F, isAvg = avgCols.includes(c);
      cell.alignment = { vertical: 'middle', horizontal: c === 2 && !isH && !isF ? 'left' : 'center', wrapText: isH };
      if (isH) { cell.fill = { type: 'pattern', pattern: 'solid', fgColor: { argb: 'FF0F3D33' } }; cell.font = { bold: true, color: { argb: 'FFFFFFFF' } }; }
      else if (isF) { cell.fill = { type: 'pattern', pattern: 'solid', fgColor: { argb: 'FFE4F0EC' } }; cell.font = { bold: true }; if (c > 2) cell.numFmt = '0.00'; }
      else { if (c > 2) cell.numFmt = '0.00'; if (isAvg) { cell.fill = { type: 'pattern', pattern: 'solid', fgColor: { argb: 'FFFBF6EA' } }; cell.font = { bold: true, color: { argb: 'FF7A5200' } }; } }
    }
    ws.getColumn(1).width = 6; ws.getColumn(2).width = 32;
    for (let c = 3; c <= total; c++) ws.getColumn(c).width = kind === 'MUN' ? 20 : (avgCols.includes(c) ? 12 : 11);
    ws.getRow(HR).height = kind === 'MUN' ? 34 : 22; if (kind !== 'MUN') ws.getRow(HR + 1).height = 20;

    // KOP
    const tgl = new Date().toLocaleDateString('id-ID', { day: 'numeric', month: 'long', year: 'numeric' });
    const kop = [
      [1, (S.setting.appName || '').toUpperCase(), { bold: true, size: 16 }, 26],
      [2, S.setting.alamat || '', { size: 10 }, 16],
      [3, EXP[kind].toUpperCase(), { bold: true, size: 13 }, 22],
      [4, 'Dicetak: ' + tgl, { italic: true, size: 9, color: { argb: 'FF555555' } }, 16]
    ];
    kop.forEach(([r, text, font, h]) => {
      ws.mergeCells(r, 1, r, total); const c = ws.getCell(r, 1);
      c.value = text; c.font = font; c.alignment = { horizontal: 'center', vertical: 'middle' }; ws.getRow(r).height = h;
    });
    for (let c = 1; c <= total; c++) ws.getCell(4, c).border = { bottom: { style: 'medium', color: { argb: 'FF0F3D33' } } };
    ws.getRow(5).height = 8;
    const logo = await getLogo();
    if (logo) {
      const ext = /png/.test(logo.type) ? 'png' : /gif/.test(logo.type) ? 'gif' : 'jpeg';
      const id = wb.addImage({ base64: `data:${logo.type};base64,${logo.data}`, extension: ext });
      ws.addImage(id, { tl: { col: 0.2, row: 0.1 }, ext: { width: 84, height: 84 } });
    }
    ws.pageSetup = { paperSize: 9, orientation: 'landscape', fitToPage: true, fitToWidth: 1, fitToHeight: 0, horizontalCentered: true };

    const buf = await wb.xlsx.writeBuffer();
    const blob = new Blob([buf], { type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet' });
    const a = document.createElement('a');
    a.href = URL.createObjectURL(blob);
    a.download = EXP[kind].replace(/ /g, '-') + '_' + new Date().toISOString().slice(0, 10) + '.xlsx';
    document.body.appendChild(a); a.click();
    setTimeout(() => { URL.revokeObjectURL(a.href); a.remove(); }, 1500);
    toast('File Excel diunduh.');
  } catch (e) { showErr('Gagal membuat Excel: ' + (e.stack || e.message || e)); }
}

window.__ok_pages = true;
</script>
<script>
(function () {
  try { if (token && me) start(); else hs('replaceState', { l: 1 }); } catch (e) { logout(); }
})();
</script>
</body>
</html>

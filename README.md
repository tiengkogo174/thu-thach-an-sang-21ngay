<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="utf-8">
<title>Thử thách 21 ngày ăn sáng</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="description" content="Mỗi sáng ăn một chút, đánh dấu một ngày. Theo dõi 21 ngày ăn sáng, ghi món ăn, giữ chuỗi ngày và nhận giấy chứng nhận.">
<meta property="og:title" content="Thử thách 21 ngày ăn sáng">
<meta property="og:description" content="Mỗi sáng ăn một chút, đánh dấu một ngày. Quét mã hoặc mở link để tham gia cùng bạn bè.">
<meta property="og:type" content="website">
<meta name="theme-color" content="#0E2735">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;700;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#EDF3F5;--surface:#fff;--ink:#1B2733;--mute:#5B6B79;--line:#D5E0E6;--sun:#F2A516;--sunink:#4A2F00;--ok:#1F8A5B;--okbg:#DDF3E8;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0F1A22;--surface:#16252F;--ink:#E7EEF3;--mute:#9DB0BE;--line:#28404F;--sun:#F6B93B;--sunink:#2A1B00;--ok:#5BD39A;--okbg:#153A2C;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0F1A22;--surface:#16252F;--ink:#E7EEF3;--mute:#9DB0BE;--line:#28404F;--sun:#F6B93B;--sunink:#2A1B00;--ok:#5BD39A;--okbg:#153A2C;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:"Be Vietnam Pro",system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;line-height:1.5}
main{max-width:560px;margin:0 auto;padding:16px 16px 40px}
h2{font-size:17px;font-weight:700;margin:28px 0 10px}
p{margin:0}
.mute{color:var(--mute);font-size:14px}
.card{background:var(--surface);border:1px solid var(--line);border-radius:16px;padding:16px}

/* Hero */
.hero{border-radius:24px;overflow:hidden;background:#0B2230;color:#fff}
.scene{background:linear-gradient(180deg,#0E2735 0%,#1F4A5C 50%,#8C7A5A 68%,#F0B15B 80%)}
.scene svg{display:block;width:100%;height:auto}
.sunwrap{transition:transform .8s cubic-bezier(.2,.8,.2,1)}
.rays,.stars{transition:opacity .6s}
.heroText{padding:6px 20px 22px}
.hero h1{font-size:27px;font-weight:800;line-height:1.2;margin:0 0 6px}
.hero .sub{color:rgba(255,255,255,.85);font-size:15px;overflow-wrap:anywhere}
.prog{display:flex;align-items:baseline;gap:8px;margin-top:16px;color:rgba(255,255,255,.9)}
.prog b{font-size:42px;font-weight:800;line-height:1;color:#F6B93B}
.track{height:10px;border-radius:6px;background:rgba(255,255,255,.18);margin-top:12px;overflow:hidden}
.track i{display:block;height:100%;background:#F6B93B;width:0;transition:width .4s}
.win{margin-top:14px;padding:10px 12px;border-radius:12px;background:rgba(246,185,59,.16);color:#FFE3A6;font-weight:600;font-size:14px}

/* Form */
.fields{display:grid;gap:12px}
.field label{display:block;font-size:13px;font-weight:600;margin-bottom:4px}
input[type=text],input[type=date],select{width:100%;font:inherit;padding:9px 10px;border-radius:10px;border:1px solid var(--line);background:var(--bg);color:var(--ink)}
.two{display:grid;grid-template-columns:1fr 1fr;gap:12px}
@media (max-width:420px){.two{grid-template-columns:1fr}}
.status{margin-top:12px;font-size:14px;font-weight:600}
.btn{font:inherit;font-size:14px;font-weight:600;border:1px solid var(--line);background:var(--bg);color:var(--ink);border-radius:999px;padding:8px 14px;cursor:pointer}
.btn.main{background:var(--sun);border-color:var(--sun);color:var(--sunink)}
.btn:disabled{opacity:.5;cursor:not-allowed}
.actions{display:flex;flex-wrap:wrap;gap:8px;margin-top:12px}

/* Stats */
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-top:12px}
.stat{background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:10px 6px;text-align:center}
.stat b{display:block;font-size:26px;font-weight:800;line-height:1.1}
.stat span{font-size:12px;color:var(--mute)}

/* Calendar */
.week{margin-bottom:18px}
.week:last-child{margin-bottom:0}
.week h3{font-size:15px;margin:0 0 2px;display:flex;align-items:center;gap:8px}
.wi{display:inline-grid;place-items:center;width:28px;height:28px;border-radius:50%;background:var(--bg);font-size:15px}
.grid{display:grid;grid-template-columns:repeat(7,1fr);gap:6px;margin-top:10px}
.day{aspect-ratio:1;border-radius:12px;border:2px solid var(--line);background:transparent;color:var(--mute);font:inherit;cursor:pointer;min-width:0;padding:0;display:flex;flex-direction:column;align-items:center;justify-content:center;line-height:1.15}
.day .dn{font-size:16px;font-weight:800}
.day .dd{font-size:9.5px;font-weight:500}
.day[aria-pressed="true"]{background:var(--sun);border-color:var(--sun);color:var(--sunink)}
.day:disabled{opacity:.4;cursor:not-allowed}
.day.today{box-shadow:0 0 0 2px var(--surface),0 0 0 4px var(--ink)}
.day.pop{animation:pop .28s ease-out}
@keyframes pop{0%{transform:scale(.8)}60%{transform:scale(1.14)}100%{transform:scale(1)}}
button:focus-visible,select:focus-visible,input:focus-visible,summary:focus-visible{outline:3px solid var(--sun);outline-offset:2px}

/* Notes */
.chips{display:flex;flex-wrap:wrap;gap:6px;margin:10px 0}
.chip{font:inherit;font-size:13px;border:1px solid var(--line);background:var(--bg);color:var(--ink);border-radius:999px;padding:5px 11px;cursor:pointer}
.log{list-style:none;margin:14px 0 0;padding:0;display:grid;gap:8px}
.log li{font-size:14px;border-top:1px solid var(--line);padding-top:8px;overflow-wrap:anywhere}
.log li b{font-weight:700}

/* Badges */
.badges{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
.badge{border:1px dashed var(--line);border-radius:12px;padding:10px 6px;text-align:center;font-size:13px;color:var(--mute);background:var(--surface)}
.badge b{display:block;font-size:26px;filter:grayscale(1);opacity:.55}
.badge.on{border:1px solid var(--ok);background:var(--okbg);color:var(--ok);font-weight:700}
.badge.on b{filter:none;opacity:1}
.row{display:flex;gap:10px;align-items:center;justify-content:space-between;padding:8px 0}
.row select{width:auto}
#sum{margin-top:6px;font-weight:600}

/* Rules */
details.card summary{cursor:pointer;font-weight:700;font-size:16px}
details.card ul{margin:10px 0 0;padding-left:20px;font-size:14px}
details.card li{margin-bottom:6px}

/* Share */
.share{display:flex;gap:18px;align-items:center;flex-wrap:wrap}
.qrbox{flex:none;width:160px;height:160px;background:#fff;border-radius:12px;overflow:hidden;border:1px solid var(--line)}
.qrbox svg{width:100%;height:100%;display:block}
.shareText{flex:1 1 200px;min-width:0}
.shareText .t{font-weight:700;font-size:16px}
.url{display:block;margin-top:6px;font-size:13px;color:var(--mute);word-break:break-all}
#say{min-height:1.4em;margin-top:8px;font-size:13px;color:var(--ok);font-weight:600}
.reset{margin-top:22px;font:inherit;background:none;border:1px solid var(--line);color:var(--mute);border-radius:999px;padding:8px 16px;cursor:pointer}

@media (prefers-reduced-motion:reduce){.sunwrap,.rays,.stars,.track i{transition:none}.day.pop{animation:none}}
@media print{
  body{background:#fff;color:#000}
  .noprint,.actions,#say{display:none!important}
  main{padding:0}
  #share{border:0;display:flex;flex-direction:column;align-items:center;text-align:center;padding-top:40px}
  .qrbox{width:340px;height:340px;border:0}
  .shareText .t{font-size:26px}
  .url{font-size:16px;color:#000}
  .shareText .mute{color:#000;font-size:16px}
}
</style>
</head>
<body>
<main>
<div class="noprint">

<header class="hero">
  <div class="scene" aria-hidden="true">
    <svg viewBox="0 0 320 160" xmlns="http://www.w3.org/2000/svg">
      <g class="stars" id="stars" fill="#fff">
        <circle cx="30" cy="22" r="1.3"/><circle cx="78" cy="44" r="1"/><circle cx="118" cy="16" r="1.2"/>
        <circle cx="214" cy="26" r="1.2"/><circle cx="262" cy="52" r="1"/><circle cx="292" cy="18" r="1.4"/><circle cx="52" cy="70" r=".9"/>
      </g>
      <defs><clipPath id="skyclip"><rect x="0" y="0" width="320" height="121"/></clipPath>
      <radialGradient id="glow"><stop offset="0" stop-color="#F6B93B" stop-opacity=".55"/><stop offset="1" stop-color="#F6B93B" stop-opacity="0"/></radialGradient></defs>
      <g clip-path="url(#skyclip)">
        <g class="sunwrap" id="sunwrap" style="transform:translateY(0px)">
          <circle cx="160" cy="158" r="64" fill="url(#glow)"/>
          <g class="rays" id="rays" stroke="#F6B93B" stroke-width="3" stroke-linecap="round" opacity="0">
            <line x1="160" y1="108" x2="160" y2="98"/><line x1="124" y1="123" x2="117" y2="116"/><line x1="196" y1="123" x2="203" y2="116"/>
            <line x1="109" y1="158" x2="99" y2="158"/><line x1="211" y1="158" x2="221" y2="158"/>
          </g>
          <circle cx="160" cy="158" r="34" fill="#F6B93B"/>
        </g>
      </g>
      <path d="M0 118 Q70 102 150 116 T320 110 V160 H0Z" fill="#14384A"/>
      <path d="M0 132 Q90 118 190 130 T320 126 V160 H0Z" fill="#0B2230"/>
    </svg>
  </div>
  <div class="heroText">
    <h1>Thử thách 21 ngày ăn sáng</h1>
    <p class="sub" id="sub">Mỗi sáng ăn một chút, đánh dấu một ngày. Chỉ một thanh cũng được.</p>
    <div class="prog" aria-live="polite"><b id="count">0</b><span>/ 21 ngày đã ăn sáng</span></div>
    <div class="track"><i id="bar"></i></div>
    <p class="win" id="win" hidden>Hoàn thành! Mặt trời đã lên cao, bạn đã ăn sáng đủ 21 ngày.</p>
  </div>
</header>

<h2>Thông tin của bạn</h2>
<section class="card">
  <div class="fields">
    <div class="two">
      <div class="field"><label for="name">Tên của bạn</label><input type="text" id="name" maxlength="40" autocomplete="name" placeholder="Ví dụ: Minh Anh"></div>
      <div class="field"><label for="cls">Lớp hoặc nhóm</label><input type="text" id="cls" maxlength="40" placeholder="Ví dụ: 10A3"></div>
    </div>
    <div class="field"><label for="start">Ngày bắt đầu thử thách</label><input type="date" id="start"></div>
  </div>
  <div class="actions"><button class="btn" id="today" type="button">Bắt đầu từ hôm nay</button><button class="btn" id="remind" type="button">Thêm nhắc nhở vào lịch</button></div>
  <p class="status" id="status"></p>
  <p class="mute" style="margin-top:6px">Tên và tiến độ chỉ lưu trên thiết bị này, không gửi đi đâu.</p>
</section>

<section class="stats" aria-label="Thống kê">
  <div class="stat"><b id="left">21</b><span>Ngày còn lại</span></div>
  <div class="stat"><b id="cur">0</b><span>Chuỗi hiện tại</span></div>
  <div class="stat"><b id="best">0</b><span>Chuỗi dài nhất</span></div>
</section>

<h2>Bảng điểm danh</h2>
<section class="card" id="weeks"></section>

<h2>Ghi chú món ăn</h2>
<section class="card">
  <div class="two">
    <div class="field"><label for="nday">Chọn ngày</label><select id="nday"></select></div>
    <div class="field"><label for="ntext">Hôm đó bạn ăn gì?</label><input type="text" id="ntext" maxlength="80" placeholder="Ví dụ: Bánh mì, sữa"></div>
  </div>
  <div class="chips" id="chips"></div>
  <ul class="log" id="log"></ul>
</section>

<h2>Huy hiệu</h2>
<section class="badges" id="badges"></section>

<h2>Đo trước và sau</h2>
<section class="card">
  <div class="row"><label for="pre">Trước thử thách: số ngày ăn sáng mỗi tuần</label><select id="pre"></select></div>
  <div class="row"><label for="m1">Mức tỉnh táo ngày đầu (1 đến 5)</label><select id="m1"></select></div>
  <div class="row"><label for="m2">Mức tỉnh táo ngày cuối (1 đến 5)</label><select id="m2"></select></div>
  <p id="sum" class="mute"></p>
</section>

<h2>Giấy chứng nhận</h2>
<section class="card">
  <p class="mute" id="certHint">Ăn sáng đủ 21 ngày để mở giấy chứng nhận.</p>
  <div class="actions"><button class="btn main" id="cert" type="button" disabled>Tải giấy chứng nhận</button></div>
</section>

<h2>Thể lệ</h2>
<details class="card">
  <summary>Xem thể lệ thử thách</summary>
  <ul>
    <li>Một ngày được tính khi bạn ăn ít nhất một món vào buổi sáng, trước khi bắt đầu học hoặc làm việc. Một thanh ngũ cốc hay quả chuối cũng được.</li>
    <li>Thử thách kéo dài 21 ngày. Khi đã chọn ngày bắt đầu, bạn chỉ đánh dấu được những ngày đã tới, và vẫn bổ sung được những ngày đã qua.</li>
    <li>Huy hiệu mở ở ngày thứ 7, 14 và 21. Đủ 21 ngày bạn nhận giấy chứng nhận.</li>
    <li>Quên một ngày không sao, chỉ cần quay lại vào sáng hôm sau.</li>
    <li>Rủ thêm bạn bè bằng cách chia sẻ mã QR ở cuối trang.</li>
  </ul>
</details>

</div>

<h2 class="noprint">Quét để tham gia</h2>
<section class="card share" id="share">
  <div class="qrbox" role="img" aria-label="Mã QR dẫn đến trang thử thách 21 ngày ăn sáng"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 41 41" width="41" height="41" shape-rendering="crispEdges"><rect width="41" height="41" fill="#fff"/><path fill="#0B1620" d="M4 4h7v1h-7zM12 4h2v1h-2zM15 4h1v1h-1zM17 4h4v1h-4zM22 4h1v1h-1zM27 4h1v1h-1zM30 4h7v1h-7zM4 5h1v1h-1zM10 5h1v1h-1zM13 5h1v1h-1zM16 5h3v1h-3zM20 5h1v1h-1zM22 5h4v1h-4zM30 5h1v1h-1zM36 5h1v1h-1zM4 6h1v1h-1zM6 6h3v1h-3zM10 6h1v1h-1zM13 6h1v1h-1zM15 6h2v1h-2zM18 6h8v1h-8zM28 6h1v1h-1zM30 6h1v1h-1zM32 6h3v1h-3zM36 6h1v1h-1zM4 7h1v1h-1zM6 7h3v1h-3zM10 7h1v1h-1zM12 7h2v1h-2zM15 7h2v1h-2zM20 7h2v1h-2zM23 7h1v1h-1zM27 7h2v1h-2zM30 7h1v1h-1zM32 7h3v1h-3zM36 7h1v1h-1zM4 8h1v1h-1zM6 8h3v1h-3zM10 8h1v1h-1zM12 8h2v1h-2zM16 8h1v1h-1zM20 8h1v1h-1zM23 8h1v1h-1zM25 8h1v1h-1zM27 8h1v1h-1zM30 8h1v1h-1zM32 8h3v1h-3zM36 8h1v1h-1zM4 9h1v1h-1zM10 9h1v1h-1zM12 9h2v1h-2zM19 9h1v1h-1zM21 9h1v1h-1zM24 9h2v1h-2zM30 9h1v1h-1zM36 9h1v1h-1zM4 10h7v1h-7zM12 10h1v1h-1zM14 10h1v1h-1zM16 10h1v1h-1zM18 10h1v1h-1zM20 10h1v1h-1zM22 10h1v1h-1zM24 10h1v1h-1zM26 10h1v1h-1zM28 10h1v1h-1zM30 10h7v1h-7zM12 11h1v1h-1zM14 11h1v1h-1zM18 11h1v1h-1zM21 11h5v1h-5zM27 11h2v1h-2zM4 12h1v1h-1zM8 12h1v1h-1zM10 12h3v1h-3zM14 12h2v1h-2zM18 12h2v1h-2zM21 12h1v1h-1zM24 12h10v1h-10zM36 12h1v1h-1zM9 13h1v1h-1zM13 13h1v1h-1zM15 13h1v1h-1zM18 13h5v1h-5zM24 13h1v1h-1zM27 13h1v1h-1zM29 13h1v1h-1zM33 13h2v1h-2zM4 14h1v1h-1zM7 14h1v1h-1zM9 14h3v1h-3zM13 14h1v1h-1zM16 14h5v1h-5zM22 14h1v1h-1zM25 14h3v1h-3zM33 14h1v1h-1zM35 14h1v1h-1zM4 15h1v1h-1zM7 15h2v1h-2zM15 15h3v1h-3zM24 15h2v1h-2zM28 15h3v1h-3zM5 16h1v1h-1zM7 16h1v1h-1zM10 16h2v1h-2zM13 16h1v1h-1zM15 16h3v1h-3zM19 16h2v1h-2zM23 16h1v1h-1zM25 16h4v1h-4zM30 16h1v1h-1zM32 16h2v1h-2zM35 16h1v1h-1zM4 17h1v1h-1zM6 17h1v1h-1zM8 17h2v1h-2zM11 17h1v1h-1zM15 17h1v1h-1zM18 17h1v1h-1zM21 17h5v1h-5zM27 17h3v1h-3zM31 17h1v1h-1zM33 17h2v1h-2zM4 18h3v1h-3zM10 18h1v1h-1zM12 18h1v1h-1zM14 18h4v1h-4zM19 18h1v1h-1zM21 18h1v1h-1zM24 18h1v1h-1zM27 18h1v1h-1zM29 18h2v1h-2zM32 18h1v1h-1zM35 18h1v1h-1zM5 19h3v1h-3zM9 19h1v1h-1zM12 19h1v1h-1zM14 19h1v1h-1zM17 19h6v1h-6zM25 19h1v1h-1zM28 19h6v1h-6zM6 20h3v1h-3zM10 20h2v1h-2zM13 20h2v1h-2zM17 20h2v1h-2zM21 20h1v1h-1zM23 20h1v1h-1zM25 20h4v1h-4zM30 20h1v1h-1zM32 20h1v1h-1zM35 20h1v1h-1zM5 21h1v1h-1zM7 21h1v1h-1zM9 21h1v1h-1zM15 21h2v1h-2zM18 21h2v1h-2zM24 21h2v1h-2zM27 21h1v1h-1zM33 21h3v1h-3zM7 22h1v1h-1zM10 22h1v1h-1zM12 22h1v1h-1zM14 22h1v1h-1zM16 22h1v1h-1zM18 22h4v1h-4zM24 22h1v1h-1zM27 22h2v1h-2zM30 22h2v1h-2zM33 22h1v1h-1zM35 22h1v1h-1zM5 23h2v1h-2zM8 23h2v1h-2zM12 23h5v1h-5zM20 23h9v1h-9zM31 23h1v1h-1zM4 24h1v1h-1zM6 24h1v1h-1zM8 24h1v1h-1zM10 24h1v1h-1zM13 24h2v1h-2zM17 24h2v1h-2zM22 24h5v1h-5zM28 24h3v1h-3zM32 24h2v1h-2zM36 24h1v1h-1zM5 25h2v1h-2zM8 25h2v1h-2zM11 25h2v1h-2zM14 25h5v1h-5zM20 25h1v1h-1zM23 25h1v1h-1zM27 25h1v1h-1zM29 25h1v1h-1zM31 25h1v1h-1zM33 25h1v1h-1zM35 25h1v1h-1zM7 26h1v1h-1zM10 26h2v1h-2zM13 26h1v1h-1zM15 26h3v1h-3zM20 26h4v1h-4zM27 26h3v1h-3zM31 26h2v1h-2zM35 26h1v1h-1zM6 27h2v1h-2zM11 27h3v1h-3zM16 27h3v1h-3zM21 27h1v1h-1zM23 27h3v1h-3zM27 27h1v1h-1zM31 27h1v1h-1zM35 27h1v1h-1zM8 28h1v1h-1zM10 28h2v1h-2zM14 28h2v1h-2zM17 28h3v1h-3zM21 28h1v1h-1zM25 28h2v1h-2zM28 28h6v1h-6zM35 28h2v1h-2zM12 29h1v1h-1zM16 29h2v1h-2zM19 29h4v1h-4zM24 29h1v1h-1zM28 29h1v1h-1zM32 29h1v1h-1zM34 29h1v1h-1zM4 30h7v1h-7zM12 30h2v1h-2zM15 30h5v1h-5zM22 30h1v1h-1zM24 30h1v1h-1zM28 30h1v1h-1zM30 30h1v1h-1zM32 30h2v1h-2zM35 30h1v1h-1zM4 31h1v1h-1zM10 31h1v1h-1zM13 31h3v1h-3zM17 31h1v1h-1zM19 31h1v1h-1zM25 31h1v1h-1zM28 31h1v1h-1zM32 31h1v1h-1zM35 31h2v1h-2zM4 32h1v1h-1zM6 32h3v1h-3zM10 32h1v1h-1zM12 32h2v1h-2zM20 32h1v1h-1zM23 32h3v1h-3zM28 32h6v1h-6zM4 33h1v1h-1zM6 33h3v1h-3zM10 33h1v1h-1zM13 33h1v1h-1zM18 33h1v1h-1zM21 33h5v1h-5zM27 33h2v1h-2zM30 33h5v1h-5zM4 34h1v1h-1zM6 34h3v1h-3zM10 34h1v1h-1zM13 34h1v1h-1zM15 34h2v1h-2zM19 34h1v1h-1zM21 34h1v1h-1zM24 34h1v1h-1zM27 34h2v1h-2zM30 34h4v1h-4zM4 35h1v1h-1zM10 35h1v1h-1zM13 35h1v1h-1zM15 35h1v1h-1zM17 35h1v1h-1zM19 35h3v1h-3zM23 35h3v1h-3zM27 35h4v1h-4zM4 36h7v1h-7zM12 36h7v1h-7zM20 36h2v1h-2zM25 36h1v1h-1zM27 36h2v1h-2zM30 36h1v1h-1zM36 36h1v1h-1z"/></svg></div>
  <div class="shareText">
    <p class="t">Thử thách 21 ngày ăn sáng</p>
    <p class="mute">Quét mã bằng camera điện thoại để mở trang và bắt đầu đánh dấu.</p>
    <a class="url" id="url" href="https://tiengkogo174.github.io/thu-thach-an-sang/">tiengkogo174.github.io/thu-thach-an-sang</a>
    <div class="actions">
      <button class="btn main" id="copy" type="button">Sao chép link</button>
      <button class="btn" id="shareRes" type="button">Chia sẻ kết quả</button>
      <button class="btn" id="dl" type="button">Tải mã QR</button>
      <button class="btn" id="print" type="button">In mã QR</button>
    </div>
    <p id="say" role="status"></p>
  </div>
</section>

<button class="reset noprint" id="reset" type="button">Bắt đầu lại</button>
</main>
<script>
const SITE="https://tiengkogo174.github.io/thu-thach-an-sang/";
const WEEKS=[["Tuần 1: Bắt đầu nhỏ","Chỉ cần một món nhỏ như chuối hoặc sữa chua.","🍌"],["Tuần 2: Giữ nhịp","Chuẩn bị sẵn từ tối hôm trước, đặt cạnh balo.","🎒"],["Tuần 3: Thành thói quen","Rủ một người bạn cùng ăn và nhắc nhau.","🤝"]];
const BADGES=[[7,"🌱","Khởi động"],[14,"🔥","Giữ nhịp"],[21,"🌅","Hoàn thành"]];
const FOODS=["Sữa","Bánh mì","Trứng","Trái cây","Xôi","Cháo","Phở hoặc bún","Ngũ cốc"];
const DAY=864e5;
const $=id=>document.getElementById(id);
const esc=s=>s.replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const def=()=>({name:"",cls:"",start:"",d:Array(21).fill(0),note:Array(21).fill(""),pre:"",m1:"",m2:""});
let S=def();
try{const r=JSON.parse(localStorage.getItem("tt21")||"null");if(r&&Array.isArray(r.d)&&r.d.length===21)S=Object.assign(def(),r)}catch(e){}
if(!Array.isArray(S.note)||S.note.length!==21)S.note=Array(21).fill("");
function save(){try{localStorage.setItem("tt21",JSON.stringify(S))}catch(e){}}

/* Ngày tháng */
const P=s=>{const a=s.split("-").map(Number);return new Date(a[0],a[1]-1,a[2])};
const addD=(dt,k)=>new Date(dt.getFullYear(),dt.getMonth(),dt.getDate()+k);
const dm=dt=>String(dt.getDate()).padStart(2,"0")+"/"+String(dt.getMonth()+1).padStart(2,"0");
const dmy=dt=>dm(dt)+"/"+dt.getFullYear();
const iso=dt=>dt.getFullYear()+"-"+String(dt.getMonth()+1).padStart(2,"0")+"-"+String(dt.getDate()).padStart(2,"0");
function todayIdx(){if(!S.start)return null;const t=new Date();return Math.round((new Date(t.getFullYear(),t.getMonth(),t.getDate())-P(S.start))/DAY)}
function streaks(){
  let best=0,run=0;for(let i=0;i<21;i++){if(S.d[i]){run++;best=Math.max(best,run)}else run=0}
  const ti=todayIdx();let end;
  if(ti===null){end=S.d.lastIndexOf(1)}else{end=Math.min(ti,20);if(end>=0&&!S.d[end])end--}
  let cur=0;for(let i=end;i>=0&&S.d[i];i--)cur++;
  return{cur,best};
}

function opts(id,from,to,val,ph){$(id).innerHTML='<option value="">'+ph+'</option>'+Array.from({length:to-from+1},(_,i)=>'<option'+(String(from+i)===String(val)?' selected':'')+'>'+(from+i)+'</option>').join("")}

let lastK=-1,noteDay=0;
function initNoteDay(){const ti=todayIdx();if(ti!==null){noteDay=Math.max(0,Math.min(20,ti))}else{const f=S.d.indexOf(0);noteDay=f<0?20:f}}
function loadNote(){$("ntext").value=S.note[noteDay]||""}

function render(){
  const n=S.d.reduce((a,b)=>a+b,0),p=n/21,ti=todayIdx(),st=streaks();
  $("count").textContent=n;
  $("bar").style.width=(p*100)+"%";
  $("sunwrap").style.transform="translateY("+(-88*p)+"px)";
  $("rays").setAttribute("opacity",n>=21?1:(p*0.6).toFixed(2));
  $("stars").style.opacity=(1-p).toFixed(2);
  $("win").hidden=n<21;
  $("sub").textContent=(S.name.trim()?"Chào "+S.name.trim()+"! ":"")+"Mỗi sáng ăn một chút, đánh dấu một ngày.";
  $("left").textContent=21-n;$("cur").textContent=st.cur;$("best").textContent=st.best;

  let msg;
  if(!S.start)msg="Chọn ngày bắt đầu để thấy lịch theo ngày thật.";
  else if(ti<0)msg="Thử thách bắt đầu ngày "+dmy(P(S.start))+", còn "+(-ti)+" ngày nữa.";
  else if(ti<=20)msg="Hôm nay là ngày "+(ti+1)+" trên 21 (ngày "+dmy(addD(P(S.start),ti))+").";
  else msg="Thử thách đã kết thúc ngày "+dmy(addD(P(S.start),20))+". Bạn vẫn bổ sung được những ngày còn thiếu.";
  $("status").textContent=msg;

  $("weeks").innerHTML=WEEKS.map((w,i)=>`<div class="week"><h3><span class="wi" aria-hidden="true">${w[2]}</span>${w[0]}</h3><p class="mute">${w[1]}</p><div class="grid">${Array.from({length:7},(_,j)=>{
    const k=i*7+j,dt=S.start?addD(P(S.start),k):null,dis=ti!==null&&k>ti&&!S.d[k];
    return `<button class="day${k===lastK?" pop":""}${ti===k?" today":""}" data-k="${k}" aria-pressed="${S.d[k]?"true":"false"}"${dis?" disabled":""}${ti===k?' aria-current="date"':""} aria-label="Ngày ${k+1}${dt?", "+dmy(dt):""}"><span class="dn">${k+1}</span>${dt?`<span class="dd">${dm(dt)}</span>`:""}</button>`}).join("")}</div></div>`).join("");

  $("badges").innerHTML=BADGES.map(b=>`<div class="badge ${n>=b[0]?"on":""}"><b aria-hidden="true">${b[1]}</b>${b[2]}<br>${b[0]} ngày</div>`).join("");

  $("nday").innerHTML=Array.from({length:21},(_,k)=>`<option value="${k}"${k===noteDay?" selected":""}>Ngày ${k+1}${S.start?" ("+dm(addD(P(S.start),k))+")":""}</option>`).join("");
  renderLog();

  const s=$("sum");
  s.textContent=(S.pre!==""&&n>0)?"Từ "+S.pre+" ngày mỗi tuần lên "+n+" ngày trong 21 ngày thử thách."+((S.m1&&S.m2)?" Mức tỉnh táo: "+S.m1+" → "+S.m2+".":""):"Điền số liệu để xem bạn đã thay đổi thế nào.";

  $("cert").disabled=n<21;
  $("certHint").textContent=n>=21?(S.name.trim()?"Chúc mừng "+S.name.trim()+"! Giấy chứng nhận đã sẵn sàng.":"Bạn đã hoàn thành. Nhập tên ở phần thông tin để in lên giấy chứng nhận."):"Ăn sáng đủ 21 ngày để mở giấy chứng nhận (còn "+(21-n)+" ngày).";
}
function renderLog(){
  const items=S.note.map((t,k)=>[k,t]).filter(x=>x[1].trim());
  $("log").innerHTML=items.length?items.map(([k,t])=>`<li><b>Ngày ${k+1}${S.start?" ("+dm(addD(P(S.start),k))+")":""}:</b> ${esc(t)}</li>`).join(""):'<li class="mute" style="border:0;padding:0">Chưa có ghi chú. Chọn một ngày và ghi món bạn đã ăn.</li>';
}

/* Sự kiện */
document.addEventListener("click",e=>{const b=e.target.closest(".day");if(!b)return;const k=+b.dataset.k;S.d[k]=S.d[k]?0:1;lastK=k;noteDay=k;save();loadNote();render();const nb=document.querySelector('.day[data-k="'+k+'"]');if(nb)nb.focus()});
$("name").addEventListener("input",e=>{S.name=e.target.value;save();render()});
$("cls").addEventListener("input",e=>{S.cls=e.target.value;save()});
$("start").addEventListener("change",e=>{S.start=e.target.value;save();render()});
$("today").onclick=()=>{S.start=iso(new Date());$("start").value=S.start;initNoteDay();loadNote();save();render()};
$("nday").addEventListener("change",e=>{noteDay=+e.target.value;loadNote()});
$("ntext").addEventListener("input",e=>{S.note[noteDay]=e.target.value;save();renderLog()});
$("chips").innerHTML=FOODS.map(f=>`<button type="button" class="chip">${f}</button>`).join("");
$("chips").addEventListener("click",e=>{const c=e.target.closest(".chip");if(!c)return;const cur=$("ntext").value.trim(),f=c.textContent;if(cur.split(/,\s*/).includes(f))return;S.note[noteDay]=(cur?cur+", ":"")+f;$("ntext").value=S.note[noteDay];save();renderLog()});
opts("pre",0,7,S.pre,"Chọn");opts("m1",1,5,S.m1,"Chọn");opts("m2",1,5,S.m2,"Chọn");
["pre","m1","m2"].forEach(id=>$(id).addEventListener("change",e=>{S[id]=e.target.value;save();render()}));

let armed=false;const rb=$("reset");
rb.onclick=()=>{if(!armed){armed=true;rb.textContent="Bấm lần nữa để xóa hết";setTimeout(()=>{armed=false;rb.textContent="Bắt đầu lại"},4000);return}
  S=def();save();armed=false;lastK=-1;rb.textContent="Bắt đầu lại";
  $("name").value="";$("cls").value="";$("start").value="";opts("pre",0,7,"","Chọn");opts("m1",1,5,"","Chọn");opts("m2",1,5,"","Chọn");initNoteDay();loadNote();render()};

/* Thông báo */
const say=t=>{const el=$("say");el.textContent=t;setTimeout(()=>{el.textContent=""},3500)};
function download(blob,name){const a=document.createElement("a");a.href=URL.createObjectURL(blob);a.download=name;a.click();setTimeout(()=>URL.revokeObjectURL(a.href),1500)}

/* Chia sẻ */
$("copy").onclick=async()=>{
  try{await navigator.clipboard.writeText(SITE);say("Đã sao chép link.")}
  catch(e){const r=document.createRange();r.selectNodeContents($("url"));const sel=getSelection();sel.removeAllRanges();sel.addRange(r);say("Link đã được chọn, hãy bấm sao chép.")}
};
$("shareRes").onclick=async()=>{
  const n=S.d.reduce((a,b)=>a+b,0);
  const text="Mình đã ăn sáng "+n+"/21 ngày trong Thử thách 21 ngày ăn sáng! Tham gia cùng mình:";
  try{
    if(navigator.share){await navigator.share({title:"Thử thách 21 ngày ăn sáng",text:text,url:SITE})}
    else{await navigator.clipboard.writeText(text+" "+SITE);say("Đã sao chép lời chia sẻ.")}
  }catch(e){}
};
$("dl").onclick=()=>{
  try{
    const img=new Image();
    img.onload=()=>{
      const c=document.createElement("canvas");c.width=c.height=1000;
      const x=c.getContext("2d");x.imageSmoothingEnabled=false;x.fillStyle="#fff";x.fillRect(0,0,1000,1000);x.drawImage(img,0,0,1000,1000);
      c.toBlob(b=>{download(b,"qr-thu-thach-an-sang.png");say("Đã tải mã QR.")});
    };
    img.onerror=()=>say("Chưa tải được. Hãy chụp màn hình mã QR.");
    img.src="data:image/svg+xml;charset=utf-8,"+encodeURIComponent(new XMLSerializer().serializeToString(document.querySelector(".qrbox svg")));
  }catch(e){say("Chưa tải được. Hãy chụp màn hình mã QR.")}
};
$("print").onclick=()=>window.print();

/* Nhắc nhở: sự kiện lặp mỗi ngày 7:00 trong 21 ngày */
$("remind").onclick=()=>{
  const base=S.start?P(S.start):addD(new Date(),1);
  const d8=iso(base).replace(/-/g,"");
  const now=new Date().toISOString().replace(/[-:]/g,"").replace(/\.\d+Z$/,"Z");
  const L=["BEGIN:VCALENDAR","VERSION:2.0","PRODID:-//Thu thach an sang//VI","BEGIN:VEVENT",
    "UID:tt21-"+d8+"@thu-thach-an-sang","DTSTAMP:"+now,"DTSTART:"+d8+"T070000","DTEND:"+d8+"T071500",
    "RRULE:FREQ=DAILY;COUNT=21","SUMMARY:An sang nhe! Thu thach 21 ngay","DESCRIPTION:Danh dau ngay hom nay tai "+SITE,
    "BEGIN:VALARM","ACTION:DISPLAY","DESCRIPTION:An sang","TRIGGER:PT0M","END:VALARM","END:VEVENT","END:VCALENDAR"];
  download(new Blob([L.join("\r\n")],{type:"text/calendar"}),"nhac-an-sang.ics");
  say("Đã tải file lịch. Mở file để thêm nhắc 7:00 mỗi sáng.");
};

/* Giấy chứng nhận */
$("cert").onclick=async()=>{
  const n=S.d.reduce((a,b)=>a+b,0),name=S.name.trim();
  if(n<21){say("Hoàn thành đủ 21 ngày để nhận giấy chứng nhận.");return}
  if(!name){say("Hãy nhập tên của bạn ở phần thông tin.");$("name").focus();return}
  try{await document.fonts.load('800 40px "Be Vietnam Pro"');await document.fonts.load('400 24px "Be Vietnam Pro"')}catch(e){}
  const W=1400,H=990,c=document.createElement("canvas");c.width=W;c.height=H;const x=c.getContext("2d");
  const f=(w,s)=>w+" "+s+'px "Be Vietnam Pro",system-ui,sans-serif';
  x.fillStyle="#fff";x.fillRect(0,0,W,H);
  const g=x.createLinearGradient(0,0,0,330);g.addColorStop(0,"#0E2735");g.addColorStop(.6,"#25505F");g.addColorStop(1,"#F0B15B");
  x.fillStyle=g;x.fillRect(0,0,W,330);
  x.fillStyle="#F6B93B";x.beginPath();x.arc(W/2,330,100,Math.PI,0);x.fill();
  x.strokeStyle="#F6B93B";x.lineWidth=8;x.lineCap="round";
  [-60,-30,0,30,60].forEach(a=>{const r=a*Math.PI/180;x.beginPath();x.moveTo(W/2+130*Math.sin(r),330-130*Math.cos(r));x.lineTo(W/2+168*Math.sin(r),330-168*Math.cos(r));x.stroke()});
  x.fillStyle="#0B2230";x.fillRect(0,330,W,16);
  x.textAlign="center";
  x.fillStyle="#0E2735";x.font=f(800,60);x.fillText("Giấy chứng nhận hoàn thành",W/2,470);
  x.fillStyle="#5B6B79";x.font=f(400,30);x.fillText("Trân trọng ghi nhận",W/2,535);
  let s=84;x.font=f(800,s);while(x.measureText(name).width>1100&&s>36){s-=4;x.font=f(800,s)}
  x.fillStyle="#B86E00";x.fillText(name,W/2,645);
  x.fillStyle="#F2A516";x.fillRect(W/2-300,672,600,4);
  let y=735;
  if(S.cls.trim()){x.fillStyle="#5B6B79";x.font=f(500,30);x.fillText(S.cls.trim(),W/2,y);y+=60}
  x.fillStyle="#1B2733";x.font=f(500,36);x.fillText("đã hoàn thành Thử thách 21 ngày ăn sáng",W/2,y+10);
  x.fillStyle="#5B6B79";x.font=f(400,30);
  x.fillText(S.start?"Từ "+dmy(P(S.start))+" đến "+dmy(addD(P(S.start),20)):"Ngày cấp: "+dmy(new Date()),W/2,y+70);
  x.font=f(400,24);x.fillText(SITE.replace("https://",""),W/2,H-50);
  c.toBlob(b=>{download(b,"giay-chung-nhan.png");say("Đã tải giấy chứng nhận.")});
};

/* Khởi tạo */
$("name").value=S.name;$("cls").value=S.cls;$("start").value=S.start;
initNoteDay();loadNote();render();
</script>
</body>
</html>

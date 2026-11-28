<!DOCTYPE html>
<html lang="ko"><head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#1d3f8f">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="모자여행">
<title>엄마 환갑 모자여행</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;700;900&amp;display=swap" rel="stylesheet">
<style>
/* VOICE: 따뜻하고 차분한 여행 수첩, 엄마와 함께 보는 앱
   IDEA: 아줄레주 타일 + 탑승권 느낌의 여행 앱, 하단 탭 4개
   PICTURE: 오늘 화면의 큰 날짜 카드 / 이베리아 루트 지도
   COLOUR and TYPE: 코발트 블루 주색, 흰 바탕, 사프란 노랑 포인트 / Noto Sans KR
   LAYOUT: 상단 앱바 + 한 화면씩 바뀌는 4개 뷰 + 하단 탭바 */
:root{color-scheme:light dark;--bg:#ffffff;--ink:#152036;--mute:#5a6680;--blue:#1d3f8f;--blueBg:#1d3f8f;--tint:#eef2fa;--line:#d6deee;--sun:#f2a900;--card:#ffffff}
@media(prefers-color-scheme:dark){:root{--bg:#0d1730;--ink:#e9eef9;--mute:#a6b2cc;--blue:#8eaef5;--blueBg:#16285a;--tint:#16264d;--line:#2a3b66;--sun:#f2a900;--card:#122150}}
:root[data-theme=light]{color-scheme:light;--bg:#ffffff;--ink:#152036;--mute:#5a6680;--blue:#1d3f8f;--blueBg:#1d3f8f;--tint:#eef2fa;--line:#d6deee;--sun:#f2a900;--card:#ffffff}:root[data-theme=dark]{color-scheme:dark;--bg:#0d1730;--ink:#e9eef9;--mute:#a6b2cc;--blue:#8eaef5;--blueBg:#16285a;--tint:#16264d;--line:#2a3b66;--sun:#f2a900;--card:#122150}
*{box-sizing:border-box;min-width:0;-webkit-tap-highlight-color:transparent}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.6 "Noto Sans KR",system-ui,sans-serif;overflow-x:clip;word-break:keep-all;}
.js body{padding-bottom:calc(84px + env(safe-area-inset-bottom))}
.appbar{position:sticky;top:0;z-index:10;background:var(--blueBg);color:#fff;padding:12px 16px;display:flex;justify-content:space-between;align-items:center;gap:12px}
.appbar b{font-size:17px}.appbar span{font-size:14px;opacity:.85;white-space:nowrap}
.view{display:block;max-width:760px;margin:0 auto;padding:18px max(16px,env(safe-area-inset-left)) 28px}
.js .view{display:none}.js .view.on{display:block}
.err{background:#fff3c4;color:#3a2a00;padding:10px 16px;font-size:14px}
h1{font-size:clamp(28px,7vw,40px);line-height:1.12;margin:0 0 6px;font-weight:900;text-wrap:balance}
h2{font-size:22px;line-height:1.25;margin:26px 0 12px;font-weight:900;color:var(--blue)}
h3{font-size:17px;margin:0 0 6px}
p{margin:0 0 10px}
.mute{color:var(--mute);font-size:14px}
.tabs{display:none}
.js .tabs{position:fixed;left:0;right:0;bottom:0;z-index:10;display:grid;grid-template-columns:repeat(4,1fr);background:var(--bg);border-top:1px solid var(--line);padding:6px max(6px,env(safe-area-inset-left)) calc(6px + env(safe-area-inset-bottom))}
.tabs button{background:none;display:flex;flex-direction:column;align-items:center;gap:2px;padding:6px 0;min-height:56px;color:var(--mute);text-decoration:none;font-size:13px;font-weight:700;border-radius:12px}
.tabs button svg{width:24px;height:24px;stroke:currentColor;fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}
.tabs button.on{color:var(--blue);background:var(--tint)}
a:focus-visible,button:focus-visible,input:focus-visible,summary:focus-visible{outline:3px solid var(--sun);outline-offset:2px}
.hero{background:var(--blueBg);color:#fff;border-radius:20px;padding:20px;position:relative;overflow:hidden}
.hero::after{content:"";position:absolute;left:0;right:0;bottom:0;height:10px;background:repeating-linear-gradient(90deg,var(--sun) 0 12px,transparent 12px 24px)}
.hero .big{font-size:clamp(44px,13vw,64px);font-weight:900;line-height:1}
.hero .lbl{opacity:.9;font-size:15px}
.map{width:100%;height:auto;display:block;margin-top:8px}
.pick{display:flex;gap:8px;overflow-x:auto;padding:4px 0 8px;scroll-snap-type:x mandatory}
.pick button{flex:none;scroll-snap-align:start}
button{font:700 15px "Noto Sans KR";color:var(--blue);background:var(--tint);border:0;border-radius:999px;padding:10px 16px;min-height:44px;cursor:pointer;white-space:nowrap}
button.on{background:var(--blue);color:var(--bg)}
.card{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:16px 18px;margin-bottom:14px}
.today{border:2px solid var(--blue)}
.today .head{display:flex;justify-content:space-between;align-items:baseline;gap:10px;margin-bottom:4px}
.today .dno{font-size:15px;font-weight:900;color:var(--blue)}
.today h1{font-size:clamp(24px,6vw,32px)}
.wxbox{display:flex;gap:16px;align-items:center;background:var(--tint);border-radius:14px;padding:10px 14px;margin:10px 0}
.wxbox b{font-size:22px;white-space:nowrap}
.city{font-weight:700;color:var(--blue);margin-top:10px}
ul{margin:0 0 8px;padding-left:20px}li{margin-bottom:3px}
.chip{display:inline-block;font-size:13px;padding:3px 10px;border-radius:999px;border:1px solid var(--line);margin:2px 4px 2px 0}
.chip.opt{border-color:var(--sun)}
.hotel{font-size:14px;color:var(--mute);margin-top:6px}
.al .tag{display:inline-block;font-size:13px;font-weight:700;padding:2px 10px;border-radius:999px;background:var(--sun);color:#231a00;margin-bottom:6px}
.al.info .tag{background:var(--blue);color:var(--bg)}
.al p{font-size:15px;margin:0}
.pass{border:2px solid var(--blue);border-radius:16px;overflow:hidden;margin-bottom:12px}
.pass .top{background:var(--blue);color:var(--bg);padding:8px 16px;display:flex;justify-content:space-between;font-weight:700;font-size:14px}
.pass .route{display:grid;grid-template-columns:1fr auto 1fr;gap:8px;align-items:center;padding:14px 16px}
.pass .code{font-size:32px;font-weight:900;line-height:1;color:var(--blue)}
.pass .t{font-size:19px;font-weight:700;white-space:nowrap}
.pass .r{text-align:right}.pass .mid{text-align:center;font-size:13px;color:var(--mute);white-space:nowrap}
.pass .foot{border-top:2px dashed var(--line);padding:8px 16px;font-size:14px;color:var(--mute)}
.day{border-top:1px solid var(--line)}
.day summary{list-style:none;cursor:pointer;display:grid;grid-template-columns:64px minmax(0,1fr) auto;gap:10px;align-items:center;padding:12px 2px;min-height:56px}
.day summary::-webkit-details-marker{display:none}
.dn{font-weight:900;color:var(--blue);font-size:15px;line-height:1.2}.dn small{display:block;color:var(--mute);font-weight:500;font-size:13px}
.dt{font-weight:700}
.chev{color:var(--blue);transition:transform .2s;font-size:20px}details[open] .chev{transform:rotate(90deg)}
.dbody{padding:0 2px 16px}
.opt-row{display:flex;gap:12px;align-items:center;padding:10px 2px;border-bottom:1px solid var(--line);min-height:52px}
.opt-row input,.ck input{width:22px;height:22px;accent-color:#1d3f8f;flex:none}
.opt-row label{flex:1;cursor:pointer}.opt-row .p{font-weight:700;white-space:nowrap}
.total{background:var(--blueBg);color:#fff;border-radius:18px;padding:18px;margin-top:14px}
.total .big{font-size:clamp(30px,8vw,40px);font-weight:900;line-height:1.1;white-space:nowrap}
.total label{display:flex;justify-content:space-between;gap:10px;align-items:center;margin-top:10px;font-size:14px}
.total input{width:110px;font:16px "Noto Sans KR";padding:8px 10px;border-radius:8px;border:0;text-align:right;min-height:44px}
.ck{display:flex;gap:10px;align-items:flex-start;padding:8px 0;min-height:44px;cursor:pointer}
.ck input{margin-top:2px}.ck input:checked+span{color:var(--mute);text-decoration:line-through}
.bar{height:10px;background:var(--tint);border-radius:99px;overflow:hidden;margin:6px 0 4px}
.bar i{display:block;height:100%;background:var(--sun);width:0;transition:width .3s}
table{border-collapse:collapse;width:100%;font-size:14px}
th,td{padding:9px 6px;border-bottom:1px solid var(--line);text-align:left;vertical-align:top}
th{color:var(--mute);font-weight:500}td.n{text-align:right;white-space:nowrap}
.seg{display:flex;gap:8px;margin:4px 0 12px}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
<script>
document.documentElement.classList.add('js');
window.onerror=function(m,u,l){try{document.documentElement.classList.remove('js');var d=document.createElement('div');d.className='err';d.textContent='오류: '+m+' (줄 '+l+')';document.body.insertBefore(d,document.body.firstChild)}catch(e){}};
</script>
</head>
<body>
<header class="appbar"><b>엄마 환갑 모자여행</b><span id="clock">출발 D-25</span></header>

<main>
<!-- 오늘 -->
<section class="view on" id="v-today">
  <div id="todayTop"><div class="hero"><div class="lbl">출발까지</div><div class="big">D-25</div><div class="lbl" style="margin-top:6px">12월 23일 (수) 09:45 인천공항 T2 집합</div></div>
   <div class="card" style="margin-top:14px"><h3>준비물</h3><div class="mute">26개 중 0개 완료</div><div class="bar"><i style="width:0%"></i></div><p style="margin:10px 0 0"><button type="button" data-go="prep">준비물 체크하러 가기 ›</button></p></div>
   <h2>출발 전 확인할 것</h2><div class="card al "><span class="tag">확인 필요</span><h3>안내문 속 비행 시각이 서로 달라요</h3><p>교통정보는 13:00 출발·19:35 도착, 일정표는 12:45 출발·20:15 도착이에요. 예약 확인 메일이나 여행사에 최종 시각을 확인하세요. 집합은 09:45.</p></div><div class="card al "><span class="tag">확인 필요</span><h3>12월 31일 프라도 미술관은 14시에 닫아요</h3><p>12/24·31은 10:00–14:00 단축, 12/25·1/1은 휴관. 일정상 오전 관람이라 괜찮지만 순서가 바뀌면 관람을 못 할 수 있어요.</p></div><div class="card al "><span class="tag">확인 필요</span><h3>ETIAS는 아직 시행 전, EES는 시행 중</h3><p>11월 기준 ETIAS는 운영 전이고 시작일도 미발표예요. 출발 전 공식 사이트(europa.eu/etias)만 확인하고 대행 사이트는 피하세요. 리스본 첫 입국 때 지문·얼굴 등록(EES)이 있어 심사가 길어질 수 있어요. 여권은 귀국일 기준 3개월 이상 남아 있어야 해요.</p></div></div>
  <h2>다른 날 미리보기</h2>
  <div class="pick" id="pick"><button type="button" data-i="0" class="">1일차 12.23</button><button type="button" data-i="1" class="">2일차 12.24</button><button type="button" data-i="2" class="">3일차 12.25</button><button type="button" data-i="3" class="">4일차 12.26</button><button type="button" data-i="4" class="">5일차 12.27</button><button type="button" data-i="5" class="">6일차 12.28</button><button type="button" data-i="6" class="">7일차 12.29</button><button type="button" data-i="7" class="">8일차 12.30</button><button type="button" data-i="8" class="">9일차 12.31</button><button type="button" data-i="9" class="">10일차 1.1</button></div>
  <div id="preview"><p class="mute">날짜를 누르면 그날 화면을 미리 볼 수 있어요.</p></div>
</section>

<!-- 일정 -->
<section class="view" id="v-plan">
  <h1>일정</h1>
  <p class="mute">2026.12.23 (수) – 2027.1.1 (금) · 8박 10일</p>
  <svg class="map" id="map" viewBox="0 0 1060 840" role="img" aria-label="리스본에서 마드리드까지 여행 루트 지도" style="background:var(--blueBg);border-radius:18px;padding:8px"><polygon points="53.9,120 154,45 323.4,60 477.4,75 631.4,80 646.8,90 823.9,140 1016.4,180 1016.4,230 939.4,280 839.3,320 785.4,400 746.9,470 785.4,540 731.5,590 708.4,660 646.8,720 600.6,750 431.2,750 361.9,810 308,800 277.2,740 200.2,700 154,720 84.7,720 92.4,630 84.7,570 38.5,550 46.2,480 84.7,400 100.1,300 84.7,220 53.9,120" fill="rgba(255,255,255,.12)" stroke="rgba(255,255,255,.55)" stroke-width="2" stroke-linejoin="round"></polygon>
<polyline points="84.7,220 138.6,210 292.6,260 238.7,320 238.7,400 231,460 207.9,490 231,530 207.9,600 192.5,670 200.2,700" fill="none" stroke="rgba(255,255,255,.4)" stroke-width="2" stroke-dasharray="6 6"></polyline>
<text x="130.9" y="430" fill="rgba(255,255,255,.45)" font-size="26" font-weight="700" text-anchor="middle" transform="rotate(-80 130.9 430)">PORTUGAL</text>
<text x="523.6" y="260" fill="rgba(255,255,255,.45)" font-size="38" font-weight="900" text-anchor="middle" letter-spacing="10">ESPAÑA</text>
<polyline points="66.2,548 64.7,484 107,305 103.9,356 102.4,457 112.4,706 309.5,681 371.9,746 492.8,702 740.7,473 937.1,281 911.7,261" fill="none" stroke="#f2a900" stroke-width="5" stroke-linejoin="round" stroke-linecap="round"></polyline>
<polyline points="937.1,281 485.1,378" fill="none" stroke="#f2a900" stroke-width="4" stroke-dasharray="4 10" stroke-linecap="round"></polyline>
<polyline points="485.1,378 460.5,434" fill="none" stroke="#f2a900" stroke-width="5" stroke-linecap="round"></polyline>
<text x="708.4" y="310" fill="#ffd66b" font-size="22" text-anchor="middle">특급열차</text><circle cx="66.2" cy="548" r="9" fill="#fff" stroke="#f2a900" stroke-width="4"></circle><text x="50.2" y="554" fill="#fff" font-size="26" font-weight="700" text-anchor="end">리스본</text><circle cx="64.7" cy="484" r="9" fill="#fff" stroke="#f2a900" stroke-width="4"></circle><text x="48.7" y="490" fill="#fff" font-size="26" font-weight="700" text-anchor="end">오비두스</text><circle cx="107" cy="305" r="9" fill="#fff" stroke="#f2a900" stroke-width="4"></circle><text x="91" y="311" fill="#fff" font-size="26" font-weight="700" text-anchor="end">포르투</text><circle cx="103.9" cy="356" r="9" fill="#fff" stroke="#f2a900" stroke-width="4"></circle><text x="119.9" y="362" fill="#fff" font-size="26" font-weight="700" text-anchor="start">아베이루</text><circle cx="102.4" cy="457" r="9" fill="#fff" stroke="#f2a900" stroke-width="4"></circle><text x="118.4" y="463" fill="#fff" font-size="26" font-weight="700" text-anchor="start">파티마</text><circle cx="112.4" cy="706" r="9" fill="#fff" stroke="#f2a900" stroke-width="4"></circle><text x="112.4" y="740" fill="#fff" font-size="26" font-weight="700" text-anchor="middle">포르티망</text><circle cx="309.5" cy="681" r="9" fill="#fff" stroke="#f2a900" stroke-width="4"></circle><text x="309.5" y="665" fill="#fff" font-size="26" font-weight="700" text-anchor="middle">세비야</text><circle cx="371.9" cy="746" r="9" fill="#fff" stroke="#f2a900" stroke-width="4"></circle><text x="371.9" y="780" fill="#fff" font-size="26" font-weight="700" text-anchor="middle">론다</text><circle cx="492.8" cy="702" r="9" fill="#fff" stroke="#f2a900" stroke-width="4"></circle><text x="506.8" y="710" fill="#fff" font-size="26" font-weight="700" text-anchor="start">그라나다</text><circle cx="740.7" cy="473" r="9" fill="#fff" stroke="#f2a900" stroke-width="4"></circle><text x="724.7" y="479" fill="#fff" font-size="26" font-weight="700" text-anchor="end">발렌시아</text><circle cx="937.1" cy="281" r="9" fill="#fff" stroke="#f2a900" stroke-width="4"></circle><text x="947.1" y="315" fill="#fff" font-size="26" font-weight="700" text-anchor="middle">바르셀로나</text><circle cx="911.7" cy="261" r="9" fill="#fff" stroke="#f2a900" stroke-width="4"></circle><text x="897.7" y="253" fill="#fff" font-size="26" font-weight="700" text-anchor="end">몬세라트</text><circle cx="485.1" cy="378" r="9" fill="#fff" stroke="#f2a900" stroke-width="4"></circle><text x="501.1" y="374" fill="#fff" font-size="26" font-weight="700" text-anchor="start">마드리드</text><circle cx="460.5" cy="434" r="9" fill="#fff" stroke="#f2a900" stroke-width="4"></circle><text x="444.5" y="448" fill="#fff" font-size="26" font-weight="700" text-anchor="end">톨레도</text><circle cx="85.5" cy="568" r="5" fill="#ffd66b"></circle><text x="97.5" y="592" fill="#ffd66b" font-size="20">세투발(1박)</text></svg>
  <h2>항공편</h2>
  <div class="pass"><div class="top"><span>가는 편 · KE921</span><span>이코노미</span></div>
    <div class="route"><div><div class="code">ICN</div><div class="t">13:00</div><div class="mute">12.23 (수)</div></div><div class="mid">✈<br>15시간 35분</div><div class="r"><div class="code">LIS</div><div class="t">19:35</div><div class="mute">12.23 (수)</div></div></div>
    <div class="foot">집합 09:45 · 인천공항 T2 3층 N카운터 여기어때 테이블</div></div>
  <div class="pass"><div class="top"><span>오는 편 · KE914</span><span>이코노미</span></div>
    <div class="route"><div><div class="code">MAD</div><div class="t">21:25</div><div class="mute">12.31 (목)</div></div><div class="mid">✈<br>12시간 50분</div><div class="r"><div class="code">ICN</div><div class="t">18:15</div><div class="mute">1.1 (금)</div></div></div>
    <div class="foot">톨레도 관광 후 마드리드 공항으로 이동</div></div>
  <h2>날짜별 일정</h2>
  <p class="mute"><span class="chip opt">노란 테두리</span>는 선택관광(1인 요금)이에요.</p>
  <div id="daylist"><details class="day" id="day1" open=""><summary><div class="dn">1일차<small>12.23 수</small></div><div class="dt">인천 → 리스본</div><span class="chev" aria-hidden="true">›</span></summary><div class="dbody"><div class="city">인천 · 리스본</div><ul><li>09:45 인천공항 T2 3층 N카운터 집합</li><li>KE921 출발 (안내문 시각 확인 필요)</li><li>리스본 도착, 가이드 미팅 후 호텔 이동</li></ul>

<p style="margin-top:8px"><span class="chip">긴 비행 후 바로 꺼낼 겉옷·세면도구는 손가방에</span></p>
<p class="hotel">숙소: 노보텔 세투발</p></div></details><details class="day" id="day2"><summary><div class="dn">2일차<small>12.24 목</small></div><div class="dt">리스본 · 오비두스 · 포르투</div><span class="chev" aria-hidden="true">›</span></summary><div class="dbody"><div class="city">리스본</div><ul><li>벨렘 탑</li><li>로시우 광장</li><li>제로니무스 수도원 (외관)</li></ul><div class="city">오비두스</div><ul><li>성곽에 둘러싸인 동화마을 산책</li></ul><div class="city">포르투</div><ul><li>약 2시간 30분 이동 후 호텔 휴식</li></ul>
<span class="chip opt">리스본 툭툭이 투어 €60</span>
<p style="margin-top:8px"><span class="chip">크리스마스 이브: 저녁 식당이 일찍 닫을 수 있어요</span></p>
<p class="hotel">숙소: 아시스 베르마르 컨퍼런스 앤 비치</p></div></details><details class="day" id="day3"><summary><div class="dn">3일차<small>12.25 금</small></div><div class="dt">포르투 · 아베이루 · 파티마</div><span class="chev" aria-hidden="true">›</span></summary><div class="dbody"><div class="city">포르투</div><ul><li>동 루이스 1세 다리</li><li>포르투 대성당 (외관)</li><li>리베르다드 광장</li><li>상벤투역 아줄레주</li><li>클레리구스 성당 (외관)</li></ul><div class="city">아베이루</div><ul><li>운하와 몰리세이루 배</li><li>미제리코르디아 성당</li></ul><div class="city">파티마</div><ul><li>성모 마리아 발현 예배당</li><li>파티마 대성당 (내부)</li></ul>
<span class="chip opt">포르투 와이너리 + 케이블카 €70</span><span class="chip opt">아베이루 몰리세이루 운하투어 €60</span>
<p style="margin-top:8px"><span class="chip">성탄절: 상점 대부분 휴무, 물·간식 미리 챙기기</span></p>
<p class="hotel">숙소: 호텔 파티마</p></div></details><details class="day" id="day4"><summary><div class="dn">4일차<small>12.26 토</small></div><div class="dt">파티마 → 포르티망 → 세비야</div><span class="chev" aria-hidden="true">›</span></summary><div class="dbody"><div class="city">포르티망</div><ul><li>약 3시간 30분 이동</li><li>포르티망 해변 자유시간 약 1시간 (현지 사정에 따라 변동)</li></ul><div class="city">세비야</div><ul><li>약 3시간 이동 후 호텔</li></ul>
<span class="chip opt">베나길 보트투어 (날씨로 취소 시 메트로폴 파라솔 €60) €130</span><span class="chip opt">세비야 플라멩코 관람 €80</span>
<p style="margin-top:8px"><span class="chip">스페인 입국: 시계 1시간 앞으로 / 버스 약 6시간 30분</span></p>
<p class="hotel">숙소: 세빌라 콘그레소스 호텔</p></div></details><details class="day" id="day5"><summary><div class="dn">5일차<small>12.27 일</small></div><div class="dt">세비야 · 론다 · 그라나다</div><span class="chev" aria-hidden="true">›</span></summary><div class="dbody"><div class="city">세비야</div><ul><li>세비야 대성당 (내부)</li><li>마리아 루이사 공원</li><li>스페인 광장</li></ul><div class="city">론다</div><ul><li>누에보 다리</li><li>헤밍웨이 길</li><li>투우장 (외관)</li><li>론다 파라도르 티타임 · 미라도르 (특별 혜택)</li></ul><div class="city">그라나다</div><ul><li>약 2시간 이동 후 호텔</li></ul>
<span class="chip opt">세비야 마차 투어 €60</span><span class="chip opt">그라나다 야간 연장투어 + 타파스 €60</span>
<p style="margin-top:8px"><span class="chip">파라도르 티타임: 환갑 축하하기 좋은 순간</span></p>
<p class="hotel">숙소: 그라나다 팰리스</p></div></details><details class="day" id="day6"><summary><div class="dn">6일차<small>12.28 월</small></div><div class="dt">그라나다 → 발렌시아</div><span class="chev" aria-hidden="true">›</span></summary><div class="dbody"><div class="city">그라나다</div><ul><li>알함브라 궁전 (내부)</li><li>헤네랄리페 정원</li><li>알카사바</li><li>카를로스 5세 궁전</li><li>알바이신 지구 (조망)</li></ul><div class="city">발렌시아</div><ul><li>약 5시간 이동 후 호텔</li></ul>

<p style="margin-top:8px"><span class="chip">알함브라는 많이 걸어요: 편한 신발, 아침엔 영하 가까이</span></p>
<p class="hotel">숙소: 바르토스 알무사프</p></div></details><details class="day" id="day7"><summary><div class="dn">7일차<small>12.29 화</small></div><div class="dt">발렌시아 → 바르셀로나</div><span class="chev" aria-hidden="true">›</span></summary><div class="dbody"><div class="city">바르셀로나</div><ul><li>약 4시간 이동</li><li>성가족 성당 (내부)</li><li>구엘공원 (내부)</li><li>까사밀라 · 까사바트요 (외관)</li><li>람블라스 거리 · 콜럼버스의 탑</li></ul>
<span class="chip opt">바르셀로나 야간투어 €70</span>
<p style="margin-top:8px"><span class="chip">람블라스 거리·성가족 성당 앞 소매치기 주의</span></p>
<p class="hotel">숙소: 카탈로니아 그란 호텔 베르디</p></div></details><details class="day" id="day8"><summary><div class="dn">8일차<small>12.30 수</small></div><div class="dt">몬세라트 → 마드리드</div><span class="chev" aria-hidden="true">›</span></summary><div class="dbody"><div class="city">몬세라트</div><ul><li>약 1시간 이동</li><li>몬세라트 수도원 (외관)</li></ul><div class="city">마드리드</div><ul><li>바르셀로나에서 특급열차 약 3시간</li></ul>
<span class="chip opt">몬세라트 케이블카 또는 산악열차 (왕복) €50</span>
<p style="margin-top:8px"><span class="chip">산 위는 바람이 차요: 목도리·장갑</span></p>
<p class="hotel">숙소: 엑세 컨벤션 플라자 마드리드</p></div></details><details class="day" id="day9"><summary><div class="dn">9일차<small>12.31 목</small></div><div class="dt">마드리드 · 톨레도 → 출국</div><span class="chev" aria-hidden="true">›</span></summary><div class="dbody"><div class="city">마드리드</div><ul><li>프라도 미술관 (내부, 14시 폐관)</li><li>마요르 광장</li><li>스페인 왕궁 (외관)</li><li>자유시간 1시간</li></ul><div class="city">톨레도</div><ul><li>톨레도 대성당 (내부)</li><li>산토 토메 교회 (내부)</li><li>미라도르 전망대</li></ul><div class="city">마드리드 공항</div><ul><li>21:25 KE914 출발</li></ul>

<p style="margin-top:8px"><span class="chip">짐은 아침에 모두 싸서 버스에 / 송년 인파 주의</span></p>
</div></details><details class="day" id="day10"><summary><div class="dn">10일차<small>1.1 금</small></div><div class="dt">인천 도착</div><span class="chev" aria-hidden="true">›</span></summary><div class="dbody"><div class="city">인천</div><ul><li>18:15 인천 도착</li></ul>

<p style="margin-top:8px"><span class="chip">새해 첫날 귀국, 수고 많으셨어요</span></p>
</div></details></div>
</section>

<!-- 준비 -->
<section class="view" id="v-prep">
  <h1>준비</h1>
  <div class="seg"><button type="button" class="on" data-seg="pack">준비물</button><button type="button" data-seg="budget">선택관광 예산</button></div>
  <div id="s-pack">
    <div class="mute" id="pc">26개 중 0개 완료</div><div class="bar"><i id="pbar" style="width: 0%;"></i></div>
    <div id="cl"><div class="card"><h3 style="color:var(--blue)">서류 · 돈</h3><label class="ck"><input type="checkbox" data-k="0-0"><span>여권 (귀국일 기준 3개월 이상 남았는지)</span></label><label class="ck"><input type="checkbox" data-k="0-1"><span>여권 사본 · 여권 사진 2장</span></label><label class="ck"><input type="checkbox" data-k="0-2"><span>항공 e-티켓 · 여행사 확정서</span></label><label class="ck"><input type="checkbox" data-k="0-3"><span>여행자보험 가입</span></label><label class="ck"><input type="checkbox" data-k="0-4"><span>해외결제 카드 2장 (트래블카드 + 신용카드)</span></label><label class="ck"><input type="checkbox" data-k="0-5"><span>유로 현금 소액 (팁·화장실·간식)</span></label></div><div class="card"><h3 style="color:var(--blue)">통신 · 전자기기</h3><label class="ck"><input type="checkbox" data-k="1-0"><span>유럽 eSIM/유심 (포르투갈·스페인 공용)</span></label><label class="ck"><input type="checkbox" data-k="1-1"><span>보조배터리 (기내 반입만 가능)</span></label><label class="ck"><input type="checkbox" data-k="1-2"><span>충전기 · 멀티탭 (한국 플러그 그대로)</span></label><label class="ck"><input type="checkbox" data-k="1-3"><span>오프라인 지도 · 번역 앱</span></label></div><div class="card"><h3 style="color:var(--blue)">옷 · 신발</h3><label class="ck"><input type="checkbox" data-k="2-0"><span>경량 패딩 또는 따뜻한 겉옷</span></label><label class="ck"><input type="checkbox" data-k="2-1"><span>내복 · 발열 내의</span></label><label class="ck"><input type="checkbox" data-k="2-2"><span>목도리 · 장갑 · 모자</span></label><label class="ck"><input type="checkbox" data-k="2-3"><span>쿠션 좋은 운동화 (돌길·언덕)</span></label><label class="ck"><input type="checkbox" data-k="2-4"><span>작은 우산 · 방수 겉옷</span></label><label class="ck"><input type="checkbox" data-k="2-5"><span>성당용 어깨 가리는 옷</span></label></div><div class="card"><h3 style="color:var(--blue)">장거리 이동 · 건강</h3><label class="ck"><input type="checkbox" data-k="3-0"><span>목베개 · 안대 · 귀마개</span></label><label class="ck"><input type="checkbox" data-k="3-1"><span>압박 스타킹</span></label><label class="ck"><input type="checkbox" data-k="3-2"><span>멀미약 · 소화제 · 진통제 · 감기약</span></label><label class="ck"><input type="checkbox" data-k="3-3"><span>엄마 상비약 + 영문 약 이름 메모</span></label><label class="ck"><input type="checkbox" data-k="3-4"><span>파스 · 밴드 · 핸드크림 · 립밤</span></label><label class="ck"><input type="checkbox" data-k="3-5"><span>버스용 간식 · 물병</span></label></div><div class="card"><h3 style="color:var(--blue)">환갑 축하</h3><label class="ck"><input type="checkbox" data-k="4-0"><span>손편지 또는 카드</span></label><label class="ck"><input type="checkbox" data-k="4-1"><span>작은 선물</span></label><label class="ck"><input type="checkbox" data-k="4-2"><span>숫자 초 6 · 0</span></label><label class="ck"><input type="checkbox" data-k="4-3"><span>축하 사진 찍을 곳 정하기 (론다 파라도르 추천)</span></label></div></div>
    <p style="margin-top:12px"><button id="reset" type="button">체크 모두 지우기</button></p>
    <p class="mute">체크 표시는 이 휴대폰의 브라우저에만 저장돼요.</p>
  </div>
  <div id="s-budget" hidden="">
    <div id="opts"><div class="opt-row"><input type="checkbox" id="o0" checked=""><label for="o0"><span class="mute">2일차</span> 리스본 툭툭이 투어</label><span class="p">€60</span></div><div class="opt-row"><input type="checkbox" id="o1" checked=""><label for="o1"><span class="mute">3일차</span> 포르투 와이너리 + 케이블카</label><span class="p">€70</span></div><div class="opt-row"><input type="checkbox" id="o2" checked=""><label for="o2"><span class="mute">3일차</span> 아베이루 몰리세이루 운하투어</label><span class="p">€60</span></div><div class="opt-row"><input type="checkbox" id="o3" checked=""><label for="o3"><span class="mute">4일차</span> 베나길 보트투어 (날씨로 취소 시 메트로폴 파라솔 €60)</label><span class="p">€130</span></div><div class="opt-row"><input type="checkbox" id="o4" checked=""><label for="o4"><span class="mute">4일차</span> 세비야 플라멩코 관람</label><span class="p">€80</span></div><div class="opt-row"><input type="checkbox" id="o5" checked=""><label for="o5"><span class="mute">5일차</span> 세비야 마차 투어</label><span class="p">€60</span></div><div class="opt-row"><input type="checkbox" id="o6" checked=""><label for="o6"><span class="mute">5일차</span> 그라나다 야간 연장투어 + 타파스</label><span class="p">€60</span></div><div class="opt-row"><input type="checkbox" id="o7" checked=""><label for="o7"><span class="mute">7일차</span> 바르셀로나 야간투어</label><span class="p">€70</span></div><div class="opt-row"><input type="checkbox" id="o8" checked=""><label for="o8"><span class="mute">8일차</span> 몬세라트 케이블카 또는 산악열차 (왕복)</label><span class="p">€50</span></div></div>
    <div class="total">
      <div>선택한 관광 합계</div>
      <div class="big" id="eur">€1,280</div>
      <div id="krw" style="font-size:19px;font-weight:700">약 1,946천 원</div>
      <div id="per" style="opacity:.85;font-size:14px">1인 €640 × 2명 · 9개 선택</div>
      <label for="ppl">인원 <input id="ppl" type="number" min="1" max="10" value="2" inputmode="numeric"></label>
      <label for="rate">1유로 = 원 <input id="rate" type="number" min="1" value="1520" inputmode="numeric"></label>
      <p style="font-size:13px;opacity:.8;margin:10px 0 0">기본 환율은 11월 6일 매매기준율(약 1,522원)을 반올림한 값이에요. 가이드·기사 경비, 숙박세가 따로 있는지는 여행사에 확인하세요.</p>
    </div>
  </div>
</section>

<!-- 정보 -->
<section class="view" id="v-info">
  <h1>정보</h1>
  <h2 style="margin-top:12px">꼭 확인할 것</h2>
  <div id="alerts"><div class="card al "><span class="tag">확인 필요</span><h3>안내문 속 비행 시각이 서로 달라요</h3><p>교통정보는 13:00 출발·19:35 도착, 일정표는 12:45 출발·20:15 도착이에요. 예약 확인 메일이나 여행사에 최종 시각을 확인하세요. 집합은 09:45.</p></div><div class="card al "><span class="tag">확인 필요</span><h3>12월 31일 프라도 미술관은 14시에 닫아요</h3><p>12/24·31은 10:00–14:00 단축, 12/25·1/1은 휴관. 일정상 오전 관람이라 괜찮지만 순서가 바뀌면 관람을 못 할 수 있어요.</p></div><div class="card al "><span class="tag">확인 필요</span><h3>ETIAS는 아직 시행 전, EES는 시행 중</h3><p>11월 기준 ETIAS는 운영 전이고 시작일도 미발표예요. 출발 전 공식 사이트(europa.eu/etias)만 확인하고 대행 사이트는 피하세요. 리스본 첫 입국 때 지문·얼굴 등록(EES)이 있어 심사가 길어질 수 있어요. 여권은 귀국일 기준 3개월 이상 남아 있어야 해요.</p></div><div class="card al info"><span class="tag">알아두기</span><h3>12월 24–25일은 크리스마스</h3><p>이브 오후부터 25일까지 상점·식당이 일찍 닫거나 쉬는 곳이 많아요. 파티마는 성탄 미사로 붐빌 수 있어요.</p></div><div class="card al info"><span class="tag">알아두기</span><h3>12월 26일에 시간대가 바뀌어요</h3><p>포르투갈은 한국보다 9시간, 스페인은 8시간 느려요. 휴대폰은 자동으로 바뀌지만 손목시계·알람은 확인하세요.</p></div><div class="card al info"><span class="tag">알아두기</span><h3>버스 이동이 긴 날</h3><p>4일차 약 6시간 30분, 6일차 약 5시간, 7일차 약 4시간. 목베개·압박 스타킹·멀미약을 챙기고 휴게소에서 다리를 풀어 주세요.</p></div><div class="card al info"><span class="tag">알아두기</span><h3>12월 31일 마드리드는 송년 인파</h3><p>시내 중심에 사람이 몰리고 교통 통제가 있을 수 있어요. 여권·귀중품은 몸에 지니세요.</p></div><div class="card al info"><span class="tag">알아두기</span><h3>첫날 숙소는 리스본 남쪽 세투발</h3><p>공항에서 한 번 더 이동해요. 바로 꺼낼 겉옷·세면도구는 손가방에.</p></div></div>
  <h2>12월 평년 기온</h2>
  <p class="mute">대략적인 평년값이에요. 출발 일주일 전 실제 예보를 확인하세요.</p>
  <table><thead><tr><th>도시</th><th>날짜</th><th style="text-align:right">낮</th><th style="text-align:right">아침</th></tr></thead><tbody id="wx"><tr><td><b>리스본</b><div class="mute" style="font-size:13px">가벼운 패딩</div></td><td>12.24</td><td class="n">15°C</td><td class="n">9°C</td></tr><tr><td><b>포르투 · 파티마</b><div class="mute" style="font-size:13px">패딩 · 우산</div></td><td>12.25</td><td class="n">14°C</td><td class="n">5°C</td></tr><tr><td><b>파티마</b><div class="mute" style="font-size:13px">두꺼운 겉옷</div></td><td>12.26 아침</td><td class="n">13°C</td><td class="n">4°C</td></tr><tr><td><b>세비야</b><div class="mute" style="font-size:13px">겹쳐 입기</div></td><td>12.26–27</td><td class="n">17°C</td><td class="n">6°C</td></tr><tr><td><b>론다</b><div class="mute" style="font-size:13px">패딩 · 목도리</div></td><td>12.27</td><td class="n">12°C</td><td class="n">3°C</td></tr><tr><td><b>그라나다</b><div class="mute" style="font-size:13px">가장 추움 · 장갑</div></td><td>12.27–28</td><td class="n">13°C</td><td class="n">1°C</td></tr><tr><td><b>발렌시아</b><div class="mute" style="font-size:13px">겹쳐 입기</div></td><td>12.28–29</td><td class="n">17°C</td><td class="n">7°C</td></tr><tr><td><b>바르셀로나</b><div class="mute" style="font-size:13px">가벼운 패딩</div></td><td>12.29–30</td><td class="n">15°C</td><td class="n">6°C</td></tr><tr><td><b>몬세라트</b><div class="mute" style="font-size:13px">바람막이 · 장갑</div></td><td>12.30</td><td class="n">9°C</td><td class="n">2°C</td></tr><tr><td><b>마드리드 · 톨레도</b><div class="mute" style="font-size:13px">패딩 · 모자</div></td><td>12.31</td><td class="n">10°C</td><td class="n">2°C</td></tr></tbody></table>
  <div id="tips"><h2>돈 · 결제</h2><ul><li>두 나라 모두 유로(€)를 써요.</li><li>카드 결제 때 원화(KRW) 결제를 권하면 유로(EUR)를 고르세요. 원화 결제는 수수료가 붙어요.</li><li>팁은 의무가 아니에요. 만족스러우면 잔돈이나 5–10% 정도.</li></ul><h2>전기 · 통신</h2><ul><li>230V, 콘센트 모양이 한국과 같아 어댑터 없이 써요.</li><li>eSIM 하나로 포르투갈·스페인을 같이 쓰는 상품을 고르세요.</li></ul><h2>안전</h2><ul><li>소매치기 주의: 바르셀로나 람블라스·성가족 성당 앞, 마드리드 마요르 광장·왕궁, 리스본 관광지.</li><li>가방은 앞으로, 휴대폰은 테이블 위에 두지 않기.</li><li>긴급 신고 112 (유럽 공통) · 외교부 영사콜센터 +82-2-3210-0404 (24시간)</li></ul><h2>엄마와 함께라서</h2><ul><li>리스본·포르투·톨레도는 언덕과 돌길이 많아요. 천천히, 자주 쉬기.</li><li>성당 내부에선 모자를 벗고 조용히.</li><li>긴 비행은 통로 좌석이 편해요. 온라인 체크인 때 미리 고르세요.</li><li>선택관광은 체력에 맞춰 골라도 충분해요.</li></ul></div>
  <p class="mute" style="margin-top:20px">일정은 여행사 안내문 기준이며 현지 사정에 따라 바뀔 수 있어요. 입국 규정·운영시간은 2026년 11월 확인 기준입니다.</p>
</section>
</main>

<nav class="tabs" aria-label="메뉴">
  <button type="button" data-v="today" class="on" aria-current="page"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="4"></circle><path d="M12 2v2M12 20v2M4.9 4.9l1.4 1.4M17.7 17.7l1.4 1.4M2 12h2M20 12h2M4.9 19.1l1.4-1.4M17.7 6.3l1.4-1.4"></path></svg>오늘</button>
  <button type="button" data-v="plan" aria-current="false"><svg viewBox="0 0 24 24"><rect x="3" y="5" width="18" height="16" rx="2"></rect><path d="M3 10h18M8 3v4M16 3v4"></path></svg>일정</button>
  <button type="button" data-v="prep" aria-current="false"><svg viewBox="0 0 24 24"><rect x="5" y="4" width="14" height="17" rx="2"></rect><path d="M9 4V3h6v1M9 11l2 2 4-4M9 17h6"></path></svg>준비</button>
  <button type="button" data-v="info" aria-current="false"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"></circle><path d="M12 11v6M12 7.5v.5"></path></svg>정보</button>
</nav>

<script>
{
const $=id=>document.getElementById(id);
const S={get:k=>{try{return JSON.parse(localStorage.getItem(k))}catch(e){return null}},set:(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v))}catch(e){}}};

/* ---------- 데이터 ---------- */
const days=[
 {n:1,d:'12.23 수',iso:'2026-12-23',t:'인천 → 리스본',w:0,c:[['인천 · 리스본',['09:45 인천공항 T2 3층 N카운터 집합','KE921 출발 (안내문 시각 확인 필요)','리스본 도착, 가이드 미팅 후 호텔 이동']]],h:'노보텔 세투발',x:'긴 비행 후 바로 꺼낼 겉옷·세면도구는 손가방에'},
 {n:2,d:'12.24 목',iso:'2026-12-24',t:'리스본 · 오비두스 · 포르투',w:0,c:[['리스본',['벨렘 탑','로시우 광장','제로니무스 수도원 (외관)']],['오비두스',['성곽에 둘러싸인 동화마을 산책']],['포르투',['약 2시간 30분 이동 후 호텔 휴식']]],o:[['리스본 툭툭이 투어',60]],h:'아시스 베르마르 컨퍼런스 앤 비치',x:'크리스마스 이브: 저녁 식당이 일찍 닫을 수 있어요'},
 {n:3,d:'12.25 금',iso:'2026-12-25',t:'포르투 · 아베이루 · 파티마',w:1,c:[['포르투',['동 루이스 1세 다리','포르투 대성당 (외관)','리베르다드 광장','상벤투역 아줄레주','클레리구스 성당 (외관)']],['아베이루',['운하와 몰리세이루 배','미제리코르디아 성당']],['파티마',['성모 마리아 발현 예배당','파티마 대성당 (내부)']]],o:[['포르투 와이너리 + 케이블카',70],['아베이루 몰리세이루 운하투어',60]],h:'호텔 파티마',x:'성탄절: 상점 대부분 휴무, 물·간식 미리 챙기기'},
 {n:4,d:'12.26 토',iso:'2026-12-26',t:'파티마 → 포르티망 → 세비야',w:3,c:[['포르티망',['약 3시간 30분 이동','포르티망 해변 자유시간 약 1시간 (현지 사정에 따라 변동)']],['세비야',['약 3시간 이동 후 호텔']]],o:[['베나길 보트투어 (날씨로 취소 시 메트로폴 파라솔 €60)',130],['세비야 플라멩코 관람',80]],h:'세빌라 콘그레소스 호텔',x:'스페인 입국: 시계 1시간 앞으로 / 버스 약 6시간 30분'},
 {n:5,d:'12.27 일',iso:'2026-12-27',t:'세비야 · 론다 · 그라나다',w:4,c:[['세비야',['세비야 대성당 (내부)','마리아 루이사 공원','스페인 광장']],['론다',['누에보 다리','헤밍웨이 길','투우장 (외관)','론다 파라도르 티타임 · 미라도르 (특별 혜택)']],['그라나다',['약 2시간 이동 후 호텔']]],o:[['세비야 마차 투어',60],['그라나다 야간 연장투어 + 타파스',60]],h:'그라나다 팰리스',x:'파라도르 티타임: 환갑 축하하기 좋은 순간'},
 {n:6,d:'12.28 월',iso:'2026-12-28',t:'그라나다 → 발렌시아',w:5,c:[['그라나다',['알함브라 궁전 (내부)','헤네랄리페 정원','알카사바','카를로스 5세 궁전','알바이신 지구 (조망)']],['발렌시아',['약 5시간 이동 후 호텔']]],h:'바르토스 알무사프',x:'알함브라는 많이 걸어요: 편한 신발, 아침엔 영하 가까이'},
 {n:7,d:'12.29 화',iso:'2026-12-29',t:'발렌시아 → 바르셀로나',w:7,c:[['바르셀로나',['약 4시간 이동','성가족 성당 (내부)','구엘공원 (내부)','까사밀라 · 까사바트요 (외관)','람블라스 거리 · 콜럼버스의 탑']]],o:[['바르셀로나 야간투어',70]],h:'카탈로니아 그란 호텔 베르디',x:'람블라스 거리·성가족 성당 앞 소매치기 주의'},
 {n:8,d:'12.30 수',iso:'2026-12-30',t:'몬세라트 → 마드리드',w:8,c:[['몬세라트',['약 1시간 이동','몬세라트 수도원 (외관)']],['마드리드',['바르셀로나에서 특급열차 약 3시간']]],o:[['몬세라트 케이블카 또는 산악열차 (왕복)',50]],h:'엑세 컨벤션 플라자 마드리드',x:'산 위는 바람이 차요: 목도리·장갑'},
 {n:9,d:'12.31 목',iso:'2026-12-31',t:'마드리드 · 톨레도 → 출국',w:9,c:[['마드리드',['프라도 미술관 (내부, 14시 폐관)','마요르 광장','스페인 왕궁 (외관)','자유시간 1시간']],['톨레도',['톨레도 대성당 (내부)','산토 토메 교회 (내부)','미라도르 전망대']],['마드리드 공항',['21:25 KE914 출발']]],x:'짐은 아침에 모두 싸서 버스에 / 송년 인파 주의'},
 {n:10,d:'1.1 금',iso:'2027-01-01',t:'인천 도착',w:-1,c:[['인천',['18:15 인천 도착']]],x:'새해 첫날 귀국, 수고 많으셨어요'}];
const wx=[['리스본','12.24','15°C','9°C','가벼운 패딩'],['포르투 · 파티마','12.25','14°C','5°C','패딩 · 우산'],['파티마','12.26 아침','13°C','4°C','두꺼운 겉옷'],['세비야','12.26–27','17°C','6°C','겹쳐 입기'],['론다','12.27','12°C','3°C','패딩 · 목도리'],['그라나다','12.27–28','13°C','1°C','가장 추움 · 장갑'],['발렌시아','12.28–29','17°C','7°C','겹쳐 입기'],['바르셀로나','12.29–30','15°C','6°C','가벼운 패딩'],['몬세라트','12.30','9°C','2°C','바람막이 · 장갑'],['마드리드 · 톨레도','12.31','10°C','2°C','패딩 · 모자']];
const alerts=[
 ['확인 필요','안내문 속 비행 시각이 서로 달라요','교통정보는 13:00 출발·19:35 도착, 일정표는 12:45 출발·20:15 도착이에요. 예약 확인 메일이나 여행사에 최종 시각을 확인하세요. 집합은 09:45.'],
 ['확인 필요','12월 31일 프라도 미술관은 14시에 닫아요','12/24·31은 10:00–14:00 단축, 12/25·1/1은 휴관. 일정상 오전 관람이라 괜찮지만 순서가 바뀌면 관람을 못 할 수 있어요.'],
 ['확인 필요','ETIAS는 아직 시행 전, EES는 시행 중','11월 기준 ETIAS는 운영 전이고 시작일도 미발표예요. 출발 전 공식 사이트(europa.eu/etias)만 확인하고 대행 사이트는 피하세요. 리스본 첫 입국 때 지문·얼굴 등록(EES)이 있어 심사가 길어질 수 있어요. 여권은 귀국일 기준 3개월 이상 남아 있어야 해요.'],
 ['알아두기','12월 24–25일은 크리스마스','이브 오후부터 25일까지 상점·식당이 일찍 닫거나 쉬는 곳이 많아요. 파티마는 성탄 미사로 붐빌 수 있어요.'],
 ['알아두기','12월 26일에 시간대가 바뀌어요','포르투갈은 한국보다 9시간, 스페인은 8시간 느려요. 휴대폰은 자동으로 바뀌지만 손목시계·알람은 확인하세요.'],
 ['알아두기','버스 이동이 긴 날','4일차 약 6시간 30분, 6일차 약 5시간, 7일차 약 4시간. 목베개·압박 스타킹·멀미약을 챙기고 휴게소에서 다리를 풀어 주세요.'],
 ['알아두기','12월 31일 마드리드는 송년 인파','시내 중심에 사람이 몰리고 교통 통제가 있을 수 있어요. 여권·귀중품은 몸에 지니세요.'],
 ['알아두기','첫날 숙소는 리스본 남쪽 세투발','공항에서 한 번 더 이동해요. 바로 꺼낼 겉옷·세면도구는 손가방에.']];
const pack=[
 ['서류 · 돈',['여권 (귀국일 기준 3개월 이상 남았는지)','여권 사본 · 여권 사진 2장','항공 e-티켓 · 여행사 확정서','여행자보험 가입','해외결제 카드 2장 (트래블카드 + 신용카드)','유로 현금 소액 (팁·화장실·간식)']],
 ['통신 · 전자기기',['유럽 eSIM/유심 (포르투갈·스페인 공용)','보조배터리 (기내 반입만 가능)','충전기 · 멀티탭 (한국 플러그 그대로)','오프라인 지도 · 번역 앱']],
 ['옷 · 신발',['경량 패딩 또는 따뜻한 겉옷','내복 · 발열 내의','목도리 · 장갑 · 모자','쿠션 좋은 운동화 (돌길·언덕)','작은 우산 · 방수 겉옷','성당용 어깨 가리는 옷']],
 ['장거리 이동 · 건강',['목베개 · 안대 · 귀마개','압박 스타킹','멀미약 · 소화제 · 진통제 · 감기약','엄마 상비약 + 영문 약 이름 메모','파스 · 밴드 · 핸드크림 · 립밤','버스용 간식 · 물병']],
 ['환갑 축하',['손편지 또는 카드','작은 선물','숫자 초 6 · 0','축하 사진 찍을 곳 정하기 (론다 파라도르 추천)']]];
const tips=[
 ['돈 · 결제',['두 나라 모두 유로(€)를 써요.','카드 결제 때 원화(KRW) 결제를 권하면 유로(EUR)를 고르세요. 원화 결제는 수수료가 붙어요.','팁은 의무가 아니에요. 만족스러우면 잔돈이나 5–10% 정도.']],
 ['전기 · 통신',['230V, 콘센트 모양이 한국과 같아 어댑터 없이 써요.','eSIM 하나로 포르투갈·스페인을 같이 쓰는 상품을 고르세요.']],
 ['안전',['소매치기 주의: 바르셀로나 람블라스·성가족 성당 앞, 마드리드 마요르 광장·왕궁, 리스본 관광지.','가방은 앞으로, 휴대폰은 테이블 위에 두지 않기.','긴급 신고 112 (유럽 공통) · 외교부 영사콜센터 +82-2-3210-0404 (24시간)']],
 ['엄마와 함께라서',['리스본·포르투·톨레도는 언덕과 돌길이 많아요. 천천히, 자주 쉬기.','성당 내부에선 모자를 벗고 조용히.','긴 비행은 통로 좌석이 편해요. 온라인 체크인 때 미리 고르세요.','선택관광은 체력에 맞춰 골라도 충분해요.']]];

/* ---------- 날짜 ---------- */
const pad=n=>String(n).padStart(2,'0');
const t=new Date();const todayIso=`${t.getFullYear()}-${pad(t.getMonth()+1)}-${pad(t.getDate())}`;
const dayIdx=days.findIndex(d=>d.iso===todayIso);
const diff=Math.round((new Date(2026,11,23)-new Date(t.getFullYear(),t.getMonth(),t.getDate()))/86400000);
$('clock').textContent=dayIdx>=0?`${days[dayIdx].n}일차 · ${days[dayIdx].d}`:diff>0?`출발 D-${diff}`:'여행 완료';

/* ---------- 공통 렌더 ---------- */
const dayBody=d=>`${d.c.map(c=>`<div class="city">${c[0]}</div><ul>${c[1].map(x=>`<li>${x}</li>`).join('')}</ul>`).join('')}
${d.o?d.o.map(o=>`<span class="chip opt">${o[0]} €${o[1]}</span>`).join(''):''}
${d.x?`<p style="margin-top:8px"><span class="chip">${d.x}</span></p>`:''}
${d.h?`<p class="hotel">숙소: ${d.h}</p>`:''}`;
const wxBox=d=>d.w<0?'':`<div class="wxbox"><b>${wx[d.w][2]} / ${wx[d.w][3]}</b><span>${wx[d.w][0]} 평년 낮/아침 · ${wx[d.w][4]}</span></div>`;
const dayCard=(d,label)=>`<div class="card today"><div class="head"><span class="dno">${label}</span><span class="mute">${d.d}</span></div><h1>${d.t}</h1>${wxBox(d)}${dayBody(d)}</div>`;

/* ---------- 오늘 화면 ---------- */
const packTotal=pack.reduce((a,g)=>a+g[1].length,0);
const ck=S.get('trip-pack')||{};
const doneCount=()=>Object.values(ck).filter(Boolean).length;
const renderToday=()=>{
 let h='';
 if(dayIdx>=0){h=dayCard(days[dayIdx],`오늘 · ${days[dayIdx].n}일차`);
   if(days[dayIdx+1])h+=`<div class="card"><div class="mute">내일 · ${days[dayIdx+1].d}</div><h3>${days[dayIdx+1].t}</h3>${days[dayIdx+1].h?`<div class="hotel">숙소: ${days[dayIdx+1].h}</div>`:''}</div>`;}
 else if(diff>0){
   h=`<div class="hero"><div class="lbl">출발까지</div><div class="big">D-${diff}</div><div class="lbl" style="margin-top:6px">12월 23일 (수) 09:45 인천공항 T2 집합</div></div>
   <div class="card" style="margin-top:14px"><h3>준비물</h3><div class="mute">${packTotal}개 중 ${doneCount()}개 완료</div><div class="bar"><i style="width:${doneCount()/packTotal*100}%"></i></div><p style="margin:10px 0 0"><button type="button" data-go="prep">준비물 체크하러 가기 ›</button></p></div>
   <h2>출발 전 확인할 것</h2>${alerts.filter(a=>a[0]==='확인 필요').map(alertCard).join('')}`;}
 else h=`<div class="hero"><div class="big">완료</div><div class="lbl">엄마와 함께한 10일, 수고 많으셨어요.</div></div>`;
 $('todayTop').innerHTML=h;};
const alertCard=a=>`<div class="card al ${a[0]==='알아두기'?'info':''}"><span class="tag">${a[0]}</span><h3>${a[1]}</h3><p>${a[2]}</p></div>`;
let prev=-1;
const renderPick=()=>{$('pick').innerHTML=days.map((d,i)=>`<button type="button" data-i="${i}" class="${i===prev?'on':''}">${d.n}일차 ${d.d.split(' ')[0]}</button>`).join('');
 $('preview').innerHTML=prev>=0?dayCard(days[prev],`${days[prev].n}일차 미리보기`):'<p class="mute">날짜를 누르면 그날 화면을 미리 볼 수 있어요.</p>';};
$('pick').addEventListener('click',e=>{const b=e.target.closest('button');if(!b)return;const i=+b.dataset.i;prev=prev===i?-1:i;renderPick();});

/* ---------- 일정 ---------- */
$('daylist').innerHTML=days.map((d,i)=>`<details class="day" id="day${d.n}"${(dayIdx>=0?i===dayIdx:i===0)?' open':''}><summary><div class="dn">${d.n}일차<small>${d.d}</small></div><div class="dt">${d.t}</div><span class="chev" aria-hidden="true">›</span></summary><div class="dbody">${dayBody(d)}</div></details>`).join('');

/* ---------- 지도 ---------- */
const P=(lon,lat)=>[+((lon+10)*77).toFixed(1),+((44.2-lat)*100).toFixed(1)];
const coast=[[-9.3,43],[-8,43.75],[-5.8,43.6],[-3.8,43.45],[-1.8,43.4],[-1.6,43.3],[0.7,42.8],[3.2,42.4],[3.2,41.9],[2.2,41.4],[0.9,41],[0.2,40.2],[-0.3,39.5],[0.2,38.8],[-0.5,38.3],[-0.8,37.6],[-1.6,37],[-2.2,36.7],[-4.4,36.7],[-5.3,36.1],[-6,36.2],[-6.4,36.8],[-7.4,37.2],[-8,37],[-8.9,37],[-8.8,37.9],[-8.9,38.5],[-9.5,38.7],[-9.4,39.4],[-8.9,40.2],[-8.7,41.2],[-8.9,42],[-9.3,43]];
const border=[[-8.9,42],[-8.2,42.1],[-6.2,41.6],[-6.9,41],[-6.9,40.2],[-7,39.6],[-7.3,39.3],[-7,38.9],[-7.3,38.2],[-7.5,37.5],[-7.4,37.2]];
const cities=[['리스본',-9.14,38.72,'end',-16,6],['오비두스',-9.16,39.36,'end',-16,6],['포르투',-8.61,41.15,'end',-16,6],['아베이루',-8.65,40.64,'start',16,6],['파티마',-8.67,39.63,'start',16,6],['포르티망',-8.54,37.14,'middle',0,34],['세비야',-5.98,37.39,'middle',0,-16],['론다',-5.17,36.74,'middle',0,34],['그라나다',-3.6,37.18,'start',14,8],['발렌시아',-0.38,39.47,'end',-16,6],['바르셀로나',2.17,41.39,'middle',10,34],['몬세라트',1.84,41.59,'end',-14,-8],['마드리드',-3.7,40.42,'start',16,-4],['톨레도',-4.02,39.86,'end',-16,14]];
const pts=a=>a.map(n=>{const c=cities.find(x=>x[0]===n);return P(c[1],c[2]).join(',')}).join(' ');
const road=['리스본','오비두스','포르투','아베이루','파티마','포르티망','세비야','론다','그라나다','발렌시아','바르셀로나','몬세라트'];
const pt=P(-8.3,39.9),sp=P(-3.2,41.6),tr=P(-0.8,41.1),st=P(-8.89,38.52);
let svg=`<polygon points="${coast.map(c=>P(...c).join(',')).join(' ')}" fill="rgba(255,255,255,.12)" stroke="rgba(255,255,255,.55)" stroke-width="2" stroke-linejoin="round"/>
<polyline points="${border.map(c=>P(...c).join(',')).join(' ')}" fill="none" stroke="rgba(255,255,255,.4)" stroke-width="2" stroke-dasharray="6 6"/>
<text x="${pt[0]}" y="${pt[1]}" fill="rgba(255,255,255,.45)" font-size="26" font-weight="700" text-anchor="middle" transform="rotate(-80 ${pt[0]} ${pt[1]})">PORTUGAL</text>
<text x="${sp[0]}" y="${sp[1]}" fill="rgba(255,255,255,.45)" font-size="38" font-weight="900" text-anchor="middle" letter-spacing="10">ESPAÑA</text>
<polyline points="${pts(road)}" fill="none" stroke="#f2a900" stroke-width="5" stroke-linejoin="round" stroke-linecap="round"/>
<polyline points="${pts(['바르셀로나','마드리드'])}" fill="none" stroke="#f2a900" stroke-width="4" stroke-dasharray="4 10" stroke-linecap="round"/>
<polyline points="${pts(['마드리드','톨레도'])}" fill="none" stroke="#f2a900" stroke-width="5" stroke-linecap="round"/>
<text x="${tr[0]}" y="${tr[1]}" fill="#ffd66b" font-size="22" text-anchor="middle">특급열차</text>`;
cities.forEach(c=>{const [x,y]=P(c[1],c[2]);svg+=`<circle cx="${x}" cy="${y}" r="9" fill="#fff" stroke="#f2a900" stroke-width="4"/><text x="${x+c[4]}" y="${y+c[5]}" fill="#fff" font-size="26" font-weight="700" text-anchor="${c[3]}">${c[0]}</text>`});
svg+=`<circle cx="${st[0]}" cy="${st[1]}" r="5" fill="#ffd66b"/><text x="${st[0]+12}" y="${st[1]+24}" fill="#ffd66b" font-size="20">세투발(1박)</text>`;
$('map').innerHTML=svg;

/* ---------- 준비물 ---------- */
$('cl').innerHTML=pack.map((g,gi)=>`<div class="card"><h3 style="color:var(--blue)">${g[0]}</h3>${g[1].map((x,ti)=>`<label class="ck"><input type="checkbox" data-k="${gi}-${ti}" ${ck[gi+'-'+ti]?'checked':''}><span>${x}</span></label>`).join('')}</div>`).join('');
const upd=()=>{$('pc').textContent=`${packTotal}개 중 ${doneCount()}개 완료`;$('pbar').style.width=(doneCount()/packTotal*100)+'%';};
$('cl').addEventListener('change',e=>{const k=e.target.dataset.k;if(!k)return;ck[k]=e.target.checked;S.set('trip-pack',ck);upd();renderToday();});
$('reset').addEventListener('click',()=>{for(const k in ck)delete ck[k];S.set('trip-pack',ck);document.querySelectorAll('#cl input').forEach(i=>i.checked=false);upd();renderToday();});
document.querySelector('.seg').addEventListener('click',e=>{const b=e.target.closest('button');if(!b)return;document.querySelectorAll('.seg button').forEach(x=>x.classList.toggle('on',x===b));$('s-pack').hidden=b.dataset.seg!=='pack';$('s-budget').hidden=b.dataset.seg!=='budget';});

/* ---------- 예산 ---------- */
const opts=days.flatMap(d=>(d.o||[]).map(o=>[d.n,o[0],o[1]]));
const sel=S.get('trip-opts')||opts.map(()=>true);
$('opts').innerHTML=opts.map((o,i)=>`<div class="opt-row"><input type="checkbox" id="o${i}" ${sel[i]?'checked':''}><label for="o${i}"><span class="mute">${o[0]}일차</span> ${o[1]}</label><span class="p">€${o[2]}</span></div>`).join('');
const ppl=$('ppl'),rate=$('rate');const sv=S.get('trip-calc');if(sv){ppl.value=sv.p;rate.value=sv.r;}
const calc=()=>{const s=opts.map((o,i)=>$('o'+i).checked);S.set('trip-opts',s);
 const per=opts.reduce((a,o,i)=>a+(s[i]?o[2]:0),0),n=Math.max(1,+ppl.value||1),r=+rate.value||0;S.set('trip-calc',{p:n,r});
 $('eur').textContent='€'+(per*n).toLocaleString();$('krw').textContent='약 '+Math.round(per*n*r/1000).toLocaleString()+'천 원';
 $('per').textContent=`1인 €${per} × ${n}명 · ${s.filter(Boolean).length}개 선택`;};
$('opts').addEventListener('change',calc);ppl.addEventListener('input',calc);rate.addEventListener('input',calc);calc();

/* ---------- 정보 ---------- */
$('alerts').innerHTML=alerts.map(alertCard).join('');
$('wx').innerHTML=wx.map(r=>`<tr><td><b>${r[0]}</b><div class="mute" style="font-size:13px">${r[4]}</div></td><td>${r[1]}</td><td class="n">${r[2]}</td><td class="n">${r[3]}</td></tr>`).join('');
$('tips').innerHTML=tips.map(g=>`<h2>${g[0]}</h2><ul>${g[1].map(x=>`<li>${x}</li>`).join('')}</ul>`).join('');

/* ---------- 탭 이동 ---------- */
const views=['today','plan','prep','info'];
let cur='today';
const show=v=>{if(!views.includes(v))v='today';cur=v;
 views.forEach(x=>$('v-'+x).classList.toggle('on',x===v));
 document.querySelectorAll('.tabs button').forEach(a=>{a.classList.toggle('on',a.dataset.v===v);a.setAttribute('aria-current',a.dataset.v===v?'page':'false')});
 try{window.scrollTo(0,0)}catch(e){}
 try{if(location.hash.slice(1)!==v)history.replaceState(null,'','#'+v)}catch(e){}};
document.addEventListener('click',e=>{const b=e.target.closest('[data-v],[data-go]');if(!b)return;e.preventDefault();show(b.dataset.v||b.dataset.go);});
try{window.addEventListener('hashchange',()=>show(location.hash.slice(1)))}catch(e){}
let start='today';try{start=location.hash.slice(1)||'today'}catch(e){}
renderToday();renderPick();upd();show(start);
}
</script>


</body></html>

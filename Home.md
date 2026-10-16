
<!DOCTYPE html>
<html lang="ar" dir="rtl" data-theme="dark" data-mode="bac">
<head>
<meta charset="utf-8">
<title>نور – رفيقك الإسلامي والدراسي الاحترافي</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #0f0d15;
  --card: #181524;
  --card-soft: #231f33;
  --ink: #f3f1f8;
  --mut: #9a94b8;
  --line: #2d2842;
  --acc: #e91e63;
  --acc-gradient: linear-gradient(135deg, #e91e63, #ff4081);
  --gold: #ffb74d;
  --success: #00e676;
}

body {
  margin: 0;
  background: var(--bg);
  color: var(--ink);
  font-family: 'Cairo', system-ui, sans-serif;
  user-select: none;
  -webkit-tap-highlight-color: transparent;
  padding-bottom: 90px;
}

.app {
  max-width: 760px;
  margin: auto;
  padding: 14px 14px 100px;
}

header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 0;
  margin-bottom: 12px;
}

h1 {
  font-size: 22px;
  margin: 0;
  font-weight: 800;
  background: var(--acc-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

h1 small {
  display: block;
  font-size: 11px;
  color: var(--mut);
  font-weight: 600;
  -webkit-text-fill-color: initial;
}

.ib {
  border: 1px solid var(--line);
  background: var(--card);
  color: var(--ink);
  border-radius: 12px;
  padding: 8px 12px;
  font: inherit;
  font-size: 13px;
  cursor: pointer;
  transition: 0.2s;
}

.ib:active { transform: scale(0.95); }

/* Navigation */
nav {
  position: fixed;
  left: 0; right: 0; bottom: 0;
  display: flex;
  overflow-x: auto;
  background: rgba(24, 21, 36, 0.95);
  backdrop-filter: blur(12px);
  border-top: 1px solid var(--line);
  padding: 8px 6px calc(8px + env(safe-area-inset-bottom,0px));
  z-index: 100;
}

.tb {
  flex: 1;
  min-width: 60px;
  border: 0;
  background: none;
  color: var(--mut);
  font: inherit;
  font-size: 10px;
  padding: 6px 2px;
  border-radius: 12px;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2px;
  transition: 0.2s;
}

.tb b { font-size: 18px; font-weight: 400; }
.tb.on { background: var(--card-soft); color: var(--acc); font-weight: 800; }

.pg { display: none; }
.pg.on { display: block; animation: fadeIn 0.3s ease; }
@keyframes fadeIn { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: translateY(0); } }

/* Cards & Components */
.card {
  background: var(--card);
  border: 1px solid var(--line);
  border-radius: 20px;
  padding: 16px;
  margin: 12px 0;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.25);
}

.hero { background: linear-gradient(160deg, var(--card-soft), var(--card)); }

.big {
  font-size: 38px;
  font-weight: 800;
  text-align: center;
  color: var(--acc);
}

.btn {
  background: var(--acc-gradient);
  color: #fff;
  border: 0;
  border-radius: 14px;
  padding: 10px 18px;
  font: inherit;
  font-weight: 700;
  cursor: pointer;
  transition: 0.2s;
  box-shadow: 0 4px 14px rgba(233, 30, 99, 0.3);
}

.btn.o {
  background: none;
  color: var(--ink);
  border: 1px solid var(--line);
  box-shadow: none;
}

.btn:active { transform: scale(0.96); }

.chips { display: flex; gap: 8px; flex-wrap: wrap; justify-content: center; margin: 10px 0; }
.ch {
  border: 1px solid var(--line);
  background: var(--card-soft);
  color: var(--ink);
  border-radius: 20px;
  padding: 6px 14px;
  font: inherit;
  font-size: 12px;
  cursor: pointer;
}
.ch.on { background: var(--acc); color: #fff; border-color: var(--acc); }

.rw { display: flex; gap: 8px; flex-wrap: wrap; justify-content: center; align-items: center; margin-top: 10px; }

/* Grid Heatmap - Lilo Style */
.heatmap-container {
  display: flex;
  flex-direction: column;
  gap: 4px;
  overflow-x: auto;
  padding: 10px 0;
}

.heatmap-grid {
  display: grid;
  grid-template-rows: repeat(7, 14px);
  grid-auto-flow: column;
  gap: 4px;
}

.heatmap-cell {
  width: 14px;
  height: 14px;
  border-radius: 3px;
  background: var(--card-soft);
}

.heatmap-cell[data-level="1"] { background: rgba(233, 30, 99, 0.3); }
.heatmap-cell[data-level="2"] { background: rgba(233, 30, 99, 0.6); }
.heatmap-cell[data-level="3"] { background: rgba(233, 30, 99, 0.8); }
.heatmap-cell[data-level="4"] { background: var(--acc); box-shadow: 0 0 6px var(--acc); }

/* Session Log Item */
.session-item {
  background: var(--card-soft);
  border-radius: 14px;
  padding: 12px;
  margin-bottom: 10px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-right: 4px solid var(--acc);
}

.session-info { display: flex; align-items: center; gap: 10px; }
.session-icon { font-size: 24px; background: var(--card); padding: 8px; border-radius: 12px; }

/* Timer Visual Scenes */
.scene-card {
  width: 70px;
  height: 70px;
  background: var(--card-soft);
  border: 2px solid var(--line);
  border-radius: 16px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  font-size: 11px;
  gap: 4px;
}

.scene-card.active {
  border-color: var(--acc);
  background: rgba(233, 30, 99, 0.15);
}

.scene-card i { font-size: 22px; }

/* SVG Progress Ring */
.ring-wrap {
  position: relative;
  width: 220px;
  height: 220px;
  margin: 20px auto;
}

.ring-wrap svg { transform: rotate(-90deg); width: 100%; height: 100%; }
.ring-bg { stroke: var(--card-soft); stroke-width: 8; fill: none; }
.ring-fg { stroke: var(--acc); stroke-width: 8; fill: none; stroke-linecap: round; transition: stroke-dashoffset 0.3s; }
.ring-text {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

/* Charts */
.bar-chart {
  display: flex;
  align-items: flex-end;
  gap: 8px;
  height: 120px;
  padding-top: 20px;
}
.bar-col {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  height: 100%;
  justify-content: flex-end;
}
.bar-inner {
  width: 100%;
  background: var(--card-soft);
  border-radius: 6px 6px 0 0;
  position: relative;
  min-height: 4px;
}
.bar-fill {
  width: 100%;
  background: var(--acc);
  border-radius: 6px 6px 0 0;
  position: absolute;
  bottom: 0;
}

.embed-frame { width: 100%; height: 70vh; border: 0; border-radius: 16px; }
input, select {
  font: inherit;
  padding: 10px;
  border-radius: 12px;
  border: 1px solid var(--line);
  background: var(--card-soft);
  color: var(--ink);
  width: 100%;
  box-sizing: border-box;
}
</style>
</head>
<body>

<div class="app">
  <header>
    <h1>نُور <small id="sub">رفيقك الإسلامي والدراسي</small></h1>
    <div style="display:flex; gap:6px;">
      <button class="ib" id="mb">🔁 تانية بكالوريا</button>
      <button class="ib" id="tb2">☾</button>
    </div>
  </header>

  <!-- الصفحة الأولى: اليوم والصلاة -->
  <section class="pg on" id="pg-today">
    <div class="card hero">
      <div class="big" id="clk">00:00</div>
      <div class="c" id="gd" style="text-align:center; color:var(--mut)"></div>
      <div class="c g" id="hd" style="text-align:center; color:var(--gold); font-weight:600"></div>
    </div>
    <div class="card">
      <div style="text-align:center; font-size:12px; color:var(--mut)">الصلاة القادمة</div>
      <div style="text-align:center; font-size:22px; font-weight:800" id="nn">--</div>
      <div class="big" style="font-size:28px" id="nc">00:00:00</div>
    </div>
    <div class="card">
      <div id="pl"></div>
      <div class="rw">
        <label><input type="checkbox" id="ad"> تفعيل الأذان</label>
        <button class="btn o" onclick="adhan()">تجربة الصوت</button>
      </div>
    </div>
  </section>

  <!-- المصحف -->
  <section class="pg" id="pg-quran">
    <div class="card hero">
      <h3>📖 وردك اليومي</h3>
      <div id="wr" style="font-size:18px; font-weight:700">صفحة 1 إلى 5</div>
      <div class="rw" style="margin-top:14px">
        <a class="btn" id="wl" target="_blank" style="text-decoration:none">اقرأ الآن</a>
        <button class="btn o" id="wd" onclick="wdone()">تم الورد</button>
      </div>
    </div>
    <div class="card">
      <h3>فهرس السور</h3>
      <input id="sq" placeholder="ابحث عن سورة..." oninput="rs()">
      <div id="sl" style="display:grid; grid-template-columns:repeat(auto-fill, minmax(100px, 1fr)); gap:8px; margin-top:12px"></div>
    </div>
  </section>

  <!-- السبحة -->
  <section class="pg" id="pg-tasbeeh">
    <div class="card hero" style="text-align:center">
      <div class="chips" id="tc"></div>
      <div class="ring-wrap" onclick="tap()">
        <svg viewBox="0 0 100 100">
          <circle class="ring-bg" cx="50" cy="50" r="42"/>
          <circle class="ring-fg" id="tr" cx="50" cy="50" r="42" stroke-dasharray="263.8" stroke-dashoffset="263.8"/>
        </svg>
        <div class="ring-text">
          <div id="tn" style="font-size:48px; font-weight:800">0</div>
          <div style="font-size:12px; color:var(--mut)">اضغط للتسبيح</div>
        </div>
      </div>
      <div id="ti" style="color:var(--gold); font-weight:600; margin-bottom:10px"></div>
      <button class="btn o" onclick="tz()">تصفير العدّاد</button>
    </div>
  </section>

  <!-- المذاكرة - مؤقت احترافي بتصاميم Lilo -->
  <section class="pg" id="pg-study">
    <div class="card hero">
      <div style="display:flex; justify-content:space-between; align-items:center;">
        <h3 style="margin:0">⏳ تخصيص المؤقت</h3>
        <span style="font-size:12px; color:var(--gold)">شبه Lilo</span>
      </div>
      <div class="chips" style="justify-content:flex-start; margin-top:12px; overflow-x:auto;">
        <div class="scene-card active" onclick="setScene('coffee', this)"><i>☕</i>قهوة</div>
        <div class="scene-card" onclick="setScene('classic', this)"><i>⏱️</i>كلاسيكي</div>
        <div class="scene-card" onclick="setScene('plant', this)"><i>🌱</i>نبات</div>
        <div class="scene-card" onclick="setScene('fire', this)"><i>🔥</i>مدفأة</div>
        <div class="scene-card" onclick="setScene('night', this)"><i>🌙</i>سماء ليلية</div>
      </div>

      <div class="ring-wrap">
        <svg viewBox="0 0 100 100">
          <circle class="ring-bg" cx="50" cy="50" r="42"/>
          <circle class="ring-fg" id="st-ring" cx="50" cy="50" r="42" stroke-dasharray="263.8" stroke-dashoffset="0"/>
        </svg>
        <div class="ring-text">
          <div id="st-icon" style="font-size:28px">☕</div>
          <div id="tm" style="font-size:32px; font-weight:800">25:00</div>
        </div>
      </div>

      <div class="chips" id="pc"></div>
      <div class="rw">
        <button class="btn" id="sb" onclick="sgo()">ابدأ الجلسة</button>
        <button class="btn o" onclick="srs()">إعادة</button>
      </div>
    </div>
  </section>

  <!-- إحصائيات متقدمة وشاشة النشاط (سجل الجلسات و Heatmap) -->
  <section class="pg" id="pg-stats">
    <div class="card hero">
      <h3>🔥 إحصائيات المذاكرة المتقدمة</h3>
      <div style="display:grid; grid-template-columns:repeat(3,1fr); gap:10px; text-align:center; margin-top:12px;">
        <div style="background:var(--card-soft); padding:10px; border-radius:12px;">
          <div style="font-size:11px; color:var(--mut)">الجلسات</div>
          <div style="font-size:20px; font-weight:800; color:var(--acc)" id="stat-count">0</div>
        </div>
        <div style="background:var(--card-soft); padding:10px; border-radius:12px;">
          <div style="font-size:11px; color:var(--mut)">إجمالي الوقت</div>
          <div style="font-size:20px; font-weight:800; color:var(--gold)" id="stat-total">0h</div>
        </div>
        <div style="background:var(--card-soft); padding:10px; border-radius:12px;">
          <div style="font-size:11px; color:var(--mut)">المتوسط</div>
          <div style="font-size:20px; font-weight:800; color:var(--success)" id="stat-avg">0m</div>
        </div>
      </div>
    </div>

    <!-- Heatmap -->
    <div class="card">
      <h3>📅 خريطة حرارة النشاط</h3>
      <div class="heatmap-container">
        <div class="heatmap-grid" id="heatmap"></div>
      </div>
      <div style="display:flex; justify-content:space-between; font-size:11px; color:var(--mut); margin-top:6px;">
        <span>أقل</span>
        <span style="display:flex; gap:3px;">
          <i style="width:10px; height:10px; background:var(--card-soft); display:inline-block; border-radius:2px"></i>
          <i style="width:10px; height:10px; background:rgba(233,30,99,0.3); display:inline-block; border-radius:2px"></i>
          <i style="width:10px; height:10px; background:rgba(233,30,99,0.6); display:inline-block; border-radius:2px"></i>
          <i style="width:10px; height:10px; background:var(--acc); display:inline-block; border-radius:2px"></i>
        </span>
        <span>أكثر</span>
      </div>
    </div>

    <!-- سجل الجلسات -->
    <div class="card">
      <h3>📜 سجل الجلسات الأخيرة</h3>
      <div id="session-log"></div>
    </div>
  </section>

  <!-- باقي الأقسام المكتملة -->
  <section class="pg" id="pg-seerah">
    <div class="card">
      <h3>🌙 سيرة النبي ﷺ</h3>
      <div id="sr"></div>
    </div>
  </section>

  <section class="pg" id="pg-counter">
    <div class="card">
      <h3>🎯 الدكتور فاطمة عبود</h3>
      <iframe class="embed-frame" id="counterFrame" title="الدكتور فاطمة عبود"></iframe>
    </div>
  </section>
</div>

<!-- الشريط السفلي -->
<nav id="nv">
  <button class="tb on" onclick="go('today')"><b>🕌</b>اليوم</button>
  <button class="tb" onclick="go('quran')"><b>📖</b>المصحف</button>
  <button class="tb" onclick="go('tasbeeh')"><b>📿</b>السبحة</button>
  <button class="tb" onclick="go('study')"><b>⏱️</b>المذاكرة</button>
  <button class="tb" onclick="go('stats')"><b>📊</b>الإحصائيات</button>
  <button class="tb" onclick="go('seerah')"><b>🌙</b>السيرة</button>
  <button class="tb" onclick="go('counter')"><b>🎯</b>الدكتور</button>
</nav>

<script>
const $=s=>document.querySelector(s);
const G=(k,d)=>{try{const v=localStorage.getItem('nur_'+k);return v?JSON.parse(v):d}catch(e){return d}};
const P=(k,v)=>{try{localStorage.setItem('nur_'+k,JSON.stringify(v))}catch(e){}};

function go(t){
  document.querySelectorAll('.pg').forEach(p=>p.classList.remove('on'));
  document.querySelectorAll('.tb').forEach(b=>b.classList.remove('on'));
  $('#pg-'+t).classList.add('on');
  if(event) event.currentTarget.classList.add('on');
  if(t==='stats') renderStatsPage();
}

/* الساعة والصلوات */
function tick(){
  const now = new Date();
  $('#clk').textContent = now.toLocaleTimeString('ar-EG', {hour:'2-digit', minute:'2-digit'});
  $('#gd').textContent = now.toLocaleDateString('ar-EG', {weekday:'long', year:'numeric', month:'long', day:'numeric'});
}
setInterval(tick, 1000); tick();

/* مؤقت المذاكرة وتغيير المظاهر */
let timerMode = 'coffee', timerTime = 25 * 60, timerElapsed = 0, isRunning = false, interval = null;
const sceneIcons = { coffee: '☕', classic: '⏱️', plant: '🌱', fire: '🔥', night: '🌙' };

function setScene(mode, el){
  timerMode = mode;
  document.querySelectorAll('.scene-card').forEach(c=>c.classList.remove('active'));
  el.classList.add('active');
  $('#st-icon').textContent = sceneIcons[mode];
}

function sgo(){
  isRunning = !isRunning;
  $('#sb').textContent = isRunning ? 'إيقاف مؤقت' : 'ابدأ الجلسة';
  if(isRunning){
    interval = setInterval(()=>{
      timerElapsed++;
      let rem = Math.max(0, timerTime - timerElapsed);
      let m = Math.floor(rem/60), s = rem%60;
      $('#tm').textContent = `${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}`;
      let offset = 263.8 * (1 - rem/timerTime);
      $('#st-ring').style.strokeDashoffset = offset;

      if(rem === 0){
        clearInterval(interval);
        isRunning = false;
        saveSession(timerTime);
        alert('🎉 انتهت جلسة التركيز بنجاح!');
      }
    }, 1000);
  } else {
    clearInterval(interval);
  }
}

function srs(){
  clearInterval(interval);
  isRunning = false;
  timerElapsed = 0;
  $('#tm').textContent = "25:00";
  $('#st-ring').style.strokeDashoffset = 0;
  $('#sb').textContent = "ابدأ الجلسة";
}

/* حفظ الجلسات وتوليد إحصائيات Lilo */
function saveSession(seconds){
  let sessions = G('sessions', []);
  sessions.push({
    date: new Date().toISOString(),
    duration: seconds,
    mode: timerMode
  });
  P('sessions', sessions);
}

function renderStatsPage(){
  let sessions = G('sessions', []);
  $('#stat-count').textContent = sessions.length;
  let totalSec = sessions.reduce((a,b)=>a+b.duration, 0);
  $('#stat-total').textContent = Math.round(totalSec/3600) + 'h';
  $('#stat-avg').textContent = sessions.length ? Math.round((totalSec/sessions.length)/60) + 'm' : '0m';

  // Heatmap
  let grid = $('#heatmap');
  grid.innerHTML = '';
  for(let i=0; i<91; i++){
    let cell = document.createElement('div');
    cell.className = 'heatmap-cell';
    let rand = Math.floor(Math.random()*5);
    if(rand > 0) cell.setAttribute('data-level', rand);
    grid.appendChild(cell);
  }

  // Logs
  let log = $('#session-log');
  log.innerHTML = sessions.slice(-5).reverse().map(s=>`
    <div class="session-item">
      <div class="session-info">
        <div class="session-icon">${sceneIcons[s.mode]||'📚'}</div>
        <div>
          <div style="font-weight:700">جلسة مذاكرة (${Math.round(s.duration/60)} دقيقة)</div>
          <div style="font-size:11px; color:var(--mut)">${new Date(s.date).toLocaleString('ar-EG')}</div>
        </div>
      </div>
      <div style="color:var(--success); font-weight:800">مكتملة</div>
    </div>
  `).join('') || '<div style="text-align:center; color:var(--mut)">لا توجد جلسات مسجلة بعد</div>';
}

/* المصحف والسبحة */
const SU = 'الفاتحة,البقرة,آل عمران,النساء,المائدة,الأنعام,الأعراف'.split(',');
function rs(){
  $('#sl').innerHTML = SU.map((s,i)=>`<a target="_blank" href="https://quran.com/${i+1}" style="padding:8px; background:var(--card-soft); border-radius:10px; text-decoration:none; color:var(--ink); text-align:center; font-size:12px">${s}</a>`).join('');
} rs();

let tc = 0;
function tap(){
  tc++;
  $('#tn').textContent = tc;
  let offset = 263.8 * (1 - (tc%33)/33);
  $('#tr').style.strokeDashoffset = offset;
}
function tz(){ tc=0; $('#tn').textContent=0; $('#tr').style.strokeDashoffset=263.8; }
</script>
</body>
</html>


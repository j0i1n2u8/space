<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>케플러 외계행성 탐지 기댓값 계산기 · λ = np</title>
<link rel="preconnect" href="https://cdn.jsdelivr.net">
<link href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/variable/pretendardvariable-dynamic-subset.min.css" rel="stylesheet">
<style>
:root{
  --bg:#f7f7f8;          /* 페이지 배경 */
  --card:#ffffff;        /* 카드 표면 */
  --field:#f3f4f6;       /* 입력 배경 */
  --text:#1f2328;        /* 본문 텍스트 */
  --accent:#3056d3;      /* 단일 포인트 컬러 */
  --accent-dark:#1e3a8a; /* 최빈값 강조 */
  --dim:#6b7280;         /* 보조 텍스트 */
  --line:#e5e7eb;
}
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  font-family:"Pretendard Variable",Pretendard,-apple-system,sans-serif;
  background:var(--bg);
  color:var(--text);
  line-height:1.6;
  min-height:100vh;
}
.mono{font-variant-numeric:tabular-nums;font-feature-settings:"tnum"}

/* ── 헤더 ───────────────────────── */
header{
  padding:56px 24px 40px;
  border-bottom:1px solid var(--line);
  background:var(--card);
}
.header-inner{max-width:880px;margin:0 auto;}
.eyebrow{
  font-size:12px;letter-spacing:.22em;color:var(--accent);
  text-transform:uppercase;margin-bottom:14px;font-weight:600;
}
h1{
  font-size:clamp(24px,4.5vw,38px);
  font-weight:800;letter-spacing:-.02em;line-height:1.25;
}
h1 .g{color:var(--accent)}
.sub{margin-top:12px;color:var(--dim);font-size:15px;max-width:620px}
.formula-chip{
  display:inline-flex;align-items:baseline;gap:10px;
  margin-top:20px;padding:10px 18px;
  background:rgba(48,86,211,.06);
  border:1px solid rgba(48,86,211,.25);
  border-radius:999px;font-size:15px;
}
.formula-chip b{color:var(--accent);font-size:18px}

/* ── 레이아웃 ───────────────────────── */
main{max-width:880px;margin:0 auto;padding:32px 24px 80px;display:grid;gap:28px}
.card{
  background:var(--card);
  border:1px solid var(--line);
  border-radius:16px;
  padding:26px 28px;
}
.card h2{
  font-size:13px;letter-spacing:.16em;color:var(--accent);
  text-transform:uppercase;font-weight:700;margin-bottom:18px;
  display:flex;align-items:center;gap:8px;
}
.card h2::before{content:"";width:8px;height:8px;border-radius:50%;background:var(--accent)}

/* 입력 */
.controls{display:grid;gap:22px}
.control label{display:flex;justify-content:space-between;align-items:baseline;font-size:14px;color:var(--dim);margin-bottom:8px}
.control label output{font-size:17px;font-weight:700;color:var(--text)}
input[type=range]{
  width:100%;height:6px;appearance:none;-webkit-appearance:none;
  background:linear-gradient(90deg,var(--accent) var(--fill,50%),var(--line) var(--fill,50%));
  border-radius:3px;outline:none;cursor:pointer;
}
input[type=range]::-webkit-slider-thumb{
  appearance:none;-webkit-appearance:none;width:20px;height:20px;border-radius:50%;
  background:#fff;border:3px solid var(--accent);cursor:grab;
}
input[type=range]:focus-visible::-webkit-slider-thumb{outline:2px solid var(--accent-dark);outline-offset:2px}
.p-row{display:flex;gap:10px;align-items:center;flex-wrap:wrap}
.p-row input[type=number]{
  width:110px;padding:9px 12px;background:var(--field);
  border:1px solid var(--line);border-radius:8px;color:var(--text);
  font-size:15px;font-family:inherit;
}
.p-row input[type=number]:focus-visible{outline:2px solid var(--accent);outline-offset:1px}
.p-row .slash{color:var(--dim);font-size:18px}
.p-hint{font-size:12.5px;color:var(--dim);margin-top:6px}
.preset{
  margin-top:4px;background:none;border:1px solid var(--line);color:var(--accent);
  padding:6px 14px;border-radius:999px;font-size:12.5px;cursor:pointer;font-family:inherit;
  transition:border-color .15s;
}
.preset:hover{border-color:var(--accent)}

/* 결과 수치 */
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:14px}
.stat{
  background:var(--field);border-radius:12px;padding:16px 18px;
  border:1px solid var(--line);
}
.stat.hero{border-color:rgba(48,86,211,.4);background:rgba(48,86,211,.05)}
.stat .k{font-size:12px;color:var(--dim);margin-bottom:6px}
.stat .v{font-size:26px;font-weight:800;letter-spacing:-.01em}
.stat.hero .v{color:var(--accent)}
.stat .d{font-size:12px;color:var(--dim);margin-top:4px}

/* 차트 */
.chart-wrap{position:relative}
#chart{width:100%;height:auto;display:block}
.legend{display:flex;gap:18px;font-size:12.5px;color:var(--dim);margin-top:10px;flex-wrap:wrap}
.legend span{display:inline-flex;align-items:center;gap:6px}
.dot{width:10px;height:10px;border-radius:3px;display:inline-block}
.dot.c{background:var(--accent);opacity:.35}
.dot.g{background:var(--accent-dark)}

/* 표 */
table{width:100%;border-collapse:collapse;font-size:14px}
th,td{padding:9px 12px;text-align:right;border-bottom:1px solid var(--line)}
th{color:var(--dim);font-weight:600;font-size:12.5px;letter-spacing:.05em}
th:first-child,td:first-child{text-align:left}
tr.is-mode td{color:var(--accent-dark);font-weight:700}
tr.is-mode td:first-child::after{content:" ★";font-size:11px}
.note{font-size:12.5px;color:var(--dim);margin-top:12px}

/* 유도 요약 */
details{border:1px solid var(--line);border-radius:12px;background:var(--field)}
summary{padding:14px 18px;cursor:pointer;font-size:14px;font-weight:600;color:var(--accent);list-style:none}
summary::before{content:"▸ ";transition:transform .2s}
details[open] summary::before{content:"▾ "}
.deriv{padding:0 18px 18px;font-size:14px;color:var(--dim)}
.deriv .eq{
  display:block;text-align:center;color:var(--text);font-size:16px;
  margin:12px 0;font-style:italic;
}
footer{max-width:880px;margin:0 auto;padding:0 24px 48px;font-size:12.5px;color:var(--dim)}
@media (max-width:560px){.card{padding:20px 18px}}
</style>
</head>
<body>

<header>
<div class="header-inner">
  <div class="eyebrow">확률과 통계 융합 탐구 · 추후 활동</div>
  <h1>관측 별 수에 따른 <span class="g">외계 지구형 행성 탐지 기댓값</span> 계산기</h1>
  <p class="sub">이항분포의 극한으로 유도한 포아송 분포에서 λ = np가 관측 별 수 n에 비례한다는 성질을 이용해, 망원경이 몇 개의 별을 관측하면 지구형 행성을 평균 몇 개 탐지할지 예측합니다.</p>
  <div class="formula-chip mono">λ = np, &nbsp; P(X=k) = <b>λ<sup>k</sup>e<sup>−λ</sup> / k!</b></div>
</div>
</header>

<main>

<section class="card">
  <h2>관측 조건 입력</h2>
  <div class="controls">
    <div class="control">
      <label for="nRange">관측 별 수 n <output id="nOut" class="mono">150,000</output></label>
      <input type="range" id="nRange" min="10000" max="1000000" step="5000" value="150000" aria-describedby="nHint">
      <div class="p-hint" id="nHint">케플러 망원경의 실제 관측 규모는 약 150,000개였습니다.</div>
    </div>
    <div class="control">
      <label for="pNum">별 1개당 탐지 확률 p</label>
      <div class="p-row mono">
        <span>p =</span>
        <input type="number" id="pNum" value="10" min="1" step="1" aria-label="분자">
        <span class="slash">/</span>
        <input type="number" id="pDen" value="150000" min="1" step="1000" aria-label="분모">
        <span id="pVal" style="color:var(--dim);font-size:13px"></span>
      </div>
      <div class="p-hint">탐구 보고서와 동일하게 p = 10/150,000 ≈ 6.67×10⁻⁵가 기본값입니다.</div>
      <button class="preset" id="resetBtn">케플러 실제 조건으로 되돌리기</button>
    </div>
  </div>
</section>

<section class="card">
  <h2>포아송 모델 예측</h2>
  <div class="stats">
    <div class="stat hero">
      <div class="k">기댓값 λ = np</div>
      <div class="v mono" id="lambdaOut">10.00</div>
      <div class="d">평균 탐지 행성 수</div>
    </div>
    <div class="stat">
      <div class="k">최빈값 (가장 유력한 탐지 수)</div>
      <div class="v mono" id="modeOut">10</div>
      <div class="d" id="modeP">P(X=10) = 12.5%</div>
    </div>
    <div class="stat">
      <div class="k">하나도 못 찾을 확률 P(X=0)</div>
      <div class="v mono" id="zeroOut">0.005%</div>
      <div class="d">e<sup>−λ</sup></div>
    </div>
    <div class="stat">
      <div class="k" id="rangeLabel">5 ≤ X ≤ 15일 확률</div>
      <div class="v mono" id="rangeOut">92.2%</div>
      <div class="d">λ±5 구간 누적 확률</div>
    </div>
  </div>
</section>

<section class="card">
  <h2>탐지 횟수 확률분포 P(X = k)</h2>
  <div class="chart-wrap">
    <svg id="chart" viewBox="0 0 800 340" role="img" aria-label="포아송 분포 확률 막대그래프"></svg>
  </div>
  <div class="legend">
    <span><span class="dot c"></span>P(X=k)</span>
    <span><span class="dot g"></span>최빈값 k*</span>
    <span id="shapeNote"></span>
  </div>
</section>

<section class="card">
  <h2>주요 k값 확률표</h2>
  <table class="mono" id="probTable" aria-live="polite">
    <thead><tr><th>탐지 횟수 k</th><th>P(X=k)</th><th>누적 P(X≤k)</th><th>비고</th></tr></thead>
    <tbody></tbody>
  </table>
  <p class="note">λ가 커지면 분포의 봉우리(최빈값)가 오른쪽으로 이동합니다 — 관측 별 수 n을 늘리면 기대 탐지 수가 선형으로 증가한다는 보고서의 결론을 그래프로 직접 확인해 보세요.</p>
</section>

<section class="card">
  <h2>모델 요약</h2>
  <details>
    <summary>이 계산기가 사용하는 수학 (탐구 보고서 요약)</summary>
    <div class="deriv">
      <p>이항분포 B(n, p)에서 λ = np를 고정하고 n→∞, p→0의 극한을 취하면 세 인수가 각각 1, 1, λ<sup>k</sup>e<sup>−λ</sup>/k!로 수렴하여 포아송 분포를 얻습니다.</p>
      <span class="eq mono">P(X=k) = λ<sup>k</sup> e<sup>−λ</sup> / k!</span>
      <p>이 계산기는 k!이 커질 때의 오버플로를 피하기 위해 로그 스케일로 계산합니다: ln P = k·ln λ − λ − ln k!. 최빈값은 λ가 정수가 아니면 ⌊λ⌋, 정수이면 λ−1과 λ 두 개입니다.</p>
    </div>
  </details>
</section>

</main>

<footer>중앙고등학교 30221 박진우 · 3학년 1학기 확률과 통계 융합 탐구 「이항분포의 극한으로 유도한 포아송 분포를 이용한 케플러 망원경의 외계 지구형 행성 탐지 모델링」 추후 활동 구현</footer>

<script>
(function(){
"use strict";

/* ── 수학 ── */
// ln k! (정확 누적)
const lnFactCache = [0];
function lnFact(k){
  for(let i=lnFactCache.length;i<=k;i++) lnFactCache[i]=lnFactCache[i-1]+Math.log(i);
  return lnFactCache[k];
}
function poissonPMF(lambda, k){
  if(lambda<=0) return k===0?1:0;
  return Math.exp(k*Math.log(lambda) - lambda - lnFact(k));
}

/* ── 요소 ── */
const nRange = document.getElementById('nRange');
const nOut = document.getElementById('nOut');
const pNum = document.getElementById('pNum');
const pDen = document.getElementById('pDen');
const pVal = document.getElementById('pVal');
const lambdaOut = document.getElementById('lambdaOut');
const modeOut = document.getElementById('modeOut');
const modeP = document.getElementById('modeP');
const zeroOut = document.getElementById('zeroOut');
const rangeOut = document.getElementById('rangeOut');
const rangeLabel = document.getElementById('rangeLabel');
const shapeNote = document.getElementById('shapeNote');
const chart = document.getElementById('chart');
const tbody = document.querySelector('#probTable tbody');
const resetBtn = document.getElementById('resetBtn');

const fmt = new Intl.NumberFormat('ko-KR');
function pct(x, digits){
  if(x===0) return '0%';
  if(x < 0.00001) return x.toExponential(2);
  return (x*100).toFixed(digits!==undefined?digits:(x<0.001?4:x<0.01?3:1)) + '%';
}

function update(){
  const n = +nRange.value;
  const num = Math.max(1, +pNum.value || 1);
  const den = Math.max(1, +pDen.value || 1);
  const p = num/den;
  const lambda = n*p;

  nRange.style.setProperty('--fill', ((n - nRange.min)/(nRange.max - nRange.min)*100)+'%');
  nOut.textContent = fmt.format(n);
  pVal.textContent = '≈ ' + p.toExponential(2);
  lambdaOut.textContent = lambda >= 1000 ? fmt.format(Math.round(lambda)) : lambda.toFixed(2);

  // 최빈값
  const isInt = Number.isInteger(lambda);
  const mode = isInt ? lambda : Math.floor(lambda);
  modeOut.textContent = isInt && lambda>0 ? (lambda-1)+', '+lambda : String(mode);
  modeP.textContent = 'P(X='+mode+') = ' + pct(poissonPMF(lambda, mode));

  zeroOut.textContent = pct(Math.exp(-lambda));

  // λ±5 구간 (또는 λ가 크면 ±2σ)
  const sd = Math.sqrt(lambda);
  const lo = Math.max(0, Math.round(lambda - 2*sd));
  const hi = Math.round(lambda + 2*sd);
  let cum = 0;
  for(let k=lo;k<=hi;k++) cum += poissonPMF(lambda,k);
  rangeLabel.innerHTML = lo+' ≤ X ≤ '+hi+'일 확률';
  rangeOut.textContent = pct(cum,1);
  document.querySelector('#rangeOut + .d').textContent = 'λ±2√λ (약 ±2σ) 구간 누적 확률';

  drawChart(lambda, mode);
  fillTable(lambda, mode);

  shapeNote.textContent = lambda >= 15
    ? 'λ가 커지며 분포가 정규분포에 가까운 종 모양이 됩니다'
    : 'k = '+mode+' 근처에서 봉우리를 이루는 전형적 포아송 형태입니다';
}

function drawChart(lambda, mode){
  const W=800, H=340, padL=52, padB=42, padT=26, padR=16;
  const sd = Math.sqrt(Math.max(lambda,1));
  const kMin = Math.max(0, Math.floor(lambda - 4*sd));
  const kMax = Math.ceil(lambda + 4*sd) + 1;
  const ks = [];
  for(let k=kMin;k<=kMax;k++) ks.push(k);
  const probs = ks.map(k=>poissonPMF(lambda,k));
  const maxP = Math.max(...probs, 1e-12);

  const plotW = W-padL-padR, plotH = H-padT-padB;
  const bw = Math.min(plotW/ks.length*0.72, 46);
  const xOf = i => padL + (i+0.5)*plotW/ks.length;
  const yOf = pr => padT + plotH*(1 - pr/maxP);

  let svg = '';
  // y축 그리드 (4단계)
  for(let g=0;g<=4;g++){
    const pr = maxP*g/4, y = yOf(pr);
    svg += `<line x1="${padL}" y1="${y}" x2="${W-padR}" y2="${y}" stroke="#e5e7eb" stroke-width="1" ${g>0?'stroke-dasharray="3 4"':''}/>`;
    svg += `<text x="${padL-8}" y="${y+4}" text-anchor="end" fill="#9ca3af" font-size="11" class="mono">${(pr*100).toFixed(1)}%</text>`;
  }
  // 막대
  const tickEvery = Math.max(1, Math.ceil(ks.length/16));
  ks.forEach((k,i)=>{
    const isMode = (k===mode) || (Number.isInteger(lambda) && k===lambda-1);
    const x = xOf(i)-bw/2, y = yOf(probs[i]), h = padT+plotH-y;
    svg += `<rect x="${x}" y="${y}" width="${bw}" height="${Math.max(h,0.5)}" rx="3"
      fill="${isMode?'#1e3a8a':'#3056d3'}" opacity="${isMode?1:0.35}"/>`;
    if(isMode){
      svg += `<text x="${xOf(i)}" y="${y-8}" text-anchor="middle" fill="#1e3a8a" font-size="13">★</text>`;
    }
    if(i%tickEvery===0){
      svg += `<text x="${xOf(i)}" y="${H-padB+18}" text-anchor="middle" fill="#9ca3af" font-size="11" class="mono">${k}</text>`;
    }
  });
  // λ 위치 세로선
  const li = lambda - kMin;
  if(li>=0 && li<=ks.length){
    const lx = padL + (li+0.5)*plotW/ks.length;
    svg += `<line x1="${lx}" y1="${padT}" x2="${lx}" y2="${padT+plotH}" stroke="#6b7280" stroke-width="1.5" stroke-dasharray="5 4"/>`;
    svg += `<text x="${lx+6}" y="${padT+14}" fill="#6b7280" font-size="12" class="mono">λ=${lambda>=100?Math.round(lambda):lambda.toFixed(1)}</text>`;
  }
  svg += `<text x="${W/2}" y="${H-6}" text-anchor="middle" fill="#9ca3af" font-size="12">탐지 횟수 k</text>`;
  chart.innerHTML = svg;
}

function fillTable(lambda, mode){
  // 대표 k값: 0, mode±5, mode±2, mode
  const set = new Set([0, Math.max(0,mode-5), Math.max(0,mode-2), mode, mode+2, mode+5]);
  const ks = [...set].sort((a,b)=>a-b);
  let rows = '';
  for(const k of ks){
    const pmf = poissonPMF(lambda,k);
    let cdf = 0;
    for(let j=0;j<=k;j++) cdf += poissonPMF(lambda,j);
    let remark = '';
    if(k===0) remark = '하나도 못 찾을 확률';
    else if(k===mode) remark = '최빈값';
    rows += `<tr class="${k===mode?'is-mode':''}"><td>${k}</td><td>${pct(pmf)}</td><td>${pct(Math.min(cdf,1),1)}</td><td>${remark}</td></tr>`;
  }
  tbody.innerHTML = rows;
}

nRange.addEventListener('input', update);
pNum.addEventListener('input', update);
pDen.addEventListener('input', update);
resetBtn.addEventListener('click', ()=>{
  nRange.value = 150000; pNum.value = 10; pDen.value = 150000; update();
});
update();
})();
</script>
</body>
</html>

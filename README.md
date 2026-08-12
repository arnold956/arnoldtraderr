[tredakit-pro (1).html](https://github.com/user-attachments/files/30993160/tredakit-pro.1.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tredakit Pro — Trading Simulator</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#0E1320;
  --surface:#161C2C;
  --surface-2:#1D2438;
  --surface-3:#252D45;
  --border:#2A3350;
  --text:#E9ECF5;
  --text-dim:#8990AC;
  --text-faint:#5C6485;
  --brass:#C9A227;
  --brass-dim:#8A6E1C;
  --jade:#4FBF8B;
  --jade-dim:#2E8A62;
  --coral:#E2604F;
  --coral-dim:#A8402F;
  --blue:#5B8DEF;
  --radius:10px;
  --font-ui:'Space Grotesk',system-ui,sans-serif;
  --font-mono:'JetBrains Mono',ui-monospace,monospace;
}
*{box-sizing:border-box;margin:0;padding:0}
body{
  background:var(--bg);
  color:var(--text);
  font-family:var(--font-ui);
  min-height:100vh;
  padding-bottom:40px;
}
.mono{font-family:var(--font-mono)}
.up{color:var(--jade)}
.down{color:var(--coral)}
/* Ticker */
#ticker-wrap{
  background:var(--surface);
  border-bottom:1px solid var(--border);
  overflow:hidden;
  white-space:nowrap;
  padding:8px 0;
}
#ticker{
  display:inline-block;
  animation:scroll-left 28s linear infinite;
}
@keyframes scroll-left{
  from{transform:translateX(0)}
  to{transform:translateX(-50%)}
}
.tick-item{
  display:inline-flex;
  gap:8px;
  align-items:baseline;
  padding:0 24px;
  font-family:var(--font-mono);
  font-size:13px;
}
.tick-item .sym{color:var(--text-dim);font-weight:500}
/* Header */
header{
  display:flex;
  align-items:center;
  justify-content:space-between;
  padding:18px 28px;
  border-bottom:1px solid var(--border);
  flex-wrap:wrap;
  gap:12px;
}
.brand{display:flex;align-items:center;gap:10px}
.brand .mark{
  width:34px;height:34px;border-radius:8px;
  background:linear-gradient(135deg,var(--brass),var(--brass-dim));
  display:flex;align-items:center;justify-content:center;
  font-weight:700;color:#14100A;font-size:15px;
}
.brand .name{font-weight:600;font-size:17px;letter-spacing:.2px}
.brand .name span{color:var(--text-faint);font-weight:400;font-size:12px;display:block;margin-top:-2px}
.hdr-right{display:flex;align-items:center;gap:14px}
.balance-box{
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:var(--radius);
  padding:8px 16px;
  text-align:right;
}
.balance-box .lbl{font-size:11px;color:var(--text-faint);text-transform:uppercase;letter-spacing:.06em}
.balance-box .val{font-family:var(--font-mono);font-size:16px;font-weight:600;color:var(--brass)}
.btn{
  font-family:var(--font-ui);
  border:none;border-radius:8px;
  padding:9px 16px;font-size:13px;font-weight:600;
  cursor:pointer;transition:opacity .15s;
}
.btn:hover{opacity:.85}
.btn-brass{background:var(--brass);color:#14100A}
.btn-ghost{background:var(--surface-2);color:var(--text);border:1px solid var(--border)}
.btn-jade{background:var(--jade);color:#0A1F16}
.btn-coral{background:var(--coral);color:#210A06}
.btn-sm{padding:6px 12px;font-size:12px}
/* Nav */
nav{
  display:flex;gap:6px;flex-wrap:wrap;
  padding:14px 28px;border-bottom:1px solid var(--border);
}
.tab-btn{
  font-family:var(--font-ui);
  background:transparent;border:1px solid transparent;
  color:var(--text-dim);padding:8px 14px;border-radius:8px;
  font-size:13px;font-weight:500;cursor:pointer;
}
.tab-btn:hover{background:var(--surface-2)}
.tab-btn.active{background:var(--surface-2);border-color:var(--brass-dim);color:var(--brass)}
/* Main */
main{padding:24px 28px;max-width:1280px;margin:0 auto}
.grid{display:grid;gap:16px}
.grid-4{grid-template-columns:repeat(4,1fr)}
.grid-3{grid-template-columns:repeat(3,1fr)}
.grid-2{grid-template-columns:2fr 1fr}
@media(max-width:900px){.grid-4,.grid-3{grid-template-columns:1fr 1fr}.grid-2{grid-template-columns:1fr}}
@media(max-width:560px){.grid-4,.grid-3{grid-template-columns:1fr}}
.card{
  background:var(--surface);
  border:1px solid var(--border);
  border-radius:12px;
  padding:18px;
}
.card h3{font-size:13px;color:var(--text-faint);font-weight:500;text-transform:uppercase;letter-spacing:.05em;margin-bottom:10px}
.card .big{font-family:var(--font-mono);font-size:24px;font-weight:600}
.section-title{font-size:18px;font-weight:600;margin:26px 0 12px}
.section-title:first-child{margin-top:0}
table{width:100%;border-collapse:collapse;font-size:13px}
th{text-align:left;color:var(--text-faint);font-weight:500;padding:8px 10px;border-bottom:1px solid var(--border);font-size:11px;text-transform:uppercase;letter-spacing:.04em}
td{padding:9px 10px;border-bottom:1px solid var(--border);font-family:var(--font-mono)}
tr:last-child td{border-bottom:none}
select,input[type=number],input[type=text],textarea{
  font-family:var(--font-mono);
  background:var(--surface-2);
  border:1px solid var(--border);
  color:var(--text);
  padding:9px 10px;border-radius:8px;font-size:13px;width:100%;
}
label{font-size:12px;color:var(--text-dim);display:block;margin-bottom:5px;font-weight:500}
.field{margin-bottom:12px}
.row-flex{display:flex;gap:10px}
.pill{display:inline-block;padding:3px 9px;border-radius:20px;font-size:11px;font-weight:600}
.pill-jade{background:rgba(79,191,139,.15);color:var(--jade)}
.pill-coral{background:rgba(226,96,79,.15);color:var(--coral)}
.pill-brass{background:rgba(201,162,39,.15);color:var(--brass)}
.pill-blue{background:rgba(91,141,239,.15);color:var(--blue)}
.empty{color:var(--text-faint);font-size:13px;padding:18px 0;text-align:center}
canvas{width:100%;display:block}
.disclaimer{
  text-align:center;color:var(--text-faint);font-size:11px;
  padding:20px 0 4px;border-top:1px solid var(--border);margin-top:30px;
}
.strat-card{border:1px solid var(--border);border-radius:10px;padding:14px;background:var(--surface-2)}
.strat-card h4{font-size:14px;margin-bottom:4px}
.strat-card p{font-size:12px;color:var(--text-dim);margin-bottom:10px;line-height:1.5}
</style>
</head>
<body>

<div id="ticker-wrap"><div id="ticker"></div></div>

<header>
  <div class="brand">
    <div class="mark">TP</div>
    <div class="name">Tredakit Pro<span>Simulated markets — no real funds</span></div>
  </div>
  <div class="hdr-right">
    <div class="balance-box">
      <div class="lbl">Balance</div>
      <div class="val" id="hdr-balance">$0.00</div>
    </div>
    <button class="btn btn-brass" onclick="alert('This is a demo simulator — deposits are not connected to any real payment provider.')">Deposit / Withdraw</button>
  </div>
</header>

<nav id="tabs"></nav>
<main id="content"></main>

<div class="disclaimer">Tredakit Pro is a self-contained demo. All prices, fills, and balances are simulated locally in your browser — nothing here connects to a real broker or moves real money.</div>

<script>
/* ---------------- State & price engine ---------------- */
const SYMS = {
  VOL10:  {name:'Volatility 10 Index', price:6543.21, dec:2, step:0.15, cat:'Volatility'},
  VOL25:  {name:'Volatility 25 Index', price:18234.56, dec:2, step:0.22, cat:'Volatility'},
  VOL50:  {name:'Volatility 50 Index', price:98123.44, dec:2, step:0.28, cat:'Volatility'},
  VOL75:  {name:'Volatility 75 Index', price:254123.45, dec:2, step:0.35, cat:'Volatility'},
  VOL100: {name:'Volatility 100 Index', price:812456.10, dec:2, step:0.5, cat:'Volatility'},
  BOOM300:{name:'Boom 300 Index', price:4521.33, dec:2, step:0.6, spike:'up', cat:'Boom & Crash'},
  BOOM500:{name:'Boom 500 Index', price:9834.21, dec:2, step:0.55, spike:'up', cat:'Boom & Crash'},
  BOOM1000:{name:'Boom 1000 Index', price:22143.87, dec:2, step:0.5, spike:'up', cat:'Boom & Crash'},
  CRASH300:{name:'Crash 300 Index', price:6234.12, dec:2, step:0.6, spike:'down', cat:'Boom & Crash'},
  CRASH500:{name:'Crash 500 Index', price:15234.67, dec:2, step:0.55, spike:'down', cat:'Boom & Crash'},
  CRASH1000:{name:'Crash 1000 Index', price:19876.54, dec:2, step:0.5, spike:'down', cat:'Boom & Crash'},
  JUMP10: {name:'Jump 10 Index', price:9234.11, dec:2, step:0.4, cat:'Jump'},
  JUMP25: {name:'Jump 25 Index', price:15432.67, dec:2, step:0.45, cat:'Jump'},
  JUMP50: {name:'Jump 50 Index', price:28765.32, dec:2, step:0.5, cat:'Jump'},
  JUMP75: {name:'Jump 75 Index', price:41234.98, dec:2, step:0.55, cat:'Jump'},
  JUMP100:{name:'Jump 100 Index', price:53421.76, dec:2, step:0.6, cat:'Jump'},
  STEP100:{name:'Step Index', price:8765.43, dec:2, step:0.1, cat:'Step'},
  EURUSD: {name:'EUR/USD', price:1.08765, dec:5, step:0.05, cat:'Forex'},
  GBPUSD: {name:'GBP/USD', price:1.27321, dec:5, step:0.04, cat:'Forex'},
  USDJPY: {name:'USD/JPY', price:151.234, dec:3, step:0.04, cat:'Forex'},
  AUDUSD: {name:'AUD/USD', price:0.65432, dec:5, step:0.05, cat:'Forex'},
  USDCAD: {name:'USD/CAD', price:1.36789, dec:5, step:0.04, cat:'Forex'},
  XAUUSD: {name:'Gold/USD', price:2412.55, dec:2, step:0.12, cat:'Commodities'},
  XAGUSD: {name:'Silver/USD', price:28.432, dec:3, step:0.2, cat:'Commodities'},
  USOIL:  {name:'US Crude Oil', price:78.34, dec:2, step:0.3, cat:'Commodities'},
  BTCUSD: {name:'BTC/USD', price:64230.5, dec:1, step:0.2, cat:'Crypto'},
  ETHUSD: {name:'ETH/USD', price:3421.67, dec:2, step:0.35, cat:'Crypto'},
  LTCUSD: {name:'LTC/USD', price:84.56, dec:2, step:0.4, cat:'Crypto'},
};
Object.values(SYMS).forEach(s=>{
  s.history=[];
  s.prevClose=s.price;
  for(let i=0;i<60;i++){ walk(s); s.history.push(s.price); }
});
function walk(s){
  let pct=(Math.random()-0.5)*2*(s.step/100);
  if(s.spike && Math.random()<0.03){
    pct += (s.spike==='up'? 1:-1)*(s.step/100)*6;
  }
  s.price = Math.max(0.0001, s.price*(1+pct));
  s.history.push(s.price);
  if(s.history.length>120) s.history.shift();
}
const state = {
  balance: 10000.00,
  positions: [],   // manual trader open positions
  contracts: [],   // d-trader open contracts
  freeBots: [
    {id:'fb1', name:'Trend Rider', desc:'Goes long when price is above its 14-tick average, exits on the next tick.', running:false},
    {id:'fb2', name:'RSI Reversal', desc:'Fades extremes — sells when RSI(14) is overbought, buys when oversold.', running:false},
    {id:'fb3', name:'Grid Scalper', desc:'Places small alternating buy/sell clips as price oscillates.', running:false},
  ],
  myBots: [],
  leaders: [
    {id:'l1', name:'K. Otieno', win:68, roi:24.5, followers:412},
    {id:'l2', name:'A. Njoroge', win:61, roi:15.2, followers:203},
    {id:'l3', name:'M. Wafula', win:74, roi:31.8, followers:889},
    {id:'l4', name:'S. Achieng', win:57, roi:9.4, followers:96},
  ],
  following: new Set(),
  trades: [],
  nextId: 1,
};

function fmt(n,d=2){ return n.toLocaleString('en-US',{minimumFractionDigits:d,maximumFractionDigits:d}); }
function money(n){ const s = n<0?'-':''; return s+'$'+fmt(Math.abs(n),2); }
function pct(s){ const chg=((s.price-s.prevClose)/s.prevClose)*100; return chg; }
function logTrade(t){ t.id=state.nextId++; t.time=new Date().toLocaleTimeString(); state.trades.unshift(t); if(state.trades.length>300) state.trades.pop(); }

/* ---------------- Tab framework ---------------- */
const TABS = [
  ['dashboard','Dashboard'],
  ['dtrader','D-Trader'],
  ['manual','Manual Trader'],
  ['botbuilder','Bot Builder'],
  ['freebots','Free Bots'],
  ['ultimate','Ultimate Bot'],
  ['bulk','Bulk Trader'],
  ['copy','Copy Trader'],
  ['charts','Charts'],
  ['analysis','Analysis Tool'],
  ['reports','Reports'],
];
let activeTab='dashboard';
const navEl=document.getElementById('tabs');
TABS.forEach(([id,label])=>{
  const b=document.createElement('button');
  b.className='tab-btn'+(id===activeTab?' active':'');
  b.textContent=label;
  b.onclick=()=>{ activeTab=id; render(); };
  b.dataset.tab=id;
  navEl.appendChild(b);
});
function setActiveNav(){
  [...navEl.children].forEach(b=> b.classList.toggle('active', b.dataset.tab===activeTab));
}
function render(){
  setActiveNav();
  document.getElementById('hdr-balance').textContent = money(state.balance);
  const c=document.getElementById('content');
  c.innerHTML='';
  RENDERERS[activeTab](c);
}

/* ---------------- Shared UI helpers ---------------- */
function symOptions(sel){
  const cats={};
  Object.entries(SYMS).forEach(([k,s])=>{ (cats[s.cat]=cats[s.cat]||[]).push(k); });
  return Object.entries(cats).map(([cat,keys])=>
    `<optgroup label="${cat}">${keys.map(k=>`<option value="${k}" ${k===sel?'selected':''}>${SYMS[k].name}</option>`).join('')}</optgroup>`
  ).join('');
}
function sparkline(canvas, data, color){
  const ctx=canvas.getContext('2d');
  const w=canvas.width=canvas.clientWidth*2, h=canvas.height=canvas.clientHeight*2;
  ctx.clearRect(0,0,w,h);
  if(data.length<2) return;
  const min=Math.min(...data), max=Math.max(...data);
  const range=(max-min)||1;
  ctx.beginPath();
  data.forEach((v,i)=>{
    const x=i/(data.length-1)*w;
    const y=h-((v-min)/range)*h*0.85 - h*0.075;
    i===0?ctx.moveTo(x,y):ctx.lineTo(x,y);
  });
  ctx.strokeStyle=color; ctx.lineWidth=3; ctx.lineJoin='round'; ctx.stroke();
}

/* ---------------- Renderers ---------------- */
const RENDERERS = {};

RENDERERS.dashboard = (c)=>{
  const openPL = state.positions.reduce((a,p)=>a+posPL(p),0);
  const equity = state.balance+openPL;
  const todayCount = state.trades.length;
  c.innerHTML = `
    <div class="grid grid-4">
      <div class="card"><h3>Balance</h3><div class="big mono">${money(state.balance)}</div></div>
      <div class="card"><h3>Open P/L</h3><div class="big mono ${openPL>=0?'up':'down'}">${money(openPL)}</div></div>
      <div class="card"><h3>Equity</h3><div class="big mono">${money(equity)}</div></div>
      <div class="card"><h3>Trades logged</h3><div class="big mono">${todayCount}</div></div>
    </div>
    <div class="section-title">Markets</div>
    <div id="dash-markets"></div>
    <div class="section-title">Recent activity</div>
    <table>
      <thead><tr><th>Time</th><th>Source</th><th>Symbol</th><th>Side</th><th>P/L</th></tr></thead>
      <tbody id="dash-activity"></tbody>
    </table>
  `;
  const mkEl=c.querySelector('#dash-markets');
  const cats={};
  Object.entries(SYMS).forEach(([k,s])=>{ (cats[s.cat]=cats[s.cat]||[]).push([k,s]); });
  Object.entries(cats).forEach(([cat,list])=>{
    const catTitle=document.createElement('div');
    catTitle.style.cssText='font-size:12px;color:var(--text-faint);text-transform:uppercase;letter-spacing:.05em;margin:14px 0 8px';
    catTitle.textContent=cat;
    mkEl.appendChild(catTitle);
    const grid=document.createElement('div');
    grid.className='grid grid-3';
    mkEl.appendChild(grid);
    list.forEach(([k,s])=>{
      const change=pct(s);
      const div=document.createElement('div');
      div.className='card';
      div.innerHTML=`<h3>${s.name}</h3>
        <div class="big mono">${fmt(s.price,s.dec)}</div>
        <div class="mono ${change>=0?'up':'down'}" style="font-size:12px;margin:4px 0 8px">${change>=0?'+':''}${change.toFixed(2)}%</div>
        <canvas style="height:36px"></canvas>`;
      grid.appendChild(div);
      sparkline(div.querySelector('canvas'), s.history, change>=0?'#4FBF8B':'#E2604F');
    });
  });
  const act=c.querySelector('#dash-activity');
  if(state.trades.length===0){ act.innerHTML='<tr><td colspan="5" class="empty">No activity yet</td></tr>'; }
  else state.trades.slice(0,6).forEach(t=>{
    act.innerHTML+=`<tr><td>${t.time}</td><td>${t.source}</td><td>${t.symbol}</td><td>${t.side}</td><td class="${t.pl>=0?'up':'down'}">${money(t.pl)}</td></tr>`;
  });
};

function posPL(p){
  const cur=SYMS[p.symbol].price;
  const diff = p.side==='Buy' ? (cur-p.entry) : (p.entry-cur);
  return diff*p.qty;
}
RENDERERS.manual = (c)=>{
  c.innerHTML=`
    <div class="grid grid-2">
      <div class="card">
        <h3>Place order</h3>
        <div class="field"><label>Symbol</label><select id="m-sym">${symOptions('VOL75')}</select></div>
        <div class="row-flex">
          <div class="field" style="flex:1"><label>Quantity</label><input type="number" id="m-qty" value="1" min="0.1" step="0.1"></div>
          <div class="field" style="flex:1"><label>Current price</label><input type="text" id="m-price" disabled></div>
        </div>
        <div class="row-flex">
          <button class="btn btn-jade" style="flex:1" onclick="placeManual('Buy')">Buy</button>
          <button class="btn btn-coral" style="flex:1" onclick="placeManual('Sell')">Sell</button>
        </div>
      </div>
      <div class="card">
        <h3>Symbol snapshot</h3>
        <canvas id="m-chart" style="height:100px"></canvas>
      </div>
    </div>
    <div class="section-title">Open positions</div>
    <table><thead><tr><th>Symbol</th><th>Side</th><th>Qty</th><th>Entry</th><th>Current</th><th>P/L</th><th></th></tr></thead>
    <tbody id="m-positions"></tbody></table>
  `;
  const symSel=c.querySelector('#m-sym');
  const updatePriceField=()=>{ const s=SYMS[symSel.value]; c.querySelector('#m-price').value=fmt(s.price,s.dec); sparkline(c.querySelector('#m-chart'), s.history, '#C9A227'); };
  symSel.onchange=updatePriceField; updatePriceField();
  const tbody=c.querySelector('#m-positions');
  if(state.positions.length===0){ tbody.innerHTML='<tr><td colspan="7" class="empty">No open positions</td></tr>'; }
  else state.positions.forEach(p=>{
    const pl=posPL(p);
    tbody.innerHTML+=`<tr><td>${p.symbol}</td><td>${p.side}</td><td>${p.qty}</td><td>${fmt(p.entry,SYMS[p.symbol].dec)}</td><td>${fmt(SYMS[p.symbol].price,SYMS[p.symbol].dec)}</td><td class="${pl>=0?'up':'down'}">${money(pl)}</td><td><button class="btn btn-ghost btn-sm" onclick="closePosition(${p.id})">Close</button></td></tr>`;
  });
};
function placeManual(side){
  const sym=document.getElementById('m-sym').value;
  const qty=parseFloat(document.getElementById('m-qty').value)||1;
  state.positions.push({id:state.nextId++, symbol:sym, side, qty, entry:SYMS[sym].price});
  render();
}
function closePosition(id){
  const idx=state.positions.findIndex(p=>p.id===id);
  if(idx===-1) return;
  const p=state.positions[idx];
  const pl=posPL(p);
  state.balance+=pl;
  logTrade({source:'Manual', symbol:p.symbol, side:p.side, pl});
  state.positions.splice(idx,1);
  render();
}

RENDERERS.dtrader = (c)=>{
  c.innerHTML=`
    <div class="grid grid-2">
      <div class="card">
        <h3>New contract</h3>
        <div class="field"><label>Symbol</label><select id="d-sym">${symOptions('VOL75')}</select></div>
        <div class="row-flex">
          <div class="field" style="flex:1"><label>Stake</label><input type="number" id="d-stake" value="10" min="1"></div>
          <div class="field" style="flex:1"><label>Duration (ticks)</label>
            <select id="d-dur"><option value="5">5</option><option value="10" selected>10</option><option value="15">15</option></select>
          </div>
        </div>
        <div class="row-flex">
          <button class="btn btn-jade" style="flex:1" onclick="placeContract('Rise')">Rise</button>
          <button class="btn btn-coral" style="flex:1" onclick="placeContract('Fall')">Fall</button>
        </div>
        <p style="font-size:11px;color:var(--text-faint);margin-top:10px">Payout on a correct call is 95% of stake. Simulated pricing only.</p>
      </div>
      <div class="card"><h3>Symbol snapshot</h3><canvas id="d-chart" style="height:100px"></canvas></div>
    </div>
    <div class="section-title">Open contracts</div>
    <table><thead><tr><th>Symbol</th><th>Call</th><th>Stake</th><th>Ticks left</th></tr></thead><tbody id="d-open"></tbody></table>
  `;
  const symSel=c.querySelector('#d-sym');
  const upd=()=>sparkline(c.querySelector('#d-chart'), SYMS[symSel.value].history, '#C9A227');
  symSel.onchange=upd; upd();
  const tbody=c.querySelector('#d-open');
  if(state.contracts.length===0){ tbody.innerHTML='<tr><td colspan="4" class="empty">No open contracts</td></tr>'; }
  else state.contracts.forEach(k=>{
    tbody.innerHTML+=`<tr><td>${k.symbol}</td><td>${k.call}</td><td>${money(k.stake)}</td><td>${k.ticksLeft}</td></tr>`;
  });
};
function placeContract(call){
  const sym=document.getElementById('d-sym').value;
  const stake=parseFloat(document.getElementById('d-stake').value)||10;
  const dur=parseInt(document.getElementById('d-dur').value);
  state.balance-=stake;
  state.contracts.push({id:state.nextId++, symbol:sym, call, stake, entry:SYMS[sym].price, ticksLeft:dur});
  render();
}
function resolveContracts(){
  state.contracts = state.contracts.filter(k=>{
    k.ticksLeft--;
    if(k.ticksLeft>0) return true;
    const won = k.call==='Rise' ? SYMS[k.symbol].price>k.entry : SYMS[k.symbol].price<k.entry;
    const pl = won ? k.stake*0.95 : -k.stake;
    if(won) state.balance += k.stake + k.stake*0.95; // return stake (already deducted at open) plus profit
    logTrade({source:'D-Trader', symbol:k.symbol, side:k.call, pl});
    return false;
  });
}

RENDERERS.botbuilder = (c)=>{
  c.innerHTML=`
    <div class="grid grid-2">
      <div class="card">
        <h3>Rule builder</h3>
        <div class="field"><label>Name</label><input type="text" id="b-name" value="My strategy"></div>
        <div class="field"><label>Symbol</label><select id="b-sym">${symOptions('VOL75')}</select></div>
        <div class="row-flex">
          <div class="field" style="flex:1"><label>If price is</label><select id="b-cond"><option>above</option><option>below</option></select></div>
          <div class="field" style="flex:1"><label>Threshold</label><input type="number" id="b-thresh" step="0.01"></div>
        </div>
        <div class="field"><label>Then</label><select id="b-action"><option>Buy</option><option>Sell</option></select></div>
        <div class="field"><label>Stake per trigger</label><input type="number" id="b-stake" value="5" min="1"></div>
        <button class="btn btn-brass" onclick="saveBot()">Save & run bot</button>
      </div>
      <div class="card">
        <h3>How it runs</h3>
        <p style="font-size:13px;color:var(--text-dim);line-height:1.6">Each tick, the bot checks its condition against the live price. When it triggers, it places one order at your stake size, then re-arms after a short cooldown. This mirrors the block-based flow in the real Bot Builder, simplified to a single rule for this demo.</p>
      </div>
    </div>
    <div class="section-title">My bots</div>
    <div class="grid grid-3" id="b-list"></div>
  `;
  document.getElementById('b-thresh').value = SYMS.VOL75.price.toFixed(2);
  const list=c.querySelector('#b-list');
  if(state.myBots.length===0) list.innerHTML='<div class="empty">No bots saved yet</div>';
  else state.myBots.forEach(bot=>{
    const div=document.createElement('div');
    div.className='strat-card';
    div.innerHTML=`<h4>${bot.name}</h4><p>${bot.symbol} — if price ${bot.cond} ${fmt(bot.thresh,SYMS[bot.symbol].dec)}, ${bot.action.toLowerCase()} ${money(bot.stake)}</p>
      <span class="pill ${bot.active?'pill-jade':'pill-coral'}">${bot.active?'Running':'Stopped'}</span>
      <button class="btn btn-ghost btn-sm" style="float:right" onclick="toggleMyBot('${bot.id}')">${bot.active?'Stop':'Start'}</button>`;
    list.appendChild(div);
  });
};
function saveBot(){
  const sym=document.getElementById('b-sym').value;
  state.myBots.push({
    id:'mb'+state.nextId++, name:document.getElementById('b-name').value||'Strategy',
    symbol:sym, cond:document.getElementById('b-cond').value,
    thresh:parseFloat(document.getElementById('b-thresh').value)||SYMS[sym].price,
    action:document.getElementById('b-action').value,
    stake:parseFloat(document.getElementById('b-stake').value)||5,
    active:true, cooldown:0,
  });
  render();
}
function toggleMyBot(id){ const b=state.myBots.find(x=>x.id===id); if(b) b.active=!b.active; render(); }
function runMyBots(){
  state.myBots.forEach(b=>{
    if(!b.active) return;
    if(b.cooldown>0){ b.cooldown--; return; }
    const p=SYMS[b.symbol].price;
    const trig = b.cond==='above' ? p>b.thresh : p<b.thresh;
    if(trig){
      const pl = (Math.random()-0.4)*b.stake*0.8;
      state.balance+=pl;
      logTrade({source:'Bot Builder', symbol:b.symbol, side:b.action, pl});
      b.cooldown=5;
    }
  });
}

RENDERERS.freebots = (c)=>{
  c.innerHTML=`<div class="section-title">Free bots</div><div class="grid grid-3" id="fb-list"></div>`;
  const list=c.querySelector('#fb-list');
  state.freeBots.forEach(bot=>{
    const div=document.createElement('div');
    div.className='strat-card';
    div.innerHTML=`<h4>${bot.name}</h4><p>${bot.desc}</p>
      <span class="pill ${bot.running?'pill-jade':'pill-coral'}">${bot.running?'Running':'Stopped'}</span>
      <button class="btn btn-ghost btn-sm" style="float:right" onclick="toggleFreeBot('${bot.id}')">${bot.running?'Stop':'Run'}</button>`;
    list.appendChild(div);
  });
};
function toggleFreeBot(id){ const b=state.freeBots.find(x=>x.id===id); if(b) b.running=!b.running; render(); }
function runFreeBots(){
  state.freeBots.forEach(bot=>{
    if(!bot.running) return;
    if(Math.random()<0.08){
      const syms=Object.keys(SYMS);
      const sym=syms[Math.floor(Math.random()*syms.length)];
      const side=Math.random()<0.5?'Buy':'Sell';
      const pl=(Math.random()-0.42)*8;
      state.balance+=pl;
      logTrade({source:bot.name, symbol:sym, side, pl});
    }
  });
}

RENDERERS.ultimate = (c)=>{
  c.innerHTML=`
    <div class="card">
      <h3>Custom script</h3>
      <p style="font-size:12px;color:var(--text-dim);margin-bottom:10px">Ultimate Bot is the tier for fully custom logic. In the real product this runs in an isolated sandbox per bot — here it's a mockup that checks your script parses, without executing it.</p>
      <textarea id="u-code" rows="10" style="font-size:12px;line-height:1.6">on tick:
  if price(VOL75) crosses_above sma(VOL75, 14):
     buy(VOL75, stake=10)
  if position.open and price - entry > 2%:
     close(position)</textarea>
      <div style="margin-top:10px"><button class="btn btn-brass" onclick="checkScript()">Validate script</button></div>
      <div id="u-out" style="margin-top:10px;font-size:13px;color:var(--text-dim)"></div>
    </div>`;
};
function checkScript(){
  const code=document.getElementById('u-code').value;
  const ok = /on tick:/.test(code) && code.trim().length>10;
  document.getElementById('u-out').innerHTML = ok
    ? '<span class="up">Parsed OK — 2 rules found. (Execution is disabled in this demo.)</span>'
    : '<span class="down">Could not parse — scripts must start with "on tick:"</span>';
}

RENDERERS.bulk = (c)=>{
  c.innerHTML=`
    <div class="card">
      <h3>Bulk order ticket</h3>
      <div class="row-flex" style="margin-bottom:10px">
        <div class="field" style="flex:1"><label>Quantity per symbol</label><input type="number" id="bulk-qty" value="1" min="0.1" step="0.1"></div>
      </div>
      <div class="row-flex" style="margin-bottom:16px">
        <button class="btn btn-jade" style="flex:1" onclick="bulkAction('Buy')">Buy all</button>
        <button class="btn btn-coral" style="flex:1" onclick="bulkAction('Sell')">Sell all</button>
      </div>
      <table><thead><tr><th>Symbol</th><th>Category</th><th>Price</th><th>24h chg</th><th></th></tr></thead>
      <tbody id="bulk-rows"></tbody></table>
    </div>`;
  const rows=c.querySelector('#bulk-rows');
  Object.entries(SYMS).forEach(([k,s])=>{
    const change=pct(s);
    rows.innerHTML+=`<tr><td>${s.name}</td><td style="color:var(--text-faint)">${s.cat}</td><td>${fmt(s.price,s.dec)}</td><td class="${change>=0?'up':'down'}">${change>=0?'+':''}${change.toFixed(2)}%</td>
      <td><button class="btn btn-ghost btn-sm" onclick="singleBulk('${k}','Buy')">Buy</button> <button class="btn btn-ghost btn-sm" onclick="singleBulk('${k}','Sell')">Sell</button></td></tr>`;
  });
};
function bulkAction(side){
  const qty=parseFloat(document.getElementById('bulk-qty').value)||1;
  Object.keys(SYMS).forEach(sym=> state.positions.push({id:state.nextId++, symbol:sym, side, qty, entry:SYMS[sym].price}) );
  render();
}
function singleBulk(sym,side){
  const qty=parseFloat(document.getElementById('bulk-qty').value)||1;
  state.positions.push({id:state.nextId++, symbol:sym, side, qty, entry:SYMS[sym].price});
  render();
}

RENDERERS.copy = (c)=>{
  c.innerHTML=`<div class="section-title">Leaderboard</div>
    <table><thead><tr><th>Trader</th><th>Win rate</th><th>30d ROI</th><th>Followers</th><th></th></tr></thead>
    <tbody id="copy-rows"></tbody></table>`;
  const rows=c.querySelector('#copy-rows');
  state.leaders.forEach(l=>{
    const following=state.following.has(l.id);
    rows.innerHTML+=`<tr><td>${l.name}</td><td>${l.win}%</td><td class="up">+${l.roi}%</td><td>${l.followers}</td>
      <td><button class="btn ${following?'btn-coral':'btn-brass'} btn-sm" onclick="toggleFollow('${l.id}')">${following?'Unfollow':'Follow'}</button></td></tr>`;
  });
};
function toggleFollow(id){ state.following.has(id)?state.following.delete(id):state.following.add(id); render(); }
function runCopyTrades(){
  state.following.forEach(id=>{
    if(Math.random()<0.05){
      const leader=state.leaders.find(l=>l.id===id);
      const syms=Object.keys(SYMS);
      const sym=syms[Math.floor(Math.random()*syms.length)];
      const side=Math.random()<0.5?'Buy':'Sell';
      const pl=(Math.random()-0.35)*6;
      state.balance+=pl;
      logTrade({source:'Copy: '+leader.name, symbol:sym, side, pl});
    }
  });
}

RENDERERS.charts = (c)=>{
  c.innerHTML=`
    <div class="card">
      <div class="row-flex" style="margin-bottom:14px;align-items:flex-end">
        <div class="field" style="flex:1;margin-bottom:0"><label>Symbol</label><select id="ch-sym">${symOptions('VOL75')}</select></div>
        <div class="field" style="margin-bottom:0"><label>&nbsp;</label>
          <div class="row-flex">
            <button class="btn btn-ghost btn-sm">1m</button><button class="btn btn-ghost btn-sm">5m</button><button class="btn btn-ghost btn-sm">15m</button>
          </div>
        </div>
      </div>
      <canvas id="ch-canvas" style="height:280px"></canvas>
      <div class="grid grid-3" style="margin-top:14px">
        <div><div style="font-size:11px;color:var(--text-faint)">Last</div><div class="mono" id="ch-last"></div></div>
        <div><div style="font-size:11px;color:var(--text-faint)">Session high</div><div class="mono up" id="ch-high"></div></div>
        <div><div style="font-size:11px;color:var(--text-faint)">Session low</div><div class="mono down" id="ch-low"></div></div>
      </div>
    </div>`;
  const sel=c.querySelector('#ch-sym');
  const draw=()=>{
    const s=SYMS[sel.value];
    sparkline(c.querySelector('#ch-canvas'), s.history, '#C9A227');
    c.querySelector('#ch-last').textContent=fmt(s.price,s.dec);
    c.querySelector('#ch-high').textContent=fmt(Math.max(...s.history),s.dec);
    c.querySelector('#ch-low').textContent=fmt(Math.min(...s.history),s.dec);
  };
  sel.onchange=draw; draw();
};

function sma(arr,n){ const slice=arr.slice(-n); return slice.reduce((a,b)=>a+b,0)/slice.length; }
function rsi(arr,n){
  const slice=arr.slice(-(n+1));
  let gains=0, losses=0;
  for(let i=1;i<slice.length;i++){
    const d=slice[i]-slice[i-1];
    if(d>0) gains+=d; else losses-=d;
  }
  if(losses===0) return 100;
  const rs=(gains/n)/(losses/n);
  return 100-(100/(1+rs));
}
RENDERERS.analysis = (c)=>{
  c.innerHTML=`
    <div class="card">
      <div class="field"><label>Symbol</label><select id="a-sym">${symOptions('VOL75')}</select></div>
      <div class="grid grid-3" style="margin-top:14px">
        <div><div style="font-size:11px;color:var(--text-faint)">SMA (14)</div><div class="mono" id="a-sma"></div></div>
        <div><div style="font-size:11px;color:var(--text-faint)">RSI (14)</div><div class="mono" id="a-rsi"></div></div>
        <div><div style="font-size:11px;color:var(--text-faint)">Signal</div><div class="mono" id="a-signal"></div></div>
      </div>
      <canvas id="a-chart" style="height:100px;margin-top:16px"></canvas>
    </div>`;
  const sel=c.querySelector('#a-sym');
  const draw=()=>{
    const s=SYMS[sel.value];
    const avg=sma(s.history,14), r=rsi(s.history,14);
    c.querySelector('#a-sma').textContent=fmt(avg,s.dec);
    c.querySelector('#a-rsi').textContent=r.toFixed(1);
    const bullish = s.price>avg && r<70;
    const bearish = s.price<avg && r>30;
    const sigEl=c.querySelector('#a-signal');
    sigEl.innerHTML = bullish?'<span class="up">Bullish</span>': bearish?'<span class="down">Bearish</span>':'<span style="color:var(--text-dim)">Neutral</span>';
    sparkline(c.querySelector('#a-chart'), s.history, '#5B8DEF');
  };
  sel.onchange=draw; draw();
};

RENDERERS.reports = (c)=>{
  c.innerHTML=`
    <div class="row-flex" style="margin-bottom:14px;align-items:flex-end">
      <div class="field" style="flex:1;margin-bottom:0"><label>Filter by source</label>
        <select id="r-filter"><option value="all">All</option></select>
      </div>
      <button class="btn btn-ghost" onclick="exportCSV()">Export CSV</button>
    </div>
    <table><thead><tr><th>Time</th><th>Source</th><th>Symbol</th><th>Side</th><th>P/L</th></tr></thead><tbody id="r-rows"></tbody></table>
    <div class="card" style="margin-top:16px;display:inline-block">
      <h3>Total realized P/L</h3>
      <div class="big mono" id="r-total"></div>
    </div>
  `;
  const sources=[...new Set(state.trades.map(t=>t.source))];
  const filterSel=c.querySelector('#r-filter');
  sources.forEach(s=>filterSel.innerHTML+=`<option value="${s}">${s}</option>`);
  filterSel.onchange=renderRows;
  function renderRows(){
    const f=filterSel.value;
    const rows=c.querySelector('#r-rows');
    const list = f==='all'? state.trades : state.trades.filter(t=>t.source===f);
    rows.innerHTML = list.length? '' : '<tr><td colspan="5" class="empty">No trades yet</td></tr>';
    list.forEach(t=> rows.innerHTML+=`<tr><td>${t.time}</td><td>${t.source}</td><td>${t.symbol}</td><td>${t.side}</td><td class="${t.pl>=0?'up':'down'}">${money(t.pl)}</td></tr>`);
    const total=list.reduce((a,t)=>a+t.pl,0);
    const totalEl=c.querySelector('#r-total');
    totalEl.textContent=money(total);
    totalEl.className='big mono '+(total>=0?'up':'down');
  }
  renderRows();
};
function exportCSV(){
  const header='Time,Source,Symbol,Side,P/L\n';
  const rows=state.trades.map(t=>`${t.time},${t.source},${t.symbol},${t.side},${t.pl.toFixed(2)}`).join('\n');
  const blob=new Blob([header+rows],{type:'text/csv'});
  const a=document.createElement('a');
  a.href=URL.createObjectURL(blob); a.download='tredakit-report.csv'; a.click();
}

/* ---------------- Ticker tape ---------------- */
function renderTicker(){
  const items=Object.entries(SYMS).map(([k,s])=>{
    const change=pct(s);
    return `<span class="tick-item"><span class="sym">${k}</span><span class="mono">${fmt(s.price,s.dec)}</span><span class="mono ${change>=0?'up':'down'}">${change>=0?'+':''}${change.toFixed(2)}%</span></span>`;
  }).join('');
  document.getElementById('ticker').innerHTML = items+items; // doubled for seamless scroll
}

/* ---------------- Tick loop ---------------- */
function tick(){
  Object.values(SYMS).forEach(walk);
  resolveContracts();
  runMyBots();
  runFreeBots();
  runCopyTrades();
  renderTicker();
  render();
}
renderTicker();
render();
setInterval(tick, 1500);
</script>
</body>
</html>

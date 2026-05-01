<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>Simulador de Planificación de Procesos | FCFS · SJF · Round Robin</title>
<style>
* { box-sizing: border-box; }
body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(145deg, #f0f4fa 0%, #d9e2ec 100%);
  margin: 0; padding: 20px;
  display: flex; justify-content: center; align-items: flex-start;
  min-height: 100vh;
}
.simulator-container {
  max-width: 1600px; width: 100%;
  background: rgba(255,255,255,0.85);
  backdrop-filter: blur(4px);
  border-radius: 2rem;
  box-shadow: 0 25px 45px rgba(0,0,0,0.2), inset 0 1px 0 rgba(255,255,255,0.6);
  padding: 1.5rem;
}
h1 {
  font-size: 1.6rem; margin: 0 0 0.25rem;
  color: #1a3e60;
  display: flex; align-items: center; gap: 12px;
  flex-wrap: wrap; justify-content: space-between;
}
h1 small {
  font-size: 0.75rem; background: #2c5a7a; color: white;
  padding: 5px 12px; border-radius: 40px; font-weight: normal;
}
.sub {
  color: #2c5a7a; border-left: 4px solid #ff914d;
  padding-left: 12px; margin-bottom: 18px; font-weight: 500; font-size: 0.9rem;
}

/* ─── TABLERO DE ESTADOS ─── */
.states-board {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 12px; margin-bottom: 22px;
}
@media(max-width:900px){ .states-board{ grid-template-columns: repeat(3,1fr); } }
@media(max-width:580px){ .states-board{ grid-template-columns: 1fr 1fr; } }

.state-card {
  background: white; border-radius: 22px;
  box-shadow: 0 4px 14px rgba(0,0,0,0.1);
  overflow: hidden; border: 1px solid rgba(0,0,0,0.05);
}
.state-header {
  padding: 10px; text-align: center;
  font-weight: bold; font-size: 1rem; color: white;
}
.state-new      .state-header { background: #6c757d; }
.state-ready    .state-header { background: #17a2b8; }
.state-running  .state-header { background: #28a745; }
.state-waiting  .state-header { background: #fd7e14; }
.state-terminated .state-header { background: #6f42c1; }

.state-list {
  min-height: 100px; padding: 10px;
  background: #fefdf7;
  display: flex; flex-direction: column; gap: 6px;
}
.process-badge {
  border-radius: 40px; padding: 5px 10px;
  font-family: monospace; font-weight: 600; font-size: 0.78rem;
  display: flex; justify-content: space-between; align-items: center;
  box-shadow: 0 1px 3px rgba(0,0,0,0.08);
  transition: transform 0.2s, box-shadow 0.2s;
  animation: popIn 0.25s ease;
}
@keyframes popIn {
  from { opacity:0; transform: scale(0.8) translateY(-6px); }
  to   { opacity:1; transform: scale(1) translateY(0); }
}
.process-badge:hover { transform: scale(1.04); box-shadow: 0 3px 8px rgba(0,0,0,0.15); }
.running-highlight { border-left: 5px solid #28a745; font-weight: bold; animation: pulse 1s infinite alternate, popIn 0.25s ease; }
@keyframes pulse { from { box-shadow: 0 0 6px rgba(40,167,69,0.3); } to { box-shadow: 0 0 14px rgba(40,167,69,0.7); } }
.process-name { font-weight: 700; color: #1e4663; }
.process-info-small { font-size: 0.68rem; color: #555; }
.process-burst { color: white; border-radius: 20px; padding: 2px 7px; font-size: 0.68rem; }

/* ─── CONTROLES ─── */
.controls {
  display: flex; flex-wrap: wrap; gap: 10px;
  margin: 18px 0; background: #ffffffcc;
  padding: 12px 16px; border-radius: 60px;
  align-items: center; justify-content: center;
}
button {
  background: #1e4663; border: none; color: white;
  padding: 8px 18px; border-radius: 40px;
  font-weight: bold; cursor: pointer;
  transition: background 0.15s, transform 0.1s;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1); font-size: 0.85rem;
}
button:active { transform: scale(0.95); }
button:hover  { background: #265a80; }
button.primary { background: #ff914d; color: #2c2c2c; }
button.primary:hover { background: #e07c3c; }
button.danger  { background: #dc3545; }
button.danger:hover  { background: #b02a37; }
button:disabled { opacity: 0.4; cursor: not-allowed; }

select, input[type=number], input[type=text] {
  padding: 7px 14px; border-radius: 40px;
  border: 1px solid #ccc; font-weight: 500; background: white;
  font-size: 0.85rem;
}
.algo-panel {
  display: flex; gap: 14px; align-items: center; flex-wrap: wrap;
  background: #eef3fc; padding: 8px 18px; border-radius: 48px;
}
.speed-wrap {
  display: flex; align-items: center; gap: 6px; font-size: 0.8rem; color:#555;
}
.speed-wrap input[type=range] { width: 80px; accent-color: #ff914d; }
.step-counter {
  font-family: monospace; font-size: 0.85rem;
  background: #1e4663; color: #fff;
  padding: 5px 14px; border-radius: 40px;
}

/* ─── FORMULARIO AGREGAR PROCESO ─── */
.add-process {
  display: flex; gap: 10px; align-items: center; flex-wrap: wrap;
  background: #e9ecef; padding: 10px 16px; border-radius: 42px; margin: 10px 0;
}
.add-process input { width: 90px; }
.add-process label { font-size: 0.78rem; color: #555; display: flex; flex-direction: column; gap: 2px; }
.hint { font-size: 0.68rem; color: #888; }

/* ─── TABLA DE PROCESOS ─── */
.process-table { margin: 20px 0; overflow-x: auto; }
table { width: 100%; border-collapse: collapse; background: white; border-radius: 18px; overflow: hidden; box-shadow: 0 4px 12px rgba(0,0,0,0.07); }
th, td { padding: 10px 8px; text-align: center; border-bottom: 1px solid #dee2e6; font-size: 0.82rem; }
th { background: #2c5a7a; color: white; font-size: 0.78rem; }
tr:hover td { background: #f0f8ff; }
.status-badge {
  border-radius: 20px; padding: 3px 10px;
  display: inline-block; font-size: 0.7rem; font-weight: bold;
  color: white;
}
.st-NEW        { background: #6c757d; }
.st-READY      { background: #17a2b8; }
.st-RUNNING    { background: #28a745; }
.st-WAITING    { background: #fd7e14; }
.st-TERMINATED { background: #6f42c1; }

/* ─── GANTT ─── */
.gantt-section {
  background: #f8f9fa; border-radius: 24px;
  padding: 14px; margin-top: 18px;
  display: flex; gap: 16px; flex-wrap: wrap; align-items: stretch;
}
.gantt-left  { flex: 2; min-width: 240px; display: flex; flex-direction: column; gap: 8px; }
.gantt-right { flex: 1; min-width: 300px; }
.gantt-header { display: flex; justify-content: space-between; align-items: center; font-size: 0.82rem; color:#555; }
canvas {
  background: #fff; border-radius: 16px; width: 100%; height: 110px;
  display: block; box-shadow: inset 0 0 0 1px #ccc, 0 3px 6px rgba(0,0,0,0.05);
}
.log-area {
  background: #1e2a32; color: #bbf0ff;
  font-family: monospace; font-size: 0.73rem;
  border-radius: 16px; padding: 10px;
  height: 150px; overflow-y: auto;
  box-shadow: inset 0 0 0 1px #6f42c1;
}
.log-area .log-run  { color: #6bff9e; }
.log-area .log-done { color: #ffd166; }
.log-area .log-idle { color: #aaa; }
.log-area .log-rr   { color: #ff9fc8; }

/* ─── MÉTRICAS FINALES ─── */
.metrics-section {
  display: none; margin-top: 20px;
  background: white; border-radius: 20px;
  padding: 16px; box-shadow: 0 4px 14px rgba(0,0,0,0.08);
}
.metrics-section h3 { margin: 0 0 12px; color: #1a3e60; font-size: 1rem; }
.metrics-grid {
  display: grid; grid-template-columns: repeat(auto-fit, minmax(130px,1fr));
  gap: 10px; margin-bottom: 16px;
}
.metric-card {
  background: linear-gradient(135deg,#eef3fc,#dce8f8);
  border-radius: 14px; padding: 12px; text-align: center;
  box-shadow: 0 2px 6px rgba(0,0,0,0.07);
}
.metric-label { font-size: 0.68rem; color: #555; text-transform: uppercase; letter-spacing: 0.04em; }
.metric-val   { font-size: 1.6rem; font-weight: 800; color: #1e4663; font-family: monospace; }
.metric-val.blue   { color: #0077b6; }
.metric-val.green  { color: #2d9e5f; }
.metric-val.orange { color: #e07c3c; }
.export-btn { margin-top: 8px; }

footer {
  font-size: 0.68rem; text-align: center;
  margin-top: 18px; opacity: 0.6; color: #2c5a7a;
}
</style>
</head>
<body>
<div class="simulator-container">

  <h1>🖥️ Planificador de Procesos <small>Estados + Niveles + Algoritmos</small></h1>
  <div class="sub">⚡ Simulación paso a paso · Tablero interactivo · Animación gráfica · Métricas en tiempo real</div>

  <!-- ─── TABLERO DE 5 ESTADOS ─── -->
  <div class="states-board">
    <div class="state-card state-new">
      <div class="state-header">🆕 NUEVO</div>
      <div class="state-list" id="newList"></div>
    </div>
    <div class="state-card state-ready">
      <div class="state-header">✅ LISTO</div>
      <div class="state-list" id="readyList"></div>
    </div>
    <div class="state-card state-running">
      <div class="state-header">⚡ EJECUCIÓN</div>
      <div class="state-list" id="runningList"></div>
    </div>
    <div class="state-card state-waiting">
      <div class="state-header">⏳ EN ESPERA</div>
      <div class="state-list" id="waitingList"></div>
    </div>
    <div class="state-card state-terminated">
      <div class="state-header">🏁 TERMINADO</div>
      <div class="state-list" id="termList"></div>
    </div>
  </div>

  <!-- ─── CONTROLES ─── -->
  <div class="controls">
    <div class="algo-panel">
      <label>📋 Algoritmo:</label>
      <select id="algoSelect">
        <option value="FCFS">🟦 Primero en llegar (FCFS)</option>
        <option value="SJF">🟩 Más corto primero (SJF)</option>
        <option value="RR">🟨 Round Robin (RR)</option>
      </select>
      <label>⏱ Quantum (RR):</label>
      <input type="number" id="quantumInput" value="3" min="1" max="10" style="width:65px">
    </div>
    <div class="speed-wrap">
      🐢 Vel:
      <input type="range" id="speedRange" min="100" max="1500" value="500" step="100">
      🐇
    </div>
    <button id="stepBtn" class="primary">👣 PASO a PASO</button>
    <button id="animateBtn">▶️ ANIMAR</button>
    <button id="pauseBtn">⏸ Pausar</button>
    <button id="resetBtn" class="danger">🔄 Reiniciar</button>
    <div class="step-counter" id="stepCounter">Paso 0</div>
  </div>

  <!-- ─── AGREGAR PROCESO ─── -->
  <div class="add-process">
    <strong>➕ Agregar proceso:</strong>
    <label>ID <input type="text" id="procName" value="P5" style="width:65px"></label>
    <label>Llegada <input type="number" id="arrivalTime" value="0" min="0" style="width:80px"></label>
    <label>Ráfaga <input type="number" id="burstTime" value="4" min="1" max="30" style="width:80px"></label>
    <button id="addProcBtn">➕ Agregar</button>
    <button id="clearProcsBtn" class="danger">🗑 Limpiar todos</button>
    <span class="hint">* Al agregar se reinicia la simulación</span>
  </div>

  <!-- ─── TABLA DE PROCESOS ─── -->
  <div class="process-table">
    <table id="procTable">
      <thead>
        <tr>
          <th>Color</th><th>ID</th><th>Llegada</th><th>Ráfaga</th>
          <th>Restante</th><th>Inicio CPU</th><th>Fin</th>
          <th>T.Espera</th><th>T.Retorno</th><th>Estado</th>
        </tr>
      </thead>
      <tbody id="procTableBody"></tbody>
    </table>
  </div>

  <!-- ─── GANTT + LOG ─── -->
  <div class="gantt-section">
    <div class="gantt-left">
      <div class="gantt-header">
        <span>📊 Diagrama de Gantt</span>
        <span id="timeDisplay">⏲️ Tiempo: 0</span>
      </div>
      <canvas id="ganttCanvas" width="900" height="100"></canvas>
    </div>
    <div class="gantt-right">
      <div style="font-size:0.78rem;color:#aaa;margin-bottom:5px;">📋 Bitácora de eventos</div>
      <div class="log-area" id="eventLog">
        Presiona "Paso a paso" o "Animar" para iniciar la simulación.
      </div>
    </div>
  </div>

  <!-- ─── MÉTRICAS FINALES ─── -->
  <div class="metrics-section" id="metricsSection">
    <h3>📈 Resultados finales de la simulación</h3>
    <div class="metrics-grid">
      <div class="metric-card">
        <div class="metric-label">T. Espera Promedio</div>
        <div class="metric-val blue" id="m-wt">—</div>
      </div>
      <div class="metric-card">
        <div class="metric-label">T. Retorno Promedio</div>
        <div class="metric-val green" id="m-tat">—</div>
      </div>
      <div class="metric-card">
        <div class="metric-label">Uso de CPU</div>
        <div class="metric-val orange" id="m-cpu">—</div>
      </div>
      <div class="metric-card">
        <div class="metric-label">Throughput</div>
        <div class="metric-val" id="m-tp">—</div>
      </div>
      <div class="metric-card">
        <div class="metric-label">Tiempo Total</div>
        <div class="metric-val" id="m-total">—</div>
      </div>
    </div>
    <button class="export-btn" onclick="exportResults()">💾 Exportar resultados</button>
  </div>

  <footer>
    Niveles de planificación: Largo plazo (admisión) | Corto plazo (CPU) | Mediano plazo (suspensión) &nbsp;·&nbsp;
    Estados: Nuevo → Listo → Ejecución → En Espera → Terminado
  </footer>
</div>

<script>
// ─────────────────────────────────────────────
//  COLORES únicos por proceso
// ─────────────────────────────────────────────
const PROC_COLORS = [
  '#4e9af1','#2dce89','#fb6340','#f5365c',
  '#11cdef','#ffd600','#a259ff','#ff7f50',
  '#00c9a7','#845ec2'
];
function getColor(idx){ return PROC_COLORS[idx % PROC_COLORS.length]; }

// ─────────────────────────────────────────────
//  ESTADO GLOBAL
// ─────────────────────────────────────────────
let processes      = [];
let readyQueue     = [];
let currentProcess = null;
let currentTime    = 0;
let stepCount      = 0;
let simulationEnd  = false;
let animationInterval = null;
let ganttData      = [];   // [{procId, color}] por cada unidad de tiempo
let quantum        = 3;

// ─────────────────────────────────────────────
//  DOM refs
// ─────────────────────────────────────────────
const algoSelect    = document.getElementById('algoSelect');
const quantumInput  = document.getElementById('quantumInput');
const stepBtn       = document.getElementById('stepBtn');
const animateBtn    = document.getElementById('animateBtn');
const pauseBtn      = document.getElementById('pauseBtn');
const resetBtn      = document.getElementById('resetBtn');
const addProcBtn    = document.getElementById('addProcBtn');
const clearProcsBtn = document.getElementById('clearProcsBtn');
const speedRange    = document.getElementById('speedRange');
const timeDisplay   = document.getElementById('timeDisplay');
const ganttCanvas   = document.getElementById('ganttCanvas');
const eventLogDiv   = document.getElementById('eventLog');
const stepCounter   = document.getElementById('stepCounter');

// ─────────────────────────────────────────────
//  LOG
// ─────────────────────────────────────────────
function addLog(msg, type=''){
  const d = document.createElement('div');
  d.className = type ? 'log-'+type : '';
  d.textContent = `[T=${currentTime}] ${msg}`;
  eventLogDiv.appendChild(d);
  eventLogDiv.scrollTop = eventLogDiv.scrollHeight;
  while(eventLogDiv.children.length > 50) eventLogDiv.removeChild(eventLogDiv.firstChild);
}

// ─────────────────────────────────────────────
//  TABLERO DE ESTADOS
// ─────────────────────────────────────────────
function updateStateBoards(){
  ['new','ready','running','waiting','terminated'].forEach(s=>{
    document.getElementById(s==='terminated'?'termList':s+'List').innerHTML='';
  });

  processes.forEach((p,i)=>{
    const badge = document.createElement('div');
    badge.className = 'process-badge' + (p.state==='RUNNING'?' running-highlight':'');
    badge.style.background = getColor(i)+'22';
    badge.style.borderLeft = `4px solid ${getColor(i)}`;
    badge.innerHTML = `
      <span class="process-name" style="color:${getColor(i)}">${p.id}</span>
      <span class="process-info-small">rem:${p.remaining}/${p.burst}</span>
      <span class="process-burst" style="background:${getColor(i)}">${p.state}</span>`;

    const map = {NEW:'newList',READY:'readyList',RUNNING:'runningList',WAITING:'waitingList',TERMINATED:'termList'};
    const el = document.getElementById(map[p.state]);
    if(el) el.appendChild(badge);
  });

  ['newList','readyList','runningList','waitingList','termList'].forEach(id=>{
    const el = document.getElementById(id);
    if(!el.children.length) el.innerHTML='<div style="opacity:0.4;font-size:0.78rem;padding:4px;">—</div>';
  });
}

// ─────────────────────────────────────────────
//  TABLA
// ─────────────────────────────────────────────
function updateTable(){
  const tbody = document.getElementById('procTableBody');
  tbody.innerHTML = '';
  processes.forEach((p,i)=>{
    const tat = (p.endTime > -1) ? p.endTime - p.arrival : '—';
    const wt  = (p.endTime > -1) ? tat - p.burst : '—';
    tbody.innerHTML += `<tr>
      <td><span style="display:inline-block;width:14px;height:14px;border-radius:50%;background:${getColor(i)};vertical-align:middle"></span></td>
      <td><strong>${p.id}</strong></td>
      <td>${p.arrival}</td>
      <td>${p.burst}</td>
      <td>${p.remaining}</td>
      <td>${p.startTime > -1 ? p.startTime : '—'}</td>
      <td>${p.endTime  > -1 ? p.endTime  : '—'}</td>
      <td>${wt}</td>
      <td>${tat}</td>
      <td><span class="status-badge st-${p.state}">${p.state}</span></td>
    </tr>`;
  });
}

// ─────────────────────────────────────────────
//  GANTT
// ─────────────────────────────────────────────
function drawGantt(){
  const canvas = ganttCanvas;
  const ctx    = canvas.getContext('2d');
  const W      = canvas.parentElement.clientWidth - 20;
  canvas.width = W;
  canvas.height = 110;
  ctx.clearRect(0,0,W,110);

  if(!ganttData.length){
    ctx.fillStyle='#ccc'; ctx.fillRect(0,0,W,110);
    ctx.fillStyle='#555'; ctx.font='12px monospace';
    ctx.fillText('Esperando ejecución...', 10, 60);
    return;
  }

  const unit = Math.max(6, Math.min(48, (W-20) / ganttData.length));
  let x = 10;
  const y = 18, bh = 60;

  ganttData.forEach((entry,t)=>{
    const isIdle = entry.procId === 'IDLE';
    ctx.fillStyle = isIdle ? '#d0d0d0' : entry.color+'cc';
    ctx.beginPath();
    ctx.roundRect(x, y, unit-1, bh, 4);
    ctx.fill();
    if(!isIdle && unit > 14){
      ctx.fillStyle = '#fff';
      ctx.font = `bold ${Math.min(11, unit*0.55)}px monospace`;
      ctx.textAlign = 'center';
      ctx.fillText(entry.procId, x + unit/2, y + bh/2 + 4);
    }
    // tick de tiempo
    if(t % Math.max(1, Math.floor(ganttData.length/20)) === 0){
      ctx.fillStyle = '#666';
      ctx.font = '8px monospace';
      ctx.textAlign = 'left';
      ctx.fillText(t, x, y + bh + 14);
    }
    x += unit;
  });
  // tiempo final
  ctx.fillStyle='#333'; ctx.font='8px monospace'; ctx.textAlign='left';
  ctx.fillText(ganttData.length, x-unit+unit/2, y+bh+14);

  // Línea de tiempo actual
  const cx = 10 + currentTime * unit;
  ctx.beginPath();
  ctx.moveTo(cx, y-6); ctx.lineTo(cx, y+bh+6);
  ctx.lineWidth=2; ctx.strokeStyle='#e63946'; ctx.stroke();
  ctx.fillStyle='#e63946';
  ctx.fillRect(cx-2, y-10, 4, 6);
}

// ─────────────────────────────────────────────
//  PLANIFICADOR
// ─────────────────────────────────────────────
function scheduleNext(){
  if(currentProcess !== null) return;
  if(!readyQueue.length) return;
  const algo = algoSelect.value;
  let nextIdx = null;

  if(algo === 'FCFS'){
    nextIdx = readyQueue.shift();
  } else if(algo === 'SJF'){
    let minB = Infinity, minPos = -1;
    readyQueue.forEach((ri,pos)=>{
      if(processes[ri].remaining < minB){ minB=processes[ri].remaining; minPos=pos; }
    });
    if(minPos > -1){ nextIdx=readyQueue[minPos]; readyQueue.splice(minPos,1); }
  } else if(algo === 'RR'){
    nextIdx = readyQueue.shift();
  }

  if(nextIdx !== null){
    currentProcess = nextIdx;
    const p = processes[nextIdx];
    p.state = 'RUNNING';
    if(p.startTime === -1) p.startTime = currentTime;
    if(algo==='RR') p.quantumUsed = 0;
    addLog(`⚡ ${p.id} entra a CPU (${algo}, restante=${p.remaining})`, 'run');
    updateStateBoards(); updateTable();
  }
}

function handleArrivals(){
  processes.forEach((p,idx)=>{
    if(p.state==='NEW' && p.arrival === currentTime){
      p.state='READY';
      readyQueue.push(idx);
      addLog(`📥 ${p.id} llega (burst=${p.burst}) → LISTO`);
    }
  });
}

// ─────────────────────────────────────────────
//  PASO DE SIMULACIÓN
// ─────────────────────────────────────────────
function stepSimulation(){
  if(simulationEnd){ addLog('⚠️ Simulación finalizada. Reinicia para continuar.'); return false; }

  handleArrivals();

  if(currentProcess !== null){
    const p = processes[currentProcess];
    p.remaining--;
    if(p.startTime === -1) p.startTime = currentTime;
    if(algoSelect.value==='RR') p.quantumUsed = (p.quantumUsed||0)+1;

    ganttData.push({ procId: p.id, color: getColor(processes.indexOf(p)) });

    if(p.remaining === 0){
      p.state='TERMINATED'; p.endTime = currentTime+1;
      addLog(`🏁 ${p.id} terminó en T=${currentTime+1}`, 'done');
      currentProcess=null;
      readyQueue = readyQueue.filter(i=>i!==processes.indexOf(p));
      updateStateBoards(); updateTable();
      scheduleNext();
    } else if(algoSelect.value==='RR' && p.quantumUsed >= quantum){
      p.state='READY'; p.quantumUsed=0;
      addLog(`🔄 Quantum agotado: ${p.id} → cola (rem=${p.remaining})`, 'rr');
      readyQueue.push(currentProcess);
      currentProcess=null;
      updateStateBoards(); updateTable();
      scheduleNext();
    } else {
      updateStateBoards(); updateTable();
    }
  } else {
    ganttData.push({ procId:'IDLE', color:'#ccc' });
    addLog(`💤 CPU inactiva`, 'idle');
    scheduleNext();
    if(currentProcess!==null){
      addLog(`↪️ Asignado: ${processes[currentProcess].id}`);
      updateStateBoards(); updateTable();
    }
  }

  // ¿Terminó todo?
  const anyActive = processes.some(p=>['NEW','READY','RUNNING','WAITING'].includes(p.state));
  if(!anyActive){
    simulationEnd=true;
    addLog('🎉 FIN: todos los procesos terminados.','done');
    clearInterval(animationInterval); animationInterval=null;
    showMetrics();
  }

  currentTime++;
  stepCount++;
  timeDisplay.textContent = `⏲️ Tiempo: ${currentTime}`;
  stepCounter.textContent = `Paso ${stepCount}`;
  drawGantt();
  return true;
}

// ─────────────────────────────────────────────
//  MÉTRICAS FINALES
// ─────────────────────────────────────────────
function showMetrics(){
  const finished = processes.filter(p=>p.endTime > -1);
  if(!finished.length) return;

  const tats = finished.map(p=>p.endTime - p.arrival);
  const wts  = finished.map((p,i)=>tats[i] - p.burst);
  const avgTAT = (tats.reduce((a,b)=>a+b,0)/finished.length).toFixed(2);
  const avgWT  = (wts.reduce((a,b)=>a+b,0)/finished.length).toFixed(2);
  const totalTime = currentTime;
  const busyTime  = finished.reduce((a,p)=>a+p.burst,0);
  const cpuUse    = ((busyTime/totalTime)*100).toFixed(1)+'%';
  const throughput= (finished.length/totalTime).toFixed(3);

  document.getElementById('m-wt').textContent    = avgWT;
  document.getElementById('m-tat').textContent   = avgTAT;
  document.getElementById('m-cpu').textContent   = cpuUse;
  document.getElementById('m-tp').textContent    = throughput;
  document.getElementById('m-total').textContent = totalTime;
  document.getElementById('metricsSection').style.display='block';
}

// ─────────────────────────────────────────────
//  EXPORTAR RESULTADOS
// ─────────────────────────────────────────────
function exportResults(){
  let txt = `=== SIMULACIÓN DE PLANIFICACIÓN DE PROCESOS ===\n`;
  txt += `Algoritmo: ${algoSelect.options[algoSelect.selectedIndex].text}\n`;
  if(algoSelect.value==='RR') txt+=`Quantum: ${quantum}\n`;
  txt += `Tiempo total: ${currentTime}\n\n`;
  txt += `ID\tLlegada\tRafaga\tInicio\tFin\tEspera\tRetorno\n`;
  processes.forEach(p=>{
    const tat = p.endTime>-1 ? p.endTime-p.arrival : '-';
    const wt  = p.endTime>-1 ? tat-p.burst : '-';
    txt += `${p.id}\t${p.arrival}\t${p.burst}\t${p.startTime>-1?p.startTime:'-'}\t${p.endTime>-1?p.endTime:'-'}\t${wt}\t${tat}\n`;
  });
  txt += `\nT.Espera prom: ${document.getElementById('m-wt').textContent}`;
  txt += `\nT.Retorno prom: ${document.getElementById('m-tat').textContent}`;
  txt += `\nUso CPU: ${document.getElementById('m-cpu').textContent}`;

  const blob = new Blob([txt],{type:'text/plain'});
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = `simulacion_${algoSelect.value}.txt`;
  a.click();
}

// ─────────────────────────────────────────────
//  RESET
// ─────────────────────────────────────────────
function resetSimulation(){
  clearInterval(animationInterval); animationInterval=null;
  processes.forEach(p=>{
    p.remaining=p.burst; p.state='NEW';
    p.quantumUsed=0; p.startTime=-1; p.endTime=-1;
    if(p.arrival===0) p.state='READY';
  });
  readyQueue=[];
  processes.forEach((p,i)=>{ if(p.state==='READY') readyQueue.push(i); });
  currentProcess=null; currentTime=0; stepCount=0;
  simulationEnd=false; ganttData=[];
  quantum=parseInt(quantumInput.value)||3;
  if(readyQueue.length) scheduleNext();
  document.getElementById('metricsSection').style.display='none';
  updateStateBoards(); updateTable(); drawGantt();
  timeDisplay.textContent='⏲️ Tiempo: 0';
  stepCounter.textContent='Paso 0';
  eventLogDiv.innerHTML='🔄 Simulación reiniciada. Listo para planificar.';
}

// ─────────────────────────────────────────────
//  ANIMACIÓN
// ─────────────────────────────────────────────
function startAnimation(){
  if(simulationEnd){ addLog('⚠️ Reinicia antes de animar.'); return; }
  clearInterval(animationInterval);
  animationInterval = setInterval(()=>{
    if(simulationEnd){ clearInterval(animationInterval); animationInterval=null; return; }
    stepSimulation();
  }, Math.max(100, 1600 - parseInt(speedRange.value)));
}
function stopAnimation(){
  clearInterval(animationInterval); animationInterval=null;
  addLog('⏸ Animación pausada.');
}

// ─────────────────────────────────────────────
//  AGREGAR PROCESO
// ─────────────────────────────────────────────
function addProcess(){
  const newId   = document.getElementById('procName').value.trim() || `P${processes.length+1}`;
  const arrival = parseInt(document.getElementById('arrivalTime').value);
  const burst   = parseInt(document.getElementById('burstTime').value);
  if(isNaN(arrival)||isNaN(burst)||burst<1){ alert('Ráfaga debe ser ≥ 1'); return; }
  if(processes.some(p=>p.id===newId)){ alert(`ID "${newId}" ya existe. Cambia el nombre.`); return; }
  processes.push({ id:newId, arrival, burst, remaining:burst,
    state:'NEW', quantumUsed:0, startTime:-1, endTime:-1 });
  document.getElementById('procName').value = `P${processes.length+1}`;
  resetSimulation();
}

// ─────────────────────────────────────────────
//  INICIALIZAR
// ─────────────────────────────────────────────
function initExample(){
  processes = [
    {id:'P1',arrival:0,burst:6,remaining:6,state:'NEW',quantumUsed:0,startTime:-1,endTime:-1},
    {id:'P2',arrival:1,burst:3,remaining:3,state:'NEW',quantumUsed:0,startTime:-1,endTime:-1},
    {id:'P3',arrival:2,burst:8,remaining:8,state:'NEW',quantumUsed:0,startTime:-1,endTime:-1},
    {id:'P4',arrival:3,burst:2,remaining:2,state:'NEW',quantumUsed:0,startTime:-1,endTime:-1},
  ];
}

window.addEventListener('load',()=>{
  initExample();
  resetSimulation();

  stepBtn.addEventListener('click',()=>{
    stopAnimation();
    if(!simulationEnd) stepSimulation();
    else addLog('⚠️ Finalizada, presiona Reiniciar.');
  });
  animateBtn.addEventListener('click',()=>{ if(!simulationEnd) startAnimation(); else addLog('⚠️ Reinicia primero.'); });
  pauseBtn.addEventListener('click', stopAnimation);
  resetBtn.addEventListener('click',()=>{ stopAnimation(); resetSimulation(); });
  addProcBtn.addEventListener('click',()=>{ stopAnimation(); addProcess(); });
  clearProcsBtn.addEventListener('click',()=>{
    stopAnimation();
    processes=[];
    document.getElementById('procName').value='P1';
    resetSimulation();
    addLog('🗑 Todos los procesos eliminados.');
  });
  algoSelect.addEventListener('change',()=>{ stopAnimation(); resetSimulation(); });
  quantumInput.addEventListener('change',()=>{ quantum=parseInt(quantumInput.value)||3; if(algoSelect.value==='RR'){ addLog(`Quantum → ${quantum}`); resetSimulation(); } });
  speedRange.addEventListener('input',()=>{
    if(animationInterval){ stopAnimation(); startAnimation(); }
  });
  window.addEventListener('resize', drawGantt);
});
</script>
</body>
</html>

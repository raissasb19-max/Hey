<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1" />
<title>Greta Coletando — Final</title>
<style>
  html,body{height:100%;margin:0;background:#cfeef5;font-family:Arial, sans-serif;-webkit-tap-highlight-color:transparent}
  #game-container{width:100%;height:100vh;display:flex;align-items:center;justify-content:center;position:relative}
  canvas{image-rendering:pixelated;max-width:100%;height:auto}
  .controls{position:absolute;left:0;right:0;bottom:14px;display:flex;justify-content:space-between;pointer-events:none;padding:0 12px}
  .btn{width:72px;height:72px;border-radius:12px;background:rgba(255,255,255,0.12);display:flex;align-items:center;justify-content:center;font-size:28px;color:#033240;box-shadow:0 4px 8px rgba(0,0,0,0.18);pointer-events:auto;user-select:none;-webkit-user-select:none}
  .btn:active{transform:translateY(2px)}
  .center-controls{display:flex;gap:10px}
  .overlay{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;background:rgba(0,0,0,0.35);color:white;font-size:20px;flex-direction:column;padding:20px;text-align:center}
  .panel{background:rgba(255,255,255,0.98);padding:18px;border-radius:12px;color:#033240;width:92%;max-width:520px;box-shadow:0 8px 24px rgba(0,0,0,0.2)}
  .big{font-size:24px;font-weight:800;margin-bottom:12px;color:#033240}
  .small{font-size:14px;margin-bottom:12px;color:#033240}
  .field{width:100%;padding:10px;border-radius:8px;border:1px solid #bfe6ee;margin-bottom:8px;font-size:16px}
  .primary{background:#00bcd4;color:#012;padding:10px 14px;border-radius:8px;font-weight:700;cursor:pointer;border:none}
  .secondary{background:#8bd6e6;color:#012;padding:8px 12px;border-radius:8px;cursor:pointer;border:none}
  .leaderboard{ text-align:left;margin-top:8px }
  table{width:100%;border-collapse:collapse}
  td,th{padding:6px 8px;border-bottom:1px solid #e6f7fb;font-size:14px;color:#033240}
  .countdown-bignum{position:absolute;left:50%;top:18%;transform:translateX(-50%);font-size:72px;font-weight:900;color:#ff4444;text-shadow:0 2px 6px rgba(0,0,0,0.5)}
  .retry-btn{background:#00bcd4;padding:12px 18px;border-radius:10px;color:#012;font-weight:700;cursor:pointer;border:none}
  @media(min-width:700px){.btn{width:84px;height:84px;font-size:32px}.panel{max-width:640px}}
</style>
</head>
<body>
<div id="game-container"></div>

<!-- Phaser -->
<script src="https://cdn.jsdelivr.net/npm/phaser@3.55.2/dist/phaser.min.js"></script>

<script>
/*
  Greta Coletando — Versão final com ranking online (Firebase Realtime DB)
  - Fase1: 60s; Fase2: 45s
  - Greta pixel-art mais detalhada (desenhada via canvas)
  - Sons via WebAudio (melhorados)
  - Ranking online: POST/GET para FIREBASE_DB_URL (preencher abaixo)
  - Lista de 20 tipos de lixo (mapeados em 5 categorias)
*/

/* ====================== CONFIGURAÇÕES ====================== */
/* COLOQUE AQUI a URL do seu Realtime Database do Firebase (ex: https://seu-db-default-rtdb.firebaseio.com)
   Se preferir testar sem ranking, deixe vazio ('') — o jogo usará leaderboard localStorage apenas. */
const FIREBASE_DB_URL = ''; // <-- COLOQUE AQUI sua URL (sem barra final), ex: 'https://meuprojeto-default-rtdb.firebaseio.com'

/* thresholds e timers */
const PHASE_TIMERS = {1:60, 2:45};
const PHASE_NEEDED = {1: 10, 2: 20}; // quantos acertos para completar cada fase
const PHASE_SPAWN = {1: 20, 2: 28}; // quantidades iniciais aproximadas

/* ====================== FIM CONFIG ====================== */

const config = {
  type: Phaser.AUTO,
  parent: 'game-container',
  width: 360,
  height: 640,
  scale: { mode: Phaser.Scale.FIT, autoCenter: Phaser.Scale.CENTER_BOTH },
  backgroundColor: 0xcfeef5,
  physics: { default: 'arcade', arcade: { debug: false } },
  scene: { preload, create, update }
};

const game = new Phaser.Game(config);

let player, cursors, trashGroup, bins = [], carrying = null;
let score = 0, lives = 3, timer = 0, timerEvent, phase = 1, maxPhases = 2;
let spawnTimer, canInput = false, warningPlayed = false;
let audioCtx, musicSource = null, musicBuffer = null, totalTimeTaken = 0;
let playerName = '';
let mobileControls = {};
let countdownOverlayElem = null;

/* lista detalhada de tipos de lixo (20 itens) com categoria */
const TRASH_ITEMS = [
  {name:'Jornal', cat:'Papel'}, {name:'Caixa', cat:'Papel'}, {name:'Envelope', cat:'Papel'},
  {name:'Garrafa PET', cat:'Plástico'}, {name:'Embalagem', cat:'Plástico'}, {name:'Saco', cat:'Plástico'},
  {name:'Garrafa Vidro', cat:'Vidro'}, {name:'Pote Vidro', cat:'Vidro'}, {name:'Copos Vidro', cat:'Vidro'},
  {name:'Lata Alumínio', cat:'Metal'}, {name:'Tampa Metal', cat:'Metal'}, {name:'Fio Metal', cat:'Metal'},
  {name:'Casca Banana', cat:'Orgânico'}, {name:'Restos Comida', cat:'Orgânico'}, {name:'Foguinho', cat:'Orgânico'},
  {name:'Cartão', cat:'Papel'}, {name:'Balde Plástico', cat:'Plástico'}, {name:'Pote Metal', cat:'Metal'},
  {name:'Frasco Vidro', cat:'Vidro'}, {name:'Cascas', cat:'Orgânico'}
];

function preload() {
  // sem assets externos: tudo desenhado via graphics / WebAudio
}

function create() {
  audioCtx = new (window.AudioContext || window.webkitAudioContext)();

  // tela inicial overlay
  showStartOverlay(this);
}

/* ------------------ START / UI ------------------ */
function showStartOverlay(scene) {
  const container = document.createElement('div');
  container.className = 'overlay';
  container.id = 'startOverlay';
  container.innerHTML = `
    <div class="panel">
      <div class="big">Greta Coletando</div>
      <div class="small">Digite seu nome. (Opcional) carregue uma trilha instrumental .mp3/.wav para tocar durante o jogo.</div>
      <input id="playerName" class="field" placeholder="Seu nome" />
      <input id="musicFile" class="field" type="file" accept="audio/*" />
      <div style="display:flex;gap:8px;justify-content:flex-end">
        <button id="startBtn" class="primary">Começar</button>
      </div>
      <div style="margin-top:10px;">
        <div style="font-weight:700;margin-bottom:6px;">Leaderboard (online/local)</div>
        <div id="leaderboard" class="leaderboard">Carregando...</div>
      </div>
      <div style="margin-top:8px;font-size:12px;color:#035f6b">Ranking online: ${FIREBASE_DB_URL ? 'ATIVADO' : 'DESATIVADO (preencha FIREBASE_DB_URL)'}</div>
    </div>
  `;
  document.body.appendChild(container);
  renderLeaderboard();

  document.getElementById('startBtn').addEventListener('click', () => {
    const nameEl = document.getElementById('playerName');
    const fileEl = document.getElementById('musicFile');
    const name = (nameEl.value || '').trim();
    if (!name) { alert('Digite seu nome antes de começar.'); nameEl.focus(); return; }
    playerName = name;
    if (fileEl.files && fileEl.files[0]) {
      const f = fileEl.files[0];
      const reader = new FileReader();
      reader.onload = function(ev) {
        const arr = ev.target.result;
        audioCtx.decodeAudioData(arr).then(buf => {
          musicBuffer = buf;
          startAfterGesture(scene);
        }).catch(()=> { alert('Não foi possível usar a trilha. O jogo seguirá com trilha gerada.'); musicBuffer = null; startAfterGesture(scene); });
      };
      reader.readAsArrayBuffer(f);
    } else {
      musicBuffer = null;
      startAfterGesture(scene);
    }
  });
}

function startAfterGesture(scene) {
  if (audioCtx && audioCtx.state === 'suspended') audioCtx.resume();
  document.getElementById('startOverlay')?.remove();
  startGame(scene);
}

function renderLeaderboard() {
  const el = document.getElementById('leaderboard');
  if (!el) return;
  el.innerHTML = 'Carregando...';
  // tenta consultar Firebase (se configurado), senão localStorage
  if (FIREBASE_DB_URL) {
    fetch(FIREBASE_DB_URL + '/scores.json?shallow=false')
      .then(r => r.json())
      .then(data => {
        if (!data) { el.innerHTML = 'Nenhum score ainda.'; return; }
        // data é objeto de chaves aleatórias -> transform
        const arr = Object.values(data);
        arr.sort((a,b)=> a.time - b.time);
        populateLeaderboardHtml(el, arr.slice(0,6));
      }).catch(()=> {
        // fallback local
        const raw = localStorage.getItem('gc_leaderboard') || '[]';
        const arr = JSON.parse(raw);
        arr.sort((a,b)=> a.time - b.time);
        populateLeaderboardHtml(el, arr.slice(0,6));
      });
  } else {
    const raw = localStorage.getItem('gc_leaderboard') || '[]';
    const arr = JSON.parse(raw);
    arr.sort((a,b)=> a.time - b.time);
    populateLeaderboardHtml(el, arr.slice(0,6));
  }
}
function populateLeaderboardHtml(el, arr) {
  if (!arr || arr.length === 0) { el.innerHTML = 'Nenhum score ainda.'; return; }
  let html = '<table><tr><th>Nome</th><th>Tempo (s)</th></tr>';
  for (let r of arr) html += `<tr><td>${escapeHtml(r.name)}</td><td>${(r.time).toFixed(1)}</td></tr>`;
  html += '</table>';
  el.innerHTML = html;
}
function escapeHtml(s){ return String(s).replace(/[&<>"']/g,c=>({ '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;' }[c])); }

/* ------------------ START GAME ------------------ */
function startGame(scene) {
  // desenha buildings / chão (Estocolmo-ish estilizado)
  const g = scene.add.graphics();
  g.fillStyle(0xf0f8ff,1); g.fillRect(0,520,scene.scale.width,120);
  const bcolors = [0xe0f7fb,0xd6eef3,0xcfeef5,0xbfdfe8];
  for (let i=0;i<6;i++){
    const w = 50 + Math.random()*40, h = 120 + Math.random()*220;
    const x = i*60 + 10, y = 520 - h;
    g.fillStyle(Phaser.Display.Color.ValueToColor(bcolors[i% bcolors.length]).color,1);
    g.fillRect(x,y,w,h);
    for (let wy=y+10; wy< y+h-10; wy += 24) {
      for (let wx = x+6; wx < x+w-6; wx += 18) {
        g.fillStyle(0xffffff,0.7); g.fillRect(wx,wy,10,12);
      }
    }
  }

  // bins
  bins = [];
  const categories = ['Papel','Plástico','Vidro','Metal','Orgânico'];
  const binX = [30, 110, 190, 270, 330];
  const binColors = [0x5ecbe6,0x8fd6c8,0xd9f2f8,0xc7d9e0,0xa6d6a9];
  for (let i=0;i<5;i++){
    const bx = binX[i], by = 480;
    const b = scene.add.rectangle(bx,by,54,64,binColors[i]).setStrokeStyle(2,0x08313a);
    const lbl = scene.add.text(bx,by+40,categories[i],{font:'12px Arial',color:'#033240'}).setOrigin(0.5);
    bins.push({shape:b,category:categories[i],x:bx,y:by});
  }

  // cria textura mais detalhada para greta (pixel-like)
  const pg = scene.make.graphics({x:0,y:0,add:false});
  // hair (top)
  pg.fillStyle(0x6b4028,1); pg.fillRect(6,0,24,10);
  // faixa cabelo
  pg.fillStyle(0x5a351f,1); pg.fillRect(6,10,6,4); pg.fillRect(24,10,6,4);
  // rosto
  pg.fillStyle(0xffd1b3,1); pg.fillRect(12,10,12,10);
  // olhos
  pg.fillStyle(0x2b2b2b,1); pg.fillRect(15,14,2,1); pg.fillRect(21,14,2,1);
  // casaco ciano
  pg.fillStyle(0x8bd6e6,1); pg.fillRect(8,20,20,18);
  // detalhe scarp
  pg.fillStyle(0x6b7390,1); pg.fillRect(10,38,6,8); pg.fillRect(20,38,6,8);
  // generate
  pg.generateTexture('greta_d',36,48);

  player = scene.physics.add.sprite(scene.scale.width/2,420,'greta_d');
  player.displayWidth = 36; player.displayHeight = 48; player.setCollideWorldBounds(true);

  // trash group
  trashGroup = scene.physics.add.group();

  cursors = scene.input.keyboard.createCursorKeys();

  createMobileButtons(scene);

  // spawn initial trash
  phase = 1; score = 0; lives = 3; totalTimeTaken = 0;
  spawnMultipleTrash(scene, PHASE_SPAWN[phase]);

  // timer
  timer = PHASE_TIMERS[phase];
  timerEvent = scene.time.addEvent({ delay:1000, callback: ()=> onSecond(scene), loop: true });

  spawnTimer = scene.time.addEvent({ delay:900, callback: ()=> {
    if (trashGroup.getChildren().length < 45 && Math.random() < 0.4) spawnRandomTrash(scene);
  }, loop:true });

  // click/tap interactions
  scene.input.on('pointerdown', pointer => {
    if (!canInput) return;
    const x = pointer.x, y = pointer.y;
    let clickedTrash = null;
    trashGroup.getChildren().forEach(t => { if (Phaser.Geom.Rectangle.Contains(t.getBounds(), x, y)) clickedTrash = t; });
    if (clickedTrash && !carrying) pickupItem(scene, clickedTrash);
    else if (carrying) {
      for (let b of bins) {
        if (Phaser.Geom.Rectangle.Contains(b.shape.getBounds(), x, y)) { tryDeposit(scene, b); break; }
      }
    }
  });

  canInput = true; warningPlayed = false;
  updateHUD(scene);
  tryStartMusic();
}

/* ------------------ CONTROLES MOBILE ------------------ */
function createMobileButtons(scene) {
  const container = document.createElement('div');
  container.className = 'controls';
  container.innerHTML = `
    <div style="display:flex;gap:10px">
      <div id="leftBtn" class="btn">◀</div>
      <div id="rightBtn" class="btn">▶</div>
    </div>
    <div class="center-controls">
      <div id="pickupBtn" class="btn">🤚</div>
      <div id="dropBtn" class="btn">📥</div>
    </div>
  `;
  document.body.appendChild(container);
  mobileControls.left = document.getElementById('leftBtn');
  mobileControls.right = document.getElementById('rightBtn');
  mobileControls.pickup = document.getElementById('pickupBtn');
  mobileControls.drop = document.getElementById('dropBtn');

  const startLeft = ()=> mobileControls._leftDown = true, endLeft = ()=> mobileControls._leftDown = false;
  const startRight = ()=> mobileControls._rightDown = true, endRight = ()=> mobileControls._rightDown = false;

  ['touchstart','mousedown'].forEach(ev => { mobileControls.left.addEventListener(ev, startLeft); mobileControls.left.addEventListener(ev.replace('start','end'), endLeft); });
  ['touchstart','mousedown'].forEach(ev => { mobileControls.right.addEventListener(ev, startRight); mobileControls.right.addEventListener(ev.replace('start','end'), endRight); });

  mobileControls.pickup.addEventListener('click', ()=> { if(!canInput) return; const near = findTrashNearPlayer(); if(near && !carrying) pickupItem(game.scene.scenes[0], near); });
  mobileControls.drop.addEventListener('click', ()=> { if(!canInput) return; for(let b of bins) if(Phaser.Geom.Intersects.RectangleToRectangle(player.getBounds(), b.shape.getBounds())) { tryDeposit(game.scene.scenes[0], b); break; } });
}

/* ------------------ LIXO (spawn/pick/drop) ------------------ */
function spawnMultipleTrash(scene,count){
  for(let i=0;i<count;i++) spawnRandomTrash(scene,true);
}
function spawnRandomTrash(scene,silent=false) {
  const idx = Phaser.Math.Between(0, TRASH_ITEMS.length - 1);
  const type = TRASH_ITEMS[idx];
  const colors = {Papel:0xfffffa, 'Plástico':0xffd57e, 'Vidro':0xbfe1ff, 'Metal':0xd1d5da, 'Orgânico':0xa6d6a9};
  const x = Phaser.Math.Between(20, scene.scale.width-20);
  const y = Phaser.Math.Between(80, 420);
  const rect = scene.add.rectangle(x,y,28,28,colors[type.cat]).setStrokeStyle(2,0x08313a);
  rect.type = type.cat; rect.label = type.name;
  rect.setInteractive();
  trashGroup.add(rect);
  if(!silent) playSound('spawn');
}

function findTrashNearPlayer(){
  const list = trashGroup.getChildren();
  for(let t of list) if (Phaser.Math.Distance.Between(player.x, player.y, t.x, t.y) < 40) return t;
  return null;
}

function pickupItem(scene, trash) {
  carrying = {type: trash.type, label: trash.label};
  playSound('pickup');
  trash.destroy();
  showQuickText(scene, 'Pegou: ' + carrying.label, 0x00695c);
  updateHUD(scene);
}

function tryDeposit(scene, bin) {
  if (!carrying) return;
  if (carrying.type === bin.category) {
    score++;
    playSound('correct');
    showQuickText(scene, 'Correto!', 0x00796b);
  } else {
    lives--;
    playSound('wrong');
    showQuickText(scene, 'Errado!', 0xd32f2f);
    scene.cameras.main.shake(200, 0.01);
  }
  carrying = null;
  updateHUD(scene);
  checkLoseWin(scene);
}

/* ------------------ HUD / TIMER / SONS ------------------ */
function updateHUD(scene) {
  if (!scene.hud) {
    scene.hud = {
      timeText: scene.add.text(12,10,'Tempo: 0s',{font:'18px Arial', color:'#033240'}).setDepth(10),
      livesText: scene.add.text(12,36,'Vidas: 3',{font:'16px Arial', color:'#033240'}).setDepth(10),
      phaseText: scene.add.text(scene.scale.width-12,12,'Fase 1',{font:'18px Arial', color:'#033240'}).setOrigin(1,0).setDepth(10),
      carryingText: scene.add.text(scene.scale.width-12,36,'Item: -',{font:'14px Arial', color:'#033240'}).setOrigin(1,0).setDepth(10)
    };
  }
  scene.hud.timeText.setText('Tempo: ' + timer + 's');
  scene.hud.livesText.setText('Vidas: ' + lives);
  scene.hud.phaseText.setText('Fase ' + phase);
  scene.hud.carryingText.setText('Item: ' + (carrying ? carrying.label : '-'));
}

function onSecond(scene) {
  timer--;
  if (timer <= 0) { lives = 0; updateHUD(scene); checkLoseWin(scene); return; }
  updateHUD(scene);
  if (timer <= 10) {
    showCountdownBig(timer);
    playBeep();
    const s = scene.add.rectangle(scene.scale.width/2,scene.scale.height/2,scene.scale.width,scene.scale.height,0xff6666,0.08).setDepth(50);
    scene.tweens.add({ targets:s, alpha:0, duration:700, ease:'Sine.easeOut', onComplete: ()=> s.destroy() });
  }
}

/* big visual countdown */
function showCountdownBig(num){
  if (countdownOverlayElem) countdownOverlayElem.remove();
  countdownOverlayElem = document.createElement('div');
  countdownOverlayElem.className = 'countdown-bignum';
  countdownOverlayElem.id = 'countBig';
  countdownOverlayElem.innerText = num;
  document.body.appendChild(countdownOverlayElem);
  setTimeout(()=> { document.getElementById('countBig')?.remove(); countdownOverlayElem = null; }, 900);
}

/* beeps and sound effects (improved) */
function playBeep(){
  if (!audioCtx) return;
  const t = audioCtx.currentTime;
  const o = audioCtx.createOscillator(); const g = audioCtx.createGain();
  o.type='square'; o.frequency.setValueAtTime(880, t);
  g.gain.setValueAtTime(0.12, t);
  o.connect(g); g.connect(audioCtx.destination);
  o.start(t); o.stop(t + 0.12);
}
function playSound(name){
  if (!audioCtx) return;
  const t = audioCtx.currentTime;
  if (name === 'pickup' || name === 'spawn') {
    const o = audioCtx.createOscillator(); const g = audioCtx.createGain();
    o.type='triangle'; o.frequency.setValueAtTime(720, t); g.gain.setValueAtTime(0.06, t);
    o.connect(g); g.connect(audioCtx.destination);
    o.start(t); o.stop(t+0.06);
  } else if (name === 'correct') {
    const o = audioCtx.createOscillator(); const g = audioCtx.createGain();
    o.type='sine'; o.frequency.setValueAtTime(880, t); g.gain.setValueAtTime(0.12, t);
    o.connect(g); g.connect(audioCtx.destination); o.start(t); o.stop(t+0.16);
  } else if (name === 'wrong') {
    const o = audioCtx.createOscillator(); const g = audioCtx.createGain();
    o.type='sawtooth'; o.frequency.setValueAtTime(180, t); g.gain.setValueAtTime(0.16, t);
    o.connect(g); g.connect(audioCtx.destination); o.start(t); o.stop(t+0.22);
  } else if (name === 'win') {
    const seq = [660,880,990]; let start = t;
    seq.forEach((f,i)=> {
      const o = audioCtx.createOscillator(); const g = audioCtx.createGain();
      o.type='sine'; o.frequency.setValueAtTime(f, start + i*0.12); g.gain.setValueAtTime(0.12, start + i*0.12);
      o.connect(g); g.connect(audioCtx.destination); o.start(start + i*0.12); o.stop(start + i*0.12 + 0.11);
    });
  } else if (name === 'lose') {
    const o = audioCtx.createOscillator(); const g = audioCtx.createGain();
    o.type='sine'; o.frequency.setValueAtTime(160, t); g.gain.setValueAtTime(0.18, t);
    o.connect(g); g.connect(audioCtx.destination); o.start(t); o.stop(t+0.6);
  }
}

/* ------------------ CHECK WIN/LOSE & PHASES ------------------ */
function checkLoseWin(scene) {
  if (lives <= 0) {
    canInput = false; playSound('lose'); showEndOverlay(scene, false);
  } else {
    const needed = PHASE_NEEDED[phase];
    if (score >= needed) {
      const elapsed = PHASE_TIMERS[phase] - timer;
      totalTimeTaken += elapsed;
      if (phase < maxPhases) {
        phase++; prepareNextPhase(scene);
      } else {
        // finished both phases; add remaining time from last phase
        totalTimeTaken += (PHASE_TIMERS[phase] - timer); // already added but safe
        canInput = false; playSound('win'); showEndOverlay(scene, true);
      }
    }
  }
}

function prepareNextPhase(scene) {
  trashGroup.clear(true,true);
  carrying = null; score = 0;
  timer = PHASE_TIMERS[phase]; warningPlayed = false;
  updateHUD(scene);
  spawnMultipleTrash(scene, PHASE_SPAWN[phase]);
  showQuickText(scene, 'Fase ' + phase + '!', 0x035f6b);
}

/* ------------------ END / SAVE SCORE ------------------ */
function showEndOverlay(scene, win) {
  stopMusic();
  const overlay = document.createElement('div'); overlay.className='overlay'; overlay.style.zIndex=9999;
  const msg = win ? 'Você salvou o planeta!' : 'O planeta colapsou';
  const sub = win ? `Greta está feliz :) Tempo total: ${(totalTimeTaken).toFixed(1)}s` : 'Greta está triste...';
  overlay.innerHTML = `
    <div class="panel">
      <div class="big">${msg}</div>
      <div class="small">${sub}</div>
      <div style="display:flex;gap:8px;justify-content:center;margin-top:8px">
        <button id="replayBtn" class="retry-btn">${win? 'Jogar de novo' : 'Tentar novamente'}</button>
      </div>
      <div style="margin-top:12px">
        <div style="font-weight:700">Leaderboard</div>
        <div id="endLeaderboard" class="leaderboard">Carregando...</div>
      </div>
    </div>
  `;
  document.body.appendChild(overlay);
  if (win && playerName) saveScoreOnline(playerName, totalTimeTaken);
  renderLeaderboardEnd();
  document.getElementById('replayBtn').addEventListener('click', ()=> { overlay.remove(); restartGame(scene); });
}

function renderLeaderboardEnd() {
  const el = document.getElementById('endLeaderboard'); if (!el) return;
  if (FIREBASE_DB_URL) {
    // fetch online
    fetch(FIREBASE_DB_URL + '/scores.json')
      .then(r=>r.json()).then(data=>{
        if(!data){ el.innerHTML='Nenhum score ainda.'; return; }
        const arr = Object.values(data); arr.sort((a,b)=> a.time - b.time);
        populateLeaderboardHtml(el, arr.slice(0,10));
      }).catch(()=> { fallbackLocalRender(el); });
  } else fallbackLocalRender(el);
}
function fallbackLocalRender(el) {
  const raw = localStorage.getItem('gc_leaderboard') || '[]';
  const arr = JSON.parse(raw); arr.sort((a,b)=> a.time - b.time);
  populateLeaderboardHtml(el, arr.slice(0,10));
}

function saveScoreOnline(name, time) {
  const payload = { name, time: Number(time), date: (new Date()).toISOString() };
  // save local too
  const raw = localStorage.getItem('gc_leaderboard') || '[]';
  const arr = JSON.parse(raw); arr.push(payload); localStorage.setItem('gc_leaderboard', JSON.stringify(arr));
  if (!FIREBASE_DB_URL) return;
  // POST to Firebase Realtime DB; requires the DB to allow writes (rules)
  fetch(FIREBASE_DB_URL + '/scores.json', {
    method: 'POST',
    headers: { 'Content-Type':'application/json' },
    body: JSON.stringify(payload)
  }).then(()=> setTimeout(()=> { renderLeaderboard(); renderLeaderboardEnd(); }, 600)).catch(()=> { /* ignore network errors */ });
}

/* ------------------ RESTART ------------------ */
function restartGame(scene) {
  trashGroup.clear(true,true); carrying = null;
  score = 0; lives = 3; phase = 1; totalTimeTaken = 0; canInput = true;
  scene.scene.restart();
}

/* ------------------ TWEENS / UI helpers ------------------ */
function showQuickText(scene, text, color=0x000000) {
  const txt = scene.add.text(scene.scale.width/2,160,text,{font:'18px Arial',color:'#ffffff',backgroundColor:'#00000077',padding:6}).setOrigin(0.5).setDepth(50);
  scene.tweens.add({ targets: txt, alpha: 0, duration:1200, delay:700, onComplete: ()=> txt.destroy() });
}

/* ------------------ MUSIC (background) ------------------ */
function tryStartMusic() {
  if (!audioCtx) return;
  if (musicBuffer) {
    musicSource = audioCtx.createBufferSource();
    musicSource.buffer = musicBuffer;
    const g = audioCtx.createGain(); g.gain.value = 0.6;
    musicSource.connect(g); g.connect(audioCtx.destination);
    musicSource.loop = true; musicSource.start(0);
  } else {
    // generate simple ambient loop (inspired vibe — não-copyright)
    // low pad + soft arpeggio
    const pad = audioCtx.createOscillator(); const gpad = audioCtx.createGain();
    pad.type='sine'; pad.frequency.value = 110; gpad.gain.value = 0.02;
    pad.connect(gpad); gpad.connect(audioCtx.destination); pad.start();
    const arp = audioCtx.createOscillator(); const garp = audioCtx.createGain();
    arp.type='sine'; arp.frequency.value = 440; garp.gain.value = 0.03;
    arp.connect(garp); garp.connect(audioCtx.destination); arp.start();
    musicSource = { stop: ()=> { try{ pad.stop(); arp.stop(); }catch(e){} } };
  }
}
function stopMusic() { try{ if (musicSource && musicSource.stop) musicSource.stop(0); musicSource = null; }catch(e){} }

/* ------------------ LOOP (update) ------------------ */
function update(time, delta) {
  const scene = this;
  if (!canInput) return;
  if (!scene.hud) updateHUD(scene);

  const vel = 180;
  player.setVelocity(0,0);
  if ((cursors && cursors.left && cursors.left.isDown) || mobileControls._leftDown) player.setVelocityX(-vel);
  else if ((cursors && cursors.right && cursors.right.isDown) || mobileControls._rightDown) player.setVelocityX(vel);

  if (cursors.up && cursors.up.isDown) player.setVelocityY(-120);
  else if (cursors.down && cursors.down.isDown) player.setVelocityY(120);

  if (Phaser.Input.Keyboard.JustDown(cursors.space)) {
    if (!carrying) { const near = findTrashNearPlayer(); if (near) pickupItem(scene, near); }
    else { for (let b of bins) if (Phaser.Geom.Intersects.RectangleToRectangle(player.getBounds(), b.shape.getBounds())) { tryDeposit(scene, b); break; } }
  }

  if (trashGroup.getChildren().length < 3) spawnMultipleTrash(scene, phase === 2 ? 6 : 3);
}

/* ------------------ END OF GAME SCRIPT ------------------ */
</script>
</body>
</html>

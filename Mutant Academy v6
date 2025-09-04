<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Mutant Academy — Danger Room V3</title>
<style>
  /* ===== THEME & LAYOUT ===== */
  :root{
    --bg:#041021;
    --panel:#071829;
    --glass: rgba(255,255,255,0.03);
    --muted:#a9c1c9;
    --accent:#6ee7b7;
    --accent2:#7cc1ff;
    --danger:#ff6b6b;
    --success:#9ef0c8;
    --gold:#ffd166;
    --card-radius:12px;
    --font-sans: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
  }
  *{box-sizing:border-box}
  html,body{height:100%;margin:0;font-family:var(--font-sans);background:
    radial-gradient(800px 400px at 10% 10%, rgba(110,231,183,0.02), transparent 6%),
    linear-gradient(180deg,var(--bg), #00111a 70%);
    color:#e9fbf6;display:flex;align-items:flex-start;justify-content:center;padding:18px}
  .app{width:100%;max-width:980px;border-radius:14px;padding:14px;border:1px solid rgba(255,255,255,0.03);background:linear-gradient(180deg, rgba(255,255,255,0.01), rgba(255,255,255,0.008)); box-shadow:0 20px 60px rgba(0,0,0,0.6)}
  .header{display:flex;justify-content:space-between;align-items:center}
  .logo{width:64px;height:64px;border-radius:14px;background:linear-gradient(135deg,var(--accent),var(--accent2));display:flex;align-items:center;justify-content:center;font-weight:900;color:#012028;font-size:20px}
  h1{margin:6px 0;font-size:20px}
  .hint{color:var(--muted);font-size:13px}
  .layout{display:grid;grid-template-columns:1fr 360px;gap:12px;margin-top:12px}
  @media(max-width:920px){ .layout{grid-template-columns:1fr} .rightCol{order:2} }

  /* panels */
  .panel{background:linear-gradient(180deg, rgba(255,255,255,0.01), rgba(255,255,255,0.006)); border-radius:var(--card-radius); padding:12px; border:1px solid rgba(255,255,255,0.03)}
  .muted{color:var(--muted);font-size:13px}
  .powerGrid{display:grid;grid-template-columns:1fr 1fr;gap:8px}
  .btn{display:inline-block;padding:10px 12px;border-radius:10px;background:#08131a;border:1px solid rgba(255,255,255,0.03);cursor:pointer;color:var(--text);font-weight:700}
  .btn:disabled{opacity:.45;cursor:not-allowed}
  .row{display:flex;gap:8px;align-items:center}
  .col{flex:1}

  /* player/enemy UI */
  .statRow{display:flex;gap:8px;align-items:center}
  .avatar{width:84px;height:84px;border-radius:12px;background:rgba(255,255,255,0.02);display:flex;align-items:center;justify-content:center;font-size:44px;transition:transform .18s ease}
  .hpbar{height:14px;background:rgba(255,255,255,0.02);border-radius:10px;overflow:hidden;border:1px solid rgba(255,255,255,0.03)}
  .fill{height:100%;transition:width .35s ease;background:linear-gradient(90deg,var(--accent),#15b89a)}
  .fill.enemy{background:linear-gradient(90deg,#ff7b7b,#ff4d4d)}

  /* HUD */
  .hud{display:flex;gap:8px;align-items:center;justify-content:space-between;margin-top:6px}
  .badge{padding:6px 10px;border-radius:999px;background:rgba(255,255,255,0.02);border:1px solid rgba(255,255,255,0.03);font-size:13px}

  /* action buttons */
  .actions{display:flex;gap:8px;flex-wrap:wrap;margin-top:8px}
  .action{flex:1;padding:10px;border-radius:10px;background:#071727;border:1px solid rgba(255,255,255,0.03);cursor:pointer;text-align:center}
  .action:disabled{opacity:.45;cursor:not-allowed}
  .secondary{background:#071225}

  /* log */
  .log{height:220px;overflow:auto;padding:8px;border-radius:8px;background:linear-gradient(180deg, rgba(255,255,255,0.01), transparent);font-size:13px;color:var(--muted)}

  /* inventory */
  .inv{display:flex;gap:8px;flex-wrap:wrap;margin-top:8px}
  .item{padding:8px;border-radius:8px;background:rgba(255,255,255,0.02);border:1px solid rgba(255,255,255,0.03);min-width:80px;text-align:center;cursor:pointer}

  /* scene backgrounds */
  .scene { border-radius:10px;padding:10px;margin-top:12px; color:var(--muted) }
  .scene.training{ background: linear-gradient(180deg, rgba(20,45,70,0.08), rgba(10,20,30,0.03)); border:1px solid rgba(255,255,255,0.02) }
  .scene.labo{ background: linear-gradient(180deg, rgba(10,30,40,0.06), rgba(0,10,18,0.02)); border:1px solid rgba(255,255,255,0.02) }
  .scene.boss{ background: linear-gradient(180deg, rgba(90,10,10,0.06), rgba(0,0,0,0.02)); border:1px solid rgba(255,255,255,0.02) }

  /* floating damage */
  .floating{position:fixed;pointer-events:none;font-weight:900;text-shadow:0 6px 14px rgba(0,0,0,0.6);animation:floatUp 900ms ease-out forwards}
  @keyframes floatUp{from{opacity:1;transform:translate(-50%,0) scale(1)}to{opacity:0;transform:translate(-50%,-60px) scale(1.05)}}

  /* attack animation */
  .attackAnim{position:fixed;padding:8px 12px;border-radius:10px;background:rgba(255,255,255,0.02);font-weight:900;z-index:9999; transform:translate(-50%,-50%); transition:transform .45s cubic-bezier(.2,.9,.2,1),opacity .45s}
  .glow { box-shadow:0 0 22px rgba(255,200,120,0.16); transition:box-shadow .24s ease; }

  /* small helpers */
  .muted2{color:rgba(255,255,255,0.65);font-size:12px}
  .center{display:flex;align-items:center;justify-content:center}
  .hidden{display:none}
</style>
</head>
<body>
<div class="app" role="application" aria-label="Mutant Academy Danger Room v3">
  <div class="header">
    <div style="display:flex;gap:12px;align-items:center">
      <div class="logo">MA</div>
      <div>
        <h1>Mutant Academy — Danger Room (V3)</h1>
        <div class="hint">Choisis un pouvoir, explore les salles, ramasse des objets et bats le boss final.</div>
      </div>
    </div>
    <div class="badge">v3 — roguelite</div>
  </div>

  <div class="layout">
    <!-- LEFT: main flow -->
    <div>
      <!-- START PANEL -->
      <div id="startPanel" class="panel">
        <div style="display:flex;justify-content:space-between;align-items:center">
          <div><div class="muted">1 • Choix du pouvoir</div><div class="muted2" style="margin-top:6px">Chaque pouvoir: 2 usages (entraînement + final).</div></div>
          <div id="chosenBadge" class="badge">Aucun</div>
        </div>

        <div style="margin-top:12px" class="powerGrid" id="powerGrid"></div>

        <hr style="border:none;border-top:1px solid rgba(255,255,255,0.04);margin:12px 0">

        <div style="display:flex;gap:8px;align-items:center">
          <div class="muted">2 • Difficulté</div>
          <select id="difficulty" style="margin-left:auto" class="badge">
            <option value="facile">😃 Facile</option>
            <option value="normal" selected>😐 Normal</option>
            <option value="difficile">😈 Difficile</option>
          </select>
        </div>

        <div style="margin-top:12px" class="row">
          <button id="startBtn" class="btn" disabled>▶️ Démarrer</button>
          <button class="btn" onclick="resetDemo()">♻️ Réinitialiser</button>
        </div>
        <div class="muted" style="margin-top:8px">Après chaque victoire tu choisiras un chemin : Combattre / Fouiller / Surprise.</div>
      </div>

      <!-- GAME PANEL -->
      <div id="gamePanel" class="panel hidden">
        <div class="scene training" id="sceneHeader">
          <div style="display:flex;justify-content:space-between;align-items:center">
            <div><div class="muted">Mission</div><div id="missionTitle" style="font-weight:800;margin-top:6px">—</div></div>
            <div class="badge" id="stageBadge">Étape 0</div>
          </div>
        </div>

        <div style="display:flex;gap:12px;margin-top:12px;align-items:flex-start">
          <div style="flex:1">
            <div class="statRow" style="gap:12px;align-items:center">
              <div class="avatar" id="playerAvatar">🦸</div>
              <div style="flex:1">
                <div style="display:flex;justify-content:space-between;align-items:center">
                  <div><strong id="playerName">Élève</strong></div>
                  <div class="muted">PV: <span id="playerPV"></span>/<span id="playerMax"></span></div>
                </div>
                <div class="hpbar" style="margin-top:8px"><div id="playerFill" class="fill" style="width:100%"></div></div>
                <div class="muted" style="margin-top:6px" id="powerNote">Pouvoir: — (2 usages)</div>
              </div>
            </div>

            <!-- inventory -->
            <div style="margin-top:10px">
              <div class="muted">Inventaire</div>
              <div class="inv" id="inventory"></div>
            </div>

            <!-- choices after victory -->
            <div id="choicePanel" style="margin-top:12px" class="hidden panel">
              <div class="muted">Après la victoire, choisis une porte :</div>
              <div class="row" style="margin-top:8px">
                <button class="btn" onclick="choosePath('fight')">⚔️ Affronter</button>
                <button class="btn" onclick="choosePath('loot')">💊 Fouiller</button>
                <button class="btn" onclick="choosePath('surprise')">❓ Surprise</button>
              </div>
            </div>

            <!-- actions -->
            <div id="actionArea" style="margin-top:12px"></div>

            <!-- log -->
            <div style="margin-top:12px">
              <div class="muted">Historique</div>
              <div id="log" class="log"></div>
            </div>
          </div>

          <!-- RIGHT: enemy & status -->
          <div class="rightCol" style="width:320px">
            <div class="panel">
              <div class="statRow">
                <div class="avatar" id="enemyAvatar">🤖</div>
                <div style="flex:1">
                  <div style="display:flex;justify-content:space-between;align-items:center">
                    <div><strong id="enemyName">Aucun</strong></div>
                    <div class="muted">PV: <span id="enemyPV"></span>/<span id="enemyMax"></span></div>
                  </div>
                  <div class="hpbar" style="margin-top:8px"><div id="enemyFill" class="fill enemy" style="width:0%"></div></div>
                  <div class="muted" style="margin-top:6px" id="enemyNote">—</div>
                </div>
              </div>

              <div style="margin-top:10px">
                <div class="muted">Statut</div>
                <div class="muted2" id="statusNote" style="margin-top:6px">—</div>
                <div class="hud" style="margin-top:10px">
                  <div class="badge">Score: <span id="score">0</span></div>
                  <div class="badge">Pouvoirs restants: <span id="usesLeft">2</span></div>
                </div>
              </div>
            </div>

            <div class="panel" style="margin-top:12px">
              <div class="muted">Raccourcis</div>
              <div style="margin-top:8px;display:flex;gap:8px">
                <button id="btnUsePower" class="btn" onclick="usePower()" disabled>✨ Utiliser pouvoir</button>
                <button class="btn" onclick="showStatus()">📋 Statut</button>
              </div>
              <div class="muted" style="margin-top:8px">Objets : clique pour utiliser dans le combat (si applicable).</div>
            </div>
          </div>
        </div>

      </div>

      <!-- END PANEL -->
      <div id="endPanel" class="panel hidden" style="text-align:center;margin-top:12px">
        <h2 id="endTitle">—</h2>
        <p id="endText" class="muted"></p>
        <div style="margin-top:12px"><button class="btn" onclick="location.reload()">🔁 Rejouer</button></div>
      </div>
    </div>

    <!-- RIGHT: reserved for visuals on small screens -->
    <div class="rightCol"></div>
  </div>
</div>

<script>
/* ==========================
   DATA: powers, enemies, items
   ========================== */
const POWERS = {
  telekinesis:{id:'telekinesis',emoji:'🧠',name:'Télékinésie',desc:'Stun (rate 1 tour) / inflige moyenne',uses:2,bonus:{stun:1,damage:12}},
  claws:{id:'claws',emoji:'🗡️',name:'Griffes',desc:'+8 dégâts sur votre prochaine attaque',uses:2,bonus:{flat:8}},
  speed:{id:'speed',emoji:'⚡',name:'Vitesse',desc:'Donne une action supplémentaire immédiate',uses:2,bonus:{extraAction:true}},
  ice:{id:'ice',emoji:'❄️',name:'Glace',desc:'Gèle l’ennemi 1 tour (empêche riposte)',uses:2,bonus:{freeze:1}},
  pyro:{id:'pyro',emoji:'🔥',name:'Pyro',desc:'Inflige brûlure 2 tours (3 dégâts / tour)',uses:2,bonus:{burn:2,burndmg:3}}
};

const ENCOUNTERS = [
  {id:'robot1',name:"Robot d'entraînement",emoji:'🤖',pv:18,dmg:[2,4],special:null,note:'IA d’entraînement'},
  {id:'drone',name:"Drone avancé",emoji:'🛸',pv:22,dmg:[3,5],special:{type:'laser',chance:0.18,damage:8},note:'Peut tirer un laser chargé'},
  {id:'mutant1',name:"Voleur mutant",emoji:'🦹',pv:24,dmg:[3,6],special:{type:'evade',chance:0.15},note:'Peut esquiver partiellement'},
  // bosses pool
  {id:'magneto',name:"Magneto",emoji:'🧲',pv:46,dmg:[4,8],special:{type:'magburst',chance:0.22,damage:10},note:'Champ magnétique puissant'},
  {id:'mystique',name:"Mystique",emoji:'🌀',pv:34,dmg:[3,7],special:{type:'mimic',chance:0.2},note:'Peut copier/imiter ton attaque'},
  {id:'sentinel',name:"Sentinel",emoji:'🤖',pv:56,dmg:[6,10],special:{type:'heavy',chance:0.2,damage:12},note:'Très puissant mais lent'}
];

const ITEMS = {
  potion:{id:'potion',emoji:'💊',name:'Sérum',desc:'+10 PV',useable:true,apply:(s)=>{ s.player.hp = Math.min(s.player.maxHp, s.player.hp + 10); log(`💚 Sérum utilisé : +10 PV (PV = ${s.player.hp}/${s.player.maxHp}).`); }},
  shield:{id:'shield',emoji:'🛡️',name:'Bouclier',desc:'Réduit le prochain dégât de moitié',useable:true,apply:(s)=>{ s.player.shield=true; log('🛡️ Bouclier activé : prochain dégât réduit de moitié.'); }},
  boost:{id:'boost',emoji:'⚡',name:'Booster',desc:'+5 dégâts pendant 2 tours',useable:true,apply:(s)=>{ s.player.boost=2; log('⚡ Booster appliqué : +5 dégâts pendant 2 tours.'); }}
};

/* ==========================
   GAME STATE
   ========================== */
let GAME = {
  difficulty:'normal',
  chosenPower:null,
  powerUsesLeft:0,
  player:{name:'Élève',avatar:'🦸',hp:0,maxHp:0,shield:false,boost:0,clawsNext:0,extraAction:false,evade:0},
  enemy:null,
  enemyState:{hp:0,maxHp:0,stunned:0,burn:0},
  inventory:[], // array of item ids
  score:0,
  step:0, // number of encounters completed
  inCombat:false,
  pathChoicesLeft:3 // before final
};

/* ==========================
   UI refs
   ========================== */
const ui = {
  powerGrid:document.getElementById('powerGrid'),
  startBtn:document.getElementById('startBtn'),
  chosenBadge:document.getElementById('chosenBadge'),
  startPanel:document.getElementById('startPanel'),
  gamePanel:document.getElementById('gamePanel'),
  missionTitle:document.getElementById('missionTitle'),
  stageBadge:document.getElementById('stageBadge'),
  playerAvatar:document.getElementById('playerAvatar'),
  playerPV:document.getElementById('playerPV'),
  playerMax:document.getElementById('playerMax'),
  playerFill:document.getElementById('playerFill'),
  powerNote:document.getElementById('powerNote'),
  inventory:document.getElementById('inventory'),
  actionArea:document.getElementById('actionArea'),
  log:document.getElementById('log'),
  enemyAvatar:document.getElementById('enemyAvatar'),
  enemyName:document.getElementById('enemyName'),
  enemyPV:document.getElementById('enemyPV'),
  enemyMax:document.getElementById('enemyMax'),
  enemyFill:document.getElementById('enemyFill'),
  enemyNote:document.getElementById('enemyNote'),
  score:document.getElementById('score'),
  usesLeft:document.getElementById('usesLeft'),
  btnUsePower:document.getElementById('btnUsePower'),
  choicePanel:document.getElementById('choicePanel'),
  statusNote:document.getElementById('statusNote'),
  sceneHeader:document.getElementById('sceneHeader'),
  endPanel:document.getElementById('endPanel'),
  endTitle:document.getElementById('endTitle'),
  endText:document.getElementById('endText')
};

/* ==========================
   BOOT: render power choices
   ========================== */
function boot(){
  ui.powerGrid.innerHTML = '';
  Object.values(POWERS).forEach(p=>{
    const b = document.createElement('div');
    b.className='panel';
    b.style.cursor='pointer';
    b.innerHTML = `<div style="display:flex;gap:8px;align-items:center">
      <div style="font-size:28px">${p.emoji}</div>
      <div style="flex:1">
        <div style="font-weight:800">${p.name}</div>
        <div class="muted" style="margin-top:6px">${p.desc}</div>
      </div>
    </div>`;
    b.onclick = ()=>selectPower(p.id,b);
    ui.powerGrid.appendChild(b);
  });
}
boot();

/* select power */
function selectPower(id,elem){
  GAME.chosenPower = POWERS[id];
  GAME.powerUsesLeft = GAME.chosenPower.uses;
  GAME.player.avatar = GAME.chosenPower.emoji;
  Array.from(ui.powerGrid.children).forEach(c=>c.style.opacity=.5);
  elem.style.opacity = 1;
  ui.chosenBadge.textContent = `${GAME.chosenPower.emoji} ${GAME.chosenPower.name}`;
  ui.startBtn.disabled = false;
  log(`✨ Pouvoir choisi : ${GAME.chosenPower.name} (usages : ${GAME.powerUsesLeft})`);
}

/* start */
ui.startBtn.onclick = ()=>{
  const diff = document.getElementById('difficulty').value;
  GAME.difficulty = diff;
  // set HP by difficulty
  GAME.player.maxHp = diff==='facile'?48:(diff==='difficile'?36:40);
  GAME.player.hp = GAME.player.maxHp;
  GAME.player.shield = false; GAME.player.boost = 0; GAME.player.clawsNext=0; GAME.player.extraAction=false;
  GAME.inventory = ['potion','shield']; // starter items
  GAME.score = 0; GAME.step = 0; GAME.inCombat = false; GAME.pathChoicesLeft = 2;
  GAME.powerUsesLeft = GAME.chosenPower ? GAME.chosenPower.uses : 0;
  ui.startPanel.classList.add('hidden');
  ui.gamePanel.classList.remove('hidden');
  ui.choicePanel.classList.add('hidden');
  updateAll();
  nextEncounter(); // first encounter
};

/* reset (debug) */
function resetDemo(){ location.reload(); }

/* ==========================
   CORE: encounter flow
   ========================== */
function nextEncounter(){
  GAME.step++;
  // choose enemy: early: easy; later maybe boss depending on step
  let enemyTemplate;
  if(GAME.step === 1) enemyTemplate = ENCOUNTERS.find(e=>e.id==='robot1');
  else if(GAME.step === 2) enemyTemplate = ENCOUNTERS.find(e=>e.id==='drone');
  else {
    // before final you choose paths; but in streamlined flow we will either let the user pick options that can spawn fights
    // if pathChoicesLeft reached 0 => boss
    if(GAME.pathChoicesLeft <= 0) {
      enemyTemplate = pickBoss();
    } else {
      // default next: mutant or random advanced enemy
      const pool = ENCOUNTERS.filter(e=>['mutant1','drone','robot1'].indexOf(e.id)===-1);
      enemyTemplate = ENCOUNTERS.find(e=>e.id==='mutant1');
    }
  }
  spawnEnemy(enemyTemplate);
  GAME.inCombat = true;
  ui.choicePanel.classList.add('hidden');
  ui.sceneHeader.className = 'scene training';
  ui.missionTitle.textContent = `Danger Room — Rencontre ${GAME.step}`;
  ui.stageBadge.textContent = `Étape ${GAME.step}`;
  log(`🚪 Tu entres dans la salle — ${enemyTemplate.name} t'attend.`);
  updateAll();
  renderCombatActions();
}

/* pick boss randomly */
function pickBoss(){
  const bosses = ENCOUNTERS.filter(e=>['magneto','mystique','sentinel'].includes(e.id));
  return bosses[Math.floor(Math.random()*bosses.length)];
}

/* spawn enemy instance */
function spawnEnemy(tmpl){
  GAME.enemy = {...tmpl};
  GAME.enemyState.hp = tmpl.pv;
  GAME.enemyState.maxHp = tmpl.pv;
  GAME.enemyState.stunned = 0;
  GAME.enemyState.burn = 0;
  updateAll();
}

/* ==========================
   UI updates
   ========================== */
function updateAll(){
  ui.playerAvatar.textContent = GAME.player.avatar;
  ui.playerPV.textContent = GAME.player.hp;
  ui.playerMax.textContent = GAME.player.maxHp;
  ui.playerFill.style.width = Math.max(0, (GAME.player.hp / GAME.player.maxHp * 100)) + '%';
  ui.inventory.innerHTML = '';
  GAME.inventory.forEach((it,idx)=>{
    const i = ITEMS[it];
    const el = document.createElement('div');
    el.className = 'item';
    el.innerHTML = `<div style="font-size:20px">${i.emoji}</div><div style="font-weight:700">${i.name}</div><div class="muted" style="font-size:12px">${i.desc}</div>`;
    el.onclick = ()=>useItem(it, idx);
    ui.inventory.appendChild(el);
  });
  if(GAME.enemy){
    ui.enemyAvatar.textContent = GAME.enemy.emoji;
    ui.enemyName.textContent = GAME.enemy.name;
    ui.enemyPV.textContent = GAME.enemyState.hp;
    ui.enemyMax.textContent = GAME.enemyState.maxHp;
    ui.enemyFill.style.width = Math.max(0, (GAME.enemyState.hp / GAME.enemyState.maxHp * 100)) + '%';
    ui.enemyNote.textContent = GAME.enemy.note || '';
  } else {
    ui.enemyAvatar.textContent = '—';
    ui.enemyName.textContent = 'Aucun';
    ui.enemyPV.textContent = '—';
    ui.enemyMax.textContent = '—';
    ui.enemyFill.style.width = '0%';
    ui.enemyNote.textContent = '—';
  }
  ui.score.textContent = GAME.score;
  ui.usesLeft.textContent = GAME.powerUsesLeft;
  ui.btnUsePower.disabled = !(GAME.powerUsesLeft>0 && GAME.inCombat);
  ui.powerNote.textContent = GAME.chosenPower ? `${GAME.chosenPower.desc} — usages restants: ${GAME.powerUsesLeft}` : 'Pouvoir: —';
  ui.statusNote.textContent = `Shield: ${GAME.player.shield? 'ON' : 'OFF'} • Boost: ${GAME.player.boost} tours • Claws queued: ${GAME.player.clawsNext>0?'oui':''}`;
}

/* ==========================
   ACTIONS: combat UI and operations
   ========================== */
function renderCombatActions(){
  ui.actionArea.innerHTML = '';
  const aAttack = document.createElement('button'); aAttack.className='action'; aAttack.textContent='👊 Attaque légère (2-4)'; aAttack.onclick = ()=>playerAttack('light');
  const aHeavy = document.createElement('button'); aHeavy.className='action'; aHeavy.textContent='💥 Coup fort (4-8)'; aHeavy.onclick = ()=>playerAttack('heavy');
  const aDef = document.createElement('button'); aDef.className='action secondary'; aDef.textContent='🛡️ Défendre (réduit dégât)'; aDef.onclick = ()=>playerDefend();
  const aItem = document.createElement('button'); aItem.className='action secondary'; aItem.textContent='🎒 Ouvrir inventaire'; aItem.onclick = ()=>log('📦 Utilise un objet depuis l’inventaire (clique dessus).');
  ui.actionArea.appendChild(aAttack); ui.actionArea.appendChild(aHeavy); ui.actionArea.appendChild(aDef); ui.actionArea.appendChild(aItem);
  // power button managed separately
  ui.btnUsePower.disabled = !(GAME.powerUsesLeft>0 && GAME.inCombat);
}

/* random helper */
function rnd(min,max){ return Math.floor(Math.random()*(max-min+1))+min; }

/* floating damage */
function spawnFloating(targetEl, text, color='#ffcccc'){
  if(!targetEl) return;
  const r = targetEl.getBoundingClientRect();
  const f = document.createElement('div');
  f.className = 'floating';
  f.textContent = text;
  f.style.left = (r.left + r.width/2) + 'px';
  f.style.top = (r.top + 8) + 'px';
  f.style.color = color;
  document.body.appendChild(f);
  setTimeout(()=>{ f.remove(); }, 900);
}

/* animate attack between two elements */
function animateAttack(fromEl, toEl, icon, cb){
  if(!fromEl || !toEl){ if(cb) cb(); return; }
  const r1 = fromEl.getBoundingClientRect();
  const r2 = toEl.getBoundingClientRect();
  const anim = document.createElement('div');
  anim.className = 'attackAnim';
  anim.textContent = icon;
  anim.style.left = (r1.left + r1.width/2) + 'px';
  anim.style.top = (r1.top + r1.height/2) + 'px';
  anim.style.opacity = 1;
  document.body.appendChild(anim);
  requestAnimationFrame(()=>{
    anim.style.transform = `translate(${r2.left + r2.width/2 - (r1.left + r1.width/2)}px, ${r2.top + r2.height/2 - (r1.top + r1.height/2)}px)`;
    anim.style.opacity = 0.95;
  });
  setTimeout(()=>{ toEl.classList.add('glow'); setTimeout(()=>toEl.classList.remove('glow'),220); anim.remove(); if(cb) cb(); }, 420);
}

/* player attack */
function playerAttack(type){
  if(!GAME.inCombat || !GAME.enemy) return;
  // base damage
  let dmg = type==='light'? rnd(2,4) : rnd(4,8);
  // boost from items
  if(GAME.player.boost > 0){ dmg += 5; GAME.player.boost--; log('⚡ Booster actif : +5 dégâts (reste '+GAME.player.boost+' tours)'); }
  // queued claws
  if(GAME.player.clawsNext > 0){ dmg += GAME.player.clawsNext; GAME.player.clawsNext = 0; log('🗡️ Griffes : bonus appliqué.'); }
  // critical?
  const isCrit = Math.random() < 0.20; // 20% crit
  if(isCrit){ dmg *= 2; log('✨ Coup critique ! Dégâts doublés.'); spawnFloating(ui.enemyFill, '✨CRIT✨', '#fff3a6'); }
  // apply to enemy with animation
  animateAttack(ui.playerAvatar, ui.enemyFill, GAME.player.avatar, ()=>{
    // apply enemy special evade chance
    if(GAME.enemy.special && GAME.enemy.special.type === 'evade'){
      if(Math.random() < GAME.enemy.special.chance){
        log(`🌀 ${GAME.enemy.name} esquive partiellement ton attaque ! Dégâts réduits.`); dmg = Math.floor(dmg/2);
      }
    }
    GAME.enemyState.hp -= dmg;
    spawnFloating(ui.enemyFill, `-${dmg}`);
    log(`🦸 Tu infliges ${dmg} dégâts à ${GAME.enemy.name}.`);
    updateAll();
    // process burn tick if any (enemy)
    setTimeout(()=> postPlayerAction(), 360);
  });
}

/* player defend */
function playerDefend(){
  GAME.player.evade = 0.35; // 35% damage reduction as a dodge-like
  log('🛡️ Tu prends une position défensive (prochain coup réduit).');
  // enemy acts after short delay
  setTimeout(()=> enemyTurn(), 450);
}

/* use item */
function useItem(itemId, idx){
  if(!itemId) return;
  const item = ITEMS[itemId];
  if(!item) return;
  // if not in combat, allow use (some items only in combat; our ITEMS apply anywhere)
  item.apply(GAME);
  // remove one from inventory
  GAME.inventory.splice(idx,1);
  updateAll();
}

/* use item click wrapper */
function useItemById(itemId){
  const idx = GAME.inventory.indexOf(itemId);
  if(idx>=0) useItem(itemId, idx);
}

/* use power */
function usePower(){
  if(GAME.powerUsesLeft <= 0 || !GAME.chosenPower) return;
  const p = GAME.chosenPower;
  GAME.powerUsesLeft--;
  updateAll();
  log(`✨ Tu actives ${p.emoji} ${p.name} (${GAME.powerUsesLeft} usages restants).`);
  // apply effect depending on power bonus
  if(p.bonus.stun){
    if(GAME.enemy){ GAME.enemyState.stunned = p.bonus.stun; log(`🧠 ${GAME.enemy.name} est assommé et rate ${p.bonus.stun} tour(s).`); }
  }
  if(p.bonus.freeze){
    if(GAME.enemy){ GAME.enemyState.stunned = p.bonus.freeze; log(`❄️ ${GAME.enemy.name} gelé pour ${p.bonus.freeze} tour(s).`); }
  }
  if(p.bonus.flat){
    // add to clawsNext
    GAME.player.clawsNext += p.bonus.flat;
    log(`🗡️ Griffes : +${p.bonus.flat} dégâts sur la prochaine attaque.`);
  }
  if(p.bonus.extraAction){
    GAME.player.extraAction = true;
    log('⚡ Vitesse : tu obtiens une action supplémentaire immédiate.');
  }
  if(p.bonus.burn){
    if(GAME.enemy){ GAME.enemyState.burn = p.bonus.burn; log(`🔥 Brûlure : ${GAME.enemy.name} recevra ${p.bonus.burndmg} PV pendant ${p.bonus.burn} tours.`); }
  }
  // if extra action, do not trigger enemy immediate turn; otherwise enemy acts
  if(!GAME.player.extraAction){
    setTimeout(()=> enemyTurn(), 420);
  } else {
    // consume extraAction on next real attack (player can press attack again)
    GAME.player.extraAction = false;
  }
  updateAll();
}

/* after player action check enemy death or burn */
function postPlayerAction(){
  // apply burn immediate tick (some powers cause burn starting immediately)
  if(GAME.enemyState.burn && GAME.enemyState.burn > 0){
    const bDam = GAME.chosenPower && GAME.chosenPower.bonus && GAME.chosenPower.bonus.burndmg ? GAME.chosenPower.bonus.burndmg : 3;
    GAME.enemyState.hp -= bDam;
    GAME.enemyState.burn--;
    log(`🔥 Brûlure : ${GAME.enemy.name} subit ${bDam} dégâts (reste ${GAME.enemyState.burn}).`);
    spawnFloating(ui.enemyFill, `-${bDam}`, '#ffb86b');
    updateAll();
  }
  // check enemy death
  if(GAME.enemyState.hp <= 0){
    winEncounter();
  } else {
    // enemy may have delayed reaction: if enemy stunned, skip
    if(GAME.enemyState.stunned && GAME.enemyState.stunned > 0){
      GAME.enemyState.stunned--;
      log(`💤 ${GAME.enemy.name} est assommé et manque son tour.`);
      updateAll();
    } else {
      setTimeout(()=> enemyTurn(), 420);
    }
  }
}

/* enemy turn */
function enemyTurn(){
  if(!GAME.inCombat || !GAME.enemy) return;
  if(GAME.enemyState.stunned && GAME.enemyState.stunned > 0){
    GAME.enemyState.stunned--;
    log(`💤 ${GAME.enemy.name} est encore assommé.`);
    return;
  }
  // enemy special chance
  if(GAME.enemy.special && Math.random() < GAME.enemy.special.chance){
    // apply special effect
    const sp = GAME.enemy.special;
    if(sp.type === 'laser' || sp.type === 'heavy' || sp.type === 'magburst'){
      // heavy damage
      const damage = sp.damage;
      applyDamageToPlayer(damage, GAME.enemy);
      log(`⚠️ ${GAME.enemy.name} utilise ${sp.type.toUpperCase()} et inflige ${damage} dégâts !`);
    } else if(sp.type === 'mimic'){
      // mimic: copy the last player's action? simplified: random effect
      const dmg = rnd(GAME.enemy.dmg[0], GAME.enemy.dmg[1]) + 2;
      applyDamageToPlayer(dmg, GAME.enemy);
      log(`🌀 ${GAME.enemy.name} imite ton style et inflige ${dmg} dégâts !`);
    } else {
      // fallback normal
      const dmg = rnd(GAME.enemy.dmg[0], GAME.enemy.dmg[1]);
      applyDamageToPlayer(dmg, GAME.enemy);
      log(`💥 ${GAME.enemy.name} attaque et inflige ${dmg} dégâts.`);
    }
  } else {
    // normal attack
    const dmg = rnd(GAME.enemy.dmg[0], GAME.enemy.dmg[1]);
    applyDamageToPlayer(dmg, GAME.enemy);
    log(`💥 ${GAME.enemy.name} attaque et inflige ${dmg} dégâts.`);
  }
  // apply post-damage checks
  updateAll();
  if(GAME.player.hp <= 0){
    loseGame();
  }
}

/* apply damage to player with shield/evade handling */
function applyDamageToPlayer(dmg, fromEnemy){
  // shield halves the damage (only once)
  if(GAME.player.shield){
    dmg = Math.ceil(dmg / 2);
    GAME.player.shield = false;
    log('🛡️ Ton bouclier réduit le dégât de moitié !');
  }
  // evade reduces by percentage
  if(GAME.player.evade && GAME.player.evade > 0){
    const reduced = Math.round(dmg * GAME.player.evade);
    dmg = Math.max(0, dmg - reduced);
    GAME.player.evade = 0;
    log(`↩️ Esquive : dégâts réduits de ${reduced}.`);
  }
  // apply to HP
  GAME.player.hp -= dmg;
  spawnFloating(ui.playerFill, `-${dmg}`, '#ff9aa2');
  // screen shake if heavy
  if(dmg >= 8) doScreenShake();
  updateAll();
}

/* win encounter */
function winEncounter(){
  GAME.inCombat = false;
  GAME.score += 10;
  log(`✅ ${GAME.enemy.name} vaincu ! Tu gagnes 10 points.`);
  GAME.enemy = null;
  updateAll();
  // present choices: fight / loot / surprise
  ui.choicePanel.classList.remove('hidden');
}

/* lose */
function loseGame(){
  GAME.inCombat = false;
  ui.gamePanel.classList.add('hidden');
  ui.endPanel.classList.remove('hidden');
  ui.endTitle.textContent = '💀 Échec à l’entraînement';
  ui.endText.textContent = `Tu as été mis KO. Score final : ${GAME.score}. Recommence pour t'améliorer !`;
  log('💀 Tu es tombé au combat — Fin de la session.');
}

/* choose path after victory */
function choosePath(choice){
  ui.choicePanel.classList.add('hidden');
  if(choice === 'fight'){
    // immediate fight: spawn a more advanced enemy
    log('⚔️ Tu choisis d’affronter un nouvel ennemi.');
    spawnEnemy(ENCOUNTERS.find(e=>e.id==='mutant1'));
    GAME.inCombat = true;
    renderCombatActions();
    updateAll();
  } else if(choice === 'loot'){
    // find item: random
    const loot = randomLoot();
    GAME.inventory.push(loot);
    log(`🔎 Fouille réussie : tu trouves ${ITEMS[loot].emoji} ${ITEMS[loot].name}.`);
    // next: allow player to choose next encounter or skip to next (we reduce pathChoicesLeft)
    GAME.pathChoicesLeft--;
    // give modest heal
    healBetween( (GAME.difficulty==='facile')?12:(GAME.difficulty==='difficile')?5:8 );
    setTimeout(()=> nextEncounter(), 700);
  } else {
    // surprise: random chance for trap or bonus
    if(Math.random() < 0.5){
      // bonus
      const loot2 = randomLoot();
      GAME.inventory.push(loot2);
      log(`🎁 Surprise chanceuse : tu gagnes ${ITEMS[loot2].emoji} ${ITEMS[loot2].name}.`);
    } else {
      // trap - small dmg
      const dmg = 6;
      GAME.player.hp = Math.max(0, GAME.player.hp - dmg);
      log(`⚠️ Surprise piégée : tu subis ${dmg} dégâts en ouvrant un coffre piégé.`);
      if(GAME.player.hp <= 0){ loseGame(); return; }
    }
    GAME.pathChoicesLeft--;
    healBetween( (GAME.difficulty==='facile')?12:(GAME.difficulty==='difficile')?5:8 );
    setTimeout(()=> nextEncounter(), 700);
  }
  updateAll();
}

/* random loot */
function randomLoot(){
  const pool = ['potion','shield','boost'];
  return pool[Math.floor(Math.random()*pool.length)];
}

/* heal between encounters */
function healBetween(amount){
  const prev = GAME.player.hp;
  GAME.player.hp = Math.min(GAME.player.maxHp, GAME.player.hp + amount);
  log(`💚 Recharge : +${GAME.player.hp - prev} PV (entre les salles).`);
  updateAll();
}

/* use item handler (from inventory click) */
function useItem(itemId, idx){
  if(!itemId) return;
  const item = ITEMS[itemId];
  if(!item) return;
  item.apply(GAME);
  // remove one (first occurrence)
  const index = GAME.inventory.indexOf(itemId);
  if(index >= 0) GAME.inventory.splice(index,1);
  updateAll();
}

/* quick wrapper when clicking inventory */
function useItem(idx){
  const it = GAME.inventory[idx];
  if(!it) return;
  useItemByIndex(idx);
}
function useItemByIndex(idx){
  const itemId = GAME.inventory[idx];
  if(!itemId) return;
  const item = ITEMS[itemId];
  if(!item) return;
  item.apply(GAME);
  GAME.inventory.splice(idx,1);
  updateAll();
}

/* UI item click binding (rebuild inventory with onclick) */
function bindInventoryClicks(){
  ui.inventory.innerHTML = '';
  GAME.inventory.forEach((it, idx)=>{
    const item = ITEMS[it];
    const el = document.createElement('div');
    el.className = 'item';
    el.innerHTML = `<div style="font-size:20px">${item.emoji}</div><div style="font-weight:700">${item.name}</div><div class="muted" style="font-size:12px">${item.desc}</div>`;
    el.onclick = ()=>{ item.apply(GAME); GAME.inventory.splice(idx,1); updateAll(); };
    ui.inventory.appendChild(el);
  });
}

/* end game on true victory (boss killed) */
function finalVictory(){
  ui.gamePanel.classList.add('hidden');
  ui.endPanel.classList.remove('hidden');
  ui.endTitle.textContent = '🏆 Succès — X-Men confirmé';
  let text = `Score : ${GAME.score}. Félicitations — tu as triomphé dans la Danger Room !`;
  // special final text if power used to kill boss
  if(GAME.powerUsesLeft < GAME.chosenPower.uses){
    text += `\nTon pouvoir ${GAME.chosenPower.name} a joué un rôle décisif dans la victoire.`;
  }
  ui.endText.textContent = text;
}

/* win encounter trigger (when enemy hp <= 0) */
function winEncounter(){
  GAME.inCombat = false;
  GAME.score += 15;
  log(`✅ Tu as vaincu l’ennemi ! Score +15 (total ${GAME.score}).`);
  // if this was a boss (id in bosses list), finish
  if(['magneto','mystique','sentinel'].includes(GAME.enemy.id)){
    finalVictory();
    return;
  }
  // show choices
  ui.choicePanel.classList.remove('hidden');
  updateAll();
}

/* gameplay helpers */
function doScreenShake(){
  const el = document.querySelector('.app');
  el.classList.add('shake');
  setTimeout(()=>el.classList.remove('shake'), 380);
}

/* logging utility */
function log(message){
  const d = document.createElement('div');
  d.innerHTML = message;
  ui.log.prepend(d);
}

/* show status */
function showStatus(){
  alert(`PV: ${GAME.player.hp}/${GAME.player.maxHp}\nInventaire: ${GAME.inventory.map(i=>ITEMS[i].name).join(', ') || 'vide'}\nPouvoir: ${GAME.chosenPower?GAME.chosenPower.name:'—'} (${GAME.powerUsesLeft} usages restants)\nScore: ${GAME.score}`);
}

/* usePower bound */
function usePower(){
  if(!GAME.chosenPower || GAME.powerUsesLeft <= 0) return alert('Pas de pouvoir restant.');
  // if not in combat allow use in preparation (we'll allow only in combat)
  if(!GAME.inCombat) return alert('Utilise le pouvoir en combat.');
  // apply and decrement
  GAME.powerUsesLeft--;
  const p = GAME.chosenPower;
  // apply effects (similar to earlier implementation)
  if(p.bonus.stun){ GAME.enemyState.stunned = p.bonus.stun; log(`🧠 ${GAME.enemy.name} est assommé ${p.bonus.stun} tour(s)`); }
  if(p.bonus.freeze){ GAME.enemyState.stunned = p.bonus.freeze; log(`❄️ ${GAME.enemy.name} gelé ${p.bonus.freeze} tour(s)`); }
  if(p.bonus.flat){ GAME.player.clawsNext += p.bonus.flat; log(`🗡️ ${p.name} : +${p.bonus.flat} dégâts sur la prochaine attaque`); }
  if(p.bonus.extraAction){ GAME.player.extraAction = true; log('⚡ Action supplémentaire disponible (utilise-la maintenant).'); }
  if(p.bonus.burn && p.bonus.burndmg){ GAME.enemyState.burn = p.bonus.burn; log(`🔥 Brûlure : ${GAME.enemy.name} subira ${p.bonus.burndmg} PV pendant ${p.bonus.burn} tours.`); }
  updateAll();
}

/* pick initial enemy action when encounter starts */
function renderCombatActions(){
  renderCombatActionsGeneric();
}

/* render combat actions generic */
function renderCombatActionsGeneric(){
  ui.actionArea.innerHTML = '';
  const btnLight = document.createElement('button'); btnLight.className='action'; btnLight.textContent='👊 Attaque légère'; btnLight.onclick = ()=>playerAttack('light');
  const btnHeavy = document.createElement('button'); btnHeavy.className='action'; btnHeavy.textContent='💥 Coup fort'; btnHeavy.onclick = ()=>playerAttack('heavy');
  const btnDef = document.createElement('button'); btnDef.className='action secondary'; btnDef.textContent='🛡️ Défendre'; btnDef.onclick = ()=>playerDefend();
  const btnInv = document.createElement('button'); btnInv.className='action secondary'; btnInv.textContent='🎒 Inventaire'; btnInv.onclick = ()=>bindInventoryClicks();
  ui.actionArea.appendChild(btnLight);
  ui.actionArea.appendChild(btnHeavy);
  ui.actionArea.appendChild(btnDef);
  ui.actionArea.appendChild(btnInv);
}

/* ==========================
   ITEMS: behavior
   ========================== */
const ITEMS = {
  potion:{id:'potion',emoji:'💊',name:'Sérum',desc:'+10 PV',apply:(game)=>{ const prev=game.player.hp; game.player.hp = Math.min(game.player.maxHp, game.player.hp + 10); log(`💊 Tu prends un Sérum : +${game.player.hp - prev} PV.`); }},
  shield:{id:'shield',emoji:'🛡️',name:'Bouclier',desc:'Réduit prochain dégât de moitié',apply:(game)=>{ game.player.shield = true; log('🛡️ Bouclier : prochain dégât réduit de moitié.'); }},
  boost:{id:'boost',emoji:'⚡',name:'Booster',desc:'+5 dégâts (2 tours)',apply:(game)=>{ game.player.boost = 2; log('⚡ Booster activé : +5 dégâts pendant 2 tours.'); }}
};

/* ==========================
   Start helper update loop
   ========================== */
setInterval(()=>{ updateAll(); bindInventoryClicks(); }, 700);

/* ==========================
   INITIAL BIND: btnUsePower hook
   ========================== */
ui.btnUsePower.onclick = ()=>usePower();

/* expose some functions for debugging/testing */
window.log = log;
window.useItemById = useItemById;

/* initial log */
log('ℹ️ Prêt — choisis un pouvoir puis Démarrer.');
</script>
</body>
</html>

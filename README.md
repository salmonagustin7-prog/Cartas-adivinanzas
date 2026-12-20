<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cartas Mentiroso</title>
<style>
  * { box-sizing: border-box; }
  body {
    margin: 0; padding: 12px;
    font-family: system-ui, sans-serif;
    background: #1a1a2e; color: #eaeaea;
  }
  h1 { font-size: 1.3em; text-align: center; color: #f0c040; margin: 0 0 10px; }
  .hud {
    display: flex; gap: 6px; margin-bottom: 12px;
  }
  .hud div {
    flex: 1; background: #16213e; padding: 6px;
    border-radius: 8px; text-align: center; font-size: 0.8em;
  }
  .hud b { display: block; font-size: 1.3em; color: #fff; }
  .panel {
    background: #16213e; border-radius: 10px;
    padding: 14px; text-align: center;
  }
  button {
    background: #e94560; color: #fff; border: none;
    padding: 14px 20px; border-radius: 8px;
    font-size: 1em; font-weight: bold;
    width: 100%; margin-top: 10px;
  }
  .qlist { display: flex; flex-direction: column; gap: 6px; margin: 10px 0; text-align: left; }
.qitem {
  display: flex; align-items: center; gap: 8px;
  background: #0f1a2e; padding: 8px; border-radius: 8px;
  border: 1px solid transparent;
}
.qitem input { width: 20px; height: 20px; flex-shrink: 0; }
.qitem .qtext { flex: 1; font-size: 0.9em; }
.qitem.lie { border-color: #e94560; }
.qitem.truth { border-color: #27ae60; }
.msg { text-align: center; padding: 8px; border-radius: 8px; margin: 8px 0; font-weight: bold; }
.msg.win { background: #1e5631; }
.msg.lose { background: #6b1e1e; }
.msg.info { background: #2a3a5e; }
.card-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 4px; margin-top: 8px; }
.card-cell {
  background: #fff; color: #000; border-radius: 6px;
  padding: 8px 2px; text-align: center; font-weight: bold;
  font-size: 0.9em; cursor: pointer; border: 2px solid transparent;
}
.card-cell.roja { color: #c0392b; }
.small { font-size: 0.8em; color: #aaa; margin-top: 6px; }
button.ghost { background: #2a2a4a; }
button.green { background: #1e7e34; }
</style>
</head>
<body>

<h1>🃏 Cartas Mentiroso</h1>

<div class="hud">
  <div>Puntaje <b id="score">0</b></div>
  <div>Racha <b id="streak">0</b></div>
</div>

<div class="panel" id="panel">
</div>
<script>
const SUITS = [
  { sym: '♠', name: 'espadas',    color: 'negra' },
  { sym: '♣', name: 'tréboles',   color: 'negra' },
  { sym: '♥', name: 'corazones',  color: 'roja'  },
  { sym: '♦', name: 'diamantes',  color: 'roja'  },
];
const RANKS = ['A','2','3','4','5','6','7','8','9','10','J','Q','K'];
const DECK = [];
for (const s of SUITS) for (const r of RANKS) DECK.push({ rank: r, suit: s });

function rankVal(c) {
  if (c.rank === 'A') return 1;
  if (c.rank === 'J') return 11;
  if (c.rank === 'Q') return 12;
  if (c.rank === 'K') return 13;
  return parseInt(c.rank);
}
function isFigure(c) { return ['J','Q','K'].includes(c.rank); }
function isNumber(c) { return !['A','J','Q','K'].includes(c.rank); }

const QUESTIONS = [
  { id:0, text:'¿Es roja? (♥ o ♦)',       test:c => c.suit.color === 'roja' },
  { id:1, text:'¿Es figura? (J, Q o K)',   test:c => isFigure(c) },
  { id:2, text:'¿Es un número? (2 al 10)', test:c => isNumber(c) },
  { id:3, text:'¿Es el As?',               test:c => c.rank === 'A' },
  { id:4, text:'¿Es mayor a 7? (8 a K)',   test:c => rankVal(c) > 7 && rankVal(c) <= 13 },
  { id:5, text:'¿Es par? (2,4,6,8,10)',    test:c => { const v = rankVal(c); return v >= 2 && v <= 10 && v % 2 === 0; } },
  { id:6, text:'¿Es de espadas? ♠',        test:c => c.suit.name === 'espadas' },
  { id:7, text:'¿Es de corazones? ♥',      test:c => c.suit.name === 'corazones' },
  { id:8, text:'¿Es de tréboles? ♣',       test:c => c.suit.name === 'tréboles' },
  { id:9, text:'¿Es mayor a 9? (10 a K)',  test:c => rankVal(c) > 9 && rankVal(c) <= 13 },
];
function qById(id) { return QUESTIONS.find(q => q.id === id); }
function cardStr(c) { return c.rank + c.suit.sym; }

const S = {
  score: 0, streak: 0,
  phase: 'menu',
  mode: null, // 'player' o 'compu'
  selectedQIds: [], extraQId: null,
  targetCard: null,
  lieActive: false, lieUsed: false, compuLieQId: null,
  asked: [],
  accusationUsed: false,
  compuAsked: [], compuCandidates: [], compuCurrentQId: null,
  compuPickedCard: null,
  myCard: null,
  lastResult: null,
};

function render() {
  document.getElementById('score').textContent = S.score;
  document.getElementById('streak').textContent = S.streak;
  const panel = document.getElementById('panel');

  if (S.phase === 'menu') {
    panel.innerHTML = `
      <p>Elegí 5 preguntas y adiviná la carta.<br><span class="small">La compu también adivina (al azar 50/50)</span></p>
      <button onclick="startRound('random')">Nueva ronda</button>`;
    return;
  }

  if (S.phase === 'select') {
    let html = `<p><b>Modo:</b> Vos adivinás la carta</p>`;
    html += `<p>Elegí <b>5 preguntas</b> (${S.selectedQIds.length}/5):</p><div class="qlist">`;
    for (const q of QUESTIONS) {
      const checked = S.selectedQIds.includes(q.id) ? 'checked' : '';
      const disabled = (!checked && S.selectedQIds.length >= 5) ? 'disabled' : '';
      html += `<label class="qitem">
        <input type="checkbox" ${checked} ${disabled} onchange="toggleQuestion(${q.id})">
        <span class="qtext">${q.text}</span></label>`;
    }
    html += `</div>`;
    if (S.selectedQIds.length === 5)
      html += `<button onclick="confirmSelection()">Confirmar preguntas</button>`;
    panel.innerHTML = html;
    return;
  }

  if (S.phase === 'asking') {
    const nextQ = getNextQuestionId();
    let html = `<p>Preguntas hechas (${S.asked.length}/${S.selectedQIds.length + (S.extraQId !== null ? 1 : 0)}):</p>`;
    html += `<div class="qlist">`;
    for (const a of S.asked) {
      const q = qById(a.qId);
      const cls = a.isLie && a.accused ? 'lie' : 'truth';
      const resp = a.given ? 'SÍ' : 'NO';
      html += `<div class="qitem ${cls}"><span class="qtext">${q.text}</span><b>${resp}</b></div>`;
    }
    html += `</div>`;
    if (nextQ !== null) {
      const q = qById(nextQ);
      html += `<p><b>Siguiente pregunta:</b><br>${q.text}</p>`;
      html += `<button onclick="askQuestion(${nextQ})">Preguntar a la compu</button>`;
    } else {
      html += `<button onclick="S.phase='guess';render()">Ya tengo la carta → Adivinar</button>`;
    }
    if (S.lieActive && !S.lieUsed && !S.accusationUsed && S.asked.length > 0) {
      html += `<button class="ghost" onclick="accuseLie()">🚨 ¡Miente!</button>`;
    }
    panel.innerHTML = html;
    return;
  }

  if (S.phase === 'guess') {
    let html = `<p>¿Qué carta era?</p><div class="card-grid">`;
    for (const c of DECK) {
      const cls = c.suit.color === 'roja' ? 'roja' : '';
      html += `<div class="card-cell ${cls}" onclick="guessCard('${c.rank}','${c.suit.name}')">${c.rank}${c.suit.sym}</div>`;
    }
    html += `</div>`;
    panel.innerHTML = html;
    return;
  }

  if (S.phase === 'result') {
    const r = S.lastResult;
    const cls = r.correct ? 'win' : (r.suitCorrect ? 'info' : 'lose');
    const msg = r.correct ? '¡Adivinaste la carta! 🎉' : (r.suitCorrect ? 'Acertaste el palo 😅' : 'Fallaste 😢');
    panel.innerHTML = `
      <div class="msg ${cls}">${msg}</div>
      <p>La carta era <b>${cardStr(S.targetCard)}</b></p>
      <p class="small">+${r.points} puntos${r.lieNote ? ' · ' + r.lieNote : ''}</p>
      <button onclick="startRound('random')">Otra ronda</button>
      <button class="ghost" onclick="S.phase='menu';render()">Menú</button>`;
    return;
  }

  // --- MODO COMPU ---
  if (S.phase === 'pick_my_card') {
  let html = `<p><b>Modo:</b> La compu adivina tu carta</p>`;
  html += `<p>Elegí la carta que vas a pensar (la compu no la va a ver):</p>`;
  html += `<div class="card-grid">`;
  for (const c of DECK) {
    const cls = c.suit.color === 'roja' ? 'roja' : '';
    html += `<div class="card-cell ${cls}" onclick="setMyCard('${c.rank}','${c.suit.name}')">${c.rank}${c.suit.sym}</div>`;
  }
  html += `</div>`;
  panel.innerHTML = html;
  return;
}
  if (S.phase === 'compu_ask') {
    let html = `<p><b>Modo:</b> La compu adivina tu carta</p>`;
if (S.myCard) html += `<p class="small">Tu carta: <b>${cardStr(S.myCard)}</b></p>`;
    html += `<p>Pensá una carta y respondé con sinceridad.</p>`;
    if (S.compuCurrentQId === null) {
      S.compuCurrentQId = pickCompuQuestion();
    }
    if (S.compuCurrentQId !== null) {
      const q = qById(S.compuCurrentQId);
      html += `<p><b>La compu pregunta:</b><br>${q.text}</p>`;
      html += `<button class="green" onclick="answerCompu(true)">SÍ</button>`;
      html += `<button class="red-btn" onclick="answerCompu(false)">NO</button>`;
    } else {
      html += `<button onclick="compuGuess()">La compu adivina...</button>`;
    }
    html += `<div class="small">Preguntas hechas: ${S.compuAsked.length}/8</div>`;
    panel.innerHTML = html;
    return;
  }

  if (S.phase === 'compu_guess_result') {
    const correct = S.lastResult;
    panel.innerHTML = `
      <div class="msg ${correct ? 'win' : 'lose'}">${correct ? '¡La compu adivinó! 🤖' : '¡La compu falló! 🎉'}</div>
      <p>La compu eligió <b>${cardStr(S.compuPickedCard)}</b></p>
      <button onclick="startRound('random')">Otra ronda</button>
      <button class="ghost" onclick="S.phase='menu';render()">Menú</button>`;
    return;
  }
}

function getNextQuestionId() {
  const askedIds = S.asked.map(a => a.qId);
  for (const id of S.selectedQIds) if (!askedIds.includes(id)) return id;
  if (S.extraQId !== null && !askedIds.includes(S.extraQId)) return S.extraQId;
  return null;
}

function startRound(forceMode) {
  const m = (forceMode === 'random') ? (Math.random() < 0.5 ? 'player' : 'compu') : forceMode;
  S.mode = m;
  S.selectedQIds = [];
  S.extraQId = null;
  S.asked = [];
  S.accusationUsed = false;
  S.targetCard = DECK[Math.floor(Math.random() * DECK.length)];
  S.lieActive = Math.random() < 0.5;
  S.lieUsed = false;
  S.compuLieQId = null;
  S.compuAsked = [];
  S.compuCandidates = [...DECK];
  S.compuCurrentQId = null;
  S.compuPickedCard = null;
  S.myCard = null;
  S.lastResult = null;

  if (S.mode === 'player') {
    S.phase = 'select';
  } else {
    S.phase = 'pick_my_card';
  }
  render();
}

function toggleQuestion(id) {
  const i = S.selectedQIds.indexOf(id);
  if (i >= 0) S.selectedQIds.splice(i, 1);
  else if (S.selectedQIds.length < 5) S.selectedQIds.push(id);
  render();
}

function confirmSelection() {
  if (S.selectedQIds.length !== 5) return;
  if (S.lieActive) {
    S.compuLieQId = S.selectedQIds[Math.floor(Math.random() * S.selectedQIds.length)];
  }
  S.asked = [];
  S.phase = 'asking';
  render();
}

function askQuestion(qId) {
  const q = qById(qId);
  const truthful = q.test(S.targetCard);
  let given = truthful;
  let isLie = false;
  if (S.lieActive && !S.lieUsed && S.compuLieQId === qId) {
    given = !truthful;
    isLie = true;
    S.lieUsed = true;
  }
  S.asked.push({ qId, given, truthful, isLie, accused: false });
  render();
}

function accuseLie() {
  if (S.accusationUsed) return;
  S.accusationUsed = true;
  const last = S.asked[S.asked.length - 1];
  if (last && last.isLie) {
    last.accused = true;
    last.given = last.truthful;
    last.isLie = false;
    const askedIds = S.asked.map(a => a.qId);
    const unused = QUESTIONS.filter(q =>
      !S.selectedQIds.includes(q.id) && !askedIds.includes(q.id));
    if (unused.length > 0) S.extraQId = unused[Math.floor(Math.random() * unused.length)].id;
    alert('¡Bien! La compu mintió. Se corrige la respuesta y ganás 1 pregunta extra.');
  } else {
    alert('La compu no mintió en esa respuesta 😬');
  }
  render();
}

function guessCard(rank, suitName) {
  const correct = S.targetCard.rank === rank && S.targetCard.suit.name === suitName;
  const suitCorrect = S.targetCard.suit.name === suitName;
  let points = 0;
  if (correct) points += 10; else if (suitCorrect) points += 4;
  const usedQ = S.asked.length;
  const totalQ = S.selectedQIds.length + (S.extraQId !== null ? 1 : 0);
  points += (totalQ - usedQ) * 2;
  if (correct) { S.streak++; if (S.streak >= 3) points *= 2; }
  else S.streak = 0;
  S.score += points;
  S.lastResult = {
    correct, suitCorrect, points,
    lieNote: S.accusationUsed ? (S.asked.some(a => a.accused) ? 'Acusaste bien la mentira' : 'Acusaste mal') : ''
  };
  S.phase = 'result';
  render();
}

// --- LÓGICA DE LA COMPU ---
function pickCompuQuestion() {
  if (S.compuAsked.length >= 8) return null;
  const remaining = QUESTIONS.filter(q => !S.compuAsked.some(a => a.qId === q.id));
  if (remaining.length === 0) return null;
  let cands = candidatesConsistent(0);
  if (cands.length === 0) cands = candidatesConsistent(1);
  if (cands.length === 0) cands = DECK;
  let best = null, bestScore = -1;
  for (const q of remaining) {
    const yes = cands.filter(c => q.test(c)).length;
    const no = cands.length - yes;
    if (yes === 0 || no === 0) continue;
    const score = Math.min(yes, no) / cands.length;
    if (score > bestScore) { bestScore = score; best = q; }
  }
  return (best || remaining[0]).id;
}

function candidatesConsistent(allowMismatch) {
  return DECK.filter(c => {
    let mm = 0;
    for (const a of S.compuAsked) {
      const q = qById(a.qId);
      if (q.test(c) !== a.given) {
        mm++;
        if (mm > allowMismatch) return false;
      }
    }
    return true;
  });
}

function answerCompu(given) {
  S.compuAsked.push({ qId: S.compuCurrentQId, given });
  S.compuCurrentQId = pickCompuQuestion();
  render();
}

function compuGuess() {
  let cands = candidatesConsistent(0);
  if (cands.length === 0) cands = candidatesConsistent(1);
  if (cands.length === 0) cands = DECK;
  S.compuPickedCard = cands[Math.floor(Math.random() * cands.length)];
  S.lastResult = (S.compuPickedCard.rank === S.myCard.rank &&
                  S.compuPickedCard.suit.name === S.myCard.suit.name);
  S.phase = 'compu_guess_result';
  render();
}
function setMyCard(rank, suitName) {
  const suit = SUITS.find(s => s.name === suitName);
  S.myCard = { rank, suit };
  S.targetCard = S.myCard; // ahora targetCard es tu carta
  S.phase = 'compu_ask';
  S.compuCurrentQId = pickCompuQuestion();
  render();
}
render();
</script>
</body>
</html>

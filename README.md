<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Рабочий лист: Сокращение дробей и буквенные выражения — 8 класс</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/fontsource/fonts/inter@latest/latin-400-normal.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/fontsource/fonts/inter@latest/latin-700-normal.css">
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: 'Inter', sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    padding: 20px;
    color: #2d3748;
  }
  .container {
    max-width: 780px;
    margin: 0 auto;
    background: #fff;
    border-radius: 20px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.2);
    overflow: hidden;
  }
  .header {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: #fff;
    padding: 30px 40px;
    text-align: center;
  }
  .header h1 { font-size: 24px; margin-bottom: 8px; }
  .header p { opacity: 0.9; font-size: 15px; }
  .progress-wrap {
    padding: 20px 40px 0;
    background: #f7fafc;
  }
  .progress-info {
    display: flex;
    justify-content: space-between;
    font-size: 13px;
    color: #718096;
    margin-bottom: 8px;
    font-weight: 700;
  }
  .progress-bar {
    height: 8px;
    background: #e2e8f0;
    border-radius: 4px;
    overflow: hidden;
  }
  .progress-fill {
    height: 100%;
    background: linear-gradient(90deg, #667eea, #764ba2);
    width: 0%;
    transition: width 0.4s ease;
  }
  .content { padding: 30px 40px 40px; }
  .question { animation: fadeIn 0.4s ease; }
  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .q-number {
    display: inline-block;
    background: linear-gradient(135deg, #667eea, #764ba2);
    color: #fff;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 13px;
    font-weight: 700;
    margin-bottom: 14px;
  }
  .q-topic {
    display: inline-block;
    background: #edf2ff;
    color: #667eea;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
    margin-left: 8px;
  }
  .q-text {
    font-size: 17px;
    line-height: 1.5;
    margin-bottom: 10px;
    font-weight: 600;
  }
  .q-expression {
    background: #f7fafc;
    border-left: 4px solid #667eea;
    padding: 18px 22px;
    border-radius: 8px;
    font-size: 22px;
    font-family: 'Cambria Math', 'Times New Roman', serif;
    font-style: italic;
    margin: 12px 0 18px;
    color: #2d3748;
    letter-spacing: 1px;
    text-align: center;
  }
  .fraction {
    display: inline-block;
    vertical-align: middle;
    text-align: center;
    margin: 0 4px;
  }
  .fraction .num {
    display: block;
    border-bottom: 2px solid #2d3748;
    padding: 0 6px 3px;
  }
  .fraction .den {
    display: block;
    padding: 3px 6px 0;
  }
  .q-hint {
    font-size: 13px;
    color: #718096;
    margin-bottom: 16px;
    font-style: italic;
  }
  .options { display: flex; flex-direction: column; gap: 10px; }
  .option {
    background: #f7fafc;
    border: 2px solid #e2e8f0;
    padding: 14px 18px;
    border-radius: 12px;
    cursor: pointer;
    transition: all 0.2s;
    font-size: 17px;
    text-align: left;
    font-family: 'Cambria Math', 'Times New Roman', serif;
    font-style: italic;
  }
  .option:hover {
    border-color: #667eea;
    background: #edf2ff;
    transform: translateX(4px);
  }
  .option.selected {
    border-color: #667eea;
    background: #edf2ff;
    font-weight: 600;
  }
  .input-answer {
    width: 100%;
    padding: 14px 18px;
    border: 2px solid #e2e8f0;
    border-radius: 12px;
    font-size: 16px;
    font-family: inherit;
    transition: border-color 0.2s;
  }
  .input-answer:focus { outline: none; border-color: #667eea; }
  .input-hint {
    font-size: 12px;
    color: #718096;
    margin-top: 6px;
  }
  .btn-row {
    display: flex;
    gap: 10px;
    margin-top: 24px;
    justify-content: flex-end;
    flex-wrap: wrap;
  }
  .btn {
    padding: 12px 28px;
    border: none;
    border-radius: 10px;
    font-size: 15px;
    font-weight: 700;
    cursor: pointer;
    transition: all 0.2s;
    font-family: inherit;
  }
  .btn-primary {
    background: linear-gradient(135deg, #667eea, #764ba2);
    color: #fff;
  }
  .btn-primary:hover:not(:disabled) {
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(102,126,234,0.4);
  }
  .btn-primary:disabled { opacity: 0.5; cursor: not-allowed; }
  .btn-secondary { background: #edf2f7; color: #4a5568; }
  .btn-secondary:hover { background: #e2e8f0; }
  .btn-success {
    background: linear-gradient(135deg, #38a169, #2f855a);
    color: #fff;
  }
  .btn-success:hover { transform: translateY(-2px); box-shadow: 0 8px 20px rgba(56,161,105,0.4); }
  .feedback {
    margin-top: 20px;
    padding: 16px 20px;
    border-radius: 12px;
    font-size: 14px;
    line-height: 1.5;
    animation: fadeIn 0.3s;
  }
  .feedback.correct {
    background: #c6f6d5;
    color: #22543d;
    border-left: 4px solid #38a169;
  }
  .feedback.wrong {
    background: #fed7d7;
    color: #742a2a;
    border-left: 4px solid #e53e3e;
  }
  .feedback strong { display: block; margin-bottom: 6px; font-size: 15px; }
  .result { text-align: center; animation: fadeIn 0.5s; }
  .result-emoji { font-size: 72px; margin-bottom: 10px; }
  .result-title {
    font-size: 28px;
    font-weight: 700;
    margin-bottom: 10px;
    background: linear-gradient(135deg, #667eea, #764ba2);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  .result-score {
    font-size: 48px;
    font-weight: 700;
    margin: 20px 0;
    color: #2d3748;
  }
  .result-score span { color: #a0aec0; font-size: 24px; }
  .result-message {
    font-size: 16px;
    color: #4a5568;
    margin-bottom: 24px;
    line-height: 1.6;
  }
  .time-info {
    background: #edf2ff;
    padding: 14px 18px;
    border-radius: 12px;
    margin: 16px 0;
    font-size: 14px;
    color: #4a5568;
    text-align: left;
  }
  .time-info div { margin: 4px 0; }
  .time-info strong { color: #2d3748; }
  .result-details {
    background: #f7fafc;
    border-radius: 12px;
    padding: 20px;
    margin: 20px 0;
    text-align: left;
  }
  .result-item {
    display: flex;
    justify-content: space-between;
    padding: 8px 0;
    border-bottom: 1px solid #e2e8f0;
    font-size: 14px;
  }
  .result-item:last-child { border-bottom: none; }
  .result-item .status-ok { color: #38a169; font-weight: 700; }
  .result-item .status-no { color: #e53e3e; font-weight: 700; }
  .reg-form { max-width: 500px; margin: 0 auto; }
  .form-group { margin-bottom: 18px; text-align: left; }
  .form-group label {
    display: block;
    font-size: 14px;
    font-weight: 700;
    margin-bottom: 6px;
    color: #4a5568;
  }
  .form-group input {
    width: 100%;
    padding: 12px 16px;
    border: 2px solid #e2e8f0;
    border-radius: 10px;
    font-size: 15px;
    font-family: inherit;
    transition: border-color 0.2s;
  }
  .form-group input:focus { outline: none; border-color: #667eea; }
  .form-error {
    color: #e53e3e;
    font-size: 13px;
    margin-top: 6px;
    display: none;
  }
  .form-error.show { display: block; }
  .notice {
    background: #fef5e7;
    border-left: 4px solid #ed8936;
    padding: 12px 16px;
    border-radius: 8px;
    font-size: 13px;
    color: #744210;
    margin-top: 16px;
    text-align: left;
    line-height: 1.5;
  }
  .success-notice {
    background: #c6f6d5;
    border-left: 4px solid #38a169;
    padding: 16px 20px;
    border-radius: 10px;
    font-size: 14px;
    color: #22543d;
    margin-top: 16px;
    text-align: left;
    line-height: 1.6;
  }
  .success-notice strong { display: block; margin-bottom: 6px; }
  .timer {
    display: inline-block;
    background: rgba(255,255,255,0.2);
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 13px;
    margin-top: 8px;
    font-weight: 700;
  }
  @media (max-width: 600px) {
    .header, .content, .progress-wrap { padding-left: 20px; padding-right: 20px; }
    .header h1 { font-size: 20px; }
    .q-text { font-size: 16px; }
    .q-expression { font-size: 19px; }
  }
</style>
</head>
<body>
  <div class="container">
    <div class="header">
      <h1>🧮 Сокращение дробей и буквенные выражения</h1>
      <p>Рабочий лист • 8 класс</p>
      <div class="timer" id="timer" style="display:none;">⏱ <span id="timerValue">00:00</span></div>
    </div>
    <div class="progress-wrap" id="progressWrap" style="display:none;">
      <div class="progress-info">
        <span id="progressText">Задание 1 из 10</span>
        <span id="scoreText">Баллы: 0</span>
      </div>
      <div class="progress-bar"><div class="progress-fill" id="progressFill"></div></div>
    </div>
    <div class="content" id="content"></div>
  </div>

<script>
// ============ УТИЛИТЫ ============
function randInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}
function gcd(a, b) { return b === 0 ? a : gcd(b, a % b); }
function shuffle(arr) {
  const a = [...arr];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}
function uniqueOptions(correct, wrongPool, count = 3) {
  const set = new Set([String(correct)]);
  const shuffled = shuffle(wrongPool);
  for (const w of shuffled) {
    if (set.size >= count + 1) break;
    if (String(w) !== String(correct)) set.add(String(w));
  }
  let extra = 1;
  while (set.size < count + 1) {
    const cand = `${correct} (${extra})`;
    if (!set.has(cand)) set.add(cand);
    extra++;
  }
  return shuffle([...set]);
}
function formatTime(seconds) {
  const m = Math.floor(seconds / 60).toString().padStart(2, '0');
  const s = (seconds % 60).toString().padStart(2, '0');
  return `${m}:${s}`;
}
function formatDateTime(d) {
  const pad = n => n.toString().padStart(2, '0');
  return `${pad(d.getDate())}.${pad(d.getMonth()+1)}.${d.getFullYear()} ${pad(d.getHours())}:${pad(d.getMinutes())}:${pad(d.getSeconds())}`;
}
function fracHTML(num, den) {
  return `<span class="fraction"><span class="num">${num}</span><span class="den">${den}</span></span>`;
}
function fracText(num, den) {
  return `${num}/${den}`;
}
function reduceFrac(num, den) {
  const g = gcd(Math.abs(num), Math.abs(den));
  return { n: num / g, d: den / g, g };
}
function toSup(n) {
  const supMap = {'0':'⁰','1':'¹','2':'²','3':'³','4':'⁴','5':'⁵','6':'⁶','7':'⁷','8':'⁸','9':'⁹'};
  return String(n).split('').map(c => supMap[c] || c).join('');
}
// Форматирование линейного выражения ax + b
function fmtLinear(a, b, v = 'x') {
  let result = '';
  if (a !== 0) {
    const absA = Math.abs(a);
    const sign = a < 0 ? '−' : '';
    const coef = absA === 1 ? '' : String(absA);
    result = sign + coef + v;
  }
  if (b !== 0) {
    if (result === '') result += (b < 0 ? '−' + Math.abs(b) : String(b));
    else result += ' ' + (b < 0 ? '− ' + Math.abs(b) : '+ ' + b);
  }
  if (result === '') result = '0';
  return result;
}

// ============ ГЕНЕРАТОР ЗАДАНИЙ ============
function generateQuestions() {
  const questions = [];

  // ---------- Q1: Сократить числовую дробь ----------
  const g1 = randInt(2, 6);
  const n1 = randInt(2, 8) * g1;
  let d1 = randInt(2, 8) * g1;
  while (d1 === n1) d1 = randInt(2, 8) * g1;
  const r1 = reduceFrac(n1, d1);
  const correct1 = fracText(r1.n, r1.d);
  const wrong1 = [
    fracText(r1.n + 1, r1.d),
    fracText(r1.n, r1.d + 1),
    fracText(n1 - g1, d1 - g1)
  ].filter(x => x !== correct1);
  questions.push({
    type: 'choice',
    topic: 'Числовая дробь',
    text: 'Сократи дробь:',
    expressionHTML: fracHTML(n1, d1),
    expressionText: `${n1}/${d1}`,
    options: uniqueOptions(correct1, wrong1, 3),
    correct: correct1,
    explanation: `НОД(${n1}, ${d1}) = ${r1.g}. Делим числитель и знаменатель на ${r1.g}: ${n1}÷${r1.g} = ${r1.n}, ${d1}÷${r1.g} = ${r1.d}. Ответ: ${correct1}.`
  });

  // ---------- Q2: Раскрыть скобки и упростить (буквенное выражение) ----------
  const a2 = randInt(2, 6);
  const b2 = randInt(1, 7);
  const c2 = randInt(1, 5);
  const xCoef2 = a2;
  const const2 = a2 * b2 - c2;
  const correct2 = fmtLinear(xCoef2, const2);
  const wrong2 = [
    fmtLinear(xCoef2, const2 + 1),
    fmtLinear(xCoef2 + 1, const2),
    fmtLinear(xCoef2, a2 * b2 + c2)
  ].filter(x => x !== correct2);
  questions.push({
    type: 'choice',
    topic: 'Буквенное выражение',
    text: 'Раскрой скобки и упрости выражение:',
    expressionHTML: `${a2}(x + ${b2}) − ${c2}`,
    expressionText: `${a2}(x+${b2})−${c2}`,
    options: uniqueOptions(correct2, wrong2, 3),
    correct: correct2,
    explanation: `Раскрываем: ${a2}·x + ${a2}·${b2} − ${c2} = ${a2}x + ${a2*b2} − ${c2} = ${correct2}.`
  });

  // ---------- Q3: Сократить дробь с переменной ----------
  const coefN3 = randInt(2, 8);
  const coefD3 = randInt(2, 8);
  const g3 = gcd(coefN3, coefD3);
  const rN3 = coefN3 / g3;
  const rD3 = coefD3 / g3;
  const correct3 = rD3 === 1 ? `${rN3}` : fracText(rN3, rD3);
  const wrong3 = [
    fracText(coefN3, coefD3),
    fracText(rN3 + 1, rD3),
    rD3 === 1 ? fracText(rN3, 2) : fracText(rN3, rD3 + 1)
  ].filter(x => x !== correct3);
  questions.push({
    type: 'choice',
    topic: 'Дробь с переменной',
    text: 'Сократи дробь:',
    expressionHTML: fracHTML(`${coefN3}a`, `${coefD3}a`),
    expressionText: `${coefN3}a/${coefD3}a`,
    options: uniqueOptions(correct3, wrong3, 3),
    correct: correct3,
    explanation: `Сокращаем числитель и знаменатель на ${g3}a: ${coefN3}a ÷ ${g3}a = ${rN3}, ${coefD3}a ÷ ${g3}a = ${rD3}. Ответ: ${correct3}.`
  });

  // ---------- Q4: Привести подобные слагаемые с дробными коэффициентами ----------
  // (a/b)x + (c/b)x = ((a+c)/b)x
  const b4 = randInt(2, 5);
  const a4 = randInt(1, 7);
  const c4 = randInt(1, 7);
  const sumAC4 = a4 + c4;
  const g4 = gcd(sumAC4, b4);
  const correct4 = (sumAC4 / g4) === 1 && b4 / g4 === 1 ? 'x' :
                   b4 / g4 === 1 ? `${sumAC4 / g4}x` :
                   fracText(`${sumAC4 / g4}x`, `${b4 / g4}`);
  const wrong4 = [
    fracText(`${sumAC4}x`, `${b4}`),
    fracText(`${a4}x`, `${b4 * 2}`),
    fracText(`${sumAC4 + 1}x`, `${b4}`)
  ].filter(x => x !== correct4);
  questions.push({
    type: 'choice',
    topic: 'Подобные слагаемые',
    text: 'Приведи подобные слагаемые:',
    expressionHTML: `${fracText(a4, b4)}x + ${fracText(c4, b4)}x`,
    expressionText: `(${a4}/${b4})x + (${c4}/${b4})x`,
    options: uniqueOptions(correct4, wrong4, 3),
    correct: correct4,
    explanation: `Складываем коэффициенты: ${a4}/${b4} + ${c4}/${b4} = ${sumAC4}/${b4}${g4 > 1 ? ' = ' + (sumAC4/g4) + '/' + (b4/g4) : ''}. Ответ: ${correct4}.`
  });

  // ---------- Q5: На какое число можно сократить дробь ----------
  const g5 = randInt(2, 8);
  const n5 = randInt(2, 6) * g5;
  let d5 = randInt(2, 6) * g5;
  while (d5 === n5) d5 = randInt(2, 6) * g5;
  const correct5 = String(g5);
  const wrong5 = [String(g5 + 1), String(g5 - 1 > 0 ? g5 - 1 : 2), String(n5 > d5 ? n5 : d5)].filter(x => x !== correct5);
  questions.push({
    type: 'choice',
    topic: 'Число для сокращения',
    text: `На какое наибольшее число можно сократить дробь ${n5}/${d5}?`,
    expressionHTML: fracHTML(n5, d5),
    expressionText: `${n5}/${d5}`,
    options: uniqueOptions(correct5, wrong5, 3),
    correct: correct5,
    explanation: `НОД(${n5}, ${d5}) = ${g5}. Значит, дробь можно сократить на ${g5}.`
  });

  // ---------- Q6: Сократить дробь со степенью ----------
  const coefN6 = randInt(2, 8);
  const coefD6 = randInt(2, 8);
  const g6 = gcd(coefN6, coefD6);
  const rN6 = coefN6 / g6;
  const rD6 = coefD6 / g6;
  const powN6 = randInt(3, 5);
  const powD6 = randInt(1, powN6 - 1);
  const powDiff = powN6 - powD6;
  let correct6;
  if (rD6 === 1) {
    correct6 = powDiff === 1 ? `${rN6}a` : `${rN6}a${powDiff > 1 ? toSup(powDiff) : ''}`;
  } else {
    correct6 = powDiff === 0 ? fracText(rN6, rD6) :
               powDiff === 1 ? fracText(`${rN6}a`, `${rD6}`) :
               fracText(`${rN6}a${toSup(powDiff)}`, `${rD6}`);
  }
  const wrong6 = [
    powDiff === 1 ? fracText(`${rN6}`, `${rD6}a`) : fracText(`${rN6}`, `${rD6}a${toSup(powDiff)}`),
    fracText(`${rN6 + 1}a${toSup(powDiff)}`, `${rD6}`),
    fracText(`${rN6}a${toSup(powDiff + 1)}`, `${rD6}`)
  ].filter(x => x !== correct6);
  questions.push({
    type: 'choice',
    topic: 'Степени',
    text: 'Сократи дробь:',
    expressionHTML: fracHTML(`${coefN6}a${toSup(powN6)}`, `${coefD6}a${toSup(powD6)}`),
    expressionText: `${coefN6}a^${powN6} / ${coefD6}a^${powD6}`,
    options: uniqueOptions(correct6, wrong6, 3),
    correct: correct6,
    explanation: `Сокращаем коэффициенты на ${g6}: ${coefN6}÷${g6}=${rN6}, ${coefD6}÷${g6}=${rD6}. Сокращаем a: a${toSup(powN6)} ÷ a${toSup(powD6)} = a${toSup(powDiff)}. Ответ: ${correct6}.`
  });

  // ---------- Q7: Вынести общий множитель за скобки (буквенное выражение) ----------
  const k7 = randInt(2, 6);
  const a7 = randInt(2, 7);
  const b7 = randInt(2, 7);
  const ka7 = k7 * a7;
  const kb7 = k7 * b7;
  const correct7 = `${k7}(${a7}x + ${b7})`;
  const wrong7 = [
    `${a7}(${k7}x + ${b7})`,
    `${k7}(${ka7}x + ${kb7})`,
    `${k7}(${a7}x − ${b7})`
  ].filter(x => x !== correct7);
  questions.push({
    type: 'choice',
    topic: 'Вынесение множителя',
    text: 'Вынеси общий множитель за скобки:',
    expressionHTML: `${ka7}x + ${kb7}`,
    expressionText: `${ka7}x+${kb7}`,
    options: uniqueOptions(correct7, wrong7, 3),
    correct: correct7,
    explanation: `Общий множитель — ${k7}. Делим: ${ka7}x ÷ ${k7} = ${a7}x, ${kb7} ÷ ${k7} = ${b7}. Ответ: ${correct7}.`
  });

  // ---------- Q8: Выбрать несократимую дробь ----------
  const unsN = randInt(2, 9);
  let unsD = randInt(2, 9);
  while (gcd(unsN, unsD) !== 1 || unsD === unsN) unsD = randInt(2, 9);
  const correctFrac = fracText(unsN, unsD);
  const reducibles = [];
  const usedPairs = new Set([`${unsN}/${unsD}`]);
  while (reducibles.length < 3) {
    const g = randInt(2, 4);
    const n = randInt(2, 6) * g;
    const d = randInt(2, 6) * g;
    if (n !== d && gcd(n, d) > 1 && !usedPairs.has(`${n}/${d}`)) {
      usedPairs.add(`${n}/${d}`);
      reducibles.push(fracText(n, d));
    }
  }
  questions.push({
    type: 'choice',
    topic: 'Несократимая дробь',
    text: 'Какая из дробей является несократимой?',
    expressionHTML: 'Выбери верный вариант',
    expressionText: 'выбор',
    options: shuffle([correctFrac, ...reducibles]),
    correct: correctFrac,
    explanation: `Несократимая дробь — та, у которой НОД числителя и знаменателя равен 1. НОД(${unsN}, ${unsD}) = 1, значит ${correctFrac} — несократимая.`
  });

  // ---------- Q9: Упростить буквенное выражение с двумя переменными ----------
  const a9 = randInt(3, 8);
  const b9 = randInt(2, a9 - 1);
  const c9 = randInt(1, 5);
  const d9 = randInt(1, 5);
  const xCoef9 = a9 - b9;
  const const9 = -a9 * c9 + b9 * d9;
  const correct9 = fmtLinear(xCoef9, const9);
  const wrong9 = [
    fmtLinear(xCoef9, -const9),
    fmtLinear(xCoef9 + 1, const9),
    fmtLinear(a9 + b9, const9)
  ].filter(x => x !== correct9);
  questions.push({
    type: 'choice',
    topic: 'Буквенное выражение',
    text: 'Раскрой скобки и приведи подобные:',
    expressionHTML: `${a9}(x − ${c9}) − ${b9}(x − ${d9})`,
    expressionText: `${a9}(x−${c9})−${b9}(x−${d9})`,
    options: uniqueOptions(correct9, wrong9, 3),
    correct: correct9,
    explanation: `Раскрываем: ${a9}x − ${a9*c9} − ${b9}x + ${b9*d9}. Приводим: (${a9}−${b9})x + (−${a9*c9}+${b9*d9}) = ${correct9}.`
  });

  // ---------- Q10: Сократить дробь с многочленом ----------
  const k10 = randInt(2, 5);
  const a10 = randInt(1, 4);
  const b10 = randInt(1, 4);
  const c10 = randInt(1, 4);
  const correct10 = fracText(a10 + b10, c10);
  const wrong10 = [
    fracText(a10, c10),
    fracText(a10 + b10 + c10, 1),
    fracText(a10 * b10, c10)
  ].filter(x => x !== correct10);
  questions.push({
    type: 'choice',
    topic: 'Многочлен',
    text: 'Сократи дробь:',
    expressionHTML: fracHTML(`${k10}(${a10}x + ${b10}x)`, `${k10 * c10}x`),
    expressionText: `${k10}(${a10}x+${b10}x) / ${k10*c10}x`,
    options: uniqueOptions(correct10, wrong10, 3),
    correct: correct10,
    explanation: `В числителе: ${k10}(${a10}x+${b10}x) = ${k10}·${a10+b10}x. Сокращаем на ${k10}x: остаётся ${a10+b10}/${c10}. Ответ: ${correct10}.`
  });

  return questions;
}

// ============ СОСТОЯНИЕ ============
let student = { lastName: '', firstName: '' };
let questions = [];
let current = 0;
let score = 0;
let answers = [];
let selectedOption = null;
let answered = false;
let startTime = null;
let endTime = null;
let timerInterval = null;

// ============ ЭКРАНЫ ============
const content = document.getElementById('content');
const progressWrap = document.getElementById('progressWrap');
const timerEl = document.getElementById('timer');
const timerValue = document.getElementById('timerValue');

function showRegistration() {
  progressWrap.style.display = 'none';
  timerEl.style.display = 'none';
  content.innerHTML = `
    <div class="reg-form">
      <h2 style="margin-bottom:8px; text-align:center;">📝 Регистрация</h2>
      <p style="text-align:center; color:#718096; margin-bottom:24px; font-size:14px;">
        Укажи фамилию и имя перед началом работы
      </p>
      <div class="form-group">
        <label for="lastName">Фамилия *</label>
        <input type="text" id="lastName" placeholder="Иванов" autocomplete="off">
        <div class="form-error" id="lastNameError">Введи фамилию</div>
      </div>
      <div class="form-group">
        <label for="firstName">Имя *</label>
        <input type="text" id="firstName" placeholder="Иван" autocomplete="off">
        <div class="form-error" id="firstNameError">Введи имя</div>
      </div>
      <div class="btn-row" style="justify-content:center;">
        <button class="btn btn-primary" id="startBtn">Начать работу →</button>
      </div>
      <div class="notice">
        ⚠️ После завершения файл со статистикой будет <strong>автоматически сформирован и скачан</strong> на твоё устройство. Имя файла — твоя фамилия и имя.
      </div>
    </div>
  `;
  document.getElementById('startBtn').addEventListener('click', startTest);
  document.getElementById('firstName').addEventListener('keypress', (e) => {
    if (e.key === 'Enter') startTest();
  });
}

function startTest() {
  const lastName = document.getElementById('lastName').value.trim();
  const firstName = document.getElementById('firstName').value.trim();

  let valid = true;
  if (lastName.length < 2) {
    document.getElementById('lastNameError').classList.add('show');
    valid = false;
  } else {
    document.getElementById('lastNameError').classList.remove('show');
  }
  if (firstName.length < 2) {
    document.getElementById('firstNameError').classList.add('show');
    valid = false;
  } else {
    document.getElementById('firstNameError').classList.remove('show');
  }
  if (!valid) return;

  student = { lastName, firstName };
  questions = generateQuestions();
  current = 0;
  score = 0;
  answers = [];

  startTime = new Date();
  progressWrap.style.display = 'block';
  timerEl.style.display = 'inline-block';
  timerInterval = setInterval(() => {
    const elapsed = Math.floor((Date.now() - startTime.getTime()) / 1000);
    timerValue.textContent = formatTime(elapsed);
  }, 1000);

  renderQuestion();
}

function updateProgress() {
  document.getElementById('progressText').textContent = `Задание ${current + 1} из ${questions.length}`;
  document.getElementById('scoreText').textContent = `Баллы: ${score}`;
  document.getElementById('progressFill').style.width = `${(current / questions.length) * 100}%`;
}

function renderQuestion() {
  answered = false;
  selectedOption = null;
  const q = questions[current];
  updateProgress();

  let html = `<div class="question">
    <div>
      <span class="q-number">Задание ${current + 1}</span>
      <span class="q-topic">${q.topic}</span>
    </div>
    <div class="q-text">${q.text}</div>
    <div class="q-expression">${q.expressionHTML}</div>`;

  if (q.hint) html += `<div class="q-hint">💡 ${q.hint}</div>`;

  if (q.type === 'choice') {
    html += `<div class="options" id="options">`;
    q.options.forEach((opt) => {
      html += `<button class="option" data-val="${opt}">${opt}</button>`;
    });
    html += `</div>`;
  } else {
    html += `<input type="text" class="input-answer" id="userInput" placeholder="Введи ответ..." autocomplete="off">`;
    html += `<div class="input-hint">Для дроби используй формат: числитель/знаменатель (например, 2/3)</div>`;
  }

  html += `<div class="btn-row">
    <button class="btn btn-primary" id="checkBtn" disabled>Проверить</button>
  </div>
  <div id="feedback"></div>
  </div>`;

  content.innerHTML = html;

  if (q.type === 'choice') {
    document.querySelectorAll('.option').forEach(btn => {
      btn.addEventListener('click', () => {
        if (answered) return;
        document.querySelectorAll('.option').forEach(b => b.classList.remove('selected'));
        btn.classList.add('selected');
        selectedOption = btn.dataset.val;
        document.getElementById('checkBtn').disabled = false;
      });
    });
  } else {
    const input = document.getElementById('userInput');
    const checkBtn = document.getElementById('checkBtn');
    input.addEventListener('input', () => {
      checkBtn.disabled = input.value.trim() === '';
    });
    input.addEventListener('keypress', (e) => {
      if (e.key === 'Enter' && !checkBtn.disabled) checkAnswer();
    });
    input.focus();
  }

  document.getElementById('checkBtn').addEventListener('click', checkAnswer);
}

function checkAnswer() {
  if (answered) return;
  answered = true;
  const q = questions[current];
  let isCorrect = false;
  let userAnswer = '';

  if (q.type === 'choice') {
    userAnswer = selectedOption;
    isCorrect = userAnswer === q.correct;
    document.querySelectorAll('.option').forEach((btn) => {
      btn.style.pointerEvents = 'none';
      const val = btn.dataset.val;
      if (val === q.correct) {
        btn.style.background = '#c6f6d5';
        btn.style.borderColor = '#38a169';
      } else if (val === selectedOption && !isCorrect) {
        btn.style.background = '#fed7d7';
        btn.style.borderColor = '#e53e3e';
      }
    });
  } else {
    const input = document.getElementById('userInput');
    userAnswer = input.value.trim().replace(/\s+/g, '');
    input.disabled = true;
    const normalizedUser = userAnswer;
    const normalizedCorrect = q.correct.replace(/\s+/g, '');
    isCorrect = normalizedUser === normalizedCorrect;
    input.style.borderColor = isCorrect ? '#38a169' : '#e53e3e';
    input.style.background = isCorrect ? '#c6f6d5' : '#fed7d7';
  }

  if (isCorrect) score++;
  answers.push({
    correct: isCorrect,
    userAnswer,
    correctAnswer: q.correct,
    question: `${q.text} ${q.expressionText}`,
    topic: q.topic
  });

  const feedback = document.getElementById('feedback');
  feedback.className = 'feedback ' + (isCorrect ? 'correct' : 'wrong');
  feedback.innerHTML = `<strong>${isCorrect ? '✅ Верно!' : '❌ Неверно'}</strong>
    ${!isCorrect && q.type === 'input' ? `Твой ответ: ${userAnswer}. Правильный ответ: ${q.correct}.<br>` : ''}
    ${!isCorrect && q.type === 'choice' ? `Правильный ответ: ${q.correct}.<br>` : ''}
    ${q.explanation}`;

  const btnRow = document.querySelector('.btn-row');
  const isLast = current === questions.length - 1;
  btnRow.innerHTML = `<button class="btn btn-primary" id="nextBtn">${isLast ? 'Показать результат' : 'Далее →'}</button>`;
  document.getElementById('nextBtn').addEventListener('click', () => {
    current++;
    if (current < questions.length) renderQuestion();
    else showResult();
  });
}

// ============ ФОРМИРОВАНИЕ И СКАЧИВАНИЕ ФАЙЛА ============
function buildFileContent() {
  const elapsedSec = Math.floor((endTime - startTime) / 1000);
  const percent = (score / questions.length) * 100;

  let c = `========================================\n`;
  c += `  РАБОЧИЙ ЛИСТ — СТАТИСТИКА\n`;
  c += `  Тема: Сокращение дробей и буквенные выражения\n`;
  c += `  Класс: 8\n`;
  c += `========================================\n\n`;
  c += `УЧЕНИК\n`;
  c += `  Фамилия: ${student.lastName}\n`;
  c += `  Имя:     ${student.firstName}\n`;
  c += `\n`;
  c += `ВРЕМЯ ВЫПОЛНЕНИЯ\n`;
  c += `  Начало:       ${formatDateTime(startTime)}\n`;
  c += `  Окончание:    ${formatDateTime(endTime)}\n`;
  c += `  Длительность: ${formatTime(elapsedSec)}\n`;
  c += `\n`;
  c += `РЕЗУЛЬТАТ\n`;
  c += `  Правильных ответов: ${score} из ${questions.length}\n`;
  c += `  Процент: ${percent}%\n`;
  c += `\n`;
  c += `ДЕТАЛИЗАЦИЯ ОТВЕТОВ\n`;
  c += `----------------------------------------\n`;
  answers.forEach((a, i) => {
    c += `\nЗадание ${i + 1} [${a.topic}]:\n`;
    c += `  ${a.question}\n`;
    c += `  Ответ ученика:    ${a.userAnswer}\n`;
    c += `  Правильный ответ: ${a.correctAnswer}\n`;
    c += `  Статус: ${a.correct ? 'ВЕРНО' : 'НЕВЕРНО'}\n`;
  });
  c += `\n========================================\n`;
  c += `Файл сформирован: ${formatDateTime(new Date())}\n`;
  c += `========================================\n`;
  return c;
}

function downloadResultFile() {
  const fileContent = buildFileContent();
  const blob = new Blob([fileContent], { type: 'text/plain;charset=utf-8' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  const fileName = `${student.lastName}_${student.firstName}_результат.txt`;
  a.href = url;
  a.download = fileName;
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  URL.revokeObjectURL(url);
  return fileName;
}

function showResult() {
  clearInterval(timerInterval);
  endTime = new Date();
  const elapsedSec = Math.floor((endTime - startTime) / 1000);

  document.getElementById('progressFill').style.width = '100%';
  document.getElementById('progressText').textContent = 'Работа завершена';
  document.getElementById('scoreText').textContent = `Баллы: ${score}`;
  timerEl.style.display = 'none';

  const fileName = downloadResultFile();

  const percent = (score / questions.length) * 100;
  let emoji, title, message;
  if (percent === 100) { emoji = '🏆'; title = 'Превосходно!'; message = 'Все ответы верные! Ты отлично владеешь темой.'; }
  else if (percent >= 80) { emoji = '🎉'; title = 'Отличный результат!'; message = 'Ты хорошо понимаешь тему. Ещё чуть-чуть — и будет идеально!'; }
  else if (percent >= 60) { emoji = '👍'; title = 'Хороший результат'; message = 'Базовые навыки усвоены. Повтори правила преобразования выражений.'; }
  else if (percent >= 40) { emoji = '📚'; title = 'Нужно подтянуть'; message = 'Рекомендуем повторить правила раскрытия скобок и сокращения дробей.'; }
  else { emoji = '💪'; title = 'Не сдавайся!'; message = 'Перечитай теорию и попробуй ещё раз.'; }

  let details = answers.map((a, i) => `
    <div class="result-item">
      <span>Задание ${i + 1} <span style="color:#718096; font-size:12px;">(${a.topic})</span></span>
      <span class="${a.correct ? 'status-ok' : 'status-no'}">${a.correct ? '✓ Верно' : '✗ Неверно'}</span>
    </div>`).join('');

  content.innerHTML = `
    <div class="result">
      <div class="result-emoji">${emoji}</div>
      <div class="result-title">${title}</div>
      <div class="result-score">${score} <span>/ ${questions.length}</span></div>
      <div class="result-message">${message}</div>
      <div class="time-info">
        <div><strong>Ученик:</strong> ${student.lastName} ${student.firstName}</div>
        <div><strong>Начало работы:</strong> ${formatDateTime(startTime)}</div>
        <div><strong>Окончание:</strong> ${formatDateTime(endTime)}</div>
        <div><strong>Время выполнения:</strong> ${formatTime(elapsedSec)}</div>
        <div><strong>Результат:</strong> ${score} из ${questions.length} (${percent}%)</div>
      </div>
      <div class="result-details">${details}</div>
      <div class="success-notice">
        <strong>✅ Файл со статистикой автоматически сформирован и скачан!</strong>
        Имя файла: <strong>${fileName}</strong><br>
        Файл сохранён в папку «Загрузки» на твоём устройстве.
      </div>
      <div class="btn-row" style="justify-content:center;">
        <button class="btn btn-success" id="downloadAgainBtn">📥 Скачать файл ещё раз</button>
        <button class="btn btn-secondary" id="restartBtn">🔄 Пройти ещё раз</button>
      </div>
    </div>
  `;

  document.getElementById('downloadAgainBtn').addEventListener('click', downloadResultFile);
  document.getElementById('restartBtn').addEventListener('click', () => {
    showRegistration();
  });
}

// ============ СТАРТ ============
showRegistration();
</script>
</body>
</html>

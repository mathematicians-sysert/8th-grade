<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Рабочий лист: Площадь, периметр, средняя линия — 8 класс</title>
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
    line-height: 1.6;
    margin-bottom: 14px;
    font-weight: 500;
    color: #2d3748;
  }
  .q-task {
    background: #f7fafc;
    border-left: 4px solid #667eea;
    padding: 14px 18px;
    border-radius: 8px;
    font-size: 15px;
    margin: 12px 0 18px;
    color: #2d3748;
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
    line-height: 1.6;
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
  .feedback .formula {
    display: inline-block;
    background: rgba(255,255,255,0.6);
    padding: 6px 12px;
    border-radius: 6px;
    font-family: 'Cambria Math', 'Times New Roman', serif;
    margin: 4px 0;
  }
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
  }
</style>
</head>
<body>
  <div class="container">
    <div class="header">
      <h1>📐 Площадь, периметр и средняя линия</h1>
      <p>Рабочий лист • 8 класс • 10 задач базового уровня</p>
      <div class="timer" id="timer" style="display:none;">⏱ <span id="timerValue">00:00</span></div>
    </div>
    <div class="progress-wrap" id="progressWrap" style="display:none;">
      <div class="progress-info">
        <span id="progressText">Задача 1 из 10</span>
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

// ============ ГЕНЕРАТОР ЗАДАЧ ============
function generateQuestions() {
  const questions = [];

  // ---------- Q1: Площадь треугольника ----------
  const a1 = randInt(4, 20) * 2;
  const h1 = randInt(3, 15);
  const S1 = (a1 * h1) / 2;
  questions.push({
    topic: 'Площадь △',
    text: `Основание треугольника равно ${a1} см, а высота, проведённая к этому основанию, — ${h1} см.`,
    task: `Найди площадь треугольника (в см²).`,
    correct: String(S1),
    formulaHTML: `S = ${fracHTML('1', '2')} · a · h = ${fracHTML('1', '2')} · ${a1} · ${h1} = ${S1}`,
    formulaText: `S = ½·a·h = ½·${a1}·${h1} = ${S1}`,
    explanation: `Площадь треугольника: S = ½ · a · h = ½ · ${a1} · ${h1} = ${S1} см².`
  });

  // ---------- Q2: Площадь параллелограмма ----------
  const a2 = randInt(5, 18);
  const h2 = randInt(3, 14);
  const S2 = a2 * h2;
  questions.push({
    topic: 'Площадь ∥-грамма',
    text: `Сторона параллелограмма равна ${a2} см, а высота, проведённая к этой стороне, — ${h2} см.`,
    task: `Найди площадь параллелограмма (в см²).`,
    correct: String(S2),
    formulaHTML: `S = a · h = ${a2} · ${h2} = ${S2}`,
    formulaText: `S = a·h = ${a2}·${h2} = ${S2}`,
    explanation: `Площадь параллелограмма: S = a · h = ${a2} · ${h2} = ${S2} см².`
  });

  // ---------- Q3: Площадь трапеции ----------
  const a3 = randInt(6, 16);
  let b3 = randInt(4, 14);
  while (b3 === a3) b3 = randInt(4, 14);
  let h3 = randInt(3, 12);
  if ((a3 + b3) * h3 % 2 !== 0) h3 = h3 * 2;
  const S3 = ((a3 + b3) * h3) / 2;
  questions.push({
    topic: 'Площадь трапеции',
    text: `Основания трапеции равны ${a3} см и ${b3} см, а высота — ${h3} см.`,
    task: `Найди площадь трапеции (в см²).`,
    correct: String(S3),
    formulaHTML: `S = ${fracHTML('1', '2')} · (a + b) · h = ${fracHTML('1', '2')} · (${a3} + ${b3}) · ${h3} = ${S3}`,
    formulaText: `S = ½·(a+b)·h = ½·(${a3}+${b3})·${h3} = ${S3}`,
    explanation: `Площадь трапеции: S = ½ · (a + b) · h = ½ · (${a3} + ${b3}) · ${h3} = ½ · ${a3+b3} · ${h3} = ${S3} см².`
  });

  // ---------- Q4: Периметр параллелограмма ----------
  const a4 = randInt(5, 15);
  const b4 = randInt(5, 15);
  const P4 = 2 * (a4 + b4);
  questions.push({
    topic: 'Периметр ∥-грамма',
    text: `Стороны параллелограмма равны ${a4} см и ${b4} см.`,
    task: `Найди периметр параллелограмма (в см).`,
    correct: String(P4),
    formulaHTML: `P = 2(a + b) = 2(${a4} + ${b4}) = ${P4}`,
    formulaText: `P = 2(a+b) = 2(${a4}+${b4}) = ${P4}`,
    explanation: `Периметр параллелограмма: P = 2(a + b) = 2(${a4} + ${b4}) = 2 · ${a4 + b4} = ${P4} см.`
  });

  // ---------- Q5: Средняя линия треугольника ----------
  const side5 = randInt(8, 30) * 2;
  const m5 = side5 / 2;
  questions.push({
    topic: 'Средняя линия △',
    text: `Сторона треугольника равна ${side5} см.`,
    task: `Найди среднюю линию треугольника, параллельную этой стороне (в см).`,
    correct: String(m5),
    formulaHTML: `m = ${fracHTML('a', '2')} = ${fracHTML(side5, '2')} = ${m5}`,
    formulaText: `m = a/2 = ${side5}/2 = ${m5}`,
    explanation: `Средняя линия треугольника равна половине стороны, которой она параллельна: m = ${side5} / 2 = ${m5} см.`
  });

  // ---------- Q6: Средняя линия трапеции ----------
  const a6 = randInt(6, 20);
  let b6 = randInt(6, 20);
  while ((a6 + b6) % 2 !== 0) b6 = randInt(6, 20);
  const m6 = (a6 + b6) / 2;
  questions.push({
    topic: 'Средняя линия трапеции',
    text: `Основания трапеции равны ${a6} см и ${b6} см.`,
    task: `Найди среднюю линию трапеции (в см).`,
    correct: String(m6),
    formulaHTML: `m = ${fracHTML('a + b', '2')} = ${fracHTML(`${a6} + ${b6}`, '2')} = ${m6}`,
    formulaText: `m = (a+b)/2 = (${a6}+${b6})/2 = ${m6}`,
    explanation: `Средняя линия трапеции равна полусумме оснований: m = (${a6} + ${b6}) / 2 = ${m6} см.`
  });

  // ---------- Q7: Основание треугольника по площади и высоте ----------
  let h7 = randInt(2, 8);
  let a7 = randInt(6, 20);
  let S7 = (a7 * h7) / 2;
  if (!Number.isInteger(S7)) {
    h7 = 4; a7 = 12; S7 = 24;
  }
  questions.push({
    topic: 'Площадь △ (обратная)',
    text: `Площадь треугольника равна ${S7} см², а высота, проведённая к основанию, — ${h7} см.`,
    task: `Найди длину основания треугольника (в см).`,
    correct: String(a7),
    formulaHTML: `a = ${fracHTML('2S', 'h')} = ${fracHTML(`2 · ${S7}`, h7)} = ${a7}`,
    formulaText: `a = 2S/h = (2·${S7})/${h7} = ${a7}`,
    explanation: `Из формулы S = ½ · a · h выражаем a: a = 2S / h = 2 · ${S7} / ${h7} = ${a7} см.`
  });

  // ---------- Q8: Высота параллелограмма по площади и стороне ----------
  const a8 = randInt(5, 15);
  const h8 = randInt(3, 12);
  const S8 = a8 * h8;
  questions.push({
    topic: 'Площадь ∥-грамма (обратная)',
    text: `Площадь параллелограмма равна ${S8} см², а сторона, к которой проведена высота, — ${a8} см.`,
    task: `Найди высоту параллелограмма (в см).`,
    correct: String(h8),
    formulaHTML: `h = ${fracHTML('S', 'a')} = ${fracHTML(S8, a8)} = ${h8}`,
    formulaText: `h = S/a = ${S8}/${a8} = ${h8}`,
    explanation: `Из формулы S = a · h выражаем h: h = S / a = ${S8} / ${a8} = ${h8} см.`
  });

  // ---------- Q9: Периметр равнобедренной трапеции ----------
  const a9 = randInt(10, 20);
  const b9 = randInt(4, a9 - 2);
  const c9 = randInt(5, 12);
  const P9 = a9 + b9 + 2 * c9;
  questions.push({
    topic: 'Периметр трапеции',
    text: `В равнобедренной трапеции основания равны ${a9} см и ${b9} см, а боковая сторона — ${c9} см.`,
    task: `Найди периметр трапеции (в см).`,
    correct: String(P9),
    formulaHTML: `P = a + b + 2c = ${a9} + ${b9} + 2 · ${c9} = ${P9}`,
    formulaText: `P = a+b+2c = ${a9}+${b9}+2·${c9} = ${P9}`,
    explanation: `Периметр равнобедренной трапеции: P = a + b + 2c = ${a9} + ${b9} + 2 · ${c9} = ${P9} см.`
  });

  // ---------- Q10: Площадь трапеции через среднюю линию ----------
  const m10 = randInt(6, 18);
  const h10 = randInt(3, 12);
  const S10 = m10 * h10;
  questions.push({
    topic: 'Площадь трапеции',
    text: `Средняя линия трапеции равна ${m10} см, а высота — ${h10} см.`,
    task: `Найди площадь трапеции (в см²).`,
    correct: String(S10),
    formulaHTML: `S = m · h = ${m10} · ${h10} = ${S10}`,
    formulaText: `S = m·h = ${m10}·${h10} = ${S10}`,
    explanation: `Площадь трапеции через среднюю линию: S = m · h = ${m10} · ${h10} = ${S10} см².`
  });

  return questions;
}

// ============ СОСТОЯНИЕ ============
let student = { lastName: '', firstName: '' };
let questions = [];
let current = 0;
let score = 0;
let answers = [];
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
        ⚠️ Тебе предстоит решить <strong>10 задач</strong> по темам «Площадь, периметр и средняя линия» для треугольников, параллелограммов и трапеций. Отвечай только числом (без единиц измерения). После завершения файл со статистикой будет <strong>автоматически скачан</strong> на твоё устройство.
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
  document.getElementById('progressText').textContent = `Задача ${current + 1} из ${questions.length}`;
  document.getElementById('scoreText').textContent = `Баллы: ${score}`;
  document.getElementById('progressFill').style.width = `${(current / questions.length) * 100}%`;
}

function renderQuestion() {
  const q = questions[current];
  updateProgress();

  let html = `<div class="question">
    <div>
      <span class="q-number">Задача ${current + 1}</span>
      <span class="q-topic">${q.topic}</span>
    </div>
    <div class="q-text">${q.text}</div>
    <div class="q-task">🎯 ${q.task}</div>
    <input type="text" class="input-answer" id="userInput" placeholder="Введи числовой ответ..." autocomplete="off">
    <div class="input-hint">Запиши только число (без единиц измерения).</div>
    <div class="btn-row">
      <button class="btn btn-primary" id="checkBtn" disabled>Проверить</button>
    </div>
    <div id="feedback"></div>
  </div>`;

  content.innerHTML = html;

  const input = document.getElementById('userInput');
  const checkBtn = document.getElementById('checkBtn');
  input.addEventListener('input', () => {
    checkBtn.disabled = input.value.trim() === '';
  });
  input.addEventListener('keypress', (e) => {
    if (e.key === 'Enter' && !checkBtn.disabled) checkAnswer();
  });
  input.focus();
  checkBtn.addEventListener('click', checkAnswer);
}

function checkAnswer() {
  const q = questions[current];
  const input = document.getElementById('userInput');
  const userAnswer = input.value.trim().replace(',', '.');
  input.disabled = true;

  const isCorrect = userAnswer === q.correct || parseFloat(userAnswer) === parseFloat(q.correct);

  if (isCorrect) score++;
  input.style.borderColor = isCorrect ? '#38a169' : '#e53e3e';
  input.style.background = isCorrect ? '#c6f6d5' : '#fed7d7';

  answers.push({
    correct: isCorrect,
    userAnswer,
    correctAnswer: q.correct,
    question: `${q.text} ${q.task}`,
    topic: q.topic,
    formula: q.formulaText
  });

  const feedback = document.getElementById('feedback');
  feedback.className = 'feedback ' + (isCorrect ? 'correct' : 'wrong');
  feedback.innerHTML = `<strong>${isCorrect ? '✅ Верно!' : '❌ Неверно'}</strong>
    ${!isCorrect ? `Твой ответ: ${userAnswer}. Правильный ответ: <strong>${q.correct}</strong>.<br>` : ''}
    <div class="formula">${q.formulaHTML}</div><br>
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
  c += `  Тема: Площадь, периметр и средняя линия\n`;
  c += `        (треугольники, параллелограммы, трапеции)\n`;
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
    c += `\nЗадача ${i + 1} [${a.topic}]:\n`;
    c += `  ${a.question}\n`;
    c += `  Формула: ${a.formula}\n`;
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
  if (percent === 100) { emoji = '🏆'; title = 'Превосходно!'; message = 'Все задачи решены верно! Ты отлично владеешь формулами площади, периметра и средней линии.'; }
  else if (percent >= 80) { emoji = '🎉'; title = 'Отличный результат!'; message = 'Ты хорошо знаешь формулы. Ещё чуть-чуть — и будет идеально!'; }
  else if (percent >= 60) { emoji = '👍'; title = 'Хороший результат'; message = 'Базовые формулы усвоены. Повтори формулы площади и средней линии.'; }
  else if (percent >= 40) { emoji = '📚'; title = 'Нужно подтянуть'; message = 'Рекомендуем повторить формулы: S△ = ½ah, S∥ = ah, Sтрап = ½(a+b)h, m = (a+b)/2.'; }
  else { emoji = '💪'; title = 'Не сдавайся!'; message = 'Перечитай теорию о площадях и средних линиях и попробуй ещё раз.'; }

  let details = answers.map((a, i) => `
    <div class="result-item">
      <span>Задача ${i + 1} <span style="color:#718096; font-size:12px;">(${a.topic})</span></span>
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

<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Рабочий лист: Квадратные уравнения — 8 класс</title>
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
  .structure-info {
    display: flex;
    justify-content: center;
    gap: 12px;
    margin-top: 14px;
    flex-wrap: wrap;
  }
  .structure-badge {
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
  }
  .level-base { background: #c6f6d5; color: #22543d; }
  .level-advanced { background: #feebc8; color: #744210; }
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
  .q-level {
    display: inline-block;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
    margin-left: 8px;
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
  .q-equation {
    background: #f7fafc;
    border-left: 4px solid #667eea;
    padding: 20px 24px;
    border-radius: 8px;
    font-size: 22px;
    font-family: 'Cambria Math', 'Times New Roman', serif;
    font-style: italic;
    margin: 12px 0 18px;
    color: #2d3748;
    text-align: center;
    letter-spacing: 1px;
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
    font-style: italic;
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
  .reg-timer {
    background: rgba(255,255,255,0.15);
    padding: 8px 16px;
    border-radius: 20px;
    font-size: 13px;
    margin-top: 14px;
    display: inline-block;
    font-weight: 700;
  }
  @media (max-width: 600px) {
    .header, .content, .progress-wrap { padding-left: 20px; padding-right: 20px; }
    .header h1 { font-size: 20px; }
    .q-text { font-size: 16px; }
    .q-equation { font-size: 19px; padding: 16px; }
  }
</style>
</head>
<body>
  <div class="container">
    <div class="header">
      <h1>📊 Квадратные уравнения</h1>
      <p>Рабочий лист • 8 класс • 10 заданий</p>
      <div class="structure-info">
        <span class="structure-badge level-base">Базовый: 6</span>
        <span class="structure-badge level-advanced">Повышенный: 4</span>
      </div>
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
function formatTime(seconds) {
  const m = Math.floor(seconds / 60).toString().padStart(2, '0');
  const s = (seconds % 60).toString().padStart(2, '0');
  return `${m}:${s}`;
}
function formatDateTime(d) {
  const pad = n => n.toString().padStart(2, '0');
  return `${pad(d.getDate())}.${pad(d.getMonth()+1)}.${d.getFullYear()} ${pad(d.getHours())}:${pad(d.getMinutes())}:${pad(d.getSeconds())}`;
}
function buildEquation(b, c) {
  let s = 'x²';
  if (b !== 0) {
    const absB = Math.abs(b);
    const sign = b < 0 ? ' − ' : ' + ';
    const coef = absB === 1 ? '' : String(absB);
    s += sign + coef + 'x';
  }
  if (c !== 0) {
    const sign = c < 0 ? ' − ' : ' + ';
    s += sign + Math.abs(c);
  }
  return s + ' = 0';
}
function buildEquationA(a, b, c) {
  let s = '';
  const absA = Math.abs(a);
  if (a < 0) s += '−';
  s += (absA === 1 ? '' : String(absA)) + 'x²';
  if (b !== 0) {
    const absB = Math.abs(b);
    const sign = b < 0 ? ' − ' : ' + ';
    const coef = absB === 1 ? '' : String(absB);
    s += sign + coef + 'x';
  }
  if (c !== 0) {
    const sign = c < 0 ? ' − ' : ' + ';
    s += sign + Math.abs(c);
  }
  return s + ' = 0';
}

// ============ ГЕНЕРАТОР ЗАДАЧ ============
function generateQuestions() {
  const questions = [];

  // ===== БАЗОВЫЙ УРОВЕНЬ (6 заданий) =====

  // Q1: Решить уравнение, найти больший корень
  const x1_1 = randInt(-6, 4);
  let x2_1 = randInt(-6, 4);
  while (x2_1 === x1_1) x2_1 = randInt(-6, 4);
  const b1 = -(x1_1 + x2_1);
  const c1 = x1_1 * x2_1;
  const biggerRoot1 = Math.max(x1_1, x2_1);
  questions.push({
    level: 'base',
    topic: 'Решение уравнения',
    text: `Реши квадратное уравнение:`,
    equation: buildEquation(b1, c1),
    task: `В ответ запиши больший корень.`,
    correct: String(biggerRoot1),
    formulaHTML: `D = ${b1*b1 - 4*c1}<br>x₁ = ${Math.min(x1_1, x2_1)}, x₂ = ${Math.max(x1_1, x2_1)}`,
    formulaText: `D = ${b1*b1 - 4*c1}, x₁ = ${Math.min(x1_1, x2_1)}, x₂ = ${Math.max(x1_1, x2_1)}`,
    explanation: `D = ${b1}² − 4·1·${c1} = ${b1*b1 - 4*c1}. Корни: x₁ = ${Math.min(x1_1, x2_1)}, x₂ = ${Math.max(x1_1, x2_1)}. Больший корень: ${biggerRoot1}.`
  });

  // Q2: Решить уравнение, найти меньший корень
  const x1_2 = randInt(-7, 5);
  let x2_2 = randInt(-7, 5);
  while (x2_2 === x1_2) x2_2 = randInt(-7, 5);
  const b2 = -(x1_2 + x2_2);
  const c2 = x1_2 * x2_2;
  const smallerRoot2 = Math.min(x1_2, x2_2);
  questions.push({
    level: 'base',
    topic: 'Решение уравнения',
    text: `Реши квадратное уравнение:`,
    equation: buildEquation(b2, c2),
    task: `В ответ запиши меньший корень.`,
    correct: String(smallerRoot2),
    formulaHTML: `D = ${b2*b2 - 4*c2}<br>x₁ = ${Math.min(x1_2, x2_2)}, x₂ = ${Math.max(x1_2, x2_2)}`,
    formulaText: `D = ${b2*b2 - 4*c2}, x₁ = ${Math.min(x1_2, x2_2)}, x₂ = ${Math.max(x1_2, x2_2)}`,
    explanation: `D = ${b2*b2 - 4*c2}. Корни: x₁ = ${Math.min(x1_2, x2_2)}, x₂ = ${Math.max(x1_2, x2_2)}. Меньший корень: ${smallerRoot2}.`
  });

  // Q3: Найти дискриминант
  const a3 = randInt(1, 4);
  const b3 = randInt(-8, 8);
  const c3 = randInt(-10, 10);
  const D3 = b3 * b3 - 4 * a3 * c3;
  questions.push({
    level: 'base',
    topic: 'Дискриминант',
    text: `Найди дискриминант квадратного уравнения:`,
    equation: buildEquationA(a3, b3, c3),
    task: `Вычисли D.`,
    correct: String(D3),
    formulaHTML: `D = b² − 4ac = ${b3*b3 - 4*a3*c3}`,
    formulaText: `D = ${b3}² − 4·${a3}·${c3} = ${b3*b3} − ${4*a3*c3} = ${D3}`,
    explanation: `D = b² − 4ac = ${b3}² − 4·${a3}·${c3} = ${b3*b3} − ${4*a3*c3} = ${D3}.`
  });

  // Q4: Неполное квадратное уравнение ax² + bx = 0, найти больший корень
  const a4 = randInt(1, 3);
  const b4 = randInt(2, 8) * (Math.random() < 0.5 ? 1 : -1);
  const root4 = -b4 / a4;
  let a4f = a4, b4f = b4, root4f = root4;
  if (!Number.isInteger(root4f)) {
    a4f = 2; b4f = -6; root4f = 3;
  }
  const biggerRoot4 = Math.max(0, root4f);
  questions.push({
    level: 'base',
    topic: 'Неполное уравнение',
    text: `Реши неполное квадратное уравнение:`,
    equation: buildEquationA(a4f, b4f, 0),
    task: `В ответ запиши больший корень.`,
    correct: String(biggerRoot4),
    formulaHTML: `x₁ = 0, x₂ = ${root4f}`,
    formulaText: `x₁ = 0, x₂ = ${root4f}`,
    explanation: `Выносим x за скобки: x(${a4f}x ${b4f >= 0 ? '+' : '−'} ${Math.abs(b4f)}) = 0. Отсюда x₁ = 0, x₂ = ${root4f}. Больший корень: ${biggerRoot4}.`
  });

  // Q5: Неполное квадратное уравнение ax² − c = 0, найти положительный корень
  const x5 = randInt(2, 7);
  const a5 = randInt(1, 3);
  const c5 = a5 * x5 * x5;
  questions.push({
    level: 'base',
    topic: 'Неполное уравнение',
    text: `Реши неполное квадратное уравнение:`,
    equation: buildEquationA(a5, 0, -c5),
    task: `В ответ запиши положительный корень.`,
    correct: String(x5),
    formulaHTML: `${a5}x² = ${c5}<br>x² = ${x5}²<br>x = ±${x5}`,
    formulaText: `x² = ${x5}², x = ±${x5}`,
    explanation: `${a5}x² = ${c5}, x² = ${c5/a5} = ${x5}². Корни: x = ±${x5}. Положительный корень: ${x5}.`
  });

  // Q6: Сумма корней по теореме Виета
  const x1_6 = randInt(-8, 8);
  let x2_6 = randInt(-8, 8);
  while (x2_6 === x1_6) x2_6 = randInt(-8, 8);
  const b6 = -(x1_6 + x2_6);
  const c6 = x1_6 * x2_6;
  const sumRoots6 = x1_6 + x2_6;
  questions.push({
    level: 'base',
    topic: 'Теорема Виета',
    text: `Не решая уравнения, найди сумму его корней:`,
    equation: buildEquation(b6, c6),
    task: `Вычисли x₁ + x₂.`,
    correct: String(sumRoots6),
    formulaHTML: `По теореме Виета: x₁ + x₂ = −b = ${sumRoots6}`,
    formulaText: `x₁ + x₂ = −b = ${sumRoots6}`,
    explanation: `По теореме Виета: x₁ + x₂ = −b = −(${b6}) = ${sumRoots6}.`
  });

  // ===== ПОВЫШЕННЫЙ УРОВЕНЬ (4 задания) =====

  // Q7: Произведение корней по теореме Виета
  const x1_7 = randInt(-9, 9);
  let x2_7 = randInt(-9, 9);
  while (x2_7 === x1_7 || x2_7 === 0) x2_7 = randInt(-9, 9);
  const b7 = -(x1_7 + x2_7);
  const c7 = x1_7 * x2_7;
  questions.push({
    level: 'advanced',
    topic: 'Теорема Виета',
    text: `Не решая уравнения, найди произведение его корней:`,
    equation: buildEquation(b7, c7),
    task: `Вычисли x₁ · x₂.`,
    correct: String(c7),
    formulaHTML: `По теореме Виета: x₁ · x₂ = c = ${c7}`,
    formulaText: `x₁ · x₂ = c = ${c7}`,
    explanation: `По теореме Виета: x₁ · x₂ = c = ${c7}.`
  });

  // Q8: Составить уравнение по корням (найти свободный член)
  const x1_8 = randInt(-6, 6);
  let x2_8 = randInt(-6, 6);
  while (x2_8 === x1_8) x2_8 = randInt(-6, 6);
  const sumRoots8 = x1_8 + x2_8;
  const prodRoots8 = x1_8 * x2_8;
  const b8 = -sumRoots8;
  questions.push({
    level: 'advanced',
    topic: 'Составление уравнения',
    text: `Составь квадратное уравнение, корни которого равны ${x1_8} и ${x2_8}. Уравнение имеет вид:`,
    equation: `x² ${b8 >= 0 ? '+ ' + (b8 === 0 ? '' : b8) : '− ' + Math.abs(b8)}x + p = 0`,
    task: `Найди свободный член p.`,
    correct: String(prodRoots8),
    formulaHTML: `p = x₁ · x₂ = ${x1_8} · ${x2_8} = ${prodRoots8}`,
    formulaText: `p = x₁·x₂ = ${x1_8}·${x2_8} = ${prodRoots8}`,
    explanation: `По теореме Виета: p = x₁ · x₂ = ${x1_8} · ${x2_8} = ${prodRoots8}.`
  });

  // Q9: Один корень известен, найти второй
  const x1_9 = randInt(-5, 5);
  let x2_9 = randInt(-5, 5);
  while (x2_9 === x1_9) x2_9 = randInt(-5, 5);
  const b9 = -(x1_9 + x2_9);
  const c9 = x1_9 * x2_9;
  questions.push({
    level: 'advanced',
    topic: 'Свойства корней',
    text: `Один из корней уравнения`,
    equation: buildEquation(b9, c9),
    taskText2: `равен ${x1_9}. Найди второй корень.`,
    correct: String(x2_9),
    formulaHTML: `По теореме Виета: x₁ + x₂ = −b = ${-b9}<br>${x1_9} + x₂ = ${-b9}<br>x₂ = ${x2_9}`,
    formulaText: `x₁ + x₂ = ${-b9}, x₂ = ${x2_9}`,
    explanation: `По теореме Виета: x₁ + x₂ = −b = ${-b9}. Подставляем x₁ = ${x1_9}: ${x1_9} + x₂ = ${-b9}, откуда x₂ = ${x2_9}.`
  });

  // Q10: Найти значение выражения через корни
  const x1_10 = randInt(-5, 5);
  let x2_10 = randInt(-5, 5);
  while (x2_10 === x1_10) x2_10 = randInt(-5, 5);
  const b10 = -(x1_10 + x2_10);
  const c10 = x1_10 * x2_10;
  const sum10 = x1_10 + x2_10;
  const prod10 = x1_10 * x2_10;
  const ans10 = sum10 * sum10 - 2 * prod10;
  questions.push({
    level: 'advanced',
    topic: 'Выражение через корни',
    text: `Не решая уравнения, найди значение выражения x₁² + x₂², где x₁ и x₂ — корни уравнения:`,
    equation: buildEquation(b10, c10),
    task: `Вычисли x₁² + x₂².`,
    correct: String(ans10),
    formulaHTML: `x₁² + x₂² = (x₁ + x₂)² − 2x₁x₂ = ${sum10}² − 2·${prod10} = ${ans10}`,
    formulaText: `x₁² + x₂² = ${sum10}² − 2·${prod10} = ${ans10}`,
    explanation: `По теореме Виета: x₁ + x₂ = ${sum10}, x₁·x₂ = ${prod10}. Тогда x₁² + x₂² = (x₁ + x₂)² − 2x₁x₂ = ${sum10}² − 2·${prod10} = ${sum10*sum10} − ${2*prod10} = ${ans10}.`
  });

  return questions;
}

// ============ СОСТОЯНИЕ ============
let student = { lastName: '', firstName: '' };
let questions = [];
let current = 0;
let score = 0;
let answers = [];
// Время начала — с момента запуска страницы
let startTime = new Date();
let endTime = null;
let timerInterval = null;

function levelName(level) {
  return level === 'base' ? 'Базовый' : 'Повышенный';
}
function levelClass(level) {
  return level === 'base' ? 'level-base' : 'level-advanced';
}

// ============ ЭКРАНЫ ============
const content = document.getElementById('content');
const progressWrap = document.getElementById('progressWrap');
const timerEl = document.getElementById('timer');
const timerValue = document.getElementById('timerValue');

// Запускаем таймер сразу при загрузке страницы
function startGlobalTimer() {
  timerEl.style.display = 'inline-block';
  timerInterval = setInterval(() => {
    const elapsed = Math.floor((Date.now() - startTime.getTime()) / 1000);
    timerValue.textContent = formatTime(elapsed);
  }, 1000);
}

function showRegistration() {
  progressWrap.style.display = 'none';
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
        ⚠️ Тебе предстоит решить <strong>10 заданий</strong> по теме «Квадратные уравнения»:<br>
        • <span class="structure-badge level-base">Базовый: 6 заданий</span><br>
        • <span class="structure-badge level-advanced">Повышенный: 4 задания</span><br><br>
        Отвечай только числом. После завершения файл со статистикой будет <strong>автоматически скачан</strong>.<br><br>
        ⏱ <strong>Время отсчитывается с момента открытия страницы</strong> — оно будет зафиксировано в статистике.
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

  progressWrap.style.display = 'block';
  renderQuestion();
}

function updateProgress() {
  document.getElementById('progressText').textContent = `Задание ${current + 1} из ${questions.length}`;
  document.getElementById('scoreText').textContent = `Баллы: ${score}`;
  document.getElementById('progressFill').style.width = `${(current / questions.length) * 100}%`;
}

function renderQuestion() {
  const q = questions[current];
  updateProgress();

  let taskHtml = '';
  if (q.taskText2) {
    taskHtml = `<div class="q-task">🎯 ${q.text} <em>${q.taskText2}</em></div>`;
  } else {
    taskHtml = `<div class="q-task">🎯 ${q.task}</div>`;
  }

  let html = `<div class="question">
    <div>
      <span class="q-number">Задание ${current + 1}</span>
      <span class="q-level ${levelClass(q.level)}">${levelName(q.level)}</span>
      <span class="q-topic">${q.topic}</span>
    </div>
    <div class="q-text">${q.text}</div>
    <div class="q-equation">${q.equation}</div>
    ${taskHtml}
    <input type="text" class="input-answer" id="userInput" placeholder="Введи числовой ответ..." autocomplete="off">
    <div class="input-hint">Запиши только число.</div>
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
    question: `${q.text} ${q.equation} ${q.taskText2 || q.task}`,
    topic: q.topic,
    level: q.level,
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

  const byLevel = { base: { total: 0, correct: 0 }, advanced: { total: 0, correct: 0 } };
  answers.forEach(a => {
    byLevel[a.level].total++;
    if (a.correct) byLevel[a.level].correct++;
  });

  let c = `========================================\n`;
  c += `  РАБОЧИЙ ЛИСТ — СТАТИСТИКА\n`;
  c += `  Тема: Квадратные уравнения\n`;
  c += `  Класс: 8\n`;
  c += `========================================\n\n`;
  c += `УЧЕНИК\n`;
  c += `  Фамилия: ${student.lastName}\n`;
  c += `  Имя:     ${student.firstName}\n`;
  c += `\n`;
  c += `ВРЕМЯ ВЫПОЛНЕНИЯ\n`;
  c += `  Страница открыта: ${formatDateTime(startTime)}\n`;
  c += `  Работа завершена: ${formatDateTime(endTime)}\n`;
  c += `  Общее время:      ${formatTime(elapsedSec)}\n`;
  c += `  (включая время регистрации)\n`;
  c += `\n`;
  c += `ОБЩИЙ РЕЗУЛЬТАТ\n`;
  c += `  Правильных ответов: ${score} из ${questions.length}\n`;
  c += `  Процент: ${percent}%\n`;
  c += `\n`;
  c += `РЕЗУЛЬТАТЫ ПО УРОВНЯМ\n`;
  c += `  Базовый (6 заданий):        ${byLevel.base.correct} / ${byLevel.base.total}\n`;
  c += `  Повышенный (4 задания):     ${byLevel.advanced.correct} / ${byLevel.advanced.total}\n`;
  c += `\n`;
  c += `ДЕТАЛИЗАЦИЯ ОТВЕТОВ\n`;
  c += `----------------------------------------\n`;
  answers.forEach((a, i) => {
    c += `\nЗадание ${i + 1} [${levelName(a.level)} / ${a.topic}]:\n`;
    c += `  ${a.question}\n`;
    c += `  Решение: ${a.formula}\n`;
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

  const byLevel = { base: { total: 0, correct: 0 }, advanced: { total: 0, correct: 0 } };
  answers.forEach(a => {
    byLevel[a.level].total++;
    if (a.correct) byLevel[a.level].correct++;
  });

  const percent = (score / questions.length) * 100;
  let emoji, title, message;
  if (percent === 100) { emoji = '🏆'; title = 'Превосходно!'; message = 'Все задания решены верно! Ты отлично владеешь темой «Квадратные уравнения».'; }
  else if (percent >= 80) { emoji = '🎉'; title = 'Отличный результат!'; message = 'Ты хорошо понимаешь тему. Ещё чуть-чуть — и будет идеально!'; }
  else if (percent >= 60) { emoji = '👍'; title = 'Хороший результат'; message = 'Базовые навыки усвоены. Повтори задания повышенного уровня.'; }
  else if (percent >= 40) { emoji = '📚'; title = 'Нужно подтянуть'; message = 'Рекомендуем повторить формулу дискриминанта и теорему Виета.'; }
  else { emoji = '💪'; title = 'Не сдавайся!'; message = 'Перечитай теорию о квадратных уравнениях и попробуй ещё раз.'; }

  let details = answers.map((a, i) => `
    <div class="result-item">
      <span>Задание ${i + 1} <span class="q-level ${levelClass(a.level)}" style="margin-left:6px; font-size:11px;">${levelName(a.level)}</span></span>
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
        <div><strong>Страница открыта:</strong> ${formatDateTime(startTime)}</div>
        <div><strong>Работа завершена:</strong> ${formatDateTime(endTime)}</div>
        <div><strong>Общее время:</strong> ${formatTime(elapsedSec)} <span style="font-size:12px; color:#718096;">(включая регистрацию)</span></div>
        <div><strong>Результат:</strong> ${score} из ${questions.length} (${percent}%)</div>
        <div style="margin-top:8px; border-top:1px solid #cbd5e0; padding-top:8px;">
          <strong>По уровням:</strong><br>
          <span class="q-level level-base">Базовый</span> ${byLevel.base.correct} / ${byLevel.base.total} &nbsp;
          <span class="q-level level-advanced">Повышенный</span> ${byLevel.advanced.correct} / ${byLevel.advanced.total}
        </div>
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
    // При повторном прохождении — сбрасываем время начала
    startTime = new Date();
    startGlobalTimer();
    showRegistration();
  });
}

// ============ СТАРТ ============
// Таймер запускается сразу при загрузке страницы
startGlobalTimer();
showRegistration();
</script>
</body>
</html>

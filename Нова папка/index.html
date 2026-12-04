<index.html>
<html lang="uk">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Тренування з ПДР</title>
  <style>
    body {
      font-family: system-ui, sans-serif;
      max-width: 650px;
      margin: 0 auto;
      padding: 20px;
      background: #f4f6f8;
      color: #17202a;
    }
    .card {
      background: white;
      padding: 22px;
      border-radius: 16px;
      box-shadow: 0 4px 16px #00000012;
    }
    .muted { color: #5f6b76; }
    .answer {
      display: block;
      width: 100%;
      text-align: left;
      padding: 14px;
      margin: 10px 0;
      border: 1px solid #ccd3da;
      border-radius: 10px;
      background: white;
      font-size: 16px;
      cursor: pointer;
    }
    .answer:disabled { cursor: default; color: #17202a; opacity: 1; }
    .correct { background: #d9f7df; border-color: #239342; }
    .wrong { background: #ffe0e0; border-color: #cc3b3b; }
    #next {
      margin-top: 12px;
      padding: 12px 18px;
      border: 0;
      border-radius: 10px;
      background: #1769aa;
      color: white;
      font-size: 16px;
      cursor: pointer;
    }
    #next:disabled { background: #aab4bd; cursor: default; }
  </style>
</head>
<body>
  <main class="card">
    <h1>Тренування з ПДР</h1>
    <p id="progress" class="muted"></p>
    <h2 id="question"></h2>
    <div id="answers"></div>
    <p id="feedback" aria-live="polite"></p>
    <p id="score" class="muted"></p>
    <button id="next" disabled>Наступне питання</button>
  </main>

  <script>
    // Замінюй ці приклади своїми питаннями.
    // correctIndex — номер правильної відповіді, починаючи з 0.
    const questions = [
      {
        question: "Що потрібно зробити перед початком руху?",
        answers: [
          "Переконатися, що це безпечно",
          "Одразу рушити",
          "Подати звуковий сигнал"
        ],
        correctIndex: 0
      },
      {
        question: "Який сигнал світлофора дозволяє рух?",
        answers: ["Червоний", "Зелений", "Жовтий"],
        correctIndex: 1
      },
      {
        question: "Що варто зробити, наближаючись до пішохідного переходу?",
        answers: [
          "Зменшити швидкість і бути готовим зупинитися",
          "Прискоритися",
          "Подати звуковий сигнал у будь-якому разі"
        ],
        correctIndex: 0
      }
    ];

    let current = 0;
    let correctCount = 0;
    let answered = false;

    const questionEl = document.getElementById("question");
    const answersEl = document.getElementById("answers");
    const progressEl = document.getElementById("progress");
    const feedbackEl = document.getElementById("feedback");
    const scoreEl = document.getElementById("score");
    const nextButton = document.getElementById("next");

    function showQuestion() {
      answered = false;
      const item = questions[current];

      progressEl.textContent = `Питання ${current + 1} із ${questions.length}`;
      questionEl.textContent = item.question;
      answersEl.replaceChildren();
      feedbackEl.textContent = "";
      scoreEl.textContent = `Правильних відповідей: ${correctCount}`;
      nextButton.disabled = true;
      nextButton.textContent =
        current === questions.length - 1 ? "Почати спочатку" : "Наступне питання";

      item.answers.forEach((answer, index) => {
        const button = document.createElement("button");
        button.className = "answer";
        button.textContent = answer;
        button.addEventListener("click", () => selectAnswer(index));
        answersEl.appendChild(button);
      });
    }

    function selectAnswer(selectedIndex) {
      if (answered) return;
      answered = true;

      const item = questions[current];
      const buttons = answersEl.querySelectorAll(".answer");

      buttons.forEach((button, index) => {
        button.disabled = true;
        if (index === item.correctIndex) button.classList.add("correct");
        if (index === selectedIndex && index !== item.correctIndex) {
          button.classList.add("wrong");
        }
      });

      if (selectedIndex === item.correctIndex) {
        correctCount++;
        feedbackEl.textContent = "Правильно!";
      } else {
        feedbackEl.textContent =
          `Неправильно. Правильна відповідь: ${item.answers[item.correctIndex]}`;
      }

      scoreEl.textContent = `Правильних відповідей: ${correctCount}`;
      nextButton.disabled = false;
    }

    nextButton.addEventListener("click", () => {
      if (current === questions.length - 1) {
        current = 0;
        correctCount = 0;
      } else {
        current++;
      }
      showQuestion();
    });

    showQuestion();
  </script>
</body>
</html>

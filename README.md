# Quiz.app
Interactive quiz app
<!DOCTYPE html>
<html lang="ml">
<head>
  <meta charset="UTF-8">
  <title>മലയാളം ക്വിസ്</title>
  <style>
    body { font-family: 'Noto Sans Malayalam', Arial, sans-serif; text-align: center; padding: 30px; background: #f9f9f9; }
    .quiz-box { max-width: 600px; margin: auto; padding: 20px; border: 2px solid #ddd; border-radius: 15px; background: #fff; box-shadow: 2px 2px 10px rgba(0,0,0,0.1); }
    .question { font-size: 22px; margin-bottom: 20px; }
    .option { display: block; margin: 10px 0; padding: 12px; background: #eee; border-radius: 8px; cursor: pointer; border: none; font-size: 18px; }
    .correct { background-color: #c8e6c9 !important; }
    .wrong { background-color: #ffcdd2 !important; }
    #score { font-size: 20px; margin-top: 25px; }
  </style>
</head>
<body>
  <div class="quiz-box">
    <div class="question" id="question">ചോദ്യം വായിക്കാം...</div>
    <div id="options"></div>
    <div id="score"></div>
  </div>

  <script>
    const quiz = [
      {
        question: "ഭാരതത്തിന്റെ തലസ്ഥാനം ഏതാണ്?",
        options: ["മുംബൈ", "ചെന്നൈ", "ന്യൂഡൽഹി", "കൊൽക്കത്ത"],
        answer: "ന്യൂഡൽഹി"
      },
      {
        question: "ആരാണ് ഇന്ത്യയുടെ പ്രഥമ പ്രധാനമന്ത്രി?",
        options: ["സർദാർ പട്ടേൽ", "ജവഹർലാൽ നെഹ്റു", "ഗാന്ധിജി", "ഇന്ദിരാഗാന്ധി"],
        answer: "ജവഹർലാൽ നെഹ്റു"
      }
    ];

    let current = 0;
    let score = 0;

    function loadQuestion() {
      const q = quiz[current];
      document.getElementById("question").textContent = q.question;
      const optionsDiv = document.getElementById("options");
      optionsDiv.innerHTML = "";

      q.options.forEach(option => {
        const btn = document.createElement("button");
        btn.textContent = option;
        btn.className = "option";
        btn.onclick = () => checkAnswer(option, btn);
        optionsDiv.appendChild(btn);
      });
    }

    function checkAnswer(selected, btn) {
      const correct = quiz[current].answer;
      if (selected === correct) {
        btn.classList.add("correct");
        score++;
      } else {
        btn.classList.add("wrong");
      }

      Array.from(document.getElementsByClassName("option")).forEach(b => b.disabled = true);

      setTimeout(() => {
        current++;
        if (current < quiz.length) {
          loadQuestion();
        } else {
          document.getElementById("question").textContent = "ക്വിസ് പൂർത്തിയായി!";
          document.getElementById("options").innerHTML = "";
          document.getElementById("score").textContent = `നിങ്ങളുടെ സ്കോർ: ${score}/${quiz.length}`;
        }
      }, 1000);
    }

    loadQuestion();
  </script>
</body>
</html>



<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Quiz – Batalha de Rima do Brasil</title>

  <link href="https://fonts.googleapis.com/css2?family=Rubik+Mono+One&family=Montserrat:wght@400;700&display=swap" rel="stylesheet">

  <style>
    body {
      font-family: 'Montserrat', sans-serif;
      background: radial-gradient(circle at top, #111 0%, #000 60%);
      color: #fff;
      margin: 0;
      min-height: 100vh;
    }

    .container {
      max-width: 900px;
      margin: 40px auto;
      background: #0f0f0f;
      border: 2px solid #e63946;
      border-radius: 16px;
      padding: 30px;
      box-shadow: 0 0 40px rgba(230,57,70,0.25);
    }

    h1 {
      font-family: 'Rubik Mono One', sans-serif;
      text-align: center;
      text-transform: uppercase;
      letter-spacing: 2px;
    }

    .subtitle {
      text-align: center;
      color: #bbb;
      margin-bottom: 30px;
    }

    .options button {
      width: 100%;
      margin: 10px 0;
      padding: 14px;
      background: #1a1a1a;
      border: 2px solid #333;
      border-radius: 10px;
      color: #fff;
      cursor: pointer;
      text-align: left;
    }

    .options button:hover {
      border-color: #e63946;
      background: #222;
    }

    .correct { background: #1e7f43; }
    .wrong { background: #8b1e1e; }

    #nextBtn {
      display: none;
      margin-top: 20px;
      padding: 14px 26px;
      background: linear-gradient(135deg,#e63946,#ff6b6b);
      border: none;
      border-radius: 12px;
      color: #fff;
      font-weight: bold;
      cursor: pointer;
    }
  </style>
</head>

<body>
  <div class="container">
    <h1>Quiz da Batalha de Rima</h1>
    <p class="subtitle">Rua, improviso e respeito 🎤🔥</p>

    <div id="quiz"></div>
    <button id="nextBtn">PRÓXIMA RIMA</button>
    <div id="result"></div>
  </div>

<script>
const questions = [
  {
    question: "Quem é esse MC?",
    mediaType: "video",
    mediaSrc: "https://www.youtube.com/embed/6n8z5jTQ1F8",
    options: ["Emicida", "Xamã", "Djonga", "Orochi"],
    answer: 0
  },
  {
    question: "Reconhece a voz?",
    mediaType: "audio",
    mediaSrc: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3",
    options: ["MC Sid", "Kant", "César MC", "Choice"],
    answer: 2
  }
];

let currentQuestion = 0;
let score = 0;
let suddenDeath = false;

const quizDiv = document.getElementById("quiz");
const nextBtn = document.getElementById("nextBtn");
const resultDiv = document.getElementById("result");

function showQuestion() {
  const q = questions[currentQuestion];

  let media = "";
  if (q.mediaType === "video") {
    media = `
      <div style="position:relative;margin-bottom:15px;">
        <div id="lockOverlay" style="position:absolute;inset:0;background:#000c;display:flex;align-items:center;justify-content:center;border-radius:12px;font-weight:bold;">
          🔒 RESPONDA PRA LIBERAR
        </div>
        <div style="padding-top:56.25%;position:relative;">
          <iframe src="${q.mediaSrc}" style="position:absolute;top:0;left:0;width:100%;height:100%;border-radius:12px;" frameborder="0"></iframe>
        </div>
      </div>`;
  }

  if (q.mediaType === "audio") {
    media = `<audio id="audio" controls disabled style="width:100%;margin-bottom:15px;">
      <source src="${q.mediaSrc}" type="audio/mpeg">
    </audio>`;
  }

  quizDiv.innerHTML = `
    <h2>${q.question}</h2>
    ${media}
    <div class="options">
      ${q.options.map((o,i)=>`<button onclick="selectAnswer(${i})">${o}</button>`).join("")}
    </div>`;
  nextBtn.style.display = "none";
}

function selectAnswer(i) {
  const q = questions[currentQuestion];
  document.querySelectorAll("button").forEach((b,idx)=>{
    b.disabled=true;
    if(idx===q.answer) b.classList.add("correct");
    if(idx===i && i!==q.answer) b.classList.add("wrong");
  });

  if (i !== q.answer && suddenDeath) {
    quizDiv.innerHTML = "<h2>💀 MORTE SÚBITA</h2><p>A rua cobrou.</p>";
    return;
  }

  if (i === q.answer) score++;

  const overlay = document.getElementById("lockOverlay");
  if (overlay) overlay.remove();
  const audio = document.getElementById("audio");
  if (audio) audio.disabled=false;

  nextBtn.style.display = "block";
}

nextBtn.onclick = () => {
  currentQuestion++;
  if (currentQuestion < questions.length) showQuestion();
  else finish();
};

function finish() {
  let rank = "🧱 TREINA MAIS";
  if (score === questions.length) rank = "🏆 LENDA DA RUA";
  else if (score > 0) rank = "🔥 MC DE RESPEITO";

  resultDiv.innerHTML = `<h2>${rank}</h2><p>${score}/${questions.length}</p>`;

  if (rank.includes("LENDA")) {
    resultDiv.innerHTML += `<button onclick="secretMode()">MODO SECRETO 👑</button>`;
  }
}

function secretMode() {
  suddenDeath = true;
  questions.push({
    question: "Quanto tempo dura um round clássico?",
    options: ["30s","45s","60s","90s"],
    answer: 2
  });

  const beat = new Audio("https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3");
  beat.loop = true;
  beat.volume = 0.4;
  beat.play();

  currentQuestion = 0;
  score = 0;
  showQuestion();
}

showQuestion();
</script>
</body>
</html>

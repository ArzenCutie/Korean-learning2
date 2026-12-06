
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>韓国語を学ぼう！</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f5f6fa;
    color: #252638;
}

header {
    background: linear-gradient(135deg, #667eea, #764ba2);
    color: white;
    padding: 35px 20px;
    text-align: center;
}

header h1 {
    font-size: 30px;
    margin-bottom: 10px;
}

header p {
    opacity: 0.9;
}

nav {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 10px;
    padding: 15px;
    background: white;
    box-shadow: 0 2px 8px #00000010;
}

nav button {
    border: none;
    background: #f0f0f7;
    padding: 11px 20px;
    border-radius: 20px;
    cursor: pointer;
    font-weight: bold;
}

nav button.active,
nav button:hover {
    background: #667eea;
    color: white;
}

.container {
    max-width: 1000px;
    margin: 30px auto;
    padding: 15px;
}

.section {
    display: none;
}

.section.active {
    display: block;
}

.welcome {
    background: white;
    border-radius: 18px;
    padding: 30px;
    text-align: center;
    box-shadow: 0 4px 15px #00000008;
}

.welcome h2 {
    margin-bottom: 15px;
}

.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 18px;
    margin-top: 20px;
}

.card {
    background: white;
    padding: 25px;
    border-radius: 16px;
    text-align: center;
    box-shadow: 0 4px 12px #00000008;
    transition: 0.2s;
}

.card:hover {
    transform: translateY(-4px);
}

.korean {
    font-size: 27px;
    font-weight: bold;
    color: #667eea;
    margin: 15px 0;
}

.pronunciation {
    font-size: 16px;
    color: #777;
    margin-bottom: 10px;
}

.meaning {
    font-size: 17px;
    margin-bottom: 15px;
}

button.action {
    border: none;
    background: #667eea;
    color: white;
    padding: 10px 18px;
    border-radius: 10px;
    cursor: pointer;
}

button.action:hover {
    background: #5265cf;
}

.quiz-box {
    background: white;
    border-radius: 18px;
    padding: 30px;
    text-align: center;
}

.quiz-question {
    font-size: 23px;
    margin: 25px 0;
}

.quiz-options {
    display: grid;
    gap: 12px;
    max-width: 400px;
    margin: auto;
}

.quiz-options button {
    padding: 15px;
    border: 2px solid #e5e5f0;
    background: white;
    border-radius: 12px;
    cursor: pointer;
    font-size: 17px;
}

.quiz-options button:hover {
    background: #eeeeff;
    border-color: #667eea;
}

#result {
    margin-top: 20px;
    font-weight: bold;
}

footer {
    text-align: center;
    padding: 30px;
    color: #999;
}

@media(max-width: 600px) {
    header h1 {
        font-size: 24px;
    }

    nav button {
        padding: 9px 13px;
    }
}
</style>
</head>

<body>

<header>
    <h1>🇰🇷 韓国語を学ぼう！</h1>
    <p>楽しく韓国語を勉強しましょう！</p>
</header>

<nav>
    <button class="active" onclick="showSection('home',this)">ホーム</button>
    <button onclick="showSection('words',this)">単語学習</button>
    <button onclick="showSection('sentences',this)">文章学習</button>
    <button onclick="showSection('quiz',this)">韓国語クイズ</button>
</nav>

<div class="container">

<section id="home" class="section active">
    <div class="welcome">
        <h2>ようこそ！</h2>
        <p>ここでは韓国語の発音・意味・日常会話を学べます。</p>
        <br>
        <p>初心者でも簡単に韓国語を勉強できます！</p>
    </div>

    <div class="cards">
        <div class="card">
            <h3>📚 単語学習</h3>
            <p>韓国語の基本単語を覚えよう！</p>
        </div>
        <div class="card">
            <h3>💬 文章学習</h3>
            <p>日常会話で使う文章を学ぼう！</p>
        </div>
        <div class="card">
            <h3>🎯 クイズ</h3>
            <p>覚えた韓国語をテストしよう！</p>
        </div>
    </div>
</section>

<section id="words" class="section">
    <h2>📚 単語学習</h2>
    <div class="cards" id="wordCards"></div>
</section>

<section id="sentences" class="section">
    <h2>💬 文章学習</h2>
    <div class="cards" id="sentenceCards"></div>
</section>

<section id="quiz" class="section">
    <div class="quiz-box">
        <h2>🎯 韓国語クイズ</h2>
        <p>日本語の意味に合う韓国語を選んでください。</p>

        <div class="quiz-question" id="question">
            準備中...
        </div>

        <div class="quiz-options" id="options"></div>

        <p id="result"></p>
        <br>
        <button class="action" onclick="nextQuestion()">次の問題 →</button>
        <p id="score" style="margin-top:20px;">正解数：0</p>
    </div>
</section>

</div>

<footer>
    © 2026 韓国語を学ぼう！ All Rights Reserved.
</footer>

<script>
const words = [
    ["안녕하세요","アンニョンハセヨ","こんにちは"],
    ["안녕","アンニョン","やあ / バイバイ"],
    ["감사합니다","カムサハムニダ","ありがとうございます"],
    ["고마워요","コマウォヨ","ありがとう"],
    ["사랑해요","サランヘヨ","愛しています"],
    ["미안해요","ミアネヨ","ごめんなさい"],
    ["네","ネ","はい"],
    ["아니요","アニヨ","いいえ"],
    ["괜찮아요","クェンチャナヨ","大丈夫です"],
    ["좋아요","チョアヨ","いいですね"],
    ["맛있어요","マシッソヨ","おいしいです"],
    ["친구","チング","友達"],
    ["학교","ハッキョ","学校"],
    ["물","ムル","水"],
    ["밥","パプ","ご飯"],
    ["사람","サラム","人"],
    ["오늘","オヌル","今日"],
    ["내일","ネイル","明日"],
    ["지금","チグム","今"],
    ["이름","イルム","名前"]
];

const sentences = [
    ["뭐 해요?","ムォ ヘヨ？","何をしていますか？"],
    ["어디 가요?","オディ カヨ？","どこに行きますか？"],
    ["밥 먹었어요?","パプ モゴッソヨ？","ご飯を食べましたか？"],
    ["보고 싶어요","ポゴ シポヨ","会いたいです"],
    ["잘 자요","チャル ジャヨ","おやすみなさい"],
    ["좋은 아침이에요","チョウン アチミエヨ","おはようございます"],
    ["이거 뭐예요?","イゴ ムォエヨ？","これは何ですか？"],
    ["얼마예요?","オルマエヨ？","いくらですか？"],
    ["도와주세요","トワジュセヨ","助けてください"],
    ["한국어를 공부해요","ハングゴルル コンブヘヨ","韓国語を勉強しています"]
];

function showSection(id, button) {
    document.querySelectorAll(".section").forEach(s => {
        s.classList.remove("active");
    });

    document.getElementById(id).classList.add("active");

    document.querySelectorAll("nav button").forEach(b => {
        b.classList.remove("active");
    });

    button.classList.add("active");
}

function createCard(item) {
    return `
    <div class="card">
        <div class="korean">${item[0]}</div>
        <div class="pronunciation">${item[1]}</div>
        <div class="meaning">${item[2]}</div>
        <button class="action" onclick="speak('${item[0]}')">
            🔊 発音を聞く
        </button>
    </div>`;
}

document.getElementById("wordCards").innerHTML =
    words.map(createCard).join("");

document.getElementById("sentenceCards").innerHTML =
    sentences.map(createCard).join("");

function speak(text) {
    if (!("speechSynthesis" in window)) {
        alert("音声機能に対応していません。");
        return;
    }

    speechSynthesis.cancel();

    const speech = new SpeechSynthesisUtterance(text);
    speech.lang = "ko-KR";
    speech.rate = 0.85;

    speechSynthesis.speak(speech);
}

let currentQuestion;
let score = 0;
let answered = false;

function nextQuestion() {
    answered = false;

    document.getElementById("result").textContent = "";

    currentQuestion = words[
        Math.floor(Math.random() * words.length)
    ];

    document.getElementById("question").textContent =
        currentQuestion[2];

    let choices = [currentQuestion];

    while (choices.length < 4) {
        let random = words[
            Math.floor(Math.random() * words.length)
        ];

        if (!choices.includes(random)) {
            choices.push(random);
        }
    }

    choices.sort(() => Math.random() - 0.5);

    document.getElementById("options").innerHTML =
        choices.map(item => `
        <button onclick="checkAnswer('${item[0]}')">
            ${item[0]}
        </button>
        `).join("");
}

function checkAnswer(answer) {
    if (answered) return;

    answered = true;

    if (answer === currentQuestion[0]) {
        score++;
        document.getElementById("result").textContent =
            "⭕ 正解！すばらしい！";
        document.getElementById("result").style.color = "green";
    } else {
        document.getElementById("result").textContent =
            "❌ 不正解！正解は " + currentQuestion[0];
        document.getElementById("result").style.color = "red";
    }

    document.getElementById("score").textContent =
        "正解数：" + score;
}

nextQuestion();
</script>

</body>
</html>

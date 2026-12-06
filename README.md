
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>KOREAN CLASS | 韓国語学習</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;600;700;800&family=Noto+Sans+KR:wght@400;500;700;800&display=swap');

:root {
    --main: #7167ee;
    --main-dark: #574bd2;
    --bg: #f6f7fc;
    --white: #ffffff;
    --text: #24243a;
    --sub: #9293a7;
    --border: #ececf4;
    --green: #36b98b;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Noto Sans JP', sans-serif;
    background: var(--bg);
    color: var(--text);
}

button, input, select {
    font: inherit;
}

button {
    cursor: pointer;
}

/* HEADER */

.header {
    height: 72px;
    background: white;
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 7%;
    position: sticky;
    top: 0;
    z-index: 10;
}

.logo {
    font-size: 21px;
    font-weight: 800;
    letter-spacing: -1px;
}

.logo span {
    color: var(--main);
}

.header-right {
    color: var(--sub);
    font-size: 13px;
}

/* LAYOUT */

.layout {
    max-width: 1250px;
    margin: 35px auto;
    padding: 0 22px;
    display: grid;
    grid-template-columns: 235px 1fr;
    gap: 28px;
}

/* SIDEBAR */

.sidebar {
    background: white;
    padding: 20px 14px;
    border-radius: 17px;
    height: fit-content;
    position: sticky;
    top: 95px;
}

.side-title {
    font-size: 11px;
    font-weight: 800;
    color: #aaaabd;
    margin: 12px 12px;
    letter-spacing: 1px;
}

.nav-item {
    width: 100%;
    display: flex;
    gap: 12px;
    align-items: center;
    padding: 13px 14px;
    border: none;
    background: transparent;
    border-radius: 10px;
    text-align: left;
    color: #77788d;
    margin-bottom: 5px;
    transition: .2s;
}

.nav-item:hover {
    background: #f5f4ff;
    color: var(--main);
}

.nav-item.active {
    background: #eeedff;
    color: var(--main);
    font-weight: 700;
}

.progress-card {
    margin-top: 25px;
    padding: 16px;
    background: #f8f7ff;
    border-radius: 12px;
}

.progress-number {
    font-size: 25px;
    font-weight: 800;
    color: var(--main);
}

.progress-track {
    height: 7px;
    background: #e6e3fb;
    border-radius: 10px;
    margin-top: 12px;
    overflow: hidden;
}

.progress-fill {
    height: 100%;
    width: 0%;
    background: var(--main);
    border-radius: 10px;
    transition: .3s;
}

/* MAIN */

main {
    min-width: 0;
}

.page {
    display: none;
}

.page.active {
    display: block;
}

.page-heading {
    margin-bottom: 25px;
}

.page-heading h1 {
    font-size: 26px;
    margin-bottom: 7px;
}

.page-heading p {
    color: var(--sub);
    font-size: 14px;
}

/* HERO */

.hero {
    background: linear-gradient(120deg, #7167ee, #9b79e9);
    color: white;
    border-radius: 20px;
    padding: 36px;
    position: relative;
    overflow: hidden;
}

.hero:after {
    content: "한국어";
    position: absolute;
    right: 25px;
    bottom: -15px;
    font-family: 'Noto Sans KR';
    font-size: 90px;
    font-weight: 800;
    opacity: .12;
}

.hero-label {
    font-size: 12px;
    opacity: .8;
    letter-spacing: 2px;
}

.hero h1 {
    font-size: 29px;
    margin: 13px 0;
}

.hero p {
    font-size: 14px;
    opacity: .9;
    line-height: 1.8;
}

.hero button {
    border: none;
    padding: 12px 22px;
    border-radius: 9px;
    margin-top: 23px;
    background: white;
    color: var(--main);
    font-weight: 700;
}

/* STATISTICS */

.stats {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 15px;
    margin: 23px 0;
}

.stat {
    background: white;
    border-radius: 14px;
    padding: 20px;
    border: 1px solid var(--border);
}

.stat-icon {
    font-size: 22px;
}

.stat h2 {
    font-size: 25px;
    margin-top: 10px;
}

.stat p {
    color: var(--sub);
    font-size: 12px;
}

/* CARDS */

.section-title {
    font-size: 18px;
    margin: 28px 0 15px;
}

.category-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 13px;
}

.category {
    background: white;
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 19px;
    text-align: left;
    transition: .2s;
}

.category:hover {
    border-color: var(--main);
    transform: translateY(-3px);
}

.category .emoji {
    font-size: 27px;
}

.category h3 {
    margin: 10px 0 5px;
    font-size: 14px;
}

.category p {
    color: var(--sub);
    font-size: 11px;
}

/* FILTERS */

.filters {
    display: flex;
    gap: 9px;
    flex-wrap: wrap;
    margin: 20px 0;
}

.filter {
    background: white;
    border: 1px solid var(--border);
    padding: 9px 15px;
    border-radius: 20px;
    font-size: 12px;
    color: #77788d;
}

.filter.active {
    background: var(--main);
    color: white;
    border-color: var(--main);
}

.search {
    width: 100%;
    border: 1px solid var(--border);
    background: white;
    padding: 14px 16px;
    border-radius: 11px;
    outline: none;
}

.search:focus {
    border-color: var(--main);
}

/* WORD CARDS */

.word-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 15px;
}

.word-card {
    background: white;
    border: 1px solid var(--border);
    border-radius: 15px;
    padding: 22px;
    transition: .2s;
}

.word-card:hover {
    border-color: #c7c1ff;
}

.word-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.level {
    font-size: 10px;
    padding: 5px 9px;
    border-radius: 20px;
    background: #eeedff;
    color: var(--main);
}

.word-korean {
    font-family: 'Noto Sans KR';
    font-size: 27px;
    font-weight: 800;
    color: var(--main);
    margin: 20px 0 5px;
}

.word-pronunciation {
    color: #85859a;
    font-size: 13px;
}

.word-meaning {
    font-size: 14px;
    font-weight: 700;
    margin-top: 12px;
}

.word-bottom {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: 20px;
    gap: 8px;
}

.small-btn {
    border: 1px solid var(--border);
    background: white;
    padding: 8px 12px;
    border-radius: 8px;
    font-size: 12px;
}

.small-btn:hover {
    background: #f1f0ff;
    color: var(--main);
}

.small-btn.learned {
    background: #e9faf4;
    color: #239d75;
    border-color: #c5f0df;
}

/* QUIZ */

.quiz-container {
    background: white;
    border: 1px solid var(--border);
    padding: 30px;
    border-radius: 18px;
    text-align: center;
}

.quiz-count {
    color: var(--sub);
    font-size: 12px;
}

.quiz-question {
    font-size: 27px;
    font-weight: 800;
    margin: 30px 0;
}

.quiz-description {
    color: var(--sub);
    font-size: 13px;
}

.quiz-options {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    max-width: 550px;
    margin: 25px auto;
}

.quiz-option {
    background: white;
    border: 1px solid var(--border);
    padding: 17px;
    border-radius: 11px;
    font-family: 'Noto Sans KR';
    font-size: 17px;
    font-weight: 700;
}

.quiz-option:hover:not(:disabled) {
    border-color: var(--main);
    background: #f7f6ff;
}

.quiz-option.correct {
    background: #e9faf4;
    border-color: var(--green);
    color: #239d75;
}

.quiz-option.wrong {
    background: #fff0f0;
    border-color: #ed7777;
    color: #d65d5d;
}

.quiz-option:disabled {
    cursor: default;
}

.quiz-result {
    min-height: 28px;
    font-weight: 700;
    margin: 15px;
}

.primary-btn {
    border: none;
    background: var(--main);
    color: white;
    padding: 13px 25px;
    border-radius: 10px;
    font-weight: 700;
}

.primary-btn:hover {
    background: var(--main-dark);
}

/* SENTENCES */

.sentence-card {
    background: white;
    border: 1px solid var(--border);
    padding: 23px;
    border-radius: 15px;
    margin-bottom: 13px;
}

.sentence-korean {
    font-family: 'Noto Sans KR';
    font-size: 23px;
    font-weight: 800;
    color: var(--main);
}

.sentence-pronunciation {
    color: var(--sub);
    font-size: 13px;
    margin: 8px 0;
}

.sentence-meaning {
    font-size: 14px;
    font-weight: 700;
}

/* FOOTER */

footer {
    text-align: center;
    color: #aaaabd;
    padding: 35px;
    font-size: 12px;
}

/* MOBILE */

@media(max-width: 800px) {
    .layout {
        grid-template-columns: 1fr;
        margin-top: 15px;
    }

    .sidebar {
        position: static;
    }

    .sidebar nav {
        display: grid;
        grid-template-columns: repeat(2, 1fr);
    }

    .progress-card {
        display: none;
    }

    .header {
        padding: 0 18px;
    }
}

@media(max-width: 500px) {
    .word-grid,
    .category-grid,
    .stats {
        grid-template-columns: 1fr;
    }

    .quiz-options {
        grid-template-columns: 1fr;
    }

    .hero {
        padding: 25px;
    }

    .hero h1 {
        font-size: 23px;
    }
}
</style>
</head>

<body>

<header class="header">
    <div class="logo">KOREAN<span>CLASS.</span></div>
    <div class="header-right">🇯🇵 日本語で韓国語を学ぼう</div>
</header>

<div class="layout">

<aside class="sidebar">

    <div class="side-title">MENU</div>

    <nav>
        <button class="nav-item active" data-page="home">🏠 ホーム</button>
        <button class="nav-item" data-page="words">📚 単語学習</button>
        <button class="nav-item" data-page="sentences">💬 会話・文章</button>
        <button class="nav-item" data-page="quiz">🎯 韓国語クイズ</button>
        <button class="nav-item" data-page="progress">🏆 学習記録</button>
    </nav>

    <div class="progress-card">
        <p style="font-size:12px;color:#888">学習進捗</p>
        <div class="progress-number" id="sidePercent">0%</div>
        <div class="progress-track">
            <div class="progress-fill" id="sideProgress"></div>
        </div>
        <p style="font-size:10px;color:#aaa;margin-top:8px" id="sideCount">
            0 / 0 単語
        </p>
    </div>

</aside>

<main>

<!-- HOME -->

<section class="page active" id="home">

    <div class="hero">
        <div class="hero-label">WELCOME TO KOREAN CLASS</div>
        <h1>韓国語を楽しく学ぼう！ 🇰🇷</h1>
        <p>
            初心者から上級者まで、<br>
            韓国語の単語・発音・会話を楽しく勉強しましょう。
        </p>
        <button onclick="goPage('words')">学習を始める →</button>
    </div>

    <div class="stats">
        <div class="stat">
            <div class="stat-icon">📖</div>
            <h2 id="totalWords">0</h2>
            <p>登録単語数</p>
        </div>

        <div class="stat">
            <div class="stat-icon">✅</div>
            <h2 id="learnedWords">0</h2>
            <p>覚えた単語</p>
        </div>

        <div class="stat">
            <div class="stat-icon">🎯</div>
            <h2 id="quizScore">0</h2>
            <p>クイズ正解数</p>
        </div>
    </div>

    <h2 class="section-title">📂 カテゴリーから学ぶ</h2>

    <div class="category-grid">

        <button class="category" onclick="openCategory('인사')">
            <div class="emoji">👋</div>
            <h3>挨拶</h3>
            <p>基本的な挨拶を覚えよう</p>
        </button>

        <button class="category" onclick="openCategory('일상')">
            <div class="emoji">🏠</div>
            <h3>日常生活</h3>
            <p>毎日使う韓国語</p>
        </button>

        <button class="category" onclick="openCategory('감정')">
            <div class="emoji">❤️</div>
            <h3>感情</h3>
            <p>気持ちを表現しよう</p>
        </button>

        <button class="category" onclick="openCategory('여행')">
            <div class="emoji">✈️</div>
            <h3>旅行</h3>
            <p>旅行で役立つ韓国語</p>
        </button>

        <button class="category" onclick="openCategory('음식')">
            <div class="emoji">🍜</div>
            <h3>食べ物</h3>
            <p>食事に関する単語</p>
        </button>

        <button class="category" onclick="openCategory('게임')">
            <div class="emoji">🎮</div>
            <h3>ゲーム</h3>
            <p>ゲームで使う韓国語</p>
        </button>

    </div>

    <h2 class="section-title">⭐ 今日の韓国語</h2>
    <div class="word-card">
        <div class="word-korean">괜찮아요</div>
        <div class="word-pronunciation">クェンチャナヨ</div>
        <div class="word-meaning">大丈夫です</div>
        <br>
        <button class="small-btn" onclick="speak('괜찮아요')">
            🔊 発音を聞く
        </button>
    </div>

</section>

<!-- WORDS -->

<section class="page" id="words">

    <div class="page-heading">
        <h1>📚 単語学習</h1>
        <p>韓国語・発音・日本語の意味を覚えましょう。</p>
    </div>

    <input class="search" id="searchInput"
        placeholder="🔍 単語や意味を検索...">

    <div class="filters" id="categoryFilters">
        <button class="filter active" data-category="all">すべて</button>
        <button class="filter" data-category="인사">挨拶</button>
        <button class="filter" data-category="일상">日常</button>
        <button class="filter" data-category="감정">感情</button>
        <button class="filter" data-category="여행">旅行</button>
        <button class="filter" data-category="음식">食べ物</button>
        <button class="filter" data-category="게임">ゲーム</button>
    </div>

    <div class="filters" id="levelFilters">
        <button class="filter active" data-level="all">すべてのレベル</button>
        <button class="filter" data-level="초급">初級</button>
        <button class="filter" data-level="중급">中級</button>
        <button class="filter" data-level="고급">上級</button>
    </div>

    <div class="word-grid" id="wordGrid"></div>

</section>

<!-- SENTENCES -->

<section class="page" id="sentences">

    <div class="page-heading">
        <h1>💬 会話・文章学習</h1>
        <p>韓国人が日常生活でよく使う表現です。</p>
    </div>

    <div id="sentenceList"></div>

</section>

<!-- QUIZ -->

<section class="page" id="quiz">

    <div class="page-heading">
        <h1>🎯 韓国語クイズ</h1>
        <p>日本語の意味を見て、正しい韓国語を選びましょう。</p>
    </div>

    <div class="quiz-container">

        <div class="quiz-count" id="quizCount">QUESTION 1</div>

        <div class="quiz-question" id="quizQuestion">
            準備中...
        </div>

        <p class="quiz-description">
            正しい韓国語を選択してください。
        </p>

        <div class="quiz-options" id="quizOptions"></div>

        <div class="quiz-result" id="quizResult"></div>

        <button class="primary-btn" id="nextQuiz">
            次の問題 →
        </button>

        <p style="margin-top:20px;color:#999;font-size:12px"
            id="quizTotal">正解数：0</p>

    </div>

</section>

<!-- PROGRESS -->

<section class="page" id="progress">

    <div class="page-heading">
        <h1>🏆 学習記録</h1>
        <p>今までの学習状況を確認できます。</p>
    </div>

    <div class="stats">
        <div class="stat">
            <div class="stat-icon">📚</div>
            <h2 id="progressLearned">0</h2>
            <p>習得した単語</p>
        </div>

        <div class="stat">
            <div class="stat-icon">📊</div>
            <h2 id="progressPercent">0%</h2>
            <p>全体の進捗</p>
        </div>

        <div class="stat">
            <div class="stat-icon">🎯</div>
            <h2 id="progressQuiz">0</h2>
            <p>クイズ正解数</p>
        </div>
    </div>

    <div class="word-card">
        <h3>学習の進捗</h3>
        <div class="progress-track" style="margin-top:20px;height:12px">
            <div class="progress-fill" id="mainProgress"></div>
        </div>
        <p id="progressText" style="margin-top:12px;color:#888;font-size:13px">
            0% 完了
        </p>
    </div>

    <div class="word-card" style="margin-top:15px">
        <h3>学習データ</h3>
        <p style="font-size:13px;color:#888;margin-top:10px">
            学習データはこのブラウザに保存されます。
        </p>
        <button class="small-btn" style="margin-top:15px"
            onclick="resetProgress()">
            学習記録をリセット
        </button>
    </div>

</section>

</main>
</div>

<footer>
    KOREAN CLASS © 2026 | 韓国語学習サイト
</footer>

<script>

/* ==================================
   1. 학습 데이터
================================== */

const words = [

{ko:"안녕하세요",pron:"アンニョンハセヨ",jp:"こんにちは",cat:"인사",level:"초급"},
{ko:"안녕",pron:"アンニョン",jp:"やあ・バイバイ",cat:"인사",level:"초급"},
{ko:"감사합니다",pron:"カムサハムニダ",jp:"ありがとうございます",cat:"인사",level:"초급"},
{ko:"고마워요",pron:"コマウォヨ",jp:"ありがとう",cat:"인사",level:"초급"},
{ko:"죄송합니다",pron:"チェソンハムニダ",jp:"申し訳ありません",cat:"인사",level:"초급"},
{ko:"미안해요",pron:"ミアネヨ",jp:"ごめんなさい",cat:"인사",level:"초급"},
{ko:"잘 지내요?",pron:"チャル チネヨ？",jp:"元気ですか？",cat:"인사",level:"초급"},
{ko:"만나서 반가워요",pron:"マンナソ パンガウォヨ",jp:"お会いできて嬉しいです",cat:"인사",level:"중급"},
{ko:"안녕히 가세요",pron:"アンニョンヒ カセヨ",jp:"さようなら（見送るとき）",cat:"인사",level:"초급"},
{ko:"안녕히 계세요",pron:"アンニョンヒ ケセヨ",jp:"さようなら（去るとき）",cat:"인사",level:"중급"},

{ko:"오늘",pron:"オヌル",jp:"今日",cat:"일상",level:"초급"},
{ko:"내일",pron:"ネイル",jp:"明日",cat:"일상",level:"초급"},
{ko:"어제",pron:"オジェ",jp:"昨日",cat:"일상",level:"초급"},
{ko:"지금",pron:"チグム",jp:"今",cat:"일상",level:"초급"},
{ko:"친구",pron:"チング",jp:"友達",cat:"일상",level:"초급"},
{ko:"학교",pron:"ハッキョ",jp:"学校",cat:"일상",level:"초급"},
{ko:"집",pron:"チプ",jp:"家",cat:"일상",level:"초급"},
{ko:"공부",pron:"コンブ",jp:"勉強",cat:"일상",level:"초급"},
{ko:"시간",pron:"シガン",jp:"時間",cat:"일상",level:"초급"},
{ko:"약속",pron:"ヤクソク",jp:"約束",cat:"일상",level:"중급"},

{ko:"사랑",pron:"サラン",jp:"愛",cat:"감정",level:"초급"},
{ko:"행복",pron:"ヘンボク",jp:"幸せ",cat:"감정",level:"초급"},
{ko:"슬퍼요",pron:"スルポヨ",jp:"悲しいです",cat:"감정",level:"초급"},
{ko:"기뻐요",pron:"キッポヨ",jp:"嬉しいです",cat:"감정",level:"초급"},
{ko:"보고 싶어요",pron:"ポゴ シポヨ",jp:"会いたいです",cat:"감정",level:"중급"},
{ko:"좋아해요",pron:"チョアヘヨ",jp:"好きです",cat:"감정",level:"초급"},
{ko:"걱정하지 마세요",pron:"コクチョンハジ マセヨ",jp:"心配しないでください",cat:"감정",level:"중급"},

{ko:"어디예요?",pron:"オディエヨ？",jp:"どこですか？",cat:"여행",level:"초급"},
{ko:"얼마예요?",pron:"オルマエヨ？",jp:"いくらですか？",cat:"여행",level:"초급"},
{ko:"화장실",pron:"ファジャンシル",jp:"トイレ",cat:"여행",level:"초급"},
{ko:"왼쪽",pron:"ウェンッチョク",jp:"左",cat:"여행",level:"초급"},
{ko:"오른쪽",pron:"オルンッチョク",jp:"右",cat:"여행",level:"초급"},
{ko:"도와주세요",pron:"トワジュセヨ",jp:"助けてください",cat:"여행",level:"초급"},
{ko:"천천히 말해주세요",pron:"チョンチョニ マレジュセヨ",jp:"ゆっくり話してください",cat:"여행",level:"중급"},

{ko:"밥",pron:"パプ",jp:"ご飯",cat:"음식",level:"초급"},
{ko:"물",pron:"ムル",jp:"水",cat:"음식",level:"초급"},
{ko:"김치",pron:"キムチ",jp:"キムチ",cat:"음식",level:"초급"},
{ko:"맛있어요",pron:"マシッソヨ",jp:"おいしいです",cat:"음식",level:"초급"},
{ko:"배고파요",pron:"ペゴパヨ",jp:"お腹がすきました",cat:"음식",level:"초급"},
{ko:"매워요",pron:"メウォヨ",jp:"辛いです",cat:"음식",level:"초급"},
{ko:"계산해주세요",pron:"ケサネジュセヨ",jp:"お会計お願いします",cat:"음식",level:"중급"},

{ko:"게임",pron:"ゲイム",jp:"ゲーム",cat:"게임",level:"초급"},
{ko:"시작",pron:"シジャク",jp:"開始",cat:"게임",level:"초급"},
{ko:"승리",pron:"スンニ",jp:"勝利",cat:"게임",level:"중급"},
{ko:"패배",pron:"ペベ",jp:"敗北",cat:"게임",level:"중급"},
{ko:"같이 하자",pron:"カチ ハジャ",jp:"一緒にやろう",cat:"게임",level:"초급"},
{ko:"잘한다",pron:"チャランダ",jp:"上手だね",cat:"게임",level:"초급"},
{ko:"대박",pron:"テバク",jp:"すごい！",cat:"게임",level:"중급"},
{ko:"잠깐만",pron:"チャムッカンマン",jp:"ちょっと待って",cat:"게임",level:"초급"},
{ko:"나이스",pron:"ナイス",jp:"ナイス！",cat:"게임",level:"초급"}

];


/* ==================================
   2. 문장 데이터
================================== */

const sentences = [

{ko:"뭐 해요?",pron:"ムォ ヘヨ？",jp:"何をしていますか？"},
{ko:"어디 가요?",pron:"オディ カヨ？",jp:"どこへ行きますか？"},
{ko:"밥 먹었어요?",pron:"パプ モゴッソヨ？",jp:"ご飯を食べましたか？"},
{ko:"잘 자요",pron:"チャル ジャヨ",jp:"おやすみなさい"},
{ko:"좋은 아침이에요",pron:"チョウン アチミエヨ",jp:"おはようございます"},
{ko:"이거 뭐예요?",pron:"イゴ ムォエヨ？",jp:"これは何ですか？"},
{ko:"한국어를 공부하고 있어요",pron:"ハングゴルル コンブハゴ イッソヨ",jp:"韓国語を勉強しています"},
{ko:"저는 일본 사람이에요",pron:"チョヌン イルボン サラミエヨ",jp:"私は日本人です"},
{ko:"한국어를 잘하고 싶어요",pron:"ハングゴルル チャラゴ シポヨ",jp:"韓国語が上手になりたいです"},
{ko:"다시 말해주세요",pron:"タシ マレジュセヨ",jp:"もう一度言ってください"},
{ko:"정말 재미있어요",pron:"チョンマル チェミイッソヨ",jp:"本当に面白いです"},
{ko:"오늘 뭐 해요?",pron:"オヌル ムォ ヘヨ？",jp:"今日は何をしますか？"},
{ko:"같이 게임할래요?",pron:"カチ ゲイムハルレヨ？",jp:"一緒にゲームしませんか？"},
{ko:"괜찮아요",pron:"クェンチャナヨ",jp:"大丈夫です"},
{ko:"조금 어려워요",pron:"チョグム オリョウォヨ",jp:"少し難しいです"}

];


/* ==================================
   3. 저장 데이터
================================== */

function loadData(key, fallback) {
    try {
        const value = localStorage.getItem(key);
        return value === null ? fallback : JSON.parse(value);
    } catch {
        return fallback;
    }
}

let learned = loadData("kc_learned", []);
let correctAnswers = Number(localStorage.getItem("kc_score")) || 0;

let currentCategory = "all";
let currentLevel = "all";
let quizAnswered = false;
let quizQuestion = null;
let quizNumber = 1;


/* ==================================
   4. 페이지 이동
================================== */

function goPage(id) {

    document.querySelectorAll(".page").forEach(page => {
        page.classList.remove("active");
    });

    document.getElementById(id).classList.add("active");

    document.querySelectorAll(".nav-item").forEach(button => {
        button.classList.toggle(
            "active",
            button.dataset.page === id
        );
    });

    if (id === "progress") updateProgress();
    if (id === "words") renderWords();
}

document.querySelectorAll(".nav-item").forEach(button => {
    button.addEventListener("click", () => {
        goPage(button.dataset.page);
    });
});


/* ==================================
   5. 음성 재생
================================== */

function speak(text) {

    if (!("speechSynthesis" in window)) {
        alert("このブラウザは音声再生に対応していません。");
        return;
    }

    speechSynthesis.cancel();

    const utterance = new SpeechSynthesisUtterance(text);

    utterance.lang = "ko-KR";
    utterance.rate = 0.82;
    utterance.pitch = 1;

    const voices = speechSynthesis.getVoices();

    const koreanVoice = voices.find(v =>
        v.lang.toLowerCase().startsWith("ko")
    );

    if (koreanVoice) {
        utterance.voice = koreanVoice;
    }

    speechSynthesis.speak(utterance);
}


/* ==================================
   6. 단어 카드
================================== */

function renderWords() {

    const search = document
        .getElementById("searchInput")
        .value.toLowerCase();

    const filtered = words.filter(word => {

        const categoryMatch =
            currentCategory === "all" ||
            word.cat === currentCategory;

        const levelMatch =
            currentLevel === "all" ||
            word.level === currentLevel;

        const searchMatch =
            word.ko.toLowerCase().includes(search) ||
            word.jp.toLowerCase().includes(search) ||
            word.pron.toLowerCase().includes(search);

        return categoryMatch && levelMatch && searchMatch;
    });

    const grid = document.getElementById("wordGrid");

    if (filtered.length === 0) {
        grid.innerHTML =
            '<p style="color:#999;grid-column:1/-1">該当する単語がありません。</p>';
        return;
    }

    grid.innerHTML = filtered.map(word => {

        const index = words.indexOf(word);
        const isLearned = learned.includes(index);

        const levelName = {
            "초급":"初級",
            "중급":"中級",
            "고급":"上級"
        }[word.level];

        return `
        <article class="word-card">

            <div class="word-top">
                <span class="level">${levelName}</span>
                <span style="font-size:11px;color:#aaa">
                    ${word.cat}
                </span>
            </div>

            <div class="word-korean">${word.ko}</div>

            <div class="word-pronunciation">
                🔊 ${word.pron}
            </div>

            <div class="word-meaning">${word.jp}</div>

            <div class="word-bottom">

                <button class="small-btn"
                    onclick="speak(words[${index}].ko)">
                    🔊 発音
                </button>

                <button class="small-btn ${isLearned ? 'learned' : ''}"
                    onclick="toggleLearned(${index})">
                    ${isLearned ? '✓ 習得済み' : '＋ 覚えた！'}
                </button>

            </div>

        </article>`;
    }).join("");
}


/* ==================================
   7. 카테고리와 난이도
================================== */

document.querySelectorAll("#categoryFilters .filter")
.forEach(button => {

    button.addEventListener("click", () => {

        document.querySelectorAll("#categoryFilters .filter")
            .forEach(b => b.classList.remove("active"));

        button.classList.add("active");

        currentCategory = button.dataset.category;

        renderWords();
    });
});

document.querySelectorAll("#levelFilters .filter")
.forEach(button => {

    button.addEventListener("click", () => {

        document.querySelectorAll("#levelFilters .filter")
            .forEach(b => b.classList.remove("active"));

        button.classList.add("active");

        currentLevel = button.dataset.level;

        renderWords();
    });
});

document.getElementById("searchInput")
.addEventListener("input", renderWords);


/* ==================================
   8. 학습 완료
================================== */

function toggleLearned(index) {

    if (learned.includes(index)) {
        learned = learned.filter(item => item !== index);
    } else {
        learned.push(index);
    }

    localStorage.setItem(
        "kc_learned",
        JSON.stringify(learned)
    );

    renderWords();
    updateProgress();
}


/* ==================================
   9. 문장 출력
================================== */

function renderSentences() {

    const container = document.getElementById("sentenceList");

    container.innerHTML = sentences.map((sentence, index) => `
        <article class="sentence-card">

            <div style="font-size:11px;color:#aaa">
                EXPRESSION ${String(index + 1).padStart(2, "0")}
            </div>

            <div class="sentence-korean">
                ${sentence.ko}
            </div>

            <div class="sentence-pronunciation">
                🔊 ${sentence.pron}
            </div>

            <div class="sentence-meaning">
                ${sentence.jp}
            </div>

            <button class="small-btn"
                style="margin-top:17px"
                onclick="speak(sentences[${index}].ko)">
                🔊 発音を聞く
            </button>

        </article>
    `).join("");
}


/* ==================================
   10. 퀴즈
================================== */

function newQuiz() {

    quizAnswered = false;

    document.getElementById("quizResult").textContent = "";

    quizQuestion = words[
        Math.floor(Math.random() * words.length)
    ];

    document.getElementById("quizQuestion").textContent =
        quizQuestion.jp;

    document.getElementById("quizCount").textContent =
        "QUESTION " + quizNumber;

    let options = [quizQuestion];

    while (options.length < 4) {

        const random = words[
            Math.floor(Math.random() * words.length)
        ];

        if (!options.includes(random)) {
            options.push(random);
        }
    }

    options.sort(() => Math.random() - 0.5);

    const container = document.getElementById("quizOptions");

    container.innerHTML = "";

    options.forEach(option => {

        const button = document.createElement("button");

        button.className = "quiz-option";
        button.textContent = option.ko;

        button.addEventListener("click", () => {
            checkAnswer(option, button);
        });

        container.appendChild(button);
    });

    document.getElementById("nextQuiz").textContent =
        "次の問題 →";
}

function checkAnswer(option, selectedButton) {

    if (quizAnswered) return;

    quizAnswered = true;

    const buttons = document.querySelectorAll(".quiz-option");

    buttons.forEach(button => {
        button.disabled = true;

        if (button.textContent === quizQuestion.ko) {
            button.classList.add("correct");
        }
    });

    const result = document.getElementById("quizResult");

    if (option === quizQuestion) {

        correctAnswers++;

        localStorage.setItem("kc_score", correctAnswers);

        result.textContent = "⭕ 正解！すばらしい！";
        result.style.color = "#36b98b";

    } else {

        selectedButton.classList.add("wrong");

        result.textContent =
            "❌ 不正解！正解は「" + quizQuestion.ko + "」です。";

        result.style.color = "#df6565";
    }

    document.getElementById("quizTotal").textContent =
        "正解数：" + correctAnswers;

    updateProgress();

    quizNumber++;
}

document.getElementById("nextQuiz")
.addEventListener("click", newQuiz);


/* ==================================
   11. 학습 기록
================================== */

function updateProgress() {

    const total = words.length;
    const count = learned.length;
    const percent = Math.round(count / total * 100);

    document.getElementById("totalWords").textContent = total;
    document.getElementById("learnedWords").textContent = count;
    document.getElementById("quizScore").textContent = correctAnswers;

    document.getElementById("sidePercent").textContent =
        percent + "%";

    document.getElementById("sideProgress").style.width =
        percent + "%";

    document.getElementById("sideCount").textContent =
        count + " / " + total + " 単語";

    document.getElementById("progressLearned").textContent = count;
    document.getElementById("progressPercent").textContent =
        percent + "%";

    document.getElementById("progressQuiz").textContent =
        correctAnswers;

    document.getElementById("mainProgress").style.width =
        percent + "%";

    document.getElementById("progressText").textContent =
        percent + "% 完了";

    document.getElementById("quizTotal").textContent =
        "正解数：" + correctAnswers;
}


/* ==================================
   12. 카테고리 바로가기
================================== */

function openCategory(category) {

    currentCategory = category;
    currentLevel = "all";

    document.querySelectorAll("#categoryFilters .filter")
        .forEach(button => {
            button.classList.toggle(
                "active",
                button.dataset.category === category
            );
        });

    document.querySelectorAll("#levelFilters .filter")
        .forEach(button => {
            button.classList.toggle(
                "active",
                button.dataset.level === "all"
            );
        });

    document.getElementById("searchInput").value = "";

    goPage("words");
    renderWords();
}


/* ==================================
   13. 기록 초기화
================================== */

function resetProgress() {

    const confirmReset = confirm(
        "本当に学習記録をリセットしますか？"
    );

    if (!confirmReset) return;

    learned = [];
    correctAnswers = 0;

    localStorage.removeItem("kc_learned");
    localStorage.removeItem("kc_score");

    updateProgress();
    renderWords();

    alert("学習記録をリセットしました！");
}


/* ==================================
   14. 초기화
================================== */

function initialize() {

    renderWords();
    renderSentences();
    newQuiz();
    updateProgress();

}

initialize();

</script>

</body>
</html>

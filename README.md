
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#7167ef">
<title>KOREAN STUDIO | 韓国語学習</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;600;700;800&family=Noto+Sans+KR:wght@400;500;600;700;800&display=swap');

:root {
    --primary:#7167ef;
    --primary-dark:#574bd2;
    --light:#f0efff;
    --bg:#f7f8fc;
    --white:#fff;
    --text:#25263b;
    --muted:#9293a8;
    --border:#ececf3;
    --green:#27b68a;
    --red:#e36b76;
    --shadow:0 5px 24px rgba(39,36,91,.045);
}

*{box-sizing:border-box;margin:0;padding:0}

body{
    font-family:'Noto Sans JP',sans-serif;
    background:var(--bg);
    color:var(--text);
}

button,input{font:inherit}
button{cursor:pointer}

.app-header{
    height:70px;
    position:sticky;
    top:0;
    z-index:20;
    background:#fff;
    border-bottom:1px solid var(--border);
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:0 5%;
}

.brand{
    font-size:21px;
    font-weight:800;
    letter-spacing:-1px;
}
.brand span{color:var(--primary)}
.header-right{
    font-size:12px;
    color:var(--muted);
}

.layout{
    max-width:1450px;
    margin:auto;
    padding:28px 25px;
    display:grid;
    grid-template-columns:235px minmax(0,1fr);
    gap:26px;
}

.sidebar{
    position:sticky;
    top:95px;
    align-self:start;
    background:white;
    border:1px solid var(--border);
    border-radius:17px;
    padding:17px 12px;
    box-shadow:var(--shadow);
}

.nav-label{
    color:#aaaabd;
    font-size:10px;
    font-weight:800;
    letter-spacing:1.5px;
    padding:13px 12px 9px;
}

.nav-btn{
    width:100%;
    display:flex;
    align-items:center;
    gap:12px;
    padding:12px;
    border:0;
    background:transparent;
    border-radius:10px;
    color:#77788d;
    text-align:left;
    font-size:13px;
    margin-bottom:3px;
    transition:.2s;
}

.nav-btn:hover{
    background:#f7f6ff;
    color:var(--primary);
}

.nav-btn.active{
    color:var(--primary);
    background:var(--light);
    font-weight:700;
}

.sidebar-progress{
    background:#f8f7ff;
    border-radius:12px;
    padding:15px;
    margin-top:20px;
}

.sidebar-progress strong{
    display:block;
    color:var(--primary);
    font-size:25px;
    margin:5px 0;
}

.progress-track{
    height:7px;
    background:#e8e6fa;
    border-radius:20px;
    overflow:hidden;
}

.progress-fill{
    height:100%;
    width:0%;
    background:var(--primary);
    border-radius:20px;
    transition:.3s;
}

main{min-width:0}
.page{display:none}
.page.active{display:block}

.page-heading{margin-bottom:24px}
.page-heading h1{
    font-size:25px;
    margin-bottom:7px;
}
.page-heading p{
    color:var(--muted);
    font-size:13px;
}

.hero{
    background:linear-gradient(115deg,#6961e9,#9381f5);
    border-radius:20px;
    padding:37px;
    color:white;
    position:relative;
    overflow:hidden;
    min-height:230px;
}

.hero:after{
    content:"한국어";
    position:absolute;
    right:20px;
    bottom:-23px;
    font-family:'Noto Sans KR';
    font-size:100px;
    font-weight:800;
    opacity:.12;
    pointer-events:none;
}

.hero small{
    letter-spacing:2px;
    font-size:11px;
    opacity:.8;
}

.hero h1{
    font-size:30px;
    margin:16px 0 10px;
}

.hero p{
    font-size:13px;
    line-height:1.9;
    opacity:.9;
}

.primary-btn{
    background:var(--primary);
    color:white;
    border:0;
    padding:12px 20px;
    border-radius:9px;
    font-weight:700;
    font-size:13px;
    transition:.2s;
}

.primary-btn:hover{background:var(--primary-dark)}

.hero .primary-btn{
    background:white;
    color:var(--primary);
    margin-top:21px;
}

.stats{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:13px;
    margin:20px 0 27px;
}

.stat-card{
    background:white;
    border:1px solid var(--border);
    padding:19px;
    border-radius:14px;
    box-shadow:var(--shadow);
}

.stat-icon{font-size:22px}
.stat-card strong{
    display:block;
    font-size:25px;
    margin:8px 0 3px;
}
.stat-card p{
    color:var(--muted);
    font-size:11px;
}

.section-title{
    font-size:17px;
    margin:25px 0 14px;
}

.grid-3{
    display:grid;
    grid-template-columns:repeat(3,minmax(0,1fr));
    gap:13px;
}

.grid-2{
    display:grid;
    grid-template-columns:repeat(2,minmax(0,1fr));
    gap:13px;
}

.card{
    background:white;
    border:1px solid var(--border);
    border-radius:14px;
    padding:19px;
    box-shadow:var(--shadow);
}

.category-card{
    text-align:left;
    cursor:pointer;
    transition:.2s;
}
.category-card:hover{
    border-color:#c5c0ff;
    transform:translateY(-3px);
}

.category-icon{font-size:27px}
.category-card h3{font-size:14px;margin:11px 0 5px}
.category-card p{font-size:11px;color:var(--muted)}

.toolbar{
    display:flex;
    gap:10px;
    flex-wrap:wrap;
    margin:18px 0;
}

.search{
    width:100%;
    border:1px solid var(--border);
    background:white;
    border-radius:10px;
    padding:13px 15px;
    outline:none;
    font-size:13px;
}
.search:focus{border-color:var(--primary)}

.chip{
    padding:9px 15px;
    border-radius:20px;
    border:1px solid var(--border);
    background:white;
    color:#77788d;
    font-size:11px;
}
.chip.active{
    background:var(--primary);
    border-color:var(--primary);
    color:white;
}

.word-grid{
    display:grid;
    grid-template-columns:repeat(2,minmax(0,1fr));
    gap:14px;
}

.word-card{
    background:white;
    border:1px solid var(--border);
    border-radius:14px;
    padding:20px;
    transition:.2s;
}
.word-card:hover{border-color:#c8c3ff}

.word-meta{
    display:flex;
    justify-content:space-between;
    align-items:center;
}

.level{
    background:#f0efff;
    color:var(--primary);
    border-radius:20px;
    padding:5px 9px;
    font-size:10px;
}

.word-korean{
    font-family:'Noto Sans KR';
    color:var(--primary);
    font-weight:800;
    font-size:27px;
    margin:18px 0 5px;
}

.word-pron{
    color:var(--muted);
    font-size:12px;
}

.word-meaning{
    font-weight:700;
    font-size:14px;
    margin-top:13px;
}

.word-example{
    background:#f8f7ff;
    padding:11px;
    border-radius:9px;
    margin-top:14px;
    font-size:11px;
    line-height:1.8;
    color:#66657c;
}

.card-actions{
    display:flex;
    gap:8px;
    margin-top:15px;
}

.secondary-btn{
    background:white;
    border:1px solid var(--border);
    border-radius:8px;
    padding:9px 12px;
    font-size:11px;
    color:#66677c;
}
.secondary-btn:hover{background:var(--light);color:var(--primary)}
.secondary-btn.done{background:#e8faf3;color:#219d76}

.lesson-card{
    background:white;
    border:1px solid var(--border);
    border-radius:14px;
    padding:20px;
    text-align:center;
}

.lesson-card strong{
    font-family:'Noto Sans KR';
    font-size:29px;
    color:var(--primary);
}

.lesson-card p{
    color:var(--muted);
    font-size:12px;
    margin:8px 0;
}

.hangul-grid{
    display:grid;
    grid-template-columns:repeat(5,minmax(0,1fr));
    gap:9px;
    margin:15px 0 24px;
}

.hangul-btn{
    background:white;
    border:1px solid var(--border);
    border-radius:10px;
    padding:13px 5px;
    text-align:center;
}
.hangul-btn:hover{border-color:var(--primary);background:var(--light)}
.hangul-btn strong{
    display:block;
    font-family:'Noto Sans KR';
    font-size:24px;
    color:var(--primary);
}
.hangul-btn small{
    color:var(--muted);
    font-size:10px;
}

.info-box{
    background:#f0efff;
    border-radius:12px;
    padding:16px;
    font-size:12px;
    line-height:2;
    color:#625c9e;
    margin:15px 0;
}

.grammar-card{
    background:white;
    border:1px solid var(--border);
    border-radius:14px;
    padding:20px;
    margin-bottom:13px;
}
.grammar-card h3{font-size:15px;margin-bottom:10px}
.grammar-card .formula{
    font-family:'Noto Sans KR';
    font-size:19px;
    font-weight:800;
    color:var(--primary);
    margin:12px 0;
}
.grammar-card p{
    color:#74758a;
    font-size:12px;
    line-height:1.9;
}

.conversation-card{
    background:white;
    border:1px solid var(--border);
    border-radius:14px;
    padding:20px;
    margin-bottom:13px;
}
.conversation-card h3{font-size:14px;margin-bottom:15px}
.dialogue{
    padding:12px;
    border-radius:10px;
    background:#f7f6ff;
    margin:8px 0;
}
.dialogue .speaker{
    color:var(--primary);
    font-size:10px;
    font-weight:700;
}
.dialogue strong{
    display:block;
    font-family:'Noto Sans KR';
    font-size:16px;
    margin:5px 0;
}
.dialogue p{font-size:11px;color:#77788d}

.quiz-box{
    background:white;
    border:1px solid var(--border);
    border-radius:17px;
    padding:30px 20px;
    text-align:center;
}

.quiz-label{
    color:var(--muted);
    font-size:11px;
    letter-spacing:1px;
}
.quiz-question{
    font-size:26px;
    font-weight:800;
    margin:25px 0 10px;
}
.quiz-subtitle{font-size:12px;color:var(--muted)}

.quiz-options{
    display:grid;
    grid-template-columns:repeat(2,minmax(0,1fr));
    gap:11px;
    max-width:600px;
    margin:25px auto;
}

.quiz-option{
    padding:17px 10px;
    border:1px solid var(--border);
    border-radius:11px;
    background:white;
    font-family:'Noto Sans KR';
    font-size:17px;
    font-weight:700;
}
.quiz-option:hover:not(:disabled){
    background:#f5f4ff;
    border-color:var(--primary);
}
.quiz-option.correct{
    background:#e8faf3;
    border-color:var(--green);
    color:#219d76;
}
.quiz-option.wrong{
    background:#fff0f0;
    border-color:var(--red);
    color:var(--red);
}
.quiz-option:disabled{cursor:default}

.quiz-feedback{
    min-height:35px;
    font-size:13px;
    font-weight:700;
    margin:15px;
}

.sentence{
    background:white;
    border:1px solid var(--border);
    padding:19px;
    border-radius:13px;
    margin-bottom:12px;
}
.sentence strong{
    display:block;
    font-family:'Noto Sans KR';
    color:var(--primary);
    font-size:21px;
    margin:8px 0;
}
.sentence p{font-size:12px;color:var(--muted)}
.sentence .translation{color:var(--text);font-weight:700;margin:8px 0}

.empty{
    grid-column:1/-1;
    text-align:center;
    padding:35px;
    color:var(--muted);
    background:white;
    border-radius:12px;
}

.record-item{
    display:flex;
    justify-content:space-between;
    padding:14px 0;
    border-bottom:1px solid var(--border);
    font-size:13px;
}

footer{
    text-align:center;
    color:#a4a5b6;
    padding:30px;
    font-size:11px;
}

.toast{
    position:fixed;
    bottom:25px;
    left:50%;
    transform:translate(-50%,20px);
    background:#292941;
    color:white;
    padding:12px 20px;
    border-radius:10px;
    font-size:12px;
    opacity:0;
    pointer-events:none;
    transition:.25s;
    z-index:100;
}
.toast.show{
    opacity:1;
    transform:translate(-50%,0);
}

@media(max-width:850px){
    .layout{grid-template-columns:1fr}
    .sidebar{position:static}
    .sidebar nav{
        display:grid;
        grid-template-columns:repeat(2,1fr);
    }
    .sidebar-progress{display:none}
}

@media(max-width:550px){
    .layout{padding:15px}
    .hero{padding:25px}
    .hero h1{font-size:23px}
    .grid-3,.grid-2,.stats,.word-grid{grid-template-columns:1fr}
    .hangul-grid{grid-template-columns:repeat(4,1fr)}
    .quiz-options{grid-template-columns:1fr}
    .app-header{padding:0 17px}
    .header-right{font-size:10px}
}
</style>
</head>

<body>

<header class="app-header">
    <div class="brand">KOREAN<span> STUDIO.</span></div>
    <div class="header-right">🇯🇵 日本語対応 · 韓国語学習プラットフォーム</div>
</header>

<div class="layout">

<aside class="sidebar">

    <div class="nav-label">MAIN MENU</div>

    <nav>
        <button class="nav-btn active" data-page="home">🏠 ホーム</button>
        <button class="nav-btn" data-page="hangul">🔤 ハングル</button>
        <button class="nav-btn" data-page="words">📚 単語学習</button>
        <button class="nav-btn" data-page="grammar">📝 文法学習</button>
        <button class="nav-btn" data-page="conversation">💬 日常会話</button>
        <button class="nav-btn" data-page="listening">🎧 リスニング</button>
        <button class="nav-btn" data-page="exam">🎯 テスト</button>
        <button class="nav-btn" data-page="progress">🏆 学習記録</button>
    </nav>

    <div class="sidebar-progress">
        <span style="font-size:11px;color:#999">YOUR PROGRESS</span>
        <strong id="sidePercent">0%</strong>
        <div class="progress-track">
            <div class="progress-fill" id="sideFill"></div>
        </div>
        <p id="sideCount" style="font-size:10px;color:#aaa;margin-top:8px">
            0 / 0 単語
        </p>
    </div>

</aside>

<main>

<!-- HOME -->

<section class="page active" id="home">

    <div class="hero">
        <small>WELCOME TO KOREAN STUDIO</small>
        <h1>韓国語を、もっと楽しく。 🇰🇷</h1>
        <p>
            ハングルの基礎から実践的な会話まで。<br>
            自分のペースで韓国語をマスターしましょう。
        </p>
        <button class="primary-btn" onclick="goPage('hangul')">
            学習を始める →
        </button>
    </div>

    <div class="stats">
        <div class="stat-card">
            <div class="stat-icon">📚</div>
            <strong id="statWords">0</strong>
            <p>登録単語数</p>
        </div>
        <div class="stat-card">
            <div class="stat-icon">✅</div>
            <strong id="statLearned">0</strong>
            <p>覚えた単語</p>
        </div>
        <div class="stat-card">
            <div class="stat-icon">🎯</div>
            <strong id="statScore">0</strong>
            <p>クイズ正解数</p>
        </div>
    </div>

    <h2 class="section-title">学習カテゴリー</h2>

    <div class="grid-3">
        <button class="card category-card" onclick="goPage('hangul')">
            <div class="category-icon">🔤</div>
            <h3>ハングル</h3>
            <p>文字・子音・母音を学ぶ</p>
        </button>
        <button class="card category-card" onclick="goPage('words')">
            <div class="category-icon">📚</div>
            <h3>単語</h3>
            <p>日常で使う韓国語を覚える</p>
        </button>
        <button class="card category-card" onclick="goPage('grammar')">
            <div class="category-icon">📝</div>
            <h3>文法</h3>
            <p>韓国語の文章を理解する</p>
        </button>
        <button class="card category-card" onclick="goPage('conversation')">
            <div class="category-icon">💬</div>
            <h3>会話</h3>
            <p>実際の会話表現を練習する</p>
        </button>
        <button class="card category-card" onclick="goPage('listening')">
            <div class="category-icon">🎧</div>
            <h3>リスニング</h3>
            <p>韓国語を聞き取る練習</p>
        </button>
        <button class="card category-card" onclick="goPage('exam')">
            <div class="category-icon">🎯</div>
            <h3>テスト</h3>
            <p>学んだ内容を確認する</p>
        </button>
    </div>

    <h2 class="section-title">今日の韓国語</h2>

    <div class="card">
        <span class="level">TODAY'S WORD</span>
        <div class="word-korean">수고했어요</div>
        <div class="word-pron">スゴヘッソヨ</div>
        <div class="word-meaning">お疲れさまでした</div>
        <button class="secondary-btn" style="margin-top:15px"
            onclick="speak('수고했어요')">🔊 発音を聞く</button>
    </div>

</section>

<!-- HANGUL -->

<section class="page" id="hangul">

    <div class="page-heading">
        <h1>🔤 ハングル学習</h1>
        <p>韓国語の文字の基本を覚えましょう。</p>
    </div>

    <div class="info-box">
        ハングルは子音と母音を組み合わせて作る文字です。
        まずは基本の文字から練習しましょう。
    </div>

    <h2 class="section-title">基本子音 · 자음</h2>
    <div class="hangul-grid" id="consonants"></div>

    <h2 class="section-title">基本母音 · 모음</h2>
    <div class="hangul-grid" id="vowels"></div>

    <h2 class="section-title">文字の組み合わせ</h2>
    <div class="grid-3" id="syllables"></div>

    <h2 class="section-title">文字を組み立てよう</h2>
    <div class="card">
        <p style="font-size:12px;color:#888;margin-bottom:15px">
            子音と母音を選択すると韓国語の文字を作れます。
        </p>
        <div class="grid-2">
            <div>
                <label style="font-size:12px">子音</label>
                <select id="makeConsonant" class="search"></select>
            </div>
            <div>
                <label style="font-size:12px">母音</label>
                <select id="makeVowel" class="search"></select>
            </div>
        </div>
        <div style="text-align:center;margin:25px">
            <div id="madeLetter" style="font-family:'Noto Sans KR';font-size:65px;color:var(--primary);font-weight:800">가</div>
            <p id="madePron" style="font-size:12px;color:#999">カ / ガ</p>
        </div>
        <button class="primary-btn" onclick="speak(document.getElementById('madeLetter').textContent)">
            🔊 発音を聞く
        </button>
    </div>

</section>

<!-- WORDS -->

<section class="page" id="words">

    <div class="page-heading">
        <h1>📚 単語学習</h1>
        <p>初級・中級・上級の韓国語を学びましょう。</p>
    </div>

    <input id="wordSearch" class="search"
        placeholder="🔍 韓国語・日本語・発音で検索...">

    <div class="toolbar" id="categoryFilters">
        <button class="chip active" data-cat="all">すべて</button>
        <button class="chip" data-cat="인사">挨拶</button>
        <button class="chip" data-cat="일상">日常</button>
        <button class="chip" data-cat="감정">感情</button>
        <button class="chip" data-cat="여행">旅行</button>
        <button class="chip" data-cat="음식">食べ物</button>
        <button class="chip" data-cat="게임">ゲーム</button>
    </div>

    <div class="toolbar" id="levelFilters">
        <button class="chip active" data-level="all">全レベル</button>
        <button class="chip" data-level="초급">初級</button>
        <button class="chip" data-level="중급">中級</button>
        <button class="chip" data-level="고급">上級</button>
    </div>

    <div class="word-grid" id="wordGrid"></div>

</section>

<!-- GRAMMAR -->

<section class="page" id="grammar">

    <div class="page-heading">
        <h1>📝 文法学習</h1>
        <p>韓国語の文法と文章の作り方を学びましょう。</p>
    </div>

    <div class="toolbar" id="grammarFilters">
        <button class="chip active" data-glevel="all">すべて</button>
        <button class="chip" data-glevel="초급">初級</button>
        <button class="chip" data-glevel="중급">中級</button>
        <button class="chip" data-glevel="고급">上級</button>
    </div>

    <div id="grammarList"></div>

</section>

<!-- CONVERSATION -->

<section class="page" id="conversation">

    <div class="page-heading">
        <h1>💬 日常会話</h1>
        <p>実際の場面で使える韓国語を学びましょう。</p>
    </div>

    <div id="conversationList"></div>

</section>

<!-- LISTENING -->

<section class="page" id="listening">

    <div class="page-heading">
        <h1>🎧 リスニング</h1>
        <p>韓国語の音声を聞いて、正しい意味を選びましょう。</p>
    </div>

    <div class="quiz-box">
        <div class="quiz-label">LISTENING PRACTICE</div>
        <div class="quiz-question">韓国語を聞いてみよう！</div>
        <p class="quiz-subtitle">音声ボタンを押して問題を聞いてください。</p>

        <button class="primary-btn" style="margin-top:20px"
            id="listenPlay">🔊 音声を再生</button>

        <div class="quiz-options" id="listenOptions"></div>
        <div class="quiz-feedback" id="listenFeedback"></div>
        <button class="primary-btn" id="listenNext">次の問題 →</button>
    </div>

</section>

<!-- EXAM -->

<section class="page" id="exam">

    <div class="page-heading">
        <h1>🎯 韓国語テスト</h1>
        <p>韓国語の実力をチェックしましょう。</p>
    </div>

    <div class="quiz-box">
        <div class="quiz-label">KOREAN LEVEL TEST</div>
        <div class="quiz-question" id="examQuestion">準備中...</div>
        <p class="quiz-subtitle" id="examDescription">
            日本語の意味に合う韓国語を選んでください。
        </p>
        <div class="quiz-options" id="examOptions"></div>
        <div class="quiz-feedback" id="examFeedback"></div>
        <button class="primary-btn" id="examNext">次の問題 →</button>
        <p id="examScore" style="font-size:12px;color:#999;margin-top:20px">
            正解数：0
        </p>
    </div>

</section>

<!-- PROGRESS -->

<section class="page" id="progress">

    <div class="page-heading">
        <h1>🏆 学習記録</h1>
        <p>あなたの学習状況を確認できます。</p>
    </div>

    <div class="stats">
        <div class="stat-card">
            <div class="stat-icon">📚</div>
            <strong id="recordLearned">0</strong>
            <p>習得単語数</p>
        </div>
        <div class="stat-card">
            <div class="stat-icon">📊</div>
            <strong id="recordPercent">0%</strong>
            <p>学習進捗</p>
        </div>
        <div class="stat-card">
            <div class="stat-icon">🎯</div>
            <strong id="recordScore">0</strong>
            <p>正解数</p>
        </div>
    </div>

    <div class="card">
        <h3 style="font-size:15px">全体の学習進捗</h3>
        <div class="progress-track" style="height:12px;margin:20px 0">
            <div class="progress-fill" id="recordFill"></div>
        </div>
        <p id="recordText" style="font-size:12px;color:#888">0% 完了</p>
    </div>

    <h2 class="section-title">学習データ</h2>
    <div class="card">
        <div class="record-item">
            <span>習得した単語</span>
            <strong id="detailLearned">0</strong>
        </div>
        <div class="record-item">
            <span>クイズ正解数</span>
            <strong id="detailScore">0</strong>
        </div>
        <div class="record-item">
            <span>登録されている単語</span>
            <strong id="detailTotal">0</strong>
        </div>
        <button class="secondary-btn" style="margin-top:18px"
            onclick="resetData()">学習データをリセット</button>
    </div>

</section>

</main>
</div>

<footer>
    KOREAN STUDIO · 韓国語学習プラットフォーム © 2026
</footer>

<div class="toast" id="toast"></div>

<script>

/* =====================================
   DATA
===================================== */

const words = [

["안녕하세요","アンニョンハセヨ","こんにちは","인사","초급","안녕하세요! 만나서 반가워요."],
["안녕","アンニョン","やあ・バイバイ","인사","초급","안녕!"],
["감사합니다","カムサハムニダ","ありがとうございます","인사","초급","정말 감사합니다."],
["고마워요","コマウォヨ","ありがとう","인사","초급","도와줘서 고마워요."],
["죄송합니다","チェソンハムニダ","申し訳ありません","인사","초급","늦어서 죄송합니다."],
["미안해요","ミアネヨ","ごめんなさい","인사","초급","정말 미안해요."],
["만나다","マンナダ","会う","인사","중급","친구를 만나요."],
["반갑다","パンガプタ","嬉しい・喜ばしい","인사","중급","만나서 반가워요."],

["오늘","オヌル","今日","일상","초급","오늘은 월요일이에요."],
["내일","ネイル","明日","일상","초급","내일 만나요."],
["어제","オジェ","昨日","일상","초급","어제 공부했어요."],
["지금","チグム","今","일상","초급","지금 뭐 해요?"],
["친구","チング","友達","일상","초급","친구와 놀아요."],
["학교","ハッキョ","学校","일상","초급","학교에 가요."],
["시간","シガン","時間","일상","초급","시간이 있어요?"],
["약속","ヤクソク","約束","일상","중급","오늘 약속이 있어요."],
["준비하다","チュンビハダ","準備する","일상","중급","시험을 준비해요."],
["경험","キョンホム","経験","일상","중급","좋은 경험이었어요."],
["습관","スプクァン","習慣","일상","고급","좋은 습관을 만들어요."],
["목표","モクピョ","目標","일상","고급","목표를 이루고 싶어요."],

["사랑","サラン","愛","감정","초급","사랑해요."],
["행복","ヘンボク","幸せ","감정","초급","행복한 하루예요."],
["슬프다","スルプダ","悲しい","감정","초급","조금 슬퍼요."],
["기쁘다","キップダ","嬉しい","감정","초급","정말 기뻐요."],
["걱정","コクチョン","心配","감정","중급","걱정하지 마세요."],
["그립다","クリプタ","懐かしい・恋しい","감정","중급","가족이 그리워요."],
["설레다","ソルレダ","わくわくする","감정","중급","마음이 설레요."],
["감동","カムドン","感動","감정","고급","정말 감동했어요."],

["여행","ヨヘン","旅行","여행","초급","한국으로 여행 가요."],
["공항","コンハン","空港","여행","초급","공항에 도착했어요."],
["왼쪽","ウェンッチョク","左","여행","초급","왼쪽으로 가세요."],
["오른쪽","オルンッチョク","右","여행","초급","오른쪽에 있어요."],
["길","キル","道","여행","초급","길을 알려주세요."],
["예약","イェヤク","予約","여행","중급","예약했어요."],
["출발","チュルバル","出発","여행","중급","지금 출발해요."],
["도착","トチャク","到着","여행","중급","서울에 도착했어요."],

["밥","パプ","ご飯","음식","초급","밥 먹었어요?"],
["물","ムル","水","음식","초급","물을 주세요."],
["김치","キムチ","キムチ","음식","초급","김치를 좋아해요."],
["맛있다","マシッタ","おいしい","음식","초급","정말 맛있어요."],
["맵다","メプタ","辛い","음식","초급","너무 매워요."],
["배고프다","ペゴプダ","お腹がすく","음식","초급","배고파요."],
["주문하다","チュムンハダ","注文する","음식","중급","음식을 주문해요."],
["계산하다","ケサナダ","会計する","음식","중급","계산해주세요."],

["게임","ゲイム","ゲーム","게임","초급","게임을 해요."],
["승리","スンニ","勝利","게임","중급","우리 팀이 승리했어요."],
["패배","ペベ","敗北","게임","중급","이번에는 패배했어요."],
["시작하다","シジャカダ","始める","게임","초급","게임을 시작해요."],
["공격","コンギョク","攻撃","게임","중급","공격하세요."],
["방어","パンオ","防御","게임","중급","방어해야 해요."],
["실력","シルリョク","実力","게임","고급","실력을 키우고 싶어요."],
["전략","チョルリャク","戦略","게임","고급","새로운 전략을 생각해요."]

];

const consonants = [
["ㄱ","k / g"],["ㄲ","kk"],["ㄴ","n"],["ㄷ","t / d"],
["ㄸ","tt"],["ㄹ","r / l"],["ㅁ","m"],["ㅂ","p / b"],
["ㅃ","pp"],["ㅅ","s"],["ㅆ","ss"],["ㅇ","無音 / ng"],
["ㅈ","ch / j"],["ㅉ","jj"],["ㅊ","ch"],["ㅋ","k"],
["ㅌ","t"],["ㅍ","p"],["ㅎ","h"]
];

const vowels = [
["ㅏ","a"],["ㅑ","ya"],["ㅓ","eo"],["ㅕ","yeo"],
["ㅗ","o"],["ㅛ","yo"],["ㅜ","u"],["ㅠ","yu"],
["ㅡ","eu"],["ㅣ","i"],["ㅐ","ae"],["ㅔ","e"],
["ㅒ","yae"],["ㅖ","ye"],["ㅘ","wa"],["ㅙ","wae"],
["ㅚ","oe"],["ㅝ","wo"],["ㅞ","we"],["ㅟ","wi"],
["ㅢ","ui"]
];

const syllables = [
["가","カ / ガ"],["나","ナ"],["다","タ / ダ"],
["라","ラ"],["마","マ"],["바","パ / バ"],
["사","サ"],["아","ア"],["자","チャ / ジャ"],
["하","ハ"],["고","コ / ゴ"],["구","ク / グ"]
];

const grammar = [
{
level:"초급",title:"은 / 는",
formula:"名詞 + 은 / 는",
jp:"「〜は」を表します。名詞の最後にパッチムがある場合は 은、ない場合は 는 を使います。",
example:"저는 일본 사람이에요.",
translation:"私は日本人です。"
},
{
level:"초급",title:"이 / 가",
formula:"名詞 + 이 / 가",
jp:"主語を表す助詞です。パッチムがある場合は 이、ない場合は 가 を使います。",
example:"친구가 왔어요.",
translation:"友達が来ました。"
},
{
level:"초급",title:"을 / 를",
formula:"名詞 + 을 / 를",
jp:"目的語を表します。パッチムがある場合は 을、ない場合は 를 を使います。",
example:"밥을 먹어요.",
translation:"ご飯を食べます。"
},
{
level:"초급",title:"이에요 / 예요",
formula:"名詞 + 이에요 / 예요",
jp:"「〜です」という丁寧な表現です。パッチムがある場合は 이에요、ない場合は 예요 を使います。",
example:"저는 학생이에요.",
translation:"私は学生です。"
},
{
level:"초급",title:"-아요 / -어요",
formula:"動詞・形容詞 + 아요 / 어요",
jp:"現在の丁寧な表現です。語幹の母音によって形が変わります。",
example:"한국어를 배워요.",
translation:"韓国語を学びます。"
},
{
level:"초급",title:"-고 싶어요",
formula:"動詞語幹 + 고 싶어요",
jp:"「〜したいです」という希望を表します。",
example:"한국에 가고 싶어요.",
translation:"韓国に行きたいです。"
},
{
level:"중급",title:"-았어요 / -었어요",
formula:"動詞・形容詞 + 았어요 / 었어요",
jp:"過去の出来事や状態を表します。",
example:"어제 공부했어요.",
translation:"昨日勉強しました。"
},
{
level:"중급",title:"-(으)ㄹ 거예요",
formula:"動詞語幹 + (으)ㄹ 거예요",
jp:"未来の予定や予想を表します。",
example:"내일 만날 거예요.",
translation:"明日会うつもりです。"
},
{
level:"중급",title:"-아도 / -어도 돼요",
formula:"動詞語幹 + 아도 / 어도 돼요",
jp:"許可を求めたり、許可を与えたりするときに使います。",
example:"여기 앉아도 돼요?",
translation:"ここに座ってもいいですか？"
},
{
level:"중급",title:"-아야 / -어야 해요",
formula:"動詞語幹 + 아야 / 어야 해요",
jp:"「〜しなければなりません」という義務を表します。",
example:"공부해야 해요.",
translation:"勉強しなければなりません。"
},
{
level:"고급",title:"-(으)ㄴ / 는데",
formula:"-(으)ㄴ / 는데",
jp:"背景や状況を説明したり、話の流れをつなげたりするときに使います。",
example:"비가 오는데 우산이 없어요.",
translation:"雨が降っていますが、傘がありません。"
},
{
level:"고급",title:"-더라고요",
formula:"動詞・形容詞 + 더라고요",
jp:"自分が直接経験したことや気づいたことを伝える表現です。",
example:"그 식당 음식이 맛있더라고요.",
translation:"あのレストランの料理はおいしかったんですよ。"
}
];

const conversations = [
{
title:"初対面の挨拶",
lines:[
["A","안녕하세요!","こんにちは！"],
["B","안녕하세요. 처음 뵙겠습니다.","こんにちは。初めまして。"],
["A","만나서 반가워요.","お会いできて嬉しいです。"]
]},
{
title:"友達との会話",
lines:[
["A","오늘 뭐 해요?","今日は何をしますか？"],
["B","친구랑 게임해요.","友達とゲームをします。"],
["A","재미있겠어요!","楽しそうですね！"]
]},
{
title:"カフェでの注文",
lines:[
["A","어서 오세요.","いらっしゃいませ。"],
["B","아이스 아메리카노 주세요.","アイスアメリカーノをください。"],
["A","네, 알겠습니다.","はい、かしこまりました。"]
]},
{
title:"道を尋ねる",
lines:[
["A","죄송하지만 지하철역이 어디예요?","すみません、地下鉄の駅はどこですか？"],
["B","저쪽으로 가세요.","あちらへ行ってください。"],
["A","감사합니다!","ありがとうございます！"]
]},
{
title:"久しぶりの再会",
lines:[
["A","오랜만이에요!","お久しぶりです！"],
["B","정말 오랜만이네요.","本当に久しぶりですね。"],
["A","잘 지냈어요?","元気でしたか？"]
]},
{
title:"ゲームでの会話",
lines:[
["A","같이 게임할래요?","一緒にゲームしませんか？"],
["B","좋아요! 무슨 게임이에요?","いいですね！何のゲームですか？"],
["A","재미있는 게임이에요.","面白いゲームです。"]
]}
];


/* =====================================
   STORAGE
===================================== */

function load(key,fallback){
    try{
        const value=localStorage.getItem("ks_"+key);
        return value===null?fallback:JSON.parse(value);
    }catch(e){return fallback}
}

let learned=load("learned",[]);
let score=load("score",0);

function save(){
    localStorage.setItem("ks_learned",JSON.stringify(learned));
    localStorage.setItem("ks_score",JSON.stringify(score));
}


/* =====================================
   NAVIGATION
===================================== */

function goPage(id){
    document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
    document.getElementById(id).classList.add("active");

    document.querySelectorAll(".nav-btn").forEach(b=>{
        b.classList.toggle("active",b.dataset.page===id);
    });

    if(id==="progress")updateProgress();
    if(id==="words")renderWords();
}

document.querySelectorAll(".nav-btn").forEach(b=>{
    b.addEventListener("click",()=>goPage(b.dataset.page));
});


/* =====================================
   TOAST
===================================== */

let toastTimer;

function toast(message){
    const el=document.getElementById("toast");
    el.textContent=message;
    el.classList.add("show");
    clearTimeout(toastTimer);
    toastTimer=setTimeout(()=>el.classList.remove("show"),2200);
}


/* =====================================
   SPEECH
===================================== */

function speak(text){
    if(!("speechSynthesis" in window)){
        toast("音声機能に対応していません。");
        return;
    }

    speechSynthesis.cancel();

    const utterance=new SpeechSynthesisUtterance(text);
    utterance.lang="ko-KR";
    utterance.rate=.85;
    utterance.pitch=1;

    const voices=speechSynthesis.getVoices();
    const voice=voices.find(v=>v.lang.toLowerCase().startsWith("ko"));

    if(voice)utterance.voice=voice;

    speechSynthesis.speak(utterance);
}


/* =====================================
   HANGUL
===================================== */

function renderHangul(){
    document.getElementById("consonants").innerHTML=consonants.map(x=>`
        <button class="hangul-btn" onclick="speak('${x[0]}')">
            <strong>${x[0]}</strong><small>${x[1]}</small>
        </button>
    `).join("");

    document.getElementById("vowels").innerHTML=vowels.map(x=>`
        <button class="hangul-btn" onclick="speak('${x[0]}')">
            <strong>${x[0]}</strong><small>${x[1]}</small>
        </button>
    `).join("");

    document.getElementById("syllables").innerHTML=syllables.map(x=>`
        <button class="lesson-card" onclick="speak('${x[0]}')">
            <strong>${x[0]}</strong>
            <p>${x[1]}</p>
            <small>🔊 音声</small>
        </button>
    `).join("");

    const c=document.getElementById("makeConsonant");
    const v=document.getElementById("makeVowel");

    c.innerHTML=consonants.map((x,i)=>`<option value="${i}">${x[0]} (${x[1]})</option>`).join("");
    v.innerHTML=vowels.map((x,i)=>`<option value="${i}">${x[0]} (${x[1]})</option>`).join("");

    c.addEventListener("change",compose);
    v.addEventListener("change",compose);

    compose();
}

function compose(){
    const ci=Number(document.getElementById("makeConsonant").value);
    const vi=Number(document.getElementById("makeVowel").value);

    const letter=String.fromCharCode(
        0xAC00+(ci*21+vi)*28
    );

    document.getElementById("madeLetter").textContent=letter;
    document.getElementById("madePron").textContent=
        consonants[ci][1]+" + "+vowels[vi][1];
}


/* =====================================
   WORDS
===================================== */

let selectedCategory="all";
let selectedLevel="all";

function renderWords(){

    const query=document.getElementById("wordSearch").value.trim().toLowerCase();

    const filtered=words.map((w,i)=>({...w,index:i})).filter(w=>{
        const cat=selectedCategory==="all"||w[3]===selectedCategory;
        const level=selectedLevel==="all"||w[4]===selectedLevel;
        const search=!query||w.slice(0,3).some(x=>x.toLowerCase().includes(query));
        return cat&&level&&search;
    });

    const grid=document.getElementById("wordGrid");

    if(!filtered.length){
        grid.innerHTML='<div class="empty">該当する単語がありません。</div>';
        return;
    }

    grid.innerHTML=filtered.map(w=>{
        const done=learned.includes(w.index);
        const levelName={"초급":"初級","중급":"中級","고급":"上級"}[w[4]];

        return `
        <article class="word-card">
            <div class="word-meta">
                <span class="level">${levelName}</span>
                <span style="font-size:10px;color:#aaa">${w[3]}</span>
            </div>
            <div class="word-korean">${w[0]}</div>
            <div class="word-pron">🔊 ${w[1]}</div>
            <div class="word-meaning">${w[2]}</div>
            <div class="word-example">
                <strong>例文</strong><br>
                ${w[5]}
            </div>
            <div class="card-actions">
                <button class="secondary-btn" onclick="speak(words[${w.index}][0])">🔊 発音</button>
                <button class="secondary-btn ${done?'done':''}" onclick="toggleLearned(${w.index})">
                    ${done?'✓ 習得済み':'＋ 覚えた！'}
                </button>
            </div>
        </article>`;
    }).join("");
}

function toggleLearned(index){
    if(learned.includes(index)){
        learned=learned.filter(x=>x!==index);
    }else{
        learned.push(index);
    }
    save();
    renderWords();
    updateProgress();
    toast("学習記録を更新しました！");
}

document.getElementById("wordSearch").addEventListener("input",renderWords);

document.querySelectorAll("#categoryFilters .chip").forEach(b=>{
    b.addEventListener("click",()=>{
        selectedCategory=b.dataset.cat;
        document.querySelectorAll("#categoryFilters .chip").forEach(x=>x.classList.remove("active"));
        b.classList.add("active");
        renderWords();
    });
});

document.querySelectorAll("#levelFilters .chip").forEach(b=>{
    b.addEventListener("click",()=>{
        selectedLevel=b.dataset.level;
        document.querySelectorAll("#levelFilters .chip").forEach(x=>x.classList.remove("active"));
        b.classList.add("active");
        renderWords();
    });
});


/* =====================================
   GRAMMAR
===================================== */

let grammarLevel="all";

function renderGrammar(){
    const filtered=grammar.filter(g=>grammarLevel==="all"||g.level===grammarLevel);

    document.getElementById("grammarList").innerHTML=filtered.map(g=>`
        <article class="grammar-card">
            <span class="level">${{"초급":"初級","중급":"中級","고급":"上級"}[g.level]}</span>
            <h3 style="margin-top:12px">${g.title}</h3>
            <div class="formula">${g.formula}</div>
            <p>${g.jp}</p>
            <div class="word-example">
                <strong>${g.example}</strong><br>
                ${g.translation}
            </div>
            <button class="secondary-btn" style="margin-top:12px" onclick="speak('${g.example}')">🔊 発音を聞く</button>
        </article>
    `).join("");
}

document.querySelectorAll("#grammarFilters .chip").forEach(b=>{
    b.addEventListener("click",()=>{
        grammarLevel=b.dataset.glevel;
        document.querySelectorAll("#grammarFilters .chip").forEach(x=>x.classList.remove("active"));
        b.classList.add("active");
        renderGrammar();
    });
});


/* =====================================
   CONVERSATION
===================================== */

function renderConversation(){
    document.getElementById("conversationList").innerHTML=conversations.map(c=>`
        <article class="conversation-card">
            <h3>💬 ${c.title}</h3>
            ${c.lines.map(line=>`
                <div class="dialogue">
                    <span class="speaker">${line[0]}</span>
                    <strong>${line[1]}</strong>
                    <p>${line[2]}</p>
                    <button class="secondary-btn" style="margin-top:8px" onclick="speak('${line[1]}')">🔊 聞く</button>
                </div>
            `).join("")}
        </article>
    `).join("");
}


/* =====================================
   QUIZ ENGINE
===================================== */

function makeOptions(correct,all){
    const result=[correct];

    while(result.length<4){
        const item=all[Math.floor(Math.random()*all.length)];
        if(!result.includes(item))result.push(item);
    }

    return result.sort(()=>Math.random()-.5);
}

function createQuiz(container,feedback,question,options,correct,onAnswer){
    container.innerHTML="";

    options.forEach(option=>{
        const btn=document.createElement("button");
        btn.className="quiz-option";
        btn.textContent=option;
        btn.addEventListener("click",()=>{
            if(container.dataset.answered==="yes")return;
            container.dataset.answered="yes";

            const right=option===correct;

            [...container.children].forEach(b=>{
                b.disabled=true;
                if(b.textContent===correct)b.classList.add("correct");
            });

            if(!right)btn.classList.add("wrong");

            feedback.textContent=right?"⭕ 正解！すばらしい！":"❌ 正解は「"+correct+"」です。";
            feedback.style.color=right?"#27b68a":"#e36b76";

            onAnswer(right);
        });
        container.appendChild(btn);
    });

    container.dataset.answered="no";
}


/* =====================================
   EXAM
===================================== */

let examCorrect=0;
let examNumber=1;
let examCurrent=null;

function newExam(){
    examCurrent=words[Math.floor(Math.random()*words.length)];

    document.getElementById("examQuestion").textContent=examCurrent[2];
    document.getElementById("examDescription").textContent="正しい韓国語を選んでください。";
    document.getElementById("examFeedback").textContent="";
    document.getElementById("examNext").textContent="次の問題 →";
    document.getElementById("examScore").textContent="正解数："+examCorrect;

    const options=makeOptions(examCurrent,words).map(w=>w[0]);

    createQuiz(
        document.getElementById("examOptions"),
        document.getElementById("examFeedback"),
        examCurrent[2],
        options,
        examCurrent[0],
        right=>{
            if(right){
                examCorrect++;
                score++;
                save();
                updateProgress();
            }
            document.getElementById("examScore").textContent="正解数："+examCorrect;
        }
    );

    examNumber++;
}

document.getElementById("examNext").addEventListener("click",newExam);


/* =====================================
   LISTENING
===================================== */

let listenCurrent=null;

function newListening(){
    listenCurrent=words[Math.floor(Math.random()*words.length)];

    document.getElementById("listenFeedback").textContent="音声を聞いて意味を選んでください。";

    const options=makeOptions(listenCurrent,words).map(w=>w[2]);

    createQuiz(
        document.getElementById("listenOptions"),
        document.getElementById("listenFeedback"),
        "",
        options,
        listenCurrent[2],
        right=>{
            if(right){
                score++;
                save();
                updateProgress();
            }
        }
    );

    document.getElementById("listenPlay").onclick=()=>speak(listenCurrent[0]);
    speak(listenCurrent[0]);
}

document.getElementById("listenNext").addEventListener("click",newListening);
document.getElementById("listenPlay").addEventListener("click",()=>{if(listenCurrent)speak(listenCurrent[0])});


/* =====================================
   PROGRESS
===================================== */

function updateProgress(){
    const total=words.length;
    const count=learned.length;
    const percent=Math.round(count/total*100);

    document.getElementById("sidePercent").textContent=percent+"%";
    document.getElementById("sideFill").style.width=percent+"%";
    document.getElementById("sideCount").textContent=count+" / "+total+" 単語";

    document.getElementById("statWords").textContent=total;
    document.getElementById("statLearned").textContent=count;
    document.getElementById("statScore").textContent=score;

    document.getElementById("recordLearned").textContent=count;
    document.getElementById("recordPercent").textContent=percent+"%";
    document.getElementById("recordScore").textContent=score;
    document.getElementById("recordFill").style.width=percent+"%";
    document.getElementById("recordText").textContent=percent+"% 完了";

    document.getElementById("detailLearned").textContent=count;
    document.getElementById("detailScore").textContent=score;
    document.getElementById("detailTotal").textContent=total;
}

function resetData(){
    if(!confirm("本当に学習データをリセットしますか？"))return;

    learned=[];
    score=0;
    save();
    updateProgress();
    renderWords();
    toast("学習データをリセットしました。");
}


/* =====================================
   INITIALIZE
===================================== */

function initialize(){
    renderHangul();
    renderWords();
    renderGrammar();
    renderConversation();
    updateProgress();
    newExam();
    newListening();
}

initialize();

</script>
</body>
</html>

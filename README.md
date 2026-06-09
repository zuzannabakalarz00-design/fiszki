<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FiszkiSensei – interaktywne fiszki japońskie</title>
    <style>
        * {
            box-sizing: border-box;
            font-family: system-ui, 'Segoe UI', 'Helvetica Neue', sans-serif;
        }
        body {
            background: #f5efe7;
            margin: 0;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        .app-container {
            max-width: 700px;
            width: 100%;
            background: white;
            border-radius: 40px;
            box-shadow: 0 20px 35px rgba(0,0,0,0.1);
            overflow: hidden;
            padding: 25px;
        }
        h1 {
            font-size: 28px;
            margin: 0 0 5px 0;
            color: #b0413e;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .sub {
            color: #6b4e3a;
            border-left: 4px solid #e7b42c;
            padding-left: 12px;
            margin: 10px 0 20px 0;
            font-weight: 400;
        }
        /* zakładki */
        .tabs {
            display: flex;
            gap: 12px;
            margin-bottom: 25px;
            border-bottom: 2px solid #f0e2d4;
            padding-bottom: 8px;
        }
        .tab-btn {
            background: none;
            border: none;
            font-size: 18px;
            font-weight: 600;
            padding: 8px 16px;
            cursor: pointer;
            border-radius: 40px;
            transition: 0.2s;
            color: #7b6b5a;
        }
        .tab-btn.active {
            background: #e7b42c;
            color: white;
            box-shadow: 0 2px 6px rgba(0,0,0,0.1);
        }
        .panel {
            display: none;
        }
        .panel.active-panel {
            display: block;
        }
        /* formularz */
        .form-group {
            margin-bottom: 20px;
        }
        label {
            font-weight: 600;
            display: block;
            margin-bottom: 8px;
            color: #4a3b2c;
        }
        input, textarea {
            width: 100%;
            padding: 12px;
            border: 2px solid #f0e2d4;
            border-radius: 28px;
            font-size: 16px;
            background: #fefaf7;
        }
        textarea {
            border-radius: 20px;
            resize: vertical;
        }
        button {
            background: #b0413e;
            color: white;
            border: none;
            padding: 12px 28px;
            border-radius: 40px;
            font-weight: bold;
            font-size: 16px;
            cursor: pointer;
            transition: 0.2s;
        }
        button:hover {
            background: #8e2f2c;
        }
        .quiz-card {
            background: #fffaf5;
            border-radius: 32px;
            padding: 25px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.05);
            text-align: center;
        }
        .question-text {
            font-size: 26px;
            background: #fef0e4;
            padding: 25px 15px;
            border-radius: 28px;
            margin: 15px 0;
            color: #2d2b26;
            letter-spacing: 1px;
        }
        .options {
            display: flex;
            flex-wrap: wrap;
            gap: 14px;
            justify-content: center;
            margin: 25px 0;
        }
        .option-btn {
            background: #e9dfd3;
            color: #2e241f;
            padding: 12px 24px;
            font-size: 18px;
            border-radius: 60px;
            border: none;
            font-weight: 500;
            cursor: pointer;
            transition: 0.1s;
        }
        .option-btn:hover {
            background: #d6c6b6;
            transform: scale(0.97);
        }
        .feedback {
            margin: 15px 0;
            font-weight: bold;
            font-size: 18px;
        }
        .next-btn {
            background: #5f7f6b;
            margin-top: 10px;
        }
        .counter {
            font-size: 14px;
            color: #8f7a66;
            margin-bottom: 15px;
        }
        .delete-btn {
            background: #aa7a6c;
            padding: 5px 12px;
            font-size: 13px;
            margin-left: 10px;
        }
        .flashcard-list {
            margin-top: 20px;
            max-height: 320px;
            overflow-y: auto;
        }
        .flash-item {
            background: #faf2e9;
            border-radius: 24px;
            padding: 12px 18px;
            margin-bottom: 12px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        hr {
            margin: 20px 0;
            border-color: #f0e2d4;
        }
    </style>
</head>
<body>
<div class="app-container">
    <h1>📘 FiszkiSensei <span style="font-size: 20px;">🎌</span></h1>
    <div class="sub">interaktywne fiszki japońskie (kliknij, nie przeciągaj)</div>

    <div class="tabs">
        <button class="tab-btn active" data-tab="add">➕ Dodaj fiszkę</button>
        <button class="tab-btn" data-tab="quiz">🎯 Ćwicz</button>
        <button class="tab-btn" data-tab="list">📋 Lista fiszek</button>
    </div>

    <!-- panel DODAWANIA -->
    <div id="addPanel" class="panel active-panel">
        <div class="form-group">
            <label>📝 PYTANIE (zdanie z luką ___? )</label>
            <textarea id="questionInput" rows="2" placeholder="np. 漢字 ___? ひらがなさえ書けない。"></textarea>
        </div>
        <div class="form-group">
            <label>✅ POPRAWNA ODPOWIEDŹ</label>
            <input type="text" id="correctInput" placeholder="np. ばかりか">
        </div>
        <div class="form-group">
            <label>🔘 OPCJE (oddziel przecinkami, min 2, max 4)</label>
            <input type="text" id="optionsInput" placeholder="np. ばかりか, だけでなく, のに">
        </div>
        <button id="saveFlashBtn">💾 Zapisz fiszkę</button>
        <p id="saveMsg" style="margin-top: 12px; color: #5f7f6b;"></p>
    </div>

    <!-- panel QUIZ -->
    <div id="quizPanel" class="panel">
        <div class="quiz-card">
            <div class="counter" id="quizCounter">--</div>
            <div class="question-text" id="quizQuestion">⚡ Dodaj fiszki, aby zacząć</div>
            <div class="options" id="quizOptions"></div>
            <div class="feedback" id="quizFeedback"></div>
            <button id="nextFlashBtn" class="next-btn">⏩ Następna fiszka</button>
        </div>
    </div>

    <!-- panel LISTA -->
    <div id="listPanel" class="panel">
        <div id="flashcardList" class="flashcard-list">
            <p style="color: gray;">Brak fiszek. Dodaj pierwszą!</p>
        </div>
        <hr>
        <button id="clearAllBtn" style="background:#b97f6e;">🗑️ Usuń wszystkie fiszki</button>
    </div>
</div>

<script>
    // ---------- MAGAZYN FISZEK ----------
    let flashcards = [];

    // DOM elementy
    const questionInput = document.getElementById('questionInput');
    const correctInput = document.getElementById('correctInput');
    const optionsInput = document.getElementById('optionsInput');
    const saveFlashBtn = document.getElementById('saveFlashBtn');
    const saveMsg = document.getElementById('saveMsg');
    const flashcardListDiv = document.getElementById('flashcardList');
    const quizQuestion = document.getElementById('quizQuestion');
    const quizOptions = document.getElementById('quizOptions');
    const quizFeedback = document.getElementById('quizFeedback');
    const quizCounterSpan = document.getElementById('quizCounter');
    const nextFlashBtn = document.getElementById('nextFlashBtn');
    const clearAllBtn = document.getElementById('clearAllBtn');

    let currentQuizIndex = 0;
    let quizLocked = false;   // czy odpowiedź już została udzielona w bieżącej fiszce
    let currentCorrectAnswer = "";

    // ========== ZAPIS / WCZYTANIE Z localStorage ==========
    function saveToLocal() {
        localStorage.setItem('fiszkiSenseiData', JSON.stringify(flashcards));
    }

    function loadFromLocal() {
        const data = localStorage.getItem('fiszkiSenseiData');
        if (data) {
            flashcards = JSON.parse(data);
        } else {
            // PRZYKŁADOWE FISZKI
            flashcards = [
                {
                    question: "漢字 ___? ひらがなさえ書けない。",
                    correct: "ばかりか",
                    options: ["ばかりか", "だけでなく", "のに"]
                },
                {
                    question: "彼は無断欠席が多い ___? 、出勤しても真面目に働かない。",
                    correct: "ばかりか",
                    options: ["ばかりか", "だけでなく", "わりに"]
                },
                {
                    question: "このレストランは値段が高い ___? 、味も最悪だ。",
                    correct: "ばかりか",
                    options: ["ばかりか", "だけでなく", "からには"]
                }
            ];
            saveToLocal();
        }
        renderList();
        resetQuiz();
    }

    // ========== RENDEROWANIE LISTY FISZEK ==========
    function renderList() {
        if (!flashcardListDiv) return;
        if (flashcards.length === 0) {
            flashcardListDiv.innerHTML = '<p style="color: gray;">✨ Brak fiszek. Dodaj pierwszą!</p>';
            return;
        }
        let html = '';
        flashcards.forEach((card, idx) => {
            html += `
                <div class="flash-item">
                    <div style="flex:1"><strong>${escapeHtml(card.question.substring(0, 60))}</strong><br>
                    <span style="font-size:13px;">✓ ${escapeHtml(card.correct)} | opcje: ${card.options.join(', ')}</span>
                    </div>
                    <button class="delete-btn" data-index="${idx}">🗑️ Usuń</button>
                </div>
            `;
        });
        flashcardListDiv.innerHTML = html;
        // podpinamy usuwanie
        document.querySelectorAll('.delete-btn').forEach(btn => {
            btn.addEventListener('click', (e) => {
                const index = parseInt(btn.getAttribute('data-index'));
                if (!isNaN(index)) {
                    flashcards.splice(index, 1);
                    saveToLocal();
                    renderList();
                    resetQuiz();    // odśwież quiz po usunięciu
                }
            });
        });
    }

    // prosty escape
    function escapeHtml(str) {
        if (!str) return '';
        return str.replace(/[&<>]/g, function(m) {
            if (m === '&') return '&amp;';
            if (m === '<') return '&lt;';
            if (m === '>') return '&gt;';
            return m;
        });
    }

    // ========== QUIZ ==========
    function loadQuizCard(index) {
        if (!flashcards.length) {
            quizQuestion.innerText = '🌸 Brak fiszek. Dodaj fiszki w zakładce "Dodaj fiszkę"';
            quizOptions.innerHTML = '';
            quizFeedback.innerHTML = '';
            quizCounterSpan.innerText = '0 / 0';
            quizLocked = true;
            return;
        }
        const idx = (index + flashcards.length) % flashcards.length;
        currentQuizIndex = idx;
        const card = flashcards[currentQuizIndex];
        quizQuestion.innerText = card.question;
        currentCorrectAnswer = card.correct;

        // generowanie przycisków opcji (mieszamy kolejność)
        const opts = [...card.options];
        for (let i = opts.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [opts[i], opts[j]] = [opts[j], opts[i]];
        }
        quizOptions.innerHTML = '';
        opts.forEach(opt => {
            const btn = document.createElement('button');
            btn.innerText = opt;
            btn.className = 'option-btn';
            btn.addEventListener('click', (e) => {
                if (quizLocked) {
                    quizFeedback.innerHTML = '⏳ Już odpowiedziałaś! Kliknij "Następna fiszka".';
                    return;
                }
                if (opt === card.correct) {
                    quizFeedback.innerHTML = '✅ Świetnie! Poprawna odpowiedź! +1';
                    quizFeedback.style.color = '#2c6e49';
                    quizLocked = true;
                } else {
                    quizFeedback.innerHTML = `❌ Niestety… Poprawna odpowiedź to: "${card.correct}".`;
                    quizFeedback.style.color = '#b0413e';
                    quizLocked = true;
                }
            });
            quizOptions.appendChild(btn);
        });
        quizFeedback.innerHTML = '';
        quizLocked = false;
        quizCounterSpan.innerText = `${currentQuizIndex+1} / ${flashcards.length}`;
    }

    function resetQuiz() {
        currentQuizIndex = 0;
        if (flashcards.length) loadQuizCard(0);
        else {
            quizQuestion.innerText = '⚡ Dodaj fiszki, aby rozpocząć naukę';
            quizOptions.innerHTML = '';
            quizFeedback.innerHTML = '';
            quizCounterSpan.innerText = '0 / 0';
            quizLocked = true;
        }
    }

    // ========== DODAWANIE NOWEJ FISZKI ==========
    function addFlashcard() {
        let questionRaw = questionInput.value.trim();
        let correct = correctInput.value.trim();
        let optionsRaw = optionsInput.value.trim();

        if (!questionRaw || !correct || !optionsRaw) {
            saveMsg.innerText = '⚠️ Wypełnij wszystkie pola!';
            saveMsg.style.color = '#b0413e';
            return;
        }
        // sprawdzenie czy w zdaniu jest ___? 
        if (!questionRaw.includes('___?')) {
            saveMsg.innerText = '⚠️ Pytanie musi zawierać lukę ___? (np. 今日は ___? 暑い)';
            saveMsg.style.color = '#b0413e';
            return;
        }
        let optsArray = optionsRaw.split(',').map(s => s.trim()).filter(s => s.length);
        if (optsArray.length < 2 || optsArray.length > 4) {
            saveMsg.innerText = '⚠️ Podaj od 2 do 4 opcji oddzielonych przecinkami.';
            saveMsg.style.color = '#b0413e';
            return;
        }
        if (!optsArray.includes(correct)) {
            saveMsg.innerText = '⚠️ Poprawna odpowiedź musi znajdować się na liście opcji.';
            saveMsg.style.color = '#b0413e';
            return;
        }
        flashcards.push({
            question: questionRaw,
            correct: correct,
            options: optsArray
        });
        saveToLocal();
        renderList();
        resetQuiz();
        // czyszczenie formularza
        questionInput.value = '';
        correctInput.value = '';
        optionsInput.value = '';
        saveMsg.innerText = '✅ Fiszka dodana! Możesz teraz ćwiczyć.';
        saveMsg.style.color = '#5f7f6b';
        setTimeout(() => { saveMsg.innerText = ''; }, 2000);
    }

    // ========== USUŃ WSZYSTKO ==========
    function clearAllFlashcards() {
        if (confirm('🗑️ Czy na pewno chcesz usunąć WSZYSTKIE fiszki? Nie będzie można cofnąć.')) {
            flashcards = [];
            saveToLocal();
            renderList();
            resetQuiz();
        }
    }

    // ========== ZAKŁADKI ==========
    function initTabs() {
        const btns = document.querySelectorAll('.tab-btn');
        const panels = {
            add: document.getElementById('addPanel'),
            quiz: document.getElementById('quizPanel'),
            list: document.getElementById('listPanel')
        };
        btns.forEach(btn => {
            btn.addEventListener('click', () => {
                const tabId = btn.getAttribute('data-tab');
                btns.forEach(b => b.classList.remove('active'));
                btn.classList.add('active');
                for (let key in panels) {
                    if (panels[key]) panels[key].classList.remove('active-panel');
                }
                if (tabId === 'add') panels.add.classList.add('active-panel');
                if (tabId === 'quiz') panels.quiz.classList.add('active-panel');
                if (tabId === 'list') panels.list.classList.add('active-panel');
            });
        });
    }

    // nasłuchiwania
    saveFlashBtn.addEventListener('click', addFlashcard);
    nextFlashBtn.addEventListener('click', () => {
        if (!flashcards.length) return;
        let next = (currentQuizIndex + 1) % flashcards.length;
        currentQuizIndex = next;
        loadQuizCard(currentQuizIndex);
    });
    clearAllBtn.addEventListener('click', clearAllFlashcards);
    initTabs();
    loadFromLocal();
</script>
</body>
</html>

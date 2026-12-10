<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>국어 음운 스튜디오</title>
  <style>
    :root {
      --bg: #f6f7fb;
      --surface: #ffffff;
      --surface-2: #f0f2f8;
      --text: #182032;
      --muted: #5c667a;
      --primary: #3b5bdb;
      --primary-soft: #edf2ff;
      --accent: #0ca678;
      --accent-soft: #e6fcf5;
      --warn: #e67700;
      --warn-soft: #fff9db;
      --danger: #e03131;
      --danger-soft: #fff5f5;
      --border: #e2e6f0;
      --radius: 16px;
      --shadow: 0 8px 24px rgba(24, 32, 50, 0.06);
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Pretendard", "Apple SD Gothic Neo", "Noto Sans KR", sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.55;
      overflow-x: hidden;
    }

    header {
      background: linear-gradient(135deg, #1e293b 0%, #3b5bdb 100%);
      color: #fff;
      padding: 20px 16px;
    }

    .header-inner {
      max-width: 1120px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
    }

    header h1 {
      margin: 0 0 6px;
      font-size: clamp(1.25rem, 4.5vw, 1.65rem);
      line-height: 1.25;
      letter-spacing: -0.02em;
    }

    header p {
      margin: 0;
      color: rgba(255, 255, 255, 0.88);
      font-size: clamp(0.84rem, 3vw, 0.95rem);
    }

    .nav-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      background: rgba(255, 255, 255, 0.14);
      padding: 5px;
      border-radius: 12px;
      backdrop-filter: blur(8px);
      max-width: 100%;
    }

    .nav-tab {
      border: none;
      background: transparent;
      color: rgba(255, 255, 255, 0.88);
      padding: 8px 12px;
      border-radius: 9px;
      font-size: clamp(0.8rem, 2.8vw, 0.92rem);
      font-weight: 600;
      cursor: pointer;
      transition: all 0.18s ease;
      white-space: nowrap;
    }

    .nav-tab.active {
      background: #fff;
      color: var(--primary);
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.12);
    }

    main {
      max-width: 1120px;
      margin: 20px auto 60px;
      padding: 0 16px;
    }

    .panel {
      display: none;
    }

    .panel.active {
      display: block;
      animation: fadeIn 0.22s ease;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .grid-2 {
      display: grid;
      grid-template-columns: 1.45fr 1fr;
      gap: 20px;
      align-items: start;
    }

    @media (max-width: 880px) {
      .grid-2 {
        grid-template-columns: 1fr;
      }
      .detail-box {
        position: static !important;
      }
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 18px;
      box-shadow: var(--shadow);
      margin-bottom: 18px;
    }

    .card h2 {
      margin: 0 0 6px;
      font-size: 1.12rem;
    }

    .card-sub {
      margin: 0 0 14px;
      color: var(--muted);
      font-size: 0.86rem;
    }

    .sub-tabs {
      display: inline-flex;
      flex-wrap: wrap;
      background: var(--surface-2);
      padding: 4px;
      border-radius: 10px;
      margin-bottom: 14px;
      gap: 4px;
      max-width: 100%;
    }

    .sub-tab {
      border: none;
      background: transparent;
      padding: 7px 12px;
      border-radius: 8px;
      font-size: 0.84rem;
      font-weight: 600;
      color: var(--muted);
      cursor: pointer;
    }

    .sub-tab.active {
      background: #fff;
      color: var(--text);
      box-shadow: 0 1px 4px rgba(0, 0, 0, 0.08);
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.85rem;
    }

    th, td {
      border: 1px solid var(--border);
      padding: 7px 5px;
      text-align: center;
      vertical-align: middle;
    }

    th {
      background: var(--surface-2);
      color: var(--text);
      font-weight: 700;
    }

    .phoneme-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      min-width: 32px;
      height: 32px;
      margin: 2px;
      padding: 0 6px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: #fff;
      color: var(--text);
      font-size: 0.98rem;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.14s ease;
    }

    .phoneme-btn:hover {
      border-color: var(--primary);
      background: var(--primary-soft);
      transform: translateY(-1px);
    }

    .phoneme-btn.selected {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }

    .blank-input {
      width: 100%;
      min-width: 58px;
      height: 34px;
      padding: 4px 6px;
      border: 1px solid #cbd5e1;
      border-radius: 7px;
      text-align: center;
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--text);
      background: #fff;
      outline: none;
      transition: all 0.15s ease;
    }

    .blank-input:focus {
      border-color: var(--primary);
      box-shadow: 0 0 0 2px rgba(59, 91, 219, 0.15);
    }

    .blank-input.is-correct {
      background: var(--accent-soft);
      border-color: var(--accent);
      color: #087f5b;
    }

    .blank-input.is-wrong {
      background: var(--danger-soft);
      border-color: var(--danger);
      color: #c92a2a;
    }

    .practice-toolbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin: 12px 0 14px;
      padding: 10px 12px;
      background: var(--surface-2);
      border-radius: 12px;
    }

    .practice-status {
      font-size: 0.86rem;
      font-weight: 700;
      color: var(--text);
    }

    .btn-group {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .detail-box {
      position: sticky;
      top: 20px;
    }

    .detail-hero {
      display: flex;
      align-items: center;
      gap: 14px;
      padding-bottom: 14px;
      border-bottom: 1px solid var(--border);
      margin-bottom: 14px;
    }

    .detail-glyph {
      width: 56px;
      height: 56px;
      border-radius: 16px;
      background: var(--primary-soft);
      color: var(--primary);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.8rem;
      font-weight: 800;
      flex-shrink: 0;
    }

    .badge {
      display: inline-block;
      padding: 3px 9px;
      border-radius: 999px;
      font-size: 0.76rem;
      font-weight: 700;
      background: var(--surface-2);
      color: var(--text);
      margin-right: 6px;
      margin-bottom: 6px;
    }

    .badge.green { background: var(--accent-soft); color: var(--accent); }
    .badge.blue { background: var(--primary-soft); color: var(--primary); }
    .badge.amber { background: var(--warn-soft); color: var(--warn); }

    .kv-list {
      display: grid;
      gap: 10px;
      margin-top: 12px;
    }

    .kv-item {
      background: var(--surface-2);
      padding: 10px 12px;
      border-radius: 10px;
      font-size: 0.88rem;
    }

    .kv-item strong {
      display: block;
      font-size: 0.78rem;
      color: var(--muted);
      margin-bottom: 2px;
    }

    .chip-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 14px;
    }

    .chip {
      border: 1px solid var(--border);
      background: #fff;
      color: var(--text);
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .chip:hover, .chip.active {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }

    .input-row {
      display: flex;
      gap: 10px;
      margin-bottom: 14px;
    }

    input[type="text"].word-search {
      flex: 1;
      min-width: 0;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1px solid var(--border);
      font-size: 0.95rem;
      outline: none;
    }

    input[type="text"].word-search:focus {
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(59, 91, 219, 0.12);
    }

    .btn {
      border: none;
      border-radius: 10px;
      padding: 9px 13px;
      font-size: 0.85rem;
      font-weight: 700;
      cursor: pointer;
      background: var(--primary);
      color: #fff;
      transition: opacity 0.15s ease;
      white-space: nowrap;
    }

    .btn:hover { opacity: 0.92; }
    .btn.secondary { background: var(--surface-2); color: var(--text); border: 1px solid var(--border); }
    .btn.accent { background: var(--accent); color: #fff; }

    .transform-stage {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
      flex-wrap: wrap;
      background: var(--surface-2);
      border-radius: 14px;
      padding: 16px;
      margin: 14px 0;
    }

    .word-box {
      background: #fff;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 10px 18px;
      text-align: center;
      min-width: 110px;
    }

    .word-box small {
      display: block;
      color: var(--muted);
      font-size: 0.75rem;
      margin-bottom: 4px;
    }

    .word-box span {
      font-size: 1.35rem;
      font-weight: 800;
      letter-spacing: 0.04em;
    }

    .arrow {
      font-size: 1.35rem;
      color: var(--primary);
      font-weight: 800;
    }

    .step-card {
      border-left: 4px solid var(--primary);
      background: var(--primary-soft);
      padding: 12px 14px;
      border-radius: 0 10px 10px 0;
      margin-top: 10px;
      font-size: 0.9rem;
    }

    .example-catalog {
      margin-top: 16px;
      padding-top: 14px;
      border-top: 1px solid var(--border);
    }

    .example-catalog h3 {
      margin: 0 0 8px;
      font-size: 0.96rem;
    }

    .example-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(190px, 1fr));
      gap: 8px;
    }

    .ex-item-btn {
      text-align: left;
      background: var(--surface-2);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 8px 10px;
      cursor: pointer;
      transition: all 0.14s ease;
    }

    .ex-item-btn:hover, .ex-item-btn.active {
      border-color: var(--primary);
      background: var(--primary-soft);
    }

    .ex-item-btn strong {
      display: block;
      font-size: 0.92rem;
      color: var(--text);
    }

    .ex-item-btn small {
      display: block;
      font-size: 0.76rem;
      color: var(--muted);
      margin-top: 2px;
    }

    .quiz-option {
      display: block;
      width: 100%;
      text-align: left;
      padding: 12px 14px;
      margin-bottom: 8px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: #fff;
      font-size: 0.92rem;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .quiz-option:hover:not(:disabled) {
      border-color: var(--primary);
      background: var(--primary-soft);
    }

    .quiz-option.correct {
      background: var(--accent-soft);
      border-color: var(--accent);
      color: #087f5b;
      font-weight: 700;
    }

    .quiz-option.wrong {
      background: var(--danger-soft);
      border-color: var(--danger);
      color: #c92a2a;
    }

    .feedback {
      margin-top: 12px;
      padding: 12px 14px;
      border-radius: 10px;
      font-size: 0.9rem;
      display: none;
    }

    .feedback.show { display: block; }
    .feedback.ok { background: var(--accent-soft); color: #087f5b; }
    .feedback.no { background: var(--warn-soft); color: #8a4b00; }

    .diph-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
      gap: 10px;
      margin-top: 12px;
    }

    .diph-card {
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 10px;
      text-align: center;
      background: #fff;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .diph-card:hover, .diph-card.selected {
      border-color: var(--primary);
      background: var(--primary-soft);
    }

    .diph-card strong {
      display: block;
      font-size: 1.25rem;
      margin-bottom: 2px;
    }

    .diph-card small {
      color: var(--muted);
      font-size: 0.78rem;
    }
  </style>
</head>
<body>
  <header>
    <div class="header-inner">
      <div>
        <h1>국어 음운 스튜디오</h1>
        <p>자음·모음 체계표와 백지 채우기(1-1), 음운 변동 실험, 실전 퀴즈까지 한 화면에서 학습하세요.</p>
      </div>
      <nav class="nav-tabs" aria-label="학습 메뉴">
        <button type="button" class="nav-tab active" data-tab="system">1. 음운 체계표</button>
        <button type="button" class="nav-tab" data-tab="changes">2. 음운 변동 실험</button>
        <button type="button" class="nav-tab" data-tab="quiz">3. 실전 퀴즈</button>
      </nav>
    </div>
  </header>

  <main>
    <!-- TAB 1: 음운 체계표 -->
    <section id="tab-system" class="panel active">
      <div class="grid-2">
        <div>
          <div class="card">
            <div class="sub-tabs">
              <button type="button" class="sub-tab active" data-sub="consonants">자음 체계 (19개)</button>
              <button type="button" class="sub-tab" data-sub="vowels">단모음 (10개) · 이중모음 (11개)</button>
              <button type="button" class="sub-tab" data-sub="blank-practice">1-1 백지 채우기 연습</button>
            </div>

            <div id="sub-consonants">
              <h2>표준 발음법 자음 체계표</h2>
              <p class="card-sub">자음을 클릭하면 조음 위치·조음 방법·소리 성질과 예문을 볼 수 있습니다.</p>
              <div style="overflow-x:auto;">
                <table id="consonant-table"></table>
              </div>
            </div>

            <div id="sub-vowels" style="display:none;">
              <h2>표준 단모음 체계표 (10개)</h2>
              <p class="card-sub">입술 모양(평순/원순), 혀의 앞뒤(전설/후설), 혀의 높낮이(고/중/저)로 분류합니다.</p>
              <div style="overflow-x:auto;">
                <table id="vowel-table"></table>
              </div>

              <h2 style="margin-top:22px;">이중모음 (11개)</h2>
              <p class="card-sub">반모음 [j(ㅣ 계열)] 또는 [w(ㅗ/ㅜ 계열)]와 단모음이 결합합니다.</p>
              <div id="diphthong-list" class="diph-grid"></div>
            </div>

            <div id="sub-blank-practice" style="display:none;">
              <h2>1-1 백지 채우기: 자음·단모음 체계표 직접 쓰기</h2>
              <p class="card-sub">빈칸에 자음(19개) 또는 단모음(10개)을 직접 적어 보고 정답 채점·정답 보기로 복습하세요.</p>

              <div class="sub-tabs" style="margin-bottom:8px;">
                <button type="button" class="btn secondary active" id="mode-blank-cons" style="background:var(--primary); color:#fff; border-color:var(--primary);">자음체계표 빈칸 채우기</button>
                <button type="button" class="btn secondary" id="mode-blank-vowel">모음체계표 빈칸 채우기</button>
              </div>

              <div class="practice-toolbar">
                <div class="practice-status" id="blank-score-text">채점 결과: 입력 후 '정답 채점'을 눌러 보세요.</div>
                <div class="btn-group">
                  <button type="button" class="btn accent" id="btn-check-blanks">정답 채점</button>
                  <button type="button" class="btn secondary" id="btn-show-answers">정답 보기</button>
                  <button type="button" class="btn secondary" id="btn-clear-blanks">모두 비우기</button>
                </div>
              </div>

              <div id="blank-cons-wrap" style="overflow-x:auto;">
                <table id="blank-consonant-table"></table>
              </div>

              <div id="blank-vowel-wrap" style="overflow-x:auto; display:none;">
                <table id="blank-vowel-table"></table>
              </div>
            </div>
          </div>
        </div>

        <aside class="detail-box">
          <div class="card" id="phoneme-detail">
            <div class="detail-hero">
              <div class="detail-glyph" id="detail-glyph">ㄱ</div>
              <div>
                <h2 id="detail-title" style="margin:0 0 4px;">ㄱ (기역)</h2>
                <div id="detail-badges"></div>
              </div>
            </div>
            <p id="detail-desc" style="margin:0; font-size:0.92rem; color:var(--text);"></p>
            <div class="kv-list" id="detail-kv"></div>
          </div>
        </aside>
      </div>
    </section>

    <!-- TAB 2: 음운 변동 실험 -->
    <section id="tab-changes" class="panel">
      <div class="grid-2">
        <div class="card">
          <h2>음운 변동 유형 선택 & 단어 실험</h2>
          <p class="card-sub">변동 유형을 고르거나 풍부한 예시 단어를 눌러 표기와 실제 발음의 차이를 확인하세요.</p>

          <div class="chip-row" id="rule-chips"></div>

          <div class="input-row">
            <input type="text" id="custom-word" class="word-search" placeholder="단어 입력 또는 아래 예시 선택 (예: 국민, 신라, 밭이, 닭, 솜이불, 축하)" />
            <button type="button" class="btn" id="analyze-btn">분석하기</button>
          </div>

          <div class="chip-row" id="preset-chips"></div>

          <div class="transform-stage">
            <div class="word-box">
              <small>표기</small>
              <span id="out-written">국민</span>
            </div>
            <div class="arrow">→</div>
            <div class="word-box">
              <small>실제 발음</small>
              <span id="out-pron">[궁민]</span>
            </div>
          </div>

          <div id="change-steps"></div>

          <div class="example-catalog">
            <h3>유형별 대표 예시 모음 (클릭 시 즉시 분석)</h3>
            <div class="example-grid" id="example-catalog-grid"></div>
          </div>
        </div>

        <div class="card">
          <h2>핵심 음운 변동 요약</h2>
          <p class="card-sub">국어 문법에서 자주 출제되는 4대 변동 갈래입니다.</p>
          <div class="kv-list">
            <div class="kv-item">
              <strong>교체 (한 음운이 다른 음운으로 바뀜)</strong>
              음절의 끝소리 규칙(부엌→[부억], 꽃→[꼳], 잎→[입], 피읖→[피읖]), 비음화(국민→[궁민], 국물→[궁물], 밥물→[밤물], 꽃망울→[꼰망울]), 유음화(신라→[실라], 칼날→[칼랄], 난로→[날로]), 구개음화(밭이→[바치], 굳이→[구지], 해돋이→[해도지]), 된소리되기(국밥→[국빱], 할 것을→[할꺼슬])
            </div>
            <div class="kv-item">
              <strong>탈락 (원래 있던 음운이 없어짐)</strong>
              자음군 단순화(닭→[닥], 흙→[흑], 몫→[목], 삶→[삼], 젊다→[점:따], 넓다→[널따]), ㅎ 탈락(놓아→[노아], 쌓이다→[싸이다]), 모음 탈락(가 + 아→[가], 서 + 어→[서], 끄 + 어→[꺼])
            </div>
            <div class="kv-item">
              <strong>첨가 (없던 음운이 새로 생김)</strong>
              ㄴ 첨가(솜이불→[솜니불], 색연필→[생년필], 맨입→[맨닙], 한여름→[한녀름], 물약→[물략]), 반모음 첨가(피어→[피여/피어], 되어→[되여/되어])
            </div>
            <div class="kv-item">
              <strong>축약 (두 음운이 합쳐져 한 음운이 됨)</strong>
              거센소리되기(축하→[추카], 좋다→[조타], 입학→[이팍], 맏형→[마형/마텽]), 모음 축약(오 + 아→[와], 두 + 어→[둬], 보 + 아→[봐])
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- TAB 3: 실전 퀴즈 -->
    <section id="tab-quiz" class="panel">
      <div class="card" style="max-width:760px; margin:0 auto;">
        <div style="display:flex; justify-content:space-between; align-items:center; gap:12px; flex-wrap:wrap;">
          <div>
            <h2 id="quiz-progress">문제 1 / 6</h2>
            <p class="card-sub" style="margin:0;">음운 체계와 음운 변동 원리를 확인해 보세요.</p>
          </div>
          <span class="badge blue" id="quiz-score">점수: 0점</span>
        </div>

        <h3 id="quiz-question" style="margin:18px 0 14px; font-size:1.08rem;"></h3>
        <div id="quiz-options"></div>
        <div id="quiz-feedback" class="feedback"></div>

        <div style="margin-top:16px; display:flex; justify-content:space-between; gap:10px;">
          <button type="button" class="btn secondary" id="quiz-reset">처음부터 다시 풀기</button>
          <button type="button" class="btn" id="quiz-next" style="display:none;">다음 문제 →</button>
        </div>
      </div>
    </section>
  </main>

  <script>
    (function () {
      const CONSONANTS = {
        "ㄱ": { name: "기역", place: "연구개음(여린입천장소리)", manner: "파열음", type: "예사소리", example: "강 [강], 아기 [아기]", note: "말끝에서는 [ㄱ]으로 발음됩니다." },
        "ㄲ": { name: "쌍기역", place: "연구개음", manner: "파열음", type: "된소리", example: "까치 [까치], 꽃 [꼳]", note: "후두 근육을 긴장시켜 거센 숨 없이 냅니다." },
        "ㅋ": { name: "키읔", place: "연구개음", manner: "파열음", type: "거센소리", example: "코 [코], 축하 [추카]", note: "기식성(거센 숨결)을 동반합니다." },
        "ㄴ": { name: "니은", place: "치조음(잇몸소리)", manner: "비음", type: "울림소리", example: "나무 [나무], 눈 [눈]", note: "코를 울려 내는 유성 울림소리입니다." },
        "ㄷ": { name: "디귿", place: "치조음", manner: "파열음", type: "예사소리", example: "달 [달], 곧 [곧]", note: "음절 끝에서 대표음 [ㄷ]으로 소리 납니다." },
        "ㄸ": { name: "쌍디귿", place: "치조음", manner: "파열음", type: "된소리", example: "땅 [땅], 뚝딱 [뚝딱]", note: "된소리되기로 나타나기도 합니다." },
        "ㅌ": { name: "티읕", place: "치조음", manner: "파열음", type: "거센소리", example: "토끼 [토끼], 밭 [받]", note: "음절 끝에서는 [ㄷ]으로 교체됩니다." },
        "ㄹ": { name: "리을", place: "치조음", manner: "유음", type: "울림소리", example: "바람 [바람], 달 [달]", note: "모음 사이에서는 탄설음, 받침에서는 설측음으로 실현됩니다." },
        "ㅁ": { name: "미음", place: "양순음(두입술소리)", manner: "비음", type: "울림소리", example: "마음 [마음], 봄 [봄]", note: "두 입술을 닫았다 열며 코로 공기를 흘려보냅니다." },
        "ㅂ": { name: "비읍", place: "양순음", manner: "파열음", type: "예사소리", example: "바다 [바다], 밥 [밥]", note: "비음 ㅁ, ㄴ 앞에서 [ㅁ]으로 바뀝니다." },
        "ㅃ": { name: "쌍비읍", place: "양순음", manner: "파열음", type: "된소리", example: "빵 [빵], 오빠 [오빠]", note: "두 입술을 강하게 밀착시켰다가 터뜨립니다." },
        "ㅍ": { name: "피읖", place: "양순음", manner: "파열음", type: "거센소리", example: "포도 [포도], 잎 [입]", note: "음절 끝에서는 [ㅂ]으로 발음됩니다." },
        "ㅅ": { name: "시옷", place: "치조음", manner: "마찰음", type: "예사소리", example: "산 [산], 옷 [옫]", note: "좁은 틈으로 공기를 마찰시켜 내며, 받침에서는 [ㄷ]이 됩니다." },
        "ㅆ": { name: "쌍시옷", place: "치조음", manner: "마찰음", type: "된소리", example: "쌀 [쌀], 있다 [읻따]", note: "받침 'ㅆ'도 음절의 끝소리 규칙으로 [ㄷ]이 됩니다." },
        "ㅈ": { name: "지읒", place: "경구개음(센입천장소리)", manner: "파찰음", type: "예사소리", example: "자두 [자두], 낮 [낟]", note: "막았다가 마찰하며 터뜨리는 소리입니다." },
        "ㅉ": { name: "쌍지읒", place: "경구개음", manner: "파찰음", type: "된소리", example: "짜장 [짜장], 찌개 [찌개]", note: "센입천장 위치의 된소리 파찰음입니다." },
        "ㅊ": { name: "치읓", place: "경구개음", manner: "파찰음", type: "거센소리", example: "차 [차], 꽃 [꼳]", note: "거센 숨이 섞인 파찰음입니다." },
        "ㅇ": { name: "이응", place: "후음(목청소리)", manner: "비음", type: "울림소리", example: "강 [강], 방 [방]", note: "초성 'ㅇ'은 음가가 없고, 종성 'ㅇ'만 [ŋ] 비음으로 발음됩니다." },
        "ㅎ": { name: "히읗", place: "후음", manner: "마찰음", type: "거센소리", example: "하늘 [하늘], 좋다 [조타]", note: "인접 자음과 만나 거센소리되기를 일으킵니다." }
      };

      const VOWELS = {
        "ㅣ": { name: "단모음 ㅣ", frontBack: "전설 모음", height: "고모음", lip: "평순 모음", example: "기 [기], 시 [시]", note: "혀의 위치가 가장 높고 앞에 있습니다." },
        "ㅔ": { name: "단모음 ㅔ", frontBack: "전설 모음", height: "중모음", lip: "평순 모음", example: "게 [게], 세 [세]", note: "입을 'ㅣ'보다 조금 더 벌려 발음합니다." },
        "ㅐ": { name: "단모음 ㅐ", frontBack: "전설 모음", height: "저모음", lip: "평순 모음", example: "개 [개], 새 [새]", note: "전설 평순 모음 중 입이 가장 크게 열립니다." },
        "ㅟ": { name: "단모음 ㅟ", frontBack: "전설 모음", height: "고모음", lip: "원순 모음", example: "쥐 [쥐], 귀 [귀]", note: "입술을 둥글게 오므리며 발음하는 단모음입니다." },
        "ㅚ": { name: "단모음 ㅚ", frontBack: "전설 모음", height: "중모음", lip: "원순 모음", example: "쇠 [쇠], 외 [외]", note: "표준 발음법상 단모음으로 분류됩니다." },
        "ㅡ": { name: "단모음 ㅡ", frontBack: "후설 모음", height: "고모음", lip: "평순 모음", example: "그 [그], 늑대 [늑때]", note: "혀가 뒤쪽에 높게 있고 입술은 평평합니다." },
        "ㅓ": { name: "단모음 ㅓ", frontBack: "후설 모음", height: "중모음", lip: "평순 모음", example: "서 [서], 벌 [벌]", note: "후설 평순 중모음입니다." },
        "ㅏ": { name: "단모음 ㅏ", frontBack: "후설 모음", height: "저모음", lip: "평순 모음", example: "나 [나], 바다 [바다]", note: "입을 가장 크게 벌리는 후설 평순 저모음입니다." },
        "ㅜ": { name: "단모음 ㅜ", frontBack: "후설 모음", height: "고모음", lip: "원순 모음", example: "구름 [구름], 두부 [두부]", note: "입술을 둥글게 내밀며 높게 발음합니다." },
        "ㅗ": { name: "단모음 ㅗ", frontBack: "후설 모음", height: "중모음", lip: "원순 모음", example: "소 [소], 보리 [보리]", note: "입술을 둥글게 오므리는 후설 중모음입니다." }
      };

      const DIPHTHONGS = [
        { glyph: "ㅑ", glide: "반모음 j + ㅏ", example: "야구 [야구]" },
        { glyph: "ㅕ", glide: "반모음 j + ㅓ", example: "여우 [여우]" },
        { glyph: "ㅛ", glide: "반모음 j + ㅗ", example: "요리 [요리]" },
        { glyph: "ㅠ", glide: "반모음 j + ㅜ", example: "유리 [유리]" },
        { glyph: "ㅒ", glide: "반모음 j + ㅐ", example: "얘기 [얘기]" },
        { glyph: "ㅖ", glide: "반모음 j + ㅔ", example: "시계 [시계]" },
        { glyph: "ㅘ", glide: "반모음 w + ㅏ", example: "과자 [과자]" },
        { glyph: "ㅙ", glide: "반모음 w + ㅐ", example: "왜 [왜]" },
        { glyph: "ㅝ", glide: "반모음 w + ㅓ", example: "원숭이 [원숭이]" },
        { glyph: "ㅞ", glide: "반모음 w + ㅔ", example: "스웨터 [스웨터]" },
        { glyph: "ㅢ", glide: "반모음 ɰ + ㅣ", example: "의사 [의사]" }
      ];

      const RULES = [
        {
          id: "all",
          label: "전체 대표 예시",
          samples: [
            { written: "국민", pron: "궁민", type: "교체 (비음화)", desc: "파열음 'ㄱ'이 비음 'ㅁ' 앞에서 연구개 비음 'ㅇ'으로 교체됩니다." },
            { written: "신라", pron: "실라", type: "교체 (유음화)", desc: "'ㄴ'이 유음 'ㄹ'의 영향으로 유음 'ㄹ'로 교체됩니다." },
            { written: "밭이", pron: "바치", type: "교체 (구개음화)", desc: "받침 'ㅌ'이 형식 형태소 '-이' 앞에서 구개음 'ㅊ'으로 교체됩니다." },
            { written: "닭", pron: "닥", type: "탈락 (자음군 단순화)", desc: "겹받침 'ㄺ'에서 'ㄹ'이 탈락하고 'ㄱ'만 발음됩니다." },
            { written: "솜이불", pron: "솜니불", type: "첨가 (ㄴ 첨가)", desc: "합성어에서 앞말 자음 뒤 '이' 모음 앞에 'ㄴ'이 첨가됩니다." },
            { written: "축하", pron: "추카", type: "축약 (거센소리되기)", desc: "'ㄱ'과 'ㅎ'이 합쳐져 거센소리 'ㅋ'이 됩니다." }
          ]
        },
        {
          id: "final",
          label: "음절의 끝소리 규칙",
          samples: [
            { written: "부엌", pron: "부억", type: "교체 (음절의 끝소리 규칙)", desc: "음절 끝 'ㅋ'이 대표음 7개(ㄱ,ㄴ,ㄷ,ㄹ,ㅁ,ㅂ,ㅇ) 중 'ㄱ'으로 발음됩니다." },
            { written: "꽃", pron: "꼳", type: "교체 (음절의 끝소리 규칙)", desc: "음절 끝 'ㅊ'이 대표음 'ㄷ'으로 교체됩니다." },
            { written: "잎", pron: "입", type: "교체 (음절의 끝소리 규칙)", desc: "음절 끝 'ㅍ'이 대표음 'ㅂ'으로 교체됩니다." },
            { written: "낫", pron: "낟", type: "교체 (음절의 끝소리 규칙)", desc: "음절 끝 'ㅅ'이 대표음 'ㄷ'으로 교체됩니다." },
            { written: "있다", pron: "읻따", type: "교체 (음절의 끝소리 규칙) + 된소리되기", desc: "받침 'ㅆ'이 'ㄷ'으로 발음되고 뒤따르는 예사소리 'ㄷ'이 된소리 'ㄸ'이 됩니다." }
          ]
        },
        {
          id: "nasal-liq",
          label: "비음화·유음화",
          samples: [
            { written: "국물", pron: "궁물", type: "교체 (비음화)", desc: "파열음 'ㄱ'이 비음 'ㅁ' 앞에서 비음 'ㅇ'으로 바뀝니다." },
            { written: "밥물", pron: "밤물", type: "교체 (비음화)", desc: "양순 파열음 'ㅂ'이 비음 'ㅁ' 앞에서 양순 비음 'ㅁ'으로 바뀝니다." },
            { written: "칼날", pron: "칼랄", type: "교체 (유음화)", desc: "유음 'ㄹ' 뒤의 'ㄴ'이 유음 'ㄹ'로 동화됩니다." },
            { written: "난로", pron: "날로", type: "교체 (유음화)", desc: "'ㄴ'이 뒤따르는 유음 'ㄹ'의 영향으로 'ㄹ'로 바뀝니다." },
            { written: "꽃망울", pron: "꼰망울", type: "교체 (음절의 끝소리 규칙 → 비음화)", desc: "'ㅊ'이 'ㄷ'으로 바뀐 뒤 비음 'ㅁ' 앞에서 'ㄴ'으로 교체됩니다." }
          ]
        },
        {
          id: "palatal-tense",
          label: "구개음화·된소리되기",
          samples: [
            { written: "밭이", pron: "바치", type: "교체 (구개음화)", desc: "끝소리 'ㅌ'이 형식 형태소 '-이' 앞에서 구개음 'ㅊ'으로 바뀝니다." },
            { written: "굳이", pron: "구지", type: "교체 (구개음화)", desc: "끝소리 'ㄷ'이 형식 형태소 '-이' 앞에서 구개음 'ㅈ'으로 바뀝니다." },
            { written: "해돋이", pron: "해도지", type: "교체 (구개음화)", desc: "'돋-' 어근 끝 'ㄷ'이 접사 '-이'와 만나 'ㅈ'으로 교체됩니다." },
            { written: "국밥", pron: "국빱", type: "교체 (된소리되기)", desc: "받침 'ㄱ' 뒤 예사소리 'ㅂ'이 된소리 'ㅃ'으로 발음됩니다." },
            { written: "할 것을", pron: "할꺼슬", type: "교체 (된소리되기) + 연음/끝소리", desc: "관형사형 '-ㄹ' 뒤 예사소리 'ㄱ'이 된소리 'ㄲ'으로 됩니다." }
          ]
        },
        {
          id: "drop-add-merge",
          label: "탈락·첨가·축약",
          samples: [
            { written: "닭", pron: "닥", type: "탈락 (자음군 단순화)", desc: "겹받침 'ㄺ'에서 'ㄹ'이 탈락하고 'ㄱ'만 발음됩니다." },
            { written: "삶", pron: "삼", type: "탈락 (자음군 단순화)", desc: "겹받침 'ㄻ'에서 'ㄹ'이 탈락하고 'ㅁ'만 소리 납니다." },
            { written: "놓아", pron: "노아", type: "탈락 (ㅎ 탈락)", desc: "모음으로 시작하는 어미 '-아' 앞에서 'ㅎ'이 탈락합니다." },
            { written: "솜이불", pron: "솜니불", type: "첨가 (ㄴ 첨가)", desc: "합성어에서 앞말 자음 뒤 '이' 앞에 'ㄴ'이 첨가됩니다." },
            { written: "색연필", pron: "생년필", type: "첨가 (ㄴ 첨가) + 비음화", desc: "'연[여]' 앞에 'ㄴ'이 첨가된 뒤 앞 받침 'ㄱ'이 'ㅇ'으로 바뀝니다." },
            { written: "축하", pron: "추카", type: "축약 (거센소리되기)", desc: "'ㄱ'과 'ㅎ'이 합쳐져 거센소리 'ㅋ'이 됩니다." },
            { written: "좋다", pron: "조타", type: "축약 (거센소리되기)", desc: "'ㅎ'과 'ㄷ'이 합쳐져 거센소리 'ㅌ'이 됩니다." },
            { written: "입학", pron: "이팍", type: "축약 (거센소리되기)", desc: "'ㅂ'과 'ㅎ'이 합쳐져 거센소리 'ㅍ'이 됩니다." }
          ]
        }
      ];

      const CUSTOM_DICT = {};
      RULES.forEach(r => {
        r.samples.forEach(s => {
          CUSTOM_DICT[s.written] = { pron: s.pron, type: s.type, desc: s.desc };
        });
      });
      Object.assign(CUSTOM_DICT, {
        "흙": { pron: "흑", type: "탈락 (자음군 단순화)", desc: "겹받침 'ㄺ' 중 'ㄹ'이 탈락해 [흑]으로 발음됩니다." },
        "몫": { pron: "목", type: "탈락 (자음군 단순화)", desc: "겹받침 'ㅄ' 중 'ㅅ'이 탈락하고 'ㅂ'이 대표음 [ㅂ]으로 발음됩니다." },
        "젊다": { pron: "점:따", type: "탈락 (자음군 단순화) + 된소리되기", desc: "겹받침 'ㄻ'에서 'ㄹ'이 탈락하고 뒤 'ㄷ'이 [ㄸ]으로 발음됩니다." },
        "맨입": { pron: "맨닙", type: "첨가 (ㄴ 첨가)", desc: "합성어·파생어 환경에서 'ㄴ'이 첨가되어 [맨닙]으로 소리 납니다." },
        "한여름": { pron: "한녀름", type: "첨가 (ㄴ 첨가)", desc: "접두사 '한-' 뒤 '여름[여름]' 앞에 'ㄴ'이 첨가됩니다." },
        "물약": { pron: "물략", type: "첨가 (ㄴ 첨가) + 유음화", desc: "'약[야]' 앞에 'ㄴ'이 첨가된 뒤 'ㄹ' 뒤에서 'ㄹ'로 동화됩니다." },
        "피어": { pron: "피여", type: "첨가 (반모음 첨가)", desc: "모음 'ㅣ' 뒤에서 반모음 'j'가 첨가되어 [피여]로도 발음됩니다." }
      });

      const QUIZ = [
        {
          q: "표준 발음법상 단모음 체계에서 'ㅟ'와 'ㅚ'가 공통으로 가지는 특성은?",
          options: ["후설 원순 모음", "전설 원순 모음", "전설 평순 고모음", "후설 평순 저모음"],
          ans: 1,
          exp: "'ㅟ'와 'ㅚ'는 모두 혀가 앞에 위치하는 전설 모음이면서 입술을 둥글게 오므리는 원순 모음입니다."
        },
        {
          q: "다음 중 음운 변동의 갈래가 '교체'에 해당하는 것은?",
          options: ["닭 → [닥]", "축하 → [추카]", "솜이불 → [솜니불]", "국민 → [궁민]"],
          ans: 3,
          exp: "'국민 → [궁민]'은 'ㄱ'이 'ㅇ'으로 바뀌는 비음화로, 음운 교체에 해당합니다. (닭: 탈락, 축하: 축약, 솜이불: 첨가)"
        },
        {
          q: "음절의 끝소리 규칙에서 자음이 음절 끝에 올 때 발음될 수 있는 대표음 7개에 포함되지 않는 것은?",
          options: ["ㄱ, ㄴ, ㄷ", "ㄹ, ㅁ, ㅂ, ㅇ", "ㅅ, ㅈ, ㅊ", "모두 포함된다"],
          ans: 2,
          exp: "음절 끝에서 소리 나는 대표음은 ㄱ, ㄴ, ㄷ, ㄹ, ㅁ, ㅂ, ㅇ의 7개입니다. ㅅ, ㅈ, ㅊ 등은 음절 끝에서 ㄷ으로 바뀝니다."
        },
        {
          q: "'밭이'가 [바치]로 발음될 때 작용한 음운 변동은?",
          options: ["비음화", "유음화", "구개음화", "자음군 단순화"],
          ans: 2,
          exp: "끝소리 'ㄷ, ㅌ'이 모음 'ㅣ'로 시작하는 형식 형태소와 만나 경구개음 'ㅈ, ㅊ'으로 바뀌는 현상은 구개음화입니다."
        },
        {
          q: "다음 중 두 음운이 합쳐져 하나의 새 음운이 되는 '축약'의 예로 알맞은 것은?",
          options: ["놓아 → [노아]", "입학 → [이팍]", "신라 → [실라]", "맨입 → [맨닙]"],
          ans: 1,
          exp: "'입학 → [이팍]'은 'ㅂ'과 'ㅎ'이 만나 거센소리 'ㅍ'으로 축약되는 거센소리되기입니다."
        },
        {
          q: "초성 'ㅇ'과 종성 'ㅇ'의 차이로 올바른 설명은?",
          options: [
            "초성 'ㅇ'은 비음 [ŋ]이고 종성 'ㅇ'은 음가가 없다.",
            "초성 'ㅇ'은 음가가 없고 종성 'ㅇ'은 연구개 비음 [ŋ]으로 발음된다.",
            "둘 다 목청에서 나는 거센소리이다.",
            "초성 'ㅇ'은 유음이고 종성 'ㅇ'은 파열음이다."
          ],
          ans: 1,
          exp: "초성 자리에 쓰인 'ㅇ'은 형식적 기호로 음가가 없으며, 받침(종성) 자리의 'ㅇ'만 콧소리 [ŋ]으로 발음됩니다."
        }
      ];

      function updateDetailCard(title, glyph, badges, desc, rows) {
        const gEl = document.getElementById("detail-glyph");
        const tEl = document.getElementById("detail-title");
        const bEl = document.getElementById("detail-badges");
        const dEl = document.getElementById("detail-desc");
        const kEl = document.getElementById("detail-kv");

        if (gEl) gEl.textContent = glyph;
        if (tEl) tEl.textContent = title;
        if (bEl) bEl.innerHTML = badges;
        if (dEl) dEl.textContent = desc;
        if (kEl) {
          kEl.innerHTML = rows
            .map(r => `<div class="kv-item"><strong>${r.label}</strong>${r.value}</div>`)
            .join("");
        }
      }

      function clearSelectedPhonemes() {
        document.querySelectorAll(".phoneme-btn.selected, .diph-card.selected").forEach(el => {
          el.classList.remove("selected");
        });
      }

      window.selectConsonant = function (g) {
        const item = CONSONANTS[g];
        if (!item) return;
        clearSelectedPhonemes();
        const btn = document.querySelector(`#consonant-table .phoneme-btn[data-c="${g}"]`);
        if (btn) btn.classList.add("selected");

        updateDetailCard(
          `${g} (${item.name})`,
          g,
          `<span class="badge blue">${item.place.split("(")[0]}</span><span class="badge green">${item.manner}</span><span class="badge amber">${item.type}</span>`,
          item.note,
          [
            { label: "조음 위치", value: item.place },
            { label: "조음 방법 / 소리 성질", value: `${item.manner} · ${item.type}` },
            { label: "예시 단어", value: item.example }
          ]
        );
      };

      window.selectVowel = function (g) {
        const item = VOWELS[g];
        if (!item) return;
        clearSelectedPhonemes();
        const btn = document.querySelector(`#vowel-table .phoneme-btn[data-v="${g}"]`);
        if (btn) btn.classList.add("selected");

        updateDetailCard(
          item.name,
          g,
          `<span class="badge blue">${item.frontBack}</span><span class="badge green">${item.height}</span><span class="badge amber">${item.lip}</span>`,
          item.note,
          [
            { label: "혀의 앞뒤 / 높이", value: `${item.frontBack} · ${item.height}` },
            { label: "입술 모양", value: item.lip },
            { label: "예시 단어", value: item.example }
          ]
        );
      };

      window.selectDiphthong = function (g) {
        const item = DIPHTHONGS.find(d => d.glyph === g);
        if (!item) return;
        clearSelectedPhonemes();
        const card = document.querySelector(`#diphthong-list .diph-card[data-d="${g}"]`);
        if (card) card.classList.add("selected");

        updateDetailCard(
          `이중모음 ${item.glyph}`,
          item.glyph,
          `<span class="badge blue">이중모음</span><span class="badge green">${item.glide}</span>`,
          "반모음에서 시작해 단모음으로 미끄러지듯 발음하는 모음입니다.",
          [
            { label: "결합 구조", value: item.glide },
            { label: "예시 단어", value: item.example }
          ]
        );
      };

      function renderConsonantTable() {
        const tableEl = document.getElementById("consonant-table");
        if (!tableEl) return;
        const places = ["양순음", "치조음", "경구개음", "연구개음", "후음"];
        const manners = [
          { label: "파열음", subs: ["예사소리", "된소리", "거센소리"] },
          { label: "파찰음", subs: ["예사소리", "된소리", "거센소리"] },
          { label: "마찰음", subs: ["예사소리", "된소리", "거센소리"] },
          { label: "비음", subs: ["울림소리"] },
          { label: "유음", subs: ["울림소리"] }
        ];

        let html = `<thead><tr><th colspan="2">조음 방법 \ 조음 위치</th>${places.map(p => `<th>${p}</th>`).join("")}</tr></thead><tbody>`;
        manners.forEach(m => {
          m.subs.forEach((sub, idx) => {
            html += `<tr>`;
            if (idx === 0) html += `<th rowspan="${m.subs.length}">${m.label}</th>`;
            html += `<th>${sub}</th>`;
            places.forEach(place => {
              const matches = Object.entries(CONSONANTS).filter(([, v]) => v.place.startsWith(place) && v.manner === m.label && v.type === sub);
              html += `<td>${matches.map(([g]) => `<button type="button" class="phoneme-btn ${g === "ㄱ" ? "selected" : ""}" data-c="${g}" onclick="window.selectConsonant('${g}')">${g}</button>`).join("")}</td>`;
            });
            html += `</tr>`;
          });
        });
        html += `</tbody>`;
        tableEl.innerHTML = html;
      }

      function renderVowelSystem() {
        const vowelTableEl = document.getElementById("vowel-table");
        if (vowelTableEl) {
          const heights = ["고모음", "중모음", "저모음"];
          const cols = [
            { title: "전설 모음 · 평순", front: "전설 모음", lip: "평순 모음" },
            { title: "전설 모음 · 원순", front: "전설 모음", lip: "원순 모음" },
            { title: "후설 모음 · 평순", front: "후설 모음", lip: "평순 모음" },
            { title: "후설 모음 · 원순", front: "후설 모음", lip: "원순 모음" }
          ];
          let html = `<thead><tr><th>혀의 높이</th>${cols.map(c => `<th>${c.title}</th>`).join("")}</tr></thead><tbody>`;
          heights.forEach(h => {
            html += `<tr><th>${h}</th>`;
            cols.forEach(c => {
              const found = Object.entries(VOWELS).filter(([, v]) => v.height === h && v.frontBack === c.front && v.lip === c.lip);
              html += `<td>${found.map(([g]) => `<button type="button" class="phoneme-btn" data-v="${g}" onclick="window.selectVowel('${g}')">${g}</button>`).join("")}</td>`;
            });
            html += `</tr>`;
          });
          html += `</tbody>`;
          vowelTableEl.innerHTML = html;
        }

        const diphEl = document.getElementById("diphthong-list");
        if (diphEl) {
          diphEl.innerHTML = DIPHTHONGS.map(d => `
            <div class="diph-card" data-d="${d.glyph}" onclick="window.selectDiphthong('${d.glyph}')">
              <strong>${d.glyph}</strong>
              <small>${d.glide}</small>
            </div>
          `).join("");
        }
      }

      let blankMode = "cons";

      function renderBlankTables() {
        const consBlankEl = document.getElementById("blank-consonant-table");
        if (consBlankEl) {
          const places = ["양순음", "치조음", "경구개음", "연구개음", "후음"];
          const manners = [
            { label: "파열음", subs: ["예사소리", "된소리", "거센소리"] },
            { label: "파찰음", subs: ["예사소리", "된소리", "거센소리"] },
            { label: "마찰음", subs: ["예사소리", "된소리", "거센소리"] },
            { label: "비음", subs: ["울림소리"] },
            { label: "유음", subs: ["울림소리"] }
          ];

          let html = `<thead><tr><th colspan="2">조음 방법 \ 조음 위치</th>${places.map(p => `<th>${p}</th>`).join("")}</tr></thead><tbody>`;
          manners.forEach(m => {
            m.subs.forEach((sub, idx) => {
              html += `<tr>`;
              if (idx === 0) html += `<th rowspan="${m.subs.length}">${m.label}</th>`;
              html += `<th>${sub}</th>`;
              places.forEach(place => {
                const matches = Object.entries(CONSONANTS)
                  .filter(([, v]) => v.place.startsWith(place) && v.manner === m.label && v.type === sub)
                  .map(([g]) => g);
                if (matches.length === 0) {
                  html += `<td style="color:var(--muted);">-</td>`;
                } else {
                  html += `<td>${matches.map(ans => `<input type="text" maxlength="2" class="blank-input" data-ans="${ans}" placeholder="?" aria-label="${place} ${m.label} ${sub} 빈칸" />`).join(" ")}</td>`;
                }
              });
              html += `</tr>`;
            });
          });
          html += `</tbody>`;
          consBlankEl.innerHTML = html;
        }

        const vowelBlankEl = document.getElementById("blank-vowel-table");
        if (vowelBlankEl) {
          const heights = ["고모음", "중모음", "저모음"];
          const cols = [
            { title: "전설 · 평순", front: "전설 모음", lip: "평순 모음" },
            { title: "전설 · 원순", front: "전설 모음", lip: "원순 모음" },
            { title: "후설 · 평순", front: "후설 모음", lip: "평순 모음" },
            { title: "후설 · 원순", front: "후설 모음", lip: "원순 모음" }
          ];
          let html = `<thead><tr><th>혀의 높이</th>${cols.map(c => `<th>${c.title}</th>`).join("")}</tr></thead><tbody>`;
          heights.forEach(h => {
            html += `<tr><th>${h}</th>`;
            cols.forEach(c => {
              const found = Object.entries(VOWELS)
                .filter(([, v]) => v.height === h && v.frontBack === c.front && v.lip === c.lip)
                .map(([g]) => g);
              if (found.length === 0) {
                html += `<td style="color:var(--muted);">-</td>`;
              } else {
                html += `<td>${found.map(ans => `<input type="text" maxlength="2" class="blank-input" data-ans="${ans}" placeholder="?" aria-label="${c.title} ${h} 빈칸" />`).join(" ")}</td>`;
              }
            });
            html += `</tr>`;
          });
          html += `</tbody>`;
          vowelBlankEl.innerHTML = html;
        }
      }

      function getActiveBlankInputs() {
        const containerId = blankMode === "cons" ? "blank-cons-wrap" : "blank-vowel-wrap";
        return Array.from(document.querySelectorAll(`#${containerId} .blank-input`));
      }

      function checkBlanks() {
        const inputs = getActiveBlankInputs();
        let correct = 0;
        inputs.forEach(inp => {
          inp.classList.remove("is-correct", "is-wrong");
          const val = inp.value.trim();
          if (val === inp.dataset.ans) {
            correct += 1;
            inp.classList.add("is-correct");
          } else {
            inp.classList.add("is-wrong");
          }
        });
        document.getElementById("blank-score-text").textContent =
          `채점 결과: ${correct} / ${inputs.length}개 정답 (초록색: 정답, 빨간색: 오답·미입력)`;
      }

      function showBlankAnswers() {
        const inputs = getActiveBlankInputs();
        inputs.forEach(inp => {
          inp.value = inp.dataset.ans;
          inp.classList.remove("is-wrong");
          inp.classList.add("is-correct");
        });
        document.getElementById("blank-score-text").textContent =
          `정답 공개 완료 (${inputs.length}개 칸 채움)`;
      }

      function clearBlanks() {
        const inputs = getActiveBlankInputs();
        inputs.forEach(inp => {
          inp.value = "";
          inp.classList.remove("is-correct", "is-wrong");
        });
        document.getElementById("blank-score-text").textContent =
          "빈칸을 모두 비웠습니다. 직접 적어 보고 '정답 채점'을 눌러 보세요.";
      }

      function switchBlankMode(mode) {
        blankMode = mode;
        const consBtn = document.getElementById("mode-blank-cons");
        const vowelBtn = document.getElementById("mode-blank-vowel");
        const consWrap = document.getElementById("blank-cons-wrap");
        const vowelWrap = document.getElementById("blank-vowel-wrap");

        if (mode === "cons") {
          consBtn.style.background = "var(--primary)";
          consBtn.style.color = "#fff";
          consBtn.style.borderColor = "var(--primary)";
          vowelBtn.style.background = "var(--surface-2)";
          vowelBtn.style.color = "var(--text)";
          vowelBtn.style.borderColor = "var(--border)";
          consWrap.style.display = "block";
          vowelWrap.style.display = "none";
        } else {
          vowelBtn.style.background = "var(--primary)";
          vowelBtn.style.color = "#fff";
          vowelBtn.style.borderColor = "var(--primary)";
          consBtn.style.background = "var(--surface-2)";
          consBtn.style.color = "var(--text)";
          consBtn.style.borderColor = "var(--border)";
          consWrap.style.display = "none";
          vowelWrap.style.display = "block";
        }

        document.getElementById("blank-score-text").textContent =
          mode === "cons"
            ? "자음체계표(19개) 백지 연습 중입니다."
            : "단모음체계표(10개) 백지 연습 중입니다.";
      }

      document.querySelectorAll(".nav-tab").forEach(tab => {
        tab.addEventListener("click", function () {
          document.querySelectorAll(".nav-tab").forEach(t => t.classList.remove("active"));
          document.querySelectorAll(".panel").forEach(p => p.classList.remove("active"));
          tab.classList.add("active");
          const panel = document.getElementById(`tab-${tab.dataset.tab}`);
          if (panel) panel.classList.add("active");
        });
      });

      document.querySelectorAll(".sub-tab").forEach(st => {
        st.addEventListener("click", function () {
          document.querySelectorAll(".sub-tab").forEach(x => x.classList.remove("active"));
          st.classList.add("active");
          const cBox = document.getElementById("sub-consonants");
          const vBox = document.getElementById("sub-vowels");
          const bBox = document.getElementById("sub-blank-practice");
          if (cBox) cBox.style.display = st.dataset.sub === "consonants" ? "block" : "none";
          if (vBox) vBox.style.display = st.dataset.sub === "vowels" ? "block" : "none";
          if (bBox) bBox.style.display = st.dataset.sub === "blank-practice" ? "block" : "none";
        });
      });

      let activeRuleId = "all";

      function renderRuleChips() {
        const wrap = document.getElementById("rule-chips");
        if (!wrap) return;
        wrap.innerHTML = RULES.map(r => `
          <button type="button" class="chip ${r.id === activeRuleId ? "active" : ""}" data-rule="${r.id}">${r.label}</button>
        `).join("");

        wrap.querySelectorAll(".chip").forEach(ch => {
          ch.addEventListener("click", () => {
            activeRuleId = ch.dataset.rule;
            renderRuleChips();
            renderPresetChips();
            renderExampleCatalog();
            const first = getCurrentSamples()[0];
            if (first) applySample(first);
          });
        });
      }

      function getCurrentSamples() {
        const rule = RULES.find(r => r.id === activeRuleId);
        return rule ? rule.samples : [];
      }

      function renderPresetChips() {
        const samples = getCurrentSamples();
        const wrap = document.getElementById("preset-chips");
        if (!wrap) return;
        wrap.innerHTML = samples.map((s, idx) => `
          <button type="button" class="chip ${idx === 0 ? "active" : ""}" data-idx="${idx}">${s.written} → [${s.pron}]</button>
        `).join("");

        wrap.querySelectorAll(".chip").forEach(btn => {
          btn.addEventListener("click", () => {
            wrap.querySelectorAll(".chip").forEach(b => b.classList.remove("active"));
            btn.classList.add("active");
            applySample(samples[Number(btn.dataset.idx)]);
          });
        });
      }

      function renderExampleCatalog() {
        const grid = document.getElementById("example-catalog-grid");
        if (!grid) return;
        const pool = activeRuleId === "all"
          ? RULES.flatMap(r => r.samples)
          : getCurrentSamples();

        const unique = [];
        const seen = new Set();
        pool.forEach(item => {
          if (!seen.has(item.written)) {
            seen.add(item.written);
            unique.push(item);
          }
        });

        grid.innerHTML = unique.map(item => `
          <button type="button" class="ex-item-btn" data-word="${item.written}">
            <strong>${item.written} → [${item.pron}]</strong>
            <small>${item.type}</small>
          </button>
        `).join("");

        grid.querySelectorAll(".ex-item-btn").forEach(btn => {
          btn.addEventListener("click", () => {
            const w = btn.dataset.word;
            if (CUSTOM_DICT[w]) {
              applySample({ written: w, ...CUSTOM_DICT[w] });
            }
          });
        });
      }

      function applySample(sample) {
        if (!sample) return;
        document.getElementById("custom-word").value = sample.written;
        document.getElementById("out-written").textContent = sample.written;
        document.getElementById("out-pron").textContent = `[${sample.pron}]`;
        document.getElementById("change-steps").innerHTML = `
          <div class="step-card">
            <span class="badge blue">${sample.type}</span>
            <p style="margin:6px 0 0;">${sample.desc}</p>
          </div>
        `;
      }

      document.getElementById("analyze-btn").addEventListener("click", () => {
        const word = document.getElementById("custom-word").value.trim();
        if (!word) return;
        if (CUSTOM_DICT[word]) {
          applySample({ written: word, ...CUSTOM_DICT[word] });
        } else {
          document.getElementById("out-written").textContent = word;
          document.getElementById("out-pron").textContent = `[${word}]`;
          document.getElementById("change-steps").innerHTML = `
            <div class="step-card">
              <span class="badge amber">직접 입력 단어</span>
              <p style="margin:6px 0 0;">등록된 예시 외 단어입니다. 음절 끝소리(ㄱ,ㄴ,ㄷ,ㄹ,ㅁ,ㅂ,ㅇ)와 뒤따르는 자음·모음의 조음 위치/방법을 비교해 교체·탈락·첨가·축약 여부를 따져 보세요.</p>
            </div>
          `;
        }
      });

      document.getElementById("mode-blank-cons").addEventListener("click", () => switchBlankMode("cons"));
      document.getElementById("mode-blank-vowel").addEventListener("click", () => switchBlankMode("vowel"));
      document.getElementById("btn-check-blanks").addEventListener("click", checkBlanks);
      document.getElementById("btn-show-answers").addEventListener("click", showBlankAnswers);
      document.getElementById("btn-clear-blanks").addEventListener("click", clearBlanks);

      let qIndex = 0;
      let score = 0;
      let answered = false;

      function renderQuiz() {
        answered = false;
        const item = QUIZ[qIndex];
        document.getElementById("quiz-progress").textContent = `문제 ${qIndex + 1} / ${QUIZ.length}`;
        document.getElementById("quiz-score").textContent = `점수: ${score}점`;
        document.getElementById("quiz-question").textContent = item.q;
        document.getElementById("quiz-feedback").className = "feedback";
        document.getElementById("quiz-feedback").textContent = "";
        document.getElementById("quiz-next").style.display = "none";

        const optsEl = document.getElementById("quiz-options");
        optsEl.innerHTML = item.options.map((opt, i) => `
          <button type="button" class="quiz-option" data-opt="${i}">${i + 1}. ${opt}</button>
        `).join("");

        optsEl.querySelectorAll(".quiz-option").forEach(btn => {
          btn.addEventListener("click", () => handleAnswer(Number(btn.dataset.opt)));
        });
      }

      function handleAnswer(choice) {
        if (answered) return;
        answered = true;
        const item = QUIZ[qIndex];
        const buttons = document.querySelectorAll(".quiz-option");
        buttons.forEach(b => b.disabled = true);

        const fb = document.getElementById("quiz-feedback");
        if (choice === item.ans) {
          score += Math.round(100 / QUIZ.length);
          buttons[choice].classList.add("correct");
          fb.className = "feedback show ok";
          fb.textContent = `정답입니다! ${item.exp}`;
        } else {
          buttons[choice].classList.add("wrong");
          buttons[item.ans].classList.add("correct");
          fb.className = "feedback show no";
          fb.textContent = `아쉽네요. ${item.exp}`;
        }

        document.getElementById("quiz-score").textContent = `점수: ${score}점`;
        document.getElementById("quiz-next").style.display = qIndex < QUIZ.length - 1 ? "inline-block" : "none";
      }

      document.getElementById("quiz-next").addEventListener("click", () => {
        if (qIndex < QUIZ.length - 1) {
          qIndex++;
          renderQuiz();
        }
      });

      document.getElementById("quiz-reset").addEventListener("click", () => {
        qIndex = 0;
        score = 0;
        renderQuiz();
      });

      function initStudio() {
        renderConsonantTable();
        renderVowelSystem();
        renderBlankTables();
        window.selectConsonant("ㄱ");
        renderRuleChips();
        renderPresetChips();
        renderExampleCatalog();
        applySample(getCurrentSamples()[0]);
        renderQuiz();
      }

      if (document.readyState === "loading") {
        document.addEventListener("DOMContentLoaded", initStudio);
      } else {
        initStudio();
      }
    })();
  </script>
</body>
</html>

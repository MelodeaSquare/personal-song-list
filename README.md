<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Personal Song List — MELODEA SQUARE</title>
  <meta name="description" content="音楽で、自分の気持ちに寄り添う。MELODEA SQUAREのパーソナルソングリスト。" />
  <meta name="theme-color" content="#f3f0e9" />
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,600;0,700;1,600&family=Noto+Sans+JP:wght@400;500;600;700&family=Noto+Serif+JP:wght@500;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap"
    rel="stylesheet"
  />
  <style>
    :root {
      --charcoal: #2B2B2B;
      --turquoise: #00AF91;
      --orange: #FB7E41;
      --yellow: #FFC648;
      --white: #FFFFFF;
      --offwhite: #F9F9F9;
      --hairline: #E2E2E2;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html,
    body {
      margin: 0;
      padding: 0;
      background-color: var(--offwhite);
      color: var(--charcoal);
      font-family: 'Plus Jakarta Sans', 'Noto Sans JP', -apple-system, BlinkMacSystemFont, sans-serif;
      line-height: 1.75;
      overflow-x: hidden;
      -webkit-font-smoothing: antialiased;
    }

    .font-editorial {
      font-family: 'Cormorant Garamond', 'Noto Serif JP', Georgia, serif;
    }

    /* Natural mobile wrapping for Japanese and English without mid-word breaks */
    .jp-natural {
      word-break: normal;
      overflow-wrap: anywhere;
      line-break: strict;
    }

    /* Boutique underline & hairline inputs using strictly #2B2B2B, #00AF91, #FFFFFF */
    .lounge-input {
      width: 100%;
      background-color: transparent;
      color: var(--charcoal);
      border: none;
      border-bottom: 1.5px solid #2B2B2B;
      border-radius: 0;
      padding: 9px 2px;
      font-size: 15px;
      font-weight: 500;
      letter-spacing: 0.01em;
      transition: border-color 0.18s ease, background-color 0.18s ease;
    }

    .lounge-input::placeholder {
      color: #8C8C8C;
      font-size: 13px;
      font-weight: 400;
    }

    .lounge-input:focus {
      outline: none;
      border-bottom-color: var(--turquoise);
      background-color: #FFFFFF;
    }

    .lounge-textarea {
      width: 100%;
      background-color: var(--white);
      color: var(--charcoal);
      border: 1px solid #2B2B2B;
      border-radius: 6px;
      padding: 13px 14px;
      font-size: 14.5px;
      font-weight: 500;
      line-height: 1.7;
      transition: border-color 0.18s ease;
    }

    .lounge-textarea::placeholder {
      color: #8C8C8C;
      font-size: 13px;
      font-weight: 400;
    }

    .lounge-textarea:focus {
      outline: none;
      border-color: var(--turquoise);
    }

    /* Toast notification */
    #toastBanner {
      position: fixed;
      left: 50%;
      bottom: 24px;
      transform: translateX(-50%) translateY(24px);
      opacity: 0;
      pointer-events: none;
      z-index: 60;
      transition: transform 0.22s ease, opacity 0.22s ease;
      max-width: calc(100vw - 32px);
    }

    #toastBanner.show {
      transform: translateX(-50%) translateY(0);
      opacity: 1;
    }
  </style>

  <style id="soho-brooklyn-redesign">
    :root {
      --charcoal: #252522;
      --turquoise: #078d78;
      --orange: #c96543;
      --yellow: #e7b84e;
      --white: #fffefa;
      --offwhite: #f3f0e9;
      --hairline: #d8d1c5;
      --ink-soft: #666158;
      --paper: #f8f6f0;
      --serif: "Cormorant Garamond", "Noto Serif JP", Georgia, serif;
      --sans: "Plus Jakarta Sans", "Noto Sans JP", sans-serif;
    }

    html, body {
      background: var(--offwhite) !important;
      color: var(--charcoal) !important;
      font-family: var(--sans);
    }
    body { background-image: linear-gradient(90deg, rgba(37,37,34,.018) 1px, transparent 1px); background-size: 36px 36px; }
    main.max-w-xl {
      width: min(100% - 40px, 820px) !important;
      max-width: 820px !important;
      padding: 28px 0 88px !important;
    }
    main > header {
      min-height: 58px;
      border-bottom: 1px solid var(--charcoal) !important;
      padding-bottom: 16px !important;
    }
    main > header > div:first-child { gap: 13px; }
    main > header > div:first-child > span:last-child {
      letter-spacing: .28em !important;
      font-size: 11px !important;
    }
    main > header [role="group"] {
      border-color: var(--hairline) !important;
      background: var(--paper) !important;
      padding: 3px !important;
    }
    #btnLangJa, #btnLangEn { min-width: 42px; padding: 7px 12px !important; }
    main > section:first-of-type {
      padding: 72px 7% 48px !important;
      border-bottom: 1px solid var(--charcoal) !important;
      position: relative;
    }

    }
    main > section:first-of-type h1 {
      font-family: var(--serif) !important;
      font-size: clamp(54px, 8.5vw, 86px) !important;
      line-height: .91 !important;
      font-weight: 600 !important;
      letter-spacing: -.045em !important;
      max-width: 760px;
      margin-inline: auto;
    }
    #uiDynamicSubtitle {
      margin-top: 24px !important;
      font-family: "Noto Serif JP", serif;
      font-size: 15px !important;
      font-weight: 600 !important;
      letter-spacing: .12em !important;
    }
    #uiTagline {
      font-size: 9px !important;
      letter-spacing: .18em !important;
    }
    #uiIntroDesc {
      max-width: 590px;
      margin: 44px auto 0 !important;
      color: #49463f !important;
      font-size: 14px !important;
      line-height: 2.15 !important;
      text-align: center !important;
    }
    main > section:first-of-type > div:last-child {
      max-width: 590px;
      margin: 28px auto 0 !important;
      padding-top: 18px !important;
      border-top: 1px solid var(--hairline) !important;
    }
    main > section:not(:first-of-type) {
      padding-top: 44px !important;
      padding-bottom: 44px !important;
      border-color: var(--hairline) !important;
    }
    main > section h2, #uiPreviewSectionTitle {
      font-size: 10px !important;
      letter-spacing: .2em !important;
      font-weight: 800 !important;
    }
    #uiFilledCounter {
      background: #e9dfc9 !important;
      color: var(--charcoal) !important;
      border-radius: 2px !important;
      padding: 5px 10px !important;
      letter-spacing: .04em !important;
    }
    #inputNickname, .lounge-input {
      border-bottom: 1px solid #817b70 !important;
      padding: 13px 3px !important;
      font-size: 15px !important;
    }
    .lounge-input:focus, #inputNickname:focus { border-bottom: 2px solid var(--turquoise) !important; background: rgba(255,254,250,.7) !important; }
    #questionsList > div {
      padding: 27px 0 !important;
      display: grid;
      grid-template-columns: minmax(180px, .85fr) minmax(0, 1.15fr);
      gap: 22px;
      align-items: start;
    }
    #questionsList > div:first-child { padding-top: 8px !important; }
    #questionsList > div:last-child { padding-bottom: 8px !important; }
    #questionsList > div > div:first-child { align-items: flex-start !important; gap: 12px !important; }
    #questionsList > div > div:first-child > span {
      display: inline-flex !important;
      align-items: flex-start !important;
      justify-content: flex-start !important;
      flex: 0 0 36px;
      width: 36px;
      min-width: 36px;
      height: 31px;
      padding: 0 10px 0 0 !important;
      margin-top: -2px;
      border: 0 !important;
      border-right: 1px solid #c9bfb0 !important;
      border-radius: 0 !important;
      background: transparent !important;
      color: #a65e48 !important;
      font-family: "Cormorant Garamond", "Noto Serif JP", Georgia, serif !important;
      font-size: 25px !important;
      font-weight: 600 !important;
      line-height: 1 !important;
      letter-spacing: -.055em !important;
      font-variant-numeric: oldstyle-nums;
    }
    #questionsList > div > div:first-child > p {
      font-family: "Noto Serif JP", serif;
      font-size: 13px !important;
      line-height: 1.85 !important;
    }
    #questionsList > div > div:last-child { padding-left: 0 !important; }
    .lounge-input::placeholder { color: #999287 !important; }
    .lounge-textarea {
      background: var(--paper) !important;
      border: 1px solid #c9c1b4 !important;
      border-radius: 0 !important;
      padding: 17px 18px !important;
      line-height: 1.9 !important;
    }
    .lounge-textarea:focus { border-color: var(--turquoise) !important; }
    #reflectionCharCount { color: var(--ink-soft) !important; }
    #previewSection { padding-top: 48px !important; }
    #btnFormatPost, #btnFormatStory {
      border-radius: 0 !important;
      min-height: 68px;
      letter-spacing: .025em;
    }
    #btnCreateImage {
      border-radius: 0 !important;
      min-height: 58px;
      background: var(--charcoal) !important;
      color: var(--white) !important;
      border-color: var(--charcoal) !important;
      letter-spacing: .16em !important;
    }
    #btnCreateImage:hover { background: #a65e48 !important; border-color: #a65e48 !important; }
    #previewSection > div:has(> #previewFrame) {
      background: #e9e4d9 !important;
      border: 1px solid var(--hairline) !important;
      border-radius: 0 !important;
      padding: clamp(18px, 4vw, 34px) !important;
    }
    #previewFrame {
      border: 1px solid #bcb4a7 !important;
      box-shadow: 0 14px 38px rgba(37,37,34,.12);
    }
    #saveGuideCard { border-color: var(--hairline) !important; }

    #saveGuideCard li > span:first-child {
      width: 22px !important;
      height: 24px !important;
      min-width: 22px !important;
      margin-top: 0 !important;
      border-radius: 0 !important;
      background: transparent !important;
      color: #a65e48 !important;
      font-family: "Cormorant Garamond", "Noto Serif JP", Georgia, serif !important;
      font-size: 21px !important;
      font-weight: 600 !important;
      line-height: 1 !important;
    }
    #saveGuideCard button {
      border-radius: 0 !important;
      min-height: 48px;
      letter-spacing: .035em;
    }
    #btnDownloadPng { background: var(--charcoal) !important; border-color: var(--charcoal) !important; }
    #btnSharePng { background: #a65e48 !important; border-color: #a65e48 !important; }
    #btnCopyCaption, #btnCopyHandle, #btnCopyTag {
      border-radius: 0 !important;
      min-height: 40px;
    }
    main > footer {
      margin-top: 72px !important;
      padding-top: 24px !important;
      border-color: var(--charcoal) !important;
    }
    main > footer p:first-child { letter-spacing: .3em !important; }
    #toastBanner { border-radius: 0 !important; box-shadow: 0 8px 30px rgba(0,0,0,.2) !important; }
    button { transition: background-color .18s ease, color .18s ease, border-color .18s ease, transform .18s ease !important; }
    button:focus-visible, input:focus-visible, textarea:focus-visible {
      outline: 2px solid var(--turquoise) !important;
      outline-offset: 3px !important;
    }

    @media (max-width: 640px) {
      main.max-w-xl { width: min(100% - 32px, 540px) !important; padding-top: 18px !important; }
      main > section:first-of-type { padding: 52px 2px 34px !important; }
      main > section:first-of-type:before { font-size: 8px; letter-spacing: .16em; margin-bottom: 20px; }
      main > section:first-of-type h1 { font-size: clamp(46px, 13vw, 66px) !important; }
      #uiDynamicSubtitle { font-size: 13px !important; }
      #uiIntroDesc { margin-top: 32px !important; text-align: left !important; font-size: 13px !important; }
      main > section:not(:first-of-type) { padding-top: 32px !important; padding-bottom: 32px !important; }
      #questionsList > div {
        grid-template-columns: 1fr;
        gap: 10px;
        padding: 21px 0 !important;
      }
      #questionsList > div > div:last-child { padding-left: 48px !important; }
      #questionsList > div > div:first-child > p { font-size: 13px !important; }
      #previewSection > div:has(> #previewFrame) { padding: 14px !important; }
      #saveGuideCard > div:first-of-type { grid-template-columns: 1fr; }
      main > footer { margin-top: 52px !important; }
    }
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { scroll-behavior: auto !important; transition-duration: .01ms !important; animation-duration: .01ms !important; }
    }
  </style>

</head>
<body class="bg-[#F9F9F9] text-[#2B2B2B] min-h-screen">
  <!-- Original four-color brand line, retained only at the very top -->
  <div class="w-full h-[4px] flex" aria-hidden="true">
    <span class="flex-1 bg-[#2B2B2B]"></span>
    <span class="flex-1 bg-[#00AF91]"></span>
    <span class="flex-1 bg-[#FB7E41]"></span>
    <span class="flex-1 bg-[#FFC648]"></span>
  </div>

  <main class="max-w-xl mx-auto px-5 sm:px-7 pt-6 pb-20">
    <!-- Top Masthead & JA/EN Switcher -->
    <header class="flex items-center justify-between gap-3 pb-4 border-b border-[#2B2B2B]">
      <div class="flex items-center gap-2.5 min-w-0">
        <span class="inline-flex items-center shrink-0" aria-hidden="true">
          <span class="w-2.5 h-2.5 rounded-full bg-[#a65e48]"></span>
        </span>
        <span class="font-extrabold tracking-[0.24em] text-[11px] sm:text-xs uppercase text-[#2B2B2B] truncate">
          MELODEA SQUARE
        </span>
      </div>

      <div class="inline-flex border border-[#2B2B2B] rounded-full bg-white p-0.5 shrink-0" role="group" aria-label="Language Switcher">
        <button
          type="button"
          id="btnLangJa"
          class="px-3 py-1 rounded-full text-[11px] font-bold tracking-wider bg-[#2B2B2B] text-white transition cursor-pointer"
        >
          JA
        </button>
        <button
          type="button"
          id="btnLangEn"
          class="px-3 py-1 rounded-full text-[11px] font-bold tracking-wider text-[#2B2B2B] bg-transparent transition cursor-pointer"
        >
          EN
        </button>
      </div>
    </header>

    <!-- Editorial Title + Borderless Intro + Borderless Privacy Note -->
    <section class="pt-9 pb-8 border-b border-[#2B2B2B]">
      <div class="text-center">
        <h1 class="font-editorial text-[40px] sm:text-[52px] font-semibold tracking-[-0.015em] text-[#2B2B2B] leading-[1.04]">
          My Personal Song List
        </h1>
        <p id="uiDynamicSubtitle" class="mt-3 text-base sm:text-lg font-bold tracking-[0.04em] text-[#2B2B2B]">
          わたしのパーソナルソングリスト
        </p>

        <div class="mt-4 inline-flex items-center gap-2">
          <span class="w-5 h-[1.5px] bg-[#FB7E41]"></span>
          <span id="uiTagline" class="text-xs font-bold tracking-[0.12em] uppercase text-[#2B2B2B]">
            音楽で、自分の気持ちに寄り添う
          </span>
          <span class="w-5 h-[1.5px] bg-[#FFC648]"></span>
        </div>
      </div>

      <!-- Borderless Editorial Lead Copy -->
      <p id="uiIntroDesc" class="jp-natural mt-7 text-left text-[13.5px] sm:text-[14px] text-[#2B2B2B] leading-[1.9]">
        音楽は、私たちの気分や気持ちに<wbr>さまざまな影響を与えてくれます。<br class="sm:hidden" />「こんなとき、どんな音楽を聴きたいかな？」と<wbr>考えながら、自由に書いてみましょう。
      </p>

      <!-- Borderless Privacy Note -->
      <div class="mt-5 pt-4 border-t border-[#E2E2E2] text-left">
        <p class="jp-natural text-[11.5px] font-bold tracking-[0.04em] text-[#2B2B2B] flex items-center gap-2">
          <span class="inline-block w-2 h-2 rounded-full bg-[#00AF91] shrink-0"></span>
          <span id="uiPrivacyTitle">ログイン・アプリ不要／<wbr>ブラウザ内のみで完結</span>
        </p>
        <p id="uiPrivacyBody" class="jp-natural mt-1 text-[11.5px] text-[#555555] leading-[1.8] pl-4">
          入力内容は外部サーバーへ<wbr>送信・保存されません。<br class="sm:hidden" />ページを閉じたり再読み込みしたりすると、<wbr>入力中のデータは消去されます。
        </p>
      </div>
    </section>

    <!-- Section 01: Curator (Auto Date) -->
    <section aria-labelledby="secProfileTitle" class="py-8 border-b border-[#2B2B2B]">
      <div class="flex items-baseline justify-between gap-2 mb-5">
        <h2 id="secProfileTitle" class="text-[11px] font-extrabold tracking-[0.22em] uppercase text-[#2B2B2B]">
          01 / CURATOR
        </h2>
        <span id="uiFilledCounter" class="text-[11px] font-bold tracking-wider px-2.5 py-0.5 rounded-full bg-[#FFC648] text-[#2B2B2B]">
          入力済み: 0項目
        </span>
      </div>

      <div>
        <label id="labelNickname" for="inputNickname" class="block text-[11px] font-bold tracking-[0.08em] uppercase text-[#2B2B2B] mb-1">
          お名前・ニックネーム
        </label>
        <input
          type="text"
          id="inputNickname"
          maxlength="32"
          autocomplete="off"
          class="lounge-input"
        />
      </div>
    </section>

    <!-- Section 02: 8 Prompts -->
    <section aria-labelledby="secQuestionsTitle" class="py-8 border-b border-[#2B2B2B]">
      <div class="flex flex-wrap items-baseline justify-between gap-2 mb-6">
        <h2 id="secQuestionsTitle" class="text-[11px] font-extrabold tracking-[0.22em] uppercase text-[#2B2B2B]">
          02 / 8 TRACKS · MOOD &amp; SCENE
        </h2>
        <span id="uiAutoSkipNote" class="text-[11px] font-medium text-[#555555]">
          未入力の項目は画像に表示されません
        </span>
      </div>

      <div id="questionsList" class="divide-y divide-[#E2E2E2]"></div>
    </section>

    <!-- Section 03: Meaning of Music -->
    <section aria-labelledby="secReflectionTitle" class="py-8 border-b border-[#2B2B2B]">
      <div class="flex items-baseline justify-between gap-2 mb-3">
        <label id="secReflectionTitle" for="inputReflection" class="text-sm font-bold tracking-[0.03em] text-[#2B2B2B]">
          ♪ 私にとって音楽はどんな存在？
        </label>
        <span id="reflectionCharCount" class="text-[11px] font-bold tracking-wider text-[#555555]">0 / 220</span>
      </div>
      <textarea
        id="inputReflection"
        rows="3"
        maxlength="220"
        class="lounge-textarea resize-y"
      ></textarea>
      <p id="uiClosingWord" class="jp-natural mt-4 text-center text-xs font-medium text-[#555555] leading-[1.75]">
        正解はありません。<wbr>自分だけの音楽リストを作ってみましょう。
      </p>
    </section>

    <!-- Section 04: Instagram Format Selector & PNG Export -->
    <section id="previewSection" class="pt-8">
      <div class="flex items-baseline justify-between gap-2 mb-4">
        <h2 id="uiPreviewSectionTitle" class="text-[11px] font-extrabold tracking-[0.22em] uppercase text-[#2B2B2B]">
          03 / EDITION FORMAT &amp; EXPORT
        </h2>
        <span id="uiPreviewDimBadge" class="text-[11px] font-bold tracking-wider text-[#00AF91]">
          1080 × 1080 px
        </span>
      </div>

      <!-- Format Toggle: Compact Feed Post (Auto-fit) vs Instagram Stories (1080x1920) -->
      <div class="grid grid-cols-2 gap-3 mb-4" role="group" aria-label="Instagram Format Selector">
        <button
          type="button"
          id="btnFormatPost"
          class="py-3 px-3 rounded-md border border-[#2B2B2B] bg-[#2B2B2B] text-white font-bold text-xs tracking-wide transition cursor-pointer flex flex-col items-center"
        >
          <span id="uiFormatPostLabel">Instagram 投稿（バランス最適化）</span>
          <span id="uiFormatPostSub" class="text-[10px] font-medium opacity-80 mt-0.5">内容に合わせて自動調整</span>
        </button>
        <button
          type="button"
          id="btnFormatStory"
          class="py-3 px-3 rounded-md border border-[#2B2B2B] bg-white text-[#2B2B2B] font-bold text-xs tracking-wide transition cursor-pointer flex flex-col items-center"
        >
          <span id="uiFormatStoryLabel">Instagram ストーリーズ</span>
          <span class="text-[10px] font-medium opacity-75 mt-0.5">1080 × 1920 (9:16)</span>
        </button>
      </div>

      <!-- Generate Image Action -->
      <button
        type="button"
        id="btnCreateImage"
        class="w-full py-3.5 px-5 rounded-md border border-[#2B2B2B] bg-[#FFC648] hover:bg-[#F5B832] active:scale-[0.99] text-[#2B2B2B] font-extrabold text-xs sm:text-sm tracking-[0.1em] uppercase transition cursor-pointer flex items-center justify-center gap-2 mb-6"
      >
        <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z" />
        </svg>
        <span id="uiCreateImageBtnText">保存用画像を作成</span>
      </button>

      <!-- PNG Preview Stage -->
      <div class="bg-white border border-[#2B2B2B] rounded-lg p-4 sm:p-6">
        <div id="previewFrame" class="w-full max-w-[380px] mx-auto overflow-hidden border border-[#2B2B2B] bg-[#F9F9F9]">
          <img
            id="previewImg"
            alt="My Personal Song List Preview"
            class="w-full h-auto block select-none"
          />
        </div>
      </div>

      <!-- Export & Instagram Sharing Guide -->
      <div id="saveGuideCard" class="mt-6 pt-6 border-t border-[#2B2B2B] space-y-5">
        <h3 id="uiSaveGuideHeading" class="text-xs font-extrabold tracking-[0.14em] uppercase text-[#2B2B2B]">
          PNG画像の保存とInstagramへの投稿方法
        </h3>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <button
            type="button"
            id="btnDownloadPng"
            class="w-full py-3.5 px-4 rounded-md border border-[#2B2B2B] bg-[#2B2B2B] hover:bg-[#1A1A1A] active:scale-[0.99] text-white font-bold text-xs tracking-wider transition cursor-pointer flex items-center justify-center gap-2"
          >
            <svg class="w-4 h-4 text-[#FFC648] shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4" />
            </svg>
            <span id="uiDownloadBtnText">PNG画像を保存する</span>
          </button>

          <button
            type="button"
            id="btnSharePng"
            class="w-full py-3.5 px-4 rounded-md border border-[#2B2B2B] bg-[#00AF91] hover:bg-[#00997F] active:scale-[0.99] text-white font-bold text-xs tracking-wider transition cursor-pointer flex items-center justify-center gap-2"
          >
            <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M8.684 13.342C8.886 12.938 9 12.482 9 12c0-.482-.114-.938-.316-1.342m0 2.684a3 3 0 110-2.684m0 2.684l6.632 3.316m-6.632-6l6.632-3.316m0 0a3 3 0 105.367-2.684 3 3 0 00-5.367 2.684zm0 9.316a3 3 0 105.368 2.684 3 3 0 00-5.368-2.684z" />
            </svg>
            <span id="uiShareBtnText">共有・写真に保存</span>
          </button>
        </div>

        <p id="uiSaveTip" class="jp-natural text-xs text-[#555555] leading-[1.8]">
          スマホのブラウザでは、上のプレビュー画像を<wbr><strong>長押し →「写真に保存」</strong>でも保存できます。
        </p>

        <!-- Instagram Guide -->
        <div class="pt-4 border-t border-[#E2E2E2]">
          <p id="uiInstagramGuideTitle" class="text-[11px] font-extrabold tracking-[0.2em] uppercase text-[#2B2B2B] mb-3">
            INSTAGRAM POST &amp; STORIES GUIDE
          </p>
          <ol id="uiInstagramSteps" class="jp-natural space-y-2.5 text-xs sm:text-[13px] text-[#2B2B2B] leading-[1.75]">
            <li class="flex items-start gap-2.5">
              <span class="w-5 h-5 rounded-full bg-[#2B2B2B] text-white font-bold text-[11px] flex items-center justify-center shrink-0 mt-0.5">1</span>
              <span>保存したPNG画像を<wbr>スマホの写真フォルダから選びます。</span>
            </li>
            <li class="flex items-start gap-2.5">
              <span class="w-5 h-5 rounded-full bg-[#00AF91] text-white font-bold text-[11px] flex items-center justify-center shrink-0 mt-0.5">2</span>
              <span>Instagramの<strong>投稿</strong>または<strong>ストーリーズ</strong>で<wbr>画像を選択します。</span>
            </li>
            <li class="flex items-start gap-2.5">
              <span class="w-5 h-5 rounded-full bg-[#FB7E41] text-white font-bold text-[11px] flex items-center justify-center shrink-0 mt-0.5">3</span>
              <span><strong>@melodeasquare_mt_himeji</strong> を<wbr>タグ付けして投稿しましょう！</span>
            </li>
          </ol>

          <div class="mt-4 flex flex-wrap gap-2.5">
            <button
              type="button"
              id="btnCopyCaption"
              class="px-3.5 py-2 rounded-md border border-[#2B2B2B] bg-[#2B2B2B] hover:bg-[#00AF91] text-white font-bold text-xs transition cursor-pointer"
            >
              <span id="uiCopyCaptionText">投稿用キャプションをコピー</span>
            </button>
            <button
              type="button"
              id="btnCopyHandle"
              class="px-3.5 py-2 rounded-md border border-[#2B2B2B] bg-white hover:bg-[#FFC648] text-[#2B2B2B] font-bold text-xs transition cursor-pointer"
            >
              <span id="uiCopyHandleText">@melodeasquare_mt_himeji をコピー</span>
            </button>
            <button
              type="button"
              id="btnCopyTag"
              class="px-3.5 py-2 rounded-md border border-[#2B2B2B] bg-white hover:bg-[#FFC648] text-[#2B2B2B] font-bold text-xs transition cursor-pointer"
            >
              <span id="uiCopyTagText">#MELODEASQUARE をコピー</span>
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- Editorial Colophon Footer -->
    <footer class="mt-14 pt-6 border-t border-[#2B2B2B] text-center space-y-1.5">
      <p class="font-extrabold tracking-[0.26em] text-xs uppercase text-[#2B2B2B]">
        MELODEA SQUARE
      </p>
      <p class="text-xs font-bold tracking-wider text-[#00AF91]">@melodeasquare_mt_himeji</p>
      <p id="uiFooterPrivacy" class="text-[11px] text-[#555555]">
        すべての処理はお使いのブラウザ内で完結します。
      </p>
    </footer>
  </main>

  <!-- Offscreen Canvas for High-Resolution PNG Generation -->
  <canvas id="songListCanvas" width="1080" height="1350" class="hidden"></canvas>

  <!-- Toast Banner -->
  <div
    id="toastBanner"
    role="status"
    aria-live="polite"
    class="px-4 py-2.5 rounded-md border border-[#2B2B2B] bg-[#2B2B2B] text-white text-xs sm:text-sm font-bold shadow-lg"
  >
    <span id="toastMessage"></span>
  </div>

  <script>
    (function () {
      'use strict';

      // 8 Mood & Situation Prompts
      const PROMPTS = [
        {
          id: 1,
          num: '01',
          accent: '#00AF91',
          jaLabelHtml: '気分を上げたいとき・<wbr>元気になりたいとき',
          jaShort: '気分を上げたいとき・元気になりたいとき',
          enLabelHtml: 'When you want to lift your mood <wbr>or feel energized',
          enShort: 'Lift mood / Energized',
          isOther: false
        },
        {
          id: 2,
          num: '02',
          accent: '#FB7E41',
          jaLabelHtml: '落ち込んだとき・<wbr>悲しいとき',
          jaShort: '落ち込んだとき・悲しいとき',
          enLabelHtml: 'When you feel down <wbr>or sad',
          enShort: 'Feeling down / Sad',
          isOther: false
        },
        {
          id: 3,
          num: '03',
          accent: '#FFC648',
          jaLabelHtml: 'イライラしたとき・<wbr>ストレスを感じたとき',
          jaShort: 'イライラしたとき・ストレスを感じたとき',
          enLabelHtml: 'When you feel irritated <wbr>or stressed',
          enShort: 'Irritated / Stressed',
          isOther: false
        },
        {
          id: 4,
          num: '04',
          accent: '#00AF91',
          jaLabelHtml: '不安や緊張を<wbr>感じたとき',
          jaShort: '不安や緊張を感じたとき',
          enLabelHtml: 'When you feel anxious <wbr>or nervous',
          enShort: 'Anxious / Nervous',
          isOther: false
        },
        {
          id: 5,
          num: '05',
          accent: '#FB7E41',
          jaLabelHtml: '疲れたとき・<wbr>ゆっくり休みたいとき',
          jaShort: '疲れたとき・ゆっくり休みたいとき',
          enLabelHtml: 'When you feel tired <wbr>or want to rest slowly',
          enShort: 'Tired / Resting slowly',
          isOther: false
        },
        {
          id: 6,
          num: '06',
          accent: '#FFC648',
          jaLabelHtml: '集中したいとき・<wbr>頑張りたいとき',
          jaShort: '集中したいとき・頑張りたいとき',
          enLabelHtml: 'When you want to focus <wbr>or push through',
          enShort: 'Focus / Push through',
          isOther: false
        },
        {
          id: 7,
          num: '07',
          accent: '#00AF91',
          jaLabelHtml: '懐かしい気持ちになりたいとき・<wbr>思い出に浸りたいとき',
          jaShort: '懐かしい気持ちになりたいとき・思い出に浸りたいとき',
          enLabelHtml: 'When you want to feel nostalgic <wbr>or reminisce',
          enShort: 'Nostalgic / Reminisce',
          isOther: false
        },
        {
          id: 8,
          num: '08',
          accent: '#FB7E41',
          jaLabelHtml: 'その他<wbr>（自由に書いてみましょう！）',
          jaShort: 'その他',
          enLabelHtml: 'Other <wbr>(Write freely!)',
          enShort: 'Other',
          isOther: true
        }
      ];

      // JA / EN Dictionary
      const I18N = {
        ja: {
          htmlLang: 'ja',
          tagline: '音楽で、自分の気持ちに寄り添う',
          introDescHtml:
            '音楽は、私たちの気分や気持ちに<wbr>さまざまな影響を与えてくれます。<br class="sm:hidden" />「こんなとき、どんな音楽を聴きたいかな？」と<wbr>考えながら、自由に書いてみましょう。',
          privacyTitleHtml: 'ログイン・アプリ不要／<wbr>ブラウザ内のみで完結',
          privacyBodyHtml:
            '入力内容は外部サーバーへ<wbr>送信・保存されません。<br class="sm:hidden" />ページを閉じたり再読み込みしたりすると、<wbr>入力中のデータは消去されます。',
          secProfileTitle: 'THE CURATOR',
          labelNickname: 'お名前・ニックネーム',
          placeholderNickname: 'ニックネームを入力',
          secQuestionsTitle: '8 TRACKS · MOOD & SCENE',
          autoSkipNote: '未入力の項目は画像に表示されません',
          labelSong: '聴きたい曲・アーティスト',
          placeholderSong: '曲名・アーティスト名を入力',
          labelScene: 'どんな場面？',
          placeholderScene: 'どんな場面か入力',
          secReflectionTitle: '♪ 私にとって音楽はどんな存在？',
          placeholderReflection: '自由に書いてみましょう',
          closingWordHtml: '正解はありません。<wbr>自分だけの音楽リストを作ってみましょう。',
          previewSectionTitle: 'YOUR EDITION · FORMAT & EXPORT',
          formatPostLabel: 'Instagram 投稿（バランス最適化）',
          formatPostSub: '内容に合わせて自動調整',
          formatStoryLabel: 'Instagram ストーリーズ',
          createImageBtn: '保存用画像を作成',
          saveGuideHeading: 'PNG画像の保存とInstagramへの投稿方法',
          downloadBtn: 'PNG画像を保存する',
          shareBtn: '共有・写真に保存',
          saveTipHtml:
            'スマホのブラウザでは、上のプレビュー画像を<wbr><strong>長押し →「写真に保存」</strong>でも保存できます。',
          instagramGuideTitle: 'INSTAGRAM POST & STORIES GUIDE',
          instagramStepsHtml: `
            <li class="flex items-start gap-2.5">
              <span class="w-5 h-5 rounded-full bg-[#2B2B2B] text-white font-bold text-[11px] flex items-center justify-center shrink-0 mt-0.5">1</span>
              <span>保存したPNG画像を<wbr>スマホの写真フォルダから選びます。</span>
            </li>
            <li class="flex items-start gap-2.5">
              <span class="w-5 h-5 rounded-full bg-[#00AF91] text-white font-bold text-[11px] flex items-center justify-center shrink-0 mt-0.5">2</span>
              <span>Instagramの<strong>投稿</strong>または<strong>ストーリーズ</strong>で<wbr>画像を選択します。</span>
            </li>
            <li class="flex items-start gap-2.5">
              <span class="w-5 h-5 rounded-full bg-[#FB7E41] text-white font-bold text-[11px] flex items-center justify-center shrink-0 mt-0.5">3</span>
              <span><strong>@melodeasquare_mt_himeji</strong> を<wbr>タグ付けして投稿しましょう！</span>
            </li>
          `,
          copyCaptionText: '投稿用キャプションをコピー',
          copyHandleText: '@melodeasquare_mt_himeji をコピー',
          copyTagText: '#MELODEASQUARE をコピー',
          footerPrivacy: 'すべての処理はお使いのブラウザ内で完結します。',
          filledCounter: (n) => `入力済み: ${n}項目`,
          listSubtitle: (name) =>
            name.trim() ? `${name.trim()}のパーソナルソングリスト` : 'わたしのパーソナルソングリスト',
          canvasReflectionTitle: (name) =>
            name.trim() ? `♪ ${name.trim()}にとっての音楽の存在` : '♪ わたしにとっての音楽の存在',
          canvasCaption: (name) => {
            const title = name.trim() ? `${name.trim()}のパーソナルソングリスト` : 'わたしのパーソナルソングリスト';
            return `${title}｜My Personal Song List\n\n#MELODEASQUARE #パーソナルソングリスト #音楽療法\n@melodeasquare_mt_himeji`;
          },
          canvasEmpty1: '入力した項目がここに表示されます',
          canvasEmpty2: '未入力の項目は表示されません',
          toastCreated: (w, h) => `${w}×${h}px のPNG画像を作成しました`,
          toastDownloaded: 'PNG画像を保存しました',
          toastCopied: (val) => `「${val}」をコピーしました`,
          toastCaptionCopied: '投稿用キャプションをコピーしました',
          toastLongPress: 'プレビュー画像を長押しして「写真に保存」をお試しください'
        },
        en: {
          htmlLang: 'en',
          tagline: 'Stay close to your feelings through music',
          introDescHtml:
            'Music shapes our moods and emotions in many ways.<br class="sm:hidden" /> Think about what you want to listen to in each moment and write freely.',
          privacyTitleHtml: 'No Login or App Needed · <wbr>Runs Only in Your Browser',
          privacyBodyHtml:
            'Nothing is sent to or stored on an external server. Closing or reloading the page clears your in-memory inputs.',
          secProfileTitle: 'THE CURATOR',
          labelNickname: 'Name / Nickname',
          placeholderNickname: 'Enter a nickname',
          secQuestionsTitle: '8 TRACKS · MOOD & SCENE',
          autoSkipNote: 'Blank items are omitted from the image',
          labelSong: 'Song / Artist to Listen To',
          placeholderSong: 'Enter song or artist',
          labelScene: 'Scene / Situation',
          placeholderScene: 'Enter the scene or situation',
          secReflectionTitle: '♪ What music means to me',
          placeholderReflection: 'Write your thoughts freely',
          closingWordHtml: 'There are no right or wrong answers. <wbr>Create your own personal song list.',
          previewSectionTitle: 'YOUR EDITION · FORMAT & EXPORT',
          formatPostLabel: 'Instagram Post (Auto-Fit)',
          formatPostSub: 'Compact ratio matched to entries',
          formatStoryLabel: 'Instagram Stories',
          createImageBtn: 'Create Image to Save',
          saveGuideHeading: 'How to Save & Post on Instagram',
          downloadBtn: 'Save PNG Image',
          shareBtn: 'Share / Save Photo',
          saveTipHtml:
            'On mobile browsers, you can also <strong>press and hold</strong> the preview image above and tap <strong>"Save to Photos"</strong>.',
          instagramGuideTitle: 'INSTAGRAM POST & STORIES GUIDE',
          instagramStepsHtml: `
            <li class="flex items-start gap-2.5">
              <span class="w-5 h-5 rounded-full bg-[#2B2B2B] text-white font-bold text-[11px] flex items-center justify-center shrink-0 mt-0.5">1</span>
              <span>Choose your saved PNG image from your photo library.</span>
            </li>
            <li class="flex items-start gap-2.5">
              <span class="w-5 h-5 rounded-full bg-[#00AF91] text-white font-bold text-[11px] flex items-center justify-center shrink-0 mt-0.5">2</span>
              <span>Select the image in an Instagram <strong>Feed Post</strong> or <strong>Story</strong>.</span>
            </li>
            <li class="flex items-start gap-2.5">
              <span class="w-5 h-5 rounded-full bg-[#FB7E41] text-white font-bold text-[11px] flex items-center justify-center shrink-0 mt-0.5">3</span>
              <span>Tag <strong>@melodeasquare_mt_himeji</strong> and share!</span>
            </li>
          `,
          copyCaptionText: 'Copy Post Caption',
          copyHandleText: 'Copy @melodeasquare_mt_himeji',
          copyTagText: 'Copy #MELODEASQUARE',
          footerPrivacy: 'All processing runs locally inside your browser.',
          filledCounter: (n) => `${n} filled`,
          listSubtitle: (name) =>
            name.trim() ? `${name.trim()}'s Personal Song List` : 'My Personal Song List',
          canvasReflectionTitle: (name) =>
            name.trim() ? `♪ What Music Means to ${name.trim()}` : '♪ What Music Means to Me',
          canvasCaption: (name) => {
            const title = name.trim() ? `${name.trim()}'s Personal Song List` : 'My Personal Song List';
            return `${title}\n\n#MELODEASQUARE #MyPersonalSongList #MusicTherapy\n@melodeasquare_mt_himeji`;
          },
          canvasEmpty1: 'Filled items appear here',
          canvasEmpty2: 'Blank items are omitted',
          toastCreated: (w, h) => `Created ${w}×${h}px PNG image`,
          toastDownloaded: 'Saved PNG image',
          toastCopied: (val) => `Copied "${val}"`,
          toastCaptionCopied: 'Copied post caption to clipboard',
          toastLongPress: 'Press and hold the preview image to save it to your photos'
        }
      };

      const state = {
        lang: 'ja',
        format: 'post', // 'post' (1080x1350) | 'story' (1080x1920)
        nickname: '',
        date: getTodayString(),
        answers: PROMPTS.map((p) => ({
          id: p.id,
          song: '',
          scene: ''
        })),
        reflection: '',
        latestDataUrl: ''
      };

      function getTodayString() {
        const now = new Date();
        const y = now.getFullYear();
        const m = String(now.getMonth() + 1).padStart(2, '0');
        const d = String(now.getDate()).padStart(2, '0');
        return `${y}-${m}-${d}`;
      }

      function t() {
        return I18N[state.lang] || I18N.ja;
      }

      const btnLangJa = document.getElementById('btnLangJa');
      const btnLangEn = document.getElementById('btnLangEn');
      const btnFormatPost = document.getElementById('btnFormatPost');
      const btnFormatStory = document.getElementById('btnFormatStory');
      const btnCreateImage = document.getElementById('btnCreateImage');
      const btnDownloadPng = document.getElementById('btnDownloadPng');
      const btnSharePng = document.getElementById('btnSharePng');
      const btnCopyCaption = document.getElementById('btnCopyCaption');
      const btnCopyHandle = document.getElementById('btnCopyHandle');
      const btnCopyTag = document.getElementById('btnCopyTag');

      const inputNickname = document.getElementById('inputNickname');
      const inputReflection = document.getElementById('inputReflection');
      const reflectionCharCount = document.getElementById('reflectionCharCount');
      const questionsList = document.getElementById('questionsList');
      const uiDynamicSubtitle = document.getElementById('uiDynamicSubtitle');
      const uiFilledCounter = document.getElementById('uiFilledCounter');
      const uiPreviewDimBadge = document.getElementById('uiPreviewDimBadge');
      const previewFrame = document.getElementById('previewFrame');
      const previewImg = document.getElementById('previewImg');
      const songListCanvas = document.getElementById('songListCanvas');
      const toastBanner = document.getElementById('toastBanner');
      const toastMessage = document.getElementById('toastMessage');

      let toastTimer = null;
      let renderTimer = null;

      function showToast(msg) {
        toastMessage.textContent = msg;
        toastBanner.classList.add('show');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => {
          toastBanner.classList.remove('show');
        }, 2600);
      }

      function renderQuestionInputs() {
        const dict = t();
        questionsList.innerHTML = '';

        PROMPTS.forEach((prompt, idx) => {
          const ans = state.answers[idx];
          const row = document.createElement('div');
          row.className = 'py-5 first:pt-0 last:pb-0 space-y-3';

          const header = document.createElement('div');
          header.className = 'flex items-baseline gap-3';

          const numTag = document.createElement('span');
          numTag.className =
            'inline-flex items-center justify-center px-2 py-0.5 text-[11px] font-extrabold tracking-widest shrink-0 rounded-sm';
          numTag.style.backgroundColor = prompt.accent;
          numTag.style.color = prompt.accent === '#FFC648' ? '#2B2B2B' : '#FFFFFF';
          numTag.textContent = prompt.num;

          const titleEl = document.createElement('p');
          titleEl.className = 'jp-natural text-sm font-bold text-[#2B2B2B] leading-[1.6]';
          titleEl.innerHTML = state.lang === 'ja' ? prompt.jaLabelHtml : prompt.enLabelHtml;

          header.appendChild(numTag);
          header.appendChild(titleEl);
          row.appendChild(header);

          const fieldsWrap = document.createElement('div');
          fieldsWrap.className = 'pl-0 sm:pl-11 space-y-3';

          if (prompt.isOther) {
            const sceneWrap = document.createElement('div');
            const sceneLabel = document.createElement('label');
            sceneLabel.className = 'block text-[11px] font-bold tracking-[0.06em] uppercase text-[#555555] mb-0.5';
            sceneLabel.textContent = dict.labelScene;

            const sceneInput = document.createElement('input');
            sceneInput.type = 'text';
            sceneInput.maxLength = 60;
            sceneInput.value = ans.scene;
            sceneInput.placeholder = dict.placeholderScene;
            sceneInput.className = 'lounge-input';
            sceneInput.addEventListener('input', (e) => {
              state.answers[idx].scene = e.target.value;
              scheduleRender();
            });

            sceneWrap.appendChild(sceneLabel);
            sceneWrap.appendChild(sceneInput);
            fieldsWrap.appendChild(sceneWrap);
          }

          const songWrap = document.createElement('div');
          const songLabel = document.createElement('label');
          songLabel.className = 'block text-[11px] font-bold tracking-[0.06em] uppercase text-[#555555] mb-0.5';
          songLabel.textContent = dict.labelSong;

          const songInput = document.createElement('input');
          songInput.type = 'text';
          songInput.maxLength = 90;
          songInput.value = ans.song;
          songInput.placeholder = dict.placeholderSong;
          songInput.className = 'lounge-input';
          songInput.addEventListener('input', (e) => {
            state.answers[idx].song = e.target.value;
            scheduleRender();
          });

          songWrap.appendChild(songLabel);
          songWrap.appendChild(songInput);
          fieldsWrap.appendChild(songWrap);

          row.appendChild(fieldsWrap);
          questionsList.appendChild(row);
        });
      }

      function applyLanguage(lang) {
        state.lang = lang === 'en' ? 'en' : 'ja';
        const dict = t();
        document.documentElement.lang = dict.htmlLang;

        if (state.lang === 'ja') {
          btnLangJa.className =
            'px-3 py-1 rounded-full text-[11px] font-bold tracking-wider bg-[#2B2B2B] text-white transition cursor-pointer';
          btnLangEn.className =
            'px-3 py-1 rounded-full text-[11px] font-bold tracking-wider text-[#2B2B2B] bg-transparent transition cursor-pointer';
        } else {
          btnLangEn.className =
            'px-3 py-1 rounded-full text-[11px] font-bold tracking-wider bg-[#2B2B2B] text-white transition cursor-pointer';
          btnLangJa.className =
            'px-3 py-1 rounded-full text-[11px] font-bold tracking-wider text-[#2B2B2B] bg-transparent transition cursor-pointer';
        }

        document.getElementById('uiTagline').textContent = dict.tagline;
        document.getElementById('uiIntroDesc').innerHTML = dict.introDescHtml;
        document.getElementById('uiPrivacyTitle').innerHTML = dict.privacyTitleHtml;
        document.getElementById('uiPrivacyBody').innerHTML = dict.privacyBodyHtml;
        document.getElementById('secProfileTitle').textContent = dict.secProfileTitle;
        document.getElementById('labelNickname').textContent = dict.labelNickname;
        inputNickname.placeholder = dict.placeholderNickname;
        document.getElementById('secQuestionsTitle').textContent = dict.secQuestionsTitle;
        document.getElementById('uiAutoSkipNote').textContent = dict.autoSkipNote;
        document.getElementById('secReflectionTitle').textContent = dict.secReflectionTitle;
        inputReflection.placeholder = dict.placeholderReflection;
        document.getElementById('uiClosingWord').innerHTML = dict.closingWordHtml;
        document.getElementById('uiPreviewSectionTitle').textContent = dict.previewSectionTitle;
        document.getElementById('uiFormatPostLabel').textContent = dict.formatPostLabel;
        document.getElementById('uiFormatPostSub').textContent = dict.formatPostSub;
        document.getElementById('uiFormatStoryLabel').textContent = dict.formatStoryLabel;
        document.getElementById('uiCreateImageBtnText').textContent = dict.createImageBtn;
        document.getElementById('uiSaveGuideHeading').textContent = dict.saveGuideHeading;
        document.getElementById('uiDownloadBtnText').textContent = dict.downloadBtn;
        document.getElementById('uiShareBtnText').textContent = dict.shareBtn;
        document.getElementById('uiSaveTip').innerHTML = dict.saveTipHtml;
        document.getElementById('uiInstagramGuideTitle').textContent = dict.instagramGuideTitle;
        document.getElementById('uiInstagramSteps').innerHTML = dict.instagramStepsHtml;
        document.getElementById('uiCopyCaptionText').textContent = dict.copyCaptionText;
        document.getElementById('uiCopyHandleText').textContent = dict.copyHandleText;
        document.getElementById('uiCopyTagText').textContent = dict.copyTagText;
        document.getElementById('uiFooterPrivacy').textContent = dict.footerPrivacy;

        uiDynamicSubtitle.textContent = dict.listSubtitle(state.nickname);
        renderQuestionInputs();
        renderCanvasImage();
      }

      function applyFormat(fmt) {
        state.format = fmt === 'story' ? 'story' : 'post';

        if (state.format === 'post') {
          btnFormatPost.className =
            'py-3 px-3 rounded-md border border-[#2B2B2B] bg-[#2B2B2B] text-white font-bold text-xs tracking-wide transition cursor-pointer flex flex-col items-center';
          btnFormatStory.className =
            'py-3 px-3 rounded-md border border-[#2B2B2B] bg-white text-[#2B2B2B] font-bold text-xs tracking-wide transition cursor-pointer flex flex-col items-center';
          previewFrame.className =
            'w-full max-w-[380px] mx-auto overflow-hidden border border-[#2B2B2B] bg-[#F9F9F9]';
        } else {
          btnFormatStory.className =
            'py-3 px-3 rounded-md border border-[#2B2B2B] bg-[#2B2B2B] text-white font-bold text-xs tracking-wide transition cursor-pointer flex flex-col items-center';
          btnFormatPost.className =
            'py-3 px-3 rounded-md border border-[#2B2B2B] bg-white text-[#2B2B2B] font-bold text-xs tracking-wide transition cursor-pointer flex flex-col items-center';
          previewFrame.className =
            'w-full max-w-[320px] mx-auto overflow-hidden border border-[#2B2B2B] bg-[#F9F9F9]';
        }

        renderCanvasImage();
      }

      // Only include filled fields; completely omit blank fields
      function getFilledData() {
        const filledPrompts = [];
        PROMPTS.forEach((p, idx) => {
          const ans = state.answers[idx];
          const song = ans.song.trim();
          const scene = ans.scene.trim();
          if (song || (p.isOther && scene)) {
            filledPrompts.push({
              ...p,
              song,
              scene
            });
          }
        });

        const reflection = state.reflection.trim();
        const totalFilled = filledPrompts.length + (reflection ? 1 : 0);
        return { filledPrompts, reflection, totalFilled };
      }

      function roundRectPath(ctx, x, y, w, h, r) {
        const radius = Math.min(r, w / 2, h / 2);
        ctx.beginPath();
        ctx.moveTo(x + radius, y);
        ctx.arcTo(x + w, y, x + w, y + h, radius);
        ctx.arcTo(x + w, y + h, x, y + h, radius);
        ctx.arcTo(x, y + h, x, y, radius);
        ctx.arcTo(x, y, x + w, y, radius);
        ctx.closePath();
      }

      function wrapLines(ctx, text, maxWidth) {
        if (!text) return [];
        const paragraphs = text.split('\n');
        const result = [];

        paragraphs.forEach((para) => {
          if (!para.trim()) return;
          const hasSpaces = /\s/.test(para) && !/[^\x00-\x7F]/.test(para);
          if (hasSpaces) {
            const words = para.split(/\s+/);
            let line = '';
            words.forEach((word) => {
              const testLine = line ? `${line} ${word}` : word;
              if (ctx.measureText(testLine).width <= maxWidth || !line) {
                line = testLine;
              } else {
                result.push(line);
                line = word;
              }
            });
            if (line) result.push(line);
          } else {
            let line = '';
            for (const ch of para) {
              const testLine = line + ch;
              if (ctx.measureText(testLine).width <= maxWidth || !line) {
                line = testLine;
              } else {
                result.push(line);
                line = ch;
              }
            }
            if (line) result.push(line);
          }
        });

        return result;
      }

      function drawPlayBadge(ctx, cx, cy, r) {
        ctx.save();
        ctx.beginPath();
        ctx.arc(cx, cy, r, 0, Math.PI * 2);
        ctx.fillStyle = '#2B2B2B';
        ctx.fill();

        const triH = r * 0.88;
        const triW = r * 0.82;
        const startX = cx - triW * 0.3;
        ctx.beginPath();
        ctx.moveTo(startX, cy - triH / 2);
        ctx.lineTo(startX, cy + triH / 2);
        ctx.lineTo(startX + triW, cy);
        ctx.closePath();
        ctx.fillStyle = '#FFFFFF';
        ctx.fill();
        ctx.restore();
      }

      // Clean Boutique Editorial Typographic Cover (NO illustration or Statue of Liberty drawing)
      function drawEditorialCover(ctx, boxX, boxY, boxW, boxH, isStory) {
        ctx.save();
        roundRectPath(ctx, boxX, boxY, boxW, boxH, 10);
        ctx.fillStyle = '#252522';
        ctx.fill();

        // Top 3-color accent bar inside cover
        const barH = 4;
        const barW = boxW - 36;
        const barX = boxX + 18;
        const barY = boxY + 14;
        ctx.fillStyle = '#00AF91';
        ctx.fillRect(barX, barY, barW * 0.45, barH);
        ctx.fillStyle = '#FB7E41';
        ctx.fillRect(barX + barW * 0.45, barY, barW * 0.3, barH);
        ctx.fillStyle = '#FFC648';
        ctx.fillRect(barX + barW * 0.75, barY, barW * 0.25, barH);

        const cx = boxX + boxW / 2;
        const cy = boxY + boxH / 2 + 4;

        ctx.textAlign = 'center';
        ctx.fillStyle = '#00AF91';
        ctx.font = `700 ${isStory ? 11 : 10}px "Plus Jakarta Sans", sans-serif`;
        ctx.fillText('PERSONAL ARCHIVE', cx, cy - (isStory ? 28 : 24));

        ctx.fillStyle = '#FFFFFF';
        ctx.font = `700 ${isStory ? 30 : 26}px "Cormorant Garamond", Georgia, serif`;
        ctx.fillText('MELODEA SQUARE', cx, cy + (isStory ? 6 : 5));

        ctx.fillStyle = '#FFC648';
        ctx.font = `600 ${isStory ? 10 : 9.5}px "Plus Jakarta Sans", sans-serif`;
        ctx.fillText('MUSIC THERAPY & EDUCATION', cx, cy + (isStory ? 28 : 24));

        ctx.restore();
      }

      // Subtle Brooklyn running-bond brick mortar lines (ultra-light architectural texture)
      function drawBrooklynBrickTexture(ctx, W, H) {
        ctx.save();
        ctx.strokeStyle = 'rgba(43, 43, 43, 0.045)';
        ctx.lineWidth = 1;
        const brickH = 38;
        const brickW = 92;
        for (let row = 0, y = 0; y < H; row++, y += brickH) {
          ctx.beginPath();
          ctx.moveTo(0, y);
          ctx.lineTo(W, y);
          ctx.stroke();

          const offsetX = (row % 2) * (brickW / 2);
          for (let x = offsetX; x < W; x += brickW) {
            ctx.beginPath();
            ctx.moveTo(x, y);
            ctx.lineTo(x, y + brickH);
            ctx.stroke();
          }
        }
        ctx.restore();
      }

      // Playback bar & Play Button (▶) on WHITE background
      function drawWhitePlayerControls(ctx, x, y, w, progressRatio, isStory) {
        ctx.save();
        const clamped = Math.max(0.15, Math.min(0.92, progressRatio));

        // Scrubber Track (#E0E0E0)
        ctx.strokeStyle = '#E0E0E0';
        ctx.lineWidth = 3;
        ctx.beginPath();
        ctx.moveTo(x, y);
        ctx.lineTo(x + w, y);
        ctx.stroke();

        // Active Progress (#00AF91)
        ctx.strokeStyle = '#00AF91';
        ctx.lineWidth = 4;
        ctx.beginPath();
        ctx.moveTo(x, y);
        ctx.lineTo(x + w * clamped, y);
        ctx.stroke();

        // Scrubber Thumb (#2B2B2B)
        const knobX = x + w * clamped;
        ctx.beginPath();
        ctx.arc(knobX, y, 6, 0, Math.PI * 2);
        ctx.fillStyle = '#2B2B2B';
        ctx.fill();

        // Timestamps
        ctx.font = `600 ${isStory ? 12 : 11}px "Plus Jakarta Sans", sans-serif`;
        ctx.fillStyle = '#555555';
        ctx.textAlign = 'left';
        ctx.fillText('01:24', x, y + 17);
        ctx.textAlign = 'right';
        ctx.fillText('04:18', x + w, y + 17);

        // Transport Controls Row: Shuffle | Prev | PLAY (▶) | Next | Repeat
        const ctrlY = y + (isStory ? 44 : 38);
        const midX = x + w / 2;
        const playR = isStory ? 22 : 19;

        // Central Play Circle (#2B2B2B) with White Play Triangle (▶)
        ctx.beginPath();
        ctx.arc(midX, ctrlY, playR, 0, Math.PI * 2);
        ctx.fillStyle = '#2B2B2B';
        ctx.fill();

        const triH = playR * 0.86;
        const triW = playR * 0.8;
        const triStart = midX - triW * 0.28;
        ctx.beginPath();
        ctx.moveTo(triStart, ctrlY - triH / 2);
        ctx.lineTo(triStart, ctrlY + triH / 2);
        ctx.lineTo(triStart + triW, ctrlY);
        ctx.closePath();
        ctx.fillStyle = '#FFFFFF';
        ctx.fill();

        // Previous Button
        const prevX = midX - (isStory ? 60 : 54);
        ctx.fillStyle = '#2B2B2B';
        ctx.fillRect(prevX - 7, ctrlY - 7, 2.5, 14);
        ctx.beginPath();
        ctx.moveTo(prevX + 7, ctrlY - 7);
        ctx.lineTo(prevX + 7, ctrlY + 7);
        ctx.lineTo(prevX - 4, ctrlY);
        ctx.closePath();
        ctx.fill();

        // Next Button
        const nextX = midX + (isStory ? 60 : 54);
        ctx.fillStyle = '#2B2B2B';
        ctx.beginPath();
        ctx.moveTo(nextX - 7, ctrlY - 7);
        ctx.lineTo(nextX - 7, ctrlY + 7);
        ctx.lineTo(nextX + 4, ctrlY);
        ctx.closePath();
        ctx.fill();
        ctx.fillRect(nextX + 4.5, ctrlY - 7, 2.5, 14);

        // Shuffle Icon (Left)
        const shufX = midX - (isStory ? 112 : 100);
        ctx.strokeStyle = '#00AF91';
        ctx.lineWidth = 2;
        ctx.beginPath();
        ctx.moveTo(shufX - 8, ctrlY - 4.5);
        ctx.lineTo(shufX - 2, ctrlY - 4.5);
        ctx.lineTo(shufX + 3, ctrlY + 4.5);
        ctx.lineTo(shufX + 8, ctrlY + 4.5);
        ctx.moveTo(shufX - 8, ctrlY + 4.5);
        ctx.lineTo(shufX - 2, ctrlY + 4.5);
        ctx.lineTo(shufX + 3, ctrlY - 4.5);
        ctx.lineTo(shufX + 8, ctrlY - 4.5);
        ctx.stroke();

        // Repeat Icon (Right)
        const repX = midX + (isStory ? 112 : 100);
        ctx.strokeStyle = '#2B2B2B';
        ctx.lineWidth = 2;
        roundRectPath(ctx, repX - 8, ctrlY - 5, 16, 10, 3.5);
        ctx.stroke();

        ctx.restore();
      }

      async function renderCanvasImage() {
        try {
          if (document.fonts && document.fonts.ready) {
            await document.fonts.ready;
          }
        } catch (e) {
          // Proceed even if font readiness resolves early
        }

        const dict = t();
        const isStory = state.format === 'story';
        const { filledPrompts, reflection, totalFilled } = getFilledData();

        uiFilledCounter.textContent = dict.filledCounter(totalFilled);
        uiDynamicSubtitle.textContent = dict.listSubtitle(state.nickname);

        const C_CHARCOAL = '#252522';
        const C_TURQUOISE = '#078D78';
        const C_ORANGE = '#C96543';
        const C_YELLOW = '#E7B84E';
        const C_WHITE = '#FFFFFF';
        const C_OFFWHITE = '#F3F0E9';

        const W = 1080;
        const padX = 56;
        const innerW = W - padX * 2;
        const ctx = songListCanvas.getContext('2d');

        // Pre-measure vertical stack (Top-to-Bottom Stacked Layout) so there is zero awkward empty space
        const count = filledPrompts.length;
        const songFont = count <= 3 ? 25 : count <= 5 ? 22 : 20;
        const promptFont = count <= 3 ? 15.5 : count <= 5 ? 14 : 13;
        const numFont = count <= 3 ? 18 : 16;
        const badgeR = count <= 3 ? 20 : 17;
        const rowGap = count <= 3 ? 18 : count <= 5 ? 14 : 11;

        const listPadX = 32;
        const listInnerW = innerW - listPadX * 2;
        const numColW = Math.round(numFont * 2.2);
        const textMaxW = listInnerW - numColW - badgeR * 2 - 28;

        const rowMetrics = filledPrompts.map((item) => {
          const promptText = state.lang === 'ja' ? item.jaShort : item.enShort;
          const songText =
            item.song && item.isOther && item.scene
              ? `${item.song} · ${item.scene}`
              : item.song || (item.isOther ? item.scene : '');

          // Top line: smaller label (prompt/scene); Bottom line: larger prominent song title
          const topLabel = songText ? promptText : '';
          const mainSongTitle = songText || promptText;

          ctx.font = `600 ${promptFont}px "Plus Jakarta Sans", "Noto Sans JP", sans-serif`;
          const topLines = topLabel ? wrapLines(ctx, topLabel, textMaxW).slice(0, 1) : [];

          ctx.font = `700 ${songFont}px "Plus Jakarta Sans", "Noto Sans JP", sans-serif`;
          const songLines = wrapLines(ctx, mainSongTitle, textMaxW).slice(0, 2);

          const contentH =
            (topLines.length > 0 ? topLines.length * (promptFont * 1.28) + 3 : 0) +
            songLines.length * (songFont * 1.28);
          const rowBodyH = Math.max(badgeR * 2 + 6, contentH);
          return { item, topLines, songLines, rowBodyH };
        });

        const tracksPadV = count === 0 ? 44 : 26;
        const tracksContentH =
          count === 0
            ? 96
            : rowMetrics.reduce((acc, r, i) => acc + r.rowBodyH + (i < count - 1 ? rowGap : 0), 0);
        const tracksCardH = tracksPadV * 2 + tracksContentH;

        // Measure Bottom Card (Cover + Optional Reflection Lyrics + Player Controls)
        const coverH = isStory ? 132 : 114;
        const lyricFont = reflection.length > 140 ? 17 : reflection.length > 80 ? 19 : 21;
        ctx.font = `600 ${lyricFont}px "Plus Jakarta Sans", "Noto Sans JP", sans-serif`;
        const lyricLines = reflection ? wrapLines(ctx, reflection, innerW - 96).slice(0, 5) : [];
        const lyricStep = lyricFont * 1.48;
        const reflectionBlockH = reflection
          ? 24 + 32 + lyricLines.length * lyricStep + 14
          : 18;
        const playerBlockH = isStory ? 96 : 84;
        const bottomCardPadV = 24;
        const bottomCardH = bottomCardPadV * 2 + coverH + reflectionBlockH + playerBlockH;

        const stripH = 10;
        const headerTop = isStory ? 48 : 34;
        const headerH = isStory ? 168 : 148;
        const sectionGap = isStory ? 24 : 18;
        const footerH = isStory ? 104 : 84;

        const naturalTotalH =
          headerTop + headerH + sectionGap + tracksCardH + sectionGap + bottomCardH + footerH;

        // Auto-fit height for Post (clamped nicely between 920 and 1350 so short lists look crisp & full)
        const H = isStory ? 1920 : Math.max(920, Math.min(1350, Math.round(naturalTotalH)));
        songListCanvas.width = W;
        songListCanvas.height = H;
        uiPreviewDimBadge.textContent = `${W} × ${H} px`;

        // Base Off-White Canvas + Subtle Brooklyn Brick Mortar Texture
        ctx.fillStyle = C_OFFWHITE;
        ctx.fillRect(0, 0, W, H);
        drawBrooklynBrickTexture(ctx, W, H);

        // Top 4-Color Brand Ribbon
        ctx.fillStyle = C_CHARCOAL;
        ctx.fillRect(0, 0, W * 0.25, stripH);
        ctx.fillStyle = C_TURQUOISE;
        ctx.fillRect(W * 0.25, 0, W * 0.25, stripH);
        ctx.fillStyle = C_ORANGE;
        ctx.fillRect(W * 0.5, 0, W * 0.25, stripH);
        ctx.fillStyle = C_YELLOW;
        ctx.fillRect(W * 0.75, 0, W * 0.25, stripH);

        // Vertical centering offset if Story mode has extra breathing room
        const extraSpace = Math.max(0, H - naturalTotalH);
        const startY = headerTop + (isStory ? Math.min(140, extraSpace * 0.35) : extraSpace * 0.25);

        // 1. Top Editorial Title Header
        ctx.textAlign = 'center';
        ctx.fillStyle = C_CHARCOAL;
        ctx.font = `600 ${isStory ? 62 : 54}px "Cormorant Garamond", Georgia, serif`;
        ctx.fillText('My Personal Song List', W / 2, startY + 50);

        const subtitleText = dict.listSubtitle(state.nickname);
        ctx.fillStyle = C_CHARCOAL;
        ctx.font = `700 ${isStory ? 23 : 20}px "Plus Jakarta Sans", "Noto Sans JP", sans-serif`;
        ctx.fillText(subtitleText, W / 2, startY + 88, innerW - 40);

        // Auto today's date + tagline pill
        const metaParts = [dict.tagline];
        if (state.date) metaParts.push(state.date);
        const subMeta = metaParts.join('  ·  ');

        ctx.font = `700 14.5px "Plus Jakarta Sans", "Noto Sans JP", sans-serif`;
        const tagW = Math.min(innerW - 60, ctx.measureText(subMeta).width + 38);
        const tagH = 30;
        const tagY = startY + 106;
        roundRectPath(ctx, W / 2 - tagW / 2, tagY, tagW, tagH, 4);
        ctx.fillStyle = C_YELLOW;
        ctx.fill();

        ctx.fillStyle = C_CHARCOAL;
        ctx.fillText(subMeta, W / 2, tagY + 20.5, tagW - 20);

        // 2. TOP SECTION: Stacked Answered Tracks Card (Full Width)
        const tracksCardY = startY + headerH + sectionGap;
        const availableForCards = H - tracksCardY - footerH - 12;
        const rawCardsSum = tracksCardH + sectionGap + bottomCardH;
        const scaleY = rawCardsSum > availableForCards ? availableForCards / rawCardsSum : 1;

        const actualTracksCardH = Math.round(tracksCardH * scaleY);
        const actualBottomCardH = Math.round(bottomCardH * scaleY);
        const actualGap = Math.round(sectionGap * scaleY);

        roundRectPath(ctx, padX, tracksCardY, innerW, actualTracksCardH, 14);
        ctx.fillStyle = C_WHITE;
        ctx.fill();
        ctx.strokeStyle = C_CHARCOAL;
        ctx.lineWidth = 2;
        ctx.stroke();

        const listInnerX = padX + listPadX;
        if (count === 0) {
          ctx.textAlign = 'center';
          ctx.fillStyle = C_CHARCOAL;
          ctx.font = `700 20px "Plus Jakarta Sans", "Noto Sans JP", sans-serif`;
          ctx.fillText(dict.canvasEmpty1, W / 2, tracksCardY + actualTracksCardH * 0.44, listInnerW);
          ctx.fillStyle = '#555555';
          ctx.font = `500 15px "Plus Jakarta Sans", "Noto Sans JP", sans-serif`;
          ctx.fillText(dict.canvasEmpty2, W / 2, tracksCardY + actualTracksCardH * 0.44 + 30, listInnerW);
        } else {
          let curY = tracksCardY + tracksPadV * scaleY;
          rowMetrics.forEach((rm, idx) => {
            const rBodyH = rm.rowBodyH * scaleY;
            const sSong = Math.max(16, Math.round(songFont * scaleY));
            const sPrompt = Math.max(11.5, Math.round(promptFont * scaleY));
            const sNum = Math.max(13, Math.round(numFont * scaleY));
            const rPlay = Math.max(13, Math.round(badgeR * scaleY));
            const nW = Math.round(sNum * 2.2);

            const rowCenterY = curY + rBodyH / 2;

            ctx.textAlign = 'left';
            ctx.fillStyle = C_CHARCOAL;
            ctx.font = `800 ${sNum}px "Plus Jakarta Sans", sans-serif`;
            ctx.fillText(rm.item.num, listInnerX, rowCenterY + sNum * 0.36);

            const playCx = listInnerX + nW + rPlay;
            drawPlayBadge(ctx, playCx, rowCenterY, rPlay);

            const textX = playCx + rPlay + 16;
            const blockH =
              rm.topLines.length * (sPrompt * 1.28 + 3) + rm.songLines.length * (sSong * 1.28);
            let ty = curY + Math.max(2, (rBodyH - blockH) / 2);

            if (rm.topLines.length > 0) {
              ctx.fillStyle = '#555555';
              ctx.font = `600 ${sPrompt}px "Plus Jakarta Sans", "Noto Sans JP", sans-serif`;
              rm.topLines.forEach((line) => {
                ctx.fillText(line, textX, ty + sPrompt * 0.88);
                ty += sPrompt * 1.28 + 3;
              });
            }

            ctx.fillStyle = C_CHARCOAL;
            ctx.font = `700 ${sSong}px "Plus Jakarta Sans", "Noto Sans JP", sans-serif`;
            rm.songLines.forEach((line) => {
              ctx.fillText(line, textX, ty + sSong * 0.88);
              ty += sSong * 1.28;
            });

            if (idx < count - 1) {
              const lineY = curY + rBodyH + (rowGap * scaleY) / 2;
              ctx.strokeStyle = '#E2E2E2';
              ctx.lineWidth = 1.2;
              ctx.beginPath();
              ctx.moveTo(listInnerX, lineY);
              ctx.lineTo(listInnerX + listInnerW, lineY);
              ctx.stroke();
            }

            curY += rBodyH + rowGap * scaleY;
          });
        }

        // 3. BOTTOM SECTION: Stacked Jacket + Lyrics Reflection + Player Card (Full Width)
        const bottomCardY = tracksCardY + actualTracksCardH + actualGap;
        roundRectPath(ctx, padX, bottomCardY, innerW, actualBottomCardH, 14);
        ctx.fillStyle = C_WHITE;
        ctx.fill();
        ctx.strokeStyle = C_CHARCOAL;
        ctx.lineWidth = 2;
        ctx.stroke();

        const cardInnerX = padX + 32;
        const cardInnerW = innerW - 64;
        const sCoverH = Math.round(coverH * scaleY);
        const coverY = bottomCardY + Math.round(bottomCardPadV * scaleY);

        drawEditorialCover(ctx, cardInnerX, coverY, cardInnerW, sCoverH, isStory);

        let nextY = coverY + sCoverH;
        if (reflection) {
          nextY += Math.round(24 * scaleY);
          const refHeading = dict.canvasReflectionTitle(state.nickname);
          const sLyric = Math.max(14, Math.round(lyricFont * scaleY));
          const sStep = sLyric * 1.48;

          ctx.textAlign = 'center';
          ctx.fillStyle = C_TURQUOISE;
          ctx.font = `800 ${Math.max(14, Math.round(17 * scaleY))}px "Plus Jakarta Sans", "Noto Sans JP", sans-serif`;
          ctx.fillText(refHeading, W / 2, nextY + 14, cardInnerW);

          nextY += Math.round(34 * scaleY);
          ctx.fillStyle = C_CHARCOAL;
          ctx.font = `600 ${sLyric}px "Plus Jakarta Sans", "Noto Sans JP", sans-serif`;
          lyricLines.forEach((line) => {
            ctx.fillText(line, W / 2, nextY + 12);
            nextY += sStep;
          });
          nextY += Math.round(10 * scaleY);
        } else {
          nextY += Math.round(20 * scaleY);
        }

        const ratio = totalFilled > 0 ? Math.min(0.92, 0.22 + totalFilled * 0.08) : 0.24;
        drawWhitePlayerControls(ctx, cardInnerX + 12, nextY + 6, cardInnerW - 24, ratio, isStory);

        // 4. Bottom Brand Colophon
        const colophonY = bottomCardY + actualBottomCardH + (isStory ? 44 : 36);
        ctx.textAlign = 'center';
        ctx.fillStyle = C_CHARCOAL;
        ctx.font = `800 23px "Plus Jakarta Sans", sans-serif`;
        ctx.fillText('MELODEA SQUARE', W / 2, colophonY);

        ctx.fillStyle = C_TURQUOISE;
        ctx.font = `700 16.5px "Plus Jakarta Sans", sans-serif`;
        ctx.fillText('@melodeasquare_mt_himeji', W / 2, colophonY + 28);

        state.latestDataUrl = songListCanvas.toDataURL('image/png');
        previewImg.src = state.latestDataUrl;
      }

      function scheduleRender() {
        clearTimeout(renderTimer);
        renderTimer = setTimeout(() => {
          renderCanvasImage();
        }, 100);
      }

      function downloadPng() {
        if (!state.latestDataUrl) return;
        const dict = t();
        try {
          const link = document.createElement('a');
          const dimTag = `${songListCanvas.width}x${songListCanvas.height}`;
          link.download = `MELODEA_SQUARE_SongList_${dimTag}.png`;
          link.href = state.latestDataUrl;
          document.body.appendChild(link);
          link.click();
          document.body.removeChild(link);
          showToast(dict.toastDownloaded);
        } catch (err) {
          showToast(dict.toastLongPress);
        }
      }

      async function sharePng() {
        const dict = t();
        if (!state.latestDataUrl) return;

        try {
          if (navigator.share) {
            const res = await fetch(state.latestDataUrl);
            const blob = await res.blob();
            const dimTag = `${songListCanvas.width}x${songListCanvas.height}`;
            const file = new File([blob], `MELODEA_SQUARE_SongList_${dimTag}.png`, {
              type: 'image/png'
            });

            if (navigator.canShare && navigator.canShare({ files: [file] })) {
              await navigator.share({
                title: 'My Personal Song List | MELODEA SQUARE',
                text: `${dict.listSubtitle(state.nickname)} @melodeasquare_mt_himeji #MELODEASQUARE`,
                files: [file]
              });
              return;
            }
          }
        } catch (err) {
          if (err && err.name === 'AbortError') return;
        }
        downloadPng();
      }

      function copyToClipboard(text, customToast) {
        const dict = t();
        try {
          const ta = document.createElement('textarea');
          ta.value = text;
          ta.setAttribute('readonly', '');
          ta.style.position = 'fixed';
          ta.style.left = '-9999px';
          document.body.appendChild(ta);
          ta.select();
          document.execCommand('copy');
          document.body.removeChild(ta);
          showToast(customToast || dict.toastCopied(text));
        } catch (err) {
          showToast(customToast || text);
        }
      }

      function bindEvents() {
        btnLangJa.addEventListener('click', () => applyLanguage('ja'));
        btnLangEn.addEventListener('click', () => applyLanguage('en'));
        btnFormatPost.addEventListener('click', () => applyFormat('post'));
        btnFormatStory.addEventListener('click', () => applyFormat('story'));

        inputNickname.addEventListener('input', (e) => {
          state.nickname = e.target.value;
          uiDynamicSubtitle.textContent = t().listSubtitle(state.nickname);
          scheduleRender();
        });

        inputReflection.addEventListener('input', (e) => {
          state.reflection = e.target.value;
          reflectionCharCount.textContent = `${state.reflection.length} / 220`;
          scheduleRender();
        });

        btnCreateImage.addEventListener('click', async () => {
          await renderCanvasImage();
          const w = songListCanvas.width;
          const h = songListCanvas.height;
          showToast(t().toastCreated(w, h));
          document.getElementById('previewFrame').scrollIntoView({ behavior: 'smooth', block: 'nearest' });
        });

        btnDownloadPng.addEventListener('click', downloadPng);
        btnSharePng.addEventListener('click', sharePng);

        btnCopyCaption.addEventListener('click', () => {
          const dict = t();
          copyToClipboard(dict.canvasCaption(state.nickname), dict.toastCaptionCopied);
        });
        btnCopyHandle.addEventListener('click', () => copyToClipboard('@melodeasquare_mt_himeji'));
        btnCopyTag.addEventListener('click', () => copyToClipboard('#MELODEASQUARE'));
      }

      bindEvents();
      applyLanguage('ja');
    })();
  </script>
</body>
</html>

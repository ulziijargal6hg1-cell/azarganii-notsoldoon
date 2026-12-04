<!DOCTYPE html>
<html lang="mn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Дүрслэх урлаг: “Азарганы ноцолдоон” — Цахим Платформ</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Serif:ital,wght@0,600;0,700;1,400&display=swap" rel="stylesheet" />
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>
  <style>
    :root {
      --crimson-traditional: #8B2635;
      --gold-accent: #C59B27;
      --ink-dark: #1A2436;
      --parchment-bg: #F6F3EC;
    }
    body {
      font-family: 'Inter', sans-serif;
      background-color: var(--parchment-bg);
      background-image:
        radial-gradient(at 0% 0%, rgba(197, 155, 39, 0.08) 0px, transparent 50%),
        radial-gradient(at 100% 0%, rgba(139, 38, 53, 0.07) 0px, transparent 50%);
      color: #1e293b;
      -webkit-font-smoothing: antialiased;
    }
    .font-serif-title {
      font-family: 'Noto Serif', serif;
    }
    .mongol-frame {
      border: 1px solid rgba(197, 155, 39, 0.4);
      box-shadow: 0 12px 32px -8px rgba(26, 36, 54, 0.08);
    }
    .stage-pill {
      transition: all 0.2s ease;
    }
    .stage-pill.active {
      background: linear-gradient(135deg, #8B2635 0%, #681925 100%);
      color: #ffffff;
      border-color: #C59B27;
      box-shadow: 0 6px 16px rgba(139, 38, 53, 0.32);
    }
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #ede9df; }
    ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 999px; }
    ::-webkit-scrollbar-thumb:hover { background: #8B2635; }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Toast Notification -->
  <div id="toast-container" class="fixed top-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-full pointer-events-none"></div>

  <!-- Top Header -->
  <header class="bg-slate-900 text-white border-b-4 border-amber-500 sticky top-0 z-40 shadow-lg">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-3.5 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-amber-400 to-amber-600 text-slate-950 font-black flex items-center justify-center text-xl shadow">
          🐎
        </div>
        <div>
          <span class="text-[11px] uppercase tracking-widest text-amber-400 font-bold block">Дүрслэх урлагийн цахим хичээл</span>
          <h1 id="header-lesson-title" class="text-base sm:text-xl font-serif-title font-bold text-white">
            Б. Шарав — “Азарганы ноцолдоон”
          </h1>
        </div>
      </div>

      <!-- Mode Switcher -->
      <div class="flex items-center gap-1.5 bg-slate-800 p-1 rounded-xl border border-slate-700">
        <button id="mode-btn-teacher" onclick="switchAppMode('teacher')" class="px-3.5 py-1.5 rounded-lg text-xs font-bold bg-amber-500 text-slate-950 shadow transition">
          👩‍🏫 Багшийн горим
        </button>
        <button id="mode-btn-student" onclick="switchAppMode('student')" class="px-3.5 py-1.5 rounded-lg text-xs font-bold text-slate-300 hover:text-white transition">
          📱 Сурагчийн QR горим
        </button>
      </div>
    </div>

    <!-- Teacher 5-Stage Navigation Bar -->
    <nav id="teacher-stage-nav" class="bg-slate-950/90 border-t border-slate-800 px-4 py-2.5 overflow-x-auto">
      <div class="max-w-7xl mx-auto flex items-center gap-2 min-w-max">
        <button onclick="switchStage(1)" id="stage-btn-1" class="stage-pill active px-3.5 py-2 rounded-xl border border-slate-700 text-xs font-bold flex items-center gap-2">
          <span class="w-5 h-5 rounded-full bg-amber-400 text-slate-950 flex items-center justify-center text-[11px] font-black">1</span>
          <span>Бүтээл ба QR код</span>
        </button>
        <button onclick="switchStage(2)" id="stage-btn-2" class="stage-pill px-3.5 py-2 rounded-xl border border-slate-700 bg-slate-900 text-slate-300 hover:text-white text-xs font-bold flex items-center gap-2">
          <span class="w-5 h-5 rounded-full bg-slate-700 text-amber-300 flex items-center justify-center text-[11px] font-black">2</span>
          <span>AI Шүүлт ба Ярилцлага</span>
        </button>
        <button onclick="switchStage(3)" id="stage-btn-3" class="stage-pill px-3.5 py-2 rounded-xl border border-slate-700 bg-slate-900 text-slate-300 hover:text-white text-xs font-bold flex items-center gap-2">
          <span class="w-5 h-5 rounded-full bg-slate-700 text-amber-300 flex items-center justify-center text-[11px] font-black">3</span>
          <span>Өөрийн ба AI Рубрик үнэлгээ</span>
        </button>
        <button onclick="switchStage(4)" id="stage-btn-4" class="stage-pill px-3.5 py-2 rounded-xl border border-slate-700 bg-slate-900 text-slate-300 hover:text-white text-xs font-bold flex items-center gap-2">
          <span class="w-5 h-5 rounded-full bg-slate-700 text-amber-300 flex items-center justify-center text-[11px] font-black">4</span>
          <span>Ангийн морьдын уралдаан</span>
        </button>
        <button onclick="switchStage(5)" id="stage-btn-5" class="stage-pill px-3.5 py-2 rounded-xl border border-slate-700 bg-slate-900 text-slate-300 hover:text-white text-xs font-bold flex items-center gap-2">
          <span class="w-5 h-5 rounded-full bg-slate-700 text-amber-300 flex items-center justify-center text-[11px] font-black">5</span>
          <span>Найзын үнэлгээ ба Нэгдсэн дүн</span>
        </button>
      </div>
    </nav>
  </header>

  <!-- ==================== TEACHER VIEW ==================== -->
  <main id="teacher-view" class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 py-6 space-y-6">

    <!-- STAGE 1: ARTWORK, TEACHER SETUP, QR CODE & SUBMISSIONS -->
    <section id="stage-1" class="stage-section space-y-6">
      <div class="bg-white rounded-3xl mongol-frame overflow-hidden">
        <div class="bg-gradient-to-r from-slate-900 to-slate-800 text-white px-6 py-4 flex flex-wrap items-center justify-between gap-3">
          <div>
            <span class="text-xs font-bold text-amber-400">1-Р ҮЕ ШАТ • БҮТЭЭЛИЙН ТАНИЛЦУУЛГА БА QR ХОЛБООС</span>
            <h2 class="text-lg font-bold">Уран бүтээл тохируулах ба Сурагчдын дүн шинжилгээ хүлээн авах</h2>
          </div>
          <button onclick="clearSampleLessonData()" class="px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold shadow transition">
            🧹 Жишээ өгөгдөл цэвэрлэх
          </button>
        </div>

        <div class="p-6 grid grid-cols-1 lg:grid-cols-12 gap-6">
          <!-- Left: Artwork Preview & Teacher Customizer -->
          <div class="lg:col-span-7 space-y-4">
            <div class="rounded-2xl overflow-hidden border-2 border-amber-400/50 bg-slate-950 shadow-lg">
              <div class="relative aspect-[16/10] w-full flex items-center justify-center bg-slate-900">
                <canvas id="default-artwork-canvas" class="w-full h-full object-cover"></canvas>
                <img id="custom-artwork-img" src="" alt="Уран бүтээл" class="hidden w-full h-full object-contain bg-slate-950" />
              </div>
              <div class="p-4 bg-slate-900 text-white flex flex-wrap items-center justify-between gap-3">
                <div>
                  <h3 id="display-artwork-title" class="text-lg font-serif-title font-bold text-amber-400">Б. Шарав — “Азарганы ноцолдоон”</h3>
                  <p id="display-artwork-meta" class="text-xs text-slate-300">XX зууны эхэн • Монгол зураг, шороон будаг</p>
                </div>
                <label class="cursor-pointer px-3.5 py-2 rounded-xl bg-amber-500 hover:bg-amber-600 text-slate-950 text-xs font-bold transition shadow">
                  🖼️ Зураг солих
                  <input type="file" accept="image/*" class="hidden" onchange="handleTeacherArtworkChange(event)" />
                </label>
              </div>
            </div>

            <!-- Teacher Guiding Questions & Theoretical Ground Truth -->
            <div class="bg-amber-50/70 rounded-2xl p-5 border border-amber-200 space-y-4">
              <div class="flex items-center justify-between">
                <h4 class="text-sm font-extrabold text-slate-900">👩‍🏫 Багшийн тохиргоо: Чиглүүлэх асуулт ба Онолын өгөгдөл</h4>
                <button onclick="saveTeacherLessonConfig()" class="px-3.5 py-1.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-amber-300 text-xs font-bold transition">
                  💾 Хадгалах
                </button>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Бүтээлийн нэр ба Зураач</label>
                  <input id="cfg-title" type="text" value="Б. Шарав — “Азарганы ноцолдоон”" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-medium" />
                </div>
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Төрөл, онцлог</label>
                  <input id="cfg-meta" type="text" value="XX зууны эхэн • Монгол зураг, шороон будаг" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-medium" />
                </div>
              </div>

              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Сурагчдад харагдах чиглүүлэх асуултууд (Мөр бүрт 1 асуулт)</label>
                <textarea id="cfg-questions" rows="3" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs leading-relaxed">1. Хоёр азарганы хөдөлгөөн, хүч тэнцүү тэмцлийг ямар зохиомжоор илэрхийлсэн бэ?
2. Зургийн өнгөний шийдэл, тоос шороо болон тэнгэрийн дүрслэл ямар уур амьсгал бүрдүүлж байна вэ?
3. Зураач монгол адууны хийморь, байгалийн сүр хүчийг хэрхэн харуулсан бэ?</textarea>
              </div>

              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Зургийн үнэн зөв онолын өгөгдөл (AI шүүлт ба үнэлгээний суурь)</label>
                <textarea id="cfg-theory" rows="3" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs leading-relaxed">Балдугийн Шаравын “Азарганы ноцолдоон” бүтээл нь монгол зургийн уламжлалт арга барилаар хоёр азарганы ширүүн тэмцэл, хөдөлгөөний эрч хүч, булчин шөрмөсний чангарал, босож буй тоос мананг диагональ зохиомж болон дулаан хүйтэн өнгөний эрс тэс ялгарлаар илэрхийлсэн сонгодог бүтээл юм.</textarea>
              </div>
            </div>
          </div>

          <!-- Right: Student QR Code & Direct Submission -->
          <div class="lg:col-span-5 space-y-4">
            <!-- QR Card -->
            <div class="bg-slate-900 text-white rounded-2xl p-5 border border-amber-500/40 space-y-3">
              <div class="flex items-center justify-between">
                <span class="text-xs font-extrabold text-amber-400 uppercase tracking-wider">📱 Сурагчийн QR код</span>
                <span class="text-[11px] bg-slate-800 px-2.5 py-0.5 rounded-full text-slate-300">3 үйлдэлт горим</span>
              </div>
              <p class="text-xs text-slate-300 leading-relaxed">
                Сурагчид утсаараа QR кодыг уншуулж <strong>1) Дүн шинжилгээ бичих</strong>, <strong>2) Морьны зургаа оруулах</strong>, <strong>3) Найзыгаа үнэлэх</strong> үйлдлийг хийнэ.
              </p>
              <div class="flex items-center gap-4 bg-white p-3.5 rounded-2xl text-slate-900">
                <div id="qrcode-container" class="shrink-0"></div>
                <div class="space-y-2 overflow-hidden flex-1">
                  <div class="text-xs font-bold text-slate-800">Сурагчийн шууд холбоос:</div>
                  <input id="student-qr-url" type="text" readonly class="w-full px-2.5 py-1.5 rounded-lg bg-slate-100 border border-slate-300 text-[11px] font-mono text-slate-700" />
                  <div class="flex flex-wrap gap-1.5">
                    <button onclick="copyStudentQrUrl()" class="px-3 py-1.5 rounded-lg bg-slate-900 text-amber-300 text-xs font-bold hover:bg-slate-800 transition">
                      📋 Холбоос хуулах
                    </button>
                    <button onclick="switchAppMode('student')" class="px-3 py-1.5 rounded-lg bg-amber-500 text-slate-950 text-xs font-bold hover:bg-amber-600 transition">
                      Турших →
                    </button>
                  </div>
                </div>
              </div>
            </div>

            <!-- Quick Teacher/Student Submission Box -->
            <div class="bg-slate-50 rounded-2xl p-5 border border-slate-200 space-y-3">
              <h4 class="text-sm font-bold text-slate-900">✍️ Дүн шинжилгээ нэмж оруулах (Ангиас / Туршилтаар)</h4>
              <div class="grid grid-cols-2 gap-2.5">
                <input id="quick-sub-name" type="text" placeholder="Сурагчийн нэр..." class="px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs" />
                <input id="quick-sub-seat" type="text" placeholder="Ширээ / Анги..." class="px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs" />
              </div>
              <textarea id="quick-sub-text" rows="3" placeholder="Бүтээлийн зохиомж, өнгө, хөдөлгөөний талаарх дүн шинжилгээ..." class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs"></textarea>
              <button onclick="addQuickSubmission()" class="w-full py-2.5 rounded-xl bg-amber-600 hover:bg-amber-700 text-white text-xs font-bold shadow transition">
                📤 Жагсаалтад нэмэх
              </button>
            </div>
          </div>
        </div>

        <!-- Received Submissions List -->
        <div class="px-6 pb-6 space-y-3">
          <div class="flex items-center justify-between">
            <h3 class="text-sm font-extrabold text-slate-900">Ирсэн дүн шинжилгээнүүд (<span id="sub-count-label">0</span>)</h3>
            <span class="text-xs text-slate-500">Тухайн нэг хариуг ✕ товчоор устгаж болно</span>
          </div>
          <div id="stage1-submissions-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
        </div>
      </div>
    </section>

    <!-- STAGE 2: AI FILTERING & CLASS DISCUSSION -->
    <section id="stage-2" class="stage-section hidden space-y-6">
      <div class="bg-white rounded-3xl mongol-frame overflow-hidden">
        <div class="bg-gradient-to-r from-blue-950 to-slate-900 text-white px-6 py-4 flex flex-wrap items-center justify-between gap-3">
          <div>
            <span class="text-xs font-bold text-amber-400">2-Р ҮЕ ШАТ • ХИЙМЭЛ ОЮУНЫ ШҮҮЛТ БА ЯРИЛЦЛАГА</span>
            <h2 class="text-lg font-bold">Онолын өгөгдөлд тулгуурлан 1 шилдэг, 1 хамааралгүй жишээ сонгох</h2>
          </div>
          <button onclick="runAiFilterComparison()" class="px-5 py-2.5 rounded-xl bg-amber-400 hover:bg-amber-500 text-slate-950 text-xs font-extrabold shadow-lg transition">
            🤖 AI-аар шүүлгэж 2 жишээ сонгох
          </button>
        </div>

        <div class="p-6 space-y-6">
          <div id="ai-filter-result-box" class="hidden grid grid-cols-1 md:grid-cols-2 gap-6">
            <!-- Best Example -->
            <div class="rounded-2xl border-2 border-emerald-500 bg-emerald-50/40 p-5 space-y-3">
              <div class="flex items-center justify-between">
                <span class="px-3 py-1 rounded-full bg-emerald-600 text-white text-xs font-bold">★ МАШ САЙН ЗАДЛАН ШИНЖИЛСЭН</span>
                <span id="ai-best-author" class="text-xs font-bold text-emerald-900"></span>
              </div>
              <p id="ai-best-text" class="text-sm text-slate-800 bg-white p-4 rounded-xl border border-emerald-200 italic leading-relaxed"></p>
              <div class="text-xs text-emerald-950 bg-emerald-100/80 p-3 rounded-xl">
                <strong>AI тайлбар:</strong> <span id="ai-best-reason"></span>
              </div>
            </div>

            <!-- Irrelevant Example -->
            <div class="rounded-2xl border-2 border-rose-500 bg-rose-50/40 p-5 space-y-3">
              <div class="flex items-center justify-between">
                <span class="px-3 py-1 rounded-full bg-rose-600 text-white text-xs font-bold">✕ БҮТЭЭЛД ОГТ ХАМААРАЛГҮЙ</span>
                <span id="ai-irr-author" class="text-xs font-bold text-rose-900"></span>
              </div>
              <p id="ai-irr-text" class="text-sm text-slate-800 bg-white p-4 rounded-xl border border-rose-200 italic leading-relaxed"></p>
              <div class="text-xs text-rose-950 bg-rose-100/80 p-3 rounded-xl">
                <strong>AI тайлбар:</strong> <span id="ai-irr-reason"></span>
              </div>
            </div>
          </div>

          <!-- Discussion Prompts -->
          <div class="bg-slate-900 text-white rounded-2xl p-5 space-y-3">
            <h3 class="text-sm font-bold text-amber-400">💬 Ангиараа хэлэлцэх асуултууд:</h3>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-3 text-xs text-slate-200">
              <div class="bg-slate-800 p-3.5 rounded-xl border border-slate-700">1. Шилдэг жишээнд бүтээлийн зохиомж, өнгө, хөдөлгөөнийг хэрхэн баталж бичсэн байна вэ?</div>
              <div class="bg-slate-800 p-3.5 rounded-xl border border-slate-700">2. Сэдвээс гадуурх хариулт яагаад уран бүтээлийн шинжилгээ болж чадахгүй вэ?</div>
              <div class="bg-slate-800 p-3.5 rounded-xl border border-slate-700">3. Чи өөрийн бичсэн дүн шинжилгээнд ямар нэмэлт санаа оруулах вэ?</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- STAGE 3: SELF-ASSESSMENT & TEACHER AI RUBRIC GRADING -->
    <section id="stage-3" class="stage-section hidden space-y-6">
      <div class="bg-white rounded-3xl mongol-frame overflow-hidden">
        <div class="bg-gradient-to-r from-slate-900 to-blue-950 text-white px-6 py-4 flex flex-wrap items-center justify-between gap-3">
          <div>
            <span class="text-xs font-bold text-amber-400">3-Р ҮЕ ШАТ • ӨӨРИЙН ҮНЭЛГЭЭ БА AI РУБРИК ҮНЭЛГЭЭ</span>
            <h2 class="text-lg font-bold">Сурагчийн өөрийн үнэлгээ ба Багшийн AI рубрик оноожуулалт</h2>
          </div>
          <button onclick="gradeAllWithAiRubric()" class="px-5 py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-600 text-white text-xs font-extrabold shadow-lg transition">
            🎓 Бүх сурагчийг AI Рубрикээр үнэлэх
          </button>
        </div>

        <div class="p-6 grid grid-cols-1 lg:grid-cols-12 gap-6">
          <!-- Left: Student Self-Assessment -->
          <div class="lg:col-span-5 bg-amber-50/60 rounded-2xl p-5 border border-amber-200 space-y-4">
            <h3 class="text-sm font-extrabold text-slate-900">🪞 Сурагчийн өөрийн үнэлгээ (1–5 оноо)</h3>
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">Сурагч сонгох:</label>
              <select id="self-student-select" onchange="loadSelfAssessmentForm()" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-bold"></select>
            </div>
            <div id="self-student-work" class="p-3 rounded-xl bg-white border border-slate-200 text-xs text-slate-700 italic"></div>

            <div class="space-y-2.5 text-xs">
              <div class="flex items-center justify-between bg-white p-2.5 rounded-xl border border-slate-200">
                <span class="font-semibold">1. Зохиомж, хөдөлгөөн</span>
                <select id="self-c1" class="border rounded-lg px-2 py-1 font-bold text-amber-700">
                  <option value="5">5 оноо</option><option value="4" selected>4 оноо</option><option value="3">3 оноо</option><option value="2">2 оноо</option><option value="1">1 оноо</option>
                </select>
              </div>
              <div class="flex items-center justify-between bg-white p-2.5 rounded-xl border border-slate-200">
                <span class="font-semibold">2. Өнгөний шийдэл</span>
                <select id="self-c2" class="border rounded-lg px-2 py-1 font-bold text-amber-700">
                  <option value="5">5 оноо</option><option value="4" selected>4 оноо</option><option value="3">3 оноо</option><option value="2">2 оноо</option><option value="1">1 оноо</option>
                </select>
              </div>
              <div class="flex items-center justify-between bg-white p-2.5 rounded-xl border border-slate-200">
                <span class="font-semibold">3. Утга санаа, сэтгэлгээ</span>
                <select id="self-c3" class="border rounded-lg px-2 py-1 font-bold text-amber-700">
                  <option value="5">5 оноо</option><option value="4" selected>4 оноо</option><option value="3">3 оноо</option><option value="2">2 оноо</option><option value="1">1 оноо</option>
                </select>
              </div>
              <div class="flex items-center justify-between bg-white p-2.5 rounded-xl border border-slate-200">
                <span class="font-semibold">4. Бүтээлийн уялдаа</span>
                <select id="self-c4" class="border rounded-lg px-2 py-1 font-bold text-amber-700">
                  <option value="5">5 оноо</option><option value="4" selected>4 оноо</option><option value="3">3 оноо</option><option value="2">2 оноо</option><option value="1">1 оноо</option>
                </select>
              </div>
            </div>

            <button onclick="saveSelfAssessmentScore()" class="w-full py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-amber-300 text-xs font-bold transition">
              ✅ Өөрийн үнэлгээг хадгалах
            </button>
          </div>

          <!-- Right: Teacher Rubric & AI Graded Cards -->
          <div class="lg:col-span-7 space-y-4">
            <div class="bg-slate-50 rounded-2xl p-4 border border-slate-200 space-y-2">
              <label class="block text-xs font-extrabold text-slate-800">📋 Багшийн үнэлгээний рубрик (Нийт 20 оноо):</label>
              <textarea id="ai-rubric-criteria" rows="3" class="w-full p-3 rounded-xl border border-slate-300 bg-white text-xs leading-relaxed">1. Зохиомж ба хөдөлгөөн (0-5): Хоёр азарганы динамик байрлал, тэмцлийг тайлбарласан байдал.
2. Өнгө ба уур амьсгал (0-5): Дулаан, хүйтэн өнгөний ялгарал, тоос шорооны дүрслэл.
3. Утга санаа ба соёл (0-5): Монгол адууны хийморь, бүтээлийн гүн санааг нээсэн байдал.
4. Бүтээлийн уялдаа (0-5): Зөвхөн бүтээлд төвлөрч, оновчтой үг хэллэг ашигласан байдал.</textarea>
            </div>

            <div id="ai-rubric-results-grid" class="grid grid-cols-1 md:grid-cols-2 gap-3.5"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- STAGE 4: ALL CLASS HORSES RACING ON REALISTIC STEPPE + TEACHER AUDIO -->
    <section id="stage-4" class="stage-section hidden space-y-6">
      <div class="bg-white rounded-3xl mongol-frame overflow-hidden">
        <div class="bg-gradient-to-r from-amber-600 via-amber-500 to-yellow-600 text-slate-950 px-6 py-4 flex flex-wrap items-center justify-between gap-3">
          <div>
            <span class="text-xs font-black bg-slate-950 text-amber-400 px-2.5 py-0.5 rounded-md">4-Р ҮЕ ШАТ • АНГИЙН НИЙТ МОРЬДЫН УРАЛДААН</span>
            <h2 class="text-lg font-extrabold mt-1">Сурагчдын зурсан морьдыг тал нутагт уралдуулж бичлэг үүсгэх</h2>
          </div>
        </div>

        <div class="p-6 grid grid-cols-1 lg:grid-cols-12 gap-6">
          <!-- Controls -->
          <div class="lg:col-span-4 space-y-4">
            <div class="bg-slate-50 rounded-2xl p-4 border border-slate-200 space-y-2.5">
              <h3 class="text-xs font-extrabold text-slate-900">📸 Сурагчийн зурсан морь нэмэх</h3>
              <input id="horse-uploader-name" type="text" placeholder="Зураач сурагчийн нэр..." class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs" />
              <label class="w-full py-2.5 px-3 rounded-xl bg-slate-900 hover:bg-slate-800 text-amber-300 text-xs font-bold flex items-center justify-center gap-2 cursor-pointer transition">
                <span>🐎 Морьны зураг оруулах</span>
                <input type="file" accept="image/*" class="hidden" onchange="handleTeacherHorseUpload(event)" />
              </label>
            </div>

            <!-- Horse List -->
            <div class="bg-white rounded-2xl border border-slate-200 p-4 space-y-2.5">
              <div class="flex items-center justify-between">
                <span class="text-xs font-bold text-slate-800">Уралдаанд орсон морьд (<span id="horse-list-count">0</span>)</span>
                <button onclick="restoreSampleHorses()" class="text-[11px] text-amber-700 font-bold hover:underline">Жишээ сэргээх</button>
              </div>
              <div id="horse-cards-list" class="max-h-52 overflow-y-auto space-y-2 pr-1"></div>
            </div>

            <!-- Audio & Video Export -->
            <div class="bg-slate-900 text-white rounded-2xl p-4 space-y-3">
              <div class="flex items-center justify-between text-xs">
                <span class="text-slate-300">Арын хөгжим / Туурайн чимээ:</span>
                <button onclick="toggleRaceAudio()" id="btn-race-audio" class="px-3 py-1 rounded-lg bg-amber-500 text-slate-950 font-bold">
                  🔊 Ая асаах
                </button>
              </div>

              <label class="w-full py-2 px-3 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-600 text-amber-300 text-xs font-bold flex items-center justify-center gap-2 cursor-pointer transition">
                <span>🎶 Багш арын ая оруулах (MP3/WAV)</span>
                <input type="file" accept="audio/*" class="hidden" onchange="handleTeacherAudioFile(event)" />
              </label>
              <div id="custom-audio-status" class="text-[11px] text-emerald-400 hidden text-center"></div>

              <button onclick="downloadRaceVideo()" id="btn-download-video" class="w-full py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-extrabold shadow transition">
                🎥 Уралдааны бичлэг татах (.webm)
              </button>
            </div>
          </div>

          <!-- Realistic Steppe Race Canvas -->
          <div class="lg:col-span-8 space-y-3">
            <div class="relative rounded-2xl overflow-hidden border-4 border-slate-900 shadow-2xl bg-slate-950 aspect-video w-full">
              <canvas id="steppe-race-canvas" class="w-full h-full block"></canvas>
              <div class="absolute top-3 left-3 bg-slate-950/75 px-3 py-1 rounded-lg border border-amber-500/40 text-[11px] font-bold text-amber-300">
                🐎 АНГИЙН НИЙТ ХҮҮХДҮҮДИЙН МОРЬДЫН УРАЛДААН
              </div>
              <button onclick="toggleRacePause()" id="btn-race-pause" class="absolute bottom-3 right-3 px-3 py-1.5 rounded-lg bg-slate-950/80 text-white text-xs font-bold border border-slate-700">
                ⏸ Түр зогсоох
              </button>
            </div>
            <p class="text-xs text-slate-600 bg-amber-50 border border-amber-200 rounded-xl p-3">
              <strong>Тайлбар:</strong> Сурагч бүрийн зурсан морьны цагаан дэвсгэр автоматаар цэвэрлэгдэж, зөвхөн морьны дүрслэл тал нутагт нэртэйгээ зэрэг уралдана.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- STAGE 5: PEER ASSESSMENT RUBRIC & UNIFIED GRADEBOOK -->
    <section id="stage-5" class="stage-section hidden space-y-6">
      <div class="bg-white rounded-3xl mongol-frame overflow-hidden">
        <div class="bg-gradient-to-r from-slate-900 to-slate-800 text-white px-6 py-4">
          <span class="text-xs font-bold text-amber-400">5-Р ҮЕ ШАТ • НАЙЗЫН ҮНЭЛГЭЭ БА НЭГДСЭН ДҮН</span>
          <h2 class="text-lg font-bold">Ширээний найзын үнэлгээний рубрик ба Ангийн нэгдсэн үнэлгээ</h2>
        </div>

        <div class="p-6 space-y-6">
          <!-- Peer Assessment Guide & Detailed Rubric -->
          <div class="bg-amber-50/70 rounded-2xl p-5 border border-amber-200 space-y-4">
            <h3 class="text-sm font-extrabold text-slate-900">🤝 Ширээний найзын бүтээлийг үнэлэх зааварчилгаа ба Рубрик</h3>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-3 text-xs">
              <div class="bg-white p-3.5 rounded-xl border border-amber-200">
                <strong class="text-amber-800 block mb-1">Алхам 1: Анхааралтай ажиглах</strong>
                Ширээний найзынхаа зурсан морьны биеийн харьцаа, хөдөлгөөн, зураасны эрчийг сайн харна.
              </div>
              <div class="bg-white p-3.5 rounded-xl border border-amber-200">
                <strong class="text-amber-800 block mb-1">Алхам 2: Рубрикээр оноо өгөх</strong>
                Доорх 4 шалгуур тус бүрээр 1–5 оноог шударгаар сонгож үнэлнэ.
              </div>
              <div class="bg-white p-3.5 rounded-xl border border-amber-200">
                <strong class="text-amber-800 block mb-1">Алхам 3: Урмын үг бичих</strong>
                Найзынхаа бүтээлийн хамгийн их таалагдсан давуу талыг магтан бичнэ.
              </div>
            </div>

            <div class="overflow-x-auto">
              <table class="w-full text-xs text-left border-collapse bg-white rounded-xl overflow-hidden border border-slate-200">
                <thead>
                  <tr class="bg-slate-900 text-amber-300">
                    <th class="p-3">Шалгуур үзүүлэлт</th>
                    <th class="p-3">5 оноо (Маш сайн)</th>
                    <th class="p-3">3–4 оноо (Сайн / Дунд)</th>
                    <th class="p-3">1–2 оноо (Сайжруулах)</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-200">
                  <tr>
                    <td class="p-3 font-bold">1. Морьны биеийн хэлбэр, харьцаа</td>
                    <td class="p-3">Толгой, их бие, хөлний харьцаа маш зөв, бодит дүрслэлтэй.</td>
                    <td class="p-3">Ерөнхий хэлбэр зөв боловч зарим хэсгийн харьцаа бага зэрэг зөрүүтэй.</td>
                    <td class="p-3">Биеийн харьцааг дахин ажиглаж засах шаардлагатай.</td>
                  </tr>
                  <tr>
                    <td class="p-3 font-bold">2. Хөдөлгөөн ба эрч хүч</td>
                    <td class="p-3">Давхиж буй хурд, дэл сүүлний намирах хөдөлгөөн амьд харагдана.</td>
                    <td class="p-3">Хөдөлгөөний чиглэл харагдавч хөшүүн талтай.</td>
                    <td class="p-3">Хөдөлгөөнгүй зогсож буй мэт дүрслэгдсэн.</td>
                  </tr>
                  <tr>
                    <td class="p-3 font-bold">3. Өнгө, зураасны илэрхийлэл</td>
                    <td class="p-3">Зураас тод, өнгөний зохицол уран сайхны мэдрэмжтэй.</td>
                    <td class="p-3">Өнгө будалт жигд боловч ялгарал багатай.</td>
                    <td class="p-3">Дутуу будсан эсвэл зураас бүдэг.</td>
                  </tr>
                  <tr>
                    <td class="p-3 font-bold">4. Бүтээлч байдал, нямбай ажиллагаа</td>
                    <td class="p-3">Өөрийн өвөрмөц санааг тусгаж цэвэр нямбай гүйцэтгэсэн.</td>
                    <td class="p-3">Ерөнхийдөө цэвэр гүйцэтгэсэн.</td>
                    <td class="p-3">Яарч дутуу гүйцэтгэсэн.</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          <!-- Peer Evaluation Form + Unified Gradebook -->
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
            <div class="lg:col-span-4 bg-slate-50 rounded-2xl p-5 border border-slate-200 space-y-3">
              <h4 class="text-sm font-extrabold text-slate-900">✍️ Найзын үнэлгээ оруулах</h4>
              <input id="peer-evaluator-name" type="text" placeholder="Таны нэр..." class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs" />
              <select id="peer-target-select" class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs font-bold"></select>
              <div class="grid grid-cols-2 gap-2 text-xs">
                <label class="bg-white p-2 rounded-xl border">1. Харьцаа: <input id="pr-1" type="number" min="1" max="5" value="5" class="w-12 font-bold text-right" /></label>
                <label class="bg-white p-2 rounded-xl border">2. Хөдөлгөөн: <input id="pr-2" type="number" min="1" max="5" value="4" class="w-12 font-bold text-right" /></label>
                <label class="bg-white p-2 rounded-xl border">3. Өнгө: <input id="pr-3" type="number" min="1" max="5" value="5" class="w-12 font-bold text-right" /></label>
                <label class="bg-white p-2 rounded-xl border">4. Нямбай: <input id="pr-4" type="number" min="1" max="5" value="5" class="w-12 font-bold text-right" /></label>
              </div>
              <textarea id="peer-comment-input" rows="2" placeholder="Найздаа хэлэх урмын үг..." class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs"></textarea>
              <button onclick="submitTeacherPeerReview()" class="w-full py-2.5 rounded-xl bg-amber-600 hover:bg-amber-700 text-white text-xs font-bold shadow transition">
                🤝 Найзын үнэлгээг хадгалах
              </button>
            </div>

            <div class="lg:col-span-8 overflow-x-auto">
              <table class="w-full text-xs text-left border-collapse bg-white rounded-2xl overflow-hidden border border-slate-200">
                <thead>
                  <tr class="bg-slate-900 text-amber-300">
                    <th class="p-3.5">Сурагчийн нэр</th>
                    <th class="p-3.5 text-center">Өөрийн үнэлгээ</th>
                    <th class="p-3.5 text-center">AI Рубрик</th>
                    <th class="p-3.5 text-center">Найзын үнэлгээ</th>
                    <th class="p-3.5">Найзын урмын үг</th>
                  </tr>
                </thead>
                <tbody id="gradebook-tbody" class="divide-y divide-slate-200"></tbody>
              </table>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- ==================== STUDENT QR MODE VIEW ==================== -->
  <main id="student-view" class="hidden flex-1 max-w-xl w-full mx-auto px-4 py-6 space-y-5">
    <div class="bg-gradient-to-r from-slate-900 to-slate-800 text-white rounded-3xl p-5 shadow-lg border-b-4 border-amber-500">
      <span class="text-[11px] font-bold uppercase tracking-wider text-amber-400">📱 Сурагчийн 3 үйлдэлт горим</span>
      <h2 id="st-mode-title" class="text-lg font-serif-title font-bold mt-0.5">Б. Шарав — “Азарганы ноцолдоон”</h2>
      <p class="text-xs text-slate-300 mt-1">Доорх 3 алхмыг гүйцэтгэж багшийн самбар руу шууд илгээнэ үү.</p>
    </div>

    <!-- Action 1: Artwork Analysis -->
    <div class="bg-white rounded-3xl p-5 mongol-frame space-y-3">
      <div class="flex items-center gap-2">
        <span class="w-6 h-6 rounded-full bg-amber-500 text-slate-950 font-black text-xs flex items-center justify-center">1</span>
        <h3 class="text-sm font-extrabold text-slate-900">Бүтээлийн дүн шинжилгээ бичих</h3>
      </div>
      <div class="rounded-2xl overflow-hidden border border-slate-200 bg-slate-950 aspect-[16/10] flex items-center justify-center">
        <canvas id="student-artwork-canvas" class="w-full h-full object-cover"></canvas>
        <img id="student-custom-artwork" src="" alt="Бүтээл" class="hidden w-full h-full object-contain" />
      </div>
      <div id="st-guiding-questions" class="bg-amber-50 p-3 rounded-xl border border-amber-200 text-xs text-slate-700 space-y-1"></div>
      <input id="st-input-name" type="text" placeholder="Таны нэр (Жишээ: Б.Тэмүүлэн) *" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
      <input id="st-input-seat" type="text" placeholder="Суудлын дугаар (Жишээ: 2-р ширээ)" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
      <textarea id="st-input-analysis" rows="4" placeholder="Зохиомж, өнгө, хөдөлгөөн, утга санааг бичнэ үү..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm"></textarea>
      <button onclick="studentSubmitAnalysis()" class="w-full py-3 rounded-xl bg-amber-600 hover:bg-amber-700 text-white font-bold text-sm shadow transition">
        📤 Дүн шинжилгээ илгээх
      </button>
    </div>

    <!-- Action 2: Upload Horse Drawing -->
    <div class="bg-white rounded-3xl p-5 mongol-frame space-y-3">
      <div class="flex items-center gap-2">
        <span class="w-6 h-6 rounded-full bg-blue-600 text-white font-black text-xs flex items-center justify-center">2</span>
        <h3 class="text-sm font-extrabold text-slate-900">Зурсан морьныхоо зургийг оруулах</h3>
      </div>
      <input id="st-horse-name" type="text" placeholder="Таны нэр (Морьны доор харагдана) *" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
      <label class="w-full py-3 px-4 rounded-xl bg-slate-900 text-amber-300 font-bold text-sm flex items-center justify-center gap-2 cursor-pointer">
        <span>📷 Утсаараа морьны зураг дарах / сонгох</span>
        <input type="file" accept="image/*" capture="environment" class="hidden" onchange="studentUploadHorse(event)" />
      </label>
      <img id="st-horse-preview" src="" alt="Таны морь" class="hidden w-full max-h-48 object-contain rounded-xl border border-slate-200 bg-slate-50" />
    </div>

    <!-- Action 3: Peer Evaluation -->
    <div class="bg-white rounded-3xl p-5 mongol-frame space-y-3">
      <div class="flex items-center gap-2">
        <span class="w-6 h-6 rounded-full bg-emerald-600 text-white font-black text-xs flex items-center justify-center">3</span>
        <h3 class="text-sm font-extrabold text-slate-900">Суудлын найзын зургийг рубрикээр үнэлэх</h3>
      </div>
      <input id="st-peer-from" type="text" placeholder="Таны нэр *" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm" />
      <select id="st-peer-to" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-bold bg-white"></select>
      <div class="grid grid-cols-2 gap-2 text-xs">
        <label class="bg-slate-50 p-2.5 rounded-xl border">1. Биеийн харьцаа:
          <select id="st-pr-1" class="mt-1 w-full font-bold border rounded p-1"><option value="5">5 - Маш сайн</option><option value="4" selected>4 - Сайн</option><option value="3">3 - Дунд</option><option value="2">2 - Сайжруулах</option></select>
        </label>
        <label class="bg-slate-50 p-2.5 rounded-xl border">2. Хөдөлгөөн, эрч:
          <select id="st-pr-2" class="mt-1 w-full font-bold border rounded p-1"><option value="5">5 - Маш сайн</option><option value="4" selected>4 - Сайн</option><option value="3">3 - Дунд</option><option value="2">2 - Сайжруулах</option></select>
        </label>
        <label class="bg-slate-50 p-2.5 rounded-xl border">3. Өнгө, зураас:
          <select id="st-pr-3" class="mt-1 w-full font-bold border rounded p-1"><option value="5">5 - Маш сайн</option><option value="4" selected>4 - Сайн</option><option value="3">3 - Дунд</option><option value="2">2 - Сайжруулах</option></select>
        </label>
        <label class="bg-slate-50 p-2.5 rounded-xl border">4. Нямбай байдал:
          <select id="st-pr-4" class="mt-1 w-full font-bold border rounded p-1"><option value="5">5 - Маш сайн</option><option value="4" selected>4 - Сайн</option><option value="3">3 - Дунд</option><option value="2">2 - Сайжруулах</option></select>
        </label>
      </div>
      <textarea id="st-peer-note" rows="2" placeholder="Найздаа хэлэх урмын үг..." class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm"></textarea>
      <button onclick="studentSubmitPeerReview()" class="w-full py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm shadow transition">
        🤝 Найзын үнэлгээг илгээх
      </button>
    </div>
  </main>

  <script>
    // =========================================================================
    // 1. STATE & STORAGE
    // =========================================================================
    const STORAGE_KEY = 'azarganii_notsoldoon_clean_v1';

    const DEFAULT_SUBMISSIONS = [
      {
        id: 'sub-1',
        name: 'Б.Тэмүүлэн',
        seat: '1-р эгнээ, 2-р ширээ',
        text: 'Б.Шарав зураач хоёр азарганы ширүүн тэмцэл, булчин шөрмөсний чангарал, босож буй тоос мананг диагональ зохиомжоор маш эрч хүчтэй илэрхийлжээ. Дулаан шар, хүрэн өнгө ба арын хүйтэн тэнгэрийн эрс тэс ялгарал нь монгол адууны хийморийг гайхалтай харуулсан байна.',
        selfScores: { c1: 5, c2: 4, c3: 5, c4: 5 },
        aiRubric: null,
        peerReview: { from: 'С.Мишээл', scores: [5, 5, 4, 5], note: 'Азарганы хөдөлгөөнийг маш амьд, хүчтэй зурсан байна!' }
      },
      {
        id: 'sub-2',
        name: 'С.Мишээл',
        seat: '1-р эгнээ, 3-р ширээ',
        text: 'Зургийн төв хэсэгт хоёр азарга өөд өөдөөсөө цоройн тулалдаж буй нь гурвалжин зохиомж үүсгэсэн байна. Шороон будгийн өвөрмөц өнгө, бийрийн нарийн таталт нь хөдөлгөөний хурдыг улам тодруулжээ.',
        selfScores: { c1: 4, c2: 5, c3: 4, c4: 5 },
        aiRubric: null,
        peerReview: { from: 'Б.Тэмүүлэн', scores: [5, 4, 5, 5], note: 'Өнгөний зохицол, зураас нь их цэвэрхэн болжээ.' }
      },
      {
        id: 'sub-3',
        name: 'Г.Номин-Эрдэнэ',
        seat: '2-р эгнээ, 1-р ширээ',
        text: 'Энэ зураг дээр хоёр морь ноцолдож байна. Нэг нь бор, нөгөө нь хар зүсмийн морь байна. Цаана нь уул, үүл харагдаж байгаа нь гоё зураг болжээ.',
        selfScores: { c1: 3, c2: 3, c3: 3, c4: 3 },
        aiRubric: null,
        peerReview: null
      },
      {
        id: 'sub-4',
        name: 'Э.Бат-Орших',
        seat: '3-р эгнээ, 2-р ширээ',
        text: 'Өчигдөр орой би найзуудтайгаа хөлбөмбөг тоглоод 3 гоол оруулсан. Дараа нь гэртээ харьж амттай хоол идсэн нь их гоё байлаа.',
        selfScores: { c1: 1, c2: 1, c3: 1, c4: 1 },
        aiRubric: null,
        peerReview: null
      }
    ];

    let appState = {
      config: {
        title: 'Б. Шарав — “Азарганы ноцолдоон”',
        meta: 'XX зууны эхэн • Монгол зураг, шороон будаг',
        questions: [
          '1. Хоёр азарганы хөдөлгөөн, хүч тэнцүү тэмцлийг ямар зохиомжоор илэрхийлсэн бэ?',
          '2. Зургийн өнгөний шийдэл, тоос шороо болон тэнгэрийн дүрслэл ямар уур амьсгал бүрдүүлж байна вэ?',
          '3. Зураач монгол адууны хийморь, байгалийн сүр хүчийг хэрхэн харуулсан бэ?'
        ],
        theory: 'Балдугийн Шаравын “Азарганы ноцолдоон” бүтээл нь монгол зургийн уламжлалт арга барилаар хоёр азарганы ширүүн тэмцэл, хөдөлгөөний эрч хүч, булчин шөрмөсний чангарал, босож буй тоос мананг диагональ зохиомж болон дулаан хүйтэн өнгөний эрс тэс ялгарлаар илэрхийлсэн сонгодог бүтээл юм.',
        customArtworkUrl: ''
      },
      submissions: JSON.parse(JSON.stringify(DEFAULT_SUBMISSIONS)),
      horses: []
    };

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify({
          config: appState.config,
          submissions: appState.submissions,
          horses: appState.horses
        }));
      } catch (e) {}
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (parsed.config) appState.config = { ...appState.config, ...parsed.config };
          if (Array.isArray(parsed.submissions)) appState.submissions = parsed.submissions;
          if (Array.isArray(parsed.horses)) appState.horses = parsed.horses;
        }
      } catch (e) {}
    }

    function escapeHtml(str) {
      return String(str || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    function showToast(msg, type = 'info') {
      const container = document.getElementById('toast-container');
      if (!container) return;
      const el = document.createElement('div');
      const styles = {
        success: 'bg-emerald-900 border-emerald-400 text-emerald-50',
        error: 'bg-rose-900 border-rose-400 text-rose-50',
        info: 'bg-slate-900 border-amber-400 text-amber-50'
      };
      el.className = `pointer-events-auto px-4 py-3 rounded-xl border-l-4 shadow-xl text-xs font-bold flex items-center justify-between gap-2 ${styles[type] || styles.info}`;
      el.innerHTML = `<span>${escapeHtml(msg)}</span><button onclick="this.parentElement.remove()" class="opacity-70 hover:opacity-100">✕</button>`;
      container.appendChild(el);
      setTimeout(() => { if (el.parentElement) el.remove(); }, 4000);
    }

    // =========================================================================
    // 2. NAVIGATION & MODES
    // =========================================================================
    function switchAppMode(mode) {
      const teacherView = document.getElementById('teacher-view');
      const studentView = document.getElementById('student-view');
      const nav = document.getElementById('teacher-stage-nav');
      const btnT = document.getElementById('mode-btn-teacher');
      const btnS = document.getElementById('mode-btn-student');

      if (mode === 'student') {
        teacherView.classList.add('hidden');
        nav.classList.add('hidden');
        studentView.classList.remove('hidden');
        btnS.className = 'px-3.5 py-1.5 rounded-lg text-xs font-bold bg-amber-500 text-slate-950 shadow transition';
        btnT.className = 'px-3.5 py-1.5 rounded-lg text-xs font-bold text-slate-300 hover:text-white transition';
        syncStudentViewUI();
      } else {
        studentView.classList.add('hidden');
        teacherView.classList.remove('hidden');
        nav.classList.remove('hidden');
        btnT.className = 'px-3.5 py-1.5 rounded-lg text-xs font-bold bg-amber-500 text-slate-950 shadow transition';
        btnS.className = 'px-3.5 py-1.5 rounded-lg text-xs font-bold text-slate-300 hover:text-white transition';
      }
    }

    function switchStage(num) {
      document.querySelectorAll('.stage-section').forEach(s => s.classList.add('hidden'));
      const target = document.getElementById(`stage-${num}`);
      if (target) target.classList.remove('hidden');

      document.querySelectorAll('.stage-pill').forEach(b => {
        b.classList.remove('active');
        b.classList.add('bg-slate-900', 'text-slate-300');
      });
      const activeBtn = document.getElementById(`stage-btn-${num}`);
      if (activeBtn) {
        activeBtn.classList.add('active');
        activeBtn.classList.remove('bg-slate-900', 'text-slate-300');
      }

      if (num === 3) {
        populateSelectors();
        renderAiRubricCards();
      }
      if (num === 4) {
        resizeRaceCanvas();
        renderHorseCardsList();
      }
      if (num === 5) {
        populateSelectors();
        renderGradebook();
      }
    }

    // =========================================================================
    // 3. ARTWORK DRAWING, CONFIG & QR CODE
    // =========================================================================
    function drawStallionIllustration(canvasId) {
      const canvas = document.getElementById(canvasId);
      if (!canvas) return;
      const ctx = canvas.getContext('2d');
      canvas.width = 800;
      canvas.height = 500;

      const grad = ctx.createLinearGradient(0, 0, 0, 500);
      grad.addColorStop(0, '#1e293b');
      grad.addColorStop(0.5, '#92400e');
      grad.addColorStop(1, '#451a03');
      ctx.fillStyle = grad;
      ctx.fillRect(0, 0, 800, 500);

      // Mountains
      ctx.fillStyle = 'rgba(15, 23, 42, 0.55)';
      ctx.beginPath();
      ctx.moveTo(0, 320);
      ctx.lineTo(220, 200);
      ctx.lineTo(430, 290);
      ctx.lineTo(640, 180);
      ctx.lineTo(800, 280);
      ctx.lineTo(800, 500);
      ctx.lineTo(0, 500);
      ctx.fill();

      // Golden dust glow
      for (let i = 0; i < 12; i++) {
        ctx.fillStyle = 'rgba(253, 230, 138, 0.08)';
        ctx.beginPath();
        ctx.arc(240 + i * 28, 360 + Math.sin(i) * 20, 55, 0, Math.PI * 2);
        ctx.fill();
      }

      drawSingleStallion(ctx, 320, 300, 1, '#1c1917', '#d97706');
      drawSingleStallion(ctx, 480, 295, -1, '#7c2d12', '#fbbf24');

      ctx.fillStyle = '#fef3c7';
      ctx.font = 'bold 16px "Noto Serif", serif';
      ctx.fillText('“Азарганы ноцолдоон” — Монгол уран зураг', 24, 36);
    }

    function drawSingleStallion(ctx, x, y, dir, body, mane) {
      ctx.save();
      ctx.translate(x, y);
      ctx.scale(dir, 1);

      ctx.fillStyle = body;
      ctx.beginPath();
      ctx.ellipse(-10, -15, 62, 30, -0.5, 0, Math.PI * 2);
      ctx.fill();

      ctx.beginPath();
      ctx.moveTo(15, -40);
      ctx.quadraticCurveTo(50, -105, 80, -85);
      ctx.lineTo(98, -68);
      ctx.lineTo(75, -55);
      ctx.closePath();
      ctx.fill();

      ctx.strokeStyle = mane;
      ctx.lineWidth = 4;
      for (let i = 0; i < 4; i++) {
        ctx.beginPath();
        ctx.moveTo(35 - i * 6, -85 + i * 10);
        ctx.lineTo(-5 - i * 6, -75 + i * 10);
        ctx.stroke();
      }

      ctx.strokeStyle = body;
      ctx.lineWidth = 10;
      ctx.lineCap = 'round';
      ctx.beginPath();
      ctx.moveTo(-45, 10); ctx.lineTo(-68, 105);
      ctx.moveTo(-30, 15); ctx.lineTo(-35, 105);
      ctx.moveTo(25, -30); ctx.lineTo(88, -20);
      ctx.moveTo(20, -20); ctx.lineTo(78, 12);
      ctx.stroke();

      ctx.restore();
    }

    function applyConfigToUI() {
      const cfg = appState.config;
      document.getElementById('header-lesson-title').textContent = cfg.title;
      document.getElementById('display-artwork-title').textContent = cfg.title;
      document.getElementById('display-artwork-meta').textContent = cfg.meta;
      document.getElementById('cfg-title').value = cfg.title;
      document.getElementById('cfg-meta').value = cfg.meta;
      document.getElementById('cfg-questions').value = cfg.questions.join('\n');
      document.getElementById('cfg-theory').value = cfg.theory;

      const defCanvas = document.getElementById('default-artwork-canvas');
      const custImg = document.getElementById('custom-artwork-img');
      if (cfg.customArtworkUrl) {
        custImg.src = cfg.customArtworkUrl;
        custImg.classList.remove('hidden');
        defCanvas.classList.add('hidden');
      } else {
        custImg.classList.add('hidden');
        defCanvas.classList.remove('hidden');
        drawStallionIllustration('default-artwork-canvas');
      }
      syncStudentViewUI();
    }

    function saveTeacherLessonConfig() {
      appState.config.title = document.getElementById('cfg-title').value.trim() || 'Б. Шарав — “Азарганы ноцолдоон”';
      appState.config.meta = document.getElementById('cfg-meta').value.trim();
      appState.config.questions = document.getElementById('cfg-questions').value
        .split('\n')
        .map(q => q.trim())
        .filter(Boolean);
      appState.config.theory = document.getElementById('cfg-theory').value.trim();
      saveState();
      applyConfigToUI();
      showToast('Багшийн тохиргоо болон онолын өгөгдөл хадгалагдлаа!', 'success');
    }

    function handleTeacherArtworkChange(e) {
      const file = e.target.files && e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function(ev) {
        appState.config.customArtworkUrl = ev.target.result;
        saveState();
        applyConfigToUI();
        showToast('Уран бүтээлийн зураг солигдлоо!', 'success');
      };
      reader.readAsDataURL(file);
    }

    function initQrCode() {
      const container = document.getElementById('qrcode-container');
      const urlInput = document.getElementById('student-qr-url');
      if (!container || !urlInput) return;

      let shareUrl = 'https://art-lesson.edu.mn/azarga?mode=student#student';
      const href = window.location.href || '';
      if (/^https?:\/\//i.test(href)) {
        try {
          const u = new URL(href);
          u.searchParams.set('mode', 'student');
          u.hash = 'student';
          shareUrl = u.toString();
        } catch (e) {}
      }

      urlInput.value = shareUrl;
      container.innerHTML = '';
      if (typeof QRCode !== 'undefined') {
        new QRCode(container, {
          text: shareUrl,
          width: 112,
          height: 112,
          colorDark: '#1A2436',
          colorLight: '#ffffff',
          correctLevel: QRCode.CorrectLevel.M
        });
      }
    }

    function copyStudentQrUrl() {
      const inp = document.getElementById('student-qr-url');
      if (!inp) return;
      inp.select();
      document.execCommand('copy');
      showToast('Сурагчийн холбоос хуулагдлаа!', 'success');
    }

    function clearSampleLessonData() {
      appState.submissions = [];
      appState.horses = [];
      saveState();
      renderStage1Submissions();
      populateSelectors();
      renderAiRubricCards();
      renderHorseCardsList();
      renderGradebook();
      showToast('Бүх жишээ өгөгдөл цэвэрлэгдлээ. Ангийн сурагчдын хариуг хүлээн авахад бэлэн!', 'success');
    }

    // =========================================================================
    // 4. SUBMISSIONS & STAGE 2 AI FILTERING
    // =========================================================================
    function addQuickSubmission() {
      const name = document.getElementById('quick-sub-name').value.trim();
      const seat = document.getElementById('quick-sub-seat').value.trim() || 'Ангиас';
      const text = document.getElementById('quick-sub-text').value.trim();
      if (!name || !text) {
        showToast('Сурагчийн нэр болон дүн шинжилгээг бичнэ үү.', 'error');
        return;
      }
      appState.submissions.unshift({
        id: 'sub-' + Date.now(),
        name,
        seat,
        text,
        selfScores: { c1: 4, c2: 4, c3: 4, c4: 4 },
        aiRubric: null,
        peerReview: null
      });
      document.getElementById('quick-sub-name').value = '';
      document.getElementById('quick-sub-text').value = '';
      saveState();
      renderStage1Submissions();
      populateSelectors();
      showToast(`${name} сурагчийн дүн шинжилгээ нэмэгдлээ!`, 'success');
    }

    function deleteSubmission(id) {
      appState.submissions = appState.submissions.filter(s => s.id !== id);
      saveState();
      renderStage1Submissions();
      populateSelectors();
      renderGradebook();
    }

    function renderStage1Submissions() {
      const grid = document.getElementById('stage1-submissions-grid');
      const countLbl = document.getElementById('sub-count-label');
      if (!grid) return;
      countLbl.textContent = appState.submissions.length;
      grid.innerHTML = '';

      if (appState.submissions.length === 0) {
        grid.innerHTML = `<div class="col-span-full text-center py-8 text-xs text-slate-400 bg-slate-50 rounded-2xl border border-dashed border-slate-300">Одоогоор дүн шинжилгээ ирээгүй байна. Сурагчид QR кодоор орж илгээнэ үү.</div>`;
        return;
      }

      appState.submissions.forEach(s => {
        const card = document.createElement('div');
        card.className = 'bg-slate-50 rounded-2xl p-4 border border-slate-200 space-y-2 relative';
        card.innerHTML = `
          <div class="flex items-start justify-between gap-2">
            <div>
              <div class="font-bold text-sm text-slate-900">${escapeHtml(s.name)}</div>
              <div class="text-[11px] text-slate-500">${escapeHtml(s.seat)}</div>
            </div>
            <button onclick="deleteSubmission('${s.id}')" class="text-slate-400 hover:text-rose-600 text-xs font-bold px-1.5 py-0.5 rounded" title="Устгах">✕</button>
          </div>
          <p class="text-xs text-slate-700 leading-relaxed bg-white p-3 rounded-xl border border-slate-100">“${escapeHtml(s.text)}”</p>
        `;
        grid.appendChild(card);
      });
    }

    function runAiFilterComparison() {
      if (appState.submissions.length < 2) {
        showToast('Шүүлт хийхийн тулд дор хаяж 2 сурагчийн дүн шинжилгээ шаардлагатай.', 'error');
        return;
      }

      const theoryWords = appState.config.theory.toLowerCase().split(/[\s,."“”]+/).filter(w => w.length > 3);
      let scored = appState.submissions.map(s => {
        const lower = s.text.toLowerCase();
        let matches = 0;
        theoryWords.forEach(w => { if (lower.includes(w)) matches++; });
        const offTopic = lower.includes('хөлбөмбөг') || lower.includes('сагсан бөмбөг') || lower.includes('тоглоом') || matches === 0;
        return { sub: s, relevance: offTopic ? -10 : matches * 10 + s.text.length * 0.05 };
      });

      scored.sort((a, b) => b.relevance - a.relevance);
      const best = scored[0].sub;
      const irrelevant = scored[scored.length - 1].sub;

      document.getElementById('ai-best-author').textContent = `${best.name} (${best.seat})`;
      document.getElementById('ai-best-text').textContent = `“${best.text}”`;
      document.getElementById('ai-best-reason').textContent = 'Багшийн оруулсан онолын өгөгдөлтэй нягт уялдаж, зохиомж, өнгөний ялгарал, хөдөлгөөнийг оновчтой задлан шинжилсэн.';

      document.getElementById('ai-irr-author').textContent = `${irrelevant.name} (${irrelevant.seat})`;
      document.getElementById('ai-irr-text').textContent = `“${irrelevant.text}”`;
      document.getElementById('ai-irr-reason').textContent = 'Бүтээлийн онолын өгөгдөл болон зургийн агуулгад огт хамааралгүй зүйл бичсэн байна.';

      document.getElementById('ai-filter-result-box').classList.remove('hidden');
      showToast('AI онолын өгөгдөлд тулгуурлан 2 жишээг ялгалаа!', 'success');
    }

    // =========================================================================
    // 5. STAGE 3: SELF-ASSESSMENT & AI RUBRIC GRADING
    // =========================================================================
    function populateSelectors() {
      const selfSel = document.getElementById('self-student-select');
      const peerSel = document.getElementById('peer-target-select');
      const stPeerSel = document.getElementById('st-peer-to');

      [selfSel, peerSel, stPeerSel].forEach(sel => {
        if (!sel) return;
        const prev = sel.value;
        sel.innerHTML = '';
        if (appState.submissions.length === 0) {
          sel.innerHTML = '<option value="">Сурагч алга</option>';
          return;
        }
        appState.submissions.forEach(s => {
          const opt = document.createElement('option');
          opt.value = s.id;
          opt.textContent = s.name;
          sel.appendChild(opt);
        });
        if (prev && appState.submissions.some(s => s.id === prev)) sel.value = prev;
      });
      loadSelfAssessmentForm();
    }

    function loadSelfAssessmentForm() {
      const sel = document.getElementById('self-student-select');
      const workBox = document.getElementById('self-student-work');
      if (!sel || !workBox) return;
      const sub = appState.submissions.find(s => s.id === sel.value);
      if (!sub) {
        workBox.textContent = 'Сурагч сонгоно уу.';
        return;
      }
      workBox.textContent = `“${sub.text}”`;
      document.getElementById('self-c1').value = sub.selfScores?.c1 || 4;
      document.getElementById('self-c2').value = sub.selfScores?.c2 || 4;
      document.getElementById('self-c3').value = sub.selfScores?.c3 || 4;
      document.getElementById('self-c4').value = sub.selfScores?.c4 || 4;
    }

    function saveSelfAssessmentScore() {
      const id = document.getElementById('self-student-select').value;
      const sub = appState.submissions.find(s => s.id === id);
      if (!sub) return;
      sub.selfScores = {
        c1: Number(document.getElementById('self-c1').value),
        c2: Number(document.getElementById('self-c2').value),
        c3: Number(document.getElementById('self-c3').value),
        c4: Number(document.getElementById('self-c4').value)
      };
      saveState();
      renderAiRubricCards();
      renderGradebook();
      showToast(`${sub.name} сурагчийн өөрийн үнэлгээ хадгалагдлаа!`, 'success');
    }

    function gradeAllWithAiRubric() {
      if (appState.submissions.length === 0) {
        showToast('Үнэлэх сурагч одоогоор алга.', 'error');
        return;
      }
      const theoryWords = appState.config.theory.toLowerCase().split(/[\s,."“”]+/).filter(w => w.length > 3);

      appState.submissions.forEach(s => {
        const lower = s.text.toLowerCase();
        let hits = 0;
        theoryWords.forEach(w => { if (lower.includes(w)) hits++; });

        if (lower.includes('хөлбөмбөг') || lower.includes('сагсан') || hits === 0) {
          s.aiRubric = {
            scores: [0, 0, 0, 1],
            total: 1,
            note: 'Бүтээлд хамааралгүй хариулт тул бүтээлээ дахин ажиглаж бичнэ үү.'
          };
        } else if (hits >= 4 && s.text.length > 160) {
          s.aiRubric = {
            scores: [5, 5, 4, 5],
            total: 19,
            note: 'Онолын мэдлэгтэй уялдуулан зохиомж, өнгөний ялгарлыг маш сайн тайлбарласан.'
          };
        } else {
          s.aiRubric = {
            scores: [4, 3, 4, 4],
            total: 15,
            note: 'Гол санааг зөв ойлгосон боловч өнгө ба зохиомжийн задаргааг нэмэх хэрэгтэй.'
          };
        }
      });

      saveState();
      renderAiRubricCards();
      renderGradebook();
      showToast('Бүх сурагчийг AI Рубрикээр амжилттай үнэллээ!', 'success');
    }

    function renderAiRubricCards() {
      const grid = document.getElementById('ai-rubric-results-grid');
      if (!grid) return;
      grid.innerHTML = '';

      appState.submissions.forEach(s => {
        const selfSum = (s.selfScores?.c1 || 0) + (s.selfScores?.c2 || 0) + (s.selfScores?.c3 || 0) + (s.selfScores?.c4 || 0);
        const aiTotal = s.aiRubric ? `${s.aiRubric.total} / 20` : 'Үнэлээгүй';
        const card = document.createElement('div');
        card.className = 'bg-white rounded-2xl p-4 border border-slate-200 shadow-sm space-y-2';
        card.innerHTML = `
          <div class="flex items-center justify-between">
            <span class="font-bold text-sm text-slate-900">${escapeHtml(s.name)}</span>
            <span class="px-2.5 py-0.5 rounded-full text-xs font-extrabold ${s.aiRubric ? 'bg-emerald-100 text-emerald-800' : 'bg-slate-100 text-slate-500'}">AI: ${aiTotal}</span>
          </div>
          <div class="text-xs text-slate-600">Өөрийн үнэлгээ: <strong>${selfSum} / 20 оноо</strong></div>
          ${s.aiRubric ? `<p class="text-[11px] text-slate-700 bg-slate-50 p-2.5 rounded-xl border border-slate-100">${escapeHtml(s.aiRubric.note)}</p>` : ''}
        `;
        grid.appendChild(card);
      });
    }

    // =========================================================================
    // 6. STAGE 4: STEPPE HORSE RACE CANVAS & AUDIO
    // =========================================================================
    let loadedHorseImages = {};
    let racePlaying = true;
    let audioOn = false;
    let customAudioEl = null;
    let toneLoop = null;
    let raceDust = [];

    function removeWhiteBackground(dataUrl, callback) {
      const img = new Image();
      img.onload = function() {
        const c = document.createElement('canvas');
        c.width = img.width;
        c.height = img.height;
        const ctx = c.getContext('2d');
        ctx.drawImage(img, 0, 0);
        try {
          const imgData = ctx.getImageData(0, 0, c.width, c.height);
          const d = imgData.data;
          for (let i = 0; i < d.length; i += 4) {
            if (d[i] > 225 && d[i + 1] > 225 && d[i + 2] > 225) {
              d[i + 3] = 0;
            }
          }
          ctx.putImageData(imgData, 0, 0);
          callback(c.toDataURL('image/png'));
        } catch (e) {
          callback(dataUrl);
        }
      };
      img.src = dataUrl;
    }

    function createSampleHorseSprite(color, mane) {
      const c = document.createElement('canvas');
      c.width = 240;
      c.height = 170;
      const ctx = c.getContext('2d');

      ctx.save();
      ctx.translate(120, 90);
      // Tail
      ctx.strokeStyle = mane;
      ctx.lineWidth = 7;
      ctx.lineCap = 'round';
      ctx.beginPath();
      ctx.moveTo(-45, -5);
      ctx.quadraticCurveTo(-85, -20, -95, 22);
      ctx.stroke();

      // Body
      ctx.fillStyle = color;
      ctx.beginPath();
      ctx.ellipse(0, 0, 48, 22, -0.06, 0, Math.PI * 2);
      ctx.fill();

      // Neck & Head
      ctx.beginPath();
      ctx.moveTo(35, -8);
      ctx.quadraticCurveTo(65, -45, 88, -32);
      ctx.lineTo(102, -20);
      ctx.lineTo(84, -10);
      ctx.closePath();
      ctx.fill();

      // Galloping Legs
      ctx.strokeStyle = color;
      ctx.lineWidth = 7;
      ctx.beginPath();
      ctx.moveTo(-35, 14); ctx.lineTo(-68, 45);
      ctx.moveTo(-25, 16); ctx.lineTo(-45, 52);
      ctx.moveTo(32, 10); ctx.lineTo(72, 34);
      ctx.moveTo(25, 14); ctx.lineTo(54, 48);
      ctx.stroke();
      ctx.restore();

      return c.toDataURL('image/png');
    }

    function restoreSampleHorses() {
      const samples = [
        { student: 'Б.Тэмүүлэн', color: '#5c2614', mane: '#1c1917' },
        { student: 'С.Мишээл', color: '#1e293b', mane: '#09090b' },
        { student: 'Г.Номин-Эрдэнэ', color: '#b45309', mane: '#fef3c7' },
        { student: 'Д.Төгөлдөр', color: '#7c2d12', mane: '#292524' }
      ];
      appState.horses = samples.map((s, idx) => ({
        id: 'horse-' + idx,
        student: s.student,
        dataUrl: createSampleHorseSprite(s.color, s.mane),
        lane: 0.56 + idx * 0.085,
        x: (idx * 0.24) % 1,
        speed: 0.14 + (idx % 3) * 0.025,
        phase: idx * 1.3
      }));
      saveState();
      renderHorseCardsList();
      showToast('Жишээ 4 морийг уралдаанд орууллаа!', 'info');
    }

    function handleTeacherHorseUpload(e) {
      const file = e.target.files && e.target.files[0];
      if (!file) return;
      const studentName = document.getElementById('horse-uploader-name').value.trim() || `Сурагч #${appState.horses.length + 1}`;
      const reader = new FileReader();
      reader.onload = function(ev) {
        removeWhiteBackground(ev.target.result, (cleanDataUrl) => {
          const laneIdx = appState.horses.length % 5;
          appState.horses.push({
            id: 'horse-' + Date.now(),
            student: studentName,
            dataUrl: cleanDataUrl,
            lane: 0.56 + laneIdx * 0.075,
            x: 0.05,
            speed: 0.15 + (laneIdx % 3) * 0.02,
            phase: Math.random() * 6
          });
          document.getElementById('horse-uploader-name').value = '';
          saveState();
          renderHorseCardsList();
          showToast(`${studentName} сурагчийн морь уралдаанд нэмэгдлээ!`, 'success');
        });
      };
      reader.readAsDataURL(file);
    }

    function removeHorseItem(id) {
      appState.horses = appState.horses.filter(h => h.id !== id);
      saveState();
      renderHorseCardsList();
    }

    function updateHorseStudentName(id, val) {
      const h = appState.horses.find(item => item.id === id);
      if (h) {
        h.student = val.trim() || 'Сурагч';
        saveState();
      }
    }

    function renderHorseCardsList() {
      const list = document.getElementById('horse-cards-list');
      const countEl = document.getElementById('horse-list-count');
      if (!list) return;
      countEl.textContent = appState.horses.length;
      list.innerHTML = '';

      appState.horses.forEach(h => {
        if (!loadedHorseImages[h.id] || loadedHorseImages[h.id].src !== h.dataUrl) {
          const img = new Image();
          img.src = h.dataUrl;
          loadedHorseImages[h.id] = img;
        }
        const row = document.createElement('div');
        row.className = 'flex items-center justify-between gap-2 bg-slate-50 p-2 rounded-xl border border-slate-200';
        row.innerHTML = `
          <div class="flex items-center gap-2 overflow-hidden flex-1">
            <img src="${h.dataUrl}" class="w-10 h-8 object-contain rounded bg-white border border-slate-200 shrink-0" />
            <input type="text" value="${escapeHtml(h.student)}" onchange="updateHorseStudentName('${h.id}', this.value)" class="text-xs font-bold text-slate-800 bg-transparent border-b border-transparent focus:border-amber-500 outline-none truncate w-full" />
          </div>
          <button onclick="removeHorseItem('${h.id}')" class="text-slate-400 hover:text-rose-600 text-xs font-bold px-1">✕</button>
        `;
        list.appendChild(row);
      });
    }

    function resizeRaceCanvas() {
      const canvas = document.getElementById('steppe-race-canvas');
      if (!canvas) return;
      const rect = canvas.parentElement.getBoundingClientRect();
      canvas.width = rect.width || 900;
      canvas.height = rect.height || 506;
    }

    function toggleRacePause() {
      racePlaying = !racePlaying;
      const btn = document.getElementById('btn-race-pause');
      if (btn) btn.textContent = racePlaying ? '⏸ Түр зогсоох' : '▶ Үргэлжлүүлэх';
    }

    function handleTeacherAudioFile(e) {
      const file = e.target.files && e.target.files[0];
      if (!file) return;
      const url = URL.createObjectURL(file);
      if (customAudioEl) {
        customAudioEl.pause();
      }
      customAudioEl = new Audio(url);
      customAudioEl.loop = true;
      const status = document.getElementById('custom-audio-status');
      status.textContent = `🎵 Сонгосон ая: ${file.name}`;
      status.classList.remove('hidden');
      if (audioOn) customAudioEl.play();
      showToast('Багшийн арын ая амжилттай орлоо!', 'success');
    }

    async function toggleRaceAudio() {
      const btn = document.getElementById('btn-race-audio');
      if (!audioOn) {
        audioOn = true;
        btn.textContent = '🔇 Ая унтраах';
        if (customAudioEl) {
          customAudioEl.play().catch(() => {});
        } else if (typeof Tone !== 'undefined') {
          try {
            await Tone.start();
            const drum = new Tone.MembraneSynth().toDestination();
            drum.volume.value = -12;
            let step = 0;
            toneLoop = new Tone.Loop(time => {
              if (!racePlaying) return;
              if (step % 4 === 0) drum.triggerAttackRelease('G1', '16n', time, 0.8);
              if (step % 4 === 1) drum.triggerAttackRelease('A1', '16n', time, 0.4);
              if (step % 4 === 2) drum.triggerAttackRelease('D2', '16n', time, 0.6);
              step++;
            }, '16n').start(0);
            Tone.Transport.bpm.value = 132;
            Tone.Transport.start();
          } catch (e) {}
        }
      } else {
        audioOn = false;
        btn.textContent = '🔊 Ая асаах';
        if (customAudioEl) customAudioEl.pause();
        if (typeof Tone !== 'undefined') {
          Tone.Transport.stop();
          if (toneLoop) toneLoop.dispose();
        }
      }
    }

    function downloadRaceVideo() {
      const canvas = document.getElementById('steppe-race-canvas');
      const btn = document.getElementById('btn-download-video');
      if (!canvas || !canvas.captureStream) {
        showToast('Таны хөтөч видео бичих боломжийг дэмжихгүй байна.', 'error');
        return;
      }
      racePlaying = true;
      btn.disabled = true;
      btn.textContent = '⏳ Бичлэг бэлтгэж байна (5 сек)...';

      const stream = canvas.captureStream(30);
      const recorder = new MediaRecorder(stream, { mimeType: 'video/webm' });
      const chunks = [];
      recorder.ondataavailable = ev => { if (ev.data.size > 0) chunks.push(ev.data); };
      recorder.onstop = () => {
        const blob = new Blob(chunks, { type: 'video/webm' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = 'Angiin_Mori_Uraldaan.webm';
        a.click();
        URL.revokeObjectURL(url);
        btn.disabled = false;
        btn.textContent = '🎥 Уралдааны бичлэг татах (.webm)';
        showToast('Уралдааны видео бичлэг татагдлаа!', 'success');
      };
      recorder.start();
      setTimeout(() => { if (recorder.state === 'recording') recorder.stop(); }, 5000);
    }

    let prevTimestamp = 0;
    function animateSteppeRace(ts) {
      if (!prevTimestamp) prevTimestamp = ts;
      const dt = Math.min((ts - prevTimestamp) / 1000, 0.05);
      prevTimestamp = ts;

      const canvas = document.getElementById('steppe-race-canvas');
      const stage4 = document.getElementById('stage-4');
      if (canvas && stage4 && !stage4.classList.contains('hidden')) {
        const ctx = canvas.getContext('2d');
        const W = canvas.width;
        const H = canvas.height;

        // 1. Sky
        const sky = ctx.createLinearGradient(0, 0, 0, H * 0.54);
        sky.addColorStop(0, '#0284c7');
        sky.addColorStop(0.65, '#7dd3fc');
        sky.addColorStop(1, '#fef3c7');
        ctx.fillStyle = sky;
        ctx.fillRect(0, 0, W, H * 0.54);

        // Sun glow
        const sun = ctx.createRadialGradient(W * 0.82, H * 0.22, 8, W * 0.82, H * 0.22, W * 0.18);
        sun.addColorStop(0, 'rgba(255, 251, 235, 0.95)');
        sun.addColorStop(1, 'rgba(253, 224, 71, 0)');
        ctx.fillStyle = sun;
        ctx.fillRect(0, 0, W, H * 0.54);

        // 2. Distant Blue Mountains
        ctx.fillStyle = '#475569';
        ctx.beginPath();
        ctx.moveTo(0, H * 0.52);
        ctx.lineTo(W * 0.2, H * 0.35);
        ctx.lineTo(W * 0.42, H * 0.46);
        ctx.lineTo(W * 0.68, H * 0.31);
        ctx.lineTo(W * 0.9, H * 0.43);
        ctx.lineTo(W, H * 0.38);
        ctx.lineTo(W, H * 0.54);
        ctx.fill();

        // 3. Green Steppe Ground
        const ground = ctx.createLinearGradient(0, H * 0.52, 0, H);
        ground.addColorStop(0, '#65a30d');
        ground.addColorStop(0.45, '#4d7c0f');
        ground.addColorStop(1, '#365314');
        ctx.fillStyle = ground;
        ctx.fillRect(0, H * 0.52, W, H * 0.48);

        // Steppe grass & wildflowers scrolling
        const scroll = (ts * 0.18) % W;
        ctx.fillStyle = 'rgba(254, 240, 138, 0.55)';
        for (let i = 0; i < 30; i++) {
          const fx = ((i * 73 - scroll) % W + W) % W;
          const fy = H * 0.56 + (i % 8) * (H * 0.05);
          ctx.beginPath();
          ctx.arc(fx, fy, 2.2, 0, Math.PI * 2);
          ctx.fill();
        }

        // 4. Racing Horses
        const sorted = [...appState.horses].sort((a, b) => a.lane - b.lane);
        sorted.forEach(h => {
          if (racePlaying) {
            h.x += h.speed * dt;
            if (h.x > 1.15) h.x = -0.15;
            h.phase += dt * 12;
          }

          const hx = h.x * (W + 140) - 70;
          const scale = 0.72 + (h.lane - 0.55) * 0.9;
          const bounce = Math.abs(Math.sin(h.phase)) * 12 * scale;
          const tilt = Math.cos(h.phase) * 0.07;
          const hy = h.lane * H - bounce;

          const drawW = 130 * scale;
          const drawH = 92 * scale;

          // Spawn dust
          if (racePlaying && Math.sin(h.phase) > 0.85 && Math.random() < 0.4) {
            raceDust.push({
              x: hx - drawW * 0.3,
              y: h.lane * H + drawH * 0.38,
              vx: -45 - Math.random() * 35,
              vy: -8 - Math.random() * 12,
              r: 5 * scale,
              a: 0.5
            });
          }

          // Shadow
          ctx.fillStyle = 'rgba(0,0,0,0.28)';
          ctx.beginPath();
          ctx.ellipse(hx, h.lane * H + drawH * 0.42, drawW * 0.38, 8 * scale, 0, 0, Math.PI * 2);
          ctx.fill();

          // Horse Image
          const img = loadedHorseImages[h.id];
          if (img && img.complete) {
            ctx.save();
            ctx.translate(hx, hy);
            ctx.rotate(tilt);
            ctx.drawImage(img, -drawW / 2, -drawH / 2, drawW, drawH);
            ctx.restore();
          }

          // Student Name Label below horse
          ctx.font = `bold ${Math.max(11, Math.round(12 * scale))}px Inter, sans-serif`;
          const tw = ctx.measureText(h.student).width + 14;
          const th = 19 * scale;
          const ty = hy + drawH / 2 + 4;

          ctx.fillStyle = 'rgba(15, 23, 42, 0.82)';
          ctx.beginPath();
          ctx.roundRect(hx - tw / 2, ty, tw, th, 7);
          ctx.fill();

          ctx.fillStyle = '#fde68a';
          ctx.textAlign = 'center';
          ctx.textBaseline = 'middle';
          ctx.fillText(h.student, hx, ty + th / 2);
        });

        // 5. Dust Particles
        for (let i = raceDust.length - 1; i >= 0; i--) {
          const p = raceDust[i];
          if (racePlaying) {
            p.x += p.vx * dt;
            p.y += p.vy * dt;
            p.r += 10 * dt;
            p.a -= 0.6 * dt;
          }
          if (p.a <= 0) {
            raceDust.splice(i, 1);
            continue;
          }
          ctx.fillStyle = `rgba(254, 243, 199, ${p.a})`;
          ctx.beginPath();
          ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
          ctx.fill();
        }
      }

      requestAnimationFrame(animateSteppeRace);
    }

    // =========================================================================
    // 7. STAGE 5: PEER REVIEW & GRADEBOOK
    // =========================================================================
    function submitTeacherPeerReview() {
      const from = document.getElementById('peer-evaluator-name').value.trim();
      const targetId = document.getElementById('peer-target-select').value;
      const note = document.getElementById('peer-comment-input').value.trim();
      if (!from || !targetId) {
        showToast('Үнэлгээ өгөгч болон найзын нэрийг сонгоно уу.', 'error');
        return;
      }
      const sub = appState.submissions.find(s => s.id === targetId);
      if (!sub) return;
      sub.peerReview = {
        from,
        scores: [
          Number(document.getElementById('pr-1').value || 5),
          Number(document.getElementById('pr-2').value || 5),
          Number(document.getElementById('pr-3').value || 5),
          Number(document.getElementById('pr-4').value || 5)
        ],
        note: note || 'Сайн зурсан байна!'
      };
      document.getElementById('peer-comment-input').value = '';
      saveState();
      renderGradebook();
      showToast(`${sub.name} сурагчид найзын үнэлгээ бүртгэгдлээ!`, 'success');
    }

    function renderGradebook() {
      const tbody = document.getElementById('gradebook-tbody');
      if (!tbody) return;
      tbody.innerHTML = '';

      appState.submissions.forEach(s => {
        const selfSum = (s.selfScores?.c1 || 0) + (s.selfScores?.c2 || 0) + (s.selfScores?.c3 || 0) + (s.selfScores?.c4 || 0);
        const aiSum = s.aiRubric ? `${s.aiRubric.total} / 20` : '—';
        const peerSum = s.peerReview ? `${s.peerReview.scores.reduce((a, b) => a + b, 0)} / 20` : '—';
        const peerNote = s.peerReview ? `“${escapeHtml(s.peerReview.note)}” (${escapeHtml(s.peerReview.from)})` : 'Хүлээгдэж буй';

        const tr = document.createElement('tr');
        tr.innerHTML = `
          <td class="p-3.5 font-bold text-slate-900">${escapeHtml(s.name)}</td>
          <td class="p-3.5 text-center font-semibold">${selfSum} / 20</td>
          <td class="p-3.5 text-center font-bold text-emerald-700">${aiSum}</td>
          <td class="p-3.5 text-center font-bold text-amber-700">${peerSum}</td>
          <td class="p-3.5 text-slate-600 italic">${peerNote}</td>
        `;
        tbody.appendChild(tr);
      });
    }

    // =========================================================================
    // 8. STUDENT QR MODE ACTIONS
    // =========================================================================
    function syncStudentViewUI() {
      const cfg = appState.config;
      const titleEl = document.getElementById('st-mode-title');
      if (titleEl) titleEl.textContent = cfg.title;

      const qBox = document.getElementById('st-guiding-questions');
      if (qBox) {
        qBox.innerHTML = cfg.questions.map(q => `<div>${escapeHtml(q)}</div>`).join('');
      }

      const stCanvas = document.getElementById('student-artwork-canvas');
      const stImg = document.getElementById('student-custom-artwork');
      if (cfg.customArtworkUrl) {
        stImg.src = cfg.customArtworkUrl;
        stImg.classList.remove('hidden');
        stCanvas.classList.add('hidden');
      } else {
        stImg.classList.add('hidden');
        stCanvas.classList.remove('hidden');
        drawStallionIllustration('student-artwork-canvas');
      }
      populateSelectors();
    }

    function studentSubmitAnalysis() {
      const name = document.getElementById('st-input-name').value.trim();
      const seat = document.getElementById('st-input-seat').value.trim() || 'Сурагч';
      const text = document.getElementById('st-input-analysis').value.trim();
      if (!name || !text) {
        showToast('Та нэр болон дүн шинжилгээгээ бичнэ үү!', 'error');
        return;
      }
      appState.submissions.unshift({
        id: 'sub-' + Date.now(),
        name,
        seat,
        text,
        selfScores: { c1: 4, c2: 4, c3: 4, c4: 4 },
        aiRubric: null,
        peerReview: null
      });
      document.getElementById('st-horse-name').value = name;
      document.getElementById('st-peer-from').value = name;
      document.getElementById('st-input-analysis').value = '';
      saveState();
      renderStage1Submissions();
      populateSelectors();
      showToast('Дүн шинжилгээ багш руу амжилттай илгээгдлээ!', 'success');
    }

    function studentUploadHorse(e) {
      const file = e.target.files && e.target.files[0];
      if (!file) return;
      const name = document.getElementById('st-horse-name').value.trim() || document.getElementById('st-input-name').value.trim() || 'Сурагч';
      const reader = new FileReader();
      reader.onload = function(ev) {
        const prev = document.getElementById('st-horse-preview');
        prev.src = ev.target.result;
        prev.classList.remove('hidden');

        removeWhiteBackground(ev.target.result, (cleanDataUrl) => {
          const laneIdx = appState.horses.length % 5;
          appState.horses.push({
            id: 'horse-' + Date.now(),
            student: name,
            dataUrl: cleanDataUrl,
            lane: 0.56 + laneIdx * 0.075,
            x: 0.05,
            speed: 0.15 + (laneIdx % 3) * 0.02,
            phase: Math.random() * 6
          });
          saveState();
          renderHorseCardsList();
          showToast(`${name} — Таны морь ангийн уралдаанд орлоо!`, 'success');
        });
      };
      reader.readAsDataURL(file);
    }

    function studentSubmitPeerReview() {
      const from = document.getElementById('st-peer-from').value.trim();
      const targetId = document.getElementById('st-peer-to').value;
      const note = document.getElementById('st-peer-note').value.trim();
      if (!from || !targetId) {
        showToast('Өөрийн нэр болон найзын нэрийг сонгоно уу!', 'error');
        return;
      }
      const sub = appState.submissions.find(s => s.id === targetId);
      if (!sub) return;
      sub.peerReview = {
        from,
        scores: [
          Number(document.getElementById('st-pr-1').value),
          Number(document.getElementById('st-pr-2').value),
          Number(document.getElementById('st-pr-3').value),
          Number(document.getElementById('st-pr-4').value)
        ],
        note: note || 'Маш гоё зуржээ!'
      };
      document.getElementById('st-peer-note').value = '';
      saveState();
      renderGradebook();
      showToast('Найзын үнэлгээ амжилттай илгээгдлээ!', 'success');
    }

    // =========================================================================
    // 9. INITIALIZATION
    // =========================================================================
    window.addEventListener('resize', resizeRaceCanvas);
    window.onload = function() {
      loadState();
      if (appState.horses.length === 0 && appState.submissions.length > 0) {
        restoreSampleHorses();
      }
      applyConfigToUI();
      initQrCode();
      renderStage1Submissions();
      populateSelectors();
      renderAiRubricCards();
      renderHorseCardsList();
      renderGradebook();
      resizeRaceCanvas();
      requestAnimationFrame(animateSteppeRace);

      const params = new URLSearchParams(window.location.search);
      if (params.get('mode') === 'student' || window.location.hash === '#student') {
        switchAppMode('student');
      }
    };
  </script>
</body>
</html>

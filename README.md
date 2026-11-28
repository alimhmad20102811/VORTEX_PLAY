# VORTEX_PLAY
www.vortexplay.games
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>VORTEX PLAY | متجر الألعاب النادرة ومحرك التطوير المرئي</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-void: #030712;
      --neon-cyan: #00f0ff;
      --neon-purple: #a855f7;
      --neon-gold: #fbbf24;
      --neon-emerald: #10b981;
    }

    body {
      font-family: 'Cairo', sans-serif;
      background-color: var(--bg-void);
      color: #f8fafc;
      overflow-x: hidden;
    }

    /* خلفية شبكية مستقبلية */
    .vortex-bg {
      background-image: 
        radial-gradient(circle at 15% 15%, rgba(168, 85, 247, 0.16), transparent 45%),
        radial-gradient(circle at 85% 20%, rgba(0, 240, 255, 0.16), transparent 45%),
        linear-gradient(to right, rgba(0, 240, 255, 0.04) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(0, 240, 255, 0.04) 1px, transparent 1px);
      background-size: 100% 100%, 100% 100%, 40px 40px, 40px 40px;
    }

    /* بطاقات زجاجية نيون */
    .glass-panel {
      background: rgba(10, 17, 36, 0.82);
      backdrop-filter: blur(14px);
      border: 1px solid rgba(0, 240, 255, 0.22);
      box-shadow: 0 10px 35px rgba(0, 0, 0, 0.55);
    }

    .rare-card-glow {
      border: 1.5px solid rgba(251, 191, 36, 0.45);
      box-shadow: 0 0 25px rgba(251, 191, 36, 0.15), inset 0 0 20px rgba(0, 240, 255, 0.08);
    }

    .cyber-card-hover {
      transition: all 0.25s cubic-bezier(0.2, 0.8, 0.2, 1);
    }
    .cyber-card-hover:hover {
      transform: translateY(-5px);
      border-color: rgba(0, 240, 255, 0.65);
      box-shadow: 0 12px 30px rgba(0, 240, 255, 0.22);
    }

    /* أزرار متدرجة */
    .btn-vortex {
      background: linear-gradient(135deg, #0284c7 0%, #7c3aed 100%);
      border: 1px solid rgba(0, 240, 255, 0.5);
      box-shadow: 0 4px 18px rgba(124, 58, 237, 0.4);
      transition: all 0.2s ease;
    }
    .btn-vortex:hover:not(:disabled) {
      filter: brightness(1.12);
      transform: translateY(-1px);
      box-shadow: 0 6px 24px rgba(0, 240, 255, 0.5);
    }
    .btn-vortex:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    .btn-gold {
      background: linear-gradient(135deg, #d97706 0%, #fbbf24 100%);
      color: #090d16;
      border: 1px solid #fef08a;
      box-shadow: 0 4px 15px rgba(245, 158, 11, 0.35);
      transition: all 0.2s ease;
    }
    .btn-gold:hover:not(:disabled) {
      transform: translateY(-1px);
      box-shadow: 0 6px 22px rgba(251, 191, 36, 0.6);
    }

    /* خطوط المسح الهولوغرامي */
    @keyframes scanMove {
      0% { transform: translateY(-100%); }
      100% { transform: translateY(350%); }
    }
    .holo-beam {
      position: absolute;
      inset: 0;
      height: 30%;
      background: linear-gradient(to bottom, transparent, rgba(0, 240, 255, 0.12), transparent);
      animation: scanMove 4s linear infinite;
      pointer-events: none;
    }

    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #030712; }
    ::-webkit-scrollbar-thumb { background: #3b82f6; border-radius: 9999px; }
  </style>
</head>
<body class="vortex-bg min-h-screen flex flex-col">

  <!-- =========================================================================
       1. شريط التنقل العلوي (VORTEX PLAY HEADER)
       ========================================================================= -->
  <header class="sticky top-0 z-40 bg-[#04091a]/95 backdrop-blur-xl border-b border-cyan-500/30 px-3 sm:px-6 py-3 shadow-2xl">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-3">
      
      <!-- شعار المتجر -->
      <div class="flex items-center gap-3 cursor-pointer" onclick="switchView('store')">
        <div class="w-11 h-11 rounded-2xl bg-gradient-to-tr from-cyan-400 via-blue-600 to-purple-600 p-0.5 shadow-lg shadow-cyan-500/30">
          <div class="w-full h-full bg-[#050b1c] rounded-[14px] flex items-center justify-center">
            <svg class="w-7 h-7" viewBox="0 0 24 24" fill="none" stroke-width="2.3">
              <path d="M12 2L21 7V17L12 22L3 17V7L12 2Z" stroke="#00f0ff"/>
              <path d="M8 10L12 16L16 10" stroke="#a855f7" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </div>
        </div>
        <div>
          <div class="flex items-center gap-2">
            <h1 class="text-lg sm:text-xl font-black tracking-wider bg-gradient-to-l from-cyan-300 via-white to-purple-400 bg-clip-text text-transparent">
              VORTEX PLAY
            </h1>
            <span class="text-[10px] font-black bg-emerald-500/20 text-emerald-300 border border-emerald-500/40 px-2 py-0.5 rounded-full">FREE STORE</span>
          </div>
          <p class="text-[11px] text-slate-400">متجر الألعاب النادرة ومحرك النشر بدون برمجة</p>
        </div>
      </div>

      <!-- أزرار التنقل الرئيسية -->
      <nav class="flex items-center gap-1.5 sm:gap-2 bg-slate-950/90 p-1.5 rounded-2xl border border-slate-800">
        <button onclick="switchView('store')" id="tab-store" class="nav-pill px-3 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-black bg-cyan-600 text-white shadow-md flex items-center gap-1.5 transition">
          <span>🏪</span><span>المتجر</span>
        </button>
        <button onclick="switchView('engine')" id="tab-engine" class="nav-pill px-3 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-black text-slate-300 hover:bg-slate-800 flex items-center gap-1.5 transition">
          <span>🛠️</span><span>محرك الصنع</span>
        </button>
        <button onclick="switchView('library')" id="tab-library" class="nav-pill px-3 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-black text-slate-300 hover:bg-slate-800 flex items-center gap-1.5 transition">
          <span>🎮</span><span>مكتبتي</span>
          <span id="libraryCountBadge" class="bg-purple-600 text-white text-[10px] px-1.5 py-0.2 rounded-full">1</span>
        </button>
      </nav>

      <!-- منطقة الحساب الشخصي -->
      <div class="flex items-center gap-2">
        <div id="accountStatusBox"></div>
      </div>
    </div>
  </header>

  <!-- حاوية الإشعارات الفورية -->
  <div id="toastContainer" class="fixed bottom-4 left-4 z-50 flex flex-col gap-2 max-w-xs w-full pointer-events-none"></div>

  <!-- =========================================================================
       2. المحتوى الرئيسي (المتجر / المحرك / المكتبة)
       ========================================================================= -->
  <main class="flex-1 max-w-7xl w-full mx-auto p-3 sm:p-6">

    <!-- =======================================================================
         القسم الأول: متجر الألعاب النادرة (VORTEX STORE)
         ======================================================================= -->
    <section id="view-store" class="space-y-6">
      
      <!-- بانر ترويجي هولوغرامي -->
      <div class="glass-panel rare-card-glow rounded-3xl p-5 sm:p-8 relative overflow-hidden">
        <div class="holo-beam"></div>
        <div class="relative z-10 flex flex-col lg:flex-row items-center justify-between gap-6">
          <div class="space-y-3 max-w-2xl">
            <div class="inline-flex items-center gap-2 bg-amber-500/15 border border-amber-400/40 text-amber-300 px-3 py-1 rounded-full text-xs font-black">
              <span>👑</span><span>منصة مفتوحة مجانية • حمّل والعب أو انشر لعبتك فوراً</span>
            </div>
            <h2 class="text-2xl sm:text-4xl font-black text-white leading-tight">
              اكتشف أندر الألعاب الحصرية أو اصنع لعبتك الخاصة بـ <span class="text-cyan-400">VORTEX ENGINE</span>
            </h2>
            <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
              جميع الألعاب في متجر VORTEX PLAY مجانية للتحميل واللعب الفوري. يمكنك أيضاً الدخول إلى محرك الصنع المرئي وتصميم لعبتك النادرة دون كتابة سطر كود واحد ونشرها ليراها ويلعبها الجميع!
            </p>
            <div class="flex flex-wrap gap-3 pt-2">
              <button onclick="switchView('engine')" class="btn-vortex px-5 py-3 rounded-2xl text-xs sm:text-sm font-black text-white flex items-center gap-2">
                <span>⚡</span><span>اصنع وانشر لعبتك الآن (بدون برمجة)</span>
              </button>
              <button onclick="openAuthModal('recover')" class="bg-slate-900/90 hover:bg-slate-800 border border-cyan-500/40 px-4 py-3 rounded-2xl text-xs sm:text-sm font-bold text-cyan-300 flex items-center gap-2 transition">
                <span>🔑</span><span>استرجاع حسابي السابق</span>
              </button>
            </div>
          </div>

          <!-- إحصائيات المتجر -->
          <div class="grid grid-cols-2 gap-3 w-full lg:w-auto shrink-0">
            <div class="bg-slate-950/90 border border-cyan-500/30 rounded-2xl p-4 text-center">
              <div class="text-2xl font-black text-cyan-400" id="statTotalGames">5</div>
              <div class="text-[11px] text-slate-400 mt-1">لعبة نادرة منشورة</div>
            </div>
            <div class="bg-slate-950/90 border border-purple-500/30 rounded-2xl p-4 text-center">
              <div class="text-2xl font-black text-purple-400" id="statUserGames">0</div>
              <div class="text-[11px] text-slate-400 mt-1">ألعاب صنعها اللاعبون</div>
            </div>
            <div class="bg-slate-950/90 border border-amber-500/30 rounded-2xl p-4 text-center col-span-2">
              <div class="text-sm font-black text-amber-300">✨ مجاني 100% للتحميل والنشر</div>
              <div class="text-[11px] text-slate-400 mt-0.5">حفظ تلقائي للحسابات والألعاب</div>
            </div>
          </div>
        </div>
      </div>

      <!-- شريط البحث والتصنيفات -->
      <div class="glass-panel rounded-2xl p-4 flex flex-col md:flex-row items-center justify-between gap-3">
        <!-- البحث -->
        <div class="relative w-full md:w-80">
          <input type="text" id="storeSearchInput" oninput="renderStoreGrid()" placeholder="ابحث عن لعبة نادرة أو اسم مطور..." class="w-full bg-slate-950/90 border border-slate-700 focus:border-cyan-400 rounded-xl py-2.5 pr-10 pl-4 text-xs sm:text-sm text-white outline-none transition">
          <span class="absolute right-3 top-2.5 text-slate-400">🔍</span>
        </div>

        <!-- أزرار الفلترة -->
        <div class="flex flex-wrap items-center gap-1.5 w-full md:w-auto justify-center md:justify-end">
          <button onclick="setStoreFilter('all')" id="flt-all" class="flt-btn px-3 py-1.5 rounded-xl text-xs font-black bg-cyan-600 text-white">الكل</button>
          <button onclick="setStoreFilter('rare')" id="flt-rare" class="flt-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-900 text-amber-300 border border-amber-500/30 hover:bg-slate-800">👑 النادرة</button>
          <button onclick="setStoreFilter('community')" id="flt-community" class="flt-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-900 text-purple-300 border border-purple-500/30 hover:bg-slate-800">🚀 ألعاب المجتمع</button>
          <button onclick="setStoreFilter('simulation')" id="flt-simulation" class="flt-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-900 text-slate-300 hover:bg-slate-800">🏭 محاكاة</button>
          <button onclick="setStoreFilter('action')" id="flt-action" class="flt-btn px-3 py-1.5 rounded-xl text-xs font-bold bg-slate-900 text-slate-300 hover:bg-slate-800">⚡ أكشن وسباق</button>
        </div>
      </div>

      <!-- شبكة الألعاب -->
      <div id="storeGamesGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5"></div>
    </section>

    <!-- =======================================================================
         القسم الثاني: محرك صنع الألعاب بدون برمجة (VORTEX ENGINE)
         ======================================================================= -->
    <section id="view-engine" class="hidden space-y-6">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        
        <!-- لوحة الإعدادات والتصميم المرئي (بدون كود) -->
        <div class="lg:col-span-5 glass-panel rounded-3xl p-5 space-y-4">
          <div class="border-b border-cyan-500/20 pb-3">
            <span class="text-[10px] font-black bg-purple-950 text-purple-300 border border-purple-500/40 px-2.5 py-0.5 rounded-full">NO-CODE VISUAL ENGINE v3.0</span>
            <h2 class="text-xl font-black text-white mt-1.5">🛠️ استوديو صنع ونشر الألعاب النادرة</h2>
            <p class="text-xs text-slate-400">اختر القالب، خصص النمط النادر، جرّب لعبتك مباشرة ثم انشرها في المتجر!</p>
          </div>

          <!-- اسم اللعبة -->
          <div>
            <label class="block text-xs font-bold text-cyan-300 mb-1">اسم اللعبة الجديدة:</label>
            <input type="text" id="engGameTitle" value="مغامرة النيون الخارقة" oninput="updateEnginePreviewConfig()" class="w-full bg-slate-950 border border-slate-700 focus:border-cyan-400 rounded-xl px-3.5 py-2.5 text-sm font-bold text-white outline-none">
          </div>

          <!-- وصف اللعبة -->
          <div>
            <label class="block text-xs font-bold text-cyan-300 mb-1">وصف قصير للاعبين:</label>
            <input type="text" id="engGameDesc" value="اجمع بلورات الطاقة النادرة وتجنب العقبات في عالم السايبر!" oninput="updateEnginePreviewConfig()" class="w-full bg-slate-950 border border-slate-700 focus:border-cyan-400 rounded-xl px-3.5 py-2 text-xs text-slate-200 outline-none">
          </div>

          <!-- اختيار قالب اللعب -->
          <div>
            <label class="block text-xs font-bold text-cyan-300 mb-1.5">1. اختر نوع ونظام اللعبة (Template):</label>
            <div class="grid grid-cols-2 gap-2" id="engTemplateBtns">
              <button type="button" onclick="selectEngineTemplate('runner')" data-tpl="runner" class="tpl-btn p-2.5 rounded-xl border border-cyan-400 bg-cyan-950/70 text-right transition">
                <div class="text-base">🏃‍♂️</div>
                <div class="text-xs font-black text-white">باركور ومنصات</div>
                <div class="text-[10px] text-slate-400">قفز وتجميع بلورات</div>
              </button>
              <button type="button" onclick="selectEngineTemplate('racing')" data-tpl="racing" class="tpl-btn p-2.5 rounded-xl border border-slate-800 bg-slate-950/70 text-right transition">
                <div class="text-base">🏎️</div>
                <div class="text-xs font-black text-white">سباق نيون سريع</div>
                <div class="text-[10px] text-slate-400">مناورة وتجاوز المركبات</div>
              </button>
              <button type="button" onclick="selectEngineTemplate('space')" data-tpl="space" class="tpl-btn p-2.5 rounded-xl border border-slate-800 bg-slate-950/70 text-right transition">
                <div class="text-base">🚀</div>
                <div class="text-xs font-black text-white">حرب المجرات</div>
                <div class="text-[10px] text-slate-400">إطلاق ليزر وتدمير النيازك</div>
              </button>
              <button type="button" onclick="selectEngineTemplate('tycoon')" data-tpl="tycoon" class="tpl-btn p-2.5 rounded-xl border border-slate-800 bg-slate-950/70 text-right transition">
                <div class="text-base">🏭</div>
                <div class="text-xs font-black text-white">محاكاة مصنع وأرباح</div>
                <div class="text-[10px] text-slate-400">تجميع قطع وتطوير</div>
              </button>
            </div>
          </div>

          <!-- اختيار الندرة والنمط البصري -->
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold text-amber-300 mb-1">2. النمط البصري النادر:</label>
              <select id="engVisualTheme" onchange="updateEnginePreviewConfig()" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-xs font-bold text-white outline-none">
                <option value="holo">💠 هولوغرام أزرق نادر</option>
                <option value="cyber">🔮 سايبر بانك بنفسجي</option>
                <option value="gold">👑 إمبراطوري ذهبي فائق</option>
                <option value="emerald">🟢 ماتريكس زمردي</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-bold text-amber-300 mb-1">3. أيقونة البطل / المركبة:</label>
              <select id="engHeroIcon" onchange="updateEnginePreviewConfig()" class="w-full bg-slate-950 border border-slate-700 rounded-xl px-3 py-2 text-xs font-bold text-white outline-none">
                <option value="🤖">🤖 روبوت مقاتل</option>
                <option value="🏎️">🏎️ سيارة خارقة</option>
                <option value="🚀">🚀 مركبة فضائية</option>
                <option value="🥷">🥷 نينجا السايبر</option>
                <option value="🎮">🎮 جهاز أسطوري</option>
                <option value="🐉">🐉 تنين الطاقة</option>
              </select>
            </div>
          </div>

          <!-- السرعة والصعوبة -->
          <div class="grid grid-cols-2 gap-3 bg-slate-950/80 p-3 rounded-xl border border-slate-800">
            <div>
              <div class="flex justify-between text-[11px] mb-1">
                <span class="text-slate-400">سرعة اللعب:</span>
                <span id="engSpeedLabel" class="font-black text-cyan-300">متوسطة</span>
              </div>
              <input type="range" id="engSpeedRange" min="1" max="3" value="2" oninput="updateEnginePreviewConfig()" class="w-full accent-cyan-400">
            </div>
            <div>
              <div class="flex justify-between text-[11px] mb-1">
                <span class="text-slate-400">مستوى الندرة:</span>
                <span class="font-black text-amber-300">نادرة جداً 👑</span>
              </div>
              <select id="engRaritySelect" onchange="updateEnginePreviewConfig()" class="w-full bg-slate-900 border border-slate-700 rounded-lg px-2 py-1 text-[11px] font-bold text-amber-300">
                <option value="RARE">👑 نادرة (RARE)</option>
                <option value="MYTHIC">🔥 أسطورية (MYTHIC)</option>
              </select>
            </div>
          </div>

          <!-- زر النشر المباشر في المتجر -->
          <button onclick="publishCreatedGame()" class="w-full btn-gold py-3.5 px-5 rounded-2xl font-black text-sm sm:text-base flex items-center justify-center gap-2 shadow-xl">
            <span>🚀</span>
            <span>نشر اللعبة مجاناً في متجر VORTEX PLAY</span>
          </button>
        </div>

        <!-- شاشة المعاينة الحية التفاعلية (Live Playable Engine Canvas) -->
        <div class="lg:col-span-7 glass-panel rare-card-glow rounded-3xl p-5 flex flex-col justify-between">
          <div class="flex flex-wrap items-center justify-between gap-2 border-b border-cyan-500/20 pb-3 mb-3">
            <div>
              <div class="flex items-center gap-2">
                <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 animate-ping"></span>
                <span class="text-xs font-black text-emerald-300">معاينة حية قابلة للعب (LIVE ENGINE PREVIEW)</span>
              </div>
              <h3 class="text-lg font-black text-white mt-0.5" id="previewHeaderTitle">مغامرة النيون الخارقة</h3>
            </div>
            <div class="flex items-center gap-2">
              <span class="bg-slate-950 border border-cyan-500/40 px-3 py-1 rounded-xl text-xs font-black text-cyan-300">
                النقاط: <span id="engLiveScore">0</span>
              </span>
              <button onclick="resetEngineMiniGame()" class="bg-slate-800 hover:bg-slate-700 px-3 py-1 rounded-xl text-xs font-bold text-white transition">
                🔄 إعادة اللعب
              </button>
            </div>
          </div>

          <!-- إطار الكانفاس التفاعلي -->
          <div id="engineCanvasWrapper" class="relative w-full h-80 sm:h-96 rounded-2xl overflow-hidden border-2 border-cyan-500/40 bg-[#040814] flex items-

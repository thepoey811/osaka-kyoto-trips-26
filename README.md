<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Osaka Spring Trip 2027 | Travel Guide</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Noto Sans Thai & Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Thai:wght@300;400;500;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Plus Jakarta Sans"', '"Noto Sans Thai"', 'sans-serif'],
                    },
                    colors: {
                        cream: '#F8F6F0',
                        torii: '#D13838',
                        matcha: '#4A6B4A',
                        kyoto: '#D97706',
                        usj: '#2563EB',
                        nara: '#8B5A2B',
                        ink: '#262626',
                        muted: '#666666',
                        line: '#E5E5E5',
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #EFECE6;
            color: #262626;
            -webkit-tap-highlight-color: transparent;
        }
        /* Hide scrollbar for horizontal nav */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        /* Fade transition for tabs */
        .tab-panel {
            display: none;
            animation: fadeIn 0.25s ease-out forwards;
        }
        .tab-panel.active {
            display: block;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(6px); }
            to { opacity: 1; transform: translateY(0); }
        }
        /* Custom Checkbox */
        .check-item input:checked + .check-box {
            background-color: #D13838;
            border-color: #D13838;
        }
        .check-item input:checked + .check-box svg {
            opacity: 1;
            transform: scale(1);
        }
        .check-item input:checked ~ .check-text {
            color: #999999;
            text-decoration: line-through;
        }
        /* Minimal Train Route Timeline */
        .timeline-line {
            position: absolute;
            left: 11px;
            top: 12px;
            bottom: 12px;
            width: 1px;
            background-color: #D4D4D4;
        }
    </style>
</head>
<body class="min-h-screen flex justify-center">

    <!-- Mobile App Shell Container -->
    <div class="w-full max-w-md bg-cream min-h-screen shadow-xl relative flex flex-col border-x border-line">
        
        <!-- Sticky Top Header -->
        <header class="sticky top-0 z-30 bg-white/95 backdrop-blur-md border-b border-line">
            <div class="px-5 pt-4 pb-3">
                <div class="flex items-center justify-between">
                    <div>
                        <p class="text-[10px] font-semibold tracking-[0.2em] text-torii uppercase">Spring Trip Guide • 2027</p>
                        <h1 class="text-lg font-bold tracking-tight text-ink mt-0.5">OSAKA • KYOTO • UJI • NARA</h1>
                    </div>
                    <div id="countdown-badge" class="bg-cream border border-line rounded-full px-3 py-1 text-center">
                        <span class="text-[10px] text-muted block leading-none">นับถอยหลัง</span>
                        <span id="countdown-days" class="text-xs font-bold text-torii leading-tight">-- วัน</span>
                    </div>
                </div>
                <div class="flex items-center gap-2 mt-2 text-xs text-muted">
                    <span class="inline-flex items-center gap-1">📅 16–21 มี.ค. 2570 (6 วัน 5 คืน)</span>
                </div>
                <div class="flex items-center gap-1.5 mt-1 text-xs text-ink font-medium bg-cream/80 border border-line rounded-lg px-2.5 py-1.5">
                    <span>🏨</span>
                    <span class="truncate">ที่พัก: Centara Life Namba Hotel Osaka</span>
                </div>
            </div>

            <!-- Horizontal Scrollable Day Pills -->
            <nav id="nav-pills" class="flex gap-2 overflow-x-auto no-scrollbar px-5 pb-3 pt-1">
                <button onclick="switchTab('overview')" data-tab="overview" class="nav-pill shrink-0 px-3.5 py-1.5 rounded-full text-xs font-medium border border-ink bg-ink text-white transition-all">สรุปทริป</button>
                <button onclick="switchTab('day1')" data-tab="day1" class="nav-pill shrink-0 px-3.5 py-1.5 rounded-full text-xs font-medium border border-line bg-white text-muted transition-all">D1</button>
                <button onclick="switchTab('day2')" data-tab="day2" class="nav-pill shrink-0 px-3.5 py-1.5 rounded-full text-xs font-medium border border-line bg-white text-muted transition-all">D2</button>
                <button onclick="switchTab('day3')" data-tab="day3" class="nav-pill shrink-0 px-3.5 py-1.5 rounded-full text-xs font-medium border border-line bg-white text-muted transition-all">D3</button>
                <button onclick="switchTab('day4')" data-tab="day4" class="nav-pill shrink-0 px-3.5 py-1.5 rounded-full text-xs font-medium border border-line bg-white text-muted transition-all">D4</button>
                <button onclick="switchTab('day5')" data-tab="day5" class="nav-pill shrink-0 px-3.5 py-1.5 rounded-full text-xs font-medium border border-line bg-white text-muted transition-all">D5</button>
                <button onclick="switchTab('day6')" data-tab="day6" class="nav-pill shrink-0 px-3.5 py-1.5 rounded-full text-xs font-medium border border-line bg-white text-muted transition-all">D6</button>
                <button onclick="switchTab('tips')" data-tab="tips" class="nav-pill shrink-0 px-3.5 py-1.5 rounded-full text-xs font-medium border border-line bg-white text-muted transition-all">Tips</button>
            </nav>
        </header>

        <!-- Main Content Area -->
        <main class="flex-1 px-5 py-5 pb-24">

            <!-- ================= OVERVIEW TAB ================= -->
            <section id="tab-overview" class="tab-panel active space-y-5">
                
                <!-- Color Code Legend -->
                <div class="bg-white border border-line rounded-2xl p-4 shadow-sm">
                    <h2 class="text-xs font-semibold uppercase tracking-widest text-muted mb-3">Color Code • โซนท่องเที่ยว</h2>
                    <div class="flex flex-wrap gap-2">
                        <span class="inline-flex items-center gap-1.5 text-xs bg-cream border border-line px-2.5 py-1 rounded-full">
                            <span class="w-2.5 h-2.5 rounded-full bg-torii"></span> Osaka
                        </span>
                        <span class="inline-flex items-center gap-1.5 text-xs bg-cream border border-line px-2.5 py-1 rounded-full">
                            <span class="w-2.5 h-2.5 rounded-full bg-usj"></span> USJ
                        </span>
                        <span class="inline-flex items-center gap-1.5 text-xs bg-cream border border-line px-2.5 py-1 rounded-full">
                            <span class="w-2.5 h-2.5 rounded-full bg-kyoto"></span> Kyoto
                        </span>
                        <span class="inline-flex items-center gap-1.5 text-xs bg-cream border border-line px-2.5 py-1 rounded-full">
                            <span class="w-2.5 h-2.5 rounded-full bg-matcha"></span> Uji
                        </span>
                        <span class="inline-flex items-center gap-1.5 text-xs bg-cream border border-line px-2.5 py-1 rounded-full">
                            <span class="w-2.5 h-2.5 rounded-full bg-nara"></span> Nara
                        </span>
                    </div>
                </div>

                <!-- Minimal Route Diagram -->
                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm">
                    <div class="flex items-center justify-between mb-4">
                        <h2 class="text-xs font-semibold uppercase tracking-widest text-muted">Overview Route • เส้นทางรวม</h2>
                        <span class="text-[11px] text-muted">大阪 → 奈良 → 大阪</span>
                    </div>
                    <div class="flex flex-col items-center space-y-1">
                        <button onclick="switchTab('day1')" class="w-full flex items-center justify-between px-4 py-2.5 rounded-xl border border-line bg-cream/60 hover:border-torii transition">
                            <span class="flex items-center gap-2.5 text-sm font-semibold"><span class="w-2.5 h-2.5 rounded-full bg-torii"></span> Osaka</span>
                            <span class="text-[11px] text-muted">Day 1 • Arrival</span>
                        </button>
                        <span class="text-muted text-xs">↓</span>
                        <button onclick="switchTab('day2')" class="w-full flex items-center justify-between px-4 py-2.5 rounded-xl border border-line bg-cream/60 hover:border-usj transition">
                            <span class="flex items-center gap-2.5 text-sm font-semibold"><span class="w-2.5 h-2.5 rounded-full bg-usj"></span> USJ</span>
                            <span class="text-[11px] text-muted">Day 2 • Theme Park</span>
                        </button>
                        <span class="text-muted text-xs">↓</span>
                        <button onclick="switchTab('day3')" class="w-full flex items-center justify-between px-4 py-2.5 rounded-xl border border-line bg-cream/60 hover:border-kyoto transition">
                            <span class="flex items-center gap-2.5 text-sm font-semibold"><span class="w-2.5 h-2.5 rounded-full bg-kyoto"></span> Kyoto</span>
                            <span class="text-[11px] text-muted">Day 3 • Shrines & Temples</span>
                        </button>
                        <span class="text-muted text-xs">↓</span>
                        <button onclick="switchTab('day4')" class="w-full flex items-center justify-between px-4 py-2.5 rounded-xl border border-line bg-cream/60 hover:border-matcha transition">
                            <span class="flex items-center gap-2.5 text-sm font-semibold"><span class="w-2.5 h-2.5 rounded-full bg-matcha"></span> Uji</span>
                            <span class="text-[11px] text-muted">Day 4 (เช้า) • Matcha</span>
                        </button>
                        <span class="text-muted text-xs">↓</span>
                        <button onclick="switchTab('day4')" class="w-full flex items-center justify-between px-4 py-2.5 rounded-xl border border-line bg-cream/60 hover:border-nara transition">
                            <span class="flex items-center gap-2.5 text-sm font-semibold"><span class="w-2.5 h-2.5 rounded-full bg-nara"></span> Nara</span>
                            <span class="text-[11px] text-muted">Day 4 (บ่าย) • Deer Park</span>
                        </button>
                        <span class="text-muted text-xs">↓</span>
                        <button onclick="switchTab('day5')" class="w-full flex items-center justify-between px-4 py-2.5 rounded-xl border border-line bg-cream/60 hover:border-torii transition">
                            <span class="flex items-center gap-2.5 text-sm font-semibold"><span class="w-2.5 h-2.5 rounded-full bg-torii"></span> Osaka</span>
                            <span class="text-[11px] text-muted">Day 5–6 • Landmarks & Return</span>
                        </button>
                    </div>
                </div>

                <!-- Overall Progress Card -->
                <div class="bg-white border border-line rounded-2xl p-4 shadow-sm flex items-center justify-between">
                    <div>
                        <p class="text-xs text-muted">ความคืบหน้าเช็กลิสต์ทั้งทริป</p>
                        <p class="text-lg font-bold text-ink mt-0.5"><span id="total-done">0</span> / <span id="total-items">0</span> <span class="text-xs font-normal text-muted">กิจกรรม</span></p>
                    </div>
                    <button onclick="resetAllChecklists()" class="text-[11px] text-muted underline hover:text-torii px-2 py-1">รีเซ็ตทั้งหมด</button>
                </div>

                <!-- Quick Summary Cards -->
                <div class="space-y-3">
                    <h2 class="text-xs font-semibold uppercase tracking-widest text-muted">สรุปแผนรายวัน (แตะเพื่อดูรายละเอียด)</h2>
                    <div id="overview-cards" class="space-y-2.5"></div>
                </div>
            </section>

            <!-- ================= DAY 1 ================= -->
            <section id="tab-day1" class="tab-panel space-y-4">
                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm border-l-4 border-l-torii">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-semibold text-torii uppercase tracking-wider">Day 1 • 16 มี.ค. 2570</span>
                        <span class="text-lg">🏙</span>
                    </div>
                    <h2 class="text-xl font-bold mt-1">Osaka Arrival</h2>
                    <p class="text-xs text-muted mt-1">เดินทางถึงโอซาก้า เช็คอิน และเดินเล่นย่านดัง</p>
                </div>

                <!-- Checklist Container -->
                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm">
                    <div class="flex items-center justify-between mb-3">
                        <h3 class="text-sm font-semibold">Checklist ประจำวัน</h3>
                        <span id="progress-day1" class="text-xs text-muted font-medium">0/0</span>
                    </div>
                    <div class="w-full bg-cream rounded-full h-1.5 mb-4 overflow-hidden">
                        <div id="bar-day1" class="bg-torii h-1.5 rounded-full transition-all duration-300" style="width: 0%"></div>
                    </div>
                    <div id="list-day1" class="space-y-3"></div>
                </div>

                <!-- Route Timeline -->
                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm">
                    <h3 class="text-sm font-semibold mb-4 flex items-center gap-2">🚇 เส้นทางรถไฟ</h3>
                    <div id="route-day1" class="relative space-y-4"></div>
                </div>
            </section>

            <!-- ================= DAY 2 ================= -->
            <section id="tab-day2" class="tab-panel space-y-4">
                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm border-l-4 border-l-usj">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-semibold text-usj uppercase tracking-wider">Day 2 • 17 มี.ค. 2570</span>
                        <span class="text-lg">🎢</span>
                    </div>
                    <h2 class="text-xl font-bold mt-1">Universal Studios Japan</h2>
                    <p class="text-xs text-muted mt-1">สนุกสุดเหวี่ยงเต็มวันที่ USJ</p>
                    <div class="mt-3 bg-blue-50/70 border border-blue-100 rounded-xl p-3 text-xs text-usj">
                        💡 <strong>Tip:</strong> แนะนำให้ไปถึงก่อนประตูเปิดเพื่อทำเวลาในการเล่นเครื่องเล่นยอดฮิต
                    </div>
                </div>

                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm">
                    <div class="flex items-center justify-between mb-3">
                        <h3 class="text-sm font-semibold">Checklist & Highlights</h3>
                        <span id="progress-day2" class="text-xs text-muted font-medium">0/0</span>
                    </div>
                    <div class="w-full bg-cream rounded-full h-1.5 mb-4 overflow-hidden">
                        <div id="bar-day2" class="bg-usj h-1.5 rounded-full transition-all duration-300" style="width: 0%"></div>
                    </div>
                    <div id="list-day2" class="space-y-3"></div>
                </div>

                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm">
                    <h3 class="text-sm font-semibold mb-4 flex items-center gap-2">🚆 เส้นทางรถไฟ (รวม ~30–40 นาที)</h3>
                    <div id="route-day2" class="relative space-y-4"></div>
                </div>
            </section>

            <!-- ================= DAY 3 ================= -->
            <section id="tab-day3" class="tab-panel space-y-4">
                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm border-l-4 border-l-kyoto">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-semibold text-kyoto uppercase tracking-wider">Day 3 • 18 มี.ค. 2570</span>
                        <span class="text-lg">⛩️</span>
                    </div>
                    <h2 class="text-xl font-bold mt-1">Kyoto</h2>
                    <p class="text-xs text-muted mt-1">เสน่ห์แห่งเกียวโต ศาลเจ้าโทริอิ และเมืองเก่า</p>
                </div>

                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm">
                    <div class="flex items-center justify-between mb-3">
                        <h3 class="text-sm font-semibold">Checklist ประจำวัน</h3>
                        <span id="progress-day3" class="text-xs text-muted font-medium">0/0</span>
                    </div>
                    <div class="w-full bg-cream rounded-full h-1.5 mb-4 overflow-hidden">
                        <div id="bar-day3" class="bg-kyoto h-1.5 rounded-full transition-all duration-300" style="width: 0%"></div>
                    </div>
                    <div id="list-day3" class="space-y-3"></div>
                </div>

                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm">
                    <h3 class="text-sm font-semibold mb-4 flex items-center gap-2">🚆 เส้นทางรถไฟ</h3>
                    <div id="route-day3" class="relative space-y-4"></div>
                </div>
            </section>

            <!-- ================= DAY 4 ================= -->
            <section id="tab-day4" class="tab-panel space-y-4">
                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm border-l-4 border-l-matcha">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-semibold text-matcha uppercase tracking-wider">Day 4 • 19 มี.ค. 2570</span>
                        <span class="text-lg">🍵 🦌</span>
                    </div>
                    <h2 class="text-xl font-bold mt-1">Uji + Nara</h2>
                    <p class="text-xs text-muted mt-1">เช้าจิบมัทฉะที่อุจิ บ่ายทักทายน้องกวางที่นารา</p>
                </div>

                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm">
                    <div class="flex items-center justify-between mb-3">
                        <h3 class="text-sm font-semibold">Checklist ประจำวัน</h3>
                        <span id="progress-day4" class="text-xs text-muted font-medium">0/0</span>
                    </div>
                    <div class="w-full bg-cream rounded-full h-1.5 mb-4 overflow-hidden">
                        <div id="bar-day4" class="bg-matcha h-1.5 rounded-full transition-all duration-300" style="width: 0%"></div>
                    </div>
                    <div id="list-day4" class="space-y-3"></div>
                </div>

                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm">
                    <h3 class="text-sm font-semibold mb-4 flex items-center gap-2">🚆 เส้นทางรถไฟ (ขาไป–กลับ)</h3>
                    <div id="route-day4" class="relative space-y-4"></div>
                </div>
            </section>

            <!-- ================= DAY 5 ================= -->
            <section id="tab-day5" class="tab-panel space-y-4">
                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm border-l-4 border-l-torii">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-semibold text-torii uppercase tracking-wider">Day 5 • 20 มี.ค. 2570</span>
                        <span class="text-lg">🏯 🐋 🌇</span>
                    </div>
                    <h2 class="text-xl font-bold mt-1">Osaka Landmark</h2>
                    <p class="text-xs text-muted mt-1">จุดแลนด์มาร์คสำคัญและวิวมุมสูงในโอซาก้า</p>
                    <div class="mt-3 inline-flex items-center gap-1.5 bg-red-50 border border-red-200 text-torii text-xs font-semibold px-3 py-1.5 rounded-full">
                        🎫 แนะนำใช้ Osaka Amazing Pass (1-Day) วันนี้!
                    </div>
                </div>

                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm">
                    <div class="flex items-center justify-between mb-3">
                        <h3 class="text-sm font-semibold">Checklist ประจำวัน</h3>
                        <span id="progress-day5" class="text-xs text-muted font-medium">0/0</span>
                    </div>
                    <div class="w-full bg-cream rounded-full h-1.5 mb-4 overflow-hidden">
                        <div id="bar-day5" class="bg-torii h-1.5 rounded-full transition-all duration-300" style="width: 0%"></div>
                    </div>
                    <div id="list-day5" class="space-y-3"></div>
                </div>

                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm">
                    <h3 class="text-sm font-semibold mb-2">💡 คำแนะนำเพิ่มเติม</h3>
                    <p class="text-xs text-muted leading-relaxed">
                        Osaka Amazing Pass แบบ 1 วัน สามารถใช้ขึ้นรถไฟใต้ดินและรถบัสในโอซาก้าได้ไม่จำกัด รวมถึงเข้าชมสถานที่ยอดฮิตฟรี เช่น ปราสาทโอซาก้า และตึก Umeda Sky Building แค่ไป 2–3 แห่งก็คุ้มค่าพาสแล้วครับ
                    </p>
                </div>
            </section>

            <!-- ================= DAY 6 ================= -->
            <section id="tab-day6" class="tab-panel space-y-4">
                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm border-l-4 border-l-ink">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-semibold text-muted uppercase tracking-wider">Day 6 • 21 มี.ค. 2570</span>
                        <span class="text-lg">🛍 ✈️</span>
                    </div>
                    <h2 class="text-xl font-bold mt-1">Shopping & Flight Home</h2>
                    <p class="text-xs text-muted mt-1">เก็บตกของฝากก่อนเดินทางกลับประเทศไทย</p>
                </div>

                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm">
                    <div class="flex items-center justify-between mb-3">
                        <h3 class="text-sm font-semibold">Checklist ประจำวัน</h3>
                        <span id="progress-day6" class="text-xs text-muted font-medium">0/0</span>
                    </div>
                    <div class="w-full bg-cream rounded-full h-1.5 mb-4 overflow-hidden">
                        <div id="bar-day6" class="bg-ink h-1.5 rounded-full transition-all duration-300" style="width: 0%"></div>
                    </div>
                    <div id="list-day6" class="space-y-3"></div>
                </div>
            </section>

            <!-- ================= TIPS TAB ================= -->
            <section id="tab-tips" class="tab-panel space-y-4">
                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm">
                    <span class="text-xs font-semibold text-torii uppercase tracking-wider">Travel Tips</span>
                    <h2 class="text-xl font-bold mt-1">คำแนะนำเรื่องการเดินทาง & พาส</h2>
                </div>

                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm space-y-2">
                    <div class="flex items-center gap-2">
                        <span class="text-lg">💳</span>
                        <h3 class="text-sm font-bold">ใช้ IC Card เป็นหลัก</h3>
                    </div>
                    <p class="text-xs text-muted leading-relaxed">
                        แนะนำบัตร <strong>ICOCA / Suica</strong> หรือผูกผ่าน <strong>Apple Wallet</strong> เพราะทริปนี้มีการเดินทางผสมผสานทั้งรถไฟใต้ดิน (Osaka Metro), รถไฟ JR และรถไฟเอกชน (Keihan) การใช้ IC Card จะทำให้ยืดหยุ่นที่สุด แตะเข้า-ออกได้สะดวก ไม่ต้องเสียเวลากดตั๋วทุกสถานี
                    </p>
                </div>

                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm space-y-2 border-l-4 border-l-torii">
                    <div class="flex items-center gap-2">
                        <span class="text-lg">🎫</span>
                        <h3 class="text-sm font-bold">Osaka Amazing Pass (แบบ 1 วัน)</h3>
                    </div>
                    <p class="text-xs text-muted leading-relaxed">
                        แนะนำให้ซื้อใช้เฉพาะ <strong>วันที่ 5</strong> (เที่ยวในโอซาก้า) เพราะเหมาจ่ายค่ารถไฟใต้ดิน/รถบัส พร้อมเข้าสถานที่ท่องเที่ยวยอดฮิตกว่า 40 แห่งฟรี เช่น <strong>ปราสาทโอซาก้า</strong> และ <strong>ตึก Umeda Sky Building</strong> แค่ไป 2–3 แห่งก็คุ้มแล้ว
                    </p>
                </div>

                <div class="bg-white border border-line rounded-2xl p-5 shadow-sm space-y-3">
                    <div class="flex items-center gap-2">
                        <span class="text-lg">🚆</span>
                        <h3 class="text-sm font-bold">สรุปสายรถไฟหลักที่ใช้ในทริป</h3>
                    </div>
                    <div class="space-y-2 text-xs">
                        <div class="flex items-center justify-between p-2.5 rounded-xl bg-cream border border-line">
                            <span class="font-semibold text-ink">JR Line</span>
                            <span class="text-muted">ไป USJ • อุจิ → นารา • นารา → โรงแรม</span>
                        </div>
                        <div class="flex items-center justify-between p-2.5 rounded-xl bg-cream border border-line">
                            <span class="font-semibold text-ink">Keihan Line</span>
                            <span class="text-muted">ไปเกียวโต (Fushimi Inari, วัดน้ำใส) & อุจิ</span>
                        </div>
                        <div class="flex items-center justify-between p-2.5 rounded-xl bg-cream border border-line">
                            <span class="font-semibold text-ink">Osaka Metro</span>
                            <span class="text-muted">สาย Midosuji (Daikokucho / Namba / Yodoyabashi)</span>
                        </div>
                    </div>
                </div>
            </section>

        </main>

        <!-- Sticky Bottom Quick Bar (Mobile Thumb Friendly) -->
        <footer class="fixed bottom-0 w-full max-w-md bg-white/95 backdrop-blur-md border-t border-line px-4 py-2.5 z-30">
            <div class="grid grid-cols-4 gap-1 text-center">
                <button onclick="switchTab('overview')" class="bottom-btn flex flex-col items-center py-1 rounded-lg text-ink font-semibold" data-btab="overview">
                    <span class="text-base leading-none">🗺️</span>
                    <span class="text-[10px] mt-1">สรุป</span>
                </button>
                <button onclick="switchTab('day1')" class="bottom-btn flex flex-col items-center py-1 rounded-lg text-muted" data-btab="days">
                    <span class="text-base leading-none">📅</span>
                    <span class="text-[10px] mt-1">D1–D6</span>
                </button>
                <button onclick="switchTab('tips')" class="bottom-btn flex flex-col items-center py-1 rounded-lg text-muted" data-btab="tips">
                    <span class="text-base leading-none">💡</span>
                    <span class="text-[10px] mt-1">Tips</span>
                </button>
                <button onclick="window.scrollTo({top:0,behavior:'smooth'})" class="flex flex-col items-center py-1 rounded-lg text-muted">
                    <span class="text-base leading-none">⬆️</span>
                    <span class="text-[10px] mt-1">ขึ้นบน</span>
                </button>
            </div>
        </footer>
    </div>

    <script>
        // ================= TRIP DATA =================
        const tripData = {
            day1: {
                title: 'Day 1 • 16 มี.ค.',
                subtitle: 'Osaka Arrival',
                color: '#D13838',
                icon: '🏙',
                checklist: [
                    { id: 'd1-1', text: 'เดินทางจากสนามบิน เช็คอิน Centara Life Namba Hotel Osaka & เก็บสัมภาระ' },
                    { id: 'd1-2', text: 'ย่าน Shinsekai & หอคอย Tsutenkaku (เดินจากโรงแรม ~10 นาที, ถ่ายรูป & กิน Kushikatsu)' },
                    { id: 'd1-3', text: 'ตลาด Kuromon Ichiba Market (สตรีทฟู้ด & อาหารทะเลสด)' },
                    { id: 'd1-4', text: 'Dotonbori (ถ่ายรูปป้ายกูลิโกะ & ทานมื้อค่ำ)' }
                ],
                route: [
                    { name: 'สนามบิน (KIX)', note: 'เดินทางเข้าเมือง' },
                    { name: 'โรงแรม Centara Life Namba', note: 'เช็คอิน & เก็บสัมภาระ' },
                    { name: 'สถานี Daikokucho', note: 'ขึ้นรถไฟใต้ดินสาย Midosuji' },
                    { name: 'สถานี Namba', note: 'นั่งเพียง 1 สถานี' },
                    { name: 'Dotonbori', note: 'เดินต่อไปถ่ายรูปป้ายกูลิโกะ' }
                ]
            },
            day2: {
                title: 'Day 2 • 17 มี.ค.',
                subtitle: 'Universal Studios Japan',
                color: '#2563EB',
                icon: '🎢',
                checklist: [
                    { id: 'd2-1', text: '⭐ Super Nintendo World' },
                    { id: 'd2-2', text: '⭐ Harry Potter (The Wizarding World)' },
                    { id: 'd2-3', text: '⭐ Minions (Minion Park)' },
                    { id: 'd2-4', text: '⭐ Hollywood Dream - The Ride' },
                    { id: 'd2-5', text: '⭐ Night Parade' }
                ],
                route: [
                    { name: 'โรงแรม Centara Life Namba', note: 'ออกจากโรงแรมช่วงเช้า' },
                    { name: 'สถานี JR Imamiya', note: 'เดินประมาณ 10 นาที → ขึ้น JR สาย Yamatoji' },
                    { name: 'สถานี Nishikujo', note: 'เปลี่ยนเป็น JR สาย Yumesaki' },
                    { name: 'สถานี Universal City', note: 'ใช้เวลารวมประมาณ 30–40 นาที' }
                ]
            },
            day3: {
                title: 'Day 3 • 18 มี.ค.',
                subtitle: 'Kyoto',
                color: '#D97706',
                icon: '⛩️',
                checklist: [
                    { id: 'd3-1', text: 'เช้า: ศาลเจ้า Fushimi Inari (เดินลอดเสาโทริอิสีแดง แนะนำไปเช้าตรู่คนไม่เยอะ)' },
                    { id: 'd3-2', text: 'บ่าย: วัด Kiyomizu-dera (วัดน้ำใส)' },
                    { id: 'd3-3', text: 'เดินเล่นย่านเมืองเก่า Higashiyama' }
                ],
                route: [
                    { name: 'สถานี Daikokucho', note: 'รถไฟใต้ดินสาย Midosuji' },
                    { name: 'สถานี Yodoyabashi', note: 'เปลี่ยนเป็นสาย Keihan Main Line' },
                    { name: 'สถานี Fushimi-Inari', note: 'เที่ยวศาลเจ้าฟูชิมิอินาริ' },
                    { name: 'สถานี Kiyomizu-Gojo', note: 'นั่ง Keihan ต่อไปวัดน้ำใส & Higashiyama' }
                ]
            },
            day4: {
                title: 'Day 4 • 19 มี.ค.',
                subtitle: 'Uji + Nara',
                color: '#4A6B4A',
                icon: '🍵',
                checklist: [
                    { id: 'd4-1', text: 'เช้า (Uji): Matcha Street (Byodoin Omotesando - ชิมขนมและไอศกรีมมัทฉะ)' },
                    { id: 'd4-2', text: 'เช้า (Uji): วัด Byodo-in (ชมหอฟีนิกซ์)' },
                    { id: 'd4-3', text: 'บ่าย (Nara): Nara Park (เดินเล่น & ให้อาหารกวาง)' },
                    { id: 'd4-4', text: 'บ่าย (Nara): วัด Todai-ji (สักการะพระใหญ่ไดบุตสึ)' }
                ],
                route: [
                    { name: 'Daikokucho → Yodoyabashi', note: 'สาย Midosuji' },
                    { name: 'Yodoyabashi → Chushojima', note: 'สาย Keihan Main Line' },
                    { name: 'Chushojima → สถานี Uji', note: 'เปลี่ยนเป็นสาย Keihan Uji' },
                    { name: 'เดินไป JR Uji → JR Nara', note: 'สาย JR Nara (ต่อเดียวถึง)' },
                    { name: 'ขากลับ: JR Nara → JR Shin-Imamiya', note: 'สาย JR Yamatoji Rapid → เดินกลับโรงแรม' }
                ]
            },
            day5: {
                title: 'Day 5 • 20 มี.ค.',
                subtitle: 'Osaka Landmark',
                color: '#D13838',
                icon: '🏯',
                checklist: [
                    { id: 'd5-1', text: 'เช้า: ปราสาทโอซาก้า (Osaka Castle) & เดินชมสวนรอบๆ' },
                    { id: 'd5-2', text: 'Optional (บ่าย-ค่ำ): พิพิธภัณฑ์สัตว์น้ำ Kaiyukan (ชมฉลามวาฬ)' },
                    { id: 'd5-3', text: 'Optional (เย็น): ตึก Umeda Sky Building (ชมวิว 360° พระอาทิตย์ตก)' }
                ],
                route: []
            },
            day6: {
                title: 'Day 6 • 21 มี.ค.',
                subtitle: 'Shopping & Flight Home',
                color: '#262626',
                icon: '🛍',
                checklist: [
                    { id: 'd6-1', text: 'เช็คเอาท์จากโรงแรม Centara Life Namba' },
                    { id: 'd6-2', text: 'เก็บตกซื้อของฝากย่าน Namba หรือแวะ Rinku Premium Outlets ใกล้สนามบิน' },
                    { id: 'd6-3', text: '✈️ เดินทางไปสนามบิน & บินกลับบ้านโดยสวัสดิภาพ' }
                ],
                route: []
            }
        };

        const STORAGE_KEY = 'osaka_trip_2027_checks_v1';
        let savedChecks = JSON.parse(localStorage.getItem(STORAGE_KEY) || '{}');

        // ================= COUNTDOWN =================
        function updateCountdown() {
            const tripDate = new Date('2027-03-16T00:00:00+09:00');
            const now = new Date();
            const diffDays = Math.ceil((tripDate - now) / (1000 * 60 * 60 * 24));
            const el = document.getElementById('countdown-days');
            if (diffDays > 0) {
                el.textContent = `${diffDays} วัน`;
            } else if (diffDays >= -5) {
                el.textContent = 'กำลังเที่ยว!';
            } else {
                el.textContent = 'จบทริปแล้ว';
            }
        }

        // ================= RENDER OVERVIEW CARDS =================
        function renderOverviewCards() {
            const container = document.getElementById('overview-cards');
            container.innerHTML = Object.entries(tripData).map(([key, day]) => `
                <button onclick="switchTab('${key}')" class="w-full text-left bg-white border border-line rounded-2xl p-4 shadow-sm hover:shadow transition flex items-center justify-between">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-xl bg-cream border border-line flex items-center justify-center text-lg shrink-0">${day.icon}</div>
                        <div>
                            <p class="text-[11px] font-semibold uppercase tracking-wider" style="color:${day.color}">${day.title}</p>
                            <p class="text-sm font-bold text-ink">${day.subtitle}</p>
                        </div>
                    </div>
                    <span class="text-muted text-xs">→</span>
                </button>
            `).join('');
        }

        // ================= RENDER CHECKLISTS & ROUTES =================
        function renderDays() {
            Object.entries(tripData).forEach(([dayKey, day]) => {
                // Checklist
                const listEl = document.getElementById(`list-${dayKey}`);
                if (listEl) {
                    listEl.innerHTML = day.checklist.map(item => `
                        <label class="check-item flex items-start gap-3 cursor-pointer select-none">
                            <input type="checkbox" class="sr-only" data-id="${item.id}" ${savedChecks[item.id] ? 'checked' : ''} onchange="toggleCheck('${item.id}')">
                            <span class="check-box mt-0.5 w-5 h-5 rounded-md border border-gray-300 bg-white flex items-center justify-center shrink-0 transition-colors">
                                <svg class="w-3.5 h-3.5 text-white opacity-0 transform scale-75 transition-all" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
                                </svg>
                            </span>
                            <span class="check-text text-sm leading-snug text-ink transition-colors">${item.text}</span>
                        </label>
                    `).join('');
                }

                // Route Timeline
                const routeEl = document.getElementById(`route-${dayKey}`);
                if (routeEl && day.route.length > 0) {
                    routeEl.innerHTML = `<div class="timeline-line"></div>` + day.route.map((stop, idx) => `
                        <div class="relative flex items-start gap-4 pl-1">
                            <div class="w-4 h-4 rounded-full bg-white border-2 shrink-0 mt-0.5 z-10" style="border-color: ${idx === 0 || idx === day.route.length - 1 ? day.color : '#A3A3A3'}"></div>
                            <div>
                                <p class="text-sm font-semibold text-ink leading-tight">${stop.name}</p>
                                <p class="text-xs text-muted mt-0.5">${stop.note}</p>
                            </div>
                        </div>
                    `).join('');
                }
            });
            updateProgress();
        }

        function toggleCheck(id) {
            savedChecks[id] = !savedChecks[id];
            localStorage.setItem(STORAGE_KEY, JSON.stringify(savedChecks));
            updateProgress();
        }

        function updateProgress() {
            let totalItems = 0;
            let totalDone = 0;

            Object.entries(tripData).forEach(([dayKey, day]) => {
                const count = day.checklist.length;
                const done = day.checklist.filter(item => savedChecks[item.id]).length;
                totalItems += count;
                totalDone += done;

                const progEl = document.getElementById(`progress-${dayKey}`);
                const barEl = document.getElementById(`bar-${dayKey}`);
                if (progEl) progEl.textContent = `${done}/${count}`;
                if (barEl) barEl.style.width = `${count ? Math.round((done / count) * 100) : 0}%`;
            });

            document.getElementById('total-done').textContent = totalDone;
            document.getElementById('total-items').textContent = totalItems;
        }

        function resetAllChecklists() {
            savedChecks = {};
            localStorage.removeItem(STORAGE_KEY);
            document.querySelectorAll('input[type="checkbox"]').forEach(cb => cb.checked = false);
            updateProgress();
        }

        // ================= TAB SWITCHING =================
        function switchTab(tabId) {
            document.querySelectorAll('.tab-panel').forEach(panel => panel.classList.remove('active'));
            const target = document.getElementById(`tab-${tabId}`);
            if (target) target.classList.add('active');

            // Update top pills
            document.querySelectorAll('.nav-pill').forEach(pill => {
                const isActive = pill.dataset.tab === tabId;
                pill.classList.toggle('bg-ink', isActive);
                pill.classList.toggle('text-white', isActive);
                pill.classList.toggle('border-ink', isActive);
                pill.classList.toggle('bg-white', !isActive);
                pill.classList.toggle('text-muted', !isActive);
                pill.classList.toggle('border-line', !isActive);
                if (isActive) {
                    pill.scrollIntoView({ behavior: 'smooth', inline: 'center', block: 'nearest' });
                }
            });

            // Update bottom nav highlight
            document.querySelectorAll('.bottom-btn').forEach(btn => {
                const btab = btn.dataset.btab;
                const isActive = (btab === tabId) || (btab === 'days' && tabId.startsWith('day'));
                btn.classList.toggle('text-ink', isActive);
                btn.classList.toggle('font-semibold', isActive);
                btn.classList.toggle('text-muted', !isActive);
            });

            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // Initialize on load
        window.addEventListener('DOMContentLoaded', () => {
            updateCountdown();
            renderOverviewCards();
            renderDays();
        });
    </script>
</body>
</html>

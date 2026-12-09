<!DOCTYPE html>
<html lang="zh-Hant-TW" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>樹林慈雲宮 CIH YUN TEMPLE｜主祀千手千眼觀世音菩薩</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Noto Serif TC & Noto Sans TC -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500;700&family=Noto+Serif+TC:wght@500;600;700;900&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            plum: {
              DEFAULT: '#5B1842',
              dark: '#3F102E',
              light: '#7A245A',
            },
            gold: {
              DEFAULT: '#C89D3C',
              light: '#E5C168',
              dark: '#9E7722',
            },
            parchment: {
              DEFAULT: '#FAF6F0',
              dark: '#F3ECE0',
              border: '#E4D8C4',
            },
            ink: {
              DEFAULT: '#2B211E',
              muted: '#5C4D47',
            },
            vermilion: {
              DEFAULT: '#B8332A',
              dark: '#8F231C',
            },
          },
          fontFamily: {
            serif: ['"Noto Serif TC"', 'serif'],
            sans: ['"Noto Sans TC"', 'sans-serif'],
          },
          boxShadow: {
            sacred: '0 10px 30px -5px rgba(91, 24, 66, 0.12), 0 4px 12px -2px rgba(200, 157, 60, 0.15)',
            goldglow: '0 0 25px rgba(229, 193, 104, 0.35)',
          },
        },
      },
    };
  </script>
  <style>
    html, body {
      max-width: 100%;
      overflow-x: hidden;
    }
    body {
      background-color: #FAF6F0;
      color: #2B211E;
      font-family: 'Noto Sans TC', sans-serif;
      background-image: radial-gradient(rgba(200, 157, 60, 0.12) 1px, transparent 1px);
      background-size: 28px 28px;
    }
    .font-serif-tc {
      font-family: 'Noto Serif TC', serif;
    }
    .vertical-rl {
      writing-mode: vertical-rl;
      text-orientation: upright;
    }
    .sacred-card {
      background: linear-gradient(180deg, #FFFFFF 0%, #FAF6F0 100%);
      border: 1px solid #E4D8C4;
      position: relative;
    }
    .sacred-card::before {
      content: '';
      position: absolute;
      inset: 5px;
      border: 1px solid rgba(200, 157, 60, 0.28);
      border-radius: 0.65rem;
      pointer-events: none;
    }
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #F3ECE0;
    }
    ::-webkit-scrollbar-thumb {
      background: #C89D3C;
      border-radius: 4px;
    }
    @keyframes slowSpin {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
    .animate-mandala {
      animation: slowSpin 90s linear infinite;
    }
    @media print {
      body * {
        visibility: hidden;
      }
      #receipt-print-area, #receipt-print-area * {
        visibility: visible;
      }
      #receipt-print-area {
        position: fixed;
        left: 0;
        top: 0;
        width: 100%;
        background: #FAF6F0 !important;
      }
    }
  </style>
</head>
<body class="antialiased selection:bg-plum selection:text-gold-light">

  <!-- ==================== TOP NAVIGATION BAR (精簡緊湊防折行設計) ==================== -->
  <header class="sticky top-0 z-40 w-full bg-plum-dark/95 backdrop-blur-md border-b border-gold/40 shadow-lg text-parchment">
    <div class="max-w-7xl mx-auto px-3 sm:px-5 lg:px-8">
      <div class="flex items-center justify-between h-16 md:h-20 gap-2">
        <!-- Brand Emblem & Title -->
        <a href="#hero" class="flex items-center gap-2 sm:gap-2.5 group shrink-0">
          <div class="w-9 h-9 md:w-11 md:h-11 rounded-full bg-gradient-to-br from-gold-light via-gold to-gold-dark p-0.5 shadow-goldglow flex items-center justify-center shrink-0">
            <div class="w-full h-full rounded-full bg-plum-dark flex items-center justify-center">
              <svg class="w-5 h-5 md:w-6 md:h-6 text-gold-light group-hover:scale-105 transition-transform" viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="2">
                <circle cx="32" cy="32" r="26" stroke-dasharray="3 3" />
                <circle cx="32" cy="32" r="18" />
                <path d="M32 6C35 16 35 22 32 32C29 22 29 16 32 6Z" fill="currentColor" fill-opacity="0.25"/>
                <path d="M32 58C35 48 35 42 32 32C29 42 29 48 32 58Z" fill="currentColor" fill-opacity="0.25"/>
                <path d="M6 32C16 29 22 29 32 32C22 35 16 35 6 32Z" fill="currentColor" fill-opacity="0.25"/>
                <path d="M58 32C48 29 42 29 32 32C42 35 48 35 58 32Z" fill="currentColor" fill-opacity="0.25"/>
                <circle cx="32" cy="32" r="5" fill="#E5C168" />
              </svg>
            </div>
          </div>
          <div class="shrink-0">
            <div class="flex items-center gap-1.5">
              <span class="font-serif-tc text-base sm:text-xl font-bold tracking-wider text-gold-light leading-none">樹林慈雲宮</span>
              <span class="hidden 2xl:inline-block text-[10px] px-1.5 py-0.5 rounded bg-vermilion text-white font-medium leading-none">民國93年創立</span>
            </div>
            <p class="text-[9px] sm:text-[11px] tracking-[0.18em] text-parchment/75 uppercase mt-1 leading-none">CIH YUN TEMPLE</p>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden lg:flex items-center gap-4 xl:gap-6 text-xs xl:text-sm font-medium shrink-0">
          <a href="#history" class="hover:text-gold-light transition-colors py-2">宮廟沿革</a>
          <a href="#chronicles" class="hover:text-gold-light transition-colors py-2">慈雲記事</a>
          <a href="#festivals" class="hover:text-gold-light transition-colors py-2">神明慶典</a>
          <a href="#services" class="hover:text-gold-light transition-colors py-2">祝壽法會登記</a>
          <a href="#honor-roll" class="hover:text-gold-light transition-colors py-2">功德芳名錄</a>
        </nav>

        <!-- Action Buttons -->
        <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
          <button onclick="openHonorModal()" class="inline-flex items-center gap-1 px-2.5 sm:px-3 py-1.5 sm:py-2 rounded-xl bg-gradient-to-r from-gold to-gold-dark text-plum-dark font-bold text-xs shadow-md hover:brightness-110 transition cursor-pointer shrink-0">
            <span>芳名查詢</span>
            <span id="nav-reg-count" class="px-1.5 py-0.2 bg-plum-dark text-gold-light rounded-full text-[11px]">8</span>
          </button>

          <!-- Mobile Hamburger -->
          <button id="mobile-menu-btn" class="lg:hidden p-2 rounded-lg text-gold-light hover:bg-plum/60 focus:outline-none shrink-0" aria-label="開啟選單">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
            </svg>
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile & Tablet Dropdown Menu -->
    <div id="mobile-menu" class="hidden lg:hidden bg-plum-dark border-t border-gold/30 px-4 pt-3 pb-5 space-y-1.5 shadow-2xl">
      <a href="#history" onclick="closeMobileMenu()" class="block px-3.5 py-2.5 rounded-xl hover:bg-plum text-parchment font-medium">宮廟沿革</a>
      <a href="#chronicles" onclick="closeMobileMenu()" class="block px-3.5 py-2.5 rounded-xl hover:bg-plum text-parchment font-medium">慈雲記事</a>
      <a href="#festivals" onclick="closeMobileMenu()" class="block px-3.5 py-2.5 rounded-xl hover:bg-plum text-parchment font-medium">神明慶典</a>
      <a href="#services" onclick="closeMobileMenu()" class="block px-3.5 py-2.5 rounded-xl hover:bg-plum text-gold-light font-bold">線上祝壽／斗燈／普渡登記</a>
      <a href="#honor-roll" onclick="closeMobileMenu()" class="block px-3.5 py-2.5 rounded-xl hover:bg-plum text-parchment font-medium">功德芳名錄</a>
    </div>
  </header>

  <!-- ==================== 1. HERO BANNER (首頁主視覺 - 手機與電腦自適應) ==================== -->
  <section id="hero" class="relative overflow-hidden bg-gradient-to-br from-plum-dark via-plum to-[#471334] text-parchment border-b-4 border-gold">
    <!-- Decorative Background Mandala SVG -->
    <div class="absolute -left-24 -top-24 w-[420px] sm:w-[520px] h-[420px] sm:h-[520px] opacity-15 pointer-events-none">
      <svg class="w-full h-full animate-mandala text-gold-light" viewBox="0 0 200 200" fill="none" stroke="currentColor">
        <circle cx="100" cy="100" r="95" stroke-width="0.8" stroke-dasharray="4 3" />
        <circle cx="100" cy="100" r="80" stroke-width="1" />
        <circle cx="100" cy="100" r="62" stroke-width="0.6" />
        <circle cx="100" cy="100" r="40" stroke-width="1.2" />
        <g stroke-width="0.7">
          <line x1="100" y1="5" x2="100" y2="195" />
          <line x1="5" y1="100" x2="195" y2="100" />
          <line x1="33" y1="33" x2="167" y2="167" />
          <line x1="167" y1="33" x2="33" y2="167" />
          <polygon points="100,15 125,75 185,100 125,125 100,185 75,125 15,100 75,75" />
          <polygon points="100,25 140,60 175,100 140,140 100,175 60,140 25,100 60,60" />
        </g>
      </svg>
    </div>

    <div class="absolute right-0 bottom-0 w-96 h-96 bg-gold/10 rounded-full blur-3xl pointer-events-none"></div>

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10 sm:py-14 md:py-20 relative z-10">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-10 items-center">

        <!-- Left / Center Sacred Title & Plaque Details -->
        <div class="lg:col-span-7 text-center lg:text-left space-y-5 sm:space-y-6">
          <div class="inline-flex items-center gap-2 px-3.5 sm:px-4 py-1.5 rounded-full bg-plum-dark/80 border border-gold/50 text-gold-light text-xs sm:text-sm tracking-wider">
            <span class="w-2 h-2 rounded-full bg-gold-light animate-pulse shrink-0"></span>
            <span>CIH YUN TEMPLE ・ 新北市樹林區信仰聖地</span>
          </div>

          <div class="space-y-1.5 sm:space-y-2">
            <h1 class="font-serif-tc text-3xl sm:text-5xl md:text-6xl font-black tracking-[0.15em] sm:tracking-[0.18em] text-transparent bg-clip-text bg-gradient-to-b from-[#FFF3C4] via-gold-light to-gold drop-shadow">
              樹林慈雲宮
            </h1>
            <p class="font-serif-tc text-xs sm:text-base tracking-[0.35em] sm:tracking-[0.45em] text-gold-light/85 font-semibold">
              CIH &nbsp; YUN &nbsp; TEMPLE
            </p>
          </div>

          <!-- Official Plaque Badges -->
          <div class="flex flex-wrap justify-center lg:justify-start gap-2.5 sm:gap-3 pt-1">
            <div class="px-3.5 sm:px-4 py-2 sm:py-2.5 rounded-xl bg-plum-dark/90 border border-gold/60 shadow-inner flex items-center gap-2">
              <span class="px-2 py-0.5 rounded bg-vermilion text-white text-xs font-bold shrink-0">主祀</span>
              <span class="font-serif-tc text-sm sm:text-lg font-bold text-gold-light tracking-wider">千手千眼觀世音菩薩</span>
            </div>
            <div class="px-3.5 sm:px-4 py-2 sm:py-2.5 rounded-xl bg-plum-dark/90 border border-gold/60 shadow-inner flex items-center gap-2">
              <span class="px-2 py-0.5 rounded bg-gold text-plum-dark text-xs font-bold shrink-0">創立</span>
              <span class="font-serif-tc text-xs sm:text-base font-semibold text-parchment tracking-wider">民國93年農曆3月19日</span>
            </div>
          </div>

          <!-- Sacred Couplet Banner -->
          <div class="p-3.5 sm:p-5 rounded-2xl bg-gradient-to-r from-plum-dark/95 via-plum-dark/80 to-plum-dark/95 border border-gold/40 shadow-xl">
            <div class="flex items-center justify-center lg:justify-start gap-2.5 sm:gap-3">
              <div class="w-8 h-8 rounded-lg bg-vermilion flex items-center justify-center text-gold-light font-serif-tc font-bold text-xs sm:text-sm shrink-0 border border-gold/50">
                法語
              </div>
              <p class="font-serif-tc text-base sm:text-xl md:text-2xl font-bold text-gold-light tracking-[0.1em] sm:tracking-[0.15em]">
                慈雲廣佈施甘露，法澤普照潤萬民
              </p>
            </div>
          </div>

          <!-- CTA Buttons -->
          <div class="flex flex-col sm:flex-row justify-center lg:justify-start gap-3 pt-1">
            <a href="#services" onclick="switchRegTab('guanyin')" class="px-5 sm:px-6 py-3.5 rounded-xl bg-gradient-to-r from-vermilion to-vermilion-dark text-white font-bold text-sm sm:text-base border border-gold/60 shadow-lg hover:brightness-110 transition flex items-center justify-center gap-2">
              <span>二月十九觀音聖誕祝壽</span>
              <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6"/></svg>
            </a>
            <a href="#services" onclick="switchRegTab('general')" class="px-5 sm:px-6 py-3.5 rounded-xl bg-plum-dark/90 text-gold-light font-bold text-sm sm:text-base border border-gold/60 hover:bg-plum transition text-center">
              線上供品贊助與登記
            </a>
          </div>
        </div>

        <!-- Right Sacred Altar Visual Showcase Card -->
        <div class="lg:col-span-5 w-full">
          <div class="relative mx-auto max-w-md rounded-2xl bg-gradient-to-b from-[#2A0E24] to-[#1D0715] p-3.5 sm:p-5 border-2 border-[#D4AF37] shadow-[0_0_35px_rgba(212,175,55,0.28)]">
            <!-- Corner Gold Filigree -->
            <div class="absolute top-2 left-2 w-4 h-4 sm:w-5 sm:h-5 border-t-2 border-l-2 border-gold-light z-20 pointer-events-none"></div>
            <div class="absolute top-2 right-2 w-4 h-4 sm:w-5 sm:h-5 border-t-2 border-r-2 border-gold-light z-20 pointer-events-none"></div>
            <div class="absolute bottom-2 left-2 w-4 h-4 sm:w-5 sm:h-5 border-b-2 border-l-2 border-gold-light z-20 pointer-events-none"></div>
            <div class="absolute bottom-2 right-2 w-4 h-4 sm:w-5 sm:h-5 border-b-2 border-r-2 border-gold-light z-20 pointer-events-none"></div>

            <!-- Temple Couplet Pillars & Central Guanyin Sacred Photograph -->
            <div class="flex items-stretch justify-between gap-2 sm:gap-2.5 py-1">
              <!-- Left Couplet -->
              <div class="vertical-rl font-serif-tc text-[11px] sm:text-sm tracking-[0.25em] sm:tracking-[0.35em] text-gold-light bg-[#3B1432]/85 border border-[#D4AF37]/45 rounded-lg py-2.5 px-1 sm:px-1.5 flex items-center justify-center shadow-inner select-none shrink-0">
                法澤普照潤萬民
              </div>

              <!-- Central Sacred Statue Photograph Frame -->
              <div class="flex-1 min-w-0 flex flex-col items-center justify-center bg-gradient-to-b from-[#3B1432] via-[#2A0E24] to-[#1D0715] rounded-xl border border-[#D4AF37]/50 p-1.5 sm:p-2 relative overflow-hidden group">
                <div onclick="openSacredLightbox(currentHeroPhotoIndex)" class="relative w-full h-64 sm:h-80 rounded-lg overflow-hidden border border-[#D4AF37]/60 shadow-inner cursor-zoom-in">
                  <img
                    id="hero-sacred-img"
                    src="935783316_29748350458094435_2324188904948429812_n.jpg"
                    alt="樹林慈雲宮 千手千眼觀世音菩薩聖像"
                    style="object-fit: cover; object-position: center top;"
                    class="w-full h-full transition-all duration-500 group-hover:scale-105"
                    onerror="handleSacredImgError(this)"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-[#1D0715]/85 via-transparent to-transparent pointer-events-none"></div>
                  <span class="absolute top-2 right-2 px-2 py-0.5 rounded bg-plum-dark/80 border border-gold/50 text-[10px] text-gold-light opacity-95">
                    🔍 點擊放大
                  </span>
                  <div class="absolute bottom-2 inset-x-2 text-center pointer-events-none">
                    <span id="hero-sacred-caption" class="font-serif-tc text-xs sm:text-sm font-bold text-gold-light tracking-wider drop-shadow">
                      千手千眼觀世音菩薩聖像
                    </span>
                  </div>
                </div>
              </div>

              <!-- Right Couplet -->
              <div class="vertical-rl font-serif-tc text-[11px] sm:text-sm tracking-[0.25em] sm:tracking-[0.35em] text-gold-light bg-[#3B1432]/85 border border-[#D4AF37]/45 rounded-lg py-2.5 px-1 sm:px-1.5 flex items-center justify-center shadow-inner select-none shrink-0">
                慈雲廣佈施甘露
              </div>
            </div>

            <!-- Interactive Thumbnail Switcher for Sacred Photographs + Upload Button -->
            <div class="mt-3 pt-3 border-t border-[#D4AF37]/30">
              <div class="flex items-center justify-between gap-2 mb-2">
                <span class="text-[11px] text-gold-light/85 font-serif-tc truncate">切換殿堂聖像・或加入自有照片</span>
                <button type="button" onclick="openUploadSacredModal()" class="px-2.5 py-1 rounded-lg bg-gradient-to-r from-gold to-gold-dark text-plum-dark font-bold text-[11px] shadow hover:brightness-110 transition cursor-pointer flex items-center gap-1 shrink-0">
                  <span>＋ 加入自有照片</span>
                </button>
              </div>
              <div class="grid grid-cols-4 gap-1.5 sm:gap-2 max-h-36 overflow-y-auto pr-0.5" id="hero-photo-thumbs">
                <!-- Populated by JS -->
              </div>
            </div>

            <!-- Temple Red Seal Stamp -->
            <div class="mt-2.5 pt-2 border-t border-[#D4AF37]/20 flex items-center justify-between text-xs text-parchment/80">
              <span>正殿聖境・香火鼎盛</span>
              <span class="px-2 py-0.5 border border-vermilion bg-vermilion/25 text-gold-light font-serif-tc rounded">樹林慈雲宮印</span>
            </div>
          </div>
        </div>
      </div>

      <!-- 4 Quick-Jump Action Cards -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4 mt-10 sm:mt-12">
        <a href="#services" onclick="switchRegTab('general')" class="group p-4 rounded-2xl bg-plum-dark/85 hover:bg-plum-dark border border-gold/40 hover:border-gold-light transition-all shadow-lg flex items-center gap-3.5">
          <div class="w-11 h-11 sm:w-12 sm:h-12 rounded-xl bg-gold/15 border border-gold/40 flex items-center justify-center text-2xl shrink-0 group-hover:scale-110 transition-transform">🍑</div>
          <div class="min-w-0">
            <h3 class="font-serif-tc font-bold text-gold-light text-sm sm:text-base truncate">神明慶典祝壽供品</h3>
            <p class="text-xs text-parchment/75 mt-0.5 truncate">水果・鮮花・香塔・供品贊助</p>
          </div>
        </a>

        <a href="#services" onclick="switchRegTab('doulamp')" class="group p-4 rounded-2xl bg-plum-dark/85 hover:bg-plum-dark border border-gold/40 hover:border-gold-light transition-all shadow-lg flex items-center gap-3.5">
          <div class="w-11 h-11 sm:w-12 sm:h-12 rounded-xl bg-gold/15 border border-gold/40 flex items-center justify-center text-2xl shrink-0 group-hover:scale-110 transition-transform">🏮</div>
          <div class="min-w-0">
            <h3 class="font-serif-tc font-bold text-gold-light text-sm sm:text-base truncate">年度斗母星君斗燈</h3>
            <p class="text-xs text-parchment/75 mt-0.5 truncate">禮斗延壽・元辰光彩祈福</p>
          </div>
        </a>

        <a href="#services" onclick="switchRegTab('guanyin')" class="group p-4 rounded-2xl bg-vermilion-dark/90 hover:bg-vermilion border border-gold/60 transition-all shadow-lg flex items-center gap-3.5">
          <div class="w-11 h-11 sm:w-12 sm:h-12 rounded-xl bg-gold/20 border border-gold/50 flex items-center justify-center text-2xl shrink-0 group-hover:scale-110 transition-transform">🪷</div>
          <div class="min-w-0">
            <h3 class="font-serif-tc font-bold text-white text-sm sm:text-base truncate">二月十九觀音聖誕</h3>
            <p class="text-xs text-gold-light mt-0.5 truncate">專屬祝壽供品暨紅榜芳名</p>
          </div>
        </a>

        <a href="#services" onclick="switchRegTab('pudu')" class="group p-4 rounded-2xl bg-plum-dark/85 hover:bg-plum-dark border border-gold/40 hover:border-gold-light transition-all shadow-lg flex items-center gap-3.5">
          <div class="w-11 h-11 sm:w-12 sm:h-12 rounded-xl bg-gold/15 border border-gold/40 flex items-center justify-center text-2xl shrink-0 group-hover:scale-110 transition-transform">🌾</div>
          <div class="min-w-0">
            <h3 class="font-serif-tc font-bold text-gold-light text-sm sm:text-base truncate">七月普渡法會贊普</h3>
            <p class="text-xs text-parchment/75 mt-0.5 truncate">冥陽兩利・愛心白米轉贈</p>
          </div>
        </a>
      </div>
    </div>
  </section>

  <!-- ==================== 2. 宮廟沿革 (TEMPLE HISTORY & HERITAGE) ==================== -->
  <section id="history" class="py-14 sm:py-16 md:py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="text-center max-w-3xl mx-auto mb-10 sm:mb-14">
      <span class="inline-block px-3 py-1 rounded-full bg-plum/10 text-plum font-semibold text-xs tracking-widest mb-2">TEMPLE HERITAGE</span>
      <h2 class="font-serif-tc text-2xl sm:text-4xl font-bold text-plum-dark tracking-wider">宮廟沿革</h2>
      <div class="flex items-center justify-center gap-3 mt-3">
        <span class="h-px w-12 bg-gold"></span>
        <span class="text-gold text-sm">❖</span>
        <span class="h-px w-12 bg-gold"></span>
      </div>
    </div>

    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 sm:gap-8 items-start">
      <!-- Narrative Card -->
      <div class="lg:col-span-7 sacred-card rounded-2xl p-5 sm:p-10 shadow-sacred">
        <div class="flex items-center justify-between border-b border-parchment-border pb-4 mb-5 sm:mb-6 gap-3">
          <div>
            <h3 class="font-serif-tc text-lg sm:text-2xl font-bold text-plum">慈雲護佑・大悲願力</h3>
            <p class="text-xs text-ink-muted mt-1">創立於中華民國九十三年農曆三月十九日</p>
          </div>
          <div class="w-11 h-11 sm:w-12 sm:h-12 border-2 border-vermilion rounded-lg flex items-center justify-center text-vermilion font-serif-tc font-bold text-xs leading-tight text-center p-1 select-none rotate-3 shrink-0">
            慈雲<br/>寶印
          </div>
        </div>

        <div class="space-y-4 text-ink leading-relaxed text-sm sm:text-base">
          <p>
            <strong class="text-plum font-serif-tc">樹林慈雲宮</strong>創立於<span class="font-semibold text-vermilion">民國九十三年（西元2004年）農曆三月十九日</span>，恭奉大慈大悲<strong class="text-plum">「千手千眼觀世音菩薩」</strong>為鎮殿主神。觀世音菩薩具足千手護持、千眼照見之無量威德，聞聲救苦、廣施甘露，庇佑地方信眾闔家平安、消災解厄。
          </p>
          <p>
            建宮以來，承蒙十方善信大德虔誠護持，殿內莊嚴恭奉<strong class="text-plum">千手千眼觀世音菩薩</strong>、<strong class="text-plum">十一面千手千眼觀世音菩薩</strong>、<strong class="text-plum">中壇元帥（三太子）</strong>及<strong class="text-plum">斗母星君</strong>等諸天聖神。殿堂雕樑畫棟、金碧輝煌，木雕龍柱與蓮花寶座法相莊嚴，展現傳統工藝與清淨道場之美。
          </p>
          <p>
            本宮秉持觀世音菩薩「無緣大慈、同體大悲」之精神，除定期舉辦諸神佛聖誕祝壽大典、農曆七月中元普渡法會及年度斗母星君禮斗祈福法會外，更長年推動白米捐贈與冬令救濟，將信眾的善念化為實際社會關懷。
          </p>
        </div>

        <!-- Sacred Statues Showcase Mini-Gallery -->
        <div class="mt-7 sm:mt-8 pt-6 border-t border-parchment-border">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-3.5">
            <h4 class="font-serif-tc text-sm sm:text-lg font-bold text-plum-dark flex items-center gap-2">
              <span class="w-1.5 h-5 bg-gold rounded-sm shrink-0"></span>
              <span>殿堂聖像巡禮（點擊聖像可放大瞻仰）</span>
            </h4>
            <div class="flex items-center gap-2">
              <span id="heritage-photo-count" class="text-xs text-ink-muted">共 4 幀殿堂實景</span>
              <button type="button" onclick="openUploadSacredModal()" class="px-3 py-1.5 rounded-lg bg-plum text-gold-light hover:bg-plum-dark text-xs font-bold shadow-sm transition cursor-pointer">
                ＋ 加入自有聖像照片
              </button>
            </div>
          </div>
          <div id="heritage-shrine-gallery" class="grid grid-cols-2 sm:grid-cols-4 gap-3 sm:gap-3.5">
            <!-- Populated dynamically via JS -->
          </div>
        </div>
      </div>

      <!-- Milestones Timeline -->
      <div class="lg:col-span-5 space-y-4 sm:space-y-5">
        <div class="sacred-card rounded-2xl p-5 sm:p-6 shadow-sacred border-l-4 border-l-vermilion">
          <div class="flex items-center gap-2 text-vermilion font-bold text-xs tracking-wider mb-1">
            <span>民國 93 年（2004）農曆 3 月 19 日</span>
          </div>
          <h4 class="font-serif-tc text-base sm:text-lg font-bold text-plum-dark">樹林慈雲宮創立安座</h4>
          <p class="text-xs sm:text-sm text-ink-muted mt-2 leading-relaxed">
            恭迎千手千眼觀世音菩薩聖駕安座，正式立宮濟世，開啟樹林地區弘揚觀音慈悲法門之基業。
          </p>
        </div>

        <div class="sacred-card rounded-2xl p-5 sm:p-6 shadow-sacred border-l-4 border-l-gold">
          <div class="flex items-center gap-2 text-gold-dark font-bold text-xs tracking-wider mb-1">
            <span>殿堂莊嚴修繕與聖像安奉</span>
          </div>
          <h4 class="font-serif-tc text-base sm:text-lg font-bold text-plum-dark">金雕神龕與十一面觀音聖殿圓成</h4>
          <p class="text-xs sm:text-sm text-ink-muted mt-2 leading-relaxed">
            匯聚十方信眾善緣，完成正殿金龍神龕雕塑、青銅雙龍寶鼎及偏殿十一面千手千眼觀世音菩薩莊嚴法相安奉。
          </p>
        </div>

        <div class="sacred-card rounded-2xl p-5 sm:p-6 shadow-sacred border-l-4 border-l-plum">
          <div class="flex items-center gap-2 text-plum font-bold text-xs tracking-wider mb-1">
            <span>弘法利生・慈善共行</span>
          </div>
          <h4 class="font-serif-tc text-base sm:text-lg font-bold text-plum-dark">年度禮斗法會與愛心贊普捐贈</h4>
          <p class="text-xs sm:text-sm text-ink-muted mt-2 leading-relaxed">
            每年舉辦觀音聖誕祝壽、農曆七月普渡法會與九月禮斗法會，並將贊普白米物資轉贈弱勢家庭，落實人間佛教精神。
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- ==================== 3. 慈雲記事 (TEMPLE CHRONICLES & NEWS) ==================== -->
  <section id="chronicles" class="py-14 sm:py-16 md:py-24 bg-parchment-dark/75 border-y border-parchment-border">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex flex-col md:flex-row md:items-end justify-between mb-8 sm:mb-10 gap-4">
        <div>
          <span class="inline-block px-3 py-1 rounded-full bg-gold/20 text-gold-dark font-semibold text-xs tracking-widest mb-2">CIH YUN CHRONICLES</span>
          <h2 class="font-serif-tc text-2xl sm:text-4xl font-bold text-plum-dark tracking-wider">慈雲記事</h2>
          <p class="text-xs sm:text-sm text-ink-muted mt-1.5">記錄慈雲宮法會盛典、慈善公益與信眾感恩點滴</p>
        </div>

        <div class="flex flex-wrap gap-2" id="chronicle-filters">
          <button onclick="filterChronicles('all')" data-cat="all" class="chron-btn active px-3.5 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-plum text-gold-light shadow transition cursor-pointer">全部記事</button>
          <button onclick="filterChronicles('法會盛典')" data-cat="法會盛典" class="chron-btn px-3.5 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-medium bg-white text-ink hover:bg-plum/10 border border-parchment-border transition cursor-pointer">法會盛典</button>
          <button onclick="filterChronicles('慈善公益')" data-cat="慈善公益" class="chron-btn px-3.5 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-medium bg-white text-ink hover:bg-plum/10 border border-parchment-border transition cursor-pointer">慈善公益</button>
          <button onclick="filterChronicles('神恩感應')" data-cat="神恩感應" class="chron-btn px-3.5 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-medium bg-white text-ink hover:bg-plum/10 border border-parchment-border transition cursor-pointer">神恩感應</button>
        </div>
      </div>

      <div id="chronicles-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5 sm:gap-6">
        <!-- Populated dynamically via JS -->
      </div>
    </div>
  </section>

  <!-- ==================== 4. 神明慶典 (DEITY FESTIVALS & CELEBRATIONS) ==================== -->
  <section id="festivals" class="py-14 sm:py-16 md:py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="text-center max-w-3xl mx-auto mb-8 sm:mb-10">
      <span class="inline-block px-3 py-1 rounded-full bg-vermilion/10 text-vermilion font-semibold text-xs tracking-widest mb-2">SACRED CELEBRATIONS</span>
      <h2 class="font-serif-tc text-2xl sm:text-4xl font-bold text-plum-dark tracking-wider">神明慶典</h2>
      <p class="text-xs sm:text-sm text-ink-muted mt-2">誠邀十方善信於宮慶暨列位尊神聖誕千秋之際，敬備鮮花素果、香塔供品祝壽祈福</p>
    </div>

    <!-- Deity Selector Menu, Search & Add Custom Festival Bar -->
    <div class="sacred-card rounded-2xl p-4 sm:p-6 mb-7 sm:mb-8 shadow-sm space-y-4">
      <div class="grid grid-cols-1 md:grid-cols-12 gap-3.5 items-end">
        <div class="md:col-span-5">
          <label for="festival-deity-select" class="block text-xs font-bold text-plum mb-1">選擇宮慶或神明聖號（選單篩選）</label>
          <select id="festival-deity-select" onchange="filterFestivals(this.value)" class="w-full px-3.5 py-2.5 rounded-xl bg-white border-2 border-gold/60 text-sm font-bold text-plum-dark focus:outline-none focus:border-plum cursor-pointer">
            <option value="all">全部神明慶典（宮慶暨列位尊神聖誕）</option>
            <option value="宮慶">宮慶（樹林慈雲宮創立紀念日）</option>
            <option value="觀世音菩薩">觀世音菩薩（二月十九／六月十九／九月十九）</option>
            <option value="瑤池金母娘娘">瑤池金母娘娘（農曆七月十八日）</option>
            <option value="地母娘娘">地母娘娘（農曆十月十八日）</option>
            <option value="驪山老母娘娘">驪山老母娘娘（農曆六月十五日）</option>
            <option value="九天玄女娘娘">九天玄女娘娘（農曆二月十五日／八月十八日）</option>
            <option value="天上聖母娘娘">天上聖母娘娘（農曆三月廿三日）</option>
            <option value="天官武財神">天官武財神（農曆三月十五日）</option>
            <option value="中壇元帥">中壇元帥（農曆九月初九日）</option>
            <option value="關聖帝君">關聖帝君（農曆六月廿四日）</option>
            <option value="蓮花太子">蓮花太子（農曆四月初八日）</option>
            <option value="斗母星君">斗母星君（農曆九月初九日）</option>
            <option value="虎爺將軍">虎爺將軍（農曆六月初六日）</option>
          </select>
        </div>

        <div class="md:col-span-4">
          <label for="festival-search" class="block text-xs font-bold text-ink-muted mb-1">搜尋聖號或農曆聖誕日期</label>
          <div class="relative">
            <input type="text" id="festival-search" oninput="renderFestivals()" placeholder="輸入神明名稱或農曆日期..." class="w-full pl-9 pr-4 py-2.5 rounded-xl bg-white border border-parchment-border text-sm focus:outline-none focus:border-plum" />
            <svg class="w-4 h-4 text-ink-muted absolute left-3 top-3" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z" />
            </svg>
          </div>
        </div>

        <div class="md:col-span-3">
          <button type="button" onclick="openAddFestivalModal()" class="w-full py-2.5 px-4 rounded-xl bg-gradient-to-r from-plum to-plum-dark text-gold-light font-bold text-sm shadow-md hover:brightness-110 transition cursor-pointer flex items-center justify-center gap-1.5">
            <span>＋ 新增神明慶典</span>
          </button>
        </div>
      </div>

      <!-- Quick Pill Tabs (手機版支援橫向滑動或整齊折行) -->
      <div class="pt-3 border-t border-parchment-border">
        <div class="flex flex-wrap gap-1.5" id="festival-filters">
          <button onclick="filterFestivals('all')" data-fest="all" class="fest-btn active px-3 py-1.5 rounded-lg text-xs font-bold bg-plum text-gold-light cursor-pointer">全部</button>
          <button onclick="filterFestivals('宮慶')" data-fest="宮慶" class="fest-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-parchment text-ink hover:bg-plum/10 border border-parchment-border cursor-pointer">宮慶</button>
          <button onclick="filterFestivals('觀世音菩薩')" data-fest="觀世音菩薩" class="fest-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-parchment text-ink hover:bg-plum/10 border border-parchment-border cursor-pointer">觀世音菩薩</button>
          <button onclick="filterFestivals('瑤池金母娘娘')" data-fest="瑤池金母娘娘" class="fest-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-parchment text-ink hover:bg-plum/10 border border-parchment-border cursor-pointer">瑤池金母娘娘</button>
          <button onclick="filterFestivals('地母娘娘')" data-fest="地母娘娘" class="fest-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-parchment text-ink hover:bg-plum/10 border border-parchment-border cursor-pointer">地母娘娘</button>
          <button onclick="filterFestivals('驪山老母娘娘')" data-fest="驪山老母娘娘" class="fest-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-parchment text-ink hover:bg-plum/10 border border-parchment-border cursor-pointer">驪山老母娘娘</button>
          <button onclick="filterFestivals('九天玄女娘娘')" data-fest="九天玄女娘娘" class="fest-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-parchment text-ink hover:bg-plum/10 border border-parchment-border cursor-pointer">九天玄女娘娘</button>
          <button onclick="filterFestivals('天上聖母娘娘')" data-fest="天上聖母娘娘" class="fest-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-parchment text-ink hover:bg-plum/10 border border-parchment-border cursor-pointer">天上聖母娘娘</button>
          <button onclick="filterFestivals('天官武財神')" data-fest="天官武財神" class="fest-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-parchment text-ink hover:bg-plum/10 border border-parchment-border cursor-pointer">天官武財神</button>
          <button onclick="filterFestivals('中壇元帥')" data-fest="中壇元帥" class="fest-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-parchment text-ink hover:bg-plum/10 border border-parchment-border cursor-pointer">中壇元帥</button>
          <button onclick="filterFestivals('關聖帝君')" data-fest="關聖帝君" class="fest-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-parchment text-ink hover:bg-plum/10 border border-parchment-border cursor-pointer">關聖帝君</button>
          <button onclick="filterFestivals('蓮花太子')" data-fest="蓮花太子" class="fest-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-parchment text-ink hover:bg-plum/10 border border-parchment-border cursor-pointer">蓮花太子</button>
          <button onclick="filterFestivals('斗母星君')" data-fest="斗母星君" class="fest-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-parchment text-ink hover:bg-plum/10 border border-parchment-border cursor-pointer">斗母星君</button>
          <button onclick="filterFestivals('虎爺將軍')" data-fest="虎爺將軍" class="fest-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-parchment text-ink hover:bg-plum/10 border border-parchment-border cursor-pointer">虎爺將軍</button>
        </div>
      </div>
    </div>

    <div id="festivals-list" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-5">
      <!-- Rendered via JS -->
    </div>
  </section>

  <!-- ==================== 5. 線上登記與供品贊助專區 (4 INTERACTIVE REGISTRATION MODULES) ==================== -->
  <section id="services" class="py-14 sm:py-16 md:py-24 bg-gradient-to-b from-plum-dark via-[#481234] to-plum-dark text-parchment border-t-4 border-gold">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center max-w-3xl mx-auto mb-8 sm:mb-10">
        <span class="inline-block px-3.5 py-1 rounded-full bg-gold/20 border border-gold/50 text-gold-light font-semibold text-xs tracking-widest mb-2">ONLINE MERIT & REGISTRATION</span>
        <h2 class="font-serif-tc text-2xl sm:text-4xl font-bold text-gold-light tracking-wider">線上祈福登記與祝壽供品贊助</h2>
        <p class="text-xs sm:text-sm text-parchment/80 mt-2">請選擇欲登記之項目，勾選祝壽供品或斗燈方案並填寫祈福疏文資料，系統將即時為您登錄功德芳名並開立電子憑證</p>
      </div>

      <!-- 4 Main Module Tabs -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-3 mb-7 sm:mb-8" role="tablist">
        <button onclick="switchRegTab('general')" id="tab-btn-general" class="reg-tab-btn p-3.5 sm:p-4 rounded-2xl border-2 text-left transition-all cursor-pointer bg-parchment text-plum-dark border-gold-light shadow-xl">
          <div class="flex items-center justify-between">
            <span class="text-xs font-bold px-2 py-0.5 rounded bg-plum text-gold-light">項目一</span>
            <span class="text-xl">🍑</span>
          </div>
          <h3 class="font-serif-tc font-bold text-base sm:text-lg mt-2">各神明慶典祝壽供品</h3>
          <p class="text-xs opacity-80 mt-0.5">水果・鮮花・香塔・供品贊助</p>
        </button>

        <button onclick="switchRegTab('doulamp')" id="tab-btn-doulamp" class="reg-tab-btn p-3.5 sm:p-4 rounded-2xl border-2 text-left transition-all cursor-pointer bg-plum/60 text-parchment border-gold/35 hover:border-gold">
          <div class="flex items-center justify-between">
            <span class="text-xs font-bold px-2 py-0.5 rounded bg-gold/25 text-gold-light">項目二</span>
            <span class="text-xl">🏮</span>
          </div>
          <h3 class="font-serif-tc font-bold text-base sm:text-lg mt-2">年度斗母星君斗燈登記</h3>
          <p class="text-xs opacity-80 mt-0.5">拜斗延壽・元辰光彩祈福</p>
        </button>

        <button onclick="switchRegTab('guanyin')" id="tab-btn-guanyin" class="reg-tab-btn p-3.5 sm:p-4 rounded-2xl border-2 text-left transition-all cursor-pointer bg-plum/60 text-parchment border-gold/35 hover:border-gold">
          <div class="flex items-center justify-between">
            <span class="text-xs font-bold px-2 py-0.5 rounded bg-vermilion text-white">重點盛典</span>
            <span class="text-xl">🪷</span>
          </div>
          <h3 class="font-serif-tc font-bold text-base sm:text-lg mt-2">二月十九觀世音菩薩聖誕</h3>
          <p class="text-xs opacity-80 mt-0.5">聖誕祝壽供品暨紅榜芳名</p>
        </button>

        <button onclick="switchRegTab('pudu')" id="tab-btn-pudu" class="reg-tab-btn p-3.5 sm:p-4 rounded-2xl border-2 text-left transition-all cursor-pointer bg-plum/60 text-parchment border-gold/35 hover:border-gold">
          <div class="flex items-center justify-between">
            <span class="text-xs font-bold px-2 py-0.5 rounded bg-gold/25 text-gold-light">項目四</span>
            <span class="text-xl">🌾</span>
          </div>
          <h3 class="font-serif-tc font-bold text-base sm:text-lg mt-2">七月普渡法會贊普登記</h3>
          <p class="text-xs opacity-80 mt-0.5">中元普渡供品桌・愛心轉贈</p>
        </button>
      </div>

      <!-- Main Registration Panel Container -->
      <div class="bg-parchment text-ink rounded-3xl p-4 sm:p-8 lg:p-10 shadow-2xl border-2 border-gold">

        <!-- ==================== TAB 1: 一般神明慶典祝壽供品與贊助人登記 ==================== -->
        <div id="panel-general" class="reg-panel">
          <div class="border-b border-parchment-border pb-4 mb-6 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
            <div>
              <h3 class="font-serif-tc text-xl sm:text-2xl font-bold text-plum-dark">神明慶典祝壽供品與贊助人登記</h3>
              <p class="text-xs sm:text-sm text-ink-muted mt-1">可複選祝壽水果、鮮花、香塔與供品，由本宮代為敬獻於神案並書寫疏文稟報</p>
            </div>
            <span class="self-start sm:self-center px-3 py-1 rounded-lg bg-plum/10 text-plum font-bold text-xs shrink-0">可複選多項供品</span>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 sm:gap-8">
            <div class="lg:col-span-7 space-y-5 sm:space-y-6" id="general-offerings-container"></div>

            <div class="lg:col-span-5">
              <form id="form-general" onsubmit="handleFormSubmit(event, 'general')" class="bg-white rounded-2xl p-4 sm:p-6 border border-gold/50 shadow-sacred lg:sticky lg:top-24 space-y-4">
                <h4 class="font-serif-tc text-lg font-bold text-plum-dark border-b border-parchment-border pb-2.5 flex items-center gap-2">
                  <span class="w-2 h-5 bg-vermilion rounded-sm"></span>
                  <span>祝壽贊助人登記表</span>
                </h4>

                <div class="p-3.5 rounded-xl bg-parchment border border-parchment-border">
                  <div class="flex items-center justify-between text-xs font-bold text-plum mb-1.5">
                    <span>已選祝壽供品明細</span>
                    <span id="general-count-badge">0 項</span>
                  </div>
                  <div id="general-selected-list" class="text-xs text-ink-muted space-y-1 max-h-28 overflow-y-auto">
                    尚未勾選供品，請於左側點選祝壽項目
                  </div>
                  <div class="mt-2.5 pt-2 border-t border-parchment-border flex items-center justify-between">
                    <span class="text-xs font-bold text-ink">功德總金額</span>
                    <span class="font-serif-tc text-xl font-bold text-vermilion">NT$ <span id="general-total">0</span></span>
                  </div>
                </div>

                <div>
                  <label class="block text-xs font-bold text-ink mb-1">恭祝聖誕神明 <span class="text-vermilion">*</span></label>
                  <select id="gen-deity" required class="w-full px-3.5 py-2.5 rounded-xl border border-parchment-border bg-parchment/40 text-sm focus:outline-none focus:border-plum">
                    <option value="千手千眼觀世音菩薩">千手千眼觀世音菩薩</option>
                    <option value="樹林慈雲宮宮慶祝壽">樹林慈雲宮宮慶祝壽</option>
                    <option value="瑤池金母娘娘">瑤池金母娘娘</option>
                    <option value="地母娘娘">地母娘娘</option>
                    <option value="驪山老母娘娘">驪山老母娘娘</option>
                    <option value="九天玄女娘娘">九天玄女娘娘</option>
                    <option value="天上聖母娘娘">天上聖母娘娘</option>
                    <option value="天官武財神">天官武財神</option>
                    <option value="中壇元帥（三太子）">中壇元帥（三太子）</option>
                    <option value="關聖帝君">關聖帝君</option>
                    <option value="蓮花太子">蓮花太子</option>
                    <option value="斗母星君">斗母星君</option>
                    <option value="虎爺將軍">虎爺將軍</option>
                    <option value="慈雲宮列位尊神">慈雲宮列位尊神</option>
                  </select>
                </div>

                <div>
                  <label class="block text-xs font-bold text-ink mb-1">贊助人姓名（可填「〇〇〇 闔家」）<span class="text-vermilion">*</span></label>
                  <input type="text" id="gen-name" required placeholder="例如：王大明 闔家" class="w-full px-3.5 py-2.5 rounded-xl border border-parchment-border text-sm focus:outline-none focus:border-plum" />
                </div>

                <div>
                  <label class="block text-xs font-bold text-ink mb-1">聯絡電話 <span class="text-vermilion">*</span></label>
                  <input type="tel" id="gen-phone" required placeholder="例如：0912-345-678" class="w-full px-3.5 py-2.5 rounded-xl border border-parchment-border text-sm focus:outline-none focus:border-plum" />
                </div>

                <div>
                  <label class="block text-xs font-bold text-ink mb-1">居住地址（疏文稟報用）<span class="text-vermilion">*</span></label>
                  <input type="text" id="gen-address" required placeholder="請輸入縣市鄉鎮區及完整地址" class="w-full px-3.5 py-2.5 rounded-xl border border-parchment-border text-sm focus:outline-none focus:border-plum" />
                </div>

                <div>
                  <label class="block text-xs font-bold text-ink mb-1">祈願疏文內容</label>
                  <textarea id="gen-wish" rows="2" placeholder="祈求闔家平安、身體健康、事業順遂..." class="w-full px-3.5 py-2 rounded-xl border border-parchment-border text-sm focus:outline-none focus:border-plum">祈求闔家平安吉祥、消災解厄、萬事如意</textarea>
                </div>

                <button type="submit" class="w-full py-3.5 rounded-xl bg-gradient-to-r from-plum to-plum-dark text-gold-light font-bold text-base shadow-lg hover:brightness-110 transition cursor-pointer">
                  確認送出祝壽登記
                </button>
              </form>
            </div>
          </div>
        </div>

        <!-- ==================== TAB 2: 年度斗母星君斗燈登記 ==================== -->
        <div id="panel-doulamp" class="reg-panel hidden">
          <div class="border-b border-parchment-border pb-4 mb-6">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div>
                <h3 class="font-serif-tc text-xl sm:text-2xl font-bold text-plum-dark">年度斗母星君斗燈登記</h3>
                <p class="text-xs sm:text-sm text-ink-muted mt-1">禮斗祈福源遠流長，藉斗母星君與南北斗星君神威庇佑，祈求元辰光彩、消災延壽、福慧雙增</p>
              </div>
              <span class="px-3 py-1 rounded-lg bg-gold/20 text-gold-dark font-bold text-xs">農曆九月初九斗母星君聖誕啟斗</span>
            </div>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 sm:gap-8">
            <div class="lg:col-span-7 space-y-4">
              <div class="p-4 rounded-2xl bg-plum/5 border border-plum/20 text-xs sm:text-sm text-ink leading-relaxed">
                <strong class="font-serif-tc text-plum">【拜斗科儀說明】</strong>
                斗內安奉米斗、斗燈、涼傘、銅鏡、寶劍、尺、秤、剪刀等法器，象徵五方生氣與元辰長明。全年早晚誦經禮懺，護佑斗主本命元辰光彩、逢凶化吉。
              </div>

              <div id="doulamp-options-container" class="grid grid-cols-1 sm:grid-cols-2 gap-3.5"></div>
            </div>

            <div class="lg:col-span-5">
              <form id="form-doulamp" onsubmit="handleFormSubmit(event, 'doulamp')" class="bg-white rounded-2xl p-4 sm:p-6 border border-gold/50 shadow-sacred space-y-4">
                <h4 class="font-serif-tc text-lg font-bold text-plum-dark border-b border-parchment-border pb-2.5 flex items-center gap-2">
                  <span class="w-2 h-5 bg-gold rounded-sm"></span>
                  <span>年度安奉斗燈登記表</span>
                </h4>

                <div class="p-3.5 rounded-xl bg-parchment border border-parchment-border flex items-center justify-between">
                  <div>
                    <span class="text-xs text-ink-muted block">已選斗燈項目</span>
                    <span id="dou-selected-name" class="font-serif-tc font-bold text-plum text-base">平安納福斗</span>
                  </div>
                  <div class="text-right">
                    <span class="text-xs text-ink-muted block">年度功德金</span>
                    <span class="font-serif-tc font-bold text-vermilion text-xl">NT$ <span id="dou-total">1,200</span></span>
                  </div>
                </div>

                <div>
                  <label class="block text-xs font-bold text-ink mb-1">斗主姓名（祈福本人姓名）<span class="text-vermilion">*</span></label>
                  <input type="text" id="dou-name" required placeholder="請輸入斗主真實姓名" class="w-full px-3.5 py-2.5 rounded-xl border border-parchment-border text-sm focus:outline-none focus:border-plum" />
                </div>

                <div>
                  <label class="block text-xs font-bold text-ink mb-1">農曆出生年月日及時辰 <span class="text-vermilion">*</span></label>
                  <input type="text" id="dou-birth" required placeholder="例如：農曆 75 年 8 月 15 日 午時" class="w-full px-3.5 py-2.5 rounded-xl border border-parchment-border text-sm focus:outline-none focus:border-plum" />
                </div>

                <div>
                  <label class="block text-xs font-bold text-ink mb-1">聯絡電話 <span class="text-vermilion">*</span></label>
                  <input type="tel" id="dou-phone" required placeholder="例如：0912-345-678" class="w-full px-3.5 py-2.5 rounded-xl border border-parchment-border text-sm focus:outline-none focus:border-plum" />
                </div>

                <div>
                  <label class="block text-xs font-bold text-ink mb-1">居住地址 <span class="text-vermilion">*</span></label>
                  <input type="text" id="dou-address" required placeholder="請輸入完整居住地址" class="w-full px-3.5 py-2.5 rounded-xl border border-parchment-border text-sm focus:outline-none focus:border-plum" />
                </div>

                <div>
                  <label class="block text-xs font-bold text-ink mb-1">祈福心願</label>
                  <textarea id="dou-wish" rows="2" class="w-full px-3.5 py-2 rounded-xl border border-parchment-border text-sm focus:outline-none focus:border-plum">祈求斗母星君庇佑元辰光彩、身體康健、諸事順心</textarea>
                </div>

                <button type="submit" class="w-full py-3.5 rounded-xl bg-gradient-to-r from-plum to-plum-dark text-gold-light font-bold text-base shadow-lg hover:brightness-110 transition cursor-pointer">
                  確認登記年度斗燈
                </button>
              </form>
            </div>
          </div>
        </div>

        <!-- ==================== TAB 3: 二月十九日觀世音菩薩聖誕祝壽登記 ==================== -->
        <div id="panel-guanyin" class="reg-panel hidden">
          <div class="border-b border-parchment-border pb-4 mb-6 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
            <div>
              <div class="inline-flex items-center gap-2 mb-1">
                <span class="px-2.5 py-0.5 rounded bg-vermilion text-white text-xs font-bold">本宮鎮殿主神聖誕盛典</span>
                <span class="text-xs font-bold text-plum">農曆二月十九日</span>
              </div>
              <h3 class="font-serif-tc text-xl sm:text-2xl font-bold text-plum-dark">觀世音菩薩聖誕千秋 — 祝壽供品與贊助人登記</h3>
              <p class="text-xs sm:text-sm text-ink-muted mt-1">敬獻香水百合、清淨蓮花、五果壽桃與大悲淨香塔，祝壽芳名將張貼於正殿聖誕大紅榜</p>
            </div>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 sm:gap-8">
            <div class="lg:col-span-7 space-y-5 sm:space-y-6" id="guanyin-offerings-container"></div>

            <div class="lg:col-span-5">
              <form id="form-guanyin" onsubmit="handleFormSubmit(event, 'guanyin')" class="bg-white rounded-2xl p-4 sm:p-6 border-2 border-vermilion/40 shadow-sacred lg:sticky lg:top-24 space-y-4">
                <h4 class="font-serif-tc text-lg font-bold text-vermilion border-b border-parchment-border pb-2.5 flex items-center gap-2">
                  <span>🪷</span>
                  <span>觀音聖誕祝壽贊助登記</span>
                </h4>

                <div class="p-3.5 rounded-xl bg-vermilion/5 border border-vermilion/20">
                  <div class="flex items-center justify-between text-xs font-bold text-vermilion mb-1.5">
                    <span>已選聖誕祝壽供品</span>
                    <span id="guanyin-count-badge">0 項</span>
                  </div>
                  <div id="guanyin-selected-list" class="text-xs text-ink-muted space-y-1 max-h-28 overflow-y-auto">
                    請於左側勾選觀音聖誕祝壽供品
                  </div>
                  <div class="mt-2.5 pt-2 border-t border-vermilion/20 flex items-center justify-between">
                    <span class="text-xs font-bold text-ink">祝壽功德總額</span>
                    <span class="font-serif-tc text-xl font-bold text-vermilion">NT$ <span id="guanyin-total">0</span></span>
                  </div>
                </div>

                <div>
                  <label class="block text-xs font-bold text-ink mb-1">贊助人 / 功德主芳名 <span class="text-vermilion">*</span></label>
                  <input type="text" id="gy-name" required placeholder="例如：陳美玲 闔家" class="w-full px-3.5 py-2.5 rounded-xl border border-parchment-border text-sm focus:outline-none focus:border-vermilion" />
                </div>

                <div class="flex items-center gap-2.5 p-2.5 rounded-xl bg-parchment border border-parchment-border">
                  <input type="checkbox" id="gy-redplaque" checked class="w-4 h-4 accent-vermilion rounded cursor-pointer shrink-0" />
                  <label for="gy-redplaque" class="text-xs font-medium text-ink cursor-pointer">
                    同意將功德芳名書寫於正殿「觀音聖誕祝壽大紅榜」
                  </label>
                </div>

                <div>
                  <label class="block text-xs font-bold text-ink mb-1">聯絡電話 <span class="text-vermilion">*</span></label>
                  <input type="tel" id="gy-phone" required placeholder="例如：0912-345-678" class="w-full px-3.5 py-2.5 rounded-xl border border-parchment-border text-sm focus:outline-none focus:border-vermilion" />
                </div>

                <div>
                  <label class="block text-xs font-bold text-ink mb-1">居住地址（疏文稟報用）<span class="text-vermilion">*</span></label>
                  <input type="text" id="gy-address" required placeholder="請輸入完整地址" class="w-full px-3.5 py-2.5 rounded-xl border border-parchment-border text-sm focus:outline-none focus:border-vermilion" />
                </div>

                <div>
                  <label class="block text-xs font-bold text-ink mb-1">祝壽祈願詞</label>
                  <textarea id="gy-wish" rows="2" class="w-full px-3.5 py-2 rounded-xl border border-parchment-border text-sm focus:outline-none focus:border-vermilion">恭祝千手千眼觀世音菩薩聖誕千秋，祈求闔家安康、福慧雙增</textarea>
                </div>

                <button type="submit" class="w-full py-3.5 rounded-xl bg-gradient-to-r from-vermilion to-vermilion-dark text-white font-bold text-base shadow-lg hover:brightness-110 transition cursor-pointer">
                  確認送出觀音聖誕祝壽登記
                </button>
              </form>
            </div>
          </div>
        </div>

        <!-- ==================== TAB 4: 七月普渡法會贊普登記 ==================== -->
        <div id="panel-pudu" class="reg-panel hidden">
          <div class="border-b border-parchment-border pb-4 mb-6 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
            <div>
              <div class="inline-flex items-center gap-2 mb-1">
                <span class="px-2.5 py-0.5 rounded bg-plum text-gold-light text-xs font-bold">農曆七月慶讚中元</span>
                <span class="text-xs font-bold text-vermilion">冥陽兩利・慈悲濟世</span>
              </div>
              <h3 class="font-serif-tc text-xl sm:text-2xl font-bold text-plum-dark">七月普渡法會贊普登記</h3>
              <p class="text-xs sm:text-sm text-ink-muted mt-1">敬備豐盛普渡供桌與超薦蓮位，法會圓滿後可選擇由本宮代為愛心轉贈樹林弱勢社福團體</p>
            </div>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 sm:gap-8">
            <div class="lg:col-span-7 space-y-4">
              <div id="pudu-packages-container" class="space-y-3.5"></div>

              <div class="bg-white rounded-2xl p-4 sm:p-5 border border-parchment-border space-y-4">
                <div class="flex items-center justify-between">
                  <span class="font-serif-tc font-bold text-plum-dark text-base">贊普份數</span>
                  <div class="flex items-center gap-3">
                    <button type="button" onclick="adjustPuduQty(-1)" class="w-9 h-9 rounded-xl bg-parchment hover:bg-gold/30 border border-parchment-border font-bold text-lg cursor-pointer">−</button>
                    <span id="pudu-qty-display" class="font-serif-tc font-bold text-xl text-plum-dark w-8 text-center">1</span>
                    <button type="button" onclick="adjustPuduQty(1)" class="w-9 h-9 rounded-xl bg-parchment hover:bg-gold/30 border border-parchment-border font-bold text-lg cursor-pointer">+</button>
                  </div>
                </div>

                <div class="pt-3 border-t border-parchment-border">
                  <span class="block font-serif-tc font-bold text-plum-dark text-sm mb-2">法會圓滿後供品處理方式</span>
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                    <label class="flex items-center gap-2.5 p-3 rounded-xl border border-parchment-border bg-parchment/40 cursor-pointer">
                      <input type="radio" name="pudu-handling" value="愛心轉贈弱勢社福" checked class="accent-plum shrink-0" />
                      <span class="text-xs sm:text-sm font-medium text-ink">愛心轉贈弱勢社福（廣結善緣）</span>
                    </label>
                    <label class="flex items-center gap-2.5 p-3 rounded-xl border border-parchment-border bg-parchment/40 cursor-pointer">
                      <input type="radio" name="pudu-handling" value="親自到宮領回平安供品" class="accent-plum shrink-0" />
                      <span class="text-xs sm:text-sm font-medium text-ink">親自到宮領回平安供品</span>
                    </label>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <form id="form-pudu" onsubmit="handleFormSubmit(event, 'pudu')" class="bg-white rounded-2xl p-4 sm:p-6 border border-gold/50 shadow-sacred space-y-4">
                <h4 class="font-serif-tc text-lg font-bold text-plum-dark border-b border-parchment-border pb-2.5 flex items-center gap-2">
                  <span class="w-2 h-5 bg-plum rounded-sm"></span>
                  <span>中元普渡贊普登記表</span>
                </h4>

                <div class="p-3.5 rounded-xl bg-parchment border border-parchment-border flex items-center justify-between">
                  <div>
                    <span id="pudu-selected-title" class="font-serif-tc font-bold text-plum text-base block">慈悲平安贊普桌</span>
                    <span class="text-xs text-ink-muted">數量：<span id="pudu-summary-qty">1</span> 份</span>
                  </div>
                  <div class="text-right">
                    <span class="text-xs text-ink-muted block">贊普總金額</span>
                    <span class="font-serif-tc font-bold text-vermilion text-xl">NT$ <span id="pudu-total">1,000</span></span>
                  </div>
                </div>

                <div>
                  <label class="block text-xs font-bold text-ink mb-1">贊普功德主姓名（可填「〇〇〇 闔家」）<span class="text-vermilion">*</span></label>
                  <input type="text" id="pd-name" required placeholder="例如：吳建志 闔家" class="w-full px-3.5 py-2.5 rounded-xl border border-parchment-border text-sm focus:outline-none focus:border-plum" />
                </div>

                <div>
                  <label class="block text-xs font-bold text-ink mb-1">聯絡電話 <span class="text-vermilion">*</span></label>
                  <input type="tel" id="pd-phone" required placeholder="例如：0912-345-678" class="w-full px-3.5 py-2.5 rounded-xl border border-parchment-border text-sm focus:outline-none focus:border-plum" />
                </div>

                <div>
                  <label class="block text-xs font-bold text-ink mb-1">居住地址（疏文稟報用）<span class="text-vermilion">*</span></label>
                  <input type="text" id="pd-address" required placeholder="請輸入完整地址" class="w-full px-3.5 py-2.5 rounded-xl border border-parchment-border text-sm focus:outline-none focus:border-plum" />
                </div>

                <div>
                  <label class="block text-xs font-bold text-ink mb-1">超薦對象 / 祈福迴向詞</label>
                  <textarea id="pd-wish" rows="2" placeholder="例如：迴向〇〇氏歷代祖先、累世冤親債主、闔家平安..." class="w-full px-3.5 py-2 rounded-xl border border-parchment-border text-sm focus:outline-none focus:border-plum">祈求冥陽兩利、歷代祖先離苦得樂、闔家平安吉祥</textarea>
                </div>

                <button type="submit" class="w-full py-3.5 rounded-xl bg-gradient-to-r from-plum to-plum-dark text-gold-light font-bold text-base shadow-lg hover:brightness-110 transition cursor-pointer">
                  確認送出普渡贊普登記
                </button>
              </form>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- ==================== 6. 功德芳名錄 (PUBLIC HONOR ROLL) ==================== -->
  <section id="honor-roll" class="py-14 sm:py-16 md:py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
    <div class="flex flex-col md:flex-row md:items-end justify-between mb-8 sm:mb-10 gap-4">
      <div>
        <span class="inline-block px-3 py-1 rounded-full bg-vermilion/10 text-vermilion font-semibold text-xs tracking-widest mb-2">MERIT HONOR ROLL</span>
        <h2 class="font-serif-tc text-2xl sm:text-4xl font-bold text-plum-dark tracking-wider">功德芳名錄</h2>
        <p class="text-xs sm:text-sm text-ink-muted mt-1.5">感恩十方善信大德護持樹林慈雲宮，芳名永誌・福澤綿長</p>
      </div>

      <div class="flex flex-wrap gap-2">
        <button onclick="filterHonorRoll('all')" data-honor="all" class="honor-btn active px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-vermilion text-white shadow cursor-pointer">全部芳名</button>
        <button onclick="filterHonorRoll('觀音聖誕祝壽')" data-honor="觀音聖誕祝壽" class="honor-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium bg-white text-ink border border-parchment-border hover:bg-vermilion/10 cursor-pointer">觀音聖誕祝壽</button>
        <button onclick="filterHonorRoll('神明慶典祝壽')" data-honor="神明慶典祝壽" class="honor-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium bg-white text-ink border border-parchment-border hover:bg-vermilion/10 cursor-pointer">神明慶典祝壽</button>
        <button onclick="filterHonorRoll('斗母星君斗燈')" data-honor="斗母星君斗燈" class="honor-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium bg-white text-ink border border-parchment-border hover:bg-vermilion/10 cursor-pointer">斗母星君斗燈</button>
        <button onclick="filterHonorRoll('七月普渡贊普')" data-honor="七月普渡贊普" class="honor-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium bg-white text-ink border border-parchment-border hover:bg-vermilion/10 cursor-pointer">七月普渡贊普</button>
      </div>
    </div>

    <div id="honor-roll-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
      <!-- Populated dynamically via JS -->
    </div>

    <div class="mt-8 text-center">
      <button onclick="openHonorModal()" class="px-6 py-3 rounded-xl bg-white hover:bg-parchment-dark text-plum-dark font-bold text-sm border border-gold shadow-sm transition cursor-pointer">
        檢視完整功德芳名錄與憑證查詢 →
      </button>
    </div>
  </section>

  <!-- ==================== 7. FOOTER (宮廟資訊與聯絡頁尾) ==================== -->
  <footer class="bg-plum-dark text-parchment border-t-4 border-gold">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
      <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
        <div>
          <h3 class="font-serif-tc text-2xl font-bold text-gold-light tracking-widest">樹林慈雲宮</h3>
          <p class="text-xs tracking-[0.25em] text-parchment/70 mt-1">CIH YUN TEMPLE</p>
          <p class="text-sm text-parchment/85 mt-4 leading-relaxed">
            主祀：千手千眼觀世音菩薩<br/>
            創立：中華民國93年農曆3月19日<br/>
            法語：慈雲廣佈施甘露，法澤普照潤萬民
          </p>
        </div>

        <div>
          <h4 class="font-serif-tc text-base font-bold text-gold-light mb-3">服務項目</h4>
          <ul class="space-y-2 text-sm text-parchment/80">
            <li><a href="#services" onclick="switchRegTab('general')" class="hover:text-gold-light transition">• 各神明慶典祝壽水果・鮮花・香塔・供品</a></li>
            <li><a href="#services" onclick="switchRegTab('doulamp')" class="hover:text-gold-light transition">• 年度斗母星君斗燈安奉登記</a></li>
            <li><a href="#services" onclick="switchRegTab('guanyin')" class="hover:text-gold-light transition">• 二月十九日觀世音菩薩聖誕祝壽登記</a></li>
            <li><a href="#services" onclick="switchRegTab('pudu')" class="hover:text-gold-light transition">• 七月慶讚中元普渡法會贊普登記</a></li>
          </ul>
        </div>

        <div>
          <h4 class="font-serif-tc text-base font-bold text-gold-light mb-3">參拜與服務資訊</h4>
          <div class="space-y-2 text-sm text-parchment/80">
            <p>宮址：新北市樹林區（歡迎十方善信蒞臨參香禮拜）</p>
            <p>開放參拜時間：每日 07:00 – 21:00</p>
            <p>線上登記說明：送出表單後可即時保存或列印電子祈福憑證，本宮將依疏文如期敬獻稟報。</p>
          </div>
        </div>
      </div>

      <div class="mt-10 pt-6 border-t border-gold/25 flex flex-col sm:flex-row items-center justify-between text-xs text-parchment/65 gap-2 text-center">
        <span>© 樹林慈雲宮 CIH YUN TEMPLE 版權所有</span>
        <span>恭祝十方善信大德・闔家平安・福慧雙增</span>
      </div>
    </div>
  </footer>

  <!-- ==================== MODAL 1: CHRONICLE READER MODAL ==================== -->
  <div id="chronicle-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-4">
    <div class="relative max-w-2xl w-full bg-parchment border-2 border-gold rounded-2xl p-5 sm:p-8 shadow-2xl text-ink max-h-[88vh] overflow-y-auto">
      <button onclick="closeChronicleModal()" class="absolute top-4 right-4 w-9 h-9 rounded-full bg-plum/10 hover:bg-vermilion text-plum-dark hover:text-white flex items-center justify-center font-bold cursor-pointer">✕</button>
      <div id="chronicle-modal-content"></div>
    </div>
  </div>

  <!-- ==================== MODAL 2: ELECTRONIC MERIT RECEIPT MODAL ==================== -->
  <div id="receipt-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-4">
    <div class="relative max-w-lg w-full bg-parchment border-2 border-gold rounded-2xl p-5 sm:p-7 shadow-2xl text-ink max-h-[90vh] overflow-y-auto">
      <button onclick="closeReceiptModal()" class="absolute top-4 right-4 w-9 h-9 rounded-full bg-plum/10 hover:bg-vermilion text-plum-dark hover:text-white flex items-center justify-center font-bold cursor-pointer">✕</button>

      <div id="receipt-print-area" class="p-4 sm:p-5 rounded-xl border-2 border-vermilion/60 bg-parchment space-y-3">
        <div class="text-center border-b-2 border-gold pb-3">
          <p class="text-xs tracking-[0.3em] text-plum font-bold">CIH YUN TEMPLE</p>
          <h3 class="font-serif-tc text-2xl font-black text-plum-dark tracking-widest mt-0.5">樹林慈雲宮</h3>
          <span class="inline-block mt-1 px-3 py-0.5 rounded bg-vermilion text-white text-xs font-bold">線上祈福功德憑證</span>
        </div>

        <div id="receipt-body" class="space-y-2 text-sm"></div>
      </div>

      <div class="mt-5 grid grid-cols-2 gap-3">
        <button type="button" onclick="copyReceiptText()" class="py-2.5 px-4 rounded-xl bg-plum text-gold-light font-bold text-xs sm:text-sm hover:brightness-110 transition cursor-pointer">
          複製憑證文字
        </button>
        <button type="button" onclick="window.print()" class="py-2.5 px-4 rounded-xl bg-white border border-plum text-plum-dark font-bold text-xs sm:text-sm hover:bg-parchment-dark transition cursor-pointer">
          列印 / 另存 PDF
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL 3: HONOR ROLL & LOOKUP MODAL ==================== -->
  <div id="honor-lookup-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-4">
    <div class="relative max-w-3xl w-full bg-parchment border-2 border-gold rounded-2xl p-5 sm:p-7 shadow-2xl text-ink max-h-[88vh] flex flex-col">
      <button onclick="closeHonorModal()" class="absolute top-4 right-4 w-9 h-9 rounded-full bg-plum/10 hover:bg-vermilion text-plum-dark hover:text-white flex items-center justify-center font-bold cursor-pointer">✕</button>

      <div class="mb-4 pr-10">
        <h3 class="font-serif-tc text-xl sm:text-2xl font-bold text-plum-dark">功德芳名錄與線上登記查詢</h3>
        <p class="text-xs text-ink-muted mt-1">可輸入功德主芳名、憑證編號或供品項目關鍵字查詢並檢視電子憑證</p>
      </div>

      <div class="mb-4">
        <input type="text" id="lookup-search-input" oninput="renderLookupModalList()" placeholder="搜尋功德主姓名、憑證編號（例如 CY-2026...）或登記項目..." class="w-full px-4 py-2.5 rounded-xl bg-white border border-parchment-border text-sm focus:outline-none focus:border-plum" />
      </div>

      <div id="lookup-list-container" class="space-y-3 overflow-y-auto pr-1 flex-1"></div>
    </div>
  </div>

  <!-- ==================== MODAL 4: SACRED STATUE LIGHTBOX MODAL ==================== -->
  <div id="sacred-lightbox-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/85 backdrop-blur-md p-4">
    <div class="relative max-w-3xl w-full bg-gradient-to-b from-[#2A0E24] to-[#1D0715] border-2 border-[#D4AF37] rounded-2xl p-4 sm:p-6 shadow-2xl text-parchment">
      <button onclick="closeSacredLightbox()" class="absolute top-3 right-3 z-20 w-9 h-9 rounded-full bg-plum-dark/90 border border-gold/60 hover:bg-vermilion text-gold-light hover:text-white flex items-center justify-center font-bold cursor-pointer">✕</button>

      <div class="flex items-center justify-between gap-2 mb-3 pr-10">
        <span class="px-2.5 py-0.5 rounded bg-vermilion text-white text-xs font-bold">樹林慈雲宮・聖像瞻仰</span>
        <span id="lightbox-counter" class="text-xs text-gold-light/80 font-mono">1 / 4</span>
      </div>

      <div class="relative rounded-xl overflow-hidden border border-[#D4AF37]/60 bg-black/40 flex items-center justify-center max-h-[65vh]">
        <img id="lightbox-img" src="" alt="" class="max-h-[63vh] w-auto object-contain mx-auto" onerror="handleSacredImgError(this)" />

        <button onclick="stepSacredLightbox(-1)" aria-label="上一張" class="absolute left-2 sm:left-3 top-1/2 -translate-y-1/2 w-10 h-10 rounded-full bg-plum-dark/85 border border-gold/60 text-gold-light hover:bg-plum flex items-center justify-center text-lg font-bold shadow-lg cursor-pointer">‹</button>
        <button onclick="stepSacredLightbox(1)" aria-label="下一張" class="absolute right-2 sm:right-3 top-1/2 -translate-y-1/2 w-10 h-10 rounded-full bg-plum-dark/85 border border-gold/60 text-gold-light hover:bg-plum flex items-center justify-center text-lg font-bold shadow-lg cursor-pointer">›</button>
      </div>

      <div class="mt-4 text-center space-y-1">
        <h4 id="lightbox-title" class="font-serif-tc text-lg sm:text-xl font-bold text-gold-light tracking-wider"></h4>
        <p id="lightbox-desc" class="text-xs sm:text-sm text-parchment/80"></p>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL 5: UPLOAD CUSTOM SACRED PHOTO MODAL ==================== -->
  <div id="upload-sacred-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/80 backdrop-blur-sm p-4">
    <div class="relative max-w-lg w-full bg-parchment border-2 border-gold rounded-2xl p-5 sm:p-7 shadow-2xl text-ink max-h-[90vh] overflow-y-auto">
      <button type="button" onclick="closeUploadSacredModal()" class="absolute top-4 right-4 w-9 h-9 rounded-full bg-plum/10 hover:bg-vermilion text-plum-dark hover:text-white flex items-center justify-center font-bold cursor-pointer">✕</button>

      <div class="mb-4 pr-10">
        <span class="inline-block px-2.5 py-0.5 rounded bg-plum text-gold-light text-xs font-bold mb-1">殿堂聖像管理</span>
        <h3 class="font-serif-tc text-xl sm:text-2xl font-bold text-plum-dark">加入自有聖像照片</h3>
        <p class="text-xs text-ink-muted mt-1">可從手機或電腦選擇聖像照片，自動壓縮優化並同步更新至「主頁主圖」與「殿堂聖像巡禮」</p>
      </div>

      <form id="upload-sacred-form" onsubmit="handleCustomSacredUpload(event)" class="space-y-4">
        <div>
          <label class="block text-xs font-bold text-ink mb-1.5">選擇聖像照片檔案 <span class="text-vermilion">*</span></label>
          <label for="custom-sacred-file" class="flex flex-col items-center justify-center w-full h-44 rounded-2xl border-2 border-dashed border-gold bg-white hover:bg-plum/5 transition cursor-pointer overflow-hidden relative group">
            <img id="custom-sacred-preview" src="" alt="預覽圖片" class="hidden w-full h-full object-contain bg-[#2A0E24]" />
            <div id="custom-sacred-placeholder" class="flex flex-col items-center justify-center text-center p-4">
              <span class="text-3xl mb-1.5">🪷</span>
              <span class="font-serif-tc font-bold text-sm text-plum-dark">點擊此處選擇照片（支援 JPG / PNG / WebP）</span>
              <span class="text-[11px] text-ink-muted mt-1">系統將自動適配神龕比例與手機瀏覽效能</span>
            </div>
          </label>
          <input type="file" id="custom-sacred-file" accept="image/*" required onchange="previewCustomSacredFile(event)" class="hidden" />
        </div>

        <div>
          <label class="block text-xs font-bold text-ink mb-1">聖像名稱（顯示於主頁神龕與標題）<span class="text-vermilion">*</span></label>
          <input type="text" id="custom-sacred-title" required placeholder="例如：鎮殿千手千眼觀世音菩薩聖像" class="w-full px-3.5 py-2.5 rounded-xl bg-white border border-parchment-border text-sm focus:outline-none focus:border-plum" />
        </div>

        <div>
          <label class="block text-xs font-bold text-ink mb-1">縮圖簡稱（4～6字內，方便切換按鈕顯示）</label>
          <input type="text" id="custom-sacred-short" maxlength="8" placeholder="例如：鎮殿觀音像" class="w-full px-3.5 py-2.5 rounded-xl bg-white border border-parchment-border text-sm focus:outline-none focus:border-plum" />
        </div>

        <div>
          <label class="block text-xs font-bold text-ink mb-1">構圖對齊重心（避免裁切到法相頭部）</label>
          <select id="custom-sacred-pos" class="w-full px-3.5 py-2.5 rounded-xl bg-white border border-parchment-border text-sm focus:outline-none focus:border-plum">
            <option value="center top">偏上對齊（適合站姿聖像，完整保留頭部與背光）</option>
            <option value="center 22%">中上對齊（適合殿堂神龕全景）</option>
            <option value="center center">正中對齊（適合橫幅或特寫照片）</option>
          </select>
        </div>

        <div>
          <label class="block text-xs font-bold text-ink mb-1">聖像介紹 / 敬拜說明</label>
          <textarea id="custom-sacred-desc" rows="2" placeholder="輸入聖像法相特色或供奉說明..." class="w-full px-3.5 py-2 rounded-xl bg-white border border-parchment-border text-sm focus:outline-none focus:border-plum"></textarea>
        </div>

        <div class="flex items-center gap-2 p-2.5 rounded-xl bg-plum/5 border border-plum/20">
          <input type="checkbox" id="custom-sacred-set-hero" checked class="w-4 h-4 accent-plum rounded cursor-pointer" />
          <label for="custom-sacred-set-hero" class="text-xs font-bold text-plum-dark cursor-pointer">
            上傳後立即設為首頁神龕主圖
          </label>
        </div>

        <div class="p-3 rounded-xl bg-amber-50 border border-amber-300 text-[11px] text-amber-900 leading-relaxed">
          <strong>💡 永久發佈提示：</strong>加入照片後，可點擊下方「下載已含新照片的網頁檔」，再覆蓋上傳至 GitHub 的 <code>index.html</code>，即可讓所有信眾永久看到新照片！
        </div>

        <div class="flex flex-wrap items-center justify-end gap-2 pt-2">
          <button type="button" onclick="closeUploadSacredModal()" class="px-3.5 py-2.5 rounded-xl bg-white border border-parchment-border text-ink text-xs sm:text-sm font-medium hover:bg-parchment-dark cursor-pointer">
            取消
          </button>
          <button type="submit" class="px-4 py-2.5 rounded-xl bg-gradient-to-r from-plum to-plum-dark text-gold-light text-xs sm:text-sm font-bold shadow-lg hover:brightness-110 transition cursor-pointer">
            確認加入並儲存
          </button>
        </div>
      </form>

      <div class="mt-4 pt-3 border-t border-parchment-border flex items-center justify-between gap-2">
        <span class="text-[11px] text-ink-muted">想將目前所有新照片永久寫入網站？</span>
        <button type="button" onclick="exportHtmlWithEmbeddedPhotos()" class="px-3 py-1.5 rounded-lg bg-vermilion text-white text-xs font-bold shadow hover:brightness-110 transition cursor-pointer shrink-0">
          ⬇ 下載含新照片的 index.html
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL 6: ADD CUSTOM DEITY FESTIVAL MODAL ==================== -->
  <div id="add-festival-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/80 backdrop-blur-sm p-4">
    <div class="relative max-w-lg w-full bg-parchment border-2 border-gold rounded-2xl p-5 sm:p-7 shadow-2xl text-ink max-h-[90vh] overflow-y-auto">
      <button type="button" onclick="closeAddFestivalModal()" class="absolute top-4 right-4 w-9 h-9 rounded-full bg-plum/10 hover:bg-vermilion text-plum-dark hover:text-white flex items-center justify-center font-bold cursor-pointer">✕</button>

      <div class="mb-4 pr-10">
        <span class="inline-block px-2.5 py-0.5 rounded bg-vermilion text-white text-xs font-bold mb-1">神明慶典管理</span>
        <h3 class="font-serif-tc text-xl sm:text-2xl font-bold text-plum-dark">新增神明慶典 / 聖誕日程</h3>
        <p class="text-xs text-ink-muted mt-1">可新增自訂神明聖誕或本宮法會慶典，新增後將同步顯示於慶典列表與祝壽選單中</p>
      </div>

      <form id="add-festival-form" onsubmit="handleAddCustomFestival(event)" class="space-y-4">
        <div>
          <label class="block text-xs font-bold text-ink mb-1">慶典類別 / 尊神聖號 <span class="text-vermilion">*</span></label>
          <select id="new-fest-group" required class="w-full px-3.5 py-2.5 rounded-xl bg-white border border-parchment-border text-sm focus:outline-none focus:border-plum">
            <option value="宮慶">宮慶</option>
            <option value="觀世音菩薩">觀世音菩薩</option>
            <option value="瑤池金母娘娘">瑤池金母娘娘</option>
            <option value="地母娘娘">地母娘娘</option>
            <option value="驪山老母娘娘">驪山老母娘娘</option>
            <option value="九天玄女娘娘">九天玄女娘娘</option>
            <option value="天上聖母娘娘">天上聖母娘娘</option>
            <option value="天官武財神">天官武財神</option>
            <option value="中壇元帥">中壇元帥</option>
            <option value="關聖帝君">關聖帝君</option>
            <option value="蓮花太子">蓮花太子</option>
            <option value="斗母星君">斗母星君</option>
            <option value="虎爺將軍">虎爺將軍</option>
            <option value="其他尊神法會">其他尊神法會</option>
          </select>
        </div>

        <div>
          <label class="block text-xs font-bold text-ink mb-1">慶典標題名稱 <span class="text-vermilion">*</span></label>
          <input type="text" id="new-fest-deity" required placeholder="例如：濟公活佛聖誕千秋 / 藥師佛聖誕法會" class="w-full px-3.5 py-2.5 rounded-xl bg-white border border-parchment-border text-sm focus:outline-none focus:border-plum" />
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold text-ink mb-1">農曆聖誕日期 <span class="text-vermilion">*</span></label>
            <input type="text" id="new-fest-lunar" required placeholder="例如：農曆二月初二日" class="w-full px-3.5 py-2.5 rounded-xl bg-white border border-parchment-border text-sm focus:outline-none focus:border-plum" />
          </div>
          <div>
            <label class="block text-xs font-bold text-ink mb-1">國曆參考時節（選填）</label>
            <input type="text" id="new-fest-solar" placeholder="例如：國曆約3月上旬" class="w-full px-3.5 py-2.5 rounded-xl bg-white border border-parchment-border text-sm focus:outline-none focus:border-plum" />
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold text-ink mb-1">慶典內容與敬拜說明</label>
          <textarea id="new-fest-highlight" rows="2" placeholder="輸入法會儀軌、祝壽供品特色或祈福說明..." class="w-full px-3.5 py-2 rounded-xl bg-white border border-parchment-border text-sm focus:outline-none focus:border-plum"></textarea>
        </div>

        <div class="flex items-center justify-end gap-2.5 pt-2">
          <button type="button" onclick="closeAddFestivalModal()" class="px-4 py-2.5 rounded-xl bg-white border border-parchment-border text-ink text-sm font-medium hover:bg-parchment-dark cursor-pointer">
            取消
          </button>
          <button type="submit" class="px-5 py-2.5 rounded-xl bg-gradient-to-r from-plum to-plum-dark text-gold-light text-sm font-bold shadow-lg hover:brightness-110 transition cursor-pointer">
            確認新增慶典
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- ==================== TOAST NOTIFICATION ==================== -->
  <div id="toast-box" class="fixed bottom-5 right-5 z-50 hidden items-center gap-2.5 px-5 py-3.5 rounded-xl bg-plum-dark text-gold-light border border-gold shadow-2xl text-sm font-medium max-w-[90vw]">
    <span class="text-lg shrink-0">🙏</span>
    <span id="toast-message">操作成功</span>
  </div>

  <!-- ==================== JAVASCRIPT APPLICATION LOGIC ==================== -->
  <script>
    const DEFAULT_SACRED_PHOTOS = [
      {
        id: 'default-1',
        src: '935783316_29748350458094435_2324188904948429812_n.jpg',
        title: '千手千眼觀世音菩薩聖像',
        shortTitle: '千手觀音聖像',
        desc: '金色莊嚴千手千眼觀世音菩薩立像，左右紫晶洞護法、香水百合清淨供養，慈眼視眾生。',
        objectPos: 'center top',
        isCustom: false
      },
      {
        id: 'default-2',
        src: '931064959_29590232963906186_3104070012652105889_n.jpg',
        title: '鎮殿大殿・千手觀音與諸聖尊',
        shortTitle: '鎮殿大殿全覽',
        desc: '正殿金雕神龕氣勢恢宏，鎮殿千手千眼觀世音菩薩與中壇元帥、列位尊神同座，青銅雙龍寶鼎香火鼎盛。',
        objectPos: 'center 22%',
        isCustom: false
      },
      {
        id: 'default-3',
        src: '932700306_29748350768094404_1816690920660356796_n.jpg',
        title: '十一面千手千眼觀音聖像',
        shortTitle: '十一面觀音像',
        desc: '偏殿供奉十一面千手千眼觀世音菩薩金身聖像，重瓣粉紅百合與鮮果虔誠供養，法相莊嚴慈悲。',
        objectPos: 'center top',
        isCustom: false
      },
      {
        id: 'default-4',
        src: '463827990_8864727616922201_6545122178087585867_n.jpg',
        title: '慈雲宮官方主題圖（民國93年創立）',
        shortTitle: '慈雲宮主題匾',
        desc: '樹林慈雲宮 CIH YUN TEMPLE — 主祀千手千眼觀世音菩薩，創立於民國93年農曆3月19日。',
        objectPos: 'center center',
        isCustom: false
      }
    ];
    /* __EMBEDDED_CUSTOM_PHOTOS_START__ */
    const EMBEDDED_CUSTOM_PHOTOS = [];
    /* __EMBEDDED_CUSTOM_PHOTOS_END__ */

    let SACRED_PHOTOS = [...EMBEDDED_CUSTOM_PHOTOS, ...DEFAULT_SACRED_PHOTOS];
    let currentHeroPhotoIndex = 0;
    let currentLightboxIndex = 0;
    let pendingCompressedDataUrl = '';

    function loadSacredPhotos() {
      try {
        const savedCustom = localStorage.getItem('cihyun_custom_sacred_photos_v1');
        if (savedCustom) {
          const parsed = JSON.parse(savedCustom);
          if (Array.isArray(parsed) && parsed.length > 0) {
            const existingIds = new Set(EMBEDDED_CUSTOM_PHOTOS.map(p => p.id));
            const mergedCustom = [...parsed.filter(p => !existingIds.has(p.id)), ...EMBEDDED_CUSTOM_PHOTOS];
            SACRED_PHOTOS = [...mergedCustom, ...DEFAULT_SACRED_PHOTOS];
            return;
          }
        }
      } catch (e) {}
      SACRED_PHOTOS = [...EMBEDDED_CUSTOM_PHOTOS, ...DEFAULT_SACRED_PHOTOS];
    }

    function saveCustomSacredPhotos() {
      try {
        const customOnly = SACRED_PHOTOS.filter(p => p.isCustom);
        localStorage.setItem('cihyun_custom_sacred_photos_v1', JSON.stringify(customOnly));
      } catch (e) {
        showToast('瀏覽器儲存空間已滿，建議移除部分舊自訂照片後再試');
      }
    }

    function exportHtmlWithEmbeddedPhotos() {
      const customOnly = SACRED_PHOTOS.filter(p => p.isCustom);
      const rawHtml = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
      const markerRegex = /\/\* __EMBEDDED_CUSTOM_PHOTOS_START__ \*\/[\s\S]*?\/\* __EMBEDDED_CUSTOM_PHOTOS_END__ \*\//;
      const replacement = `/* __EMBEDDED_CUSTOM_PHOTOS_START__ */\n    const EMBEDDED_CUSTOM_PHOTOS = ${JSON.stringify(customOnly)};\n    /* __EMBEDDED_CUSTOM_PHOTOS_END__ */`;
      const updatedHtml = rawHtml.replace(markerRegex, replacement);

      const blob = new Blob([updatedHtml], { type: 'text/html;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'index.html';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast('已下載包含新照片的 index.html！請上傳覆蓋至 GitHub 即可永久保存');
    }

    function openUploadSacredModal() {
      pendingCompressedDataUrl = '';
      const form = document.getElementById('upload-sacred-form');
      if (form) form.reset();
      const preview = document.getElementById('custom-sacred-preview');
      const placeholder = document.getElementById('custom-sacred-placeholder');
      if (preview) {
        preview.src = '';
        preview.classList.add('hidden');
      }
      if (placeholder) placeholder.classList.remove('hidden');

      const modal = document.getElementById('upload-sacred-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeUploadSacredModal() {
      const modal = document.getElementById('upload-sacred-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function compressImageFile(file, maxDimension = 1200, quality = 0.82) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = function (e) {
          const img = new Image();
          img.onload = function () {
            let width = img.width;
            let height = img.height;
            if (width > maxDimension || height > maxDimension) {
              if (width > height) {
                height = Math.round((height * maxDimension) / width);
                width = maxDimension;
              } else {
                width = Math.round((width * maxDimension) / height);
                height = maxDimension;
              }
            }
            const canvas = document.createElement('canvas');
            canvas.width = width;
            canvas.height = height;
            const ctx = canvas.getContext('2d');
            ctx.drawImage(img, 0, 0, width, height);
            resolve(canvas.toDataURL('image/jpeg', quality));
          };
          img.onerror = reject;
          img.src = e.target.result;
        };
        reader.onerror = reject;
        reader.readAsDataURL(file);
      });
    }

    async function previewCustomSacredFile(event) {
      const file = event.target.files?.[0];
      if (!file) return;
      try {
        const compressed = await compressImageFile(file);
        pendingCompressedDataUrl = compressed;
        const preview = document.getElementById('custom-sacred-preview');
        const placeholder = document.getElementById('custom-sacred-placeholder');
        preview.src = compressed;
        preview.classList.remove('hidden');
        placeholder.classList.add('hidden');

        const titleInput = document.getElementById('custom-sacred-title');
        if (titleInput && !titleInput.value.trim()) {
          const baseName = file.name.replace(/\.[^/.]+$/, '').replace(/[_-]+/g, ' ').trim();
          titleInput.value = baseName || '慈雲宮聖像照片';
        }
      } catch (err) {
        showToast('照片讀取失敗，請重新選擇有效的圖片檔案');
      }
    }

    function handleCustomSacredUpload(event) {
      event.preventDefault();
      if (!pendingCompressedDataUrl) {
        showToast('請先選擇一張聖像照片檔案');
        return;
      }

      const title = document.getElementById('custom-sacred-title').value.trim();
      const shortInput = document.getElementById('custom-sacred-short').value.trim();
      const shortTitle = shortInput || title.slice(0, 6);
      const objectPos = document.getElementById('custom-sacred-pos').value;
      const desc = document.getElementById('custom-sacred-desc').value.trim() || `信眾敬獻上傳之「${title}」，法相莊嚴慈悲，庇佑闔家平安。`;
      const setAsHero = document.getElementById('custom-sacred-set-hero').checked;

      const newPhoto = {
        id: 'custom-' + Date.now(),
        src: pendingCompressedDataUrl,
        title,
        shortTitle,
        desc,
        objectPos,
        isCustom: true
      };

      SACRED_PHOTOS.unshift(newPhoto);
      saveCustomSacredPhotos();

      if (setAsHero) {
        selectHeroSacredPhoto(0);
      } else {
        currentHeroPhotoIndex = Math.min(currentHeroPhotoIndex + 1, SACRED_PHOTOS.length - 1);
        renderHeroSacredGallery();
      }
      renderHeritageShrineGallery();
      closeUploadSacredModal();
      showToast(`已成功加入聖像照片「${title}」`);
    }

    function deleteCustomSacredPhoto(event, photoId) {
      event.stopPropagation();
      const targetIdx = SACRED_PHOTOS.findIndex(p => p.id === photoId && p.isCustom);
      if (targetIdx === -1) return;

      SACRED_PHOTOS.splice(targetIdx, 1);
      saveCustomSacredPhotos();

      if (currentHeroPhotoIndex >= SACRED_PHOTOS.length) {
        currentHeroPhotoIndex = 0;
      }
      selectHeroSacredPhoto(currentHeroPhotoIndex);
      renderHeritageShrineGallery();
      showToast('已移除該張自訂聖像照片');
    }

    function handleSacredImgError(imgEl) {
      if (imgEl.dataset.fallbackApplied) return;
      imgEl.dataset.fallbackApplied = 'true';
      const svgFallback = `
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 360" width="100%" height="100%">
          <rect width="300" height="360" fill="#2A0E24"/>
          <circle cx="150" cy="145" r="95" fill="none" stroke="#D4AF37" stroke-width="1.5" stroke-dasharray="4 4"/>
          <circle cx="150" cy="145" r="72" fill="#D4AF37" fill-opacity="0.15" stroke="#E5C168" stroke-width="1.2"/>
          <circle cx="150" cy="108" r="18" fill="#E5C168"/>
          <path d="M115 245 L128 135 C135 126, 165 126, 172 135 L185 245 Z" fill="#D4AF37"/>
          <path d="M95 260 Q150 238 205 260 Q185 282 150 282 Q115 282 95 260 Z" fill="#E5C168"/>
          <text x="150" y="325" text-anchor="middle" fill="#E5C168" font-family="serif" font-size="15" font-weight="bold">千手千眼觀世音菩薩</text>
        </svg>`;
      imgEl.src = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svgFallback);
    }

    function renderHeroSacredGallery() {
      const thumbsContainer = document.getElementById('hero-photo-thumbs');
      if (!thumbsContainer) return;

      thumbsContainer.innerHTML = SACRED_PHOTOS.map((photo, idx) => {
        const isActive = idx === currentHeroPhotoIndex;
        return `
          <button
            type="button"
            onclick="selectHeroSacredPhoto(${idx})"
            title="${photo.title}"
            class="group relative rounded-lg overflow-hidden border-2 transition-all cursor-pointer flex flex-col bg-[#3B1432] ${isActive ? 'border-[#E5C168] ring-2 ring-[#D4AF37]/60 scale-[1.03]' : 'border-[#D4AF37]/30 opacity-80 hover:opacity-100 hover:border-[#D4AF37]'}"
          >
            ${photo.isCustom ? `<span class="absolute top-0.5 left-0.5 z-10 px-1 rounded bg-vermilion text-[9px] text-white font-bold">自訂</span>` : ''}
            <div class="w-full h-11 sm:h-14 overflow-hidden">
              <img
                src="${photo.src}"
                alt="${photo.title}"
                style="object-fit: cover; object-position: ${photo.objectPos};"
                class="w-full h-full"
                onerror="handleSacredImgError(this)"
              />
            </div>
            <span class="block w-full py-0.5 px-1 text-[10px] font-serif-tc truncate text-center ${isActive ? 'bg-[#D4AF37] text-plum-dark font-bold' : 'bg-[#2A0E24] text-gold-light/90'}">
              ${photo.shortTitle}
            </span>
          </button>
        `;
      }).join('');
    }

    function selectHeroSacredPhoto(index) {
      currentHeroPhotoIndex = index;
      const photo = SACRED_PHOTOS[index];
      const mainImg = document.getElementById('hero-sacred-img');
      const captionEl = document.getElementById('hero-sacred-caption');
      if (mainImg && photo) {
        delete mainImg.dataset.fallbackApplied;
        mainImg.src = photo.src;
        mainImg.alt = photo.title;
        mainImg.style.objectPosition = photo.objectPos;
      }
      if (captionEl && photo) {
        captionEl.textContent = photo.title;
      }
      renderHeroSacredGallery();
    }

    function renderHeritageShrineGallery() {
      const container = document.getElementById('heritage-shrine-gallery');
      const countBadge = document.getElementById('heritage-photo-count');
      if (countBadge) countBadge.textContent = `共 ${SACRED_PHOTOS.length} 幀殿堂實景`;
      if (!container) return;

      container.innerHTML = SACRED_PHOTOS.map((photo, idx) => `
        <div onclick="openSacredLightbox(${idx})" class="group rounded-xl overflow-hidden bg-gradient-to-b from-plum-dark to-plum border border-gold/45 shadow-md hover:shadow-xl hover:-translate-y-0.5 transition-all cursor-pointer flex flex-col relative">
          ${photo.isCustom ? `
            <button type="button" onclick="deleteCustomSacredPhoto(event, '${photo.id}')" title="移除此自訂照片" class="absolute top-1.5 right-1.5 z-20 w-6 h-6 rounded-full bg-vermilion/90 hover:bg-vermilion text-white text-xs font-bold flex items-center justify-center shadow">✕</button>
            <span class="absolute top-1.5 left-1.5 z-20 px-1.5 py-0.5 rounded bg-gold text-plum-dark text-[10px] font-bold shadow">自有照片</span>
          ` : ''}
          <div class="relative h-36 sm:h-40 overflow-hidden bg-[#2A0E24]">
            <img
              src="${photo.src}"
              alt="${photo.title}"
              style="object-fit: cover; object-position: ${photo.objectPos};"
              class="w-full h-full group-hover:scale-105 transition-transform duration-500"
              onerror="handleSacredImgError(this)"
            />
            <span class="absolute bottom-1.5 right-1.5 px-1.5 py-0.5 rounded bg-plum-dark/85 text-[10px] text-gold-light border border-gold/40">
              🔍 瞻仰
            </span>
          </div>
          <div class="p-2.5 text-center flex-1 flex flex-col justify-center">
            <h5 class="font-serif-tc font-bold text-xs sm:text-sm text-gold-light leading-snug">${photo.shortTitle}</h5>
            <p class="text-[11px] text-parchment/80 mt-1 line-clamp-2 leading-relaxed">${photo.desc}</p>
          </div>
        </div>
      `).join('');
    }

    function openSacredLightbox(index) {
      currentLightboxIndex = index;
      updateLightboxContent();
      const modal = document.getElementById('sacred-lightbox-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeSacredLightbox() {
      const modal = document.getElementById('sacred-lightbox-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function stepSacredLightbox(delta) {
      currentLightboxIndex = (currentLightboxIndex + delta + SACRED_PHOTOS.length) % SACRED_PHOTOS.length;
      updateLightboxContent();
    }

    function updateLightboxContent() {
      const photo = SACRED_PHOTOS[currentLightboxIndex];
      const img = document.getElementById('lightbox-img');
      delete img.dataset.fallbackApplied;
      img.src = photo.src;
      img.alt = photo.title;
      document.getElementById('lightbox-title').textContent = photo.title;
      document.getElementById('lightbox-desc').textContent = photo.desc;
      document.getElementById('lightbox-counter').textContent = `${currentLightboxIndex + 1} / ${SACRED_PHOTOS.length}`;
    }

    // -------------------- 1. DATA DEFINITIONS --------------------
    const CHRONICLES_DATA = [
      {
        id: 'c1',
        category: '法會盛典',
        date: '農曆二月十九日',
        title: '觀世音菩薩聖誕祝壽大典圓滿紀實',
        summary: '十方信眾齊聚正殿，敬獻香水百合、鮮果壽桃與大悲淨香塔，恭祝鎮殿千手千眼觀世音菩薩聖誕千秋。',
        fullText: '恭逢農曆二月十九日大慈大悲千手千眼觀世音菩薩聖誕千秋，樹林慈雲宮舉行隆重祝壽大典。正殿神龕莊嚴肅穆，花香馥郁，眾善信虔誠禮拜、誦念《大悲咒》與《普門品》，祈願菩薩慈雲廣佈、甘露普施，庇佑十方善信闔家平安、福慧增長。'
      },
      {
        id: 'c2',
        category: '法會盛典',
        date: '農曆九月初九日',
        title: '中壇元帥聖誕千秋敬獻紅綾與壽桃',
        summary: '信眾敬備紅綾、壽桃與餅乾供品恭祝中壇元帥聖誕千秋，祈求護佑孩童平安成長、行車出入平安。',
        fullText: '農曆九月初九重陽佳節，亦為本宮護法神祇中壇元帥聖誕千秋。宮內香火鼎盛，雙龍青銅寶鼎香煙繚繞，信眾誠心敬獻紅綾披肩、五果壽桃與清茶，感謝元帥爺威靈顯赫、護國佑民，庇佑百業興隆。'
      },
      {
        id: 'c3',
        category: '慈善公益',
        date: '年度慈善盛事',
        title: '冬令救濟暨愛心贊普白米捐贈活動',
        summary: '匯集七月普渡法會與信眾愛心贊普白米物資，轉贈樹林區弱勢家庭與社福團體，傳遞觀音慈悲大愛。',
        fullText: '樹林慈雲宮秉持千手千眼觀世音菩薩聞聲救苦之精神，將信眾於中元普渡法會與平時發心捐獻之平安白米、食用油及民生物資妥善整理，親送至樹林在地弱勢家戶及社福機構，讓每一份善心化為溫暖社會的力量。'
      },
      {
        id: 'c4',
        category: '神恩感應',
        date: '農曆九月禮斗法會',
        title: '年度斗母星君禮斗法會消災祈福紀實',
        summary: '啟建年度禮斗延壽法會，為安奉斗燈之善信誦經祈福，祈願斗主本命元辰光彩、諸事順遂。',
        fullText: '本宮恭奉斗母星君，每年啟建禮斗祈福法會，為登記平安斗、事業斗、文昌斗與財利斗之善信安奉斗燈。法會期間鐘鼓齊鳴、法師虔誠禮懺，祈願斗主消災解厄、元辰光彩、事業學業皆得圓滿。'
      }
    ];

    const DEFAULT_FESTIVALS_DATA = [
      {
        id: 'f-gongqing',
        lunar: '農曆三月十九日',
        solarRef: '國曆約4月下旬',
        deity: '樹林慈雲宮宮慶紀念大典',
        group: '宮慶',
        featured: true,
        highlight: '紀念中華民國93年農曆3月19日創立安座，舉行團拜祝壽祈福大典，感恩十方信眾護持。',
        targetTab: 'general',
        presetDeity: '樹林慈雲宮宮慶祝壽',
        isCustom: false
      },
      {
        id: 'f-guanyin-1',
        lunar: '農曆二月十九日',
        solarRef: '國曆約3月下旬',
        deity: '觀世音菩薩聖誕千秋',
        group: '觀世音菩薩',
        featured: true,
        highlight: '本宮鎮殿主神千手千眼觀世音菩薩聖誕盛典，敬獻鮮花素果、壽桃香塔、張貼聖誕大紅榜。',
        targetTab: 'guanyin',
        presetDeity: '千手千眼觀世音菩薩',
        isCustom: false
      },
      {
        id: 'f-guanyin-2',
        lunar: '農曆六月十九日',
        solarRef: '國曆約7月下旬',
        deity: '觀世音菩薩得道紀念日',
        group: '觀世音菩薩',
        featured: false,
        highlight: '恭祝觀世音菩薩證得無上正等正覺，敬備香水百合、淨香塔與五果供養祈福。',
        targetTab: 'general',
        presetDeity: '千手千眼觀世音菩薩',
        isCustom: false
      },
      {
        id: 'f-guanyin-3',
        lunar: '農曆九月十九日',
        solarRef: '國曆約10月下旬',
        deity: '觀世音菩薩出家紀念日',
        group: '觀世音菩薩',
        featured: false,
        highlight: '感念觀世音菩薩捨俗出家、廣度眾生之大悲願力，舉行誦經祝壽法會。',
        targetTab: 'general',
        presetDeity: '千手千眼觀世音菩薩',
        isCustom: false
      },
      {
        id: 'f-yaochi',
        lunar: '農曆七月十八日',
        solarRef: '國曆約8月下旬',
        deity: '瑤池金母娘娘聖誕千秋',
        group: '瑤池金母娘娘',
        featured: true,
        highlight: '恭祝無極瑤池大聖西王金母大天尊聖誕千秋，敬備蟠桃鮮果、壽麵清茶，祈求賜福延壽、家庭和樂。',
        targetTab: 'general',
        presetDeity: '瑤池金母娘娘',
        isCustom: false
      },
      {
        id: 'f-dimu',
        lunar: '農曆十月十八日',
        solarRef: '國曆約11月下旬',
        deity: '地母娘娘聖誕千秋',
        group: '地母娘娘',
        featured: false,
        highlight: '恭祝虛空地母至尊聖誕千秋，感恩大地厚載萬物之德，祈求風調雨順、闔家安康、基業穩固。',
        targetTab: 'general',
        presetDeity: '地母娘娘',
        isCustom: false
      },
      {
        id: 'f-lishan',
        lunar: '農曆六月十五日',
        solarRef: '國曆約7月中旬',
        deity: '驪山老母娘娘聖誕千秋',
        group: '驪山老母娘娘',
        featured: false,
        highlight: '恭祝驪山老母無極天尊聖誕千秋，敬備鮮花香塔與壽桃供品，祈求智慧開啟、貴人扶持。',
        targetTab: 'general',
        presetDeity: '驪山老母娘娘',
        isCustom: false
      },
      {
        id: 'f-jiutian',
        lunar: '農曆二月十五日（八月十八日顯化日）',
        solarRef: '國曆約3月中旬／9月下旬',
        deity: '九天玄女娘娘聖誕千秋',
        group: '九天玄女娘娘',
        featured: false,
        highlight: '恭祝九天玄女娘娘聖誕千秋，祈求開啟靈感智慧、事業決策順遂、百業興旺。',
        targetTab: 'general',
        presetDeity: '九天玄女娘娘',
        isCustom: false
      },
      {
        id: 'f-mazu',
        lunar: '農曆三月廿三日',
        solarRef: '國曆約4月下旬',
        deity: '天上聖母娘娘聖誕千秋',
        group: '天上聖母娘娘',
        featured: true,
        highlight: '恭祝天上聖母媽祖娘娘聖誕千秋，敬備鮮花五果與祝壽香塔，祈求慈航普渡、出入行車平安。',
        targetTab: 'general',
        presetDeity: '天上聖母娘娘',
        isCustom: false
      },
      {
        id: 'f-wucaishen',
        lunar: '農曆三月十五日',
        solarRef: '國曆約4月中旬',
        deity: '天官武財神聖誕千秋',
        group: '天官武財神',
        featured: true,
        highlight: '恭祝中路財神玄壇真君趙公明元帥聖誕，敬備發糕、五果與大香塔，祈求財源廣進、事業昌隆。',
        targetTab: 'general',
        presetDeity: '天官武財神',
        isCustom: false
      },
      {
        id: 'f-nezha',
        lunar: '農曆九月初九日',
        solarRef: '國曆約10月中旬',
        deity: '中壇元帥聖誕千秋',
        group: '中壇元帥',
        featured: true,
        highlight: '恭祝護法中壇元帥（三太子）聖誕千秋，敬獻紅綾、壽桃、糖果餅乾與祝壽花果，護佑孩童平安、行車順遂。',
        targetTab: 'general',
        presetDeity: '中壇元帥（三太子）',
        isCustom: false
      },
      {
        id: 'f-guangong',
        lunar: '農曆六月廿四日',
        solarRef: '國曆約7月下旬',
        deity: '關聖帝君聖誕千秋',
        group: '關聖帝君',
        featured: false,
        highlight: '恭祝南天文衡聖帝關聖帝君聖誕千秋，祈求忠義護持、正氣凜然、工商事業誠信興隆。',
        targetTab: 'general',
        presetDeity: '關聖帝君',
        isCustom: false
      },
      {
        id: 'f-lianhua',
        lunar: '農曆四月初八日',
        solarRef: '國曆約5月中旬',
        deity: '蓮花太子聖誕千秋',
        group: '蓮花太子',
        featured: false,
        highlight: '恭祝蓮花太子聖誕千秋，敬備清淨蓮花供花、壽桃與甜品供養，祈求消災化煞、平安吉祥。',
        targetTab: 'general',
        presetDeity: '蓮花太子',
        isCustom: false
      },
      {
        id: 'f-doumu',
        lunar: '農曆九月初九日',
        solarRef: '國曆約10月中旬',
        deity: '斗母星君聖誕暨年度禮斗法會',
        group: '斗母星君',
        featured: true,
        highlight: '恭祝先天斗母摩利支天大聖聖誕，受理年度平安斗、事業斗、文昌斗、財利斗安奉登記。',
        targetTab: 'doulamp',
        presetDeity: '斗母星君',
        isCustom: false
      },
      {
        id: 'f-huye',
        lunar: '農曆六月初六日',
        solarRef: '國曆約7月中旬',
        deity: '虎爺將軍聖誕千秋',
        group: '虎爺將軍',
        featured: false,
        highlight: '恭祝下壇將軍虎爺公聖誕千秋，敬備生雞蛋、三牲五果與金紙祝壽，祈求咬錢招財、護佑孩童健康平安。',
        targetTab: 'general',
        presetDeity: '虎爺將軍',
        isCustom: false
      }
    ];

    let FESTIVALS_DATA = [...DEFAULT_FESTIVALS_DATA];

    const GENERAL_OFFERINGS = [
      {
        category: '祝壽水果',
        icon: '🍊',
        items: [
          { id: 'gf1', name: '五果圓滿敬果盤', price: 600, desc: '精選五種當季新鮮吉祥水果，象徵五福臨門' },
          { id: 'gf2', name: '大吉大利吉祥果籃', price: 1000, desc: '莊嚴禮籃盛裝蘋果、柑橘、鳳梨等祝壽佳果' },
          { id: 'gf3', name: '富貴平安雙層果塔', price: 1500, desc: '雙層高雅祝壽果塔，敬獻正殿神案莊嚴大方' }
        ]
      },
      {
        category: '祝壽鮮花',
        icon: '💐',
        items: [
          { id: 'gfl1', name: '莊嚴香水百合供花一對', price: 1200, desc: '清香高雅香水百合左右一對，象徵百年好合、清淨莊嚴' },
          { id: 'gfl2', name: '清淨蓮花敬花一對', price: 1000, desc: '佛前供養聖潔蓮花一對，祈求智慧開顯、身心清淨' },
          { id: 'gfl3', name: '富貴蝴蝶蘭祝壽盆栽', price: 1800, desc: '典雅蝴蝶蘭祝壽花禮，花期長久、吉祥富貴' }
        ]
      },
      {
        category: '祝壽香塔',
        icon: '🪔',
        items: [
          { id: 'gi1', name: '吉祥盤香塔一對', price: 800, desc: '天然檀香精製盤香塔，香煙裊裊上達天聽' },
          { id: 'gi2', name: '蓮花淨香塔一對', price: 1200, desc: '蓮花造型天然淨香塔，清淨道場、祈福納祥' },
          { id: 'gi3', name: '步步高升大香塔一對', price: 2000, desc: '大型祝壽香塔一對，祈求事業鴻圖大展、步步高升' }
        ]
      },
      {
        category: '祝壽供品',
        icon: '🍑',
        items: [
          { id: 'go1', name: '傳統壽桃紅龜粿禮盤', price: 600, desc: '經典祝壽壽桃與吉祥紅龜粿，祈求福壽綿長' },
          { id: 'go2', name: '平安發糕麵線敬品組', price: 800, desc: '手工發糕與長壽麵線禮組，象徵發財添壽' },
          { id: 'go3', name: '五色茶果點心宴', price: 1200, desc: '高山清茶搭配五色傳統漢餅茶點，誠敬獻供' }
        ]
      }
    ];

    const GUANYIN_OFFERINGS = [
      {
        category: '聖誕祝壽水果',
        icon: '🍎',
        items: [
          { id: 'gyf1', name: '觀音賜福五果敬盤', price: 680, desc: '嚴選鮮甜五果敬獻千手千眼觀世音菩薩聖誕' },
          { id: 'gyf2', name: '吉祥壽桃鮮果雙層籃', price: 1280, desc: '鮮果搭配祝壽壽桃雙層禮籃，莊嚴豐盛' }
        ]
      },
      {
        category: '聖誕祝壽鮮花',
        icon: '🪷',
        items: [
          { id: 'gyfl1', name: '粉紅重瓣百合供花一對', price: 1200, desc: '尊貴粉紅重瓣百合花束一對，供奉於觀音聖像前' },
          { id: 'gyfl2', name: '白百合清淨敬花一對', price: 1000, desc: '純潔白百合花禮一對，象徵觀音菩薩大悲清淨' }
        ]
      },
      {
        category: '聖誕祝壽香塔',
        icon: '🕯️',
        items: [
          { id: 'gyi1', name: '大悲淨香蓮花塔一對', price: 1200, desc: '天然沉檀香蓮花香塔一對，敬獻觀音聖誕' },
          { id: 'gyi2', name: '千手賜福祝壽盤香塔', price: 1680, desc: '精緻大型祝壽盤香塔一對，庇佑千祥雲集' }
        ]
      },
      {
        category: '聖誕祝壽供品',
        icon: '🥮',
        items: [
          { id: 'gyo1', name: '萬壽無疆壽桃塔', price: 1000, desc: '傳統喜慶祝壽桃塔，恭祝菩薩聖誕千秋' },
          { id: 'gyo2', name: '大悲甘露素齋敬品組', price: 880, desc: '清淨素齋糕點、茗茶與壽麵敬獻組' }
        ]
      }
    ];

    const DOULAMP_TIERS = [
      { id: 'dou1', name: '平安納福斗', price: 1200, tag: '個人首選', desc: '祈求本命元辰光彩、出入平安、身體健康、消災解厄' },
      { id: 'dou2', name: '事業興旺斗', price: 2000, tag: '工商祈福', desc: '祈求職場升遷順利、貴人相助、公司行號鴻圖大展' },
      { id: 'dou3', name: '文昌智慧斗', price: 2000, tag: '學業功名', desc: '祈求學子開啟智慧、金榜題名、考運亨通、學業進步' },
      { id: 'dou4', name: '財利亨通斗', price: 2600, tag: '招財納福', desc: '祈求正財偏財俱旺、財庫豐盈、生意興隆通四海' },
      { id: 'dou5', name: '闔家福壽總斗', price: 3600, tag: '全戶庇佑', desc: '為全戶家人共同安奉總斗，祈求老少安康、家運昌隆' }
    ];

    const PUDU_PACKAGES = [
      {
        id: 'pd1',
        name: '慈悲平安贊普桌',
        price: 1000,
        badge: '最受歡迎',
        desc: '含優質白米、食用油、乾糧餅乾、素齋罐頭與普渡香品，敬備完整普渡供桌。'
      },
      {
        id: 'pd2',
        name: '圓滿豐盛普渡箱',
        price: 1500,
        badge: '豐盛精選',
        desc: '含精選普渡供品箱、白米、五穀雜糧、油鹽醬醋與專用普渡旗疏文稟報。'
      },
      {
        id: 'pd3',
        name: '冥陽兩利超薦＋贊普組合',
        price: 2200,
        badge: '超薦首選',
        desc: '含完整普渡供品桌及「歷代祖先／累世冤親債主／地基主」超薦蓮位，冥陽兩利。'
      }
    ];

    const INITIAL_REGISTRATIONS = [
      {
        id: 'CY-20260219-01',
        type: '觀音聖誕祝壽',
        donor: '陳美玲 闔家',
        itemsSummary: '粉紅重瓣百合供花一對、觀音賜福五果敬盤',
        amount: 1880,
        wish: '恭祝千手千眼觀世音菩薩聖誕千秋，祈求闔家安康',
        timestamp: '農曆二月聖誕登記'
      },
      {
        id: 'CY-20260219-02',
        type: '觀音聖誕祝壽',
        donor: '張文傑 闔家',
        itemsSummary: '千手賜福祝壽盤香塔、萬壽無疆壽桃塔',
        amount: 2680,
        wish: '祈求菩薩慈光普照、父母身體康健',
        timestamp: '農曆二月聖誕登記'
      },
      {
        id: 'CY-20260319-03',
        type: '神明慶典祝壽',
        donor: '林俊宏 闔家',
        itemsSummary: '大吉大利吉祥果籃、莊嚴香水百合供花一對',
        amount: 2200,
        wish: '敬獻千手千眼觀世音菩薩，祈求事業順遂、平安吉祥',
        timestamp: '宮慶祝壽登記'
      },
      {
        id: 'CY-20260909-04',
        type: '斗母星君斗燈',
        donor: '黃淑芬',
        itemsSummary: '闔家福壽總斗（全年安奉）',
        amount: 3600,
        wish: '祈求斗母星君庇佑闔家元辰光彩、福壽綿長',
        timestamp: '年度禮斗登記'
      },
      {
        id: 'CY-20260909-05',
        type: '斗母星君斗燈',
        donor: '李承恩',
        itemsSummary: '文昌智慧斗（全年安奉）',
        amount: 2000,
        wish: '祈求考運亨通、金榜題名、智慧開顯',
        timestamp: '年度禮斗登記'
      },
      {
        id: 'CY-20260715-06',
        type: '七月普渡贊普',
        donor: '吳建志 闔家',
        itemsSummary: '冥陽兩利超薦＋贊普組合 x 1份（愛心轉贈弱勢社福）',
        amount: 2200,
        wish: '迴向吳氏歷代祖先及累世冤親債主離苦得樂',
        timestamp: '中元普渡登記'
      },
      {
        id: 'CY-20260715-07',
        type: '七月普渡贊普',
        donor: '周雅婷 闔家',
        itemsSummary: '慈悲平安贊普桌 x 2份（愛心轉贈弱勢社福）',
        amount: 2000,
        wish: '祈求冥陽兩利、消災解厄、闔家平安',
        timestamp: '中元普渡登記'
      },
      {
        id: 'CY-20260909-08',
        type: '神明慶典祝壽',
        donor: '蔡宗翰 闔家',
        itemsSummary: '傳統壽桃紅龜粿禮盤、吉祥盤香塔一對',
        amount: 1400,
        wish: '恭祝中壇元帥聖誕千秋，庇佑行車平安',
        timestamp: '神明聖誕登記'
      }
    ];

    // -------------------- 2. STATE MANAGEMENT --------------------
    let registrations = [];
    let selectedGeneralIds = new Set(['gf1', 'gfl1']);
    let selectedGuanyinIds = new Set(['gyf1', 'gyfl1']);
    let selectedDouId = 'dou1';
    let selectedPuduId = 'pd1';
    let puduQty = 1;
    let currentChronFilter = 'all';
    let currentFestFilter = 'all';
    let currentHonorFilter = 'all';
    let lastReceiptText = '';

    function loadRegistrations() {
      try {
        const saved = localStorage.getItem('cihyun_temple_registrations_v1');
        if (saved) {
          registrations = JSON.parse(saved);
        } else {
          registrations = [...INITIAL_REGISTRATIONS];
          saveRegistrations();
        }
      } catch (e) {
        registrations = [...INITIAL_REGISTRATIONS];
      }
      updateNavCount();
    }

    function saveRegistrations() {
      try {
        localStorage.setItem('cihyun_temple_registrations_v1', JSON.stringify(registrations));
      } catch (e) {}
      updateNavCount();
    }

    function updateNavCount() {
      const badge = document.getElementById('nav-reg-count');
      if (badge) badge.textContent = registrations.length;
    }

    // -------------------- 3. RENDER CHRONICLES & FESTIVALS --------------------
    function renderChronicles() {
      const grid = document.getElementById('chronicles-grid');
      const filtered = currentChronFilter === 'all'
        ? CHRONICLES_DATA
        : CHRONICLES_DATA.filter(c => c.category === currentChronFilter);

      grid.innerHTML = filtered.map(item => `
        <article onclick="openChronicleModal('${item.id}')" class="sacred-card rounded-2xl p-5 shadow-sacred hover:-translate-y-1 transition-all cursor-pointer flex flex-col justify-between group">
          <div>
            <div class="flex items-center justify-between gap-2 mb-3">
              <span class="px-2.5 py-0.5 rounded-md text-xs font-bold ${item.category === '慈善公益' ? 'bg-vermilion/15 text-vermilion' : 'bg-plum/10 text-plum'}">
                ${item.category}
              </span>
              <span class="text-xs text-ink-muted">${item.date}</span>
            </div>
            <h3 class="font-serif-tc text-base sm:text-lg font-bold text-plum-dark group-hover:text-vermilion transition-colors leading-snug">
              ${item.title}
            </h3>
            <p class="text-xs sm:text-sm text-ink-muted mt-2.5 line-clamp-3 leading-relaxed">
              ${item.summary}
            </p>
          </div>
          <div class="mt-4 pt-3 border-t border-parchment-border flex items-center justify-between text-xs font-bold text-gold-dark group-hover:text-plum">
            <span>閱讀完整紀實</span>
            <span>→</span>
          </div>
        </article>
      `).join('');
    }

    function filterChronicles(cat) {
      currentChronFilter = cat;
      document.querySelectorAll('.chron-btn').forEach(btn => {
        if (btn.dataset.cat === cat) {
          btn.className = 'chron-btn active px-3.5 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-plum text-gold-light shadow transition cursor-pointer';
        } else {
          btn.className = 'chron-btn px-3.5 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-medium bg-white text-ink hover:bg-plum/10 border border-parchment-border transition cursor-pointer';
        }
      });
      renderChronicles();
    }

    function openChronicleModal(id) {
      const item = CHRONICLES_DATA.find(c => c.id === id);
      if (!item) return;
      const modal = document.getElementById('chronicle-modal');
      const content = document.getElementById('chronicle-modal-content');
      content.innerHTML = `
        <div class="flex items-center gap-2 mb-2 pr-8">
          <span class="px-2.5 py-0.5 rounded bg-plum text-gold-light text-xs font-bold">${item.category}</span>
          <span class="text-xs text-ink-muted">${item.date}</span>
        </div>
        <h3 class="font-serif-tc text-xl sm:text-2xl font-bold text-plum-dark mb-4">${item.title}</h3>
        <div class="p-4 rounded-xl bg-white border border-parchment-border text-sm sm:text-base text-ink leading-relaxed space-y-3">
          <p>${item.fullText}</p>
        </div>
        <div class="mt-6 flex justify-end">
          <a href="#services" onclick="closeChronicleModal()" class="px-5 py-2.5 rounded-xl bg-plum text-gold-light text-sm font-bold hover:brightness-110">
            前往線上祈福登記
          </a>
        </div>
      `;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeChronicleModal() {
      const modal = document.getElementById('chronicle-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function renderFestivals() {
      const list = document.getElementById('festivals-list');
      const query = (document.getElementById('festival-search')?.value || '').trim().toLowerCase();

      const filtered = FESTIVALS_DATA.filter(f => {
        const matchGroup = currentFestFilter === 'all' || f.group === currentFestFilter;
        const matchQuery = !query || f.deity.toLowerCase().includes(query) || f.lunar.includes(query) || f.group.toLowerCase().includes(query) || f.highlight.includes(query);
        return matchGroup && matchQuery;
      });

      if (filtered.length === 0) {
        list.innerHTML = `<div class="col-span-full text-center py-10 text-ink-muted bg-white rounded-2xl border border-parchment-border">查無符合條件的慶典紀錄，請嘗試其他關鍵字或點擊上方「＋ 新增神明慶典」</div>`;
        return;
      }

      list.innerHTML = filtered.map(f => `
        <div class="sacred-card rounded-2xl p-5 sm:p-6 shadow-sacred flex flex-col justify-between relative ${f.featured ? 'ring-2 ring-gold/60' : ''}">
          ${f.isCustom ? `
            <button type="button" onclick="deleteCustomFestival('${f.id}')" title="移除此自訂慶典" class="absolute top-3 right-3 z-10 w-6 h-6 rounded-full bg-vermilion/90 hover:bg-vermilion text-white text-xs font-bold flex items-center justify-center shadow cursor-pointer">✕</button>
          ` : ''}
          <div>
            <div class="flex flex-wrap items-center justify-between gap-2 mb-2.5 ${f.isCustom ? 'pr-7' : ''}">
              <div class="flex flex-wrap items-center gap-1.5">
                <span class="px-2.5 py-0.5 rounded bg-plum text-gold-light font-serif-tc font-bold text-xs">${f.group}</span>
                <span class="px-2.5 py-0.5 rounded-lg bg-vermilion text-white font-serif-tc font-bold text-xs">${f.lunar}</span>
              </div>
              ${f.featured ? '<span class="px-2 py-0.5 rounded bg-gold/25 text-gold-dark font-bold text-xs">★ 盛典</span>' : ''}
            </div>
            <h3 class="font-serif-tc text-lg sm:text-xl font-bold text-plum-dark">${f.deity}</h3>
            ${f.solarRef ? `<p class="text-[11px] text-gold-dark font-medium mt-0.5">${f.solarRef}</p>` : ''}
            <p class="text-xs sm:text-sm text-ink-muted mt-2 leading-relaxed">${f.highlight}</p>
          </div>
          <div class="mt-4 pt-3 border-t border-parchment-border flex items-center justify-between gap-2">
            <span class="text-[11px] text-plum font-medium">鮮花・水果・香塔・供品</span>
            <button onclick="jumpToFestivalRegistration('${f.targetTab}', '${f.presetDeity}')" class="px-3.5 py-2 rounded-xl bg-plum hover:bg-plum-dark text-gold-light text-xs font-bold transition cursor-pointer shrink-0">
              前往祝壽 / 登記 →
            </button>
          </div>
        </div>
      `).join('');
    }

    function filterFestivals(group) {
      currentFestFilter = group;
      const selectEl = document.getElementById('festival-deity-select');
      if (selectEl && selectEl.value !== group) {
        selectEl.value = group;
      }
      document.querySelectorAll('.fest-btn').forEach(btn => {
        if (btn.dataset.fest === group) {
          btn.className = 'fest-btn active px-3 py-1.5 rounded-lg text-xs font-bold bg-plum text-gold-light cursor-pointer';
        } else {
          btn.className = 'fest-btn px-3 py-1.5 rounded-lg text-xs font-medium bg-parchment text-ink hover:bg-plum/10 border border-parchment-border cursor-pointer';
        }
      });
      renderFestivals();
    }

    function loadCustomFestivals() {
      try {
        const saved = localStorage.getItem('cihyun_custom_festivals_v1');
        if (saved) {
          const parsed = JSON.parse(saved);
          if (Array.isArray(parsed) && parsed.length > 0) {
            FESTIVALS_DATA = [...DEFAULT_FESTIVALS_DATA, ...parsed];
            syncCustomDeityOptions();
          }
        }
      } catch (e) {
        FESTIVALS_DATA = [...DEFAULT_FESTIVALS_DATA];
      }
    }

    function saveCustomFestivals() {
      try {
        const customOnly = FESTIVALS_DATA.filter(f => f.isCustom);
        localStorage.setItem('cihyun_custom_festivals_v1', JSON.stringify(customOnly));
      } catch (e) {}
    }

    function syncCustomDeityOptions() {
      const genSelect = document.getElementById('gen-deity');
      const festSelect = document.getElementById('festival-deity-select');
      if (!genSelect || !festSelect) return;

      FESTIVALS_DATA.filter(f => f.isCustom).forEach(f => {
        if (!Array.from(genSelect.options).some(opt => opt.value === f.presetDeity)) {
          const opt = document.createElement('option');
          opt.value = f.presetDeity;
          opt.textContent = `${f.presetDeity}（${f.lunar}）`;
          genSelect.appendChild(opt);
        }
        if (!Array.from(festSelect.options).some(opt => opt.value === f.group)) {
          const opt2 = document.createElement('option');
          opt2.value = f.group;
          opt2.textContent = `${f.group}（${f.lunar}）`;
          festSelect.appendChild(opt2);
        }
      });
    }

    function openAddFestivalModal() {
      const form = document.getElementById('add-festival-form');
      if (form) form.reset();
      const modal = document.getElementById('add-festival-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeAddFestivalModal() {
      const modal = document.getElementById('add-festival-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function handleAddCustomFestival(event) {
      event.preventDefault();
      const group = document.getElementById('new-fest-group').value;
      const deity = document.getElementById('new-fest-deity').value.trim();
      const lunar = document.getElementById('new-fest-lunar').value.trim();
      const solarRef = document.getElementById('new-fest-solar').value.trim();
      const highlight = document.getElementById('new-fest-highlight').value.trim() || `恭祝${deity}，敬備鮮花素果、祝壽香塔與供品虔誠祈福。`;

      const presetMap = {
        '宮慶': '樹林慈雲宮宮慶祝壽',
        '觀世音菩薩': '千手千眼觀世音菩薩',
        '中壇元帥': '中壇元帥（三太子）'
      };
      const presetDeity = presetMap[group] || (group === '其他尊神法會' ? deity : group);

      const newFest = {
        id: 'custom-fest-' + Date.now(),
        lunar,
        solarRef,
        deity,
        group,
        featured: false,
        highlight,
        targetTab: group === '斗母星君' ? 'doulamp' : 'general',
        presetDeity,
        isCustom: true
      };

      FESTIVALS_DATA.push(newFest);
      saveCustomFestivals();
      syncCustomDeityOptions();
      filterFestivals(group);
      closeAddFestivalModal();
      showToast(`已新增神明慶典「${deity}（${lunar}）」`);
    }

    function deleteCustomFestival(festId) {
      const idx = FESTIVALS_DATA.findIndex(f => f.id === festId && f.isCustom);
      if (idx === -1) return;
      FESTIVALS_DATA.splice(idx, 1);
      saveCustomFestivals();
      renderFestivals();
      showToast('已移除該筆自訂神明慶典');
    }

    function jumpToFestivalRegistration(tabName, deityName) {
      switchRegTab(tabName);
      if (tabName === 'general' && deityName) {
        const select = document.getElementById('gen-deity');
        if (select) {
          if (!Array.from(select.options).some(opt => opt.value === deityName)) {
            const opt = document.createElement('option');
            opt.value = deityName;
            opt.textContent = deityName;
            select.appendChild(opt);
          }
          select.value = deityName;
        }
      }
      document.getElementById('services').scrollIntoView({ behavior: 'smooth' });
    }

    // -------------------- 4. RENDER REGISTRATION MODULES --------------------
    function renderGeneralOfferings() {
      const container = document.getElementById('general-offerings-container');
      container.innerHTML = GENERAL_OFFERINGS.map(cat => `
        <div class="bg-white rounded-2xl p-4 sm:p-5 border border-parchment-border">
          <h4 class="font-serif-tc text-base sm:text-lg font-bold text-plum-dark mb-3 flex items-center gap-2">
            <span>${cat.icon}</span>
            <span>【${cat.category}】</span>
          </h4>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
            ${cat.items.map(item => {
              const isSelected = selectedGeneralIds.has(item.id);
              return `
                <div onclick="toggleOffering('general', '${item.id}')" class="p-3.5 rounded-xl border-2 transition-all cursor-pointer flex flex-col justify-between ${isSelected ? 'border-plum bg-plum/5 shadow-sm' : 'border-parchment-border hover:border-gold bg-parchment/30'}">
                  <div>
                    <div class="flex items-start justify-between gap-1">
                      <span class="font-bold text-sm text-ink leading-snug">${item.name}</span>
                      <span class="w-5 h-5 rounded-md flex items-center justify-center text-xs shrink-0 ${isSelected ? 'bg-plum text-gold-light font-bold' : 'border border-gray-300 bg-white'}">
                        ${isSelected ? '✓' : ''}
                      </span>
                    </div>
                    <p class="text-xs text-ink-muted mt-1.5 leading-relaxed">${item.desc}</p>
                  </div>
                  <div class="mt-3 pt-2 border-t border-parchment-border/70 flex items-center justify-between">
                    <span class="font-serif-tc font-bold text-vermilion text-sm">NT$ ${item.price.toLocaleString()}</span>
                    <span class="text-[11px] font-medium ${isSelected ? 'text-plum font-bold' : 'text-ink-muted'}">${isSelected ? '已勾選' : '點選加入'}</span>
                  </div>
                </div>
              `;
            }).join('')}
          </div>
        </div>
      `).join('');
      updateGeneralSummary();
    }

    function renderGuanyinOfferings() {
      const container = document.getElementById('guanyin-offerings-container');
      container.innerHTML = GUANYIN_OFFERINGS.map(cat => `
        <div class="bg-white rounded-2xl p-4 sm:p-5 border border-vermilion/20">
          <h4 class="font-serif-tc text-base sm:text-lg font-bold text-vermilion mb-3 flex items-center gap-2">
            <span>${cat.icon}</span>
            <span>【${cat.category}】</span>
          </h4>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            ${cat.items.map(item => {
              const isSelected = selectedGuanyinIds.has(item.id);
              return `
                <div onclick="toggleOffering('guanyin', '${item.id}')" class="p-3.5 rounded-xl border-2 transition-all cursor-pointer flex flex-col justify-between ${isSelected ? 'border-vermilion bg-vermilion/5 shadow-sm' : 'border-parchment-border hover:border-vermilion/50 bg-parchment/30'}">
                  <div>
                    <div class="flex items-start justify-between gap-2">
                      <span class="font-bold text-sm text-ink">${item.name}</span>
                      <span class="w-5 h-5 rounded-md flex items-center justify-center text-xs shrink-0 ${isSelected ? 'bg-vermilion text-white font-bold' : 'border border-gray-300 bg-white'}">
                        ${isSelected ? '✓' : ''}
                      </span>
                    </div>
                    <p class="text-xs text-ink-muted mt-1.5 leading-relaxed">${item.desc}</p>
                  </div>
                  <div class="mt-3 pt-2 border-t border-parchment-border/70 flex items-center justify-between">
                    <span class="font-serif-tc font-bold text-vermilion text-sm">NT$ ${item.price.toLocaleString()}</span>
                    <span class="text-[11px] ${isSelected ? 'text-vermilion font-bold' : 'text-ink-muted'}">${isSelected ? '已勾選' : '點選祝壽'}</span>
                  </div>
                </div>
              `;
            }).join('')}
          </div>
        </div>
      `).join('');
      updateGuanyinSummary();
    }

    function toggleOffering(mode, id) {
      if (mode === 'general') {
        if (selectedGeneralIds.has(id)) selectedGeneralIds.delete(id);
        else selectedGeneralIds.add(id);
        renderGeneralOfferings();
      } else if (mode === 'guanyin') {
        if (selectedGuanyinIds.has(id)) selectedGuanyinIds.delete(id);
        else selectedGuanyinIds.add(id);
        renderGuanyinOfferings();
      }
    }

    function getSelectedItemsDetails(mode) {
      const source = mode === 'general' ? GENERAL_OFFERINGS : GUANYIN_OFFERINGS;
      const idSet = mode === 'general' ? selectedGeneralIds : selectedGuanyinIds;
      const result = [];
      source.forEach(cat => {
        cat.items.forEach(item => {
          if (idSet.has(item.id)) result.push(item);
        });
      });
      return result;
    }

    function updateGeneralSummary() {
      const items = getSelectedItemsDetails('general');
      const total = items.reduce((sum, i) => sum + i.price, 0);
      document.getElementById('general-count-badge').textContent = `${items.length} 項`;
      document.getElementById('general-total').textContent = total.toLocaleString();
      const listEl = document.getElementById('general-selected-list');
      if (items.length === 0) {
        listEl.innerHTML = '<span class="text-vermilion">請至少勾選一項祝壽供品</span>';
      } else {
        listEl.innerHTML = items.map(i => `<div class="flex justify-between"><span>• ${i.name}</span><span class="font-medium">$${i.price.toLocaleString()}</span></div>`).join('');
      }
    }

    function updateGuanyinSummary() {
      const items = getSelectedItemsDetails('guanyin');
      const total = items.reduce((sum, i) => sum + i.price, 0);
      document.getElementById('guanyin-count-badge').textContent = `${items.length} 項`;
      document.getElementById('guanyin-total').textContent = total.toLocaleString();
      const listEl = document.getElementById('guanyin-selected-list');
      if (items.length === 0) {
        listEl.innerHTML = '<span class="text-vermilion">請至少勾選一項聖誕祝壽供品</span>';
      } else {
        listEl.innerHTML = items.map(i => `<div class="flex justify-between"><span>• ${i.name}</span><span class="font-medium">$${i.price.toLocaleString()}</span></div>`).join('');
      }
    }

    function renderDouLampOptions() {
      const container = document.getElementById('doulamp-options-container');
      container.innerHTML = DOULAMP_TIERS.map(tier => {
        const isSelected = selectedDouId === tier.id;
        return `
          <div onclick="selectDouTier('${tier.id}')" class="p-4 rounded-2xl border-2 transition-all cursor-pointer flex flex-col justify-between ${isSelected ? 'border-plum bg-white shadow-md ring-2 ring-gold/40' : 'border-parchment-border bg-white/80 hover:border-gold'}">
            <div>
              <div class="flex items-center justify-between mb-1.5">
                <span class="px-2 py-0.5 rounded bg-gold/20 text-gold-dark text-xs font-bold">${tier.tag}</span>
                <span class="w-5 h-5 rounded-full flex items-center justify-center text-xs ${isSelected ? 'bg-plum text-gold-light font-bold' : 'border border-gray-300'}">
                  ${isSelected ? '●' : ''}
                </span>
              </div>
              <h4 class="font-serif-tc text-lg font-bold text-plum-dark">${tier.name}</h4>
              <p class="text-xs text-ink-muted mt-1.5 leading-relaxed">${tier.desc}</p>
            </div>
            <div class="mt-3 pt-2.5 border-t border-parchment-border flex items-baseline justify-between">
              <span class="font-serif-tc text-lg font-bold text-vermilion">NT$ ${tier.price.toLocaleString()}</span>
              <span class="text-xs text-ink-muted">/ 全年</span>
            </div>
          </div>
        `;
      }).join('');

      const activeTier = DOULAMP_TIERS.find(t => t.id === selectedDouId);
      if (activeTier) {
        document.getElementById('dou-selected-name').textContent = activeTier.name;
        document.getElementById('dou-total').textContent = activeTier.price.toLocaleString();
      }
    }

    function selectDouTier(id) {
      selectedDouId = id;
      renderDouLampOptions();
    }

    function renderPuduPackages() {
      const container = document.getElementById('pudu-packages-container');
      container.innerHTML = PUDU_PACKAGES.map(pkg => {
        const isSelected = selectedPuduId === pkg.id;
        return `
          <div onclick="selectPuduPackage('${pkg.id}')" class="p-4 sm:p-5 rounded-2xl border-2 transition-all cursor-pointer ${isSelected ? 'border-plum bg-white shadow-md' : 'border-parchment-border bg-white/80 hover:border-gold'}">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div class="flex flex-wrap items-center gap-2">
                <span class="w-5 h-5 rounded-full flex items-center justify-center text-xs shrink-0 ${isSelected ? 'bg-plum text-gold-light font-bold' : 'border border-gray-300'}">${isSelected ? '●' : ''}</span>
                <h4 class="font-serif-tc text-base sm:text-lg font-bold text-plum-dark">${pkg.name}</h4>
                <span class="px-2 py-0.5 rounded bg-vermilion/10 text-vermilion text-xs font-bold">${pkg.badge}</span>
              </div>
              <span class="font-serif-tc text-lg font-bold text-vermilion">NT$ ${pkg.price.toLocaleString()} <span class="text-xs text-ink-muted font-normal">/ 份</span></span>
            </div>
            <p class="text-xs sm:text-sm text-ink-muted mt-2 pl-7 leading-relaxed">${pkg.desc}</p>
          </div>
        `;
      }).join('');
      updatePuduSummary();
    }

    function selectPuduPackage(id) {
      selectedPuduId = id;
      renderPuduPackages();
    }

    function adjustPuduQty(delta) {
      puduQty = Math.max(1, Math.min(20, puduQty + delta));
      document.getElementById('pudu-qty-display').textContent = puduQty;
      updatePuduSummary();
    }

    function updatePuduSummary() {
      const pkg = PUDU_PACKAGES.find(p => p.id === selectedPuduId);
      if (!pkg) return;
      document.getElementById('pudu-selected-title').textContent = pkg.name;
      document.getElementById('pudu-summary-qty').textContent = puduQty;
      document.getElementById('pudu-total').textContent = (pkg.price * puduQty).toLocaleString();
    }

    // -------------------- 5. TAB SWITCHING --------------------
    function switchRegTab(tabKey) {
      const tabs = ['general', 'doulamp', 'guanyin', 'pudu'];
      tabs.forEach(t => {
        const panel = document.getElementById(`panel-${t}`);
        const btn = document.getElementById(`tab-btn-${t}`);
        if (t === tabKey) {
          panel.classList.remove('hidden');
          btn.className = 'reg-tab-btn p-3.5 sm:p-4 rounded-2xl border-2 text-left transition-all cursor-pointer bg-parchment text-plum-dark border-gold-light shadow-xl';
        } else {
          panel.classList.add('hidden');
          btn.className = 'reg-tab-btn p-3.5 sm:p-4 rounded-2xl border-2 text-left transition-all cursor-pointer bg-plum/60 text-parchment border-gold/35 hover:border-gold';
        }
      });
    }

    // -------------------- 6. FORM SUBMISSION & RECEIPT MODAL --------------------
    function handleFormSubmit(event, mode) {
      event.preventDefault();

      const now = new Date();
      const regId = `CY-${now.getFullYear()}${String(now.getMonth() + 1).padStart(2, '0')}${String(now.getDate()).padStart(2, '0')}-${Math.floor(100 + Math.random() * 900)}`;
      const dateStr = `${now.getFullYear()}/${String(now.getMonth() + 1).padStart(2, '0')}/${String(now.getDate()).padStart(2, '0')} ${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;

      let record = null;

      if (mode === 'general') {
        const items = getSelectedItemsDetails('general');
        if (items.length === 0) {
          showToast('請至少勾選一項祝壽供品再送出登記');
          return;
        }
        const deity = document.getElementById('gen-deity').value;
        const donor = document.getElementById('gen-name').value.trim();
        const phone = document.getElementById('gen-phone').value.trim();
        const address = document.getElementById('gen-address').value.trim();
        const wish = document.getElementById('gen-wish').value.trim();
        const amount = items.reduce((s, i) => s + i.price, 0);

        record = {
          id: regId,
          type: '神明慶典祝壽',
          deity,
          donor,
          phone,
          address,
          itemsSummary: items.map(i => `${i.name}($${i.price})`).join('、'),
          amount,
          wish,
          timestamp: dateStr
        };
        document.getElementById('form-general').reset();
      } else if (mode === 'doulamp') {
        const tier = DOULAMP_TIERS.find(t => t.id === selectedDouId);
        const donor = document.getElementById('dou-name').value.trim();
        const birth = document.getElementById('dou-birth').value.trim();
        const phone = document.getElementById('dou-phone').value.trim();
        const address = document.getElementById('dou-address').value.trim();
        const wish = document.getElementById('dou-wish').value.trim();

        record = {
          id: regId,
          type: '斗母星君斗燈',
          deity: '斗母星君',
          donor,
          phone,
          address,
          birth,
          itemsSummary: `${tier.name}（年度安奉）`,
          amount: tier.price,
          wish,
          timestamp: dateStr
        };
        document.getElementById('form-doulamp').reset();
      } else if (mode === 'guanyin') {
        const items = getSelectedItemsDetails('guanyin');
        if (items.length === 0) {
          showToast('請至少勾選一項觀音聖誕祝壽供品');
          return;
        }
        const donor = document.getElementById('gy-name').value.trim();
        const redPlaque = document.getElementById('gy-redplaque').checked;
        const phone = document.getElementById('gy-phone').value.trim();
        const address = document.getElementById('gy-address').value.trim();
        const wish = document.getElementById('gy-wish').value.trim();
        const amount = items.reduce((s, i) => s + i.price, 0);

        record = {
          id: regId,
          type: '觀音聖誕祝壽',
          deity: '千手千眼觀世音菩薩（二月十九聖誕）',
          donor,
          phone,
          address,
          itemsSummary: `${items.map(i => `${i.name}($${i.price})`).join('、')}${redPlaque ? '【登錄聖誕紅榜】' : ''}`,
          amount,
          wish,
          timestamp: dateStr
        };
        document.getElementById('form-guanyin').reset();
      } else if (mode === 'pudu') {
        const pkg = PUDU_PACKAGES.find(p => p.id === selectedPuduId);
        const handling = document.querySelector('input[name="pudu-handling"]:checked').value;
        const donor = document.getElementById('pd-name').value.trim();
        const phone = document.getElementById('pd-phone').value.trim();
        const address = document.getElementById('pd-address').value.trim();
        const wish = document.getElementById('pd-wish').value.trim();
        const amount = pkg.price * puduQty;

        record = {
          id: regId,
          type: '七月普渡贊普',
          deity: '慶讚中元普渡大法會',
          donor,
          phone,
          address,
          itemsSummary: `${pkg.name} x ${puduQty}份（${handling}）`,
          amount,
          wish,
          timestamp: dateStr
        };
        document.getElementById('form-pudu').reset();
      }

      if (record) {
        registrations.unshift(record);
        saveRegistrations();
        renderHonorRoll();
        openReceiptModal(record);
        showToast('登記成功！已為您開立電子祈福憑證並登錄芳名錄');
      }
    }

    function openReceiptModal(rec) {
      const body = document.getElementById('receipt-body');
      body.innerHTML = `
        <div class="flex justify-between border-b border-parchment-border pb-2">
          <span class="text-ink-muted">憑證編號</span>
          <span class="font-mono font-bold text-plum">${rec.id}</span>
        </div>
        <div class="flex justify-between border-b border-parchment-border pb-2">
          <span class="text-ink-muted">登記類別</span>
          <span class="font-bold text-vermilion">${rec.type}</span>
        </div>
        ${rec.deity ? `
        <div class="flex justify-between border-b border-parchment-border pb-2">
          <span class="text-ink-muted">恭祝聖神 / 法會</span>
          <span class="font-serif-tc font-bold text-ink">${rec.deity}</span>
        </div>` : ''}
        <div class="flex justify-between border-b border-parchment-border pb-2">
          <span class="text-ink-muted">功德主芳名</span>
          <span class="font-serif-tc font-bold text-lg text-plum-dark">${rec.donor}</span>
        </div>
        ${rec.birth ? `
        <div class="flex justify-between border-b border-parchment-border pb-2">
          <span class="text-ink-muted">斗主生辰</span>
          <span class="text-ink">${rec.birth}</span>
        </div>` : ''}
        <div class="border-b border-parchment-border pb-2">
          <span class="text-ink-muted block mb-1">登記供品 / 項目明細</span>
          <p class="font-medium text-ink bg-white/80 p-2.5 rounded-lg border border-parchment-border">${rec.itemsSummary}</p>
        </div>
        <div class="flex justify-between items-center border-b border-parchment-border pb-2">
          <span class="text-ink-muted">隨喜功德總金額</span>
          <span class="font-serif-tc text-xl font-black text-vermilion">NT$ ${rec.amount.toLocaleString()}</span>
        </div>
        <div>
          <span class="text-ink-muted block mb-1">祈願疏文</span>
          <p class="text-xs text-ink bg-white/80 p-2.5 rounded-lg border border-parchment-border">${rec.wish || '祈求闔家平安吉祥'}</p>
        </div>
        <div class="text-right text-[11px] text-ink-muted pt-1">
          登錄時間：${rec.timestamp}
        </div>
      `;

      lastReceiptText = `【樹林慈雲宮 線上祈福功德憑證】\n憑證編號：${rec.id}\n登記類別：${rec.type}\n功德主芳名：${rec.donor}\n登記明細：${rec.itemsSummary}\n功德金額：NT$ ${rec.amount.toLocaleString()}\n祈願內容：${rec.wish}\n登錄時間：${rec.timestamp}\n主祀：千手千眼觀世音菩薩（民國93年農曆3月19日創立）`;

      const modal = document.getElementById('receipt-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeReceiptModal() {
      const modal = document.getElementById('receipt-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function copyReceiptText() {
      const tempArea = document.createElement('textarea');
      tempArea.value = lastReceiptText;
      document.body.appendChild(tempArea);
      tempArea.select();
      try {
        document.execCommand('copy');
        showToast('已複製電子祈福憑證內容至剪貼簿');
      } catch (err) {
        showToast('複製失敗，請手動截圖保存憑證');
      }
      document.body.removeChild(tempArea);
    }

    // -------------------- 7. HONOR ROLL & LOOKUP MODAL --------------------
    function renderHonorRoll() {
      const grid = document.getElementById('honor-roll-grid');
      if (!grid) return;
      const filtered = currentHonorFilter === 'all'
        ? registrations
        : registrations.filter(r => r.type === currentHonorFilter);

      grid.innerHTML = filtered.slice(0, 12).map(item => `
        <div class="rounded-2xl bg-gradient-to-b from-[#9E241D] to-[#781813] text-parchment p-4 border-2 border-gold shadow-lg relative overflow-hidden">
          <div class="flex items-center justify-between text-[11px] text-gold-light border-b border-gold/30 pb-2 mb-2.5">
            <span class="px-2 py-0.5 rounded bg-plum-dark/80 border border-gold/40">${item.type}</span>
            <span>${item.timestamp}</span>
          </div>
          <div class="flex items-baseline justify-between gap-2">
            <h4 class="font-serif-tc text-lg font-bold text-gold-light tracking-wider">${item.donor}</h4>
            <span class="font-serif-tc text-sm font-bold text-white">NT$ ${item.amount.toLocaleString()}</span>
          </div>
          <p class="text-xs text-parchment/90 mt-2 line-clamp-2 leading-relaxed">${item.itemsSummary}</p>
          <p class="text-[11px] text-gold-light/80 mt-2 italic truncate">「${item.wish}」</p>
        </div>
      `).join('');
    }

    function filterHonorRoll(type) {
      currentHonorFilter = type;
      document.querySelectorAll('.honor-btn').forEach(btn => {
        if (btn.dataset.honor === type) {
          btn.className = 'honor-btn active px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold bg-vermilion text-white shadow cursor-pointer';
        } else {
          btn.className = 'honor-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium bg-white text-ink border border-parchment-border hover:bg-vermilion/10 cursor-pointer';
        }
      });
      renderHonorRoll();
    }

    function openHonorModal() {
      renderLookupModalList();
      const modal = document.getElementById('honor-lookup-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeHonorModal() {
      const modal = document.getElementById('honor-lookup-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function renderLookupModalList() {
      const container = document.getElementById('lookup-list-container');
      const kw = (document.getElementById('lookup-search-input')?.value || '').trim().toLowerCase();
      const matched = registrations.filter(r =>
        !kw ||
        r.donor.toLowerCase().includes(kw) ||
        r.id.toLowerCase().includes(kw) ||
        r.type.toLowerCase().includes(kw) ||
        r.itemsSummary.toLowerCase().includes(kw)
      );

      if (matched.length === 0) {
        container.innerHTML = `<div class="text-center py-8 text-sm text-ink-muted">查無相符的登記紀錄</div>`;
        return;
      }

      container.innerHTML = matched.map(r => `
        <div class="p-4 rounded-xl bg-white border border-parchment-border flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div>
            <div class="flex flex-wrap items-center gap-2">
              <span class="px-2 py-0.5 rounded bg-plum text-gold-light text-xs font-bold">${r.type}</span>
              <span class="font-mono text-xs text-ink-muted">${r.id}</span>
              <span class="text-xs text-ink-muted">・${r.timestamp}</span>
            </div>
            <h4 class="font-serif-tc font-bold text-base text-plum-dark mt-1">${r.donor} <span class="text-sm font-normal text-vermilion ml-2">NT$ ${r.amount.toLocaleString()}</span></h4>
            <p class="text-xs text-ink-muted mt-1">${r.itemsSummary}</p>
          </div>
          <button onclick='openReceiptModal(${JSON.stringify(r).replace(/'/g, "&apos;")})' class="self-start sm:self-center px-3.5 py-2 rounded-lg bg-parchment hover:bg-gold/30 text-plum-dark text-xs font-bold border border-parchment-border shrink-0 cursor-pointer">
            檢視憑證
          </button>
        </div>
      `).join('');
    }

    // -------------------- 8. MOBILE MENU & TOAST --------------------
    document.getElementById('mobile-menu-btn').addEventListener('click', () => {
      document.getElementById('mobile-menu').classList.toggle('hidden');
    });

    function closeMobileMenu() {
      document.getElementById('mobile-menu').classList.add('hidden');
    }

    let toastTimer = null;
    function showToast(msg) {
      const box = document.getElementById('toast-box');
      document.getElementById('toast-message').textContent = msg;
      box.classList.remove('hidden');
      box.classList.add('flex');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('hidden');
        box.classList.remove('flex');
      }, 3600);
    }

    // -------------------- 9. INITIALIZATION --------------------
    window.addEventListener('DOMContentLoaded', () => {
      loadSacredPhotos();
      selectHeroSacredPhoto(0);
      renderHeritageShrineGallery();
      loadCustomFestivals();
      loadRegistrations();
      renderChronicles();
      renderFestivals();
      renderGeneralOfferings();
      renderDouLampOptions();
      renderGuanyinOfferings();
      renderPuduPackages();
      renderHonorRoll();
    });
  </script>
</body>
</html>

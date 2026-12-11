```html
<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WSN | PT Warnido Samudra Niaga - Perdagangan &amp; Logistik Maritim</title>

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Google Fonts: Outfit & Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@500;600;700;800;900&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">

    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                        display: ['"Outfit"', 'sans-serif'],
                    },
                    colors: {
                        navy: {
                            950: '#06101F',
                            900: '#0A192F',
                            800: '#0F294A',
                            700: '#1D3557',
                        },
                        ocean: {
                            400: '#00D2FF',
                            500: '#00B4D8',
                            600: '#0077B6',
                        },
                        gold: {
                            300: '#F3D06B',
                            400: '#FBBF24',
                            500: '#D4AF37',
                            600: '#B48E24',
                        }
                    }
                }
            }
        };
    </script>

    <style>
        /* =====================================================================
           ANIMASI SINEMATIK SPLASH SCREEN & EFEK MARITIM
           ===================================================================== */
        @keyframes sonarPulse {
            0% {
                transform: translate(-50%, -50%) scale(0.35);
                opacity: 0.75;
            }
            100% {
                transform: translate(-50%, -50%) scale(2.4);
                opacity: 0;
            }
        }

        @keyframes floatParticle {
            0%, 100% {
                transform: translateY(0) translateX(0) scale(1);
                opacity: 0.25;
            }
            50% {
                transform: translateY(-28px) translateX(12px) scale(1.25);
                opacity: 0.85;
            }
        }

        @keyframes compassSpinSlow {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        @keyframes drawStroke {
            0% {
                stroke-dashoffset: 360;
                opacity: 0;
            }
            15% {
                opacity: 1;
            }
            100% {
                stroke-dashoffset: 0;
                opacity: 1;
            }
        }

        @keyframes emblemEntrance {
            0% {
                opacity: 0;
                transform: scale(0.65) translateY(15px);
                filter: drop-shadow(0 0 0px rgba(0, 210, 255, 0));
            }
            100% {
                opacity: 1;
                transform: scale(1) translateY(0);
                filter: drop-shadow(0 0 22px rgba(0, 210, 255, 0.45));
            }
        }

        @keyframes letter3DFlip {
            0% {
                opacity: 0;
                transform: perspective(600px) rotateY(-75deg) translateY(30px) scale(0.75);
                filter: blur(8px);
            }
            70% {
                opacity: 1;
                transform: perspective(600px) rotateY(8deg) translateY(-3px) scale(1.03);
                filter: blur(0px);
            }
            100% {
                opacity: 1;
                transform: perspective(600px) rotateY(0deg) translateY(0) scale(1);
                filter: blur(0px);
            }
        }

        @keyframes metallicShimmer {
            0% {
                background-position: -200% center;
            }
            100% {
                background-position: 200% center;
            }
        }

        @keyframes centerLineSplit {
            0% {
                transform: scaleX(0);
                opacity: 0;
            }
            100% {
                transform: scaleX(1);
                opacity: 1;
            }
        }

        @keyframes ptNameTracking {
            0% {
                opacity: 0;
                letter-spacing: 0.55em;
                transform: translateY(14px);
                filter: blur(6px);
            }
            100% {
                opacity: 1;
                letter-spacing: 0.24em;
                transform: translateY(0);
                filter: blur(0px);
            }
        }

        @keyframes subtitleReveal {
            0% {
                opacity: 0;
                transform: translateY(10px);
            }
            100% {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes floatSlow {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }

        @keyframes signalGlitch {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-2px); }
            50% { transform: translateX(2px); }
            75% { transform: translateX(-1px); }
        }

        .sonar-ring {
            position: absolute;
            top: 50%;
            left: 50%;
            width: 340px;
            height: 340px;
            border-radius: 9999px;
            border: 1px solid rgba(0, 210, 255, 0.28);
            box-shadow: inset 0 0 25px rgba(212, 175, 55, 0.12);
            pointer-events: none;
            animation: sonarPulse 4.2s cubic-bezier(0.16, 1, 0.3, 1) infinite;
        }

        .splash-emblem-box {
            opacity: 0;
            animation: emblemEntrance 0.9s cubic-bezier(0.16, 1, 0.3, 1) 0.15s forwards;
        }

        .splash-compass-ring {
            transform-origin: 50px 50px;
            animation: compassSpinSlow 24s linear infinite;
        }

        .splash-svg-path {
            stroke-dasharray: 360;
            stroke-dashoffset: 360;
            animation: drawStroke 1.25s cubic-bezier(0.22, 1, 0.36, 1) 0.25s forwards;
        }

        .wsn-char {
            display: inline-block;
            opacity: 0;
            background: linear-gradient(
                110deg,
                #ffffff 15%,
                #f3d06b 35%,
                #ffffff 50%,
                #00d2ff 68%,
                #ffffff 85%
            );
            background-size: 220% auto;
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            text-shadow: 0 10px 30px rgba(0, 210, 255, 0.25);
        }

        .wsn-char-1 {
            animation: letter3DFlip 0.85s cubic-bezier(0.16, 1, 0.3, 1) 0.55s forwards,
                       metallicShimmer 3.2s linear 1.2s infinite;
        }
        .wsn-char-2 {
            animation: letter3DFlip 0.85s cubic-bezier(0.16, 1, 0.3, 1) 0.72s forwards,
                       metallicShimmer 3.2s linear 1.35s infinite;
        }
        .wsn-char-3 {
            animation: letter3DFlip 0.85s cubic-bezier(0.16, 1, 0.3, 1) 0.89s forwards,
                       metallicShimmer 3.2s linear 1.5s infinite;
        }

        .splash-divider {
            transform-origin: center;
            transform: scaleX(0);
            opacity: 0;
            animation: centerLineSplit 0.95s cubic-bezier(0.22, 1, 0.36, 1) 1.15s forwards;
        }

        .splash-company-name {
            opacity: 0;
            animation: ptNameTracking 1.05s cubic-bezier(0.16, 1, 0.3, 1) 1.35s forwards;
        }

        .splash-badge {
            opacity: 0;
            animation: subtitleReveal 0.8s ease-out 1.75s forwards;
        }

        .signal-lagging {
            animation: signalGlitch 0.28s ease-in-out infinite;
        }

        #splash-screen {
            transition: transform 0.95s cubic-bezier(0.77, 0, 0.175, 1), opacity 0.75s ease, filter 0.75s ease;
        }

        #splash-screen.splash-hidden {
            transform: translateY(-100%) scale(1.04);
            opacity: 0;
            pointer-events: none;
        }

        .bg-maritime-grid {
            background-image:
                linear-gradient(to right, rgba(0, 210, 255, 0.06) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(0, 210, 255, 0.06) 1px, transparent 1px);
            background-size: 48px 48px;
        }

        .float-card {
            animation: floatSlow 5s ease-in-out infinite;
        }

        /* =====================================================================
           SISTEM TAMPILAN 1 LAYAR = 1 FITUR KHUSUS (PAGE VIEW SWITCHING)
           ===================================================================== */
        @keyframes pageFadeIn {
            0% {
                opacity: 0;
                transform: translateY(14px);
            }
            100% {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .page-view {
            display: none;
        }

        .page-view.active-view {
            display: flex;
            animation: pageFadeIn 0.45s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        .nav-link.active-nav {
            color: #ffffff;
            background: rgba(0, 180, 216, 0.14);
            border-color: rgba(0, 210, 255, 0.35);
        }

        .mobile-nav-link.active-nav {
            color: #ffffff;
            background: rgba(0, 180, 216, 0.18);
            border-left: 3px solid #FBBF24;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased overflow-x-hidden selection:bg-ocean-500 selection:text-white flex flex-col min-h-screen">

    <!-- =====================================================================
         1. SPLASH SCREEN ANIMASI LOGO WSN + EFEK SINYAL LAG MARITIM
         ===================================================================== -->
    <div id="splash-screen" class="fixed inset-0 z-[100] bg-navy-950 flex flex-col items-center justify-center px-6 overflow-hidden">
        <!-- Background Ambient Glow, Grid & Radar Sonar -->
        <div class="absolute inset-0 bg-maritime-grid opacity-70"></div>
        <div class="absolute inset-0 bg-[radial-gradient(circle_at_center,rgba(15,41,74,0.65)_0%,rgba(6,16,31,0.98)_75%)]"></div>

        <!-- Sonar Waves from Center -->
        <div class="sonar-ring" style="animation-delay: 0s;"></div>
        <div class="sonar-ring" style="animation-delay: 1.4s;"></div>
        <div class="sonar-ring" style="animation-delay: 2.8s;"></div>

        <!-- Floating Gold & Cyan Maritime Particles -->
        <div class="absolute inset-0 pointer-events-none overflow-hidden">
            <span class="absolute top-[22%] left-[18%] w-1.5 h-1.5 rounded-full bg-gold-300 shadow-[0_0_10px_#F3D06B]" style="animation: floatParticle 4.5s ease-in-out infinite;"></span>
            <span class="absolute top-[68%] left-[24%] w-2 h-2 rounded-full bg-ocean-400 shadow-[0_0_12px_#00D2FF]" style="animation: floatParticle 5.2s ease-in-out 0.8s infinite;"></span>
            <span class="absolute top-[28%] right-[20%] w-2 h-2 rounded-full bg-gold-500 shadow-[0_0_12px_#D4AF37]" style="animation: floatParticle 4.8s ease-in-out 1.2s infinite;"></span>
            <span class="absolute bottom-[25%] right-[26%] w-1.5 h-1.5 rounded-full bg-ocean-400 shadow-[0_0_10px_#00D2FF]" style="animation: floatParticle 5.6s ease-in-out 0.4s infinite;"></span>
            <span class="absolute top-[45%] left-[12%] w-1 h-1 rounded-full bg-white/70" style="animation: floatParticle 3.9s ease-in-out 1.6s infinite;"></span>
            <span class="absolute top-[52%] right-[14%] w-1.5 h-1.5 rounded-full bg-gold-300/80" style="animation: floatParticle 4.2s ease-in-out 2s infinite;"></span>
        </div>

        <!-- Corner HUD Coordinates Accent -->
        <div class="hidden sm:flex absolute top-7 left-8 items-center gap-2 text-[10px] font-mono tracking-[0.25em] text-ocean-400/60 uppercase">
            <span id="hud-beacon" class="w-1.5 h-1.5 rounded-full bg-ocean-400 animate-ping"></span>
            <span>SAT-LINK // 06°10'S 106°49'E</span>
        </div>
        <div class="hidden sm:block absolute top-7 right-8 text-[10px] font-mono tracking-[0.25em] text-gold-300/60 uppercase">
            MARITIME &amp; GLOBAL TRADE
        </div>

        <!-- Center Logo Container -->
        <div class="relative z-10 flex flex-col items-center text-center max-w-2xl w-full">

            <!-- Custom Geometric Emblem SVG -->
            <div class="splash-emblem-box mb-6 relative p-4 sm:p-5 rounded-3xl bg-gradient-to-b from-navy-800/90 to-navy-950/95 border border-ocean-400/35 shadow-[0_0_50px_rgba(0,210,255,0.2)]">
                <span class="absolute -top-1 -left-1 w-3 h-3 border-t-2 border-l-2 border-gold-400 rounded-tl-md"></span>
                <span class="absolute -top-1 -right-1 w-3 h-3 border-t-2 border-r-2 border-gold-400 rounded-tr-md"></span>
                <span class="absolute -bottom-1 -left-1 w-3 h-3 border-b-2 border-l-2 border-gold-400 rounded-bl-md"></span>
                <span class="absolute -bottom-1 -right-1 w-3 h-3 border-b-2 border-r-2 border-gold-400 rounded-br-md"></span>

                <svg class="w-20 h-20 sm:w-24 sm:h-24" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <circle class="splash-compass-ring" cx="50" cy="50" r="44" stroke="rgba(212, 175, 55, 0.35)" stroke-width="1" stroke-dasharray="4 4"/>
                    <path class="splash-svg-path" d="M50 7L87 28.5V71.5L50 93L13 71.5V28.5L50 7Z" stroke="#00D2FF" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
                    <path class="splash-svg-path" style="animation-delay: 0.35s;" d="M50 15L80 32.5V67.5L50 85L20 67.5V32.5L50 15Z" stroke="rgba(243, 208, 107, 0.4)" stroke-width="1.2" stroke-linejoin="round"/>
                    <path class="splash-svg-path" style="animation-delay: 0.45s;" d="M25 45L37 64L50 41L63 64L75 45" stroke="#F3D06B" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round"/>
                    <path class="splash-svg-path" style="animation-delay: 0.6s;" d="M27 73C35 69.5 43 76 50 73C57 70 65 76 73 73" stroke="#00D2FF" stroke-width="3" stroke-linecap="round"/>
                </svg>
            </div>

            <!-- Singkatan Utama: W S N -->
            <div class="font-display text-6xl sm:text-8xl font-black tracking-[0.16em] pl-[0.16em] leading-none select-none flex items-center justify-center gap-1 sm:gap-2">
                <span class="wsn-char wsn-char-1">W</span>
                <span class="wsn-char wsn-char-2">S</span>
                <span class="wsn-char wsn-char-3">N</span>
            </div>

            <!-- Garis Pemisah Emas -->
            <div class="w-72 sm:w-96 my-5 flex items-center justify-center relative">
                <div class="splash-divider w-full h-[2px] bg-gradient-to-r from-transparent via-gold-300 to-transparent rounded-full shadow-[0_0_15px_rgba(243,208,107,0.8)]"></div>
                <div class="splash-divider absolute w-2 h-2 rotate-45 bg-gold-300 shadow-[0_0_12px_#F3D06B]"></div>
            </div>

            <!-- Nama Lengkap PT tepat di bawah WSN -->
            <p class="splash-company-name font-display text-sm sm:text-xl md:text-2xl font-extrabold text-white uppercase drop-shadow-[0_2px_12px_rgba(0,210,255,0.35)]">
                PT WARNIDO SAMUDRA NIAGA
            </p>

            <!-- Tagline Singkat -->
            <span class="splash-badge mt-3.5 px-4 py-1.5 rounded-full bg-white/5 border border-white/10 text-[11px] sm:text-xs text-ocean-400 font-semibold tracking-[0.18em] uppercase">
                Perdagangan Global &bull; Logistik Maritim &bull; Rantai Pasok
            </span>

            <!-- Loader Persentase (1% - 100%) + Indikator Sinyal / Lag Maritim -->
            <div id="splash-loader-box" class="mt-8 w-72 sm:w-80 flex flex-col items-center gap-2">
                <div class="w-full flex items-center justify-between text-[11px] font-mono tracking-wider uppercase">
                    <span id="splash-status-label" class="text-slate-300 truncate pr-2">Memuat Sistem Korporasi</span>
                    <span id="splash-percent" class="text-gold-300 font-bold shrink-0">1%</span>
                </div>

                <div class="w-full h-2 bg-navy-800/95 rounded-full overflow-hidden p-[1px] border border-white/10">
                    <div id="splash-progress" class="h-full rounded-full bg-gradient-to-r from-ocean-500 via-ocean-400 to-gold-300 shadow-[0_0_12px_rgba(0,210,255,0.8)] transition-all duration-150 ease-out" style="width: 1%;"></div>
                </div>

                <!-- Baris Status Koneksi & Sinyal Maritim -->
                <div class="w-full flex items-center justify-between text-[10px] font-mono text-slate-400 mt-0.5">
                    <span id="splash-signal-text" class="flex items-center gap-1.5 text-ocean-400">
                        <i id="splash-signal-icon" class="fa-solid fa-wifi"></i>
                        <span>Menghubungkan jalur satelit...</span>
                    </span>
                    <span id="splash-latency-text" class="text-slate-400">PING --ms</span>
                </div>
            </div>
        </div>
    </div>

    <!-- =====================================================================
         2. NAVBAR (STICKY GLASSMORPHISM - TAB SWITCHER)
         ===================================================================== -->
    <header id="navbar" class="fixed top-0 left-0 right-0 z-50 transition-all duration-300 bg-navy-950/90 backdrop-blur-md border-b border-white/10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">

                <!-- Brand Logo: WSN + PT WARNIDO SAMUDRA NIAGA -->
                <button type="button" onclick="switchView('beranda')" class="flex items-center gap-3 group text-left focus:outline-none">
                    <div class="w-11 h-11 rounded-xl bg-gradient-to-br from-navy-800 to-navy-900 border border-ocean-500/40 flex items-center justify-center shadow-lg group-hover:border-gold-400 transition-colors">
                        <svg class="w-6 h-6" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <path d="M50 6L88 28V72L50 94L12 72V28L50 6Z" stroke="#00B4D8" stroke-width="5" stroke-linejoin="round"/>
                            <path d="M24 44L36 64L50 42L64 64L76 44" stroke="#F59E0B" stroke-width="6" stroke-linecap="round" stroke-linejoin="round"/>
                        </svg>
                    </div>
                    <div class="flex flex-col">
                        <span class="font-display text-2xl font-extrabold text-white tracking-wider leading-none group-hover:text-gold-400 transition-colors">
                            WSN
                        </span>
                        <span class="text-[10px] sm:text-[11px] font-bold tracking-[0.14em] text-ocean-400 uppercase mt-1 leading-none">
                            PT WARNIDO SAMUDRA NIAGA
                        </span>
                    </div>
                </button>

                <!-- Desktop Navigation -->
                <nav class="hidden lg:flex items-center gap-2 text-sm font-medium text-slate-300">
                    <button type="button" data-target="beranda" onclick="switchView('beranda')" class="nav-link active-nav px-4 py-2 rounded-xl border border-transparent hover:text-white hover:bg-white/5 transition-all">Beranda</button>
                    <button type="button" data-target="tentang" onclick="switchView('tentang')" class="nav-link px-4 py-2 rounded-xl border border-transparent hover:text-white hover:bg-white/5 transition-all">Tentang Kami</button>
                    <button type="button" data-target="layanan" onclick="switchView('layanan')" class="nav-link px-4 py-2 rounded-xl border border-transparent hover:text-white hover:bg-white/5 transition-all">Layanan</button>
                    <button type="button" data-target="keunggulan" onclick="switchView('keunggulan')" class="nav-link px-4 py-2 rounded-xl border border-transparent hover:text-white hover:bg-white/5 transition-all">Keunggulan</button>
                    <button type="button" data-target="kontak" onclick="switchView('kontak')" class="nav-link px-4 py-2 rounded-xl border border-transparent hover:text-white hover:bg-white/5 transition-all">Kontak</button>
                </nav>

                <!-- Action Button -->
                <div class="hidden sm:flex items-center gap-3">
                    <button type="button" onclick="switchView('kontak')" class="px-5 py-2.5 rounded-xl bg-gradient-to-r from-ocean-500 to-ocean-600 hover:from-ocean-400 hover:to-ocean-500 text-white font-semibold text-sm shadow-lg shadow-ocean-500/25 transition-all transform hover:-translate-y-0.5">
                        Hubungi Kami
                    </button>
                </div>

                <!-- Mobile Menu Button -->
                <button id="mobile-menu-btn" type="button" aria-label="Buka Menu" class="lg:hidden p-2.5 rounded-xl text-slate-200 hover:bg-white/10 transition-colors">
                    <i class="fa-solid fa-bars text-xl"></i>
                </button>
            </div>
        </div>

        <!-- Mobile Dropdown Navigation -->
        <div id="mobile-menu" class="hidden lg:hidden bg-navy-900 border-b border-white/10 px-4 pt-3 pb-6 space-y-1.5">
            <button type="button" data-target="beranda" onclick="switchView('beranda')" class="mobile-nav-link active-nav w-full text-left block px-4 py-3 rounded-xl text-slate-200 hover:bg-white/5 font-medium transition-all">Beranda</button>
            <button type="button" data-target="tentang" onclick="switchView('tentang')" class="mobile-nav-link w-full text-left block px-4 py-3 rounded-xl text-slate-200 hover:bg-white/5 font-medium transition-all">Tentang Kami</button>
            <button type="button" data-target="layanan" onclick="switchView('layanan')" class="mobile-nav-link w-full text-left block px-4 py-3 rounded-xl text-slate-200 hover:bg-white/5 font-medium transition-all">Layanan</button>
            <button type="button" data-target="keunggulan" onclick="switchView('keunggulan')" class="mobile-nav-link w-full text-left block px-4 py-3 rounded-xl text-slate-200 hover:bg-white/5 font-medium transition-all">Keunggulan</button>
            <button type="button" data-target="kontak" onclick="switchView('kontak')" class="mobile-nav-link w-full text-left block px-4 py-3 rounded-xl text-slate-200 hover:bg-white/5 font-medium transition-all">Kontak</button>
            <div class="pt-3 px-1">
                <button type="button" onclick="switchView('kontak')" class="block w-full py-3 px-4 rounded-xl bg-ocean-500 text-white text-sm font-semibold text-center shadow-lg">
                    Hubungi Kami
                </button>
            </div>
        </div>
    </header>

    <!-- =====================================================================
         MAIN CONTAINER: 1 LAYAR = 1 FITUR KHUSUS
         ===================================================================== -->
    <main class="flex-1 flex flex-col">

        <!-- VIEW 1: BERANDA -->
        <section id="view-beranda" class="page-view active-view flex-1 min-h-[calc(100vh-5rem)] bg-navy-950 text-white pt-24 pb-12 items-center relative overflow-hidden">
            <div class="absolute inset-0 bg-maritime-grid"></div>
            <div class="absolute top-1/4 -left-32 w-[500px] h-[500px] bg-ocean-600/20 rounded-full blur-[120px] pointer-events-none"></div>
            <div class="absolute bottom-10 right-0 w-[450px] h-[450px] bg-gold-500/10 rounded-full blur-[110px] pointer-events-none"></div>

            <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 w-full my-auto">
                <div class="grid lg:grid-cols-12 gap-12 items-center">
                    <div class="lg:col-span-7 space-y-6">
                        <div class="inline-flex items-center gap-2.5 px-4 py-2 rounded-full bg-navy-900/90 border border-ocean-500/30 text-ocean-400 text-xs sm:text-sm font-semibold tracking-wide">
                            <span class="w-2 h-2 rounded-full bg-gold-400 animate-ping"></span>
                            <span>MITRA STRATEGIS PERDAGANGAN &amp; MARITIM INDONESIA</span>
                        </div>

                        <h1 class="font-display text-4xl sm:text-5xl lg:text-6xl font-extrabold leading-[1.15] tracking-tight">
                            Menghubungkan Peluang Niaga Lintas <span class="text-transparent bg-clip-text bg-gradient-to-r from-ocean-400 via-cyan-300 to-gold-400">Samudra &amp; Nusantara</span>
                        </h1>

                        <p class="text-slate-300 text-base sm:text-lg leading-relaxed max-w-2xl">
                            <strong class="text-white">PT Warnido Samudra Niaga (WSN)</strong> hadir sebagai solusi terpercaya dalam perdagangan ekspor-impor, logistik &amp; pengiriman maritim, kepabeanan, serta distribusi pergudangan yang efisien, aman, dan tepat waktu.
                        </p>

                        <div class="pt-2 flex flex-col sm:flex-row gap-4">
                            <button type="button" onclick="switchView('layanan')" class="px-7 py-4 rounded-xl bg-gradient-to-r from-gold-500 to-gold-600 hover:from-gold-400 hover:to-gold-500 text-navy-950 font-bold text-sm sm:text-base shadow-xl shadow-gold-500/20 transition-all transform hover:-translate-y-0.5 text-center flex items-center justify-center gap-2">
                                <span>Jelajahi Layanan</span>
                                <i class="fa-solid fa-arrow-right"></i>
                            </button>
                            <button type="button" onclick="switchView('kontak')" class="px-7 py-4 rounded-xl bg-white/5 hover:bg-white/10 border border-white/15 text-white font-semibold text-sm sm:text-base transition-all text-center flex items-center justify-center gap-2">
                                <i class="fa-brands fa-whatsapp text-emerald-400 text-lg"></i>
                                <span>Hubungi Kami</span>
                            </button>
                        </div>

                        <div class="pt-6 grid grid-cols-3 gap-4 border-t border-white/10 max-w-lg">
                            <div>
                                <p class="font-display text-2xl sm:text-3xl font-extrabold text-white">100%</p>
                                <p class="text-xs text-slate-400 mt-0.5">Legalitas &amp; Kepatuhan</p>
                            </div>
                            <div>
                                <p class="font-display text-2xl sm:text-3xl font-extrabold text-ocean-400">34+</p>
                                <p class="text-xs text-slate-400 mt-0.5">Jangkauan Pelabuhan</p>
                            </div>
                            <div>
                                <p class="font-display text-2xl sm:text-3xl font-extrabold text-gold-400">24/7</p>
                                <p class="text-xs text-slate-400 mt-0.5">Monitoring Operasional</p>
                            </div>
                        </div>
                    </div>

                    <div class="lg:col-span-5">
                        <div class="relative float-card">
                            <div class="rounded-3xl bg-gradient-to-br from-navy-800/90 to-navy-900/95 border border-ocean-500/30 p-7 sm:p-8 shadow-2xl backdrop-blur-xl">
                                <div class="flex items-center justify-between pb-6 border-b border-white/10">
                                    <div class="flex items-center gap-3.5">
                                        <div class="w-12 h-12 rounded-2xl bg-ocean-500/15 border border-ocean-400/30 flex items-center justify-center text-ocean-400 text-xl font-display font-black">
                                            WSN
                                        </div>
                                        <div>
                                            <h2 class="font-display font-bold text-white text-base tracking-wide">PT WARNIDO SAMUDRA NIAGA</h2>
                                            <p class="text-xs text-slate-400">Trading &bull; Maritime Logistics &bull; Supply Chain</p>
                                        </div>
                                    </div>
                                    <span class="px-3 py-1 rounded-full bg-emerald-500/15 text-emerald-400 text-xs font-semibold border border-emerald-500/30">
                                        Terverifikasi
                                    </span>
                                </div>

                                <div class="py-6 space-y-4">
                                    <div onclick="switchView('layanan')" class="cursor-pointer p-4 rounded-2xl bg-navy-950/70 hover:bg-navy-950 border border-white/5 hover:border-ocean-500/40 flex items-start gap-4 transition-all">
                                        <div class="w-10 h-10 rounded-xl bg-ocean-500/20 text-ocean-400 flex items-center justify-center shrink-0 mt-0.5">
                                            <i class="fa-solid fa-ship"></i>
                                        </div>
                                        <div>
                                            <h3 class="font-semibold text-white text-sm">Logistik &amp; Pengiriman Maritim</h3>
                                            <p class="text-xs text-slate-400 mt-1 leading-relaxed">Pengiriman kargo laut antar-pulau dan jalur pelayaran internasional terjadwal.</p>
                                        </div>
                                    </div>

                                    <div onclick="switchView('layanan')" class="cursor-pointer p-4 rounded-2xl bg-navy-950/70 hover:bg-navy-950 border border-white/5 hover:border-gold-500/40 flex items-start gap-4 transition-all">
                                        <div class="w-10 h-10 rounded-xl bg-gold-500/20 text-gold-400 flex items-center justify-center shrink-0 mt-0.5">
                                            <i class="fa-solid fa-globe"></i>
                                        </div>
                                        <div>
                                            <h3 class="font-semibold text-white text-sm">Perdagangan Ekspor-Impor</h3>
                                            <p class="text-xs text-slate-400 mt-1 leading-relaxed">Suplai komoditas unggulan, bahan baku industri, dan transaksi lintas negara.</p>
                                        </div>
                                    </div>
                                </div>

                                <div class="pt-4 border-t border-white/10 flex items-center justify-between text-xs text-slate-400">
                                    <button type="button" onclick="switchView('tentang')" class="hover:text-white flex items-center gap-2 transition-colors">
                                        <i class="fa-solid fa-compass text-gold-400"></i>
                                        <span>Profil Perusahaan</span>
                                    </button>
                                    <button type="button" onclick="switchView('kontak')" class="text-ocean-400 hover:text-ocean-300 font-semibold flex items-center gap-1">
                                        Minta Penawaran <i class="fa-solid fa-chevron-right text-[10px]"></i>
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- VIEW 2: TENTANG KAMI -->
        <section id="view-tentang" class="page-view flex-1 min-h-[calc(100vh-5rem)] pt-24 pb-12 bg-slate-50 items-center">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 w-full my-auto">
                <div class="grid lg:grid-cols-12 gap-12 items-center">
                    <div class="lg:col-span-6">
                        <div class="relative rounded-3xl bg-navy-900 p-8 sm:p-10 text-white shadow-2xl overflow-hidden">
                            <div class="absolute -right-12 -bottom-12 w-56 h-56 rounded-full bg-ocean-500/20 blur-2xl"></div>

                            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-lg bg-ocean-500/20 text-ocean-400 text-xs font-bold uppercase tracking-wider mb-6">
                                <i class="fa-solid fa-anchor"></i> Identitas Korporasi WSN
                            </div>

                            <h3 class="font-display text-2xl sm:text-3xl font-bold mb-4">
                                Integritas dalam Setiap Pelayaran &amp; Transaksi Niaga
                            </h3>
                            <p class="text-slate-300 text-sm sm:text-base leading-relaxed mb-8">
                                Berlandaskan semangat maritim Indonesia sebagai poros maritim dunia, <span class="text-white font-semibold">PT Warnido Samudra Niaga</span> dibangun untuk menjembatani kebutuhan rantai pasok bisnis domestik maupun internasional secara profesional dan berkelanjutan.
                            </p>

                            <div class="grid sm:grid-cols-2 gap-4">
                                <div class="p-5 rounded-2xl bg-navy-800/80 border border-white/10">
                                    <div class="w-9 h-9 rounded-lg bg-gold-500/20 text-gold-400 flex items-center justify-center mb-3">
                                        <i class="fa-solid fa-eye"></i>
                                    </div>
                                    <h4 class="font-display font-bold text-white text-base mb-1.5">Visi Kami</h4>
                                    <p class="text-xs text-slate-300 leading-relaxed">
                                        Menjadi perusahaan perdagangan dan logistik maritim terdepan yang berdaya saing global dan terpercaya di seluruh Nusantara.
                                    </p>
                                </div>
                                <div class="p-5 rounded-2xl bg-navy-800/80 border border-white/10">
                                    <div class="w-9 h-9 rounded-lg bg-ocean-500/20 text-ocean-400 flex items-center justify-center mb-3">
                                        <i class="fa-solid fa-bullseye"></i>
                                    </div>
                                    <h4 class="font-display font-bold text-white text-base mb-1.5">Misi Kami</h4>
                                    <p class="text-xs text-slate-300 leading-relaxed">
                                        Memberikan layanan ekspor-impor, kepabeanan, dan distribusi laut yang cepat, akurat, serta mengutamakan kepuasan mitra.
                                    </p>
                                </div>
                            </div>
                        </div>
                    </div>

                    <div class="lg:col-span-6 space-y-6">
                        <span class="text-ocean-600 font-bold text-sm uppercase tracking-widest">Tentang PT Warnido Samudra Niaga</span>
                        <h2 class="font-display text-3xl sm:text-4xl font-extrabold text-navy-900 leading-tight">
                            Solusi Terpadu untuk Pertumbuhan Bisnis &amp; Distribusi Anda
                        </h2>
                        <p class="text-slate-600 text-base leading-relaxed">
                            Sebagai perusahaan yang bergerak di sektor perdagangan global dan kemaritiman, <strong>WSN</strong> menggabungkan keahlian manajemen rantai pasok modern dengan jaringan mitra pelabuhan, supplier, dan armada kapal yang luas.
                        </p>

                        <div class="grid sm:grid-cols-3 gap-3 pt-1">
                            <div class="p-3.5 rounded-2xl bg-white border border-slate-200/80 flex items-center gap-3">
                                <i class="fa-solid fa-award text-gold-500 text-lg"></i>
                                <span class="text-xs font-bold text-navy-900">Profesional &amp; Transparan</span>
                            </div>
                            <div class="p-3.5 rounded-2xl bg-white border border-slate-200/80 flex items-center gap-3">
                                <i class="fa-solid fa-shield-halved text-ocean-600 text-lg"></i>
                                <span class="text-xs font-bold text-navy-900">Kepatuhan Regulasi</span>
                            </div>
                            <div class="p-3.5 rounded-2xl bg-white border border-slate-200/80 flex items-center gap-3">
                                <i class="fa-solid fa-handshake-angle text-emerald-600 text-lg"></i>
                                <span class="text-xs font-bold text-navy-900">Kemitraan Jangka Panjang</span>
                            </div>
                        </div>

                        <div class="pt-3 grid grid-cols-2 sm:grid-cols-4 gap-4">
                            <div class="p-4 rounded-2xl bg-white border border-slate-200/80 shadow-sm text-center">
                                <span class="counter font-display text-2xl sm:text-3xl font-extrabold text-navy-900" data-target="10">0</span><span class="font-display text-2xl font-extrabold text-ocean-500">+</span>
                                <p class="text-xs text-slate-500 font-medium mt-1">Tahun Pengalaman</p>
                            </div>
                            <div class="p-4 rounded-2xl bg-white border border-slate-200/80 shadow-sm text-center">
                                <span class="counter font-display text-2xl sm:text-3xl font-extrabold text-navy-900" data-target="34">0</span><span class="font-display text-2xl font-extrabold text-gold-500">+</span>
                                <p class="text-xs text-slate-500 font-medium mt-1">Jaringan Pelabuhan</p>
                            </div>
                            <div class="p-4 rounded-2xl bg-white border border-slate-200/80 shadow-sm text-center">
                                <span class="counter font-display text-2xl sm:text-3xl font-extrabold text-navy-900" data-target="150">0</span><span class="font-display text-2xl font-extrabold text-ocean-500">+</span>
                                <p class="text-xs text-slate-500 font-medium mt-1">Armada &amp; Mitra</p>
                            </div>
                            <div class="p-4 rounded-2xl bg-white border border-slate-200/80 shadow-sm text-center">
                                <span class="counter font-display text-2xl sm:text-3xl font-extrabold text-navy-900" data-target="99">0</span><span class="font-display text-2xl font-extrabold text-emerald-500">%</span>
                                <p class="text-xs text-slate-500 font-medium mt-1">Ketepatan Pengiriman</p>
                            </div>
                        </div>

                        <div class="pt-2 flex flex-wrap gap-3">
                            <button type="button" onclick="switchView('layanan')" class="px-6 py-3 rounded-xl bg-navy-900 hover:bg-navy-800 text-white text-sm font-semibold transition-all flex items-center gap-2">
                                <span>Lihat Layanan Kami</span>
                                <i class="fa-solid fa-arrow-right text-xs"></i>
                            </button>
                            <button type="button" onclick="switchView('keunggulan')" class="px-6 py-3 rounded-xl bg-white hover:bg-slate-100 border border-slate-300 text-navy-900 text-sm font-semibold transition-all">
                                Keunggulan WSN
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- VIEW 3: LAYANAN UTAMA -->
        <section id="view-layanan" class="page-view flex-1 min-h-[calc(100vh-5rem)] pt-24 pb-12 bg-white items-center">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 w-full my-auto">
                <div class="text-center max-w-3xl mx-auto mb-12">
                    <span class="text-ocean-600 font-bold text-sm uppercase tracking-widest">Lini Bisnis &amp; Layanan</span>
                    <h2 class="font-display text-3xl sm:text-4xl font-extrabold text-navy-900 mt-2">
                        Layanan Utama PT Warnido Samudra Niaga
                    </h2>
                    <p class="text-slate-600 mt-3 text-base">
                        Pilih layanan yang sesuai dengan kebutuhan bisnis Anda untuk langsung terhubung dan meminta penawaran resmi dari tim kami.
                    </p>
                </div>

                <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
                    <div class="group p-7 rounded-3xl bg-slate-50 hover:bg-navy-900 border border-slate-200/80 hover:border-ocean-500/40 transition-all duration-300 hover:-translate-y-2 shadow-sm hover:shadow-2xl flex flex-col justify-between">
                        <div>
                            <div class="w-14 h-14 rounded-2xl bg-ocean-500/10 group-hover:bg-ocean-500 text-ocean-600 group-hover:text-white flex items-center justify-center text-2xl transition-colors mb-6">
                                <i class="fa-solid fa-ferry"></i>
                            </div>
                            <h3 class="font-display text-xl font-bold text-navy-900 group-hover:text-white transition-colors mb-3">
                                Logistik &amp; Pengiriman Maritim
                            </h3>
                            <p class="text-slate-600 group-hover:text-slate-300 text-sm leading-relaxed transition-colors">
                                Pengiriman kargo laut domestik maupun internasional (FCL, LCL, Breakbulk, dan Charter Kapal) dengan jadwal pelayaran terukur dan aman.
                            </p>
                        </div>
                        <div class="pt-6 mt-6 border-t border-slate-200/70 group-hover:border-white/10">
                            <button type="button" onclick="selectServiceAndContact('Logistik & Pengiriman Maritim')" class="w-full py-2.5 px-4 rounded-xl bg-ocean-600/10 group-hover:bg-gold-500 text-ocean-700 group-hover:text-navy-950 font-bold text-sm flex items-center justify-center gap-2 transition-all">
                                <span>Minta Penawaran</span>
                                <i class="fa-solid fa-arrow-right text-xs"></i>
                            </button>
                        </div>
                    </div>

                    <div class="group p-7 rounded-3xl bg-slate-50 hover:bg-navy-900 border border-slate-200/80 hover:border-ocean-500/40 transition-all duration-300 hover:-translate-y-2 shadow-sm hover:shadow-2xl flex flex-col justify-between">
                        <div>
                            <div class="w-14 h-14 rounded-2xl bg-gold-500/15 group-hover:bg-gold-500 text-gold-600 group-hover:text-navy-950 flex items-center justify-center text-2xl transition-colors mb-6">
                                <i class="fa-solid fa-globe"></i>
                            </div>
                            <h3 class="font-display text-xl font-bold text-navy-900 group-hover:text-white transition-colors mb-3">
                                Perdagangan Ekspor-Impor
                            </h3>
                            <p class="text-slate-600 group-hover:text-slate-300 text-sm leading-relaxed transition-colors">
                                Pengadaan dan transaksi komoditas unggulan Nusantara, bahan baku industri, hasil bumi, serta produk niaga lintas negara berstandar global.
                            </p>
                        </div>
                        <div class="pt-6 mt-6 border-t border-slate-200/70 group-hover:border-white/10">
                            <button type="button" onclick="selectServiceAndContact('Perdagangan Ekspor-Impor')" class="w-full py-2.5 px-4 rounded-xl bg-ocean-600/10 group-hover:bg-gold-500 text-ocean-700 group-hover:text-navy-950 font-bold text-sm flex items-center justify-center gap-2 transition-all">
                                <span>Minta Penawaran</span>
                                <i class="fa-solid fa-arrow-right text-xs"></i>
                            </button>
                        </div>
                    </div>

                    <div class="group p-7 rounded-3xl bg-slate-50 hover:bg-navy-900 border border-slate-200/80 hover:border-ocean-500/40 transition-all duration-300 hover:-translate-y-2 shadow-sm hover:shadow-2xl flex flex-col justify-between">
                        <div>
                            <div class="w-14 h-14 rounded-2xl bg-ocean-500/10 group-hover:bg-ocean-500 text-ocean-600 group-hover:text-white flex items-center justify-center text-2xl transition-colors mb-6">
                                <i class="fa-solid fa-file-shield"></i>
                            </div>
                            <h3 class="font-display text-xl font-bold text-navy-900 group-hover:text-white transition-colors mb-3">
                                Kepabeanan &amp; Supply Chain
                            </h3>
                            <p class="text-slate-600 group-hover:text-slate-300 text-sm leading-relaxed transition-colors">
                                Pengurusan dokumen customs clearance (PPJK), perizinan ekspor-impor, serta integrasi rantai pasok dari pelabuhan hingga titik tujuan.
                            </p>
                        </div>
                        <div class="pt-6 mt-6 border-t border-slate-200/70 group-hover:border-white/10">
                            <button type="button" onclick="selectServiceAndContact('Kepabeanan & Supply Chain')" class="w-full py-2.5 px-4 rounded-xl bg-ocean-600/10 group-hover:bg-gold-500 text-ocean-700 group-hover:text-navy-950 font-bold text-sm flex items-center justify-center gap-2 transition-all">
                                <span>Minta Penawaran</span>
                                <i class="fa-solid fa-arrow-right text-xs"></i>
                            </button>
                        </div>
                    </div>

                    <div class="group p-7 rounded-3xl bg-slate-50 hover:bg-navy-900 border border-slate-200/80 hover:border-ocean-500/40 transition-all duration-300 hover:-translate-y-2 shadow-sm hover:shadow-2xl flex flex-col justify-between">
                        <div>
                            <div class="w-14 h-14 rounded-2xl bg-gold-500/15 group-hover:bg-gold-500 text-gold-600 group-hover:text-navy-950 flex items-center justify-center text-2xl transition-colors mb-6">
                                <i class="fa-solid fa-warehouse"></i>
                            </div>
                            <h3 class="font-display text-xl font-bold text-navy-900 group-hover:text-white transition-colors mb-3">
                                Distribusi &amp; Pergudangan
                            </h3>
                            <p class="text-slate-600 group-hover:text-slate-300 text-sm leading-relaxed transition-colors">
                                Fasilitas penyimpanan kargo strategis di kawasan pelabuhan serta armada distribusi darat untuk menjamin kelancaran stok mitra usaha.
                            </p>
                        </div>
                        <div class="pt-6 mt-6 border-t border-slate-200/70 group-hover:border-white/10">
                            <button type="button" onclick="selectServiceAndContact('Distribusi & Pergudangan')" class="w-full py-2.5 px-4 rounded-xl bg-ocean-600/10 group-hover:bg-gold-500 text-ocean-700 group-hover:text-navy-950 font-bold text-sm flex items-center justify-center gap-2 transition-all">
                                <span>Minta Penawaran</span>
                                <i class="fa-solid fa-arrow-right text-xs"></i>
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- VIEW 4: KEUNGGULAN KAMI -->
        <section id="view-keunggulan" class="page-view flex-1 min-h-[calc(100vh-5rem)] pt-24 pb-12 bg-navy-950 text-white relative overflow-hidden items-center">
            <div class="absolute inset-0 bg-maritime-grid opacity-50"></div>
            <div class="absolute top-1/3 right-10 w-[400px] h-[400px] bg-ocean-500/15 rounded-full blur-[120px] pointer-events-none"></div>

            <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 w-full my-auto">
                <div class="flex flex-col lg:flex-row lg:items-end justify-between mb-12 gap-6">
                    <div>
                        <span class="text-gold-400 font-bold text-sm uppercase tracking-widest">Mengapa Memilih WSN</span>
                        <h2 class="font-display text-3xl sm:text-4xl font-extrabold text-white mt-2">
                            Keunggulan Kompetitif PT Warnido Samudra Niaga
                        </h2>
                    </div>
                    <p class="text-slate-400 max-w-xl text-sm sm:text-base">
                        Standar operasional kelas korporasi yang dirancang untuk memberikan keamanan, efisiensi biaya, dan ketepatan waktu bagi setiap mitra bisnis.
                    </p>
                </div>

                <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
                    <div class="p-7 rounded-3xl bg-navy-900/90 border border-white/10 hover:border-ocean-500/50 transition-all hover:-translate-y-1">
                        <div class="w-14 h-14 rounded-2xl bg-ocean-500/20 text-ocean-400 flex items-center justify-center text-2xl mb-6">
                            <i class="fa-solid fa-network-wired"></i>
                        </div>
                        <h3 class="font-display text-lg font-bold text-white mb-2.5">Armada &amp; Jaringan Luas</h3>
                        <p class="text-sm text-slate-400 leading-relaxed">
                            Koneksi kuat dengan operator kapal, pelabuhan utama Nusantara, dan mitra perdagangan global di berbagai negara strategis.
                        </p>
                    </div>

                    <div class="p-7 rounded-3xl bg-navy-900/90 border border-white/10 hover:border-gold-500/50 transition-all hover:-translate-y-1">
                        <div class="w-14 h-14 rounded-2xl bg-gold-500/20 text-gold-400 flex items-center justify-center text-2xl mb-6">
                            <i class="fa-solid fa-scale-balanced"></i>
                        </div>
                        <h3 class="font-display text-lg font-bold text-white mb-2.5">Kepatuhan Regulasi Internasional</h3>
                        <p class="text-sm text-slate-400 leading-relaxed">
                            Seluruh aktivitas ekspor-impor, kepabeanan, dan pelayaran mematuhi regulasi maritim nasional maupun standar internasional.
                        </p>
                    </div>

                    <div class="p-7 rounded-3xl bg-navy-900/90 border border-white/10 hover:border-ocean-500/50 transition-all hover:-translate-y-1">
                        <div class="w-14 h-14 rounded-2xl bg-ocean-500/20 text-ocean-400 flex items-center justify-center text-2xl mb-6">
                            <i class="fa-solid fa-satellite-dish"></i>
                        </div>
                        <h3 class="font-display text-lg font-bold text-white mb-2.5">Pelacakan &amp; Transparansi</h3>
                        <p class="text-sm text-slate-400 leading-relaxed">
                            Laporan status kargo secara berkala dan transparansi rincian biaya sejak proses pengadaan hingga barang tiba di tujuan.
                        </p>
                    </div>

                    <div class="p-7 rounded-3xl bg-navy-900/90 border border-white/10 hover:border-gold-500/50 transition-all hover:-translate-y-1">
                        <div class="w-14 h-14 rounded-2xl bg-gold-500/20 text-gold-400 flex items-center justify-center text-2xl mb-6">
                            <i class="fa-solid fa-headset"></i>
                        </div>
                        <h3 class="font-display text-lg font-bold text-white mb-2.5">Dukungan Tim 24/7</h3>
                        <p class="text-sm text-slate-400 leading-relaxed">
                            Tim account executive dan operasional maritim siap merespons kebutuhan mendesak serta memberikan solusi cepat kapan saja.
                        </p>
                    </div>
                </div>

                <div class="mt-10 p-6 sm:p-8 rounded-3xl bg-gradient-to-r from-navy-800 to-navy-900 border border-ocean-500/30 flex flex-col sm:flex-row items-center justify-between gap-6">
                    <div>
                        <h4 class="font-display text-xl font-bold text-white">Siap Bermitra dengan PT Warnido Samudra Niaga?</h4>
                        <p class="text-sm text-slate-300 mt-1">Konsultasikan kebutuhan logistik maupun perdagangan Anda secara gratis bersama tim kami.</p>
                    </div>
                    <button type="button" onclick="switchView('kontak')" class="shrink-0 px-7 py-3.5 rounded-xl bg-gold-500 hover:bg-gold-400 text-navy-950 font-bold text-sm transition-all flex items-center gap-2">
                        <span>Ajukan Penawaran</span>
                        <i class="fa-solid fa-arrow-right"></i>
                    </button>
                </div>
            </div>
        </section>

        <!-- VIEW 5: KONTAK & FORMULIR WHATSAPP -->
        <section id="view-kontak" class="page-view flex-1 min-h-[calc(100vh-5rem)] pt-24 pb-12 bg-slate-50 items-center">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 w-full my-auto">
                <div class="rounded-3xl bg-white border border-slate-200/90 shadow-xl overflow-hidden grid lg:grid-cols-12">

                    <div class="lg:col-span-5 bg-navy-900 text-white p-8 sm:p-12 flex flex-col justify-between relative overflow-hidden">
                        <div class="absolute -bottom-16 -right-16 w-64 h-64 bg-ocean-500/15 rounded-full blur-2xl"></div>

                        <div class="relative z-10">
                            <span class="text-gold-400 font-bold text-xs uppercase tracking-widest">Hubungi Kami</span>
                            <h2 class="font-display text-2xl sm:text-3xl font-extrabold mt-2 mb-4">
                                Mulai Kerja Sama dengan WSN
                            </h2>
                            <p class="text-slate-300 text-sm leading-relaxed mb-8">
                                Diskusikan kebutuhan logistik maritim, ekspor-impor, kepabeanan, atau pergudangan Anda bersama tim <strong>PT Warnido Samudra Niaga</strong>.
                            </p>

                            <div class="space-y-5 text-sm">
                                <div class="flex items-start gap-4">
                                    <div class="w-10 h-10 rounded-xl bg-white/10 text-ocean-400 flex items-center justify-center shrink-0">
                                        <i class="fa-solid fa-building"></i>
                                    </div>
                                    <div>
                                        <p class="font-bold text-white">Kantor Pusat</p>
                                        <p class="text-slate-400 mt-0.5">Kawasan Bisnis &amp; Maritim Jakarta, DKI Jakarta, Indonesia</p>
                                    </div>
                                </div>

                                <div class="flex items-start gap-4">
                                    <div class="w-10 h-10 rounded-xl bg-white/10 text-gold-400 flex items-center justify-center shrink-0">
                                        <i class="fa-solid fa-envelope"></i>
                                    </div>
                                    <div>
                                        <p class="font-bold text-white">Email Resmi</p>
                                        <p class="text-slate-400 mt-0.5">info@warnidosamudraniaga.co.id</p>
                                    </div>
                                </div>

                                <div class="flex items-start gap-4">
                                    <div class="w-10 h-10 rounded-xl bg-white/10 text-emerald-400 flex items-center justify-center shrink-0">
                                        <i class="fa-brands fa-whatsapp text-lg"></i>
                                    </div>
                                    <div>
                                        <p class="font-bold text-white">WhatsApp Bisnis Resmi</p>
                                        <p class="text-slate-400 mt-0.5">+62 812-3456-7890</p>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <div class="relative z-10 pt-10 mt-10 border-t border-white/10">
                            <p class="font-display font-bold text-lg tracking-wider text-white">WSN</p>
                            <p class="text-xs tracking-[0.16em] text-ocean-400 uppercase font-semibold">PT WARNIDO SAMUDRA NIAGA</p>
                        </div>
                    </div>

                    <div class="lg:col-span-7 p-8 sm:p-12">
                        <h3 class="font-display text-2xl font-bold text-navy-900 mb-2">Formulir Permintaan Penawaran</h3>
                        <p class="text-slate-500 text-sm mb-6">Isi data di bawah ini dan Anda akan langsung diarahkan ke WhatsApp resmi tim kami.</p>

                        <form id="inquiry-form" class="space-y-5">
                            <div class="grid sm:grid-cols-2 gap-5">
                                <div>
                                    <label class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-2">Nama Lengkap *</label>
                                    <input type="text" id="client-name" required placeholder="Contoh: Budi Santoso" class="w-full px-4 py-3 rounded-xl bg-slate-50 border border-slate-200 focus:border-ocean-500 focus:bg-white focus:outline-none text-sm transition-all">
                                </div>
                                <div>
                                    <label class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-2">Nama Perusahaan *</label>
                                    <input type="text" id="client-company" required placeholder="Contoh: PT Maju Bersama" class="w-full px-4 py-3 rounded-xl bg-slate-50 border border-slate-200 focus:border-ocean-500 focus:bg-white focus:outline-none text-sm transition-all">
                                </div>
                            </div>

                            <div class="grid sm:grid-cols-2 gap-5">
                                <div>
                                    <label class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-2">Email / No. WhatsApp *</label>
                                    <input type="text" id="client-contact" required placeholder="email@perusahaan.com / 0812..." class="w-full px-4 py-3 rounded-xl bg-slate-50 border border-slate-200 focus:border-ocean-500 focus:bg-white focus:outline-none text-sm transition-all">
                                </div>
                                <div>
                                    <label class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-2">Pilih Layanan *</label>
                                    <select id="client-service" class="w-full px-4 py-3 rounded-xl bg-slate-50 border border-slate-200 focus:border-ocean-500 focus:bg-white focus:outline-none text-sm transition-all">
                                        <option value="Logistik & Pengiriman Maritim">Logistik &amp; Pengiriman Maritim</option>
                                        <option value="Perdagangan Ekspor-Impor">Perdagangan Ekspor-Impor</option>
                                        <option value="Kepabeanan & Supply Chain">Kepabeanan &amp; Supply Chain</option>
                                        <option value="Distribusi & Pergudangan">Distribusi &amp; Pergudangan</option>
                                    </select>
                                </div>
                            </div>

                            <div>
                                <label class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-2">Detail Kebutuhan *</label>
                                <textarea id="client-message" rows="4" required placeholder="Jelaskan jenis komoditas, rute pengiriman, atau kebutuhan kerja sama Anda..." class="w-full px-4 py-3 rounded-xl bg-slate-50 border border-slate-200 focus:border-ocean-500 focus:bg-white focus:outline-none text-sm transition-all"></textarea>
                            </div>

                            <button type="submit" class="w-full sm:w-auto px-8 py-4 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-sm shadow-lg shadow-emerald-600/20 transition-all flex items-center justify-center gap-2.5">
                                <i class="fa-brands fa-whatsapp text-lg"></i>
                                <span>Kirim via WhatsApp</span>
                            </button>
                        </form>

                        <!-- Custom Notification Box (No alert()) -->
                        <div id="form-feedback" class="hidden mt-6 p-5 rounded-2xl bg-emerald-50 border border-emerald-200 text-emerald-900">
                            <div class="flex items-start gap-3">
                                <i class="fa-solid fa-circle-check text-emerald-600 text-xl mt-0.5"></i>
                                <div>
                                    <h4 class="font-bold text-sm">Mengarahkan ke WhatsApp!</h4>
                                    <p id="feedback-text" class="text-xs text-emerald-800 mt-1 leading-relaxed"></p>
                                </div>
                            </div>
                        </div>
                    </div>

                </div>
            </div>
        </section>

    </main>

    <!-- =====================================================================
         3. COMPACT FOOTER
         ===================================================================== -->
    <footer class="bg-navy-950 text-slate-400 border-t border-white/10 py-5">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs">
            <div class="flex items-center gap-2.5 text-center sm:text-left">
                <span class="font-display font-extrabold text-gold-400 tracking-wider">WSN</span>
                <span class="text-slate-600">&bull;</span>
                <span>&copy; <span id="current-year">2026</span> <strong class="text-slate-200">PT WARNIDO SAMUDRA NIAGA</strong>. Hak Cipta Dilindungi.</span>
            </div>
            <div class="flex items-center gap-4 text-slate-500">
                <button type="button" onclick="switchView('beranda')" class="hover:text-ocean-400 transition-colors">Beranda</button>
                <button type="button" onclick="switchView('layanan')" class="hover:text-ocean-400 transition-colors">Layanan</button>
                <button type="button" onclick="switchView('kontak')" class="hover:text-ocean-400 transition-colors">Kontak</button>
            </div>
        </div>
    </footer>

    <!-- =====================================================================
         4. JAVASCRIPT: SPLASH LOADER (EFEK SINYAL LAG 1%-100%), TAB & WA
         ===================================================================== -->
    <script>
        // Ganti nomor WhatsApp tujuan (format internasional tanpa '+' atau spasi, contoh: 6281234567890)
        const WHATSAPP_NUMBER = "6281234567890";

        let splashTimeout = null;

        /**
         * Simulasi "Memuat Sistem Korporasi" dari 1% ke 100% dalam ~5-6 detik:
         * - Tidak pernah macet lama di 1% atau di angka mana pun.
         * - Angka terus bergerak maju secara jelas, namun pada titik-titik tertentu
         *   mensimulasikan sinyal maritim lagi lag/jitter (melambat atau mundur 1-2% sesaat,
         *   lalu kembali melonjak naik dengan status sinyal yang sesuai).
         */
        function startSplashLoader() {
            const percentEl = document.getElementById('splash-percent');
            const progressEl = document.getElementById('splash-progress');
            const statusLabelEl = document.getElementById('splash-status-label');
            const signalTextEl = document.getElementById('splash-signal-text');
            const signalIconEl = document.getElementById('splash-signal-icon');
            const latencyEl = document.getElementById('splash-latency-text');
            const loaderBoxEl = document.getElementById('splash-loader-box');

            if (!percentEl || !progressEl) return;

            document.body.style.overflow = 'hidden';

            let currentPercent = 1;
            let stepCount = 0;
            let lagCooldown = 0;

            function setSignalUi(mode, pingMs, customText) {
                if (!signalTextEl || !signalIconEl || !latencyEl) return;

                latencyEl.textContent = `PING ${pingMs}ms`;

                if (mode === 'lag') {
                    signalTextEl.className = 'flex items-center gap-1.5 text-amber-400 font-semibold';
                    signalIconEl.className = 'fa-solid fa-triangle-exclamation';
                    signalTextEl.lastChild.textContent = customText || 'Sinyal melemah (lag) — mencoba ulang paket...';
                    latencyEl.className = 'text-amber-400 font-semibold';
                    if (loaderBoxEl) loaderBoxEl.classList.add('signal-lagging');
                } else if (mode === 'boost') {
                    signalTextEl.className = 'flex items-center gap-1.5 text-emerald-400 font-semibold';
                    signalIconEl.className = 'fa-solid fa-wifi';
                    signalTextEl.lastChild.textContent = customText || 'Koneksi stabil — sinkronisasi data...';
                    latencyEl.className = 'text-emerald-400';
                    if (loaderBoxEl) loaderBoxEl.classList.remove('signal-lagging');
                } else {
                    signalTextEl.className = 'flex items-center gap-1.5 text-ocean-400';
                    signalIconEl.className = 'fa-solid fa-satellite-dish';
                    signalTextEl.lastChild.textContent = customText || 'Menghubungkan jalur satelit...';
                    latencyEl.className = 'text-slate-400';
                    if (loaderBoxEl) loaderBoxEl.classList.remove('signal-lagging');
                }
            }

            function updateStatusLabel(pct) {
                if (!statusLabelEl) return;
                if (pct < 30) {
                    statusLabelEl.textContent = 'Memuat Sistem Korporasi';
                } else if (pct < 65) {
                    statusLabelEl.textContent = 'Memuat Sistem Korporasi • Modul Maritim';
                } else if (pct < 95) {
                    statusLabelEl.textContent = 'Memuat Sistem Korporasi • Data Niaga';
                } else if (pct < 100) {
                    statusLabelEl.textContent = 'Memuat Sistem Korporasi • Finalisasi';
                } else {
                    statusLabelEl.textContent = 'Memuat Sistem Korporasi • Selesai';
                }
            }

            function renderProgress(pct) {
                percentEl.textContent = `${pct}%`;
                progressEl.style.width = `${pct}%`;
                updateStatusLabel(pct);
            }

            // Mulai langsung dari 1% tanpa diam lama
            renderProgress(currentPercent);
            setSignalUi('normal', 118, 'Menghubungkan jalur satelit...');

            function nextTick() {
                stepCount += 1;
                if (lagCooldown > 0) lagCooldown -= 1;

                if (currentPercent >= 100) {
                    renderProgress(100);
                    setSignalUi('boost', 28, 'Koneksi stabil — sistem siap!');
                    splashTimeout = setTimeout(() => {
                        hideSplashScreen();
                    }, 550);
                    return;
                }

                // Trigger simulasi "sinyal lagi lag" secara berkala (tidak pernah macet di 1%, dan ada cooldown)
                const shouldLag =
                    lagCooldown === 0 &&
                    currentPercent >= 12 &&
                    currentPercent <= 88 &&
                    (currentPercent === 24 || currentPercent === 47 || currentPercent === 71 || stepCount % 11 === 0);

                let delayMs = 45;

                if (shouldLag) {
                    lagCooldown = 7;
                    // Kadang mundur 1-2% seperti buffering/packet retry, lalu segera naik lagi di tick berikutnya
                    const rollback = currentPercent > 16 ? (Math.random() < 0.45 ? 2 : 1) : 1;
                    currentPercent = Math.max(4, currentPercent - rollback);
                    renderProgress(currentPercent);
                    setSignalUi('lag', 490 + Math.floor(Math.random() * 280), 'Sinyal lagi lag — buffer jalur laut...');
                    delayMs = 210;
                } else {
                    // Gerak maju normal / sedikit melonjak agar progres terasa hidup (~5-6 detik total)
                    const jump = currentPercent > 82 ? 1 : (Math.random() < 0.35 ? 2 : 1);
                    currentPercent = Math.min(100, currentPercent + jump);
                    renderProgress(currentPercent);

                    if (currentPercent >= 90) {
                        setSignalUi('boost', 34, 'Koneksi stabil — sinkronisasi data...');
                        delayMs = 42;
                    } else if (lagCooldown > 4) {
                        setSignalUi('normal', 185, 'Pemulihan sinyal satelit...');
                        delayMs = 65;
                    } else {
                        setSignalUi('boost', 54 + Math.floor(Math.random() * 35), 'Koneksi stabil — memuat paket data...');
                        delayMs = 46;
                    }
                }

                splashTimeout = setTimeout(nextTick, delayMs);
            }

            splashTimeout = setTimeout(nextTick, 95);
        }

        function hideSplashScreen() {
            const splash = document.getElementById('splash-screen');
            if (!splash) return;
            splash.classList.add('splash-hidden');
            document.body.style.overflow = '';
            clearTimeout(splashTimeout);
        }

        function animateCountersInView(containerEl) {
            if (!containerEl) return;
            const counters = containerEl.querySelectorAll('.counter');
            counters.forEach(counter => {
                const target = +counter.getAttribute('data-target');
                const duration = 1100;
                const increment = target / (duration / 16);
                let current = 0;

                const updateCounter = () => {
                    current += increment;
                    if (current < target) {
                        counter.innerText = Math.ceil(current);
                        requestAnimationFrame(updateCounter);
                    } else {
                        counter.innerText = target;
                    }
                };
                updateCounter();
            });
        }

        function switchView(viewName) {
            document.querySelectorAll('.page-view').forEach(section => {
                section.classList.remove('active-view');
            });

            const targetView = document.getElementById(`view-${viewName}`);
            if (targetView) {
                targetView.classList.add('active-view');
                if (viewName === 'tentang') {
                    animateCountersInView(targetView);
                }
            }

            document.querySelectorAll('.nav-link, .mobile-nav-link').forEach(btn => {
                if (btn.getAttribute('data-target') === viewName) {
                    btn.classList.add('active-nav');
                } else {
                    btn.classList.remove('active-nav');
                }
            });

            const mobileMenu = document.getElementById('mobile-menu');
            if (mobileMenu && !mobileMenu.classList.contains('hidden')) {
                mobileMenu.classList.add('hidden');
            }

            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function selectServiceAndContact(serviceName) {
            const serviceSelect = document.getElementById('client-service');
            if (serviceSelect) {
                serviceSelect.value = serviceName;
            }
            switchView('kontak');
        }

        window.addEventListener('DOMContentLoaded', () => {
            startSplashLoader();

            const yearEl = document.getElementById('current-year');
            if (yearEl) {
                yearEl.textContent = new Date().getFullYear();
            }

            const mobileBtn = document.getElementById('mobile-menu-btn');
            const mobileMenu = document.getElementById('mobile-menu');

            if (mobileBtn && mobileMenu) {
                mobileBtn.addEventListener('click', () => {
                    mobileMenu.classList.toggle('hidden');
                });
            }
        });

        // Form Penawaran -> Otomatis ke WhatsApp
        const inquiryForm = document.getElementById('inquiry-form');
        const feedbackBox = document.getElementById('form-feedback');
        const feedbackText = document.getElementById('feedback-text');

        inquiryForm.addEventListener('submit', (e) => {
            e.preventDefault();
            const name = document.getElementById('client-name').value.trim();
            const company = document.getElementById('client-company').value.trim();
            const contact = document.getElementById('client-contact').value.trim();
            const service = document.getElementById('client-service').value;
            const message = document.getElementById('client-message').value.trim();

            const waText = [
                `Halo *PT WARNIDO SAMUDRA NIAGA (WSN)*,`,
                `Saya ingin mengajukan permintaan penawaran / konsultasi layanan dengan detail berikut:`,
                ``,
                `*Nama Lengkap:* ${name}`,
                `*Perusahaan:* ${company}`,
                `*Email / No. HP:* ${contact}`,
                `*Layanan Dipilih:* ${service}`,
                `*Detail Kebutuhan:*`,
                `${message}`,
                ``,
                `Terima kasih.`
            ].join('\n');

            const waUrl = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(waText)}`;

            feedbackText.innerHTML = `Terima kasih <strong>${name}</strong> dari <strong>${company}</strong>. Mengarahkan Anda ke WhatsApp <strong>PT Warnido Samudra Niaga (WSN)</strong> untuk layanan <strong>${service}</strong>...`;
            feedbackBox.classList.remove('hidden');

            window.open(waUrl, '_blank', 'noopener,noreferrer');
            inquiryForm.reset();
        });
    </script>
</body>
</html>
```

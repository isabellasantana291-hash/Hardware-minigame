<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Desafio do Hardware - Apresentação de TI</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        bgDark: '#090d16',
                        panelDark: '#111827',
                        borderTech: '#1e293b',
                        cyanNeon: '#00f0ff',
                        purpleNeon: '#a855f7',
                        emeraldNeon: '#10b981',
                        amberNeon: '#f59e0b',
                        roseNeon: '#f43f5e'
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['Fira Code', 'monospace']
                    }
                }
            }
        }
    </script>
    <!-- FontAwesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;600;700&family=Inter:wght@400;600;700;800;900&display=swap');

        body {
            background-color: #090d16;
            background-image: 
                radial-gradient(circle at 15% 20%, rgba(0, 240, 255, 0.06) 0%, transparent 35%),
                radial-gradient(circle at 85% 80%, rgba(168, 85, 247, 0.07) 0%, transparent 35%);
            color: #f8fafc;
            font-family: 'Inter', sans-serif;
            user-select: none;
            overflow-x: hidden;
        }

        .glass-panel {
            background: rgba(17, 24, 39, 0.82);
            backdrop-filter: blur(14px);
            border: 1px solid rgba(51, 65, 85, 0.7);
        }

        .menu-card {
            background: linear-gradient(145deg, rgba(30, 41, 59, 0.7), rgba(15, 23, 42, 0.9));
            border: 1px solid rgba(71, 85, 105, 0.5);
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .menu-card:hover {
            transform: translateY(-6px) scale(1.01);
            border-color: #00f0ff;
            box-shadow: 0 15px 30px -10px rgba(0, 240, 255, 0.25);
        }

        /* Drag & Drop */
        .draggable-part {
            cursor: grab;
            touch-action: none;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }
        .draggable-part:active {
            cursor: grabbing;
            transform: scale(1.06);
        }
        .draggable-part.dragging {
            opacity: 0.4;
        }

        .slot-zone {
            transition: all 0.25s ease;
        }
        .slot-zone.drag-over {
            background-color: rgba(0, 240, 255, 0.18) !important;
            border-color: #00f0ff !important;
            box-shadow: 0 0 18px rgba(0, 240, 255, 0.45);
            transform: scale(1.02);
        }
        .slot-zone.installed {
            border-style: solid !important;
            border-color: #10b981 !important;
            background-color: rgba(16, 185, 129, 0.12) !important;
        }

        /* Animations */
        @keyframes floatSlow {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-7px); }
        }
        .animate-float {
            animation: floatSlow 3.5s ease-in-out infinite;
        }

        @keyframes fanSpin {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
        .pc-powered .fan-blade {
            transform-origin: center;
            animation: fanSpin 0.45s linear infinite;
        }

        @keyframes rgbCycle {
            0% { filter: drop-shadow(0 0 8px #00f0ff); border-color: #00f0ff; }
            33% { filter: drop-shadow(0 0 10px #a855f7); border-color: #a855f7; }
            66% { filter: drop-shadow(0 0 10px #10b981); border-color: #10b981; }
            100% { filter: drop-shadow(0 0 8px #00f0ff); border-color: #00f0ff; }
        }
        .pc-powered .cabinet-chassis {
            animation: rgbCycle 3s infinite linear;
            box-shadow: 0 0 35px rgba(0, 240, 255, 0.35);
        }

        @keyframes shakeError {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-6px); }
            75% { transform: translateX(6px); }
        }
        .animate-shake {
            animation: shakeError 0.3s ease-in-out;
        }

        @keyframes glitchFlash {
            0%, 100% { opacity: 1; transform: translate(0, 0); }
            20% { opacity: 0.3; transform: translate(-3px, 2px); }
            40% { opacity: 1; transform: translate(3px, -2px); }
            60% { opacity: 0.4; transform: translate(-2px, -1px); }
            80% { opacity: 0.9; transform: translate(2px, 1px); }
        }
        .scene-glitching {
            animation: glitchFlash 0.45s ease-in-out 2;
        }

        @keyframes smokeRise {
            0% { transform: translateY(0) scale(0.8); opacity: 0.8; }
            100% { transform: translateY(-18px) scale(1.4); opacity: 0; }
        }
        .animate-smoke {
            animation: smokeRise 1.6s ease-out infinite;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col justify-between">

    <!-- TOP BAR: TÍTULO E PLACAR GERAL -->
    <header class="w-full glass-panel sticky top-0 z-40 px-4 py-3 border-b border-slate-800 shadow-xl">
        <div class="max-w-6xl mx-auto flex flex-wrap items-center justify-between gap-3">
            <!-- Brand -->
            <div onclick="showScreen('menu')" class="flex items-center gap-3 cursor-pointer group">
                <div class="w-11 h-11 rounded-xl bg-gradient-to-br from-cyan-400 via-blue-600 to-purple-600 flex items-center justify-center text-white shadow-lg shadow-cyan-500/20 group-hover:scale-105 transition">
                    <i class="fa-solid fa-microchip text-xl"></i>
                </div>
                <div>
                    <h1 class="text-xl md:text-2xl font-black tracking-tight bg-gradient-to-r from-cyan-300 via-white to-purple-400 bg-clip-text text-transparent">
                        DESAFIO DO HARDWARE
                    </h1>
                    <p class="text-[11px] font-mono text-slate-400">Laboratório Interativo • Curso de TI</p>
                </div>
            </div>

            <!-- Global Scoreboard & Audio -->
            <div class="flex items-center gap-3">
                <div class="bg-slate-950/90 border border-slate-700/80 px-4 py-2 rounded-xl flex items-center gap-3 shadow-inner">
                    <div class="flex items-center gap-1.5 text-amber-400">
                        <i class="fa-solid fa-star"></i>
                        <span class="text-xs font-mono uppercase text-slate-400 hidden sm:inline">Placar Geral:</span>
                    </div>
                    <span id="global-score" class="font-mono text-lg font-extrabold text-cyan-400">0</span>
                    <span class="text-xs font-mono text-slate-500">pts</span>
                </div>

                <button id="btn-sound" onclick="toggleAudio()" title="Alternar Som" class="w-10 h-10 rounded-xl bg-slate-800/90 hover:bg-slate-700 border border-slate-700 flex items-center justify-center text-cyan-400 transition">
                    <i id="icon-sound" class="fa-solid fa-volume-high"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- MAIN CONTENT CONTAINER -->
    <main class="max-w-6xl w-full mx-auto p-4 md:p-6 flex-grow flex flex-col justify-center">

        <!-- =================================================================
             TELA INICIAL (MENU PRINCIPAL)
             ================================================================= -->
        <section id="screen-menu" class="w-full space-y-8 py-4">
            <div class="text-center max-w-2xl mx-auto space-y-3">
                <span class="inline-block px-3 py-1 rounded-full bg-cyan-500/10 border border-cyan-500/30 text-cyan-300 font-mono text-xs font-semibold">
                    <i class="fa-solid fa-gamepad mr-1.5"></i> SELECIONE UM MODO DE JOGO
                </span>
                <h2 class="text-3xl md:text-5xl font-black text-white tracking-tight">
                    Explore a Arquitetura de Computadores
                </h2>
                <p class="text-slate-400 text-sm md:text-base">
                    Escolha livremente qualquer um dos 3 módulos abaixo para demonstrar identificação de componentes, diagnóstico de falhas ou montagem prática.
                </p>
            </div>

            <!-- 3 Cards Grandes Clicáveis -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <!-- Card Modo 1 -->
                <div onclick="startMode1()" class="menu-card rounded-3xl p-6 cursor-pointer flex flex-col justify-between group relative overflow-hidden">
                    <div class="absolute -right-6 -top-6 w-28 h-28 bg-cyan-500/10 rounded-full blur-2xl group-hover:bg-cyan-500/20 transition"></div>
                    <div class="space-y-4">
                        <div class="flex items-center justify-between">
                            <span class="px-3 py-1 rounded-lg bg-cyan-500/20 text-cyan-300 font-mono text-xs font-bold border border-cyan-500/30">MODO 1</span>
                            <i class="fa-solid fa-magnifying-glass-chart text-2xl text-cyan-400 group-hover:scale-110 transition"></i>
                        </div>
                        <h3 class="text-2xl font-extrabold text-white group-hover:text-cyan-300 transition">
                            Identifique a Peça
                        </h3>
                        <p class="text-sm text-slate-400 leading-relaxed">
                            Observe o componente ilustrado em duas etapas: primeiro descubra o <strong>nome técnico</strong> e depois acerte sua <strong>função principal</strong>.
                        </p>
                    </div>
                    <div class="mt-6 pt-4 border-t border-slate-800 flex items-center justify-between text-xs font-mono text-cyan-400">
                        <span>2 Rodadas Aleatórias</span>
                        <span class="font-bold group-hover:translate-x-1 transition">Jogar Agora <i class="fa-solid fa-arrow-right ml-1"></i></span>
                    </div>
                </div>

                <!-- Card Modo 2 -->
                <div onclick="startMode2()" class="menu-card rounded-3xl p-6 cursor-pointer flex flex-col justify-between group relative overflow-hidden">
                    <div class="absolute -right-6 -top-6 w-28 h-28 bg-purple-500/10 rounded-full blur-2xl group-hover:bg-purple-500/20 transition"></div>
                    <div class="space-y-4">
                        <div class="flex items-center justify-between">
                            <span class="px-3 py-1 rounded-lg bg-purple-500/20 text-purple-300 font-mono text-xs font-bold border border-purple-500/30">MODO 2</span>
                            <i class="fa-solid fa-stethoscope text-2xl text-purple-400 group-hover:scale-110 transition"></i>
                        </div>
                        <h3 class="text-2xl font-extrabold text-white group-hover:text-purple-300 transition">
                            Diagnóstico Técnico
                        </h3>
                        <p class="text-sm text-slate-400 leading-relaxed">
                            Modo História! Um usuário está trabalhando quando o PC apresenta uma falha. Analise os sintomas e escolha a <strong>peça defeituosa</strong>.
                        </p>
                    </div>
                    <div class="mt-6 pt-4 border-t border-slate-800 flex items-center justify-between text-xs font-mono text-purple-400">
                        <span>1 Caso Aleatório</span>
                        <span class="font-bold group-hover:translate-x-1 transition">Jogar Agora <i class="fa-solid fa-arrow-right ml-1"></i></span>
                    </div>
                </div>

                <!-- Card Modo 3 -->
                <div onclick="startMode3()" class="menu-card rounded-3xl p-6 cursor-pointer flex flex-col justify-between group relative overflow-hidden">
                    <div class="absolute -right-6 -top-6 w-28 h-28 bg-emerald-500/10 rounded-full blur-2xl group-hover:bg-emerald-500/20 transition"></div>
                    <div class="space-y-4">
                        <div class="flex items-center justify-between">
                            <span class="px-3 py-1 rounded-lg bg-emerald-500/20 text-emerald-300 font-mono text-xs font-bold border border-emerald-500/30">MODO 3</span>
                            <i class="fa-solid fa-screwdriver-wrench text-2xl text-emerald-400 group-hover:scale-110 transition"></i>
                        </div>
                        <h3 class="text-2xl font-extrabold text-white group-hover:text-emerald-300 transition">
                            Monte o PC
                        </h3>
                        <p class="text-sm text-slate-400 leading-relaxed">
                            Arraste e solte as 6 peças da bancada diretamente nos slots internos do gabinete aberto e veja o computador ligar!
                        </p>
                    </div>
                    <div class="mt-6 pt-4 border-t border-slate-800 flex items-center justify-between text-xs font-mono text-emerald-400">
                        <span>Prática Drag & Drop</span>
                        <span class="font-bold group-hover:translate-x-1 transition">Jogar Agora <i class="fa-solid fa-arrow-right ml-1"></i></span>
                    </div>
                </div>
            </div>
        </section>

        <!-- =================================================================
             MODO 1: IDENTIFIQUE A PEÇA (2 ETAPAS POR RODADA)
             ================================================================= -->
        <section id="screen-mode1" class="w-full max-w-4xl mx-auto hidden space-y-5">
            <!-- Top Navigation Bar inside Mode -->
            <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-800 pb-4">
                <button onclick="showScreen('menu')" class="px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs sm:text-sm font-bold border border-slate-700 flex items-center gap-2 transition">
                    <i class="fa-solid fa-arrow-left text-cyan-400"></i> Voltar ao Menu
                </button>
                <div class="text-center">
                    <span class="text-xs font-mono text-cyan-400 uppercase tracking-wider">Modo 1 • Identificação</span>
                    <h2 class="text-lg sm:text-xl font-extrabold text-white">Qual é a Peça e Sua Função?</h2>
                </div>
                <div class="bg-slate-900 px-3.5 py-1.5 rounded-xl border border-slate-800 font-mono text-sm">
                    Caso <strong id="m1-round" class="text-purple-400">1</strong> / 2
                </div>
            </div>

            <!-- Active Gameplay Container -->
            <div id="m1-play-area" class="grid grid-cols-1 md:grid-cols-12 gap-6 items-center">
                <!-- Left: Component Visual Card -->
                <div class="md:col-span-5 glass-panel rounded-3xl p-6 flex flex-col items-center justify-center text-center min-h-[300px] relative overflow-hidden">
                    <div class="w-56 h-56 flex items-center justify-center animate-float drop-shadow-lg" id="m1-svg-box">
                        <!-- SVG injected here -->
                    </div>
                    <div id="m1-revealed-badge" class="hidden mt-4 px-4 py-1.5 rounded-full bg-cyan-500/20 border border-cyan-400/50 text-cyan-300 font-extrabold text-sm tracking-wide">
                        Nome da Peça
                    </div>
                    <p id="m1-sub-caption" class="mt-3 text-xs font-mono text-slate-300">Observe o desenho da peça: formato, conectores e detalhes</p>
                </div>

                <!-- Right: Step A or Step B Questions -->
                <div class="md:col-span-7 glass-panel rounded-3xl p-6 space-y-5">
                    <!-- Step Indicator Pills -->
                    <div class="flex items-center gap-2 text-xs font-mono">
                        <span id="m1-pill-a" class="px-3 py-1 rounded-lg bg-cyan-500 text-slate-950 font-bold">Etapa A: Nome</span>
                        <i class="fa-solid fa-chevron-right text-slate-600"></i>
                        <span id="m1-pill-b" class="px-3 py-1 rounded-lg bg-slate-800 text-slate-400 font-semibold">Etapa B: Função</span>
                    </div>

                    <h3 id="m1-question-title" class="text-lg sm:text-xl font-bold text-white">
                        1. Qual é o nome desta peça de hardware?
                    </h3>

                    <!-- 3 Multiple Choice Options -->
                    <div id="m1-options" class="space-y-3">
                        <!-- Buttons injected here -->
                    </div>

                    <!-- Feedback & Continue Box -->
                    <div id="m1-feedback-box" class="hidden rounded-2xl p-4 space-y-3 border">
                        <p id="m1-feedback-msg" class="text-sm leading-relaxed"></p>
                        <div class="flex justify-end">
                            <button id="m1-continue-btn" onclick="handleMode1Continue()" class="px-5 py-2.5 rounded-xl font-bold text-sm transition flex items-center gap-2">
                                Continuar <i class="fa-solid fa-arrow-right"></i>
                            </button>
                        </div>
                    </div>
                </div>
            </div>

            <!-- End of Mode 1 Summary -->
            <div id="m1-summary" class="hidden glass-panel rounded-3xl p-8 text-center max-w-xl mx-auto space-y-5">
                <div class="w-16 h-16 rounded-2xl bg-cyan-500/20 border border-cyan-500/40 text-cyan-400 text-3xl flex items-center justify-center mx-auto">
                    <i class="fa-solid fa-award"></i>
                </div>
                <h3 class="text-2xl font-black text-white">Modo 1 Concluído!</h3>
                <p class="text-slate-300 text-sm">Você completou as 2 rodadas de identificação de nome e função.</p>
                <div class="bg-slate-950/80 border border-slate-800 rounded-2xl p-4 inline-block px-8">
                    <span class="text-xs font-mono text-slate-400 block">Pontuação neste Modo</span>
                    <span id="m1-final-score" class="text-3xl font-black font-mono text-cyan-400">0 pts</span>
                </div>
                <div class="flex flex-wrap justify-center gap-3 pt-2">
                    <button onclick="startMode1()" class="px-6 py-3 rounded-xl bg-cyan-500 hover:bg-cyan-400 text-slate-950 font-bold transition flex items-center gap-2">
                        <i class="fa-solid fa-rotate-right"></i> Jogar Novamente
                    </button>
                    <button onclick="showScreen('menu')" class="px-6 py-3 rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-bold border border-slate-700 transition">
                        Voltar ao Menu
                    </button>
                </div>
            </div>
        </section>

        <!-- =================================================================
             MODO 2: DIAGNÓSTICO TÉCNICO (MODO HISTÓRIA)
             ================================================================= -->
        <section id="screen-mode2" class="w-full max-w-5xl mx-auto hidden space-y-5">
            <!-- Top Navigation Bar inside Mode -->
            <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-800 pb-4">
                <button onclick="showScreen('menu')" class="px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs sm:text-sm font-bold border border-slate-700 flex items-center gap-2 transition">
                    <i class="fa-solid fa-arrow-left text-purple-400"></i> Voltar ao Menu
                </button>
                <div class="text-center">
                    <span class="text-xs font-mono text-purple-400 uppercase tracking-wider">Modo 2 • Suporte Técnico</span>
                    <h2 class="text-lg sm:text-xl font-extrabold text-white">Diagnóstico de Falhas no PC</h2>
                </div>
                <div class="bg-slate-900 px-3.5 py-1.5 rounded-xl border border-slate-800 font-mono text-sm">
                    Caso <strong id="m2-round" class="text-purple-400">1</strong> / 1
                </div>
            </div>

            <!-- Active Story Gameplay -->
            <div id="m2-play-area" class="space-y-5">
                <!-- Illustrated Scene Card -->
                <div class="glass-panel rounded-3xl p-5 md:p-6 grid grid-cols-1 md:grid-cols-12 gap-6 items-center border-purple-500/20">
                    <!-- Dynamic SVG Illustrated Scene: Person working -> PC Glitching with Sound & Specific Failure Screen -->
                    <div id="m2-scene-box" class="md:col-span-5 bg-slate-950/90 rounded-2xl p-4 border border-slate-800 flex flex-col items-center justify-center relative overflow-hidden">
                        <div class="w-full flex items-center justify-between text-[10px] font-mono text-slate-400 mb-1">
                            <span id="m2-scene-status" class="flex items-center gap-1.5">
                                <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span> Trabalhando...
                            </span>
                            <button onclick="replayMode2Glitch()" title="Rever falha" class="text-purple-400 hover:text-purple-300 underline">
                                <i class="fa-solid fa-rotate-right"></i> Rever falha
                            </button>
                        </div>

                        <div id="m2-svg-scene" class="w-full max-w-[280px] h-auto">
                            <!-- Dynamic SVG Scene injected by JS -->
                        </div>

                        <span id="m2-symptom-badge" class="mt-2 px-3 py-1 rounded-full bg-rose-500/20 border border-rose-500/40 text-rose-300 font-mono text-xs font-bold text-center">
                            Sintoma Crítico
                        </span>
                    </div>

                    <!-- Story & Symptoms -->
                    <div class="md:col-span-7 space-y-4">
                        <div class="flex items-center gap-3">
                            <span class="px-3 py-1 rounded-lg bg-purple-500/20 text-purple-300 font-mono text-xs font-bold">RELATO DO USUÁRIO</span>
                            <span id="m2-user-title" class="text-xs text-slate-400 font-mono">Estação de Trabalho</span>
                        </div>
                        <p id="m2-story-text" class="text-base md:text-lg text-slate-100 font-medium leading-relaxed bg-slate-950/60 p-4 rounded-2xl border border-slate-800">
                            "Descrição do problema..."
                        </p>
                        <div class="flex items-center gap-2 text-xs text-amber-300 font-semibold">
                            <i class="fa-solid fa-hand-pointer"></i>
                            <span>Clique abaixo na peça da bancada que precisa ser substituída para resolver o defeito:</span>
                        </div>
                    </div>
                </div>

                <!-- 6 Hardware Parts Bench to Pick From -->
                <div id="m2-bench-grid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-6 gap-3">
                    <!-- 6 clickable cards injected here -->
                </div>

                <!-- Feedback & Next Button -->
                <div id="m2-feedback-box" class="hidden rounded-2xl p-4 sm:p-5 border flex flex-col sm:flex-row items-center justify-between gap-4">
                    <p id="m2-feedback-msg" class="text-sm leading-relaxed"></p>
                    <button onclick="nextMode2Round()" class="w-full sm:w-auto px-6 py-2.5 rounded-xl bg-purple-500 hover:bg-purple-400 text-white font-bold text-sm transition flex-shrink-0">
                        Próximo Caso <i class="fa-solid fa-arrow-right ml-1"></i>
                    </button>
                </div>
            </div>

            <!-- End of Mode 2 Summary -->
            <div id="m2-summary" class="hidden glass-panel rounded-3xl p-8 text-center max-w-xl mx-auto space-y-5">
                <div class="w-16 h-16 rounded-2xl bg-purple-500/20 border border-purple-500/40 text-purple-400 text-3xl flex items-center justify-center mx-auto">
                    <i class="fa-solid fa-user-check"></i>
                </div>
                <h3 class="text-2xl font-black text-white">Diagnósticos Concluídos!</h3>
                <p class="text-slate-300 text-sm">Você analisou o chamado técnico e identificou a peça com defeito.</p>
                <div class="bg-slate-950/80 border border-slate-800 rounded-2xl p-4 inline-block px-8">
                    <span class="text-xs font-mono text-slate-400 block">Pontuação neste Modo</span>
                    <span id="m2-final-score" class="text-3xl font-black font-mono text-purple-400">0 pts</span>
                </div>
                <div class="flex flex-wrap justify-center gap-3 pt-2">
                    <button onclick="startMode2()" class="px-6 py-3 rounded-xl bg-purple-500 hover:bg-purple-400 text-white font-bold transition flex items-center gap-2">
                        <i class="fa-solid fa-rotate-right"></i> Jogar Novamente
                    </button>
                    <button onclick="showScreen('menu')" class="px-6 py-3 rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-bold border border-slate-700 transition">
                        Voltar ao Menu
                    </button>
                </div>
            </div>
        </section>

        <!-- =================================================================
             MODO 3: MONTE O PC (ARRASTAR E SOLTAR / DRAG-AND-DROP)
             ================================================================= -->
        <section id="screen-mode3" class="w-full max-w-6xl mx-auto hidden space-y-5">
            <!-- Top Navigation Bar inside Mode -->
            <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-800 pb-4">
                <button onclick="showScreen('menu')" class="px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs sm:text-sm font-bold border border-slate-700 flex items-center gap-2 transition">
                    <i class="fa-solid fa-arrow-left text-emerald-400"></i> Voltar ao Menu
                </button>
                <div class="text-center">
                    <span class="text-xs font-mono text-emerald-400 uppercase tracking-wider">Modo 3 • Prática de Bancada</span>
                    <h2 class="text-lg sm:text-xl font-extrabold text-white">Monte o Computador no Gabinete</h2>
                </div>
                <div class="bg-slate-900 px-3.5 py-1.5 rounded-xl border border-slate-800 font-mono text-sm">
                    Encaixadas: <strong id="m3-count" class="text-emerald-400">0</strong> / 6
                </div>
            </div>

            <!-- Toast Hint Banner for Wrong Drop -->
            <div id="m3-tip-banner" class="min-h-[38px] flex items-center justify-center">
                <p id="m3-tip-text" class="text-xs sm:text-sm font-mono text-slate-300 bg-slate-900/90 border border-slate-800 px-4 py-1.5 rounded-full">
                    <i class="fa-solid fa-hand-pointer text-emerald-400 mr-1.5"></i> Use as pistas dentro do gabinete para descobrir onde cada peça deve ser encaixada.
                </p>
            </div>

            <!-- Assembly Workspace: Cabinet (Left) + Bench (Right) -->
            <div id="m3-workspace" class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
                
                <!-- LEFT: Open Side View of PC Cabinet (8 Cols) -->
                <div class="lg:col-span-8 glass-panel rounded-3xl p-4 sm:p-6 flex flex-col justify-between">
                    <div class="flex items-center justify-between text-xs font-mono text-slate-400 mb-3">
                        <span><i class="fa-solid fa-computer mr-1.5 text-emerald-400"></i> VISTA LATERAL INTERNA DO GABINETE ATX</span>
                        <span id="m3-power-status" class="px-2.5 py-0.5 rounded-full bg-slate-800 text-slate-400 border border-slate-700">
                            <i class="fa-solid fa-power-off mr-1"></i> Desligado
                        </span>
                    </div>

                    <!-- Cabinet Interior Blueprint -->
                    <div class="cabinet-chassis relative w-full min-h-[370px] sm:min-h-[410px] bg-slate-950 rounded-2xl border-2 border-slate-700 p-3 sm:p-4 grid grid-cols-12 grid-rows-6 gap-2.5 transition-all">
                        
                        <!-- Decorative Front Case RGB Fans (Right edge inside cabinet) -->
                        <div class="col-span-1 row-span-6 col-start-12 bg-slate-900/90 rounded-xl border border-slate-800 flex flex-col items-center justify-around py-3">
                            <div class="w-6 h-6 rounded-full border border-slate-600 flex items-center justify-center text-slate-500">
                                <i class="fa-solid fa-fan fan-blade text-xs"></i>
                            </div>
                            <div class="w-6 h-6 rounded-full border border-slate-600 flex items-center justify-center text-slate-500">
                                <i class="fa-solid fa-fan fan-blade text-xs"></i>
                            </div>
                            <div class="w-6 h-6 rounded-full border border-slate-600 flex items-center justify-center text-slate-500">
                                <i class="fa-solid fa-fan fan-blade text-xs"></i>
                            </div>
                        </div>

                        <!-- SLOT 1: PLACA-MÃE (Base Tray Area - Top/Left) -->
                        <div data-slot="mobo" class="slot-zone col-span-3 row-span-4 col-start-1 row-start-1 border-2 border-dashed border-teal-500/60 bg-teal-950/20 rounded-xl p-2 flex flex-col items-center justify-center text-center">
                                                        <div class="slot-visual flex items-center justify-center w-12 h-10 text-teal-400/70">
                                <i class="fa-solid fa-chess-board text-2xl"></i>
                            </div>
                            <span class="text-[8px] sm:text-[9px] leading-tight font-semibold text-teal-200/90">Base onde os outros componentes se conectam</span>
                        </div>

                        <!-- SLOT 2: PROCESSADOR / CPU (Socket Center-Top) -->
                        <div data-slot="cpu" class="slot-zone col-span-4 row-span-2 col-start-4 row-start-1 border-2 border-dashed border-cyan-500/60 bg-cyan-950/20 rounded-xl p-2 flex flex-col items-center justify-center text-center">
                                                        <div class="slot-visual flex items-center justify-center w-10 h-8 text-cyan-400/70">
                                <i class="fa-solid fa-microchip text-xl"></i>
                            </div>
                            <span class="text-[8px] sm:text-[9px] leading-tight font-semibold text-cyan-200/90">Peça que executa instruções e cálculos</span>
                        </div>

                        <!-- SLOT 3: MEMÓRIA RAM (Vertical Slots Right of CPU) -->
                        <div data-slot="ram" class="slot-zone col-span-4 row-span-2 col-start-8 row-start-1 border-2 border-dashed border-purple-500/60 bg-purple-950/20 rounded-xl p-2 flex flex-col items-center justify-center text-center">
                                                        <div class="slot-visual flex items-center justify-center w-12 h-8 text-purple-400/70">
                                <i class="fa-solid fa-memory text-xl"></i>
                            </div>
                            <span class="text-[8px] sm:text-[9px] leading-tight font-semibold text-purple-200/90">Barras finas que ajudam nos programas abertos</span>
                        </div>

                        <!-- SLOT 4: PLACA DE VÍDEO / GPU (Horizontal PCIe x16) -->
                        <div data-slot="gpu" class="slot-zone col-span-5 row-span-2 col-start-4 row-start-3 border-2 border-dashed border-amber-500/60 bg-amber-950/20 rounded-xl p-2 flex flex-col items-center justify-center text-center">
                                                        <div class="slot-visual flex items-center justify-center w-14 h-8 text-amber-400/70">
                                <i class="fa-solid fa-gamepad text-xl"></i>
                            </div>
                            <span class="text-[8px] sm:text-[9px] leading-tight font-semibold text-amber-200/90">Encaixe longo para a peça que gera imagens</span>
                        </div>

                        <!-- SLOT 5: SSD (M.2 / Storage Bay) -->
                        <div data-slot="ssd" class="slot-zone col-span-3 row-span-2 col-start-9 row-start-3 border-2 border-dashed border-emerald-500/60 bg-emerald-950/20 rounded-xl p-2 flex flex-col items-center justify-center text-center">
                                                        <div class="slot-visual flex items-center justify-center w-12 h-8 text-emerald-400/70">
                                <i class="fa-solid fa-hard-drive text-xl"></i>
                            </div>
                            <span class="text-[8px] sm:text-[9px] leading-tight font-semibold text-emerald-200/90">Local para guardar sistema e arquivos</span>
                        </div>

                        <!-- SLOT 6: FONTE DE ALIMENTAÇÃO / PSU (Bottom PSU Shroud) -->
                        <div data-slot="psu" class="slot-zone col-span-11 row-span-2 col-start-1 row-start-5 border-2 border-dashed border-rose-500/60 bg-rose-950/20 rounded-xl px-4 py-2 flex items-center justify-between">
                            <div class="text-left flex-1 pr-3">
                                <span class="block text-[9px] sm:text-[10px] leading-tight font-semibold text-rose-200/90">Compartimento inferior: recebe a peça que distribui energia para todo o computador</span>
                            </div>
                            <div class="slot-visual flex items-center justify-center w-14 h-14 text-rose-400/70">
                                <i class="fa-solid fa-plug text-2xl"></i>
                            </div>
                        </div>

                    </div>
                </div>

                <!-- RIGHT: Workbench with 6 Draggable Pieces (4 Cols) -->
                <div class="lg:col-span-4 glass-panel rounded-3xl p-4 sm:p-5 flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between border-b border-slate-800 pb-3 mb-4">
                            <span class="text-xs font-mono font-bold text-slate-300 uppercase">
                                <i class="fa-solid fa-toolbox text-emerald-400 mr-1.5"></i> Bancada de Peças
                            </span>
                            <span class="text-[11px] text-slate-500 font-mono">6 itens</span>
                        </div>

                        <div id="m3-bench" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-2 gap-3">
                            <!-- 6 draggable items injected here -->
                        </div>
                    </div>

                    <!-- Victory Controls inside Mode 3 when PC turns on -->
                    <div id="m3-complete-box" class="hidden mt-4 pt-4 border-t border-emerald-500/30 text-center space-y-3">
                        <div class="p-3 rounded-2xl bg-emerald-500/15 border border-emerald-500/40">
                            <p class="text-sm font-extrabold text-emerald-300">
                                <i class="fa-solid fa-bolt mr-1"></i> PC Montado e Ligado com Sucesso!
                            </p>
                            <p class="text-xs text-slate-300 mt-1">LEDs acesos e ventoinhas em operação!</p>
                        </div>
                        <div class="flex flex-col sm:flex-row gap-2">
                            <button onclick="startMode3()" class="flex-1 py-2.5 px-3 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-bold text-xs transition">
                                <i class="fa-solid fa-rotate-right mr-1"></i> Montar Novamente
                            </button>
                            <button onclick="showScreen('menu')" class="flex-1 py-2.5 px-3 rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-bold text-xs border border-slate-700 transition">
                                Voltar ao Menu
                            </button>
                        </div>
                    </div>
                </div>

            </div>
        </section>

    </main>

    <!-- FOOTER -->
    <footer class="w-full text-center py-3 px-4 text-[11px] font-mono text-slate-500 border-t border-slate-900">
        Desafio do Hardware • Ferramenta Interativa para Apresentação de TI
    </footer>

    <!-- =====================================================================
         JAVASCRIPT: DADOS, ÁUDIO WEB API, LÓGICA DOS 3 MODOS E DRAG & DROP
         ===================================================================== -->
    <script>
        /* -------------------------------------------------------------------
           1. BANCO DE PEÇAS E ILUSTRAÇÕES SVG DETALHADAS (6 PEÇAS PRINCIPAIS)
           ------------------------------------------------------------------- */
        const HARDWARE_PARTS = [
            {
                id: 'mobo',
                image: 'placa-mae.png',
                name: 'Placa-mãe',
                shortName: 'Placa-mãe',
                svg: `<svg viewBox="0 0 120 120" class="w-full h-full">
                    <rect x="14" y="10" width="92" height="100" rx="6" fill="#0f172a" stroke="#14b8a6" stroke-width="3"/>
                    <!-- CPU Socket -->
                    <rect x="34" y="24" width="28" height="28" rx="3" fill="#1e293b" stroke="#00f0ff" stroke-width="2"/>
                    <rect x="40" y="30" width="16" height="16" fill="#0f172a"/>
                    <!-- RAM Slots -->
                    <rect x="74" y="20" width="5" height="38" rx="1" fill="#a855f7"/>
                    <rect x="84" y="20" width="5" height="38" rx="1" fill="#a855f7"/>
                    <!-- PCIe x16 Slot -->
                    <rect x="28" y="68" width="58" height="7" rx="1.5" fill="#f59e0b"/>
                    <rect x="28" y="82" width="42" height="5" rx="1" fill="#64748b"/>
                    <!-- Chipset Heatsink -->
                    <rect x="74" y="78" width="22" height="22" rx="3" fill="#115e59" stroke="#2dd4bf" stroke-width="1.5"/>
                    <!-- Back I/O Shield -->
                    <rect x="14" y="18" width="8" height="34" fill="#94a3b8"/>
                </svg>`,
                correctFunction: 'Interliga e permite a comunicação elétrica e lógica entre todas as peças do computador.',
                wrongFunctions: [
                    'Converte a energia alternada da tomada (110V/220V) para alimentar as peças.',
                    'Armazena permanentemente o sistema operacional, fotos e documentos.'
                ],
                slotTip: 'Encaixe no espaço grande localizado à esquerda.'
            },
            {
                id: 'cpu',
                image: 'processador.png',
                name: 'Processador (CPU)',
                shortName: 'CPU',
                svg: `<svg viewBox="0 0 120 120" class="w-full h-full">
                    <!-- Metallic IHS -->
                    <rect x="22" y="22" width="76" height="76" rx="10" fill="#334155" stroke="#94a3b8" stroke-width="2.5"/>
                    <rect x="34" y="34" width="52" height="52" rx="5" fill="#0f172a" stroke="#00f0ff" stroke-width="2"/>
                    <!-- Circuit Cores -->
                    <rect x="43" y="43" width="14" height="14" rx="2" fill="#00f0ff" opacity="0.8"/>
                    <rect x="63" y="43" width="14" height="14" rx="2" fill="#38bdf8" opacity="0.8"/>
                    <rect x="43" y="63" width="14" height="14" rx="2" fill="#38bdf8" opacity="0.8"/>
                    <rect x="63" y="63" width="14" height="14" rx="2" fill="#00f0ff" opacity="0.8"/>
                    <!-- Gold Alignment Triangle & Pins -->
                    <polygon points="26,26 33,26 26,33" fill="#f59e0b"/>
                    <path d="M 15 38 H 22 M 15 54 H 22 M 15 70 H 22 M 98 38 H 105 M 98 54 H 105 M 98 70 H 105 M 38 15 V 22 M 54 15 V 22 M 70 15 V 22 M 38 98 V 105 M 54 98 V 105 M 70 98 V 105" stroke="#f59e0b" stroke-width="2.5" stroke-linecap="round"/>
                </svg>`,
                correctFunction: 'Executa instruções, cálculos lógicos e processa todos os dados como o "cérebro" do PC.',
                wrongFunctions: [
                    'Gera exclusivamente imagens 3D e envia sinal HDMI para o monitor.',
                    'Guarda arquivos pessoais mesmo quando o computador fica fora da tomada.'
                ],
                slotTip: 'Encaixe no espaço superior, ao lado da placa-mãe.'
            },
            {
                id: 'ram',
                image: 'memoria-ram.png',
                name: 'Memória RAM',
                shortName: 'Memória RAM',
                svg: `<svg viewBox="0 0 130 70" class="w-full h-full">
                    <!-- PCB Stick -->
                    <rect x="10" y="16" width="110" height="36" rx="4" fill="#1e1b4b" stroke="#a855f7" stroke-width="2.5"/>
                    <!-- Memory Chips -->
                    <rect x="20" y="23" width="16" height="20" rx="1.5" fill="#0f172a" stroke="#c084fc" stroke-width="1"/>
                    <rect x="43" y="23" width="16" height="20" rx="1.5" fill="#0f172a" stroke="#c084fc" stroke-width="1"/>
                    <rect x="68" y="23" width="16" height="20" rx="1.5" fill="#0f172a" stroke="#c084fc" stroke-width="1"/>
                    <rect x="91" y="23" width="16" height="20" rx="1.5" fill="#0f172a" stroke="#c084fc" stroke-width="1"/>
                    <!-- Gold Contact Pins + Notch -->
                    <path d="M 16 52 H 60 M 68 52 H 114" stroke="#f59e0b" stroke-width="4.5" stroke-dasharray="3,2"/>
                </svg>`,
                correctFunction: 'Armazena temporariamente e em altíssima velocidade os dados dos programas abertos no momento.',
                wrongFunctions: [
                    'Fornece corrente elétrica contínua de 12V para a placa de vídeo.',
                    'Resfria o gabinete puxando ar frio pela parte frontal.'
                ],
                slotTip: 'Encaixe no espaço superior direito.'
            },
            {
                id: 'ssd',
                image: 'ssd.png',
                name: 'SSD',
                shortName: 'SSD',
                svg: `<svg viewBox="0 0 120 65" class="w-full h-full">
                    <!-- NVMe / SSD Enclosure -->
                    <rect x="10" y="14" width="100" height="36" rx="5" fill="#064e3b" stroke="#10b981" stroke-width="2.5"/>
                    <!-- NAND Flash & Controller -->
                    <rect x="26" y="21" width="22" height="22" rx="2" fill="#0f172a" stroke="#34d399" stroke-width="1.2"/>
                    <rect x="54" y="21" width="22" height="22" rx="2" fill="#0f172a" stroke="#34d399" stroke-width="1.2"/>
                    <rect x="82" y="24" width="14" height="16" rx="2" fill="#0f172a" stroke="#10b981" stroke-width="1"/>
                    <!-- M.2 Gold Connector -->
                    <path d="M 110 20 V 44" stroke="#f59e0b" stroke-width="4" stroke-dasharray="3,1.5"/>
                    <circle cx="16" cy="32" r="3.5" fill="#0f172a" stroke="#10b981" stroke-width="1.5"/>
                </svg>`,
                correctFunction: 'Armazena de forma permanente o sistema operacional, jogos e arquivos com acesso ultrarrápido.',
                wrongFunctions: [
                    'Executa os cálculos matemáticos e instruções lógicas do sistema.',
                    'Interliga os cabos de rede e portas USB traseiras.'
                ],
                slotTip: 'Encaixe no espaço localizado à direita.'
            },
            {
                id: 'gpu',
                image: 'placa-de-video.png',
                name: 'Placa de Vídeo (GPU)',
                shortName: 'GPU',
                svg: `<svg viewBox="0 0 130 80" class="w-full h-full">
                    <!-- Shroud Body -->
                    <rect x="12" y="14" width="104" height="50" rx="7" fill="#1e1b4b" stroke="#f59e0b" stroke-width="2.5"/>
                    <!-- Dual Cooling Fans -->
                    <circle cx="44" cy="39" r="17" fill="#0f172a" stroke="#fbbf24" stroke-width="2"/>
                    <path d="M 44 26 V 52 M 31 39 H 57 M 35 30 L 53 48 M 53 30 L 35 48" stroke="#f59e0b" stroke-width="1.8"/>
                    <circle cx="86" cy="39" r="17" fill="#0f172a" stroke="#fbbf24" stroke-width="2"/>
                    <path d="M 86 26 V 52 M 73 39 H 99 M 77 30 L 95 48 M 95 30 L 77 48" stroke="#f59e0b" stroke-width="1.8"/>
                    <!-- PCIe Gold Connector -->
                    <rect x="34" y="64" width="54" height="6" rx="1.5" fill="#f59e0b"/>
                    <!-- Rear Bracket -->
                    <rect x="8" y="10" width="5" height="62" rx="1" fill="#94a3b8"/>
                </svg>`,
                correctFunction: 'Processa gráficos, vídeos e renderização 3D para exibir imagens no monitor.',
                wrongFunctions: [
                    'Armazena dados temporários enquanto o navegador está aberto.',
                    'Regula a tensão elétrica vinda da tomada residencial.'
                ],
                slotTip: 'Encaixe no espaço comprido da região central.'
            },
            {
                id: 'psu',
                image: 'fonte-de-alimentacao.png',
                name: 'Fonte de Alimentação',
                shortName: 'Fonte (PSU)',
                svg: `<svg viewBox="0 0 120 90" class="w-full h-full">
                    <!-- Steel Box -->
                    <rect x="18" y="14" width="84" height="62" rx="6" fill="#1e293b" stroke="#f43f5e" stroke-width="2.5"/>
                    <!-- Fan Grill -->
                    <circle cx="56" cy="45" r="22" fill="#0f172a" stroke="#64748b" stroke-width="2"/>
                    <circle cx="56" cy="45" r="14" fill="none" stroke="#f43f5e" stroke-width="1.5" stroke-dasharray="3,2"/>
                    <circle cx="56" cy="45" r="5" fill="#f43f5e"/>
                    <!-- AC Power Plug & Switch -->
                    <rect x="86" y="24" width="10" height="16" rx="1" fill="#090d16" stroke="#94a3b8"/>
                    <rect x="88" y="48" width="6" height="10" rx="1" fill="#f43f5e"/>
                    <!-- Power Cables -->
                    <path d="M 18 52 C 6 52, 6 72, 2 76" stroke="#f59e0b" stroke-width="3.5" fill="none"/>
                    <path d="M 18 58 C 8 58, 8 78, 4 82" stroke="#f43f5e" stroke-width="3.5" fill="none"/>
                </svg>`,
                correctFunction: 'Converte a energia elétrica da tomada (AC) em tensões contínuas (DC) para alimentar todo o PC.',
                wrongFunctions: [
                    'Executa os programas e controla a velocidade do mouse.',
                    'Guarda o sistema operacional Windows e os aplicativos instalados.'
                ],
                slotTip: 'Encaixe no espaço comprido da parte inferior.'
            }
        ];

        /* -------------------------------------------------------------------
           2. BANCO DE CASOS DO MODO 2 (7 SITUAÇÕES-PROBLEMA ALEATÓRIAS)
           ------------------------------------------------------------------- */
        const DIAGNOSIS_CASES = [
            {
                userTitle: 'Estação de Escritório • Chamado #101',
                symptom: 'Queda de Energia / PC Apagou Total',
                visualType: 'power_outage',
                story: 'O usuário estava digitando uma planilha importante quando houve um estalo seco (queda de energia interna). O monitor apagou, os LEDs do gabinete morreram e o PC não dá nenhum sinal de vida.',
                faultyPartId: 'psu',
                explanation: 'Quando ocorre um estalo e apagão elétrico total sem nenhum LED ou ventoinha ligar, a Fonte de Alimentação queimou e interrompeu a energia.'
            },
            {
                userTitle: 'Workstation de Edição • Chamado #102',
                symptom: 'Tela Azul da Morte (BSOD)',
                visualType: 'bsod',
                story: 'Enquanto editava várias abas e arquivos pesados, o computador travou com um barulho robótico e exibiu uma Tela Azul (BSOD) com o código "MEMORY_MANAGEMENT".',
                faultyPartId: 'ram',
                explanation: 'A Tela Azul (BSOD) com erro de gerenciamento de memória ocorre quando os módulos da Memória RAM falham ao armazenar dados ativos.'
            },
            {
                userTitle: 'Setup de Design 3D • Chamado #103',
                symptom: 'PC Ligado, Mas Monitor Sem Sinal',
                visualType: 'no_signal',
                story: 'O gabinete está aceso e com as ventoinhas girando, mas no meio do trabalho a tela ficou preta exibindo apenas o aviso "Sem Sinal de Vídeo / No Signal".',
                faultyPartId: 'gpu',
                explanation: 'Quando o computador permanece energizado mas interrompe o envio de imagem para o monitor, o defeito está na Placa de Vídeo (GPU).'
            },
            {
                userTitle: 'PC de Renderização • Chamado #104',
                symptom: 'Superaquecimento e Alerta Térmico',
                visualType: 'overheat',
                story: 'Durante cálculos pesados de renderização, a temperatura interna disparou para 100°C, o gabinete começou a soltar calor intenso e o PC desligou por proteção térmica.',
                faultyPartId: 'cpu',
                explanation: 'O Processador (CPU) concentra o processamento lógico; superaquecimento extremo ou falha térmica no chip central força o desligamento imediato.'
            },
            {
                userTitle: 'Computador Administrativo • Chamado #105',
                symptom: 'Travamento & Erro "Boot Device Not Found"',
                visualType: 'disk_error',
                story: 'Ao tentar salvar um documento, o sistema congelou por completo e reiniciou exibindo uma tela preta com o erro crítico: "Boot Device Not Found - Disco não encontrado".',
                faultyPartId: 'ssd',
                explanation: 'O congelamento durante a gravação de arquivos seguido de erro de disco de inicialização indica falha na unidade de armazenamento (SSD).'
            },
            {
                userTitle: 'PC Gamer • Chamado #106',
                symptom: 'Artefatos Gráficos Coloridos na Tela',
                visualType: 'artifacts',
                story: 'No meio de uma modelagem 3D, a tela ficou tomada por blocos roxos, linhas distorcidas e falhas nas texturas antes de congelar a imagem.',
                faultyPartId: 'gpu',
                explanation: 'Artefatos coloridos e distorções geométricas na tela são sintomas clássicos de falha nas memórias ou chip gráfico da Placa de Vídeo (GPU).'
            },
            {
                userTitle: 'Laboratório de TI • Chamado #107',
                symptom: 'Curto nos Barramentos e Portas USB',
                visualType: 'mobo_short',
                story: 'Um curto-circuito no chipset principal fez todas as portas USB, teclado, mouse e conexão de rede pararem de responder instantaneamente.',
                faultyPartId: 'mobo',
                explanation: 'Como a Placa-mãe interliga todas as portas de entrada/saída e barramentos de comunicação, sua troca é necessária.'
            }
        ];

        /* -------------------------------------------------------------------
           3. EFEITOS SONOROS VIA WEB AUDIO API (SEM ARQUIVOS EXTERNOS)
           ------------------------------------------------------------------- */
        const AudioFX = {
            ctx: null,
            muted: false,
            init() {
                if (!this.ctx) {
                    const AudioContext = window.AudioContext || window.webkitAudioContext;
                    if (AudioContext) this.ctx = new AudioContext();
                }
                if (this.ctx && this.ctx.state === 'suspended') {
                    this.ctx.resume();
                }
            },
            playGlitchCrash() {
                if (this.muted) return;
                this.init();
                if (!this.ctx) return;
                const now = this.ctx.currentTime;

                // Som de falha/curto + queda de rotação do PC pifando
                const osc1 = this.ctx.createOscillator();
                const osc2 = this.ctx.createOscillator();
                const gain = this.ctx.createGain();

                osc1.type = 'sawtooth';
                osc2.type = 'square';

                osc1.frequency.setValueAtTime(280, now);
                osc1.frequency.exponentialRampToValueAtTime(52, now + 0.55);

                osc2.frequency.setValueAtTime(145, now);
                osc2.frequency.linearRampToValueAtTime(40, now + 0.55);

                gain.gain.setValueAtTime(0.18, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.6);

                osc1.connect(gain);
                osc2.connect(gain);
                gain.connect(this.ctx.destination);

                osc1.start(now);
                osc2.start(now);
                osc1.stop(now + 0.6);
                osc2.stop(now + 0.6);
            },
            playSuccess() {
                if (this.muted) return;
                this.init();
                if (!this.ctx) return;
                const now = this.ctx.currentTime;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(523.25, now); // C5
                osc.frequency.exponentialRampToValueAtTime(783.99, now + 0.16); // G5
                gain.gain.setValueAtTime(0.18, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.3);
                osc.connect(gain);
                gain.connect(this.ctx.destination);
                osc.start(now);
                osc.stop(now + 0.3);
            },
            playError() {
                if (this.muted) return;
                this.init();
                if (!this.ctx) return;
                const now = this.ctx.currentTime;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.type = 'sawtooth';
                osc.frequency.setValueAtTime(190, now);
                osc.frequency.linearRampToValueAtTime(115, now + 0.25);
                gain.gain.setValueAtTime(0.16, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.28);
                osc.connect(gain);
                gain.connect(this.ctx.destination);
                osc.start(now);
                osc.stop(now + 0.28);
            },
            playSnap() {
                if (this.muted) return;
                this.init();
                if (!this.ctx) return;
                const now = this.ctx.currentTime;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.type = 'triangle';
                osc.frequency.setValueAtTime(320, now);
                osc.frequency.exponentialRampToValueAtTime(880, now + 0.09);
                gain.gain.setValueAtTime(0.22, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.12);
                osc.connect(gain);
                gain.connect(this.ctx.destination);
                osc.start(now);
                osc.stop(now + 0.12);
            },
            playPowerOn() {
                if (this.muted) return;
                this.init();
                if (!this.ctx) return;
                const now = this.ctx.currentTime;
                const notes = [440, 554.37, 659.25, 880];
                notes.forEach((freq, idx) => {
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(freq, now + idx * 0.08);
                    gain.gain.setValueAtTime(0.15, now + idx * 0.08);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + idx * 0.08 + 0.35);
                    osc.connect(gain);
                    gain.connect(this.ctx.destination);
                    osc.start(now + idx * 0.08);
                    osc.stop(now + idx * 0.08 + 0.35);
                });
            }
        };

        function toggleAudio() {
            AudioFX.muted = !AudioFX.muted;
            const icon = document.getElementById('icon-sound');
            if (AudioFX.muted) {
                icon.className = 'fa-solid fa-volume-xmark text-slate-500';
            } else {
                icon.className = 'fa-solid fa-volume-high text-cyan-400';
                AudioFX.playSuccess();
            }
        }

        /* -------------------------------------------------------------------
           4. ESTADO GLOBAL E NAVEGAÇÃO ENTRE TELAS
           ------------------------------------------------------------------- */
        let globalScore = 0;

        function addGlobalScore(pts) {
            globalScore = Math.max(0, globalScore + pts);
            document.getElementById('global-score').innerText = globalScore;
        }

        function showScreen(screenName) {
            AudioFX.init();
            const screens = ['screen-menu', 'screen-mode1', 'screen-mode2', 'screen-mode3'];
            screens.forEach(id => document.getElementById(id).classList.add('hidden'));
            document.getElementById(`screen-${screenName}`).classList.remove('hidden');
        }

        function shuffleArray(arr) {
            return [...arr].sort(() => Math.random() - 0.5);
        }

        /* -------------------------------------------------------------------
           5. MODO 1: IDENTIFIQUE A PEÇA (2 ETAPAS POR RODADA • 5 RODADAS)
           ------------------------------------------------------------------- */
        let m1State = {
            rounds: [],
            currentRound: 0,
            step: 'A', // 'A' = Nome, 'B' = Função
            modeScore: 0
        };

        function startMode1() {
            showScreen('mode1');
            m1State.rounds = shuffleArray(HARDWARE_PARTS).slice(0, 2);
            m1State.currentRound = 0;
            m1State.modeScore = 0;

            document.getElementById('m1-play-area').classList.remove('hidden');
            document.getElementById('m1-summary').classList.add('hidden');
            loadMode1StepA();
        }

        function loadMode1StepA() {
            m1State.step = 'A';
            const part = m1State.rounds[m1State.currentRound];

            document.getElementById('m1-round').innerText = m1State.currentRound + 1;
            const illustrationBox = document.getElementById('m1-svg-box');
            illustrationBox.innerHTML = '';
            const partImage = document.createElement('img');
            partImage.src = `imagens/${part.image}`;
            partImage.alt = `Imagem da peça: ${part.name}`;
            partImage.className = 'w-full h-full object-contain';
            partImage.onerror = () => {
                // Se a imagem ainda não foi adicionada à pasta, usa a ilustração SVG original.
                illustrationBox.innerHTML = part.svg;
            };
            illustrationBox.appendChild(partImage);
            document.getElementById('m1-revealed-badge').classList.add('hidden');
            document.getElementById('m1-sub-caption').innerText = 'Observe atentamente o componente ilustrado';

            // Pills UI
            document.getElementById('m1-pill-a').className = 'px-3 py-1 rounded-lg bg-cyan-500 text-slate-950 font-bold';
            document.getElementById('m1-pill-b').className = 'px-3 py-1 rounded-lg bg-slate-800 text-slate-400 font-semibold';

            document.getElementById('m1-question-title').innerText = 'Etapa A: Qual é o nome desta peça?';
            document.getElementById('m1-feedback-box').classList.add('hidden');

            // Generate 3 options (1 correct + 2 random wrong)
            const wrongParts = shuffleArray(HARDWARE_PARTS.filter(p => p.id !== part.id)).slice(0, 2);
            const options = shuffleArray([part, ...wrongParts]);

            const optionsContainer = document.getElementById('m1-options');
            optionsContainer.innerHTML = '';

            options.forEach(opt => {
                const btn = document.createElement('button');
                btn.className = 'w-full p-3.5 rounded-xl bg-slate-900/90 hover:bg-slate-800 border border-slate-700 hover:border-cyan-400 text-left font-bold text-sm text-slate-100 transition flex items-center justify-between';
                btn.innerHTML = `<span>${opt.name}</span><i class="fa-regular fa-circle text-slate-600"></i>`;
                btn.onclick = () => checkMode1StepA(opt.id === part.id, btn, part);
                optionsContainer.appendChild(btn);
            });
        }

        function checkMode1StepA(isCorrect, clickedBtn, part) {
            // Lock buttons
            document.querySelectorAll('#m1-options button').forEach(b => b.classList.add('pointer-events-none', 'opacity-70'));
            clickedBtn.classList.remove('opacity-70');

            // Reveal name badge on the card
            const badge = document.getElementById('m1-revealed-badge');
            badge.innerText = part.name;
            badge.classList.remove('hidden');

            const fbBox = document.getElementById('m1-feedback-box');
            const fbMsg = document.getElementById('m1-feedback-msg');
            const contBtn = document.getElementById('m1-continue-btn');

            fbBox.classList.remove('hidden');

            if (isCorrect) {
                AudioFX.playSuccess();
                m1State.modeScore += 50;
                addGlobalScore(50);
                clickedBtn.className = 'w-full p-3.5 rounded-xl bg-emerald-950/80 border-2 border-emerald-400 text-left font-bold text-sm text-emerald-200 flex items-center justify-between';
                clickedBtn.innerHTML = `<span>${part.name}</span><i class="fa-solid fa-circle-check text-emerald-400"></i>`;

                fbBox.className = 'rounded-2xl p-4 space-y-3 border bg-emerald-950/60 border-emerald-500/40 text-emerald-200';
                fbMsg.innerHTML = `<strong>Muito bem!</strong> Você acertou: esta peça é o(a) <strong>${part.name}</strong> (+50 pts). Agora vamos descobrir sua função!`;
                contBtn.className = 'px-5 py-2.5 rounded-xl font-bold text-sm bg-emerald-500 hover:bg-emerald-400 text-slate-950 transition flex items-center gap-2';
            } else {
                AudioFX.playError();
                clickedBtn.className = 'w-full p-3.5 rounded-xl bg-rose-950/80 border-2 border-rose-500 text-left font-bold text-sm text-rose-200 flex items-center justify-between';
                clickedBtn.innerHTML = `<span>${clickedBtn.innerText}</span><i class="fa-solid fa-circle-xmark text-rose-400"></i>`;

                fbBox.className = 'rounded-2xl p-4 space-y-3 border bg-rose-950/60 border-rose-500/40 text-rose-200';
                fbMsg.innerHTML = `<strong>Ops! Não foi dessa vez.</strong> O nome correto desta peça é <strong>${part.name}</strong>. Vamos para a Etapa B!`;
                contBtn.className = 'px-5 py-2.5 rounded-xl font-bold text-sm bg-cyan-500 hover:bg-cyan-400 text-slate-950 transition flex items-center gap-2';
            }
        }

        function loadMode1StepB() {
            m1State.step = 'B';
            const part = m1State.rounds[m1State.currentRound];

            // Pills UI
            document.getElementById('m1-pill-a').className = 'px-3 py-1 rounded-lg bg-slate-800 text-emerald-400 font-semibold';
            document.getElementById('m1-pill-b').className = 'px-3 py-1 rounded-lg bg-purple-500 text-white font-bold';

            document.getElementById('m1-sub-caption').innerText = `Peça identificada: ${part.name}`;
            document.getElementById('m1-question-title').innerText = `Etapa B: Qual é a principal função do(a) ${part.name}?`;
            document.getElementById('m1-feedback-box').classList.add('hidden');

            const funcOptions = shuffleArray([
                { text: part.correctFunction, correct: true },
                { text: part.wrongFunctions[0], correct: false },
                { text: part.wrongFunctions[1], correct: false }
            ]);

            const optionsContainer = document.getElementById('m1-options');
            optionsContainer.innerHTML = '';

            funcOptions.forEach(opt => {
                const btn = document.createElement('button');
                btn.className = 'w-full p-3.5 rounded-xl bg-slate-900/90 hover:bg-slate-800 border border-slate-700 hover:border-purple-400 text-left text-xs sm:text-sm font-medium text-slate-100 transition flex items-center justify-between gap-3';
                btn.innerHTML = `<span>${opt.text}</span><i class="fa-regular fa-circle text-slate-600 flex-shrink-0"></i>`;
                btn.onclick = () => checkMode1StepB(opt.correct, btn, part);
                optionsContainer.appendChild(btn);
            });
        }

        function checkMode1StepB(isCorrect, clickedBtn, part) {
            document.querySelectorAll('#m1-options button').forEach(b => b.classList.add('pointer-events-none', 'opacity-70'));
            clickedBtn.classList.remove('opacity-70');

            const fbBox = document.getElementById('m1-feedback-box');
            const fbMsg = document.getElementById('m1-feedback-msg');
            const contBtn = document.getElementById('m1-continue-btn');

            fbBox.classList.remove('hidden');
            contBtn.innerHTML = m1State.currentRound < m1State.rounds.length - 1
                ? `Próxima Peça <i class="fa-solid fa-arrow-right"></i>`
                : `Ver Resultado <i class="fa-solid fa-flag-checkered"></i>`;

            if (isCorrect) {
                AudioFX.playSuccess();
                m1State.modeScore += 50;
                addGlobalScore(50);
                clickedBtn.className = 'w-full p-3.5 rounded-xl bg-emerald-950/80 border-2 border-emerald-400 text-left text-xs sm:text-sm font-semibold text-emerald-200 flex items-center justify-between gap-3';

                fbBox.className = 'rounded-2xl p-4 space-y-3 border bg-emerald-950/60 border-emerald-500/40 text-emerald-200';
                fbMsg.innerHTML = `<strong>Excelente!</strong> Você dominou a função do(a) <strong>${part.name}</strong>: ${part.correctFunction} (+50 pts)`;
                contBtn.className = 'px-5 py-2.5 rounded-xl font-bold text-sm bg-emerald-500 hover:bg-emerald-400 text-slate-950 transition flex items-center gap-2';
            } else {
                AudioFX.playError();
                clickedBtn.className = 'w-full p-3.5 rounded-xl bg-rose-950/80 border-2 border-rose-500 text-left text-xs sm:text-sm font-semibold text-rose-200 flex items-center justify-between gap-3';

                fbBox.className = 'rounded-2xl p-4 space-y-3 border bg-rose-950/60 border-rose-500/40 text-rose-200';
                fbMsg.innerHTML = `<strong>Atenção à função!</strong> A função principal do(a) <strong>${part.name}</strong> é: <em>"${part.correctFunction}"</em>`;
                contBtn.className = 'px-5 py-2.5 rounded-xl font-bold text-sm bg-purple-500 hover:bg-purple-400 text-white transition flex items-center gap-2';
            }
        }

        function handleMode1Continue() {
            if (m1State.step === 'A') {
                loadMode1StepB();
            } else {
                m1State.currentRound++;
                if (m1State.currentRound < m1State.rounds.length) {
                    loadMode1StepA();
                } else {
                    document.getElementById('m1-play-area').classList.add('hidden');
                    document.getElementById('m1-summary').classList.remove('hidden');
                    document.getElementById('m1-final-score').innerText = `${m1State.modeScore} pts`;
                }
            }
        }

        /* -------------------------------------------------------------------
           6. MODO 2: DIAGNÓSTICO TÉCNICO (MODO HISTÓRIA • 1 CASO)
           ------------------------------------------------------------------- */
        let m2State = {
            cases: [],
            currentRound: 0,
            modeScore: 0
        };

        function startMode2() {
            showScreen('mode2');
            m2State.cases = shuffleArray(DIAGNOSIS_CASES).slice(0, 1);
            m2State.currentRound = 0;
            m2State.modeScore = 0;

            document.getElementById('m2-play-area').classList.remove('hidden');
            document.getElementById('m2-summary').classList.add('hidden');
            loadMode2Round();
        }

        function loadMode2Round() {
            const currentCase = m2State.cases[m2State.currentRound];
            document.getElementById('m2-round').innerText = m2State.currentRound + 1;
            document.getElementById('m2-user-title').innerText = currentCase.userTitle;
            document.getElementById('m2-symptom-badge').innerText = currentCase.symptom;
            document.getElementById('m2-story-text').innerText = `"${currentCase.story}"`;
            document.getElementById('m2-feedback-box').classList.add('hidden');

            // Renderiza cena inicial trabalhando e dispara a falha com barulho
            triggerMode2FailureScene(currentCase);

            // Render all 6 hardware pieces on the bench to choose from
            const benchGrid = document.getElementById('m2-bench-grid');
            benchGrid.innerHTML = '';

            HARDWARE_PARTS.forEach(part => {
                const card = document.createElement('button');
                card.className = 'glass-panel p-3.5 rounded-2xl hover:border-purple-400 hover:-translate-y-1 transition flex flex-col items-center text-center gap-2 group';
                const imageBox = document.createElement('div');
                imageBox.className = 'w-16 h-16 flex items-center justify-center group-hover:scale-105 transition';

                const partImage = document.createElement('img');
                partImage.src = `imagens/${part.image}`;
                partImage.alt = `Imagem da peça: ${part.name}`;
                partImage.className = 'w-full h-full object-contain';
                partImage.onerror = () => {
                    // Se o PNG não existir, mantém a ilustração SVG original como alternativa.
                    imageBox.innerHTML = part.svg;
                };
                imageBox.appendChild(partImage);

                const partLabel = document.createElement('span');
                partLabel.className = 'text-xs font-bold text-slate-200 leading-tight';
                partLabel.textContent = part.name;

                card.appendChild(imageBox);
                card.appendChild(partLabel);
                card.onclick = () => checkMode2Choice(part.id, card, currentCase);
                benchGrid.appendChild(card);
            });
        }

        function buildSceneSVG(state, visualType) {
            const isWorking = state === 'working';
            let screenContent = '';
            let towerExtras = '';
            let personMood = '';

            if (isWorking) {
                // Tela normal de trabalho (código/planilha)
                screenContent = `
                    <rect x="115" y="46" width="68" height="44" rx="2" fill="#0f172a"/>
                    <rect x="120" y="52" width="35" height="4" rx="1" fill="#38bdf8"/>
                    <rect x="120" y="60" width="52" height="3" rx="1" fill="#34d399"/>
                    <rect x="120" y="67" width="44" height="3" rx="1" fill="#a855f7"/>
                    <rect x="120" y="74" width="56" height="3" rx="1" fill="#64748b"/>
                `;
                towerExtras = `<circle cx="218" cy="68" r="3" fill="#10b981"/>`;
                personMood = `
                    <!-- Braços digitando no teclado -->
                    <path d="M 74 102 L 106 124" stroke="#6366f1" stroke-width="6" stroke-linecap="round"/>
                `;
            } else {
                // Tela e gabinete pifando conforme o tipo de defeito
                personMood = `
                    <!-- Braços levantados de susto + balão de alerta -->
                    <path d="M 72 102 L 92 84" stroke="#6366f1" stroke-width="6" stroke-linecap="round"/>
                    <circle cx="94" cy="36" r="13" fill="#f43f5e"/>
                    <text x="94" y="42" text-anchor="middle" fill="#fff" font-weight="bold" font-size="15">!</text>
                `;

                if (visualType === 'bsod') {
                    screenContent = `
                        <rect x="115" y="46" width="68" height="44" rx="2" fill="#1d4ed8"/>
                        <text x="121" y="60" fill="#ffffff" font-family="monospace" font-size="11" font-weight="bold">:(</text>
                        <rect x="121" y="65" width="48" height="2.5" fill="#93c5fd"/>
                        <rect x="121" y="71" width="38" height="2.5" fill="#93c5fd"/>
                        <text x="121" y="83" fill="#dbeafe" font-family="monospace" font-size="6.5">BSOD: STOP_ERR</text>
                    `;
                    towerExtras = `<circle cx="218" cy="68" r="3" fill="#f59e0b"/>`;
                } else if (visualType === 'power_outage') {
                    screenContent = `
                        <rect x="115" y="46" width="68" height="44" rx="2" fill="#020617"/>
                        <path d="M 149 56 L 143 68 H 151 L 146 80" stroke="#f59e0b" stroke-width="2.2" fill="none" stroke-linecap="round"/>
                    `;
                    towerExtras = `
                        <circle cx="218" cy="68" r="3" fill="#334155"/>
                        <path d="M 225 46 L 236 36 M 237 54 L 249 50 M 214 44 L 210 32" stroke="#f59e0b" stroke-width="2.5" stroke-linecap="round"/>
                    `;
                } else if (visualType === 'no_signal') {
                    screenContent = `
                        <rect x="115" y="46" width="68" height="44" rx="2" fill="#090d16"/>
                        <rect x="126" y="60" width="46" height="16" rx="2" fill="#1e293b" stroke="#f43f5e" stroke-width="1"/>
                        <text x="149" y="70" text-anchor="middle" fill="#fda4af" font-family="monospace" font-size="6.5" font-weight="bold">NO SIGNAL</text>
                    `;
                    towerExtras = `<circle cx="218" cy="68" r="3" fill="#10b981"/>`;
                } else if (visualType === 'overheat') {
                    screenContent = `
                        <rect x="115" y="46" width="68" height="44" rx="2" fill="#450a0a"/>
                        <text x="149" y="66" text-anchor="middle" fill="#fca5a5" font-family="monospace" font-size="8" font-weight="bold">TEMP 100°C</text>
                        <text x="149" y="78" text-anchor="middle" fill="#f87171" font-family="monospace" font-size="6.5">SHUTDOWN!</text>
                    `;
                    towerExtras = `
                        <circle cx="218" cy="68" r="3" fill="#ef4444"/>
                        <circle cx="216" cy="44" r="6" fill="#94a3b8" class="animate-smoke"/>
                        <circle cx="226" cy="38" r="7" fill="#cbd5e1" class="animate-smoke"/>
                    `;
                } else if (visualType === 'artifacts') {
                    screenContent = `
                        <rect x="115" y="46" width="68" height="44" rx="2" fill="#0f172a"/>
                        <rect x="120" y="50" width="14" height="10" fill="#d946ef"/>
                        <rect x="142" y="55" width="22" height="8" fill="#00f0ff"/>
                        <rect x="125" y="68" width="18" height="12" fill="#f43f5e"/>
                        <rect x="152" y="72" width="24" height="9" fill="#a855f7"/>
                    `;
                    towerExtras = `<circle cx="218" cy="68" r="3" fill="#f59e0b"/>`;
                } else {
                    // disk_error ou mobo_short
                    screenContent = `
                        <rect x="115" y="46" width="68" height="44" rx="2" fill="#090d16"/>
                        <text x="149" y="65" text-anchor="middle" fill="#f43f5e" font-family="monospace" font-size="7" font-weight="bold">SYSTEM ERROR</text>
                        <path d="M 136 73 L 162 82 M 162 73 L 136 82" stroke="#f43f5e" stroke-width="2"/>
                    `;
                    towerExtras = `<circle cx="218" cy="68" r="3" fill="#f43f5e"/>`;
                }
            }

            return `
                <svg viewBox="0 0 265 165" class="w-full h-auto">
                    <!-- Mesa de trabalho -->
                    <rect x="12" y="130" width="240" height="8" rx="3" fill="#334155"/>
                    <rect x="28" y="138" width="10" height="22" fill="#1e293b"/>
                    <rect x="225" y="138" width="10" height="22" fill="#1e293b"/>

                    <!-- Cadeira & Usuário -->
                    <rect x="34" y="75" width="8" height="55" rx="3" fill="#475569"/>
                    <circle cx="62" cy="64" r="17" fill="#6366f1"/>
                    <path d="M 38 130 C 38 96, 86 96, 86 130 Z" fill="#4f46e5"/>
                    ${personMood}

                    <!-- Teclado na mesa -->
                    <rect x="98" y="125" width="34" height="5" rx="2" fill="#64748b"/>

                    <!-- Monitor -->
                    <rect x="109" y="40" width="80" height="56" rx="5" fill="#1e293b" stroke="#64748b" stroke-width="2.5"/>
                    ${screenContent}
                    <rect x="143" y="96" width="12" height="30" fill="#475569"/>
                    <rect x="131" y="126" width="36" height="4" rx="2" fill="#64748b"/>

                    <!-- Gabinete Desktop -->
                    <rect x="200" y="56" width="36" height="74" rx="4" fill="#1e293b" stroke="#94a3b8" stroke-width="2"/>
                    <rect x="206" y="84" width="24" height="3" rx="1" fill="#475569"/>
                    <rect x="206" y="91" width="24" height="3" rx="1" fill="#475569"/>
                    ${towerExtras}
                </svg>
            `;
        }

        function triggerMode2FailureScene(currentCase) {
            const svgContainer = document.getElementById('m2-svg-scene');
            const sceneBox = document.getElementById('m2-scene-box');
            const statusText = document.getElementById('m2-scene-status');

            // 1. Mostra usuário trabalhando normalmente por 0.9s
            sceneBox.classList.remove('scene-glitching');
            statusText.innerHTML = '<span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span> Usuário trabalhando...';
            svgContainer.innerHTML = buildSceneSVG('working', currentCase.visualType);

            // 2. Computador pifa com efeito sonoro e visual específico
            clearTimeout(window.m2GlitchTimer);
            window.m2GlitchTimer = setTimeout(() => {
                AudioFX.playGlitchCrash();
                sceneBox.classList.add('scene-glitching');
                statusText.innerHTML = '<span class="w-2 h-2 rounded-full bg-rose-500 animate-ping"></span> <span class="text-rose-400 font-bold">FALHA DETECTADA!</span>';
                svgContainer.innerHTML = buildSceneSVG('crashed', currentCase.visualType);
            }, 900);
        }

        function replayMode2Glitch() {
            const currentCase = m2State.cases[m2State.currentRound];
            if (currentCase) triggerMode2FailureScene(currentCase);
        }

        function checkMode2Choice(selectedId, cardEl, currentCase) {
            document.querySelectorAll('#m2-bench-grid button').forEach(b => b.classList.add('pointer-events-none', 'opacity-55'));
            cardEl.classList.remove('opacity-55');

            const fbBox = document.getElementById('m2-feedback-box');
            const fbMsg = document.getElementById('m2-feedback-msg');
            fbBox.classList.remove('hidden');

            const correctPartObj = HARDWARE_PARTS.find(p => p.id === currentCase.faultyPartId);

            if (selectedId === currentCase.faultyPartId) {
                AudioFX.playSuccess();
                m2State.modeScore += 100;
                addGlobalScore(100);
                cardEl.classList.add('border-emerald-400', 'bg-emerald-950/60');
                fbBox.className = 'rounded-2xl p-4 sm:p-5 border flex flex-col sm:flex-row items-center justify-between gap-4 bg-emerald-950/70 border-emerald-500/40 text-emerald-200';
                fbMsg.innerHTML = `<strong><i class="fa-solid fa-circle-check mr-1"></i> Diagnóstico Correto (+100 pts)!</strong> ${currentCase.explanation}`;
            } else {
                AudioFX.playError();
                cardEl.classList.add('border-rose-500', 'bg-rose-950/60');
                fbBox.className = 'rounded-2xl p-4 sm:p-5 border flex flex-col sm:flex-row items-center justify-between gap-4 bg-rose-950/70 border-rose-500/40 text-rose-200';
                fbMsg.innerHTML = `<strong><i class="fa-solid fa-circle-xmark mr-1"></i> Peça Incorreta!</strong> A peça defeituosa era o(a) <strong>${correctPartObj.name}</strong>. ${currentCase.explanation}`;
            }
        }

        function nextMode2Round() {
            m2State.currentRound++;
            if (m2State.currentRound < m2State.cases.length) {
                loadMode2Round();
            } else {
                document.getElementById('m2-play-area').classList.add('hidden');
                document.getElementById('m2-summary').classList.remove('hidden');
                document.getElementById('m2-final-score').innerText = `${m2State.modeScore} pts`;
            }
        }

        /* -------------------------------------------------------------------
           7. MODO 3: MONTE O PC (DRAG & DROP COM MOUSE E TOUCH + ANIMAÇÃO LIGANDO)
           ------------------------------------------------------------------- */
        let m3InstalledCount = 0;

        function startMode3() {
            showScreen('mode3');
            m3InstalledCount = 0;
            document.getElementById('m3-count').innerText = '0';
            document.getElementById('m3-complete-box').classList.add('hidden');

            // Reset Cabinet Power State
            const workspace = document.getElementById('m3-workspace');
            workspace.classList.remove('pc-powered');
            const powerBadge = document.getElementById('m3-power-status');
            powerBadge.className = 'px-2.5 py-0.5 rounded-full bg-slate-800 text-slate-400 border border-slate-700';
            powerBadge.innerHTML = '<i class="fa-solid fa-power-off mr-1"></i> Desligado';

            // Reset Tip Banner
            setMode3Tip('Use as pistas dentro do gabinete para descobrir onde cada peça deve ser encaixada.', 'neutral');

            // Reset all 6 Drop Slots
            const defaultIcons = {
                mobo: 'fa-chess-board',
                cpu: 'fa-microchip',
                ram: 'fa-memory',
                gpu: 'fa-gamepad',
                ssd: 'fa-hard-drive',
                psu: 'fa-plug'
            };

            document.querySelectorAll('.slot-zone').forEach(slot => {
                slot.classList.remove('installed', 'drag-over');
                const slotId = slot.dataset.slot;
                const visual = slot.querySelector('.slot-visual');
                if (visual) {
                    visual.innerHTML = `<i class="fa-solid ${defaultIcons[slotId]} text-2xl"></i>`;
                }
            });

            // Populate Bench with 6 Shuffled Draggable Parts
            const bench = document.getElementById('m3-bench');
            bench.innerHTML = '';

            shuffleArray(HARDWARE_PARTS).forEach(part => {
                const item = document.createElement('div');
                item.id = `bench-part-${part.id}`;
                item.dataset.partId = part.id;
                item.draggable = true;
                item.className = 'draggable-part glass-panel p-3 rounded-2xl border border-slate-700 hover:border-emerald-400 flex flex-col items-center text-center gap-2 bg-slate-900/90';
                const imageBox = document.createElement('div');
                imageBox.className = 'w-14 h-14 flex items-center justify-center pointer-events-none';

                const partImage = document.createElement('img');
                partImage.src = `imagens/${part.image}`;
                partImage.alt = `Imagem da peça: ${part.name}`;
                partImage.className = 'w-full h-full object-contain';
                partImage.onerror = () => {
                    // Enquanto a imagem não for adicionada à pasta, usa o SVG original.
                    imageBox.innerHTML = part.svg;
                };
                imageBox.appendChild(partImage);

                const partLabel = document.createElement('span');
                partLabel.className = 'text-[11px] font-bold text-slate-200 leading-tight pointer-events-none';
                partLabel.textContent = part.name;

                item.appendChild(imageBox);
                item.appendChild(partLabel);

                // Mouse Drag Events
                item.addEventListener('dragstart', onPartDragStart);
                item.addEventListener('dragend', onPartDragEnd);

                // Touch Events for Mobile / Touchscreen Boards
                item.addEventListener('touchstart', onPartTouchStart, { passive: false });
                item.addEventListener('touchmove', onPartTouchMove, { passive: false });
                item.addEventListener('touchend', onPartTouchEnd, { passive: false });

                bench.appendChild(item);
            });
        }

        function setMode3Tip(text, type) {
            const tipEl = document.getElementById('m3-tip-text');
            if (type === 'error') {
                tipEl.className = 'text-xs sm:text-sm font-mono text-amber-200 bg-amber-950/80 border border-amber-500/50 px-4 py-1.5 rounded-full animate-shake';
                tipEl.innerHTML = `<i class="fa-solid fa-lightbulb text-amber-400 mr-1.5"></i> ${text}`;
            } else if (type === 'success') {
                tipEl.className = 'text-xs sm:text-sm font-mono text-emerald-200 bg-emerald-950/80 border border-emerald-500/50 px-4 py-1.5 rounded-full';
                tipEl.innerHTML = `<i class="fa-solid fa-circle-check text-emerald-400 mr-1.5"></i> ${text}`;
            } else {
                tipEl.className = 'text-xs sm:text-sm font-mono text-slate-300 bg-slate-900/90 border border-slate-800 px-4 py-1.5 rounded-full';
                tipEl.innerHTML = `<i class="fa-solid fa-hand-pointer text-emerald-400 mr-1.5"></i> ${text}`;
            }
        }

        // Bind Drop Zone Listeners Once
        document.querySelectorAll('.slot-zone').forEach(zone => {
            zone.addEventListener('dragover', e => {
                e.preventDefault();
                if (!zone.classList.contains('installed')) {
                    zone.classList.add('drag-over');
                }
            });
            zone.addEventListener('dragleave', () => {
                zone.classList.remove('drag-over');
            });
            zone.addEventListener('drop', e => {
                e.preventDefault();
                zone.classList.remove('drag-over');
                const partId = e.dataTransfer.getData('text/plain');
                attemptInstallPart(partId, zone);
            });
        });

        function onPartDragStart(e) {
            this.classList.add('dragging');
            e.dataTransfer.setData('text/plain', this.dataset.partId);
        }

        function onPartDragEnd() {
            this.classList.remove('dragging');
        }

        // Touch Drag & Drop Support
        let activeTouchEl = null;
        let touchGhost = null;

        function onPartTouchStart(e) {
            e.preventDefault();
            activeTouchEl = this;
            const rect = this.getBoundingClientRect();
            touchGhost = this.cloneNode(true);
            touchGhost.style.position = 'fixed';
            touchGhost.style.left = `${rect.left}px`;
            touchGhost.style.top = `${rect.top}px`;
            touchGhost.style.width = `${rect.width}px`;
            touchGhost.style.zIndex = '9999';
            touchGhost.style.opacity = '0.9';
            touchGhost.style.pointerEvents = 'none';
            document.body.appendChild(touchGhost);
            this.classList.add('dragging');
        }

        function onPartTouchMove(e) {
            if (!touchGhost) return;
            e.preventDefault();
            const touch = e.touches[0];
            touchGhost.style.left = `${touch.clientX - touchGhost.offsetWidth / 2}px`;
            touchGhost.style.top = `${touch.clientY - touchGhost.offsetHeight / 2}px`;
        }

        function onPartTouchEnd(e) {
            if (!activeTouchEl) return;
            e.preventDefault();
            const touch = e.changedTouches[0];
            if (touchGhost) {
                touchGhost.remove();
                touchGhost = null;
            }
            activeTouchEl.classList.remove('dragging');

            const targetUnderFinger = document.elementFromPoint(touch.clientX, touch.clientY);
            const dropSlot = targetUnderFinger ? targetUnderFinger.closest('.slot-zone') : null;

            if (dropSlot) {
                attemptInstallPart(activeTouchEl.dataset.partId, dropSlot);
            }
            activeTouchEl = null;
        }

        function attemptInstallPart(partId, slotElement) {
            if (!partId || slotElement.classList.contains('installed')) return;

            const targetSlotId = slotElement.dataset.slot;
            const partObj = HARDWARE_PARTS.find(p => p.id === partId);
            if (!partObj) return;

            if (partId === targetSlotId) {
                // Correct Slot!
                AudioFX.playSnap();
                addGlobalScore(80);
                slotElement.classList.add('installed');

                const visual = slotElement.querySelector('.slot-visual');
                if (visual) {
                    visual.innerHTML = `<div class="w-12 h-12 sm:w-14 sm:h-14">${partObj.svg}</div>`;
                }

                // Remove from bench
                const benchEl = document.getElementById(`bench-part-${partId}`);
                if (benchEl) benchEl.remove();

                m3InstalledCount++;
                document.getElementById('m3-count').innerText = m3InstalledCount;
                setMode3Tip(`${partObj.name} encaixado(a) perfeitamente! (+80 pts)`, 'success');

                // Check if all 6 pieces are installed -> Power ON Animation!
                if (m3InstalledCount === HARDWARE_PARTS.length) {
                    setTimeout(() => {
                        AudioFX.playPowerOn();
                        document.getElementById('m3-workspace').classList.add('pc-powered');
                        const powerBadge = document.getElementById('m3-power-status');
                        powerBadge.className = 'px-3 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 border border-emerald-400 font-bold';
                        powerBadge.innerHTML = '<i class="fa-solid fa-bolt mr-1"></i> SISTEMA LIGADO!';
                        document.getElementById('m3-complete-box').classList.remove('hidden');
                        setMode3Tip('Parabéns! Todas as peças foram conectadas e o computador inicializou!', 'success');
                    }, 350);
                }
            } else {
                // Wrong Slot -> Return to bench & show quick tip
                AudioFX.playError();
                setMode3Tip(`Encaixe incorreto! Dica: ${partObj.slotTip}`, 'error');
            }
        }
    </script>
</body>
</html>

# Futbol
<!DOCTYPE html>
<html lang="ca">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MísterPro | Planificador i Pissarra Tàctica de Futbol</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
            overscroll-behavior: none;
        }
        /* Personalització de la barra de desplaçament */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #1e293b;
        }
        ::-webkit-scrollbar-thumb {
            background: #475569;
            border-radius: 3px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #64748b;
        }
        /* Patró de gespa subtil per al fons del canvas */
        .pitch-container {
            background-color: #15803d;
            box-shadow: inset 0 0 30px rgba(0, 0, 0, 0.35);
        }
        canvas {
            touch-action: none;
        }
        @media print {
            .no-print {
                display: none !important;
            }
            body {
                background: white !important;
                color: black !important;
            }
        }
    </style>
</head>
<body class="bg-slate-950 text-slate-100 h-screen flex flex-col overflow-hidden select-none">

    <!-- BARRA SUPERIOR (HEADER) -->
    <header class="bg-slate-900 border-b border-slate-800 px-4 py-2.5 flex items-center justify-between gap-4 z-20 no-print">
        <div class="flex items-center gap-3">
            <div class="bg-emerald-600 p-2 rounded-xl shadow-lg shadow-emerald-900/40 flex items-center justify-center">
                <i data-lucide="trophy" class="w-5 h-5 text-white"></i>
            </div>
            <div>
                <h1 class="font-bold text-base sm:text-lg tracking-tight text-white leading-none">Míster<span class="text-emerald-400">Pro</span></h1>
                <p class="text-[11px] text-slate-400 hidden sm:block">Pissarra Tàctica & Planificador</p>
            </div>
        </div>

        <!-- Nom de la sessió activa -->
        <div class="flex-1 max-w-md flex items-center gap-2 bg-slate-800/80 border border-slate-700 rounded-xl px-3 py-1.5">
            <i data-lucide="clipboard-list" class="w-4 h-4 text-emerald-400 shrink-0"></i>
            <input type="text" id="sessionTitleInput" value="Sessió d'Entrenament #1" 
                class="bg-transparent text-sm font-medium text-white w-full focus:outline-none placeholder-slate-400"
                placeholder="Nom de la sessió...">
            <span id="totalDurationBadge" class="text-xs font-semibold bg-emerald-500/20 text-emerald-300 px-2 py-0.5 rounded-lg shrink-0">
                0 min
            </span>
        </div>

        <!-- Accions Principals -->
        <div class="flex items-center gap-2">
            <button onclick="openSessionsModal()" class="flex items-center gap-1.5 bg-slate-800 hover:bg-slate-700 text-slate-200 px-3 py-2 rounded-xl text-xs sm:text-sm font-medium transition border border-slate-700">
                <i data-lucide="folder-open" class="w-4 h-4 text-amber-400"></i>
                <span class="hidden md:inline">Les meves sessions</span>
            </button>
            <button onclick="saveCurrentSession()" class="flex items-center gap-1.5 bg-emerald-600 hover:bg-emerald-500 text-white px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold transition shadow-lg shadow-emerald-900/30">
                <i data-lucide="save" class="w-4 h-4"></i>
                <span>Guardar Sessió</span>
            </button>
        </div>
    </header>

    <!-- CONTINGUT PRINCIPAL -->
    <div class="flex-1 flex flex-col lg:flex-row overflow-hidden">

        <!-- PANELL ESQUERRE: EINES DE PISSARRA I ELEMENTS -->
        <aside class="w-full lg:w-64 bg-slate-900 border-b lg:border-b-0 lg:border-r border-slate-800 flex flex-row lg:flex-col overflow-x-auto lg:overflow-y-auto p-2.5 gap-3 shrink-0 no-print">
            
            <!-- Tipus de Camp -->
            <div class="flex lg:flex-col gap-1.5 shrink-0">
                <span class="text-[10px] font-bold uppercase tracking-wider text-slate-400 hidden lg:block px-1">Tipus de Terreny</span>
                <div class="grid grid-cols-4 lg:grid-cols-2 gap-1.5">
                    <button onclick="setPitchType('full')" data-pitch="full" class="pitch-btn active bg-emerald-600/20 border-emerald-500 text-emerald-300 border px-2 py-1.5 rounded-lg text-xs font-medium flex items-center justify-center gap-1 transition">
                        <i data-lucide="rectangle-horizontal" class="w-3.5 h-3.5"></i> Sencer
                    </button>
                    <button onclick="setPitchType('half')" data-pitch="half" class="pitch-btn bg-slate-800 border-slate-700 text-slate-300 hover:bg-slate-750 border px-2 py-1.5 rounded-lg text-xs font-medium flex items-center justify-center gap-1 transition">
                        <i data-lucide="columns-2" class="w-3.5 h-3.5"></i> Mig Camp
                    </button>
                    <button onclick="setPitchType('rondo')" data-pitch="rondo" class="pitch-btn bg-slate-800 border-slate-700 text-slate-300 hover:bg-slate-750 border px-2 py-1.5 rounded-lg text-xs font-medium flex items-center justify-center gap-1 transition">
                        <i data-lucide="square" class="w-3.5 h-3.5"></i> Rondo
                    </button>
                    <button onclick="setPitchType('blank')" data-pitch="blank" class="pitch-btn bg-slate-800 border-slate-700 text-slate-300 hover:bg-slate-750 border px-2 py-1.5 rounded-lg text-xs font-medium flex items-center justify-center gap-1 transition">
                        <i data-lucide="maximize" class="w-3.5 h-3.5"></i> Gespa
                    </button>
                </div>
            </div>

            <div class="w-px h-8 bg-slate-800 lg:w-full lg:h-px shrink-0"></div>

            <!-- Eines d'Interacció i Dibuix -->
            <div class="flex lg:flex-col gap-1.5 shrink-0">
                <span class="text-[10px] font-bold uppercase tracking-wider text-slate-400 hidden lg:block px-1">Eines i Dibuix</span>
                <div class="flex lg:grid lg:grid-cols-2 gap-1.5">
                    <button onclick="setTool('select')" data-tool="select" class="tool-btn active bg-blue-600 text-white px-2.5 py-2 rounded-xl text-xs font-medium flex items-center justify-center gap-1.5 transition shadow-sm" title="Moure o seleccionar elements">
                        <i data-lucide="mouse-pointer-2" class="w-4 h-4"></i>
                        <span class="hidden sm:inline">Moure</span>
                    </button>
                    <button onclick="setTool('arrow_pass')" data-tool="arrow_pass" class="tool-btn bg-slate-800 hover:bg-slate-700 text-slate-200 px-2.5 py-2 rounded-xl text-xs font-medium flex items-center justify-center gap-1.5 transition" title="Fletxa de passada (línia contínua)">
                        <i data-lucide="move-up-right" class="w-4 h-4"></i>
                        <span class="hidden sm:inline">Passada</span>
                    </button>
                    <button onclick="setTool('arrow_run')" data-tool="arrow_run" class="tool-btn bg-slate-800 hover:bg-slate-700 text-slate-200 px-2.5 py-2 rounded-xl text-xs font-medium flex items-center justify-center gap-1.5 transition" title="Desmarcatge / Moviment (discontínua)">
                        <i data-lucide="footprints" class="w-4 h-4"></i>
                        <span class="hidden sm:inline">Moviment</span>
                    </button>
                    <button onclick="setTool('arrow_dribble')" data-tool="arrow_dribble" class="tool-btn bg-slate-800 hover:bg-slate-700 text-slate-200 px-2.5 py-2 rounded-xl text-xs font-medium flex items-center justify-center gap-1.5 transition" title="Conducció amb pilota (ondulada)">
                        <i data-lucide="activity" class="w-4 h-4"></i>
                        <span class="hidden sm:inline">Conducció</span>
                    </button>
                    <button onclick="setTool('zone')" data-tool="zone" class="tool-btn bg-slate-800 hover:bg-slate-700 text-slate-200 px-2.5 py-2 rounded-xl text-xs font-medium flex items-center justify-center gap-1.5 transition" title="Marcar zona tàctica">
                        <i data-lucide="box-select" class="w-4 h-4"></i>
                        <span class="hidden sm:inline">Zona</span>
                    </button>
                    <button onclick="setTool('freehand')" data-tool="freehand" class="tool-btn bg-slate-800 hover:bg-slate-700 text-slate-200 px-2.5 py-2 rounded-xl text-xs font-medium flex items-center justify-center gap-1.5 transition" title="Dibuix lliure">
                        <i data-lucide="pencil" class="w-4 h-4"></i>
                        <span class="hidden sm:inline">Llapis</span>
                    </button>
                </div>

                <!-- Colors de dibuix -->
                <div class="hidden lg:flex items-center justify-between bg-slate-800/60 p-1.5 rounded-xl mt-1">
                    <span class="text-[11px] text-slate-400 pl-1">Color traç:</span>
                    <div class="flex gap-1.5">
                        <button onclick="setDrawColor('#ffffff')" class="color-btn w-5 h-5 rounded-full bg-white ring-2 ring-offset-2 ring-offset-slate-900 ring-blue-500" data-color="#ffffff"></button>
                        <button onclick="setDrawColor('#facc15')" class="color-btn w-5 h-5 rounded-full bg-yellow-400" data-color="#facc15"></button>
                        <button onclick="setDrawColor('#ef4444')" class="color-btn w-5 h-5 rounded-full bg-red-500" data-color="#ef4444"></button>
                        <button onclick="setDrawColor('#38bdf8')" class="color-btn w-5 h-5 rounded-full bg-sky-400" data-color="#38bdf8"></button>
                    </div>
                </div>
            </div>

            <div class="w-px h-8 bg-slate-800 lg:w-full lg:h-px shrink-0"></div>

            <!-- Elements per afegir al camp -->
            <div class="flex lg:flex-col gap-1.5 shrink-0">
                <span class="text-[10px] font-bold uppercase tracking-wider text-slate-400 hidden lg:block px-1">Jugadors i Material</span>
                <div class="flex lg:grid lg:grid-cols-2 gap-1.5">
                    <!-- Equip Local (Vermell) -->
                    <button onclick="addItem('player_red')" class="bg-slate-800 hover:bg-slate-700 border border-slate-700/80 p-2 rounded-xl flex items-center gap-2 transition text-left">
                        <span class="w-5 h-5 rounded-full bg-red-600 border-2 border-white flex items-center justify-center text-[10px] font-bold shrink-0">7</span>
                        <span class="text-xs font-medium text-slate-200 hidden sm:inline">Equip A</span>
                    </button>
                    <!-- Equip Visitant (Blau) -->
                    <button onclick="addItem('player_blue')" class="bg-slate-800 hover:bg-slate-700 border border-slate-700/80 p-2 rounded-xl flex items-center gap-2 transition text-left">
                        <span class="w-5 h-5 rounded-full bg-blue-600 border-2 border-white flex items-center justify-center text-[10px] font-bold shrink-0">4</span>
                        <span class="text-xs font-medium text-slate-200 hidden sm:inline">Equip B</span>
                    </button>
                    <!-- Comodí (Groc) -->
                    <button onclick="addItem('player_yellow')" class="bg-slate-800 hover:bg-slate-700 border border-slate-700/80 p-2 rounded-xl flex items-center gap-2 transition text-left">
                        <span class="w-5 h-5 rounded-full bg-amber-400 text-slate-950 border-2 border-white flex items-center justify-center text-[10px] font-bold shrink-0">C</span>
                        <span class="text-xs font-medium text-slate-200 hidden sm:inline">Comodí</span>
                    </button>
                    <!-- Porter (Verd/Negre) -->
                    <button onclick="addItem('gk')" class="bg-slate-800 hover:bg-slate-700 border border-slate-700/80 p-2 rounded-xl flex items-center gap-2 transition text-left">
                        <span class="w-5 h-5 rounded-full bg-slate-900 text-emerald-400 border-2 border-emerald-400 flex items-center justify-center text-[9px] font-bold shrink-0">PT</span>
                        <span class="text-xs font-medium text-slate-200 hidden sm:inline">Porter</span>
                    </button>
                    <!-- Pilota -->
                    <button onclick="addItem('ball')" class="bg-slate-800 hover:bg-slate-700 border border-slate-700/80 p-2 rounded-xl flex items-center gap-2 transition text-left">
                        <span class="w-5 h-5 rounded-full bg-white text-slate-900 flex items-center justify-center text-xs shrink-0">⚽</span>
                        <span class="text-xs font-medium text-slate-200 hidden sm:inline">Pilota</span>
                    </button>
                    <!-- Con / Plat -->
                    <button onclick="addItem('cone')" class="bg-slate-800 hover:bg-slate-700 border border-slate-700/80 p-2 rounded-xl flex items-center gap-2 transition text-left">
                        <span class="w-5 h-5 flex items-center justify-center shrink-0">
                            <svg class="w-4 h-4 text-orange-500" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2L4 20h16L12 2z"/></svg>
                        </span>
                        <span class="text-xs font-medium text-slate-200 hidden sm:inline">Con</span>
                    </button>
                    <!-- Pica / Estaca -->
                    <button onclick="addItem('pole')" class="bg-slate-800 hover:bg-slate-700 border border-slate-700/80 p-2 rounded-xl flex items-center gap-2 transition text-left">
                        <span class="w-5 h-5 flex items-center justify-center shrink-0">
                            <span class="w-2.5 h-2.5 rounded-full bg-yellow-300 ring-2 ring-yellow-600"></span>
                        </span>
                        <span class="text-xs font-medium text-slate-200 hidden sm:inline">Pica</span>
                    </button>
                    <!-- Tanca -->
                    <button onclick="addItem('hurdle')" class="bg-slate-800 hover:bg-slate-700 border border-slate-700/80 p-2 rounded-xl flex items-center gap-2 transition text-left">
                        <span class="w-5 h-5 flex items-center justify-center shrink-0">
                            <div class="w-4 h-2 border-t-2 border-x-2 border-cyan-400"></div>
                        </span>
                        <span class="text-xs font-medium text-slate-200 hidden sm:inline">Tanca</span>
                    </button>
                    <!-- Porteria Mòbil -->
                    <button onclick="addItem('goal')" class="bg-slate-800 hover:bg-slate-700 border border-slate-700/80 p-2 rounded-xl flex items-center gap-2 transition text-left">
                        <span class="w-5 h-5 flex items-center justify-center shrink-0">
                            <div class="w-4 h-2.5 border-2 border-white bg-white/20"></div>
                        </span>
                        <span class="text-xs font-medium text-slate-200 hidden sm:inline">Porteria</span>
                    </button>
                    <!-- Escala Agilitat -->
                    <button onclick="addItem('ladder')" class="bg-slate-800 hover:bg-slate-700 border border-slate-700/80 p-2 rounded-xl flex items-center gap-2 transition text-left">
                        <span class="w-5 h-5 flex items-center justify-center shrink-0">
                            <i data-lucide="align-justify" class="w-4 h-4 text-amber-300"></i>
                        </span>
                        <span class="text-xs font-medium text-slate-200 hidden sm:inline">Escala</span>
                    </button>
                </div>
            </div>

            <!-- Formacions Ràpides (Només Escriptori) -->
            <div class="hidden lg:flex flex-col gap-1.5 mt-auto pt-2 border-t border-slate-800">
                <span class="text-[10px] font-bold uppercase tracking-wider text-slate-400 px-1">Plantilles Ràpides</span>
                <div class="grid grid-cols-2 gap-1.5">
                    <button onclick="loadPreset('rondo4v2')" class="bg-slate-800/70 hover:bg-slate-700 text-slate-300 py-1.5 px-2 rounded-lg text-[11px] font-medium transition">
                        Rondo 4v2
                    </button>
                    <button onclick="loadPreset('433')" class="bg-slate-800/70 hover:bg-slate-700 text-slate-300 py-1.5 px-2 rounded-lg text-[11px] font-medium transition">
                        1-4-3-3 Base
                    </button>
                </div>
            </div>
        </aside>

        <!-- ZONA CENTRAL: PISSARRA TÀCTICA -->
        <main class="flex-1 flex flex-col bg-slate-950 relative overflow-hidden">
            
            <!-- Barra de controls flotants de la pissarra -->
            <div class="bg-slate-900/90 backdrop-blur border-b border-slate-800 px-3 py-2 flex items-center justify-between gap-2 z-10 no-print">
                <div class="flex items-center gap-1.5">
                    <button onclick="undoAction()" class="p-1.5 bg-slate-800 hover:bg-slate-700 text-slate-300 rounded-lg transition" title="Desfer última acció">
                        <i data-lucide="undo-2" class="w-4 h-4"></i>
                    </button>
                    <button onclick="deleteSelected()" id="deleteSelectedBtn" disabled class="p-1.5 bg-slate-800 hover:bg-red-900/60 disabled:opacity-40 text-red-400 rounded-lg transition" title="Eliminar element seleccionat">
                        <i data-lucide="trash-2" class="w-4 h-4"></i>
                    </button>
                    <button onclick="rotateSelected()" id="rotateSelectedBtn" disabled class="p-1.5 bg-slate-800 hover:bg-slate-700 disabled:opacity-40 text-slate-300 rounded-lg transition" title="Rotar element seleccionat (Porteria/Escala/Tanca)">
                        <i data-lucide="rotate-cw" class="w-4 h-4"></i>
                    </button>
                    <button onclick="editSelectedLabel()" id="editLabelBtn" disabled class="px-2 py-1.5 bg-slate-800 hover:bg-slate-700 disabled:opacity-40 text-slate-200 rounded-lg text-xs font-medium flex items-center gap-1 transition" title="Canviar dorsal o nom del jugador">
                        <i data-lucide="hash" class="w-3.5 h-3.5 text-emerald-400"></i>
                        <span class="hidden sm:inline">Dorsal/Nom</span>
                    </button>
                </div>

                <div class="text-xs text-slate-400 hidden md:block" id="boardHint">
                    Arrossega els jugadors o selecciona una eina de dibuix
                </div>

                <div class="flex items-center gap-1.5">
                    <button onclick="exportBoardImage()" class="px-2.5 py-1.5 bg-slate-800 hover:bg-slate-700 text-slate-200 rounded-lg text-xs font-medium flex items-center gap-1.5 transition" title="Descarregar pissarra com a imatge PNG">
                        <i data-lucide="image-down" class="w-3.5 h-3.5 text-sky-400"></i>
                        <span class="hidden sm:inline">Exportar PNG</span>
                    </button>
                    <button onclick="clearBoard()" class="px-2.5 py-1.5 bg-red-950/60 hover:bg-red-900/80 border border-red-800/50 text-red-300 rounded-lg text-xs font-medium flex items-center gap-1 transition">
                        <i data-lucide="eraser" class="w-3.5 h-3.5"></i>
                        <span>Netejar</span>
                    </button>
                </div>
            </div>

            <!-- Contenidor del Canvas -->
            <div id="canvasWrapper" class="flex-1 flex items-center justify-center p-3 sm:p-5 overflow-hidden relative">
                <div class="w-full h-full max-w-4xl max-h-[640px] rounded-2xl overflow-hidden shadow-2xl border-4 border-slate-800 pitch-container relative flex items-center justify-center">
                    <canvas id="tacticalCanvas" class="w-full h-full block cursor-crosshair"></canvas>
                </div>
            </div>
        </main>

        <!-- PANELL DRET: FITXA DE L'EXERCICI I LLISTA DE LA SESSIÓ -->
        <aside class="w-full lg:w-96 bg-slate-900 border-t lg:border-t-0 lg:border-l border-slate-800 flex flex-col overflow-hidden shrink-0">
            
            <!-- Pestanyes mòbil / Capçalera -->
            <div class="p-3 bg-slate-900 border-b border-slate-800 flex items-center justify-between">
                <div class="flex items-center gap-2">
                    <span class="w-2.5 h-2.5 rounded-full bg-emerald-500 animate-pulse"></span>
                    <h2 class="font-bold text-sm text-white">Detalls de l'Exercici Actual</h2>
                </div>
                <button onclick="createNewExercise()" class="text-xs bg-slate-800 hover:bg-slate-700 text-emerald-400 px-2.5 py-1 rounded-lg font-medium flex items-center gap-1 transition border border-slate-700">
                    <i data-lucide="plus" class="w-3.5 h-3.5"></i> Nou Exercici
                </button>
            </div>

            <!-- Formulari de l'exercici actual -->
            <div class="p-3.5 space-y-3 overflow-y-auto flex-1">
                <div>
                    <label class="block text-[11px] font-semibold uppercase tracking-wider text-slate-400 mb-1">Títol de l'exercici</label>
                    <input type="text" id="exTitle" placeholder="Ex: Rondo posicional 4v2 amb transició" 
                        class="w-full bg-slate-800 border border-slate-700 rounded-xl px-3 py-2 text-sm text-white focus:outline-none focus:border-emerald-500">
                </div>

                <div class="grid grid-cols-2 gap-2.5">
                    <div>
                        <label class="block text-[11px] font-semibold uppercase tracking-wider text-slate-400 mb-1">Fase / Bloc</label>
                        <select id="exPhase" class="w-full bg-slate-800 border border-slate-700 rounded-xl px-2.5 py-2 text-xs text-white focus:outline-none focus:border-emerald-500">
                            <option value="Escalfament">🔥 Escalfament</option>
                            <option value="Part Principal" selected>⚽ Part Principal</option>
                            <option value="Tàctica / ABP">🧠 Tàctica / ABP</option>
                            <option value="Partit Condicionat">🏆 Partit Condicionat</option>
                            <option value="Tornada a la Calma">🧘 Tornada a la Calma</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-[11px] font-semibold uppercase tracking-wider text-slate-400 mb-1">Durada (minuts)</label>
                        <input type="number" id="exDuration" value="15" min="1" max="120"
                            class="w-full bg-slate-800 border border-slate-700 rounded-xl px-3 py-2 text-sm text-white focus:outline-none focus:border-emerald-500">
                    </div>
                </div>

                <div class="grid grid-cols-2 gap-2.5">
                    <div>
                        <label class="block text-[11px] font-semibold uppercase tracking-wider text-slate-400 mb-1">Objectiu Tàctic / Tècnic</label>
                        <input type="text" id="exObjective" placeholder="Ex: Pressió post-pèrdua" 
                            class="w-full bg-slate-800 border border-slate-700 rounded-xl px-3 py-1.5 text-xs text-white focus:outline-none focus:border-emerald-500">
                    </div>
                    <div>
                        <label class="block text-[11px] font-semibold uppercase tracking-wider text-slate-400 mb-1">Espai / Jugadors</label>
                        <input type="text" id="exSpace" placeholder="Ex: 20x20m · 10 jug." 
                            class="w-full bg-slate-800 border border-slate-700 rounded-xl px-3 py-1.5 text-xs text-white focus:outline-none focus:border-emerald-500">
                    </div>
                </div>

                <div>
                    <label class="block text-[11px] font-semibold uppercase tracking-wider text-slate-400 mb-1">Descripció, Regles i Variants</label>
                    <textarea id="exDescription" rows="3" placeholder="Explica el desenvolupament de l'exercici, consignes per als jugadors, puntuació..."
                        class="w-full bg-slate-800 border border-slate-700 rounded-xl px-3 py-2 text-xs text-slate-200 focus:outline-none focus:border-emerald-500 resize-none"></textarea>
                </div>

                <!-- Botó afegir/actualitzar exercici a la sessió -->
                <button onclick="saveExerciseToSession()" id="saveExBtn" class="w-full bg-blue-600 hover:bg-blue-500 text-white font-semibold py-2.5 px-4 rounded-xl text-xs sm:text-sm flex items-center justify-center gap-2 transition shadow-lg shadow-blue-900/30 no-print">
                    <i data-lucide="plus-circle" class="w-4 h-4"></i>
                    <span id="saveExBtnText">Afegir Exercici a la Sessió</span>
                </button>

                <!-- Llista d'exercicis de la sessió -->
                <div class="pt-3 border-t border-slate-800">
                    <div class="flex items-center justify-between mb-2">
                        <span class="text-xs font-bold uppercase tracking-wider text-slate-300">Exercicis de la Sessió (<span id="exerciseCount">0</span>)</span>
                        <button onclick="window.print()" class="text-[11px] text-slate-400 hover:text-white flex items-center gap-1 no-print">
                            <i data-lucide="printer" class="w-3.5 h-3.5"></i> Imprimir
                        </button>
                    </div>
                    
                    <div id="sessionExercisesList" class="space-y-2 pb-4">
                        <!-- Es generen dinàmicament -->
                    </div>
                </div>
            </div>
        </aside>
    </div>

    <!-- MODAL: LES MEVES SESSIONS GUARDADES -->
    <div id="sessionsModal" class="fixed inset-0 bg-black/75 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-slate-900 border border-slate-700 rounded-2xl w-full max-w-2xl max-h-[85vh] flex flex-col shadow-2xl overflow-hidden">
            <div class="p-4 border-b border-slate-800 flex items-center justify-between">
                <div class="flex items-center gap-2.5">
                    <div class="bg-amber-500/20 p-2 rounded-xl text-amber-400">
                        <i data-lucide="folder-heart" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <h3 class="font-bold text-base text-white">Sessions d'Entrenament Guardades</h3>
                        <p class="text-xs text-slate-400">Carrega, duplica o elimina les teves planificacions</p>
                    </div>
                </div>
                <button onclick="closeSessionsModal()" class="p-1.5 text-slate-400 hover:text-white rounded-lg bg-slate-800">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <div id="savedSessionsContainer" class="p-4 overflow-y-auto flex-1 space-y-2.5">
                <!-- Sessions guardades aquí -->
            </div>

            <div class="p-3 bg-slate-950/60 border-t border-slate-800 flex items-center justify-between">
                <button onclick="startFreshSession()" class="text-xs bg-emerald-600 hover:bg-emerald-500 text-white px-3 py-2 rounded-xl font-semibold flex items-center gap-1.5 transition">
                    <i data-lucide="file-plus" class="w-4 h-4"></i> Crear Sessió en Blanc
                </button>
                <button onclick="closeSessionsModal()" class="text-xs bg-slate-800 hover:bg-slate-700 text-slate-300 px-4 py-2 rounded-xl font-medium">
                    Tancar
                </button>
            </div>
        </div>
    </div>

    <!-- MODAL PERSONALITZAT PER EDITAR DORSAL/TEXT (Substitueix prompt) -->
    <div id="labelModal" class="fixed inset-0 bg-black/70 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-slate-900 border border-slate-700 rounded-2xl w-full max-w-xs p-4 shadow-2xl space-y-3">
            <h4 class="font-bold text-sm text-white">Editar Dorsal o Etiqueta</h4>
            <input type="text" id="labelModalInput" maxlength="4" placeholder="Ex: 10, PT, DC..."
                class="w-full bg-slate-800 border border-slate-600 rounded-xl px-3 py-2 text-center text-lg font-bold text-white focus:outline-none focus:border-emerald-500">
            <div class="flex gap-2 justify-end">
                <button onclick="closeLabelModal()" class="px-3 py-1.5 bg-slate-800 text-slate-300 rounded-xl text-xs font-medium">Cancel·lar</button>
                <button onclick="confirmLabelEdit()" class="px-3.5 py-1.5 bg-emerald-600 text-white rounded-xl text-xs font-semibold">Aplicar</button>
            </div>
        </div>
    </div>

    <!-- NOTIFICACIÓ FLOTANT (TOAST) -->
    <div id="toast" class="fixed bottom-4 left-1/2 -translate-x-1/2 bg-slate-800 border border-emerald-500/50 text-white px-4 py-2.5 rounded-xl shadow-2xl text-xs sm:text-sm font-medium flex items-center gap-2 z-50 transition-all duration-300 opacity-0 pointer-events-none translate-y-4">
        <i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-400"></i>
        <span id="toastMsg">Acció completada</span>
    </div>

    <script>
        // ==========================================
        // ESTAT GLOBAL DE L'APLICACIÓ
        // ==========================================
        const canvas = document.getElementById('tacticalCanvas');
        const ctx = canvas.getContext('2d');

        // Estat de la pissarra (coordenades normalitzades 0..1000 x 0..650 per responsivitat)
        const LOGICAL_W = 1000;
        const LOGICAL_H = 650;

        let boardState = {
            pitchType: 'full', // 'full', 'half', 'rondo', 'blank'
            items: [],         // Jugadors, cons, pilotes, porteries...
            drawings: []       // Fletxes, zones, dibuix lliure
        };

        let historyStack = [];
        let currentTool = 'select';
        let currentDrawColor = '#ffffff';
        let selectedItemId = null;
        let isDragging = false;
        let dragOffset = { x: 0, y: 0 };
        let currentDrawing = null;

        // Estat de la sessió i exercicis
        let currentSession = {
            id: 'session_' + Date.now(),
            title: "Sessió d'Entrenament #1",
            updatedAt: new Date().toISOString(),
            exercises: []
        };
        let editingExerciseId = null;

        // Comptadors de dorsals automàtics
        let counters = { red: 1, blue: 1, yellow: 1 };

        // ==========================================
        // INICIALITZACIÓ
        // ==========================================
        window.addEventListener('DOMContentLoaded', () => {
            lucide.createIcons();
            resizeCanvas();
            loadFromStorageOrInitDemo();
            setupCanvasEvents();
            renderBoard();
        });

        window.addEventListener('resize', () => {
            resizeCanvas();
            renderBoard();
        });

        function resizeCanvas() {
            const rect = canvas.parentElement.getBoundingClientRect();
            const dpr = window.devicePixelRatio || 1;
            canvas.width = rect.width * dpr;
            canvas.height = rect.height * dpr;
            ctx.setTransform(1, 0, 0, 1, 0, 0);
        }

        // Conversió de coordenades pantalla <-> lògiques (1000x650)
        function toLogical(clientX, clientY) {
            const rect = canvas.getBoundingClientRect();
            return {
                x: ((clientX - rect.left) / rect.width) * LOGICAL_W,
                y: ((clientY - rect.top) / rect.height) * LOGICAL_H
            };
        }

        // ==========================================
        // RENDERITZAT DEL CAMP I ELEMENTS (CANVAS)
        // ==========================================
        function renderBoard() {
            const w = canvas.width;
            const h = canvas.height;
            ctx.save();
            ctx.scale(w / LOGICAL_W, h / LOGICAL_H);

            // 1. Dibuixar Gespa i Franges
            drawPitchBackground();

            // 2. Dibuixar Línies del Camp segons modalitat
            drawPitchLines();

            // 3. Dibuixar Zones Tàctiques (sota els elements)
            boardState.drawings.filter(d => d.type === 'zone').forEach(drawShape);

            // 4. Dibuixar Fletxes i Línies
            boardState.drawings.filter(d => d.type !== 'zone').forEach(drawShape);
            if (currentDrawing) drawShape(currentDrawing);

            // 5. Dibuixar Elements (Material i Jugadors)
            boardState.items.forEach(item => {
                drawBoardItem(item, item.id === selectedItemId);
            });

            ctx.restore();
            updateSelectionButtons();
        }

        function drawPitchBackground() {
            // Base verda
            ctx.fillStyle = '#166534';
            ctx.fillRect(0, 0, LOGICAL_W, LOGICAL_H);

            // Franges de tall de gespa
            const stripes = 12;
            const stripeW = LOGICAL_W / stripes;
            for (let i = 0; i < stripes; i++) {
                ctx.fillStyle = i % 2 === 0 ? 'rgba(255, 255, 255, 0.04)' : 'rgba(0, 0, 0, 0.04)';
                ctx.fillRect(i * stripeW, 0, stripeW, LOGICAL_H);
            }
        }

        function drawPitchLines() {
            ctx.strokeStyle = 'rgba(255, 255, 255, 0.85)';
            ctx.fillStyle = 'rgba(255, 255, 255, 0.85)';
            ctx.lineWidth = 3;

            const pad = 35;
            const fw = LOGICAL_W - pad * 2;
            const fh = LOGICAL_H - pad * 2;

            if (boardState.pitchType === 'blank') return;

            if (boardState.pitchType === 'rondo') {
                // Quadrat central per a rondos / jocs de posició
                const rw = 520;
                const rh = 440;
                const rx = (LOGICAL_W - rw) / 2;
                const ry = (LOGICAL_H - rh) / 2;
                ctx.strokeRect(rx, ry, rw, rh);
                // Línies interiors discontínues
                ctx.save();
                ctx.setLineDash([8, 8]);
                ctx.strokeStyle = 'rgba(255,255,255,0.35)';
                ctx.beginPath();
                ctx.moveTo(LOGICAL_W / 2, ry);
                ctx.lineTo(LOGICAL_W / 2, ry + rh);
                ctx.moveTo(rx, LOGICAL_H / 2);
                ctx.lineTo(rx + rw, LOGICAL_H / 2);
                ctx.stroke();
                ctx.restore();
                return;
            }

            if (boardState.pitchType === 'full') {
                // Perímetre exterior
                ctx.strokeRect(pad, pad, fw, fh);

                // Línia de mig camp i cercle central
                ctx.beginPath();
                ctx.moveTo(LOGICAL_W / 2, pad);
                ctx.lineTo(LOGICAL_W / 2, pad + fh);
                ctx.stroke();

                ctx.beginPath();
                ctx.arc(LOGICAL_W / 2, LOGICAL_H / 2, 75, 0, Math.PI * 2);
                ctx.stroke();

                ctx.beginPath();
                ctx.arc(LOGICAL_W / 2, LOGICAL_H / 2, 4, 0, Math.PI * 2);
                ctx.fill();

                // Àrea Esquerra
                const penW = 135;
                const penH = 310;
                ctx.strokeRect(pad, (LOGICAL_H - penH) / 2, penW, penH);
                ctx.strokeRect(pad, (LOGICAL_H - 140) / 2, 48, 140);
                // Punt penal esquerre
                ctx.beginPath();
                ctx.arc(pad + 92, LOGICAL_H / 2, 3.5, 0, Math.PI * 2);
                ctx.fill();
                // Semicercle àrea esquerra
                ctx.beginPath();
                ctx.arc(pad + 92, LOGICAL_H / 2, 65, -0.85, 0.85);
                ctx.stroke();
                // Porteria esquerra
                ctx.strokeRect(pad - 14, (LOGICAL_H - 70) / 2, 14, 70);

                // Àrea Dreta
                ctx.strokeRect(pad + fw - penW, (LOGICAL_H - penH) / 2, penW, penH);
                ctx.strokeRect(pad + fw - 48, (LOGICAL_H - 140) / 2, 48, 140);
                // Punt penal dret
                ctx.beginPath();
                ctx.arc(pad + fw - 92, LOGICAL_H / 2, 3.5, 0, Math.PI * 2);
                ctx.fill();
                // Semicercle àrea dreta
                ctx.beginPath();
                ctx.arc(pad + fw - 92, LOGICAL_H / 2, 65, Math.PI - 0.85, Math.PI + 0.85);
                ctx.stroke();
                // Porteria dreta
                ctx.strokeRect(pad + fw, (LOGICAL_H - 70) / 2, 14, 70);
            }

            if (boardState.pitchType === 'half') {
                // Mig camp orientat amb porteria a la dreta
                ctx.strokeRect(pad, pad, fw, fh);
                // Semicercle mig camp a l'esquerra
                ctx.beginPath();
                ctx.arc(pad, LOGICAL_H / 2, 110, -Math.PI / 2, Math.PI / 2);
                ctx.stroke();

                // Àrea gran a la dreta
                const penW = 240;
                const penH = 420;
                ctx.strokeRect(pad + fw - penW, (LOGICAL_H - penH) / 2, penW, penH);
                ctx.strokeRect(pad + fw - 85, (LOGICAL_H - 190) / 2, 85, 190);
                // Punt penal
                ctx.beginPath();
                ctx.arc(pad + fw - 165, LOGICAL_H / 2, 4.5, 0, Math.PI * 2);
                ctx.fill();
                // Semicercle
                ctx.beginPath();
                ctx.arc(pad + fw - 165, LOGICAL_H / 2, 95, Math.PI - 0.85, Math.PI + 0.85);
                ctx.stroke();
                // Porteria
                ctx.lineWidth = 4;
                ctx.strokeRect(pad + fw, (LOGICAL_H - 105) / 2, 18, 105);
            }
        }

        function drawShape(shape) {
            ctx.save();
            ctx.strokeStyle = shape.color || '#ffffff';
            ctx.fillStyle = shape.color || '#ffffff';
            ctx.lineWidth = 3.5;
            ctx.lineCap = 'round';
            ctx.lineJoin = 'round';

            if (shape.type === 'zone') {
                const x = Math.min(shape.x1, shape.x2);
                const y = Math.min(shape.y1, shape.y2);
                const w = Math.abs(shape.x2 - shape.x1);
                const h = Math.abs(shape.y2 - shape.y1);
                ctx.fillStyle = hexToRgba(shape.color, 0.22);
                ctx.fillRect(x, y, w, h);
                ctx.setLineDash([6, 6]);
                ctx.lineWidth = 2;
                ctx.strokeRect(x, y, w, h);
            } 
            else if (shape.type === 'freehand') {
                if (shape.points.length < 2) { ctx.restore(); return; }
                ctx.beginPath();
                ctx.moveTo(shape.points[0].x, shape.points[0].y);
                for (let i = 1; i < shape.points.length; i++) {
                    ctx.lineTo(shape.points[i].x, shape.points[i].y);
                }
                ctx.stroke();
            } 
            else if (shape.type.startsWith('arrow_')) {
                const { x1, y1, x2, y2 } = shape;
                const dx = x2 - x1;
                const dy = y2 - y1;
                const dist = Math.hypot(dx, dy);
                if (dist < 10) { ctx.restore(); return; }

                if (shape.type === 'arrow_run') {
                    ctx.setLineDash([10, 8]);
                }

                if (shape.type === 'arrow_dribble') {
                    // Línia ondulada per a conducció
                    const angle = Math.atan2(dy, dx);
                    const steps = Math.floor(dist / 8);
                    ctx.beginPath();
                    ctx.moveTo(x1, y1);
                    for (let i = 1; i <= steps; i++) {
                        const t = i / steps;
                        const px = x1 + dx * t;
                        const py = y1 + dy * t;
                        const perp = Math.sin(i * 1.4) * 5;
                        ctx.lineTo(px - Math.sin(angle) * perp, py + Math.cos(angle) * perp);
                    }
                    ctx.stroke();
                } else {
                    ctx.beginPath();
                    ctx.moveTo(x1, y1);
                    ctx.lineTo(x2, y2);
                    ctx.stroke();
                }

                // Punta de fletxa
                ctx.setLineDash([]);
                const angle = Math.atan2(dy, dx);
                const headLen = 15;
                ctx.beginPath();
                ctx.moveTo(x2, y2);
                ctx.lineTo(x2 - headLen * Math.cos(angle - Math.PI / 6), y2 - headLen * Math.sin(angle - Math.PI / 6));
                ctx.lineTo(x2 - headLen * Math.cos(angle + Math.PI / 6), y2 - headLen * Math.sin(angle + Math.PI / 6));
                ctx.closePath();
                ctx.fill();
            }
            ctx.restore();
        }

        function drawBoardItem(item, isSelected) {
            ctx.save();
            ctx.translate(item.x, item.y);

            // Anell de selecció
            if (isSelected) {
                ctx.save();
                ctx.strokeStyle = '#38bdf8';
                ctx.lineWidth = 3;
                ctx.setLineDash([5, 4]);
                ctx.beginPath();
                ctx.arc(0, 0, 26, 0, Math.PI * 2);
                ctx.stroke();
                ctx.restore();
            }

            if (item.rotation) {
                ctx.rotate((item.rotation * Math.PI) / 180);
            }

            // Jugadors
            if (item.type.startsWith('player_') || item.type === 'gk') {
                // Ombra
                ctx.fillStyle = 'rgba(0,0,0,0.35)';
                ctx.beginPath();
                ctx.arc(2, 4, 18, 0, Math.PI * 2);
                ctx.fill();

                let bg = '#dc2626';
                let border = '#ffffff';
                let textCol = '#ffffff';

                if (item.type === 'player_blue') { bg = '#2563eb'; }
                else if (item.type === 'player_yellow') { bg = '#facc15'; textCol = '#0f172a'; }
                else if (item.type === 'gk') { bg = '#0f172a'; border = '#34d399'; textCol = '#34d399'; }

                ctx.fillStyle = bg;
                ctx.strokeStyle = border;
                ctx.lineWidth = 3;
                ctx.beginPath();
                ctx.arc(0, 0, 18, 0, Math.PI * 2);
                ctx.fill();
                ctx.stroke();

                ctx.fillStyle = textCol;
                ctx.font = 'bold 13px Inter, sans-serif';
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                ctx.fillText(item.label || '', 0, 1);
            }
            // Pilota
            else if (item.type === 'ball') {
                ctx.fillStyle = 'rgba(0,0,0,0.35)';
                ctx.beginPath();
                ctx.arc(2, 3, 10, 0, Math.PI * 2);
                ctx.fill();

                ctx.fillStyle = '#ffffff';
                ctx.strokeStyle = '#0f172a';
                ctx.lineWidth = 2;
                ctx.beginPath();
                ctx.arc(0, 0, 10, 0, Math.PI * 2);
                ctx.fill();
                ctx.stroke();

                // Pentàgon central
                ctx.fillStyle = '#0f172a';
                ctx.beginPath();
                ctx.arc(0, 0, 4, 0, Math.PI * 2);
                ctx.fill();
            }
            // Con / Plat
            else if (item.type === 'cone') {
                ctx.fillStyle = '#f97316';
                ctx.strokeStyle = '#ffffff';
                ctx.lineWidth = 1.5;
                ctx.beginPath();
                ctx.moveTo(0, -12);
                ctx.lineTo(11, 10);
                ctx.lineTo(-11, 10);
                ctx.closePath();
                ctx.fill();
                ctx.stroke();
            }
            // Pica / Estaca
            else if (item.type === 'pole') {
                ctx.fillStyle = '#fde047';
                ctx.strokeStyle = '#854d0e';
                ctx.lineWidth = 2;
                ctx.beginPath();
                ctx.arc(0, 0, 7, 0, Math.PI * 2);
                ctx.fill();
                ctx.stroke();
            }
            // Tanca
            else if (item.type === 'hurdle') {
                ctx.strokeStyle = '#22d3ee';
                ctx.lineWidth = 4;
                ctx.beginPath();
                ctx.moveTo(-18, 6);
                ctx.lineTo(-18, -6);
                ctx.lineTo(18, -6);
                ctx.lineTo(18, 6);
                ctx.stroke();
            }
            // Porteria mòbil
            else if (item.type === 'goal') {
                ctx.fillStyle = 'rgba(255,255,255,0.22)';
                ctx.strokeStyle = '#ffffff';
                ctx.lineWidth = 3.5;
                ctx.fillRect(-38, -12, 76, 24);
                ctx.strokeRect(-38, -12, 76, 24);
            }
            // Escala d'agilitat
            else if (item.type === 'ladder') {
                ctx.strokeStyle = '#fbbf24';
                ctx.lineWidth = 2.5;
                ctx.strokeRect(-45, -12, 90, 24);
                for (let x = -30; x <= 30; x += 15) {
                    ctx.beginPath();
                    ctx.moveTo(x, -12);
                    ctx.lineTo(x, 12);
                    ctx.stroke();
                }
            }

            ctx.restore();
        }

        // ==========================================
        // INTERACCIÓ AMB LA PISSARRA (RATOLÍ I TÀCTIL)
        // ==========================================
        function setupCanvasEvents() {
            const getPos = (e) => {
                if (e.touches && e.touches.length > 0) {
                    return toLogical(e.touches[0].clientX, e.touches[0].clientY);
                }
                return toLogical(e.clientX, e.clientY);
            };

            const onDown = (e) => {
                e.preventDefault();
                const pos = getPos(e);

                if (currentTool === 'select') {
                    // Buscar element sota el cursor (de dalt a baix)
                    let found = null;
                    for (let i = boardState.items.length - 1; i >= 0; i--) {
                        const it = boardState.items[i];
                        const hitRadius = (it.type === 'goal' || it.type === 'ladder') ? 42 : 24;
                        if (Math.hypot(pos.x - it.x, pos.y - it.y) <= hitRadius) {
                            found = it;
                            break;
                        }
                    }

                    if (found) {
                        saveHistory();
                        selectedItemId = found.id;
                        isDragging = true;
                        dragOffset = { x: pos.x - found.x, y: pos.y - found.y };
                    } else {
                        selectedItemId = null;
                    }
                    renderBoard();
                } else {
                    // Iniciar dibuix
                    saveHistory();
                    selectedItemId = null;
                    if (currentTool === 'freehand') {
                        currentDrawing = {
                            type: 'freehand',
                            color: currentDrawColor,
                            points: [{ x: pos.x, y: pos.y }]
                        };
                    } else {
                        currentDrawing = {
                            type: currentTool,
                            color: currentDrawColor,
                            x1: pos.x,
                            y1: pos.y,
                            x2: pos.x,
                            y2: pos.y
                        };
                    }
                    renderBoard();
                }
            };

            const onMove = (e) => {
                if (!isDragging && !currentDrawing) return;
                e.preventDefault();
                const pos = getPos(e);

                if (isDragging && selectedItemId) {
                    const item = boardState.items.find(i => i.id === selectedItemId);
                    if (item) {
                        item.x = Math.max(15, Math.min(LOGICAL_W - 15, pos.x - dragOffset.x));
                        item.y = Math.max(15, Math.min(LOGICAL_H - 15, pos.y - dragOffset.y));
                        renderBoard();
                    }
                } else if (currentDrawing) {
                    if (currentDrawing.type === 'freehand') {
                        currentDrawing.points.push({ x: pos.x, y: pos.y });
                    } else {
                        currentDrawing.x2 = pos.x;
                        currentDrawing.y2 = pos.y;
                    }
                    renderBoard();
                }
            };

            const onUp = () => {
                if (isDragging) {
                    isDragging = false;
                }
                if (currentDrawing) {
                    boardState.drawings.push(currentDrawing);
                    currentDrawing = null;
                    renderBoard();
                }
            };

            canvas.addEventListener('mousedown', onDown);
            window.addEventListener('mousemove', onMove);
            window.addEventListener('mouseup', onUp);

            canvas.addEventListener('touchstart', onDown, { passive: false });
            window.addEventListener('touchmove', onMove, { passive: false });
            window.addEventListener('touchend', onUp);

            // Doble clic per editar dorsal
            canvas.addEventListener('dblclick', () => {
                if (selectedItemId) editSelectedLabel();
            });
        }

        // ==========================================
        // ACCIONS DE LA PISSARRA
        // ==========================================
        function saveHistory() {
            historyStack.push(JSON.stringify(boardState));
            if (historyStack.length > 25) historyStack.shift();
        }

        function undoAction() {
            if (historyStack.length === 0) return;
            boardState = JSON.parse(historyStack.pop());
            selectedItemId = null;
            updatePitchButtonsUI();
            renderBoard();
        }

        function setPitchType(type) {
            saveHistory();
            boardState.pitchType = type;
            updatePitchButtonsUI();
            renderBoard();
        }

        function updatePitchButtonsUI() {
            document.querySelectorAll('.pitch-btn').forEach(btn => {
                if (btn.dataset.pitch === boardState.pitchType) {
                    btn.className = 'pitch-btn active bg-emerald-600/20 border-emerald-500 text-emerald-300 border px-2 py-1.5 rounded-lg text-xs font-medium flex items-center justify-center gap-1 transition';
                } else {
                    btn.className = 'pitch-btn bg-slate-800 border-slate-700 text-slate-300 hover:bg-slate-750 border px-2 py-1.5 rounded-lg text-xs font-medium flex items-center justify-center gap-1 transition';
                }
            });
        }

        function setTool(tool) {
            currentTool = tool;
            document.querySelectorAll('.tool-btn').forEach(btn => {
                if (btn.dataset.tool === tool) {
                    btn.className = 'tool-btn active bg-blue-600 text-white px-2.5 py-2 rounded-xl text-xs font-medium flex items-center justify-center gap-1.5 transition shadow-sm';
                } else {
                    btn.className = 'tool-btn bg-slate-800 hover:bg-slate-700 text-slate-200 px-2.5 py-2 rounded-xl text-xs font-medium flex items-center justify-center gap-1.5 transition';
                }
            });
            canvas.style.cursor = tool === 'select' ? 'grab' : 'crosshair';
        }

        function setDrawColor(hex) {
            currentDrawColor = hex;
            document.querySelectorAll('.color-btn').forEach(btn => {
                if (btn.dataset.color === hex) {
                    btn.classList.add('ring-2', 'ring-offset-2', 'ring-offset-slate-900', 'ring-blue-500');
                } else {
                    btn.classList.remove('ring-2', 'ring-offset-2', 'ring-offset-slate-900', 'ring-blue-500');
                }
            });
        }

        function addItem(type) {
            saveHistory();
            setTool('select');
            const jitterX = (Math.random() - 0.5) * 60;
            const jitterY = (Math.random() - 0.5) * 60;

            let label = '';
            if (type === 'player_red') label = String(counters.red++);
            else if (type === 'player_blue') label = String(counters.blue++);
            else if (type === 'player_yellow') label = 'C' + (counters.yellow++);
            else if (type === 'gk') label = 'PT';

            const newItem = {
                id: 'item_' + Date.now() + '_' + Math.random().toString(36).substr(2, 5),
                type,
                x: LOGICAL_W / 2 + jitterX,
                y: LOGICAL_H / 2 + jitterY,
                label,
                rotation: 0
            };

            boardState.items.push(newItem);
            selectedItemId = newItem.id;
            renderBoard();
        }

        function updateSelectionButtons() {
            const item = boardState.items.find(i => i.id === selectedItemId);
            document.getElementById('deleteSelectedBtn').disabled = !item;
            document.getElementById('rotateSelectedBtn').disabled = !item;
            document.getElementById('editLabelBtn').disabled = !(item && (item.type.startsWith('player_') || item.type === 'gk'));
        }

        function deleteSelected() {
            if (!selectedItemId) return;
            saveHistory();
            boardState.items = boardState.items.filter(i => i.id !== selectedItemId);
            selectedItemId = null;
            renderBoard();
        }

        function rotateSelected() {
            const item = boardState.items.find(i => i.id === selectedItemId);
            if (!item) return;
            saveHistory();
            item.rotation = ((item.rotation || 0) + 45) % 360;
            renderBoard();
        }

        function editSelectedLabel() {
            const item = boardState.items.find(i => i.id === selectedItemId);
            if (!item || (!item.type.startsWith('player_') && item.type !== 'gk')) return;
            const modal = document.getElementById('labelModal');
            const input = document.getElementById('labelModalInput');
            input.value = item.label || '';
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            input.focus();
            input.select();
        }

        function closeLabelModal() {
            const modal = document.getElementById('labelModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function confirmLabelEdit() {
            const item = boardState.items.find(i => i.id === selectedItemId);
            if (item) {
                saveHistory();
                item.label = document.getElementById('labelModalInput').value.trim();
                renderBoard();
            }
            closeLabelModal();
        }

        function clearBoard() {
            saveHistory();
            boardState.items = [];
            boardState.drawings = [];
            selectedItemId = null;
            counters = { red: 1, blue: 1, yellow: 1 };
            renderBoard();
            showToast('Pissarra netejada');
        }

        function loadPreset(preset) {
            saveHistory();
            boardState.items = [];
            boardState.drawings = [];
            selectedItemId = null;

            if (preset === 'rondo4v2') {
                boardState.pitchType = 'rondo';
                const coordsRed = [
                    { x: 500, y: 115, l: '1' },
                    { x: 750, y: 325, l: '2' },
                    { x: 500, y: 535, l: '3' },
                    { x: 250, y: 325, l: '4' }
                ];
                coordsRed.forEach((c, idx) => {
                    boardState.items.push({ id: 'r' + idx, type: 'player_red', x: c.x, y: c.y, label: c.l, rotation: 0 });
                });
                boardState.items.push({ id: 'b1', type: 'player_blue', x: 450, y: 300, label: '5', rotation: 0 });
                boardState.items.push({ id: 'b2', type: 'player_blue', x: 550, y: 350, label: '6', rotation: 0 });
                boardState.items.push({ id: 'ball1', type: 'ball', x: 500, y: 145, label: '', rotation: 0 });
            } else if (preset === '433') {
                boardState.pitchType = 'full';
                const formation = [
                    { type: 'gk', x: 75, y: 325, l: '1' },
                    { type: 'player_red', x: 220, y: 110, l: '2' },
                    { type: 'player_red', x: 200, y: 250, l: '4' },
                    { type: 'player_red', x: 200, y: 400, l: '5' },
                    { type: 'player_red', x: 220, y: 540, l: '3' },
                    { type: 'player_red', x: 380, y: 325, l: '6' },
                    { type: 'player_red', x: 460, y: 200, l: '8' },
                    { type: 'player_red', x: 460, y: 450, l: '10' },
                    { type: 'player_red', x: 680, y: 130, l: '7' },
                    { type: 'player_red', x: 720, y: 325, l: '9' },
                    { type: 'player_red', x: 680, y: 520, l: '11' }
                ];
                formation.forEach((p, idx) => {
                    boardState.items.push({ id: 'f' + idx, type: p.type, x: p.x, y: p.y, label: p.l, rotation: 0 });
                });
            }
            updatePitchButtonsUI();
            renderBoard();
        }

        function exportBoardImage() {
            const prevSelected = selectedItemId;
            selectedItemId = null;
            renderBoard();

            const link = document.createElement('a');
            const title = (document.getElementById('exTitle').value || 'pissarra_tactica').replace(/\s+/g, '_').toLowerCase();
            link.download = `${title}.png`;
            link.href = canvas.toDataURL('image/png');
            link.click();

            selectedItemId = prevSelected;
            renderBoard();
            showToast('Imatge PNG descarregada');
        }

        // ==========================================
        // GESTIÓ D'EXERCICIS I SESSIONS (LOCALSTORAGE)
        // ==========================================
        function getThumbnailDataUrl() {
            const prevSel = selectedItemId;
            selectedItemId = null;
            renderBoard();
            const url = canvas.toDataURL('image/jpeg', 0.65);
            selectedItemId = prevSel;
            renderBoard();
            return url;
        }

        function saveExerciseToSession() {
            const title = document.getElementById('exTitle').value.trim() || 'Exercici sense títol';
            const phase = document.getElementById('exPhase').value;
            const duration = parseInt(document.getElementById('exDuration').value) || 10;
            const objective = document.getElementById('exObjective').value.trim();
            const space = document.getElementById('exSpace').value.trim();
            const description = document.getElementById('exDescription').value.trim();

            const exerciseData = {
                id: editingExerciseId || ('ex_' + Date.now()),
                title,
                phase,
                duration,
                objective,
                space,
                description,
                boardState: JSON.parse(JSON.stringify(boardState)),
                thumbnail: getThumbnailDataUrl()
            };

            if (editingExerciseId) {
                const idx = currentSession.exercises.findIndex(e => e.id === editingExerciseId);
                if (idx !== -1) currentSession.exercises[idx] = exerciseData;
                showToast('Exercici actualitzat a la sessió');
            } else {
                currentSession.exercises.push(exerciseData);
                editingExerciseId = exerciseData.id;
                showToast('Exercici afegit a la sessió');
            }

            document.getElementById('saveExBtnText').textContent = 'Actualitzar Exercici';
            renderExercisesList();
            saveCurrentSession(true);
        }

        function createNewExercise() {
            editingExerciseId = null;
            document.getElementById('exTitle').value = '';
            document.getElementById('exObjective').value = '';
            document.getElementById('exSpace').value = '';
            document.getElementById('exDescription').value = '';
            document.getElementById('exDuration').value = '15';
            document.getElementById('saveExBtnText').textContent = 'Afegir Exercici a la Sessió';
            clearBoard();
            showToast('Nou exercici llest per dissenyar');
        }

        function loadExerciseIntoEditor(exId) {
            const ex = currentSession.exercises.find(e => e.id === exId);
            if (!ex) return;

            editingExerciseId = ex.id;
            document.getElementById('exTitle').value = ex.title;
            document.getElementById('exPhase').value = ex.phase;
            document.getElementById('exDuration').value = ex.duration;
            document.getElementById('exObjective').value = ex.objective || '';
            document.getElementById('exSpace').value = ex.space || '';
            document.getElementById('exDescription').value = ex.description || '';
            document.getElementById('saveExBtnText').textContent = 'Actualitzar Exercici';

            boardState = JSON.parse(JSON.stringify(ex.boardState));
            selectedItemId = null;
            updatePitchButtonsUI();
            renderBoard();
            renderExercisesList();
        }

        function deleteExerciseFromSession(exId, event) {
            event.stopPropagation();
            currentSession.exercises = currentSession.exercises.filter(e => e.id !== exId);
            if (editingExerciseId === exId) {
                editingExerciseId = null;
                document.getElementById('saveExBtnText').textContent = 'Afegir Exercici a la Sessió';
            }
            renderExercisesList();
            saveCurrentSession(true);
            showToast('Exercici eliminat de la sessió');
        }

        function moveExercise(index, direction, event) {
            event.stopPropagation();
            const targetIdx = index + direction;
            if (targetIdx < 0 || targetIdx >= currentSession.exercises.length) return;
            const temp = currentSession.exercises[index];
            currentSession.exercises[index] = currentSession.exercises[targetIdx];
            currentSession.exercises[targetIdx] = temp;
            renderExercisesList();
            saveCurrentSession(true);
        }

        function renderExercisesList() {
            const list = document.getElementById('sessionExercisesList');
            const countSpan = document.getElementById('exerciseCount');
            const totalBadge = document.getElementById('totalDurationBadge');

            countSpan.textContent = currentSession.exercises.length;
            const totalMin = currentSession.exercises.reduce((acc, ex) => acc + (parseInt(ex.duration) || 0), 0);
            totalBadge.textContent = `${totalMin} min`;

            if (currentSession.exercises.length === 0) {
                list.innerHTML = `
                    <div class="text-center py-6 px-3 bg-slate-800/40 border border-dashed border-slate-700 rounded-xl">
                        <p class="text-xs text-slate-400">Encara no hi ha exercicis en aquesta sessió.</p>
                        <p class="text-[11px] text-slate-500 mt-1">Dissenya la pissarra i prem "Afegir Exercici".</p>
                    </div>
                `;
                return;
            }

            list.innerHTML = currentSession.exercises.map((ex, idx) => {
                const isActive = ex.id === editingExerciseId;
                return `
                    <div onclick="loadExerciseIntoEditor('${ex.id}')" 
                        class="group p-2.5 rounded-xl border transition cursor-pointer flex gap-2.5 items-center ${isActive ? 'bg-slate-800 border-emerald-500 shadow-md' : 'bg-slate-800/50 border-slate-700/80 hover:bg-slate-800'}">
                        <img src="${ex.thumbnail}" alt="Pissarra" class="w-16 h-11 object-cover rounded-lg border border-slate-600 shrink-0 bg-emerald-900">
                        <div class="flex-1 min-w-0">
                            <div class="flex items-center gap-1.5">
                                <span class="text-[10px] font-bold px-1.5 py-0.5 rounded bg-slate-700 text-emerald-300">${idx + 1}. ${ex.phase}</span>
                                <span class="text-[10px] text-slate-400 font-semibold">${ex.duration}'</span>
                            </div>
                            <h4 class="text-xs font-semibold text-white truncate mt-1">${ex.title}</h4>
                            ${ex.objective ? `<p class="text-[10px] text-slate-400 truncate">${ex.objective}</p>` : ''}
                        </div>
                        <div class="flex flex-col gap-1 no-print">
                            <button onclick="moveExercise(${idx}, -1, event)" class="p-1 text-slate-400 hover:text-white rounded bg-slate-700/50" title="Pujar">
                                <i data-lucide="chevron-up" class="w-3 h-3"></i>
                            </button>
                            <button onclick="deleteExerciseFromSession('${ex.id}', event)" class="p-1 text-slate-400 hover:text-red-400 rounded bg-slate-700/50" title="Eliminar">
                                <i data-lucide="trash-2" class="w-3 h-3"></i>
                            </button>
                        </div>
                    </div>
                `;
            }).join('');

            lucide.createIcons();
        }

        // ==========================================
        // PERSISTÈNCIA DE SESSIONS (LOCALSTORAGE)
        // ==========================================
        const STORAGE_KEY = 'misterpro_sessions_v1';

        function getAllSavedSessions() {
            try {
                return JSON.parse(localStorage.getItem(STORAGE_KEY)) || [];
            } catch {
                return [];
            }
        }

        function saveCurrentSession(silent = false) {
            currentSession.title = document.getElementById('sessionTitleInput').value.trim() || 'Sessió sense nom';
            currentSession.updatedAt = new Date().toISOString();

            const sessions = getAllSavedSessions();
            const existingIdx = sessions.findIndex(s => s.id === currentSession.id);

            if (existingIdx !== -1) {
                sessions[existingIdx] = currentSession;
            } else {
                sessions.unshift(currentSession);
            }

            localStorage.setItem(STORAGE_KEY, JSON.stringify(sessions));
            if (!silent) {
                showToast(`Sessió "${currentSession.title}" guardada correctament`);
            }
        }

        function openSessionsModal() {
            const modal = document.getElementById('sessionsModal');
            const container = document.getElementById('savedSessionsContainer');
            const sessions = getAllSavedSessions();

            if (sessions.length === 0) {
                container.innerHTML = `<p class="text-center text-sm text-slate-400 py-8">No tens cap sessió guardada encara.</p>`;
            } else {
                container.innerHTML = sessions.map(s => {
                    const totalMin = s.exercises.reduce((a, b) => a + (parseInt(b.duration) || 0), 0);
                    const dateStr = new Date(s.updatedAt).toLocaleDateString('ca-ES', { day: '2-digit', month: 'short', year: 'numeric', hour: '2-digit', minute: '2-digit' });
                    const isCurrent = s.id === currentSession.id;

                    return `
                        <div class="p-3 rounded-xl border ${isCurrent ? 'bg-slate-800 border-emerald-500' : 'bg-slate-800/50 border-slate-700'} flex items-center justify-between gap-3">
                            <div class="min-w-0 flex-1">
                                <div class="flex items-center gap-2">
                                    <h4 class="font-bold text-sm text-white truncate">${s.title}</h4>
                                    ${isCurrent ? '<span class="text-[10px] bg-emerald-500/20 text-emerald-300 px-2 py-0.5 rounded-full">Activa</span>' : ''}
                                </div>
                                <p class="text-xs text-slate-400 mt-0.5">
                                    ${s.exercises.length} exercicis · ${totalMin} minuts · Actualitzat: ${dateStr}
                                </p>
                            </div>
                            <div class="flex items-center gap-2 shrink-0">
                                <button onclick="loadSessionById('${s.id}')" class="px-3 py-1.5 bg-blue-600 hover:bg-blue-500 text-white rounded-lg text-xs font-semibold transition">
                                    Obrir
                                </button>
                                <button onclick="deleteSavedSession('${s.id}')" class="p-1.5 bg-slate-700 hover:bg-red-900/70 text-red-400 rounded-lg transition" title="Eliminar sessió">
                                    <i data-lucide="trash-2" class="w-4 h-4"></i>
                                </button>
                            </div>
                        </div>
                    `;
                }).join('');
                lucide.createIcons();
            }

            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeSessionsModal() {
            const modal = document.getElementById('sessionsModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function loadSessionById(sessionId) {
            const sessions = getAllSavedSessions();
            const found = sessions.find(s => s.id === sessionId);
            if (!found) return;

            currentSession = JSON.parse(JSON.stringify(found));
            document.getElementById('sessionTitleInput').value = currentSession.title;
            renderExercisesList();

            if (currentSession.exercises.length > 0) {
                loadExerciseIntoEditor(currentSession.exercises[0].id);
            } else {
                createNewExercise();
            }

            closeSessionsModal();
            showToast(`Sessió "${currentSession.title}" carregada`);
        }

        function deleteSavedSession(sessionId) {
            let sessions = getAllSavedSessions();
            sessions = sessions.filter(s => s.id !== sessionId);
            localStorage.setItem(STORAGE_KEY, JSON.stringify(sessions));
            openSessionsModal();
            showToast('Sessió eliminada');
        }

        function startFreshSession() {
            currentSession = {
                id: 'session_' + Date.now(),
                title: 'Nova Sessió ' + new Date().toLocaleDateString('ca-ES', { day: '2-digit', month: '2-digit' }),
                updatedAt: new Date().toISOString(),
                exercises: []
            };
            document.getElementById('sessionTitleInput').value = currentSession.title;
            renderExercisesList();
            createNewExercise();
            closeSessionsModal();
            showToast('Nova sessió creada');
        }

        function loadFromStorageOrInitDemo() {
            const sessions = getAllSavedSessions();
            if (sessions.length > 0) {
                loadSessionById(sessions[0].id);
            } else {
                // Carregar un rondo d'exemple per començar
                loadPreset('rondo4v2');
                document.getElementById('exTitle').value = 'Rondo de conservació 4v2';
                document.getElementById('exObjective').value = 'Perfilació i joc a 2 tocs';
                document.getElementById('exSpace').value = '12x12m · 6 jugadors';
                document.getElementById('exDescription').value = '4 jugadors exteriors mantenen la possessió contra 2 defensors interiors. Si els defensors recuperen, canvien el rol amb el jugador que ha perdut la pilota.';
                renderExercisesList();
            }
        }

        // ==========================================
        // UTILITATS
        // ==========================================
        function hexToRgba(hex, alpha) {
            const r = parseInt(hex.slice(1, 3), 16);
            const g = parseInt(hex.slice(3, 5), 16);
            const b = parseInt(hex.slice(5, 7), 16);
            return `rgba(${r}, ${g}, ${b}, ${alpha})`;
        }

        let toastTimeout;
        function showToast(msg) {
            const toast = document.getElementById('toast');
            document.getElementById('toastMsg').textContent = msg;
            toast.classList.remove('opacity-0', 'translate-y-4');
            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.add('opacity-0', 'translate-y-4');
            }, 2600);
        }

        // Tecles ràpides (Suprimir per esborrar element seleccionat)
        window.addEventListener('keydown', (e) => {
            if (e.target.tagName === 'INPUT' || e.target.tagName === 'TEXTAREA') return;
            if ((e.key === 'Delete' || e.key === 'Backspace') && selectedItemId) {
                deleteSelected();
            }
        });
    </script>
</body>
</html>

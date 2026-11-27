```html
<!DOCTYPE html>
<html lang="fr" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GALACTIK GAMER // Launcher & Arcade PC Gaming</title>
    <!-- Chargement de Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Police Google Fonts : Inter & Orbitron -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=Orbitron:wght@600;700;800;900&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Orbitron', 'sans-serif'],
                    },
                    colors: {
                        cyber: {
                            dark: '#09090b',
                            card: '#121216',
                            border: '#27272a',
                            neon: '#10b981',
                            crimson: '#ef4444',
                            amber: '#f59e0b',
                            purple: '#8b5cf6'
                        }
                    },
                    boxShadow: {
                        'neon-green': '0 0 20px rgba(16, 185, 129, 0.3)',
                        'neon-purple': '0 0 25px rgba(139, 92, 246, 0.3)',
                        'neon-red': '0 0 20px rgba(239, 68, 68, 0.25)',
                        'neon-amber': '0 0 20px rgba(245, 158, 11, 0.25)',
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #09090b;
            color: #f4f4f5;
            background-image: 
                radial-gradient(circle at 15% 15%, rgba(16, 185, 129, 0.09) 0%, transparent 45%),
                radial-gradient(circle at 50% 0%, rgba(139, 92, 246, 0.11) 0%, transparent 50%),
                radial-gradient(circle at 85% 30%, rgba(239, 68, 68, 0.08) 0%, transparent 45%);
        }

        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #09090b; }
        ::-webkit-scrollbar-thumb { background: #27272a; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #3f3f46; }

        .glass-panel {
            background: rgba(18, 18, 22, 0.88);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
        }

        .game-card {
            transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1), border-color 0.25s ease, box-shadow 0.25s ease;
        }
        .game-card:hover {
            transform: translateY(-4px);
        }

        #arcade-canvas {
            touch-action: none;
            user-select: none;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col antialiased selection:bg-emerald-500 selection:text-black">

    <!-- BARRE DE NAVIGATION -->
    <header class="sticky top-0 z-40 glass-panel border-b border-zinc-800/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-4">
            <!-- Logo Galactik Gamer -->
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-emerald-400 via-teal-500 to-purple-600 flex items-center justify-center shadow-neon-green">
                    <i data-lucide="orbit" class="w-6 h-6 text-zinc-950 stroke-[2.5]"></i>
                </div>
                <div>
                    <span class="font-display font-extrabold text-lg sm:text-xl tracking-wider text-white">GALACTIK<span class="text-transparent bg-clip-text bg-gradient-to-r from-emerald-400 to-purple-400"> GAMER</span></span>
                    <span class="hidden sm:block text-[10px] uppercase tracking-widest text-emerald-400 font-semibold -mt-1">Launcher PC & Arcade Direct</span>
                </div>
            </div>

            <!-- Indicateur Compatibilité PC Ultra -->
            <div class="hidden lg:flex items-center gap-3 px-4 py-1.5 rounded-full bg-emerald-950/40 border border-emerald-500/30 text-xs text-zinc-200">
                <span class="flex items-center gap-1.5 text-emerald-400 font-bold">
                    <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                    PC ULTRA COMPATIBLE
                </span>
                <span class="text-zinc-600">|</span>
                <span class="flex items-center gap-1 text-zinc-300"><i data-lucide="zap" class="w-3.5 h-3.5 text-amber-400"></i> GTA IV • GTA V • RDR • Horreur Prêts</span>
            </div>

            <!-- Boutons d'action -->
            <div class="flex items-center gap-2 sm:gap-3">
                <button onclick="launchGameByMode('gta', 'GTA Pursuit : Liberty & Los Santos')" class="hidden sm:flex items-center gap-2 bg-purple-600 hover:bg-purple-500 text-white font-bold text-xs sm:text-sm px-3.5 py-2.5 rounded-xl transition-all shadow-neon-purple active:scale-95 cursor-pointer">
                    <i data-lucide="gamepad-2" class="w-4 h-4"></i>
                    <span>Arcade Direct</span>
                </button>
                <button onclick="openAddModal()" class="flex items-center gap-2 bg-emerald-500 hover:bg-emerald-400 text-zinc-950 font-bold text-xs sm:text-sm px-4 py-2.5 rounded-xl transition-all shadow-neon-green active:scale-95 cursor-pointer">
                    <i data-lucide="plus-circle" class="w-4 h-4 stroke-[2.5]"></i>
                    <span>Ajouter un jeu</span>
                </button>
            </div>
        </div>
    </header>

    <!-- SECTION HÉRO : PRÊT À JOUER -->
    <section class="relative overflow-hidden border-b border-zinc-800/80">
        <div class="absolute inset-0 z-0">
            <img src="https://images.unsplash.com/photo-1542751371-adc38448a05e?auto=format&fit=crop&w=1920&q=80" 
                 alt="Setup Gaming PC" 
                 onerror="this.src='https://placehold.co/1920x600/09090b/10b981?text=GALACTIK+GAMER+LAUNCHER'"
                 class="w-full h-full object-cover opacity-20 scale-105">
            <div class="absolute inset-0 bg-gradient-to-t from-[#09090b] via-[#09090b]/80 to-transparent"></div>
            <div class="absolute inset-0 bg-gradient-to-r from-[#09090b] via-[#09090b]/65 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10 sm:py-14 lg:py-16">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                <div class="lg:col-span-8">
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-500/10 border border-emerald-500/30 text-xs font-semibold text-emerald-400 mb-4">
                        <i data-lucide="check-circle-2" class="w-3.5 h-3.5"></i>
                        <span>Configuration PC validée • Lancement instantané</span>
                    </div>
                    
                    <h1 class="font-display text-3xl sm:text-5xl font-black tracking-tight text-white leading-[1.12] mb-4">
                        JOUE SANS LIMITE SUR <span class="text-transparent bg-clip-text bg-gradient-to-r from-emerald-400 via-purple-400 to-amber-400">GALACTIK GAMER</span>.
                    </h1>
                    
                    <p class="text-zinc-300 text-sm sm:text-base lg:text-lg leading-relaxed mb-6 max-w-2xl">
                        Ton PC est taillé pour faire tourner les plus gros titres : plonge dans l'action de <strong>GTA IV</strong> et <strong>GTA V</strong>, chevauche dans <strong>Red Dead Redemption</strong> ou affronte les pires <strong>jeux d'horreur</strong>. Lance tes sessions directement depuis ton hub ou joue immédiatement aux expériences interactives intégrées !
                    </p>

                    <!-- Boutons de lancement rapide par univers -->
                    <div class="flex flex-wrap items-center gap-3">
                        <button onclick="launchGameByMode('gta', 'Mode Poursuite : GTA IV & GTA V')" class="flex items-center gap-2 bg-emerald-500 hover:bg-emerald-400 text-zinc-950 font-extrabold text-xs sm:text-sm px-5 py-3 rounded-xl transition-all shadow-neon-green cursor-pointer">
                            <i data-lucide="play" class="w-4 h-4 fill-zinc-950"></i>
                            <span>Jouer : Action & Poursuite GTA</span>
                        </button>
                        <button onclick="launchGameByMode('rdr', 'Duel Western : Red Dead Redemption')" class="flex items-center gap-2 bg-amber-500/15 hover:bg-amber-500/25 text-amber-300 border border-amber-500/40 font-bold text-xs sm:text-sm px-4 py-3 rounded-xl transition-all cursor-pointer">
                            <i data-lucide="crosshair" class="w-4 h-4 text-amber-400"></i>
                            <span>Duel Red Dead</span>
                        </button>
                        <button onclick="launchGameByMode('horror', 'Survie Nocturne : Horreur PC')" class="flex items-center gap-2 bg-rose-500/15 hover:bg-rose-500/25 text-rose-300 border border-rose-500/40 font-bold text-xs sm:text-sm px-4 py-3 rounded-xl transition-all cursor-pointer">
                            <i data-lucide="skull" class="w-4 h-4 text-rose-400"></i>
                            <span>Survie Horreur</span>
                        </button>
                    </div>
                </div>

                <!-- Carte Statut Machine & Performances -->
                <div class="lg:col-span-4 bg-zinc-900/90 border border-zinc-800 rounded-3xl p-5 backdrop-blur-md shadow-xl">
                    <div class="flex items-center justify-between mb-4 pb-3 border-b border-zinc-800">
                        <span class="font-display text-xs font-bold uppercase tracking-wider text-zinc-300 flex items-center gap-2">
                            <i data-lucide="cpu" class="w-4 h-4 text-emerald-400"></i>
                            Statut PC & Launcher
                        </span>
                        <span class="px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-emerald-500/20 text-emerald-400 border border-emerald-500/30">
                            PRÊT À JOUER
                        </span>
                    </div>
                    <div class="space-y-3 text-xs">
                        <div class="flex justify-between items-center bg-zinc-950/70 p-2.5 rounded-xl border border-zinc-800/80">
                            <span class="text-zinc-400">Red Dead Redemption 1 & 2</span>
                            <span class="text-emerald-400 font-bold">Ultra • 60+ FPS</span>
                        </div>
                        <div class="flex justify-between items-center bg-zinc-950/70 p-2.5 rounded-xl border border-zinc-800/80">
                            <span class="text-zinc-400">GTA V & GTA IV Complete</span>
                            <span class="text-emerald-400 font-bold">Maxed Out • Mods OK</span>
                        </div>
                        <div class="flex justify-between items-center bg-zinc-950/70 p-2.5 rounded-xl border border-zinc-800/80">
                            <span class="text-zinc-400">Action & Survival Horror</span>
                            <span class="text-purple-400 font-bold">Ray Tracing Activé</span>
                        </div>
                    </div>
                    <div class="mt-4 pt-3 border-t border-zinc-800 flex items-center justify-between text-xs text-zinc-400">
                        <span>Bibliothèque installée :</span>
                        <span id="stat-total" class="font-display font-bold text-white text-sm">0 jeux</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- CONTENU PRINCIPAL : FILTRES, RECHERCHE & LAUNCHER DE JEUX -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-8 sm:py-10">
        
        <!-- Barre de contrôle (Filtres + Recherche) -->
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4 mb-8">
            <!-- Boutons de catégories -->
            <div class="flex flex-wrap items-center gap-2" id="category-filters">
                <button data-filter="all" class="filter-btn active px-4 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition-all bg-emerald-500 text-zinc-950 shadow-neon-green cursor-pointer">
                    Tous les jeux
                </button>
                <button data-filter="Monde Ouvert" class="filter-btn px-4 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition-all bg-zinc-900 text-zinc-300 border border-zinc-800 hover:border-amber-500/50 hover:text-amber-400 cursor-pointer flex items-center gap-1.5">
                    <i data-lucide="globe" class="w-4 h-4 text-amber-400"></i>
                    Monde Ouvert (GTA & RDR)
                </button>
                <button data-filter="Action" class="filter-btn px-4 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition-all bg-zinc-900 text-zinc-300 border border-zinc-800 hover:border-purple-500/50 hover:text-purple-400 cursor-pointer flex items-center gap-1.5">
                    <i data-lucide="crosshair" class="w-4 h-4 text-purple-400"></i>
                    Action
                </button>
                <button data-filter="Horreur" class="filter-btn px-4 py-2.5 rounded-xl text-xs sm:text-sm font-semibold transition-all bg-zinc-900 text-zinc-300 border border-zinc-800 hover:border-rose-500/50 hover:text-rose-400 cursor-pointer flex items-center gap-1.5">
                    <i data-lucide="skull" class="w-4 h-4 text-rose-500"></i>
                    Horreur
                </button>
            </div>

            <!-- Recherche -->
            <div class="relative w-full lg:w-72">
                <i data-lucide="search" class="w-4 h-4 text-zinc-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                <input type="text" id="search-input" placeholder="Rechercher GTA, Red Dead, Horreur..." 
                       class="w-full bg-zinc-900 border border-zinc-800 focus:border-emerald-500 rounded-xl pl-10 pr-4 py-2.5 text-sm text-white placeholder-zinc-500 outline-none transition-colors">
            </div>
        </div>

        <!-- Grille des jeux jouables -->
        <div id="games-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <!-- Injecté dynamiquement par JavaScript -->
        </div>

        <!-- État vide si aucun résultat -->
        <div id="empty-state" class="hidden text-center py-16 px-4 bg-zinc-900/40 border border-zinc-800/80 rounded-3xl">
            <div class="w-16 h-16 rounded-2xl bg-zinc-800/80 flex items-center justify-center mx-auto mb-4 text-zinc-400">
                <i data-lucide="ghost" class="w-8 h-8"></i>
            </div>
            <h3 class="font-display text-lg font-bold text-white mb-1">Aucun jeu trouvé</h3>
            <p class="text-zinc-400 text-sm mb-6">Aucun titre ne correspond à ta recherche.</p>
            <button onclick="resetFilters()" class="px-4 py-2 rounded-xl bg-zinc-800 hover:bg-zinc-700 text-white text-sm font-medium transition-colors cursor-pointer">
                Afficher tous les jeux
            </button>
        </div>
    </main>

    <!-- LECTEUR / LAUNCHER INTERACTIF PLEIN ÉCRAN (MINI-JEUX JOUABLES) -->
    <div id="player-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-6 bg-black/90 backdrop-blur-md">
        <div class="bg-zinc-950 border border-zinc-800 rounded-3xl w-full max-w-4xl overflow-hidden shadow-2xl flex flex-col">
            <!-- Barre supérieure du Launcher -->
            <div class="flex items-center justify-between px-5 py-3.5 bg-zinc-900 border-b border-zinc-800">
                <div class="flex items-center gap-3">
                    <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 animate-pulse"></span>
                    <div>
                        <h3 id="player-game-title" class="font-display font-bold text-sm sm:text-base text-white">Lancement du jeu...</h3>
                        <span id="player-game-subtitle" class="text-[11px] text-emerald-400 font-medium">Mode Jouable Direct • Galactik Engine</span>
                    </div>
                </div>
                <div class="flex items-center gap-3">
                    <div class="hidden sm:flex items-center gap-2 px-3 py-1 rounded-lg bg-zinc-950 border border-zinc-800 text-xs">
                        <span class="text-zinc-400">Score :</span>
                        <span id="arcade-score" class="font-display font-bold text-emerald-400">0</span>
                    </div>
                    <button onclick="closePlayerModal()" class="flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-rose-500/15 hover:bg-rose-500/25 text-rose-400 border border-rose-500/30 text-xs font-bold transition-colors cursor-pointer">
                        <i data-lucide="power" class="w-3.5 h-3.5"></i>
                        <span>Quitter</span>
                    </button>
                </div>
            </div>

            <!-- Zone de jeu interactive Canvas -->
            <div class="relative w-full aspect-[16/10] sm:aspect-[16/9] bg-[#07070a] flex items-center justify-center overflow-hidden">
                <canvas id="arcade-canvas" class="w-full h-full block"></canvas>

                <!-- Écran d'accueil / Instructions du mini-jeu -->
                <div id="arcade-overlay" class="absolute inset-0 bg-zinc-950/85 backdrop-blur-sm flex flex-col items-center justify-center p-6 text-center">
                    <div id="arcade-badge" class="px-3 py-1 rounded-full text-xs font-bold bg-emerald-500/20 text-emerald-400 border border-emerald-500/30 mb-3">
                        PRÊT À LANCER
                    </div>
                    <h2 id="arcade-overlay-title" class="font-display text-2xl sm:text-3xl font-black text-white mb-2">
                        Session Prête
                    </h2>
                    <p id="arcade-overlay-desc" class="text-zinc-300 text-xs sm:text-sm max-w-md mb-6 leading-relaxed">
                        Utilise les flèches / ZQSD ou la souris / le tactile pour jouer directement dans ton navigateur !
                    </p>
                    <button onclick="startArcadeSession()" class="flex items-center gap-2 bg-emerald-500 hover:bg-emerald-400 text-zinc-950 font-black text-sm px-6 py-3.5 rounded-2xl shadow-neon-green transition-transform active:scale-95 cursor-pointer">
                        <i data-lucide="play" class="w-5 h-5 fill-zinc-950"></i>
                        <span id="arcade-start-btn-text">DÉMARRER LA PARTIE</span>
                    </button>
                </div>
            </div>

            <!-- Contrôles tactiles / clavier bas de lecteur -->
            <div class="px-5 py-3 bg-zinc-900/90 border-t border-zinc-800 flex flex-wrap items-center justify-between gap-3 text-xs text-zinc-400">
                <div id="arcade-controls-hint" class="flex items-center gap-2">
                    <i data-lucide="keyboard" class="w-4 h-4 text-emerald-400"></i>
                    <span>Contrôles : Flèches Gauche/Droite ou Glisser sur l'écran</span>
                </div>
                <div class="flex items-center gap-2">
                    <button onclick="arcadeMove(-1)" class="sm:hidden px-4 py-2 rounded-lg bg-zinc-800 text-white font-bold active:bg-emerald-500 active:text-black">◀ Gauche</button>
                    <button onclick="arcadeMove(1)" class="sm:hidden px-4 py-2 rounded-lg bg-zinc-800 text-white font-bold active:bg-emerald-500 active:text-black">D

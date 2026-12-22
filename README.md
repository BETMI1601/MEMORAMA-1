# MEMORAMA-1
EBENEZER
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Memorama 10x10 - Desafío de Memoria</title>
    <!-- Tailwind CSS para diseño moderno y responsivo -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Fuente Inter para excelente legibilidad -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background: linear-gradient(135deg, #eef2ff 0%, #f5f3ff 50%, #ecfdf5 100%);
            min-height: 100vh;
        }

        .perspective-1000 {
            perspective: 1000px;
        }

        .card-inner {
            position: relative;
            width: 100%;
            height: 100%;
            text-align: center;
            transition: transform 0.45s cubic-bezier(0.4, 0.2, 0.2, 1);
            transform-style: preserve-3d;
        }

        .card.flipped .card-inner,
        .card.matched .card-inner {
            transform: rotateY(180deg);
        }

        .card-face {
            position: absolute;
            width: 100%;
            height: 100%;
            -webkit-backface-visibility: hidden;
            backface-visibility: hidden;
            border-radius: 0.6rem;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 6px rgba(15, 23, 42, 0.08);
            user-select: none;
        }

        .card-front {
            background: linear-gradient(135deg, #6366f1 0%, #8b5cf6 100%);
            border: 1px solid rgba(255, 255, 255, 0.25);
        }

        .card:hover:not(.flipped):not(.matched) .card-front {
            background: linear-gradient(135deg, #4f46e5 0%, #7c3aed 100%);
        }

        .card-back {
            background: #ffffff;
            border: 2px solid #e2e8f0;
            transform: rotateY(180deg);
        }

        .card.matched .card-back {
            background: #ecfdf5;
            border-color: #10b981;
            box-shadow: 0 0 0 2px rgba(16, 185, 129, 0.2);
        }

        .card.mismatch .card-back {
            background: #fff1f2;
            border-color: #f43f5e;
        }

        /* Cuadrícula con coordenadas A-J (columnas) y 1-10 (filas) */
        .board-wrapper {
            overflow-x: auto;
            -webkit-overflow-scrolling: touch;
        }

        .memory-grid-labeled {
            display: grid;
            grid-template-columns: 2.2rem repeat(10, minmax(3.2rem, 1fr));
            gap: 0.45rem;
            min-width: 660px;
        }

        @media (min-width: 1024px) {
            .memory-grid-labeled {
                grid-template-columns: 2.5rem repeat(10, minmax(0, 1fr));
                gap: 0.5rem;
                min-width: 0;
            }
        }

        .coord-label {
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 800;
            font-size: 0.8rem;
            color: #4f46e5;
            background: rgba(238, 242, 255, 0.9);
            border: 1px solid rgba(199, 210, 254, 0.8);
            border-radius: 0.5rem;
            user-select: none;
        }

        .card-img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            border-radius: 0.5rem;
            display: block;
        }

        /* Animación de entrada para el modal */
        @keyframes modalFadeIn {
            from { opacity: 0; transform: scale(0.9); }
            to { opacity: 1; transform: scale(1); }
        }
        .animate-modal {
            animation: modalFadeIn 0.3s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }
    </style>
</head>
<body class="text-slate-800 antialiased flex flex-col items-center py-6 px-3 sm:px-6">

    <!-- Encabezado y Panel de Control -->
    <header class="w-full max-w-6xl mb-5">
        <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4 bg-white/85 backdrop-blur-md p-4 sm:p-5 rounded-2xl shadow-lg border border-white">
            <!-- Título -->
            <div class="text-center lg:text-left">
                <h1 class="text-2xl sm:text-3xl font-extrabold bg-gradient-to-r from-indigo-600 to-purple-600 bg-clip-text text-transparent tracking-tight">
                    Memorama 10x10
                </h1>
                <p class="text-xs sm:text-sm text-slate-500 font-medium mt-0.5">
                    Coordenadas A–J / 1–10 · 50 pares editables
                </p>
            </div>

            <!-- Estadísticas en tiempo real -->
            <div class="flex items-center justify-center gap-3 sm:gap-4">
                <!-- Pares encontrados -->
                <div class="flex flex-col items-center bg-indigo-50/80 border border-indigo-100 px-3.5 py-2 rounded-xl min-w-[88px]">
                    <span class="text-[11px] uppercase tracking-wider font-bold text-indigo-500">Pares</span>
                    <span id="pairs-count" class="text-lg sm:text-xl font-extrabold text-indigo-900">0/50</span>
                </div>
                <!-- Movimientos -->
                <div class="flex flex-col items-center bg-purple-50/80 border border-purple-100 px-3.5 py-2 rounded-xl min-w-[88px]">
                    <span class="text-[11px] uppercase tracking-wider font-bold text-purple-500">Movimientos</span>
                    <span id="moves-count" class="text-lg sm:text-xl font-extrabold text-purple-900">0</span>
                </div>
                <!-- Cronómetro -->
                <div class="flex flex-col items-center bg-emerald-50/80 border border-emerald-100 px-3.5 py-2 rounded-xl min-w-[88px]">
                    <span class="text-[11px] uppercase tracking-wider font-bold text-emerald-600">Tiempo</span>
                    <span id="timer-display" class="text-lg sm:text-xl font-extrabold text-emerald-900 font-mono">00:00</span>
                </div>
            </div>

            <!-- Botones de acción -->
            <div class="flex flex-wrap items-center justify-center gap-2">
                <button id="edit-btn"
                    class="flex items-center gap-1.5 bg-purple-600 hover:bg-purple-700 active:scale-95 text-white font-semibold text-xs sm:text-sm px-3.5 py-2.5 rounded-xl shadow-md shadow-purple-600/20 transition cursor-pointer">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.2">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z" />
                    </svg>
                    <span>Editar imágenes</span>
                </button>
                <button id="preview-btn"
                    class="flex items-center gap-1.5 bg-amber-500 hover:bg-amber-600 active:scale-95 text-white font-semibold text-xs sm:text-sm px-3.5 py-2.5 rounded-xl shadow-md shadow-amber-500/20 transition cursor-pointer disabled:opacity-50 disabled:cursor-not-allowed">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.2">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                        <path stroke-linecap="round" stroke-linejoin="round" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
                    </svg>
                    <span>Vista previa (3s)</span>
                </button>
                <button id="restart-btn"
                    class="flex items-center gap-1.5 bg-indigo-600 hover:bg-indigo-700 active:scale-95 text-white font-semibold text-xs sm:text-sm px-3.5 py-2.5 rounded-xl shadow-md shadow-indigo-600/20 transition cursor-pointer">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.2">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
                    </svg>
                    <span>Reiniciar</span>
                </button>
            </div>
        </div>

        <!-- Barra de progreso -->
        <div class="mt-3 bg-white/80 p-2 rounded-xl shadow-sm border border-white flex items-center gap-3">
            <span class="text-xs font-bold text-slate-500 whitespace-nowrap pl-1">Progreso</span>
            <div class="w-full bg-slate-200/80 rounded-full h-3 overflow-hidden">
                <div id="progress-bar" class="bg-gradient-to-r from-indigo-500 via-purple-500 to-emerald-500 h-full rounded-full transition-all duration-300" style="width: 0%"></div>
            </div>
            <span id="progress-text" class="text-xs font-extrabold text-indigo-700 min-w-[36px] text-right pr-1">0%</span>
        </div>
    </header>

    <!-- Tablero de Juego 10x10 con coordenadas -->
    <main class="w-full max-w-6xl flex-1">
        <div class="board-wrapper bg-white/60 backdrop-blur-sm p-3 sm:p-4 rounded-2xl shadow-xl border border-white/80">
            <div id="game-board" class="memory-grid-labeled">
                <!-- Coordenadas A-J, 1-10 y las 100 cartas se generan dinámicamente -->
            </div>
        </div>
    </main>

    <!-- Pie de página discreto -->
    <footer class="mt-5 text-center text-xs text-slate-500">
        Haz clic en dos cartas para revelarlas. Si no coinciden, se voltearán automáticamente tras 850 ms.
    </footer>

    <!-- Modal Editor de Imágenes / Pares -->
    <div id="editor-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-sm p-3 sm:p-5">
        <div class="bg-white rounded-3xl shadow-2xl max-w-5xl w-full max-h-[92vh] flex flex-col animate-modal border border-slate-100 overflow-hidden">
            <!-- Cabecera del modal -->
            <div class="p-4 sm:p-5 border-b border-slate-100 flex flex-wrap items-center justify-between gap-3 bg-slate-50/70">
                <div>
                    <h2 class="text-xl sm:text-2xl font-extrabold text-slate-800">Editor de Imágenes y Pares</h2>
                    <p class="text-xs sm:text-sm text-slate-500">Personaliza los 50 pares con fotos locales, URLs, emojis o texto corto.</p>
                </div>
                <button id="close-editor-btn" class="text-slate-400 hover:text-slate-700 p-2 rounded-xl hover:bg-slate-200/60 transition cursor-pointer" aria-label="Cerrar editor">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.2">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                    </svg>
                </button>
            </div>

            <!-- Barra de acciones rápidas del editor -->
            <div class="px-4 sm:px-5 py-3 bg-indigo-50/60 border-b border-indigo-100 flex flex-wrap items-center justify-between gap-3">
                <div class="flex flex-wrap items-center gap-2">
                    <label class="inline-flex items-center gap-1.5 bg-indigo-600 hover:bg-indigo-700 text-white font-semibold text-xs sm:text-sm px-3.5 py-2 rounded-xl shadow-sm transition cursor-pointer">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.2">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12" />
                        </svg>
                        <span>Subir varias imágenes a la vez</span>
                        <input id="bulk-upload-input" type="file" accept="image/*" multiple class="hidden">
                    </label>
                    <button id="restore-defaults-btn" type="button"
                        class="inline-flex items-center gap-1.5 bg-white hover:bg-rose-50 text-rose-600 border border-rose-200 font-semibold text-xs sm:text-sm px-3.5 py-2 rounded-xl transition cursor-pointer">
                        Restaurar originales
                    </button>
                </div>
                <span id="editor-status" class="text-xs font-semibold text-indigo-700"></span>
            </div>

            <!-- Lista de los 50 pares -->
            <div id="editor-list" class="p-4 sm:p-5 overflow-y-auto flex-1 grid grid-cols-1 md:grid-cols-2 gap-3 bg-slate-50/30">
                <!-- Generado dinámicamente -->
            </div>

            <!-- Pie del modal -->
            <div class="p-4 border-t border-slate-100 bg-white flex flex-wrap items-center justify-end gap-2.5">
                <button id="cancel-editor-btn" type="button"
                    class="px-4 py-2.5 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100 transition cursor-pointer">
                    Cancelar
                </button>
                <button id="save-editor-btn" type="button"
                    class="px-5 py-2.5 rounded-xl text-sm font-bold text-white bg-gradient-to-r from-indigo-600 to-purple-600 hover:from-indigo-700 hover:to-purple-700 shadow-md shadow-indigo-500/25 transition cursor-pointer">
                    Guardar y reiniciar partida
                </button>
            </div>
        </div>
    </div>

    <!-- Modal de Felicitación al completar los 50 pares -->
    <div id="victory-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
        <div class="bg-white rounded-3xl shadow-2xl max-w-md w-full p-6 sm:p-8 text-center animate-modal border border-slate-100">
            <div class="w-20 h-20 mx-auto bg-gradient-to-tr from-emerald-400 to-teal-500 rounded-full flex items-center justify-center text-4xl shadow-lg shadow-emerald-500/30 mb-4">
                🏆
            </div>
            <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-800 mb-2">
                ¡Felicidades!
            </h2>
            <p class="text-slate-600 text-sm sm:text-base mb-6">
                Has completado el tablero de 10x10 encontrando los 50 pares.
            </p>
            
            <div class="grid grid-cols-2 gap-3 mb-7">
                <div class="bg-emerald-50 border border-emerald-100 p-3 rounded-2xl">
                    <div class="text-xs font-bold uppercase text-emerald-600 mb-1">Tiempo final</div>
                    <div id="final-time" class="text-2xl font-extrabold text-emerald-900 font-mono">00:00</div>
                </div>
                <div class="bg-purple-50 border border-purple-100 p-3 rounded-2xl">
                    <div class="text-xs font-bold uppercase text-purple-600 mb-1">Movimientos</div>
                    <div id="final-moves" class="text-2xl font-extrabold text-purple-900">0</div>
                </div>
            </div>

            <button id="play-again-btn"
                class="w-full bg-gradient-to-r from-indigo-600 to-purple-600 hover:from-indigo-700 hover:to-purple-700 active:scale-[0.98] text-white font-bold py-3.5 px-6 rounded-2xl shadow-lg shadow-indigo-500/30 transition cursor-pointer text-base">
                Jugar de nuevo
            </button>
        </div>
    </div>

    <script>
        // Clave de localStorage para persistir los pares editados
        const STORAGE_KEY = 'memorama_10x10_custom_pairs_v1';
        const COL_LETTERS = ['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J'];

        // 50 emojis distintos, nítidos y muy diferenciados por categoría
        const DEFAULT_EMOJIS = [
            // Animales (10)
            '🐶', '🐱', '🦁', '🐼', '🦊', '🐸', '🐧', '🦋', '🐙', '🐢',
            // Frutas y comida (10)
            '🍎', '🍌', '🍉', '🍓', '🍍', '🥑', '🍕', '🍔', '🍦', '🍩',
            // Vehículos (8)
            '🚗', '🚒', '🚀', '✈️', '🚢', '🚲', '🚂', '🚁',
            // Deportes (7)
            '⚽', '🏀', '🎾', '🏈', '🎱', '🏓', '🎯',
            // Naturaleza y clima (7)
            '🌞', '🌙', '🌈', '🔥', '❄️', '🌵', '🌻',
            // Objetos e íconos (8)
            '🎸', '🎮', '💎', '👑', '⏰', '💡', '🔑', '🎁'
        ];

        /**
         * Carga los pares guardados en localStorage o devuelve los 50 emojis por defecto.
         */
        function loadPairsFromStorage() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (raw) {
                    const parsed = JSON.parse(raw);
                    if (Array.isArray(parsed) && parsed.length === 50) {
                        return parsed;
                    }
                }
            } catch (err) {
                console.warn('No se pudieron cargar los pares de localStorage:', err);
            }
            return DEFAULT_EMOJIS.map(emoji => ({ type: 'text', value: emoji }));
        }

        // Lista activa de los 50 pares y borrador temporal para el editor
        let currentPairs = loadPairsFromStorage();
        let draftPairs = [];

        // Referencias a elementos del DOM
        const boardElement = document.getElementById('game-board');
        const pairsCountEl = document.getElementById('pairs-count');
        const movesCountEl = document.getElementById('moves-count');
        const timerDisplayEl = document.getElementById('timer-display');
        const progressBarEl = document.getElementById('progress-bar');
        const progressTextEl = document.getElementById('progress-text');
        const restartBtn = document.getElementById('restart-btn');
        const previewBtn = document.getElementById('preview-btn');
        const editBtn = document.getElementById('edit-btn');
        const victoryModal = document.getElementById('victory-modal');
        const finalTimeEl = document.getElementById('final-time');
        const finalMovesEl = document.getElementById('final-moves');
        const playAgainBtn = document.getElementById('play-again-btn');

        // Referencias del editor
        const editorModal = document.getElementById('editor-modal');
        const closeEditorBtn = document.getElementById('close-editor-btn');
        const cancelEditorBtn = document.getElementById('cancel-editor-btn');
        const saveEditorBtn = document.getElementById('save-editor-btn');
        const restoreDefaultsBtn = document.getElementById('restore-defaults-btn');
        const bulkUploadInput = document.getElementById('bulk-upload-input');
        const editorListEl = document.getElementById('editor-list');
        const editorStatusEl = document.getElementById('editor-status');

        // Estado del juego
        let firstCard = null;
        let secondCard = null;
        let lockBoard = false;
        let matchedPairs = 0;
        let moves = 0;
        let secondsElapsed = 0;
        let timerInterval = null;
        let gameStarted = false;
        let previewTimeout = null;
        const TOTAL_PAIRS = 50;
        const MISMATCH_DELAY = 850;

        /**
         * Mezcla un arreglo en su lugar usando el algoritmo Fisher-Yates.
         */
        function shuffleFisherYates(array) {
            const arr = array.slice();
            for (let i = arr.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [arr[i], arr[j]] = [arr[j], arr[i]];
            }
            return arr;
        }

        /**
         * Da formato MM:SS a un número de segundos.
         */
        function formatTime(totalSeconds) {
            const mins = String(Math.floor(totalSeconds / 60)).padStart(2, '0');
            const secs = String(totalSeconds % 60).padStart(2, '0');
            return `${mins}:${secs}`;
        }

        /**
         * Inicia el cronómetro en el primer clic de la partida.
         */
        function startTimer() {
            if (gameStarted) return;
            gameStarted = true;
            timerInterval = setInterval(() => {
                secondsElapsed++;
                timerDisplayEl.textContent = formatTime(secondsElapsed);
            }, 1000);
        }

        /**
         * Detiene y reinicia el cronómetro.
         */
        function resetTimer() {
            clearInterval(timerInterval);
            timerInterval = null;
            gameStarted = false;
            secondsElapsed = 0;
            timerDisplayEl.textContent = '00:00';
        }

        /**
         * Actualiza los contadores y la barra de progreso en el panel superior.
         */
        function updateStats() {
            pairsCountEl.textContent = `${matchedPairs}/${TOTAL_PAIRS}`;
            movesCountEl.textContent = moves;
            const percent = Math.round((matchedPairs / TOTAL_PAIRS) * 100);
            progressBarEl.style.width = `${percent}%`;
            progressTextEl.textContent = `${percent}%`;
        }

        /**
         * Genera el HTML visual del contenido de un par (imagen o emoji/texto).
         */
        function renderPairContentHTML(item) {
            if (item.type === 'image' && item.value) {
                return `<img src="${item.value}" alt="Imagen del par" class="card-img" loading="lazy">`;
            }
            const safeText = String(item.value || '?')
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;');
            const sizeClass = safeText.length > 3 ? 'text-xs sm:text-sm font-bold px-1 break-words leading-tight' : 'text-2xl sm:text-3xl leading-none';
            return `<span class="${sizeClass}">${safeText}</span>`;
        }

        /**
         * Inicializa o reinicia el tablero completo de 10x10 con coordenadas A-J y 1-10.
         */
        function initGame() {
            if (previewTimeout) {
                clearTimeout(previewTimeout);
                previewTimeout = null;
            }

            victoryModal.classList.add('hidden');
            victoryModal.classList.remove('flex');

            firstCard = null;
            secondCard = null;
            lockBoard = false;
            matchedPairs = 0;
            moves = 0;
            previewBtn.disabled = false;

            resetTimer();
            updateStats();

            // Duplicar los 50 pares conservando su pairId único y mezclar con Fisher-Yates
            const pairedDeck = [];
            currentPairs.forEach((item, idx) => {
                pairedDeck.push({ pairId: idx, ...item });
                pairedDeck.push({ pairId: idx, ...item });
            });
            const deck = shuffleFisherYates(pairedDeck);

            boardElement.innerHTML = '';
            const fragment = document.createDocumentFragment();

            // Esquina superior izquierda vacía
            const corner = document.createElement('div');
            corner.className = 'coord-label text-[11px] text-slate-400 bg-slate-100/80 border-slate-200';
            corner.textContent = '#';
            fragment.appendChild(corner);

            // Encabezados de columnas A - J
            COL_LETTERS.forEach(letter => {
                const colHeader = document.createElement('div');
                colHeader.className = 'coord-label py-1.5';
                colHeader.textContent = letter;
                fragment.appendChild(colHeader);
            });

            // 10 filas (1 - 10) con 10 cartas por fila
            for (let row = 0; row < 10; row++) {
                // Etiqueta de fila (número 1..10)
                const rowHeader = document.createElement('div');
                rowHeader.className = 'coord-label';
                rowHeader.textContent = row + 1;
                fragment.appendChild(rowHeader);

                for (let col = 0; col < 10; col++) {
                    const index = row * 10 + col;
                    const item = deck[index];
                    const coord = `${COL_LETTERS[col]}${row + 1}`;

                    const card = document.createElement('button');
                    card.type = 'button';
                    card.className = 'card perspective-1000 aspect-square w-full cursor-pointer focus:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500 rounded-[0.6rem]';
                    card.dataset.pairId = String(item.pairId);
                    card.dataset.coord = coord;
                    card.setAttribute('aria-label', `Carta ${coord}`);
                    card.title = `Coordenada ${coord}`;

                    card.innerHTML = `
                        <div class="card-inner">
                            <div class="card-face card-front flex-col">
                                <span class="text-sm sm:text-base font-extrabold text-white/85 leading-none">${coord}</span>
                            </div>
                            <div class="card-face card-back overflow-hidden relative">
                                ${renderPairContentHTML(item)}
                                <span class="absolute bottom-0.5 right-1 text-[9px] font-bold text-slate-500/80 bg-white/80 px-1 rounded leading-tight pointer-events-none">${coord}</span>
                            </div>
                        </div>
                    `;

                    card.addEventListener('click', handleCardClick);
                    fragment.appendChild(card);
                }
            }

            boardElement.appendChild(fragment);
        }

        /**
         * Maneja el clic del usuario en una carta del tablero.
         */
        function handleCardClick(e) {
            const clickedCard = e.currentTarget;
            if (lockBoard) return;
            if (clickedCard === firstCard) return;
            if (clickedCard.classList.contains('matched')) return;

            startTimer();
            clickedCard.classList.add('flipped');

            if (!firstCard) {
                firstCard = clickedCard;
                return;
            }

            secondCard = clickedCard;
            moves++;
            updateStats();
            checkForMatch();
        }

        /**
         * Compara las dos cartas volteadas usando su identificador único de par.
         */
        function checkForMatch() {
            const isMatch = firstCard.dataset.pairId === secondCard.dataset.pairId;

            if (isMatch) {
                handleMatch();
            } else {
                handleMismatch();
            }
        }

        /**
         * Lógica cuando las dos cartas coinciden.
         */
        function handleMatch() {
            firstCard.classList.add('matched');
            secondCard.classList.add('matched');
            firstCard.setAttribute('aria-label', `Par encontrado en ${firstCard.dataset.coord}`);
            secondCard.setAttribute('aria-label', `Par encontrado en ${secondCard.dataset.coord}`);

            matchedPairs++;
            updateStats();

            firstCard = null;
            secondCard = null;

            if (matchedPairs === TOTAL_PAIRS) {
                clearInterval(timerInterval);
                setTimeout(showVictoryModal, 500);
            }
        }

        /**
         * Lógica cuando NO coinciden: bloquea el tablero, espera 850 ms y voltea automáticamente.
         */
        function handleMismatch() {
            lockBoard = true;
            firstCard.classList.add('mismatch');
            secondCard.classList.add('mismatch');

            setTimeout(() => {
                firstCard.classList.remove('flipped', 'mismatch');
                secondCard.classList.remove('flipped', 'mismatch');
                firstCard = null;
                secondCard = null;
                lockBoard = false;
            }, MISMATCH_DELAY);
        }

        /**
         * Revela temporalmente todas las cartas no encontradas durante 3 segundos.
         */
        function triggerPreview() {
            if (lockBoard) return;
            const unmatchedCards = Array.from(boardElement.querySelectorAll('.card:not(.matched)'));
            if (unmatchedCards.length === 0) return;

            lockBoard = true;
            previewBtn.disabled = true;

            unmatchedCards.forEach(card => card.classList.add('flipped'));

            previewTimeout = setTimeout(() => {
                unmatchedCards.forEach(card => {
                    // Mantener volteada si era la primera carta ya elegida por el usuario
                    if (card !== firstCard) {
                        card.classList.remove('flipped');
                    }
                });
                lockBoard = false;
                previewBtn.disabled = false;
                previewTimeout = null;
            }, 3000);
        }

        /**
         * Muestra el modal de felicitación al completar los 50 pares.
         */
        function showVictoryModal() {
            finalTimeEl.textContent = formatTime(secondsElapsed);
            finalMovesEl.textContent = moves;
            victoryModal.classList.remove('hidden');
            victoryModal.classList.add('flex');
        }

        // ==================== EDITOR DE IMÁGENES / PARES ====================

        /**
         * Redimensiona y comprime una imagen local a Base64 (JPEG) usando Canvas
         * para no saturar el límite de localStorage.
         */
        function resizeImageToBase64(file, maxSize = 220, quality = 0.72) {
            return new Promise((resolve, reject) => {
                const reader = new FileReader();
                reader.onerror = () => reject(new Error('Error al leer archivo'));
                reader.onload = (e) => {
                    const img = new Image();
                    img.onerror = () => reject(new Error('Imagen no válida'));
                    img.onload = () => {
                        const canvas = document.createElement('canvas');
                        let width = img.width;
                        let height = img.height;

                        if (width > height && width > maxSize) {
                            height = Math.round((height * maxSize) / width);
                            width = maxSize;
                        } else if (height > maxSize) {
                            width = Math.round((width * maxSize) / height);
                            height = maxSize;
                        }

                        canvas.width = width;
                        canvas.height = height;
                        const ctx = canvas.getContext('2d');
                        ctx.fillStyle = '#ffffff';
                        ctx.fillRect(0, 0, width, height);
                        ctx.drawImage(img, 0, 0, width, height);
                        resolve(canvas.toDataURL('image/jpeg', quality));
                    };
                    img.src = e.target.result;
                };
                reader.readAsDataURL(file);
            });
        }

        function setEditorStatus(msg, isError = false) {
            editorStatusEl.textContent = msg;
            editorStatusEl.className = `text-xs font-semibold ${isError ? 'text-rose-600' : 'text-indigo-700'}`;
        }

        function openEditor() {
            draftPairs = currentPairs.map(item => ({ ...item }));
            setEditorStatus('');
            renderEditorList();
            editorModal.classList.remove('hidden');
            editorModal.classList.add('flex');
        }

        function closeEditor() {
            editorModal.classList.add('hidden');
            editorModal.classList.remove('flex');
        }

        function renderEditorList() {
            editorListEl.innerHTML = '';
            const fragment = document.createDocumentFragment();

            draftPairs.forEach((item, index) => {
                const row = document.createElement('div');
                row.className = 'flex items-center gap-3 bg-white p-3 rounded-2xl border border-slate-200/80 shadow-sm';

                const previewHTML = item.type === 'image' && item.value
                    ? `<img src="${item.value}" alt="Par ${index + 1}" class="w-full h-full object-cover rounded-xl">`
                    : `<span class="text-xl leading-none font-bold text-slate-700 px-1 truncate">${String(item.value || '?').replace(/</g, '&lt;')}</span>`;

                row.innerHTML = `
                    <div class="flex flex-col items-center justify-center min-w-[46px]">
                        <span class="text-[10px] font-bold uppercase text-slate-400">Par</span>
                        <span class="text-sm font-extrabold text-indigo-600">${index + 1}</span>
                    </div>
                    <div id="preview-box-${index}" class="w-12 h-12 shrink-0 rounded-xl bg-slate-100 border border-slate-200 flex items-center justify-center overflow-hidden">
                        ${previewHTML}
                    </div>
                    <div class="flex-1 min-w-0 flex flex-col gap-1.5">
                        <input type="text"
                            class="w-full text-xs sm:text-sm px-2.5 py-1.5 rounded-lg border border-slate-200 focus:outline-none focus:ring-2 focus:ring-indigo-500"
                            placeholder="Emoji, texto corto o URL de imagen..."
                            value="${item.type === 'image' && item.value.startsWith('data:') ? '' : String(item.value || '').replace(/"/g, '&quot;')}"
                            data-pair-input="${index}">
                        <div class="flex items-center gap-2">
                            <label class="text-[11px] font-semibold text-indigo-600 hover:text-indigo-800 cursor-pointer underline-offset-2 hover:underline">
                                Subir archivo
                                <input type="file" accept="image/*" class="hidden" data-pair-file="${index}">
                            </label>
                            <span class="text-slate-300">·</span>
                            <button type="button" class="text-[11px] font-semibold text-slate-500 hover:text-rose-600 cursor-pointer" data-pair-reset="${index}">
                                Usar original (${DEFAULT_EMOJIS[index]})
                            </button>
                        </div>
                    </div>
                `;

                const textInput = row.querySelector(`[data-pair-input="${index}"]`);
                const fileInput = row.querySelector(`[data-pair-file="${index}"]`);
                const resetBtn = row.querySelector(`[data-pair-reset="${index}"]`);
                const previewBox = row.querySelector(`#preview-box-${index}`);

                textInput.addEventListener('input', (e) => {
                    const val = e.target.value.trim();
                    if (!val) {
                        draftPairs[index] = { type: 'text', value: DEFAULT_EMOJIS[index] };
                    } else if (/^https?:\/\//i.test(val)) {
                        draftPairs[index] = { type: 'image', value: val };
                    } else {
                        draftPairs[index] = { type: 'text', value: val.slice(0, 12) };
                    }
                    const current = draftPairs[index];
                    previewBox.innerHTML = current.type === 'image'
                        ? `<img src="${current.value}" alt="Par ${index + 1}" class="w-full h-full object-cover rounded-xl">`
                        : `<span class="text-xl leading-none font-bold text-slate-700 px-1 truncate">${String(current.value).replace(/</g, '&lt;')}</span>`;
                });

                fileInput.addEventListener('change', async (e) => {
                    const file = e.target.files?.[0];
                    if (!file) return;
                    try {
                        setEditorStatus(`Optimizando imagen del Par ${index + 1}...`);
                        const base64 = await resizeImageToBase64(file);
                        draftPairs[index] = { type: 'image', value: base64 };
                        textInput.value = '';
                        previewBox.innerHTML = `<img src="${base64}" alt="Par ${index + 1}" class="w-full h-full object-cover rounded-xl">`;
                        setEditorStatus(`Imagen asignada al Par ${index + 1}.`);
                    } catch (err) {
                        setEditorStatus(`No se pudo cargar la imagen del Par ${index + 1}.`, true);
                    }
                });

                resetBtn.addEventListener('click', () => {
                    draftPairs[index] = { type: 'text', value: DEFAULT_EMOJIS[index] };
                    textInput.value = DEFAULT_EMOJIS[index];
                    previewBox.innerHTML = `<span class="text-xl leading-none font-bold text-slate-700">${DEFAULT_EMOJIS[index]}</span>`;
                });

                fragment.appendChild(row);
            });

            editorListEl.appendChild(fragment);
        }

        // Subida múltiple de imágenes asignadas desde el Par 1 en adelante
        bulkUploadInput.addEventListener('change', async (e) => {
            const files = Array.from(e.target.files || []).slice(0, TOTAL_PAIRS);
            if (files.length === 0) return;

            setEditorStatus(`Procesando ${files.length} imagen(es)...`);
            let loaded = 0;
            for (let i = 0; i < files.length; i++) {
                try {
                    const base64 = await resizeImageToBase64(files[i]);
                    draftPairs[i] = { type: 'image', value: base64 };
                    loaded++;
                } catch (err) {
                    console.warn(`Error en imagen ${i + 1}:`, err);
                }
            }
            bulkUploadInput.value = '';
            renderEditorList();
            setEditorStatus(`${loaded} imagen(es) asignada(s) desde el Par 1.`);
        });

        restoreDefaultsBtn.addEventListener('click', () => {
            draftPairs = DEFAULT_EMOJIS.map(emoji => ({ type: 'text', value: emoji }));
            renderEditorList();
            setEditorStatus('Se restauraron los 50 emojis originales. Pulsa "Guardar" para aplicar.');
        });

        saveEditorBtn.addEventListener('click', () => {
            currentPairs = draftPairs.map(item => ({ ...item }));
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(currentPairs));
            } catch (err) {
                setEditorStatus('Aviso: almacenamiento lleno. Las imágenes se aplicarán solo en esta sesión.', true);
            }
            closeEditor();
            initGame();
        });

        // Eventos de los botones
        editBtn.addEventListener('click', openEditor);
        closeEditorBtn.addEventListener('click', closeEditor);
        cancelEditorBtn.addEventListener('click', closeEditor);
        restartBtn.addEventListener('click', initGame);
        playAgainBtn.addEventListener('click', initGame);
        previewBtn.addEventListener('click', triggerPreview);

        // Iniciar la primera partida al cargar la página
        window.addEventListener('DOMContentLoaded', initGame);
    </script>
</body>

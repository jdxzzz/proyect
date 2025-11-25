<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simulador del Dilema del Prisionero Multijugador</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f7f7f7;
        }
        .card {
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -2px rgba(0, 0, 0, 0.06);
        }
        .cooperate-btn {
            background-color: #10b981;
            transition: background-color 0.15s;
        }
        .cooperate-btn:hover {
            background-color: #059669;
        }
        .defect-btn {
            background-color: #ef4444;
            transition: background-color 0.15s;
        }
        .defect-btn:hover {
            background-color: #dc2626;
        }
        .strategy-badge {
            font-size: 0.75rem;
            padding: 0.2rem 0.5rem;
            border-radius: 9999px;
        }
    </style>
</head>
<body class="p-4 md:p-8 min-h-screen">

    <div id="app" class="max-w-6xl mx-auto">
        <h1 class="text-4xl font-bold text-center text-gray-800 mb-8">Simulador del Dilema del Prisionero Multijugador</h1>

        <!-- SECCIÓN DE CONFIGURACIÓN -->
        <div id="config-section" class="bg-white p-6 md:p-8 rounded-xl card mb-8">
            <h2 class="text-2xl font-semibold mb-6 text-gray-700 border-b pb-3">1. Configuración del Juego</h2>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-6">
                <!-- Número de Jugadores -->
                <div>
                    <label for="num-players" class="block text-sm font-medium text-gray-700 mb-1">Número de Jugadores (2-5)</label>
                    <input type="number" id="num-players" min="2" max="5" value="3" class="w-full p-2 border border-gray-300 rounded-lg focus:ring-emerald-500 focus:border-emerald-500">
                </div>

                <!-- Tipo de Ronda -->
                <div>
                    <label for="game-type" class="block text-sm font-medium text-gray-700 mb-1">Tipo de Juego</label>
                    <select id="game-type" class="w-full p-2 border border-gray-300 rounded-lg focus:ring-emerald-500 focus:border-emerald-500">
                        <option value="single">Una sola ronda</option>
                        <option value="repeated" selected>Rondas repetidas</option>
                    </select>
                </div>

                <!-- Número de Rondas (si es repetido) -->
                <div id="rounds-group">
                    <label for="num-rounds" class="block text-sm font-medium text-gray-700 mb-1">Número de Rondas (5-50)</label>
                    <input type="number" id="num-rounds" min="5" max="50" value="10" class="w-full p-2 border border-gray-300 rounded-lg focus:ring-emerald-500 focus:border-emerald-500">
                </div>
            </div>

            <div id="player-inputs" class="space-y-4 mb-6">
                <!-- Los inputs de jugadores se generarán aquí -->
            </div>

            <button onclick="startGame()" class="w-full bg-blue-600 text-white p-3 rounded-lg font-semibold hover:bg-blue-700 transition duration-150">
                Iniciar Simulación
            </button>
        </div>

        <!-- SECCIÓN DE SIMULACIÓN -->
        <div id="game-section" class="hidden bg-white p-6 md:p-8 rounded-xl card mb-8">
            <h2 class="text-2xl font-semibold mb-6 text-gray-700 border-b pb-3">2. Ronda <span id="current-round">1</span> de <span id="total-rounds">10</span></h2>
            
            <div class="flex flex-col md:flex-row justify-between items-center mb-6">
                <p class="text-lg font-medium text-gray-600 mb-4 md:mb-0">
                    <span id="cooperators-count">0</span> Cooperan, <span id="defectors-count">0</span> Traicionan
                </p>
                <div id="game-controls" class="flex space-x-3">
                    <button onclick="playRound()" class="bg-green-600 text-white p-2 px-4 rounded-lg font-semibold hover:bg-green-700 transition duration-150">
                        Ejecutar Ronda
                    </button>
                    <button onclick="endGame()" class="bg-red-500 text-white p-2 px-4 rounded-lg font-semibold hover:bg-red-600 transition duration-150">
                        Terminar Simulación
                    </button>
                </div>
            </div>
            
            <!-- Tabla de decisiones y estrategias -->
            <div id="decision-table-container" class="overflow-x-auto mb-6">
                <table class="min-w-full divide-y divide-gray-200">
                    <thead class="bg-gray-50">
                        <tr>
                            <th class="px-3 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Jugador</th>
                            <th class="px-3 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider w-1/3">Estrategia</th>
                            <th class="px-3 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider w-1/4">Decisión (C/D)</th>
                            <th class="px-3 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Penalidad (Años)</th>
                            <th class="px-3 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Última de Rivales</th>
                        </tr>
                    </thead>
                    <tbody id="player-decisions-body" class="bg-white divide-y divide-gray-200">
                        <!-- Filas de jugadores aquí -->
                    </tbody>
                </table>
            </div>
            
            <!-- Análisis de Nash y Mensaje -->
            <div id="nash-analysis" class="p-4 rounded-lg text-center font-bold text-white hidden">
                <!-- Resultado del análisis de Nash -->
            </div>
        </div>

        <!-- SECCIÓN DE RESULTADOS TOTALES -->
        <div id="results-section" class="hidden bg-white p-6 md:p-8 rounded-xl card">
            <h2 class="text-2xl font-semibold mb-6 text-gray-700 border-b pb-3">3. Resultados Finales</h2>
            
            <div id="final-results-table-container" class="overflow-x-auto">
                <table class="min-w-full divide-y divide-gray-200">
                    <thead class="bg-gray-50">
                        <tr>
                            <th class="px-3 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Jugador</th>
                            <th class="px-3 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Total Rondas</th>
                            <th class="px-3 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Penalidad Total (Años)</th>
                            <th class="px-3 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Cooperaciones (C)</th>
                            <th class="px-3 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Traiciones (D)</th>
                        </tr>
                    </thead>
                    <tbody id="final-results-body" class="bg-white divide-y divide-gray-200">
                        <!-- Resultados finales aquí -->
                    </tbody>
                </table>
            </div>

            <button onclick="resetGame()" class="mt-6 w-full bg-red-600 text-white p-3 rounded-lg font-semibold hover:bg-red-700 transition duration-150">
                Reiniciar Configuración
            </button>
        </div>
    </div>

    <script>
        // === VARIABLES GLOBALES DEL JUEGO ===
        let players = [];
        let numRounds = 1;
        let currentRound = 1;
        let gameType = 'single';
        const STRATEGIES = {
            MANUAL: 'Manual',
            ALWAYS_COOPERATE: 'Siempre Cooperar (C)',
            ALWAYS_DEFECT: 'Siempre Traicionar (D)',
            RANDOM: 'Aleatorio',
            TIT_FOR_TAT: 'Ojo por Ojo (TFT)',
            PROBABILISTIC_COOPERATE: 'Cooperar (p=0.7)',
        };

        // === 1. CONFIGURACIÓN INICIAL ===

        document.addEventListener('DOMContentLoaded', () => {
            const numPlayersInput = document.getElementById('num-players');
            const gameTypeSelect = document.getElementById('game-type');

            numPlayersInput.addEventListener('change', generatePlayerInputs);
            gameTypeSelect.addEventListener('change', toggleRoundsInput);
            document.getElementById('num-rounds').addEventListener('change', validateRounds);
            
            // Inicializar inputs
            generatePlayerInputs();
            toggleRoundsInput();
        });

        /** Genera dinámicamente los campos para los nombres y estrategias de los jugadores. */
        function generatePlayerInputs() {
            const container = document.getElementById('player-inputs');
            const num = parseInt(document.getElementById('num-players').value);
            container.innerHTML = '';

            for (let i = 0; i < num; i++) {
                const playerIndex = i + 1;
                const div = document.createElement('div');
                div.className = 'flex flex-col md:flex-row space-y-2 md:space-y-0 md:space-x-4 items-center p-3 bg-gray-50 rounded-lg border';
                div.innerHTML = `
                    <div class="w-full md:w-1/3">
                        <label for="player-name-${playerIndex}" class="block text-xs font-medium text-gray-600 mb-1">Nombre Jugador ${playerIndex}</label>
                        <input type="text" id="player-name-${playerIndex}" value="Jugador ${playerIndex}" class="w-full p-2 border border-gray-300 rounded-lg text-sm">
                    </div>
                    <div class="w-full md:w-2/3">
                        <label for="player-strategy-${playerIndex}" class="block text-xs font-medium text-gray-600 mb-1">Estrategia</label>
                        <select id="player-strategy-${playerIndex}" class="w-full p-2 border border-gray-300 rounded-lg text-sm">
                            ${Object.values(STRATEGIES).map(strat => 
                                `<option value="${strat}" ${strat === (playerIndex === 1 ? STRATEGIES.MANUAL : STRATEGIES.RANDOM) ? 'selected' : ''}>${strat}</option>`
                            ).join('')}
                        </select>
                    </div>
                `;
                container.appendChild(div);
            }
        }

        /** Muestra/oculta el input de número de rondas. */
        function toggleRoundsInput() {
            gameType = document.getElementById('game-type').value;
            document.getElementById('rounds-group').style.display = gameType === 'repeated' ? 'block' : 'none';
        }

        /** Valida que el número de rondas esté en el rango 5-50. */
        function validateRounds() {
            let roundsInput = document.getElementById('num-rounds');
            let val = parseInt(roundsInput.value);
            if (val < 5) roundsInput.value = 5;
            if (val > 50) roundsInput.value = 50;
        }

        /** Inicia el juego, recopila la configuración y pasa a la sección de simulación. */
        function startGame() {
            const num = parseInt(document.getElementById('num-players').value);
            gameType = document.getElementById('game-type').value;
            numRounds = gameType === 'repeated' ? parseInt(document.getElementById('num-rounds').value) : 1;
            currentRound = 1;

            players = [];
            let hasManualPlayer = false;
            for (let i = 0; i < num; i++) {
                const name = document.getElementById(`player-name-${i + 1}`).value || `Jugador ${i + 1}`;
                const strategy = document.getElementById(`player-strategy-${i + 1}`).value;
                players.push({
                    id: i,
                    name: name,
                    strategy: strategy,
                    totalPenalty: 0,
                    history: [], // [{ round: 1, decision: 'C', penalty: -3, rivalsDecisionCount: { C: 1, D: 0 } }]
                });
                if (strategy === STRATEGIES.MANUAL) {
                    hasManualPlayer = true;
                }
            }

            if (!hasManualPlayer && gameType === 'single') {
                 // Si no hay jugadores manuales en una sola ronda, la simulamos inmediatamente.
                 for(let r=1; r <= numRounds; r++) {
                    currentRound = r;
                    simulateStrategies();
                    calculatePenalties();
                    saveRoundResults();
                 }
                 showResults();
                 return;
            }

            document.getElementById('total-rounds').textContent = numRounds;
            document.getElementById('current-round').textContent = currentRound;
            
            document.getElementById('config-section').classList.add('hidden');
            document.getElementById('game-section').classList.remove('hidden');
            
            renderGameRound();
        }

        // === 2. LÓGICA DEL JUEGO Y ESTRATEGIAS ===

        /** Determina la decisión de cada jugador basado en su estrategia. */
        function determineDecisions() {
            players.forEach(player => {
                if (player.strategy === STRATEGIES.MANUAL) {
                    // La decisión manual se tomará al presionar "Ejecutar Ronda"
                    player.decision = document.getElementById(`decision-input-${player.id}`).value;
                    return;
                }

                const lastHistory = player.history[player.history.length - 1];
                let decision = 'C'; // Decisión por defecto (cooperar)

                switch (player.strategy) {
                    case STRATEGIES.ALWAYS_COOPERATE:
                        decision = 'C';
                        break;
                    case STRATEGIES.ALWAYS_DEFECT:
                        decision = 'D';
                        break;
                    case STRATEGIES.RANDOM:
                        decision = Math.random() < 0.5 ? 'C' : 'D';
                        break;
                    case STRATEGIES.PROBABILISTIC_COOPERATE:
                        decision = Math.random() < 0.7 ? 'C' : 'D';
                        break;
                    case STRATEGIES.TIT_FOR_TAT:
                        // Tit-for-Tat (TFT) Generalizado: Coopera en la primera ronda.
                        // Luego, coopera a menos que la mayoría (o un gran número) haya traicionado en la ronda anterior.
                        if (currentRound === 1) {
                            decision = 'C';
                        } else {
                            // Coge la decisión del *anterior* TFT. Si fue D, repite. Si fue C, mira a los rivales.
                            const previousRoundHistory = players
                                .filter(p => p.id !== player.id)
                                .map(p => p.history[p.history.length - 1]);
                            
                            const totalDefectorsLastRound = previousRoundHistory.filter(h => h.decision === 'D').length;

                            // Regla TFT: Si más de 1 rival traicionó, yo traiciono (D). Sino, coopero (C).
                            if (totalDefectorsLastRound > 1) {
                                decision = 'D';
                            } else {
                                decision = 'C';
                            }
                        }
                        break;
                }
                player.decision = decision;
            });
        }
        
        /** Simula las decisiones para todos los jugadores de estrategia automática. */
        function simulateStrategies() {
            players.forEach(p => {
                if (p.strategy !== STRATEGIES.MANUAL) {
                    p.decision = getStrategyDecision(p, currentRound);
                }
            });
        }

        /** Lógica para obtener la decisión de una estrategia automática (refactorizado para claridad). */
        function getStrategyDecision(player, round) {
            let decision = 'C';
            const numRivals = players.length - 1;

            switch (player.strategy) {
                case STRATEGIES.ALWAYS_COOPERATE:
                    decision = 'C';
                    break;
                case STRATEGIES.ALWAYS_DEFECT:
                    decision = 'D';
                    break;
                case STRATEGIES.RANDOM:
                    decision = Math.random() < 0.5 ? 'C' : 'D';
                    break;
                case STRATEGIES.PROBABILISTIC_COOPERATE:
                    decision = Math.random() < 0.7 ? 'C' : 'D';
                    break;
                case STRATEGIES.TIT_FOR_TAT:
                    if (round === 1) {
                        decision = 'C';
                    } else {
                        // Replicar TFT: Coopera a menos que un rival clave haya traicionado.
                        // En N-jugadores, traiciona si el porcentaje de defectores fue alto (ej: > 50%)
                        const previousRoundDecisions = players
                            .filter(p => p.id !== player.id)
                            .map(p => p.history[p.history.length - 1].decision);
                        
                        const defectRate = previousRoundDecisions.filter(d => d === 'D').length / numRivals;

                        if (defectRate > 0.5) { // Si más de la mitad traicionó
                            decision = 'D';
                        } else {
                            decision = 'C';
                        }
                    }
                    break;
            }
            return decision;
        }

        /** Calcula la penalidad para cada jugador en la ronda actual. */
        function calculatePenalties() {
            const numPlayers = players.length;
            const decisions = players.map(p => p.decision);
            const numC = decisions.filter(d => d === 'C').length;
            const numD = decisions.filter(d => d === 'D').length;

            players.forEach(player => {
                let penalty = 0;
                
                // === Reglas para 2 Jugadores (N=2) ===
                if (numPlayers === 2) {
                    const rival = players.find(p => p.id !== player.id);
                    const pD = player.decision;
                    const rD = rival.decision;

                    if (pD === 'C' && rD === 'C') penalty = -3;
                    else if (pD === 'C' && rD === 'D') penalty = -3;
                    else if (pD === 'D' && rD === 'C') penalty = 0;
                    else if (pD === 'D' && rD === 'D') penalty = -1;
                }
                
                // === Reglas para 3-5 Jugadores (N>2) ===
                else {
                    if (numD === 0) { // Todos Cooperan
                        penalty = -4;
                    } else if (numD === 1) { // Solo un traidor
                        if (player.decision === 'D') penalty = 0; // Traidor: 0
                        else penalty = -3; // Cooperador: -3
                    } else if (numD > 1) { // Múltiples traidores
                        if (player.decision === 'D') penalty = -1; // Traidor: -1
                        else penalty = -4; // Cooperador: -4
                    }
                }

                player.currentPenalty = penalty;
                player.totalPenalty += penalty;
            });
        }
        
        /** Guarda los resultados de la ronda actual en el historial de cada jugador. */
        function saveRoundResults() {
            const decisions = players.map(p => p.decision);
            const numC = decisions.filter(d => d === 'C').length;
            const numD = decisions.filter(d => d === 'D').length;

            players.forEach(player => {
                // Contar cuántos de los rivales (todos menos él) cooperaron/traicionaron
                const rivalsDecisions = players.filter(p => p.id !== player.id).map(p => p.decision);
                const rivalsCooperated = rivalsDecisions.filter(d => d === 'C').length;
                const rivalsDefected = rivalsDecisions.filter(d => d === 'D').length;

                player.history.push({
                    round: currentRound,
                    decision: player.decision,
                    penalty: player.currentPenalty,
                    rivalsDecisionCount: { C: rivalsCooperated, D: rivalsDefected }
                });
            });
        }

        // === 3. RENDERIZACIÓN DE LA INTERFAZ Y CONTROL DE FLUJO ===

        /** Renderiza la tabla de decisiones para la ronda actual. */
        function renderGameRound() {
            document.getElementById('current-round').textContent = currentRound;
            const body = document.getElementById('player-decisions-body');
            body.innerHTML = '';
            
            let allDecisionsSet = true;
            let totalC = 0;
            let totalD = 0;

            players.forEach(player => {
                const isManual = player.strategy === STRATEGIES.MANUAL;
                
                // Pre-simular decisiones para estrategias automáticas para mostrar en la interfaz
                if (!isManual) {
                    player.decision = getStrategyDecision(player, currentRound);
                }
                
                const decisionDisplay = isManual ? `
                    <select id="decision-input-${player.id}" class="w-full p-2 border border-gray-300 rounded-lg text-sm bg-yellow-50">
                        <option value="C" selected>Cooperar (C)</option>
                        <option value="D">Traicionar (D)</option>
                    </select>
                ` : `
                    <span class="font-bold text-lg">${player.decision}</span>
                `;

                // Para el conteo general, si es manual, asumimos C por defecto para mostrar el estado.
                const effectiveDecision = isManual ? (document.getElementById(`decision-input-${player.id}`)?.value || 'C') : player.decision;
                if (effectiveDecision === 'C') totalC++; else totalD++;
                
                // Mostrar la decisión del rival en la ronda anterior (si existe)
                const lastHistory = player.history[player.history.length - 1];
                let rivalsLastMove = 'N/A';
                if (lastHistory) {
                    const rivalC = lastHistory.rivalsDecisionCount.C;
                    const rivalD = lastHistory.rivalsDecisionCount.D;
                    rivalsLastMove = `C: ${rivalC}, D: ${rivalD}`;
                }

                const row = document.createElement('tr');
                row.className = 'hover:bg-gray-50 transition duration-100';
                row.innerHTML = `
                    <td class="px-3 py-4 whitespace-nowrap text-sm font-medium text-gray-900">${player.name}</td>
                    <td class="px-3 py-4 whitespace-nowrap">
                        <span class="strategy-badge ${isManual ? 'bg-yellow-200 text-yellow-800' : 'bg-blue-200 text-blue-800'}">
                            ${player.strategy}
                        </span>
                    </td>
                    <td class="px-3 py-4 whitespace-nowrap text-sm text-gray-500">
                        ${decisionDisplay}
                    </td>
                    <td id="penalty-display-${player.id}" class="px-3 py-4 whitespace-nowrap text-sm font-semibold text-gray-700">
                        -
                    </td>
                    <td class="px-3 py-4 whitespace-nowrap text-xs text-gray-500">
                        ${rivalsLastMove}
                    </td>
                `;
                body.appendChild(row);

                if (isManual) {
                    allDecisionsSet = false;
                    document.getElementById(`decision-input-${player.id}`).addEventListener('change', updateCounts);
                }
            });
            
            updateCounts(totalC, totalD);
            document.getElementById('game-controls').classList.toggle('hidden', allDecisionsSet && gameType !== 'repeated');

            // Ocultar los botones de control en rondas automáticas
            const anyManual = players.some(p => p.strategy === STRATEGIES.MANUAL);
            if (!anyManual && gameType === 'repeated') {
                 document.getElementById('game-controls').classList.add('hidden');
                 playFullSimulation();
            }
        }
        
        /** Actualiza los contadores de Cooperadores y Traidores. */
        function updateCounts(manualC, manualD) {
            let totalC = manualC || 0;
            let totalD = manualD || 0;
            
            if (!manualC) { // Si se llama desde un evento, recalcular
                totalC = players.filter(p => {
                    if (p.strategy === STRATEGIES.MANUAL) {
                        return document.getElementById(`decision-input-${p.id}`)?.value === 'C';
                    }
                    return p.decision === 'C';
                }).length;

                totalD = players.length - totalC;
            }

            document.getElementById('cooperators-count').textContent = totalC;
            document.getElementById('defectors-count').textContent = totalD;
        }

        /** Ejecuta la ronda: obtiene decisiones manuales, calcula y muestra resultados. */
        function playRound() {
            // 1. Obtener decisiones manuales
            players.forEach(player => {
                if (player.strategy === STRATEGIES.MANUAL) {
                    player.decision = document.getElementById(`decision-input-${player.id}`).value;
                }
            });

            // 2. Calcular y guardar resultados
            calculatePenalties();
            saveRoundResults();
            
            // 3. Renderizar penalidades y análisis
            players.forEach(player => {
                const penaltyEl = document.getElementById(`penalty-display-${player.id}`);
                penaltyEl.textContent = `${player.currentPenalty} años`;
                penaltyEl.className = `px-3 py-4 whitespace-nowrap text-sm font-bold ${player.currentPenalty > -1 ? 'text-red-600' : 'text-green-600'}`;
            });
            
            checkNashEquilibrium(players.map(p => p.decision));

            // 4. Avanzar o Terminar
            if (currentRound < numRounds) {
                currentRound++;
                document.getElementById('game-controls').classList.add('hidden'); // Ocultar control principal
                setTimeout(() => {
                    document.getElementById('nash-analysis').classList.add('hidden');
                    renderGameRound();
                    document.getElementById('game-controls').classList.remove('hidden'); // Mostrar control para la siguiente ronda
                }, 2000); 
            } else {
                // Si es la última ronda, mostrar resultados finales
                document.getElementById('game-controls').classList.add('hidden');
                setTimeout(showResults, 3000);
            }
        }
        
        /** Simula todas las rondas de forma rápida (para juegos sin interacción manual). */
        function playFullSimulation() {
             for(let r=1; r <= numRounds; r++) {
                currentRound = r;
                simulateStrategies();
                calculatePenalties();
                saveRoundResults();
             }
             // Mostrar solo el último estado de la tabla (no es útil pasar por todos)
             renderGameRound();
             // Determinar NE para la última ronda
             checkNashEquilibrium(players.map(p => p.decision));
             
             setTimeout(showResults, 3000);
        }

        /** Analiza si la configuración actual de decisiones es un Equilibrio de Nash (NE). */
        function checkNashEquilibrium(decisions) {
            const numD = decisions.filter(d => d === 'D').length;
            const numPlayers = players.length;
            const nashEl = document.getElementById('nash-analysis');
            
            let isNash = false;
            let message = "Análisis de Equilibrio de Nash: ";
            let bgColor = 'bg-yellow-500';

            // El único NE de estrategias puras en el Dilema del Prisionero es (D, D, ..., D).
            // Comprobación: Si un jugador cambia de D a C, su pena empeora (de -1 a -4) o se mantiene igual (si N=2 y D=1)
            // Si N=2: (D,D) -> NE. (C,C) -> No NE (cualquiera cambia a D y gana). (C,D) -> No NE (C cambia a D y gana)
            // Si N>2: (All D) -> NE. (All C) -> No NE (cualquiera cambia a D y va de -4 a 0).
            
            if (numD === numPlayers) { // Si todos traicionan (D, D, ..., D)
                isNash = true;
                message += "¡EQUILIBRIO DE NASH! Ningún jugador tiene incentivo para cambiar su estrategia unilateralmente.";
                bgColor = 'bg-green-600';
            } else if (numD === 0) { // Si todos cooperan (C, C, ..., C)
                message += "COMPORTAMIENTO COOPERATIVO PERO INESTABLE. Cualquier jugador puede mejorar su penalidad cambiando a 'Traicionar'.";
                bgColor = 'bg-red-500';
            } else { // Configuración mixta
                message += "CONFIGURACIÓN INESTABLE. No es un Equilibrio de Nash, uno o más jugadores tienen incentivo para cambiar.";
                bgColor = 'bg-yellow-500';
            }
            
            nashEl.textContent = message;
            nashEl.className = `p-4 rounded-lg text-center font-bold text-white ${bgColor}`;
            nashEl.classList.remove('hidden');
        }

        /** Muestra la tabla de resultados finales. */
        function showResults() {
            document.getElementById('game-section').classList.add('hidden');
            document.getElementById('results-section').classList.remove('hidden');
            
            const body = document.getElementById('final-results-body');
            body.innerHTML = '';

            players.sort((a, b) => a.totalPenalty - b.totalPenalty); // Mejor penalidad (menos negativa) primero

            players.forEach(player => {
                const totalRoundsPlayed = player.history.length;
                const totalC = player.history.filter(h => h.decision === 'C').length;
                const totalD = totalRoundsPlayed - totalC;

                const row = document.createElement('tr');
                row.className = 'hover:bg-gray-50 transition duration-100';
                row.innerHTML = `
                    <td class="px-3 py-4 whitespace-nowrap text-sm font-medium text-gray-900">${player.name}</td>
                    <td class="px-3 py-4 whitespace-nowrap text-sm text-gray-500">${totalRoundsPlayed}</td>
                    <td class="px-3 py-4 whitespace-nowrap text-lg font-bold ${player.totalPenalty > -10 ? 'text-red-600' : 'text-green-600'}">${player.totalPenalty} años</td>
                    <td class="px-3 py-4 whitespace-nowrap text-sm text-green-600">${totalC}</td>
                    <td class="px-3 py-4 whitespace-nowrap text-sm text-red-600">${totalD}</td>
                `;
                body.appendChild(row);
            });
        }
        
        /** Control para terminar la simulación en cualquier momento. */
        function endGame() {
            // Asegurarse de que al menos la ronda actual está guardada.
            if (players.length > 0 && players[0].history.length < currentRound) {
                // Si el usuario termina antes de ejecutar la ronda manual
                if (players.some(p => p.strategy === STRATEGIES.MANUAL)) {
                    // No hacemos nada, esperamos a que el usuario ejecute la ronda o reinicie.
                    return; 
                }
            }
            showResults();
        }

        /** Reinicia la interfaz a la sección de configuración. */
        function resetGame() {
            players = [];
            currentRound = 1;
            document.getElementById('game-section').classList.add('hidden');
            document.getElementById('results-section').classList.add('hidden');
            document.getElementById('config-section').classList.remove('hidden');
            generatePlayerInputs();
        }
    </script>
</body>
</html>

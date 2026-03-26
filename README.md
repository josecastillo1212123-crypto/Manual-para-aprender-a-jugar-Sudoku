
 ## Manual De Sudoku🖋️

  <p> Este manual fue credo con la intención de que las personas que quieran aprender a jugar sudoku lo puedan entender de manera fácil y con la oportunidad de mostrar lo aprendido en algunos sudokus de práctica para demostrar lo aprendido </p>

  <p> Creé este manual con ayuda de kimi para crear el código.
  a continuación está el link para entrar al manual y el codigo que se creó con kimi
  </p>
















[Index.html](https://github.com/user-attachments/files/26278279/Index.html)
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
   
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            color: #333;
            line-height: 1.6;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        header {
            text-align: center;
            color: white;
            padding: 40px 0;
            animation: fadeInDown 1s ease;
        }

        h1 {
            font-size: 3em;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .subtitle {
            font-size: 1.2em;
            opacity: 0.9;
        }

        .content {
            background: white;
            border-radius: 20px;
            padding: 40px;
            margin: 20px 0;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            animation: fadeInUp 1s ease;
        }

        h2 {
            color: #667eea;
            margin: 30px 0 15px 0;
            font-size: 1.8em;
            border-bottom: 3px solid #667eea;
            padding-bottom: 10px;
        }

        h3 {
            color: #764ba2;
            margin: 20px 0 10px 0;
        }

        .rules-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin: 20px 0;
        }

        .rule-card {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 15px;
            border-left: 5px solid #667eea;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .rule-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        .rule-number {
            display: inline-block;
            width: 30px;
            height: 30px;
            background: #667eea;
            color: white;
            border-radius: 50%;
            text-align: center;
            line-height: 30px;
            font-weight: bold;
            margin-right: 10px;
        }

        /* Tablero de ejemplo */
        .sudoku-demo {
            display: grid;
            grid-template-columns: repeat(9, 40px);
            grid-template-rows: repeat(9, 40px);
            gap: 1px;
            background: #333;
            padding: 3px;
            width: fit-content;
            margin: 20px auto;
            border: 3px solid #333;
        }

        .cell {
            background: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 1.2em;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .cell:hover {
            background: #e3f2fd;
        }

        .cell.fixed {
            background: #f5f5f5;
            color: #333;
        }

        .cell.user-input {
            color: #667eea;
            background: #e8f4f8;
        }

        .cell.error {
            background: #ffebee;
            color: #c62828;
            animation: shake 0.5s;
        }

        .cell.success {
            background: #e8f5e9;
            color: #2e7d32;
        }

        /* Bordes gruesos para separar cajas 3x3 */
        .cell:nth-child(3n) {
            border-right: 2px solid #333;
        }
        .cell:nth-child(9n) {
            border-right: none;
        }
        .cell:nth-child(n+19):nth-child(-n+27),
        .cell:nth-child(n+46):nth-child(-n+54) {
            border-bottom: 2px solid #333;
        }

        .controls {
            text-align: center;
            margin: 20px 0;
        }

        button {
            background: #667eea;
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 25px;
            font-size: 1em;
            cursor: pointer;
            margin: 5px;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
        }

        button:hover {
            background: #764ba2;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(102, 126, 234, 0.6);
        }

        .number-pad {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin: 20px 0;
            flex-wrap: wrap;
        }

        .num-btn {
            width: 50px;
            height: 50px;
            border-radius: 10px;
            font-size: 1.2em;
            font-weight: bold;
        }

        .num-btn.selected {
            background: #764ba2;
            transform: scale(1.1);
        }

        .tips-list {
            list-style: none;
            padding: 0;
        }

        .tips-list li {
            padding: 15px;
            margin: 10px 0;
            background: #f0f4ff;
            border-radius: 10px;
            position: relative;
            padding-left: 50px;
        }

        .tips-list li::before {
            content: "💡";
            position: absolute;
            left: 15px;
            font-size: 1.5em;
        }

        .strategy-box {
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            padding: 20px;
            border-radius: 15px;
            margin: 15px 0;
        }

        .difficulty-selector {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin: 20px 0;
            flex-wrap: wrap;
        }

        .diff-btn {
            padding: 10px 25px;
            border-radius: 20px;
            background: white;
            color: #667eea;
            border: 2px solid #667eea;
        }

        .diff-btn.active {
            background: #667eea;
            color: white;
        }

        .status {
            text-align: center;
            font-size: 1.2em;
            margin: 20px 0;
            padding: 15px;
            border-radius: 10px;
            font-weight: bold;
        }

        .status.success {
            background: #d4edda;
            color: #155724;
        }

        .status.error {
            background: #f8d7da;
            color: #721c24;
        }

        footer {
            text-align: center;
            color: white;
            padding: 30px;
            opacity: 0.8;
        }

        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-5px); }
            75% { transform: translateX(5px); }
        }

        .highlight {
            background: #fff3cd !important;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.7; }
        }

        @media (max-width: 768px) {
            h1 { font-size: 2em; }
            .content { padding: 20px; }
            .sudoku-demo {
                grid-template-columns: repeat(9, 35px);
                grid-template-rows: repeat(9, 35px);
            }
            .cell { font-size: 1em; }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>🎯 Manual de Sudoku</h1>
            <p class="subtitle">Aprende a jugar y domina el arte del Sudoku</p>
        </header>

        <div class="content">
            <h2>📋 ¿Qué es el Sudoku?</h2>
            <p>El Sudoku es un juego de lógica y razonamiento que se juega en una cuadrícula de 9×9 casillas, dividida en 9 cajas de 3×3. El objetivo es rellenar todas las casillas vacías con números del 1 al 9, siguiendo reglas específicas que hacen que cada número aparezca una sola vez en cada fila, columna y caja.</p>

            <h2>📜 Reglas del Juego</h2>
            <div class="rules-grid">
                <div class="rule-card">
                    <h3><span class="rule-number">1</span>Regla de la Fila</h3>
                    <p>Cada fila horizontal debe contener los números del 1 al 9 sin repetir ninguno. Todos los números deben aparecer exactamente una vez.</p>
                </div>
                <div class="rule-card">
                    <h3><span class="rule-number">2</span>Regla de la Columna</h3>
                    <p>Cada columna vertical debe contener los números del 1 al 9 sin repetir ninguno. Verifica tanto hacia arriba como hacia abajo.</p>
                </div>
                <div class="rule-card">
                    <h3><span class="rule-number">3</span>Regla de la Caja</h3>
                    <p>Cada caja de 3×3 (hay 9 en total) debe contener los números del 1 al 9 sin repetir. ¡No olvides verificar las cajas!</p>
                </div>
            </div>

            <h2>🎮 Práctica Interactiva</h2>
            <p>Haz clic en una casilla y luego en un número para colocarlo. Los números en gris son fijos. ¡Intenta completar el puzzle!</p>
            
            <div class="difficulty-selector">
                <button class="diff-btn active" onclick="setDifficulty('easy')">Fácil</button>
                <button class="diff-btn" onclick="setDifficulty('medium')">Medio</button>
                <button class="diff-btn" onclick="setDifficulty('hard')">Difícil</button>
            </div>

            <div id="game-status" class="status" style="display: none;"></div>

            <div id="sudoku-board" class="sudoku-demo"></div>

            <div class="number-pad">
                <button class="num-btn" onclick="selectNumber(1)">1</button>
                <button class="num-btn" onclick="selectNumber(2)">2</button>
                <button class="num-btn" onclick="selectNumber(3)">3</button>
                <button class="num-btn" onclick="selectNumber(4)">4</button>
                <button class="num-btn" onclick="selectNumber(5)">5</button>
                <button class="num-btn" onclick="selectNumber(6)">6</button>
                <button class="num-btn" onclick="selectNumber(7)">7</button>
                <button class="num-btn" onclick="selectNumber(8)">8</button>
                <button class="num-btn" onclick="selectNumber(9)">9</button>
                <button class="num-btn" onclick="selectNumber(0)" style="background: #e74c3c;">✕</button>
            </div>

            <div class="controls">
                <button onclick="checkSolution()">✓ Verificar Solución</button>
                <button onclick="showHint()">💡 Pista</button>
                <button onclick="resetGame()">🔄 Reiniciar</button>
                <button onclick="solvePuzzle()">🔍 Resolver</button>
            </div>

            <h2>🧠 Estrategias y Consejos</h2>
            
            <div class="strategy-box">
                <h3>1. Técnica del Único Número (Single Candidate)</h3>
                <p>Si una casilla solo puede contener un número según las reglas (porque los otros 8 ya aparecen en su fila, columna o caja), ese es el número correcto.</p>
            </div>

            <div class="strategy-box">
                <h3>2. Técnica del Único en la Unidad (Hidden Single)</h3>
                <p>Un número que solo puede ir en una casilla específica dentro de una fila, columna o caja, aunque esa casilla tenga otras posibilidades teóricas.</p>
            </div>

            <div class="strategy-box">
                <h3>3. Eliminación por Pares (Naked Pairs)</h3>
                <p>Si dos casillas en la misma fila, columna o caja tienen exactamente los mismos dos candidatos posibles, esos números pueden eliminarse de otras casillas en esa unidad.</p>
            </div>

            <h3>Consejos Prácticos:</h3>
            <ul class="tips-list">
                <li>Comienza siempre buscando los números que más aparecen en el puzzle inicial</li>
                <li>Usa lápiz para anotar candidatos pequeños en las esquinas de las casillas</li>
                <li>Trabaja por sectores: completa un número en todas sus posiciones antes de pasar al siguiente</li>
                <li>Si te atascas, cambia de enfoque y mira otro sector del tablero</li>
                <li>Verifica tu trabajo constantemente: un error al principio arruinará todo el puzzle</li>
            </ul>

            <h2>📊 Niveles de Dificultad</h2>
            <p><strong>Fácil:</strong> Puzzles que se resuelven con la técnica del único número. Ideales para principiantes.</p>
            <p><strong>Medio:</strong> Requieren técnicas de eliminación básicas y algo de análisis.</p>
            <p><strong>Difícil:</strong> Necesitan estrategias avanzadas como pares desnudos, pointing pairs, y X-Wing.</p>
            <p><strong>Experto:</strong> Pueden requerir técnicas complejas como Swordfish, XY-Wing o bifurcación.</p>

            <h2>🎯 Beneficios de Jugar Sudoku</h2>
            <div class="rules-grid">
                <div class="rule-card">
                    <h3>🧠 Memoria</h3>
                    <p>Mejora la memoria de trabajo al mantener números y patrones en mente.</p>
                </div>
                <div class="rule-card">
                    <h3>⚡ Concentración</h3>
                    <p>Aumenta la capacidad de enfocarse en tareas complejas por períodos prolongados.</p>
                </div>
                <div class="rule-card">
                    <h3>🔍 Razonamiento Lógico</h3>
                    <p>Desarrolla habilidades de deducción y pensamiento analítico.</p>
                </div>
            </div>
        </div>

        <footer>
            <p>Creado con ❤️ para la comunidad | Manual Interactivo de Sudoku</p>
            <p>Comparte y contribuye en GitHub</p>
        </footer>
    </div>

    <script>
        // Variables del juego
        let selectedCell = null;
        let selectedNumber = null;
        let currentBoard = [];
        let solution = [];
        let fixedCells = [];
        let currentDifficulty = 'easy';

        // Puzzles predefinidos
        const puzzles = {
            easy: {
                initial: [
                    5,3,0,0,7,0,0,0,0,
                    6,0,0,1,9,5,0,0,0,
                    0,9,8,0,0,0,0,6,0,
                    8,0,0,0,6,0,0,0,3,
                    4,0,0,8,0,3,0,0,1,
                    7,0,0,0,2,0,0,0,6,
                    0,6,0,0,0,0,2,8,0,
                    0,0,0,4,1,9,0,0,5,
                    0,0,0,0,8,0,0,7,9
                ],
                solution: [
                    5,3,4,6,7,8,9,1,2,
                    6,7,2,1,9,5,3,4,8,
                    1,9,8,3,4,2,5,6,7,
                    8,5,9,7,6,1,4,2,3,
                    4,2,6,8,5,3,7,9,1,
                    7,1,3,9,2,4,8,5,6,
                    9,6,1,5,3,7,2,8,4,
                    2,8,7,4,1,9,6,3,5,
                    3,4,5,2,8,6,1,7,9
                ]
            },
            medium: {
                initial: [
                    0,0,0,6,0,0,4,0,0,
                    7,0,0,0,0,3,6,0,0,
                    0,0,0,0,9,1,0,8,0,
                    0,0,0,0,0,0,0,0,0,
                    0,5,0,1,8,0,0,0,3,
                    0,0,0,3,0,6,0,4,5,
                    0,4,0,2,0,0,1,0,0,
                    6,0,0,0,0,0,0,0,0,
                    0,0,0,0,0,0,0,0,0
                ],
                solution: [
                    9,3,1,6,7,8,4,5,2,
                    7,8,4,5,2,3,6,9,1,
                    2,6,5,4,9,1,3,8,7,
                    4,9,6,7,3,5,8,1,2,
                    3,5,2,1,8,4,9,7,6,
                    8,1,7,3,2,6,9,4,5,
                    5,4,8,2,6,9,1,3,7,
                    6,2,3,8,1,7,5,4,9,
                    1,7,9,4,5,3,2,6,8
                ]
            },
            hard: {
                initial: [
                    0,0,0,0,0,0,0,0,0,
                    0,0,0,0,0,3,0,8,5,
                    0,0,1,0,2,0,0,0,0,
                    0,0,0,5,0,7,0,0,0,
                    0,0,4,0,0,0,1,0,0,
                    0,9,0,0,0,0,0,0,0,
                    5,0,0,0,0,0,0,7,3,
                    0,0,2,0,1,0,0,0,0,
                    0,0,0,0,4,0,0,0,9
                ],
                solution: [
                    9,8,7,6,5,4,3,2,1,
                    2,4,6,1,7,3,9,8,5,
                    3,5,1,9,2,8,7,4,6,
                    1,2,8,5,3,7,6,9,4,
                    6,3,4,8,9,2,1,5,7,
                    7,9,5,4,6,1,8,3,2,
                    5,1,9,2,8,6,4,7,3,
                    4,7,2,3,1,9,5,6,8,
                    8,6,3,7,4,5,2,1,9
                ]
            }
        };

        // Inicializar juego
        function initGame() {
            loadPuzzle(currentDifficulty);
            renderBoard();
        }

        function loadPuzzle(difficulty) {
            currentDifficulty = difficulty;
            const puzzle = puzzles[difficulty];
            currentBoard = [...puzzle.initial];
            solution = [...puzzle.solution];
            fixedCells = puzzle.initial.map((val, idx) => val !== 0 ? idx : -1).filter(val => val !== -1);
        }

        function renderBoard() {
            const board = document.getElementById('sudoku-board');
            board.innerHTML = '';
            
            currentBoard.forEach((num, index) => {
                const cell = document.createElement('div');
                cell.className = 'cell';
                cell.dataset.index = index;
                
                if (num !== 0) {
                    cell.textContent = num;
                    if (fixedCells.includes(index)) {
                        cell.classList.add('fixed');
                    } else {
                        cell.classList.add('user-input');
                    }
                }
                
                cell.addEventListener('click', () => selectCell(index));
                board.appendChild(cell);
            });
        }

        function selectCell(index) {
            // Remover selección anterior
            document.querySelectorAll('.cell').forEach(c => c.style.background = '');
            
            selectedCell = index;
            const cells = document.querySelectorAll('.cell');
            cells[index].style.background = '#bbdefb';
            
            // Si hay un número seleccionado, colocarlo
            if (selectedNumber !== null && !fixedCells.includes(index)) {
                placeNumber(index, selectedNumber);
            }
        }

        function selectNumber(num) {
            selectedNumber = num === 0 ? 0 : num;
            
            // Actualizar UI
            document.querySelectorAll('.num-btn').forEach(btn => btn.classList.remove('selected'));
            if (num > 0) {
                event.target.classList.add('selected');
            }
            
            // Si hay celda seleccionada, colocar número
            if (selectedCell !== null && !fixedCells.includes(selectedCell)) {
                placeNumber(selectedCell, num);
            }
        }

        function placeNumber(index, num) {
            currentBoard[index] = num;
            renderBoard();
            checkConflicts();
            
            // Verificar si ganó
            if (currentBoard.every((val, idx) => val === solution[idx])) {
                showStatus('¡Felicitaciones! ¡Has completado el Sudoku correctamente! 🎉', 'success');
            }
        }

        function checkConflicts() {
            const cells = document.querySelectorAll('.cell');
            cells.forEach(cell => cell.classList.remove('error'));
            
            for (let i = 0; i < 81; i++) {
                if (currentBoard[i] === 0) continue;
                
                const row = Math.floor(i / 9);
                const col = i % 9;
                const box = Math.floor(row / 3) * 3 + Math.floor(col / 3);
                
                // Verificar fila
                for (let c = 0; c < 9; c++) {
                    const idx = row * 9 + c;
                    if (idx !== i && currentBoard[idx] === currentBoard[i]) {
                        cells[i].classList.add('error');
                        cells[idx].classList.add('error');
                    }
                }
                
                // Verificar columna
                for (let r = 0; r < 9; r++) {
                    const idx = r * 9 + col;
                    if (idx !== i && currentBoard[idx] === currentBoard[i]) {
                        cells[i].classList.add('error');
                        cells[idx].classList.add('error');
                    }
                }
            }
        }

        function checkSolution() {
            let errors = 0;
            let empty = 0;
            
            for (let i = 0; i < 81; i++) {
                if (currentBoard[i] === 0) {
                    empty++;
                } else if (currentBoard[i] !== solution[i]) {
                    errors++;
                }
            }
            
            if (errors === 0 && empty === 0) {
                showStatus('¡Perfecto! Todas las casillas son correctas. 🎉', 'success');
            } else if (errors === 0) {
                showStatus(`Vas bien. Te faltan ${empty} casillas por completar.`, 'success');
            } else {
                showStatus(`Tienes ${errors} errores. ¡Sigue intentando!`, 'error');
            }
        }

        function showHint() {
            // Encontrar casillas vacías o incorrectas
            const candidates = [];
            for (let i = 0; i < 81; i++) {
                if (currentBoard[i] !== solution[i]) {
                    candidates.push(i);
                }
            }
            
            if (candidates.length === 0) {
                showStatus('¡El puzzle ya está completo!', 'success');
                return;
            }
            
            // Seleccionar una aleatoria y mostrar pista
            const randomIndex = candidates[Math.floor(Math.random() * candidates.length)];
            const cells = document.querySelectorAll('.cell');
            cells[randomIndex].classList.add('highlight');
            cells[randomIndex].textContent = solution[randomIndex];
            currentBoard[randomIndex] = solution[randomIndex];
            
            setTimeout(() => {
                cells[randomIndex].classList.remove('highlight');
            }, 2000);
            
            showStatus('Se ha revelado una casilla. ¡Observa la solución!', 'success');
        }

        function resetGame() {
            loadPuzzle(currentDifficulty);
            renderBoard();
            hideStatus();
        }

        function solvePuzzle() {
            currentBoard = [...solution];
            renderBoard();
            showStatus('Puzzle resuelto. ¡Estudia la solución!', 'success');
        }

        function setDifficulty(diff) {
            document.querySelectorAll('.diff-btn').forEach(btn => btn.classList.remove('active'));
            event.target.classList.add('active');
            currentDifficulty = diff;
            resetGame();
        }

        function showStatus(message, type) {
            const status = document.getElementById('game-status');
            status.textContent = message;
            status.className = `status ${type}`;
            status.style.display = 'block';
            
            setTimeout(() => {
                hideStatus();
            }, 5000);
        }

        function hideStatus() {
            document.getElementById('game-status').style.display = 'none';
        }

        // Iniciar al cargar
        window.onload = initGame;
    </script>
</body>
</html>

# Qweasdzxc.ru
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🎮 МЕГА ГЕНЕРАТОР ИГР 🎮</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            background: linear-gradient(135deg, #1a1a2e, #16213e, #0f3460);
            color: white;
            font-family: 'Arial', sans-serif;
            min-height: 100vh;
            padding: 20px;
        }
        
        .header {
            text-align: center;
            margin-bottom: 30px;
            padding: 20px;
            background: rgba(0, 0, 0, 0.5);
            border-radius: 20px;
            border: 3px solid #00ff88;
            box-shadow: 0 0 30px #00ff88;
        }
        
        h1 {
            color: #00ff88;
            font-size: 2.5em;
            text-shadow: 0 0 10px #00ff88;
            margin-bottom: 10px;
        }
        
        .subtitle {
            color: #88ffaa;
            font-size: 1.2em;
        }
        
        .game-area {
            display: grid;
            grid-template-columns: 300px 1fr;
            gap: 20px;
            max-width: 1400px;
            margin: 0 auto;
        }
        
        .control-panel {
            background: rgba(0, 0, 0, 0.7);
            border-radius: 15px;
            padding: 20px;
            border: 2px solid #ff3366;
        }
        
        .game-canvas-container {
            background: rgba(0, 0, 0, 0.8);
            border-radius: 15px;
            padding: 20px;
            border: 2px solid #3366ff;
            text-align: center;
        }
        
        canvas {
            background: black;
            border-radius: 10px;
            border: 2px solid white;
            display: block;
            margin: 0 auto;
        }
        
        .game-list {
            margin: 20px 0;
            max-height: 400px;
            overflow-y: auto;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 10px;
            padding: 10px;
        }
        
        .game-item {
            background: rgba(255, 255, 255, 0.1);
            margin: 5px 0;
            padding: 12px;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.3s;
            border-left: 4px solid transparent;
        }
        
        .game-item:hover {
            background: rgba(255, 255, 255, 0.2);
            transform: translateX(5px);
        }
        
        .game-item.active {
            background: rgba(0, 255, 136, 0.2);
            border-left-color: #00ff88;
        }
        
        .game-category {
            color: #ff9966;
            font-weight: bold;
            margin: 15px 0 5px 0;
            padding-bottom: 5px;
            border-bottom: 2px solid #ff9966;
        }
        
        button {
            background: linear-gradient(45deg, #3366ff, #00ccff);
            color: white;
            border: none;
            padding: 12px 20px;
            margin: 5px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            transition: all 0.3s;
            width: 100%;
        }
        
        button:hover {
            transform: scale(1.05);
            box-shadow: 0 0 15px #00ccff;
        }
        
        .danger-btn {
            background: linear-gradient(45deg, #ff3366, #ff0066);
        }
        
        .danger-btn:hover {
            box-shadow: 0 0 15px #ff3366;
        }
        
        .success-btn {
            background: linear-gradient(45deg, #00ff88, #00cc66);
        }
        
        .success-btn:hover {
            box-shadow: 0 0 15px #00ff88;
        }
        
        .stats {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
            margin: 20px 0;
            padding: 15px;
            background: rgba(0, 0, 0, 0.5);
            border-radius: 10px;
            border: 1px solid #00ccff;
        }
        
        .stat-item {
            text-align: center;
            padding: 10px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 8px;
        }
        
        .stat-value {
            font-size: 24px;
            font-weight: bold;
            color: #00ff88;
            text-shadow: 0 0 5px #00ff88;
        }
        
        .stat-label {
            font-size: 12px;
            color: #88ffaa;
            margin-top: 5px;
        }
        
        .instructions {
            background: rgba(0, 0, 0, 0.5);
            padding: 15px;
            border-radius: 10px;
            margin-top: 20px;
            border: 1px solid #ff9966;
        }
        
        .instructions h3 {
            color: #ff9966;
            margin-bottom: 10px;
        }
        
        .game-info {
            font-size: 20px;
            color: #00ccff;
            margin: 15px 0;
            padding: 10px;
            background: rgba(0, 0, 0, 0.3);
            border-radius: 10px;
        }
        
        .difficulty {
            display: flex;
            gap: 10px;
            margin: 15px 0;
        }
        
        .diff-btn {
            flex: 1;
            padding: 8px;
            font-size: 14px;
        }
        
        .power-ups {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin: 15px 0;
        }
        
        .power-btn {
            padding: 10px;
            font-size: 14px;
            background: linear-gradient(45deg, #ff9900, #ffcc00);
        }
        
        .leaderboard {
            background: rgba(0, 0, 0, 0.5);
            padding: 15px;
            border-radius: 10px;
            margin-top: 20px;
            max-height: 200px;
            overflow-y: auto;
        }
        
        .leaderboard-item {
            display: flex;
            justify-content: space-between;
            padding: 8px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .leaderboard-item:nth-child(1) {
            color: gold;
            font-weight: bold;
        }
        
        .leaderboard-item:nth-child(2) {
            color: silver;
        }
        
        .leaderboard-item:nth-child(3) {
            color: #cd7f32;
        }
        
        /* Анимации */
        @keyframes pulse {
            0% { opacity: 1; }
            50% { opacity: 0.7; }
            100% { opacity: 1; }
        }
        
        .pulse {
            animation: pulse 1s infinite;
        }
        
        @keyframes shake {
            0% { transform: translateX(0); }
            25% { transform: translateX(-5px); }
            75% { transform: translateX(5px); }
            100% { transform: translateX(0); }
        }
        
        .shake {
            animation: shake 0.5s;
        }
        
        /* Адаптивность */
        @media (max-width: 1024px) {
            .game-area {
                grid-template-columns: 1fr;
            }
            
            .control-panel {
                order: 2;
            }
        }
    </style>
</head>
<body>
    <div class="header">
        <h1>🎮 МЕГА ГЕНЕРАТОР ИГР 🎮</h1>
        <div class="subtitle">Более 20 уникальных игр в одном месте!</div>
    </div>
    
    <div class="game-area">
        <!-- Левая панель управления -->
        <div class="control-panel">
            <div class="game-info" id="currentGame">Выберите игру!</div>
            
            <div class="stats">
                <div class="stat-item">
                    <div class="stat-value" id="score">0</div>
                    <div class="stat-label">ОЧКИ</div>
                </div>
                <div class="stat-item">
                    <div class="stat-value" id="lives">3</div>
                    <div class="stat-label">ЖИЗНИ</div>
                </div>
                <div class="stat-item">
                    <div class="stat-value" id="level">1</div>
                    <div class="stat-label">УРОВЕНЬ</div>
                </div>
                <div class="stat-item">
                    <div class="stat-value" id="time">60</div>
                    <div class="stat-label">ВРЕМЯ</div>
                </div>
            </div>
            
            <button class="success-btn" onclick="startRandomGame()">🎲 СЛУЧАЙНАЯ ИГРА</button>
            <button onclick="resetGame()">🔄 НАЧАТЬ ЗАНОВО</button>
            
            <div class="difficulty">
                <button class="diff-btn" onclick="setDifficulty('easy')">ЛЁГКО</button>
                <button class="diff-btn" onclick="setDifficulty('normal')">НОРМАЛЬНО</button>
                <button class="diff-btn" onclick="setDifficulty('hard')">СЛОЖНО</button>
            </div>
            
            <div class="power-ups">
                <button class="power-btn" onclick="activatePower('slow')">⏱️ ЗАМЕДЛЕНИЕ</button>
                <button class="power-btn" onclick="activatePower('shield')">🛡️ ЩИТ</button>
                <button class="power-btn" onclick="activatePower('double')">2X ОЧКИ</button>
                <button class="power-btn" onclick="activatePower('nuke')">💣 ЯДЕРНАЯ</button>
            </div>
            
            <button class="danger-btn" onclick="toggleCheats()">⚡ ЧИТЫ</button>
            
            <div class="leaderboard">
                <h3>🏆 ЛУЧШИЕ РЕЗУЛЬТАТЫ</h3>
                <div id="leaderboardList">
                    <!-- Заполняется JavaScript -->
                </div>
            </div>
        </div>
        
        <!-- Основная игровая область -->
        <div class="game-canvas-container">
            <canvas id="gameCanvas" width="800" height="500"></canvas>
            
            <div class="game-list">
                <div class="game-category">🚀 АРКАДЫ</div>
                <div class="game-item" onclick="startGame('shooter')">⚡ Космический шутер</div>
                <div class="game-item" onclick="startGame('invaders')">👾 Космические захватчики</div>
                <div class="game-item" onclick="startGame('asteroids')">💥 Астероиды</div>
                <div class="game-item" onclick="startGame('pacman')">👻 Лабиринт с привидениями</div>
                <div class="game-item" onclick="startGame('snake')">🐍 Змейка</div>
                
                <div class="game-category">🎯 ТОЧНОСТЬ</div>
                <div class="game-item" onclick="startGame('target')">🎯 Стрельба по мишеням</div>
                <div class="game-item" onclick="startGame('basketball')">🏀 Баскетбол</div>
                <div class="game-item" onclick="startGame('darts')">🎯 Дартс</div>
                <div class="game-item" onclick="startGame('golf')">⛳ Мини-гольф</div>
                
                <div class="game-category">🧩 ГОЛОВОЛОМКИ</div>
                <div class="game-item" onclick="startGame('memory')">🧠 Тренировка памяти</div>
                <div class="game-item" onclick="startGame('puzzle')">🧩 Пазл-перемешка</div>
                <div class="game-item" onclick="startGame('minesweeper')">💣 Сапёр</div>
                <div class="game-item" onclick="startGame('tetris')">🔷 Тетрис</div>
                
                <div class="game-category">🏃‍♂️ АВТОМАТИЧЕСКИЕ</div>
                <div class="game-item" onclick="startGame('flappy')">🐦 Flappy Bird</div>
                <div class="game-item" onclick="startGame('dino')">🦖 Бегущий динозавр</div>
                <div class="game-item" onclick="startGame('endless')">🏃‍♂️ Бесконечный бегун</div>
                
                <div class="game-category">🎪 ВЕСЁЛЫЕ</div>
                <div class="game-item" onclick="startGame('bubble')">🫧 Лопание пузырей</div>
                <div class="game-item" onclick="startGame('clicker')">🖱️ Кликер-игра</div>
                <div class="game-item" onclick="startGame('physics')">🎾 Физический симулятор</div>
                <div class="game-item" onclick="startGame('reaction')">⚡ Тест на реакцию</div>
            </div>
            
            <div class="instructions">
                <h3>📋 УПРАВЛЕНИЕ</h3>
                <div id="gameInstructions">Выберите игру для просмотра инструкций</div>
            </div>
        </div>
    </div>

    <script>
        // ========== ОСНОВНЫЕ ПЕРЕМЕННЫЕ ==========
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        
        // Состояние игры
        let currentGame = '';
        let gameActive = false;
        let score = 0;
        let lives = 3;
        let level = 1;
        let timeLeft = 60;
        let difficulty = 'normal';
        let cheatsEnabled = false;
        
        // Игровые объекты
        const gameObjects = {
            player: { x: 400, y: 250, size: 20, color: '#00ff88' },
            enemies: [],
            bullets: [],
            items: [],
            particles: [],
            platforms: [],
            obstacles: [],
            targets: [],
            balls: [],
            tiles: [],
            bubbles: [],
            mines: []
        };
        
        // Настройки игр
        const gameSettings = {
            shooter: { enemies: 10, speed: 3, color: '#ff3366' },
            invaders: { rows: 5, cols: 10, speed: 1, color: '#00ccff' },
            asteroids: { count: 8, speed: 2, color: '#888888' },
            pacman: { ghosts: 4, speed: 2, color: '#ff00ff' },
            snake: { length: 5, speed: 5, color: '#00ff88' },
            target: { targets: 15, speed: 1, color: '#ffff00' },
            flappy: { pipes: 5, speed: 3, color: '#00cc66' },
            dino: { cacti: 6, speed: 4, color: '#00aa00' },
            memory: { pairs: 8, time: 30, color: '#ff9966' },
            bubble: { bubbles: 25, speed: 1, color: '#00ccff' }
        };
        
        // Таблица лидеров
        let leaderboard = JSON.parse(localStorage.getItem('gameLeaderboard') || '[]');
        
        // ========== ИНИЦИАЛИЗАЦИЯ ИГР ==========
        function startGame(gameType) {
            currentGame = gameType;
            gameActive = true;
            score = 0;
            lives = 3;
            level = 1;
            timeLeft = 60;
            
            // Очистка объектов
            clearAllObjects();
            
            // Установка активного элемента в списке
            document.querySelectorAll('.game-item').forEach(item => {
                item.classList.remove('active');
            });
            event.target.classList.add('active');
            
            // Инициализация конкретной игры
            switch(gameType) {
                case 'shooter':
                    initShooter();
                    break;
                case 'invaders':
                    initInvaders();
                    break;
                case 'asteroids':
                    initAsteroids();
                    break;
                case 'pacman':
                    initPacman();
                    break;
                case 'snake':
                    initSnake();
                    break;
                case 'target':
                    initTarget();
                    break;
                case 'flappy':
                    initFlappy();
                    break;
                case 'dino':
                    initDino();
                    break;
                case 'memory':
                    initMemory();
                    break;
                case 'bubble':
                    initBubble();
                    break;
                case 'tetris':
                    initTetris();
                    break;
                case 'minesweeper':
                    initMinesweeper();
                    break;
                case 'basketball':
                    initBasketball();
                    break;
                case 'golf':
                    initGolf();
                    break;
                case 'puzzle':
                    initPuzzle();
                    break;
                case 'endless':
                    initEndless();
                    break;
                case 'clicker':
                    initClicker();
                    break;
                case 'physics':
                    initPhysics();
                    break;
                case 'darts':
                    initDarts();
                    break;
                case 'reaction':
                    initReaction();
                    break;
            }
            
            updateDisplay();
            gameLoop();
            startTimer();
        }
        
        function startRandomGame() {
            const games = [
                'shooter', 'invaders', 'asteroids', 'pacman', 'snake',
                'target', 'flappy', 'dino', 'memory', 'bubble',
                'tetris', 'minesweeper', 'basketball', 'golf', 'puzzle',
                'endless', 'clicker', 'physics', 'darts', 'reaction'
            ];
            const randomGame = games[Math.floor(Math.random() * games.length)];
            
            // Ищем соответствующий элемент в списке
            const gameItems = document.querySelectorAll('.game-item');
            gameItems.forEach(item => {
                if (item.textContent.toLowerCase().includes(randomGame)) {
                    item.click();
                    return;
                }
            });
            
            // Если не нашли, запускаем напрямую
            if (!gameActive) {
                startGame(randomGame);
            }
        }
        
        // ========== ИНИЦИАЛИЗАЦИЯ КОНКРЕТНЫХ ИГР ==========
        function initShooter() {
            document.getElementById('currentGame').textContent = '🚀 КОСМИЧЕСКИЙ ШУТЕР';
            document.getElementById('gameInstructions').textContent = 'СТРЕЛКИ: Движение, ПРОБЕЛ: Стрельба. Уничтожай врагов!';
            
            gameObjects.player = { x: 400, y: 450, size: 25, color: '#00ff88' };
            
            for (let i = 0; i < 10; i++) {
                gameObjects.enemies.push({
                    x: Math.random() * 750,
                    y: Math.random() * 200,
                    size: 20,
                    speedX: (Math.random() - 0.5) * 3,
                    speedY: 1,
                    color: '#ff3366'
                });
            }
        }
        
        function initInvaders() {
            document.getElementById('currentGame').textContent = '👾 КОСМИЧЕСКИЕ ЗАХВАТЧИКИ';
            document.getElementById('gameInstructions').textContent = 'СТРЕЛКИ: Движение, ПРОБЕЛ: Стрельба. Защити Землю!';
            
            gameObjects.player = { x: 400, y: 450, size: 30, color: '#00ff88' };
            
            for (let row = 0; row < 5; row++) {
                for (let col = 0; col < 10; col++) {
                    gameObjects.enemies.push({
                        x: col * 70 + 50,
                        y: row * 40 + 50,
                        size: 20,
                        speedX: 2,
                        color: '#00ccff'
                    });
                }
            }
        }
        
        function initAsteroids() {
            document.getElementById('currentGame').textContent = '💥 АСТЕРОИДЫ';
            document.getElementById('gameInstructions').textContent = 'СТРЕЛКИ: Вращение, ПРОБЕЛ: Ускорение, X: Стрельба. Разрушай астероиды!';
            
            gameObjects.player = { 
                x: 400, y: 250, 
                size: 20, 
                angle: 0, 
                color: '#00ff88',
                velocityX: 0,
                velocityY: 0
            };
            
            for (let i = 0; i < 8; i++) {
                const size = 20 + Math.random() * 30;
                gameObjects.asteroids = gameObjects.asteroids || [];
             

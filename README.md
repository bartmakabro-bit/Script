<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>NEXUS | Game Control Premium</title>
    <!-- Google Fonts & Font Awesome -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,500;14..32,600;14..32,700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            min-height: 100vh;
            background: radial-gradient(circle at 20% 30%, #0a0c10 0%, #030507 100%);
            font-family: 'Inter', sans-serif;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 24px;
            position: relative;
            overflow-x: hidden;
        }

        /* Particle Canvas */
        #particle-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
            opacity: 0.4;
        }

        /* Dashboard Principal */
        .dashboard {
            position: relative;
            z-index: 10;
            width: 1300px;
            max-width: 95vw;
            background: rgba(12, 15, 22, 0.65);
            backdrop-filter: blur(16px);
            border-radius: 2rem;
            box-shadow: 0 25px 45px rgba(0, 0, 0, 0.4), 0 0 0 1px rgba(255, 255, 255, 0.08);
            overflow: hidden;
            transition: transform 0.3s ease, opacity 0.4s ease;
            animation: fadeScaleUp 0.5s cubic-bezier(0.2, 0.9, 0.4, 1.1);
        }

        @keyframes fadeScaleUp {
            0% { opacity: 0; transform: scale(0.96); }
            100% { opacity: 1; transform: scale(1); }
        }

        /* Header */
        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1.2rem 2rem;
            border-bottom: 1px solid rgba(255, 255, 255, 0.08);
            background: rgba(0, 0, 0, 0.25);
        }
        
        .logo-area {
            display: flex;
            align-items: baseline;
            gap: 8px;
        }
        
        .logo {
            font-size: 1.6rem;
            font-weight: 700;
            background: linear-gradient(135deg, #FFFFFF, #9ca3ff);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            letter-spacing: -0.3px;
        }
        
        .badge {
            font-size: 0.7rem;
            background: rgba(100, 108, 255, 0.4);
            padding: 2px 8px;
            border-radius: 40px;
            color: #b9c3ff;
            font-weight: 500;
        }
        
        .header-actions {
            display: flex;
            gap: 20px;
            align-items: center;
        }
        
        .user-icon {
            width: 40px;
            height: 40px;
            background: linear-gradient(145deg, #2a2f3a, #1e2129);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.2s ease;
            box-shadow: 0 2px 8px rgba(0,0,0,0.2);
        }
        
        .user-icon i {
            font-size: 1.2rem;
            color: #ccd6f0;
        }
        
        .user-icon:hover {
            transform: scale(1.05);
        }
        
        .close-btn {
            background: rgba(255, 75, 85, 0.2);
            border-radius: 30px;
            width: 34px;
            height: 34px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: 0.2s;
        }
        
        .close-btn i {
            color: #ff8a92;
            font-size: 1rem;
        }
        
        .close-btn:hover {
            background: rgba(255, 75, 85, 0.5);
            transform: scale(0.96);
        }

        /* Layout Principal */
        .app-layout {
            display: flex;
            flex-wrap: wrap;
        }
        
        /* Sidebar */
        .sidebar {
            width: 260px;
            padding: 2rem 0 2rem 1.2rem;
            background: rgba(5, 7, 12, 0.3);
            border-right: 1px solid rgba(255,255,255,0.05);
        }
        
        .nav-item {
            display: flex;
            align-items: center;
            gap: 14px;
            padding: 12px 18px;
            margin: 8px 12px 8px 0;
            border-radius: 18px;
            color: #b7c0d0;
            font-weight: 500;
            transition: all 0.2s ease;
            cursor: pointer;
        }
        
        .nav-item i {
            width: 24px;
            font-size: 1.25rem;
        }
        
        .nav-item span {
            font-size: 0.95rem;
        }
        
        .nav-item.active {
            background: rgba(90, 102, 255, 0.25);
            color: white;
            box-shadow: 0 0 8px rgba(90, 102, 255, 0.3);
        }
        
        .nav-item:not(.active):hover {
            background: rgba(255,255,255,0.05);
            transform: translateX(6px);
            color: #eef3ff;
        }

        /* Painel Principal */
        .main-panel {
            flex: 1;
            padding: 2rem;
        }
        
        .section-title {
            font-size: 1.4rem;
            font-weight: 600;
            margin-bottom: 1.5rem;
            background: linear-gradient(120deg, #ffffff, #a6b0ff);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }
        
        .cards-grid {
            display: flex;
            flex-wrap: wrap;
            gap: 28px;
            margin-bottom: 40px;
        }
        
        .premium-card {
            background: rgba(20, 24, 34, 0.7);
            backdrop-filter: blur(8px);
            border-radius: 28px;
            padding: 1.5rem;
            flex: 1;
            min-width: 220px;
            border: 1px solid rgba(255,255,255,0.08);
            transition: all 0.25s;
            box-shadow: 0 8px 20px rgba(0,0,0,0.2);
        }
        
        .premium-card:hover {
            transform: translateY(-4px);
            border-color: rgba(100, 120, 255, 0.4);
            box-shadow: 0 20px 30px -12px rgba(0,0,0,0.4);
        }
        
        .card-label {
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            color: #9aa4bf;
            margin-bottom: 12px;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        /* Toggle Switch */
        .toggle-switch {
            position: relative;
            display: inline-block;
            width: 52px;
            height: 28px;
        }
        
        .toggle-switch input {
            opacity: 0;
            width: 0;
            height: 0;
        }
        
        .slider {
            position: absolute;
            cursor: pointer;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-color: #3a3f4e;
            transition: 0.3s cubic-bezier(0.2, 0.9, 0.4, 1.1);
            border-radius: 34px;
        }
        
        .slider:before {
            position: absolute;
            content: "";
            height: 24px;
            width: 24px;
            left: 2px;
            bottom: 2px;
            background-color: white;
            transition: 0.3s;
            border-radius: 50%;
        }
        
        input:checked + .slider {
            background: linear-gradient(95deg, #2bde73, #1fad55);
        }
        
        input:checked + .slider:before {
            transform: translateX(24px);
        }
        
        /* Range Slider */
        .slider-container {
            margin-top: 15px;
        }
        
        .range-slider {
            width: 100%;
            height: 5px;
            -webkit-appearance: none;
            background: linear-gradient(90deg, #5c6eff, #a97cff);
            border-radius: 10px;
            outline: none;
        }
        
        .range-slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            width: 18px;
            height: 18px;
            background: white;
            border-radius: 50%;
            box-shadow: 0 0 8px #7f8cff;
            cursor: pointer;
            transition: 0.1s;
        }
        
        .value-display {
            display: flex;
            justify-content: space-between;
            margin-top: 12px;
            font-size: 0.9rem;
            color: #cbd5ff;
            font-weight: 500;
        }
        
        /* Stepper */
        .stepper-control {
            display: flex;
            align-items: center;
            gap: 18px;
            margin-top: 16px;
        }
        
        .step-btn {
            background: rgba(30, 35, 48, 0.9);
            border: none;
            width: 38px;
            height: 38px;
            border-radius: 20px;
            color: white;
            font-size: 1.3rem;
            cursor: pointer;
            transition: all 0.15s;
            display: inline-flex;
            align-items: center;
            justify-content: center;
        }
        
        .step-btn:active {
            transform: scale(0.92);
        }
        
        .step-btn:hover {
            background: #3d4460;
        }
        
        .jump-value {
            font-size: 1.6rem;
            font-weight: 700;
            min-width: 55px;
            text-align: center;
            background: linear-gradient(135deg, #eef, #b7c0ff);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }
        
        /* Coin Card */
        .coin-card {
            background: radial-gradient(ellipse at 30% 40%, rgba(30, 35, 55, 0.8), rgba(10, 12, 20, 0.9));
            border: 1px solid rgba(255, 200, 100, 0.3);
        }
        
        .coin-display {
            display: flex;
            align-items: center;
            gap: 15px;
            font-size: 2.2rem;
            font-weight: 800;
            margin: 10px 0;
        }
        
        .coin-icon {
            font-size: 2.3rem;
            color: #FFD966;
            filter: drop-shadow(0 0 4px #ffb347);
        }
        
        .coin-amount {
            font-family: monospace;
            letter-spacing: 1px;
            background: linear-gradient(145deg, #F9F3C1, #FFE484);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }
        
        .glow-effect {
            text-shadow: 0 0 8px #ffd966;
        }
        
        .earn-btn {
            background: rgba(255, 200, 80, 0.2);
            border-radius: 40px;
            padding: 8px 16px;
            margin-top: 10px;
            cursor: pointer;
            width: 100%;
            color: #ffea9e;
            border: 1px solid rgba(255, 200, 100, 0.3);
            transition: all 0.2s;
            font-weight: 600;
        }
        
        .earn-btn:hover {
            background: rgba(255, 200, 80, 0.4);
            transform: scale(1.02);
        }
        
        /* Toast */
        .toast-notification {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background: rgba(0,0,0,0.85);
            backdrop-filter: blur(12px);
            padding: 12px 24px;
            border-radius: 60px;
            color: white;
            font-weight: 500;
            display: flex;
            align-items: center;
            gap: 10px;
            z-index: 200;
            animation: slideInRight 0.3s ease forwards;
            box-shadow: 0 6px 18px rgba(0,0,0,0.3);
            border-left: 3px solid #2bde73;
        }
        
        @keyframes slideInRight {
            from { opacity: 0; transform: translateX(50px);}
            to { opacity: 1; transform: translateX(0);}
        }
        
        /* Theme Toggle */
        .theme-toggle {
            background: rgba(255,255,255,0.1);
            border-radius: 30px;
            padding: 6px 12px;
            cursor: pointer;
            font-size: 0.8rem;
            display: flex;
            align-items: center;
            gap: 8px;
            transition: 0.2s;
        }
        
        .theme-toggle:hover {
            background: rgba(255,255,255,0.2);
        }
        
        /* Responsive */
        @media (max-width: 780px) {
            .sidebar {
                width: 100%;
                border-right: none;
                border-bottom: 1px solid rgba(255,255,255,0.05);
                padding: 1rem;
                display: flex;
                flex-wrap: wrap;
            }
            .nav-item {
                width: auto;
            }
            .main-panel {
                padding: 1.5rem;
            }
            .cards-grid {
                flex-direction: column;
            }
        }
        
        .status-card {
            background: rgba(20, 24, 34, 0.6);
            border-radius: 28px;
            padding: 1.2rem;
            margin-top: 20px;
        }
        
        @keyframes scalePop {
            0% { transform: scale(1); }
            50% { transform: scale(1.25); }
            100% { transform: scale(1); }
        }
    </style>
</head>
<body>
    <canvas id="particle-canvas"></canvas>
    
    <div class="dashboard">
        <div class="header">
            <div class="logo-area">
                <div class="logo">NEXUS CONTROL</div>
                <div class="badge">PREMIUM</div>
            </div>
            <div class="header-actions">
                <div class="theme-toggle" id="themeToggleBtn">
                    <i class="fas fa-moon"></i> <span>Tema</span>
                </div>
                <div class="user-icon">
                    <i class="fas fa-user-astronaut"></i>
                </div>
                <div class="close-btn" id="closeAppBtn">
                    <i class="fas fa-times"></i>
                </div>
            </div>
        </div>
        
        <div class="app-layout">
            <div class="sidebar">
                <div class="nav-item active" data-section="home">
                    <i class="fas fa-tachometer-alt"></i><span>Home</span>
                </div>
                <div class="nav-item" data-section="player">
                    <i class="fas fa-user-cog"></i><span>Player Settings</span>
                </div>
                <div class="nav-item" data-section="automations">
                    <i class="fas fa-robot"></i><span>Automations</span>
                </div>
                <div class="nav-item" data-section="economy">
                    <i class="fas fa-chart-line"></i><span>Economy</span>
                </div>
            </div>

            <div class="main-panel">
                <!-- Home Section -->
                <div id="homeSection">
                    <div class="section-title">
                        <i class="fas fa-gamepad"></i> Game Automation Suite
                    </div>
                    <div class="cards-grid">
                        <div class="premium-card">
                            <div class="card-label">
                                <i class="fas fa-hand-peace"></i> Auto Coletar
                            </div>
                            <label class="toggle-switch">
                                <input type="checkbox" id="autoCollectToggle">
                                <span class="slider"></span>
                            </label>
                            <div class="slider-container">
                                <div class="card-label" style="margin-top: 18px">
                                    <i class="fas fa-tachometer-alt"></i> Velocidade Coleta
                                </div>
                                <input type="range" id="speedSlider" class="range-slider" min="0" max="100" value="52">
                                <div class="value-display">
                                    <span>velocidade</span>
                                    <span id="speedValue">52%</span>
                                </div>
                            </div>
                        </div>
                        
                        <div class="premium-card">
                            <div class="card-label">
                                <i class="fas fa-arrow-up"></i> Controle de Pulo
                            </div>
                            <div class="stepper-control">
                                <button class="step-btn" id="jumpMinus">
                                    <i class="fas fa-minus"></i>
                                </button>
                                <span id="jumpPower" class="jump-value">1.4</span>
                                <button class="step-btn" id="jumpPlus">
                                    <i class="fas fa-plus"></i>
                                </button>
                            </div>
                            <div style="font-size: 12px; color: #9aa5c0; margin-top: 12px;">
                                força de salto
                            </div>
                        </div>
                        
                        <div class="premium-card coin-card">
                            <div class="card-label">
                                <i class="fas fa-coins"></i> Saldo de Moedas
                            </div>
                            <div class="coin-display">
                                <i class="fas fa-gem coin-icon"></i>
                                <span id="coinAmount" class="coin-amount">3,250</span>
                            </div>
                            <button class="earn-btn" id="earnCoinBtn">
                                <i class="fas fa-plus-circle"></i> Ganhar Moeda +50
                            </button>
                        </div>
                    </div>
                    
                    <div class="status-card">
                        <div style="display: flex; align-items: center; gap: 10px;">
                            <i class="fas fa-chart-simple" style="color: #7f8cff;"></i>
                            <strong style="color: #ccd6f0;">Status Ativo</strong>
                        </div>
                        <div id="statusText" style="margin-top: 12px; color: #b7c0d0;">
                            ⚙️ Auto Coletor: <strong id="collectStatusDisplay">Desligado</strong> | 
                            Velocidade: <span id="statusSpeed">52</span>% | 
                            Pulo: <span id="statusJump">1.4</span>x
                        </div>
                    </div>
                </div>
                
                <!-- Player Settings Section (hidden initially) -->
                <div id="playerSettingsSection" style="display: none;">
                    <div class="section-title">
                        <i class="fas fa-sliders-h"></i> Preferências do Jogador
                    </div>
                    <div class="premium-card">
                        Configurações de perfil, sensibilidade e preferências avançadas em breve.
                    </div>
                </div>
                
                <!-- Automations Section (hidden initially) -->
                <div id="automationsSection" style="display: none;">
                    <div class="section-title">
                        <i class="fas fa-microchip"></i> Automações Avançadas
                    </div>
                    <div class="premium-card">
                        Macros, scripts inteligentes e automações personalizadas serão integradas.
                    </div>
                </div>
                
                <!-- Economy Section (hidden initially) -->
                <div id="economySection" style="display: none;">
                    <div class="section-title">
                        <i class="fas fa-chart-line"></i> Estatísticas Econômicas
                    </div>
                    <div class="premium-card">
                        Gráficos de desempenho, histórico de moedas e análise de ganhos.
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Aguarda o DOM carregar completamente
        document.addEventListener('DOMContentLoaded', function() {
            // Elementos
            const autoToggle = document.getElementById('autoCollectToggle');
            const speedSlider = document.getElementById('speedSlider');
            const speedValueSpan = document.getElementById('speedValue');
            const jumpPowerSpan = document.getElementById('jumpPower');
            const jumpMinusBtn = document.getElementById('jumpMinus');
            const jumpPlusBtn = document.getElementById('jumpPlus');
            const earnCoinBtn = document.getElementById('earnCoinBtn');
            const coinAmountSpan = document.getElementById('coinAmount');
            const collectStatusDisplay = document.getElementById('collectStatusDisplay');
            const statusSpeedSpan = document.getElementById('statusSpeed');
            const statusJumpSpan = document.getElementById('statusJump');
            const themeToggleBtn = document.getElementById('themeToggleBtn');
            const closeAppBtn = document.getElementById('closeAppBtn');
            
            // Estado do jogo
            let coins = 3250;
            let autoCollectActive = false;
            let collectSpeed = 52;
            let jumpPower = 1.4;
            let coinInterval = null;
            
            // Função para mostrar toast
            function showToast(message, icon = 'fa-check-circle', borderColor = '#2bde73') {
                const toast = document.createElement('div');
                toast.className = 'toast-notification';
                toast.style.borderLeftColor = borderColor;
                toast.innerHTML = `<i class="fas ${icon}"></i> ${message}`;
                document.body.appendChild(toast);
                
                setTimeout(() => {
                    toast.style.opacity = '0';
                    toast.style.transform = 'translateX(50px)';
                    toast.style.transition = 'all 0.3s';
                    setTimeout(() => toast.remove(), 300);
                }, 2200);
            }
            
            // Função para atualizar display de moedas
            function updateCoinDisplay(animate = true) {
                const formatted = coins.toLocaleString();
                if (animate) {
                    coinAmountSpan.style.animation = 'scalePop 0.2s ease';
                    setTimeout(() => {
                        coinAmountSpan.style.animation = '';
                    }, 200);
                }
                coinAmountSpan.innerText = formatted;
            }
            
            // Função para atualizar status
            function updateStatusDisplay() {
                collectStatusDisplay.innerText = autoCollectActive ? "Ativo 🌟" : "Desligado";
                statusSpeedSpan.innerText = collectSpeed;
                statusJumpSpan.innerText = jumpPower.toFixed(1);
                const statusDiv = document.getElementById('statusText');
                if (statusDiv) {
                    statusDiv.innerHTML = `⚙️ Auto Coletor: <strong id="collectStatusDisplay">${autoCollectActive ? "Ativo 🌟" : "Desligado"}</strong> | Velocidade: <span id="statusSpeed">${collectSpeed}</span>% | Pulo: <span id="statusJump">${jumpPower.toFixed(1)}</span>x`;
                    // Reatribuir referências após atualizar HTML
                    document.getElementById('collectStatusDisplay').innerText = autoCollectActive ? "Ativo 🌟" : "Desligado";
                }
            }
            
            // Função para reiniciar coletor automático
            function restartAutoCollector() {
                if (coinInterval) {
                    clearInterval(coinInterval);
                    coinInterval = null;
                }
                
                if (autoCollectActive) {
                    const intervalMs = Math.max(200, 1000 - (collectSpeed * 8));
                    coinInterval = setInterval(() => {
                        if (autoCollectActive) {
                            const gain = Math.floor(Math.random() * 8) + 3;
                            coins += gain;
                            updateCoinDisplay(true);
                            
                            const coinCard = document.querySelector('.coin-card');
                            if (coinCard) {
                                coinCard.style.boxShadow = '0 0 15px #ffd966';
                                setTimeout(() => {
                                    coinCard.style.boxShadow = '';
                                }, 200);
                            }
                            
                            if (Math.random() < 0.2) {
                                showToast(`+${gain} moedas coletadas!`, 'fa-coins', '#FFB347');
                            }
                        }
                    }, intervalMs);
                }
                
                updateStatusDisplay();
            }
            
            // Função para atualizar velocidade
            function updateSpeed() {
                collectSpeed = parseInt(speedSlider.value);
                speedValueSpan.innerText = collectSpeed + "%";
                if (autoCollectActive) {
                    restartAutoCollector();
                }
                updateStatusDisplay();
            }
            
            // Função para alterar força de pulo
            function changeJump(delta) {
                let newVal = jumpPower + delta;
                if (newVal < 0.5) newVal = 0.5;
                if (newVal > 3.0) newVal = 3.0;
                jumpPower = parseFloat(newVal.toFixed(1));
                jumpPowerSpan.innerText = jumpPower;
                
                // Animação
                jumpPowerSpan.style.transform = 'scale(1.2)';
                setTimeout(() => {
                    jumpPowerSpan.style.transform = '';
                }, 150);
                
                updateStatusDisplay();
                showToast(`Força de pulo: ${jumpPower.toFixed(1)}x`, 'fa-arrow-up', '#8f9eff');
            }
            
            // Event Listeners
            if (autoToggle) {
                autoToggle.addEventListener('change', function(e) {
                    autoCollectActive = e.target.checked;
                    if (autoCollectActive) {
                        showToast("Auto Coletar ATIVADO", 'fa-toggle-on', '#2bde73');
                    } else {
                        showToast("Auto Coletar DESATIVADO", 'fa-toggle-off', '#ff7760');
                        if (coinInterval) {
                            clearInterval(coinInterval);
                            coinInterval = null;
                        }
                    }
                    restartAutoCollector();
                });
            }
            
            if (speedSlider) {
                speedSlider.addEventListener('input', function() {
                    updateSpeed();
                });
            }
            
            if (jumpMinusBtn) {
                jumpMinusBtn.addEventListener('click', function() {
                    changeJump(-0.1);
                });
            }
            
            if (jumpPlusBtn) {
                jumpPlusBtn.addEventListener('click', function() {
                    changeJump(0.1);
                });
            }
            
            if (earnCoinBtn) {
                earnCoinBtn.addEventListener('click', function() {
                    const gain = 50;
                    coins += gain;
                    updateCoinDisplay(true);
                    showToast(`+${gain} moedas! Saldo: ${coins.toLocaleString()}`, 'fa-gem', '#ffc857');
                    
                    const coinIcon = document.querySelector('.coin-icon');
                    if (coinIcon) {
                        coinIcon.style.animation = 'scalePop 0.2s ease';
                        setTimeout(() => {
                            coinIcon.style.animation = '';
                        }, 200);
                    }
                });
            }
            
            // Navegação entre seções
            const sections = {
                home: document.getElementById('homeSection'),
                player: document.getElementById('playerSettingsSection'),
                automations: document.getElementById('automationsSection'),
                economy: document.getElementById('economySection')
            };
            
            const navItems = document.querySelectorAll('.nav-item');
            
            function setActiveSection(sectionId) {
                Object.keys(sections).forEach(key => {
                    if (sections[key]) {
                        sections[key].style.display = 'none';
                    }
                });
                
                if (sections[sectionId]) {
                    sections[sectionId].style.display = 'block';
                }
                
                navItems.forEach(item => {
                    item.classList.remove('active');
                    if (item.dataset.section === sectionId) {
                        item.classList.add('active');
                    }
                });
                
                showToast(`Seção ${sectionId}`, 'fa-folder-open', '#7f8cff');
            }
            
            navItems.forEach(item => {
                item.addEventListener('click', () => {
                    setActiveSection(item.dataset.section);
                });
            });
            
            // Tema (Dark/Light)
            let isDark = true;
            if (themeToggleBtn) {
                themeToggleBtn.addEventListener('click', () => {
                    isDark = !isDark;
                    const dashboard = document.querySelector('.dashboard');
                    const body = document.body;
                    
                    if (isDark) {
                        dashboard.style.background = 'rgba(12, 15, 22, 0.65)';
                        body.style.background = 'radial-gradient(circle at 20% 30%, #0a0c10 0%, #030507 100%)';
                        themeToggleBtn.innerHTML = '<i class="fas fa-moon"></i> <span>Tema</span>';
                        showToast('Tema Dark ativado', 'fa-moon', '#8f9eff');
                    } else {
                        dashboard.style.background = 'rgba(235, 240, 255, 0.5)';
                        body.style.background = 'radial-gradient(circle at 20% 30%, #e0e7ff 0%, #cbd5e0 100%)';
                        themeToggleBtn.innerHTML = '<i class="fas fa-sun"></i> <span>Tema</span>';
                        showToast('Tema Light ativado', 'fa-sun', '#ffb347');
                    }
                });
            }
            
            // Botão fechar
            if (closeAppBtn) {
                closeAppBtn.addEventListener('click', () => {
                    showToast('Painel minimizado', 'fa-window-minimize', '#ffa26b');
                    const dashboard = document.querySelector('.dashboard');
                    dashboard.style.transform = 'scale(0.98)';
                    dashboard.style.opacity = '0.9';
                    setTimeout(() => {
                        dashboard.style.transform = '';
                        dashboard.style.opacity = '';
                    }, 500);
                });
            }
            
            // Partículas de fundo
            const canvas = document.getElementById('particle-canvas');
            if (canvas) {
                const ctx = canvas.getContext('2d');
                let particles = [];
                
                function resizeCanvas() {
                    canvas.width = window.innerWidth;
                    canvas.height = window.innerHeight;
                }
                
                window.addEventListener('resize', resizeCanvas);
                resizeCanvas();
                
                for (let i = 0; i < 60; i++) {
                    particles.push({
                        x: Math.random() * canvas.width,
                        y: Math.random() * canvas.height,
                        radius: Math.random() * 2 + 1,
                        alpha: Math.random() * 0.3,
                        vx: (Math.random() - 0.5) * 0.2,
                        vy: (Math.random() - 0.5) * 0.2
                    });
                }
                
                function animateParticles() {
                    if (!ctx) return;
                    ctx.clearRect(0, 0, canvas.width, canvas.height);
                    
                    particles.forEach(p => {
                        p.x += p.vx;
                        p.y += p.vy;
                        
                        if (p.x < 0) p.x = canvas.width;
                        if (p.x > canvas.width) p.x = 0;
                        if (p.y < 0) p.y = canvas.height;
                        if (p.y > canvas.height) p.y = 0;
                        
                        ctx.beginPath();
                        ctx.arc(p.x, p.y, p.radius, 0, Math.PI * 2);
                        ctx.fillStyle = `rgba(130, 160, 255, ${p.alpha * 0.6})`;
                        ctx.fill();
                    });
                    
                    requestAnimationFrame(animateParticles);
                }
                
                animateParticles();
            }
            
            // Inicialização
            updateSpeed();
            updateStatusDisplay();
            updateCoinDisplay(false);
            
            console.log('UI carregada com sucesso!');
        });
    </script>
</body>
</html>

<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Колесо розыгрыша Sweet Bonanza</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Arial Rounded MT Bold', 'Arial', sans-serif;
        }
        
        body {
            background: url('https://i.pinimg.com/736x/a2/6d/a3/a26da3a859a44eec0b4be5a8648f1ae7.jpg') no-repeat center center fixed;
            background-size: cover;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 20px;
            overflow: hidden;
            position: relative;
        }
        
        .container {
            max-width: 800px;
            width: 100%;
            text-align: center;
            background-color: rgba(0, 0, 0, 0.6);
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 0 30px rgba(255, 105, 180, 0.5);
        }
        
        h1 {
            color: white;
            text-shadow: 0 2px 10px rgba(0, 0, 0, 0.5);
            margin-bottom: 30px;
            font-size: 2.5rem;
            color: #ff69b4;
        }
        
        .wheel-container {
            position: relative;
            width: 400px;
            height: 400px;
            margin: 0 auto 30px;
        }
        
        .wheel {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            position: relative;
            overflow: hidden;
            transition: transform 4s cubic-bezier(0.17, 0.67, 0.83, 0.67);
            box-shadow: 0 0 30px rgba(0, 0, 0, 0.4), 0 0 60px rgba(255, 105, 180, 0.3);
            background: #ff3399;
        }
        
        .sector {
            position: absolute;
            width: 50%;
            height: 50%;
            transform-origin: bottom right;
            left: 0;
            top: 0;
            text-align: center;
            display: flex;
            align-items: center;
            justify-content: center;
            padding-right: 80px;
            box-sizing: border-box;
            transform: rotate(calc(60deg * var(--i)));
            color: white;
            font-weight: bold;
            text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.7);
            font-size: 14px;
        }
        
        .sector:nth-child(1) { 
            background-color: #ff4081; 
        }
        
        .sector:nth-child(2) { 
            background-color: #e91e63; 
        }
        
        .sector:nth-child(3) { 
            background-color: #ad1457; 
        }
        
        .sector:nth-child(4) { 
            background-color: #c2185b; 
        }
        
        .sector:nth-child(5) { 
            background-color: #d81b60; 
        }
        
        .sector:nth-child(6) { 
            background-color: #ec407a; 
        }
        
        .spin-button {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 80px;
            height: 80px;
            border-radius: 50%;
            background: linear-gradient(to bottom, #4CAF50, #388E3C);
            color: white;
            border: none;
            font-weight: bold;
            cursor: pointer;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.5);
            z-index: 10;
            font-size: 16px;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: all 0.3s;
        }
        
        .spin-button:hover {
            transform: translate(-50%, -50%) scale(1.05);
            box-shadow: 0 0 20px rgba(0, 0, 0, 0.6);
        }
.spin-button:active {
            transform: translate(-50%, -50%) scale(0.95);
        }
        
        .pointer {
            position: absolute;
            top: -30px;
            left: 50%;
            transform: translateX(-50%);
            width: 20px;
            height: 50px;
            background-color: #ff4081;
            clip-path: polygon(50% 0%, 0% 100%, 100% 100%);
            z-index: 5;
            filter: drop-shadow(0 3px 5px rgba(0, 0, 0, 0.3));
        }
        
        .result {
            background-color: rgba(0, 0, 0, 0.8);
            color: white;
            padding: 15px 30px;
            border-radius: 30px;
            margin-top: 20px;
            display: none;
            animation: fadeIn 0.5s;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.5);
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        .confetti {
            position: absolute;
            width: 10px;
            height: 10px;
            background-color: #f00;
            opacity: 0.7;
            animation: fall linear forwards;
            z-index: -1;
        }
        
        @keyframes fall {
            to {
                transform: translateY(100vh) rotate(360deg);
                opacity: 0;
            }
        }
        
        .instructions {
            background-color: rgba(255, 255, 255, 0.1);
            border-radius: 10px;
            padding: 15px;
            margin-top: 20px;
            color: white;
            font-size: 14px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🎰 Колесо Удачи Sweet Bonanza 🎰</h1>
        
        <div class="wheel-container">
            <div class="pointer"></div>
            <div class="wheel" id="wheel">
                <div class="sector" style="--i:0">70 фриспинов</div>
                <div class="sector" style="--i:1">Фрибет 50р</div>
                <div class="sector" style="--i:2">Бонус к пополнению до 500%</div>
                <div class="sector" style="--i:3">Кешбек до 30%</div>
                <div class="sector" style="--i:4">Фрибет 10р</div>
                <div class="sector" style="--i:5">20 фриспинов</div>
            </div>
            <button class="spin-button" id="spinButton">Крутить</button>
        </div>
        
        <div class="result" id="result"></div>
        
        <div class="instructions">
            Нажмите "Крутить", чтобы запустить колесо и узнать свой выигрыш!
        </div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            const wheel = document.getElementById('wheel');
            const spinButton = document.getElementById('spinButton');
            const result = document.getElementById('result');
            let isSpinning = false;
            
            // Настройки для перенаправления
            const redirectUrl = 'https://1wqgju.life/casino/list?open=register&p=ilui'; 
            
            // Углы для каждого сектора (в градусах)
            const sectorAngles = [0, 60, 120, 180, 240, 300];
            
            // Создаем конфетти
            function createConfetti() {
                const colors = ['#ff4081', '#e91e63', '#ad1457', '#c2185b', '#d81b60', '#ec407a', '#4CAF50', '#2196F3'];
                
                for (let i = 0; i < 50; i++) {
                    const confetti = document.createElement('div');
                    confetti.className = 'confetti';
                    confetti.style.left = Math.random() * 100 + 'vw';
                    confetti.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                    confetti.style.width = Math.random() * 10 + 5 + 'px';
                    confetti.style.height = Math.random() * 10 + 5 + 'px';
confetti.style.animationDuration = Math.random() * 3 + 2 + 's';
                    confetti.style.opacity = '0.7';
                    document.body.appendChild(confetti);
                    
                    // Удаляем конфетти после анимации
                    setTimeout(() => {
                        confetti.remove();
                    }, 5000);
                }
            }
            
            spinButton.addEventListener('click', () => {
                if (isSpinning) return;
                isSpinning = true;
                result.style.display = 'none';
                
                // Определяем, на какой сектор должно указать колесо (99% вероятность на сектора 3 или 4)
                let winningSector;
                if (Math.random() < 0.99) {
                    // Сектора 3 или 4 (индексы 2 и 3)
                    winningSector = Math.random() < 0.5 ? 2 : 3;
                } else {
                    // Оставшиеся сектора (индексы 0, 1, 4, 5)
                    const otherSectors = [0, 1, 4, 5];
                    winningSector = otherSectors[Math.floor(Math.random() * otherSectors.length)];
                }
                
                // Вычисляем угол поворота
                const fullRotations = 5; // Количество полных оборотов
                const additionalAngle = sectorAngles[winningSector];
                const totalRotation = fullRotations * 360 + additionalAngle;
                
                // Вращаем колесо
                wheel.style.transform = rotate(${totalRotation}deg);
                
                // Показываем результат и перенаправляем после завершения анимации
                setTimeout(() => {
                    const prizes = [
                        "70 фриспинов!",
                        "Фрибет 50 рублей!",
                        "Бонус к пополнению до 500%!",
                        "Кешбек до 30%!",
                        "Фрибет 10 рублей!",
                        "20 фриспинов!"
                    ];
                    
                    result.textContent = Поздравляем! Вы выиграли: ${prizes[winningSector]};
                    result.style.display = 'block';
                    
                    // Создаем конфетти для праздничного эффекта
                    createConfetti();
                    
                    // Перенаправление через 3 секунды после показа результата
                    setTimeout(() => {
                        window.location.href = redirectUrl;
                    }, 3000);
                    
                    isSpinning = false;
                }, 4000);
            });
        });
    </script>
</body>
</html>

# my[valentine.html](https://github.com/user-attachments/files/25312733/valentine.html)
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>С Днём Святого Валентина! 💕</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #ff6b6b, #c44569, #8f2d56);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
            color: white;
            position: relative;
        }

        .container {
            text-align: center;
            z-index: 10;
            max-width: 600px;
            padding: 20px;
        }

        h1 {
            font-size: 3.5rem;
            margin-bottom: 20px;
            text-shadow: 0 0 20px rgba(255, 255, 255, 0.8);
            animation: pulse 2s infinite;
        }

        .subtitle {
            font-size: 1.5rem;
            margin-bottom: 40px;
            opacity: 0.9;
        }

        .heart-button {
            background: linear-gradient(135deg, #ff6b6b, #c44569);
            color: white;
            border: none;
            padding: 15px 40px;
            font-size: 1.2rem;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
            position: relative;
            overflow: hidden;
        }

        .heart-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.4);
        }

        .heart-button:active {
            transform: translateY(1px);
        }

        .heart-button::before {
            content: '💌';
            margin-right: 10px;
        }

        .letter-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.8);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 100;
            animation: fadeIn 0.5s;
        }

        .letter-content {
            background: white;
            color: #333;
            padding: 40px;
            border-radius: 20px;
            max-width: 800px;
            width: 90%;
            position: relative;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
            animation: slideIn 0.6s ease-out;
        }

        .close-btn {
            position: absolute;
            top: 15px;
            right: 15px;
            background: #ff6b6b;
            color: white;
            border: none;
            width: 30px;
            height: 30px;
            border-radius: 50%;
            cursor: pointer;
            font-size: 1.2rem;
            transition: transform 0.2s;
        }

        .close-btn:hover {
            transform: rotate(90deg);
        }

        .photo-container {
            width: 100%;
            max-height: 300px;
            overflow: hidden;
            border-radius: 15px;
            margin-bottom: 20px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
        }

        .photo-container img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .letter-text {
            text-align: left;
            line-height: 1.8;
            font-size: 1.1rem;
        }

        .signature {
            margin-top: 30px;
            font-style: italic;
            text-align: right;
            font-size: 1.2rem;
            color: #c44569;
        }

        .heart {
            position: absolute;
            font-size: 20px;
            color: #ff6b6b;
            animation: heartBurst 2s ease-out forwards;
            z-index: 1;
        }

        @keyframes pulse {
            0%, 100% {
                transform: scale(1);
            }
            50% {
                transform: scale(1.05);
            }
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
            }
            to {
                opacity: 1;
            }
        }

        @keyframes slideIn {
            from {
                transform: translateY(-50px);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }

        @keyframes heartBurst {
            0% {
                transform: scale(0.1) translate(0, 0);
                opacity: 1;
            }
            100% {
                transform: scale(1) translate(var(--tx), var(--ty));
                opacity: 0;
            }
        }

        .date {
            margin-top: 20px;
            font-size: 1.1rem;
            opacity: 0.8;
        }

        /* Анимация для сердечек */
        @keyframes float {
            0%, 100% {
                transform: translateY(0) rotate(0deg);
            }
            50% {
                transform: translateY(-20px) rotate(10deg);
            }
        }

        .floating-heart {
            position: absolute;
            font-size: 30px;
            animation: float 3s ease-in-out infinite;
            opacity: 0.7;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>С Днём Святого Валентина! 💕</h1>
        <p class="subtitle">14 февраля 2026</p>
        <button class="heart-button" id="openLetter">Открыть письмо</button>
        <p class="date">С любовью, твоя бусинка❤️</p>
    </div>

    <div class="letter-container" id="letterContainer">
        <div class="letter-content">
            <button class="close-btn" id="closeLetter">×</button>
            <div class="photo-container">
                <img src="photo_2026-02-14_12-55-49.jpg">
            </div>
            <div class="letter-text">
                <p>Котёночек)</p>
                <br>
                <p>С днём влюблённых тебя🫶🏻</p>
                <br>
		<br>
                <p>Я даже не знаю, что могла бы сделать для тебя. Поэтому признаюсь таким образом, надеюсь не огорчу🥺. Мне, конечно, тяжеловато говорить о всех своих чувствах в соцсетях. Но я стараюсь. Это намного лучше и приятнее говорить вживую.</p>
                <br>
		<br>
                <p>Спасибо тебе, что появился в моей жизни. Ты приносишь мне радость, улыбку и искренние чувства. Как-то так получилось, что я влюбилась в тебя и с каждым днём всё больше и больше привыкаю к твоем присутствию в моей жизни✨</p>
                <br>
		<br>
                <p>Оставлю здесь для тебя небольшое послание, возможно, будешь читать его время от времени. С любовью, Азалька❤️</p>
                <br>
                
            </div>
        </div>
    </div>

    <script>

        function createHeartFirework() {
            const heartCount = 50;
            const colors = ['#ff6b6b', '#ff8e8e', '#ff4757', '#ff6348', '#ff1493'];
            
            for (let i = 0; i < heartCount; i++) {
                setTimeout(() => {
                    const heart = document.createElement('div');
                    heart.className = 'heart';
                    heart.innerHTML = '❤️';
                    

                    const centerX = window.innerWidth / 2;
                    const centerY = window.innerHeight / 2;
                    
                    const angle = Math.random() * Math.PI * 2;
                    const distance = 100 + Math.random() * 300;
                    const tx = Math.cos(angle) * distance;
                    const ty = Math.sin(angle) * distance - 150; // Смещение вверх
                    
                    heart.style.left = `${centerX}px`;
                    heart.style.top = `${centerY}px`;
                    heart.style.setProperty('--tx', `${tx}px`);
                    heart.style.setProperty('--ty', `${ty}px`);
                    
  
                    const size = 15 + Math.random() * 25;
                    heart.style.fontSize = `${size}px`;
                    heart.style.color = colors[Math.floor(Math.random() * colors.length)];
                    

                    heart.style.transform = `rotate(${Math.random() * 360}deg)`;
                    
                    document.body.appendChild(heart);
                    

                    setTimeout(() => {
                        heart.remove();
                    }, 2000);
                }, i * 30); // Задержка для эффекта волн
            }
        }


        function createFloatingHearts() {
            const heartCount = 15;
            
            for (let i = 0; i < heartCount; i++) {
                const heart = document.createElement('div');
                heart.className = 'floating-heart';
                heart.innerHTML = '❤️';
                

                const left = Math.random() * 100;
                const top = Math.random() * 100;
                const size = 15 + Math.random() * 30;
                
                heart.style.left = `${left}%`;
                heart.style.top = `${top}%`;
                heart.style.fontSize = `${size}px`;
                heart.style.animationDelay = `${Math.random() * 3}s`;
                
                document.body.appendChild(heart);
            }
        }


        document.getElementById('openLetter').addEventListener('click', function() {
            document.getElementById('letterContainer').style.display = 'flex';
  
            setTimeout(() => {
                document.querySelector('.letter-content').style.transform = 'translateY(0)';
            }, 10);
        });

        document.getElementById('closeLetter').addEventListener('click', function() {
            document.getElementById('letterContainer').style.display = 'none';
            document.querySelector('.letter-content').style.transform = 'translateY(-50px)';
        });


        document.getElementById('letterContainer').addEventListener('click', function(e) {
            if (e.target === this) {
                this.style.display = 'none';
                document.querySelector('.letter-content').style.transform = 'translateY(-50px)';
            }
        });


        document.addEventListener('keydown', function(e) {
            if (e.key === 'Escape') {
                document.getElementById('letterContainer').style.display = 'none';
                document.querySelector('.letter-content').style.transform = 'translateY(-50px)';
            }
        });

        window.addEventListener('load', function() {
            createFloatingHearts();
            
            setTimeout(createHeartFirework, 1000);
            
            setInterval(createHeartFirework, 5000);
        });
    </script>
</body>
</html>

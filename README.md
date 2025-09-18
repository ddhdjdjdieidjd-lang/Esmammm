<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Özür Dilerim ❤️</title>
    <style>
        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(to bottom, #ffcccc, #ffe6e6);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            padding: 20px;
            text-align: center;
        }
        h1 {
            color: #ff4d4d;
            font-size: 2.5em;
            margin-bottom: 10px;
        }
        p {
            font-size: 1.2em;
            color: #800000;
            max-width: 90%;
            line-height: 1.5;
        }
        button {
            margin-top: 20px;
            padding: 15px 25px;
            font-size: 1.2em;
            color: white;
            background-color: #ff4d4d;
            border: none;
            border-radius: 15px;
            cursor: pointer;
            transition: transform 0.2s;
        }
        button:active {
            transform: scale(0.95);
        }
        /* Animasyonlu kalpler */
        .heart {
            position: absolute;
            width: 20px;
            height: 20px;
            background-color: #ff4d4d;
            transform: rotate(45deg);
            animation: float 3s linear infinite;
            opacity: 0.7;
        }
        .heart::before,
        .heart::after {
            content: '';
            position: absolute;
            width: 20px;
            height: 20px;
            background-color: #ff4d4d;
            border-radius: 50%;
        }
        .heart::before { top: -10px; left: 0; }
        .heart::after { left: 10px; top: 0; }

        @keyframes float {
            0% { transform: translateY(0) rotate(45deg); opacity: 0.7; }
            100% { transform: translateY(-400px) rotate(45deg); opacity: 0; }
        }
    </style>
</head>
<body>
    <h1>Özür Dilerim ❤️</h1>
    <p>Sevgilim, yaptığım hatadan dolayı gerçekten üzgünüm. Lütfen beni affet. Seninle olmak benim için çok değerli.</p>
    <button onclick="showLove()">Seni Seviyorum 💖</button>

    <script>
        function showLove() {
            alert('Seni seviyorum 💖');
        }

        // Kalp animasyonu
        setInterval(() => {
            const heart = document.createElement('div');
            heart.className = 'heart';
            heart.style.left = Math.random() * window.innerWidth + 'px';
            heart.style.animationDuration = 2 + Math.random() * 2 + 's';
            document.body.appendChild(heart);
            setTimeout(() => heart.remove(), 4000);
        }, 500);
    </script>
</body>
</html>

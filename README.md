<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SmartTasks — управление задачами</title>
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            color: #333;
        }

        /* --- HERO --- */
        .hero {
            height: 100vh; /* занимает весь экран */
            display: flex;
            flex-direction: column;
            justify-content: center; /* вертикально центр */
            align-items: center;     /* горизонтально центр */
            background: #f5f5f5;
            text-align: center;
            padding: 20px;
        }

        .hero h1 {
            font-size: 36px;
            margin-bottom: 10px;
        }

        .hero p {
            max-width: 500px;
            margin-bottom: 20px;
        }

        .hero button {
            padding: 10px 20px;
            border: none;
            background: #4285f4;
            color: white;
            font-size: 16px;
            cursor: pointer;
            border-radius: 4px;
        }

        /* --- ПРЕИМУЩЕСТВА --- */
        .features {
            padding: 40px 20px;
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            max-width: 1000px;
            margin: 0 auto;
        }

        .feature-card {
            border: 1px solid #ddd;
            padding: 20px;
            border-radius: 6px;
            text-align: center;
        }

        .icon {
            width: 40px;
            height: 40px;
            background: #ddd;
            margin: 0 auto 15px;
        }

        /* --- ГАЛЕРЕЯ --- */
        .gallery {
            max-width: 1000px;
            margin: 40px auto;
            padding: 0 20px;
            display: flex;
            gap: 20px;
        }

        .gallery img {
            width: 100%;
            border-radius: 6px;
            transition: transform 0.3s;
        }

        .gallery img:hover {
            transform: scale(1.05);
        }

        /* --- ФОРМА --- */
        .subscribe {
            padding: 40px 20px;
            text-align: center;
            background: #f5f5f5;
        }

        .subscribe input {
            padding: 10px;
            width: 250px;
            max-width: 80%;
            margin-right: 10px;
            border: 1px solid #ccc;
            border-radius: 4px;
        }

        .subscribe button {
            padding: 10px 20px;
            border: none;
            background: #28a745;
            color: white;
            border-radius: 4px;
            cursor: pointer;
        }

        /* --- ФУТЕР --- */
        footer {
            padding: 20px;
            text-align: center;
            background: #333;
            color: white;
        }

        /* --- АДАПТИВ --- */
        @media (max-width: 700px) {
            .features {
                grid-template-columns: 1fr; /* одна колонка на мобильном */
            }

            .gallery {
                flex-direction: column;
            }
        }

    </style>
</head>
<body>

    <!-- HERO -->
    <section class="hero">
        <h1>SmartTasks — управление задачами</h1>
        <p>Простая система для планирования, контроля и выполнения ваших ежедневных задач.</p>
        <button>Попробовать</button>
    </section>

    <!-- ПРЕИМУЩЕСТВА -->
    <section class="features">
        <div class="feature-card">
            <div class="icon"></div>
            <h3>Удобный интерфейс</h3>
            <p>Все инструменты — под рукой, ничего лишнего.</p>
        </div>

        <div class="feature-card">
            <div class="icon"></div>
            <h3>Быстрая работа</h3>
            <p>Минимум кликов, максимум эффективности.</p>
        </div>

        <div class="feature-card">
            <div class="icon"></div>
            <h3>Облачное хранение</h3>
            <p>Ваши данные доступны с любого устройства.</p>
        </div>
    </section>
<!-- ГАЛЕРЕЯ -->
    <section class="gallery">
        <img src="C:\Users\student\Documents\Downloads\5260377920562204553.jpg" width="300" height="200" alt="img1">
        <img src="C:\Users\student\Documents\Downloads\5260377920562204555.jpg" width="300" height="200" alt="img2">
        <img src="C:\Users\student\Documents\Downloads\5260377920562204558.jpg" width="300" height="200" alt="img3">
    </section>

    <!-- ФОРМА ПОДПИСКИ -->
    <section class="subscribe">
        <h2>Подписаться на обновления</h2>
        <input type="email" placeholder="Ваш email">
        <button>Подписаться</button>
    </section>

    <!-- ФУТЕР -->
    <footer>
        Контакты: Karaaresu@outlook.com · +7 (775) 984-14-36 · <a href="https://web.telegram.org/a/#1498380128">Telegram</a> · <a href="https://github.com/GodlyZerO2">GitHub</a>
    </footer>

</body>
</html>

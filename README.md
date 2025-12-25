<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Портфолио фотографа — Анна Иванова</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Georgia', serif;
            background-color: #000;
            color: #eee;
            line-height: 1.6;
        }

        header {
            text-align: center;
            padding: 100px 20px 80px;
            background-color: #111;
        }

        h1 {
            font-size: 4rem;
            font-weight: normal;
            letter-spacing: 8px;
            margin-bottom: 10px;
            text-transform: uppercase;
        }

        .subtitle {
            font-size: 1.3rem;
            color: #aaa;
            letter-spacing: 4px;
        }

        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            padding: 40px 20px;
            max-width: 1400px;
            margin: 0 auto;
        }

        .gallery-item {
            position: relative;
            overflow: hidden;
            aspect-ratio: 4 / 5;
            cursor: pointer;
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            filter: grayscale(100%);
            transition: transform 0.6s ease, filter 0.4s ease;
        }

        .gallery-item:hover img {
            transform: scale(1.1);
            filter: grayscale(0%);
        }

        .overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(to top, rgba(0,0,0,0.8), transparent);
            padding: 30px 20px 20px;
            opacity: 0;
            transition: opacity 0.4s ease;
        }

        .gallery-item:hover .overlay {
            opacity: 1;
        }

        .overlay h3 {
            font-size: 1.4rem;
            margin-bottom: 5px;
        }

        .overlay p {
            font-size: 1rem;
            color: #ccc;
        }

        footer {
            text-align: center;
            padding: 60px 20px;
            background-color: #111;
            font-size: 1rem;
            color: #777;
        }

        .contact {
            margin: 20px 0;
        }

        .contact a {
            color: #aaa;
            text-decoration: none;
            margin: 0 15px;
            transition: color 0.3s;
        }

        .contact a:hover {
            color: #fff;
        }

        @media (max-width: 768px) {
            h1 {
                font-size: 2.8rem;
                letter-spacing: 4px;
            }
            
            .gallery {
                grid-template-columns: 1fr;
                padding: 20px 10px;
            }
        }
    </style>
</head>
<body>
    <header>
        <h1>Анна Иванова</h1>
        <div class="subtitle">Фотограф</div>
    </header>

    <section class="gallery">
        <div class="gallery-item">
            <img src="https://source.unsplash.com/random/800x1000/?portrait" alt="Портрет">
            <div class="overlay">
                <h3>Портретная съёмка</h3>
                <p>Москва, 2025</p>
            </div>
        </div>

        <div class="gallery-item">
            <img src="https://source.unsplash.com/random/800x1000/?street" alt="Уличная фотография">
            <div class="overlay">
                <h3>Уличная фотография</h3>
                <p>Санкт-Петербург, 2024</p>
            </div>
        </div>

        <div class="gallery-item">
            <img src="https://source.unsplash.com/random/800x1000/?landscape" alt="Пейзаж">
            <div class="overlay">
                <h3>Пейзажи</h3>
                <p>Крым, 2025</p>
            </div>
        </div>

        <div class="gallery-item">
            <img src="https://source.unsplash.com/random/800x1000/?fashion" alt="Мода">
            <div class="overlay">
                <h3>Фэшн</h3>
                <p>Милан, 2024</p>
            </div>
        </div>

        <div class="gallery-item">
            <img src="https://source.unsplash.com/random/800x1000/?wedding" alt="Свадьба">
            <div class="overlay">
                <h3>Свадебная съёмка</h3>
                <p>Сочи, 2025</p>
            </div>
        </div>

        <div class="gallery-item">
            <img src="https://source.unsplash.com/random/800x1000/?blackandwhite" alt="Чёрно-белое">
            <div class="overlay">
                <h3>Чёрно-белая серия</h3>
                <p>Берлин, 2024</p>
            </div>
        </div>
    </section>

    <footer>
        <div class="contact">
            <a href="mailto:anna@example.com">anna@example.com</a> • 
            <a href="https://instagram.com" target="_blank">Instagram</a> • 
            <a href="tel:+79991234567">+7 (999) 123-45-67</a>
        </div>
        <p>&copy; 2025 Анна Иванова. Все права защищены.</p>
    </footer>
</body>
</html>

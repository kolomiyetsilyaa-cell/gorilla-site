<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Gorilla - Kings of the Jungle</title>
    <style>
        body {
            background-color: black;
            color: #00FF00;
            font-family: 'Courier New', Courier, monospace;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            padding: 20px;
        }

        .container {
            text-align: left;
            border: 2px solid #00FF00;
            padding: 30px;
            box-shadow: 0 0 20px #00FF00;
            max-width: 800px;
            width: 90%;
            background-color: rgba(0, 20, 0, 0.9);
        }

        h1 {
            font-size: 2.5rem;
            text-align: center;
            text-transform: uppercase;
            letter-spacing: 5px;
            border-bottom: 2px solid #00FF00;
            padding-bottom: 10px;
        }

        .gorilla-img {
            display: block;
            width: 100%;
            max-width: 500px;
            height: auto;
            margin: 20px auto;
            border: 1px solid #00FF00;
            filter: grayscale(100%) brightness(1.1) contrast(1.2);
        }

        h2 {
            background-color: #00FF00;
            color: black;
            display: inline-block;
            padding: 2px 10px;
            font-size: 1.2rem;
            margin-top: 25px;
        }

        p, li {
            font-size: 1.1rem;
            line-height: 1.4;
        }

        .blink {
            animation: blink-animation 1s steps(5, start) infinite;
        }

        @keyframes blink-animation {
            to { visibility: hidden; }
        }

        .contacts {
            margin-top: 20px;
            border-top: 1px dashed #00FF00;
            padding-top: 10px;
        }

        ul {
            list-style-type: "> ";
            padding-left: 20px;
        }

        span.label {
            font-weight: bold;
            text-decoration: underline;
        }

        .school-link {
            display: block;
            text-align: center;
            margin-top: 25px;
            padding: 15px;
            border: 1px double #00FF00;
            color: #00FF00;
            text-decoration: none;
            font-weight: bold;
            transition: all 0.3s;
        }

        .school-link:hover {
            background-color: #00FF00;
            color: black;
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>GORILLA SYSTEM ACCESS</h1>
        
        <img src="https://upload.wikimedia.org/wikipedia/commons/b/bb/Male_silverback_Gorilla.JPG" alt="Gorilla" class="gorilla-img">

        <h2>ИНФОРМАЦИЯ О ГОРИЛЛАХ</h2>
        <p>Гориллы — крупнейшие представители отряда приматов. Сильные, мощные и умные существа. Они живут в лесах Центральной Африки. Взрослый самец гориллы может весить до 200 кг и обладать силой, в несколько раз превышающей человеческую. Настоящие Короли Джунглей.</p>

        <h2>ИНФОРМАЦИЯ ОБО МНЕ</h2>
        <p>Я <strong>Коломиец Илья Александрович</strong>, обучаюсь в <strong>PhysTech School Almaty</strong> в 10 science классе.</p>
        <p>Увлекаюсь трейдингом и арбитражем, а также спортом: бодибилдинг, пауэрлифтинг, армрестлинг, ММА, тайский бокс, борьба.</p>
        <p>На данный момент открыл свой маленький бизнес по продаже брендовой одежды (Rick Owen’s, Balenciaga, Versace, ERD, Louis Vuitton). В планах: открытие ресейл магазина, развитие в трейдинге и запуск собственного спортзала с ночным клубом.</p>

        <div class="contacts">
            <h2>CONTACTS & SOCIAL</h2>
            <ul>
                <li><span class="label">Phone/WhatsApp:</span> 87772080721</li>
                <li><span class="label">Instagram:</span> @gorilla Kings of the jungle</li>
                <li><span class="label">TikTok:</span> gorilla Kings of the jungle</li>
            </ul>
        </div>

        <a href="https://phystechalmaty.school/" target="_blank" class="school-link">
            [ ПЕРЕЙТИ НА САЙТ PHYSTECH SCHOOL ALMATY ]
        </a>

        <p class="blink" style="text-align: center; margin-top: 30px;">[ SYSTEM STATUS: ONLINE - KING OF THE JUNGLE ]</p>
    </div>

</body>
</html>

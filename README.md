# Moya-rodina
Этот сайт о прекрасной стране в средней Азии.

<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Моя Родина — Кыргызстан</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background-color: #f0f5fa;
    color: #263238;
    line-height: 1.7;
}

/* Шапка сайта */
header {
    background: linear-gradient(135deg, #c62828, #e53935);
    color: white;
    text-align: center;
    padding: 55px 20px;
}

header h1 {
    font-size: 38px;
    margin-bottom: 10px;
}

header p {
    font-size: 18px;
}

/* Меню */
nav {
    background-color: #263238;
    text-align: center;
    padding: 15px;
    position: sticky;
    top: 0;
    z-index: 10;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 10px 15px;
    font-weight: bold;
}

nav a:hover {
    color: #ffca28;
}

/* Основные разделы */
section {
    max-width: 1100px;
    margin: 30px auto;
    padding: 30px;
    background-color: white;
    border-radius: 15px;
    box-shadow: 0 3px 12px rgba(0,0,0,0.08);
}

h2 {
    color: #c62828;
    font-size: 27px;
    margin-bottom: 15px;
    border-bottom: 3px solid #ffca28;
    padding-bottom: 8px;
}

p {
    font-size: 17px;
    margin-bottom: 12px;
}

/* Фотографии */
img {
    width: 100%;
    height: 240px;
    object-fit: cover;
    border-radius: 12px;
    margin: 10px 0;
}

/* Карточки */
.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 20px;
}

.card {
    background-color: #fff8e1;
    padding: 15px;
    border-radius: 12px;
    border: 1px solid #ffe082;
}

.card h3 {
    color: #b71c1c;
    margin-bottom: 8px;
}

/* Кнопка */
.button {
    display: inline-block;
    background-color: #c62828;
    color: white;
    padding: 12px 25px;
    border-radius: 25px;
    text-decoration: none;
    margin-top: 10px;
}

.button:hover {
    background-color: #8e0000;
}

/* Подвал */
footer {
    background-color: #263238;
    color: white;
    text-align: center;
    padding: 25px;
    margin-top: 40px;
}

@media (max-width: 600px) {
    header h1 {
        font-size: 27px;
    }

    nav a {
        display: inline-block;
        margin: 5px;
        font-size: 14px;
    }

    section {
        margin: 15px;
        padding: 20px;
    }
}
</style>
</head>

<body>

<header>
    <h1>🇰🇬 Моя Родина — Кыргызстан</h1>
    <p>Страна высоких гор, красивой природы и древних традиций</p>
</header>

<nav>
    <a href="#home">Главная</a>
    <a href="#history">История</a>
    <a href="#nature">Природа</a>
    <a href="#cities">Города</a>
    <a href="#culture">Культура</a>
</nav>

<section id="home">
    <h2>Добро пожаловать!</h2>
    <p>
        Кыргызстан — моя Родина. Это удивительная страна,
        расположенная в Центральной Азии. Она известна своими
        высокими горами, чистыми озёрами, красивыми долинами
        и гостеприимным народом.
    </p>
    <p>
        Я горжусь своей страной, её историей, культурой
        и природными богатствами.
    </p>
    <img src="https://images.unsplash.com/photo-1464822759023-fed622ff2c3b"
         alt="Красивые горные пейзажи">
</section>

<section id="history">
    <h2>История Кыргызстана</h2>
    <p>
        Кыргызстан имеет богатую и многовековую историю.
        Кыргызский народ сохранил свои традиции, язык
        и национальную культуру.
    </p>
    <p>
        31 августа 1991 года Кыргызстан объявил
        о государственной независимости.
        Этот день ежегодно отмечается как День независимости.
    </p>
</section>

<section id="nature">
    <h2>Природа Кыргызстана</h2>
    <p>
        Кыргызстан славится удивительной природой.
        Большую часть территории страны занимают горы Тянь-Шаня.
    </p>

    <div class="cards">

        <div class="card">
            <h3>Озеро Иссык-Куль</h3>
            <img src="https://images.unsplash.com/photo-1501785888041-af3ef285b470"
                 alt="Горное озеро">
            <p>
                Иссык-Куль — одно из крупнейших высокогорных
                озёр мира. Оно является жемчужиной Кыргызстана.
            </p>
        </div>

        <div class="card">
            <h3>Горы Тянь-Шаня</h3>
            <img src="https://images.unsplash.com/photo-1519681393784-d120267933ba"
                 alt="Высокие горы">
            <p>
                Высокие горы, снежные вершины и красивые
                ущелья делают природу страны особенной.
            </p>
        </div>

        <div class="card">
            <h3>Ала-Арча</h3>
            <img src="https://images.unsplash.com/photo-1470770841072-f978cf4d019e"
                 alt="Природный пейзаж">
            <p>
                Национальный парк Ала-Арча известен
                своими горами, реками и живописными пейзажами.
            </p>
        </div>

    </div>
</section>

<section id="cities">
    <h2>Города Кыргызстана</h2>

    <div class="cards">
        <div class="card">
            <h3>Бишкек</h3>
            <p>
                Бишкек — столица Кыргызстана.
                Это крупнейший город страны.
            </p>
        </div>

        <div class="card">
            <h3>Ош</h3>
            <p>
                Ош — один из древнейших городов Центральной Азии.
                Он известен горой Сулайман-Тоо.
            </p>
        </div>

        <div class="card">
            <h3>Каракол</h3>
            <p>
                Каракол — город на востоке страны,
                популярный среди любителей горного туризма.
            </p>
        </div>
    </div>
</section>

<section id="culture">
    <h2>Культура и традиции</h2>
    <p>
        Кыргызский народ славится гостеприимством,
        уважением к старшим и любовью к своим традициям.
    </p>
    <p>
        Национальные символы и традиции:
    </p>

    <ul>
        <li>Юрта — традиционное жилище кыргызского народа.</li>
        <li>Комуз — национальный музыкальный инструмент.</li>
        <li>Манас — великий кыргызский эпос.</li>
        <li>Калпак — традиционный мужской головной убор.</li>
        <li>Бешбармак — одно из национальных блюд.</li>
    </ul>
</section>

<section>
    <h2>Почему я горжусь своей Родиной?</h2>
    <p>
        Я горжусь Кыргызстаном, потому что это моя родная
        земля. Здесь живут трудолюбивые и гостеприимные люди.
        Я хочу, чтобы моя страна развивалась, становилась
        лучше и процветала.
    </p>
    <p><strong>Кыргызстан — моя Родина, и я горжусь ею!</strong></p>

    <a href="#home" class="button">Вернуться наверх ↑</a>
</section>

<footer>
    <p>🇰🇬 Моя Родина — Кыргызстан</p>
    <p>Сайт создан учеником 9 класса по информатике</p>
    <p>2026 год</p>
</footer>

</body>
</html>

<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Моя Родина — Кыргызстан</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background-color: #f0f5fa;
    color: #263238;
    line-height: 1.7;
}

/* Шапка сайта */
header {
    background: linear-gradient(135deg, #c62828, #e53935);
    color: white;
    text-align: center;
    padding: 55px 20px;
}

header h1 {
    font-size: 38px;
    margin-bottom: 10px;
}

header p {
    font-size: 18px;
}

/* Меню */
nav {
    background-color: #263238;
    text-align: center;
    padding: 15px;
    position: sticky;
    top: 0;
    z-index: 10;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 10px 15px;
    font-weight: bold;
}

nav a:hover {
    color: #ffca28;
}

/* Основные разделы */
section {
    max-width: 1100px;
    margin: 30px auto;
    padding: 30px;
    background-color: white;
    border-radius: 15px;
    box-shadow: 0 3px 12px rgba(0,0,0,0.08);
}

h2 {
    color: #c62828;
    font-size: 27px;
    margin-bottom: 15px;
    border-bottom: 3px solid #ffca28;
    padding-bottom: 8px;
}

p {
    font-size: 17px;
    margin-bottom: 12px;
}

/* Фотографии */
img {
    width: 100%;
    height: 240px;
    object-fit: cover;
    border-radius: 12px;
    margin: 10px 0;
}

/* Карточки */
.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 20px;
}

.card {
    background-color: #fff8e1;
    padding: 15px;
    border-radius: 12px;
    border: 1px solid #ffe082;
}

.card h3 {
    color: #b71c1c;
    margin-bottom: 8px;
}

/* Кнопка */
.button {
    display: inline-block;
    background-color: #c62828;
    color: white;
    padding: 12px 25px;
    border-radius: 25px;
    text-decoration: none;
    margin-top: 10px;
}

.button:hover {
    background-color: #8e0000;
}

/* Подвал */
footer {
    background-color: #263238;
    color: white;
    text-align: center;
    padding: 25px;
    margin-top: 40px;
}

@media (max-width: 600px) {
    header h1 {
        font-size: 27px;
    }

    nav a {
        display: inline-block;
        margin: 5px;
        font-size: 14px;
    }

    section {
        margin: 15px;
        padding: 20px;
    }
}
</style>
</head>

<body>

<header>
    <h1>🇰🇬 Моя Родина — Кыргызстан</h1>
    <p>Страна высоких гор, красивой природы и древних традиций</p>
</header>

<nav>
    <a href="#home">Главная</a>
    <a href="#history">История</a>
    <a href="#nature">Природа</a>
    <a href="#cities">Города</a>
    <a href="#culture">Культура</a>
</nav>

<section id="home">
    <h2>Добро пожаловать!</h2>
    <p>
        Кыргызстан — моя Родина. Это удивительная страна,
        расположенная в Центральной Азии. Она известна своими
        высокими горами, чистыми озёрами, красивыми долинами
        и гостеприимным народом.
    </p>
    <p>
        Я горжусь своей страной, её историей, культурой
        и природными богатствами.
    </p>
    <img src="https://images.unsplash.com/photo-1464822759023-fed622ff2c3b"
         alt="Красивые горные пейзажи">
</section>

<section id="history">
    <h2>История Кыргызстана</h2>
    <p>
        Кыргызстан имеет богатую и многовековую историю.
        Кыргызский народ сохранил свои традиции, язык
        и национальную культуру.
    </p>
    <p>
        31 августа 1991 года Кыргызстан объявил
        о государственной независимости.
        Этот день ежегодно отмечается как День независимости.
    </p>
</section>

<section id="nature">
    <h2>Природа Кыргызстана</h2>
    <p>
        Кыргызстан славится удивительной природой.
        Большую часть территории страны занимают горы Тянь-Шаня.
    </p>

    <div class="cards">

        <div class="card">
            <h3>Озеро Иссык-Куль</h3>
            <img src="https://images.unsplash.com/photo-1501785888041-af3ef285b470"
                 alt="Горное озеро">
            <p>
                Иссык-Куль — одно из крупнейших высокогорных
                озёр мира. Оно является жемчужиной Кыргызстана.
            </p>
        </div>

        <div class="card">
            <h3>Горы Тянь-Шаня</h3>
            <img src="https://images.unsplash.com/photo-1519681393784-d120267933ba"
                 alt="Высокие горы">
            <p>
                Высокие горы, снежные вершины и красивые
                ущелья делают природу страны особенной.
            </p>
        </div>

        <div class="card">
            <h3>Ала-Арча</h3>
            <img src="https://images.unsplash.com/photo-1470770841072-f978cf4d019e"
                 alt="Природный пейзаж">
            <p>
                Национальный парк Ала-Арча известен
                своими горами, реками и живописными пейзажами.
            </p>
        </div>

    </div>
</section>

<section id="cities">
    <h2>Города Кыргызстана</h2>

    <div class="cards">
        <div class="card">
            <h3>Бишкек</h3>
            <p>
                Бишкек — столица Кыргызстана.
                Это крупнейший город страны.
            </p>
        </div>

        <div class="card">
            <h3>Ош</h3>
            <p>
                Ош — один из древнейших городов Центральной Азии.
                Он известен горой Сулайман-Тоо.
            </p>
        </div>

        <div class="card">
            <h3>Каракол</h3>
            <p>
                Каракол — город на востоке страны,
                популярный среди любителей горного туризма.
            </p>
        </div>
    </div>
</section>

<section id="culture">
    <h2>Культура и традиции</h2>
    <p>
        Кыргызский народ славится гостеприимством,
        уважением к старшим и любовью к своим традициям.
    </p>
    <p>
        Национальные символы и традиции:
    </p>

    <ul>
        <li>Юрта — традиционное жилище кыргызского народа.</li>
        <li>Комуз — национальный музыкальный инструмент.</li>
        <li>Манас — великий кыргызский эпос.</li>
        <li>Калпак — традиционный мужской головной убор.</li>
        <li>Бешбармак — одно из национальных блюд.</li>
    </ul>
</section>

<section>
    <h2>Почему я горжусь своей Родиной?</h2>
    <p>
        Я горжусь Кыргызстаном, потому что это моя родная
        земля. Здесь живут трудолюбивые и гостеприимные люди.
        Я хочу, чтобы моя страна развивалась, становилась
        лучше и процветала.
    </p>
    <p><strong>Кыргызстан — моя Родина, и я горжусь ею!</strong></p>

    <a href="#home" class="button">Вернуться наверх ↑</a>
</section>

<footer>
    <p>🇰🇬 Моя Родина — Кыргызстан</p>
    <p>Сайт создан учеником 9 класса по информатике</p>
    <p>2026 год</p>
</footer>

</body>
</html>


<!DOCTYPE html>
<html lang="mn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Монгол орон</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f4f4f4;
    color: #222;
}

header {
    background: #123c75;
    color: white;
    text-align: center;
    padding: 25px;
}

nav {
    background: #c62828;
    padding: 15px;
    text-align: center;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 15px;
    font-weight: bold;
}

.hero {
    text-align: center;
    padding: 60px 20px;
    background: #e5eaf3;
}

.hero h2 {
    color: #123c75;
    font-size: 35px;
}

.container {
    padding: 25px;
    text-align: center;
}

.cards {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 20px;
}

.card {
    background: white;
    width: 250px;
    padding: 20px;
    border-radius: 12px;
    box-shadow: 0 3px 8px #ccc;
}

.card h3 {
    color: #c62828;
}

footer {
    background: #123c75;
    color: white;
    text-align: center;
    padding: 20px;
}
</style>
</head>

<body>

<header>
    <h1>🇲🇳 МОНГОЛ ОРОН</h1>
    <p>Тусгаар тогтносон Монгол Улс</p>
</header>

<nav>
    <a href="#home">Нүүр</a>
    <a href="#about">Тухай</a>
    <a href="#places">Аялал</a>
</nav>

<section class="hero" id="home">
    <h2>Тавтай морил!</h2>
    <p>Мөнх хөх тэнгэрийн орон Монголдоо тавтай морилно уу!</p>
    <h1>🐎 🏔️ 🏕️</h1>
</section>

<section class="container" id="about">
    <h2>Монгол орны тухай</h2>
    <p>
    Монгол Улс бол Төв Азид орших,
    өргөн уудам тал нутагтай,
    баялаг түүх соёлтой улс юм.
    </p>
</section>

<section class="container" id="places">
    <h2>Аялал жуулчлалын газрууд</h2>

    <div class="cards">

        <div class="card">
            <h1>🏜️</h1>
            <h3>Говь</h3>
            <p>Элсэн манхан, үзэсгэлэнт байгаль.</p>
        </div>

        <div class="card">
            <h1>🏔️</h1>
            <h3>Алтайн уулс</h3>
            <p>Өндөр сүрлэг уулс, мөсөн голууд.</p>
        </div>

        <div class="card">
            <h1>🏕️</h1>
            <h3>Хөвсгөл нуур</h3>
            <p>Цэнгэг устай үзэсгэлэнт нуур.</p>
        </div>

    </div>
</section>

<footer>
    <p>🇲🇳 Монгол орон минь мандан бадраг!</p>
    <p>© 2026 My Mongolia Website</p>
</footer>

</body>
</html>

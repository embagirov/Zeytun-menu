# Zeytun-menu
index.html
Создай qr с эти меню:

<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ZEYTUN | Турецкая кухня</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&family=Montserrat:wght@300;400;600&display=swap" rel="stylesheet">

<style>
body {
    margin: 0;
    font-family: 'Montserrat', sans-serif;
    background: #0e0e0e;
    color: #f5f5f5;
}

header {
    text-align: center;
    padding: 60px 20px;
    background: linear-gradient(180deg, #000, #111);
}

h1 {
    font-family: 'Playfair Display', serif;
    font-size: 48px;
    color: #C8A24A;
    margin: 0;
}

.subtitle {
    color: #aaa;
    margin-top: 10px;
}

section {
    max-width: 900px;
    margin: auto;
    padding: 30px 20px;
}

h2 {
    color: #C8A24A;
    font-family: 'Playfair Display', serif;
    border-bottom: 1px solid #333;
    padding-bottom: 10px;
}

.card {
    display: flex;
    gap: 15px;
    align-items: center;
    background: #151515;
    margin: 12px 0;
    padding: 12px;
    border-radius: 12px;
    border: 1px solid #222;
}

.card img {
    width: 90px;
    height: 70px;
    object-fit: cover;
    border-radius: 10px;
}

.name {
    flex: 1;
}

.price {
    color: #C8A24A;
    font-weight: bold;
}

footer {
    text-align: center;
    padding: 40px;
    color: #777;
    font-size: 13px;
}
</style>
</head>

<body>

<header>
    <h1>🧿 ZEYTUN</h1>
    <div class="subtitle">Джихан • Турецкая кухня</div>
    <div class="subtitle">🇹🇷 Аутентичный вкус • Свежо • Горячо</div>
</header>

<section>
    <h2>🥙 Пиде</h2>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1600628422019-6c8a0d2a2b4c" />
        <div class="name">Кашарлы</div>
        <div class="price">400₽</div>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1601050690597-df0568f70950" />
        <div class="name">Акдениз</div>
        <div class="price">420₽</div>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1601924582970-9238bcb495d3" />
        <div class="name">Суджуклу</div>
        <div class="price">450₽</div>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1540189549336-e6e99c3679fe" />
        <div class="name">Тойуклу</div>
        <div class="price">460₽</div>
    </div>
</section>

<section>
    <h2>🍕 Пицца</h2>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1548365328-9f547fb0959a" />
        <div class="name">Маргарита</div>
        <div class="price">350–400₽</div>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1601924582970-7a4a2f1d2c3e" />
        <div class="name">Пепперони</div>
        <div class="price">620–720₽</div>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1604382355076-af4b0eb60143" />
        <div class="name">BBQ</div>
        <div class="price">650–780₽</div>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1600628422019-7a3b0f8c2d1e" />
        <div class="name">Гавайская</div>
        <div class="price">680₽</div>
    </div>
</section>

<footer>
    © ZEYTUN • Premium Turkish Kitchen
</footer>

</body>
</html>

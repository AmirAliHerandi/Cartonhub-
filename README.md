<!DOCTYPE html>
<html lang="fa">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>cartonhub</title>

  <!-- فونت لاتین و فارسی برای فینگلیش -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;700&display=swap" rel="stylesheet">

  <style>
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background-color: #000;
      color: #fff;
      direction: rtl;
    }

    header {
      background-color: #1c1c1c;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 20px;
      border-bottom: 2px solid #ff9900;
    }

    .logo {
      font-size: 26px;
      font-weight: bold;
      display: flex;
      align-items: center;
    }

    .logo .brand-part1 {
      color: #fff;
    }

    .logo .brand-part2 {
      background-color: #ff9900;
      color: #000;
      padding: 2px 6px;
      border-radius: 4px;
      margin-right: 4px;
    }

    nav ul {
      display: flex;
      list-style: none;
      gap: 15px;
    }

    nav ul li {
      cursor: pointer;
      color: #ccc;
      transition: color 0.3s;
    }

    nav ul li:hover {
      color: #ff9900;
    }

    .search-box input {
      padding: 6px 10px;
      border-radius: 4px;
      border: none;
      outline: none;
      background-color: #333;
      color: white;
    }

    main {
      padding: 20px;
    }

    .category h2 {
      color: #ff9900;
      margin-bottom: 10px;
      font-weight: 700;
    }

    .cards {
      display: flex;
      flex-wrap: wrap;
      gap: 15px;
    }

    .card {
      background-color: #111;
      border-radius: 8px;
      width: 200px;
      overflow: hidden;
      cursor: pointer;
      transition: transform 0.2s;
    }

    .card:hover {
      transform: scale(1.05);
    }

    .card img {
      width: 100%;
      height: 120px;
      object-fit: cover;
    }

    .card .title {
      padding: 10px;
      font-size: 16px;
      color: #fff;
    }

    footer {
      background-color: #1c1c1c;
      text-align: center;
      padding: 20px;
      color: #777;
      font-size: 13px;
    }
  </style>
</head>
<body>

  <header>
    <div class="logo">
      <span class="brand-part1">carton</span><span class="brand-part2">hub</span>
    </div>
    <nav>
      <ul>
        <li>Home</li>
        <li>Categories</li>
        <li>Popular</li>
        <li>New</li>
      </ul>
    </nav>
    <div class="search-box">
      <input type="text" placeholder="Search cartoons...">
    </div>
  </header>

  <main>
    <section class="category">
      <h2>Suggested Cartoons</h2>
      <div class="cards">
        <div class="card">
          <img src="https://upload.wikimedia.org/wikipedia/en/3/3b/SpongeBob_SquarePants_character.svg" alt="SpongeBob">
          <div class="title">SpongeBob</div>
        </div>
        <div class="card">
          <img src="https://upload.wikimedia.org/wikipedia/en/7/7a/Tom_and_Jerry_Logo.svg" alt="Tom and Jerry">
          <div class="title">Tom & Jerry</div>
        </div>
        <div class="card">
          <img src="https://upload.wikimedia.org/wikipedia/en/d/d4/Mickey_Mouse.png" alt="Mickey Mouse">
          <div class="title">Mickey Mouse</div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    © 2025 cartonhub - just for fun.
  </footer>

</body>
</html>

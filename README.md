<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Amazze Learn PBL - Project Based Learning</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #f4f7fa;
        }

        header {
            background: linear-gradient(90deg, #1e3c72, #2a5298);
            color: white;
            padding: 20px;
            text-align: center;
        }

        header h1 {
            margin: 0;
            font-size: 32px;
        }

        nav {
            display: flex;
            justify-content: center;
            background: #ffffff;
            padding: 10px;
            gap: 20px;
            flex-wrap: wrap;
        }

        nav a {
            text-decoration: none;
            color: #1e3c72;
            font-weight: bold;
        }

        .container {
            padding: 40px 20px;
            text-align: center;
        }

        .section-title {
            font-size: 26px;
            margin-bottom: 20px;
            color: #1e3c72;
        }

        .card-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            padding: 20px;
        }

        .card {
            background: white;
            padding: 25px;
            border-radius: 10px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
            transition: 0.3s;
        }

        .card:hover {
            transform: scale(1.05);
        }

        .card h3 {
            margin-top: 0;
            color: #2a5298;
        }

        footer {
            background: #1e3c72;
            color: white;
            padding: 15px;
            text-align: center;
            margin-top: 40px;
        }
    </style>
</head>

<body>

<header>
    <h1>Amazze Learn PBL</h1>
    <p>Project Based Learning Platform</p>
</header>

<nav>
    <a href="#subjects">Subjects</a>
    <a href="#ncert">NCERT Notes</a>
    <a href="#">About</a>
    <a href="#">Contact</a>
</nav>

<div class="container" id="subjects">
    <div class="section-title">Main Subjects</div>

    <div class="card-grid">

        <div class="card">
            <h3>Science</h3>
            <p>Physics, Chemistry, Biology experiments and activities.</p>
            <a href="science.html">Explore</a>
        </div>

        <div class="card">
            <h3>Mathematics</h3>
            <p>Theme-wise and topic-wise experiments and models.</p>
            <a href="maths.html">Explore</a>
        </div>

        <div class="card">
            <h3>Social Science / Humanities</h3>
            <p>History, Geography, Civics and Economics activities.</p>
            <a href="socialscience.html">Explore</a>
        </div>

    </div>
</div>

<div class="container" id="ncert">
    <div class="section-title">NCERT Notes</div>

    <div class="card-grid">

        <div class="card">
            <h3>Science Notes</h3>
            <p>Class-wise structured NCERT aligned notes.</p>
            <a href="#">View Notes</a>
        </div>

        <div class="card">
            <h3>Mathematics Notes</h3>
            <p>Concept clarity with examples and activities.</p>
            <a href="#">View Notes</a>
        </div>

        <div class="card">
            <h3>Social Science Notes</h3>
            <p>Policy aligned, competency-based notes.</p>
            <a href="#">View Notes</a>
        </div>

    </div>
</div>

<footer>
    © 2026 Amazze Learn PBL | Designed for Experiential Learning
</footer>

</body>
</html>

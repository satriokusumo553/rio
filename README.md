# rio
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lambito Off The Wall | Creative Agency</title>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@900&family=Poppins:wght@300;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #000000;
            --accent: #ff3e3e;
            --text: #ffffff;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; cursor: none; } /* Cursor hidden untuk animasi sepatu */
        body { font-family: 'Poppins', sans-serif; background-color: var(--primary); color: var(--text); overflow-x: hidden; }

        /* --- SPLASH SCREEN --- */
        #splash-screen {
            position: fixed;
            width: 100%;
            height: 100vh;
            background: var(--primary);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 9999;
            transition: opacity 1s ease-out;
        }
        .welcome-text { font-family: 'Montserrat'; font-size: 5rem; color: var(--accent); animation: pulse 2s infinite; }
        #timer { font-size: 2rem; margin-top: 20px; font-weight: bold; }

        /* --- ANIMASI SEPATU (CURSOR) --- */
        #shoe-cursor {
            position: fixed;
            width: 60px;
            pointer-events: none;
            z-index: 10000;
            transform: translate(-50%, -50%);
            filter: drop-shadow(0 0 10px var(--accent));
        }

        /* --- NAVIGATION & LANGUAGE --- */
        nav {
            position: fixed;
            width: 100%;
            padding: 20px 50px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
        }
        .lang-switcher { display: flex; align-items: center; gap: 10px; }
        .lang-btn { background: none; border: 1px solid white; color: white; padding: 5px 10px; border-radius: 5px; cursor: pointer; }
        .flag-icon { width: 25px; border-radius: 2px; }

        /* --- HERO & LOGO --- */
        .hero {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 20px;
        }
        .logo-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            margin-bottom: 30px;
        }
        .main-logo-img { width: 150px; margin-bottom: 10px; animation: float 3s ease-in-out infinite; }
        .company-name { font-family: 'Montserrat'; font-size: 3rem; text-transform: uppercase; }
        .company-name span { color: var(--accent); }

        /* --- ANIMATIONS --- */
        @keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.3; } }
        @keyframes float { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-20px); } }

        .hidden { opacity: 0; pointer-events: none; }
    </style>
</head>
<body>

    <img src="https://cdn-icons-png.flaticon.com/512/2742/2742687.png" id="shoe-cursor" alt="Shoe Icon">

    <div id="splash-screen">
        <h1 class="welcome-text">WELCOME</h1>
        <div id="timer">03</div>
    </div>

    <nav>
        <div class="logo">LAMBITO<span>.OTW</span></div>
        <div class="lang-switcher">
            <img src="https://flagcdn.com/w40/id.png" class="flag-icon" alt="Indonesian Flag">
            <button class="lang-btn" onclick="setLang('id')">ID</button>
            <button class="lang-btn" onclick="setLang('en')">EN</button>
        </div>
    </nav>

    <section class="hero">
        <div class="logo-container">
            <img src="https://cdn-icons-png.flaticon.com/512/2589/2589906.png" class="main-logo-img" alt="Company Logo">
            <h1 class="company-name" id="headline">LAMBITO <span>OFF THE WALL</span></h1>
        </div>
        <p id="subtext">Kreativitas tanpa batas, mendobrak dinding standar.</p>
    </section>

    <script>
        // 1. Animasi Sepatu Bergerak mengikuti Mouse
        const cursor = document.getElementById('shoe-cursor');
        document.addEventListener('mousemove', (e) => {
            cursor.style.left = e.clientX + 'px';
            cursor.style.top = e.clientY + 'px';
        });

        // 2. Timer dan Splash Screen
        let timeLeft = 3;
        const timerElement = document.getElementById('timer');
        const splash = document.getElementById('splash-screen');

        const countdown = setInterval(() => {
            timeLeft--;
            timerElement.innerText = timeLeft < 10 ? '0' + timeLeft : timeLeft;
            if (timeLeft <= 0) {
                clearInterval(countdown);
                splash.classList.add('hidden');
            }
        }, 1000);

        // 3. Pemilih Bahasa (Simple Switch)
        function setLang(lang) {
            const headline = document.getElementById('headline');
            const subtext = document.getElementById('subtext');

            if (lang === 'en') {
                subtext.innerText = "Limitless creativity, breaking the walls of standard.";
                alert("Language changed to English");
            } else {
                subtext.innerText = "Kreativitas tanpa batas, mendobrak dinding standar.";
                alert("Bahasa diubah ke Indonesia");
            }
        }
    </script>
</body>
</html>
echo "# lbt-shoes" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/satriokusumo553/lbt-shoes.git
git push -u origin main

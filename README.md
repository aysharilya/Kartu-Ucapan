<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tahun Baru: Iblis vs Coquette</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Creepster&family=Metal+Mania&family=Pacifico&family=Sniglet:wght@400;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-dark: #050000;
            --accent-dark: #ff0000;
            --bg-light: #f0f4ff;
            --accent-light: #b794f4;
        }

        body {
            margin: 0;
            padding: 0;
            overflow: hidden;
            transition: background-color 1s ease;
        }

        /* State Management */
        .page {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            z-index: 10;
            transition: opacity 1s ease, transform 1s ease;
        }

        .hidden {
            display: none;
            opacity: 0;
            pointer-events: none;
        }

        /* --- TEMA IBLIS --- */
        .theme-iblis {
            background-color: var(--bg-dark);
            color: var(--accent-dark);
            font-family: 'Metal Mania', cursive;
        }

        .theme-iblis h1 {
            font-family: 'Creepster', cursive;
            font-size: 5rem;
            text-shadow: 0 0 20px #ff0000;
            animation: flicker 2s infinite alternate;
        }

        /* --- TEMA COQUETTE (ANAK BUNDA) --- */
        .theme-coquette {
            background: linear-gradient(135deg, #fdf2ff 0%, #e0e7ff 100%);
            color: #6d28d9;
            font-family: 'Sniglet', system-ui;
        }

        .theme-coquette h1 {
            font-family: 'Sniglet', cursive;
            font-weight: 800;
            font-size: 4.5rem;
            background: linear-gradient(to bottom, #9f7aea, #6366f1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            filter: drop-shadow(2px 4px 0px #ffffff);
            line-height: 1.1;
        }

        /* Tombol Navigasi */
        .btn-next {
            margin-top: 30px;
            padding: 10px 40px;
            border: 3px solid currentColor;
            background: transparent;
            border-radius: 50px;
            cursor: pointer;
            font-size: 1.5rem;
            transition: all 0.3s;
            pointer-events: all;
            z-index: 20;
        }

        .theme-iblis .btn-next:hover {
            background: #ff0000;
            color: #000;
            box-shadow: 0 0 15px #ff0000;
        }

        /* Dekorasi Coquette */
        .floating-elements {
            position: absolute;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 5;
        }

        .bow-icon {
            width: 100px;
            height: 100px;
            fill: #c084fc;
            margin-bottom: 10px;
            filter: drop-shadow(0 5px 15px rgba(167, 139, 250, 0.4));
            animation: float 4s ease-in-out infinite;
        }

        .balloon {
            position: absolute;
            font-size: 2rem;
            animation: floatUp 10s linear infinite;
            opacity: 0.6;
        }

        @keyframes floatUp {
            from { transform: translateY(110vh) rotate(0deg); }
            to { transform: translateY(-20vh) rotate(360deg); }
        }

        @keyframes float {
            0%, 100% { transform: translateY(0) rotate(-5deg); }
            50% { transform: translateY(-20px) rotate(5deg); }
        }

        @keyframes flicker {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.7; }
        }

        #canvas {
            position: absolute;
            top: 0;
            left: 0;
            z-index: 1;
        }

        .subtitle {
            font-size: 1.2rem;
            letter-spacing: 2px;
            text-transform: uppercase;
            font-weight: 800;
        }

        @media (max-width: 768px) {
            h1 { font-size: 2.8rem !important; }
        }
    </style>
</head>
<body class="theme-iblis" id="body-theme">

    <canvas id="canvas"></canvas>

    <!-- HALAMAN 1: TONGKRONGAN IBLIS -->
    <div id="page1" class="page">
        <p class="subtitle">Bangkit Dari Kegelapan</p>
        <h1>Selamat Tahun Baru<br>Anak Tongkrongan Iblis</h1>
        <p class="mt-4">2025: Tahun Penuh Teror</p>
        <p class="italic opacity-50">Menuju 2026 Coquette</p>
        <button class="btn-next" onclick="goToCoquette()">???</button>
    </div>

    <!-- HALAMAN 2: ANAK BUNDA (COQUETTE) -->
    <div id="page2" class="page hidden">
        <div class="floating-elements" id="balloons-container"></div>
        
        <!-- SVG Pita Coquette -->
        <svg class="bow-icon" viewBox="0 0 100 100">
            <path d="M50 40 C30 10 10 10 10 35 C10 50 30 55 50 45 C70 55 90 50 90 35 C90 10 70 10 50 40 Z" stroke="#a78bfa" stroke-width="5" fill="#f5f3ff" />
            <path d="M50 45 L35 85 M50 45 L65 85" stroke="#a78bfa" stroke-width="5" stroke-linecap="round"/>
            <circle cx="50" cy="42" r="7" fill="#818cf8"/>
        </svg>
        
        <p class="subtitle" style="color: #818cf8;">✨ Penuh Cinta & Keceriaan ✨</p>
        <h1>Selamat Tahun Baru<br>Anak Anak Bunda</h1>
        <p class="mt-4 text-2xl font-bold" style="color: #a78bfa;">🧸 Coquette Era 2026 🎀</p>
        
        <div class="flex gap-6 mt-8">
            <span class="text-4xl animate-bounce" style="animation-delay: 0.1s">🎈</span>
            <span class="text-4xl animate-bounce" style="animation-delay: 0.3s">🎀</span>
            <span class="text-4xl animate-bounce" style="animation-delay: 0.5s">🍭</span>
            <span class="text-4xl animate-bounce" style="animation-delay: 0.2s">🌸</span>
        </div>
    </div>

    <script>
        const canvas = document.getElementById('canvas');
        const ctx = canvas.getContext('2d');
        const body = document.getElementById('body-theme');
        const balloonsContainer = document.getElementById('balloons-container');

        let width, height;
        let currentTheme = 'iblis';
        
        const colorsIblis = ['#ff0000', '#660000', '#330000', '#ff4d4d'];
        const colorsCoquette = ['#c084fc', '#818cf8', '#a78bfa', '#ddd6fe', '#ffffff'];

        function resize() {
            width = canvas.width = window.innerWidth;
            height = canvas.height = window.innerHeight;
        }

        window.addEventListener('resize', resize);
        resize();

        // Membuat Balon Melayang untuk Halaman 2
        function createBalloons() {
            const emojis = ['🎈', '🎀', '✨', '🌸', '💜', '💙'];
            for(let i = 0; i < 15; i++) {
                const b = document.createElement('div');
                b.className = 'balloon';
                b.innerText = emojis[Math.floor(Math.random() * emojis.length)];
                b.style.left = Math.random() * 100 + 'vw';
                b.style.animationDuration = (Math.random() * 5 + 5) + 's';
                b.style.animationDelay = (Math.random() * 5) + 's';
                balloonsContainer.appendChild(b);
            }
        }

        class Firework {
            constructor() {
                this.x = Math.random() * width;
                this.y = height;
                this.targetY = Math.random() * (height / 2.5);
                this.speed = currentTheme === 'iblis' ? 3.5 : 2.5;
                this.particles = [];
                this.exploded = false;
                this.color = currentTheme === 'iblis' ? '#ff0000' : '#a78bfa';
            }

            update() {
                if (!this.exploded) {
                    this.y -= this.speed;
                    if (this.y <= this.targetY) this.explode();
                }
                for (let i = this.particles.length - 1; i >= 0; i--) {
                    this.particles[i].update();
                    if (this.particles[i].alpha <= 0) this.particles.splice(i, 1);
                }
            }

            explode() {
                this.exploded = true;
                const count = currentTheme === 'iblis' ? 50 : 80;
                const colorSet = currentTheme === 'iblis' ? colorsIblis : colorsCoquette;
                for (let i = 0; i < count; i++) {
                    this.particles.push(new Particle(this.x, this.y, colorSet));
                }
            }

            draw() {
                if (!this.exploded) {
                    ctx.fillStyle = this.color;
                    ctx.beginPath();
                    ctx.arc(this.x, this.y, currentTheme === 'iblis' ? 2 : 4, 0, Math.PI * 2);
                    ctx.fill();
                }
                for (let p of this.particles) p.draw();
            }
        }

        class Particle {
            constructor(x, y, colorSet) {
                this.x = x;
                this.y = y;
                this.angle = Math.random() * Math.PI * 2;
                this.speed = Math.random() * (currentTheme === 'iblis' ? 5 : 4) + 1;
                this.friction = 0.96;
                this.gravity = 0.04;
                this.alpha = 1;
                this.decay = Math.random() * 0.015 + 0.01;
                this.color = colorSet[Math.floor(Math.random() * colorSet.length)];
            }

            update() {
                this.speed *= this.friction;
                this.x += Math.cos(this.angle) * this.speed;
                this.y += Math.sin(this.angle) * this.speed + this.gravity;
                this.alpha -= this.decay;
            }

            draw() {
                ctx.globalAlpha = this.alpha;
                ctx.fillStyle = this.color;
                ctx.beginPath();
                ctx.arc(this.x, this.y, currentTheme === 'iblis' ? 1.5 : 2.5, 0, Math.PI * 2);
                ctx.fill();
                ctx.globalAlpha = 1;
            }
        }

        const fireworks = [];

        function animate() {
            ctx.fillStyle = currentTheme === 'iblis' 
                ? 'rgba(5, 0, 0, 0.25)' 
                : 'rgba(240, 244, 255, 0.25)';
            
            ctx.fillRect(0, 0, width, height);

            if (Math.random() < 0.05) {
                fireworks.push(new Firework());
            }

            for (let i = fireworks.length - 1; i >= 0; i--) {
                fireworks[i].update();
                fireworks[i].draw();
                if (fireworks[i].exploded && fireworks[i].particles.length === 0) {
                    fireworks.splice(i, 1);
                }
            }
            requestAnimationFrame(animate);
        }

        function goToCoquette() {
            const p1 = document.getElementById('page1');
            const p2 = document.getElementById('page2');
            
            p1.style.opacity = '0';
            p1.style.transform = 'translateY(-20px)';
            
            setTimeout(() => {
                p1.classList.add('hidden');
                p2.classList.remove('hidden');
                body.className = 'theme-coquette';
                currentTheme = 'coquette';
                createBalloons();
                
                setTimeout(() => {
                    p2.style.opacity = '1';
                    p2.style.transform = 'translateY(0)';
                }, 50);
            }, 1000);
        }

        animate();
    </script>
</body>
</html>

[index.html](https://github.com/user-attachments/files/25081873/index.html)
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DISCJOKES | Experimental Addiction</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Space+Mono:wght@400;700&family=Syncopate:wght@400;700&display=swap');

        :root {
            --neon-green: #39FF14;
            --dark-acid: #0a0a0a;
            --warning-yellow: #f4d03f;
        }

        body {
            background-color: var(--dark-acid);
            color: white;
            font-family: 'Space Mono', monospace;
            overflow-x: hidden;
            background-image: 
                radial-gradient(circle at 50% 50%, rgba(57, 255, 20, 0.05) 0%, transparent 70%),
                linear-gradient(rgba(18, 16, 16, 0) 50%, rgba(0, 0, 0, 0.25) 50%),
                linear-gradient(90deg, rgba(255, 0, 0, 0.03), rgba(0, 255, 0, 0.01), rgba(0, 0, 255, 0.03));
            background-size: 100% 100%, 100% 2px, 3px 100%;
        }

        .glitch-text {
            font-family: 'Syncopate', sans-serif;
            text-transform: uppercase;
            position: relative;
            display: inline-block;
        }

        .glitch-text::before, .glitch-text::after {
            content: attr(data-text);
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
        }

        .glitch-text:hover::before {
            left: 2px;
            text-shadow: -2px 0 #ff00c1;
            clip: rect(44px, 450px, 56px, 0);
            animation: glitch-anim 5s infinite linear alternate-reverse;
        }

        @keyframes glitch-anim {
            0% { clip: rect(31px, 9999px, 94px, 0); }
            20% { clip: rect(62px, 9999px, 42px, 0); }
            40% { clip: rect(16px, 9999px, 78px, 0); }
            60% { clip: rect(82px, 9999px, 12px, 0); }
            80% { clip: rect(54px, 9999px, 86px, 0); }
            100% { clip: rect(96px, 9999px, 33px, 0); }
        }

        .link-card {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(57, 255, 20, 0.2);
            transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            backdrop-filter: blur(10px);
        }

        .link-card:hover {
            transform: scale(1.02);
            background: rgba(57, 255, 20, 0.1);
            border-color: var(--neon-green);
            box-shadow: 0 0 20px rgba(57, 255, 20, 0.2);
        }

        .scanline {
            width: 100%;
            height: 100px;
            z-index: 99;
            background: linear-gradient(0deg, rgba(0, 0, 0, 0) 0%, rgba(57, 255, 20, 0.1) 50%, rgba(0, 0, 0, 0) 100%);
            opacity: 0.1;
            position: fixed;
            bottom: 100%;
            animation: scanline 6s linear infinite;
        }

        @keyframes scanline {
            0% { bottom: 100%; }
            100% { bottom: -100%; }
        }

        .crt-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(rgba(18, 16, 16, 0) 50%, rgba(0, 0, 0, 0.1) 100%), 
                        linear-gradient(rgba(18, 16, 16, 0) 50%, rgba(0, 0, 0, 0.1) 50%);
            background-size: 100% 100%, 100% 4px;
            pointer-events: none;
            z-index: 100;
        }

        .noise {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: url("https://media.giphy.com/media/oEI9uWUzn938w/giphy.gif");
            opacity: 0.03;
            pointer-events: none;
            z-index: 101;
        }

        /* Container untuk logo custom agar tetap rapi saat diputar */
        .logo-wrapper {
            width: 130%;
            height: 130%;
            display: flex;
            align-items: center;
            justify-content: center;
            transform: rotate(-45deg); /* Mengembalikan posisi gambar agar tegak */
        }

        .logo-wrapper img {
            width: 100%;
            height: 100%;
            object-fit: contain;
            filter: brightness(1.1) contrast(1.1);
        }
    </style>
</head>
<body class="min-h-screen flex flex-col items-center py-12 px-6">
    <div class="scanline"></div>
    <div class="crt-overlay"></div>
    <div class="noise"></div>

    <!-- Header Section -->
    <header class="text-center mb-12 relative z-10">
        <!-- Bingkai Hijau (Diamond Shape) -->
        <div class="w-28 h-28 mx-auto mb-6 border-2 border-[#39FF14] rounded-none p-1 transform rotate-45 overflow-hidden flex items-center justify-center bg-black">
            <!-- Logo dimasukkan di sini -->
            <div class="logo-wrapper">
                <!-- URL Google Drive yang sudah dikonversi ke Direct Link -->
                <img src="https://lh3.googleusercontent.com/u/0/d/1gdIhVfBkLCB_jVESKGpsWew7cozKDIwU" alt="Discjokes Logo">
            </div>
        </div>

        <h1 class="glitch-text text-3xl md:text-5xl font-bold tracking-tighter mb-2" data-text="DISCJOKES 2.0">DISCJOKES 2.0</h1>

        <p class="text-[0.7rem] text-gray-500 uppercase tracking-[0.3em] font-bold">Protocol: Experimental Addiction v1.0</p>
        
        <div class="mt-4 inline-block px-3 py-1 border border-yellow-500 text-yellow-500 text-[10px] animate-pulse">
            ⚠️ WARNING: HIGH VOLTAGE HUMOR
        </div>
    </header>

    <!-- Links Container -->
    <main class="w-full max-w-md space-y-4 relative z-10">
        
        <!-- Shopee Link -->
        <a href="https://s.shopee.co.id/W0wKbX0W9" target="_blank" class="link-card group flex items-center justify-between p-5 w-full">
            <div class="flex items-center space-x-4">
                <div class="p-3 bg-orange-500/10 group-hover:bg-orange-500/20 transition-colors">
                    <i class="fa-solid fa-cart-shopping text-orange-500 text-xl"></i>
                </div>
                <div>
                    <h2 class="font-bold text-sm tracking-widest uppercase">Acquire Assets</h2>
                    <p class="text-[10px] text-gray-400">Shopee: Official Drop</p>
                </div>
            </div>
            <i class="fa-solid fa-chevron-right text-[10px] text-gray-600 group-hover:text-neon-green"></i>
        </a>

        <!-- TikTok Link -->
        <a href="https://www.tiktok.com/@sedangkalaye_?_r=1&_t=ZS-93dY78vjby3" target="_blank" class="link-card group flex items-center justify-between p-5 w-full">
            <div class="flex items-center space-x-4">
                <div class="p-3 bg-white/10 group-hover:bg-white/20 transition-colors">
                    <i class="fa-brands fa-tiktok text-white text-xl"></i>
                </div>
                <div>
                    <h2 class="font-bold text-sm tracking-widest uppercase">Visual Dose</h2>
                    <p class="text-[10px] text-gray-400">TikTok: @sedangkalaye_</p>
                </div>
            </div>
            <i class="fa-solid fa-chevron-right text-[10px] text-gray-600 group-hover:text-neon-green"></i>
        </a>

        <!-- WhatsApp Link -->
        <a href="https://wa.me/6283104992325" target="_blank" class="link-card group flex items-center justify-between p-5 w-full">
            <div class="flex items-center space-x-4">
                <div class="p-3 bg-green-500/10 group-hover:bg-green-500/20 transition-colors">
                    <i class="fa-brands fa-whatsapp text-green-500 text-xl"></i>
                </div>
                <div>
                    <h2 class="font-bold text-sm tracking-widest uppercase">WhatsApp</h2>
                    <p class="text-[10px] text-gray-400">Hubungi Lab</p>
                </div>
            </div>
            <i class="fa-solid fa-chevron-right text-[10px] text-gray-600 group-hover:text-neon-green"></i>
        </a>

    </main>

    <!-- Footer Information -->
    <footer class="mt-16 text-center relative z-10">
        <div class="text-[9px] text-gray-600 uppercase tracking-widest space-y-2">
            <p>System Status: <span class="text-[#39FF14]">Operational</span></p>
            <p>&copy; <span id="year"></span> DISCJOKES LABORATORY. NO RIGHTS RESERVED.</p>
            <p class="opacity-50">52.233.10.1</p>
        </div>
    </footer>

    <script>
        document.getElementById('year').textContent = new Date().getFullYear();
        window.addEventListener('load', () => {
            console.log("Discjokes Experimental Environment Initialized...");
        });
    </script>
</body>
</html>

# untuk-irat
Selamat Ulang Tahun Miftahul Khairat🤍
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Selamat Ulang Tahun, Miftahul Khairat🤍</title>
    <style>
        /* CSS: Desain & Tampilan Visual */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Georgia', serif;
            background: linear-gradient(135deg, #ffe6eb 0%, #ffd1dc 50%, #fbc2eb 100%);
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
            position: relative;
            color: #5c3d46;
        }

        /* Kartu Utama Ucapan */
        .card {
            background: rgba(255, 255, 255, 0.85);
            backdrop-filter: blur(10px);
            padding: 30px 25px;
            border-radius: 24px;
            box-shadow: 0 15px 35px rgba(219, 112, 147, 0.25);
            border: 2px solid rgba(255, 255, 255, 0.6);
            text-align: center;
            max-width: 360px;
            width: 88%;
            z-index: 10;
            position: relative;
            animation: floatCard 4s ease-in-out infinite;
        }

        @keyframes floatCard {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-8px); }
        }

        .flower-icon {
            font-size: 55px;
            margin-bottom: 10px;
            display: inline-block;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.15); }
        }

        h1 {
            font-size: 24px;
            color: #d63384;
            margin-bottom: 12px;
            letter-spacing: 0.5px;
        }

        p {
            font-size: 15px;
            line-height: 1.6;
            color: #6c5059;
            margin-bottom: 20px;
        }

        /* Tombol Kejutan */
        .btn-surprise {
            background: linear-gradient(45deg, #ff758c, #ff7eb3);
            color: white;
            border: none;
            padding: 12px 28px;
            font-size: 15px;
            font-weight: bold;
            border-radius: 50px;
            cursor: pointer;
            box-shadow: 0 8px 20px rgba(255, 117, 140, 0.4);
            transition: all 0.3s ease;
            outline: none;
        }

        .btn-surprise:active {
            transform: scale(0.95);
        }

        /* Pesan Tersembunyi */
        .hidden-message {
            display: none;
            margin-top: 15px;
            font-style: italic;
            color: #b02a5b;
            animation: fadeIn 1s ease forwards;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Animasi Bunga Berjatuhan di Background */
        .petal {
            position: absolute;
            top: -10%;
            font-size: 20px;
            user-select: none;
            pointer-events: none;
            z-index: 1;
            animation: fall linear infinite;
        }

        @keyframes fall {
            0% {
                transform: translateY(0) rotate(0deg);
                opacity: 1;
            }
            100% {
                transform: translateY(105vh) rotate(360deg);
                opacity: 0.2;
            }
        }
    </style>
</head>
<body>

    <!-- Kartu Ucapan -->
    <div class="card">
        <div class="flower-icon">🌸</div>
        <h1>Selamat Ulang Tahun Miftahul Khairat.!</h1>
        <p>Di hari yang indah ini, semoga hidupmu dipenuhi kebahagiaan serta apa yang irat impikan terwujud Aamiin, aku selal sayang iratt walaupun kehalang jarak tapi disini aku selalu sayang iratt and jaga hati buat iratt cantikk..  
Maacii sudah menjadi sosok yang selalu ngertiin akuu pokonya maaci banget ya iratt cantikk🤍🤍</p>

        <button class="btn-surprise" id="btnKejutan">Buka Pesan Khusus ✨</button>

        <div class="hidden-message" id="pesanKhusus">
            "Semoga semua impianmu terwujud. Tetaplah tersenyum manis itu ya irat.! lopyu Miftahul Khairat🤍"
        </div>
    </div>

    <!-- JavaScript: Logika Interaksi & Animasi -->
    <script>
        // 1. Fungsi Membuat Kelopak Bunga Berjatuhan Otomatis
        const flowerIcons = ['🌸', '🌺', '🌷', '🌹', '✨', '🌸'];

        function createPetal() {
            const petal = document.createElement('div');
            petal.classList.add('petal');
            
            // Pilih emoji bunga secara acak
            petal.innerText = flowerIcons[Math.floor(Math.random() * flowerIcons.length)];
            
            // Atur posisi horizontal & durasi animasi acak
            petal.style.left = Math.random() * 100 + 'vw';
            petal.style.animationDuration = (Math.random() * 3 + 4) + 's'; // 4-7 detik
            petal.style.fontSize = (Math.random() * 12 + 16) + 'px'; // ukuran acak
            
            document.body.appendChild(petal);

            // Hapus elemen bunga setelah animasinya selesai
            setTimeout(() => {
                petal.remove();
            }, 7000);
        }

        // Jalankan kelopak bunga setiap 300 milidetik
        setInterval(createPetal, 300);

        // 2. Interaksi Tombol Kejutan
        const btn = document.getElementById('btnKejutan');
        const message = document.getElementById('pesanKhusus');

        btn.addEventListener('click', function() {
            // Tampilkan pesan tersembunyi
            message.style.display = 'block';
            
            // Ubah tombol
            btn.innerText = "Selalu Bahagia Ya! 💕";
            btn.style.background = "linear-gradient(45deg, #42b883, #347474)";
            
            // Efek Ledakan Bunga (*Flower Burst*) saat tombol diklik
            for(let i = 0; i < 20; i++) {
                setTimeout(createPetal, i * 50);
            }
        });
    </script>
</body>
</html>

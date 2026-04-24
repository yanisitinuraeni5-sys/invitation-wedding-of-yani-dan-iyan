<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Undangan Digital - Iyan & Yani</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Poppins:wght@300;400;600&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            overflow-x: hidden;
            position: relative;
        }
        
        body::before {
            content: '';
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><defs><radialGradient id="a" cx="50%" cy="50%"><stop offset="0%" stop-color="%23ffffff" stop-opacity="0.1"/><stop offset="100%" stop-color="%23ffffff" stop-opacity="0"/></radialGradient></defs><circle cx="20" cy="20" r="1" fill="url(%23a)"><animate attributeName="r" values="1;2;1" dur="3s" repeatCount="indefinite"/><animate attributeName="opacity" values="1;0.5;1" dur="3s" repeatCount="indefinite"/></circle><circle cx="80" cy="80" r="1.5" fill="url(%23a)"><animate attributeName="r" values="1.5;2.5;1.5" dur="4s" repeatCount="indefinite"/><animate attributeName="opacity" values="1;0.3;1" dur="4s" repeatCount="indefinite"/></circle><circle cx="50" cy="10" r="0.8" fill="url(%23a)"><animate attributeName="r" values="0.8;1.8;0.8" dur="2.5s" repeatCount="indefinite"/><animate attributeName="opacity" values="1;0.4;1" dur="2.5s" repeatCount="indefinite"/></circle></svg>') repeat;
            z-index: -1;
            animation: float 20s ease-in-out infinite;
        }
        
        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(180deg); }
        }
        
        .container {
            max-width: 400px;
            margin: 0 auto;
            padding: 20px;
            position: relative;
            z-index: 10;
        }
        
        .card {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(20px);
            border-radius: 30px;
            padding: 40px 30px;
            box-shadow: 0 25px 50px rgba(0,0,0,0.2);
            text-align: center;
            position: relative;
            overflow: hidden;
        }
        
        .card::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(45deg, transparent, rgba(255,255,255,0.3), transparent);
            transform: rotate(45deg);
            animation: shine 3s infinite;
        }
        
        @keyframes shine {
            0% { transform: translateX(-100%) translateY(-100%) rotate(45deg); }
            100% { transform: translateX(100%) translateY(100%) rotate(45deg); }
        }
        
        .header {
            margin-bottom: 30px;
        }
        
        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 2.5em;
            font-weight: 700;
            background: linear-gradient(135deg, #667eea, #764ba2);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            margin-bottom: 10px;
            text-shadow: 0 4px 20px rgba(102, 126, 234, 0.3);
        }
        
        .date {
            font-size: 1.1em;
            color: #666;
            font-weight: 300;
            letter-spacing: 2px;
        }
        
        .couple {
            margin: 40px 0;
        }
        
        .name {
            font-family: 'Playfair Display', serif;
            font-size: 2.2em;
            font-weight: 700;
            margin: 20px 0;
            background: linear-gradient(135deg, #ff6b6b, #feca57);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        
        .groom, .bride {
            font-size: 1.3em;
            margin: 15px 0;
            opacity: 0.9;
        }
        
        .groom { color: #667eea; }
        .bride { color: #764ba2; }
        
        .events {
            background: linear-gradient(135deg, rgba(102, 126, 234, 0.1), rgba(118, 75, 162, 0.1));
            border-radius: 20px;
            padding: 25px;
            margin: 30px 0;
        }
        
        .event-item {
            margin: 20px 0;
        }
        
        .event-title {
            font-family: 'Playfair Display', serif;
            font-size: 1.4em;
            color: #333;
            margin-bottom: 10px;
        }
        
        .event-date {
            font-size: 1.1em;
            font-weight: 600;
            color: #667eea;
            margin-bottom: 5px;
        }
        
        .event-time {
            color: #764ba2;
            font-weight: 500;
        }
        
        .location {
            background: rgba(255,255,255,0.7);
            border-radius: 15px;
            padding: 20px;
            margin: 20px 0;
        }
        
        .location h3 {
            color: #333;
            margin-bottom: 10px;
            font-family: 'Playfair Display', serif;
        }
        
        #map {
            width: 100%;
            height: 200px;
            border-radius: 15px;
            margin-top: 10px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }
        
        .countdown {
            background: linear-gradient(135deg, #ff6b6b, #feca57);
            border-radius: 20px;
            padding: 25px;
            margin: 30px 0;
            color: white;
            box-shadow: 0 15px 35px rgba(255,107,107,0.4);
        }
        
        .countdown h3 {
            font-family: 'Playfair Display', serif;
            font-size: 1.3em;
            margin-bottom: 20px;
        }
        
        .countdown-timer {
            display: flex;
            justify-content: space-around;
            font-size: 1.5em;
            font-weight: 600;
            text-shadow: 0 2px 10px rgba(0,0,0,0.3);
        }
        
        .time-unit {
            text-align: center;
        }
        
        .time-num {
            display: block;
            font-size: 2em;
            font-weight: 700;
            line-height: 1;
        }
        
        .time-label {
            font-size: 0.8em;
            margin-top: 5px;
            opacity: 0.9;
        }
        
        .prayer {
            font-style: italic;
            color: #666;
            font-size: 1em;
            line-height: 1.6;
            margin-top: 30px;
            padding: 20px;
            background: rgba(255,255,255,0.5);
            border-radius: 15px;
            border-left: 4px solid #667eea;
        }
        
        .love-line {
            font-family: 'Playfair Display', serif;
            font-size: 1.5em;
            color: #ff6b6b;
            margin: 20px 0;
            animation: heartbeat 2s ease-in-out infinite;
        }
        
        @keyframes heartbeat {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }
        
        @media (max-width: 480px) {
            .container { padding: 10px; }
            .card { padding: 30px 20px; }
            .logo { font-size: 2em; }
            .name { font-size: 1.8em; }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="card">
            <div class="header">
                <div class="logo">💕</div>
                <div class="date">2026</div>
            </div>
            
            <div class="love-line">Kami Mengundang Anda</div>
            
            <div class="couple">
                <div class="groom name">Iyan Harfin</div>
                <div style="font-size: 1.2em; color: #666; margin: 10px 0;">&</div>
                <div class="bride name">Yani Siti Nuraeni</div>
            </div>
            
            <div class="events">
                <div class="event-item">
                    <div class="event-title">Akad Nikah</div>
                    <div class="event-date">Minggu, 3 Juni 2026</div>
                    <div class="event-time">Pukul 08.00 WIB</div>
                </div>
                <div class="event-item">
                    <div class="event-title">Resepsi</div>
                    <div class="event-date">Minggu, 10 Juni 2026</div>
                    <div class="event-time">Pukul 10.00 WIB</div>
                </div>
            </div>
            
            <div class="location">
                <h3>📍 Gedung Wiguna</h3>
                <p>Jalur Sukaraja, Sukabumi</p>
                <div id="map"></div>
            </div>
            
            <div class="countdown" id="countdown">
                <h3>⏳ Countdown Akad Nikah</h3>
                <div class="countdown-timer">
                    <div class="time-unit">
                        <span class="time-num" id="days">00</span>
                        <span class="time-label">Hari</span>
                    </div>
                    <div class="time-unit">
                        <span class="time-num" id="hours">00</span>
                        <span class="time-label">Jam</span>
                    </div>
                    <div class="time-unit">
                        <span class="time-num" id="minutes">00</span>
                        <span class="time-label">Menit</span>
                    </div>
                    <div class="time-unit">
                        <span class="time-num" id="seconds">00</span>
                        <span class="time-label">Detik</span>
                    </div>
                </div>
            </div>
            
            <div class="prayer">
                "Semoga Allah SWT meridhai, memberkahi dan mengabulkan segala keinginan kalian berdua. 
                Diberkahi hingga menjadi keluarga samawa, 
                penuh dengan kebahagiaan, kecukupan rezeki dan keturunan yang sholeh-sholehah."
            </div>
        </div>
    </div>

    <script>
        // Countdown Timer untuk Akad Nikah (3 Juni 2026, 08:00 WIB)
        function updateCountdown() {
            const akadDate = new Date('2026-06-03T08:00:00+07:00').getTime();
            const now = new Date().getTime();
            const distance = akadDate - now;

            if (distance > 0) {
                const days = Math.floor(distance / (1000 * 60 * 60 * 24));
                const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
                const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
                const seconds = Math.floor((distance % (1000 * 60)) / 1000);

                document.getElementById('days').textContent = days.toString().padStart(2, '0');
                document.getElementById('hours').textContent = hours.toString().padStart(2, '0');
                document.getElementById('minutes').textContent = minutes.toString().padStart(2, '0');
                document.getElementById('seconds').textContent = seconds.toString().padStart(2, '0');
            } else {
                document.getElementById('countdown').innerHTML = '<h3>🎉 Akad Nikah Telah Dilaksanakan!</h3>';
            }
        }

        // Update countdown setiap detik
        setInterval(updateCountdown, 1000);
        updateCountdown();

        // Peta Lokasi (Google Maps Embed untuk Gedung Wiguna, Jalur Sukaraja, Sukabumi)
        // Koordinat aproksimasi: -6.95, 106.92 (sesuaikan jika ada lokasi tepat)
        const mapScript = document.createElement('script');
        mapScript.src = 'https://embed-responsive-maps.googleapis.com/maps/api/js?key=AIzaSyD-9tSrke72PouQMnMX-a7eZSW0jkFMBWY&callback=initMap&v=weekly';
        mapScript.async = true;
        document.head.appendChild(mapScript);

        function initMap() {
            const location = { lat: -6.9500, lng: 106.9200 }; // Koordinat aproksimasi Gedung Wiguna, Sukaraja, Sukabumi
            const map = new google.maps.Map(document.getElementById('map'), {
                zoom: 16,
                center: location,
                styles: [
                    { featureType: 'water', elementType: 'geometry', stylers: [{ color: '#e9e9e9' }, { lightness: 17 }] },
                    { featureType: 'landscape', elementType: 'geometry', stylers: [{ color: '#f5f5f5' }, { lightness: 20 }] }
                ]
            });
            new google.maps.Marker({
                position: location,
                map: map,
                title: 'Gedung Wiguna, Jalur Sukaraja, Sukabumi'
            });
        }

        // Fallback jika Google Maps API key tidak tersedia (komentar ini untuk demo)
        // Ganti dengan iframe embed jika diperlukan:
        // document.getElementById('map').innerHTML = '<iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3964.862!2d106.9200!3d-6.9500!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zNsKwNTcnMDAuMCJTIDEwNsKwNTUnMTIuMCJF!5e0!3m2!1sid!2sid!4v1690000000000" width="100%" height="200" style="border:0;" allowfullscreen="" loading="lazy"></iframe>';
    </script>
</body>
</html>

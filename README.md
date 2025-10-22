# struktur-atom
This is my personal project. I’m not too worried about mistakes—feel free to fix issues or develop it further yourself.
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Struktur Atom: Penjelasan Lengkap</title>
    <style>
        body {
            font-family: 'Arial', sans-serif;
            margin: 20px;
            line-height: 1.6;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: #fff;
            animation: backgroundShift 10s ease-in-out infinite alternate;
        }
        @keyframes backgroundShift {
            0% { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); }
            100% { background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%); }
        }
        h1, h2 {
            color: #ffeb3b;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }
        .section {
            margin-bottom: 20px;
            background: rgba(255, 255, 255, 0.1);
            padding: 15px;
            border-radius: 10px;
            backdrop-filter: blur(10px);
        }
        .atom-diagram {
            text-align: center;
            margin: 20px 0;
            position: relative;
        }
        .nucleus {
            background: radial-gradient(circle, #ff6b6b, #ee5a24);
            border: 3px solid #fff;
            border-radius: 50%;
            width: 120px;
            height: 120px;
            display: inline-block;
            text-align: center;
            vertical-align: middle;
            box-shadow: 0 0 20px rgba(255, 107, 107, 0.8);
            animation: pulse 2s infinite;
        }
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }
        .electron {
            background: radial-gradient(circle, #4ecdc4, #44a08d);
            border: 3px solid #fff;
            border-radius: 50%;
            width: 60px;
            height: 60px;
            display: inline-block;
            text-align: center;
            vertical-align: middle;
            box-shadow: 0 0 15px rgba(78, 205, 196, 0.8);
            position: absolute;
            top: 50%;
            left: 50%;
            transform-origin: -60px 0;
            animation: orbit 4s linear infinite;
        }
        @keyframes orbit {
            0% { transform: rotate(0deg) translateX(-60px) rotate(0deg); }
            100% { transform: rotate(360deg) translateX(-60px) rotate(-360deg); }
        }
        table {
            width: 100%;
            border-collapse: collapse;
            background: rgba(255, 255, 255, 0.9);
            color: #333;
            border-radius: 10px;
            overflow: hidden;
        }
        th, td {
            border: 1px solid #ddd;
            padding: 12px;
            text-align: left;
        }
        th {
            background: linear-gradient(45deg, #ff9a9e, #fecfef);
            color: #fff;
        }
        tr:hover {
            background: rgba(255, 154, 158, 0.2);
            transition: background 0.3s;
        }
        footer {
            text-align: center;
            margin-top: 20px;
            color: #ffeb3b;
        }
        ul li {
            margin-bottom: 10px;
        }
        .section:hover {
            transform: scale(1.02);
            transition: transform 0.3s;
        }
    </style>
</head>
<body>
    <h1>Struktur Atom: Penjelasan Lengkap</h1>
    <p>Atom adalah unit dasar materi. Struktur atom terdiri dari komponen utama seperti proton, neutron, dan elektron. Di bawah ini, kami jelaskan penyusun atom, teori-teori penting, dan mapping visual sederhana dengan animasi menarik.</p>

    <div class="section">
        <h2>Penyusun Atom</h2>
        <p>Atom terdiri dari tiga partikel dasar:</p>
        <ul>
            <li><strong>Proton:</strong> Partikel bermuatan positif (+1), terletak di inti atom. Jumlah proton menentukan nomor atom unsur.</li>
            <li><strong>Neutron:</strong> Partikel netral (tidak bermuatan), juga terletak di inti. Jumlah neutron menentukan isotop unsur.</li>
            <li><strong>Elektron:</strong> Partikel bermuatan negatif (-1), mengorbit di sekitar inti dalam kulit-kulit energi.</li>
        </ul>
        <p>Inti atom (nukleus) berisi proton dan neutron, sedangkan elektron bergerak di sekitarnya.</p>
    </div>

    <div class="section">
        <h2>Teori-Teori Struktur Atom</h2>
        <p>Berikut adalah teori-teori utama yang menjelaskan struktur atom:</p>
        <table>
            <tr>
                <th>Teori</th>
                <th>Penemu</th>
                <th>Penjelasan Singkat</th>
            </tr>
            <tr>
                <td>Model Atom Dalton</td>
                <td>John Dalton (1803)</td>
                <td>Atom adalah bola padat yang tidak dapat dibagi, seperti bola billyard. Tidak menjelaskan struktur internal.</td>
            </tr>
            <tr>
                <td>Model Atom Thomson (Kue Kismis)</td>
                <td>J.J. Thomson (1897)</td>
                <td>Atom seperti bola positif dengan elektron tersebar di dalamnya, mirip kue kismis.</td>
            </tr>
            <tr>
                <td>Model Atom Rutherford</td>
                <td>Ernest Rutherford (1911)</td>
                <td>Inti atom kecil dan bermuatan positif, dengan elektron mengorbit di sekitarnya. Ditemukan melalui eksperimen hamburan sinar alfa.</td>
            </tr>
            <tr>
                <td>Model Atom Bohr</td>
                <td>Niels Bohr (1913)</td>
                <td>Elektron mengorbit dalam kulit energi tertentu, mirip planet mengorbit matahari. Menjelaskan spektrum atom hidrogen.</td>
            </tr>
            <tr>
                <td>Model Mekanika Kuantum (Orbital)</td>
                <td>Erwin Schrödinger (1926)</td>
                <td>Elektron berada dalam orbital probabilitas, bukan orbit tetap. Lebih akurat untuk atom kompleks.</td>
            </tr>
        </table>
    </div>

    <div class="section">
        <h2>Mapping Visual Struktur Atom</h2>
        <p>Berikut adalah representasi sederhana struktur atom (contoh: atom hidrogen dengan 1 proton, 0 neutron, 1 elektron) dengan animasi orbit:</p>
        <div class="atom-diagram">
            <div class="nucleus">
                <strong>Inti (Nukleus)</strong><br>
                Proton: 1<br>
                Neutron: 0
            </div>
            <div class="electron">
                <strong>Elektron</strong><br>
                Mengorbit di kulit 
            </div>
        </div>
        <p><em>Catatan: Ini adalah diagram sederhana dengan animasi. Elektron berputar mengelilingi inti untuk menunjukkan orbit. Dalam kenyataan, elektron bergerak dalam orbital probabilitas.</em></p>
    </div>

    <div class="section">
        <h2>Contoh dan Aplikasi</h2>
        <p>Struktur atom penting dalam kimia dan fisika. Misalnya, tabel periodik didasarkan pada jumlah proton. Teori ini digunakan dalam teknologi seperti reaktor nuklir dan spektroskopi.</p>
    </div>

    <footer>
        <p>Sumber: Pengetahuan umum fisika dan kimia. Untuk detail lebih lanjut, konsultasikan buku atau sumber ilmiah.</p>
    </footer>
</body>
</html>

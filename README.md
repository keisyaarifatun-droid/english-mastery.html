<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>English Mastery - Belajar Bahasa Inggris dari Nol</title>
    <style>
        :root {
            --primary: #4361ee;
            --secondary: #3a0ca3;
            --accent: #4cc9f0;
            --light: #f8f9fa;
            --dark: #212529;
            --success: #4bb543;
            --warning: #ffcc00;
            --danger: #dc3545;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f5f7fb;
            color: var(--dark);
            line-height: 1.6;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        header {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            padding: 1rem 0;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .logo h1 {
            font-size: 1.5rem;
            font-weight: 700;
        }
        
        .logo-icon {
            font-size: 1.8rem;
        }
        
        nav ul {
            display: flex;
            list-style: none;
            gap: 20px;
        }
        
        nav a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            padding: 5px 10px;
            border-radius: 4px;
            transition: background 0.3s;
        }
        
        nav a:hover, nav a.active {
            background: rgba(255, 255, 255, 0.2);
        }
        
        .user-actions {
            display: flex;
            gap: 10px;
        }
        
        .btn {
            padding: 8px 16px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s;
        }
        
        .btn-primary {
            background-color: var(--accent);
            color: white;
        }
        
        .btn-outline {
            background-color: transparent;
            color: white;
            border: 1px solid white;
        }
        
        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
        }
        
        .hero {
            padding: 4rem 0;
            text-align: center;
            background: linear-gradient(135deg, #f5f7fb 0%, #e4edf5 100%);
        }
        
        .hero h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
            color: var(--secondary);
        }
        
        .hero p {
            font-size: 1.2rem;
            max-width: 700px;
            margin: 0 auto 2rem;
            color: #555;
        }
        
        .level-indicator {
            display: flex;
            justify-content: center;
            margin: 2rem 0;
            gap: 10px;
        }
        
        .level {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            background-color: #e0e0e0;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .level.active {
            background-color: var(--primary);
            color: white;
            transform: scale(1.1);
        }
        
        .level.completed {
            background-color: var(--success);
            color: white;
        }
        
        .main-content {
            display: flex;
            gap: 30px;
            padding: 2rem 0;
        }
        
        .sidebar {
            flex: 1;
            background: white;
            border-radius: 10px;
            padding: 20px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
        }
        
        .content {
            flex: 3;
            background: white;
            border-radius: 10px;
            padding: 30px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
        }
        
        .module-list {
            list-style: none;
        }
        
        .module-item {
            padding: 15px;
            border-bottom: 1px solid #eee;
            cursor: pointer;
            transition: background 0.3s;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .module-item:hover {
            background: #f5f7fb;
        }
        
        .module-item.active {
            background: #eef5ff;
            border-left: 4px solid var(--primary);
        }
        
        .module-icon {
            width: 30px;
            height: 30px;
            border-radius: 50%;
            background: #e0e0e0;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
        }
        
        .module-item.active .module-icon {
            background: var(--primary);
            color: white;
        }
        
        .module-item.completed .module-icon {
            background: var(--success);
            color: white;
        }
        
        .lesson-title {
            font-size: 1.8rem;
            margin-bottom: 1rem;
            color: var(--secondary);
        }
        
        .lesson-content {
            margin-bottom: 2rem;
        }
        
        .vocabulary-card {
            background: #f8f9fa;
            border-radius: 8px;
            padding: 20px;
            margin-bottom: 20px;
            border-left: 4px solid var(--accent);
        }
        
        .vocabulary-card h3 {
            margin-bottom: 10px;
            color: var(--primary);
        }
        
        .example {
            background: #eef5ff;
            padding: 15px;
            border-radius: 8px;
            margin: 15px 0;
            font-style: italic;
        }
        
        .exercise {
            background: #f8f9fa;
            border-radius: 8px;
            padding: 20px;
            margin: 20px 0;
        }
        
        .exercise h3 {
            margin-bottom: 15px;
            color: var(--primary);
        }
        
        .options {
            display: flex;
            flex-direction: column;
            gap: 10px;
            margin: 15px 0;
        }
        
        .option {
            padding: 12px 15px;
            background: white;
            border: 1px solid #ddd;
            border-radius: 4px;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .option:hover {
            background: #f0f0f0;
        }
        
        .option.selected {
            background: #e3f2fd;
            border-color: var(--primary);
        }
        
        .option.correct {
            background: #e8f5e9;
            border-color: var(--success);
        }
        
        .option.incorrect {
            background: #ffebee;
            border-color: var(--danger);
        }
        
        .navigation {
            display: flex;
            justify-content: space-between;
            margin-top: 30px;
        }
        
        .progress-container {
            margin: 2rem 0;
        }
        
        .progress-bar {
            height: 10px;
            background: #e0e0e0;
            border-radius: 5px;
            overflow: hidden;
        }
        
        .progress {
            height: 100%;
            background: var(--primary);
            width: 30%;
            transition: width 0.5s;
        }
        
        .progress-text {
            display: flex;
            justify-content: space-between;
            margin-top: 5px;
            font-size: 0.9rem;
            color: #666;
        }
        
        footer {
            background: var(--dark);
            color: white;
            padding: 2rem 0;
            margin-top: 3rem;
        }
        
        .footer-content {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 30px;
        }
        
        .footer-section {
            flex: 1;
            min-width: 200px;
        }
        
        .footer-section h3 {
            margin-bottom: 1rem;
            color: var(--accent);
        }
        
        .footer-section ul {
            list-style: none;
        }
        
        .footer-section li {
            margin-bottom: 8px;
        }
        
        .footer-section a {
            color: #ddd;
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .footer-section a:hover {
            color: var(--accent);
        }
        
        .copyright {
            text-align: center;
            margin-top: 2rem;
            padding-top: 1rem;
            border-top: 1px solid #444;
            color: #aaa;
        }
        
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                gap: 15px;
            }
            
            .main-content {
                flex-direction: column;
            }
            
            .hero h2 {
                font-size: 2rem;
            }
            
            nav ul {
                flex-wrap: wrap;
                justify-content: center;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <span class="logo-icon">📚</span>
                    <h1>English Mastery</h1>
                </div>
                <nav>
                    <ul>
                        <li><a href="#" class="active">Beranda</a></li>
                        <li><a href="#">Kursus</a></li>
                        <li><a href="#">Kosakata</a></li>
                        <li><a href="#">Tata Bahasa</a></li>
                        <li><a href="#">Latihan</a></li>
                    </ul>
                </nav>
                <div class="user-actions">
                    <button class="btn btn-outline">Masuk</button>
                    <button class="btn btn-primary">Daftar</button>
                </div>
            </div>
        </div>
    </header>

    <section class="hero">
        <div class="container">
            <h2>Belajar Bahasa Inggris dari Nol hingga Mahir</h2>
            <p>Platform pembelajaran bahasa Inggris terpadu dengan kurikulum lengkap, latihan interaktif, dan pelacakan kemajuan belajar.</p>
            <div class="level-indicator">
                <div class="level completed">1</div>
                <div class="level completed">2</div>
                <div class="level active">3</div>
                <div class="level">4</div>
                <div class="level">5</div>
                <div class="level">6</div>
            </div>
            <button class="btn btn-primary">Lanjutkan Belajar</button>
        </div>
    </section>

    <div class="container">
        <div class="main-content">
            <div class="sidebar">
                <h2>Modul Pembelajaran</h2>
                <ul class="module-list">
                    <li class="module-item completed">
                        <div class="module-icon">✓</div>
                        <div>
                            <h3>Dasar: Perkenalan</h3>
                            <p>Greetings, Alphabets, Numbers</p>
                        </div>
                    </li>
                    <li class="module-item completed">
                        <div class="module-icon">✓</div>
                        <div>
                            <h3>Kosakata Dasar</h3>
                            <p>Keluarga, Warna, Hari, Bulan</p>
                        </div>
                    </li>
                    <li class="module-item active">
                        <div class="module-icon">3</div>
                        <div>
                            <h3>Tata Bahasa Dasar</h3>
                            <p>To Be, Simple Present Tense</p>
                        </div>
                    </li>
                    <li class="module-item">
                        <div class="module-icon">4</div>
                        <div>
                            <h3>Percakapan Sehari-hari</h3>
                            <p>Perkenalan, Bertanya, Memberi Informasi</p>
                        </div>
                    </li>
                    <li class="module-item">
                        <div class="module-icon">5</div>
                        <div>
                            <h3>Tenses Lanjutan</h3>
                            <p>Past, Future, Perfect Tenses</p>
                        </div>
                    </li>
                    <li class="module-item">
                        <div class="module-icon">6</div>
                        <div>
                            <h3>Keterampilan Menulis</h3>
                            <p>Paragraph, Essay, Email</p>
                        </div>
                    </li>
                </ul>
                
                <div class="progress-container">
                    <h3>Progress Belajar</h3>
                    <div class="progress-bar">
                        <div class="progress"></div>
                    </div>
                    <div class="progress-text">
                        <span>30% selesai</span>
                        <span>Level 3 dari 12</span>
                    </div>
                </div>
            </div>

            <div class="content">
                <h2 class="lesson-title">Tata Bahasa Dasar: To Be (Am, Is, Are)</h2>
                
                <div class="lesson-content">
                    <p>Dalam bahasa Inggris, kata kerja "to be" (am, is, are) digunakan untuk menyatakan keadaan atau identitas seseorang atau sesuatu.</p>
                    
                    <div class="vocabulary-card">
                        <h3>Penggunaan To Be</h3>
                        <ul>
                            <li><strong>Am</strong> digunakan untuk subjek "I"</li>
                            <li><strong>Is</strong> digunakan untuk subjek "He, She, It"</li>
                            <li><strong>Are</strong> digunakan untuk subjek "You, We, They"</li>
                        </ul>
                    </div>
                    
                    <div class="example">
                        <p><strong>Contoh:</strong></p>
                        <p>I <strong>am</strong> a student. (Saya adalah seorang pelajar)</p>
                        <p>He <strong>is</strong> my friend. (Dia adalah teman saya)</p>
                        <p>They <strong>are</strong> in the classroom. (Mereka berada di dalam kelas)</p>
                    </div>
                    
                    <div class="vocabulary-card">
                        <h3>Bentuk Negatif</h3>
                        <p>Untuk membuat kalimat negatif, tambahkan "not" setelah to be:</p>
                        <ul>
                            <li>I am <strong>not</strong> a teacher.</li>
                            <li>She is <strong>not</strong> happy.</li>
                            <li>We are <strong>not</strong> at home.</li>
                        </ul>
                    </div>
                    
                    <div class="vocabulary-card">
                        <h3>Bentuk Pertanyaan</h3>
                        <p>Untuk membuat pertanyaan, letakkan to be di depan kalimat:</p>
                        <ul>
                            <li><strong>Am</strong> I late?</li>
                            <li><strong>Is</strong> she your sister?</li>
                            <li><strong>Are</strong> they from Indonesia?</li>
                        </ul>
                    </div>
                </div>
                
                <div class="exercise">
                    <h3>Latihan 1: Pilih jawaban yang benar</h3>
                    <p>Lengkapi kalimat berikut dengan to be yang tepat:</p>
                    
                    <div class="question">
                        <p>1. I ______ a student.</p>
                        <div class="options">
                            <div class="option" data-correct="true">am</div>
                            <div class="option">is</div>
                            <div class="option">are</div>
                        </div>
                    </div>
                    
                    <div class="question">
                        <p>2. She ______ my teacher.</p>
                        <div class="options">
                            <div class="option">am</div>
                            <div class="option" data-correct="true">is</div>
                            <div class="option">are</div>
                        </div>
                    </div>
                    
                    <div class="question">
                        <p>3. We ______ from Indonesia.</p>
                        <div class="options">
                            <div class="option">am</div>
                            <div class="option">is</div>
                            <div class="option" data-correct="true">are</div>
                        </div>
                    </div>
                    
                    <button class="btn btn-primary" id="check-answers">Periksa Jawaban</button>
                </div>
                
                <div class="navigation">
                    <button class="btn btn-outline">Pelajaran Sebelumnya</button>
                    <button class="btn btn-primary">Pelajaran Selanjutnya</button>
                </div>
            </div>
        </div>
    </div>

    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h3>English Mastery</h3>
                    <p>Platform pembelajaran bahasa Inggris terbaik untuk pemula hingga mahir. Belajar dengan metode yang menyenangkan dan efektif.</p>
                </div>
                <div class="footer-section">
                    <h3>Kategori</h3>
                    <ul>
                        <li><a href="#">Kosakata</a></li>
                        <li><a href="#">Tata Bahasa</a></li>
                        <li><a href="#">Percakapan</a></li>
                        <li><a href="#">Latihan</a></li>
                        <li><a href="#">Ujian</a></li>
                    </ul>
                </div>
                <div class="footer-section">
                    <h3>Tautan Cepat</h3>
                    <ul>
                        <li><a href="#">Tentang Kami</a></li>
                        <li><a href="#">Kebijakan Privasi</a></li>
                        <li><a href="#">Syarat & Ketentuan</a></li>
                        <li><a href="#">Bantuan</a></li>
                        <li><a href="#">Kontak</a></li>
                    </ul>
                </div>
                <div class="footer-section">
                    <h3>Berlangganan</h3>
                    <p>Dapatkan update materi terbaru langsung ke email Anda.</p>
                    <div style="display: flex; margin-top: 10px;">
                        <input type="email" placeholder="Alamat email" style="padding: 8px; border: none; border-radius: 4px 0 0 4px; flex: 1;">
                        <button class="btn btn-primary" style="border-radius: 0 4px 4px 0;">Gabung</button>
                    </div>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2023 English Mastery. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <script>
        // Fungsi untuk latihan interaktif
        document.addEventListener('DOMContentLoaded', function() {
            const options = document.querySelectorAll('.option');
            const checkButton = document.getElementById('check-answers');
            
            options.forEach(option => {
                option.addEventListener('click', function() {
                    // Hapus seleksi dari opsi lain dalam pertanyaan yang sama
                    const parentOptions = this.parentElement;
                    parentOptions.querySelectorAll('.option').forEach(opt => {
                        opt.classList.remove('selected');
                    });
                    
                    // Tandai opsi yang dipilih
                    this.classList.add('selected');
                });
            });
            
            checkButton.addEventListener('click', function() {
                const questions = document.querySelectorAll('.question');
                let allAnswered = true;
                
                questions.forEach(question => {
                    const options = question.querySelectorAll('.option');
                    let answered = false;
                    
                    options.forEach(option => {
                        if (option.classList.contains('selected')) {
                            answered = true;
                            
                            // Tandai jawaban benar/salah
                            if (option.hasAttribute('data-correct')) {
                                option.classList.add('correct');
                            } else {
                                option.classList.add('incorrect');
                            }
                        }
                        
                        // Tampilkan jawaban yang benar
                        if (option.hasAttribute('data-correct')) {
                            option.classList.add('correct');
                        }
                    });
                    
                    if (!answered) {
                        allAnswered = false;
                    }
                });
                
                if (!allAnswered) {
                    alert('Silakan jawab semua pertanyaan sebelum memeriksa jawaban!');
                } else {
                    alert('Jawaban telah diperiksa! Lihat warna hijau untuk jawaban benar.');
                }
            });
            
            // Simulasi progress belajar
            const progressBar = document.querySelector('.progress');
            let progress = 30;
            
            // Update progress setiap 5 detik (simulasi)
            setInterval(() => {
                if (progress < 100) {
                    progress += 0.5;
                    progressBar.style.width = `${progress}%`;
                    document.querySelector('.progress-text span:first-child').textContent = `${Math.round(progress)}% selesai`;
                }
            }, 5000);
        });
    </script>
</body>
</html>

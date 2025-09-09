# belibee-honey
belibee honey web
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Belibee Honey - Solusi Sehat Tanpa Ribet</title>
    <meta name="description" content="Madu Belibee murni 100% dari hutan liar, dipanen secara berkelanjutan untuk kesehatan optimal Anda">
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Playfair+Display:wght@700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Poppins', sans-serif;
            scroll-behavior: smooth;
        }
        .hero-bg {
            background: linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.7)), url('https://images.unsplash.com/photo-1558645832-e6a62d724167?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1770&q=80');
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
        }
        .honeycomb-bg {
            background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='100' height='100' viewBox='0 0 100 100'%3E%3Cpath d='M0,50 L25,12.5 L75,12.5 L100,50 L75,87.5 L25,87.5 Z' fill='none' stroke='%23fbbf24' stroke-width='0.5' stroke-opacity='0.1'/%3E%3C/svg%3E");
            background-size: 100px;
        }
        .testimonial-card {
            transition: transform 0.3s ease;
        }
        .testimonial-card:hover {
            transform: translateY(-5px);
        }
        .product-card {
            transition: all 0.3s ease;
        }
        .product-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25);
        }
        .logo-text {
            font-weight: 700;
            background: linear-gradient(45deg, #f59e0b, #d97706, #fbbf24);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .title-font {
            font-family: 'Playfair Display', serif;
        }
        .animate-float {
            animation: float 6s ease-in-out infinite;
        }
        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-20px); }
        }
        .honey-drip {
            position: absolute;
            width: 30px;
            height: 40px;
            background: #f59e0b;
            border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
            animation: drip 4s infinite;
            opacity: 0.7;
        }
        @keyframes drip {
            0%, 20% { transform: translateY(0); opacity: 0; }
            30% { opacity: 0.7; }
            40%, 100% { transform: translateY(350px); opacity: 0; }
        }
        .counter {
            font-size: 2.5rem;
            font-weight: bold;
            background: linear-gradient(45deg, #f59e0b, #d97706);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .sticky-header {
            position: sticky;
            top: 0;
            z-index: 100;
            backdrop-filter: blur(10px);
            background: rgba(255, 255, 255, 0.95);
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
            transition: all 0.3s ease;
        }
    </style>
</head>
<body class="bg-amber-50 text-gray-800">
    <!-- Header & Navigation -->
    <header class="sticky-header">
        <div class="container mx-auto px-4 py-3 flex justify-between items-center">
            <div class="flex items-center">
                <img src="https://drive.google.com/uc?export=view&id=1SJ1UQ9kajnZR5cc4naPL8MsZYUQAzBhL" alt="Belibee Honey Logo" class="w-12 h-12 mr-2">
                <div>
                    <span class="text-xl font-bold logo-text">Belibee Honey</span>
                    <p class="text-xs text-gray-600 -mt-1">Solusi Sehat Tanpa Ribet</p>
                </div>
            </div>
            
            <nav class="hidden md:flex space-x-8">
                <a href="#home" class="hover:text-amber-600 transition font-medium">Home</a>
                <a href="#produk" class="hover:text-amber-600 transition font-medium">Produk</a>
                <a href="#manfaat" class="hover:text-amber-600 transition font-medium">Manfaat</a>
                <a href="#testimoni" class="hover:text-amber-600 transition font-medium">Testimoni</a>
                <a href="#faq" class="hover:text-amber-600 transition font-medium">FAQ</a>
            </nav>
            
            <div class="flex items-center space-x-4">
                <a href="https://wa.me/6288806030355" target="_blank" class="bg-amber-500 hover:bg-amber-600 text-white px-4 py-2 rounded-full flex items-center transition shadow-md hover:shadow-lg">
                    <i class="fab fa-whatsapp mr-2"></i> Pesan Sekarang
                </a>
                <button class="md:hidden text-amber-600">
                    <i class="fas fa-bars text-2xl"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="home" class="hero-bg text-white py-24 md:py-36 relative">
        <!-- Animated honey drips -->
        <div class="honey-drip" style="left: 10%; animation-delay: 0s;"></div>
        <div class="honey-drip" style="left: 30%; animation-delay: 1s;"></div>
        <div class="honey-drip" style="left: 50%; animation-delay: 2s;"></div>
        <div class="honey-drip" style="left: 70%; animation-delay: 0.5s;"></div>
        <div class="honey-drip" style="left: 90%; animation-delay: 1.5s;"></div>
        
        <div class="container mx-auto px-4 text-center relative z-10">
            <span class="inline-block px-4 py-1 bg-amber-500 text-white rounded-full text-sm mb-4 shadow-md">🔥 New Collection</span>
            <h1 class="text-4xl md:text-6xl font-bold mb-6 title-font">Solusi Sehat Tanpa Ribet dengan Belibee Honey</h1>
            <p class="text-xl md:text-2xl mb-10 max-w-3xl mx-auto">Madu Murni 100% dari Hutan Liar, Dipanen secara Berkelanjutan untuk Kesehatan Keluarga Anda</p>
            <div class="flex flex-col md:flex-row justify-center gap-4">
                <a href="#produk" class="bg-amber-500 hover:bg-amber-600 text-white px-8 py-4 rounded-full text-lg font-semibold transition shadow-lg hover:shadow-xl">Beli Sekarang</a>
                <a href="#manfaat" class="bg-white hover:bg-gray-100 text-amber-600 px-8 py-4 rounded-full text-lg font-semibold transition shadow-lg hover:shadow-xl">Pelajari Lebih Lanjut</a>
            </div>
        </div>
    </section>

    <!-- Stats Section -->
    <section class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
                <div>
                    <div class="counter" data-count="5000">0</div>
                    <p class="text-gray-600 mt-2">Keluarga Bahagia</p>
                </div>
                <div>
                    <div class="counter" data-count="98">0</div>
                    <p class="text-gray-600 mt-2">Kepuasan Pelanggan</p>
                </div>
                <div>
                    <div class="counter" data-count="12">0</div>
                    <p class="text-gray-600 mt-2">Varian Madu</p>
                </div>
                <div>
                    <div class="counter" data-count="5">0</div>
                    <p class="text-gray-600 mt-2">Tahun Pengalaman</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section class="py-16 honeycomb-bg">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl md:text-4xl font-bold text-center mb-4 title-font">Mengapa Memilih Belibee Honey?</h2>
            <p class="text-center text-gray-600 max-w-2xl mx-auto mb-16">Kami menghadirkan yang terbaik dari alam untuk kesehatan keluarga Anda</p>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
                <div class="text-center p-6 bg-white rounded-xl shadow-lg hover:shadow-xl transition">
                    <div class="w-16 h-16 bg-amber-100 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fas fa-leaf text-amber-600 text-2xl"></i>
                    </div>
                    <h3 class="font-semibold text-lg mb-2">100% Murni & Alami</h3>
                    <p class="text-gray-600">Tanpa pemanis buatan, tanpa pengawet, tanpa bahan kimia tambahan</p>
                </div>
                
                <div class="text-center p-6 bg-white rounded-xl shadow-lg hover:shadow-xl transition">
                    <div class="w-16 h-16 bg-amber-100 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fas fa-flask text-amber-600 text-2xl"></i>
                    </div>
                    <h3 class="font-semibold text-lg mb-2">Teruji Laboratorium</h3>
                    <p class="text-gray-600">Terjamin kualitas dan keasliannya melalui uji laboratorium independen</p>
                </div>
                
                <div class="text-center p-6 bg-white rounded-xl shadow-lg hover:shadow-xl transition">
                    <div class="w-16 h-16 bg-amber-100 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fas fa-heart text-amber-600 text-2xl"></i>
                    </div>
                    <h3 class="font-semibold text-lg mb-2">Meningkatkan Imunitas</h3>
                    <p class="text-gray-600">Mendukung sistem kekebalan tubuh dan kesehatan jantung</p>
                </div>
                
                <div class="text-center p-6 bg-white rounded-xl shadow-lg hover:shadow-xl transition">
                    <div class="w-16 h-16 bg-amber-100 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fas fa-jar text-amber-600 text-2xl"></i>
                    </div>
                    <h3 class="font-semibold text-lg mb-2">Dikemas Hygienis</h3>
                    <p class="text-gray-600">Kemasan khusus yang menjaga kesegaran dan kualitas madu</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Product Showcase -->
    <section id="produk" class="py-16 bg-amber-100">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl md:text-4xl font-bold text-center mb-4 title-font">Varian Belibee Honey</h2>
            <p class="text-center text-gray-600 max-w-2xl mx-auto mb-12">Pilih varian madu terbaik sesuai kebutuhan kesehatan Anda dan keluarga</p>
            
            <div class="grid grid-cols-1 md:grid-cols-2 gap-12">
                <div class="product-card bg-white rounded-2xl overflow-hidden shadow-lg">
                    <div class="relative h-80 overflow-hidden">
                        <img src="https://drive.google.com/uc?export=view&id=1HlxAKRtWmMiXn8xVgk72NAn0Kmsmkpbk" alt="Belibee Hutan Liar" class="w-full h-full object-cover">
                        <span class="absolute top-4 left-4 bg-amber-500 text-white px-3 py-1 rounded-full text-sm font-medium">Best Seller</span>
                    </div>
                    <div class="p-8">
                        <h3 class="font-bold text-2xl mb-2">Belibee Hutan Liar</h3>
                        <p class="text-gray-600 mb-6">Madu alami dari lebah hutan dengan rasa yang kaya dan aroma yang harum. Dipanen langsung dari hutan alami Indonesia dengan proses yang berkelanjutan.</p>
                        <div class="flex justify-between items-center">
                            <div>
                                <span class="text-2xl font-bold text-amber-600">Rp 120.000</span>
                                <p class="text-sm text-gray-500">350ml</p>
                            </div>
                            <a href="https://wa.me/6288806030355?text=Saya%20ingin%20memesan%20Belibee%20Hutan%20Liar" class="bg-amber-500 hover:bg-amber-600 text-white px-6 py-3 rounded-full transition font-medium flex items-center">
                                <i class="fas fa-shopping-cart mr-2"></i> Pesan Sekarang
                            </a>
                        </div>
                    </div>
                </div>
                
                <div class="product-card bg-white rounded-2xl overflow-hidden shadow-lg">
                    <div class="relative h-80 overflow-hidden">
                        <img src="https://drive.google.com/uc?export=view&id=1HoN2CwRKgU9umSoIqt36PZ8YyVKrOCZ_" alt="Belibee Klanceng" class="w-full h-full object-cover">
                        <span class="absolute top-4 left-4 bg-green-500 text-white px-3 py-1 rounded-full text-sm font-medium">Premium</span>
                    </div>
                    <div class="p-8">
                        <h3 class="font-bold text-2xl mb-2">Belibee Klanceng</h3>
                        <p class="text-gray-600 mb-6">Madu spesial dari lebah klanceng (trigona) dengan rasa sedikit asam dan manfaat kesehatan yang luar biasa. Kaya akan antioksidan dan nutrisi.</p>
                        <div class="flex justify-between items-center">
                            <div>
                                <span class="text-2xl font-bold text-amber-600">Rp 185.000</span>
                                <p class="text-sm text-gray-500">250ml</p>
                            </div>
                            <a href="https://wa.me/6288806030355?text=Saya%20ingin%20memesan%20Belibee%20Klanceng" class="bg-amber-500 hover:bg-amber-600 text-white px-6 py-3 rounded-full transition font-medium flex items-center">
                                <i class="fas fa-shopping-cart mr-2"></i> Pesan Sekarang
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Benefits Section -->
    <section id="manfaat" class="py-16 bg-amber-600 text-white">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl md:text-4xl font-bold text-center mb-4 title-font">Manfaat Belibee Honey untuk Kesehatan</h2>
            <p class="text-center text-amber-100 max-w-2xl mx-auto mb-12">Temukan berbagai khasiat madu murni untuk meningkatkan kualitas hidup Anda</p>
            
            <div class="grid grid-cols-1 md:grid-cols-2 gap-12">
                <div>
                    <div class="flex items-start mb-8">
                        <div class="w-12 h-12 bg-amber-700 rounded-full flex items-center justify-center mr-4 flex-shrink-0">
                            <i class="fas fa-shield-alt"></i>
                        </div>
                        <div>
                            <h3 class="text-xl font-semibold mb-2">Meningkatkan Sistem Kekebalan Tubuh</h3>
                            <p class="text-amber-100">Kandungan antioksidan dan antibakteri dalam madu membantu memperkuat sistem imun dan melawan infeksi.</p>
                        </div>
                    </div>
                    
                    <div class="flex items-start mb-8">
                        <div class="w-12 h-12 bg-amber-700 rounded-full flex items-center justify-center mr-4 flex-shrink-0">
                            <i class="fas fa-heart"></i>
                        </div>
                        <div>
                            <h3 class="text-xl font-semibold mb-2">Menjaga Kesehatan Jantung</h3>
                            <p class="text-amber-100">Madu membantu menurunkan tekanan darah, meningkatkan kadar kolesterol baik, dan mengurangi risiko penyakit jantung.</p>
                        </div>
                    </div>
                    
                    <div class="flex items-start">
                        <div class="w-12 h-12 bg-amber-700 rounded-full flex items-center justify-center mr-4 flex-shrink-0">
                            <i class="fas fa-brain"></i>
                        </div>
                        <div>
                            <h3 class="text-xl font-semibold mb-2">Meningkatkan Daya Ingat</h3>
                            <p class="text-amber-100">Konsumsi madu secara teratur dapat membantu meningkatkan memori dan konsentrasi.</p>
                        </div>
                    </div>
                </div>
                
                <div>
                    <div class="flex items-start mb-8">
                        <div class="w-12 h-12 bg-amber-700 rounded-full flex items-center justify-center mr-4 flex-shrink-0">
                            <i class="fas fa-bed"></i>
                        </div>
                        <div>
                            <h3 class="text-xl font-semibold mb-2">Meningkatkan Kualitas Tidur</h3>
                            <p class="text-amber-100">Madu membantu melepaskan melatonin dalam otak yang diperlukan untuk kualitas tidur yang baik.</p>
                        </div>
                    </div>
                    
                    <div class="flex items-start mb-8">
                        <div class="w-12 h-12 bg-amber-700 rounded-full flex items-center justify-center mr-4 flex-shrink-0">
                            <i class="fas fa-utensils"></i>
                        </div>
                        <div>
                            <h3 class="text-xl font-semibold mb-2">Sumber Energi Alami</h3>
                            <p class="text-amber-100">Kandungan gula alami dalam madu memberikan energi instan tanpa menyebabkan lonjakan gula darah.</p>
                        </div>
                    </div>
                    
                    <div class="flex items-start">
                        <div class="w-12 h-12 bg-amber-700 rounded-full flex items-center justify-center mr-4 flex-shrink-0">
                            <i class="fas fa-lungs"></i>
                        </div>
                        <div>
                            <h3 class="text-xl font-semibold mb-2">Meredakan Batuk dan Radang Tenggorokan</h3>
                            <p class="text-amber-100">Madu efektif meredakan iritasi tenggorokan dan mengurangi frekuensi batuk.</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials -->
    <section id="testimoni" class="py-16 bg-white">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl md:text-4xl font-bold text-center mb-4 title-font">Apa Kata Pelanggan Kami?</h2>
            <p class="text-center text-gray-600 max-w-2xl mx-auto mb-12">Ribuan keluarga telah merasakan manfaat Belibee Honey</p>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="testimonial-card bg-amber-50 p-6 rounded-2xl shadow-lg">
                    <div class="flex items-center mb-4">
                        <div class="w-12 h-12 bg-amber-200 rounded-full mr-4 overflow-hidden">
                            <img src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=464&q=80" alt="Customer" class="w-full h-full object-cover">
                        </div>
                        <div>
                            <h4 class="font-semibold">Diana Putri</h4>
                            <div class="flex text-amber-400">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                            </div>
                        </div>
                    </div>
                    <p class="text-gray-600">"Sejak rutin konsumsi Belibee Honey, anak-anak jadi jarang sakit. Imun mereka meningkat drastis. Solusi sehat tanpa ribet memang!"</p>
                </div>
                
                <div class="testimonial-card bg-amber-50 p-6 rounded-2xl shadow-lg">
                    <div class="flex items-center mb-4">
                        <div class="w-12 h-12 bg-amber-200 rounded-full mr-4 overflow-hidden">
                            <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=387&q=80" alt="Customer" class="w-full h-full object-cover">
                        </div>
                        <div>
                            <h4 class="font-semibold">Budi Santoso</h4>
                            <div class="flex text-amber-400">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                            </div>
                        </div>
                    </div>
                    <p class="text-gray-600">"Sebagai atlet, saya butuh energi alami tanpa efek samping. Belibee Honey jadi sumber energi terbaik saya sebelum bertanding."</p>
                </div>
                
                <div class="testimonial-card bg-amber-50 p-6 rounded-2xl shadow-lg">
                    <div class="flex items-center mb-4">
                        <div class="w-12 h-12 bg-amber-200 rounded-full mr-4 overflow-hidden">
                            <img src="https://images.unsplash.com/photo-1489424731084-a5d8b219a5bb?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=387&q=80" alt="Customer" class="w-full h-full object-cover">
                        </div>
                        <div>
                            <h4 class="font-semibold">Sari Indah</h4>
                            <div class="flex text-amber-400">
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star"></i>
                                <i class="fas fa-star-half-alt"></i>
                            </div>
                        </div>
                    </div>
                    <p class="text-gray-600">"Tidur saya jadi lebih nyenyak setelah rutin minum Belibee Honey setiap malam. Bangun pagi pun jadi lebih segar dan bersemangat."</p>
                </div>
            </div>
            
            <div class="mt-12 text-center">
                <div class="inline-flex items-center bg-amber-100 text-amber-800 px-6 py-3 rounded-full shadow-md">
                    <i class="fas fa-users mr-2"></i>
                    <span>Sudah <strong>5.000+</strong> Keluarga Mempercayai Belibee Honey</span>
                </div>
            </div>
        </div>
    </section>

    <!-- FAQ Section -->
    <section id="faq" class="py-16 bg-amber-50">
        <div class="container mx-auto px-4">
            <h2 class="text-3xl md:text-4xl font-bold text-center mb-4 title-font">Pertanyaan Umum</h2>
            <p class="text-center text-gray-600 max-w-2xl mx-auto mb-12">Temukan jawaban atas pertanyaan yang sering diajukan tentang Belibee Honey</p>
            
            <div class="max-w-3xl mx-auto">
                <div class="bg-white rounded-xl shadow-md mb-4 overflow-hidden">
                    <button class="faq-question w-full px-6 py-4 text-left font-semibold text-lg flex justify-between items-center">
                        <span>Apa beda Belibee Honey dengan madu di pasaran?</span>
                        <i class="fas fa-chevron-down"></i>
                    </button>
                    <div class="faq-answer px-6 pb-4 hidden">
                        <p class="text-gray-600">Belibee Honey 100% murni tanpa campuran gula atau bahan pengawet. Dipanen langsung dari hutan liar dengan proses berkelanjutan yang menjaga kualitas dan keaslian madu.</p>
                    </div>
                </div>
                
                <div class="bg-white rounded-xl shadow-md mb-4 overflow-hidden">
                    <button class="faq-question w-full px-6 py-4 text-left font-semibold text-lg flex justify-between items-center">
                        <span>Bagaimana cara membedakan madu asli dan palsu?</span>
                        <i class="fas fa-chevron-down"></i>
                    </button>
                    <div class="faq-answer px-6 pb-4 hidden">
                        <p class="text-gray-600">Madu asli biasanya lebih kental, tidak mudah tumpah ketika dituang, dan memiliki aroma khas bunga. Madu asli juga akan mengkristal seiring waktu, sedangkan madu palsu tidak.</p>
                    </div>
                </div>
                
                <div class="bg-white rounded-xl shadow-md mb-4 overflow-hidden">
                    <button class="faq-question w-full px-6 py-4 text-left font-semibold text-lg flex justify-between items-center">
                        <span>Berapa lama masa kedaluwarsa madu?</span>
                        <i class="fas fa-chevron-down"></i>
                    </button>
                    <div class="faq-answer px-6 pb-4 hidden">
                        <p class="text-gray-600">Madu murni sebenarnya tidak memiliki kedaluwarsa jika disimpan dengan benar dalam wadah kedap udara. Namun, kami merekomendasikan untuk mengonsumsi dalam waktu 2 tahun untuk kualitas terbaik.</p>
                    </div>
                </div>
                
                <div class="bg-white rounded-xl shadow-md mb-4 overflow-hidden">
                    <button class="faq-question w-full px-6 py-4 text-left font-semibold text-lg flex justify-between items-center">
                        <span>Apakah aman untuk penderita diabetes?</span>
                        <i class="fas fa-chevron-down"></i>
                    </button>
                    <div class="faq-answer px-6 pb-4 hidden">
                        <p class="text-gray-600">Madu memiliki indeks glikemik yang lebih rendah daripada gula putih, namun tetap mengandung gula alami. Kami menyarankan untuk berkonsultasi dengan dokter sebelum mengonsumsi jika memiliki kondisi diabetes.</p>
                    </div>
                </div>
                
                <div class="bg-white rounded-xl shadow-md mb-4 overflow-hidden">
                    <button class="faq-question w-full px-6 py-4 text-left font-semibold text-lg flex justify-between items-center">
                        <span>Bagaimana cara pengiriman dan estimasinya?</span>
                        <i class="fas fa-chevron-down"></i>
                    </button>
                    <div class="faq-answer px-6 pb-4 hidden">
                        <p class="text-gray-600">Kami mengirimkan pesanan melalui kurir terpercaya dengan packing khusus untuk mencegah kebocoran. Estimasi pengiriman 1-3 hari untuk Jabodetabek dan 3-7 hari untuk luar kota, tergantung lokasi.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Final CTA Section -->
    <section class="py-20 bg-gradient-to-r from-amber-500 to-amber-600 text-white relative overflow-hidden">
        <div class="absolute inset-0 bg-black opacity-10"></div>
        <div class="container mx-auto px-4 text-center relative z-10">
            <h2 class="text-3xl md:text-4xl font-bold mb-6 title-font">Tunggu Apalagi?</h2>
            <p class="text-xl mb-10 max-w-2xl mx-auto">Rasakan sendiri manfaat madu murni Belibee Honey untuk kesehatan keluarga Anda</p>
            
            <div class="bg-white p-8 rounded-2xl shadow-2xl max-w-2xl mx-auto">
                <h3 class="text-2xl font-bold text-amber-600 mb-4">Dapatkan Penawaran Spesial Hari Ini!</h3>
                <p class="text-gray-600 mb-6">Pesan sekarang dan dapatkan gratis ongkir untuk pembelian di atas Rp 300.000</p>
                
                <a href="https://wa.me/6288806030355" target="_blank" class="inline-block bg-amber-500 hover:bg-amber-600 text-white px-8 py-4 rounded-full text-lg font-semibold transition shadow-lg hover:shadow-xl mb-4">
                    <i class="fab fa-whatsapp mr-2"></i> Pesan via WhatsApp Sekarang
                </a>
                
                <p class="text-sm text-gray-500">Klik tombol di atas untuk terhubung langsung dengan kami</p>
            </div>
            
            <div class="mt-8 flex flex-wrap justify-center gap-6">
                <div class="flex items-center bg-amber-700 px-4 py-2 rounded-full">
                    <i class="fas fa-truck mr-2"></i>
                    <span>Gratis Ongkir untuk order di atas Rp 300.000</span>
                </div>
                <div class="flex items-center bg-amber-700 px-4 py-2 rounded-full">
                    <i class="fas fa-shield-alt mr-2"></i>
                    <span>Garansi 100% Uang Kembali</span>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-12">
        <div class="container mx-auto px-4">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div>
                    <div class="flex items-center mb-4">
                        <img src="https://drive.google.com/uc?export=view&id=1SJ1UQ9kajnZR5cc4naPL8MsZYUQAzBhL" alt="Belibee Honey Logo" class="w-12 h-12 mr-2">
                        <div>
                            <span class="text-xl font-bold logo-text">Belibee Honey</span>
                            <p class="text-xs text-gray-400">Solusi Sehat Tanpa Ribet</p>
                        </div>
                    </div>
                    <p class="text-gray-400 mb-4">Menyediakan madu murni terbaik dari hutan liar Indonesia untuk kesehatan keluarga Anda.</p>
                    <div class="flex space-x-4">
                        <a href="#" class="text-gray-400 hover:text-amber-500 transition"><i class="fab fa-instagram text-lg"></i></a>
                        <a href="#" class="text-gray-400 hover:text-amber-500 transition"><i class="fab fa-facebook text-lg"></i></a>
                        <a href="#" class="text-gray-400 hover:text-amber-500 transition"><i class="fab fa-tiktok text-lg"></i></a>
                        <a href="#" class="text-gray-400 hover:text-amber-500 transition"><i class="fab fa-youtube text-lg"></i></a>
                    </div>
                </div>
                
                <div>
                    <h3 class="text-lg font-semibold mb-4">Tautan Cepat</h3>
                    <ul class="space-y-2">
                        <li><a href="#home" class="text-gray-400 hover:text-amber-500 transition">Home</a></li>
                        <li><a href="#produk" class="text-gray-400 hover:text-amber-500 transition">Produk</a></li>
                        <li><a href="#manfaat" class="text-gray-400 hover:text-amber-500 transition">Manfaat</a></li>
                        <li><a href="#testimoni" class="text-gray-400 hover:text-amber-500 transition">Testimoni</a></li>
                        <li><a href="#faq" class="text-gray-400 hover:text-amber-500 transition">FAQ</a></li>
                    </ul>
                </div>
                
                <div>
                    <h3 class="text-lg font-semibold mb-4">Kontak Kami</h3>
                    <ul class="space-y-2">
                        <li class="flex items-start">
                            <i class="fas fa-map-marker-alt mr-3 mt-1 text-amber-500"></i>
                            <span class="text-gray-400">Jl. Madu Sehat No. 123, Jakarta Selatan</span>
                        </li>
                        <li class="flex items-center">
                            <i class="fas fa-phone-alt mr-3 text-amber-500"></i>
                            <span class="text-gray-400">0888-0603-0355</span>
                        </li>
                        <li class="flex items-center">
                            <i class="fas fa-envelope mr-3 text-amber-500"></i>
                            <span class="text-gray-400">info@belibeehoney.com</span>
                        </li>
                    </ul>
                </div>
                
                <div>
                    <h3 class="text-lg font-semibold mb-4">Metode Pembayaran</h3>
                    <div class="grid grid-cols-3 gap-2">
                        <div class="bg-gray-800 p-2 rounded flex items-center justify-center">
                            <span class="text-xs font-semibold">BCA</span>
                        </div>
                        <div class="bg-gray-800 p-2 rounded flex items-center justify-center">
                            <span class="text-xs font-semibold">Mandiri</span>
                        </div>
                        <div class="bg-gray-800 p-2 rounded flex items-center justify-center">
                            <span class="text-xs font-semibold">BRI</span>
                        </div>
                        <div class="bg-gray-800 p-2 rounded flex items-center justify-center">
                            <span class="text-xs font-semibold">BNI</span>
                        </div>
                        <div class="bg-gray-800 p-2 rounded flex items-center justify-center">
                            <i class="fab fa-cc-visa text-blue-500"></i>
                        </div>
                        <div class="bg-gray-800 p-2 rounded flex items-center justify-center">
                            <i class="fab fa-cc-mastercard text-red-500"></i>
                        </div>
                        <div class="bg-gray-800 p-2 rounded flex items-center justify-center col-span-3">
                            <i class="fab fa-cc-paypal text-blue-400 mr-2"></i>
                            <span class="text-xs">PayPal</span>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="border-t border-gray-800 mt-8 pt-8 text-center text-gray-400">
                <p>&copy; 2023 Belibee Honey. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <!-- WhatsApp Floating Button -->
    <a href="https://wa.me/6288806030355" target="_blank" class="fixed bottom-6 right-6 w-14 h-14 bg-green-500 hover:bg-green-600 text-white rounded-full flex items-center justify-center shadow-lg transition z-50 animate-bounce">
        <i class="fab fa-whatsapp text-2xl"></i>
    </a>

    <script>
        // FAQ Toggle
        document.querySelectorAll('.faq-question').forEach(button => {
            button.addEventListener('click', () => {
                const answer = button.nextElementSibling;
                const icon = button.querySelector('i');
                
                answer.classList.toggle('hidden');
                icon.classList.toggle('fa-chevron-down');
                icon.classList.toggle('fa-chevron-up');
            });
        });

        // Counter animation
        function animateCounter() {
            const counters = document.querySelectorAll('.counter');
            counters.forEach(counter => {
                const target = +counter.getAttribute('data-count');
                const count = +counter.innerText;
                const increment = target / 50;
                
                if (count < target) {
                    counter.innerText = Math.ceil(count + increment);
                    setTimeout(() => animateCounter(), 20);
                } else {
                    counter.innerText = target;
                }
            });
        }

        // Intersection Observer for animations
        document.addEventListener('DOMContentLoaded', function() {
            // Animate counter when stats section is in view
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        animateCounter();
                        observer.unobserve(entry.target);
                    }
                });
            }, { threshold: 0.5 });
            
            const statsSection = document.querySelector('.bg-white');
            if (statsSection) {
                observer.observe(statsSection);
            }
            
            // Add fade-in animation to sections
            const sectionObserver = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('animate-fadeIn');
                    }
                });
            }, { threshold: 0.1 });
            
            document.querySelectorAll('section').forEach(section => {
                sectionObserver.observe(section);
            });
        });
    </script>
</body>
</html>

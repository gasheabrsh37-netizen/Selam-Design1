<html lang="am">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Selam Design</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Noto+Serif+Ethiopic:wght@300;400;700&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Poppins', 'Noto Serif Ethiopic', sans-serif; background-color: #fcfbfa; }
    </style>
</head>
<body class="text-gray-900 antialiased">

    <!-- Header / Navigation -->
    <header class="sticky top-0 z-50 bg-white/80 backdrop-blur-md border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
            <!-- Logo Section (Photo insert ready) -->
            <div class="flex items-center gap-3">
                <div class="w-12 h-12 rounded-full bg-amber-900/10 flex items-center justify-center overflow-hidden border border-amber-800/20">
                    <!-- የሎጎ ፎቶ እዚህ ይገባል (src ላይ የሎጎውን ሊንክ ያድርጉት) -->
                    <img src="https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?auto=format&fit=crop&q=80&w=100" alt="Logo" class="w-full h-full object-cover">
                </div>
                <div class="flex flex-col">
                    <span class="text-xl font-bold tracking-widest text-gray-900">SELAM DESIGN</span>
                    <span class="text-[9px] tracking-[0.3em] text-amber-700 uppercase font-semibold -mt-1">ሰላም ዲዛይን</span>
                </div>
            </div>
            
            <nav class="hidden md:flex space-x-8 text-xs uppercase tracking-wider font-medium text-gray-500">
                <a href="#home" class="hover:text-amber-800 transition">ዋና ገጽ</a>
                <a href="#gallery" class="hover:text-amber-800 transition">ካታሎግ</a>
                <a href="#contact" class="hover:text-amber-800 transition">አድራሻ</a>
            </nav>

            <a href="#gallery" class="bg-amber-900 text-white text-xs uppercase tracking-wider px-6 py-3 rounded-none hover:bg-black transition">
                Explore Lookbook
            </a>
        </div>
    </header>

    <!-- Hero Section (Big Photo Display) -->
    <section id="home" class="relative w-full h-[85vh] bg-gray-900 overflow-hidden">
        <!-- Main Brand Cover Photo -->
        <img src="https://images.unsplash.com/photo-1549064482-6779ba3292fe?auto=format&fit=crop&q=80&w=1600" alt="Featured Design" class="w-full h-full object-cover opacity-80">
        <div class="absolute inset-0 bg-gradient-to-t from-black/70 via-black/20 to-transparent flex items-end">
            <div class="max-w-7xl mx-auto w-full px-6 pb-16 text-white space-y-4">
                <span class="text-xs uppercase tracking-[0.4em] text-amber-400 block font-semibold">New Collection</span>
                <h1 class="text-3xl sm:text-5xl font-light tracking-wide max-w-2xl border-l-2 border-amber-500 pl-4">
                    ባህላዊ ውበት ከዘመናዊ ፋሽን ጋር።
                </h1>
                <div class="pt-2">
                    <a href="#gallery" class="inline-block bg-white text-gray-900 text-xs uppercase tracking-wider px-8 py-3.5 hover:bg-amber-500 hover:text-white transition font-medium">
                        View Designs
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Catalog / Gallery Section -->
    <section id="gallery" class="max-w-7xl mx-auto px-6 py-20">
        <!-- Section Title (Short & Clean) -->
        <div class="flex flex-col md:flex-row md:items-end justify-between border-b border-gray-200 pb-6 mb-12">
            <div>
                <span class="text-xs uppercase tracking-widest text-amber-700 font-semibold block mb-1">Collection</span>
                <h2 class="text-2xl font-bold text-gray-900 tracking-wide">የተሰሩ ስራዎችና ዋጋቸው</h2>
            </div>
            <!-- Simple Filters -->
            <div class="flex space-x-3 mt-4 md:mt-0 text-xs uppercase tracking-wider">
                <button onclick="filterItems('all')" class="filter-btn px-4 py-2 bg-amber-900 text-white font-medium">ሁሉንም</button>
                <button onclick="filterItems('bahlawi')" class="filter-btn px-4 py-2 bg-white text-gray-500 border border-gray-200 hover:bg-gray-50">ባህላዊ</button>
                <button onclick="filterItems('zemenawi')" class="filter-btn px-4 py-2 bg-white text-gray-500 border border-gray-200 hover:bg-gray-50">ዘመናዊ</button>
            </div>
        </div>

        <!-- Clean Product Grid -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-10">
            
            <!-- Item 1 -->
            <div class="catalog-item group flex flex-col" data-cat="bahlawi">
                <div class="aspect-[3/4] overflow-hidden bg-gray-100 relative mb-4">
                    <img src="https://images.unsplash.com/photo-1617627143750-d86bc21e42bb?auto=format&fit=crop&q=80&w=800" alt="Design 1" class="w-full h-full object-cover group-hover:scale-102 transition duration-500">
                    <span class="absolute top-3 left-3 bg-white/95 text-gray-900 text-[10px] uppercase tracking-widest px-2.5 py-1 font-medium">ባህላዊ</span>
                </div>
                <div class="flex items-start justify-between">
                    <div>
                        <h3 class="font-medium text-gray-900 text-base">የሀበሻ ቀሚስ ዲዛይን</h3>
                        <span class="text-amber-900 font-semibold text-sm block mt-0.5">8,500 ETB</span>
                    </div>
                    <button onclick="openModal('የሀበሻ ቀሚስ ዲዛይን', '8,500 ETB')" class="border border-gray-900 text-gray-900 hover:bg-gray-900 hover:text-white text-xs uppercase tracking-wider px-4 py-2 transition font-medium">
                        እዘዝ
                    </button>
                </div>
            </div>

            <!-- Item 2 -->
            <div class="catalog-item group flex flex-col" data-cat="zemenawi">
                <div class="aspect-[3/4] overflow-hidden bg-gray-100 relative mb-4">
                    <img src="https://images.unsplash.com/photo-1595777457583-95e059d581b8?auto=format&fit=crop&q=80&w=800" alt="Design 2" class="w-full h-full object-cover group-hover:scale-102 transition duration-500">
                    <span class="absolute top-3 left-3 bg-white/95 text-gray-900 text-[10px] uppercase tracking-widest px-2.5 py-1 font-medium">ዘመናዊ</span>
                </div>
                <div class="flex items-start justify-between">
                    <div>
                        <h3 class="font-medium text-gray-900 text-base">ዘመናዊ የምሽት ልብስ</h3>
                        <span class="text-amber-900 font-semibold text-sm block mt-0.5">6,200 ETB</span>
                    </div>
                    <button onclick="openModal('ዘመናዊ የምሽት ልብስ', '6,200 ETB')" class="border border-gray-900 text-gray-900 hover:bg-gray-900 hover:text-white text-xs uppercase tracking-wider px-4 py-2 transition font-medium">
                        እዘዝ
                    </button>
                </div>
            </div>

            <!-- Item 3 -->
            <div class="catalog-item group flex flex-col" data-cat="bahlawi">
                <div class="aspect-[3/4] overflow-hidden bg-gray-100 relative mb-4">
                    <img src="https://images.unsplash.com/photo-1583391733956-3750e0ff4e8b?auto=format&fit=crop&q=80&w=800" alt="Design 3" class="w-full h-full object-cover group-hover:scale-102 transition duration-500">
                    <span class="absolute top-3 left-3 bg-white/95 text-gray-900 text-[10px] uppercase tracking-widest px-2.5 py-1 font-medium">ባህላዊ</span>
                </div>
                <div class="flex items-start justify-between">
                    <div>
                        <h3 class="font-medium text-gray-900 text-base">የባህልና ዘመናዊ ሽፎን</h3>
                        <span class="text-amber-900 font-semibold text-sm block mt-0.5">4,800 ETB</span>
                    </div>
                    <button onclick="openModal('የባህልና ዘመናዊ ሽፎን', '4,800 ETB')" class="border border-gray-900 text-gray-900 hover:bg-gray-900 hover:text-white text-xs uppercase tracking-wider px-4 py-2 transition font-medium">
                        እዘዝ
                    </button>
                </div>
            </div>

        </div>
    </section>

    <!-- Footer / Contacts -->
    <footer id="contact" class="bg-zinc-950 text-gray-400 py-16 border-t border-zinc-900">
        <div class="max-w-7xl mx-auto px-6 grid grid-cols-1 md:grid-cols-2 gap-12 justify-between">
            <div class="space-y-4">
                <span class="text-lg font-bold text-white tracking-widest block">SELAM DESIGN</span>
                <p class="text-xs max-w-xs leading-relaxed text-gray-500">አዲስ አበባ, ኢትዮጵያ</p>
            </div>
            <div class="flex flex-col md:items-end justify-center space-y-3">
                <span class="text-xs uppercase tracking-widest font-semibold text-white">Contact & Order</span>
                <span class="text-sm font-medium text-amber-500"><i class="fas fa-phone mr-2"></i> +251 911 22 33 44</span>
                <div class="flex space-x-6 pt-2">
                    <a href="#" class="hover:text-white transition text-lg"><i class="fab fa-instagram"></i></a>
                    <a href="#" class="hover:text-white transition text-lg"><i class="fab fa-telegram-plane"></i></a>
                    <a href="#" class="hover:text-white transition text-lg"><i class="fab fa-whatsapp"></i></a>
                </div>
            </div>
        </div>
        <div class="max-w-7xl mx-auto px-6 pt-12 mt-12 border-t border-zinc-900 text-center text-[10px] tracking-wider text-gray-600">
            &copy; 2026 SELAM DESIGN. All Rights Reserved.
        </div>
    </footer>

    <!-- Simplified Checkout Modal -->
    <div id="orderModal" class="fixed inset-0 bg-black/70 backdrop-blur-sm z-50 flex items-center justify-center hidden opacity-0 transition-opacity duration-300">
        <div class="bg-white rounded-none max-w-sm w-full p-8 mx-4 relative transform scale-95 transition-transform duration-300">
            <button onclick="closeModal()" class="absolute top-4 right-4 text-gray-400 hover:text-gray-900">
                <i class="fas fa-times text-lg"></i>
            </button>
            
            <h3 class="text-lg font-bold tracking-wide text-gray-900 mb-6 uppercase border-b border-gray-100 pb-2">Order Request</h3>
            
            <div class="mb-8">
                <span id="modalItemName" class="text-xl font-medium text-gray-900 block">--</span>
                <span id="modalItemPrice" class="text-amber-900 font-semibold text-base block mt-1">--</span>
            </div>

            <div class="flex flex-col gap-3">
                <a id="telegramBtn" href="#" target="_blank" class="w-full bg-[#26a5e4] text-white text-xs uppercase tracking-wider py-3.5 text-center font-medium hover:bg-opacity-90 transition flex items-center justify-center gap-2">
                    <i class="fab fa-telegram-plane text-sm"></i> Telegram
                </a>
                <a id="whatsappBtn" href="#" target="_blank" class="w-full bg-[#25D366] text-white text-xs uppercase tracking-wider py-3.5 text-center font-medium hover:bg-opacity-90 transition flex items-center justify-center gap-2">
                    <i class="fab fa-whatsapp text-sm"></i> WhatsApp
                </a>
            </div>
        </div>
    </div>

    <!-- UI Logic -->
    <script>
        function filterItems(category) {
            const items = document.querySelectorAll('.catalog-item');
            const buttons = document.querySelectorAll('.filter-btn');
            
            buttons.forEach(btn => {
                btn.classList.remove('bg-amber-900', 'text-white');
                btn.classList.add('bg-white', 'text-gray-500', 'border', 'border-gray-200');
            });
            event.target.classList.remove('bg-white', 'text-gray-500', 'border', 'border-gray-200');
            event.target.classList.add('bg-amber-900', 'text-white');

            items.forEach(item => {
                if (category === 'all' || item.getAttribute('data-cat') === category) {
                    item.style.display = 'flex';
                } else {
                    item.style.display = 'none';
                }
            });
        }

        const modal = document.getElementById('orderModal');
        
        function openModal(name, price) {
            document.getElementById('modalItemName').innerText = name;
            document.getElementById('modalItemPrice').innerText = price;
            
            const telegramUser = "SelamDesign_Username"; // የቴሌግራም ዩዘርኔም እዚህ ይተካ
            const whatsappNumber = "251911223344"; // የዋትስአፕ ስልክ ቁጥር እዚህ ይተካ
            
            const msg = encodeURIComponent(`ሰላም! ይህንን ዲዛይን ማዘዝ እፈልጋለሁ:\n\nዲዛይን: ${name}\nዋጋ: ${price}`);
            
            document.getElementById('telegramBtn').href = `https://t.me/${telegramUser}?text=${msg}`;
            document.getElementById('whatsappBtn').href = `https://wa.me/${whatsappNumber}?text=${msg}`;
            
            modal.classList.remove('hidden');
            setTimeout(() => {
                modal.classList.remove('opacity-0');
                modal.querySelector('div').classList.remove('scale-95');
            }, 10);
        }

        function closeModal() {
            modal.classList.add('opacity-0');
            modal.querySelector('div').classList.add('scale-95');
            setTimeout(() => modal.classList.add('hidden'), 300);
        }

        window.onclick = function(e) { if (e.target == modal) closeModal(); }
    </script>
</body>
</html>

#<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Shenji New Village - Hướng Dẫn</title>
    <!-- Thư viện Tailwind CSS để tạo giao diện đẹp nhanh chóng -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font chữ Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@500;700&family=Nunito:wght@400;700&display=swap" rel="stylesheet">
    <style>
        /* Thiết lập Font chữ */
        body {
            font-family: 'Nunito', sans-serif;
            overflow: hidden; /* Ngăn cuộn ở body chính để xử lý chuyển trang mượt mà */
            background-color: #ffffff;
        }

        /* CẤU TRÚC PAGE SLIDER */
        #app {
            position: relative;
            width: 100vw;
            height: 100vh;
            overflow: hidden;
        }

        /* Lớp chung cho các trang */
        .page {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            overflow-y: auto; /* Cho phép cuộn nội dung bên trong trang */
            transition: transform 0.5s cubic-bezier(0.33, 1, 0.68, 1); /* Hiệu ứng chuyển động mượt */
            background-color: white;
            -webkit-overflow-scrolling: touch; /* Cuộn mượt trên iOS */
        }

        /* TRẠNG THÁI VỊ TRÍ BAN ĐẦU */
        #home-page {
            z-index: 10;
            transform: translateX(0);
        }

        #detail-page {
            z-index: 20;
            transform: translateX(100%); /* Ẩn bên phải màn hình */
            box-shadow: -20px 0 50px rgba(0,0,0,0.1); /* Đổ bóng ngăn cách giữa 2 trang */
        }

        /* KHI MỞ TRANG CHI TIẾT */
        .show-detail #home-page {
            transform: translateX(-20%); /* Hiệu ứng Parallax: trang chủ lùi nhẹ */
            filter: brightness(0.9);
        }
        .show-detail #detail-page {
            transform: translateX(0); /* Trang chi tiết trượt vào giữa */
        }

        /* TÙY CHỈNH THANH CUỘN (SCROLLBAR) CHO ĐẸP HƠN */
        ::-webkit-scrollbar { width: 4px; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 4px; }
        ::-webkit-scrollbar-track { background: transparent; }

        /* HIỆU ỨNG RIPPLE (SÓNG NƯỚC KHI CLICK) */
        .ripple-container {
            position: relative;
            overflow: hidden;
            isolation: isolate;
        }
        .ripple {
            position: absolute;
            border-radius: 50%;
            transform: scale(0);
            animation: ripple 0.6s linear;
            background-color: rgba(0, 0, 0, 0.05);
            pointer-events: none; /* Không chặn click chuột */
        }
        @keyframes ripple {
            to { transform: scale(4); opacity: 0; }
        }

        /* HIỆU ỨNG HOVER NÚT QUAY LẠI */
        .btn-back:hover span {
            transform: translateX(-4px);
        }
    </style>
</head>
<body>

    <div id="app">
        
        <!-- === TRANG CHỦ (MÀU TRẮNG) === -->
        <div id="home-page" class="page bg-white flex flex-col items-center pt-16 pb-10 px-6">
            
            <!-- Tiêu đề chính -->
            <div class="text-center mb-12 animate-fade-in">
                <h1 class="font-[Noto Sans TC] text-5xl md:text-6xl font-bold text-gray-800 mb-3 tracking-wider">審計新村</h1>
                <div class="w-16 h-1 bg-gray-800 mx-auto mb-4"></div>
                <p class="text-gray-500 text-lg uppercase tracking-widest">Shenji New Village</p>
            </div>

            <!-- Menu Lựa Chọn (A, B, C, D) -->
            <div class="w-full max-w-md space-y-4">
                
                <!-- Mục A -->
                <div onclick="openPage('A')" class="ripple-container group cursor-pointer bg-white border border-gray-200 rounded-2xl p-6 shadow-[0_4px_20px_rgba(0,0,0,0.03)] hover:shadow-[0_10px_30px_rgba(0,0,0,0.08)] hover:border-red-200 transition-all duration-300 transform hover:-translate-y-1 flex items-center justify-between">
                    <div class="flex items-center gap-4">
                        <div class="w-12 h-12 rounded-full bg-red-50 text-red-500 flex items-center justify-center font-bold text-xl group-hover:bg-red-500 group-hover:text-white transition-colors">A</div>
                        <div>
                            <h3 class="text-lg font-bold text-gray-800">Khu Vực A</h3>
                            <p class="text-xs text-gray-400">Chủ đề One Piece</p>
                        </div>
                    </div>
                    <span class="text-gray-300 group-hover:translate-x-1 transition-transform">➔</span>
                </div>

                <!-- Mục B -->
                <div onclick="openPage('B')" class="ripple-container group cursor-pointer bg-white border border-gray-200 rounded-2xl p-6 shadow-[0_4px_20px_rgba(0,0,0,0.03)] hover:shadow-[0_10px_30px_rgba(0,0,0,0.08)] hover:border-orange-200 transition-all duration-300 transform hover:-translate-y-1 flex items-center justify-between">
                    <div class="flex items-center gap-4">
                        <div class="w-12 h-12 rounded-full bg-orange-50 text-orange-500 flex items-center justify-center font-bold text-xl group-hover:bg-orange-500 group-hover:text-white transition-colors">B</div>
                        <div>
                            <h3 class="text-lg font-bold text-gray-800">Khu Vực B</h3>
                            <p class="text-xs text-gray-400">Chủ đề Naruto</p>
                        </div>
                    </div>
                    <span class="text-gray-300 group-hover:translate-x-1 transition-transform">➔</span>
                </div>

                <!-- Mục C -->
                <div onclick="openPage('C')" class="ripple-container group cursor-pointer bg-white border border-gray-200 rounded-2xl p-6 shadow-[0_4px_20px_rgba(0,0,0,0.03)] hover:shadow-[0_10px_30px_rgba(0,0,0,0.08)] hover:border-green-200 transition-all duration-300 transform hover:-translate-y-1 flex items-center justify-between">
                    <div class="flex items-center gap-4">
                        <div class="w-12 h-12 rounded-full bg-green-50 text-green-500 flex items-center justify-center font-bold text-xl group-hover:bg-green-500 group-hover:text-white transition-colors">C</div>
                        <div>
                            <h3 class="text-lg font-bold text-gray-800">Khu Vực C</h3>
                            <p class="text-xs text-gray-400">Chủ đề Hunter</p>
                        </div>
                    </div>
                    <span class="text-gray-300 group-hover:translate-x-1 transition-transform">➔</span>
                </div>

                <!-- Mục D -->
                <div onclick="openPage('D')" class="ripple-container group cursor-pointer bg-white border border-gray-200 rounded-2xl p-6 shadow-[0_4px_20px_rgba(0,0,0,0.03)] hover:shadow-[0_10px_30px_rgba(0,0,0,0.08)] hover:border-purple-200 transition-all duration-300 transform hover:-translate-y-1 flex items-center justify-between">
                    <div class="flex items-center gap-4">
                        <div class="w-12 h-12 rounded-full bg-purple-50 text-purple-500 flex items-center justify-center font-bold text-xl group-hover:bg-purple-500 group-hover:text-white transition-colors">D</div>
                        <div>
                            <h3 class="text-lg font-bold text-gray-800">Khu Vực D</h3>
                            <p class="text-xs text-gray-400">Chủ đề Dragon Ball</p>
                        </div>
                    </div>
                    <span class="text-gray-300 group-hover:translate-x-1 transition-transform">➔</span>
                </div>

            </div>

            <!-- Trang trí chân trang -->
            <div class="mt-auto pt-10 opacity-30">
                <svg width="100" height="40" viewBox="0 0 100 40" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <path d="M0 40H100V38H0V40ZM10 30H90V28H10V30ZM20 20H80V18H20V20Z" fill="#333"/>
                </svg>
            </div>
        </div>

        <!-- === TRANG CHI TIẾT (SẼ THAY ĐỔI MÀU TÙY MỤC) === -->
        <div id="detail-page" class="page flex flex-col">
            
            <!-- Header điều hướng cố định -->
            <div class="sticky top-0 z-30 flex items-center p-4 backdrop-blur-md bg-white/30 border-b border-white/20">
                <button onclick="closePage()" class="btn-back flex items-center gap-2 px-4 py-2 rounded-full bg-white/80 hover:bg-white shadow-sm text-gray-700 transition-all cursor-pointer">
                    <span class="transition-transform duration-300 text-lg">❮</span>
                    <span class="text-sm font-bold">Quay lại</span>
                </button>
                <span id="header-title" class="ml-auto font-bold text-gray-800 opacity-60 mr-2"></span>
            </div>

            <!-- Nội dung chính -->
            <div class="flex-grow px-6 py-8 max-w-2xl mx-auto w-full">
                
                <!-- Tiêu đề mục -->
                <h1 id="detail-title" class="font-[Noto Sans TC] text-4xl font-bold text-gray-900 mb-8 leading-tight"></h1>

                <!-- Card 1: Đi như thế nào -->
                <div class="mb-6 bg-white/70 backdrop-blur-sm p-6 rounded-2xl shadow-sm border border-white/50 hover:shadow-md transition-shadow">
                    <div class="flex items-center gap-3 mb-3">
                        <div class="text-2xl">📍</div>
                        <h2 class="text-xl font-bold text-gray-800">Đi như thế nào?</h2>
                    </div>
                    <p id="text-go" class="text-gray-600 leading-relaxed"></p>
                </div>

                <!-- Card 2: Ở đó có gì -->
                <div class="mb-6 bg-white/70 backdrop-blur-sm p-6 rounded-2xl shadow-sm border border-white/50 hover:shadow-md transition-shadow">
                    <div class="flex items-center gap-3 mb-3">
                        <div class="text-2xl">👀</div>
                        <h2 class="text-xl font-bold text-gray-800">Ở đó có gì?</h2>
                    </div>
                    <p id="text-what" class="text-gray-600 leading-relaxed mb-4"></p>
                    <div class="w-full h-48 rounded-xl bg-gray-200 overflow-hidden">
                        <img id="detail-image" src="" class="w-full h-full object-cover hover:scale-105 transition-transform duration-700" alt="Minh họa">
                    </div>
                </div>

                <!-- Card 3: Làm được gì -->
                <div class="mb-12 bg-white/70 backdrop-blur-sm p-6 rounded-2xl shadow-sm border border-white/50 hover:shadow-md transition-shadow">
                    <div class="flex items-center gap-3 mb-3">
                        <div class="text-2xl">✨</div>
                        <h2 class="text-xl font-bold text-gray-800">Làm được gì?</h2>
                    </div>
                    <ul id="list-do" class="space-y-3 text-gray-600">
                        <!-- Danh sách hoạt động sẽ được thêm vào đây bằng Javascript -->
                    </ul>
                </div>

                <div class="text-center pb-8 opacity-50 text-sm font-medium">
                    Cảm ơn đã xem
                </div>
            </div>
        </div>

    </div>

    <script>
        // --- CƠ SỞ DỮ LIỆU NỘI DUNG (Tiếng Việt) ---
        const contents = {
            'A': {
                title: "Khu Vực A (One Piece)",
                color: "#fff1f2", // Màu hồng phấn nhạt
                go: "Đi lên cầu thang gỗ dẫn đến dãy nhà bên trái. Khu vực này nằm cạnh quán cà phê Dolce.",
                what: "Không gian mang đậm chất tự do của biển cả. Bạn sẽ thấy những bức tường gạch đỏ cổ kính kết hợp với cờ hải tặc cách điệu.",
                whatImg: "https://placehold.co/600x400/e11d48/ffffff?text=One+Piece+Zone",
                do: [
                    "Check-in tại cột buồm giả lập.",
                    "Thưởng thức bánh su kem hình trái ác quỷ.",
                    "Ngồi chill tại ban công tầng 2 ngắm dòng người."
                ]
            },
            'B': {
                title: "Khu Vực B (Naruto)",
                color: "#fff7ed", // Màu cam nhạt
                go: "Đi thẳng qua cổng chính, rẽ phải vào khu chợ trời. Khu vực này nằm dưới tán cây cổ thụ lớn.",
                what: "Nơi tập trung các gian hàng thủ công mỹ nghệ. Không khí nhộn nhịp như một ngôi làng Ninja thu nhỏ.",
                whatImg: "https://placehold.co/600x400/ea580c/ffffff?text=Naruto+Zone",
                do: [
                    "Ăn mì Ramen tại xe đẩy gỗ.",
                    "Mua quà lưu niệm hình phi tiêu thủ công.",
                    "Xem biểu diễn nhạc cụ đường phố."
                ]
            },
            'C': {
                title: "Khu Vực C (Hunter)",
                color: "#f0fdf4", // Màu xanh lá nhạt
                go: "Nằm ở phía sau khu làng, nơi có nhiều cây xanh và dây leo bao phủ.",
                what: "Một khu vườn bí mật yên tĩnh, trưng bày các loại cây cảnh (Terrarium) và sinh vật nhỏ.",
                whatImg: "https://placehold.co/600x400/16a34a/ffffff?text=Hunter+Zone",
                do: [
                    "Tham gia workshop làm vườn.",
                    "Tìm kiếm các 'kho báu' ẩn giấu trong cửa hàng.",
                    "Thư giãn với trà thảo mộc organic."
                ]
            },
            'D': {
                title: "Khu Vực D (Dragon Ball)",
                color: "#f5f3ff", // Màu tím nhạt
                go: "Khu vực sân thượng nối liền các tòa nhà. Cần đi cầu thang sắt xoắn ốc để lên.",
                what: "Tầm nhìn thoáng đãng nhất làng. Trang trí với các khối cầu tròn phát sáng vào buổi tối.",
                whatImg: "https://placehold.co/600x400/7c3aed/ffffff?text=Dragon+Ball+Zone",
                do: [
                    "Săn ảnh hoàng hôn cực đẹp.",
                    "Tìm đủ 7 con dấu (stamps) rải rác.",
                    "Viết điều ước lên thẻ gỗ treo tại đây."
                ]
            }
        };

        // --- LOGIC ĐIỀU KHIỂN ---
        const app = document.getElementById('app');
        const detailPage = document.getElementById('detail-page');

        // Hàm mở trang chi tiết
        function openPage(id) {
            const data = contents[id];
            if(!data) return;

            // 1. Điền dữ liệu vào trang chi tiết
            document.getElementById('header-title').innerText = id;
            document.getElementById('detail-title').innerText = data.title;
            document.getElementById('text-go').innerText = data.go;
            document.getElementById('text-what').innerText = data.what;
            document.getElementById('detail-image').src = data.whatImg;
            
            // Tạo danh sách "Làm được gì"
            const list = document.getElementById('list-do');
            list.innerHTML = '';
            data.do.forEach(item => {
                const li = document.createElement('li');
                li.className = "flex items-start gap-2";
                li.innerHTML = `<span class="text-gray-400 mt-1">•</span><span>${item}</span>`;
                list.appendChild(li);
            });

            // 2. Thay đổi màu nền trang chi tiết theo chủ đề
            detailPage.style.backgroundColor = data.color;

            // 3. Kích hoạt hiệu ứng chuyển trang
            app.classList.add('show-detail');
            
            // Cuộn trang lên đầu để người dùng thấy tiêu đề
            detailPage.scrollTop = 0;
        }

        // Hàm đóng trang chi tiết (Quay lại)
        function closePage() {
            app.classList.remove('show-detail');
        }

        // Hiệu ứng Click Ripple (Tạo sóng khi click vào thẻ)
        document.addEventListener('click', function(e) {
            const target = e.target.closest('.ripple-container');
            if (target) {
                const ripple = document.createElement('div');
                ripple.classList.add('ripple');
                
                // Tính toán vị trí click
                const rect = target.getBoundingClientRect();
                const size = Math.max(rect.width, rect.height);
                
                ripple.style.width = ripple.style.height = size + 'px';
                ripple.style.left = (e.clientX - rect.left - size/2) + 'px';
                ripple.style.top = (e.clientY - rect.top - size/2) + 'px';
                
                target.appendChild(ripple);
                
                // Xóa hiệu ứng sau khi chạy xong
                setTimeout(() => ripple.remove(), 600);
            }
        });
    </script>
</body>
</html>


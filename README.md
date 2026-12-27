<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Quảng Cáo Liên Việt Miền Trung | Thiết Kế & Thi Công Bảng Hiệu Đà Nẵng - quangcaolienviet.com</title>
    <meta name="description" content="Quảng cáo Liên Việt Miền Trung - Chuyên thiết kế, gia công và thi công bảng hiệu chữ nổi Mica, Inox, Hộp đèn, LED ma trận, Neon Sign, mặt dựng Alu tại 297B Tôn Đức Thắng, Hòa Khánh, Đà Nẵng. Hotline: 0368.034.221.">

    <!-- Ảnh thumbnail (Open Graph / Zalo / Facebook) lấy từ logo trang web khi gửi link -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://quangcaolienviet.com/">
    <meta property="og:title" content="Quảng Cáo Liên Việt Miền Trung - quangcaolienviet.com">
    <meta property="og:description" content="Chuyên thiết kế & thi công bảng hiệu quảng cáo, chữ nổi, hộp đèn, đèn LED, mặt dựng Alu uy tín tại Đà Nẵng. Hotline: 0368.034.221.">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1vdBtUA7QzMoWAtfuAlxh9W-s2awog4Lg&sz=w1000">
    <meta property="og:image:width" content="1000">
    <meta property="og:image:height" content="1000">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Quảng Cáo Liên Việt Miền Trung - quangcaolienviet.com">
    <meta name="twitter:description" content="Thiết kế & thi công bảng hiệu quảng cáo trọn gói tại Đà Nẵng - Hotline: 0368.034.221.">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1vdBtUA7QzMoWAtfuAlxh9W-s2awog4Lg&sz=w1000">
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1vdBtUA7QzMoWAtfuAlxh9W-s2awog4Lg&sz=w256">

    <!-- Font Inter & Tailwind CSS -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Cấu hình màu sắc đồng bộ logo Liên Việt & Flatsome -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            DEFAULT: '#C61D23', /* Đỏ thương hiệu nổi bật */
                            dark: '#9E1419',
                            light: '#FDECEC',
                        },
                        navy: {
                            DEFAULT: '#162447', /* Xanh đậm sang trọng cân bằng màu logo */
                            light: '#233563',
                        },
                        gold: {
                            DEFAULT: '#EAB308',
                            dark: '#CA8A04',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Chống tràn viền ngang và lệch sang phải trên mọi thiết bị */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            margin: 0;
            padding: 0;
            font-family: 'Inter', sans-serif;
            color: #222222;
            background-color: #FFFFFF;
            scroll-behavior: smooth;
        }

        /* Chiều ngang giao diện trên máy tính bằng 98% màn hình, căn giữa hoàn hảo */
        .site-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }
        @media (min-width: 1024px) {
            .site-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* Tỷ lệ khung Banner chuẩn: Điện thoại 300x250px, Máy tính 1920x1000px */
        .hero-slider-box {
            position: relative;
            width: 100%;
            aspect-ratio: 300 / 250;
            overflow: hidden;
            border-radius: 10px;
            background-color: #162447;
        }
        @media (min-width: 768px) {
            .hero-slider-box {
                aspect-ratio: 1920 / 1000;
                border-radius: 12px;
            }
        }

        /* Hiệu ứng trượt mượt giữa 2 banner */
        .hero-slides-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
        }
        .hero-slide {
            flex: 0 0 100%;
            width: 100%;
            height: 100%;
            position: relative;
            overflow: hidden;
        }

        /* Dropdown menu Flatsome */
        .nav-dropdown-parent:hover .nav-dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }
        .nav-dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
        }

        /* Tiêu đề Section phong cách UXBuilder Flatsome đơn giản dễ dựng lại */
        .flatsome-section-title {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #ECECEC;
            padding-bottom: 8px;
            margin-bottom: 16px;
            gap: 8px;
        }
        .flatsome-section-title h2 {
            position: relative;
            margin: 0;
            font-weight: 700;
            text-transform: uppercase;
            color: #162447;
            letter-spacing: 0.01em;
        }
        .flatsome-section-title h2::after {
            content: "";
            position: absolute;
            left: 0;
            bottom: -10px;
            width: 100%;
            height: 2px;
            background-color: #C61D23;
        }

        /* Thẻ sản phẩm Flatsome chuẩn: chữ nhỏ, rõ ràng, không tràn/cắt mất chữ */
        .fl-product-card {
            background: #FFFFFF;
            border: 1px solid #ECECEC;
            border-radius: 8px;
            overflow: hidden;
            transition: box-shadow 0.25s ease, transform 0.25s ease;
            display: flex;
            flex-direction: column;
            height: 100%;
        }
        .fl-product-card:hover {
            box-shadow: 0 8px 22px rgba(22, 36, 71, 0.09);
            transform: translateY(-2px);
        }
        .fl-product-img-wrap {
            position: relative;
            width: 100%;
            aspect-ratio: 4 / 3;
            overflow: hidden;
            background-color: #F4F5F7;
        }
        .fl-product-img-wrap img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.4s ease;
            display: block;
        }
        .fl-product-card:hover .fl-product-img-wrap img {
            transform: scale(1.05);
        }

        /* Nhãn giảm giá % chuẩn Flatsome ở góc trái bên trên */
        .fl-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            background-color: #C61D23;
            color: #FFFFFF;
            font-size: 11px;
            font-weight: 700;
            line-height: 1;
            width: 38px;
            height: 38px;
            border-radius: 9999px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 6px rgba(198, 29, 35, 0.35);
        }
        @media (max-width: 640px) {
            .fl-sale-badge {
                width: 34px;
                height: 34px;
                font-size: 10px;
                top: 6px;
                left: 6px;
            }
        }

        /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn và không cắt thiếu chữ */
        .fl-product-title {
            font-size: 12.5px;
            line-height: 1.4;
            font-weight: 500;
            color: #222222;
            word-break: break-word;
            overflow-wrap: break-word;
        }
        @media (min-width: 768px) {
            .fl-product-title {
                font-size: 13.5px;
            }
        }

        /* Ẩn thanh cuộn nhưng vẫn cuộn mượt danh mục mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Hiệu ứng nhịp nhẹ cho nút Hotline nổi bật */
        @keyframes softPulse {
            0% { box-shadow: 0 0 0 0 rgba(198, 29, 35, 0.55); }
            70% { box-shadow: 0 0 0 11px rgba(198, 29, 35, 0); }
            100% { box-shadow: 0 0 0 0 rgba(198, 29, 35, 0); }
        }
        .pulse-hotline {
            animation: softPulse 2s infinite;
        }

        /* Khoảng trống dưới cùng trên điện thoại cho thanh nút liên hệ cố định */
        @media (max-width: 767px) {
            body {
                padding-bottom: 62px;
            }
        }
    </style>
</head>
<body class="bg-white text-gray-800 antialiased">

    <!-- =========================================================
         HEADER 2 HÀNG CHUẨN FLATSOME (KHÔNG THANH UXBUILDER, KHÔNG NÚT GỌI NGAY)
         Hàng trên: Logo gọn nhỏ | Thanh tìm kiếm | Giỏ hàng
         Hàng dưới: Danh mục viết liền trên 1 hàng, không xuống dòng tên danh mục
    ========================================================= -->
    <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-gray-100 w-full">
        <!-- HÀNG 1: Logo + Tìm kiếm + Giỏ hàng -->
        <div class="site-container py-2 md:py-2.5">
            <div class="flex items-center justify-between gap-2 md:gap-4 w-full">
                <!-- Nút mở menu trên điện thoại + Logo gọn nhỏ -->
                <div class="flex items-center gap-2 shrink-0">
                    <button id="mobileMenuBtn" type="button" aria-label="Mở menu danh mục"
                        class="lg:hidden p-2 rounded-lg text-navy hover:bg-gray-100 transition">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
                        </svg>
                    </button>
                    <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
                        <img src="https://drive.google.com/thumbnail?id=1vdBtUA7QzMoWAtfuAlxh9W-s2awog4Lg&sz=w400"
                             alt="Logo Quảng Cáo Liên Việt Miền Trung"
                             onerror="handleImgError(this, '1vdBtUA7QzMoWAtfuAlxh9W-s2awog4Lg', 'LIEN VIET')"
                             class="h-9 sm:h-10 md:h-11 w-auto max-w-[125px] sm:max-w-[145px] object-contain rounded">
                        <div class="hidden sm:flex flex-col leading-tight">
                            <span class="text-xs md:text-sm font-extrabold text-brand tracking-tight uppercase">Liên Việt Miền Trung</span>
                            <span class="text-[10px] md:text-[11px] font-medium text-gray-500">quangcaolienviet.com</span>
                        </div>
                    </a>
                </div>

                <!-- Thanh tìm kiếm sản phẩm ở giữa -->
                <div class="flex-1 max-w-xl relative">
                    <form id="searchForm" class="flex items-center w-full">
                        <input id="searchInput" type="text"
                               placeholder="Tìm bảng hiệu, chữ nổi, hộp đèn..."
                               class="w-full bg-gray-100 hover:bg-gray-50 focus:bg-white border border-gray-200 focus:border-brand rounded-l-full py-1.5 sm:py-2 pl-3.5 pr-2 text-xs sm:text-sm text-gray-800 outline-none transition">
                        <button type="submit" aria-label="Tìm kiếm"
                                class="bg-brand hover:bg-brand-dark text-white px-3 sm:px-4 py-1.5 sm:py-2 rounded-r-full border border-brand transition flex items-center justify-center shrink-0">
                            <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z"/>
                            </svg>
                        </button>
                    </form>
                    <!-- Kết quả gợi ý tìm kiếm nhanh -->
                    <div id="searchResultsBox" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-gray-200 rounded-xl shadow-xl z-50 max-h-80 overflow-y-auto"></div>
                </div>

                <!-- Nút Giỏ hàng chuẩn Flatsome -->
                <div class="shrink-0 flex items-center">
                    <button id="openCartBtn" type="button"
                            class="flex items-center gap-1.5 sm:gap-2 px-2.5 sm:px-3.5 py-1.5 sm:py-2 rounded-full border border-gray-200 hover:border-brand hover:text-brand bg-white transition text-navy">
                        <div class="relative">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/>
                            </svg>
                            <span id="cartCountBadge" class="absolute -top-2 -right-2 bg-brand text-white text-[10px] font-bold min-w-[17px] h-[17px] px-1 rounded-full flex items-center justify-center">0</span>
                        </div>
                        <span class="hidden md:inline text-xs font-semibold whitespace-nowrap">Giỏ hàng</span>
                    </button>
                </div>
            </div>
        </div>

        <!-- HÀNG 2: THANH DANH MỤC (Trên máy tính viết liền 1 hàng chữ nhỏ gọn, tuyệt đối không xuống dòng tên danh mục) -->
        <nav class="bg-navy text-white border-t border-navy-light w-full">
            <div class="site-container">
                <!-- Danh mục máy tính (lg trở lên): 1 hàng duy nhất, chữ nhỏ gọn, whitespace-nowrap -->
                <ul class="hidden lg:flex items-center justify-center flex-nowrap gap-1 xl:gap-3 py-0 m-0 list-none w-full">
                    <li class="shrink-0">
                        <a href="#trang-chu" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:text-gold transition">Trang chủ</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#gioi-thieu" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:text-gold transition">Giới thiệu</a>
                    </li>
                    <li class="shrink-0 relative nav-dropdown-parent">
                        <a href="#dich-vu" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:text-gold transition">
                            <span>Dịch vụ / Loại bảng hiệu</span>
                            <svg class="w-3 h-3 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <!-- Menu xổ xuống chuẩn Flatsome -->
                        <div class="nav-dropdown-menu absolute left-0 top-full w-72 bg-white text-gray-800 rounded-b-xl shadow-xl border border-gray-100 py-2 z-50">
                            <a href="#cat-chu-noi" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand whitespace-nowrap transition">Bảng hiệu chữ nổi</a>
                            <a href="#cat-hop-den" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand whitespace-nowrap transition">Bảng hiệu hộp đèn</a>
                            <a href="#cat-led-dien-tu" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand whitespace-nowrap transition">Bảng hiệu đèn LED &amp; Điện tử</a>
                            <a href="#cat-mat-dung-noi-that" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand whitespace-nowrap transition">Mặt dựng &amp; Trang trí nội ngoại thất</a>
                            <a href="#cat-theo-nganh-nghe" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand whitespace-nowrap transition">Dịch vụ theo ngành nghề</a>
                        </div>
                    </li>
                    <li class="shrink-0 relative nav-dropdown-parent">
                        <a href="#du-an" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:text-gold transition">
                            <span>Dự án đã làm</span>
                            <svg class="w-3 h-3 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown-menu absolute left-0 top-full w-64 bg-white text-gray-800 rounded-b-xl shadow-xl border border-gray-100 py-2 z-50">
                            <a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand whitespace-nowrap transition">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                            <a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand whitespace-nowrap transition">Hộp đèn / LED vẫy</a>
                            <a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand whitespace-nowrap transition">Backdrop lễ tân / Văn phòng</a>
                            <a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-brand-light hover:text-brand whitespace-nowrap transition">Chữ nổi nghệ thuật / Neon Sign</a>
                        </div>
                    </li>
                    <li class="shrink-0">
                        <a href="#bang-gia" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:text-gold transition">Bảng giá</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#tin-tuc" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:text-gold transition">Tin tức</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#lien-he" class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:text-gold transition">Liên hệ</a>
                    </li>
                </ul>

                <!-- Thanh danh mục nhanh gọn đẹp trên điện thoại & máy tính bảng (cuộn ngang mượt, không vỡ dòng) -->
                <div class="flex lg:hidden items-center gap-1.5 overflow-x-auto no-scrollbar py-2">
                    <a href="#trang-chu" class="shrink-0 px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand text-[11px] font-semibold uppercase whitespace-nowrap transition">Trang chủ</a>
                    <a href="#gioi-thieu" class="shrink-0 px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand text-[11px] font-semibold uppercase whitespace-nowrap transition">Giới thiệu</a>
                    <a href="#dich-vu" class="shrink-0 px-2.5 py-1 rounded-full bg-brand text-white text-[11px] font-semibold uppercase whitespace-nowrap transition">Dịch vụ / Bảng hiệu</a>
                    <a href="#du-an" class="shrink-0 px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand text-[11px] font-semibold uppercase whitespace-nowrap transition">Dự án đã làm</a>
                    <a href="#bang-gia" class="shrink-0 px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand text-[11px] font-semibold uppercase whitespace-nowrap transition">Bảng giá</a>
                    <a href="#tin-tuc" class="shrink-0 px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand text-[11px] font-semibold uppercase whitespace-nowrap transition">Tin tức</a>
                    <a href="#lien-he" class="shrink-0 px-2.5 py-1 rounded-full bg-white/10 hover:bg-brand text-[11px] font-semibold uppercase whitespace-nowrap transition">Liên hệ</a>
                </div>
            </div>
        </nav>
    </header>

    <!-- =========================================================
         MENU TRƯỢT TRÊN ĐIỆN THOẠI (MOBILE DRAWER)
    ========================================================= -->
    <div id="mobileDrawerBackdrop" class="fixed inset-0 bg-black/50 z-50 hidden transition-opacity"></div>
    <aside id="mobileDrawer" class="fixed top-0 left-0 h-full w-72 max-w-[85vw] bg-white z-50 transform -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between p-4 border-b border-gray-100 bg-navy text-white">
            <span class="font-bold text-sm uppercase tracking-wide">Danh mục website</span>
            <button id="closeMobileMenuBtn" type="button" aria-label="Đóng menu" class="p-1.5 rounded-lg hover:bg-white/10">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto py-2">
            <a href="#trang-chu" class="mobile-nav-link block px-4 py-2.5 text-sm font-semibold text-navy hover:bg-brand-light hover:text-brand border-b border-gray-50">TRANG CHỦ</a>
            <a href="#gioi-thieu" class="mobile-nav-link block px-4 py-2.5 text-sm font-semibold text-navy hover:bg-brand-light hover:text-brand border-b border-gray-50">GIỚI THIỆU</a>
            <div class="border-b border-gray-50">
                <a href="#dich-vu" class="mobile-nav-link block px-4 py-2.5 text-sm font-semibold text-brand bg-brand-light/40">DỊCH VỤ / LOẠI BẢNG HIỆU</a>
                <div class="pl-5 pb-2 space-y-1 bg-gray-50/70">
                    <a href="#cat-chu-noi" class="mobile-nav-link block px-3 py-1.5 text-xs font-medium text-gray-700 hover:text-brand">• Bảng hiệu chữ nổi</a>
                    <a href="#cat-hop-den" class="mobile-nav-link block px-3 py-1.5 text-xs font-medium text-gray-700 hover:text-brand">• Bảng hiệu hộp đèn</a>
                    <a href="#cat-led-dien-tu" class="mobile-nav-link block px-3 py-1.5 text-xs font-medium text-gray-700 hover:text-brand">• Bảng hiệu đèn LED &amp; Điện tử</a>
                    <a href="#cat-mat-dung-noi-that" class="mobile-nav-link block px-3 py-1.5 text-xs font-medium text-gray-700 hover:text-brand">• Mặt dựng &amp; Trang trí nội ngoại thất</a>
                    <a href="#cat-theo-nganh-nghe" class="mobile-nav-link block px-3 py-1.5 text-xs font-medium text-gray-700 hover:text-brand">• Dịch vụ theo ngành nghề</a>
                </div>
            </div>
            <a href="#du-an" class="mobile-nav-link block px-4 py-2.5 text-sm font-semibold text-navy hover:bg-brand-light hover:text-brand border-b border-gray-50">DỰ ÁN ĐÃ LÀM</a>
            <a href="#bang-gia" class="mobile-nav-link block px-4 py-2.5 text-sm font-semibold text-navy hover:bg-brand-light hover:text-brand border-b border-gray-50">BẢNG GIÁ</a>
            <a href="#tin-tuc" class="mobile-nav-link block px-4 py-2.5 text-sm font-semibold text-navy hover:bg-brand-light hover:text-brand border-b border-gray-50">TIN TỨC</a>
            <a href="#lien-he" class="mobile-nav-link block px-4 py-2.5 text-sm font-semibold text-navy hover:bg-brand-light hover:text-brand">LIÊN HỆ</a>
        </div>
        <div class="p-4 border-t border-gray-100 bg-gray-50 text-xs text-gray-600 space-y-1">
            <p class="font-bold text-navy">Quảng Cáo Liên Việt Miền Trung</p>
            <p>297B Tôn Đức Thắng, P. Hòa Khánh, Tp. Đà Nẵng</p>
            <p class="font-semibold text-brand">Hotline/Zalo: 0368.034.221</p>
        </div>
    </aside>

    <!-- =========================================================
         NỘI DUNG CHÍNH TRANG CHỦ
    ========================================================= -->
    <main id="trang-chu" class="w-full">

        <!-- =========================================================
             SECTION 1: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY)
             Tỷ lệ máy tính: 1920 x 1000 px | Điện thoại: 300 x 250 px
             Hình ảnh & chữ nằm gọn bên trong banner, chữ nổi bật và cách xa viền
        ========================================================= -->
        <section class="site-container pt-2.5 sm:pt-3 md:pt-4 pb-4 md:pb-6">
            <div class="hero-slider-box shadow-lg group" id="heroSlider">
                <div class="hero-slides-track" id="heroSlidesTrack">

                    <!-- BANNER 1 -->
                    <div class="hero-slide">
                        <!-- Ảnh nền công trình thực tế -->
                        <img src="https://drive.google.com/thumbnail?id=1856xO4qWJLIeBDevXRJIc91undKpDHOY&sz=w1600"
                             alt="Quảng Cáo Liên Việt Miền Trung Đà Nẵng"
                             onerror="handleImgError(this, '1856xO4qWJLIeBDevXRJIc91undKpDHOY', 'QUANG CAO LIEN VIET')"
                             class="absolute inset-0 w-full h-full object-cover object-center">
                        <!-- Lớp phủ tương phản cao giúp chữ cực kỳ nổi bật -->
                        <div class="absolute inset-0" style="background: linear-gradient(108deg, rgba(16, 26, 56, 0.93) 0%, rgba(22, 36, 71, 0.80) 56%, rgba(198, 29, 35, 0.45) 100%);"></div>

                        <!-- Vùng an toàn nội dung (cách xa viền banner trên cả điện thoại 300x250 và máy tính 1920x1000) -->
                        <div class="relative z-10 w-full h-full flex items-center px-7 py-5 sm:px-12 sm:py-8 md:px-20 md:py-12 lg:px-28 lg:py-16">
                            <div class="grid grid-cols-1 md:grid-cols-12 gap-4 md:gap-8 items-center w-full">
                                <div class="md:col-span-7 text-left space-y-2 sm:space-y-3 md:space-y-5">
                                    <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-gold drop-shadow">
                                        Quảng Cáo Liên Việt Miền Trung
                                    </p>
                                    <h1 class="text-base sm:text-2xl md:text-4xl lg:text-5xl xl:text-6xl font-extrabold text-white leading-tight drop-shadow-md">
                                        THIẾT KẾ &amp; THI CÔNG<br>
                                        <span class="text-gold">BẢNG HIỆU QUẢNG CÁO</span>
                                    </h1>
                                    <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-gray-100 leading-relaxed max-w-2xl drop-shadow">
                                        Chuyên chữ nổi Mica, Inox, mặt dựng Alu, hộp đèn và LED chuyên nghiệp tại Đà Nẵng. Khảo sát tận nơi, báo giá xưởng minh bạch.
                                    </p>
                                    <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                        <a href="#bao-gia-form"
                                           class="inline-flex items-center justify-center bg-brand hover:bg-brand-dark text-white font-bold text-[11px] sm:text-xs md:text-sm lg:text-base px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3.5 rounded-lg shadow-md transition">
                                            Nhận báo giá ngay
                                        </a>
                                        <a href="#dich-vu"
                                           class="inline-flex items-center justify-center bg-white/15 hover:bg-white/25 text-white border border-white/50 font-semibold text-[11px] sm:text-xs md:text-sm lg:text-base px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-6 md:py-3.5 rounded-lg backdrop-blur-sm transition">
                                            Xem mẫu bảng hiệu
                                        </a>
                                    </div>
                                </div>
                                <!-- Khung ảnh nổi bật trên máy tính (nằm trọn trong vùng an toàn banner) -->
                                <div class="hidden md:flex md:col-span-5 justify-end">
                                    <div class="w-full max-w-md rounded-2xl overflow-hidden border-2 border-white/30 shadow-2xl bg-navy/40 p-2 backdrop-blur-sm">
                                        <img src="https://drive.google.com/thumbnail?id=1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut&sz=w1000"
                                             alt="Chữ nổi mica vàng viền inox vàng gương"
                                             onerror="handleImgError(this, '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut', 'CHU NOI MICA')"
                                             class="w-full aspect-[4/3] object-cover rounded-xl">
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- BANNER 2 -->
                    <div class="hero-slide">
                        <!-- Ảnh nền công trình LED / Mặt dựng -->
                        <img src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w1600"
                             alt="Thi công mặt dựng Alu & hộp đèn Đà Nẵng"
                             onerror="handleImgError(this, '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc', 'MAT DUNG ALU')"
                             class="absolute inset-0 w-full h-full object-cover object-center">
                        <div class="absolute inset-0" style="background: linear-gradient(108deg, rgba(135, 16, 22, 0.93) 0%, rgba(22, 36, 71, 0.84) 58%, rgba(15, 23, 42, 0.70) 100%);"></div>

                        <!-- Vùng an toàn nội dung (cách xa viền banner) -->
                        <div class="relative z-10 w-full h-full flex items-center px-7 py-5 sm:px-12 sm:py-8 md:px-20 md:py-12 lg:px-28 lg:py-16">
                            <div class="grid grid-cols-1 md:grid-cols-12 gap-4 md:gap-8 items-center w-full">
                                <div class="md:col-span-7 text-left space-y-2 sm:space-y-3 md:space-y-5">
                                    <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-gold drop-shadow">
                                        Xưởng Sản Xuất Trực Tiếp Tại Hòa Khánh, Đà Nẵng
                                    </p>
                                    <h2 class="text-base sm:text-2xl md:text-4xl lg:text-5xl xl:text-6xl font-extrabold text-white leading-tight drop-shadow-md">
                                        HỘP ĐÈN - ĐÈN LED<br>
                                        <span class="text-gold">MẶT DỰNG ALU TRỌN GÓI</span>
                                    </h2>
                                    <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-gray-100 leading-relaxed max-w-2xl drop-shadow">
                                        Gia công chuẩn xác bằng CNC &amp; Laser. Thi công nhanh cho Spa, Quán Cafe, Shop thời trang, Văn phòng, Công ty.
                                    </p>
                                    <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                        <a href="#du-an"
                                           class="inline-flex items-center justify-center bg-gold hover:bg-gold-dark text-navy font-bold text-[11px] sm:text-xs md:text-sm lg:text-base px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3.5 rounded-lg shadow-md transition">
                                            Xem dự án đã làm
                                        </a>
                                        <a href="tel:0368034221"
                                           class="inline-flex items-center justify-center bg-white/15 hover:bg-white/25 text-white border border-white/50 font-semibold text-[11px] sm:text-xs md:text-sm lg:text-base px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-6 md:py-3.5 rounded-lg backdrop-blur-sm transition">
                                            Hotline: 0368.034.221
                                        </a>
                                    </div>
                                </div>
                                <!-- Khung ảnh nổi bật trên máy tính -->
                                <div class="hidden md:flex md:col-span-5 justify-end">
                                    <div class="w-full max-w-md rounded-2xl overflow-hidden border-2 border-white/30 shadow-2xl bg-navy/40 p-2 backdrop-blur-sm">
                                        <img src="https://drive.google.com/thumbnail?id=1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z&sz=w1000"
                                             alt="Thi công đèn Neon Sign LED nghệ thuật"
                                             onerror="handleImgError(this, '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z', 'NEON SIGN LED')"
                                             class="w-full aspect-[4/3] object-cover rounded-xl">
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                </div>

                <!-- Nút chuyển trái / phải gọn gàng sát mép ngoài vùng chữ -->
                <button id="prevSlideBtn" type="button" aria-label="Banner trước"
                        class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-brand text-white flex items-center justify-center transition">
                    <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M15 19l-7-7 7-7"/></svg>
                </button>
                <button id="nextSlideBtn" type="button" aria-label="Banner tiếp theo"
                        class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-brand text-white flex items-center justify-center transition">
                    <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M9 5l7 7-7 7"/></svg>
                </button>

                <!-- Dấu chấm chỉ báo slide nằm gọn phía dưới -->
                <div class="absolute bottom-2 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" data-slide="0" aria-label="Banner 1" class="hero-dot w-6 h-1.5 sm:w-8 sm:h-2 rounded-full bg-gold transition-all"></button>
                    <button type="button" data-slide="1" aria-label="Banner 2" class="hero-dot w-2.5 h-1.5 sm:w-3 sm:h-2 rounded-full bg-white/50 hover:bg-white transition-all"></button>
                </div>
            </div>
        </section>

        <!-- =========================================================
             SECTION 2: GIỚI THIỆU NGẮN + ẢNH CỬA HÀNG THỰC TẾ (UXBUILDER 2 CỘT)
        ========================================================= -->
        <section id="gioi-thieu" class="py-6 md:py-10 bg-gray-50 border-y border-gray-100">
            <div class="site-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-8 items-center">
                    <div class="lg:col-span-5">
                        <div class="rounded-xl overflow-hidden shadow-md border border-gray-200 bg-white">
                            <img src="https://drive.google.com/thumbnail?id=1856xO4qWJLIeBDevXRJIc91undKpDHOY&sz=w1000"
                                 alt="Cửa hàng Quảng cáo Liên Việt Miền Trung - 297B Tôn Đức Thắng, Đà Nẵng"
                                 onerror="handleImgError(this, '1856xO4qWJLIeBDevXRJIc91undKpDHOY', 'CUA HANG LIEN VIET')"
                                 class="w-full aspect-[16/10] object-cover block">
                        </div>
                    </div>
                    <div class="lg:col-span-7 space-y-3 md:space-y-4">
                        <div class="flatsome-section-title !mb-2">
                            <h2 class="text-sm sm:text-base md:text-lg">Về Quảng Cáo Liên Việt Miền Trung</h2>
                        </div>
                        <p class="text-xs sm:text-sm md:text-[15px] text-gray-700 leading-relaxed">
                            <strong>Quảng cáo Liên Việt Miền Trung</strong> (<span class="text-brand font-semibold">quangcaolienviet.com</span>) là đơn vị chuyên thiết kế, gia công và thi công trọn gói bảng hiệu quảng cáo, chữ nổi Mica – Inox, hộp đèn hút nổi, đèn LED ma trận, Neon Sign và ốp mặt dựng Alu tại Đà Nẵng cùng các tỉnh miền Trung.
                        </p>
                        <p class="text-xs sm:text-sm md:text-[15px] text-gray-700 leading-relaxed">
                            Với xưởng sản xuất trực tiếp tại <strong>297B Tôn Đức Thắng, P. Hòa Khánh, Tp. Đà Nẵng</strong>, chúng tôi cam kết vật tư chuẩn chất lượng, đường cắt CNC/Laser sắc nét, thi công đúng tiến độ và chế độ bảo hành chu đáo.
                        </p>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-1">
                            <div class="bg-white rounded-lg p-3 border border-gray-200 text-center">
                                <div class="text-base md:text-lg font-extrabold text-brand">Giá xưởng</div>
                                <div class="text-[11px] text-gray-500">Không qua trung gian</div>
                            </div>
                            <div class="bg-white rounded-lg p-3 border border-gray-200 text-center">
                                <div class="text-base md:text-lg font-extrabold text-navy">Miễn phí</div>
                                <div class="text-[11px] text-gray-500">Khảo sát &amp; tư vấn</div>
                            </div>
                            <div class="bg-white rounded-lg p-3 border border-gray-200 text-center">
                                <div class="text-base md:text-lg font-extrabold text-brand">Đúng hẹn</div>
                                <div class="text-[11px] text-gray-500">Thi công nhanh gọn</div>
                            </div>
                            <div class="bg-white rounded-lg p-3 border border-gray-200 text-center">
                                <div class="text-base md:text-lg font-extrabold text-navy">Bảo hành</div>
                                <div class="text-[11px] text-gray-500">Hỗ trợ tận tâm</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- =========================================================
             SECTION 3: DỊCH VỤ / LOẠI BẢNG HIỆU (CHUẨN FLATSOME)
             Điện thoại: 2 cột | Máy tính: 4 cột
             Giá gốc gạch ngang, giá khuyến mãi đậm, % giảm giá ở góc trái trên
        ========================================================= -->
        <section id="dich-vu" class="py-7 md:py-10 bg-white">
            <div class="site-container space-y-8 md:space-y-11">

                <!-- Bộ lọc nhanh danh mục gọn đẹp (UXBuilder Filter) -->
                <div class="flex items-center gap-1.5 sm:gap-2 overflow-x-auto no-scrollbar pb-1">
                    <button type="button" data-filter="all" class="cat-filter-btn shrink-0 px-3 py-1.5 rounded-full text-xs font-semibold bg-brand text-white transition whitespace-nowrap">Tất cả dịch vụ</button>
                    <button type="button" data-filter="chu-noi" class="cat-filter-btn shrink-0 px-3 py-1.5 rounded-full text-xs font-semibold bg-gray-100 text-navy hover:bg-brand hover:text-white transition whitespace-nowrap">Bảng hiệu chữ nổi</button>
                    <button type="button" data-filter="hop-den" class="cat-filter-btn shrink-0 px-3 py-1.5 rounded-full text-xs font-semibold bg-gray-100 text-navy hover:bg-brand hover:text-white transition whitespace-nowrap">Bảng hiệu hộp đèn</button>
                    <button type="button" data-filter="led-dien-tu" class="cat-filter-btn shrink-0 px-3 py-1.5 rounded-full text-xs font-semibold bg-gray-100 text-navy hover:bg-brand hover:text-white transition whitespace-nowrap">Đèn LED &amp; Điện tử</button>
                    <button type="button" data-filter="mat-dung-noi-that" class="cat-filter-btn shrink-0 px-3 py-1.5 rounded-full text-xs font-semibold bg-gray-100 text-navy hover:bg-brand hover:text-white transition whitespace-nowrap">Mặt dựng &amp; Nội ngoại thất</button>
                    <button type="button" data-filter="theo-nganh-nghe" class="cat-filter-btn shrink-0 px-3 py-1.5 rounded-full text-xs font-semibold bg-gray-100 text-navy hover:bg-brand hover:text-white transition whitespace-nowrap">Theo ngành nghề</button>
                </div>

                <!-- Vùng render 5 nhóm sản phẩm chuẩn Flatsome từ dữ liệu JS -->
                <div id="serviceCategoriesContainer" class="space-y-9 md:space-y-11"></div>

            </div>
        </section>

        <!-- =========================================================
             SECTION 4: DỰ ÁN ĐÃ LÀM (4 CÔNG TRÌNH THỰC TẾ)
        ========================================================= -->
        <section id="du-an" class="py-7 md:py-10 bg-gray-50 border-t border-gray-100">
            <div class="site-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base md:text-lg">Dự án đã làm</h2>
                    <a href="#bao-gia-form" class="text-xs font-semibold text-brand hover:underline whitespace-nowrap">Đặt thi công &rarr;</a>
                </div>
                <div id="projectsGrid" class="grid grid-cols-2 md:grid-cols-4 gap-3 md:gap-5"></div>
            </div>
        </section>

        <!-- =========================================================
             SECTION 5: BẢNG GIÁ THAM KHẢO (ĐƠN GIẢN, DỄ DỰNG TRÊN UXBUILDER)
        ========================================================= -->
        <section id="bang-gia" class="py-7 md:py-10 bg-white border-t border-gray-100">
            <div class="site-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base md:text-lg">Bảng giá thi công tham khảo</h2>
                    <a href="#bao-gia-form" class="text-xs font-semibold text-brand hover:underline whitespace-nowrap">Báo giá chi tiết &rarr;</a>
                </div>

                <div class="overflow-x-auto rounded-xl border border-gray-200 shadow-sm">
                    <table class="w-full text-left border-collapse text-xs sm:text-sm">
                        <thead>
                            <tr class="bg-navy text-white">
                                <th class="py-3 px-3 sm:px-4 font-semibold">Hạng mục bảng hiệu / Dịch vụ</th>
                                <th class="py-3 px-3 sm:px-4 font-semibold">Quy cách phổ biến</th>
                                <th class="py-3 px-3 sm:px-4 font-semibold text-right whitespace-nowrap">Đơn giá tham khảo</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-gray-100 bg-white">
                            <tr class="hover:bg-gray-50">
                                <td class="py-2.5 px-3 sm:px-4 font-semibold text-navy">Chữ nổi Mica có đèn / không đèn</td>
                                <td class="py-2.5 px-3 sm:px-4 text-gray-600">Mica Đài Loan 2-3mm, uốn chân nổi, LED module</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand whitespace-nowrap">950.000₫ - 1.650.000₫ /m²</td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-2.5 px-3 sm:px-4 font-semibold text-navy">Chữ nổi Inox 304 (vàng gương, trắng xước)</td>
                                <td class="py-2.5 px-3 sm:px-4 text-gray-600">Inox 304 chống gỉ, cắt laser fiber sắc nét</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand whitespace-nowrap">2.600.000₫ - 3.900.000₫ /m²</td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-2.5 px-3 sm:px-4 font-semibold text-navy">Hộp đèn bạt Hiflex / Bạt 3M</td>
                                <td class="py-2.5 px-3 sm:px-4 text-gray-600">Khung sắt mạ kẽm, viền V nhôm, đèn LED sáng đều</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand whitespace-nowrap">520.000₫ - 980.000₫ /m²</td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-2.5 px-3 sm:px-4 font-semibold text-navy">Hộp đèn Mica hút nổi (tròn, vuông, chữ nhật)</td>
                                <td class="py-2.5 px-3 sm:px-4 text-gray-600">Mica hút nổi 2 mặt, khung nhôm định hình, in UV</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand whitespace-nowrap">850.000₫ - 1.850.000₫ /bộ</td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-2.5 px-3 sm:px-4 font-semibold text-navy">Ốp mặt dựng Alu (Aluminium) ngoài trời</td>
                                <td class="py-2.5 px-3 sm:px-4 text-gray-600">Tấm Alu PVDF 3mm, khung sắt hộp mạ kẽm gia cố</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand whitespace-nowrap">550.000₫ - 780.000₫ /m²</td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-2.5 px-3 sm:px-4 font-semibold text-navy">Biển LED ma trận / Đèn Neon Sign LED</td>
                                <td class="py-2.5 px-3 sm:px-4 text-gray-600">Module P10/P5 siêu sáng hoặc dây LED Neon dẻo 12V</td>
                                <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand whitespace-nowrap">Liên hệ đo thực tế</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                <p class="mt-2.5 text-[11px] sm:text-xs text-gray-500 italic">
                    * Lưu ý: Đơn giá thực tế phụ thuộc vào kích thước, chất liệu và vị trí lắp đặt. Liên hệ Hotline/Zalo <strong class="text-brand">0368.034.221</strong> để được khảo sát và báo giá chính xác miễn phí.
                </p>
            </div>
        </section>

        <!-- =========================================================
             SECTION 6: DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ
        ========================================================= -->
        <section id="tin-tuc" class="py-7 md:py-10 bg-gray-50 border-t border-gray-100">
            <div class="site-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base md:text-lg">Tin tức &amp; Kiến thức quảng cáo</h2>
                    <div class="hidden sm:flex items-center gap-1.5">
                        <button type="button" data-news-cat="all" class="news-filter-btn px-2.5 py-1 rounded-full text-[11px] font-semibold bg-brand text-white transition">Tất cả</button>
                        <button type="button" data-news-cat="kinh-nghiem" class="news-filter-btn px-2.5 py-1 rounded-full text-[11px] font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand hover:text-brand transition">Kinh nghiệm</button>
                        <button type="button" data-news-cat="tu-van" class="news-filter-btn px-2.5 py-1 rounded-full text-[11px] font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand hover:text-brand transition">Tư vấn thiết kế</button>
                        <button type="button" data-news-cat="cong-trinh" class="news-filter-btn px-2.5 py-1 rounded-full text-[11px] font-semibold bg-white border border-gray-200 text-gray-700 hover:border-brand hover:text-brand transition">Tin công trình</button>
                    </div>
                </div>

                <!-- Danh mục bài viết trên mobile -->
                <div class="flex sm:hidden items-center gap-1.5 overflow-x-auto no-scrollbar mb-3">
                    <button type="button" data-news-cat="all" class="news-filter-btn shrink-0 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-brand text-white whitespace-nowrap">Tất cả</button>
                    <button type="button" data-news-cat="kinh-nghiem" class="news-filter-btn shrink-0 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-white border border-gray-200 text-gray-700 whitespace-nowrap">Kinh nghiệm</button>
                    <button type="button" data-news-cat="tu-van" class="news-filter-btn shrink-0 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-white border border-gray-200 text-gray-700 whitespace-nowrap">Tư vấn thiết kế</button>
                    <button type="button" data-news-cat="cong-trinh" class="news-filter-btn shrink-0 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-white border border-gray-200 text-gray-700 whitespace-nowrap">Tin công trình</button>
                </div>

                <div id="newsGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 md:gap-5"></div>
            </div>
        </section>

        <!-- =========================================================
             SECTION 7: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ
        ========================================================= -->
        <section id="bao-gia-form" class="py-7 md:py-10 bg-white border-t border-gray-100">
            <div class="site-container">
                <div class="rounded-2xl bg-navy text-white p-5 sm:p-7 md:p-9 shadow-lg overflow-hidden">
                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 md:gap-8 items-center">
                        <div class="lg:col-span-5 space-y-3">
                            <h2 class="text-lg sm:text-xl md:text-2xl font-extrabold uppercase tracking-tight text-white">
                                Gửi Yêu Cầu &amp; Nhận Báo Giá Nhanh
                            </h2>
                            <p class="text-xs sm:text-sm text-gray-200 leading-relaxed">
                                Để lại thông tin loại bảng hiệu bạn cần làm. Đội ngũ kỹ thuật của <strong>Quảng cáo Liên Việt Miền Trung</strong> sẽ liên hệ tư vấn chất liệu, lên phương án thiết kế và gửi báo giá chi tiết trong vòng 15 phút.
                            </p>
                            <div class="pt-2 space-y-2 text-xs sm:text-sm text-gray-100">
                                <p class="flex items-start gap-2">
                                    <span class="text-gold font-bold shrink-0">Địa chỉ:</span>
                                    <span>297B Tôn Đức Thắng, P. Hòa Khánh, Tp. Đà Nẵng</span>
                                </p>
                                <p class="flex items-center gap-2">
                                    <span class="text-gold font-bold shrink-0">Hotline / Zalo:</span>
                                    <a href="tel:0368034221" class="font-bold text-white hover:text-gold transition">0368.034.221</a>
                                </p>
                                <p class="flex items-center gap-2">
                                    <span class="text-gold font-bold shrink-0">Website:</span>
                                    <span>quangcaolienviet.com</span>
                                </p>
                            </div>
                        </div>

                        <div class="lg:col-span-7 bg-white text-gray-800 rounded-xl p-4 sm:p-6 shadow-md">
                            <form id="quoteForm" class="space-y-3">
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                    <div>
                                        <label for="qName" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                                        <input id="qName" type="text" required placeholder="Nhập họ tên của bạn"
                                               class="w-full border border-gray-300 focus:border-brand rounded-lg px-3 py-2 text-xs sm:text-sm outline-none">
                                    </div>
                                    <div>
                                        <label for="qPhone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                                        <input id="qPhone" type="tel" required placeholder="VD: 0368 034 221"
                                               class="w-full border border-gray-300 focus:border-brand rounded-lg px-3 py-2 text-xs sm:text-sm outline-none">
                                    </div>
                                </div>
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                    <div>
                                        <label for="qService" class="block text-xs font-semibold text-gray-700 mb-1">Loại bảng hiệu quan tâm</label>
                                        <select id="qService" class="w-full border border-gray-300 focus:border-brand rounded-lg px-3 py-2 text-xs sm:text-sm outline-none bg-white">
                                            <option value="Bảng hiệu chữ nổi (Mica, Inox, Tôn, Alu)">Bảng hiệu chữ nổi (Mica, Inox, Tôn, Alu)</option>
                                            <option value="Bảng hiệu hộp đèn (Hiflex, Mica hút nổi, Siêu mỏng, LED vẫy)">Bảng hiệu hộp đèn (Hiflex, Hút nổi, LED vẫy)</option>
                                            <option value="Bảng hiệu đèn LED & Điện tử (LED ma trận, Neon Sign, Màn hình LED)">Bảng hiệu đèn LED &amp; Điện tử</option>
                                            <option value="Mặt dựng Alu & Trang trí nội ngoại thất (CNC, Tranh 3D)">Mặt dựng Alu &amp; Trang trí nội ngoại thất</option>
                                            <option value="Bảng hiệu trọn gói theo ngành nghề (Spa, Cafe, Shop, Công ty)">Bảng hiệu trọn gói (Spa, Cafe, Shop, Công ty)</option>
                                        </select>
                                    </div>
                                    <div>
                                        <label for="qSize" class="block text-xs font-semibold text-gray-700 mb-1">Kích thước dự kiến (nếu có)</label>
                                        <input id="qSize" type="text" placeholder="VD: Ngang 4m x Cao 1.2m"
                                               class="w-full border border-gray-300 focus:border-brand rounded-lg px-3 py-2 text-xs sm:text-sm outline-none">
                                    </div>
                                </div>
                                <div>
                                    <label for="qNote" class="block text-xs font-semibold text-gray-700 mb-1">Yêu cầu chi tiết</label>
                                    <textarea id="qNote" rows="3" placeholder="Mô tả nội dung bảng hiệu, địa chỉ lắp đặt hoặc sản phẩm bạn đã chọn..."
                                              class="w-full border border-gray-300 focus:border-brand rounded-lg px-3 py-2 text-xs sm:text-sm outline-none"></textarea>
                                </div>
                                <button type="submit"
                                        class="w-full bg-brand hover:bg-brand-dark text-white font-bold text-xs sm:text-sm py-2.5 sm:py-3 rounded-lg shadow transition">
                                    GỬI YÊU CẦU BÁO GIÁ MIỄN PHÍ
                                </button>
                                <!-- Thông báo gửi thành công (không dùng alert) -->
                                <div id="quoteSuccessBox" class="hidden rounded-lg bg-green-50 border border-green-200 text-green-800 px-3.5 py-2.5 text-xs sm:text-sm font-medium"></div>
                            </form>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- =========================================================
             SECTION 8: GOOGLE MAPS & FANPAGE FACEBOOK NGOÀI TRANG CHỦ
        ========================================================= -->
        <section id="lien-he" class="py-7 md:py-10 bg-gray-50 border-t border-gray-100">
            <div class="site-container">
                <div class="flatsome-section-title">
                    <h2 class="text-sm sm:text-base md:text-lg">Liên hệ - Bản đồ &amp; Fanpage chính thức</h2>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-6 items-stretch">
                    <!-- CỘT TRÁI: BẢN ĐỒ GOOGLE MAPS TRỰC QUAN -->
                    <div class="lg:col-span-7 bg-white rounded-xl border border-gray-200 shadow-sm overflow-hidden flex flex-col">
                        <div class="p-3.5 sm:p-4 border-b border-gray-100 flex flex-wrap items-center justify-between gap-2">
                            <div>
                                <h3 class="text-xs sm:text-sm font-bold text-navy uppercase">Bản đồ cửa hàng tại Đà Nẵng</h3>
                                <p class="text-[11px] sm:text-xs text-gray-500">297B Tôn Đức Thắng, P. Hòa Khánh, Tp. Đà Nẵng</p>
                            </div>
                            <a href="https://www.google.com/maps/search/?api=1&query=297B+T%C3%B4n+%C4%90%E1%BB%A9c+Th%E1%BA%AFng,+H%C3%B2a+Kh%C3%A1nh,+%C4%90%C3%A0+N%E1%BA%B5ng"
                               target="_blank" rel="noopener noreferrer"
                               class="px-3 py-1.5 rounded-lg bg-brand text-white text-[11px] sm:text-xs font-semibold hover:bg-brand-dark transition whitespace-nowrap">
                                Mở Google Maps
                            </a>
                        </div>
                        <div class="w-full flex-1 min-h-[280px] sm:min-h-[340px] bg-gray-100">
                            <iframe
                                title="Bản đồ Quảng cáo Liên Việt Miền Trung - 297B Tôn Đức Thắng, Hòa Khánh, Đà Nẵng"
                                src="https://maps.google.com/maps?q=297B%20T%C3%B4n%20%C4%90%E1%BB%A9c%20Th%E1%BA%AFng%2C%20H%C3%B2a%20Kh%C3%A1nh%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full min-h-[280px] sm:min-h-[340px] border-0 block"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade">
                            </iframe>
                        </div>
                    </div>

                    <!-- CỘT PHẢI: FANPAGE FACEBOOK NGOÀI TRANG CHỦ -->
                    <div class="lg:col-span-5 bg-white rounded-xl border border-gray-200 shadow-sm overflow-hidden flex flex-col">
                        <div class="p-3.5 sm:p-4 border-b border-gray-100 flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2">
                                <svg class="w-5 h-5 text-[#1877F2] shrink-0" fill="currentColor" viewBox="0 0 24 24">
                                    <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/>
                                </svg>
                                <h3 class="text-xs sm:text-sm font-bold text-navy uppercase">Fanpage Facebook</h3>
                            </div>
                            <a href="https://www.facebook.com/profile.php?id=61556830077972"
                               target="_blank" rel="noopener noreferrer"
                               class="text-[11px] sm:text-xs font-semibold text-[#1877F2] hover:underline whitespace-nowrap">
                                Theo dõi trang &rarr;
                            </a>
                        </div>

                        <!-- Thẻ Fanpage trực quan kết hợp khung nhúng Facebook Page Plugin -->
                        <div class="p-4 flex-1 flex flex-col justify-between gap-4">
                            <div class="rounded-xl overflow-hidden border border-gray-200 bg-gray-50">
                                <!-- Ảnh bìa cửa hàng thực tế -->
                                <div class="relative h-32 sm:h-36 w-full overflow-hidden">
                                    <img src="https://drive.google.com/thumbnail?id=1856xO4qWJLIeBDevXRJIc91undKpDHOY&sz=w1000"
                                         alt="Ảnh bìa Fanpage Quảng cáo Liên Việt Miền Trung"
                                         onerror="handleImgError(this, '1856xO4qWJLIeBDevXRJIc91undKpDHOY', 'FANPAGE LIEN VIET')"
                                         class="w-full h-full object-cover">
                                    <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/25 to-transparent"></div>
                                    <div class="absolute bottom-2.5 left-3 right-3 flex items-center gap-2.5">
                                        <img src="https://drive.google.com/thumbnail?id=1vdBtUA7QzMoWAtfuAlxh9W-s2awog4Lg&sz=w256"
                                             alt="Avatar Fanpage Liên Việt"
                                             onerror="handleImgError(this, '1vdBtUA7QzMoWAtfuAlxh9W-s2awog4Lg', 'LV')"
                                             class="w-12 h-12 rounded-full border-2 border-white bg-white object-contain shrink-0 shadow">
                                        <div class="min-w-0 text-white">
                                            <p class="font-bold text-xs sm:text-sm truncate">Quảng Cáo Liên Việt Miền Trung</p>
                                            <p class="text-[11px] text-gray-200 truncate">Thiết kế &amp; Thi công bảng hiệu Đà Nẵng</p>
                                        </div>
                                    </div>
                                </div>
                                <div class="p-3 bg-white flex items-center justify-between gap-2">
                                    <a href="https://www.facebook.com/profile.php?id=61556830077972"
                                       target="_blank" rel="noopener noreferrer"
                                       class="flex-1 text-center bg-[#1877F2] hover:bg-[#1464CC] text-white text-xs font-semibold py-2 px-3 rounded-lg transition">
                                        Thích &amp; Xem Fanpage
                                    </a>
                                    <a href="https://www.facebook.com/profile.php?id=61556830077972"
                                       target="_blank" rel="noopener noreferrer"
                                       class="flex-1 text-center bg-gray-100 hover:bg-gray-200 text-gray-800 text-xs font-semibold py-2 px-3 rounded-lg transition">
                                        Nhắn tin Messenger
                                    </a>
                                </div>
                            </div>

                            <!-- Khung nhúng Facebook Page Plugin chính thức -->
                            <div class="w-full overflow-hidden rounded-lg border border-gray-100 bg-white">
                                <iframe
                                    title="Facebook Fanpage Quảng Cáo Liên Việt Miền Trung"
                                    src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D61556830077972&tabs=timeline&width=420&height=160&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                    class="w-full h-[160px] border-0 overflow-hidden block"
                                    scrolling="no"
                                    frameborder="0"
                                    allowfullscreen="true"
                                    allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                                </iframe>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- =========================================================
         FOOTER CHUẨN FLATSOME GỌN ĐẸP
    ========================================================= -->
    <footer class="bg-navy text-gray-200 pt-9 pb-6 border-t-4 border-brand w-full">
        <div class="site-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-7 border-b border-white/10">
                <!-- Cột 1: Thông tin thương hiệu -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5 bg-white/95 rounded-lg p-2 w-fit">
                        <img src="https://drive.google.com/thumbnail?id=1vdBtUA7QzMoWAtfuAlxh9W-s2awog4Lg&sz=w300"
                             alt="Logo Quảng cáo Liên Việt Miền Trung"
                             onerror="handleImgError(this, '1vdBtUA7QzMoWAtfuAlxh9W-s2awog4Lg', 'LIEN VIET')"
                             class="h-9 w-auto object-contain">
                    </div>
                    <h3 class="text-sm font-bold text-white uppercase">Quảng Cáo Liên Việt Miền Trung</h3>
                    <p class="text-xs text-gray-300 leading-relaxed">
                        Chuyên tư vấn, thiết kế, gia công và thi công bảng hiệu quảng cáo chuyên nghiệp tại Đà Nẵng &amp; khu vực Miền Trung.
                    </p>
                </div>

                <!-- Cột 2: Liên hệ -->
                <div class="space-y-2 text-xs">
                    <h4 class="text-sm font-bold text-white uppercase pb-1 border-b border-white/10">Thông tin liên hệ</h4>
                    <p><strong class="text-gold">Địa chỉ:</strong> 297B Tôn Đức Thắng, P. Hòa Khánh, Tp. Đà Nẵng</p>
                    <p><strong class="text-gold">Hotline / Zalo:</strong> <a href="tel:0368034221" class="hover:text-white font-semibold">0368.034.221</a></p>
                    <p><strong class="text-gold">Website:</strong> quangcaolienviet.com</p>
                    <p><strong class="text-gold">Fanpage:</strong> <a href="https://www.facebook.com/profile.php?id=61556830077972" target="_blank" rel="noopener noreferrer" class="hover:text-white underline">Quảng Cáo Liên Việt Miền Trung</a></p>
                </div>

                <!-- Cột 3: Dịch vụ bảng hiệu -->
                <div class="space-y-1.5 text-xs">
                    <h4 class="text-sm font-bold text-white uppercase pb-1 border-b border-white/10 mb-2">Loại bảng hiệu</h4>
                    <a href="#cat-chu-noi" class="block hover:text-gold transition">Bảng hiệu chữ nổi Mica, Inox, Tôn, Alu</a>
                    <a href="#cat-hop-den" class="block hover:text-gold transition">Bảng hiệu hộp đèn Hiflex, Hút nổi, LED vẫy</a>
                    <a href="#cat-led-dien-tu" class="block hover:text-gold transition">Bảng hiệu LED ma trận, Neon Sign, Màn hình LED</a>
                    <a href="#cat-mat-dung-noi-that" class="block hover:text-gold transition">Ốp mặt dựng Alu, Vách ngăn CNC, Tranh 3D</a>
                    <a href="#cat-theo-nganh-nghe" class="block hover:text-gold transition">Bảng hiệu Spa, Quán Cafe, Shop, Công ty</a>
                </div>

                <!-- Cột 4: Liên kết nhanh -->
                <div class="space-y-1.5 text-xs">
                    <h4 class="text-sm font-bold text-white uppercase pb-1 border-b border-white/10 mb-2">Hỗ trợ khách hàng</h4>
                    <a href="#gioi-thieu" class="block hover:text-gold transition">Giới thiệu công ty</a>
                    <a href="#du-an" class="block hover:text-gold transition">Dự án đã thi công</a>
                    <a href="#bang-gia" class="block hover:text-gold transition">Bảng giá thi công tham khảo</a>
                    <a href="#tin-tuc" class="block hover:text-gold transition">Tin tức &amp; Kinh nghiệm</a>
                    <a href="#bao-gia-form" class="block hover:text-gold transition">Đăng ký nhận báo giá</a>
                </div>
            </div>

            <div class="pt-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] sm:text-xs text-gray-400">
                <p>&copy; 2026 Quảng Cáo Liên Việt Miền Trung (quangcaolienviet.com). Bảo lưu mọi quyền.</p>
                <p>Thiết kế chuẩn UXBuilder Flatsome — Tối ưu trên điện thoại &amp; máy tính</p>
            </div>
        </div>
    </footer>

    <!-- =========================================================
         CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
         - Trên máy tính: Cột nút nổi bên phải dưới cùng
         - Trên điện thoại: Thanh liên hệ cố định 3 cột dưới cùng (không tràn viền)
    ========================================================= -->
    <!-- Nút nổi cho máy tính (md trở lên) -->
    <div class="hidden md:flex fixed right-4 bottom-6 z-40 flex-col items-end gap-2.5">
        <a href="https://zalo.me/0368034221" target="_blank" rel="noopener noreferrer"
           class="flex items-center gap-2 bg-[#0068FF] hover:bg-[#0054CC] text-white pl-3 pr-4 py-2 rounded-full shadow-lg transition transform hover:-translate-y-0.5">
            <span class="w-7 h-7 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center">Zalo</span>
            <span class="text-xs font-bold whitespace-nowrap">Chat Zalo</span>
        </a>
        <a href="https://www.facebook.com/profile.php?id=61556830077972" target="_blank" rel="noopener noreferrer"
           class="flex items-center gap-2 bg-[#1877F2] hover:bg-[#125CC0] text-white pl-3 pr-4 py-2 rounded-full shadow-lg transition transform hover:-translate-y-0.5">
            <span class="w-7 h-7 rounded-full bg-white text-[#1877F2] flex items-center justify-center">
                <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24"><path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/></svg>
            </span>
            <span class="text-xs font-bold whitespace-nowrap">Facebook</span>
        </a>
        <a href="tel:0368034221"
           class="pulse-hotline flex items-center gap-2 bg-brand hover:bg-brand-dark text-white pl-3 pr-4 py-2.5 rounded-full shadow-xl transition transform hover:-translate-y-0.5">
            <span class="w-7 h-7 rounded-full bg-white text-brand flex items-center justify-center">
                <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24"><path d="M6.62 10.79a15.053 15.053 0 006.59 6.59l2.2-2.2a1 1 0 011.01-.24c1.12.37 2.33.57 3.58.57a1 1 0 011 1V20a1 1 0 01-1 1C10.61 21 3 13.39 3 4a1 1 0 011-1h3.5a1 1 0 011 1c0 1.25.2 2.46.57 3.58a1 1 0 01-.25 1.01l-2.2 2.2z"/></svg>
            </span>
            <span class="text-xs font-extrabold whitespace-nowrap">0368.034.221</span>
        </a>
    </div>

    <!-- Thanh liên hệ nổi bật cho điện thoại (dưới md) -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-gray-200 shadow-[0_-4px_12px_rgba(0,0,0,0.08)] grid grid-cols-3 gap-1.5 px-2 py-2">
        <a href="tel:0368034221"
           class="flex items-center justify-center gap-1.5 bg-brand text-white py-2 px-2 rounded-lg text-[11px] font-bold shadow-sm">
            <svg class="w-3.5 h-3.5 shrink-0" fill="currentColor" viewBox="0 0 24 24"><path d="M6.62 10.79a15.053 15.053 0 006.59 6.59l2.2-2.2a1 1 0 011.01-.24c1.12.37 2.33.57 3.58.57a1 1 0 011 1V20a1 1 0 01-1 1C10.61 21 3 13.39 3 4a1 1 0 011-1h3.5a1 1 0 011 1c0 1.25.2 2.46.57 3.58a1 1 0 01-.25 1.01l-2.2 2.2z"/></svg>
            <span class="truncate">Hotline</span>
        </a>
        <a href="https://zalo.me/0368034221" target="_blank" rel="noopener noreferrer"
           class="flex items-center justify-center gap-1.5 bg-[#0068FF] text-white py-2 px-2 rounded-lg text-[11px] font-bold shadow-sm">
            <span class="bg-white text-[#0068FF] rounded px-1 text-[9px] font-extrabold leading-tight">Zalo</span>
            <span class="truncate">Chat Zalo</span>
        </a>
        <a href="https://www.facebook.com/profile.php?id=61556830077972" target="_blank" rel="noopener noreferrer"
           class="flex items-center justify-center gap-1.5 bg-[#1877F2] text-white py-2 px-2 rounded-lg text-[11px] font-bold shadow-sm">
            <svg class="w-3.5 h-3.5 shrink-0" fill="currentColor" viewBox="0 0 24 24"><path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/></svg>
            <span class="truncate">Facebook</span>
        </a>
    </div>

    <!-- =========================================================
         GIỎ HÀNG TRƯỢT CHUẨN FLATSOME (CART DRAWER)
    ========================================================= -->
    <div id="cartBackdrop" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 h-full w-80 sm:w-96 max-w-[92vw] bg-white z-50 transform translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between p-4 border-b border-gray-100 bg-navy text-white">
            <h3 class="font-bold text-sm uppercase tracking-wide">Giỏ hàng &amp; Dự toán</h3>
            <button id="closeCartBtn" type="button" aria-label="Đóng giỏ hàng" class="p-1.5 rounded-lg hover:bg-white/10">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
        </div>
        <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
        <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-gray-600">Tạm tính:</span>
                <span id="cartTotalPrice" class="font-extrabold text-brand text-base">0₫</span>
            </div>
            <button id="checkoutToQuoteBtn" type="button"
                    class="w-full bg-brand hover:bg-brand-dark text-white font-bold text-xs sm:text-sm py-2.5 rounded-lg transition">
                Gửi yêu cầu báo giá các mẫu đã chọn
            </button>
        </div>
    </aside>

    <!-- =========================================================
         MODAL XEM CHI TIẾT SẢN PHẨM / BÀI VIẾT (FLATSOME QUICK VIEW)
    ========================================================= -->
    <div id="detailModal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-4 bg-black/60">
        <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button id="closeDetailModalBtn" type="button" aria-label="Đóng"
                    class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-brand hover:text-white flex items-center justify-center text-gray-600 transition">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
            <div id="detailModalContent" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- Thông báo toast nhỏ gọn khi thêm giỏ hàng -->
    <div id="toastNotice" class="fixed top-20 right-4 z-50 hidden bg-navy text-white text-xs font-semibold px-4 py-2.5 rounded-lg shadow-xl border-l-4 border-gold"></div>

    <!-- =========================================================
         JAVASCRIPT: DỮ LIỆU SẢN PHẨM, DỰ ÁN, TIN TỨC, SLIDER 3S, GIỎ HÀNG & TÌM KIẾM
    ========================================================= -->
    <script>
        /* Hàm dự phòng tải ảnh Google Drive an toàn nhiều lớp */
        function handleImgError(img, fileId, label) {
            if (!img.dataset.triedLh3) {
                img.dataset.triedLh3 = '1';
                img.src = 'https://lh3.googleusercontent.com/d/' + fileId + '=w1000';
            } else if (!img.dataset.triedUc) {
                img.dataset.triedUc = '1';
                img.src = 'https://drive.google.com/uc?export=view&id=' + fileId;
            } else {
                img.onerror = null;
                img.src = 'https://placehold.co/600x450/f3f4f6/c61d23?text=' + encodeURIComponent(label || 'Lien+Viet');
            }
        }

        /* Định dạng tiền tệ VND chuẩn Flatsome */
        function formatVND(amount) {
            return Number(amount).toLocaleString('vi-VN') + '₫';
        }

        /* Tạo URL ảnh Google Drive tối ưu */
        function driveImg(id) {
            return 'https://drive.google.com/thumbnail?id=' + id + '&sz=w1000';
        }

        /* =========================================================
           DỮ LIỆU TOÀN BỘ 5 DANH MỤC DỊCH VỤ / LOẠI BẢNG HIỆU
        ========================================================= */
        const serviceGroups = [
            {
                key: 'chu-noi',
                anchor: 'cat-chu-noi',
                title: 'Bảng hiệu chữ nổi',
                products: [
                    {
                        id: 'sp-1',
                        name: 'Chữ nổi mica vàng, viền inox vàng gương',
                        subType: 'Chữ nổi Mica (có đèn / không đèn)',
                        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                        oldPrice: 1850000,
                        salePrice: 1550000,
                        unit: '/m²',
                        desc: 'Mặt chữ Mica vàng Đài Loan xuyên sáng kết hợp viền Inox vàng gương sang trọng, gắn LED âm hắt sáng ban đêm cực kỳ nổi bật.'
                    },
                    {
                        id: 'sp-2',
                        name: 'Chữ nổi inox vàng đồng 304',
                        subType: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
                        driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                        oldPrice: 3600000,
                        salePrice: 3050000,
                        unit: '/m²',
                        desc: 'Gia công từ Inox 304 cao cấp chống oxy hóa ngoài trời, cắt laser sắc nét, bề mặt bóng sang đẳng cấp cho showroom và công ty.'
                    },
                    {
                        id: 'sp-3',
                        name: 'Chữ Tôn Sơn Tĩnh Điện',
                        subType: 'Chữ nổi Tôn sơn tĩnh điện',
                        driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
                        oldPrice: 2400000,
                        salePrice: 1980000,
                        unit: '/m²',
                        desc: 'Chữ nổi tôn dày sơn tĩnh điện bền màu, chịu gió bão tốt tại miền Trung, lý tưởng cho bảng hiệu khổ lớn trên mái tòa nhà và nhà xưởng.'
                    },
                    {
                        id: 'sp-4',
                        name: 'Chữ nổi Alu',
                        subType: 'Chữ nổi Alu',
                        driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
                        oldPrice: 1450000,
                        salePrice: 1180000,
                        unit: '/m²',
                        desc: 'Chữ nổi cắt CNC từ tấm Aluminium nhẹ, cứng cáp, đa dạng màu sắc và tiết kiệm chi phí đầu tư cho cửa hàng.'
                    }
                ]
            },
            {
                key: 'hop-den',
                anchor: 'cat-hop-den',
                title: 'Bảng hiệu hộp đèn',
                products: [
                    {
                        id: 'sp-5',
                        name: 'Hộp đèn in bạt Hiflex',
                        subType: 'Hộp đèn bạt Hiflex / bạt 3M',
                        driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
                        oldPrice: 750000,
                        salePrice: 620000,
                        unit: '/m²',
                        desc: 'In kỹ thuật số độ phân giải cao trên bạt Hiflex xuyên sáng hoặc bạt 3M cao cấp, khung sắt mạ kẽm chắc chắn, chiếu sáng rõ nét về đêm.'
                    },
                    {
                        id: 'sp-6',
                        name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
                        subType: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
                        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                        oldPrice: 1350000,
                        salePrice: 1090000,
                        unit: '/bộ',
                        desc: 'Hộp đèn 2 mặt Mica hút nổi kích thước 40x60cm, khung nhôm định hình sơn tĩnh điện, in UV sắc nét thu hút người đi đường từ 2 chiều.'
                    },
                    {
                        id: 'sp-7',
                        name: 'Hộp đèn siêu mỏng',
                        subType: 'Hộp đèn siêu mỏng (tranh điện)',
                        driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
                        oldPrice: 1950000,
                        salePrice: 1650000,
                        unit: '/m²',
                        desc: 'Thiết kế khung nhôm nắp bật/hít nam châm siêu mỏng chỉ từ 1.5cm, thay tranh backlit film dễ dàng, phù hợp menu quán trà sữa, spa, rạp phim.'
                    },
                    {
                        id: 'sp-8',
                        name: 'Hộp Đèn LED Vẫy',
                        subType: 'Hộp đèn LED vẫy',
                        driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
                        oldPrice: 1650000,
                        salePrice: 1350000,
                        unit: '/bộ',
                        desc: 'Biển LED vẫy 2 mặt hiệu ứng nhấp nháy bắt mắt, tiết kiệm điện năng, tăng mạnh khả năng nhận diện cửa hàng vào buổi tối.'
                    }
                ]
            },
            {
                key: 'led-dien-tu',
                anchor: 'cat-led-dien-tu',
                title: 'Bảng hiệu đèn LED & Điện tử',
                products: [
                    {
                        id: 'sp-9',
                        name: 'Biển LED ma trận',
                        subType: 'Bảng hiệu LED ma trận (chạy chữ)',
                        driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                        oldPrice: 7200000,
                        salePrice: 6100000,
                        unit: '/m²',
                        desc: 'Bảng LED ma trận P10/P5 ngoài trời chống nước, thay đổi nội dung chạy chữ linh hoạt qua điện thoại WiFi, độ sáng cao.'
                    },
                    {
                        id: 'sp-10',
                        name: 'Thi công đèn Neon Sign LED',
                        subType: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
                        driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                        oldPrice: 1500000,
                        salePrice: 1250000,
                        unit: '/bộ',
                        desc: 'Uốn chữ và logo nghệ thuật bằng dây LED Neon Silicon 12V an toàn, không tỏa nhiệt, tạo góc check-in ấn tượng cho quán cafe, bar, shop.'
                    },
                    {
                        id: 'sp-11',
                        name: 'Màn hình LED quảng cáo',
                        subType: 'Màn hình LED quảng cáo',
                        driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
                        oldPrice: 14500000,
                        salePrice: 12800000,
                        unit: '/m²',
                        desc: 'Thi công màn hình LED Full Color trong nhà và ngoài trời, trình chiếu video quảng cáo sắc nét, độ bền cao và bảo hành tận nơi.'
                    }
                ]
            },
            {
                key: 'mat-dung-noi-that',
                anchor: 'cat-mat-dung-noi-that',
                title: 'Mặt dựng & Trang trí nội ngoại thất',
                products: [
                    {
                        id: 'sp-12',
                        name: 'Thi công tấm Alu',
                        subType: 'Ốp mặt dựng Alu (Aluminium)',
                        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                        oldPrice: 720000,
                        salePrice: 590000,
                        unit: '/m²',
                        desc: 'Ốp mặt dựng Aluminium phẳng đẹp, phay rãnh gập góc thẩm mỹ, kết cấu khung sắt mạ kẽm bền vững theo thời gian.'
                    },
                    {
                        id: 'sp-13',
                        name: 'Vách ngăn CNC',
                        subType: 'Vách ngăn CNC / Cắt khắc Laser',
                        driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
                        oldPrice: 1300000,
                        salePrice: 1050000,
                        unit: '/m²',
                        desc: 'Cắt hoa văn CNC trên tấm nhựa Pima, gỗ MDF, Alu chuẩn xác từng chi tiết, trang trí phòng khách, spa, nhà hàng và văn phòng.'
                    },
                    {
                        id: 'sp-14',
                        name: 'Tranh Dán Tường 3D',
                        subType: 'Tranh dán tường, decal kính văn phòng',
                        driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
                        oldPrice: 380000,
                        salePrice: 295000,
                        unit: '/m²',
                        desc: 'In UV tranh dán tường 3D vải lụa cao cấp và dán decal mờ kính văn phòng cắt logo thương hiệu sắc nét, thi công sạch sẽ.'
                    }
                ]
            },
            {
                key: 'theo-nganh-nghe',
                anchor: 'cat-theo-nganh-nghe',
                title: 'Dịch vụ theo ngành nghề',
                products: [
                    {
                        id: 'sp-15',
                        name: 'Bảng Quảng Cáo Spa',
                        subType: 'Bảng hiệu Spa / Thẩm mỹ viện',
                        driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                        oldPrice: 9500000,
                        salePrice: 7900000,
                        unit: '/trọn gói',
                        desc: 'Thiết kế bảng hiệu Spa & Thẩm mỹ viện sang trọng với chữ nổi Inox vàng gương, nền lam sóng/Alu tinh tế thu hút khách hàng cao cấp.'
                    },
                    {
                        id: 'sp-16',
                        name: 'Bảng hiệu Quán Cafe',
                        subType: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
                        driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
                        oldPrice: 7800000,
                        salePrice: 6500000,
                        unit: '/trọn gói',
                        desc: 'Thi công bảng hiệu Quán Cafe, Trà sữa, Nhà hàng phong cách hiện đại, kết hợp chữ nổi đèn sáng và hộp đèn vẫy nổi bật cả ngày lẫn đêm.'
                    },
                    {
                        id: 'sp-17',
                        name: 'Bảng hiệu Shop thời trang',
                        subType: 'Bảng hiệu Shop thời trang / Showroom',
                        driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
                        oldPrice: 8200000,
                        salePrice: 6900000,
                        unit: '/trọn gói',
                        desc: 'Mẫu bảng hiệu shop thời trang, showroom tinh giản, tôn vinh nhận diện thương hiệu và nâng tầm giá trị trưng bày sản phẩm.'
                    },
                    {
                        id: 'sp-18',
                        name: 'Bảng hiệu Công ty',
                        subType: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
                        driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
                        oldPrice: 6500000,
                        salePrice: 5400000,
                        unit: '/trọn gói',
                        desc: 'Thi công bảng hiệu công ty, bảng tên phòng ban, backdrop lễ tân và biển nhà xưởng chuyên nghiệp, đúng quy chuẩn nhận diện doanh nghiệp.'
                    }
                ]
            }
        ];

        /* Danh sách phẳng tất cả sản phẩm để tìm kiếm và thêm vào giỏ */
        const allProducts = serviceGroups.flatMap(g =>
            g.products.map(p => ({ ...p, groupTitle: g.title, groupKey: g.key }))
        );

        /* =========================================================
           DỮ LIỆU 4 DỰ ÁN ĐÃ LÀM THỰC TẾ
        ========================================================= */
        const projectsData = [
            {
                id: 'da-1',
                name: 'Quán sữa chua cô Tây',
                category: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
                driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
                desc: 'Thi công trọn gói mặt dựng Alu kết hợp bộ chữ nổi bắt mắt cho mặt tiền Quán sữa chua cô Tây, nổi bật thu hút thực khách.'
            },
            {
                id: 'da-2',
                name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
                category: 'Hộp đèn / LED vẫy',
                driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
                desc: 'Gia công lắp đặt hệ thống bảng hiệu hộp đèn nhận diện chuẩn thương hiệu cho Văn phòng bảo hiểm nhân thọ Hàn Quốc.'
            },
            {
                id: 'da-3',
                name: 'Backdrop Quầy Lễ Tân',
                category: 'Backdrop lễ tân / Văn phòng',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                desc: 'Thiết kế và lắp đặt Backdrop quầy lễ tân văn phòng kết hợp logo chữ nổi sang trọng, tạo ấn tượng chuyên nghiệp với đối tác.'
            },
            {
                id: 'da-4',
                name: 'Chữ nổi nghệ thuật',
                category: 'Chữ nổi nghệ thuật / Neon Sign',
                driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
                desc: 'Thi công bộ chữ nổi nghệ thuật kết hợp ánh sáng hiện đại, hoàn thiện tỉ mỉ từng đường nét theo thiết kế riêng của khách hàng.'
            }
        ];

        /* =========================================================
           DỮ LIỆU DANH MỤC BÀI VIẾT / TIN TỨC TRANG CHỦ
        ========================================================= */
        const newsData = [
            {
                id: 'tt-1',
                cat: 'kinh-nghiem',
                catLabel: 'Kinh nghiệm',
                date: '18/12/2026',
                title: 'So sánh chữ nổi Mica và chữ nổi Inox 304: Nên chọn loại nào?',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                excerpt: 'Phân tích độ bền, tính thẩm mỹ và chi phí giữa chữ nổi Mica có đèn và Inox vàng gương khi làm bảng hiệu ngoài trời tại Đà Nẵng.',
                body: 'Khi làm bảng hiệu mặt tiền tại khu vực miền Trung có nắng gió khắc nghiệt, việc chọn chất liệu chữ nổi rất quan trọng. Chữ nổi Mica Đài Loan có ưu điểm màu sắc tươi sáng, xuyên đèn tốt và chi phí hợp lý. Trong khi đó, chữ nổi Inox 304 vàng gương hoặc trắng xước nổi bật ở độ sang trọng, chống gỉ sét tuyệt đối. Giải pháp tối ưu được nhiều chủ shop tại Đà Nẵng lựa chọn hiện nay là kết hợp mặt Mica kết hợp viền Inox 304 vừa đẹp ban ngày vừa rực rỡ về đêm.'
            },
            {
                id: 'tt-2',
                cat: 'tu-van',
                catLabel: 'Tư vấn thiết kế',
                date: '12/12/2026',
                title: 'Kinh nghiệm làm bảng hiệu Spa & Quán Cafe thu hút khách từ xa',
                driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                excerpt: 'Gợi ý phối màu, chọn cỡ chữ và kết hợp hộp đèn hút nổi giúp mặt tiền Spa, Quán Cafe nổi bật giữa tuyến phố đông đúc.',
                body: 'Một bảng hiệu đẹp cho Spa hay Quán Cafe cần đảm bảo 3 yếu tố: dễ đọc trong 3 giây, đồng bộ phong cách nội thất và có điểm nhấn ánh sáng vào buổi tối. Ngoài bảng chính mặt tiền bằng mặt dựng Alu chữ nổi, việc bổ sung thêm 1 hộp đèn Mica hút nổi hoặc biển LED vẫy vuông góc mặt đường sẽ tăng tỷ lệ khách ghé quán lên rõ rệt.'
            },
            {
                id: 'tt-3',
                cat: 'cong-trinh',
                catLabel: 'Tin công trình',
                date: '05/12/2026',
                title: 'Hoàn thiện bảng hiệu mặt tiền Alu & Backdrop lễ tân tại Liên Chiểu',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                excerpt: 'Đội ngũ Quảng cáo Liên Việt Miền Trung bàn giao đúng tiến độ hạng mục mặt dựng Alu và backdrop văn phòng cho khách hàng.',
                body: 'Chỉ trong vòng 3 ngày kể từ khi khảo sát đo đạc thực tế, đội ngũ kỹ thuật của Quảng cáo Liên Việt Miền Trung đã hoàn thiện gia công tại xưởng 297B Tôn Đức Thắng và lắp đặt trọn gói bảng hiệu mặt tiền cùng Backdrop quầy lễ tân, đảm bảo độ phẳng mịn, sắc nét và ánh sáng đồng đều.'
            },
            {
                id: 'tt-4',
                cat: 'kinh-nghiem',
                catLabel: 'Kinh nghiệm',
                date: '28/11/2026',
                title: 'Cách bảo quản hộp đèn và đèn LED ngoài trời bền đẹp trên 5 năm',
                driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
                excerpt: 'Những lưu ý quan trọng về nguồn chống nước IP67, keo silicone chống thấm và vệ sinh định kỳ cho bảng hiệu đèn LED.',
                body: 'Để bảng hiệu hộp đèn, biển LED ma trận và đèn Neon Sign hoạt động bền bỉ qua mùa mưa bão miền Trung, việc sử dụng nguồn LED ngoài trời đạt chuẩn chống nước và đi keo kỹ các mối nối là bắt buộc. Quảng cáo Liên Việt Miền Trung luôn kiểm tra kỹ hệ thống điện và có chính sách bảo hành định kỳ cho mọi công trình.'
            }
        ];

        /* =========================================================
           RENDER 5 NHÓM DỊCH VỤ / SẢN PHẨM CHUẨN FLATSOME
        ========================================================= */
        function renderServiceGroups(filterKey = 'all') {
            const container = document.getElementById('serviceCategoriesContainer');
            if (!container) return;

            const groupsToShow = filterKey === 'all'
                ? serviceGroups
                : serviceGroups.filter(g => g.key === filterKey);

            container.innerHTML = groupsToShow.map(group => {
                const cardsHtml = group.products.map(p => {
                    const discountPercent = Math.round(((p.oldPrice - p.salePrice) / p.oldPrice) * 100);
                    return `
                        <article class="fl-product-card">
                            <div class="fl-product-img-wrap cursor-pointer" onclick="openProductModal('${p.id}')">
                                <span class="fl-sale-badge">-${discountPercent}%</span>
                                <img src="${driveImg(p.driveId)}"
                                     alt="${p.name}"
                                     loading="lazy"
                                     onerror="handleImgError(this, '${p.driveId}', '${p.name}')">
                            </div>
                            <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between gap-2">
                                <div class="space-y-1">
                                    <p class="text-[10px] sm:text-[11px] text-gray-400 uppercase tracking-tight leading-snug">${p.subType}</p>
                                    <h3 onclick="openProductModal('${p.id}')"
                                        class="fl-product-title hover:text-brand cursor-pointer transition">
                                        ${p.name}
                                    </h3>
                                </div>
                                <div class="pt-1 space-y-2">
                                    <!-- Giá gốc & giá giảm chuẩn Flatsome -->
                                    <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                                        <span class="text-[11px] sm:text-xs text-gray-400 line-through">${formatVND(p.oldPrice)}</span>
                                        <span class="text-xs sm:text-sm font-bold text-brand">${formatVND(p.salePrice)}<span class="text-[10px] font-medium text-gray-500">${p.unit}</span></span>
                                    </div>
                                    <div class="flex items-center gap-1.5">
                                        <button type="button" onclick="addToCart('${p.id}')"
                                                class="flex-1 bg-navy hover:bg-brand text-white text-[11px] sm:text-xs font-semibold py-1.5 px-2 rounded-md transition whitespace-nowrap">
                                            Thêm vào giỏ
                                        </button>
                                        <button type="button" onclick="openProductModal('${p.id}')"
                                                class="px-2 py-1.5 rounded-md border border-gray-200 hover:border-brand hover:text-brand text-[11px] sm:text-xs font-medium text-gray-600 transition shrink-0">
                                            Xem
                                        </button>
                                    </div>
                                </div>
                            </div>
                        </article>
                    `;
                }).join('');

                return `
                    <div id="${group.anchor}" class="scroll-mt-28">
                        <div class="flatsome-section-title">
                            <h2 class="text-sm sm:text-base md:text-lg">${group.title}</h2>
                            <a href="#bao-gia-form" class="text-[11px] sm:text-xs font-semibold text-brand hover:underline whitespace-nowrap">Tư vấn &rarr;</a>
                        </div>
                        <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4 md:gap-5">
                            ${cardsHtml}
                        </div>
                    </div>
                `;
            }).join('');
        }

        /* =========================================================
           RENDER DỰ ÁN ĐÃ LÀM (2 CỘT MOBILE / 4 CỘT DESKTOP)
        ========================================================= */
        function renderProjects() {
            const grid = document.getElementById('projectsGrid');
            if (!grid) return;

            grid.innerHTML = projectsData.map(item => `
                <article onclick="openProjectModal('${item.id}')"
                         class="bg-white rounded-lg border border-gray-200 overflow-hidden shadow-sm hover:shadow-md transition cursor-pointer flex flex-col h-full group">
                    <div class="w-full aspect-[4/3] overflow-hidden bg-gray-100">
                        <img src="${driveImg(item.driveId)}"
                             alt="${item.name}"
                             loading="lazy"
                             onerror="handleImgError(this, '${item.driveId}', '${item.name}')"
                             class="w-full h-full object-cover group-hover:scale-105 transition duration-300 block">
                    </div>
                    <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between gap-1">
                        <p class="text-[10px] sm:text-[11px] font-medium text-brand leading-snug">${item.category}</p>
                        <h3 class="fl-product-title font-semibold text-navy group-hover:text-brand transition">${item.name}</h3>
                    </div>
                </article>
            `).join('');
        }

        /* =========================================================
           RENDER DANH MỤC BÀI VIẾT / TIN TỨC TRANG CHỦ
        ========================================================= */
        function renderNews(catKey = 'all') {
            const grid = document.getElementById('newsGrid');
            if (!grid) return;

            const list = catKey === 'all' ? newsData : newsData.filter(n => n.cat === catKey);

            grid.innerHTML = list.map(post => `
                <article onclick="openNewsModal('${post.id}')"
                         class="bg-white rounded-lg border border-gray-200 overflow-hidden shadow-sm hover:shadow-md transition cursor-pointer flex flex-col h-full group">
                    <div class="w-full aspect-[16/10] overflow-hidden bg-gray-100">
                        <img src="${driveImg(post.driveId)}"
                             alt="${post.title}"
                             loading="lazy"
                             onerror="handleImgError(this, '${post.driveId}', 'TIN TUC')"
                             class="w-full h-full object-cover group-hover:scale-105 transition duration-300 block">
                    </div>
                    <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between gap-1.5">
                        <div class="space-y-1">
                            <div class="flex items-center justify-between gap-1 text-[10px] text-gray-400">
                                <span class="font-semibold text-brand">${post.catLabel}</span>
                                <span>${post.date}</span>
                            </div>
                            <h3 class="fl-product-title font-semibold text-navy group-hover:text-brand transition">${post.title}</h3>
                            <p class="hidden sm:block text-[11.5px] text-gray-500 leading-relaxed">${post.excerpt}</p>
                        </div>
                        <span class="text-[11px] font-semibold text-brand pt-1">Đọc tiếp &rarr;</span>
                    </div>
                </article>
            `).join('');
        }

        /* =========================================================
           BANNER TỰ TRƯỢT CHUYÊN NGHIỆP MỖI 3 GIÂY
        ========================================================= */
        let currentSlide = 0;
        const totalSlides = 2;
        let sliderTimer = null;

        function updateHeroSlider(index) {
            currentSlide = (index + totalSlides) % totalSlides;
            const track = document.getElementById('heroSlidesTrack');
            if (track) {
                track.style.transform = `translateX(-${currentSlide * 100}%)`;
            }
            document.querySelectorAll('.hero-dot').forEach((dot, idx) => {
                if (idx === currentSlide) {
                    dot.classList.remove('w-2.5', 'sm:w-3', 'bg-white/50');
                    dot.classList.add('w-6', 'sm:w-8', 'bg-gold');
                } else {
                    dot.classList.remove('w-6', 'sm:w-8', 'bg-gold');
                    dot.classList.add('w-2.5', 'sm:w-3', 'bg-white/50');
                }
            });
        }

        function startHeroAutoSlide() {
            stopHeroAutoSlide();
            sliderTimer = setInterval(() => {
                updateHeroSlider(currentSlide + 1);
            }, 3000); /* Tự trượt đúng 3 giây */
        }

        function stopHeroAutoSlide() {
            if (sliderTimer) {
                clearInterval(sliderTimer);
                sliderTimer = null;
            }
        }

        /* =========================================================
           GIỎ HÀNG FLATSOME TƯƠNG TÁC
        ========================================================= */
        let cart = [];

        function showToast(msg) {
            const toast = document.getElementById('toastNotice');
            if (!toast) return;
            toast.textContent = msg;
            toast.classList.remove('hidden');
            clearTimeout(window._toastTimer);
            window._toastTimer = setTimeout(() => {
                toast.classList.add('hidden');
            }, 2400);
        }

        function addToCart(productId) {
            const product = allProducts.find(p => p.id === productId);
            if (!product) return;

            const existing = cart.find(item => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            renderCart();
            showToast('Đã thêm "' + product.name + '" vào giỏ hàng');
        }

        function updateCartQty(productId, delta) {
            const idx = cart.findIndex(item => item.id === productId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) {
                cart.splice(idx, 1);
            }
            renderCart();
        }

        function renderCart() {
            const badge = document.getElementById('cartCountBadge');
            const list = document.getElementById('cartItemsList');
            const totalEl = document.getElementById('cartTotalPrice');

            const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
            const totalMoney = cart.reduce((sum, i) => sum + i.salePrice * i.qty, 0);

            if (badge) badge.textContent = totalQty;
            if (totalEl) totalEl.textContent = formatVND(totalMoney);

            if (!list) return;
            if (cart.length === 0) {
                list.innerHTML = `
                    <div class="text-center py-10 text-gray-400 space-y-2">
                        <p class="text-sm font-medium">Chưa có sản phẩm nào trong giỏ hàng.</p>
                        <p class="text-xs">Chọn các mẫu bảng hiệu bạn quan tâm để nhận báo giá nhanh.</p>
                    </div>
                `;
                return;
            }

            list.innerHTML = cart.map(item => `
                <div class="flex gap-3 p-2.5 rounded-lg border border-gray-100 bg-gray-50/70">
                    <img src="${driveImg(item.driveId)}" alt="${item.name}"
                         onerror="handleImgError(this, '${item.driveId}', '${item.name}')"
                         class="w-16 h-14 rounded object-cover shrink-0 bg-white">
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-semibold text-navy leading-snug break-words">${item.name}</p>
                        <p class="text-xs font-bold text-brand mt-0.5">${formatVND(item.salePrice)} <span class="text-[10px] font-normal text-gray-500">${item.unit}</span></p>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-gray-300 bg-white text-xs font-bold hover:border-brand">-</button>
                            <span class="text-xs font-semibold">${item.qty}</span>
                            <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-gray-300 bg-white text-xs font-bold hover:border-brand">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        /* =========================================================
           MODAL XEM NHANH SẢN PHẨM, DỰ ÁN & BÀI VIẾT
        ========================================================= */
        function openDetailModal(htmlContent) {
            const modal = document.getElementById('detailModal');
            const content = document.getElementById('detailModalContent');
            if (!modal || !content) return;
            content.innerHTML = htmlContent;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeDetailModal() {
            const modal = document.getElementById('detailModal');
            if (!modal) return;
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function openProductModal(productId) {
            const p = allProducts.find(item => item.id === productId);
            if (!p) return;
            const discountPercent = Math.round(((p.oldPrice - p.salePrice) / p.oldPrice) * 100);
            openDetailModal(`
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 sm:gap-6 items-start">
                    <div class="relative rounded-xl overflow-hidden border border-gray-200 bg-gray-100">
                        <span class="fl-sale-badge">-${discountPercent}%</span>
                        <img src="${driveImg(p.driveId)}" alt="${p.name}"
                             onerror="handleImgError(this, '${p.driveId}', '${p.name}')"
                             class="w-full aspect-[4/3] object-cover block">
                    </div>
                    <div class="space-y-3">
                        <p class="text-[11px] font-semibold uppercase text-gray-400">${p.groupTitle} &bull; ${p.subType}</p>
                        <h3 class="text-base sm:text-lg font-bold text-navy leading-snug">${p.name}</h3>
                        <div class="flex items-baseline gap-2">
                            <span class="text-xs text-gray-400 line-through">${formatVND(p.oldPrice)}</span>
                            <span class="text-lg font-extrabold text-brand">${formatVND(p.salePrice)}<span class="text-xs font-medium text-gray-500">${p.unit}</span></span>
                        </div>
                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${p.desc}</p>
                        <div class="pt-2 flex flex-col gap-2">
                            <button type="button" onclick="addToCart('${p.id}'); closeDetailModal();"
                                    class="w-full bg-brand hover:bg-brand-dark text-white font-bold text-xs sm:text-sm py-2.5 rounded-lg transition">
                                Thêm vào giỏ hàng
                            </button>
                            <a href="https://zalo.me/0368034221" target="_blank" rel="noopener noreferrer"
                               class="w-full text-center bg-[#0068FF] hover:bg-[#0054CC] text-white font-bold text-xs sm:text-sm py-2.5 rounded-lg transition">
                                Tư vấn báo giá qua Zalo (0368.034.221)
                            </a>
                        </div>
                    </div>
                </div>
            `);
        }

        function openProjectModal(projectId) {
            const item = projectsData.find(d => d.id === projectId);
            if (!item) return;
            openDetailModal(`
                <div class="space-y-4">
                    <div class="rounded-xl overflow-hidden border border-gray-200 bg-gray-100">
                        <img src="${driveImg(item.driveId)}" alt="${item.name}"
                             onerror="handleImgError(this, '${item.driveId}', '${item.name}')"
                             class="w-full max-h-[380px] object-cover block">
                    </div>
                    <div class="space-y-2">
                        <p class="text-xs font-semibold text-brand uppercase">${item.category}</p>
                        <h3 class="text-lg font-bold text-navy">${item.name}</h3>
                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${item.desc}</p>
                        <div class="pt-2 flex flex-wrap gap-2">
                            <a href="#bao-gia-form" onclick="closeDetailModal()"
                               class="bg-brand hover:bg-brand-dark text-white text-xs font-bold px-4 py-2 rounded-lg transition">
                                Yêu cầu thi công mẫu tương tự
                            </a>
                            <a href="tel:0368034221"
                               class="bg-navy hover:bg-navy-light text-white text-xs font-bold px-4 py-2 rounded-lg transition">
                                Gọi 0368.034.221
                            </a>
                        </div>
                    </div>
                </div>
            `);
        }

        function openNewsModal(postId) {
            const post = newsData.find(n => n.id === postId);
            if (!post) return;
            openDetailModal(`
                <div class="space-y-4">
                    <div class="rounded-xl overflow-hidden border border-gray-200">
                        <img src="${driveImg(post.driveId)}" alt="${post.title}"
                             onerror="handleImgError(this, '${post.driveId}', 'TIN TUC')"
                             class="w-full max-h-[300px] object-cover block">
                    </div>
                    <div class="space-y-2">
                        <div class="flex items-center gap-3 text-xs text-gray-500">
                            <span class="font-bold text-brand">${post.catLabel}</span>
                            <span>&bull;</span>
                            <span>${post.date}</span>
                        </div>
                        <h3 class="text-base sm:text-lg font-bold text-navy leading-snug">${post.title}</h3>
                        <p class="text-xs sm:text-sm text-gray-700 leading-relaxed">${post.body}</p>
                        <div class="pt-2 border-t border-gray-100 text-xs text-gray-500">
                            Liên hệ tư vấn miễn phí: <strong class="text-brand">0368.034.221</strong> &mdash; 297B Tôn Đức Thắng, P. Hòa Khánh, Tp. Đà Nẵng.
                        </div>
                    </div>
                </div>
            `);
        }

        /* =========================================================
           KHỞI TẠO SỰ KIỆN KHI TRANG TẢI XONG
        ========================================================= */
        document.addEventListener('DOMContentLoaded', () => {
            renderServiceGroups('all');
            renderProjects();
            renderNews('all');
            renderCart();
            updateHeroSlider(0);
            startHeroAutoSlide();

            /* Nút chuyển Banner */
            const prevBtn = document.getElementById('prevSlideBtn');
            const nextBtn = document.getElementById('nextSlideBtn');
            const heroSlider = document.getElementById('heroSlider');

            if (prevBtn) prevBtn.addEventListener('click', () => { updateHeroSlider(currentSlide - 1); startHeroAutoSlide(); });
            if (nextBtn) nextBtn.addEventListener('click', () => { updateHeroSlider(currentSlide + 1); startHeroAutoSlide(); });

            document.querySelectorAll('.hero-dot').forEach(dot => {
                dot.addEventListener('click', () => {
                    updateHeroSlider(Number(dot.dataset.slide));
                    startHeroAutoSlide();
                });
            });

            if (heroSlider) {
                heroSlider.addEventListener('mouseenter', stopHeroAutoSlide);
                heroSlider.addEventListener('mouseleave', startHeroAutoSlide);
            }

            /* Bộ lọc danh mục dịch vụ */
            document.querySelectorAll('.cat-filter-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    document.querySelectorAll('.cat-filter-btn').forEach(b => {
                        b.classList.remove('bg-brand', 'text-white');
                        b.classList.add('bg-gray-100', 'text-navy');
                    });
                    btn.classList.remove('bg-gray-100', 'text-navy');
                    btn.classList.add('bg-brand', 'text-white');
                    renderServiceGroups(btn.dataset.filter);
                });
            });

            /* Bộ lọc danh mục bài viết trang chủ */
            document.querySelectorAll('.news-filter-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    const chosen = btn.dataset.newsCat;
                    document.querySelectorAll('.news-filter-btn').forEach(b => {
                        if (b.dataset.newsCat === chosen) {
                            b.classList.add('bg-brand', 'text-white');
                            b.classList.remove('bg-white', 'text-gray-700', 'border', 'border-gray-200');
                        } else {
                            b.classList.remove('bg-brand', 'text-white');
                            b.classList.add('bg-white', 'text-gray-700', 'border', 'border-gray-200');
                        }
                    });
                    renderNews(chosen);
                });
            });

            /* Tìm kiếm sản phẩm trực tiếp trên Header */
            const searchInput = document.getElementById('searchInput');
            const searchResultsBox = document.getElementById('searchResultsBox');
            const searchForm = document.getElementById('searchForm');

            function performSearch(query) {
                const q = query.trim().toLowerCase();
                if (!q) {
                    searchResultsBox.classList.add('hidden');
                    return;
                }
                const matches = allProducts.filter(p =>
                    p.name.toLowerCase().includes(q) ||
                    p.subType.toLowerCase().includes(q) ||
                    p.groupTitle.toLowerCase().includes(q)
                );

                if (matches.length === 0) {
                    searchResultsBox.innerHTML = `<div class="p-3 text-xs text-gray-500">Không tìm thấy mẫu bảng hiệu phù hợp với "${query}".</div>`;
                } else {
                    searchResultsBox.innerHTML = matches.map(p => `
                        <button type="button" onclick="openProductModal('${p.id}'); document.getElementById('searchResultsBox').classList.add('hidden');"
                                class="w-full text-left flex items-center gap-2.5 p-2.5 hover:bg-gray-50 border-b border-gray-100 last:border-b-0 transition">
                            <img src="${driveImg(p.driveId)}" alt="${p.name}"
                                 onerror="handleImgError(this, '${p.driveId}', '${p.name}')"
                                 class="w-11 h-10 rounded object-cover shrink-0 bg-gray-100">
                            <div class="min-w-0 flex-1">
                                <p class="text-xs font-semibold text-navy truncate">${p.name}</p>
                                <p class="text-[11px] font-bold text-brand">${formatVND(p.salePrice)}${p.unit}</p>
                            </div>
                        </button>
                    `).join('');
                }
                searchResultsBox.classList.remove('hidden');
            }

            if (searchInput) {
                searchInput.addEventListener('input', (e) => performSearch(e.target.value));
            }
            if (searchForm) {
                searchForm.addEventListener('submit', (e) => {
                    e.preventDefault();
                    performSearch(searchInput.value);
                });
            }
            document.addEventListener('click', (e) => {
                if (searchResultsBox && !searchForm.contains(e.target) && !searchResultsBox.contains(e.target)) {
                    searchResultsBox.classList.add('hidden');
                }
            });

            /* Mở / đóng Menu Mobile */
            const mobileDrawer = document.getElementById('mobileDrawer');
            const mobileBackdrop = document.getElementById('mobileDrawerBackdrop');
            function toggleMobileMenu(show) {
                if (show) {
                    mobileBackdrop.classList.remove('hidden');
                    mobileDrawer.classList.remove('-translate-x-full');
                } else {
                    mobileBackdrop.classList.add('hidden');
                    mobileDrawer.classList.add('-translate-x-full');
                }
            }
            document.getElementById('mobileMenuBtn')?.addEventListener('click', () => toggleMobileMenu(true));
            document.getElementById('closeMobileMenuBtn')?.addEventListener('click', () => toggleMobileMenu(false));
            mobileBackdrop?.addEventListener('click', () => toggleMobileMenu(false));
            document.querySelectorAll('.mobile-nav-link').forEach(link => {
                link.addEventListener('click', () => toggleMobileMenu(false));
            });

            /* Mở / đóng Giỏ hàng */
            const cartDrawer = document.getElementById('cartDrawer');
            const cartBackdrop = document.getElementById('cartBackdrop');
            function toggleCart(show) {
                if (show) {
                    cartBackdrop.classList.remove('hidden');
                    cartDrawer.classList.remove('translate-x-full');
                } else {
                    cartBackdrop.classList.add('hidden');
                    cartDrawer.classList.add('translate-x-full');
                }
            }
            document.getElementById('openCartBtn')?.addEventListener('click', () => toggleCart(true));
            document.getElementById('closeCartBtn')?.addEventListener('click', () => toggleCart(false));
            cartBackdrop?.addEventListener('click', () => toggleCart(false));

            /* Chuyển danh sách sản phẩm trong giỏ xuống Form báo giá */
            document.getElementById('checkoutToQuoteBtn')?.addEventListener('click', () => {
                toggleCart(false);
                const noteField = document.getElementById('qNote');
                if (noteField && cart.length > 0) {
                    const summary = cart.map(i => `- ${i.name} (SL: ${i.qty})`).join('\n');
                    noteField.value = 'Tôi muốn nhận báo giá cho các mẫu:\n' + summary;
                }
                document.getElementById('bao-gia-form')?.scrollIntoView({ behavior: 'smooth' });
            });

            /* Đóng Modal chi tiết */
            document.getElementById('closeDetailModalBtn')?.addEventListener('click', closeDetailModal);
            document.getElementById('detailModal')?.addEventListener('click', (e) => {
                if (e.target.id === 'detailModal') closeDetailModal();
            });

            /* Xử lý Form yêu cầu báo giá trang chủ */
            const quoteForm = document.getElementById('quoteForm');
            const quoteSuccessBox = document.getElementById('quoteSuccessBox');
            if (quoteForm) {
                quoteForm.addEventListener('submit', (e) => {
                    e.preventDefault();
                    const name = document.getElementById('qName').value.trim();
                    const phone = document.getElementById('qPhone').value.trim();
                    const service = document.getElementById('qService').value;

                    quoteSuccessBox.innerHTML = `Cảm ơn <strong>${name}</strong>! Quảng cáo Liên Việt Miền Trung đã nhận yêu cầu tư vấn hạng mục <strong>${service}</strong>. Chúng tôi sẽ gọi lại số <strong>${phone}</strong> trong ít phút.`;
                    quoteSuccessBox.classList.remove('hidden');
                    quoteForm.reset();
                });
            }
        });
    </script>
</body>
</html>

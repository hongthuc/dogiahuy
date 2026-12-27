<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>CÔNG TY TNHH MTV QUẢNG CÁO ĐỖ GIA HUY | Thi Công Bảng Hiệu Chuyên Nghiệp Đà Nẵng</title>
  <meta name="description" content="CÔNG TY TNHH MTV QUẢNG CÁO ĐỖ GIA HUY - Chuyên thiết kế, thi công bảng hiệu chữ nổi, hộp đèn, đèn LED, mặt dựng Alu uy tín tại Đà Nẵng. Hotline: 0905.845.508.">

  <!-- Thẻ Open Graph & Thumbnail chia sẻ link là Logo công ty -->
  <meta property="og:type" content="website">
  <meta property="og:url" content="https://dogiahuy.com">
  <meta property="og:title" content="CÔNG TY TNHH MTV QUẢNG CÁO ĐỖ GIA HUY - dogiahuy.com">
  <meta property="og:description" content="Chuyên thi công bảng hiệu chữ nổi Mica, Inox, Hộp đèn, LED ma trận, Neon Sign, Mặt dựng Alu tại Đà Nẵng. Hotline: 0905.845.508">
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1lZTY2-7UPrXC0-ocHep92YFMNfQGbuV1=w1000">
  <meta property="og:image:width" content="1000">
  <meta property="og:image:height" content="1000">
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="CÔNG TY TNHH MTV QUẢNG CÁO ĐỖ GIA HUY">
  <meta name="twitter:description" content="Thi công bảng hiệu quảng cáo chuyên nghiệp tại Đà Nẵng - 0905.845.508">
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1lZTY2-7UPrXC0-ocHep92YFMNfQGbuV1=w1000">
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1lZTY2-7UPrXC0-ocHep92YFMNfQGbuV1=w256">

  <!-- Font Inter chuẩn giao diện hiện đại & Flatsome -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              DEFAULT: '#B91C1C',   /* Đỏ đô chủ đạo đồng bộ nhận diện quảng cáo */
              dark: '#991B1B',
              light: '#FEF2F2',
              gold: '#D97706',      /* Vàng đồng điểm nhấn */
              navy: '#1E293B',      /* Xám xanh đậm Flatsome */
            }
          }
        }
      }
    }
  </script>

  <!-- Font Awesome cho icon sắc nét -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

  <style>
    /* Đảm bảo tuyệt đối không tràn viền và không lệch sang phải trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
      color: #334155;
      background-color: #ffffff;
      scroll-behavior: smooth;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình */
    .dgh-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }

    @media (min-width: 768px) {
      .dgh-container {
        width: 98%;
        max-width: 98%;
        padding-left: 0;
        padding-right: 0;
      }
    }

    /* Banner chuẩn tỉ lệ: Điện thoại 300x250px, Máy tính 1920x1000px */
    .hero-slider-wrapper {
      position: relative;
      width: 100%;
      overflow: hidden;
      background-color: #0f172a;
      aspect-ratio: 300 / 250;
    }

    @media (min-width: 768px) {
      .hero-slider-wrapper {
        aspect-ratio: 1920 / 1000;
      }
    }

    .hero-slide {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.65s ease-in-out, visibility 0.65s ease-in-out;
    }

    .hero-slide.active {
      opacity: 1;
      visibility: visible;
      z-index: 10;
    }

    /* Tiêu đề Section chuẩn Flatsome UX Builder */
    .flatsome-section-title {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #e2e8f0;
      margin-bottom: 18px;
      padding-bottom: 8px;
    }

    .flatsome-section-title h2 {
      position: relative;
      margin: 0;
      font-weight: 700;
      text-transform: uppercase;
      color: #1e293b;
      letter-spacing: 0.01em;
    }

    .flatsome-section-title h2::after {
      content: '';
      position: absolute;
      left: 0;
      bottom: -10px;
      width: 100%;
      height: 2px;
      background-color: #B91C1C;
    }

    /* Dropdown Menu Flatsome trên Desktop */
    .nav-item-has-dropdown {
      position: relative;
    }

    .nav-dropdown-panel {
      display: none;
      position: absolute;
      top: 100%;
      left: 0;
      z-index: 60;
      background: #ffffff;
      border: 1px solid #e2e8f0;
      border-top: 2px solid #B91C1C;
      box-shadow: 0 12px 28px rgba(15, 23, 42, 0.14);
      border-radius: 0 0 8px 8px;
    }

    .nav-item-has-dropdown:hover .nav-dropdown-panel {
      display: block;
    }

    /* Hiệu ứng card sản phẩm chuẩn Flatsome */
    .product-card {
      background: #ffffff;
      border: 1px solid #e5e7eb;
      border-radius: 6px;
      overflow: hidden;
      transition: box-shadow 0.25s ease, transform 0.25s ease;
      display: flex;
      flex-direction: column;
      height: 100%;
    }

    .product-card:hover {
      box-shadow: 0 8px 22px rgba(15, 23, 42, 0.09);
      transform: translateY(-2px);
    }

    .product-img-box {
      position: relative;
      width: 100%;
      aspect-ratio: 4 / 3;
      overflow: hidden;
      background-color: #f8fafc;
    }

    .product-img-box img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.35s ease;
    }

    .product-card:hover .product-img-box img {
      transform: scale(1.05);
    }

    /* Nhãn % giảm giá góc trái bên trên chuẩn Flatsome */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 5;
      background-color: #B91C1C;
      color: #ffffff;
      font-size: 11px;
      font-weight: 700;
      line-height: 1;
      padding: 5px 7px;
      border-radius: 4px;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.18);
    }

    /* Nút liên hệ nổi bật Zalo, Facebook, Hotline */
    .floating-contact-bar {
      position: fixed;
      right: 12px;
      bottom: 18px;
      z-index: 90;
      display: flex;
      flex-direction: column;
      gap: 10px;
      align-items: flex-end;
    }

    @keyframes pulseRing {
      0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(185, 28, 28, 0.55); }
      70% { transform: scale(1); box-shadow: 0 0 0 11px rgba(185, 28, 28, 0); }
      100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(185, 28, 28, 0); }
    }

    .pulse-hotline {
      animation: pulseRing 2s infinite;
    }

    /* Ẩn thanh cuộn phụ nhưng vẫn cuộn mượt trên mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-white text-slate-700">

  <!-- ==================== HEADER (2 HÀNG CHUẨN FLATSOME) ==================== -->
  <!-- Hàng trên: Logo gọn nhỏ, Ô tìm kiếm, Giỏ hàng (KHÔNG có nút Gọi ngay, KHÔNG có thanh UX Builder) -->
  <header class="sticky top-0 z-50 bg-white shadow-sm border-b border-slate-200 w-full">
    <div class="dgh-container">
      <div class="flex items-center justify-between gap-2 sm:gap-4 py-2">

        <!-- Nút mở menu trên điện thoại -->
        <button id="mobile-menu-btn" type="button" aria-label="Mở danh mục"
          class="md:hidden flex items-center justify-center w-9 h-9 rounded-md border border-slate-200 text-slate-700 hover:bg-slate-100 shrink-0">
          <i class="fa-solid fa-bars text-base"></i>
        </button>

        <!-- Logo công ty chỉnh gọn nhỏ lại -->
        <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0">
          <img
            id="site-logo-img"
            src="https://lh3.googleusercontent.com/d/1lZTY2-7UPrXC0-ocHep92YFMNfQGbuV1=w400"
            data-drive-id="1lZTY2-7UPrXC0-ocHep92YFMNfQGbuV1"
            alt="Logo Công ty TNHH MTV Quảng Cáo Đỗ Gia Huy"
            class="h-9 sm:h-10 md:h-11 w-auto max-w-[130px] sm:max-w-[160px] object-contain rounded"
            onerror="handleDriveImageError(this, 'DO GIA HUY')"
          >
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-[12px] md:text-[13px] font-extrabold text-brand tracking-tight uppercase">QUẢNG CÁO ĐỖ GIA HUY</span>
            <span class="text-[10px] text-slate-500 font-medium">dogiahuy.com</span>
          </div>
        </a>

        <!-- Ô tìm kiếm sản phẩm ở hàng trên -->
        <div class="flex-1 max-w-xl mx-1 sm:mx-3 relative">
          <form id="header-search-form" class="flex items-center w-full">
            <input
              id="header-search-input"
              type="text"
              placeholder="Tìm bảng hiệu, chữ nổi, hộp đèn..."
              class="w-full h-9 md:h-10 pl-3 pr-9 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-md focus:outline-none focus:border-brand focus:bg-white transition"
              autocomplete="off"
            >
            <button type="submit" aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 w-8 h-8 flex items-center justify-center text-slate-500 hover:text-brand rounded">
              <i class="fa-solid fa-magnifying-glass text-sm"></i>
            </button>
          </form>
          <!-- Gợi ý tìm kiếm nhanh -->
          <div id="search-suggestions" class="hidden absolute left-0 right-0 top-full mt-1 bg-white border border-slate-200 rounded-md shadow-lg z-50 max-h-72 overflow-y-auto"></div>
        </div>

        <!-- Nút Giỏ hàng / Báo giá ở hàng trên -->
        <button id="open-cart-btn" type="button"
          class="flex items-center gap-1.5 sm:gap-2 px-2.5 sm:px-3.5 h-9 md:h-10 rounded-md border border-slate-200 hover:border-brand hover:bg-brand-light text-slate-700 hover:text-brand transition shrink-0">
          <div class="relative">
            <i class="fa-solid fa-bag-shopping text-base sm:text-lg"></i>
            <span id="cart-count-badge"
              class="absolute -top-2 -right-2 min-w-[17px] h-[17px] px-1 rounded-full bg-brand text-white text-[10px] font-bold flex items-center justify-center">0</span>
          </div>
          <span class="hidden md:inline text-xs font-semibold whitespace-nowrap">Giỏ hàng</span>
        </button>

      </div>
    </div>

    <!-- Hàng dưới: Thanh Danh Mục Trang Web trên Máy Tính (viết liền 1 hàng, chữ nhỏ gọn, KHÔNG xuống dòng tên danh mục) -->
    <nav class="hidden md:block bg-brand text-white w-full border-t border-brand-dark">
      <div class="dgh-container">
        <ul class="flex flex-wrap items-center justify-center lg:justify-between gap-x-4 lg:gap-x-6 py-0 m-0 list-none">
          <li class="shrink-0">
            <a href="#trang-chu" class="block py-2.5 text-[11.5px] lg:text-[12.5px] font-bold uppercase tracking-tight whitespace-nowrap hover:text-amber-300 transition">
              TRANG CHỦ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#gioi-thieu" class="block py-2.5 text-[11.5px] lg:text-[12.5px] font-bold uppercase tracking-tight whitespace-nowrap hover:text-amber-300 transition">
              GIỚI THIỆU
            </a>
          </li>

          <!-- Dropdown DỊCH VỤ / LOẠI BẢNG HIỆU -->
          <li class="nav-item-has-dropdown shrink-0">
            <a href="#dich-vu" class="flex items-center gap-1 py-2.5 text-[11.5px] lg:text-[12.5px] font-bold uppercase tracking-tight whitespace-nowrap hover:text-amber-300 transition">
              <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
              <i class="fa-solid fa-chevron-down text-[9px]"></i>
            </a>
            <!-- Mega Menu 5 nhóm dịch vụ chuẩn Flatsome -->
            <div class="nav-dropdown-panel w-[760px] lg:w-[920px] -left-24 lg:-left-32 p-4 text-slate-700">
              <div class="grid grid-cols-3 gap-4">
                <div>
                  <button type="button" onclick="jumpToCategory('chu-noi')" class="text-left text-xs font-bold uppercase text-brand border-b border-slate-200 pb-1.5 mb-2 w-full hover:underline">
                    Bảng hiệu chữ nổi
                  </button>
                  <ul class="space-y-1.5 text-xs">
                    <li><a href="#sec-chu-noi" onclick="filterAndScroll('chu-noi')" class="hover:text-brand block">Chữ nổi Mica (có đèn / không đèn)</a></li>
                    <li><a href="#sec-chu-noi" onclick="filterAndScroll('chu-noi')" class="hover:text-brand block">Chữ nổi Inox (vàng gương, trắng xước, đồng...)</a></li>
                    <li><a href="#sec-chu-noi" onclick="filterAndScroll('chu-noi')" class="hover:text-brand block">Chữ nổi Tôn sơn tĩnh điện</a></li>
                    <li><a href="#sec-chu-noi" onclick="filterAndScroll('chu-noi')" class="hover:text-brand block">Chữ nổi Alu</a></li>
                  </ul>

                  <button type="button" onclick="jumpToCategory('hop-den')" class="text-left text-xs font-bold uppercase text-brand border-b border-slate-200 pb-1.5 mt-4 mb-2 w-full hover:underline">
                    Bảng hiệu hộp đèn
                  </button>
                  <ul class="space-y-1.5 text-xs">
                    <li><a href="#sec-hop-den" onclick="filterAndScroll('hop-den')" class="hover:text-brand block">Hộp đèn bạt Hiflex / bạt 3M</a></li>
                    <li><a href="#sec-hop-den" onclick="filterAndScroll('hop-den')" class="hover:text-brand block">Hộp đèn Mica hút nổi (tròn, vuông, elip)</a></li>
                    <li><a href="#sec-hop-den" onclick="filterAndScroll('hop-den')" class="hover:text-brand block">Hộp đèn siêu mỏng (tranh điện)</a></li>
                    <li><a href="#sec-hop-den" onclick="filterAndScroll('hop-den')" class="hover:text-brand block">Hộp đèn LED vẫy</a></li>
                  </ul>
                </div>

                <div>
                  <button type="button" onclick="jumpToCategory('den-led')" class="text-left text-xs font-bold uppercase text-brand border-b border-slate-200 pb-1.5 mb-2 w-full hover:underline">
                    Bảng hiệu đèn LED &amp; Điện tử
                  </button>
                  <ul class="space-y-1.5 text-xs">
                    <li><a href="#sec-den-led" onclick="filterAndScroll('den-led')" class="hover:text-brand block">Bảng hiệu LED ma trận (chạy chữ)</a></li>
                    <li><a href="#sec-den-led" onclick="filterAndScroll('den-led')" class="hover:text-brand block">Đèn LED Neon Sign (uốn chữ nghệ thuật)</a></li>
                    <li><a href="#sec-den-led" onclick="filterAndScroll('den-led')" class="hover:text-brand block">Màn hình LED quảng cáo</a></li>
                  </ul>

                  <button type="button" onclick="jumpToCategory('mat-dung')" class="text-left text-xs font-bold uppercase text-brand border-b border-slate-200 pb-1.5 mt-4 mb-2 w-full hover:underline">
                    Mặt dựng &amp; Trang trí nội ngoại thất
                  </button>
                  <ul class="space-y-1.5 text-xs">
                    <li><a href="#sec-mat-dung" onclick="filterAndScroll('mat-dung')" class="hover:text-brand block">Ốp mặt dựng Alu (Aluminium)</a></li>
                    <li><a href="#sec-mat-dung" onclick="filterAndScroll('mat-dung')" class="hover:text-brand block">Vách ngăn CNC / Cắt khắc Laser</a></li>
                    <li><a href="#sec-mat-dung" onclick="filterAndScroll('mat-dung')" class="hover:text-brand block">Tranh dán tường, decal kính văn phòng</a></li>
                  </ul>
                </div>

                <div>
                  <button type="button" onclick="jumpToCategory('nganh-nghe')" class="text-left text-xs font-bold uppercase text-brand border-b border-slate-200 pb-1.5 mb-2 w-full hover:underline">
                    Dịch vụ theo ngành nghề
                  </button>
                  <ul class="space-y-1.5 text-xs">
                    <li><a href="#sec-nganh-nghe" onclick="filterAndScroll('nganh-nghe')" class="hover:text-brand block">Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                    <li><a href="#sec-nganh-nghe" onclick="filterAndScroll('nganh-nghe')" class="hover:text-brand block">Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a></li>
                    <li><a href="#sec-nganh-nghe" onclick="filterAndScroll('nganh-nghe')" class="hover:text-brand block">Bảng hiệu Shop thời trang / Showroom</a></li>
                    <li><a href="#sec-nganh-nghe" onclick="filterAndScroll('nganh-nghe')" class="hover:text-brand block">Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a></li>
                  </ul>
                </div>
              </div>
            </div>
          </li>

          <!-- Dropdown DỰ ÁN ĐÃ LÀM -->
          <li class="nav-item-has-dropdown shrink-0">
            <a href="#du-an" class="flex items-center gap-1 py-2.5 text-[11.5px] lg:text-[12.5px] font-bold uppercase tracking-tight whitespace-nowrap hover:text-amber-300 transition">
              <span>DỰ ÁN ĐÃ LÀM</span>
              <i class="fa-solid fa-chevron-down text-[9px]"></i>
            </a>
            <div class="nav-dropdown-panel w-64 p-3 text-slate-700">
              <ul class="space-y-2 text-xs font-medium">
                <li><a href="#du-an" class="hover:text-brand block">Bảng hiệu mặt tiền / Mặt dựng Alu</a></li>
                <li><a href="#du-an" class="hover:text-brand block">Hộp đèn / LED vẫy</a></li>
                <li><a href="#du-an" class="hover:text-brand block">Backdrop lễ tân / Văn phòng</a></li>
                <li><a href="#du-an" class="hover:text-brand block">Chữ nổi nghệ thuật / Neon Sign</a></li>
              </ul>
            </div>
          </li>

          <li class="shrink-0">
            <a href="#bang-gia" class="block py-2.5 text-[11.5px] lg:text-[12.5px] font-bold uppercase tracking-tight whitespace-nowrap hover:text-amber-300 transition">
              BẢNG GIÁ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#tin-tuc" class="block py-2.5 text-[11.5px] lg:text-[12.5px] font-bold uppercase tracking-tight whitespace-nowrap hover:text-amber-300 transition">
              TIN TỨC
            </a>
          </li>
          <li class="shrink-0">
            <a href="#lien-he" class="block py-2.5 text-[11.5px] lg:text-[12.5px] font-bold uppercase tracking-tight whitespace-nowrap hover:text-amber-300 transition">
              LIÊN HỆ
            </a>
          </li>
        </ul>
      </div>
    </nav>
  </header>

  <!-- ==================== MENU TRƯỢT TRÊN ĐIỆN THOẠI (OFF-CANVAS FLATSOME) ==================== -->
  <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-[95] hidden transition-opacity"></div>
  <aside id="mobile-drawer" class="fixed top-0 left-0 bottom-0 w-[290px] max-w-[85vw] bg-white z-[100] transform -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
    <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200 bg-brand text-white">
      <span class="text-xs font-bold uppercase tracking-wide">DANH MỤC SẢN PHẨM</span>
      <button id="close-mobile-menu" type="button" aria-label="Đóng menu" class="w-8 h-8 flex items-center justify-center rounded hover:bg-white/15">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>
    </div>
    <div class="flex-1 overflow-y-auto p-3 text-sm">
      <ul class="space-y-1 font-semibold text-slate-800">
        <li><a href="#trang-chu" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded hover:bg-brand-light hover:text-brand">TRANG CHỦ</a></li>
        <li><a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded hover:bg-brand-light hover:text-brand">GIỚI THIỆU</a></li>

        <!-- Accordion Dịch vụ -->
        <li class="border-t border-b border-slate-100 py-1">
          <button type="button" onclick="toggleMobileSub('sub-dich-vu', this)"
            class="w-full flex items-center justify-between px-3 py-2.5 rounded hover:bg-brand-light hover:text-brand text-left">
            <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
            <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
          </button>
          <div id="sub-dich-vu" class="hidden pl-4 pr-2 pb-2 space-y-2 text-xs font-normal text-slate-600">
            <div>
              <a href="#sec-chu-noi" onclick="closeMobileMenu()" class="block font-bold text-brand py-1">Bảng hiệu chữ nổi</a>
              <p class="pl-2 text-[11px] text-slate-500">Mica, Inox, Tôn sơn tĩnh điện, Alu</p>
            </div>
            <div>
              <a href="#sec-hop-den" onclick="closeMobileMenu()" class="block font-bold text-brand py-1">Bảng hiệu hộp đèn</a>
              <p class="pl-2 text-[11px] text-slate-500">Hiflex/3M, Mica hút nổi, Siêu mỏng, LED vẫy</p>
            </div>
            <div>
              <a href="#sec-den-led" onclick="closeMobileMenu()" class="block font-bold text-brand py-1">Bảng hiệu đèn LED &amp; Điện tử</a>
              <p class="pl-2 text-[11px] text-slate-500">LED ma trận, Neon Sign, Màn hình LED</p>
            </div>
            <div>
              <a href="#sec-mat-dung" onclick="closeMobileMenu()" class="block font-bold text-brand py-1">Mặt dựng &amp; Trang trí nội ngoại thất</a>
              <p class="pl-2 text-[11px] text-slate-500">Ốp Alu, Vách ngăn CNC, Tranh dán tường 3D</p>
            </div>
            <div>
              <a href="#sec-nganh-nghe" onclick="closeMobileMenu()" class="block font-bold text-brand py-1">Dịch vụ theo ngành nghề</a>
              <p class="pl-2 text-[11px] text-slate-500">Spa, Quán Cafe, Shop thời trang, Công ty</p>
            </div>
          </div>
        </li>

        <li><a href="#du-an" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded hover:bg-brand-light hover:text-brand">DỰ ÁN ĐÃ LÀM</a></li>
        <li><a href="#bang-gia" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded hover:bg-brand-light hover:text-brand">BẢNG GIÁ</a></li>
        <li><a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded hover:bg-brand-light hover:text-brand">TIN TỨC</a></li>
        <li><a href="#lien-he" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded hover:bg-brand-light hover:text-brand">LIÊN HỆ</a></li>
      </ul>
    </div>
    <div class="p-3 border-t border-slate-200 bg-slate-50 text-xs text-slate-600 space-y-1">
      <div class="font-bold text-slate-800">QUẢNG CÁO ĐỖ GIA HUY</div>
      <div><i class="fa-solid fa-phone text-brand mr-1.5"></i>0905.845.508</div>
      <div><i class="fa-solid fa-location-dot text-brand mr-1.5"></i>Thôn Trung Vĩnh, Xã Xuân Phú, TP Đà Nẵng</div>
    </div>
  </aside>

  <!-- ==================== NỘI DUNG CHÍNH ==================== -->
  <main id="trang-chu" class="w-full">

    <!-- 1. BANNER TỰ TRƯỢT 2 ẢNH (3 GIÂY) - MÁY TÍNH 1920x1000px, ĐIỆN THOẠI 300x250px -->
    <!-- Chữ nổi bật, cách xa 4 viền banner, đảm bảo KHÔNG bị thiếu chữ trên cả máy tính & điện thoại -->
    <section class="w-full py-2 sm:py-3">
      <div class="dgh-container">
        <div id="hero-slider" class="hero-slider-wrapper rounded-lg shadow-md">

          <!-- SLIDE 1 -->
          <div class="hero-slide active">
            <img
              src="https://lh3.googleusercontent.com/d/1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut=w1600"
              data-drive-id="1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut"
              alt="Thi công bảng hiệu chữ nổi chuyên nghiệp Đỗ Gia Huy"
              class="w-full h-full object-cover object-center"
              onerror="handleDriveImageError(this, 'QUANG CAO DO GIA HUY')"
            >
            <!-- Lớp phủ tối tạo độ tương phản cao cho chữ -->
            <div class="absolute inset-0 bg-gradient-to-r from-slate-950/85 via-slate-900/65 to-slate-950/45"></div>

            <!-- Vùng nội dung an toàn: padding lớn cách xa viền banner trên cả 300x250 và 1920x1000 -->
            <div class="absolute inset-0 flex items-center justify-center md:justify-start px-9 py-6 sm:px-14 sm:py-10 md:px-24 md:py-16 lg:px-32 lg:py-20">
              <div class="w-full max-w-[88%] md:max-w-[68%] text-center md:text-left">
                <p class="text-[10px] sm:text-xs md:text-base font-bold uppercase tracking-widest text-amber-400 mb-1.5 md:mb-3 drop-shadow">
                  CÔNG TY TNHH MTV QUẢNG CÁO ĐỖ GIA HUY
                </p>
                <h1 class="text-[15px] sm:text-xl md:text-4xl lg:text-5xl font-extrabold text-white leading-tight mb-2 md:mb-4 drop-shadow-md">
                  THIẾT KẾ &amp; THI CÔNG BẢNG HIỆU QUẢNG CÁO CHUYÊN NGHIỆP
                </h1>
                <p class="text-[11px] sm:text-xs md:text-lg text-slate-100 leading-relaxed mb-3 md:mb-6 drop-shadow">
                  Chữ nổi Mica – Inox 304 – Mặt dựng Alu – Hộp đèn LED. Khảo sát tận nơi, báo giá trực tiếp tại xưởng Đà Nẵng.
                </p>
                <div class="flex flex-wrap items-center justify-center md:justify-start gap-2 md:gap-4">
                  <a href="#form-bao-gia"
                    class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-5 sm:py-2 md:px-7 md:py-3 rounded-md bg-brand hover:bg-brand-dark text-white font-bold text-[11px] sm:text-xs md:text-base shadow-lg transition">
                    NHẬN BÁO GIÁ NGAY
                  </a>
                  <a href="#dich-vu"
                    class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-5 sm:py-2 md:px-7 md:py-3 rounded-md bg-white/15 hover:bg-white/25 border border-white/60 text-white font-semibold text-[11px] sm:text-xs md:text-base backdrop-blur-sm transition">
                    XEM DỊCH VỤ
                  </a>
                </div>
              </div>
            </div>
          </div>

          <!-- SLIDE 2 -->
          <div class="hero-slide">
            <img
              src="https://lh3.googleusercontent.com/d/1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN=w1600"
              data-drive-id="1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN"
              alt="Thi công mặt dựng Alu, màn hình LED, đèn Neon Sign Đỗ Gia Huy"
              class="w-full h-full object-cover object-center"
              onerror="handleDriveImageError(this, 'MAT DUNG ALU & DEN LED')"
            >
            <div class="absolute inset-0 bg-gradient-to-r from-slate-950/85 via-red-950/60 to-slate-950/45"></div>

            <!-- Vùng nội dung an toàn: padding lớn cách xa viền banner trên cả 300x250 và 1920x1000 -->
            <div class="absolute inset-0 flex items-center justify-center md:justify-start px-9 py-6 sm:px-14 sm:py-10 md:px-24 md:py-16 lg:px-32 lg:py-20">
              <div class="w-full max-w-[88%] md:max-w-[68%] text-center md:text-left">
                <p class="text-[10px] sm:text-xs md:text-base font-bold uppercase tracking-widest text-amber-400 mb-1.5 md:mb-3 drop-shadow">
                  ĐẸP BỀN VỮNG – NÂNG TẦM THƯƠNG HIỆU
                </p>
                <h2 class="text-[15px] sm:text-xl md:text-4xl lg:text-5xl font-extrabold text-white leading-tight mb-2 md:mb-4 drop-shadow-md">
                  MẶT DỰNG ALU – HỘP ĐÈN HÚT NỔI – LED MA TRẬN &amp; NEON SIGN
                </h2>
                <p class="text-[11px] sm:text-xs md:text-lg text-slate-100 leading-relaxed mb-3 md:mb-6 drop-shadow">
                  Thi công trọn gói cho Spa, Quán Cafe, Showroom, Văn phòng, Nhà xưởng. Bảo hành dài hạn – Hotline: 0905.845.508.
                </p>
                <div class="flex flex-wrap items-center justify-center md:justify-start gap-2 md:gap-4">
                  <a href="#du-an"
                    class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-5 sm:py-2 md:px-7 md:py-3 rounded-md bg-amber-500 hover:bg-amber-600 text-slate-950 font-bold text-[11px] sm:text-xs md:text-base shadow-lg transition">
                    XEM DỰ ÁN ĐÃ LÀM
                  </a>
                  <a href="#bang-gia"
                    class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-5 sm:py-2 md:px-7 md:py-3 rounded-md bg-white/15 hover:bg-white/25 border border-white/60 text-white font-semibold text-[11px] sm:text-xs md:text-base backdrop-blur-sm transition">
                    XEM BẢNG GIÁ
                  </a>
                </div>
              </div>
            </div>
          </div>

          <!-- Nút điều hướng banner nhỏ gọn sát 2 bên không che chữ -->
          <button id="prev-slide" type="button" aria-label="Banner trước"
            class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 md:w-11 md:h-11 rounded-full bg-black/40 hover:bg-brand text-white flex items-center justify-center transition">
            <i class="fa-solid fa-chevron-left text-xs md:text-base"></i>
          </button>
          <button id="next-slide" type="button" aria-label="Banner sau"
            class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 md:w-11 md:h-11 rounded-full bg-black/40 hover:bg-brand text-white flex items-center justify-center transition">
            <i class="fa-solid fa-chevron-right text-xs md:text-base"></i>
          </button>

          <!-- Chấm chỉ báo slide -->
          <div class="absolute bottom-2 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
            <button type="button" class="slider-dot w-2.5 h-2.5 rounded-full bg-white transition" data-index="0" aria-label="Slide 1"></button>
            <button type="button" class="slider-dot w-2.5 h-2.5 rounded-full bg-white/45 transition" data-index="1" aria-label="Slide 2"></button>
          </div>

        </div>
      </div>
    </section>

    <!-- 2. THANH DANH MỤC NHANH TRANG CHỦ (CHỮ NHỎ GỌN, DỄ DÙNG TRÊN MOBILE & DESKTOP) -->
    <section class="w-full py-2 border-b border-slate-100 bg-slate-50/70">
      <div class="dgh-container">
        <div class="flex items-center gap-1.5 sm:gap-2 overflow-x-auto no-scrollbar py-1">
          <button type="button" onclick="filterCategory('all', this)"
            class="cat-pill active-pill shrink-0 px-3 py-1.5 rounded-md text-[11px] sm:text-xs font-semibold bg-brand text-white transition whitespace-nowrap">
            Tất cả dịch vụ
          </button>
          <button type="button" onclick="filterCategory('chu-noi', this)"
            class="cat-pill shrink-0 px-3 py-1.5 rounded-md text-[11px] sm:text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:border-brand hover:text-brand transition whitespace-nowrap">
            Bảng hiệu chữ nổi
          </button>
          <button type="button" onclick="filterCategory('hop-den', this)"
            class="cat-pill shrink-0 px-3 py-1.5 rounded-md text-[11px] sm:text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:border-brand hover:text-brand transition whitespace-nowrap">
            Bảng hiệu hộp đèn
          </button>
          <button type="button" onclick="filterCategory('den-led', this)"
            class="cat-pill shrink-0 px-3 py-1.5 rounded-md text-[11px] sm:text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:border-brand hover:text-brand transition whitespace-nowrap">
            Đèn LED &amp; Điện tử
          </button>
          <button type="button" onclick="filterCategory('mat-dung', this)"
            class="cat-pill shrink-0 px-3 py-1.5 rounded-md text-[11px] sm:text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:border-brand hover:text-brand transition whitespace-nowrap">
            Mặt dựng &amp; Nội ngoại thất
          </button>
          <button type="button" onclick="filterCategory('nganh-nghe', this)"
            class="cat-pill shrink-0 px-3 py-1.5 rounded-md text-[11px] sm:text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:border-brand hover:text-brand transition whitespace-nowrap">
            Dịch vụ theo ngành nghề
          </button>
        </div>
      </div>
    </section>

    <!-- 3. DỊCH VỤ / LOẠI BẢNG HIỆU (LƯỚI SẢN PHẨM CHUẨN FLATSOME: 2 CỘT TRÊN MOBILE, 4 CỘT TRÊN MÁY TÍNH) -->
    <section id="dich-vu" class="w-full py-6 md:py-8">
      <div class="dgh-container space-y-8 md:space-y-10" id="services-container">
        <!-- Nội dung từng danh mục được render tự động chuẩn xác từ dữ liệu -->
      </div>
    </section>

    <!-- 4. DỰ ÁN ĐÃ LÀM -->
    <section id="du-an" class="w-full py-6 md:py-9 bg-slate-50 border-t border-b border-slate-200">
      <div class="dgh-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base md:text-lg">DỰ ÁN ĐÃ LÀM</h2>
          <a href="#form-bao-gia" class="text-xs font-semibold text-brand hover:underline whitespace-nowrap">
            Tư vấn thi công <i class="fa-solid fa-angle-right ml-0.5"></i>
          </a>
        </div>
        <div id="projects-grid" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4">
          <!-- Render 4 dự án thực tế -->
        </div>
      </div>
    </section>

    <!-- 5. GIỚI THIỆU CÔNG TY -->
    <section id="gioi-thieu" class="w-full py-6 md:py-9">
      <div class="dgh-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base md:text-lg">GIỚI THIỆU CÔNG TY</h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center bg-white border border-slate-200 rounded-lg p-4 sm:p-6">
          <div class="lg:col-span-7 space-y-3 text-xs sm:text-sm leading-relaxed text-slate-600">
            <h3 class="text-base sm:text-lg font-bold text-slate-900">
              CÔNG TY TNHH MTV QUẢNG CÁO ĐỖ GIA HUY
            </h3>
            <p>
              Được thành lập từ năm 2016 (MST: <strong>4001094463</strong>), <strong>Quảng Cáo Đỗ Gia Huy</strong> là đơn vị chuyên thiết kế, gia công và lắp đặt trọn gói các hạng mục bảng hiệu quảng cáo, chữ nổi Mica – Inox, hộp đèn, đèn LED ma trận, Neon Sign và mặt dựng Alu tại Đà Nẵng cùng khu vực miền Trung.
            </p>
            <p>
              Với xưởng sản xuất trực tiếp trang bị máy CNC, Laser hiện đại cùng đội ngũ kỹ thuật lành nghề, chúng tôi cam kết sản phẩm sắc nét, vật tư chính hãng, tiến độ đúng hẹn và chi phí tối ưu nhất cho khách hàng.
            </p>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
              <div class="p-3 rounded-md bg-slate-50 border border-slate-200 text-center">
                <div class="text-base sm:text-lg font-extrabold text-brand">10+ Năm</div>
                <div class="text-[11px] text-slate-600">Kinh nghiệm thi công</div>
              </div>
              <div class="p-3 rounded-md bg-slate-50 border border-slate-200 text-center">
                <div class="text-base sm:text-lg font-extrabold text-brand">500+</div>
                <div class="text-[11px] text-slate-600">Công trình hoàn thiện</div>
              </div>
              <div class="p-3 rounded-md bg-slate-50 border border-slate-200 text-center">
                <div class="text-base sm:text-lg font-extrabold text-brand">Trực tiếp</div>
                <div class="text-[11px] text-slate-600">Giá gốc tại xưởng</div>
              </div>
              <div class="p-3 rounded-md bg-slate-50 border border-slate-200 text-center">
                <div class="text-base sm:text-lg font-extrabold text-brand">12-24 Tháng</div>
                <div class="text-[11px] text-slate-600">Bảo hành tận tâm</div>
              </div>
            </div>
          </div>

          <div class="lg:col-span-5">
            <div class="rounded-lg overflow-hidden border border-slate-200 aspect-[16/10] bg-slate-100">
              <img
                src="https://lh3.googleusercontent.com/d/1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6=w900"
                data-drive-id="1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6"
                alt="Thi công quảng cáo Đỗ Gia Huy Đà Nẵng"
                class="w-full h-full object-cover"
                onerror="handleDriveImageError(this, 'DO GIA HUY')"
              >
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 6. BẢNG GIÁ THAM KHẢO -->
    <section id="bang-gia" class="w-full py-6 md:py-9 bg-slate-50 border-t border-b border-slate-200">
      <div class="dgh-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base md:text-lg">BẢNG GIÁ THI CÔNG THAM KHẢO</h2>
          <a href="#form-bao-gia" class="text-xs font-semibold text-brand hover:underline whitespace-nowrap">
            Nhận báo giá chi tiết <i class="fa-solid fa-angle-right ml-0.5"></i>
          </a>
        </div>

        <div class="bg-white border border-slate-200 rounded-lg overflow-hidden">
          <div class="overflow-x-auto w-full">
            <table class="w-full text-left border-collapse text-xs sm:text-sm">
              <thead>
                <tr class="bg-brand text-white">
                  <th class="py-2.5 px-3 sm:px-4 font-semibold">Hạng mục thi công</th>
                  <th class="py-2.5 px-3 sm:px-4 font-semibold">Quy cách / Vật liệu</th>
                  <th class="py-2.5 px-3 sm:px-4 font-semibold text-right whitespace-nowrap">Đơn giá tham khảo</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-200">
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-800">Ốp mặt dựng Alu (Aluminium)</td>
                  <td class="py-2.5 px-3 sm:px-4 text-slate-600">Khung sắt hộp mạ kẽm, tấm Alu Alcorest/Triều Chen dày 3mm</td>
                  <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand whitespace-nowrap">480.000đ – 650.000đ/m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-800">Chữ nổi Mica / Viền Inox</td>
                  <td class="py-2.5 px-3 sm:px-4 text-slate-600">Mica Đài Loan 2-3mm, uốn nổi chân, tùy chọn LED hắt sáng</td>
                  <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand whitespace-nowrap">950.000đ – 1.850.000đ/m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-800">Chữ nổi Inox 304 vàng gương / đồng</td>
                  <td class="py-2.5 px-3 sm:px-4 text-slate-600">Inox 304 chống gỉ ngoài trời, cắt laser sắc nét, hàn chân kín</td>
                  <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand whitespace-nowrap">2.600.000đ – 3.800.000đ/m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-800">Hộp đèn bạt Hiflex / Hộp đèn hút nổi</td>
                  <td class="py-2.5 px-3 sm:px-4 text-slate-600">Khung nhôm/sắt mạ kẽm, đèn LED thanh siêu sáng tiết kiệm điện</td>
                  <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand whitespace-nowrap">550.000đ – 1.450.000đ/bộ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 sm:px-4 font-semibold text-slate-800">Bảng LED ma trận / Đèn Neon Sign</td>
                  <td class="py-2.5 px-3 sm:px-4 text-slate-600">Module P10 ngoài trời hoặc dây LED Neon silicon 12V uốn chữ</td>
                  <td class="py-2.5 px-3 sm:px-4 text-right font-bold text-brand whitespace-nowrap">Liên hệ khảo sát</td>
                </tr>
              </tbody>
            </table>
          </div>
          <div class="px-3 sm:px-4 py-2.5 bg-slate-50 border-t border-slate-200 text-[11px] sm:text-xs text-slate-500">
            * Giá trên mang tính tham khảo và thay đổi theo kích thước, độ cao lắp đặt thực tế. Liên hệ <strong>0905.845.508</strong> để được khảo sát miễn phí.
          </div>
        </div>
      </div>
    </section>

    <!-- 7. DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC) -->
    <section id="tin-tuc" class="w-full py-6 md:py-9">
      <div class="dgh-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base md:text-lg">TIN TỨC &amp; KINH NGHIỆM LÀM BẢNG HIỆU</h2>
        </div>
        <div id="news-grid" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4">
          <!-- Render danh mục bài viết trang chủ -->
        </div>
      </div>
    </section>

    <!-- 8. FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ + GOOGLE MAP + FANPAGE -->
    <section id="lien-he" class="w-full py-6 md:py-10 bg-slate-50 border-t border-slate-200">
      <div class="dgh-container space-y-6 md:space-y-8">

        <!-- Form Yêu Cầu & Báo Giá trực tiếp trên trang chủ -->
        <div id="form-bao-gia" class="bg-white border border-slate-200 rounded-lg p-4 sm:p-6 shadow-sm">
          <div class="flatsome-section-title">
            <h2 class="text-sm sm:text-base md:text-lg">FORM YÊU CẦU TƯ VẤN &amp; BÁO GIÁ</h2>
          </div>

          <form id="quote-form" class="grid grid-cols-1 md:grid-cols-12 gap-3 sm:gap-4">
            <div class="md:col-span-4">
              <label for="q-name" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
              <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn"
                class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-md focus:outline-none focus:border-brand">
            </div>
            <div class="md:col-span-4">
              <label for="q-phone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
              <input id="q-phone" type="tel" required placeholder="VD: 0905.xxx.xxx"
                class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-md focus:outline-none focus:border-brand">
            </div>
            <div class="md:col-span-4">
              <label for="q-service" class="block text-xs font-semibold text-slate-700 mb-1">Loại bảng hiệu cần làm</label>
              <select id="q-service"
                class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-md bg-white focus:outline-none focus:border-brand">
                <option value="Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)">Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)</option>
                <option value="Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)</option>
                <option value="Bảng hiệu đèn LED ma trận / Neon Sign / Màn hình LED">Bảng hiệu đèn LED ma trận / Neon Sign / Màn hình LED</option>
                <option value="Ốp mặt dựng Alu / Vách ngăn CNC / Tranh dán tường 3D">Ốp mặt dựng Alu / Vách ngăn CNC / Tranh dán tường 3D</option>
                <option value="Thi công trọn gói theo ngành nghề (Spa / Cafe / Shop / Công ty)">Thi công trọn gói theo ngành nghề (Spa / Cafe / Shop / Công ty)</option>
              </select>
            </div>
            <div class="md:col-span-6">
              <label for="q-address" class="block text-xs font-semibold text-slate-700 mb-1">Địa điểm thi công</label>
              <input id="q-address" type="text" placeholder="Quận/Huyện, TP Đà Nẵng hoặc tỉnh lân cận"
                class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-md focus:outline-none focus:border-brand">
            </div>
            <div class="md:col-span-6">
              <label for="q-size" class="block text-xs font-semibold text-slate-700 mb-1">Kích thước dự kiến (nếu có)</label>
              <input id="q-size" type="text" placeholder="VD: Ngang 4m x Cao 1.2m"
                class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-md focus:outline-none focus:border-brand">
            </div>
            <div class="md:col-span-12">
              <label for="q-note" class="block text-xs font-semibold text-slate-700 mb-1">Nội dung yêu cầu chi tiết</label>
              <textarea id="q-note" rows="3" placeholder="Mô tả ý tưởng, nội dung bảng hiệu hoặc các sản phẩm bạn quan tâm..."
                class="w-full p-3 text-xs sm:text-sm border border-slate-300 rounded-md focus:outline-none focus:border-brand"></textarea>
            </div>
            <div class="md:col-span-12 flex flex-col sm:flex-row sm:items-center justify-between gap-3 pt-1">
              <p class="text-[11px] sm:text-xs text-slate-500">
                <i class="fa-solid fa-shield-halved text-brand mr-1"></i>
                Kỹ thuật viên Đỗ Gia Huy sẽ liên hệ tư vấn &amp; báo giá trong vòng 15 phút.
              </p>
              <button type="submit"
                class="px-6 py-2.5 rounded-md bg-brand hover:bg-brand-dark text-white font-bold text-xs sm:text-sm uppercase tracking-wide shadow transition shrink-0">
                <i class="fa-solid fa-paper-plane mr-1.5"></i>GỬI YÊU CẦU BÁO GIÁ
              </button>
            </div>
          </form>
        </div>

        <!-- Google Map & Fanpage Facebook hiển thị trực tiếp ngoài trang chủ -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">

          <!-- Bản đồ Google Map ngoài trang chủ -->
          <div class="lg:col-span-7 bg-white border border-slate-200 rounded-lg p-4 shadow-sm flex flex-col">
            <div class="flatsome-section-title">
              <h2 class="text-sm sm:text-base">BẢN ĐỒ ĐƯỜNG ĐI GOOGLE MAP</h2>
              <a href="https://www.google.com/maps/search/?api=1&query=Thôn+Trung+Vĩnh,+Xã+Xuân+Phú,+TP+Đà+Nẵng" target="_blank" rel="noopener noreferrer"
                class="text-xs font-semibold text-brand hover:underline whitespace-nowrap">
                Mở bản đồ lớn <i class="fa-solid fa-arrow-up-right-from-square ml-0.5 text-[10px]"></i>
              </a>
            </div>
            <p class="text-xs text-slate-600 mb-3">
              <i class="fa-solid fa-location-dot text-brand mr-1"></i>
              <strong>Địa chỉ xưởng:</strong> Thôn Trung Vĩnh, Xã Xuân Phú, TP Đà Nẵng
            </p>
            <div class="w-full flex-1 min-h-[260px] sm:min-h-[300px] rounded-md overflow-hidden border border-slate-200 bg-slate-100">
              <iframe
                title="Bản đồ Công ty TNHH MTV Quảng Cáo Đỗ Gia Huy"
                src="https://maps.google.com/maps?q=Th%C3%B4n%20Trung%20V%C4%A9nh,%20X%C3%A3%20Xu%C3%A2n%20Ph%C3%BA,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=14&ie=UTF8&iwloc=&output=embed"
                width="100%"
                height="100%"
                style="border:0; min-height: 280px;"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade">
              </iframe>
            </div>
          </div>

          <!-- Fanpage Facebook ngoài trang chủ -->
          <div class="lg:col-span-5 bg-white border border-slate-200 rounded-lg p-4 shadow-sm flex flex-col">
            <div class="flatsome-section-title">
              <h2 class="text-sm sm:text-base">FANPAGE FACEBOOK</h2>
            </div>

            <!-- Khung Fanpage chuẩn giao diện Facebook Page Plugin -->
            <div class="border border-slate-200 rounded-md overflow-hidden flex-1 flex flex-col bg-white">
              <!-- Ảnh bìa Fanpage -->
              <div class="relative h-32 sm:h-36 bg-slate-900 overflow-hidden">
                <img
                  src="https://lh3.googleusercontent.com/d/1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC=w800"
                  data-drive-id="1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC"
                  alt="Ảnh bìa Fanpage Quảng Cáo Đỗ Gia Huy"
                  class="w-full h-full object-cover opacity-70"
                  onerror="handleDriveImageError(this, 'FANPAGE DO GIA HUY')"
                >
                <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent"></div>

                <!-- Avatar Logo + Tên Trang -->
                <div class="absolute bottom-3 left-3 right-3 flex items-end gap-3">
                  <div class="w-14 h-14 rounded-md bg-white p-1 border-2 border-white shadow shrink-0 flex items-center justify-center overflow-hidden">
                    <img
                      src="https://lh3.googleusercontent.com/d/1lZTY2-7UPrXC0-ocHep92YFMNfQGbuV1=w200"
                      data-drive-id="1lZTY2-7UPrXC0-ocHep92YFMNfQGbuV1"
                      alt="Avatar Fanpage Đỗ Gia Huy"
                      class="w-full h-full object-contain"
                      onerror="handleDriveImageError(this, 'DGH')"
                    >
                  </div>
                  <div class="min-w-0 text-white">
                    <div class="font-bold text-sm leading-tight truncate">Quảng Cáo Đỗ Gia Huy - Đà Nẵng</div>
                    <div class="text-[11px] text-slate-200 mt-0.5">2.850 người theo dõi • Thiết kế &amp; Thi công bảng hiệu</div>
                  </div>
                </div>
              </div>

              <!-- Thanh nút Thích Trang & Nhắn Tin -->
              <div class="flex items-center justify-between gap-2 px-3 py-2.5 bg-slate-50 border-b border-slate-200">
                <a href="https://www.facebook.com/search/top?q=C%C3%B4ng%20Ty%20Qu%E1%BA%A3ng%20C%C3%A1o%20%C4%90%E1%BB%97%20Gia%20Huy" target="_blank" rel="noopener noreferrer"
                  class="flex-1 inline-flex items-center justify-center gap-1.5 py-1.5 px-3 rounded bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-semibold transition">
                  <i class="fa-brands fa-facebook"></i> Theo dõi Trang
                </a>
                <a href="https://zalo.me/0905845508" target="_blank" rel="noopener noreferrer"
                  class="flex-1 inline-flex items-center justify-center gap-1.5 py-1.5 px-3 rounded bg-white hover:bg-slate-100 border border-slate-300 text-slate-700 text-xs font-semibold transition">
                  <i class="fa-regular fa-comment-dots text-[#1877F2]"></i> Nhắn tin tư vấn
                </a>
              </div>

              <!-- Bài đăng cập nhật gần đây trên Fanpage -->
              <div class="p-3 space-y-2.5 text-xs text-slate-600 flex-1">
                <div class="flex items-start gap-2.5">
                  <i class="fa-solid fa-circle-check text-[#1877F2] mt-0.5 shrink-0"></i>
                  <p>Nhận thiết kế 3D miễn phí &amp; thi công trọn gói bảng hiệu mặt tiền Alu, chữ nổi Mica – Inox 304, hộp đèn hút nổi tại Đà Nẵng.</p>
                </div>
                <div class="flex items-start gap-2.5">
                  <i class="fa-solid fa-clock text-brand mt-0.5 shrink-0"></i>
                  <p>Giờ làm việc: Thứ 2 – Thứ 7 (07:30 – 18:00). Hỗ trợ khảo sát ngoài giờ theo lịch hẹn.</p>
                </div>
                <div class="flex items-start gap-2.5">
                  <i class="fa-solid fa-phone-volume text-emerald-600 mt-0.5 shrink-0"></i>
                  <p>Hotline / Zalo báo giá nhanh: <a href="tel:0905845508" class="font-bold text-brand hover:underline">0905.845.508</a></p>
                </div>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

  </main>

  <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
  <footer class="bg-slate-900 text-slate-300 w-full">
    <div class="dgh-container py-8 md:py-10">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 text-xs sm:text-sm">

        <!-- Cột 1: Thông tin công ty -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://lh3.googleusercontent.com/d/1lZTY2-7UPrXC0-ocHep92YFMNfQGbuV1=w250"
              data-drive-id="1lZTY2-7UPrXC0-ocHep92YFMNfQGbuV1"
              alt="Logo Đỗ Gia Huy"
              class="h-10 w-auto bg-white rounded p-1 object-contain"
              onerror="handleDriveImageError(this, 'DGH')"
            >
            <div class="leading-tight">
              <div class="font-bold text-white text-xs sm:text-sm">QUẢNG CÁO ĐỖ GIA HUY</div>
              <div class="text-[11px] text-amber-400">dogiahuy.com</div>
            </div>
          </div>
          <p class="text-xs leading-relaxed text-slate-400">
            CÔNG TY TNHH MTV QUẢNG CÁO ĐỖ GIA HUY chuyên thiết kế, sản xuất &amp; thi công bảng hiệu quảng cáo uy tín, chất lượng tại Đà Nẵng.
          </p>
          <ul class="space-y-1.5 text-xs">
            <li><i class="fa-solid fa-building text-amber-400 w-4"></i> MST: 4001094463</li>
            <li><i class="fa-solid fa-location-dot text-amber-400 w-4"></i> Thôn Trung Vĩnh, Xã Xuân Phú, TP Đà Nẵng</li>
            <li><i class="fa-solid fa-phone text-amber-400 w-4"></i> <a href="tel:0905845508" class="hover:text-white font-semibold">0905.845.508</a></li>
            <li><i class="fa-solid fa-globe text-amber-400 w-4"></i> <a href="https://dogiahuy.com" class="hover:text-white">dogiahuy.com</a></li>
          </ul>
        </div>

        <!-- Cột 2: Dịch vụ bảng hiệu -->
        <div>
          <h4 class="text-white font-bold uppercase text-xs sm:text-sm mb-3 pb-1.5 border-b border-slate-700">DỊCH VỤ / LOẠI BẢNG HIỆU</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#sec-chu-noi" class="hover:text-amber-400 transition">Bảng hiệu chữ nổi (Mica, Inox, Tôn, Alu)</a></li>
            <li><a href="#sec-hop-den" class="hover:text-amber-400 transition">Bảng hiệu hộp đèn (Hiflex, Hút nổi, LED vẫy)</a></li>
            <li><a href="#sec-den-led" class="hover:text-amber-400 transition">Bảng hiệu đèn LED &amp; Điện tử</a></li>
            <li><a href="#sec-mat-dung" class="hover:text-amber-400 transition">Mặt dựng Alu &amp; Trang trí nội ngoại thất</a></li>
            <li><a href="#sec-nganh-nghe" class="hover:text-amber-400 transition">Dịch vụ bảng hiệu theo ngành nghề</a></li>
          </ul>
        </div>

        <!-- Cột 3: Hỗ trợ khách hàng -->
        <div>
          <h4 class="text-white font-bold uppercase text-xs sm:text-sm mb-3 pb-1.5 border-b border-slate-700">LIÊN KẾT NHANH</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#trang-chu" class="hover:text-amber-400 transition">Trang chủ</a></li>
            <li><a href="#gioi-thieu" class="hover:text-amber-400 transition">Giới thiệu công ty</a></li>
            <li><a href="#du-an" class="hover:text-amber-400 transition">Dự án đã hoàn thiện</a></li>
            <li><a href="#bang-gia" class="hover:text-amber-400 transition">Bảng giá thi công tham khảo</a></li>
            <li><a href="#tin-tuc" class="hover:text-amber-400 transition">Tin tức &amp; Tư vấn bảng hiệu</a></li>
          </ul>
        </div>

        <!-- Cột 4: Cam kết & Kết nối -->
        <div>
          <h4 class="text-white font-bold uppercase text-xs sm:text-sm mb-3 pb-1.5 border-b border-slate-700">KẾT NỐI VỚI CHÚNG TÔI</h4>
          <p class="text-xs text-slate-400 mb-3">
            Nhận tư vấn mẫu mã, khảo sát đo đạc thực tế và báo giá trực tiếp qua Zalo hoặc Hotline.
          </p>
          <div class="flex items-center gap-2.5">
            <a href="https://zalo.me/0905845508" target="_blank" rel="noopener noreferrer"
              class="px-3 py-2 rounded bg-[#0068FF] hover:opacity-90 text-white text-xs font-bold inline-flex items-center gap-1.5">
              <span>Zalo</span>
            </a>
            <a href="https://www.facebook.com/search/top?q=C%C3%B4ng%20Ty%20Qu%E1%BA%A3ng%20C%C3%A1o%20%C4%90%E1%BB%97%20Gia%20Huy" target="_blank" rel="noopener noreferrer"
              class="px-3 py-2 rounded bg-[#1877F2] hover:opacity-90 text-white text-xs font-bold inline-flex items-center gap-1.5">
              <i class="fa-brands fa-facebook-f"></i><span>Facebook</span>
            </a>
            <a href="tel:0905845508"
              class="px-3 py-2 rounded bg-brand hover:bg-brand-dark text-white text-xs font-bold inline-flex items-center gap-1.5">
              <i class="fa-solid fa-phone"></i><span>Gọi</span>
            </a>
          </div>
        </div>

      </div>
    </div>

    <!-- Bản quyền -->
    <div class="bg-slate-950 py-3 border-t border-slate-800 text-center text-[11px] sm:text-xs text-slate-400">
      <div class="dgh-container">
        © 2026 CÔNG TY TNHH MTV QUẢNG CÁO ĐỖ GIA HUY (dogiahuy.com). All rights reserved.
      </div>
    </div>
  </footer>

  <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE ==================== -->
  <!-- Tương thích hoàn hảo trên cả máy tính và điện thoại -->
  <div class="floating-contact-bar">
    <!-- Nút Zalo -->
    <a href="https://zalo.me/0905845508" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo 0905.845.508"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-700 text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition">
      <span class="hidden md:inline text-xs font-bold pl-1">Chat Zalo</span>
      <span class="w-6 h-6 sm:w-7 sm:h-7 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] sm:text-[11px] flex items-center justify-center leading-none">Zalo</span>
    </a>

    <!-- Nút Facebook -->
    <a href="https://www.facebook.com/search/top?q=C%C3%B4ng%20Ty%20Qu%E1%BA%A3ng%20C%C3%A1o%20%C4%90%E1%BB%97%20Gia%20Huy" target="_blank" rel="noopener noreferrer" aria-label="Fanpage Facebook Đỗ Gia Huy"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-800 text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition">
      <span class="hidden md:inline text-xs font-bold pl-1">Facebook</span>
      <span class="w-6 h-6 sm:w-7 sm:h-7 rounded-full bg-white text-[#1877F2] flex items-center justify-center">
        <i class="fa-brands fa-facebook-f text-xs sm:text-sm"></i>
      </span>
    </a>

    <!-- Nút Hotline -->
    <a href="tel:0905845508" aria-label="Gọi Hotline 0905.845.508"
      class="pulse-hotline flex items-center gap-2 bg-brand hover:bg-brand-dark text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition">
      <span class="hidden md:inline text-xs font-bold pl-1">0905.845.508</span>
      <span class="w-6 h-6 sm:w-7 sm:h-7 rounded-full bg-white text-brand flex items-center justify-center">
        <i class="fa-solid fa-phone text-xs sm:text-sm"></i>
      </span>
    </a>
  </div>

  <!-- ==================== GIỎ HÀNG / DANH SÁCH BÁO GIÁ (OFF-CANVAS FLATSOME) ==================== -->
  <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-[95] hidden"></div>
  <aside id="cart-drawer" class="fixed top-0 right-0 bottom-0 w-[320px] max-w-[90vw] bg-white z-[100] transform translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
    <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200 bg-slate-900 text-white">
      <span class="text-xs font-bold uppercase tracking-wide"><i class="fa-solid fa-bag-shopping mr-1.5"></i>GIỎ HÀNG / BÁO GIÁ</span>
      <button id="close-cart-btn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 flex items-center justify-center rounded hover:bg-white/15">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>
    </div>
    <div id="cart-items-list" class="flex-1 overflow-y-auto p-3 space-y-3 text-xs">
      <!-- Render sản phẩm trong giỏ -->
    </div>
    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between text-sm font-bold text-slate-900">
        <span>Tạm tính:</span>
        <span id="cart-total-price" class="text-brand">0đ</span>
      </div>
      <button id="checkout-quote-btn" type="button"
        class="w-full py-2.5 rounded-md bg-brand hover:bg-brand-dark text-white text-xs font-bold uppercase tracking-wide transition">
        Gửi yêu cầu báo giá giỏ hàng
      </button>
    </div>
  </aside>

  <!-- ==================== MODAL XEM NHANH SẢN PHẨM (FLATSOME QUICK VIEW) ==================== -->
  <div id="product-modal" class="fixed inset-0 bg-black/60 z-[110] hidden items-center justify-center p-3 sm:p-4">
    <div class="bg-white rounded-lg max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button id="close-product-modal" type="button" aria-label="Đóng"
        class="absolute top-2.5 right-2.5 z-10 w-8 h-8 rounded-full bg-white/90 border border-slate-200 text-slate-700 hover:text-brand flex items-center justify-center shadow">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="product-modal-body" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- ==================== MODAL ĐỌC BÀI VIẾT TIN TỨC ==================== -->
  <div id="article-modal" class="fixed inset-0 bg-black/60 z-[110] hidden items-center justify-center p-3 sm:p-4">
    <div class="bg-white rounded-lg max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button id="close-article-modal" type="button" aria-label="Đóng bài viết"
        class="absolute top-2.5 right-2.5 z-10 w-8 h-8 rounded-full bg-white/90 border border-slate-200 text-slate-700 hover:text-brand flex items-center justify-center shadow">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="article-modal-body" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- ==================== HỘP THÔNG BÁO TOAST (THAY THẾ ALERT) ==================== -->
  <div id="toast-box" class="fixed top-4 left-1/2 -translate-x-1/2 z-[120] hidden max-w-[92vw] sm:max-w-md bg-slate-900 text-white px-4 py-3 rounded-lg shadow-xl text-xs sm:text-sm font-medium items-center gap-2.5 border-l-4 border-amber-400">
    <i class="fa-solid fa-circle-check text-amber-400 text-base shrink-0"></i>
    <span id="toast-message"></span>
  </div>

  <!-- ==================== JAVASCRIPT XỬ LÝ TOÀN BỘ WEBSITE ==================== -->
  <script>
    /* Hàm xử lý fallback ảnh Google Drive đảm bảo ảnh luôn hiển thị */
    function driveUrl(id, size = 800) {
      return `https://lh3.googleusercontent.com/d/${id}=w${size}`;
    }

    function handleDriveImageError(img, fallbackText) {
      const id = img.getAttribute('data-drive-id');
      const stage = img.getAttribute('data-fallback-stage') || '0';
      if (id && stage === '0') {
        img.setAttribute('data-fallback-stage', '1');
        img.src = `https://drive.google.com/thumbnail?id=${id}&sz=w800`;
      } else {
        img.onerror = null;
        const label = encodeURIComponent(fallbackText || 'DO GIA HUY');
        img.src = `https://placehold.co/600x450/f1f5f9/b91c1c?text=${label}`;
      }
    }

    /* Định dạng tiền VNĐ chuẩn Flatsome */
    function formatVND(amount) {
      return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + 'đ';
    }

    /* Dữ liệu Danh mục & Sản phẩm chính xác 100% theo yêu cầu */
    const serviceCategories = [
      {
        id: 'chu-noi',
        title: 'Bảng hiệu chữ nổi',
        items: [
          {
            id: 'p1',
            subCategory: 'Chữ nổi Mica (có đèn / không đèn)',
            name: 'Chữ nổi mica vàng, viền inox vàng gương',
            driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
            oldPrice: 1850000,
            salePrice: 1550000,
            unit: '/m²',
            discount: 16,
            desc: 'Mặt mica Đài Loan màu vàng nổi bật kết hợp viền inox vàng gương 304 sang trọng, tùy chọn gắn LED sáng mặt siêu bền ngoài trời.'
          },
          {
            id: 'p2',
            subCategory: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
            name: 'Chữ nổi inox vàng đồng 304',
            driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
            oldPrice: 3400000,
            salePrice: 2890000,
            unit: '/m²',
            discount: 15,
            desc: 'Gia công từ Inox 304 cao cấp chống oxy hóa, uốn nổi tinh xảo, phù hợp cho bảng hiệu công ty, khách sạn, showroom cao cấp.'
          },
          {
            id: 'p3',
            subCategory: 'Chữ nổi Tôn sơn tĩnh điện',
            name: 'Chữ Tôn Sơn Tĩnh Điện',
            driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
            oldPrice: 1600000,
            salePrice: 1350000,
            unit: '/m²',
            discount: 16,
            desc: 'Chữ tôn mạ kẽm sơn tĩnh điện chịu lực và thời tiết cực tốt, lý tưởng cho bộ chữ kích thước lớn lắp trên tòa nhà, nhà xưởng.'
          },
          {
            id: 'p4',
            subCategory: 'Chữ nổi Alu',
            name: 'Chữ nổi Alu',
            driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
            oldPrice: 1300000,
            salePrice: 1090000,
            unit: '/m²',
            discount: 16,
            desc: 'Chữ nổi cắt CNC từ tấm hợp kim nhôm Aluminium nhẹ, độ bền cao, đa dạng màu sắc với mức chi phí tiết kiệm.'
          }
        ]
      },
      {
        id: 'hop-den',
        title: 'Bảng hiệu hộp đèn',
        items: [
          {
            id: 'p5',
            subCategory: 'Hộp đèn bạt Hiflex / bạt 3M',
            name: 'Hộp đèn in bạt Hiflex',
            driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
            oldPrice: 750000,
            salePrice: 620000,
            unit: '/m²',
            discount: 17,
            desc: 'Hộp đèn khung sắt mạ kẽm căng bạt Hiflex hoặc bạt 3M xuyên sáng in UV sắc nét, hệ thống LED bên trong sáng đều cả đêm.'
          },
          {
            id: 'p6',
            subCategory: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
            name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
            driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
            oldPrice: 1450000,
            salePrice: 1190000,
            unit: '/bộ',
            discount: 18,
            desc: 'Hộp đèn mica hút nổi 2 mặt viền nhôm định hình bền đẹp, kích thước 40x60cm chuẩn gọn, thu hút người đi đường từ 2 hướng.'
          },
          {
            id: 'p7',
            subCategory: 'Hộp đèn siêu mỏng (tranh điện)',
            name: 'Hộp đèn siêu mỏng',
            driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
            oldPrice: 1650000,
            salePrice: 1390000,
            unit: '/bộ',
            discount: 16,
            desc: 'Tranh điện khung nhôm nắp bật hoặc nắp hít nam châm siêu mỏng chỉ 1.5–2.5cm, dễ thay đổi hình ảnh menu cho quán ăn, Spa.'
          },
          {
            id: 'p8',
            subCategory: 'Hộp đèn LED vẫy',
            name: 'Hộp Đèn LED Vẫy',
            driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
            oldPrice: 1950000,
            salePrice: 1650000,
            unit: '/bộ',
            discount: 15,
            desc: 'Biển LED vẫy 2 mặt chạy hiệu ứng nhấp nháy nổi bật vào buổi tối, tiết kiệm điện năng, thu hút khách hàng từ xa.'
          }
        ]
      },
      {
        id: 'den-led',
        title: 'Bảng hiệu đèn LED & Điện tử',
        items: [
          {
            id: 'p9',
            subCategory: 'Bảng hiệu LED ma trận (chạy chữ)',
            name: 'Biển LED ma trận',
            driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
            oldPrice: 6800000,
            salePrice: 5800000,
            unit: '/m²',
            discount: 15,
            desc: 'Biển LED ma trận P10 ngoài trời chống nước, dễ dàng thay đổi nội dung chạy chữ quảng cáo khuyến mãi trực tiếp qua điện thoại.'
          },
          {
            id: 'p10',
            subCategory: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
            name: 'Thi công đèn Neon Sign LED',
            driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
            oldPrice: 1800000,
            salePrice: 1490000,
            unit: '/bộ',
            discount: 17,
            desc: 'Uốn chữ và logo nghệ thuật bằng dây LED Neon silicon 12V an toàn, ánh sáng rực rỡ tạo góc check-in ấn tượng cho quán Cafe, Studio.'
          },
          {
            id: 'p11',
            subCategory: 'Màn hình LED quảng cáo',
            name: 'Màn hình LED quảng cáo',
            driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
            oldPrice: 14500000,
            salePrice: 12900000,
            unit: '/m²',
            discount: 11,
            desc: 'Thi công màn hình LED trong nhà và ngoài trời độ phân giải cao, trình chiếu video sắc nét cho showroom, sự kiện và mặt tiền lớn.'
          }
        ]
      },
      {
        id: 'mat-dung',
        title: 'Mặt dựng & Trang trí nội ngoại thất',
        items: [
          {
            id: 'p12',
            subCategory: 'Ốp mặt dựng Alu (Aluminium)',
            name: 'Thi công tấm ALu',
            driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
            oldPrice: 650000,
            salePrice: 540000,
            unit: '/m²',
            discount: 17,
            desc: 'Ốp mặt dựng tấm nhôm nhựa Alu chuyên nghiệp, xử lý mối nối thẩm mỹ, chống thấm, cách nhiệt tốt và bền đẹp nhiều năm.'
          },
          {
            id: 'p13',
            subCategory: 'Vách ngăn CNC / Cắt khắc Laser',
            name: 'Vách ngăn CNC',
            driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
            oldPrice: 1250000,
            salePrice: 1050000,
            unit: '/m²',
            discount: 16,
            desc: 'Cắt khắc CNC hoa văn nghệ thuật trên gỗ MDF, nhựa PVC Foamex, Alu làm vách ngăn văn phòng, showroom và nhà ở hiện đại.'
          },
          {
            id: 'p14',
            subCategory: 'Tranh dán tường, decal kính văn phòng',
            name: 'Tranh Dán Tường 3D',
            driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
            oldPrice: 320000,
            salePrice: 260000,
            unit: '/m²',
            discount: 19,
            desc: 'In tranh dán tường 3D khổ lớn công nghệ UV sắc nét và thi công decal mờ, decal cắt logo cho cửa kính văn phòng chuyên nghiệp.'
          }
        ]
      },
      {
        id: 'nganh-nghe',
        title: 'Dịch vụ theo ngành nghề',
        items: [
          {
            id: 'p15',
            subCategory: 'Bảng hiệu Spa / Thẩm mỹ viện',
            name: 'Bảng Quảng Cáo Spa',
            driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
            oldPrice: 4500000,
            salePrice: 3850000,
            unit: '/gói',
            discount: 14,
            desc: 'Thiết kế tinh tế, sang trọng chuẩn thẩm mỹ viện với chữ nổi Inox vàng gương hoặc Mica hắt LED nền tinh gọn, thu hút phái đẹp.'
          },
          {
            id: 'p16',
            subCategory: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
            name: 'Bảng hiệu Quán Cafe',
            driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
            oldPrice: 3800000,
            salePrice: 3200000,
            unit: '/gói',
            discount: 16,
            desc: 'Phong cách trẻ trung, nổi bật cả ngày lẫn đêm với kết hợp khung sắt sơn tĩnh điện, hộp đèn hút nổi và chữ nổi gắn LED ấm.'
          },
          {
            id: 'p17',
            subCategory: 'Bảng hiệu Shop thời trang / Showroom',
            name: 'Bảng hiệu Shop thời trang',
            driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
            oldPrice: 4200000,
            salePrice: 3550000,
            unit: '/gói',
            discount: 15,
            desc: 'Tôn vinh phong cách riêng của thương hiệu thời trang, phối màu sắc và ánh sáng hiện đại giúp cửa hàng nổi bật trên tuyến phố.'
          },
          {
            id: 'p18',
            subCategory: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
            name: 'Bảng hiệu Công ty',
            driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
            oldPrice: 2800000,
            salePrice: 2350000,
            unit: '/gói',
            discount: 16,
            desc: 'Thi công bảng tên công ty Inox ăn mòn, bảng mặt dựng nhà xưởng và backdrop văn phòng chuẩn nhận diện thương hiệu doanh nghiệp.'
          }
        ]
      }
    ];

    /* Dữ liệu Dự án đã làm chính xác 100% theo yêu cầu */
    const projectsData = [
      {
        id: 'pr1',
        category: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
        name: 'Quán sữa chua cô Tây',
        driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
        location: 'TP Đà Nẵng',
        desc: 'Thi công trọn gói mặt dựng Alu kết hợp bộ chữ nổi Mica có đèn sáng nổi bật cho mặt tiền Quán sữa chua cô Tây.'
      },
      {
        id: 'pr2',
        category: 'Hộp đèn / LED vẫy',
        name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
        driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
        location: 'TP Đà Nẵng',
        desc: 'Hạng mục hộp đèn quảng cáo và bảng hiệu nhận diện thương hiệu chuẩn sắc nét cho văn phòng bảo hiểm nhân thọ Hàn Quốc.'
      },
      {
        id: 'pr3',
        category: 'Backdrop lễ tân / Văn phòng',
        name: 'Backdrop Quầy Lễ Tân',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        location: 'TP Đà Nẵng',
        desc: 'Thiết kế và lắp đặt vách Backdrop quầy lễ tân kết hợp logo chữ nổi sang trọng, nâng tầm hình ảnh doanh nghiệp.'
      },
      {
        id: 'pr4',
        category: 'Chữ nổi nghệ thuật / Neon Sign',
        name: 'Chữ nổi nghệ thuật',
        driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
        location: 'TP Đà Nẵng',
        desc: 'Gia công bộ chữ nổi nghệ thuật kết hợp hiệu ứng ánh sáng LED sắc nét, thẩm mỹ cao cho không gian trưng bày.'
      }
    ];

    /* Dữ liệu Danh mục bài viết trang chủ (Tin tức) */
    const newsArticles = [
      {
        id: 'n1',
        title: 'Nên chọn chữ nổi Mica hay chữ nổi Inox 304 cho bảng hiệu mặt tiền?',
        date: '15/12/2026',
        category: 'Tư vấn vật liệu',
        driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
        excerpt: 'So sánh ưu nhược điểm, độ bền ngoài trời và chi phí giữa chữ nổi Mica và Inox 304 giúp chủ shop chọn đúng phương án.',
        content: 'Chữ nổi Mica có ưu điểm đa dạng màu sắc, xuyên sáng tốt khi gắn LED bên trong và chi phí rất hợp lý cho quán ăn, shop thời trang. Trong khi đó, chữ nổi Inox 304 vàng gương hoặc trắng xước mang lại vẻ đẳng cấp, chống gỉ tuyệt đối trong điều kiện khí hậu nắng gió miền Trung. Kết hợp mặt Mica với viền Inox vàng gương đang là giải pháp tối ưu được nhiều khách hàng tại Đà Nẵng lựa chọn.'
      },
      {
        id: 'n2',
        title: 'Quy trình thi công ốp mặt dựng Alu bền đẹp, không bong tróc',
        date: '08/12/2026',
        category: 'Kỹ thuật thi công',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        excerpt: 'Khung sắt mạ kẽm, độ dày tấm Alu ngoài trời và kỹ thuật bắn keo silicon quyết định tuổi thọ của bảng hiệu.',
        content: 'Để mặt dựng Alu giữ được độ phẳng và bền màu từ 5–10 năm, bước dựng khung sắt hộp mạ kẽm chịu lực đóng vai trò nền tảng. Quảng Cáo Đỗ Gia Huy luôn sử dụng tấm Alu chuyên dụng ngoài trời (PVDF), phay rãnh gập góc chính xác và xử lý chống thấm khe nối kỹ lưỡng trước khi lắp đặt bộ chữ nổi.'
      },
      {
        id: 'n3',
        title: '5 mẫu bảng hiệu quán Cafe và Spa thu hút khách nhất hiện nay',
        date: '29/11/2026',
        category: 'Xu hướng thiết kế',
        driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
        excerpt: 'Gợi ý phối màu, ánh sáng LED hắt chân và hộp đèn hút nổi giúp cửa hàng nổi bật cả ban ngày lẫn buổi tối.',
        content: 'Đối với ngành Spa và Cafe, bảng hiệu chính là điểm chạm đầu tiên tạo thiện cảm với khách hàng. Các mẫu kết hợp nền tông màu trung tính cùng chữ nổi sáng chân, đi kèm hộp đèn mica hút nổi 2 mặt 40x60cm gắn vuông góc mặt tiền giúp tăng khả năng nhận diện từ xa gấp nhiều lần.'
      },
      {
        id: 'n4',
        title: 'Bí quyết tiết kiệm chi phí khi làm trọn gói bảng hiệu công ty mới mở',
        date: '18/11/2026',
        category: 'Kinh nghiệm',
        driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
        excerpt: 'Cách lập danh mục hạng mục cần thiết từ biển tên công ty, backdrop lễ tân đến decal kính văn phòng.',
        content: 'Khi mới thành lập doanh nghiệp hoặc mở chi nhánh mới, việc đặt làm đồng bộ từ bảng tên công ty, vách backdrop lễ tân, đến tranh dán tường & decal mờ kính tại cùng một xưởng sản xuất như Đỗ Gia Huy sẽ giúp đồng nhất màu sắc thương hiệu và tiết kiệm từ 15–20% tổng ngân sách.'
      }
    ];

    /* Gom toàn bộ sản phẩm thành mảng phẳng để tìm kiếm & thêm giỏ hàng */
    const allProducts = serviceCategories.flatMap(cat =>
      cat.items.map(item => ({ ...item, categoryId: cat.id, categoryTitle: cat.title }))
    );

    let cart = [];

    /* ==================== RENDER DỊCH VỤ / LOẠI BẢNG HIỆU ==================== */
    function renderServices(filterCatId = 'all') {
      const container = document.getElementById('services-container');
      const categoriesToRender = filterCatId === 'all'
        ? serviceCategories
        : serviceCategories.filter(c => c.id === filterCatId);

      container.innerHTML = categoriesToRender.map(cat => `
        <div id="sec-${cat.id}" class="scroll-mt-28">
          <div class="flatsome-section-title">
            <h2 class="text-sm sm:text-base md:text-lg">${cat.title}</h2>
            <span class="text-[11px] sm:text-xs text-slate-500 font-medium whitespace-nowrap">${cat.items.length} hạng mục</span>
          </div>

          <!-- Lưới sản phẩm chuẩn Flatsome: 2 cột trên điện thoại, 4 cột trên máy tính -->
          <div class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4">
            ${cat.items.map(item => `
              <article class="product-card">
                <div class="product-img-box cursor-pointer" onclick="openProductModal('${item.id}')">
                  <!-- % giảm giá ở góc trái bên trên chuẩn Flatsome -->
                  <span class="flatsome-sale-badge">-${item.discount}%</span>
                  <img
                    src="${driveUrl(item.driveId, 700)}"
                    data-drive-id="${item.driveId}"
                    alt="${item.name}"
                    loading="lazy"
                    onerror="handleDriveImageError(this, '${item.name.replace(/'/g, '')}')"
                  >
                </div>

                <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between">
                  <div>
                    <!-- Danh mục con chữ nhỏ gọn -->
                    <div class="text-[10px] sm:text-[11px] text-slate-400 leading-snug mb-1 break-words">
                      ${item.subCategory}
                    </div>
                    <!-- Tên sản phẩm chữ nhỏ chuẩn Flatsome, KHÔNG bị tràn hay thiếu chữ -->
                    <h3 onclick="openProductModal('${item.id}')"
                      class="text-[12px] sm:text-[13px] font-semibold text-slate-800 hover:text-brand leading-snug mb-2 cursor-pointer break-words">
                      ${item.name}
                    </h3>
                  </div>

                  <div>
                    <!-- Giá và giảm giá chuẩn Flatsome -->
                    <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2.5">
                      <span class="text-[11px] text-slate-400 line-through">${formatVND(item.oldPrice)}</span>
                      <span class="text-[13px] sm:text-[14px] font-bold text-brand">${formatVND(item.salePrice)}<span class="text-[10px] font-normal text-slate-500">${item.unit}</span></span>
                    </div>

                    <div class="flex items-center gap-1.5">
                      <button type="button" onclick="addToCart('${item.id}')"
                        class="flex-1 py-1.5 px-2 rounded bg-brand hover:bg-brand-dark text-white text-[11px] font-semibold transition text-center">
                        Thêm giỏ hàng
                      </button>
                      <button type="button" onclick="openProductModal('${item.id}')" aria-label="Xem chi tiết"
                        class="py-1.5 px-2 rounded border border-slate-200 hover:border-brand text-slate-600 hover:text-brand text-[11px] transition">
                        <i class="fa-regular fa-eye"></i>
                      </button>
                    </div>
                  </div>
                </div>
              </article>
            `).join('')}
          </div>
        </div>
      `).join('');
    }

    /* ==================== RENDER DỰ ÁN ĐÃ LÀM ==================== */
    function renderProjects() {
      const grid = document.getElementById('projects-grid');
      grid.innerHTML = projectsData.map(pr => `
        <article class="product-card cursor-pointer" onclick="openProjectModal('${pr.id}')">
          <div class="product-img-box">
            <img
              src="${driveUrl(pr.driveId, 700)}"
              data-drive-id="${pr.driveId}"
              alt="${pr.name}"
              loading="lazy"
              onerror="handleDriveImageError(this, '${pr.name.replace(/'/g, '')}')"
            >
          </div>
          <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between">
            <div>
              <div class="text-[10px] sm:text-[11px] text-brand font-medium leading-snug mb-1 break-words">${pr.category}</div>
              <h3 class="text-[12px] sm:text-[13px] font-semibold text-slate-800 hover:text-brand leading-snug break-words">${pr.name}</h3>
            </div>
            <div class="mt-2 pt-2 border-t border-slate-100 flex items-center justify-between text-[11px] text-slate-500">
              <span><i class="fa-solid fa-location-dot text-brand mr-1"></i>${pr.location}</span>
              <span class="text-brand font-semibold">Chi tiết</span>
            </div>
          </div>
        </article>
      `).join('');
    }

    /* ==================== RENDER DANH MỤC BÀI VIẾT TRANG CHỦ ==================== */
    function renderNews() {
      const grid = document.getElementById('news-grid');
      grid.innerHTML = newsArticles.map(art => `
        <article class="product-card cursor-pointer" onclick="openArticleModal('${art.id}')">
          <div class="product-img-box">
            <img
              src="${driveUrl(art.driveId, 600)}"
              data-drive-id="${art.driveId}"
              alt="${art.title}"
              loading="lazy"
              onerror="handleDriveImageError(this, 'TIN TUC')"
            >
          </div>
          <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between">
            <div>
              <div class="text-[10px] sm:text-[11px] text-slate-400 mb-1">${art.category} • ${art.date}</div>
              <h3 class="text-[12px] sm:text-[13px] font-semibold text-slate-800 hover:text-brand leading-snug mb-1.5 break-words">
                ${art.title}
              </h3>
              <p class="hidden sm:block text-xs text-slate-500 leading-relaxed">${art.excerpt}</p>
            </div>
            <div class="mt-2 pt-2 border-t border-slate-100 text-[11px] font-semibold text-brand">
              Đọc tiếp <i class="fa-solid fa-angle-right ml-0.5"></i>
            </div>
          </div>
        </article>
      `).join('');
    }

    /* ==================== LỌC DANH MỤC NHANH ==================== */
    function filterCategory(catId, btnEl) {
      document.querySelectorAll('.cat-pill').forEach(btn => {
        btn.classList.remove('bg-brand', 'text-white', 'active-pill');
        btn.classList.add('bg-white', 'border', 'border-slate-200', 'text-slate-700');
      });
      if (btnEl) {
        btnEl.classList.remove('bg-white', 'border', 'border-slate-200', 'text-slate-700');
        btnEl.classList.add('bg-brand', 'text-white', 'active-pill');
      }
      renderServices(catId);
    }

    function filterAndScroll(catId) {
      renderServices('all');
      const pills = document.querySelectorAll('.cat-pill');
      if (pills[0]) {
        pills.forEach(b => {
          b.classList.remove('bg-brand', 'text-white', 'active-pill');
          b.classList.add('bg-white', 'border', 'border-slate-200', 'text-slate-700');
        });
        pills[0].classList.remove('bg-white', 'border', 'border-slate-200', 'text-slate-700');
        pills[0].classList.add('bg-brand', 'text-white', 'active-pill');
      }
      setTimeout(() => {
        const el = document.getElementById('sec-' + catId);
        if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }, 60);
    }

    function jumpToCategory(catId) {
      filterAndScroll(catId);
    }

    /* ==================== BANNER TỰ TRƯỢT 3 GIÂY ==================== */
    let currentSlide = 0;
    const slides = document.querySelectorAll('.hero-slide');
    const dots = document.querySelectorAll('.slider-dot');
    let slideTimer = null;

    function showSlide(index) {
      currentSlide = (index + slides.length) % slides.length;
      slides.forEach((s, i) => s.classList.toggle('active', i === currentSlide));
      dots.forEach((d, i) => {
        d.classList.toggle('bg-white', i === currentSlide);
        d.classList.toggle('bg-white/45', i !== currentSlide);
      });
    }

    function startSlider() {
      stopSlider();
      slideTimer = setInterval(() => {
        showSlide(currentSlide + 1);
      }, 3000); // Tự trượt đúng 3 giây
    }

    function stopSlider() {
      if (slideTimer) clearInterval(slideTimer);
    }

    document.getElementById('prev-slide').addEventListener('click', () => {
      showSlide(currentSlide - 1);
      startSlider();
    });

    document.getElementById('next-slide').addEventListener('click', () => {
      showSlide(currentSlide + 1);
      startSlider();
    });

    dots.forEach(dot => {
      dot.addEventListener('click', () => {
        showSlide(parseInt(dot.getAttribute('data-index'), 10));
        startSlider();
      });
    });

    /* ==================== GIỎ HÀNG / BÁO GIÁ ==================== */
    function addToCart(productId) {
      const product = allProducts.find(p => p.id === productId);
      if (!product) return;
      const existing = cart.find(item => item.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...product, qty: 1 });
      }
      updateCartUI();
      showToast(`Đã thêm "${product.name}" vào giỏ báo giá.`);
    }

    function updateCartQty(productId, delta) {
      const item = cart.find(i => i.id === productId);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        cart = cart.filter(i => i.id !== productId);
      }
      updateCartUI();
    }

    function removeCartItem(productId) {
      cart = cart.filter(i => i.id !== productId);
      updateCartUI();
    }

    function updateCartUI() {
      const totalCount = cart.reduce((sum, i) => sum + i.qty, 0);
      const totalPrice = cart.reduce((sum, i) => sum + i.salePrice * i.qty, 0);
      document.getElementById('cart-count-badge').textContent = totalCount;
      document.getElementById('cart-total-price').textContent = formatVND(totalPrice);

      const list = document.getElementById('cart-items-list');
      if (cart.length === 0) {
        list.innerHTML = `
          <div class="text-center py-10 text-slate-400">
            <i class="fa-solid fa-bag-shopping text-3xl mb-2"></i>
            <p>Chưa có sản phẩm nào trong giỏ hàng.</p>
          </div>
        `;
        return;
      }

      list.innerHTML = cart.map(item => `
        <div class="flex gap-2.5 border border-slate-200 rounded-md p-2 bg-white">
          <img src="${driveUrl(item.driveId, 200)}" data-drive-id="${item.driveId}" alt="${item.name}"
            class="w-14 h-14 rounded object-cover shrink-0 bg-slate-100"
            onerror="handleDriveImageError(this, 'SP')">
          <div class="flex-1 min-w-0">
            <div class="font-semibold text-slate-800 leading-snug break-words">${item.name}</div>
            <div class="text-brand font-bold mt-0.5">${formatVND(item.salePrice)}${item.unit}</div>
            <div class="flex items-center justify-between mt-1.5">
              <div class="inline-flex items-center border border-slate-200 rounded">
                <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 hover:bg-slate-100">-</button>
                <span class="px-2 font-semibold">${item.qty}</span>
                <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 hover:bg-slate-100">+</button>
              </div>
              <button type="button" onclick="removeCartItem('${item.id}')" class="text-slate-400 hover:text-brand">
                <i class="fa-regular fa-trash-can"></i>
              </button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function openCart() {
      document.getElementById('cart-overlay').classList.remove('hidden');
      document.getElementById('cart-drawer').classList.remove('translate-x-full');
    }

    function closeCart() {
      document.getElementById('cart-overlay').classList.add('hidden');
      document.getElementById('cart-drawer').classList.add('translate-x-full');
    }

    document.getElementById('open-cart-btn').addEventListener('click', openCart);
    document.getElementById('close-cart-btn').addEventListener('click', closeCart);
    document.getElementById('cart-overlay').addEventListener('click', closeCart);

    document.getElementById('checkout-quote-btn').addEventListener('click', () => {
      if (cart.length === 0) {
        showToast('Giỏ hàng đang trống. Vui lòng chọn sản phẩm cần báo giá.');
        return;
      }
      const summary = cart.map(i => `- ${i.name} (SL: ${i.qty})`).join('\n');
      document.getElementById('q-note').value = `Yêu cầu báo giá các sản phẩm:\n${summary}`;
      closeCart();
      document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
      document.getElementById('q-name').focus();
      showToast('Đã điền danh sách sản phẩm vào form báo giá!');
    });

    /* ==================== TÌM KIẾM SẢN PHẨM TRÊN HEADER ==================== */
    const searchInput = document.getElementById('header-search-input');
    const searchSuggestions = document.getElementById('search-suggestions');

    searchInput.addEventListener('input', () => {
      const q = searchInput.value.trim().toLowerCase();
      if (!q) {
        searchSuggestions.classList.add('hidden');
        return;
      }
      const matches = allProducts.filter(p =>
        p.name.toLowerCase().includes(q) ||
        p.subCategory.toLowerCase().includes(q) ||
        p.categoryTitle.toLowerCase().includes(q)
      );

      if (matches.length === 0) {
        searchSuggestions.innerHTML = `<div class="p-3 text-xs text-slate-500">Không tìm thấy sản phẩm phù hợp với "${searchInput.value}".</div>`;
      } else {
        searchSuggestions.innerHTML = matches.slice(0, 6).map(p => `
          <div onclick="selectSearchItem('${p.id}')" class="flex items-center gap-2.5 p-2.5 hover:bg-slate-50 cursor-pointer border-b border-slate-100 last:border-0">
            <img src="${driveUrl(p.driveId, 160)}" data-drive-id="${p.driveId}" alt="${p.name}"
              class="w-11 h-11 rounded object-cover shrink-0 bg-slate-100"
              onerror="handleDriveImageError(this, 'SP')">
            <div class="min-w-0">
              <div class="text-xs font-semibold text-slate-800 break-words">${p.name}</div>
              <div class="text-[11px] font-bold text-brand">${formatVND(p.salePrice)}${p.unit}</div>
            </div>
          </div>
        `).join('');
      }
      searchSuggestions.classList.remove('hidden');
    });

    document.getElementById('header-search-form').addEventListener('submit', (e) => {
      e.preventDefault();
      const q = searchInput.value.trim().toLowerCase();
      if (!q) return;
      const firstMatch = allProducts.find(p =>
        p.name.toLowerCase().includes(q) || p.subCategory.toLowerCase().includes(q)
      );
      searchSuggestions.classList.add('hidden');
      if (firstMatch) {
        openProductModal(firstMatch.id);
      } else {
        showToast('Không tìm thấy sản phẩm trùng khớp. Hãy liên hệ 0905.845.508 để đặt làm theo yêu cầu!');
      }
    });

    function selectSearchItem(id) {
      searchSuggestions.classList.add('hidden');
      openProductModal(id);
    }

    document.addEventListener('click', (e) => {
      if (!e.target.closest('#header-search-form') && !e.target.closest('#search-suggestions')) {
        searchSuggestions.classList.add('hidden');
      }
    });

    /* ==================== MODAL CHI TIẾT SẢN PHẨM & DỰ ÁN & BÀI VIẾT ==================== */
    function openProductModal(id) {
      const p = allProducts.find(item => item.id === id);
      if (!p) return;
      const modal = document.getElementById('product-modal');
      document.getElementById('product-modal-body').innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
          <div class="relative rounded-md overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100">
            <span class="flatsome-sale-badge">-${p.discount}%</span>
            <img src="${driveUrl(p.driveId, 900)}" data-drive-id="${p.driveId}" alt="${p.name}"
              class="w-full h-full object-cover" onerror="handleDriveImageError(this, '${p.name.replace(/'/g, '')}')">
          </div>
          <div class="space-y-2.5">
            <div class="text-[11px] font-semibold text-brand uppercase">${p.categoryTitle}</div>
            <h3 class="text-base sm:text-lg font-bold text-slate-900 leading-snug">${p.name}</h3>
            <div class="text-xs text-slate-500">Phân loại: ${p.subCategory}</div>
            <div class="flex items-baseline gap-2 pt-1">
              <span class="text-sm text-slate-400 line-through">${formatVND(p.oldPrice)}</span>
              <span class="text-lg font-extrabold text-brand">${formatVND(p.salePrice)}<span class="text-xs font-normal text-slate-500">${p.unit}</span></span>
            </div>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${p.desc}</p>
            <div class="pt-2 flex flex-col gap-2">
              <button type="button" onclick="addToCart('${p.id}'); closeProductModal();"
                class="w-full py-2.5 rounded-md bg-brand hover:bg-brand-dark text-white text-xs font-bold uppercase transition">
                <i class="fa-solid fa-bag-shopping mr-1.5"></i>Thêm vào giỏ báo giá
              </button>
              <a href="https://zalo.me/0905845508" target="_blank" rel="noopener noreferrer"
                class="w-full py-2.5 rounded-md bg-[#0068FF] hover:bg-blue-700 text-white text-xs font-bold uppercase text-center transition">
                Tư vấn mẫu này qua Zalo
              </a>
            </div>
          </div>
        </div>
      `;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function openProjectModal(id) {
      const pr = projectsData.find(item => item.id === id);
      if (!pr) return;
      const modal = document.getElementById('product-modal');
      document.getElementById('product-modal-body').innerHTML = `
        <div class="space-y-3">
          <div class="rounded-md overflow-hidden border border-slate-200 aspect-[16/10] bg-slate-100">
            <img src="${driveUrl(pr.driveId, 1000)}" data-drive-id="${pr.driveId}" alt="${pr.name}"
              class="w-full h-full object-cover" onerror="handleDriveImageError(this, '${pr.name.replace(/'/g, '')}')">
          </div>
          <div class="text-xs font-semibold text-brand uppercase">${pr.category}</div>
          <h3 class="text-lg font-bold text-slate-900">${pr.name}</h3>
          <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${pr.desc}</p>
          <div class="flex flex-wrap items-center justify-between gap-2 pt-2 border-t border-slate-100">
            <span class="text-xs text-slate-500"><i class="fa-solid fa-location-dot text-brand mr-1"></i>Khu vực: ${pr.location}</span>
            <a href="#form-bao-gia" onclick="closeProductModal()"
              class="px-4 py-2 rounded-md bg-brand hover:bg-brand-dark text-white text-xs font-bold">
              Làm mẫu tương tự
            </a>
          </div>
        </div>
      `;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeProductModal() {
      const modal = document.getElementById('product-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    document.getElementById('close-product-modal').addEventListener('click', closeProductModal);
    document.getElementById('product-modal').addEventListener('click', (e) => {
      if (e.target.id === 'product-modal') closeProductModal();
    });

    function openArticleModal(id) {
      const art = newsArticles.find(a => a.id === id);
      if (!art) return;
      const modal = document.getElementById('article-modal');
      document.getElementById('article-modal-body').innerHTML = `
        <div class="space-y-3">
          <div class="text-xs font-semibold text-brand">${art.category} • ${art.date}</div>
          <h3 class="text-base sm:text-xl font-bold text-slate-900 leading-snug">${art.title}</h3>
          <div class="rounded-md overflow-hidden border border-slate-200 aspect-[16/9] bg-slate-100">
            <img src="${driveUrl(art.driveId, 900)}" data-drive-id="${art.driveId}" alt="${art.title}"
              class="w-full h-full object-cover" onerror="handleDriveImageError(this, 'TIN TUC')">
          </div>
          <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${art.content}</p>
          <div class="p-3 rounded-md bg-slate-50 border border-slate-200 text-xs text-slate-600">
            Cần tư vấn chi tiết hơn cho công trình của bạn? Gọi ngay <strong>0905.845.508</strong> hoặc để lại thông tin tại Form báo giá trang chủ.
          </div>
        </div>
      `;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeArticleModal() {
      const modal = document.getElementById('article-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    document.getElementById('close-article-modal').addEventListener('click', closeArticleModal);
    document.getElementById('article-modal').addEventListener('click', (e) => {
      if (e.target.id === 'article-modal') closeArticleModal();
    });

    /* ==================== MENU MOBILE ==================== */
    function openMobileMenu() {
      document.getElementById('mobile-drawer-overlay').classList.remove('hidden');
      document.getElementById('mobile-drawer').classList.remove('-translate-x-full');
    }

    function closeMobileMenu() {
      document.getElementById('mobile-drawer-overlay').classList.add('hidden');
      document.getElementById('mobile-drawer').classList.add('-translate-x-full');
    }

    function toggleMobileSub(id, btn) {
      const sub = document.getElementById(id);
      sub.classList.toggle('hidden');
      const icon = btn.querySelector('i');
      if (icon) icon.classList.toggle('rotate-180');
    }

    document.getElementById('mobile-menu-btn').addEventListener('click', openMobileMenu);
    document.getElementById('close-mobile-menu').addEventListener('click', closeMobileMenu);
    document.getElementById('mobile-drawer-overlay').addEventListener('click', closeMobileMenu);

    /* ==================== XỬ LÝ FORM YÊU CẦU BÁO GIÁ ==================== */
    document.getElementById('quote-form').addEventListener('submit', function(e) {
      e.preventDefault();
      const name = document.getElementById('q-name').value.trim();
      const phone = document.getElementById('q-phone').value.trim();
      if (!name || !phone) {
        showToast('Vui lòng nhập đầy đủ Họ tên và Số điện thoại!');
        return;
      }
      showToast(`Cảm ơn ${name}! Đỗ Gia Huy đã nhận yêu cầu và sẽ gọi lại số ${phone} trong ít phút.`);
      this.reset();
    });

    /* ==================== THÔNG BÁO TOAST ==================== */
    let toastTimer = null;
    function showToast(msg) {
      const box = document.getElementById('toast-box');
      document.getElementById('toast-message').textContent = msg;
      box.classList.remove('hidden');
      box.classList.add('flex');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('hidden');
        box.classList.remove('flex');
      }, 3600);
    }

    /* ==================== KHỞI CHẠY KHI TẢI TRANG ==================== */
    window.addEventListener('DOMContentLoaded', () => {
      renderServices('all');
      renderProjects();
      renderNews();
      updateCartUI();
      startSlider();
    });
  </script>
</body>
</html>

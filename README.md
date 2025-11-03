<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ارائه: فرآیند تصمیم‌گیری</title>
    <!-- اسکریپت Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- ایمپورت فونت وزیرمتن -->
    <link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;700&display=swap" rel="stylesheet">
    <!-- آیکون‌های Phosphor -->
    <script src="https://unpkg.com/@phosphor-icons/web"></script>
    
    <style>
        /* اعمال فونت وزیرمتن به کل صفحه */
        body, h1, h2, h3, h4, h5, h6, p, li, span, button {
            font-family: 'Vazirmatn', sans-serif;
        }
        
        /* کلاس پایه اسلاید */
        .slide {
            display: none; /* مخفی به صورت پیش‌فرض */
            flex-direction: column;
            justify-content: center;
            align-items: center;
            width: 100%;
            height: 100%;
            padding: 3rem 4rem; /* پدینگ زیاد برای فضای خالی */
            text-align: center;
            box-sizing: border-box;
            animation: fadeIn 0.5s ease-in-out;
        }

        /* کلاس اسلاید فعال */
        .slide.active {
            display: flex;
        }

        /* انیمیشن محو شدن */
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        /* استایل‌های سفارشی برای آیکون‌ها و لیست‌ها */
        .slide-icon {
            font-size: 6rem; /* اندازه بزرگ برای آیکون */
            color: #3b82f6; /* رنگ آبی */
            margin-bottom: 2rem;
        }
        
        .slide-list {
            list-style-type: disc; /* لیست دایره‌ای */
            text-align: right; /* متن لیست‌ها راست‌چین */
            margin-top: 1.5rem;
            font-size: 1.25rem; /* 20px */
            line-height: 2.2rem;
            padding-right: 2rem;
        }
    </style>
</head>
<body class="bg-gray-100 flex flex-col justify-center items-center h-screen overflow-hidden" dir="rtl">

    <!-- محفظه اصلی اسلایدشو -->
    <div class="w-11/12 md:w-3/4 lg:w-2/3 h-5/6 bg-white rounded-xl shadow-2xl overflow-hidden relative">
        <!-- کانتینر اسلایدها -->
        <div id="slide-container" class="w-full h-full">

            <!-- اسلاید ۱: صفحه عنوان -->
            <div class="slide active">
                <i class="ph-bold ph-git-fork slide-icon"></i>
                <h1 class="text-4xl font-bold text-gray-800 mb-4">مبانی سازمان و مدیریت: فرآیند تصمیم‌گیری</h1>
                <h2 class="text-2xl text-gray-600">تحلیل انواع تصمیم و شرایط تصمیم‌گیری</h2>
                <p class="mt-8 text-lg text-gray-500"></p>
            </div>

            <!-- اسلاید ۲: تصمیم‌گیری چیست؟ -->
            <div class="slide">
                <i class="ph-bold ph-arrows-merge slide-icon"></i>
                <h1 class="text-3xl font-bold mb-6">تصمیم‌گیری چیست؟</h1>
                <ul class="slide-list">
                    <li><b>تعریف ساده:</b> انتخاب یک راه از میان راه‌های مختلف</li>
                    <li><b>تعریف فرآیندی:</b> بیش از انتخاب، یک «فرآیند» چند مرحله‌ای است</li>
                    <li><b>اهمیت:</b> اساس برنامه‌ریزی و عامل توفیق مدیران</li>
                </ul>
            </div>

            <!-- اسلاید ۳: فرآیند ۵ مرحله‌ای تصمیم‌گیری -->
            <div class="slide">
                <i class="ph-bold ph-flow-arrow slide-icon"></i>
                <h1 class="text-3xl font-bold mb-6">فرآیند ۵ مرحله‌ای تصمیم‌گیری</h1>
                <!-- استفاده از Flexbox برای نمایش فلوچارت افقی -->
                <div class="flex flex-col md:flex-row justify-center items-center gap-2 mt-4 text-center">
                    <span class="p-3 bg-blue-100 text-blue-800 rounded-lg text-lg font-semibold">۱. تعریف مسئله</span>
                    <i class="ph-bold ph-caret-left text-blue-500 text-2xl hidden md:block"></i>
                    <i class="ph-bold ph-caret-down text-blue-500 text-2xl md:hidden"></i>
                    <span class="p-3 bg-blue-100 text-blue-800 rounded-lg text-lg font-semibold">۲. ارزیابی راه‌حل‌ها</span>
                    <i class="ph-bold ph-caret-left text-blue-500 text-2xl hidden md:block"></i>
                    <i class="ph-bold ph-caret-down text-blue-500 text-2xl md:hidden"></i>
                    <span class="p-3 bg-blue-100 text-blue-800 rounded-lg text-lg font-semibold">۳. اتخاذ تصمیم</span>
                    <i class="ph-bold ph-caret-left text-blue-500 text-2xl hidden md:block"></i>
                    <i class="ph-bold ph-caret-down text-blue-500 text-2xl md:hidden"></i>
                    <span class="p-3 bg-blue-100 text-blue-800 rounded-lg text-lg font-semibold">۴. اجرای تصمیم</span>
                    <i class="ph-bold ph-caret-left text-blue-500 text-2xl hidden md:block"></i>
                    <i class="ph-bold ph-caret-down text-blue-500 text-2xl md:hidden"></i>
                    <span class="p-3 bg-blue-100 text-blue-800 rounded-lg text-lg font-semibold">۵. ارزیابی نتیجه</span>
                </div>
            </div>

            <!-- اسلاید ۴: انواع مسئله (ریشه تصمیم‌گیری) -->
            <div class="slide">
                <i class="ph-bold ph-brain slide-icon"></i>
                <h1 class="text-3xl font-bold mb-6">انواع مسئله (ریشه تصمیم‌گیری)</h1>
                <ul class="slide-list">
                    <li><b>مسئله چیست؟</b> تفاوت موقعیت موجود با موقعیت مطلوب</li>
                    <li><b>نوع اول:</b> مسائل خوش‌ساختار (Well-structured)</li>
                    <li><b>نوع دوم:</b> مسائل بدساختار (Ill-structured)</li>
                </ul>
            </div>
            
            <!-- اسلاید ۵: تشریح انواع مسئله -->
            <div class="slide">
                <h1 class="text-3xl font-bold mb-8">تشریح انواع مسئله</h1>
                <div class="flex flex-col md:flex-row justify-around w-full">
                    <!-- خوش‌ساختار -->
                    <div class="md:w-1/2 p-4">
                        <i class="ph-bold ph-list-checks slide-icon text-green-500"></i>
                        <h2 class="text-2xl font-bold mb-3">خوش‌ساختار</h2>
                        <ul class="slide-list text-sm">
                            <li>آشنا، سرراست، بدون پیچیدگی</li>
                            <li>اطلاعات کامل و در دسترس</li>
                            <li>مثال: تقاضای حذف درس دانشجو، بازگرداندن کالا</li>
                        </ul>
                    </div>
                    <!-- بدساختار -->
                    <div class="md:w-1/2 p-4 border-t-2 md:border-t-0 md:border-r-2 border-gray-200">
                        <i class="ph-bold ph-question slide-icon text-red-500"></i>
                        <h2 class="text-2xl font-bold mb-3">بدساختار</h2>
                        <ul class="slide-list text-sm">
                            <li>جدید و غیر معمول</li>
                            <li>اطلاعات مبهم و ناکافی</li>
                            <li>مثال: سرمایه‌گذاری در فناوری ناشناخته</li>
                        </ul>
                    </div>
                </div>
            </div>
            
            <!-- اسلاید ۶: انواع تصمیم (پاسخ به مسائل) -->
            <div class="slide">
                 <h1 class="text-3xl font-bold mb-6">انواع تصمیم (پاسخ به مسائل)</h1>
                 <div class="flex flex-col md:flex-row justify-around w-full items-center">
                    <div>
                        <i class="ph-bold ph-gears-six slide-icon text-gray-700"></i>
                        <h2 class="text-2xl font-semibold">تصمیم‌های برنامه‌ریزی‌شده</h2>
                    </div>
                    <i class="ph-bold ph-arrow-right text-4xl my-4 md:my-0"></i>
                     <div>
                        <i class="ph-bold ph-paint-brush slide-icon text-purple-500"></i>
                        <h2 class="text-2xl font-semibold">تصمیم‌های برنامه‌ریزی‌نشده</h2>
                    </div>
                 </div>
                 <p class="mt-8 text-xl text-gray-700">مسائل خوش‌ساختار <i class="ph-bold ph-arrow-left"></i> تصمیمات برنامه‌ریزی‌شده</p>
                 <p class="mt-2 text-xl text-gray-700">مسائل بدساختار <i class="ph-bold ph-arrow-left"></i> تصمیمات برنامه‌ریزی‌نشده</p>
            </div>
            
            <!-- اسلاید ۷: تشریح انواع تصمیم -->
            <div class="slide">
                <h1 class="text-3xl font-bold mb-8">تشریح انواع تصمیم</h1>
                <div class="flex flex-col md:flex-row justify-around w-full">
                    <!-- برنامه‌ریزی‌شده -->
                    <div class="md:w-1/2 p-4">
                        <i class="ph-bold ph-book-open slide-icon text-gray-700"></i>
                        <h2 class="text-2xl font-bold mb-3">برنامه‌ریزی‌شده</h2>
                        <ul class="slide-list text-sm">
                            <li>تکراری و روزمره</li>
                            <li>مبنا: خط‌مشی، روش‌ها و قوانین</li>
                            <li>مثال: تعیین حقوق مستخدم جدید طبق چارت</li>
                        </ul>
                    </div>
                    <!-- برنامه‌ریزی‌نشده -->
                    <div class="md:w-1/2 p-4 border-t-2 md:border-t-0 md:border-r-2 border-gray-200">
                        <i class="ph-bold ph-users-three slide-icon text-purple-500"></i>
                        <h2 class="text-2xl font-bold mb-3">برنامه‌ریزی‌نشده</h2>
                        <ul class="slide-list text-sm">
                            <li>غیر معمول و استثنایی</li>
                            <li>نیاز به قضاوت شخصی و بینش مدیر</li>
                            <li>مثال: ارائه محصولی جدید به بازار</li>
                        </ul>
                    </div>
                </div>
            </div>
            
            <!-- اسلاید ۸: رابطه سه‌گانه: مسئله، تصمیم و سطح مدیریت -->
            <div class="slide">
                <h1 class="text-3xl font-bold mb-6">رابطه سه‌گانه: مسئله، تصمیم و سطح مدیریت</h1>
                <!-- بازسازی چارت هرمی -->
                <div class="w-full md:w-3/4 lg:w-1/2 flex flex-col items-center">
                    <!-- سطح بالا -->
                    <div class="w-full bg-red-100 text-red-800 p-6 rounded-t-lg shadow-md text-center">
                        <h2 class="font-bold text-xl mb-2">سطح بالا (عالی)</h2>
                        <p>مسائل: بدساختار و منحصر به‌فرد</p>
                        <p>تصمیم‌ها: برنامه‌ریزی‌نشده</p>
                    </div>
                    <!-- سطح پایین -->
                    <div class="w-full bg-blue-100 text-blue-800 p-6 rounded-b-lg shadow-md text-center">
                        <h2 class="font-bold text-xl mb-2">سطح پایین (عملیاتی)</h2>
                        <p>مسائل: خوش‌ساختار و تکراری</p>
                        <p>تصمیم‌ها: برنامه‌ریزی‌شده</p>
                    </div>
                </div>
            </div>

            <!-- اسلاید ۹: شرایط تصمیم‌گیری (میزان اطلاعات) -->
            <div class="slide">
                <h1 class="text-3xl font-bold mb-10">شرایط تصمیم‌گیری (بر اساس میزان اطلاعات)</h1>
                <!-- بازسازی نمودار طیفی -->
                <div class="w-full px-4">
                    <div class="relative w-full h-2 bg-gray-300 rounded-full">
                        <div class="absolute top-0 right-0 h-2 bg-blue-500 rounded-full" style="width: 100%;"></div>
                    </div>
                    <div class="flex justify-between mt-4 text-xs md:text-sm font-semibold">
                        <div class="text-right">
                            <p class="text-green-600">اطمینان (Certainty)</p>
                            <p class="text-gray-500">اطلاعات کامل</p>
                        </div>
                        <div class="text-center">
                            <p class="text-yellow-600">مخاطره (Risk)</p>
                        </div>
                        <div class="text-center">
                            <p class="text-orange-600">عدم اطمینان (Uncertainty)</p>
                        </div>
                        <div class="text-left">
                            <p class="text-red-600">ابهام (Ambiguity)</p>
                            <p class="text-gray-500">اطلاعات هیچ</p>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- اسلاید ۱۰: ۱. شرایط اطمینان -->
            <div class="slide">
                <i class="ph-bold ph-crosshair slide-icon text-green-600"></i>
                <h1 class="text-3xl font-bold mb-6">۱. شرایط اطمینان (Certainty)</h1>
                <ul class="slide-list">
                    <li>وضعیت: آگاهی کامل از مسئله، راه‌حل‌ها و <b>نتایج قطعی</b> آن‌ها</li>
                    <li>سطح مدیر: بیشتر توسط مدیران خط اول (عملیاتی)</li>
                    <li>عامل مهم: تعیین «معیار» (مثلاً: کدام گزینه سود را حداکثر می‌کند)</li>
                </ul>
            </div>
            
            <!-- اسلاید ۱۱: ۲. شرایط مخاطره (ریسک) -->
            <div class="slide">
                <i class="ph-bold ph-dice-five slide-icon text-yellow-600"></i>
                <h1 class="text-3xl font-bold mb-6">۲. شرایط مخاطره (Risk)</h1>
                <ul class="slide-list">
                    <li>وضعیت: آگاهی از مسئله و راه‌حل‌ها</li>
                    <li>نکته کلیدی: نتایج قطعی نیستند، اما <b>«احتمال وقوع»</b> آن‌ها قابل تخمین است</li>
                    <li>ابزار اصلی: «ارزش مورد انتظار» (Expected Value)</li>
                </ul>
            </div>
            
            <!-- اسلاید ۱۲: ۳. شرایط عدم اطمینان -->
            <div class="slide">
                <i class="ph-bold ph-cloud-fog slide-icon text-orange-600"></i>
                <h1 class="text-3xl font-bold mb-6">۳. شرایط عدم اطمینان (Uncertainty)</h1>
                <ul class="slide-list">
                    <li>وضعیت: آگاهی از مسئله و راه‌حل‌ها</li>
                    <li>نکته کلیدی: <b>عدم آگاهی</b> از «احتمال» وقوع نتایج</li>
                    <li>دلیل: اطلاعات ناکافی یا عوامل محیطی غیرقابل پیش‌بینی</li>
                    <li>مبنای تصمیم: رویکرد و قضاوت شخصی مدیر (خوش‌بینانه، بدبینانه)</li>
                </ul>
            </div>

            <!-- اسلاید ۱۳: معیارهای تصمیم‌گیری در عدم اطمینان -->
            <div class="slide">
                <h1 class="text-3xl font-bold mb-6">معیارهای تصمیم‌گیری در عدم اطمینان</h1>
                <div class="flex flex-col md:flex-row justify-around w-full mt-4">
                    <div class="text-center p-4">
                        <i class="ph-bold ph-smiley slide-icon text-green-500"></i>
                        <h2 class="text-2xl font-bold">Maximax (خوش‌بینانه)</h2>
                    </div>
                    <div class="text-center p-4">
                        <i class="ph-bold ph-smiley-sad slide-icon text-red-500"></i>
                        <h2 class="text-2xl font-bold">Maximin (بدبینانه)</h2>
                    </div>
                    <div class="text-center p-4">
                        <i class="ph-bold ph-scales slide-icon text-gray-500"></i>
                        <h2 class="text-2xl font-bold">احتمال یکسان (خنثی)</h2>
                    </div>
                </div>
            </div>

            <!-- اسلاید ۱۴: خلاصه و پرسش و پاسخ -->
            <div class="slide">
                <i class="ph-bold ph-check-circle slide-icon"></i>
                <h1 class="text-4xl font-bold mb-6">خلاصه و پرسش و پاسخ</h1>
                <ul class="slide-list text-lg">
                    <li>تصمیم‌گیری یک فرآیند است، نه یک اقدام لحظه‌ای.</li>
                    <li>نوع مسئله (خوش/بد ساختار) نوع تصمیم (برنامه‌ریزی‌شده/نشده) را تعیین می‌کند.</li>
                    <li>سطح مدیران با نوع تصمیم‌هایشان ارتباط مستقیم دارد.</li>
                    <li>میزان اطلاعات، شرایط (اطمینان، مخاطره، عدم اطمینان) را می‌سازد.</li>
                </ul>
                <!-- متن تشکر به اسلاید بعدی منتقل شد -->
            </div>

            <!-- اسلاید ۱۵: صفحه پایانی (تشکر) -->
            <div class="slide">
                <i class="ph-bold ph-confetti slide-icon text-purple-500"></i>
                <h1 class="text-5xl font-bold text-gray-800 mb-6">از توجه شما متشکرم</h1>
                <h2 class="text-3xl text-gray-600">پرسش و پاسخ</h2>
            </div>


        </div> <!-- پایان کانتینر اسلایدها -->
    </div> <!-- پایان محفظه اصلی -->

    <!-- کنترل‌های ناوبری -->
    <div class="w-11/12 md:w-3/4 lg:w-2/3 flex justify-between items-center mt-4">
        <button id="next-btn" class="bg-blue-600 hover:bg-blue-700 text-white py-2 px-6 rounded-lg font-semibold text-lg transition-colors">
            بعدی <i class="ph-bold ph-arrow-left"></i>
        </button>
        
        <span id="slide-counter" class="text-lg font-semibold text-gray-700">
            اسلاید ۱ / ۱۴
        </span>
        
        <button id="prev-btn" class="bg-blue-600 hover:bg-blue-700 text-white py-2 px-6 rounded-lg font-semibold text-lg transition-colors">
            <i class="ph-bold ph-arrow-right"></i> قبلی
        </button>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            let currentSlide = 0;
            const slides = document.querySelectorAll('.slide');
            const totalSlides = slides.length;
            const counterElement = document.getElementById('slide-counter');
            const prevBtn = document.getElementById('prev-btn');
            const nextBtn = document.getElementById('next-btn');

            function showSlide(index) {
                // مخفی کردن اسلاید فعلی
                slides[currentSlide].classList.remove('active');
                
                // به‌روزرسانی ایندکس
                currentSlide = index;
                
                // نمایش اسلاید جدید
                slides[currentSlide].classList.add('active');
                
                // به‌روزرسانی شمارنده
                counterElement.textContent = `اسلاید ${currentSlide + 1} / ${totalSlides}`;
                
                // مدیریت دکمه‌ها
                // دکمه "قبلی" در اسلاید اول غیرفعال می‌شود
                prevBtn.disabled = currentSlide === 0;
                prevBtn.classList.toggle('opacity-50', currentSlide === 0);
                prevBtn.classList.toggle('cursor-not-allowed', currentSlide === 0);

                // دکمه "بعدی" در اسلاید آخر غیرفعال می‌شود
                nextBtn.disabled = currentSlide === totalSlides - 1;
                nextBtn.classList.toggle('opacity-50', currentSlide === totalSlides - 1);
                nextBtn.classList.toggle('cursor-not-allowed', currentSlide === totalSlides - 1);
            }

            // رویداد کلیک دکمه بعدی
            nextBtn.addEventListener('click', () => {
                if (currentSlide < totalSlides - 1) {
                    showSlide(currentSlide + 1);
                }
            });

            // رویداد کلیک دکمه قبلی
            prevBtn.addEventListener('click', () => {
                if (currentSlide > 0) {
                    showSlide(currentSlide - 1);
                }
            });

            // رویدادهای صفحه‌کلید (راست و چپ)
            document.addEventListener('keydown', (e) => {
                if (e.key === 'ArrowRight' && !prevBtn.disabled) { // ArrowRight برای "قبلی" در RTL
                    prevBtn.click();
                } else if (e.key === 'ArrowLeft' && !nextBtn.disabled) { // ArrowLeft برای "بعدی" در RTL
                    nextBtn.click();
                }
            });

            // نمایش اسلاید اول در ابتدا
            showSlide(0);
        });
    </script>

</body>
</html>


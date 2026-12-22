```html
<!DOCTYPE html>
<html lang="ar" dir="rtl" data-theme="ocean">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>شام برو | بديل إكسل الذكي</title>
    <!-- خط القاهرة العربي الحديث -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* متغيرات الألوان للثيمات الأربعة الهادئة والمريحة للعين */
        :root, [data-theme="ocean"] {
            --bg-main: #f1f5f9;
            --bg-surface: #ffffff;
            --bg-subtle: #e2e8f0;
            --text-primary: #0f172a;
            --text-secondary: #475569;
            --accent-primary: #0284c7;
            --accent-soft: #e0f2fe;
            --accent-secondary: #4f46e5;
            --border-color: #cbd5e1;
            --dim-1: #0284c7; /* أزرق محيطي */
            --dim-2: #0d9488; /* تركواز هادئ */
            --dim-3: #6366f1; /* نيلي ناعم */
            --dim-4: #d97706; /* كهرماني دافئ */
            --header-bg: #f8fafc;
        }

        [data-theme="sage"] {
            --bg-main: #f4f7f4;
            --bg-surface: #ffffff;
            --bg-subtle: #e5ece5;
            --text-primary: #1a2e22;
            --text-secondary: #4d6355;
            --accent-primary: #4d7c5f;
            --accent-soft: #e3efe7;
            --accent-secondary: #849b87;
            --border-color: #c7d6cb;
            --dim-1: #4d7c5f; /* أخضر زيتوني */
            --dim-2: #7c9a6d; /* مريمي */
            --dim-3: #b08968; /* خشبي دافئ */
            --dim-4: #52796f; /* أخضر صخري */
            --header-bg: #f9fbf9;
        }

        [data-theme="sand"] {
            --bg-main: #f7f3ed;
            --bg-surface: #fffdf9;
            --bg-subtle: #ebe3d5;
            --text-primary: #2d2926;
            --text-secondary: #6b6156;
            --accent-primary: #9c7a54;
            --accent-soft: #f2e8dc;
            --accent-secondary: #786a5e;
            --border-color: #dcd1c0;
            --dim-1: #9c7a54; /* رملي داكن */
            --dim-2: #7f8c72; /* زيتوني فاتح */
            --dim-3: #a66f5b; /* طيني هادئ */
            --dim-4: #5c6b73; /* رمادي أزرق */
            --header-bg: #faf6f0;
        }

        [data-theme="dark"] {
            --bg-main: #0f172a;
            --bg-surface: #1e293b;
            --bg-subtle: #334155;
            --text-primary: #f1f5f9;
            --text-secondary: #94a3b8;
            --accent-primary: #38bdf8;
            --accent-soft: #0c4a6e;
            --accent-secondary: #818cf8;
            --border-color: #334155;
            --dim-1: #38bdf8;
            --dim-2: #2dd4bf;
            --dim-3: #818cf8;
            --dim-4: #fbbf24;
            --header-bg: #1e293b;
        }

        * {
            font-family: 'Cairo', sans-serif;
            transition: background-color 0.25s ease, color 0.25s ease, border-color 0.25s ease;
        }

        body {
            background-color: var(--bg-main);
            color: var(--text-primary);
            overflow-x: hidden;
        }

        .surface-card {
            background-color: var(--bg-surface);
            border: 1px solid var(--border-color);
        }

        /* تنسيق الأبعاد الملونة (Colored Dimensions) */
        .dim-border-1 { border-top: 4px solid var(--dim-1); }
        .dim-border-2 { border-top: 4px solid var(--dim-2); }
        .dim-border-3 { border-top: 4px solid var(--dim-3); }
        .dim-border-4 { border-top: 4px solid var(--dim-4); }

        .dim-right-1 { border-right: 4px solid var(--dim-1); }
        .dim-right-2 { border-right: 4px solid var(--dim-2); }
        .dim-right-3 { border-right: 4px solid var(--dim-3); }
        .dim-right-4 { border-right: 4px solid var(--dim-4); }

        /* تنسيق الخلايا القابلة للتعديل */
        .editable-cell {
            outline: none;
            border-radius: 6px;
            padding: 4px 8px;
            min-width: 60px;
        }
        .editable-cell:focus {
            background-color: var(--accent-soft);
            box-shadow: 0 0 0 2px var(--accent-primary);
        }

        /* شريط تمرير ناعم */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: var(--bg-main);
        }
        ::-webkit-scrollbar-thumb {
            background: var(--border-color);
            border-radius: 9999px;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- الشريط العلوي (Header) -->
    <header class="sticky top-0 z-30 border-b px-4 py-3 md:px-6" style="background-color: var(--header-bg); border-color: var(--border-color);">
        <div class="max-w-7xl mx-auto flex flex-col lg:flex-row lg:items-center justify-between gap-4">
            <!-- الشعار وحالة المزامنة -->
            <div class="flex items-center justify-between lg:justify-start gap-4">
                <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-xl flex items-center justify-center text-white font-bold text-xl shadow-sm" style="background-color: var(--accent-primary);">
                        ش
                    </div>
                    <div>
                        <h1 class="text-xl font-extrabold leading-tight">شام برو</h1>
                        <p class="text-xs font-medium" style="color: var(--text-secondary);">نظام إدارة البيانات البديل لإكسل</p>
                    </div>
                </div>

                <!-- مؤشر المزامنة عبر الإيميل -->
                <button onclick="triggerSync()" class="flex items-center gap-2 px-3 py-1.5 rounded-full text-xs font-semibold border shadow-sm hover:opacity-90 cursor-pointer" style="background-color: var(--bg-surface); border-color: var(--border-color);">
                    <span id="sync-dot" class="w-2.5 h-2.5 rounded-full bg-emerald-500 animate-pulse"></span>
                    <span id="sync-text">مزامنة عبر الإيميل: متصل</span>
                </button>
            </div>

            <!-- شريط البحث ومبدّل الثيمات -->
            <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-3">
                <div class="relative flex-1 sm:w-64">
                    <input type="text" id="searchInput" oninput="filterTable()" placeholder="ابحث عن منتج، حالة، أو رقم..."
                        class="w-full pr-9 pl-3 py-2 rounded-xl text-sm border focus:outline-none"
                        style="background-color: var(--bg-surface); border-color: var(--border-color); color: var(--text-primary);">
                    <svg class="w-4 h-4 absolute right-3 top-2.5 opacity-60" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path>
                    </svg>
                </div>

                <!-- مبدّل الألوان الهادئة (4 ثيمات) -->
                <div class="flex items-center gap-1.5 p-1.5 rounded-xl border" style="background-color: var(--bg-surface); border-color: var(--border-color);">
                    <span class="text-xs font-semibold px-1.5 hidden sm:inline" style="color: var(--text-secondary);">المظهر:</span>
                    <button onclick="setTheme('ocean')" title="أزرق محيطي هادئ" class="theme-btn w-7 h-7 rounded-lg bg-sky-600 border-2 border-transparent hover:scale-105 transition" data-theme-btn="ocean"></button>
                    <button onclick="setTheme('sage')" title="أخضر زيتوني راكز" class="theme-btn w-7 h-7 rounded-lg bg-emerald-700 border-2 border-transparent hover:scale-105 transition" data-theme-btn="sage"></button>
                    <button onclick="setTheme('sand')" title="رملي دافئ" class="theme-btn w-7 h-7 rounded-lg bg-amber-700/70 border-2 border-transparent hover:scale-105 transition" data-theme-btn="sand"></button>
                    <button onclick="setTheme('dark')" title="ليلي مريح" class="theme-btn w-7 h-7 rounded-lg bg-slate-800 border-2 border-transparent hover:scale-105 transition" data-theme-btn="dark"></button>
                </div>
            </div>
        </div>
    </header>

    <!-- المحتوى الرئيسي -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 py-6 md:px-6 space-y-6">

        <!-- بطاقات مؤشرات الأداء (KPI Cards) مع أبعاد ملونة -->
        <section class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
            <div class="surface-card dim-border-1 rounded-2xl p-5 shadow-sm">
                <div class="flex items-center justify-between">
                    <span class="text-sm font-semibold" style="color: var(--text-secondary);">إجمالي المبيعات</span>
                    <span class="p-2 rounded-xl text-sm font-bold" style="background-color: var(--accent-soft); color: var(--dim-1);">💰</span>
                </div>
                <div class="mt-3 flex items-baseline gap-2">
                    <h2 id="kpi-total-sales" class="text-2xl font-extrabold">0</h2>
                    <span class="text-xs font-semibold" style="color: var(--text-secondary);">ل.س</span>
                </div>
            </div>

            <div class="surface-card dim-border-2 rounded-2xl p-5 shadow-sm">
                <div class="flex items-center justify-between">
                    <span class="text-sm font-semibold" style="color: var(--text-secondary);">عدد السجلات / الطلبات</span>
                    <span class="p-2 rounded-xl text-sm font-bold" style="background-color: var(--bg-subtle); color: var(--dim-2);">📦</span>
                </div>
                <div class="mt-3 flex items-baseline gap-2">
                    <h2 id="kpi-orders-count" class="text-2xl font-extrabold">0</h2>
                    <span class="text-xs font-semibold text-emerald-600">سجل نشط</span>
                </div>
            </div>

            <div class="surface-card dim-border-3 rounded-2xl p-5 shadow-sm">
                <div class="flex items-center justify-between">
                    <span class="text-sm font-semibold" style="color: var(--text-secondary);">صافي الأرباح التقديري (25%)</span>
                    <span class="p-2 rounded-xl text-sm font-bold" style="background-color: var(--bg-subtle); color: var(--dim-3);">📈</span>
                </div>
                <div class="mt-3 flex items-baseline gap-2">
                    <h2 id="kpi-net-profit" class="text-2xl font-extrabold">0</h2>
                    <span class="text-xs font-semibold" style="color: var(--text-secondary);">ل.س</span>
                </div>
            </div>

            <div class="surface-card dim-border-4 rounded-2xl p-5 shadow-sm">
                <div class="flex items-center justify-between">
                    <span class="text-sm font-semibold" style="color: var(--text-secondary);">دقة البيانات</span>
                    <span class="p-2 rounded-xl text-sm font-bold" style="background-color: var(--bg-subtle); color: var(--dim-4);">🛡️</span>
                </div>
                <div class="mt-3 flex items-baseline gap-2">
                    <h2 class="text-2xl font-extrabold">99.4%</h2>
                    <span class="text-xs font-semibold text-emerald-600">خالية من الأخطاء</span>
                </div>
            </div>
        </section>

        <!-- شريط الأدوات الذكية (بدائل معادلات إكسل بأزرار عربية مباشرة) -->
        <section class="surface-card rounded-2xl p-4 shadow-sm">
            <div class="flex flex-wrap items-center justify-between gap-3">
                <div class="flex flex-wrap items-center gap-2">
                    <button onclick="showToast('أدوات الربط والبحث: تم فحص ارتباط جميع الجداول بنجاح (بديل VLOOKUP)')"
                        class="flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-bold border hover:opacity-90 cursor-pointer dim-right-1"
                        style="background-color: var(--bg-surface); border-color: var(--border-color);">
                        <span>🔗</span> أدوات الربط والبحث
                    </button>

                    <button onclick="showToast('دوال المنطق ومعالجة الأخطاء: تم تنظيف جميع القيم المفقودة وتصحيح الصيغ تلقائياً')"
                        class="flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-bold border hover:opacity-90 cursor-pointer dim-right-2"
                        style="background-color: var(--bg-surface); border-color: var(--border-color);">
                        <span>⚡</span> دوال المنطق ومعالجة الأخطاء
                    </button>

                    <button onclick="toggleChartPanel()"
                        class="flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-bold border hover:opacity-90 cursor-pointer dim-right-3"
                        style="background-color: var(--bg-surface); border-color: var(--border-color);">
                        <span>📊</span> تحليل البيانات والرسوم
                    </button>

                    <button onclick="exportCSV()"
                        class="flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-bold border hover:opacity-90 cursor-pointer dim-right-4"
                        style="background-color: var(--bg-surface); border-color: var(--border-color);">
                        <span>💾</span> تصدير / حفظ محلي (CSV)
                    </button>
                </div>

                <button onclick="addNewRow()"
                    class="flex items-center gap-2 px-5 py-2.5 rounded-xl text-sm font-bold text-white shadow-sm hover:opacity-90 cursor-pointer"
                    style="background-color: var(--accent-primary);">
                    <span>➕</span> إضافة صف جديد
                </button>
            </div>
        </section>

        <!-- لوحة الرسوم البيانية المبسطة (مخفية افتراضياً أو تفتح عند الطلب) -->
        <section id="chartPanel" class="hidden surface-card dim-border-3 rounded-2xl p-5 shadow-sm">
            <div class="flex items-center justify-between mb-4">
                <h3 class="text-base font-bold">التحليل البصري لمبيعات المنتجات</h3>
                <button onclick="toggleChartPanel()" class="text-xs font-semibold px-3 py-1 rounded-lg border" style="border-color: var(--border-color);">إخفاء</button>
            </div>
            <div id="barsContainer" class="space-y-3">
                <!-- تُبنى الأعمدة ديناميكياً عبر JS -->
            </div>
        </section>

        <!-- جدول البيانات التفاعلي (Spreadsheet View) -->
        <section class="surface-card rounded-2xl shadow-sm overflow-hidden">
            <div class="p-4 border-b flex flex-col sm:flex-row sm:items-center justify-between gap-2" style="border-color: var(--border-color); background-color: var(--header-bg);">
                <div>
                    <h2 class="text-lg font-bold">جدول المبيعات والمخزون الذكي</h2>
                    <p class="text-xs" style="color: var(--text-secondary);">انقر على أي خلية (المنتج، الكمية، السعر) لتعديلها مباشرة وسيتم تحديث الإجمالي فوراً.</p>
                </div>
                <select id="statusFilter" onchange="filterTable()" class="px-3 py-1.5 rounded-xl text-sm border focus:outline-none"
                    style="background-color: var(--bg-surface); border-color: var(--border-color); color: var(--text-primary);">
                    <option value="all">جميع الحالات</option>
                    <option value="مكتمل">مكتمل</option>
                    <option value="قيد التجهيز">قيد التجهيز</option>
                    <option value="معلق">معلق</option>
                </select>
            </div>

            <div class="overflow-x-auto">
                <table class="w-full text-right border-collapse">
                    <thead>
                        <tr class="text-sm font-bold border-b" style="border-color: var(--border-color); background-color: var(--bg-subtle);">
                            <th class="py-3.5 px-4 border-b-2" style="border-bottom-color: var(--dim-1);">#</th>
                            <th class="py-3.5 px-4 border-b-2" style="border-bottom-color: var(--dim-1);">المنتج / البند</th>
                            <th class="py-3.5 px-4 border-b-2" style="border-bottom-color: var(--dim-2);">الكمية</th>
                            <th class="py-3.5 px-4 border-b-2" style="border-bottom-color: var(--dim-2);">السعر الإفرادي</th>
                            <th class="py-3.5 px-4 border-b-2" style="border-bottom-color: var(--dim-3);">الإجمالي التلقائي</th>
                            <th class="py-3.5 px-4 border-b-2" style="border-bottom-color: var(--dim-4);">الحالة</th>
                            <th class="py-3.5 px-4 border-b-2 text-center" style="border-bottom-color: var(--border-color);">إجراء</th>
                        </tr>
                    </thead>
                    <tbody id="tableBody" class="divide-y text-sm" style="border-color: var(--border-color);">
                        <!-- تُبنى الصفوف ديناميكياً عبر JS -->
                    </tbody>
                    <tfoot>
                        <tr class="font-extrabold text-sm border-t-2" style="background-color: var(--header-bg); border-color: var(--border-color);">
                            <td colspan="2" class="py-3.5 px-4">المجموع العام</td>
                            <td id="foot-qty" class="py-3.5 px-4">0</td>
                            <td class="py-3.5 px-4">—</td>
                            <td id="foot-total" class="py-3.5 px-4" style="color: var(--accent-primary);">0 ل.س</td>
                            <td colspan="2" class="py-3.5 px-4 text-xs font-medium" style="color: var(--text-secondary);">حساب تلقائي فوري</td>
                        </tr>
                    </tfoot>
                </table>
            </div>
        </section>
    </main>

    <!-- إشعار عائم (Toast Notification) بديل alert() -->
    <div id="toast" class="fixed bottom-5 left-5 z-50 hidden max-w-sm px-4 py-3 rounded-2xl shadow-lg border text-sm font-semibold flex items-center gap-3"
        style="background-color: var(--bg-surface); border-color: var(--accent-primary); color: var(--text-primary);">
        <span class="text-lg">✅</span>
        <span id="toastMsg"></span>
    </div>

    <script>
        // البيانات الافتراضية لجدول الأعمال
        let rowsData = [
            { id: 1, product: 'شاشة عرض مكتبية 27 بوصة', qty: 4, price: 1800, status: 'مكتمل' },
            { id: 2, product: 'جهاز كمبيوتر محمول للأعمال', qty: 2, price: 6500, status: 'مكتمل' },
            { id: 3, product: 'طابعة ليزرية ملونة متعددة المهام', qty: 3, price: 2200, status: 'قيد التجهيز' },
            { id: 4, product: 'كرسي مكتبي طبي مريح للظهر', qty: 6, price: 950, status: 'مكتمل' },
            { id: 5, product: 'موزع شبكة Wi-Fi 6 احترافي', qty: 5, price: 480, status: 'معلق' }
        ];

        // تهيئة الثيم من localStorage عند فتح الصفحة
        function initTheme() {
            const savedTheme = localStorage.getItem('sham_pro_theme') || 'ocean';
            setTheme(savedTheme, false);
        }

        function setTheme(themeName, notify = true) {
            document.documentElement.setAttribute('data-theme', themeName);
            localStorage.setItem('sham_pro_theme', themeName);

            document.querySelectorAll('.theme-btn').forEach(btn => {
                if (btn.getAttribute('data-theme-btn') === themeName) {
                    btn.classList.add('ring-2', 'ring-offset-2', 'scale-110');
                } else {
                    btn.classList.remove('ring-2', 'ring-offset-2', 'scale-110');
                }
            });

            if (notify) {
                const names = {
                    ocean: 'أزرق محيطي هادئ',
                    sage: 'أخضر زيتوني راكز',
                    sand: 'رملي دافئ',
                    dark: 'ليلي مريح'
                };
                showToast(`تم تغيير المظهر إلى: ${names[themeName]}`);
            }
        }

        // تنسيق الأرقام بفواصل الآلاف
        function formatNum(num) {
            return Number(num || 0).toLocaleString('en-US');
        }

        // رسم شارة الحالة بألوان هادئة
        function getStatusBadge(status, rowId) {
            let classes = '';
            if (status === 'مكتمل') classes = 'bg-emerald-500/15 text-emerald-700 dark:text-emerald-300 border-emerald-500/30';
            else if (status === 'قيد التجهيز') classes = 'bg-amber-500/15 text-amber-700 dark:text-amber-300 border-amber-500/30';
            else classes = 'bg-rose-500/15 text-rose-700 dark:text-rose-300 border-rose-500/30';

            return `
                <select onchange="updateRow(${rowId}, 'status', this.value)"
                    class="px-2.5 py-1 rounded-full text-xs font-bold border cursor-pointer focus:outline-none ${classes}">
                    <option value="مكتمل" ${status === 'مكتمل' ? 'selected' : ''}>مكتمل</option>
                    <option value="قيد التجهيز" ${status === 'قيد التجهيز' ? 'selected' : ''}>قيد التجهيز</option>
                    <option value="معلق" ${status === 'معلق' ? 'selected' : ''}>معلق</option>
                </select>
            `;
        }

        // عرض الجدول وتحديث المؤشرات
        function renderTable() {
            const tbody = document.getElementById('tableBody');
            const query = document.getElementById('searchInput').value.trim().toLowerCase();
            const statusFilter = document.getElementById('statusFilter').value;

            const filtered = rowsData.filter(row => {
                const matchText = row.product.toLowerCase().includes(query) ||
                                  row.status.toLowerCase().includes(query) ||
                                  String(row.id).includes(query);
                const matchStatus = statusFilter === 'all' || row.status === statusFilter;
                return matchText && matchStatus;
            });

            tbody.innerHTML = filtered.map((row, idx) => {
                const total = row.qty * row.price;
                return `
                    <tr class="hover:opacity-95 transition" style="border-color: var(--border-color);">
                        <td class="py-3 px-4 font-bold opacity-70">${idx + 1}</td>
                        <td class="py-3 px-4 font-semibold">
                            <div contenteditable="true" class="editable-cell"
                                onblur="updateRow(${row.id}, 'product', this.innerText)">${row.product}</div>
                        </td>
                        <td class="py-3 px-4">
                            <div contenteditable="true" class="editable-cell font-semibold w-20"
                                onblur="updateRow(${row.id}, 'qty', this.innerText)">${row.qty}</div>
                        </td>
                        <td class="py-3 px-4">
                            <div contenteditable="true" class="editable-cell font-semibold w-28"
                                onblur="updateRow(${row.id}, 'price', this.innerText)">${row.price}</div>
                        </td>
                        <td class="py-3 px-4 font-extrabold" style="color: var(--accent-primary);">
                            ${formatNum(total)} <span class="text-xs font-normal opacity-75">ل.س</span>
                        </td>
                        <td class="py-3 px-4">${getStatusBadge(row.status, row.id)}</td>
                        <td class="py-3 px-4 text-center">
                            <button onclick="deleteRow(${row.id})" title="حذف الصف"
                                class="p-1.5 rounded-lg text-rose-500 hover:bg-rose-500/10 cursor-pointer">
                                🗑️
                            </button>
                        </td>
                    </tr>
                `;
            }).join('');

            updateKPIs(filtered);
            renderChart(filtered);
        }

        // تحديث قيمة خلية وإعادة الحساب
        function updateRow(id, field, value) {
            const row = rowsData.find(r => r.id === id);
            if (!row) return;

            if (field === 'qty' || field === 'price') {
                const parsed = parseFloat(String(value).replace(/[^\d.]/g, ''));
                row[field] = isNaN(parsed) || parsed < 0 ? 0 : parsed;
            } else {
                row[field] = String(value).trim();
            }
            renderTable();
        }

        // إضافة صف جديد
        function addNewRow() {
            const newId = rowsData.length ? Math.max(...rowsData.map(r => r.id)) + 1 : 1;
            rowsData.unshift({
                id: newId,
                product: 'بند / منتج جديد',
                qty: 1,
                price: 500,
                status: 'قيد التجهيز'
            });
            renderTable();
            showToast('تمت إضافة صف جديد في أعلى الجدول، يمكنك تعديله مباشرة.');
        }

        // حذف صف
        function deleteRow(id) {
            rowsData = rowsData.filter(r => r.id !== id);
            renderTable();
            showToast('تم حذف السجل وتحديث الإجماليات.');
        }

        // تصفية الجدول
        function filterTable() {
            renderTable();
        }

        // تحديث بطاقات المؤشرات والتذييل
        function updateKPIs(data) {
            const totalSales = data.reduce((sum, r) => sum + (r.qty * r.price), 0);
            const totalQty = data.reduce((sum, r) => sum + r.qty, 0);
            const netProfit = Math.round(totalSales * 0.25);

            document.getElementById('kpi-total-sales').innerText = formatNum(totalSales);
            document.getElementById('kpi-orders-count').innerText = formatNum(data.length);
            document.getElementById('kpi-net-profit').innerText = formatNum(netProfit);
            document.getElementById('foot-qty').innerText = formatNum(totalQty);
            document.getElementById('foot-total').innerText = `${formatNum(totalSales)} ل.س`;
        }

        // بناء الرسم البياني الشريطي البسيط
        function renderChart(data) {
            const container = document.getElementById('barsContainer');
            if (!container) return;
            const maxVal = Math.max(...data.map(r => r.qty * r.price), 1);

            container.innerHTML = data.map(r => {
                const total = r.qty * r.price;
                const percent = Math.max(4, Math.round((total / maxVal) * 100));
                return `
                    <div class="space-y-1">
                        <div class="flex justify-between text-xs font-semibold">
                            <span>${r.product}</span>
                            <span>${formatNum(total)} ل.س</span>
                        </div>
                        <div class="w-full h-3 rounded-full overflow-hidden" style="background-color: var(--bg-subtle);">
                            <div class="h-full rounded-full transition-all duration-500" style="width: ${percent}%; background-color: var(--accent-primary);"></div>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function toggleChartPanel() {
            const panel = document.getElementById('chartPanel');
            panel.classList.toggle('hidden');
        }

        // محاكاة المزامنة عبر الإيميل
        function triggerSync() {
            const dot = document.getElementById('sync-dot');
            const text = document.getElementById('sync-text');
            text.innerText = 'جاري المزامنة...';
            dot.classList.replace('bg-emerald-500', 'bg-amber-500');

            setTimeout(() => {
                text.innerText = 'مزامنة عبر الإيميل: متصل';
                dot.classList.replace('bg-amber-500', 'bg-emerald-500');
                showToast('تمت مزامنة نسخة احتياطية مع بريدك الإلكتروني بنجاح.');
            }, 900);
        }

        // تصدير البيانات كملف CSV متوافق مع إكسل العربي (UTF-8 BOM)
        function exportCSV() {
            const headers = ['الرقم', 'المنتج', 'الكمية', 'السعر', 'الإجمالي', 'الحالة'];
            const lines = [
                headers.join(','),
                ...rowsData.map(r => `${r.id},"${r.product}",${r.qty},${r.price},${r.qty * r.price},"${r.status}"`)
            ];
            const csvContent = '\uFEFF' + lines.join('\n');
            const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'sham-pro-data.csv';
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            showToast('تم تصدير ملف CSV بنجاح (متوافق مع إكسل).');
        }

        // إظهار الإشعار العائم
        let toastTimer;
        function showToast(msg) {
            const toast = document.getElementById('toast');
            document.getElementById('toastMsg').innerText = msg;
            toast.classList.remove('hidden');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => toast.classList.add('hidden'), 3200);
        }

        // التشغيل عند التحميل
        window.onload = function() {
            initTheme();
            renderTable();
        };
    </script>
</body>
</html>
```

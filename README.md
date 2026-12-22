<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>المنصة المؤسسية الموحدة — هيكل المرحلة 1 (نظيف صرف)</title>
  <style>
    :root {
      --navy-950: #050d1e;
      --navy-900: #0b1d3d;
      --navy-800: #132d5e;
      --gold-500: #d4af37;
      --gold-300: #f5da7d;
      --emerald: #10b981;
      --crimson: #ef4444;
      --text: #f8fafc;
      --muted: #94a3b8;
    }

    * { box-sizing: border-box; font-family: "Segoe UI", Tahoma, sans-serif; }
    body {
      margin: 0;
      background: radial-gradient(circle at top, var(--navy-800), var(--navy-950) 70%);
      color: var(--text);
      min-height: 100vh;
      padding: 16px;
    }

    .app { max-width: 1240px; margin: 0 auto; display: grid; gap: 16px; }

    .card-3d {
      background: linear-gradient(145deg, rgba(19,45,94,0.92), rgba(5,13,30,0.96));
      border: 1px solid rgba(212,175,55,0.45);
      border-radius: 18px;
      padding: 18px;
      box-shadow: 0 14px 28px rgba(0,0,0,0.45), inset 0 1px 0 rgba(255,255,255,0.12);
    }

    .header { display: flex; flex-wrap: wrap; gap: 12px; justify-content: space-between; align-items: center; }
    .title { margin: 0; font-size: 1.3rem; color: var(--gold-300); }
    .badge {
      padding: 6px 12px; border-radius: 999px; font-size: 0.82rem;
      border: 1px solid var(--gold-500); background: rgba(212,175,55,0.15); color: var(--gold-300);
    }

    .tabs { display: grid; grid-template-columns: repeat(auto-fit, minmax(145px, 1fr)); gap: 10px; }
    .tab-btn {
      min-height: 52px; border-radius: 12px; border: 1px solid rgba(212,175,55,0.35);
      background: var(--navy-900); color: var(--text); font-weight: 700; cursor: pointer;
      box-shadow: 0 4px 0 rgba(0,0,0,0.4);
    }
    .tab-btn.active {
      background: linear-gradient(180deg, var(--gold-300), var(--gold-500));
      color: var(--navy-950); box-shadow: 0 5px 0 #8a6d14;
    }

    .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 14px; }
    .grid-3 { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 12px; }

    label { display: block; font-size: 0.88rem; color: var(--muted); margin-bottom: 6px; }
    input, select, button {
      width: 100%; min-height: 52px; border-radius: 12px;
      border: 1px solid rgba(212,175,55,0.35); padding: 10px 14px; font-size: 0.96rem;
    }
    input, select { background: var(--navy-950); color: var(--text); }

    .btn-gold {
      cursor: pointer; font-weight: 700; color: var(--navy-950);
      background: linear-gradient(180deg, var(--gold-300), var(--gold-500));
      box-shadow: 0 5px 0 #8a6d14;
    }
    .btn-gold:active { transform: translateY(3px); box-shadow: 0 2px 0 #8a6d14; }

    .stat {
      padding: 14px; border-radius: 14px;
      background: rgba(5,13,30,0.7); border: 1px solid rgba(212,175,55,0.28);
    }
    .stat strong { display: block; font-size: 1.25rem; color: var(--gold-300); margin-top: 4px; }

    .preview-frame {
      margin-top: 12px;
      padding: 16px;
      border-radius: 14px;
      border: 1px dashed rgba(212,175,55,0.45);
      background: rgba(5,13,30,0.55);
    }
    .preview-tag {
      display: inline-block; padding: 4px 10px; border-radius: 8px; font-size: 0.8rem;
      background: rgba(148,163,184,0.16); color: var(--muted); margin-bottom: 10px;
    }

    .list { display: grid; gap: 8px; margin-top: 12px; }
    .list-item {
      display: flex; justify-content: space-between; align-items: center; gap: 10px;
      padding: 12px 14px; border-radius: 12px; background: rgba(11,29,61,0.85);
      border: 1px solid rgba(148,163,184,0.25);
    }
    .flag-on { border-color: var(--emerald); }
    .flag-off { border-color: var(--crimson); opacity: 0.85; }
    .hidden { display: none; }
  </style>
</head>
<body>
  <div class="app">
    <header class="card-3d header">
      <div>
        <h1 class="title">المنصة المؤسسية الموحدة — هيكل المرحلة 1</h1>
        <small style="color:var(--muted)">بناء نظيف صرف بلا مفاتيح أو أسرار أو ربط سحابي — مع شاشات معاينة جاهزة</small>
      </div>
      <span class="badge">Skeleton Shell • No Secrets</span>
    </header>

    <nav class="tabs">
      <button class="tab-btn active" onclick="switchTab('overview', this)">الرئيسية والهرم</button>
      <button class="tab-btn" onclick="switchTab('units', this)">الوحدات والفروع</button>
      <button class="tab-btn" onclick="switchTab('users', this)">المستخدمون والأدوار</button>
      <button class="tab-btn" onclick="switchTab('flags', this)">مفاتيح الميزات</button>
      <button class="tab-btn" onclick="switchTab('messaging', this)">معاينة المراسلة</button>
      <button class="tab-btn" onclick="switchTab('audit', this)">معاينة الرقابة</button>
      <button class="tab-btn" onclick="switchTab('reports', this)">معاينة التقارير</button>
      <button class="tab-btn" onclick="switchTab('lite', this)">التاجر الفردي</button>
    </nav>

    <!-- الرئيسية والهرم -->
    <section id="tab-overview" class="card-3d">
      <h2 style="margin-top:0;color:var(--gold-300)">ملخص الهيكل التنظيمي</h2>
      <div class="grid-3">
        <div class="stat">النطاق النشط<strong id="statScope">دولة / وزارة</strong></div>
        <div class="stat">عدد الوحدات/الفروع<strong id="statUnits">0</strong></div>
        <div class="stat">عدد المستخدمين<strong id="statUsers">0</strong></div>
      </div>
      <div class="grid-2" style="margin-top:16px">
        <div>
          <label>تبديل نطاق المعاينة</label>
          <select id="scopeSelect" onchange="updateScope()">
            <option value="state">دولة / وزارة (نطاق واسع)</option>
            <option value="enterprise">شركة / مجموعة</option>
            <option value="solo">تاجر بعامل واحد (Lite Mode)</option>
          </select>
        </div>
        <div style="display:flex;align-items:end">
          <button class="btn-gold" onclick="exportJSON()">تصدير نسخة JSON</button>
        </div>
      </div>
    </section>

    <!-- الوحدات والفروع -->
    <section id="tab-units" class="card-3d hidden">
      <h2 style="margin-top:0;color:var(--gold-300)">إدارة الوحدات والفروع</h2>
      <div class="grid-3">
        <div>
          <label>اسم الوحدة / الفرع</label>
          <input id="unitName" placeholder="مثال: مديرية / فرع" />
        </div>
        <div>
          <label>المستوى</label>
          <select id="unitLevel">
            <option value="وزارة / هيئة">وزارة / هيئة</option>
            <option value="مديرية / محافظة">مديرية / محافظة</option>
            <option value="فرع / قسم">فرع / قسم</option>
            <option value="متجر فردي">متجر فردي</option>
          </select>
        </div>
        <div style="display:flex;align-items:end">
          <button class="btn-gold" onclick="addUnit()">إضافة وحدة</button>
        </div>
      </div>
      <div id="unitsList" class="list"></div>
    </section>

    <!-- المستخدمون والأدوار -->
    <section id="tab-users" class="card-3d hidden">
      <h2 style="margin-top:0;color:var(--gold-300)">قائمة المستخدمين والأدوار</h2>
      <div class="grid-3">
        <div>
          <label>الاسم</label>
          <input id="userName" placeholder="مثال: مستخدم تجريبي" />
        </div>
        <div>
          <label>الدور المبدئي</label>
          <select id="userRole">
            <option value="مالك / مرجعية">مالك / مرجعية</option>
            <option value="مدير فرع">مدير فرع</option>
            <option value="مراقب مستقل">مراقب مستقل</option>
            <option value="موظف / عامل">موظف / عامل</option>
          </select>
        </div>
        <div style="display:flex;align-items:end">
          <button class="btn-gold" onclick="addUser()">إضافة مستخدم</button>
        </div>
      </div>
      <div id="usersList" class="list"></div>
    </section>

    <!-- مفاتيح الميزات -->
    <section id="tab-flags" class="card-3d hidden">
      <h2 style="margin-top:0;color:var(--gold-300)">مفاتيح الميزات (معاينة محلية فقط)</h2>
      <div id="flagsList" class="grid-2"></div>
    </section>

    <!-- معاينة المراسلة -->
    <section id="tab-messaging" class="card-3d hidden">
      <h2 style="margin-top:0;color:var(--gold-300)">شاشة معاينة المراسلة والإشعارات الهرمية</h2>
      <div class="preview-frame">
        <span class="preview-tag">Placeholder UI • غير مرتبط بخادم</span>
        <div class="grid-3">
          <div class="stat">قنوات البث السيادي<strong>معطلة (معاينة)</strong></div>
          <div class="stat">سلاسل العمل واللجان<strong>فارغة</strong></div>
          <div class="stat">إشعارات الطوارئ<strong>جاهزة للربط</strong></div>
        </div>
      </div>
    </section>

    <!-- معاينة الرقابة -->
    <section id="tab-audit" class="card-3d hidden">
      <h2 style="margin-top:0;color:var(--gold-300)">شاشة معاينة الرقابة وسجل التدقيق</h2>
      <div class="preview-frame">
        <span class="preview-tag">Placeholder UI • سجل غير قابل للتعديل يُفعّل لاحقاً</span>
        <div class="grid-3">
          <div class="stat">تنبيهات تضارب المصالح<strong>0</strong></div>
          <div class="stat">محاولات الوصول المحجوبة<strong>0</strong></div>
          <div class="stat">مراجعات Break-Glass<strong>0</strong></div>
        </div>
      </div>
    </section>

    <!-- معاينة التقارير -->
    <section id="tab-reports" class="card-3d hidden">
      <h2 style="margin-top:0;color:var(--gold-300)">شاشة معاينة التقارير والامتثال</h2>
      <div class="preview-frame">
        <span class="preview-tag">Placeholder UI • جاهزة لحقن القوالب</span>
        <div class="grid-3">
          <div class="stat">تقارير الأداء الهرمي<strong>قيد التجهيز</strong></div>
          <div class="stat">كشوف المطابقة المالية<strong>قيد التجهيز</strong></div>
          <div class="stat">التصدير الموقّع<strong>مؤجل للمرحلة النهائية</strong></div>
        </div>
      </div>
    </section>

    <!-- التاجر الفردي -->
    <section id="tab-lite" class="card-3d hidden">
      <h2 style="margin-top:0;color:var(--gold-300)">شاشة معاينة التاجر ذي العامل الواحد (Lite Mode)</h2>
      <div class="preview-frame">
        <span class="preview-tag">Placeholder UI • واجهة مبسطة</span>
        <div class="grid-3">
          <div class="stat">حالة العامل<strong>معاينة</strong></div>
          <div class="stat">المبيعات والعهدة<strong>0.00</strong></div>
          <div class="stat">الربط المحاسبي<strong>مؤجل</strong></div>
        </div>
      </div>
    </section>
  </div>

  <script>
    const STORAGE_KEY = "unified_platform_clean_shell_v1";
    const FLAG_DEFS = [
      { key: "pos", label: "نقطة البيع والفواتير" },
      { key: "messaging", label: "المراسلة الهرمية" },
      { key: "notifications", label: "الإشعارات الفورية" },
      { key: "audit", label: "سجل التدقيق والرقابة" },
      { key: "reports", label: "التقارير والامتثال" },
      { key: "cloudSync", label: "الربط السحابي (المرحلة الأخيرة)" }
    ];

    let state = JSON.parse(localStorage.getItem(STORAGE_KEY) || "null") || {
      scope: "state",
      units: [
        { id: 1, name: "الإدارة المركزية", level: "وزارة / هيئة" },
        { id: 2, name: "متجر تجريبي (عامل واحد)", level: "متجر فردي" }
      ],
      users: [
        { id: 1, name: "مرجعية النظام", role: "مالك / مرجعية" },
        { id: 2, name: "مراقب مستقل", role: "مراقب مستقل" }
      ],
      flags: {
        pos: false, messaging: false, notifications: false,
        audit: false, reports: false, cloudSync: false
      }
    };

    function save() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      render();
    }

    function switchTab(id, btn) {
      document.querySelectorAll("section").forEach(s => s.classList.add("hidden"));
      document.getElementById("tab-" + id).classList.remove("hidden");
      document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
      btn.classList.add("active");
    }

    function updateScope() {
      state.scope = document.getElementById("scopeSelect").value;
      save();
    }

    function addUnit() {
      const name = document.getElementById("unitName").value.trim();
      const level = document.getElementById("unitLevel").value;
      if (!name) return;
      state.units.push({ id: Date.now(), name, level });
      document.getElementById("unitName").value = "";
      save();
    }

    function addUser() {
      const name = document.getElementById("userName").value.trim();
      const role = document.getElementById("userRole").value;
      if (!name) return;
      state.users.push({ id: Date.now(), name, role });
      document.getElementById("userName").value = "";
      save();
    }

    function toggleFlag(key) {
      state.flags[key] = !state.flags[key];
      save();
    }

    function exportJSON() {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: "application/json" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "unified-platform-clean-shell.json";
      a.click();
      URL.revokeObjectURL(url);
    }

    function render() {
      const scopeMap = { state: "دولة / وزارة", enterprise: "شركة / مجموعة", solo: "تاجر بعامل واحد" };
      document.getElementById("scopeSelect").value = state.scope;
      document.getElementById("statScope").textContent = scopeMap[state.scope] || state.scope;
      document.getElementById("statUnits").textContent = state.units.length;
      document.getElementById("statUsers").textContent = state.users.length;

      document.getElementById("unitsList").innerHTML = state.units.map(u => `
        <div class="list-item"><div><strong>${u.name}</strong><div style="color:var(--muted);font-size:0.85rem">${u.level}</div></div></div>
      `).join("");

      document.getElementById("usersList").innerHTML = state.users.map(u => `
        <div class="list-item"><div><strong>${u.name}</strong><div style="color:var(--muted);font-size:0.85rem">${u.role}</div></div></div>
      `).join("");

      document.getElementById("flagsList").innerHTML = FLAG_DEFS.map(f => {
        const on = !!state.flags[f.key];
        return `
          <div class="list-item ${on ? "flag-on" : "flag-off"}">
            <span>${f.label}</span>
            <input type="checkbox" style="width:24px;min-height:24px" ${on ? "checked" : ""} onchange="toggleFlag('${f.key}')" />
          </div>
        `;
      }).join("");
    }

    render();
  </script>
</body>
</html>

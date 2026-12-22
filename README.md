<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>المنصة المؤسسية الموحدة — الهيكل الكامل غير السري (Pre-Secrets Complete Shell)</title>
  <style>
    :root {
      --navy-950: #050d1e;
      --navy-900: #0b1d3d;
      --navy-800: #132d5e;
      --navy-700: #1a3b78;
      --gold-500: #d4af37;
      --gold-300: #f5da7d;
      --emerald: #10b981;
      --crimson: #ef4444;
      --amber: #f59e0b;
      --sky: #38bdf8;
      --text: #f8fafc;
      --muted: #94a3b8;
    }

    * { box-sizing: border-box; font-family: "Segoe UI", Tahoma, Arial, sans-serif; }
    body {
      margin: 0;
      background: radial-gradient(circle at top, var(--navy-800), var(--navy-950) 70%);
      color: var(--text);
      min-height: 100vh;
      padding: 16px;
    }

    .app { max-width: 1320px; margin: 0 auto; display: grid; gap: 16px; }

    .card-3d {
      background: linear-gradient(145deg, rgba(19,45,94,0.92), rgba(5,13,30,0.96));
      border: 1px solid rgba(212,175,55,0.45);
      border-radius: 18px;
      padding: 18px;
      box-shadow: 0 14px 28px rgba(0,0,0,0.45), inset 0 1px 0 rgba(255,255,255,0.12);
    }

    .header { display: flex; flex-wrap: wrap; gap: 12px; justify-content: space-between; align-items: center; }
    .title { margin: 0; font-size: 1.35rem; color: var(--gold-300); }
    .subtitle { color: var(--muted); font-size: 0.88rem; margin-top: 4px; }
    .badges { display: flex; flex-wrap: wrap; gap: 8px; }
    .badge {
      padding: 6px 12px; border-radius: 999px; font-size: 0.8rem; font-weight: 600;
      border: 1px solid var(--gold-500); background: rgba(212,175,55,0.14); color: var(--gold-300);
    }
    .badge.ok { border-color: var(--emerald); background: rgba(16,185,129,0.14); color: #6ee7b7; }
    .badge.warn { border-color: var(--amber); background: rgba(245,158,11,0.14); color: #fcd34d; }

    .tabs { display: grid; grid-template-columns: repeat(auto-fit, minmax(135px, 1fr)); gap: 10px; }
    .tab-btn {
      min-height: 52px; border-radius: 12px; border: 1px solid rgba(212,175,55,0.35);
      background: var(--navy-900); color: var(--text); font-weight: 700; cursor: pointer;
      box-shadow: 0 4px 0 rgba(0,0,0,0.4); transition: all 0.12s ease; font-size: 0.9rem;
    }
    .tab-btn:hover { border-color: var(--gold-300); }
    .tab-btn.active {
      background: linear-gradient(180deg, var(--gold-300), var(--gold-500));
      color: var(--navy-950); box-shadow: 0 5px 0 #8a6d14;
    }

    .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 14px; }
    .grid-3 { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 12px; }
    .grid-4 { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 12px; }

    label { display: block; font-size: 0.86rem; color: var(--muted); margin-bottom: 6px; }
    input, select, textarea, button {
      width: 100%; min-height: 52px; border-radius: 12px;
      border: 1px solid rgba(212,175,55,0.35); padding: 10px 14px; font-size: 0.95rem;
    }
    textarea { min-height: 92px; resize: vertical; }
    input, select, textarea { background: var(--navy-950); color: var(--text); }

    .btn-gold {
      cursor: pointer; font-weight: 700; color: var(--navy-950);
      background: linear-gradient(180deg, var(--gold-300), var(--gold-500));
      box-shadow: 0 5px 0 #8a6d14; border: none;
    }
    .btn-gold:active { transform: translateY(3px); box-shadow: 0 2px 0 #8a6d14; }
    .btn-ghost {
      cursor: pointer; font-weight: 700; color: var(--text);
      background: rgba(11,29,61,0.9); border: 1px solid rgba(212,175,55,0.45);
    }
    .btn-danger {
      cursor: pointer; font-weight: 700; color: #fecaca;
      background: rgba(239,68,68,0.18); border: 1px solid rgba(239,68,68,0.5);
    }
    .btn-sm { width: auto; min-height: 36px; padding: 0 12px; border-radius: 8px; font-size: 0.82rem; }

    .stat {
      padding: 14px; border-radius: 14px;
      background: rgba(5,13,30,0.7); border: 1px solid rgba(212,175,55,0.28);
    }
    .stat small { color: var(--muted); display: block; font-size: 0.82rem; }
    .stat strong { display: block; font-size: 1.25rem; color: var(--gold-300); margin-top: 4px; }

    .section-title { margin: 0 0 12px; color: var(--gold-300); font-size: 1.15rem; }
    .muted-note { color: var(--muted); font-size: 0.88rem; margin: 0 0 12px; line-height: 1.6; }

    .list { display: grid; gap: 8px; margin-top: 12px; }
    .list-item {
      display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 10px;
      padding: 12px 14px; border-radius: 12px; background: rgba(11,29,61,0.85);
      border: 1px solid rgba(148,163,184,0.25);
    }
    .flag-on { border-color: var(--emerald); }
    .flag-off { border-color: var(--crimson); opacity: 0.85; }
    .hidden { display: none !important; }

    /* الشجرة الهرمية */
    .tree-wrap { margin-top: 16px; display: grid; gap: 8px; }
    .tree-node {
      border: 1px solid rgba(212,175,55,0.3);
      border-right: 4px solid var(--gold-500);
      border-radius: 12px;
      background: rgba(11,29,61,0.85);
      padding: 10px 12px;
    }
    .tree-row { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 8px; }
    .tree-info { display: flex; align-items: center; gap: 10px; }
    .tree-toggle {
      width: 36px; min-height: 36px; padding: 0; border-radius: 8px;
      background: var(--navy-950); color: var(--gold-300); cursor: pointer;
      border: 1px solid rgba(212,175,55,0.4); font-weight: 700;
    }
    .tree-children {
      margin-top: 8px; margin-right: 22px; padding-right: 12px;
      border-right: 1px dashed rgba(212,175,55,0.4); display: grid; gap: 8px;
    }
    .pill {
      display: inline-block; font-size: 0.76rem; padding: 2px 8px; border-radius: 999px;
      background: rgba(212,175,55,0.14); color: var(--gold-300); border: 1px solid rgba(212,175,55,0.3);
    }
    .pill.green { background: rgba(16,185,129,0.14); color: #6ee7b7; border-color: rgba(16,185,129,0.4); }
    .pill.red { background: rgba(239,68,68,0.14); color: #fca5a5; border-color: rgba(239,68,68,0.4); }
    .pill.blue { background: rgba(56,189,248,0.14); color: #7dd3fc; border-color: rgba(56,189,248,0.4); }

    /* جداول */
    .table-wrap { overflow-x: auto; margin-top: 12px; }
    table { width: 100%; border-collapse: collapse; min-width: 640px; }
    th, td {
      padding: 10px 12px; text-align: right;
      border-bottom: 1px solid rgba(148,163,184,0.2); font-size: 0.9rem;
    }
    th { color: var(--gold-300); background: rgba(5,13,30,0.65); }
    tr:hover td { background: rgba(255,255,255,0.03); }

    /* بطاقات العقود */
    .code-box {
      direction: ltr; text-align: left;
      background: #030814; border: 1px solid rgba(212,175,55,0.3);
      border-radius: 12px; padding: 14px; overflow-x: auto;
      font-family: Consolas, Monaco, monospace; font-size: 0.85rem; color: #a7f3d0;
    }
  </style>
</head>
<body>
  <div class="app">
    <header class="card-3d header">
      <div>
        <h1 class="title">المنصة المؤسسية الموحدة — الهيكل الكامل غير السري</h1>
        <div class="subtitle">كل ما قبل المرحلة السرية في ملف واحد: شجرة هرمية + مستخدمون + مصفوفة صلاحيات فردية + مراسلة هرمية + رقابة محلية + مهام وفواتير + تاجر فردي + عقد جاهز للربط السحابي.</div>
      </div>
      <div class="badges">
        <span class="badge ok">خالٍ من المفاتيح والأسرار</span>
        <span class="badge warn">المرحلة السرية: مؤجلة للربط</span>
      </div>
    </header>

    <nav class="tabs">
      <button class="tab-btn active" onclick="switchTab('overview', this)">الرئيسية والهرم</button>
      <button class="tab-btn" onclick="switchTab('units', this)">الشجرة والوحدات</button>
      <button class="tab-btn" onclick="switchTab('users', this)">المستخدمون والأدوار</button>
      <button class="tab-btn" onclick="switchTab('entitlements', this)">الصلاحيات الفردية</button>
      <button class="tab-btn" onclick="switchTab('ops', this)">المهام والفواتير</button>
      <button class="tab-btn" onclick="switchTab('messaging', this)">المراسلة الهرمية</button>
      <button class="tab-btn" onclick="switchTab('audit', this)">الرقابة والتدقيق</button>
      <button class="tab-btn" onclick="switchTab('reports', this)">التقارير والامتثال</button>
      <button class="tab-btn" onclick="switchTab('lite', this)">التاجر الفردي</button>
      <button class="tab-btn" onclick="switchTab('readiness', this)">الجاهزية للسرية</button>
    </nav>

    <!-- 1. الرئيسية والهرم -->
    <section id="tab-overview" class="card-3d">
      <h2 class="section-title">ملخص المنصة والنسخ الاحتياطي</h2>
      <div class="grid-4">
        <div class="stat"><small>النطاق النشط</small><strong id="statScope">دولة / وزارة</strong></div>
        <div class="stat"><small>الوحدات والفروع</small><strong id="statUnits">0</strong></div>
        <div class="stat"><small>المستخدمون</small><strong id="statUsers">0</strong></div>
        <div class="stat"><small>أحداث الرقابة المحلية</small><strong id="statLogs">0</strong></div>
      </div>

      <div class="grid-4" style="margin-top:16px">
        <div>
          <label>تبديل نطاق المعاينة</label>
          <select id="scopeSelect" onchange="updateScope()">
            <option value="state">دولة / وزارة (نطاق واسع)</option>
            <option value="enterprise">شركة / مجموعة</option>
            <option value="solo">تاجر بعامل واحد (Lite Mode)</option>
          </select>
        </div>
        <div style="display:flex;align-items:end">
          <button class="btn-gold" onclick="exportJSON()">تصدير JSON كامل</button>
        </div>
        <div style="display:flex;align-items:end">
          <label class="btn-ghost" style="display:flex;align-items:center;justify-content:center;margin:0;cursor:pointer">
            استيراد JSON
            <input type="file" accept="application/json" style="display:none" onchange="importJSON(event)" />
          </label>
        </div>
        <div style="display:flex;align-items:end">
          <button class="btn-danger" onclick="resetDemoState()">إعادة ضبط البيانات التجريبية</button>
        </div>
      </div>
    </section>

    <!-- 2. الشجرة والوحدات -->
    <section id="tab-units" class="card-3d hidden">
      <h2 class="section-title">الشجرة الهرمية التفاعلية (أب ← ابن)</h2>
      <p class="muted-note">تستوعب التسلسل من الدولة والوزارة والمحافظة والمديرية وحتى الفرع أو المتجر ذي العامل الواحد. عند حذف وحدة يُرفع أبناؤها للأب الأعلى حفاظاً على البنية.</p>
      <div class="grid-4">
        <div>
          <label>اسم الوحدة / الفرع</label>
          <input id="unitName" placeholder="مثال: مديرية المالية / متجر دمشق" />
        </div>
        <div>
          <label>المستوى التنظيمي</label>
          <select id="unitLevel">
            <option value="دولة / مرجعية عليا">دولة / مرجعية عليا</option>
            <option value="وزارة / هيئة">وزارة / هيئة</option>
            <option value="محافظة / مديرية">محافظة / مديرية</option>
            <option value="مؤسسة / شركة">مؤسسة / شركة</option>
            <option value="فرع / قسم">فرع / قسم</option>
            <option value="متجر فردي (عامل واحد)">متجر فردي (عامل واحد)</option>
          </select>
        </div>
        <div>
          <label>الوحدة الأب</label>
          <select id="unitParent"></select>
        </div>
        <div style="display:flex;align-items:end">
          <button class="btn-gold" onclick="addUnit()">إضافة للشجرة</button>
        </div>
      </div>
      <div id="unitsTree" class="tree-wrap"></div>
    </section>

    <!-- 3. المستخدمون والأدوار -->
    <section id="tab-users" class="card-3d hidden">
      <h2 class="section-title">إدارة المستخدمين والأدوار وربطهم بالوحدات</h2>
      <div class="grid-4">
        <div>
          <label>الاسم</label>
          <input id="userName" placeholder="مثال: أحمد / مراقب / عامل" />
        </div>
        <div>
          <label>الدور المبدئي</label>
          <select id="userRole">
            <option value="مالك / مرجعية">مالك / مرجعية</option>
            <option value="مدير فرع / قسم">مدير فرع / قسم</option>
            <option value="مراقب مستقل">مراقب مستقل</option>
            <option value="مدقق مالي (Maker-Checker)">مدقق مالي (Maker-Checker)</option>
            <option value="موظف / عامل">موظف / عامل</option>
          </select>
        </div>
        <div>
          <label>الوحدة التنظيمية</label>
          <select id="userUnit"></select>
        </div>
        <div style="display:flex;align-items:end">
          <button class="btn-gold" onclick="addUser()">إضافة مستخدم</button>
        </div>
      </div>
      <div id="usersList" class="list"></div>
    </section>

    <!-- 4. الصلاحيات الفردية (مفاتيح الميزات لكل شخص) -->
    <section id="tab-entitlements" class="card-3d hidden">
      <h2 class="section-title">مصفوفة الصلاحيات الفردية (تفعيل / تعطيل لكل شخص)</h2>
      <p class="muted-note">هذه الواجهة تحاكي عقد <code>ABAC + FeatureFlags</code> محلياً؛ في المرحلة السرية يُقرأ نفس القرار من الخادم ولا يُعتدّ بأي تعديل في المتصفح.</p>
      <div class="grid-2" style="margin-bottom:14px">
        <div>
          <label>اختر المستخدم لضبط خياراته</label>
          <select id="entitlementUserSelect" onchange="renderEntitlements()"></select>
        </div>
        <div class="stat">
          <small>قاعدة التطبيق</small>
          <strong style="font-size:1rem">المنع الصريح يغلب السماح (Deny Overrides All)</strong>
        </div>
      </div>
      <div id="entitlementsGrid" class="grid-2"></div>
    </section>

    <!-- 5. المهام والفواتير (جداول تشغيلية محلية) -->
    <section id="tab-ops" class="card-3d hidden">
      <h2 class="section-title">العمليات التشغيلية المحلية (معاملات / فواتير / مهام)</h2>
      <div class="grid-4">
        <div>
          <label>نوع السجل</label>
          <select id="opType">
            <option value="فاتورة / قيد">فاتورة / قيد</option>
            <option value="مهمة / تعميم">مهمة / تعميم</option>
            <option value="عهدة / استلام">عهدة / استلام</option>
          </select>
        </div>
        <div>
          <label>البيان / العنوان</label>
          <input id="opTitle" placeholder="مثال: فاتورة شراء مواد / جرد صباحي" />
        </div>
        <div>
          <label>القيمة (اختياري)</label>
          <input id="opAmount" type="number" step="0.01" placeholder="0.00" />
        </div>
        <div style="display:flex;align-items:end">
          <button class="btn-gold" onclick="addOperation()">إضافة سجل</button>
        </div>
      </div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>النوع</th>
              <th>البيان</th>
              <th>القيمة</th>
              <th>الحالة</th>
              <th>التاريخ</th>
              <th>إجراء</th>
            </tr>
          </thead>
          <tbody id="opsTableBody"></tbody>
        </table>
      </div>
    </section>

    <!-- 6. المراسلة الهرمية (محاكاة محلية) -->
    <section id="tab-messaging" class="card-3d hidden">
      <h2 class="section-title">المراسلة والإشعارات الهرمية (نطاق معزول)</h2>
      <div class="grid-4">
        <div>
          <label>نوع القناة</label>
          <select id="msgChannel">
            <option value="بث سيادي / وزاري">بث سيادي / وزاري</option>
            <option value="تعميم مديرية / فرع">تعميم مديرية / فرع</option>
            <option value="سلسلة عمل / لجنة">سلسلة عمل / لجنة</option>
            <option value="غرفة رقابة معزولة">غرفة رقابة معزولة</option>
            <option value="تاجر ↔ عامل">تاجر ↔ عامل</option>
          </select>
        </div>
        <div>
          <label>الوحدة المستهدفة</label>
          <select id="msgUnit"></select>
        </div>
        <div>
          <label>عنوان الرسالة / التعميم</label>
          <input id="msgSubject" placeholder="مثال: تعليمات الدوام / إشعار جرد" />
        </div>
        <div style="display:flex;align-items:end">
          <button class="btn-gold" onclick="sendLocalMessage()">إرسال محلي</button>
        </div>
      </div>
      <div style="margin-top:10px">
        <label>نص الرسالة</label>
        <textarea id="msgBody" placeholder="اكتب نص التعميم أو الرسالة... (تُحفظ محلياً فقط في هذه المرحلة)"></textarea>
      </div>
      <div id="messagesList" class="list"></div>
    </section>

    <!-- 7. الرقابة والتدقيق (محلي Append-Only محاكى) -->
    <section id="tab-audit" class="card-3d hidden">
      <h2 class="section-title">سجل التدقيق والرقابة المحلي</h2>
      <p class="muted-note">يُسجّل هنا تلقائياً كل إنشاء أو تعديل في الوحدات والمستخدمين والصلاحيات والرسائل والعمليات (للمعاينة المحلية قبل نقل السجل لمخزن غير قابل للتعديل على الخادم).</p>
      <div class="grid-3" style="margin-bottom:12px">
        <div>
          <label>تصفية حسب الفئة</label>
          <select id="auditFilter" onchange="renderAudit()">
            <option value="all">الكل</option>
            <option value="hierarchy">الهيكل والوحدات</option>
            <option value="users">المستخدمون</option>
            <option value="flags">الصلاحيات والميزات</option>
            <option value="ops">العمليات والفواتير</option>
            <option value="messaging">المراسلة</option>
          </select>
        </div>
        <div class="stat"><small>إجمالي الأحداث</small><strong id="auditTotal">0</strong></div>
        <div style="display:flex;align-items:end">
          <button class="btn-ghost" onclick="exportAuditCSV()">تصدير السجل CSV</button>
        </div>
      </div>
      <div id="auditList" class="list"></div>
    </section>

    <!-- 8. التقارير والامتثال -->
    <section id="tab-reports" class="card-3d hidden">
      <h2 class="section-title">التقارير والامتثال (مؤشرات فورية من البيانات المحلية)</h2>
      <div class="grid-4" id="reportsCards"></div>
    </section>

    <!-- 9. وضع التاجر الفردي -->
    <section id="tab-lite" class="card-3d hidden">
      <h2 class="section-title">وضع التاجر ذي العامل الواحد (Lite Mode)</h2>
      <p class="muted-note">واجهة مبسطة خالية من التعقيدات الوزارية، تحفظ سجل الوردية، المبيعات السريعة، والعهدة اليومية محلياً.</p>
      <div class="grid-4">
        <div>
          <label>العملية السريعة</label>
          <select id="liteType">
            <option value="بيع نقدي">بيع نقدي</option>
            <option value="بيع مؤجل / دين">بيع مؤجل / دين</option>
            <option value="مصروف يومي">مصروف يومي</option>
            <option value="تسليم عهدة">تسليم عهدة</option>
          </select>
        </div>
        <div>
          <label>الوصف</label>
          <input id="liteNote" placeholder="مثال: مبيعات صباحية" />
        </div>
        <div>
          <label>المبلغ</label>
          <input id="liteAmount" type="number" step="0.01" placeholder="0.00" />
        </div>
        <div style="display:flex;align-items:end">
          <button class="btn-gold" onclick="addLiteEntry()">تسجيل</button>
        </div>
      </div>
      <div id="liteList" class="list"></div>
    </section>

    <!-- 10. الجاهزية للمرحلة السرية -->
    <section id="tab-readiness" class="card-3d hidden">
      <h2 class="section-title">عقد الربط الجاهز للمرحلة السرية (Contract — بلا مفاتيح)</h2>
      <p class="muted-note">هذا الملف جاهز لتلقي استجابة الخادم لاحقاً بنفس الشكل التالي، بدون وضع أي مفاتيح API أو أسرار داخل <code>index.html</code>.</p>
      <div class="code-box" id="contractPreview"></div>
    </section>
  </div>

  <script>
    const STORAGE_KEY = "unified_platform_pre_secrets_complete_v1";

    const FEATURE_CATALOG = [
      { key: "txn_create", label: "إنشاء معاملة / فاتورة" },
      { key: "data_export", label: "تصدير / طباعة البيانات" },
      { key: "high_approve", label: "اعتماد مالي مرتفع" },
      { key: "messaging_send", label: "إرسال مراسلة هرمية" },
      { key: "audit_read", label: "الاطلاع على سجل الرقابة" },
      { key: "cloud_sync", label: "الربط السحابي (يُفعّل بالمرحلة السرية)" }
    ];

    function defaultState() {
      return {
        scope: "state",
        units: [
          { id: 1, name: "الإدارة المركزية", level: "دولة / مرجعية عليا", parentId: null },
          { id: 2, name: "وزارة المالية", level: "وزارة / هيئة", parentId: 1 },
          { id: 3, name: "مديرية دمشق", level: "محافظة / مديرية", parentId: 2 },
          { id: 4, name: "متجر تجريبي (عامل واحد)", level: "متجر فردي (عامل واحد)", parentId: null }
        ],
        collapsed: {},
        users: [
          { id: 101, name: "مرجعية النظام", role: "مالك / مرجعية", unitId: 1 },
          { id: 102, name: "مراقب مستقل", role: "مراقب مستقل", unitId: 2 },
          { id: 103, name: "عامل متجر", role: "موظف / عامل", unitId: 4 }
        ],
        entitlements: {
          101: { txn_create: true, data_export: true, high_approve: true, messaging_send: true, audit_read: true, cloud_sync: false },
          102: { txn_create: false, data_export: false, high_approve: false, messaging_send: true, audit_read: true, cloud_sync: false },
          103: { txn_create: true, data_export: false, high_approve: false, messaging_send: true, audit_read: false, cloud_sync: false }
        },
        operations: [
          { id: 201, type: "مهمة / تعميم", title: "مراجعة الهيكل التنظيمي للوحدات", amount: 0, status: "قيد المراجعة", date: new Date().toLocaleDateString("ar-EG") }
        ],
        messages: [
          { id: 301, channel: "تعميم مديرية / فرع", unitId: 3, subject: "تهيئة المرحلة غير السرية", body: "تم تجهيز الشجرة والواجهات المحلية قبل ربط الصلاحيات السحابية.", time: new Date().toLocaleString("ar-EG") }
        ],
        liteEntries: [],
        auditLogs: [
          { id: 401, category: "hierarchy", action: "تهيئة الهيكل الكامل غير السري (بدون مفاتيح)", time: new Date().toLocaleString("ar-EG") }
        ]
      };
    }

    let state = JSON.parse(localStorage.getItem(STORAGE_KEY) || "null") || defaultState();

    function pushAudit(category, action) {
      state.auditLogs.unshift({
        id: Date.now() + Math.floor(Math.random() * 1000),
        category,
        action,
        time: new Date().toLocaleString("ar-EG")
      });
      state.auditLogs = state.auditLogs.slice(0, 200);
    }

    function save() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      renderAll();
    }

    function switchTab(id, btn) {
      document.querySelectorAll("section").forEach(s => s.classList.add("hidden"));
      document.getElementById("tab-" + id).classList.remove("hidden");
      document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
      btn.classList.add("active");
    }

    function updateScope() {
      state.scope = document.getElementById("scopeSelect").value;
      pushAudit("hierarchy", `تبديل نطاق المعاينة إلى: ${state.scope}`);
      save();
    }

    // الشجرة والوحدات
    function addUnit() {
      const name = document.getElementById("unitName").value.trim();
      const level = document.getElementById("unitLevel").value;
      const parentRaw = document.getElementById("unitParent").value;
      const parentId = parentRaw === "" ? null : Number(parentRaw);
      if (!name) return;
      state.units.push({ id: Date.now(), name, level, parentId });
      document.getElementById("unitName").value = "";
      pushAudit("hierarchy", `إضافة وحدة جديدة: ${name} (${level})`);
      save();
    }

    function toggleCollapse(id) {
      state.collapsed = state.collapsed || {};
      state.collapsed[id] = !state.collapsed[id];
      save();
    }

    function deleteUnit(id) {
      const target = state.units.find(u => u.id === id);
      if (!target) return;
      state.units = state.units
        .filter(u => u.id !== id)
        .map(u => u.parentId === id ? { ...u, parentId: target.parentId ?? null } : u);
      state.users = state.users.map(u => u.unitId === id ? { ...u, unitId: null } : u);
      pushAudit("hierarchy", `حذف وحدة: ${target.name} (تم رفع أبنائها للأب الأعلى)`);
      save();
    }

    function buildTreeHtml(parentId = null) {
      const children = state.units.filter(u => (u.parentId ?? null) === parentId);
      if (!children.length) return "";
      return children.map(node => {
        const subChildren = state.units.filter(u => (u.parentId ?? null) === node.id);
        const isCollapsed = !!(state.collapsed && state.collapsed[node.id]);
        const toggleBtn = subChildren.length
          ? `<button type="button" class="tree-toggle" onclick="toggleCollapse(${node.id})">${isCollapsed ? "+" : "−"}</button>`
          : `<span style="width:36px;display:inline-block;text-align:center;color:var(--muted)">•</span>`;
        const countBadge = subChildren.length ? `<span class="pill">${subChildren.length} فرع</span>` : "";
        return `
          <div class="tree-node">
            <div class="tree-row">
              <div class="tree-info">
                ${toggleBtn}
                <div>
                  <strong>${node.name}</strong> ${countBadge}
                  <div style="color:var(--muted);font-size:0.84rem">${node.level}</div>
                </div>
              </div>
              <button type="button" class="btn-danger btn-sm" onclick="deleteUnit(${node.id})">حذف</button>
            </div>
            ${subChildren.length && !isCollapsed ? `<div class="tree-children">${buildTreeHtml(node.id)}</div>` : ""}
          </div>
        `;
      }).join("");
    }

    // المستخدمون
    function addUser() {
      const name = document.getElementById("userName").value.trim();
      const role = document.getElementById("userRole").value;
      const unitRaw = document.getElementById("userUnit").value;
      const unitId = unitRaw === "" ? null : Number(unitRaw);
      if (!name) return;
      const id = Date.now();
      state.users.push({ id, name, role, unitId });
      state.entitlements[id] = { txn_create: true, data_export: false, high_approve: false, messaging_send: true, audit_read: false, cloud_sync: false };
      document.getElementById("userName").value = "";
      pushAudit("users", `إضافة مستخدم: ${name} (${role})`);
      save();
    }

    function deleteUser(id) {
      const target = state.users.find(u => u.id === id);
      if (!target) return;
      state.users = state.users.filter(u => u.id !== id);
      delete state.entitlements[id];
      pushAudit("users", `حذف مستخدم: ${target.name}`);
      save();
    }

    // الصلاحيات الفردية
    function toggleEntitlement(userId, key) {
      state.entitlements[userId] = state.entitlements[userId] || {};
      state.entitlements[userId][key] = !state.entitlements[userId][key];
      const u = state.users.find(x => x.id === Number(userId));
      pushAudit("flags", `تعديل ميزة (${key}) للمستخدم ${u ? u.name : userId} إلى ${state.entitlements[userId][key] ? "مفعّل" : "معطّل"}`);
      save();
    }

    // العمليات والفواتير
    function addOperation() {
      const type = document.getElementById("opType").value;
      const title = document.getElementById("opTitle").value.trim();
      const amount = Number(document.getElementById("opAmount").value || 0);
      if (!title) return;
      state.operations.unshift({
        id: Date.now(), type, title, amount,
        status: "قيد المراجعة",
        date: new Date().toLocaleDateString("ar-EG")
      });
      document.getElementById("opTitle").value = "";
      document.getElementById("opAmount").value = "";
      pushAudit("ops", `إضافة سجل (${type}): ${title}`);
      save();
    }

    function approveOp(id) {
      const op = state.operations.find(o => o.id === id);
      if (!op) return;
      op.status = op.status === "معتمد (محلي)" ? "قيد المراجعة" : "معتمد (محلي)";
      pushAudit("ops", `تغيير حالة السجل "${op.title}" إلى ${op.status}`);
      save();
    }

    function deleteOp(id) {
      const op = state.operations.find(o => o.id === id);
      if (!op) return;
      state.operations = state.operations.filter(o => o.id !== id);
      pushAudit("ops", `حذف سجل تشغيلي محلي: ${op.title}`);
      save();
    }

    // المراسلة الهرمية
    function sendLocalMessage() {
      const channel = document.getElementById("msgChannel").value;
      const unitRaw = document.getElementById("msgUnit").value;
      const unitId = unitRaw === "" ? null : Number(unitRaw);
      const subject = document.getElementById("msgSubject").value.trim();
      const body = document.getElementById("msgBody").value.trim();
      if (!subject || !body) return;
      state.messages.unshift({
        id: Date.now(), channel, unitId, subject, body,
        time: new Date().toLocaleString("ar-EG")
      });
      document.getElementById("msgSubject").value = "";
      document.getElementById("msgBody").value = "";
      pushAudit("messaging", `إرسال رسالة محلية (${channel}): ${subject}`);
      save();
    }

    // وضع التاجر الفردي
    function addLiteEntry() {
      const type = document.getElementById("liteType").value;
      const note = document.getElementById("liteNote").value.trim() || "—";
      const amount = Number(document.getElementById("liteAmount").value || 0);
      state.liteEntries.unshift({
        id: Date.now(), type, note, amount,
        time: new Date().toLocaleTimeString("ar-EG")
      });
      document.getElementById("liteNote").value = "";
      document.getElementById("liteAmount").value = "";
      pushAudit("ops", `تسجيل حركة تاجر فردي (${type}): ${amount}`);
      save();
    }

    // تصدير واستيراد
    function exportJSON() {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: "application/json" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "unified-platform-pre-secrets-complete.json";
      a.click();
      URL.revokeObjectURL(url);
    }

    function importJSON(ev) {
      const file = ev.target.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const parsed = JSON.parse(String(reader.result || ""));
          if (parsed && Array.isArray(parsed.units) && Array.isArray(parsed.users)) {
            state = { ...defaultState(), ...parsed };
            pushAudit("hierarchy", "استيراد نسخة احتياطية JSON بنجاح");
            save();
          }
        } catch {
          alert("ملف JSON غير صالح.");
        }
      };
      reader.readAsText(file);
    }

    function exportAuditCSV() {
      const rows = [["time", "category", "action"]];
      state.auditLogs.forEach(l => rows.push([`"${l.time}"`, `"${l.category}"`, `"${String(l.action).replace(/"/g, '""')}"`]));
      const csv = rows.map(r => r.join(",")).join("\n");
      const blob = new Blob(["\uFEFF" + csv], { type: "text/csv;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "audit-log-local.csv";
      a.click();
      URL.revokeObjectURL(url);
    }

    function resetDemoState() {
      if (!confirm("إعادة ضبط البيانات التجريبية المحلية؟")) return;
      state = defaultState();
      save();
    }

    function renderEntitlements() {
      const sel = document.getElementById("entitlementUserSelect");
      const uid = Number(sel.value);
      const flags = state.entitlements[uid] || {};
      document.getElementById("entitlementsGrid").innerHTML = FEATURE_CATALOG.map(f => {
        const on = !!flags[f.key];
        return `
          <div class="list-item ${on ? "flag-on" : "flag-off"}">
            <div>
              <strong>${f.label}</strong>
              <div style="color:var(--muted);font-size:0.8rem"><code>${f.key}</code></div>
            </div>
            <input type="checkbox" style="width:24px;min-height:24px" ${on ? "checked" : ""} onchange="toggleEntitlement(${uid}, '${f.key}')" />
          </div>
        `;
      }).join("");
    }

    function renderAudit() {
      const filter = document.getElementById("auditFilter").value;
      const items = filter === "all" ? state.auditLogs : state.auditLogs.filter(l => l.category === filter);
      document.getElementById("auditTotal").textContent = state.auditLogs.length;
      document.getElementById("auditList").innerHTML = items.map(l => `
        <div class="list-item">
          <div>
            <span class="pill blue">${l.category}</span>
            <strong style="margin-right:8px">${l.action}</strong>
          </div>
          <small style="color:var(--muted)">${l.time}</small>
        </div>
      `).join("") || `<div class="muted-note">لا توجد أحداث ضمن هذا الفلتر.</div>`;
    }

    function renderAll() {
      const scopeMap = { state: "دولة / وزارة", enterprise: "شركة / مجموعة", solo: "تاجر بعامل واحد" };
      document.getElementById("scopeSelect").value = state.scope;
      document.getElementById("statScope").textContent = scopeMap[state.scope] || state.scope;
      document.getElementById("statUnits").textContent = state.units.length;
      document.getElementById("statUsers").textContent = state.users.length;
      document.getElementById("statLogs").textContent = state.auditLogs.length;

      // قوائم الوحدات
      const fillUnits = (elId, emptyLabel) => {
        const el = document.getElementById(elId);
        const prev = el.value;
        el.innerHTML = `<option value="">${emptyLabel}</option>` +
          state.units.map(u => `<option value="${u.id}">${u.name} (${u.level})</option>`).join("");
        if (state.units.some(u => String(u.id) === prev)) el.value = prev;
      };
      fillUnits("unitParent", "— جذر رئيسي (بدون أب) —");
      fillUnits("userUnit", "— غير مرتبط بوحدة —");
      fillUnits("msgUnit", "— كل الوحدات (بث عام محلي) —");

      // الشجرة
      document.getElementById("unitsTree").innerHTML = buildTreeHtml(null) || `<div class="muted-note">لا توجد وحدات مضافة بعد.</div>`;

      // المستخدمون
      const unitById = Object.fromEntries(state.units.map(u => [u.id, u.name]));
      document.getElementById("usersList").innerHTML = state.users.map(u => `
        <div class="list-item">
          <div>
            <strong>${u.name}</strong>
            <div style="color:var(--muted);font-size:0.84rem">${u.role} • ${u.unitId ? (unitById[u.unitId] || "وحدة محذوفة") : "بدون وحدة"}</div>
          </div>
          <button type="button" class="btn-danger btn-sm" onclick="deleteUser(${u.id})">حذف</button>
        </div>
      `).join("");

      // قائمة المستخدمين في شاشة الصلاحيات
      const entSel = document.getElementById("entitlementUserSelect");
      const prevEnt = entSel.value;
      entSel.innerHTML = state.users.map(u => `<option value="${u.id}">${u.name} (${u.role})</option>`).join("");
      if (state.users.some(u => String(u.id) === prevEnt)) entSel.value = prevEnt;
      renderEntitlements();

      // العمليات والفواتير
      document.getElementById("opsTableBody").innerHTML = state.operations.map(o => `
        <tr>
          <td><span class="pill">${o.type}</span></td>
          <td>${o.title}</td>
          <td>${Number(o.amount || 0).toFixed(2)}</td>
          <td><span class="pill ${o.status.includes("معتمد") ? "green" : "blue"}">${o.status}</span></td>
          <td>${o.date}</td>
          <td style="display:flex;gap:6px">
            <button type="button" class="btn-ghost btn-sm" onclick="approveOp(${o.id})">اعتماد/عكس</button>
            <button type="button" class="btn-danger btn-sm" onclick="deleteOp(${o.id})">حذف</button>
          </td>
        </tr>
      `).join("");

      // المراسلة
      document.getElementById("messagesList").innerHTML = state.messages.map(m => `
        <div class="list-item" style="display:block">
          <div style="display:flex;justify-content:space-between;flex-wrap:wrap;gap:6px">
            <div><span class="pill">${m.channel}</span> <strong style="margin-right:6px">${m.subject}</strong></div>
            <small style="color:var(--muted)">${m.time}</small>
          </div>
          <div style="color:var(--muted);font-size:0.9rem;margin-top:6px">${m.body}</div>
          <div style="font-size:0.8rem;color:var(--sky);margin-top:4px">النطاق: ${m.unitId ? (unitById[m.unitId] || "وحدة محذوفة") : "بث عام محلي"}</div>
        </div>
      `).join("");

      // الرقابة
      renderAudit();

      // التقارير
      const approvedOps = state.operations.filter(o => o.status.includes("معتمد")).length;
      const totalOpsValue = state.operations.reduce((s, o) => s + Number(o.amount || 0), 0);
      const totalLite = state.liteEntries.reduce((s, e) => s + Number(e.amount || 0), 0);
      document.getElementById("reportsCards").innerHTML = `
        <div class="stat"><small>السجلات المعتمدة</small><strong>${approvedOps} / ${state.operations.length}</strong></div>
        <div class="stat"><small>إجمالي قيم العمليات</small><strong>${totalOpsValue.toFixed(2)}</strong></div>
        <div class="stat"><small>الرسائل والتعاميم</small><strong>${state.messages.length}</strong></div>
        <div class="stat"><small>حركات التاجر الفردي</small><strong>${totalLite.toFixed(2)}</strong></div>
      `;

      // التاجر الفردي
      document.getElementById("liteList").innerHTML = state.liteEntries.map(e => `
        <div class="list-item">
          <div><span class="pill">${e.type}</span> <strong style="margin-right:6px">${e.note}</strong></div>
          <div><strong>${Number(e.amount || 0).toFixed(2)}</strong> <small style="color:var(--muted)">${e.time}</small></div>
        </div>
      `).join("") || `<div class="muted-note">لا توجد حركات مسجلة في وضع التاجر الفردي بعد.</div>`;

      // عقد الربط للمرحلة السرية
      const contract = {
        phase: "pre-secrets-complete",
        secretsIncluded: false,
        authProvider: "deferred_to_secret_phase",
        expectedServerResponse: {
          userId: "u_xxx",
          role: "owner | auditor | manager | worker",
          unitId: "unit_xxx",
          flags: Object.fromEntries(FEATURE_CATALOG.map(f => [f.key, false])),
          expiresAt: "ISO-8601"
        },
        totals: {
          units: state.units.length,
          users: state.users.length,
          operations: state.operations.length,
          messages: state.messages.length
        }
      };
      document.getElementById("contractPreview").textContent = JSON.stringify(contract, null, 2);
    }

    renderAll();
  </script>
</body>
</html>

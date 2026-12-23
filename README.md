<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>المنصة المؤسسية الهرمية — المرحلة الأولى الكاملة (الأدوار والصلاحيات قابلة للزيادة والحذف)</title>
  <style>
    :root {
      --bg: #0b132b; --surface: #131f3d; --surface-2: #1c2d54; --border: #2c4170;
      --gold: #d4af37; --gold-hover: #e5c358; --text: #f5f7fa; --muted: #a9b6d1;
      --danger: #c0392b; --warn: #b9770e; --ok: #27ae60; --radius: 12px;
    }
    * { box-sizing: border-box; }
    body { margin: 0; font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif; background: var(--bg); color: var(--text); line-height: 1.5; }
    header { background: var(--surface); border-bottom: 2px solid var(--gold); padding: 14px 18px; display: flex; flex-wrap: wrap; gap: 10px; align-items: center; justify-content: space-between; }
    .brand h1 { margin: 0; font-size: 20px; color: var(--gold); }
    .brand p { margin: 2px 0 0; font-size: 12px; color: var(--muted); }
    .header-actions { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
    .container { max-width: 1360px; margin: 18px auto; padding: 0 14px 50px; }
    .notice { background: rgba(212,175,55,0.12); border: 1px solid var(--gold); border-radius: var(--radius); padding: 10px 14px; margin-bottom: 14px; font-size: 13px; color: #f8e9b5; }
    .tabs { display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 14px; }
    .tab-btn { height: 42px; padding: 0 12px; border-radius: 10px; border: 1px solid var(--border); background: var(--surface); color: var(--text); font-size: 13px; font-weight: 600; cursor: pointer; }
    .tab-btn.active { background: var(--gold); color: #0b132b; border-color: var(--gold); }
    .panel { display: none; background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 16px; }
    .panel.active { display: block; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 12px; }
    label { display: block; font-size: 13px; color: var(--muted); margin-bottom: 5px; }
    input, select, textarea { width: 100%; min-height: 52px; padding: 10px 12px; border-radius: 10px; border: 1px solid var(--border); background: var(--bg); color: var(--text); font-size: 17px; font-family: inherit; }
    textarea { min-height: 82px; resize: vertical; }
    button.btn { height: 44px; padding: 0 16px; border-radius: 10px; border: none; background: var(--gold); color: #0b132b; font-size: 14px; font-weight: 700; cursor: pointer; }
    button.btn:hover { background: var(--gold-hover); }
    button.btn-ghost { height: 38px; padding: 0 10px; border-radius: 8px; border: 1px solid var(--border); background: transparent; color: var(--text); font-size: 13px; cursor: pointer; }
    button.btn-danger { height: 34px; padding: 0 10px; border-radius: 8px; border: none; background: var(--danger); color: #fff; font-size: 12px; cursor: pointer; }
    button.btn-warn { height: 34px; padding: 0 10px; border-radius: 8px; border: none; background: var(--warn); color: #fff; font-size: 12px; cursor: pointer; }
    button.btn-ok { height: 34px; padding: 0 10px; border-radius: 8px; border: none; background: var(--ok); color: #fff; font-size: 12px; cursor: pointer; }
    .btn-sm { height: 34px; padding: 0 10px; border-radius: 8px; border: 1px solid var(--border); background: var(--surface-2); color: var(--text); font-size: 12px; cursor: pointer; }
    .tree-box { margin-top: 14px; padding: 12px; background: var(--bg); border: 1px solid var(--border); border-radius: 10px; overflow-x: auto; }
    .tree-node { margin: 8px 0; padding: 10px; background: var(--surface-2); border: 1px solid var(--border); border-right: 4px solid var(--gold); border-radius: 10px; }
    .tree-row { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; justify-content: space-between; }
    .node-info { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
    .badge { padding: 3px 8px; border-radius: 999px; font-size: 11px; background: rgba(212,175,55,0.18); color: var(--gold); border: 1px solid rgba(212,175,55,0.4); }
    .badge-sub { padding: 2px 7px; border-radius: 999px; font-size: 11px; background: rgba(169,182,209,0.14); color: var(--muted); border: 1px solid var(--border); }
    .dept-list { margin-top: 8px; padding: 8px; background: rgba(11,19,43,0.55); border: 1px dashed var(--border); border-radius: 8px; display: flex; flex-wrap: wrap; gap: 6px; }
    .dept-chip { display: inline-flex; align-items: center; gap: 6px; padding: 3px 9px; background: var(--surface); border: 1px solid var(--border); border-radius: 999px; font-size: 12px; }
    .dept-chip button { background: none; border: none; color: #ff8b80; cursor: pointer; font-weight: bold; }
    .children { margin-right: 20px; padding-right: 12px; border-right: 1px dashed var(--border); }
    table { width: 100%; border-collapse: collapse; margin-top: 12px; }
    th, td { border: 1px solid var(--border); padding: 9px; text-align: right; font-size: 13px; white-space: nowrap; }
    th { background: var(--surface-2); color: var(--gold); }
    .th-del { background: none; border: none; color: #ff8b80; cursor: pointer; font-weight: bold; margin-right: 4px; }
    .switch-row { display: flex; align-items: center; justify-content: space-between; gap: 10px; padding: 10px 12px; background: var(--bg); border: 1px solid var(--border); border-radius: 10px; margin-bottom: 8px; }
    .switch-row input[type="checkbox"] { width: 22px; min-height: 22px; height: 22px; cursor: pointer; }
    .item-card { padding: 12px; background: var(--bg); border: 1px solid var(--border); border-radius: 10px; margin-bottom: 10px; font-size: 14px; }
    .muted { color: var(--muted); font-size: 12px; }
    .row-actions { display: flex; flex-wrap: wrap; gap: 6px; align-items: center; }
    .sig { font-family: monospace; font-size: 12px; color: var(--gold); background: rgba(212,175,55,0.1); padding: 2px 6px; border-radius: 6px; }
    .overlay { position: fixed; inset: 0; background: rgba(6,11,26,0.96); z-index: 9999; display: none; align-items: center; justify-content: center; padding: 20px; }
    .overlay.show { display: flex; }
    .lock-card { width: 100%; max-width: 380px; background: var(--surface); border: 2px solid var(--gold); border-radius: 16px; padding: 22px; text-align: center; }
    footer { text-align: center; padding: 16px; font-size: 12px; color: var(--muted); border-top: 1px solid var(--border); margin-top: 24px; }
  </style>
</head>
<body>

  <!-- قفل PIN -->
  <div id="lockOverlay" class="overlay show">
    <div class="lock-card">
      <h2 style="margin:0 0 6px;color:var(--gold);">قفل الأمان المحلي</h2>
      <p class="muted">أدخل رمز PIN للدخول (الافتراضي: 1234)</p>
      <input id="pinInput" type="password" inputmode="numeric" placeholder="••••" style="text-align:center;font-size:22px;letter-spacing:6px;margin:12px 0;" />
      <div style="display:flex;gap:8px;justify-content:center;">
        <button class="btn" onclick="unlockApp()">دخول</button>
        <button class="btn-ghost" onclick="openCamouflage()">تمويه</button>
      </div>
      <p id="pinError" style="color:#ff8b80;font-size:13px;margin-top:8px;"></p>
    </div>
  </div>

  <!-- شاشة التمويه -->
  <div id="camoOverlay" class="overlay">
    <div class="lock-card">
      <h3 style="margin:0 0 10px;color:#fff;" ondblclick="closeCamouflage()">حاسبة بسيطة</h3>
      <input id="camoExpr" type="text" placeholder="مثال: 1500*2" style="margin-bottom:10px;text-align:left;" />
      <button class="btn" style="width:100%;" onclick="calcCamo()">احسب</button>
      <div id="camoRes" style="margin-top:12px;font-size:20px;color:var(--gold);">0</div>
      <p class="muted" style="margin-top:16px;">اضغط مرتين على عنوان «حاسبة بسيطة» للعودة</p>
    </div>
  </div>

  <header>
    <div class="brand">
      <h1 id="t_title">المنصة المؤسسية الهرمية</h1>
      <p id="t_sub">المرحلة الأولى الكاملة — كل شيء والأدوار والصلاحيات قابلة للزيادة والحذف</p>
    </div>
    <div class="header-actions">
      <select id="langSelect" style="min-height:38px;height:38px;font-size:13px;width:auto;" onchange="setLang(this.value)">
        <option value="ar">العربية</option>
        <option value="en">English</option>
        <option value="tr">Türkçe</option>
      </select>
      <button class="btn-ghost" onclick="openCamouflage()" id="t_camo">تمويه</button>
      <button class="btn-ghost" onclick="lockApp()" id="t_lock">قفل</button>
      <button class="btn-ghost" onclick="exportJSON()" id="t_export">تصدير JSON</button>
      <label class="btn-ghost" style="display:inline-flex;align-items:center;margin:0;cursor:pointer;">
        <span id="t_import">استيراد JSON</span>
        <input type="file" accept=".json" style="display:none;" onchange="importJSON(event)" />
      </label>
      <button class="btn-danger" style="height:38px;" onclick="resetAll()">إعادة ضبط</button>
    </div>
  </header>

  <div class="container">
    <div class="notice">
      <strong>ملاحظة أمان:</strong> هذه المرحلة للمعاينة والتصميم المحلي فقط ولا تحتوي على أي مفاتيح سرية. تنتقل الصلاحيات النهائية والتوقيعات الحقيقية إلى خادم Firebase/Supabase في المرحلة الثانية.
    </div>

    <div class="tabs">
      <button class="tab-btn active" onclick="openTab('tree', this)">1. الشجرة والأقسام</button>
      <button class="tab-btn" onclick="openTab('roles', this)">2. الأدوار والصلاحيات</button>
      <button class="tab-btn" onclick="openTab('features', this)">3. مفاتيح الميزات</button>
      <button class="tab-btn" onclick="openTab('geo', this)">4. GPS والبصمة والكاميرا</button>
      <button class="tab-btn" onclick="openTab('reports', this)">5. الدوام والتوقيع والإهمال</button>
      <button class="tab-btn" onclick="openTab('messages', this)">6. المراسلة والشكاوى</button>
      <button class="tab-btn" onclick="openTab('finance', this)">7. العملات وأسعار الصرف</button>
      <button class="tab-btn" onclick="openTab('settings', this)">8. PIN وتخصيص الأعمدة</button>
      <button class="tab-btn" onclick="openTab('trash', this)">9. السلة والاستعادة</button>
      <button class="tab-btn" onclick="openTab('audit', this)">10. سجل التدقيق</button>
    </div>

    <!-- 1. الشجرة -->
    <section id="tab-tree" class="panel active">
      <div class="row-actions" style="margin-bottom:12px;">
        <span class="muted">قوالب:</span>
        <button class="btn-sm" onclick="loadTemplate('merchant')">تاجر فردي</button>
        <button class="btn-sm" onclick="loadTemplate('state')">دولة / مؤسسة كاملة</button>
        <button class="btn-sm" onclick="setAllCollapsed(false)">توسيع الكل</button>
        <button class="btn-sm" onclick="setAllCollapsed(true)">طي الكل</button>
      </div>
      <div class="grid">
        <div><label>اسم الوحدة</label><input id="nodeName" type="text" placeholder="مثال: محافظة، مديرية، فرع، محل" /></div>
        <div>
          <label>النوع / الرتبة</label>
          <select id="nodeType">
            <option value="دولة / رئاسة">دولة / رئاسة</option>
            <option value="وزارة / هيئة عليا">وزارة / هيئة عليا</option>
            <option value="محافظة / قطاع">محافظة / قطاع</option>
            <option value="مديرية / مؤسسة">مديرية / مؤسسة</option>
            <option value="فرع / محل">فرع / محل</option>
            <option value="موظف / عامل">موظف / عامل</option>
          </select>
        </div>
        <div><label>يتبع لـ (الأب)</label><select id="nodeParent"></select></div>
      </div>
      <div style="margin-top:10px;"><button class="btn" onclick="addNode()">+ إضافة وحدة</button></div>
      <div class="tree-box" id="treeContainer"></div>
    </section>

    <!-- 2. الأدوار والصلاحيات -->
    <section id="tab-roles" class="panel">
      <p class="muted">كل طبقة تضبط صلاحياتها الطبقة التي تعلوها. يمكنك إضافة أو حذف أي دور، وأي عمود صلاحية.</p>
      <div class="grid" style="margin-bottom:10px;">
        <div><label>اسم الدور الجديد</label><input id="newRoleName" type="text" placeholder="مثال: مفتش إقليمي" /></div>
        <div><label>تضبطه طبقة</label><input id="newRoleParent" type="text" placeholder="مثال: مدير عام" /></div>
        <div><label>اسم عمود صلاحية جديد</label><input id="newPermLabel" type="text" placeholder="مثال: اعتماد الفواتير" /></div>
      </div>
      <div class="row-actions" style="margin-bottom:10px;">
        <button class="btn" onclick="addRole()">+ إضافة دور</button>
        <button class="btn-sm" onclick="addPermissionDef()">+ إضافة عمود صلاحية</button>
      </div>
      <div style="overflow-x:auto;">
        <table>
          <thead id="rolesHead"></thead>
          <tbody id="rolesBody"></tbody>
        </table>
      </div>
    </section>

    <!-- 3. مفاتيح الميزات -->
    <section id="tab-features" class="panel">
      <div class="grid" style="margin-bottom:12px;">
        <div><label>اختر الوحدة</label><select id="featureNodeSelect" onchange="renderFeatures()"></select></div>
        <div><label>إضافة ميزة مخصصة جديدة</label><input id="newFeatureLabel" type="text" placeholder="مثال: جرد يومي بالكاميرا" /></div>
      </div>
      <div class="row-actions" style="margin-bottom:12px;">
        <button class="btn" onclick="addCustomFeature()">+ إضافة ميزة للوحدة</button>
      </div>
      <div id="featuresList"></div>
    </section>

    <!-- 4. GPS -->
    <section id="tab-geo" class="panel">
      <div class="grid" style="margin-bottom:12px;">
        <div><label>الوحدة</label><select id="geoNodeSelect" onchange="loadGeoForm()"></select></div>
        <div><label>خط العرض</label><input id="geoLat" type="text" placeholder="33.5138" /></div>
        <div><label>خط الطول</label><input id="geoLng" type="text" placeholder="36.2765" /></div>
        <div><label>نصف القطر (متر)</label><input id="geoRadius" type="number" placeholder="100" /></div>
      </div>
      <div class="row-actions" style="margin-bottom:12px;">
        <button class="btn" onclick="saveGeo()">حفظ GPS</button>
        <button class="btn-ghost" onclick="fillCurrentGPS()">التقاط موقعي الحالي</button>
      </div>
      <div class="item-card">
        <div class="grid" style="margin-bottom:10px;">
          <div><label>إضافة قاعدة تحقق مخصصة (GPS / بصمة / كاميرا)</label><input id="newGeoRuleLabel" type="text" placeholder="مثال: مطابقة رمز الجهاز" /></div>
        </div>
        <button class="btn-sm" onclick="addGeoRule()" style="margin-bottom:10px;">+ إضافة قاعدة</button>
        <div id="geoFlags"></div>
      </div>
    </section>

    <!-- 5. التقارير والتوقيع -->
    <section id="tab-reports" class="panel">
      <div class="grid">
        <div><label>الوحدة</label><select id="repNode"></select></div>
        <div>
          <label>نوع التقرير</label>
          <select id="repType">
            <option value="تقرير دوام تلقائي">تقرير دوام تلقائي</option>
            <option value="إهمال عمل / تأخير">إهمال عمل / تأخير</option>
            <option value="تصحيح خطأ حضور">تصحيح خطأ حضور</option>
            <option value="تنبيه تلاعب">تنبيه تلاعب</option>
          </select>
        </div>
        <div><label>المسؤول / الموظف</label><input id="repActor" type="text" placeholder="الاسم أو الرمز" /></div>
      </div>
      <div style="margin-top:10px;"><label>التفاصيل</label><textarea id="repNote"></textarea></div>
      <div style="margin-top:10px;"><button class="btn" onclick="addReport()">اعتماد وإصدار توقيع مختوم</button></div>
      <div style="margin-top:14px;" id="reportsList"></div>
    </section>

    <!-- 6. المراسلة والشكاوى -->
    <section id="tab-messages" class="panel">
      <div class="grid">
        <div><label>الجهة المستهدفة</label><select id="msgTarget"></select></div>
        <div>
          <label>التصنيف</label>
          <select id="msgKind">
            <option value="إشعار إداري">إشعار إداري</option>
            <option value="شكوى">شكوى</option>
            <option value="تفتيش ورقابة">تفتيش ورقابة</option>
            <option value="طوارئ">طوارئ</option>
          </select>
        </div>
        <div>
          <label>الأولوية</label>
          <select id="msgPriority">
            <option value="عادي">عادي</option>
            <option value="مهم">مهم</option>
            <option value="عاجل">عاجل</option>
          </select>
        </div>
      </div>
      <div style="margin-top:10px;"><label>النص</label><textarea id="msgText"></textarea></div>
      <div style="margin-top:10px;" class="row-actions">
        <button class="btn" onclick="sendMessage()">إرسال</button>
        <select id="msgFilter" style="min-height:44px;height:44px;width:auto;" onchange="renderMessages()">
          <option value="الكل">عرض الكل</option>
          <option value="شكوى">الشكاوى فقط</option>
          <option value="تفتيش ورقابة">التفتيش فقط</option>
          <option value="طوارئ">الطوارئ فقط</option>
        </select>
      </div>
      <div style="margin-top:14px;" id="messagesList"></div>
    </section>

    <!-- 7. العملات وأسعار الصرف -->
    <section id="tab-finance" class="panel">
      <div class="grid">
        <div><label>رمز العملة</label><input id="curCode" type="text" placeholder="مثال: USD أو SYP أو EUR" /></div>
        <div><label>الاسم</label><input id="curName" type="text" placeholder="مثال: دولار أمريكي" /></div>
        <div><label>سعر الصرف مقابل العملة الأساسية</label><input id="curRate" type="number" step="any" placeholder="مثال: 11500" /></div>
        <div>
          <label>نوع السعر</label>
          <select id="curMode"><option value="عائم / يومي">عائم / يومي</option><option value="ثابت">ثابت</option></select>
        </div>
      </div>
      <div style="margin-top:10px;"><button class="btn" onclick="addCurrency()">+ إضافة / تحديث عملة</button></div>
      <div style="margin-top:14px;" id="currenciesList"></div>
    </section>

    <!-- 8. PIN وتخصيص الأعمدة -->
    <section id="tab-settings" class="panel">
      <div class="grid">
        <div class="item-card">
          <strong>تغيير رمز القفل المحلي (PIN)</strong>
          <label style="margin-top:8px;">الرمز الجديد</label>
          <input id="newPinInput" type="password" inputmode="numeric" placeholder="مثال: 5678" />
          <button class="btn" style="margin-top:8px;" onclick="saveNewPin()">حفظ الرمز</button>
        </div>
        <div class="item-card">
          <strong>تخصيص الأعمدة الظاهرة في بطاقات الشجرة</strong>
          <div id="customColsBox" style="margin-top:8px;"></div>
        </div>
      </div>
    </section>

    <!-- 9. السلة -->
    <section id="tab-trash" class="panel">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px;">
        <span class="muted">استعادة أي وحدة أو قسم أو دور أو صلاحية أو ميزة أو تقرير أو رسالة أو عملة أو سجل محذوف.</span>
        <button class="btn-danger" onclick="emptyTrash()">إفراغ السلة</button>
      </div>
      <div id="trashList"></div>
    </section>

    <!-- 10. التدقيق -->
    <section id="tab-audit" class="panel">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px;">
        <span class="muted">سجل الحركات المحلية (كل سجل قابل للحذف إلى السلة والاستعادة).</span>
        <button class="btn-sm" onclick="clearAudit()">نقل الكل للسلة</button>
      </div>
      <div id="auditList"></div>
    </section>
  </div>

  <footer>
    حقوق الفكرة والتصميم — أحمد شحاده الشلبي | المرحلة الأولى (نواة هيكلية محلية قابلة للتوسع)
  </footer>

  <script>
    const KEY = "hierarchical_platform_v5_all_crud_perms";
    const I18N = {
      ar: { dir: "rtl", title: "المنصة المؤسسية الهرمية", sub: "المرحلة الأولى الكاملة — كل شيء والأدوار والصلاحيات قابلة للزيادة والحذف", camo: "تمويه", lock: "قفل", exp: "تصدير JSON", imp: "استيراد JSON" },
      en: { dir: "ltr", title: "Hierarchical Enterprise Platform", sub: "Full Phase 1 — Add, Delete & Restore Everything Including Permissions", camo: "Camouflage", lock: "Lock", exp: "Export JSON", imp: "Import JSON" },
      tr: { dir: "ltr", title: "Hiyerarşik Kurumsal Platform", sub: "Tam Aşama 1 — Yetkiler Dahil Her Şeyi Ekle, Sil ve Geri Yükle", camo: "Gizle", lock: "Kilitle", exp: "JSON Dışa Aktar", imp: "JSON İçe Aktar" }
    };
    function defaultGeo() {
      return {
        lat: "", lng: "", radius: 100,
        rules: [
          { id: "requireGPS", label: "إلزام GPS عند الحضور", enabled: false },
          { id: "requireBiometric", label: "إلزام البصمة البيومترية", enabled: false },
          { id: "restrictCamera", label: "تقييد الكاميرا والتصوير", enabled: false }
        ]
      };
    }
    function defaultFeatures() {
      return [
        { id: "attendance", label: "الحضور والانصراف", enabled: true },
        { id: "gps", label: "الحضور بـ GPS", enabled: false },
        { id: "biometric", label: "البصمة البيومترية", enabled: false },
        { id: "camera", label: "تقييد الكاميرا والباركود", enabled: false },
        { id: "messaging", label: "المراسلة الهرمية المعزولة", enabled: true },
        { id: "complaints", label: "الشكاوى وفلترتها", enabled: true },
        { id: "inspection", label: "التفتيش والرقابة", enabled: true },
        { id: "tamperAlert", label: "تنبيهات التلاعب والإهمال", enabled: true },
        { id: "emergency", label: "قنوات الطوارئ", enabled: false },
        { id: "reports", label: "التقارير التلقائية", enabled: true }
      ];
    }
    function defaultPermDefs() {
      return [
        { key: "view", label: "عرض" },
        { key: "add", label: "إضافة" },
        { key: "edit", label: "تعديل" },
        { key: "del", label: "حذف" },
        { key: "restore", label: "استعادة" },
        { key: "delegate", label: "تفويض" },
        { key: "audit", label: "تدقيق" }
      ];
    }
    function defaultState() {
      return {
        pin: "1234", lang: "ar",
        cols: { showType: true, showSubCount: true, showDepts: true },
        permDefs: defaultPermDefs(),
        nodes: [
          { id: "n1", name: "الإدارة العليا / الدولة", type: "دولة / رئاسة", parentId: null, collapsed: false, departments: ["الرقابة العامة", "التخطيط"], features: defaultFeatures(), geo: defaultGeo() },
          { id: "n2", name: "المحافظة / القطاع الأول", type: "محافظة / قطاع", parentId: "n1", collapsed: false, departments: ["الشؤون الإدارية"], features: defaultFeatures(), geo: defaultGeo() },
          { id: "n3", name: "الفرع الرئيسي", type: "فرع / محل", parentId: "n2", collapsed: false, departments: ["المبيعات", "الصندوق"], features: defaultFeatures(), geo: defaultGeo() }
        ],
        roles: [
          { id: "r1", name: "مالك / إدارة عليا", controlledBy: "النظام الأساسي", perms: { view: true, add: true, edit: true, del: true, restore: true, delegate: true, audit: true } },
          { id: "r2", name: "مدير قطاع", controlledBy: "مالك / إدارة عليا", perms: { view: true, add: true, edit: true, del: true, restore: true, delegate: true, audit: true } },
          { id: "r3", name: "مدير فرع / محل", controlledBy: "مدير قطاع", perms: { view: true, add: true, edit: true, del: false, restore: false, delegate: true, audit: true } },
          { id: "r4", name: "موظف / عامل", controlledBy: "مدير فرع / محل", perms: { view: true, add: false, edit: false, del: false, restore: false, delegate: false, audit: false } }
        ],
        currencies: [
          { code: "USD", name: "دولار أمريكي", rate: 1, mode: "ثابت" },
          { code: "SYP", name: "ليرة سورية", rate: 11500, mode: "عائم / يومي" }
        ],
        reports: [], messages: [], trash: [],
        audit: [{ time: new Date().toLocaleString("ar"), text: "تهيئة النسخة الكاملة للمرحلة الأولى." }]
      };
    }

    let state = loadState();
    function loadState() {
      try {
        const raw = localStorage.getItem(KEY);
        if (!raw) return defaultState();
        const p = JSON.parse(raw);
        const base = defaultState();
        const merged = { ...base, ...p };
        if (!Array.isArray(merged.permDefs) || !merged.permDefs.length) merged.permDefs = defaultPermDefs();
        merged.roles = (merged.roles || []).map(r => {
          if (r.perms) return r;
          const perms = {};
          merged.permDefs.forEach(d => { perms[d.key] = Boolean(r[d.key]); });
          return { id: r.id || ("r"+Math.random()), name: r.name, controlledBy: r.controlledBy || "الإدارة العليا", perms };
        });
        return merged;
      } catch { return defaultState(); }
    }
    function saveState() { localStorage.setItem(KEY, JSON.stringify(state)); }
    function addLog(text) { state.audit.unshift({ id: "a"+Date.now()+"_"+Math.random().toString(36).slice(2,5), time: new Date().toLocaleString("ar"), text }); if (state.audit.length > 300) state.audit.pop(); }
    function escapeHtml(s) { return String(s || "").replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;").replace(/"/g,"&quot;"); }
    function makeSig(str) { let h=2166136261; for(let i=0;i<str.length;i++){h^=str.charCodeAt(i);h=Math.imul(h,16777619);} return "SIG-"+(h>>>0).toString(16).toUpperCase().padStart(8,"0"); }

    function unlockApp() {
      const val = document.getElementById("pinInput").value.trim();
      if (val === String(state.pin || "1234")) {
        document.getElementById("lockOverlay").classList.remove("show");
        document.getElementById("pinInput").value = ""; document.getElementById("pinError").textContent = "";
      } else { document.getElementById("pinError").textContent = "رمز PIN غير صحيح."; }
    }
    function lockApp() { document.getElementById("lockOverlay").classList.add("show"); }
    function openCamouflage() { document.getElementById("camoOverlay").classList.add("show"); }
    function closeCamouflage() { document.getElementById("camoOverlay").classList.remove("show"); }
    function calcCamo() {
      const expr = document.getElementById("camoExpr").value.replace(/[^0-9+\-*/(). ]/g, "");
      try { document.getElementById("camoRes").textContent = expr ? Function('"use strict";return (' + expr + ')')() : 0; } catch { document.getElementById("camoRes").textContent = "خطأ"; }
    }
    function saveNewPin() {
      const v = document.getElementById("newPinInput").value.trim();
      if (v.length < 4) return alert("استخدم 4 أرقام على الأقل.");
      state.pin = v; document.getElementById("newPinInput").value = "";
      addLog("تغيير رمز القفل المحلي PIN."); saveState(); alert("تم تحديث رمز PIN.");
    }

    function setLang(l) {
      state.lang = l; const t = I18N[l] || I18N.ar;
      document.documentElement.dir = t.dir; document.documentElement.lang = l;
      document.getElementById("t_title").textContent = t.title;
      document.getElementById("t_sub").textContent = t.sub;
      document.getElementById("t_camo").textContent = t.camo;
      document.getElementById("t_lock").textContent = t.lock;
      document.getElementById("t_export").textContent = t.exp;
      document.getElementById("t_import").textContent = t.imp;
      saveState();
    }

    function openTab(id, btn) {
      document.querySelectorAll(".panel").forEach(p => p.classList.remove("active"));
      document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
      document.getElementById("tab-" + id).classList.add("active"); btn.classList.add("active"); renderAll();
    }

    function collectDesc(rootId) {
      const ids = [], q = [rootId];
      while (q.length) { const c = q.shift(); state.nodes.forEach(n => { if (n.parentId === c) { ids.push(n.id); q.push(n.id); } }); }
      return ids;
    }

    function populateSelects() {
      const opts = state.nodes.map(n => `<option value="${n.id}">${escapeHtml(n.name)} (${escapeHtml(n.type)})</option>`).join("");
      ["nodeParent","featureNodeSelect","geoNodeSelect","repNode","msgTarget"].forEach(id => {
        const el = document.getElementById(id); if (!el) return;
        const prev = el.value;
        el.innerHTML = id === "nodeParent" ? `<option value="">— جذر رئيسي —</option>` + opts : opts;
        if (prev && (prev === "" || state.nodes.some(n => n.id === prev))) el.value = prev;
      });
    }

    function addNode() {
      const name = document.getElementById("nodeName").value.trim();
      const type = document.getElementById("nodeType").value;
      const parentId = document.getElementById("nodeParent").value || null;
      if (!name) return alert("اكتب اسم الوحدة.");
      state.nodes.push({ id: "n"+Date.now()+"_"+Math.random().toString(36).slice(2,5), name, type, parentId, collapsed: false, departments: [], features: defaultFeatures(), geo: defaultGeo() });
      document.getElementById("nodeName").value = ""; addLog(`إضافة وحدة "${name}".`); saveState(); renderAll();
    }
    function quickAddChild(pid) {
      const p = state.nodes.find(n => n.id === pid); if (!p) return;
      const name = prompt(`اسم وحدة فرعية تحت "${p.name}":`); if (!name || !name.trim()) return;
      p.collapsed = false;
      state.nodes.push({ id: "n"+Date.now()+"_"+Math.random().toString(36).slice(2,5), name: name.trim(), type: "فرع / محل", parentId: pid, collapsed: false, departments: [], features: defaultFeatures(), geo: defaultGeo() });
      addLog(`إضافة فرع "${name.trim()}" تحت "${p.name}".`); saveState(); renderAll();
    }
    function addDept(nid) {
      const n = state.nodes.find(x => x.id === nid); if (!n) return;
      const d = prompt(`اسم القسم داخل "${n.name}":`); if (!d || !d.trim()) return;
      if (!Array.isArray(n.departments)) n.departments = []; n.departments.push(d.trim());
      addLog(`إضافة قسم "${d.trim()}" في "${n.name}".`); saveState(); renderTree();
    }
    function delDept(nid, idx) {
      const n = state.nodes.find(x => x.id === nid); if (!n) return;
      const [rem] = n.departments.splice(idx, 1);
      state.trash.unshift({ kind: "department", time: new Date().toLocaleString("ar"), label: `قسم: ${rem} (${n.name})`, data: { nodeId: nid, deptName: rem } });
      addLog(`نقل قسم "${rem}" للسلة.`); saveState(); renderAll();
    }
    function renameNode(id) {
      const n = state.nodes.find(x => x.id === id); if (!n) return;
      const v = prompt("الاسم الجديد:", n.name); if (!v || !v.trim()) return;
      n.name = v.trim(); addLog(`تعديل اسم إلى "${n.name}".`); saveState(); renderAll();
    }
    function toggleCollapse(id) { const n = state.nodes.find(x => x.id === id); if (n) { n.collapsed = !n.collapsed; saveState(); renderTree(); } }
    function setAllCollapsed(c) { state.nodes.forEach(n => n.collapsed = c); saveState(); renderTree(); }
    function safeDeleteNode(id) {
      const n = state.nodes.find(x => x.id === id); if (!n) return;
      if (!confirm(`حذف "${n.name}" للسلة مع رفع أبنائه؟`)) return;
      state.nodes.forEach(x => { if (x.parentId === id) x.parentId = n.parentId; });
      state.nodes = state.nodes.filter(x => x.id !== id);
      state.trash.unshift({ kind: "node_bundle", time: new Date().toLocaleString("ar"), label: `وحدة: ${n.name}`, data: [JSON.parse(JSON.stringify(n))] });
      addLog(`نقل الوحدة "${n.name}" للسلة.`); saveState(); renderAll();
    }
    function deleteCascade(id) {
      const n = state.nodes.find(x => x.id === id); if (!n) return;
      const desc = collectDesc(id);
      if (!confirm(`نقل "${n.name}" مع ${desc.length} فرع تابع إلى السلة؟`)) return;
      const set = new Set([id, ...desc]);
      const bundle = state.nodes.filter(x => set.has(x.id)).map(x => JSON.parse(JSON.stringify(x)));
      state.nodes = state.nodes.filter(x => !set.has(x.id));
      state.trash.unshift({ kind: "node_bundle", time: new Date().toLocaleString("ar"), label: `فرع كامل: ${n.name} (${bundle.length})`, data: bundle });
      addLog(`نقل فرع كامل "${n.name}" للسلة.`); saveState(); renderAll();
    }
    function loadTemplate(m) {
      if (!confirm("استبدال الشجرة الحالية؟")) return;
      if (m === "merchant") {
        state.nodes = [
          { id: "m1", name: "المتجر الرئيسي", type: "فرع / محل", parentId: null, collapsed: false, departments: ["الصندوق"], features: defaultFeatures(), geo: defaultGeo() },
          { id: "m2", name: "العامل الأول", type: "موظف / عامل", parentId: "m1", collapsed: false, departments: [], features: defaultFeatures(), geo: defaultGeo() }
        ];
      } else { state.nodes = defaultState().nodes; }
      saveState(); renderAll();
    }

    function renderBranch(pid) {
      const kids = state.nodes.filter(n => (n.parentId || null) === pid);
      if (!kids.length) return "";
      const c = state.cols || { showType: true, showSubCount: true, showDepts: true };
      return kids.map(n => {
        const desc = collectDesc(n.id), direct = state.nodes.filter(x => x.parentId === n.id), depts = n.departments || [];
        return `<div class="tree-node">
          <div class="tree-row">
            <div class="node-info">
              ${direct.length ? `<button class="btn-sm" onclick="toggleCollapse('${n.id}')">${n.collapsed ? "+" : "−"}</button>` : `<span style="display:inline-block;width:28px;"></span>`}
              <strong>${escapeHtml(n.name)}</strong>
              ${c.showType ? `<span class="badge">${escapeHtml(n.type)}</span>` : ""}
              ${c.showSubCount && desc.length ? `<span class="badge-sub">${desc.length} فرع</span>` : ""}
            </div>
            <div class="row-actions">
              <button class="btn-sm" onclick="quickAddChild('${n.id}')">+ وحدة</button>
              <button class="btn-sm" onclick="addDept('${n.id}')">+ قسم</button>
              <button class="btn-sm" onclick="renameNode('${n.id}')">تعديل</button>
              <button class="btn-warn" onclick="safeDeleteNode('${n.id}')">حذف آمن</button>
              <button class="btn-danger" onclick="deleteCascade('${n.id}')">حذف كامل</button>
            </div>
          </div>
          ${c.showDepts && depts.length ? `<div class="dept-list">${depts.map((d,i)=>`<span class="dept-chip">${escapeHtml(d)} <button onclick="delDept('${n.id}',${i})">×</button></span>`).join("")}</div>` : ""}
          ${direct.length && !n.collapsed ? `<div class="children">${renderBranch(n.id)}</div>` : ""}
        </div>`;
      }).join("");
    }
    function renderTree() { document.getElementById("treeContainer").innerHTML = renderBranch(null) || `<p class="muted">لا توجد وحدات.</p>`; }

    function addRole() {
      const name = document.getElementById("newRoleName").value.trim();
      const controlledBy = document.getElementById("newRoleParent").value.trim() || "الإدارة العليا";
      if (!name) return alert("اكتب اسم الدور.");
      const perms = {};
      (state.permDefs || []).forEach(d => { perms[d.key] = false; });
      perms.view = true;
      state.roles.push({ id: "r"+Date.now(), name, controlledBy, perms });
      document.getElementById("newRoleName").value = ""; document.getElementById("newRoleParent").value = "";
      addLog(`إضافة دور "${name}".`); saveState(); renderRoles();
    }
    function addPermissionDef() {
      const label = document.getElementById("newPermLabel").value.trim();
      if (!label) return alert("اكتب اسم عمود الصلاحية.");
      const key = "p_" + Date.now() + "_" + Math.random().toString(36).slice(2,5);
      state.permDefs.push({ key, label });
      state.roles.forEach(r => { if (!r.perms) r.perms = {}; r.perms[key] = false; });
      document.getElementById("newPermLabel").value = "";
      addLog(`إضافة عمود صلاحية "${label}".`); saveState(); renderRoles();
    }
    function delPermissionDef(idx) {
      const [def] = state.permDefs.splice(idx, 1);
      const snapshot = state.roles.map(r => ({ roleId: r.id, val: Boolean(r.perms && r.perms[def.key]) }));
      state.roles.forEach(r => { if (r.perms) delete r.perms[def.key]; });
      state.trash.unshift({ kind: "perm_def", time: new Date().toLocaleString("ar"), label: `عمود صلاحية: ${def.label}`, data: { def, snapshot } });
      addLog(`نقل عمود الصلاحية "${def.label}" للسلة.`); saveState(); renderAll();
    }
    function toggleRolePerm(i, key, v) {
      if (!state.roles[i].perms) state.roles[i].perms = {};
      state.roles[i].perms[key] = v;
      saveState();
    }
    function delRole(i) { const [r] = state.roles.splice(i,1); state.trash.unshift({ kind:"role", time:new Date().toLocaleString("ar"), label:`دور: ${r.name}`, data:r }); saveState(); renderAll(); }
    function renderRoles() {
      const defs = state.permDefs || [];
      document.getElementById("rolesHead").innerHTML = `<tr>
        <th>الدور</th><th>تضبطه طبقة</th>
        ${defs.map((d,i)=>`<th>${escapeHtml(d.label)} <button class="th-del" title="نقل للسلة" onclick="delPermissionDef(${i})">×</button></th>`).join("")}
        <th>حذف</th></tr>`;
      document.getElementById("rolesBody").innerHTML = state.roles.map((r,i)=>`<tr>
        <td><strong>${escapeHtml(r.name)}</strong></td><td class="muted">${escapeHtml(r.controlledBy)}</td>
        ${defs.map(d=>`<td><input type="checkbox" ${(r.perms && r.perms[d.key])?"checked":""} onchange="toggleRolePerm(${i},'${d.key}',this.checked)"/></td>`).join("")}
        <td><button class="btn-danger" onclick="delRole(${i})">حذف</button></td></tr>`).join("");
    }

    function ensureNodeFeatures(n) { if (!Array.isArray(n.features)) n.features = defaultFeatures(); }
    function renderFeatures() {
      const n = state.nodes.find(x => x.id === document.getElementById("featureNodeSelect").value);
      const w = document.getElementById("featuresList"); if (!n) { w.innerHTML = ""; return; }
      ensureNodeFeatures(n);
      w.innerHTML = n.features.map((f,i)=>`<div class="switch-row">
        <div><strong>${escapeHtml(f.label)}</strong><div class="muted">${escapeHtml(n.name)}</div></div>
        <div class="row-actions">
          <input type="checkbox" ${f.enabled?"checked":""} onchange="toggleFeature('${n.id}',${i},this.checked)"/>
          <button class="btn-danger" onclick="delFeature('${n.id}',${i})">حذف</button>
        </div>
      </div>`).join("");
    }
    function addCustomFeature() {
      const n = state.nodes.find(x => x.id === document.getElementById("featureNodeSelect").value);
      const lbl = document.getElementById("newFeatureLabel").value.trim();
      if (!n || !lbl) return alert("اختر الوحدة واكتب اسم الميزة.");
      ensureNodeFeatures(n);
      n.features.push({ id: "cf_"+Date.now(), label: lbl, enabled: true });
      document.getElementById("newFeatureLabel").value = "";
      addLog(`إضافة ميزة "${lbl}" إلى "${n.name}".`); saveState(); renderFeatures();
    }
    function toggleFeature(nid, idx, v) { const n = state.nodes.find(x => x.id === nid); if (n && n.features[idx]) { n.features[idx].enabled = v; saveState(); } }
    function delFeature(nid, idx) {
      const n = state.nodes.find(x => x.id === nid); if (!n || !n.features[idx]) return;
      const [rem] = n.features.splice(idx,1);
      state.trash.unshift({ kind:"feature", time:new Date().toLocaleString("ar"), label:`ميزة: ${rem.label} (${n.name})`, data:{ nodeId: nid, feature: rem } });
      addLog(`نقل ميزة "${rem.label}" للسلة.`); saveState(); renderAll();
    }

    function ensureNodeGeo(n) { if (!n.geo || !Array.isArray(n.geo.rules)) n.geo = defaultGeo(); }
    function loadGeoForm() {
      const n = state.nodes.find(x => x.id === document.getElementById("geoNodeSelect").value); if (!n) return;
      ensureNodeGeo(n);
      document.getElementById("geoLat").value = n.geo.lat || "";
      document.getElementById("geoLng").value = n.geo.lng || "";
      document.getElementById("geoRadius").value = n.geo.radius || 100;
      document.getElementById("geoFlags").innerHTML = n.geo.rules.map((r,i)=>`<div class="switch-row">
        <span>${escapeHtml(r.label)}</span>
        <div class="row-actions">
          <input type="checkbox" ${r.enabled?"checked":""} onchange="toggleGeoRule('${n.id}',${i},this.checked)"/>
          <button class="btn-danger" onclick="delGeoRule('${n.id}',${i})">حذف</button>
        </div>
      </div>`).join("");
    }
    function addGeoRule() {
      const n = state.nodes.find(x => x.id === document.getElementById("geoNodeSelect").value);
      const lbl = document.getElementById("newGeoRuleLabel").value.trim();
      if (!n || !lbl) return alert("اكتب اسم القاعدة.");
      ensureNodeGeo(n);
      n.geo.rules.push({ id: "gr_"+Date.now(), label: lbl, enabled: true });
      document.getElementById("newGeoRuleLabel").value = "";
      addLog(`إضافة قاعدة GPS "${lbl}" في "${n.name}".`); saveState(); loadGeoForm();
    }
    function toggleGeoRule(nid, idx, v) { const n = state.nodes.find(x => x.id === nid); if (n && n.geo.rules[idx]) { n.geo.rules[idx].enabled = v; saveState(); } }
    function delGeoRule(nid, idx) {
      const n = state.nodes.find(x => x.id === nid); if (!n || !n.geo.rules[idx]) return;
      const [rem] = n.geo.rules.splice(idx,1);
      state.trash.unshift({ kind:"geo_rule", time:new Date().toLocaleString("ar"), label:`قاعدة GPS: ${rem.label} (${n.name})`, data:{ nodeId: nid, rule: rem } });
      addLog(`نقل قاعدة GPS "${rem.label}" للسلة.`); saveState(); renderAll();
    }
    function saveGeo() {
      const n = state.nodes.find(x => x.id === document.getElementById("geoNodeSelect").value); if (!n) return;
      ensureNodeGeo(n);
      n.geo.lat = document.getElementById("geoLat").value.trim(); n.geo.lng = document.getElementById("geoLng").value.trim();
      n.geo.radius = Number(document.getElementById("geoRadius").value) || 100;
      addLog(`حفظ GPS لـ "${n.name}".`); saveState(); alert("تم الحفظ.");
    }
    function fillCurrentGPS() {
      if (!navigator.geolocation) return alert("المتصفح لا يدعم GPS.");
      navigator.geolocation.getCurrentPosition(p => {
        document.getElementById("geoLat").value = p.coords.latitude.toFixed(6);
        document.getElementById("geoLng").value = p.coords.longitude.toFixed(6);
      }, () => alert("تعذر التقاط الموقع."));
    }

    function addReport() {
      const n = state.nodes.find(x => x.id === document.getElementById("repNode").value);
      const type = document.getElementById("repType").value;
      const actor = document.getElementById("repActor").value.trim() || "غير محدد";
      const note = document.getElementById("repNote").value.trim();
      if (!n || !note) return alert("اختر الوحدة واكتب التفاصيل.");
      const time = new Date().toLocaleString("ar");
      const sig = makeSig(`${n.id}|${type}|${actor}|${note}|${time}`);
      state.reports.unshift({ nodeName: n.name, type, actor, note, time, sig });
      document.getElementById("repNote").value = ""; addLog(`اعتماد تقرير (${sig}).`); saveState(); renderReports();
    }
    function delReport(i) { const [r]=state.reports.splice(i,1); state.trash.unshift({kind:"report",time:new Date().toLocaleString("ar"),label:`تقرير: ${r.type}`,data:r}); saveState(); renderAll(); }
    function renderReports() {
      document.getElementById("reportsList").innerHTML = state.reports.length ? state.reports.map((r,i)=>`<div class="item-card"><div class="tree-row"><strong>${escapeHtml(r.type)} — ${escapeHtml(r.nodeName)}</strong><div class="row-actions"><span class="sig">${r.sig}</span><button class="btn-danger" onclick="delReport(${i})">حذف</button></div></div><p>${escapeHtml(r.note)}</p><span class="muted">${escapeHtml(r.actor)} | ${r.time}</span></div>`).join("") : `<p class="muted">لا توجد تقارير.</p>`;
    }

    function sendMessage() {
      const t = state.nodes.find(x => x.id === document.getElementById("msgTarget").value);
      const kind = document.getElementById("msgKind").value;
      const priority = document.getElementById("msgPriority").value;
      const text = document.getElementById("msgText").value.trim();
      if (!t || !text) return alert("أكمل الحقول.");
      state.messages.unshift({ targetName: t.name, kind, priority, text, time: new Date().toLocaleString("ar") });
      document.getElementById("msgText").value = ""; saveState(); renderMessages();
    }
    function delMessage(i) { const [m]=state.messages.splice(i,1); state.trash.unshift({kind:"message",time:new Date().toLocaleString("ar"),label:`رسالة: ${m.kind} (${m.targetName})`,data:m}); saveState(); renderAll(); }
    function renderMessages() {
      const f = document.getElementById("msgFilter").value;
      const list = state.messages.filter(m => f === "الكل" || m.kind === f);
      document.getElementById("messagesList").innerHTML = list.length ? list.map((m,i)=>`<div class="item-card"><div class="tree-row"><strong>${escapeHtml(m.targetName)} (${escapeHtml(m.kind)})</strong><div class="row-actions"><span class="badge">${escapeHtml(m.priority)}</span><button class="btn-danger" onclick="delMessage(${i})">حذف</button></div></div><p>${escapeHtml(m.text)}</p><span class="muted">${m.time}</span></div>`).join("") : `<p class="muted">لا توجد رسائل مطابقة.</p>`;
    }

    function addCurrency() {
      const code = document.getElementById("curCode").value.trim().toUpperCase();
      const name = document.getElementById("curName").value.trim();
      const rate = parseFloat(document.getElementById("curRate").value) || 1;
      const mode = document.getElementById("curMode").value;
      if (!code || !name) return alert("أدخل رمز واسم العملة.");
      const ex = state.currencies.find(c => c.code === code);
      if (ex) { ex.name = name; ex.rate = rate; ex.mode = mode; } else { state.currencies.push({ code, name, rate, mode }); }
      document.getElementById("curCode").value = ""; document.getElementById("curName").value = ""; document.getElementById("curRate").value = "";
      saveState(); renderCurrencies();
    }
    function delCurrency(i) { const [c]=state.currencies.splice(i,1); state.trash.unshift({kind:"currency",time:new Date().toLocaleString("ar"),label:`عملة: ${c.code} (${c.name})`,data:c}); saveState(); renderAll(); }
    function renderCurrencies() {
      document.getElementById("currenciesList").innerHTML = state.currencies.map((c,i)=>`<div class="item-card tree-row"><div><strong>${escapeHtml(c.code)} — ${escapeHtml(c.name)}</strong><div class="muted">السعر: ${c.rate} | ${escapeHtml(c.mode)}</div></div><button class="btn-danger" onclick="delCurrency(${i})">حذف</button></div>`).join("");
    }

    function renderCustomCols() {
      if (!state.cols) state.cols = { showType: true, showSubCount: true, showDepts: true };
      document.getElementById("customColsBox").innerHTML = [
        ["showType","إظهار شارة النوع/الرتبة"],["showSubCount","إظهار عدد الفروع التابعة"],["showDepts","إظهار قائمة الأقسام"]
      ].map(([k,l])=>`<div class="switch-row"><span>${l}</span><input type="checkbox" ${state.cols[k]?"checked":""} onchange="state.cols['${k}']=this.checked;saveState();renderTree();"/></div>`).join("");
    }

    function restoreTrash(i) {
      const [item] = state.trash.splice(i,1);
      if (item.kind === "node_bundle") item.data.forEach(n => { if (!state.nodes.some(x => x.id === n.id)) state.nodes.push(n); });
      else if (item.kind === "department") { const n = state.nodes.find(x => x.id === item.data.nodeId); if (n) { n.departments = n.departments || []; n.departments.push(item.data.deptName); } }
      else if (item.kind === "role") state.roles.push(item.data);
      else if (item.kind === "perm_def") {
        state.permDefs.push(item.data.def);
        item.data.snapshot.forEach(s => { const r = state.roles.find(x => x.id === s.roleId); if (r) { r.perms = r.perms || {}; r.perms[item.data.def.key] = s.val; } });
      }
      else if (item.kind === "feature") { const n = state.nodes.find(x => x.id === item.data.nodeId); if (n) { ensureNodeFeatures(n); n.features.push(item.data.feature); } }
      else if (item.kind === "geo_rule") { const n = state.nodes.find(x => x.id === item.data.nodeId); if (n) { ensureNodeGeo(n); n.geo.rules.push(item.data.rule); } }
      else if (item.kind === "report") state.reports.unshift(item.data);
      else if (item.kind === "message") state.messages.unshift(item.data);
      else if (item.kind === "currency") state.currencies.push(item.data);
      else if (item.kind === "audit_item") state.audit.unshift(item.data);
      else if (item.kind === "audit_bulk") state.audit = item.data.concat(state.audit);
      saveState(); renderAll();
    }
    function rmTrash(i) { if (!confirm("حذف نهائي؟")) return; state.trash.splice(i,1); saveState(); renderTrash(); }
    function emptyTrash() { if (!confirm("إفراغ السلة؟")) return; state.trash = []; saveState(); renderTrash(); }
    function renderTrash() {
      document.getElementById("trashList").innerHTML = state.trash.length ? state.trash.map((t,i)=>`<div class="item-card tree-row"><div><strong>${escapeHtml(t.label)}</strong><div class="muted">${t.time}</div></div><div class="row-actions"><button class="btn-ok" onclick="restoreTrash(${i})">استعادة</button><button class="btn-danger" onclick="rmTrash(${i})">حذف نهائي</button></div></div>`).join("") : `<p class="muted">السلة فارغة.</p>`;
    }

    function delAuditItem(i) { const [a]=state.audit.splice(i,1); state.trash.unshift({kind:"audit_item",time:new Date().toLocaleString("ar"),label:`تدقيق: ${a.text}`,data:a}); saveState(); renderAll(); }
    function renderAudit() { document.getElementById("auditList").innerHTML = state.audit.length ? state.audit.map((a,i)=>`<div class="item-card tree-row"><div><strong>${escapeHtml(a.text)}</strong><div class="muted">${escapeHtml(a.time)}</div></div><button class="btn-danger" onclick="delAuditItem(${i})">حذف</button></div>`).join("") : `<p class="muted">السجل فارغ.</p>`; }
    function clearAudit() { if (!state.audit.length || !confirm("نقل جميع سجلات التدقيق إلى السلة؟")) return; state.trash.unshift({kind:"audit_bulk",time:new Date().toLocaleString("ar"),label:`سجل تدقيق (${state.audit.length} عنصر)`,data:state.audit.slice()}); state.audit = []; saveState(); renderAll(); }

    function exportJSON() {
      const a = document.createElement("a");
      a.href = URL.createObjectURL(new Blob([JSON.stringify(state,null,2)], {type:"application/json"}));
      a.download = "hierarchical-platform-phase1-all-crud-perms.json"; a.click();
    }
    function importJSON(e) {
      const f = e.target.files[0]; if (!f) return;
      const r = new FileReader();
      r.onload = () => { try { const p = JSON.parse(r.result); if (!Array.isArray(p.nodes)) throw new Error(); state = { ...defaultState(), ...p }; saveState(); renderAll(); } catch { alert("ملف غير صالح."); } };
      r.readAsText(f);
    }
    function resetAll() { if (!confirm("إعادة ضبط؟")) return; state = defaultState(); saveState(); renderAll(); }

    function renderAll() {
      populateSelects(); renderTree(); renderRoles(); renderFeatures(); loadGeoForm();
      renderReports(); renderMessages(); renderCurrencies(); renderCustomCols(); renderTrash(); renderAudit();
    }
    setLang(state.lang || "ar");
    document.getElementById("langSelect").value = state.lang || "ar";
    renderAll();
  </script>
</body>
</html>

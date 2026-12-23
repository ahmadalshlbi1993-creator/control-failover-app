<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>المنصة المؤسسية الهرمية — المرحلة الأولى (النواة الهيكلية)</title>
  <style>
    :root {
      --bg: #0b132b;
      --surface: #131f3d;
      --surface-2: #1c2d54;
      --border: #2c4170;
      --gold: #d4af37;
      --gold-hover: #e5c358;
      --text: #f5f7fa;
      --muted: #a9b6d1;
      --danger: #c0392b;
      --warn: #b9770e;
      --radius: 12px;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
    }
    header {
      background: var(--surface);
      border-bottom: 2px solid var(--gold);
      padding: 16px 20px;
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      align-items: center;
      justify-content: space-between;
    }
    .brand h1 { margin: 0; font-size: 21px; color: var(--gold); }
    .brand p { margin: 2px 0 0; font-size: 13px; color: var(--muted); }
    .header-actions { display: flex; flex-wrap: wrap; gap: 8px; }
    .container { max-width: 1180px; margin: 20px auto; padding: 0 16px 40px; }
    .notice {
      background: rgba(212, 175, 55, 0.12);
      border: 1px solid var(--gold);
      border-radius: var(--radius);
      padding: 12px 16px;
      margin-bottom: 18px;
      font-size: 14px;
      color: #f8e9b5;
    }
    .tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 18px;
    }
    .tab-btn {
      height: 46px;
      padding: 0 16px;
      border-radius: var(--radius);
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      font-size: 15px;
      font-weight: 600;
      cursor: pointer;
    }
    .tab-btn.active {
      background: var(--gold);
      color: #0b132b;
      border-color: var(--gold);
    }
    .panel {
      display: none;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 18px;
    }
    .panel.active { display: block; }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 14px;
    }
    label { display: block; font-size: 14px; color: var(--muted); margin-bottom: 6px; }
    input, select, textarea {
      width: 100%;
      min-height: 52px;
      padding: 10px 14px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--bg);
      color: var(--text);
      font-size: 17px;
      font-family: inherit;
    }
    textarea { min-height: 92px; resize: vertical; }
    button.btn {
      height: 46px;
      padding: 0 16px;
      border-radius: 10px;
      border: none;
      background: var(--gold);
      color: #0b132b;
      font-size: 15px;
      font-weight: 700;
      cursor: pointer;
    }
    button.btn:hover { background: var(--gold-hover); }
    button.btn-ghost {
      height: 42px;
      padding: 0 12px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: transparent;
      color: var(--text);
      font-size: 14px;
      cursor: pointer;
    }
    button.btn-danger {
      height: 36px;
      padding: 0 10px;
      border-radius: 8px;
      border: none;
      background: var(--danger);
      color: #fff;
      font-size: 13px;
      cursor: pointer;
    }
    button.btn-warn {
      height: 36px;
      padding: 0 10px;
      border-radius: 8px;
      border: none;
      background: var(--warn);
      color: #fff;
      font-size: 13px;
      cursor: pointer;
    }
    .btn-sm {
      height: 36px;
      padding: 0 10px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--surface-2);
      color: var(--text);
      font-size: 13px;
      cursor: pointer;
    }
    .tree-box {
      margin-top: 16px;
      padding: 12px;
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 10px;
      overflow-x: auto;
    }
    .tree-node {
      margin: 8px 0;
      padding: 10px 12px;
      background: var(--surface-2);
      border: 1px solid var(--border);
      border-right: 4px solid var(--gold);
      border-radius: 10px;
    }
    .tree-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
      justify-content: space-between;
    }
    .node-info { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
    .badge {
      padding: 3px 8px;
      border-radius: 999px;
      font-size: 12px;
      background: rgba(212, 175, 55, 0.18);
      color: var(--gold);
      border: 1px solid rgba(212, 175, 55, 0.4);
    }
    .badge-sub {
      padding: 2px 7px;
      border-radius: 999px;
      font-size: 11px;
      background: rgba(169, 182, 209, 0.14);
      color: var(--muted);
      border: 1px solid var(--border);
    }
    .children {
      margin-right: 22px;
      padding-right: 12px;
      border-right: 1px dashed var(--border);
    }
    table { width: 100%; border-collapse: collapse; margin-top: 12px; }
    th, td {
      border: 1px solid var(--border);
      padding: 10px;
      text-align: right;
      font-size: 15px;
    }
    th { background: var(--surface-2); color: var(--gold); }
    .switch-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 12px;
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 10px;
      margin-bottom: 10px;
    }
    .switch-row input[type="checkbox"] {
      width: 24px;
      min-height: 24px;
      height: 24px;
      cursor: pointer;
    }
    .log-item, .msg-item {
      padding: 10px 12px;
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 10px;
      margin-bottom: 8px;
      font-size: 14px;
    }
    .muted { color: var(--muted); font-size: 13px; }
    .row-actions { display: flex; flex-wrap: wrap; gap: 6px; }
    .mode-bar { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 14px; align-items: center; }
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <h1>المنصة المؤسسية الهرمية</h1>
      <p>المرحلة الأولى: النواة الهيكلية (معاينة محلية آمنة خالية من الأسرار)</p>
    </div>
    <div class="header-actions">
      <button class="btn-ghost" onclick="exportJSON()">تصدير JSON</button>
      <label class="btn-ghost" style="display:inline-flex;align-items:center;margin:0;cursor:pointer;">
        استيراد JSON
        <input type="file" accept=".json" style="display:none;" onchange="importJSON(event)" />
      </label>
      <button class="btn-danger" style="height:42px;" onclick="resetAll()">إعادة ضبط</button>
    </div>
  </header>

  <div class="container">
    <div class="notice">
      هذا الملف مخصص للمرحلة الأولى فقط: لا يحتوي على أي مفاتيح سرية أو اتصال خارجي، وجميع البيانات تُحفظ محلياً في متصفحك (<code>localStorage</code>).
    </div>

    <div class="tabs">
      <button class="tab-btn active" onclick="openTab('tree', this)">1. الشجرة الهرمية</button>
      <button class="tab-btn" onclick="openTab('roles', this)">2. الأدوار والصلاحيات</button>
      <button class="tab-btn" onclick="openTab('features', this)">3. مفاتيح الميزات</button>
      <button class="tab-btn" onclick="openTab('messages', this)">4. المراسلة الهرمية</button>
      <button class="tab-btn" onclick="openTab('audit', this)">5. سجل التدقيق</button>
    </div>

    <!-- 1. الشجرة الهرمية -->
    <section id="tab-tree" class="panel active">
      <div class="mode-bar">
        <span class="muted">قوالب وأدوات:</span>
        <button class="btn-sm" onclick="loadTemplate('merchant')">وضع تاجر فردي</button>
        <button class="btn-sm" onclick="loadTemplate('enterprise')">وضع مؤسسة هرمية</button>
        <button class="btn-sm" onclick="setAllCollapsed(false)">توسيع الكل</button>
        <button class="btn-sm" onclick="setAllCollapsed(true)">طي الكل</button>
      </div>
      <div class="grid">
        <div>
          <label>اسم الوحدة / المستوى</label>
          <input id="nodeName" type="text" placeholder="مثال: فرع دمشق أو قسم المبيعات" />
        </div>
        <div>
          <label>النوع / التصنيف</label>
          <select id="nodeType">
            <option value="مؤسسة عليا">مؤسسة عليا</option>
            <option value="إدارة / محافظة">إدارة / محافظة</option>
            <option value="فرع / مديرية">فرع / مديرية</option>
            <option value="قسم / محل">قسم / محل</option>
            <option value="موظف / عامل">موظف / عامل</option>
          </select>
        </div>
        <div>
          <label>يتبع لـ (المستوى الأب)</label>
          <select id="nodeParent"></select>
        </div>
      </div>
      <div style="margin-top:12px;">
        <button class="btn" onclick="addNode()">+ إضافة إلى الشجرة</button>
      </div>
      <div class="tree-box" id="treeContainer"></div>
    </section>

    <!-- 2. الأدوار والصلاحيات -->
    <section id="tab-roles" class="panel">
      <p class="muted">تحديد الصلاحيات المبدئية لكل دور (تُنقل لاحقاً في المرحلة الثانية إلى قواعد الخادم <code>firestore.rules</code> أو RLS).</p>
      <div style="overflow-x:auto;">
        <table>
          <thead>
            <tr>
              <th>الدور</th>
              <th>عرض المستوى</th>
              <th>إضافة فروع/أبناء</th>
              <th>تعديل البيانات</th>
              <th>حذف آمن</th>
              <th>الرقابة والتدقيق</th>
            </tr>
          </thead>
          <tbody id="rolesBody"></tbody>
        </table>
      </div>
    </section>

    <!-- 3. مفاتيح الميزات -->
    <section id="tab-features" class="panel">
      <div class="grid" style="margin-bottom:14px;">
        <div>
          <label>اختر الوحدة الهرمية لضبط ميزاتها</label>
          <select id="featureNodeSelect" onchange="renderFeatures()"></select>
        </div>
      </div>
      <div id="featuresList"></div>
    </section>

    <!-- 4. المراسلة الهرمية -->
    <section id="tab-messages" class="panel">
      <p class="muted">محاكاة لعزل القنوات: أرسل رسالة موجهة لمستوى هرمي محدد.</p>
      <div class="grid">
        <div>
          <label>الجهة المستهدفة</label>
          <select id="msgTarget"></select>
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
      <div style="margin-top:12px;">
        <label>نص الرسالة / الإشعار</label>
        <textarea id="msgText" placeholder="اكتب الإشعار الإداري هنا..."></textarea>
      </div>
      <div style="margin-top:12px;">
        <button class="btn" onclick="sendMessage()">إرسال معاينة</button>
      </div>
      <div style="margin-top:16px;" id="messagesList"></div>
    </section>

    <!-- 5. سجل التدقيق -->
    <section id="tab-audit" class="panel">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px;flex-wrap:wrap;gap:8px;">
        <span class="muted">يسجل جميع الحركات المحلية التي تمت خلال المعاينة.</span>
        <button class="btn-sm" onclick="clearAudit()">مسح السجل</button>
      </div>
      <div id="auditList"></div>
    </section>
  </div>

  <script>
    const KEY = "hierarchical_platform_phase1_v1";

    const DEFAULT_FEATURES = [
      { id: "attendance", label: "الحضور والانصراف" },
      { id: "messaging", label: "المراسلة والإشعارات الهرمية" },
      { id: "complaints", label: "الشكاوى والاقتراحات" },
      { id: "inspection", label: "التفتيش والرقابة" },
      { id: "reports", label: "التقارير اليومية والشهرية" },
      { id: "camera", label: "توثيق الكاميرا والباركود" }
    ];

    function defaultState() {
      return {
        nodes: [
          { id: "n1", name: "الإدارة العامة", type: "مؤسسة عليا", parentId: null, collapsed: false, features: { attendance: true, messaging: true, complaints: true, inspection: true, reports: true, camera: false } },
          { id: "n2", name: "فرع المنطقة الأولى", type: "إدارة / محافظة", parentId: "n1", collapsed: false, features: { attendance: true, messaging: true, complaints: true, inspection: false, reports: true, camera: false } },
          { id: "n3", name: "المحل الرئيسي", type: "قسم / محل", parentId: "n2", collapsed: false, features: { attendance: true, messaging: true, complaints: false, inspection: false, reports: true, camera: true } }
        ],
        roles: [
          { name: "مالك / مدير عام", view: true, add: true, edit: true, del: true, audit: true },
          { name: "مدير فرع", view: true, add: true, edit: true, del: false, audit: true },
          { name: "مشرف قسم", view: true, add: false, edit: true, del: false, audit: false },
          { name: "موظف / عامل", view: true, add: false, edit: false, del: false, audit: false }
        ],
        messages: [],
        audit: [
          { time: new Date().toLocaleString("ar"), text: "تم تهيئة النواة الهيكلية للمرحلة الأولى." }
        ]
      };
    }

    let state = loadState();

    function loadState() {
      try {
        const raw = localStorage.getItem(KEY);
        if (!raw) return defaultState();
        const parsed = JSON.parse(raw);
        if (!Array.isArray(parsed.nodes)) return defaultState();
        return {
          nodes: parsed.nodes,
          roles: Array.isArray(parsed.roles) ? parsed.roles : defaultState().roles,
          messages: Array.isArray(parsed.messages) ? parsed.messages : [],
          audit: Array.isArray(parsed.audit) ? parsed.audit : []
        };
      } catch {
        return defaultState();
      }
    }

    function saveState() {
      localStorage.setItem(KEY, JSON.stringify(state));
    }

    function addLog(text) {
      state.audit.unshift({ time: new Date().toLocaleString("ar"), text });
      if (state.audit.length > 200) state.audit.pop();
    }

    function openTab(id, btn) {
      document.querySelectorAll(".panel").forEach(p => p.classList.remove("active"));
      document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
      document.getElementById("tab-" + id).classList.add("active");
      btn.classList.add("active");
      renderAll();
    }

    function escapeHtml(s) {
      return String(s || "").replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;").replace(/"/g, "&quot;");
    }

    function collectDescendantIds(rootId) {
      const ids = [];
      const queue = [rootId];
      while (queue.length) {
        const cur = queue.shift();
        state.nodes.forEach(n => {
          if (n.parentId === cur) {
            ids.push(n.id);
            queue.push(n.id);
          }
        });
      }
      return ids;
    }

    function populateNodeSelects() {
      const parentSel = document.getElementById("nodeParent");
      const featSel = document.getElementById("featureNodeSelect");
      const msgSel = document.getElementById("msgTarget");

      const currentFeat = featSel.value;
      const currentMsg = msgSel.value;

      parentSel.innerHTML = `<option value="">— جذر رئيسي (بدون أب) —</option>` +
        state.nodes.map(n => `<option value="${n.id}">${escapeHtml(n.name)} (${escapeHtml(n.type)})</option>`).join("");

      const opts = state.nodes.map(n => `<option value="${n.id}">${escapeHtml(n.name)} (${escapeHtml(n.type)})</option>`).join("");
      featSel.innerHTML = opts;
      msgSel.innerHTML = opts;

      if (currentFeat && state.nodes.some(n => n.id === currentFeat)) featSel.value = currentFeat;
      if (currentMsg && state.nodes.some(n => n.id === currentMsg)) msgSel.value = currentMsg;
    }

    function addNode(presetParentId = null) {
      const nameInput = document.getElementById("nodeName");
      const name = nameInput.value.trim();
      const type = document.getElementById("nodeType").value;
      const parentId = presetParentId !== null ? presetParentId : (document.getElementById("nodeParent").value || null);
      if (!name) return alert("اكتب اسم الوحدة أولاً.");

      const newNode = {
        id: "n" + Date.now() + "_" + Math.random().toString(36).slice(2, 6),
        name,
        type,
        parentId,
        collapsed: false,
        features: { attendance: true, messaging: true, complaints: false, inspection: false, reports: true, camera: false }
      };
      state.nodes.push(newNode);
      if (presetParentId === null) nameInput.value = "";
      addLog(`تمت إضافة "${name}" (${type}) إلى الشجرة.`);
      saveState();
      renderAll();
    }

    function quickAddChild(parentId) {
      const parent = state.nodes.find(n => n.id === parentId);
      if (!parent) return;
      const name = prompt(`إضافة وحدة فرعية تحت "${parent.name}":`);
      if (!name || !name.trim()) return;
      const newNode = {
        id: "n" + Date.now() + "_" + Math.random().toString(36).slice(2, 6),
        name: name.trim(),
        type: "قسم / محل",
        parentId,
        collapsed: false,
        features: { attendance: true, messaging: true, complaints: false, inspection: false, reports: true, camera: false }
      };
      parent.collapsed = false;
      state.nodes.push(newNode);
      addLog(`تمت إضافة فرع "${newNode.name}" تحت "${parent.name}".`);
      saveState();
      renderAll();
    }

    function toggleCollapse(id) {
      const node = state.nodes.find(n => n.id === id);
      if (!node) return;
      node.collapsed = !node.collapsed;
      saveState();
      renderTree();
    }

    function setAllCollapsed(collapsed) {
      state.nodes.forEach(n => { n.collapsed = collapsed; });
      saveState();
      renderTree();
    }

    function renameNode(id) {
      const node = state.nodes.find(n => n.id === id);
      if (!node) return;
      const newName = prompt("الاسم الجديد:", node.name);
      if (!newName || !newName.trim()) return;
      const old = node.name;
      node.name = newName.trim();
      addLog(`تعديل اسم "${old}" إلى "${node.name}".`);
      saveState();
      renderAll();
    }

    function safeDeleteNode(id) {
      const node = state.nodes.find(n => n.id === id);
      if (!node) return;
      if (!confirm(`سيتم حذف "${node.name}" وترقية أبنائه المباشرين للمستوى الأعلى. هل تريد المتابعة؟`)) return;
      state.nodes.forEach(n => {
        if (n.parentId === id) n.parentId = node.parentId;
      });
      state.nodes = state.nodes.filter(n => n.id !== id);
      addLog(`حذف آمن للوحدة "${node.name}" مع رفع الأبناء للمستوى الأعلى.`);
      saveState();
      renderAll();
    }

    function deleteBranchCascade(id) {
      const node = state.nodes.find(n => n.id === id);
      if (!node) return;
      const descendants = collectDescendantIds(id);
      const totalCount = 1 + descendants.length;
      const msg = descendants.length
        ? `تحذير: سيتم حذف "${node.name}" مع جميع فروعه وأحفاده (${descendants.length} فرع تابع، بإجمالي ${totalCount} وحدة) نهائياً. هل أنت متأكد؟`
        : `سيتم حذف "${node.name}" نهائياً. هل أنت متأكد؟`;
      if (!confirm(msg)) return;

      const toRemove = new Set([id, ...descendants]);
      state.nodes = state.nodes.filter(n => !toRemove.has(n.id));
      addLog(`حذف كامل للفرع "${node.name}" مع ${descendants.length} فرع تابع.`);
      saveState();
      renderAll();
    }

    function loadTemplate(mode) {
      if (!confirm("سيتم استبدال الشجرة الحالية بالقالب المختار. متابعة؟")) return;
      if (mode === "merchant") {
        state.nodes = [
          { id: "m1", name: "المتجر الرئيسي", type: "قسم / محل", parentId: null, collapsed: false, features: { attendance: true, messaging: true, complaints: false, inspection: false, reports: true, camera: true } },
          { id: "m2", name: "العامل الأول", type: "موظف / عامل", parentId: "m1", collapsed: false, features: { attendance: true, messaging: true, complaints: false, inspection: false, reports: false, camera: true } }
        ];
        addLog("تم تفعيل قالب التاجر الفردي.");
      } else {
        state = defaultState();
        addLog("تم تفعيل قالب المؤسسة الهرمية.");
      }
      saveState();
      renderAll();
    }

    function renderBranch(parentId) {
      const children = state.nodes.filter(n => (n.parentId || null) === parentId);
      if (!children.length) return "";
      return children.map(n => {
        const descIds = collectDescendantIds(n.id);
        const directSub = state.nodes.filter(c => c.parentId === n.id);
        return `
          <div class="tree-node">
            <div class="tree-row">
              <div class="node-info">
                ${directSub.length ? `<button class="btn-sm" onclick="toggleCollapse('${n.id}')">${n.collapsed ? "+" : "−"}</button>` : `<span style="display:inline-block;width:30px;"></span>`}
                <strong>${escapeHtml(n.name)}</strong>
                <span class="badge">${escapeHtml(n.type)}</span>
                ${descIds.length ? `<span class="badge-sub">${descIds.length} فرع تابع</span>` : ""}
              </div>
              <div class="row-actions">
                <button class="btn-sm" onclick="quickAddChild('${n.id}')">+ فرع</button>
                <button class="btn-sm" onclick="renameNode('${n.id}')">تعديل</button>
                <button class="btn-warn" onclick="safeDeleteNode('${n.id}')">حذف آمن</button>
                <button class="btn-danger" onclick="deleteBranchCascade('${n.id}')">حذف الفرع بالكامل</button>
              </div>
            </div>
            ${directSub.length && !n.collapsed ? `<div class="children">${renderBranch(n.id)}</div>` : ""}
          </div>
        `;
      }).join("");
    }

    function renderTree() {
      const box = document.getElementById("treeContainer");
      const html = renderBranch(null);
      box.innerHTML = html || `<p class="muted">لا توجد وحدات بعد. أضف أول وحدة من النموذج أعلاه.</p>`;
    }

    function toggleRolePerm(idx, field, checked) {
      state.roles[idx][field] = checked;
      addLog(`تحديث صلاحية (${field}) لدور "${state.roles[idx].name}".`);
      saveState();
    }

    function renderRoles() {
      const body = document.getElementById("rolesBody");
      body.innerHTML = state.roles.map((r, i) => `
        <tr>
          <td><strong>${escapeHtml(r.name)}</strong></td>
          <td><input type="checkbox" ${r.view ? "checked" : ""} onchange="toggleRolePerm(${i}, 'view', this.checked)" /></td>
          <td><input type="checkbox" ${r.add ? "checked" : ""} onchange="toggleRolePerm(${i}, 'add', this.checked)" /></td>
          <td><input type="checkbox" ${r.edit ? "checked" : ""} onchange="toggleRolePerm(${i}, 'edit', this.checked)" /></td>
          <td><input type="checkbox" ${r.del ? "checked" : ""} onchange="toggleRolePerm(${i}, 'del', this.checked)" /></td>
          <td><input type="checkbox" ${r.audit ? "checked" : ""} onchange="toggleRolePerm(${i}, 'audit', this.checked)" /></td>
        </tr>
      `).join("");
    }

    function renderFeatures() {
      const id = document.getElementById("featureNodeSelect").value;
      const node = state.nodes.find(n => n.id === id);
      const wrap = document.getElementById("featuresList");
      if (!node) {
        wrap.innerHTML = `<p class="muted">أضف وحدة أولاً لضبط ميزاتها.</p>`;
        return;
      }
      if (!node.features) node.features = {};
      wrap.innerHTML = DEFAULT_FEATURES.map(f => `
        <div class="switch-row">
          <div>
            <strong>${escapeHtml(f.label)}</strong>
            <div class="muted">المستوى: ${escapeHtml(node.name)}</div>
          </div>
          <input type="checkbox" ${node.features[f.id] ? "checked" : ""} onchange="toggleFeature('${node.id}', '${f.id}', this.checked)" />
        </div>
      `).join("");
    }

    function toggleFeature(nodeId, featId, checked) {
      const node = state.nodes.find(n => n.id === nodeId);
      if (!node) return;
      if (!node.features) node.features = {};
      node.features[featId] = checked;
      addLog(`${checked ? "تفعيل" : "تعطيل"} ميزة "${featId}" في "${node.name}".`);
      saveState();
    }

    function sendMessage() {
      const targetId = document.getElementById("msgTarget").value;
      const priority = document.getElementById("msgPriority").value;
      const text = document.getElementById("msgText").value.trim();
      const target = state.nodes.find(n => n.id === targetId);
      if (!target || !text) return alert("اختر الجهة المستهدفة واكتب نص الرسالة.");

      state.messages.unshift({
        time: new Date().toLocaleString("ar"),
        targetName: target.name,
        priority,
        text
      });
      document.getElementById("msgText").value = "";
      addLog(`إرسال رسالة (${priority}) إلى "${target.name}".`);
      saveState();
      renderMessages();
    }

    function renderMessages() {
      const wrap = document.getElementById("messagesList");
      wrap.innerHTML = state.messages.length
        ? state.messages.map(m => `
            <div class="msg-item">
              <div style="display:flex;justify-content:space-between;flex-wrap:wrap;gap:6px;">
                <strong>إلى: ${escapeHtml(m.targetName)}</strong>
                <span class="badge">${escapeHtml(m.priority)}</span>
              </div>
              <p style="margin:8px 0 4px;">${escapeHtml(m.text)}</p>
              <span class="muted">${escapeHtml(m.time)}</span>
            </div>
          `).join("")
        : `<p class="muted">لا توجد رسائل معاينة حتى الآن.</p>`;
    }

    function renderAudit() {
      const wrap = document.getElementById("auditList");
      wrap.innerHTML = state.audit.length
        ? state.audit.map(a => `<div class="log-item"><strong>${escapeHtml(a.text)}</strong><div class="muted">${escapeHtml(a.time)}</div></div>`).join("")
        : `<p class="muted">السجل فارغ.</p>`;
    }

    function clearAudit() {
      if (!confirm("هل تريد مسح سجل التدقيق؟")) return;
      state.audit = [];
      saveState();
      renderAudit();
    }

    function exportJSON() {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: "application/json" });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = "hierarchical-platform-phase1.json";
      a.click();
    }

    function importJSON(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const parsed = JSON.parse(reader.result);
          if (!Array.isArray(parsed.nodes)) throw new Error("صيغة غير صحيحة");
          state = {
            nodes: parsed.nodes,
            roles: Array.isArray(parsed.roles) ? parsed.roles : defaultState().roles,
            messages: Array.isArray(parsed.messages) ? parsed.messages : [],
            audit: Array.isArray(parsed.audit) ? parsed.audit : []
          };
          addLog("تم استيراد نسخة احتياطية JSON.");
          saveState();
          renderAll();
        } catch {
          alert("تعذر استيراد الملف. تأكد أنه ملف JSON صالح للمنصة.");
        }
      };
      reader.readAsText(file);
    }

    function resetAll() {
      if (!confirm("إعادة ضبط جميع البيانات المحلية إلى الحالة الافتراضية؟")) return;
      state = defaultState();
      saveState();
      renderAll();
    }

    function renderAll() {
      populateNodeSelects();
      renderTree();
      renderRoles();
      renderFeatures();
      renderMessages();
      renderAudit();
    }

    renderAll();
  </script>
</body>
</html>

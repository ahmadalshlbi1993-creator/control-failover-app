<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>الخزنة برو — اختبار المنصة المؤسسية الهرمية</title>
  <style>
    :root {
      --bg: #0b132b; --surface: #131f3d; --surface-2: #1c2d54; --border: #2c4170;
      --gold: #d4af37; --gold-hover: #e5c358; --text: #f5f7fa; --muted: #a9b6d1;
      --danger: #c0392b; --warn: #b9770e; --ok: #27ae60; --radius: 12px;
    }
    * { box-sizing: border-box; }
    body { margin: 0; font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif; background: var(--bg); color: var(--text); }
    header { background: var(--surface); border-bottom: 2px solid var(--gold); padding: 14px 18px; display: flex; flex-wrap: wrap; gap: 10px; justify-content: space-between; align-items: center; }
    h1 { margin: 0; font-size: 20px; color: var(--gold); }
    .muted { color: var(--muted); font-size: 13px; }
    .wrap { max-width: 1240px; margin: 18px auto; padding: 0 14px 48px; }
    .tabs { display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 14px; }
    .tab { height: 42px; padding: 0 14px; border-radius: 10px; border: 1px solid var(--border); background: var(--surface); color: var(--text); cursor: pointer; font-weight: 600; }
    .tab.active { background: var(--gold); color: #0b132b; border-color: var(--gold); }
    .panel { display: none; background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 16px; }
    .panel.active { display: block; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 12px; }
    label { display: block; font-size: 13px; color: var(--muted); margin-bottom: 5px; }
    input, select { width: 100%; min-height: 52px; padding: 10px 12px; border-radius: 10px; border: 1px solid var(--border); background: var(--bg); color: var(--text); font-size: 17px; }
    button { height: 42px; padding: 0 14px; border-radius: 10px; border: none; cursor: pointer; font-weight: 700; }
    .btn { background: var(--gold); color: #0b132b; }
    .btn-ghost { background: transparent; color: var(--text); border: 1px solid var(--border); }
    .btn-danger { background: var(--danger); color: #fff; height: 34px; font-size: 12px; }
    .btn-ok { background: var(--ok); color: #fff; height: 34px; font-size: 12px; }
    .card { background: var(--bg); border: 1px solid var(--border); border-radius: 10px; padding: 12px; margin-top: 10px; }
    .row { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; justify-content: space-between; }
    .switch { display: flex; align-items: center; justify-content: space-between; gap: 10px; padding: 10px 12px; background: var(--surface-2); border-radius: 10px; margin-top: 8px; }
    .switch input[type="checkbox"] { width: 22px; min-height: 22px; height: 22px; }
    .node { border-right: 4px solid var(--gold); padding: 10px; margin: 8px 0; background: var(--surface-2); border-radius: 10px; }
    .kids { margin-right: 18px; border-right: 1px dashed var(--border); padding-right: 10px; }
    .badge { padding: 2px 8px; border-radius: 999px; font-size: 12px; background: rgba(212,175,55,0.2); color: var(--gold); }
    .lock { position: fixed; inset: 0; background: rgba(6,11,26,0.96); display: none; align-items: center; justify-content: center; z-index: 99; padding: 16px; }
    .lock.show { display: flex; }
    .lock-box { width: 100%; max-width: 380px; background: var(--surface); border: 2px solid var(--gold); border-radius: 16px; padding: 20px; text-align: center; }
  </style>
</head>
<body>
  <div id="lockScreen" class="lock show">
    <div class="lock-box">
      <h2 style="margin:0 0 6px;color:var(--gold);">دخول المستخدم المستقل</h2>
      <p class="muted">اختر حسابك وأدخل رمز PIN أو استخدم البصمة</p>
      <select id="loginUser" style="margin-bottom:10px;"></select>
      <input id="loginPin" type="password" inputmode="numeric" placeholder="رمز PIN" style="text-align:center;margin-bottom:10px;" />
      <div class="row" style="justify-content:center;">
        <button class="btn" onclick="loginByPin()">دخول بـ PIN</button>
        <button class="btn-ghost" onclick="loginByBiometric()">بصمة الجهاز</button>
      </div>
      <p id="loginMsg" style="color:#ff8b80;font-size:13px;margin-top:8px;"></p>
    </div>
  </div>

  <header>
    <div>
      <h1>الخزنة برو — المنصة المؤسسية الهرمية</h1>
      <div class="muted" id="sessionInfo">وضع الاختبار المحلي</div>
    </div>
    <div class="row">
      <button class="btn-ghost" onclick="lockScreen()">قفل الجلسة</button>
      <button class="btn-ghost" onclick="exportState()">تصدير JSON</button>
    </div>
  </header>

  <div class="wrap">
    <div class="tabs">
      <button class="tab active" onclick="openTab('me', this)">1. حسابي (PIN + بصمة + جهاز)</button>
      <button class="tab" onclick="openTab('tree', this)">2. الشجرة والأقسام</button>
      <button class="tab" onclick="openTab('control', this)">3. تحكم الطبقات العليا (GPS والكاميرا)</button>
      <button class="tab" onclick="openTab('trash', this)">4. السلة والاستعادة</button>
    </div>

    <section id="tab-me" class="panel active">
      <div class="grid">
        <div><label>اسم المستخدم</label><input id="uName" type="text" /></div>
        <div><label>الطبقة / الرتبة (1 عامل ← 5 إدارة عليا)</label><input id="uRank" type="number" min="1" max="5" /></div>
        <div><label>رمز PIN الخاص به</label><input id="uPin" type="password" inputmode="numeric" /></div>
        <div><label>معرّف الجهاز المربوط</label><input id="uDevice" type="text" readonly /></div>
      </div>
      <div class="row" style="margin-top:12px;">
        <button class="btn" onclick="saveProfile()">حفظ نسختي</button>
        <button class="btn-ghost" onclick="bindCurrentDevice()">ربط هذا الجهاز</button>
        <button class="btn-ghost" onclick="enrollBiometric()">تسجيل البصمة البيومترية</button>
        <button class="btn-ghost" onclick="createUser()">+ إضافة مستخدم جديد</button>
      </div>
    </section>

    <section id="tab-tree" class="panel">
      <div class="grid">
        <div><label>اسم الوحدة</label><input id="nName" type="text" placeholder="مثال: مديرية، فرع، محل" /></div>
        <div><label>تتبع لـ</label><select id="nParent"></select></div>
      </div>
      <button class="btn" style="margin-top:10px;" onclick="addUnit()">+ إضافة وحدة</button>
      <div id="treeView" class="card"></div>
    </section>

    <section id="tab-control" class="panel">
      <div class="grid">
        <div><label>اختر الوحدة للتحكم بميزاتها</label><select id="cUnit" onchange="renderControl()"></select></div>
        <div><label>الحد الأدنى لرتبة التحكم (الطبقة الأعلى فقط)</label><input id="cRank" type="number" min="1" max="5" onchange="updateUnitRank()" /></div>
        <div><label>خط العرض (GPS)</label><input id="cLat" type="text" placeholder="33.5138" /></div>
        <div><label>خط الطول (GPS)</label><input id="cLng" type="text" placeholder="36.2765" /></div>
      </div>
      <button class="btn" style="margin-top:10px;" onclick="saveGeo()">حفظ إحداثيات GPS</button>
      <div id="switchesBox"></div>
    </section>

    <section id="tab-trash" class="panel">
      <div id="trashBox"></div>
    </section>
  </div>

  <script>
    const KEY = "khazna_pro_test_v1";
    const DEVICE_ID = localStorage.getItem("device_fp") || ("DEV-" + Math.random().toString(36).slice(2, 10).toUpperCase());
    localStorage.setItem("device_fp", DEVICE_ID);

    function seed() {
      return {
        currentUserId: "u1",
        users: [
          { id: "u1", name: "المدير الأعلى", rank: 5, pin: "1234", deviceId: DEVICE_ID, bioCredId: "" },
          { id: "u2", name: "مشرف فرع", rank: 3, pin: "2222", deviceId: "", bioCredId: "" }
        ],
        units: [
          { id: "n1", name: "الإدارة العامة", parentId: null, minControlRank: 5, lat: "", lng: "",
            flags: { attendance: true, gps: true, cameraDisabled: false, deviceVerify: true, reports: true } },
          { id: "n2", name: "الفرع الرئيسي", parentId: "n1", minControlRank: 4, lat: "", lng: "",
            flags: { attendance: true, gps: true, cameraDisabled: true, deviceVerify: true, reports: true } }
        ],
        trash: []
      };
    }

    let db = JSON.parse(localStorage.getItem(KEY) || "null") || seed();
    const save = () => localStorage.setItem(KEY, JSON.stringify(db));
    const curUser = () => db.users.find(u => u.id === db.currentUserId) || db.users[0];
    const esc = s => String(s || "").replace(/[&<>"']/g, m => ({ "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;" }[m]));

    function openTab(id, btn) {
      document.querySelectorAll(".panel").forEach(p => p.classList.remove("active"));
      document.querySelectorAll(".tab").forEach(t => t.classList.remove("active"));
      document.getElementById("tab-" + id).classList.add("active");
      btn.classList.add("active");
      renderAll();
    }

    function lockScreen() {
      const sel = document.getElementById("loginUser");
      sel.innerHTML = db.users.map(u => `<option value="${u.id}">${esc(u.name)} (رتبة ${u.rank})</option>`).join("");
      sel.value = db.currentUserId;
      document.getElementById("lockScreen").classList.add("show");
    }

    function loginByPin() {
      const uid = document.getElementById("loginUser").value;
      const pin = document.getElementById("loginPin").value.trim();
      const u = db.users.find(x => x.id === uid);
      if (!u || u.pin !== pin) return (document.getElementById("loginMsg").textContent = "رمز PIN غير صحيح");
      db.currentUserId = u.id; save();
      document.getElementById("loginPin").value = "";
      document.getElementById("loginMsg").textContent = "";
      document.getElementById("lockScreen").classList.remove("show");
      renderAll();
    }

    async function enrollBiometric() {
      if (!window.PublicKeyCredential) return alert("الجهاز لا يدعم WebAuthn للبصمة في هذا المتصفح.");
      try {
        const cred = await navigator.credentials.create({
          publicKey: {
            challenge: crypto.getRandomValues(new Uint8Array(16)),
            rp: { name: "Khazna Pro" },
            user: { id: new TextEncoder().encode(curUser().id), name: curUser().name, displayName: curUser().name },
            pubKeyCredParams: [{ type: "public-key", alg: -7 }]
          }
        });
        curUser().bioCredId = btoa(String.fromCharCode(...new Uint8Array(cred.rawId)));
        save(); alert("تم تسجيل البصمة المحلية لهذا الحساب.");
      } catch { alert("تعذر تسجيل البصمة."); }
    }

    async function loginByBiometric() {
      const uid = document.getElementById("loginUser").value;
      const u = db.users.find(x => x.id === uid);
      if (!u || !u.bioCredId || !window.PublicKeyCredential) return (document.getElementById("loginMsg").textContent = "لا توجد بصمة مسجلة لهذا الحساب.");
      try {
        await navigator.credentials.get({ publicKey: { challenge: crypto.getRandomValues(new Uint8Array(16)), timeout: 40000 } });
        db.currentUserId = u.id; save();
        document.getElementById("lockScreen").classList.remove("show");
        renderAll();
      } catch { document.getElementById("loginMsg").textContent = "فشل التحقق بالبصمة."; }
    }

    function saveProfile() {
      const u = curUser();
      u.name = document.getElementById("uName").value.trim() || u.name;
      u.rank = Math.min(5, Math.max(1, Number(document.getElementById("uRank").value) || u.rank));
      const p = document.getElementById("uPin").value.trim();
      if (p) u.pin = p;
      save(); renderAll(); alert("تم حفظ نسختك.");
    }

    function bindCurrentDevice() { curUser().deviceId = DEVICE_ID; save(); renderProfile(); }

    function createUser() {
      const name = prompt("اسم المستخدم الجديد:"); if (!name) return;
      const u = { id: "u" + Date.now(), name: name.trim(), rank: 2, pin: "1111", deviceId: "", bioCredId: "" };
      db.users.push(u); db.currentUserId = u.id; save(); renderAll();
    }

    function addUnit() {
      const name = document.getElementById("nName").value.trim(); if (!name) return;
      const parentId = document.getElementById("nParent").value || null;
      db.units.push({ id: "n" + Date.now(), name, parentId, minControlRank: 5, lat: "", lng: "",
        flags: { attendance: true, gps: false, cameraDisabled: false, deviceVerify: true, reports: true } });
      document.getElementById("nName").value = ""; save(); renderAll();
    }

    function deleteCascade(id) {
      const removeIds = new Set();
      const q = [id];
      while (q.length) { const c = q.shift(); removeIds.add(c); db.units.forEach(x => { if (x.parentId === c) q.push(x.id); }); }
      const bundle = db.units.filter(x => removeIds.has(x.id));
      db.units = db.units.filter(x => !removeIds.has(x.id));
      db.trash.unshift({ time: new Date().toLocaleString("ar"), bundle });
      save(); renderAll();
    }

    function restoreTrash(i) {
      const [item] = db.trash.splice(i, 1);
      item.bundle.forEach(u => { if (!db.units.some(x => x.id === u.id)) db.units.push(u); });
      save(); renderAll();
    }

    function renderBranch(pid) {
      const list = db.units.filter(x => (x.parentId || null) === pid);
      if (!list.length) return "";
      return list.map(u => `
        <div class="node">
          <div class="row">
            <div><strong>${esc(u.name)}</strong> <span class="badge">تحكم رتبة ${u.minControlRank}+</span></div>
            <button class="btn-danger" onclick="deleteCascade('${u.id}')">حذف بالبفروع للسلة</button>
          </div>
          <div class="kids">${renderBranch(u.id)}</div>
        </div>`).join("");
    }

    function canControl(u) { return curUser().rank >= (u.minControlRank || 5); }

    function renderControl() {
      const sel = document.getElementById("cUnit");
      const u = db.units.find(x => x.id === sel.value) || db.units[0];
      if (!u) return;
      sel.value = u.id;
      document.getElementById("cRank").value = u.minControlRank || 5;
      document.getElementById("cLat").value = u.lat || "";
      document.getElementById("cLng").value = u.lng || "";
      const allowed = canControl(u);
      const labels = [
        ["attendance", "الحضور والانصراف"],
        ["gps", "إلزام الموقع الجغرافي (GPS)"],
        ["cameraDisabled", "تعطيل الكاميرا والتصوير (مستقل عن الجهاز)"],
        ["deviceVerify", "ربط والتحقق من الجهاز"],
        ["reports", "التقارير التلقائية والتوقيع المختوم"]
      ];
      document.getElementById("switchesBox").innerHTML =
        `<div class="muted" style="margin-top:8px;">${allowed ? "لديك صلاحية التحكم بهذه الوحدة." : "مقفل: التحكم بيد الطبقة الأعلى فقط."}</div>` +
        labels.map(([k, lbl]) => `
          <div class="switch">
            <span>${lbl}</span>
            <input type="checkbox" ${u.flags[k] ? "checked" : ""} ${allowed ? "" : "disabled"} onchange="toggleFlag('${u.id}','${k}',this.checked)" />
          </div>`).join("");
    }

    function toggleFlag(uid, k, v) {
      const u = db.units.find(x => x.id === uid);
      if (!u || !canControl(u)) return alert("التحكم بيد الطبقة الأعلى فقط.");
      u.flags[k] = v; save();
    }

    function updateUnitRank() {
      const u = db.units.find(x => x.id === document.getElementById("cUnit").value);
      if (!u || !canControl(u)) return alert("غير مسموح بتغيير رتبة التحكم.");
      u.minControlRank = Math.min(5, Math.max(1, Number(document.getElementById("cRank").value) || 5));
      save(); renderAll();
    }

    function saveGeo() {
      const u = db.units.find(x => x.id === document.getElementById("cUnit").value);
      if (!u || !canControl(u)) return alert("غير مسموح بتعديل GPS.");
      u.lat = document.getElementById("cLat").value.trim();
      u.lng = document.getElementById("cLng").value.trim();
      save(); alert("تم حفظ GPS.");
    }

    function renderProfile() {
      const u = curUser();
      document.getElementById("uName").value = u.name;
      document.getElementById("uRank").value = u.rank;
      document.getElementById("uDevice").value = u.deviceId || "غير مربوط (جهازك الحالي: " + DEVICE_ID + ")";
      document.getElementById("sessionInfo").textContent = `المستخدم: ${u.name} | الرتبة: ${u.rank} | الجهاز: ${DEVICE_ID}`;
    }

    function exportState() {
      const a = document.createElement("a");
      a.href = URL.createObjectURL(new Blob([JSON.stringify(db, null, 2)], { type: "application/json" }));
      a.download = "khazna-pro-test.json"; a.click();
    }

    function renderAll() {
      renderProfile();
      const opts = db.units.map(u => `<option value="${u.id}">${esc(u.name)}</option>`).join("");
      const pSel = document.getElementById("nParent"); const pPrev = pSel.value;
      pSel.innerHTML = `<option value="">— جذر رئيسي —</option>` + opts; pSel.value = pPrev;
      const cSel = document.getElementById("cUnit"); const cPrev = cSel.value;
      cSel.innerHTML = opts; if (cPrev) cSel.value = cPrev;
      document.getElementById("treeView").innerHTML = renderBranch(null) || `<div class="muted">لا توجد وحدات.</div>`;
      renderControl();
      document.getElementById("trashBox").innerHTML = db.trash.length
        ? db.trash.map((t, i) => `<div class="card row"><div><strong>${esc(t.bundle[0]?.name || "فرع")}</strong> <span class="muted">(${t.bundle.length} وحدة)</span></div><button class="btn-ok" onclick="restoreTrash(${i})">استعادة</button></div>`).join("")
        : `<div class="muted">السلة فارغة.</div>`;
    }

    lockScreen();
    renderAll();
  </script>
</body>
</html>

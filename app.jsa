// ---------- CONFIG ----------
const BACKEND_URL = "";

// ---------- CATEGORY KEYWORDS (for OCR sorting) ----------
const CATEGORIES = [
  { key: "Thyroid", icon: "💧", cls: "thyroid", kw: ["tsh", "t3", "t4", "thyroid", "thyroxine"] },
  { key: "Blood test", icon: "🧪", cls: "blood", kw: ["hemoglobin", "haemoglobin", "wbc", "rbc", "platelet", "cbc", "blood count"] },
  { key: "X-ray", icon: "🦴", cls: "xray", kw: ["x-ray", "xray", "radiograph", "chest pa", "ap view"] },
  { key: "Cough / respiratory", icon: "🫁", cls: "resp", kw: ["sputum", "cough", "rt-pcr", "covid", "respiratory", "chest infection"] },
];

const DEFAULT_STATE = {
  patients: [
    {
      id: "p1", name: "Ramesh Soni", relation: "Father", self: false, phone: "",
      meds: [
        { id: 1, name: "Metformin", dosage: "500mg", freq: "Twice daily", time: "08:00", qty: 18, mode: "call" },
        { id: 2, name: "Amlodipine", dosage: "5mg", freq: "Once daily", time: "14:00", qty: 4, mode: "call" },
        { id: 3, name: "Atorvastatin", dosage: "10mg", freq: "Once daily", time: "21:00", qty: 22, mode: "sms" },
      ],
      doseState: { 1: "taken" },
    },
    {
      id: "p2", name: "You", relation: "Self-managed", self: true, phone: "",
      meds: [
        { id: 4, name: "Levothyroxine", dosage: "50mcg", freq: "Once daily", time: "07:30", qty: 12, mode: "app" },
        { id: 5, name: "Vitamin D3", dosage: "60000 IU", freq: "Weekly", time: "09:00", qty: 3, mode: "app" },
      ],
      doseState: { 4: "taken" },
    },
  ],
  activePatientId: "p1",
  reports: [
    { id: 1, name: "TSH_Report_July.pdf", category: "Thyroid", source: "Manual upload", date: "2 days ago", text: "TSH: 4.2 mIU/L, T3: 1.1 ng/mL, T4: 8.0 ug/dL" },
    { id: 2, name: "CBC_Full_Panel.pdf", category: "Blood test", source: "Manual upload", date: "5 days ago", text: "Hemoglobin: 13.4 g/dL, WBC: 6800/uL" },
  ],
};

function loadState() {
  try {
    const raw = localStorage.getItem("medreach_state");
    if (raw) return JSON.parse(raw);
  } catch (e) { console.warn("Could not load saved data", e); }
  return JSON.parse(JSON.stringify(DEFAULT_STATE));
}
function saveState() {
  try { localStorage.setItem("medreach_state", JSON.stringify(state)); }
  catch (e) { console.warn("Could not save data", e); }
}

let state = loadState();

function activePatient() {
  return state.patients.find((p) => p.id === state.activePatientId);
}

document.querySelectorAll(".tab").forEach((btn) => {
  btn.addEventListener("click", () => {
    document.querySelectorAll(".tab").forEach((b) => b.classList.remove("active"));
    document.querySelectorAll(".panel").forEach((p) => p.classList.remove("active"));
    btn.classList.add("active");
    document.getElementById("tab-" + btn.dataset.tab).classList.add("active");
  });
});

function renderPatientSelect() {
  const sel = document.getElementById("patientSelect");
  sel.innerHTML = "";
  state.patients.forEach((p) => {
    const opt = document.createElement("option");
    opt.value = p.id;
    opt.textContent = `${p.name} · ${p.relation}`;
    if (p.id === state.activePatientId) opt.selected = true;
    sel.appendChild(opt);
  });
}
document.getElementById("patientSelect").addEventListener("change", (e) => {
  state.activePatientId = e.target.value;
  saveState();
  renderAll();
});

function renderHome() {
  const p = activePatient();
  document.getElementById("patientHeading").textContent = p.name;
  document.getElementById("patientSub").textContent = p.self ? "Self-managed" : `Linked patient · ${p.relation}`;

  const total = p.meds.length;
  const taken = p.meds.filter((m) => p.doseState[m.id] === "taken").length;
  document.getElementById("statProgress").textContent = total ? Math.round((taken / total) * 100) + "%" : "0%";
  document.getElementById("statRefill").textContent = p.meds.length ? Math.min(...p.meds.map((m) => m.qty)) + " left" : "–";

  const list = document.getElementById("scheduleList");
  list.innerHTML = "";
  if (p.meds.length === 0) {
    list.innerHTML = `<p class="sub" style="padding:20px;text-align:center;margin:0;">No medicines yet — add one in the Medicines tab.</p>`;
    return;
  }
  p.meds.forEach((m) => {
    const st = p.doseState[m.id] || "upcoming";
    const row = document.createElement("div");
    row.className = "list-row";
    const iconCls = st === "taken" ? "taken" : st === "missed" ? "missed" : "";
    const icon = st === "taken" ? "✓" : st === "missed" ? "⏱" : "💊";
    let actionHtml;
    if (st === "upcoming" && !p.self && m.mode === "call") {
      actionHtml = `<button class="btn-small call" data-call="${m.id}">Simulate call</button>`;
    } else if (st === "upcoming") {
      actionHtml = `<button class="btn-small mark" data-mark="${m.id}">Mark taken</button>`;
    } else {
      actionHtml = `<span class="pill ${st === "taken" ? "accent" : "danger"}">${st === "taken" ? "Taken" : "Missed"}</span>`;
    }
    row.innerHTML = `
      <div class="list-left">
        <div class="list-icon ${iconCls}">${icon}</div>
        <div>
          <p class="list-title">${m.name} ${m.dosage}</p>
          <p class="list-meta">${m.time} · ${m.mode === "call" ? "phone reminder" : m.mode === "sms" ? "SMS reminder" : "app reminder"}</p>
        </div>
      </div>
      ${actionHtml}
    `;
    list.appendChild(row);
  });

  list.querySelectorAll("[data-call]").forEach((b) => b.addEventListener("click", () => {
    const med = p.meds.find((m) => m.id == b.dataset.call);
    openCallModal(med);
  }));
  list.querySelectorAll("[data-mark]").forEach((b) => b.addEventListener("click", () => {
    p.doseState[b.dataset.mark] = "taken";
    saveState();
    renderAll();
  }));
}

document.getElementById("addMedBtn").addEventListener("click", () => {
  document.getElementById("medForm").classList.toggle("hidden");
});
let selectedMode = "call";
document.querySelectorAll(".mode-btn").forEach((btn) => {
  btn.addEventListener("click", () => {
    document.querySelectorAll(".mode-btn").forEach((b) => b.classList.remove("active"));
    btn.classList.add("active");
    selectedMode = btn.dataset.mode;
  });
});
document.getElementById("medForm").addEventListener("submit", (e) => {
  e.preventDefault();
  const p = activePatient();
  const newMed = {
    id: Date.now(),
    name: document.getElementById("medName").value,
    dosage: document.getElementById("medDosage").value || "—",
    freq: document.getElementById("medFreq").value,
    time: document.getElementById("medTime").value,
    qty: Number(document.getElementById("medQty").value) || 0,
    mode: selectedMode,
  };
  p.meds.push(newMed);
  saveState();
  e.target.reset();
  e.target.classList.add("hidden");
  renderAll();
});

function renderMeds() {
  const p = activePatient();
  document.getElementById("medCount").textContent = `${p.meds.length} medicines scheduled`;
  const list = document.getElementById("medList");
  list.innerHTML = "";
  if (p.meds.length === 0) {
    list.innerHTML = `<p class="sub" style="padding:20px;text-align:center;margin:0;">No medicines added yet.</p>`;
    return;
  }
  p.meds.forEach((m) => {
    const row = document.createElement("div");
    row.className = "list-row";
    const modeLabel = m.mode === "call" ? "Phone" : m.mode === "sms" ? "SMS" : "App";
    row.innerHTML = `
      <div>
        <p class="list-title">${m.name} <span style="color:var(--ink-soft)">${m.dosage}</span></p>
        <p class="list-meta">${m.freq} · ${m.time} · ${m.qty} left</p>
      </div>
      <div style="display:flex;align-items:center;gap:10px;">
        <span class="pill ${m.mode === "call" ? "warn" : "neutral"}">${modeLabel}</span>
        <button class="btn-delete" data-del="${m.id}">🗑</button>
      </div>
    `;
    list.appendChild(row);
  });
  list.querySelectorAll("[data-del]").forEach((b) => b.addEventListener("click", () => {
    p.meds = p.meds.filter((m) => m.id != b.dataset.del);
    delete p.doseState[b.dataset.del];
    saveState();
    renderAll();
  }));
}

const MONTH_PATTERN = ["ok","ok","ok","late","ok","ok","miss","ok","ok","ok","ok","late","ok","ok",
  "ok","ok","miss","ok","ok","ok","late","ok","ok","ok","ok","ok","late","ok"];
function renderInsights() {
  const grid = document.getElementById("calendarGrid");
  grid.innerHTML = "";
  MONTH_PATTERN.forEach((s) => {
    const cell = document.createElement("div");
    cell.className = "cell";
    cell.style.background = s === "ok" ? "var(--teal)" : s === "late" ? "var(--amber)" : "var(--coral)";
    grid.appendChild(cell);
  });
}

function renderLocker() {
  const grid = document.getElementById("catGrid");
  grid.innerHTML = "";
  CATEGORIES.forEach((c) => {
    const count = state.reports.filter((r) => r.category === c.key).length;
    const bg = { thyroid: "var(--teal-pale)", blood: "var(--coral-pale)", xray: "var(--amber-pale)", resp: "var(--teal-pale)" }[c.cls];
    const div = document.createElement("div");
    div.className = "cat-card";
    div.innerHTML = `
      <div class="cat-icon" style="background:${bg}">${c.icon}</div>
      <div>
        <p class="cat-name">${c.key}</p>
        <p class="cat-count">${count} reports</p>
      </div>
    `;
    grid.appendChild(div);
  });

  const list = document.getElementById("reportList");
  list.innerHTML = "";
  if (state.reports.length === 0) {
    list.innerHTML = `<p class="sub" style="padding:20px;text-align:center;margin:0;">No reports uploaded yet.</p>`;
    return;
  }
  state.reports.forEach((r) => {
    const row = document.createElement("div");
    row.className = "list-row";
    row.innerHTML = `
      <div class="list-left">
        <span style="font-size:17px;">📄</span>
        <div>
          <p class="list-title">${r.name}</p>
          <p class="list-meta">${r.source} · ${r.date}</p>
        </div>
      </div>
      ${r.category ? `<span class="pill accent">${r.category}</span>` : `<span class="pill neutral">Tap to label</span>`}
    `;
    row.title = r.text || "";
    list.appendChild(row);
  });
}

let currentCallMed = null;
function openCallModal(med) {
  currentCallMed = med;
  document.getElementById("callModalText").textContent = `"Press 1 if you've taken ${med.name}, press 2 if not."`;
  document.getElementById("callResult").textContent = "";
  document.getElementById("callDone").disabled = true;
  document.getElementById("callModal").classList.remove("hidden");

  if (BACKEND_URL) {
    const p = activePatient();
    fetch(`${BACKEND_URL}/call`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ phone: p.phone, medName: med.name }),
    }).catch((err) => console.warn("Real call request failed (check BACKEND_URL and phone number):", err));
  }
}
let pendingPress = null;
document.getElementById("press1").addEventListener("click", () => {
  pendingPress = "taken";
  document.getElementById("callResult").textContent = "Logged as taken — dashboard updated";
  document.getElementById("callResult").style.color = "var(--teal-deep)";
  document.getElementById("callDone").disabled = false;
});
document.getElementById("press2").addEventListener("click", () => {
  pendingPress = "missed";
  document.getElementById("callResult").textContent = "Logged as missed — follow-up call in 1 hour";
  document.getElementById("callResult").style.color = "var(--coral-deep)";
  document.getElementById("callDone").disabled = false;
});
document.getElementById("callDone").addEventListener("click", () => {
  if (currentCallMed && pendingPress) {
    activePatient().doseState[currentCallMed.id] = pendingPress;
    saveState();
    renderAll();
  }
  closeCallModal();
});
document.getElementById("closeCallModal").addEventListener("click", closeCallModal);
function closeCallModal() {
  document.getElementById("callModal").classList.add("hidden");
  currentCallMed = null;
  pendingPress = null;
}

document.getElementById("uploadBtn").addEventListener("click", () => {
  document.getElementById("fileInput").click();
});
document.getElementById("fileInput").addEventListener("change", async (e) => {
  const file = e.target.files[0];
  if (!file) return;
  runOCR(file);
  e.target.value = "";
});

async function runOCR(file) {
  const modal = document.getElementById("uploadModal");
  const status = document.getElementById("ocrStatus");
  const progressFill = document.getElementById("ocrProgress");
  const resultBox = document.getElementById("ocrResult");
  resultBox.classList.add("hidden");
  progressFill.style.width = "0%";
  status.textContent = "Starting…";
  modal.classList.remove("hidden");

  if (file.type === "application/pdf") {
    finishUpload(file.name, "Blood test", "Could not read PDF text in this simple version — sorted as a guess. Open it to confirm.", false);
    return;
  }

  try {
    const { data } = await Tesseract.recognize(file, "eng", {
      logger: (m) => {
        if (m.status === "recognizing text") {
          status.textContent = "Reading text…";
          progressFill.style.width = Math.round(m.progress * 100) + "%";
        } else {
          status.textContent = m.status;
        }
      },
    });
    const text = (data.text || "").toLowerCase();
    let matchedCat = null;
    for (const cat of CATEGORIES) {
      if (cat.kw.some((k) => text.includes(k))) { matchedCat = cat.key; break; }
    }
    const confident = !!matchedCat && text.trim().length > 15;
    finishUpload(file.name, matchedCat, data.text, confident);
  } catch (err) {
    console.error(err);
    finishUpload(file.name, null, "Could not read this image clearly.", false);
  }
}

let pendingReport = null;
function finishUpload(name, category, text, confident) {
  pendingReport = { id: Date.now(), name, category: confident ? category : null, source: "Uploaded", date: "just now", text };
  document.getElementById("ocrProgress").style.width = "100%";
  document.getElementById("ocrStatus").textContent = "Done";
  const resultBox = document.getElementById("ocrResult");
  const resultText = document.getElementById("ocrResultText");
  resultText.textContent = confident
    ? `Sorted as ${category}`
    : "Couldn't confidently sort this one — it will be added as \"needs manual label\", you can tag it yourself.";
  resultBox.classList.remove("hidden");
}
document.getElementById("ocrConfirm").addEventListener("click", () => {
  if (pendingReport) {
    state.reports.unshift(pendingReport);
    saveState();
  }
  document.getElementById("uploadModal").classList.add("hidden");
  pendingReport = null;
  renderAll();
});
document.getElementById("closeUploadModal").addEventListener("click", () => {
  document.getElementById("uploadModal").classList.add("hidden");
  pendingReport = null;
});

function renderAll() {
  renderPatientSelect();
  renderHome();
  renderMeds();
  renderInsights();
  renderLocker();
}
renderAll();

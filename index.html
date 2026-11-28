<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>PS2 PNACH Studio & ISO Scanner</title>
  <style>
    :root {
      --bg: #090d16;
      --card-bg: rgba(19, 27, 43, 0.7);
      --border: rgba(59, 130, 246, 0.2);
      --border-hover: rgba(59, 130, 246, 0.6);
      --primary: #3b82f6;
      --primary-hover: #2563eb;
      --accent: #10b981;
      --text: #f8fafc;
      --muted: #94a3b8;
    }

    * { box-sizing: border-box; font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; }

    body {
      margin: 0; padding: 20px 12px;
      background: var(--bg);
      background-image: 
        radial-gradient(circle at 10% 20%, rgba(59, 130, 246, 0.08) 0%, transparent 40%),
        radial-gradient(circle at 90% 80%, rgba(16, 185, 129, 0.05) 0%, transparent 40%);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .app-container {
      width: 100%;
      max-width: 650px;
    }

    header {
      text-align: center;
      margin-bottom: 24px;
    }

    header h1 {
      font-size: 1.6rem;
      margin: 0;
      background: linear-gradient(135deg, #60a5fa, #34d399);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      font-weight: 800;
      letter-spacing: -0.5px;
    }

    header p {
      margin: 6px 0 0;
      font-size: 0.85rem;
      color: var(--muted);
    }

    .card {
      background: var(--card-bg);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 20px;
      margin-bottom: 16px;
      box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
      transition: border-color 0.3s;
    }

    .card:hover {
      border-color: var(--border-hover);
    }

    .card-title {
      font-size: 0.95rem;
      font-weight: 700;
      margin-bottom: 14px;
      display: flex;
      align-items: center;
      gap: 8px;
      color: #e2e8f0;
      letter-spacing: 0.3px;
    }

    /* Custom File Dropzone */
    .dropzone {
      border: 2px dashed rgba(59, 130, 246, 0.3);
      background: rgba(59, 130, 246, 0.03);
      padding: 24px 16px;
      text-align: center;
      border-radius: 12px;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .dropzone:hover {
      border-color: var(--primary);
      background: rgba(59, 130, 246, 0.08);
    }

    input[type="file"] { display: none; }

    .file-status {
      margin-top: 10px;
      font-size: 0.85rem;
      color: var(--accent);
      word-break: break-all;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      margin-top: 14px;
    }

    @media (max-width: 480px) {
      .grid-2 { grid-template-columns: 1fr; }
    }

    .input-group {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    label {
      font-size: 0.75rem;
      color: var(--muted);
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }

    input[type="text"], select, textarea {
      width: 100%;
      background: rgba(10, 15, 26, 0.8);
      border: 1px solid var(--border);
      color: var(--text);
      padding: 11px 14px;
      border-radius: 10px;
      font-size: 0.9rem;
      outline: none;
      transition: border-color 0.2s, box-shadow 0.2s;
    }

    input[type="text"]:focus, select:focus, textarea:focus {
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.15);
    }

    textarea {
      font-family: 'Courier New', Courier, monospace;
      min-height: 160px;
      resize: vertical;
      font-size: 0.85rem;
      line-height: 1.4;
    }

    .btn {
      width: 100%;
      padding: 13px;
      border: none;
      border-radius: 10px;
      font-size: 0.95rem;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.2s;
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 8px;
    }

    .btn-primary {
      background: linear-gradient(135deg, #3b82f6, #2563eb);
      color: white;
      box-shadow: 0 4px 14px rgba(59, 130, 246, 0.4);
    }

    .btn-primary:hover {
      background: linear-gradient(135deg, #2563eb, #1d4ed8);
      box-shadow: 0 6px 20px rgba(59, 130, 246, 0.6);
      transform: translateY(-1px);
    }

    .btn-secondary {
      background: rgba(255, 255, 255, 0.05);
      border: 1px solid var(--border);
      color: #cbd5e1;
      margin-top: 8px;
    }

    .btn-secondary:hover {
      background: rgba(255, 255, 255, 0.1);
      color: #fff;
    }

    .preview-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 8px;
    }

    .filename-tag {
      font-family: monospace;
      font-size: 0.85rem;
      color: var(--accent);
      background: rgba(16, 185, 129, 0.1);
      padding: 2px 8px;
      border-radius: 6px;
      border: 1px solid rgba(16, 185, 129, 0.2);
    }
  </style>
</head>
<body>

<div class="app-container">
  <header>
    <h1>⚡ PS2 .PNACH Studio</h1>
    <p>เครื่องมือสร้างและจัดการไฟล์สูตรโกง AetherSX2 / PCSX2 บนมือถือ</p>
  </header>

  <!-- ส่วนเลือกไฟล์ ISO -->
  <div class="card">
    <div class="card-title">📂 1. เลือกไฟล์เกม ISO</div>
    <label class="dropzone" for="isoInput">
      <div style="font-size: 1.8rem; margin-bottom: 4px;">🎮</div>
      <strong style="font-size: 0.9rem;">แตะเพื่อเลือกไฟล์เกม (.iso / .bin)</strong>
      <div style="font-size: 0.75rem; color: var(--muted); margin-top: 4px;">รองรับการอ่านชื่อและขนาดไฟล์เบื้องต้นในเครื่อง</div>
    </label>
    <input type="file" id="isoInput" accept=".iso,.bin">
    <div id="fileStatus" class="file-status">ยังไม่ได้เลือกไฟล์ ISO</div>

    <div class="grid-2">
      <div class="input-group">
        <label>Game Serial</label>
        <input type="text" id="serialInput" value="SLUS-20946" placeholder="เช่น SLUS-20946">
      </div>
      <div class="input-group">
        <label>CRC32 Code</label>
        <input type="text" id="crcInput" value="F0A235B4" placeholder="เช่น F0A235B4">
      </div>
    </div>
  </div>

  <!-- ส่วนเลือกเกมตัวอย่าง -->
  <div class="card">
    <div class="card-title">⚡ 2. เลือกสูตรสำเร็จรูป (Preset)</div>
    <div class="input-group">
      <select id="gamePreset">
        <option value="">-- เลือกเกมเพื่อโหลดสูตรด่วน --</option>
        <option value="gta_sa">Grand Theft Auto: San Andreas</option>
        <option value="gow2">God of War II</option>
        <option value="re4">Resident Evil 4</option>
      </select>
    </div>
  </div>

  <!-- ส่วนแสดงผลและดาวน์โหลด -->
  <div class="card">
    <div class="preview-header">
      <div class="card-title" style="margin-bottom:0;">📝 3. โค้ด PNACH</div>
      <div id="fileNameTag" class="filename-tag">F0A235B4.pnach</div>
    </div>
    <div style="margin-bottom: 8px;"></div>
    <div class="input-group">
      <textarea id="pnachOutput" placeholder="โค้ดสูตรจะแสดงผลที่นี่..."></textarea>
    </div>

    <div style="margin-top: 14px;">
      <button class="btn btn-primary" onclick="downloadPnach()">⬇️ ดาวน์โหลดไฟล์ .PNACH</button>
      <button class="btn btn-secondary" onclick="copyCode()">📋 คัดลอกโค้ดทั้งหมด</button>
    </div>
  </div>
</div>

<script>
  const PRESET_DB = {
    gta_sa: {
      title: "Grand Theft Auto: San Andreas",
      serial: "SLUS-20946",
      crc: "F0A235B4",
      codes: [
        "// Max Money",
        "patch=1,EE,2076B2C0,extended,3B9AC9FF",
        "// Infinite Health",
        "patch=1,EE,2024C1D0,extended,00000000"
      ]
    },
    gow2: {
      title: "God of War II",
      serial: "SCUS-97481",
      crc: "2F123FD8",
      codes: [
        "// Infinite Health",
        "patch=1,EE,201B74B8,extended,00000000",
        "// Max Red Orbs",
        "patch=1,EE,203367E4,extended,000F423F"
      ]
    },
    re4: {
      title: "Resident Evil 4",
      serial: "SLUS-21134",
      crc: "9D32A7B5",
      codes: [
        "// Infinite Ammo",
        "patch=1,EE,201A3B40,extended,00000000"
      ]
    }
  };

  const isoInput = document.getElementById('isoInput');
  const fileStatus = document.getElementById('fileStatus');
  const serialInput = document.getElementById('serialInput');
  const crcInput = document.getElementById('crcInput');
  const gamePreset = document.getElementById('gamePreset');
  const pnachOutput = document.getElementById('pnachOutput');
  const fileNameTag = document.getElementById('fileNameTag');

  let currentGameTitle = "Custom PS2 Game";

  isoInput.addEventListener('change', (e) => {
    const file = e.target.files[0];
    if (!file) return;
    const sizeMB = (file.size / (1024 * 1024)).toFixed(2);
    fileStatus.innerHTML = `✅ เลือกไฟล์สำเร็จ: <b>${file.name}</b> (${sizeMB} MB)`;
    currentGameTitle = file.name.replace(/\.[^/.]+$/, "");
    updatePnachText();
  });

  gamePreset.addEventListener('change', () => {
    const key = gamePreset.value;
    if (!key || !PRESET_DB[key]) return;
    const game = PRESET_DB[key];
    currentGameTitle = game.title;
    serialInput.value = game.serial;
    crcInput.value = game.crc;
    pnachOutput.value = [
      `gametitle=${game.title} [${game.serial}]`,
      `comment=Generated by PS2 PNACH Studio`,
      ``,
      ...game.codes
    ].join('\n');
    updateFileName();
  });

  function updateFileName() {
    const crc = (crcInput.value.trim() || "00000000").toUpperCase();
    fileNameTag.textContent = `${crc}.pnach`;
  }

  function updatePnachText() {
    updateFileName();
    if (!gamePreset.value) {
      pnachOutput.value = [
        `gametitle=${currentGameTitle} [${serialInput.value}]`,
        `comment=Custom PNACH file`,
        ``,
        `// วางโค้ดสูตรของคุณที่นี่`,
        `// patch=1,EE,XXXXXXXX,extended,YYYYYYYY`
      ].join('\n');
    }
  }

  serialInput.addEventListener('input', updatePnachText);
  crcInput.addEventListener('input', updatePnachText);

  function downloadPnach() {
    const crc = (crcInput.value.trim() || "00000000").replace(/[^0-9A-F]/gi, '');
    const blob = new Blob([pnachOutput.value], { type: 'text/plain;charset=utf-8' });
    const a = document.createElement('a');
    a.href = URL.createObjectURL(blob);
    a.download = `${crc}.pnach`;
    a.click();
  }

  function copyCode() {
    navigator.clipboard.writeText(pnachOutput.value);
    alert("คัดลอกโค้ด .pnach เรียบร้อยแล้ว!");
  }

  updatePnachText();
</script>

</body>
</html>

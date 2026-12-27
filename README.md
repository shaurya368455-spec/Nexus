# Nexus
// tools.js - Interactive Client-Side Utility Suite
function renderToolWorkspace(id) {
  const ws = document.getElementById("toolWorkspace");

  if (id === "compressor") {
    ws.innerHTML = `
      <h3>🗜️ Photo Compressor</h3>
      <label>Upload Image (JPG, PNG, WebP)</label>
      <input type="file" id="compFile" accept="image/*" />
      <div class="tool-row">
        <div><label>Quality: <span id="compQualVal">70</span>%</label><input type="range" id="compQual" min="10" max="100" value="70" /></div>
        <div><label>Output Format</label><select id="compFmt"><option value="image/jpeg">JPG</option><option value="image/webp">WebP</option><option value="image/png">PNG</option></select></div>
      </div>
      <button class="btn-primary" id="compRun" style="margin-top:12px;">Compress Image</button>
      <div id="compResult" class="muted" style="margin-top:12px;"></div>
    `;
    let origFile = null;
    document.getElementById("compFile").onchange = e => origFile = e.target.files[0];
    document.getElementById("compQual").oninput = e => document.getElementById("compQualVal").textContent = e.target.value;
    document.getElementById("compRun").onclick = () => {
      if (!origFile) return;
      const img = new Image();
      img.onload = () => {
        const canvas = document.createElement("canvas");
        canvas.width = img.width; canvas.height = img.height;
        canvas.getContext("2d").drawImage(img, 0, 0);
        const fmt = document.getElementById("compFmt").value;
        const qual = document.getElementById("compQual").value / 100;
        canvas.toBlob(blob => {
          const url = URL.createObjectURL(blob);
          const origKB = (origFile.size / 1024).toFixed(1);
          const newKB = (blob.size / 1024).toFixed(1);
          document.getElementById("compResult").innerHTML = `
            <p>Original: <b>${origKB} KB</b> → Compressed: <b style="color:#22d3ee">${newKB} KB</b></p>
            <a href="${url}" download="compressed.${fmt.split('/')[1]}" class="btn-secondary" style="display:inline-block;margin-top:8px;text-decoration:none;">Download Image</a>
          `;
        }, fmt, qual);
      };
      img.src = URL.createObjectURL(origFile);
    };
  }

  else if (id === "editor") {
    ws.innerHTML = `
      <h3>🎨 Photo Editor</h3>
      <input type="file" id="edFile" accept="image/*" />
      <div class="tool-row">
        <div><label>Brightness</label><input type="range" id="edBright" min="50" max="150" value="100" /></div>
        <div><label>Contrast</label><input type="range" id="edCont" min="50" max="150" value="100" /></div>
        <div><label>Saturation</label><input type="range" id="edSat" min="0" max="200" value="100" /></div>
        <div><label>Filter</label><select id="edFilter"><option value="">None</option><option value="grayscale(100%)">Grayscale</option><option value="sepia(100%)">Sepia</option><option value="blur(3px)">Blur</option></select></div>
      </div>
      <div class="tool-row">
        <div><label>Text Overlay</label><input type="text" id="edText" placeholder="Optional watermark..." /></div>
        <div style="display:flex;align-items:end;gap:8px;">
          <button class="btn-secondary" id="edRotate">↻ Rotate 90°</button>
          <button class="btn-primary" id="edDownload">Export PNG</button>
        </div>
      </div>
      <canvas id="edCanvas" class="preview-canvas"></canvas>
    `;
    let img = new Image(), angle = 0;
    const canvas = document.getElementById("edCanvas"), ctx = canvas.getContext("2d");
    const draw = () => {
      if (!img.src) return;
      const rad = (angle * Math.PI) / 180;
      const swap = angle % 180 !== 0;
      canvas.width = swap ? img.height : img.width;
      canvas.height = swap ? img.width : img.height;
      ctx.filter = `brightness(${edBright.value}%) contrast(${edCont.value}%) saturate(${edSat.value}%) ${edFilter.value}`;
      ctx.save();
      ctx.translate(canvas.width / 2, canvas.height / 2);
      ctx.rotate(rad);
      ctx.drawImage(img, -img.width / 2, -img.height / 2);
      ctx.restore();
      const txt = document.getElementById("edText").value;
      if (txt) {
        ctx.filter = "none";
        ctx.font = "bold 36px Inter, sans-serif";
        ctx.fillStyle = "#ffffff";
        ctx.fillText(txt, 24, canvas.height - 28);
      }
    };
    document.getElementById("edFile").onchange = e => { img.onload = draw; img.src = URL.createObjectURL(e.target.files[0]); };
    ["edBright", "edCont", "edSat", "edFilter", "edText"].forEach(k => document.getElementById(k).oninput = draw);
    document.getElementById("edRotate").onclick = () => { angle = (angle + 90) % 360; draw(); };
    document.getElementById("edDownload").onclick = () => {
      const a = document.createElement("a"); a.download = "edited.png"; a.href = canvas.toDataURL("image/png"); a.click();
    };
  }

  else if (id === "codegen") {
    ws.innerHTML = `
      <h3>💻 Code Generator</h3>
      <div class="tool-row">
        <div><label>Language</label><select id="cgLang"><option value="html">HTML/CSS Card</option><option value="js">JavaScript Fetch</option><option value="python">Python FastAPI</option><option value="sql">SQL Table</option></select></div>
        <div><label>Component / Function Name</label><input type="text" id="cgName" value="MyFeature" /></div>
      </div>
      <div style="margin-top:12px;display:flex;gap:8px;">
        <button class="btn-primary" id="cgGen">Generate Code</button>
        <button class="btn-secondary" id="cgCopy">Copy</button>
      </div>
      <pre class="code-output" id="cgOut">// Select a language and click Generate</pre>
    `;
    const generate = () => {
      const n = document.getElementById("cgName").value || "Example";
      const l = document.getElementById("cgLang").value;
      const snippets = {
        html: `<div class="card">\n  <h3>${n}</h3>\n  <p>AI-powered component ready to style.</p>\n</div>`,
        js: `async function fetch${n}(url) {\n  const res = await fetch(url);\n  if (!res.ok) throw new Error("Request failed");\n  return await res.json();\n}`,
        python: `from fastapi import FastAPI\n\napp = FastAPI()\n\n@app.get("/${n.toLowerCase()}")\ndef get_${n.toLowerCase()}():\n    return {"status": "ok", "feature": "${n}"}`,
        sql: `CREATE TABLE ${n.toLowerCase()} (\n  id SERIAL PRIMARY KEY,\n  name VARCHAR(120) NOT NULL,\n  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP\n);`
      };
      document.getElementById("cgOut").textContent = snippets[l];
    };
    document.getElementById("cgGen").onclick = generate;
    document.getElementById("cgCopy").onclick = () => navigator.clipboard.writeText(document.getElementById("cgOut").textContent);
    generate();
  }

  else if (id === "qrcode") {
    ws.innerHTML = `
      <h3>📱 QR Code Generator</h3>
      <label>URL or Text</label>
      <input type="text" id="qrText" value="https://example.com" />
      <button class="btn-primary" id="qrGen" style="margin-top:12px;">Generate QR</button>
      <div id="qrBox" style="margin-top:16px;background:#fff;padding:14px;display:inline-block;border-radius:10px;"></div>
    `;
    const makeQR = () => {
      const box = document.getElementById("qrBox"); box.innerHTML = "";
      if (window.QRCode) new QRCode(box, { text: document.getElementById("qrText").value || " ", width: 160, height: 160 });
    };
    document.getElementById("qrGen").onclick = makeQR;
    makeQR();
  }

  else if (id === "json") {
    ws.innerHTML = `
      <h3>🧩 JSON Formatter & Validator</h3>
      <textarea id="jsonIn" rows="7" placeholder='{"hello":"world"}'>{"project":"NeuralHub","tools":8,"ai":true}</textarea>
      <div style="margin-top:10px;display:flex;gap:8px;">
        <button class="btn-primary" id="jsonBeautify">Beautify</button>
        <button class="btn-secondary" id="jsonMinify">Minify</button>
      </div>
      <pre class="code-output" id="jsonOut"></pre>
    `;
    const run = pretty => {
      try {
        const parsed = JSON.parse(document.getElementById("jsonIn").value);
        document.getElementById("jsonOut").textContent = JSON.stringify(parsed, null, pretty ? 2 : 0);
      } catch (e) { document.getElementById("jsonOut").textContent = "Invalid JSON: " + e.message; }
    };
    document.getElementById("jsonBeautify").onclick = () => run(true);
    document.getElementById("jsonMinify").onclick = () => run(false);
    run(true);
  }

  else if (id === "password") {
    ws.innerHTML = `
      <h3>🔐 Password Generator</h3>
      <label>Length: <span id="pwLenVal">16</span></label>
      <input type="range" id="pwLen" min="8" max="40" value="16" />
      <div style="margin-top:12px;display:flex;gap:8px;">
        <button class="btn-primary" id="pwGen">Generate Password</button>
        <button class="btn-secondary" id="pwCopy">Copy</button>
      </div>
      <pre class="code-output" id="pwOut"></pre>
    `;
    const chars = "ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz23456789!@#$%^&*_-+=";
    const gen = () => {
      const len = +document.getElementById("pwLen").value;
      document.getElementById("pwLenVal").textContent = len;
      let out = "";
      for (let i = 0; i < len; i++) out += chars[Math.floor(Math.random() * chars.length)];
      document.getElementById("pwOut").textContent = out;
    };
    document.getElementById("pwLen").oninput = gen;
    document.getElementById("pwGen").onclick = gen;
    document.getElementById("pwCopy").onclick = () => navigator.clipboard.writeText(document.getElementById("pwOut").textContent);
    gen();
  }

  else if (id === "prompt") {
    ws.innerHTML = `
      <h3>✨ AI Prompt Builder & Text Helper</h3>
      <div class="tool-row">
        <div><label>Role</label><input type="text" id="prRole" value="Senior Software Engineer" /></div>
        <div><label>Tone</label><select id="prTone"><option>Concise</option><option>Detailed</option><option>Beginner-friendly</option></select></div>
      </div>
      <label>Task / Text</label>
      <textarea id="prTask" rows="4" placeholder="Describe what you want the AI to do..."></textarea>
      <div style="margin-top:10px;display:flex;gap:8px;flex-wrap:wrap;">
        <button class="btn-primary" id="prBuild">Build Prompt</button>
        <button class="btn-secondary" id="prUpper">UPPERCASE</button>
        <button class="btn-secondary" id="prLower">lowercase</button>
      </div>
      <p class="muted small" id="prStats">Words: 0 | Characters: 0</p>
      <pre class="code-output" id="prOut"></pre>
    `;
    const updateStats = () => {
      const t = document.getElementById("prTask").value;
      const w = t.trim() ? t.trim().split(/\s+/).length : 0;
      document.getElementById("prStats").textContent = `Words: ${w} | Characters: ${t.length}`;
    };
    document.getElementById("prTask").oninput = updateStats;
    document.getElementById("prBuild").onclick = () => {
      document.getElementById("prOut").textContent =
        `Act as a ${prRole.value}. Respond in a ${prTone.value.toLowerCase()} tone.\n\nTask:\n${prTask.value}`;
    };
    document.getElementById("prUpper").onclick = () => { prTask.value = prTask.value.toUpperCase(); updateStats(); };
    document.getElementById("prLower").onclick = () => { prTask.value = prTask.value.toLowerCase(); updateStats(); };
  }

  else if (id === "gradient") {
    ws.innerHTML = `
      <h3>🌈 CSS Gradient Studio</h3>
      <div class="tool-row">
        <div><label>Color 1</label><input type="color" id="grC1" value="#6366f1" /></div>
        <div><label>Color 2</label><input type="color" id="grC2" value="#22d3ee" /></div>
        <div><label>Angle: <span id="grAngVal">135</span>°</label><input type="range" id="grAng" min="0" max="360" value="135" /></div>
      </div>
      <div id="grPreview" style="height:120px;border-radius:12px;margin-top:14px;border:1px solid rgba(255,255,255,0.15);"></div>
      <pre class="code-output" id="grOut"></pre>
    `;
    const draw = () => {
      const css = `linear-gradient(${grAng.value}deg, ${grC1.value}, ${grC2.value})`;
      document.getElementById("grAngVal").textContent = grAng.value;
      document.getElementById("grPreview").style.background = css;
      document.getElementById("grOut").textContent = `background: ${css};`;
    };
    ["grC1", "grC2", "grAng"].forEach(k => document.getElementById(k).oninput = draw);
    draw();
  }
}

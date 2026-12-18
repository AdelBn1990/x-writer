<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>كاتب X الخاص</title>
  <style>
    :root {
      --bg: #0f1115;
      --card: #181b22;
      --border: #2a2f3a;
      --text: #f1f3f5;
      --muted: #9aa0a6;
      --accent: #1d9bf0;
      --success: #00ba7c;
    }
    * { box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Tahoma, Arial, sans-serif; }
    body {
      margin: 0; padding: 16px; background: var(--bg); color: var(--text);
      max-width: 680px; margin-inline: auto; line-height: 1.6;
    }
    header {
      display: flex; justify-content: space-between; align-items: center;
      margin-bottom: 16px; padding-bottom: 12px; border-bottom: 1px solid var(--border);
    }
    h1 { font-size: 18px; margin: 0; }
    .btn-small {
      background: var(--card); color: var(--text); border: 1px solid var(--border);
      padding: 6px 12px; border-radius: 8px; font-size: 13px; cursor: pointer;
    }
    .panel {
      background: var(--card); border: 1px solid var(--border);
      border-radius: 12px; padding: 14px; margin-bottom: 14px;
    }
    .hidden { display: none; }
    label { display: block; font-size: 13px; color: var(--muted); margin-bottom: 6px; }
    input[type="password"], textarea, select {
      width: 100%; background: var(--bg); color: var(--text);
      border: 1px solid var(--border); border-radius: 10px; padding: 12px;
      font-size: 15px; outline: none; margin-bottom: 10px;
    }
    textarea { resize: vertical; min-height: 110px; }
    .modes {
      display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin-bottom: 12px;
    }
    .mode-btn {
      background: var(--bg); color: var(--muted); border: 1px solid var(--border);
      padding: 10px 6px; border-radius: 10px; font-size: 13px; cursor: pointer; text-align: center;
    }
    .mode-btn.active {
      background: var(--accent); color: #fff; border-color: var(--accent); font-weight: bold;
    }
    .btn-primary {
      width: 100%; background: var(--accent); color: #fff; border: none;
      padding: 13px; border-radius: 10px; font-size: 16px; font-weight: bold; cursor: pointer;
    }
    .btn-primary:disabled { opacity: 0.5; cursor: not-allowed; }
    .output-box {
      white-space: pre-wrap; background: var(--bg); border: 1px solid var(--border);
      border-radius: 10px; padding: 14px; min-height: 120px; font-size: 16px; line-height: 1.8;
    }
    .actions { display: flex; gap: 8px; margin-top: 10px; }
    .btn-copy {
      flex: 1; background: var(--success); color: #fff; border: none;
      padding: 11px; border-radius: 10px; font-size: 15px; font-weight: bold; cursor: pointer;
    }
    .status { font-size: 12px; color: var(--muted); margin-top: 6px; text-align: center; }
  </style>
</head>
<body>

  <header>
    <h1>كاتب X الخاص</h1>
    <button class="btn-small" onclick="toggleSettings()">الإعدادات / المفتاح</button>
  </header>

  <div id="settingsPanel" class="panel hidden">
    <label>مفتاح Google AI Studio (يحفظ في جوالك فقط):</label>
    <input type="password" id="apiKeyInput" placeholder="الصق المفتاح هنا...">
    
    <label>النموذج:</label>
    <select id="modelSelect">
      <option value="gemini-2.5-flash">Gemini 2.5 Flash (سريع وحدود مجانية عالية)</option>
      <option value="gemini-2.5-pro">Gemini 2.5 Pro (أعمق في التحليل)</option>
    </select>

    <button class="btn-primary" onclick="saveSettings()">حفظ الإعدادات</button>
  </div>

  <div class="panel">
    <label>اختر نوع الصياغة:</label>
    <div class="modes">
      <button class="mode-btn active" onclick="setMode('saudi', this)">رد سعودي مباشر</button>
      <button class="mode-btn" onclick="setMode('rebuttal', this)">رد فصحى حازم</button>
      <button class="mode-btn" onclick="setMode('article', this)">مقال ٨ أسطر</button>
    </div>

    <label>الصق التغريدة أو الفكرة هنا:</label>
    <textarea id="userInput" placeholder="الصق الكلام اللي تبي ترد عليه أو تكتب عنه..."></textarea>

    <button id="generateBtn" class="btn-primary" onclick="generate()">اكتب بأسلوبي</button>
    <div id="statusMsg" class="status"></div>
  </div>

  <div id="resultPanel" class="panel hidden">
    <label>النص الجاهز للنسخ:</label>
    <div id="outputBox" class="output-box"></div>
    <div class="actions">
      <button class="btn-copy" onclick="copyResult()">نسخ النص</button>
      <button class="btn-small" onclick="clearAll()">مسح</button>
    </div>
  </div>

  <script>
    let currentMode = 'saudi';

    const BASE_RULES = `أنت كاتب محتوى لمنصة X تكتب بنبرة مجرّب واثق لا يبرر ولا يعتذر.
الممنوعات الصارمة:
- ممنوع الإيموجي نهائياً.
- ممنوع المقدمات أو الشرح (اكتب النص النهائي فقط).
- ممنوع كلمات الاحتمال والتردد (ربما، قد، أحياناً، غالباً، لعل).
- ممنوع كليشيهات الذكاء الاصطناعي (مما لا شك فيه، من الجدير بالذكر، في الختام، خلاصة القول، شماعة، مغالطات، في عالم يتسارع).
- افصل الفقرات بسطر فارغ لسهولة القراءة على الجوال.
- التزم بالصلاة على النبي ﷺ عند ذكره.`;

    const MODE_INSTRUCTIONS = {
      saudi: `${BASE_RULES}
النمط المطلوب: رد بلهجة سعودية بيضاء متماسكة ومباشرة (مثل: للمعلومية، الشاهد، على طاري، وصلت؟). اضرب أصل الفكرة مباشرة بدون شتائم واختم بجملة حاسمة أو سؤال استنكاري قصير.`,
      rebuttal: `${BASE_RULES}
النمط المطلوب: رد حازم بفصحى بيضاء رصينة من ٤ أسطر فقط:
- مقطع من ٣ أسطر (السطر ١ و٢ ينتهيان بفاصلة ، والسطر ٣ بدون أي علامة ترقيم في نهايته).
- سطر فارغ.
- سطر ختامي واحد حاسم (تضاد متوازن أو سؤال تقريري) بدون أي علامة ترقيم في نهايته.`,
      article: `${BASE_RULES}
النمط المطلوب: مقال تحليلي بفصحى بيضاء رصينة من ٨ أسطر بهذا الترتيب الدقيق:
- مقطع من ٣ أسطر (السطر ١ و٢ ينتهيان بفاصلة ، والسطر ٣ بدون علامة ترقيم).
- سطر فارغ ثم سطر منفرد (قاعدة ذهبية) بدون علامة ترقيم.
- سطر فارغ ثم مقطع من ٣ أسطر (يبدأ برابط مثل: والواقع أن، والحقيقة أن) السطر ١ و٢ بفاصلة ، والسطر ٣ بدون علامة ترقيم.
- سطر فارغ ثم سطر ختامي قصير من شطرين بينهما فاصلة ، وبدون علامة ترقيم في نهايته.`
    };

    window.onload = () => {
      const savedKey = localStorage.getItem('gemini_api_key');
      const savedModel = localStorage.getItem('gemini_model') || 'gemini-2.5-flash';
      document.getElementById('modelSelect').value = savedModel;
      if (savedKey) {
        document.getElementById('apiKeyInput').value = savedKey;
      } else {
        document.getElementById('settingsPanel').classList.remove('hidden');
      }
    };

    function toggleSettings() {
      document.getElementById('settingsPanel').classList.toggle('hidden');
    }

    function saveSettings() {
      const key = document.getElementById('apiKeyInput').value.trim();
      const model = document.getElementById('modelSelect').value;
      if (!key) { alert('الرجاء لصق المفتاح أولاً'); return; }
      localStorage.setItem('gemini_api_key', key);
      localStorage.setItem('gemini_model', model);
      document.getElementById('settingsPanel').classList.add('hidden');
      document.getElementById('statusMsg').innerText = 'تم حفظ الإعدادات بنجاح.';
    }

    function setMode(mode, btn) {
      currentMode = mode;
      document.querySelectorAll('.mode-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
    }

    async function generate() {
      const apiKey = localStorage.getItem('gemini_api_key');
      const model = localStorage.getItem('gemini_model') || 'gemini-2.5-flash';
      const text = document.getElementById('userInput').value.trim();

      if (!apiKey) {
        alert('الرجاء إضافة مفتاح Google AI Studio في الإعدادات أولاً.');
        document.getElementById('settingsPanel').classList.remove('hidden');
        return;
      }
      if (!text) { alert('الصق النص أو الفكرة أولاً.'); return; }

      const btn = document.getElementById('generateBtn');
      const status = document.getElementById('statusMsg');
      btn.disabled = true;
      btn.innerText = 'جاري الصياغة...';
      status.innerText = '';

      try {
        const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/${model}:generateContent?key=${apiKey}`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            system_instruction: { parts: [{ text: MODE_INSTRUCTIONS[currentMode] }] },
            contents: [{ parts: [{ text: text }] }]
          })
        });

        const data = await response.json();
        if (!response.ok) {
          throw new Error(data.error?.message || 'حدث خطأ في الاتصال');
        }

        const reply = data.candidates?.[0]?.content?.parts?.[0]?.text || 'لم يتم استلام رد.';
        document.getElementById('outputBox').innerText = reply.trim();
        document.getElementById('resultPanel').classList.remove('hidden');
      } catch (err) {
        status.innerText = 'خطأ: ' + err.message;
      } finally {
        btn.disabled = false;
        btn.innerText = 'اكتب بأسلوبي';
      }
    }

    function copyResult() {
      const text = document.getElementById('outputBox').innerText;
      navigator.clipboard.writeText(text).then(() => {
        document.getElementById('statusMsg').innerText = 'تم نسخ النص!';
        setTimeout(() => document.getElementById('statusMsg').innerText = '', 2000);
      });
    }

    function clearAll() {
      document.getElementById('userInput').value = '';
      document.getElementById('outputBox').innerText = '';
      document.getElementById('resultPanel').classList.add('hidden');
    }
  </script>
</body>
</html>

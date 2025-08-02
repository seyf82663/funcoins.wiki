Welcome to the funcoins wiki!
DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <title>لعبة التوقعات - FunCoins</title>
  <style>
    body { font-family: Arial, sans-serif; background: #0f0f46; color: white; margin:0; padding:20px; }
    .top { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; }
    .card { background: #1f2370; border-radius: 12px; padding: 16px; margin: 10px 0; }
    .balance { font-size: 18px; margin-bottom: 10px; }
    .btn { padding: 10px 16px; border: none; border-radius: 6px; cursor: pointer; font-weight: bold; }
    .btn-primary { background: #ffb400; color: #000; }
    .btn-secondary { background: #6366F1; color: #fff; }
    .bracket { display: flex; gap: 30px; flex-wrap: wrap; margin-top: 15px; }
    .round { background: #232a7f; border-radius: 10px; padding: 12px; min-width: 160px; }
    .team { background: #2f357f; padding: 8px 12px; border-radius: 8px; margin: 6px 0; cursor: pointer; position: relative; }
    .team.selected { outline: 3px solid gold; }
    .label { margin-bottom: 6px; font-weight: bold; }
    .controls { margin-top: 16px; display: flex; gap: 10px; flex-wrap: wrap; align-items: center; }
    .message { margin-top: 12px; }
    .link-back { margin-top: 10px; display: inline-block; color: #fff; text-decoration: underline; }
    .user-box { margin-bottom: 12px; }
    .small { font-size: 14px; color: #ccc; }
    .timer { background: #1e2468; padding: 12px 16px; border-radius: 8px; display: inline-block; margin-bottom: 12px; font-size: 16px; }
    .highlight { color: #ffeb3b; }
    .history { background: #171b55; padding: 10px; border-radius: 8px; margin-top: 14px; }
    .history-item { border-bottom: 1px solid #2f357f; padding: 6px 0; }
  </style>
</head>
<body>
  <div class="top">
    <div>
      <h2>لعبة التوقعات</h2>
      <div class="small">اختر فريق لكل مباراة وادفع من عملاتك لتأكيد التوقع</div>
    </div>
    <div class="user-box">
      <span id="welcome">مرحباً زائر</span> |
      <span>عملاتك: <strong id="coin-balance">0</strong></span> |
      <button class="btn btn-secondary" id="login-btn">تسجيل دخول</button>
      <button class="btn btn-secondary" id="logout-btn" style="display:none;">خروج</button>
    </div>
  </div>

  <div class="card">
    <div class="timer" id="countdown">
      يبدأ الحدث بعد: <span id="time-left">جاري التحميل...</span>
    </div>

    <div class="balance">شجرة المباريات (نصف النهائي)</div>
    <div class="bracket">
      <div class="round">
        <div class="label">مباراة 1</div>
        <div class="team" data-match="1" data-team="قطر">قطر</div>
        <div class="team" data-match="1" data-team="المغرب">المغرب</div>
      </div>
      <div class="round">
        <div class="label">مباراة 2</div>
        <div class="team" data-match="2" data-team="ألمانيا">ألمانيا</div>
        <div class="team" data-match="2" data-team="فرنسا">فرنسا</div>
      </div>
    </div>

    <div class="controls">
      <div>
        تكلفة الإرسال:
        <select id="cost-select">
          <option value="10">10 عملات</option>
          <option value="50">50 عملة</option>
          <option value="100">100 عملة</option>
        </select>
      </div>
      <button class="btn btn-primary" id="submit-btn">أرسل توقعك</button>
    </div>

    <div class="message" id="message"></div>
    <div class="small">التوقعات تحفظ محلياً ولا تحتاج سيرفر (تقدر تطور لاحقاً).</div>

    <div class="history">
      <div style="font-weight:bold; margin-bottom:6px;">سجل توقعاتك السابقة:</div>
      <div id="history-list"></div>
    </div>

    <a class="link-back" href="index.html">&larr; العودة للرئيسية</a>
  </div>

  <script>
    // ====== عداد الوقت ======
    // عدل هنا لتاريخ/وقت الحدث الحقيقي إذا أردت:
    // مثال: بعد 10 دقائق من فتح الصفحة
    const eventTime = new Date();
    eventTime.setMinutes(eventTime.getMinutes() + 10);

    function updateCountdown() {
      const now = new Date();
      let diff = eventTime - now;
      if (diff <= 0) {
        document.getElementById('time-left').innerHTML = '<span class="highlight">الحدث بدأ!</span>';
        clearInterval(timerInterval);
        return;
      }
      const days = Math.floor(diff / (1000 * 60 * 60 * 24));
      diff -= days * (1000 * 60 * 60 * 24);
      const hours = Math.floor(diff / (1000 * 60 * 60));
      diff -= hours * (1000 * 60 * 60);
      const mins = Math.floor(diff / (1000 * 60));
      diff -= mins * (1000 * 60);
      const secs = Math.floor(diff / 1000);
      let parts = [];
      if (days) parts.push(days + 'يوم');
      if (hours) parts.push(hours + 'س');
      parts.push(String(mins).padStart(2,'0') + 'د');
      parts.push(String(secs).padStart(2,'0') + 'ث');
      document.getElementById('time-left').textContent = parts.join(' ');
    }
    const timerInterval = setInterval(updateCountdown, 1000);
    updateCountdown();

    // ====== إدارة المستخدم ======
    let user = null;
    function saveUser() {
      if (user) localStorage.setItem("fun_user", JSON.stringify(user));
    }
    function loadUser() {
      const s = localStorage.getItem("fun_user");
      if (s) user = JSON.parse(s);
      updateUI();
    }
    function updateUI() {
      document.getElementById("coin-balance").textContent = user ? user.coins : 0;
      document.getElementById("welcome").textContent = user ? user.name : "زائر";
      document.getElementById("login-btn").style.display = user ? "none" : "inline-block";
      document.getElementById("logout-btn").style.display = user ? "inline-block" : "none";
      renderHistory();
    }

    document.getElementById("login-btn").addEventListener("click", () => {
      const name = prompt("اكتب اسمك:");
      if (!name) return;
      user = { name: name, coins: 100 };
      saveUser();
      showMessage("تم تسجيل الدخول. أعطيتك 100 عملة بداية.");
      updateUI();
    });
    document.getElementById("logout-btn").addEventListener("click", () => {
      user = null;
      localStorage.removeItem("fun_user");
      updateUI();
      showMessage("تم تسجيل الخروج.");
    });

    loadUser();

    // ====== التوقعات ======
    let selections = {};
    document.querySelectorAll('.team').forEach(el => {
      el.addEventListener('click', () => {
        const match = el.dataset.match;
        const team = el.dataset.team;
        document.querySelectorAll(`.team[data-match="${match}"]`).forEach(t => t.classList.remove('selected'));
        el.classList.add('selected');
        selections[match] = team;
      });
    });

    function showMessage(txt, isError=false) {
      const el = document.getElementById('message');
      el.textContent = txt;
      el.style.color = isError ? '#ff7575' : '#8cff8c';
    }

    document.getElementById('submit-btn').addEventListener('click', () => {
      if (!user) {
        showMessage('يجب تسجيل الدخول أولاً.', true);
        return;
      }
      const required = ['1','2'];
      for (const m of required) {
        if (!selections[m]) {
          showMessage('اختر فريق لكل مباراة قبل الإرسال.', true);
          return;
        }
      }
      const cost = parseInt(document.getElementById('cost-select').value, 10);
      if (user.coins < cost) {
        showMessage('رصيدك غير كافٍ.', true);
        return;
      }
      user.coins -= cost;
      saveUser();
      updateUI();
      const history = JSON.parse(localStorage.getItem('fun_predictions') || '[]');
      history.push({
        user: user.name,
        bracket: { ...selections },
        cost: cost,
        at: new Date().toLocaleString()
      });
      localStorage.setItem('fun_predictions', JSON.stringify(history));
      showMessage(`تم إرسال توقعك وخصم ${cost} عملة. رصيدك الحالي: ${user.coins}`);
    });

    function renderHistory() {
      const container = document.getElementById('history-list');
      container.innerHTML = '';
      const history = JSON.parse(localStorage.getItem('fun_predictions') || '[]');
      if (!history.length) {
        container.innerHTML = '<div class="history-item">لا يوجد توقعات بعد.</div>';
        return;
      }
      history.slice(-10).reverse().forEach(h => {
        const div = document.createElement('div');
        div.className = 'history-item';
        div.innerHTML = `
          <div><strong>المستخدم:</strong> ${h.user}</div>
          <div><strong>توقع:</strong> ${Object.entries(h.bracket).map(([m,t])=>"مباراة "+m+" ⇒ "+t).join(' | ')}</div>
          <div><strong>التكلفة:</strong> ${h.cost} عملة</div>
          <div><small>${h.at}</small></div>
        `;
        container.appendChild(div);
      });
    }
  </script>
</body>
</html>
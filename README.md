<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>❄️ 2026 新疆自動化排程版</title>
    <script src="https://cdn.jsdelivr.net/gh/gitbrent/pptxgenjs@3.12.0/dist/pptxgen.bundle.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        :root { 
            --soft-blue: #E3F2FD; --main-blue: #5499C7; --text-dark: #2C3E50;
            --ice-white: #F8FBFF; --input-bg: #F0F4F8; --male-blue: #AED6F1; --female-pink: #FADBD8;
        }
        body { font-family: "Microsoft JhengHei", sans-serif; margin: 0; background: var(--ice-white); padding-top: 75px; }
        header {
            position: fixed; top: 0; left: 0; right: 0; background: rgba(255,255,255,0.95);
            height: 65px; display: flex; align-items: center; justify-content: space-between;
            padding: 0 20px; box-shadow: 0 4px 15px rgba(0,0,0,0.05); z-index: 1000;
        }
        .nav-container { display: flex; gap: 5px; }
        .nav-item { cursor: pointer; padding: 8px 10px; border-radius: 12px; font-weight: bold; position: relative; font-size: 0.85rem; }
        .dropdown { 
            position: absolute; top: 100%; right: 0; background: white; min-width: 160px;
            border-radius: 15px; box-shadow: 0 10px 25px rgba(0,0,0,0.1); display: none; padding: 10px 0;
        }
        .nav-item:hover .dropdown { display: block; }
        .dropdown a { display: block; padding: 10px 15px; text-decoration: none; color: var(--text-dark); font-size: 0.8rem; border-bottom: 1px solid #f5f5f5; cursor: pointer; }

        main { max-width: 600px; margin: 0 auto; padding: 15px; }
        .section { display: none; }
        .active-section { display: block; animation: fadeIn 0.4s ease; }
        .card { background: white; border-radius: 25px; padding: 20px; box-shadow: 0 8px 20px rgba(127,179,213,0.1); margin-bottom: 15px; border: 1px solid #EBF2F7; }

        .q-field { display: flex; align-items: center; background: var(--input-bg); border-radius: 15px; padding: 10px 15px; margin-bottom: 12px; }
        .q-field span { margin-right: 10px; font-size: 1.1rem; min-width: 25px; }
        .q-field input, .q-field select, .q-field textarea { border: none; background: transparent; width: 100%; outline: none; }

        /* 穿搭圖卡 */
        .outfit-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
        .outfit-card { background: white; border-radius: 20px; overflow: hidden; border: 1px solid #eee; text-align: center; padding-bottom: 12px; cursor: pointer; }
        .outfit-img-preview { width: 100%; height: 100px; background: var(--soft-blue); display: flex; align-items: center; justify-content: center; flex-wrap: wrap; padding: 5px; }
        .outfit-img-preview img { width: 30px; height: 30px; object-fit: contain; margin: 2px; }

        .btn-q { background: var(--main-blue); color: white; border: none; padding: 15px; border-radius: 18px; width: 100%; font-weight: bold; cursor: pointer; }
        .toast { position: fixed; bottom: 20px; left: 50%; transform: translateX(-50%); background: #333; color: white; padding: 10px 20px; border-radius: 25px; display: none; z-index: 2000; }
        .strikethrough { text-decoration: line-through; color: #ccc; }
        
        .time-tag { font-size: 0.8rem; color: #7F8C8D; background: #ECF0F1; padding: 2px 8px; border-radius: 10px; margin-right: 5px; }

        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
    </style>
</head>
<body>

<div id="toast" class="toast">🔄 雲端同步完成</div>

<header>
    <div class="logo">🏔️ 新疆 2/27-3/4</div>
    <div class="nav-container">
        <div class="nav-item" onclick="showSection('overview')">📊總覽</div>
        <div class="nav-item">📅行程<div class="dropdown" id="itin-drop"></div></div>
        <div class="nav-item" onclick="showSection('outfit-display')">👗穿搭</div>
        <div class="nav-item" onclick="showSection('pre-trip')">🎒清單</div>
        <div class="nav-item">⚙️編輯
            <div class="dropdown">
                <a onclick="showSection('edit-wish')">⭐ 願望池</a>
                <a onclick="showSection('edit-plan')">📅 排行程</a>
                <a onclick="showSection('edit-closet')">👗 衣櫥管理</a>
                <a onclick="showSection('edit-prep')">📝 寫清單</a>
            </div>
        </div>
    </div>
</header>

<main>
    <div id="overview" class="section active-section">
        <h1>📊 行程總覽</h1>
        <div class="card">
            <canvas id="expenseChart" style="max-height: 200px;"></canvas>
            <div id="total-amount" style="text-align: center; font-weight: bold; margin-top: 10px; color: var(--main-blue);"></div>
        </div>
        <div id="overview-content"></div>
    </div>

    <div id="edit-wish" class="section">
        <h1>⭐ 願望池編輯</h1>
        <div class="card">
            <div class="q-field"><span>🌍</span><input type="text" id="w-region" placeholder="地區 (如：伊犁)"></div>
            <div class="q-field"><span>📍</span><input type="text" id="w-name" placeholder="地點名稱"></div>
            <div class="q-field"><span>🔗</span><input type="text" id="w-link" placeholder="地圖或攻略連結"></div>
            <div class="q-field"><span>📂</span><select id="w-cat"><option value="景點">景點</option><option value="美食">美食</option><option value="住宿">住宿</option><option value="交通">交通</option></select></div>
            <button class="btn-q" onclick="addWish()">存入雲端願望池</button>
        </div>
    </div>

    <div id="edit-plan" class="section">
        <h1>📅 規劃行程</h1>
        <div class="card">
            <div class="q-field"><span>🗓️</span><select id="plan-day"></select></div>
            <div class="q-field"><span>🌍</span><select id="plan-reg" onchange="updateLoc()"></select></div>
            <div class="q-field"><span>📍</span><select id="plan-loc"></select></div>
            <div class="q-field"><span>⏰</span><small>開始</small><input type="time" id="plan-start" value="09:00"></div>
            <div class="q-field"><span>⏳</span><small>停留</small><input type="number" id="plan-duration" placeholder="小時" step="0.5" value="2">小時</div>
            <div class="q-field"><span>💰</span><input type="number" id="plan-cost" placeholder="預算 (NTD)"></div>
            <button class="btn-q" onclick="addPlan()">➕ 加入行程並計算時間</button>
            <div id="plan-list-render" style="margin-top:15px;"></div>
        </div>
    </div>

    <div id="outfit-display" class="section">
        <h1>👗 每日穿搭圖卡</h1>
        <div class="outfit-grid" id="outfit-grid"></div>
        <div id="outfit-picker-zone" style="margin-top:20px;"></div>
    </div>

    <div id="edit-closet" class="section">
        <h1>👗 雲端衣櫥</h1>
        <div class="card">
            <div class="q-field"><span>📸</span><input type="file" onchange="previewImg(this)"></div>
            <img id="temp-pre" style="display:none; width:100%; border-radius:15px; margin-bottom:10px;">
            <div class="q-field"><span>🚻</span><select id="cloth-gender"><option value="女">女生</option><option value="男">男生</option></select></div>
            <div class="q-field"><span>📂</span><select id="cloth-cat"><option>外套</option><option>上衣</option><option>下裝</option></select></div>
            <button class="btn-q" onclick="saveCloth()">存入單品庫</button>
        </div>
        <div class="closet-grid" id="closet-render"></div>
    </div>

    <div id="pre-trip" class="section">
        <h1>🎒 檢查清單</h1>
        <div id="check-list-content"></div>
    </div>
    <div id="edit-prep" class="section">
        <h1>📝 寫清單</h1>
        <div class="card"><div class="q-field"><span>📋</span><select id="prep-type"><option value="pre">事前準備</option><option value="bag">行前行李</option></select></div><div class="q-field"><span>✅</span><input type="text" id="prep-val"></div><button class="btn-q" onclick="addPrep()">新增</button></div>
    </div>

    <div id="day-display" class="section">
        <h2 id="day-title" style="text-align:center;"></h2>
        <div id="day-body"></div>
    </div>
</main>

<script>
    const SCRIPT_URL = "https://script.google.com/macros/s/AKfycbzvGlsZtyEQZo4nXWb_iEp6IrkAPMGxWX6JsWn8My-iV5u5lu-FcE-Glmkgt49Ww74r/exec"; 
    const DATES = { 1: "2/27 (五)", 2: "2/28 (六)", 3: "3/1 (日)", 4: "3/2 (一)", 5: "3/3 (二)", 6: "3/4 (三)" };
    let db = { wishes: [], closet: [], plans: {1:{items:[]},2:{items:[]},3:{items:[]},4:{items:[]},5:{items:[]},6:{items:[]}}, outfits: {1:[],2:[],3:[],4:[],5:[],6:[]}, prep: {pre:[], bag:[]} };
    let myChart;

    window.onload = () => {
        const itin = document.getElementById('itin-drop');
        const pSel = document.getElementById('plan-day');
        for(let i=1; i<=6; i++) {
            itin.innerHTML += `<a onclick="viewDay(${i})">Day ${i} - ${DATES[i]}</a>`;
            pSel.innerHTML += `<option value="${i}">Day ${i}</option>`;
        }
        initChart();
        loadLocal();
    };

    // --- 時間計算邏輯 ---
    function calculateEndTime(startTime, durationHours) {
        let [hours, minutes] = startTime.split(':').map(Number);
        let totalMinutes = hours * 60 + minutes + (durationHours * 60);
        let endHours = Math.floor(totalMinutes / 60) % 24;
        let endMinutes = Math.floor(totalMinutes % 60);
        return `${String(endHours).padStart(2, '0')}:${String(endMinutes).padStart(2, '0')}`;
    }

    function addPlan() {
        const d = document.getElementById('plan-day').value;
        const locName = document.getElementById('plan-loc').value;
        const start = document.getElementById('plan-start').value;
        const duration = parseFloat(document.getElementById('plan-duration').value) || 0;
        const wish = db.wishes.find(w => w.name === locName);
        
        const endTime = calculateEndTime(start, duration);

        db.plans[d].items.push({
            name: locName, start, end: endTime, duration,
            link: wish.link, cat: wish.cat,
            cost: parseFloat(document.getElementById('plan-cost').value) || 0
        });

        // 依開始時間自動排序
        db.plans[d].items.sort((a, b) => a.start.localeCompare(b.start));
        
        saveSync();
        renderPlanList(d);
    }

    function renderPlanList(day) {
        document.getElementById('plan-list-render').innerHTML = db.plans[day].items.map((it, idx) => `
            <div class="card" style="padding:10px; font-size:0.9rem;">
                <span class="time-tag">${it.start} - ${it.end}</span> <b>${it.name}</b>
                <small onclick="db.plans[${day}].items.splice(${idx},1);saveSync();renderPlanList(${day});" style="color:red; cursor:pointer; float:right;">🗑️</small>
            </div>`).join('');
    }

    // --- 核心與同步功能 ---
    function addWish() {
        db.wishes.push({ region: document.getElementById('w-region').value, name: document.getElementById('w-name').value, link: document.getElementById('w-link').value, cat: document.getElementById('w-cat').value });
        updateReg(); saveSync();
    }

    function updateReg() {
        const regs = [...new Set(db.wishes.map(w => w.region))];
        document.getElementById('plan-reg').innerHTML = regs.map(r => `<option value="${r}">${r}</option>`).join('');
        updateLoc();
    }

    function updateLoc() {
        const reg = document.getElementById('plan-reg').value;
        const filtered = db.wishes.filter(w => w.region === reg);
        document.getElementById('plan-loc').innerHTML = filtered.map(w => `<option value="${w.name}">${w.name}</option>`).join('');
    }

    async function saveSync() {
        localStorage.setItem('xinjiang_db', JSON.stringify(db));
        if(SCRIPT_URL !== "您的_APPS_SCRIPT_網址") {
            await fetch(SCRIPT_URL, { method: 'POST', body: JSON.stringify(db) });
            showToast("雲端已同步");
        }
    }

    function loadLocal() {
        const local = localStorage.getItem('xinjiang_db');
        if(local) { db = JSON.parse(local); refreshUI(); }
    }

    function refreshUI() {
        renderOverview(); renderCloset(); renderOutfitCards(); updateChart();
    }

    // --- 穿搭、圖表與 UI ---
    function renderOutfitCards() {
        let h = "";
        for(let i=1; i<=6; i++) {
            const clothes = db.closet.filter(c => db.outfits[i].includes(c.id));
            h += `<div class="outfit-card" onclick="openPicker(${i})">
                <div class="outfit-img-preview">${clothes.length?clothes.map(c=>`<img src="${c.src}">`).join(''):'🧣'}</div>
                <b>Day ${i}</b><br><small>${DATES[i]}</small>
            </div>`;
        }
        document.getElementById('outfit-grid').innerHTML = h;
    }

    function openPicker(day) {
        let h = `<div class="card"><h3>Day ${day} 穿搭選擇</h3><div class="closet-grid">`;
        db.closet.forEach(c => {
            const isSel = db.outfits[day].includes(c.id);
            h += `<div class="cloth-item ${isSel?'selected':''}" onclick="toggleCloth(${day},${c.id})"><img src="${c.src}" style="width:100%;height:45px;object-fit:contain;"></div>`;
        });
        h += `</div><button class="btn-q" onclick="document.getElementById('outfit-picker-zone').innerHTML='';saveSync();">確定</button></div>`;
        document.getElementById('outfit-picker-zone').innerHTML = h;
    }

    function toggleCloth(day, id) {
        let idx = db.outfits[day].indexOf(id);
        if(idx > -1) db.outfits[day].splice(idx,1); else db.outfits[day].push(id);
        openPicker(day); renderOutfitCards();
    }

    function initChart() {
        myChart = new Chart(document.getElementById('expenseChart'), {
            type: 'doughnut', data: { labels: ['景點','美食','住宿','交通'], datasets: [{data:[0,0,0,0], backgroundColor:['#FF9AA2','#FFDAC1','#B5EAD7','#C7CEEA']}] }
        });
    }

    function updateChart() {
        let totals = {'景點':0,'美食':0,'住宿':0,'交通':0}; let sum = 0;
        Object.values(db.plans).forEach(d => d.items.forEach(it => { if(totals[it.cat]!==undefined) totals[it.cat]+=it.cost; sum+=it.cost; }));
        myChart.data.datasets[0].data = Object.values(totals); myChart.update();
        document.getElementById('total-amount').innerText = `總預算：$${sum} NTD`;
    }

    function showSection(id) {
        document.querySelectorAll('.section').forEach(s => s.classList.remove('active-section'));
        document.getElementById(id).classList.add('active-section');
        if(id==='overview') updateChart();
    }

    function viewDay(day) {
        showSection('day-display');
        document.getElementById('day-title').innerText = `Day ${day} 行程表 (${DATES[day]})`;
        document.getElementById('day-body').innerHTML = db.plans[day].items.map(it => `
            <div class="card">
                <span class="time-tag">${it.start} - ${it.end}</span>
                <h3>${it.name} ${it.link?`<a href="${it.link}" target="_blank">🔗</a>`:''}</h3>
                <p>停留：${it.duration} 小時 | 類別：${it.cat}</p>
            </div>`).join('');
    }

    function previewImg(i) { const p = document.getElementById('temp-pre'); p.src = URL.createObjectURL(i.files[0]); p.style.display='block'; }
    function saveCloth() {
        const src = document.getElementById('temp-pre').src;
        db.closet.push({ id: Date.now(), src, gender: document.getElementById('cloth-gender').value, cat: document.getElementById('cloth-cat').value });
        renderCloset(); saveSync();
    }
    function renderCloset() {
        document.getElementById('closet-render').innerHTML = db.closet.map(c => `<div class="cloth-item"><img src="${c.src}" style="width:100%;height:50px;object-fit:contain;"><div class="tag ${c.gender==='男'?'tag-m':'tag-f'}">${c.gender}</div></div>`).join('');
    }
    function showToast(m) { const t = document.getElementById('toast'); t.innerText=m; t.style.display='block'; setTimeout(()=>t.style.display='none',1500); }
    function renderPrep() {
        let h = "<h3>事前準備</h3>" + db.prep.pre.map((t,i) => `<div class="card"><input type="checkbox" ${t.done?'checked':''} onchange="db.prep.pre[${i}].done=!db.prep.pre[${i}].done;saveSync();renderPrep();"> <span class="${t.done?'strikethrough':''}">${t.text}</span></div>`).join('');
        h += "<h3>行前行李</h3>" + db.prep.bag.map((t,i) => `<div class="card"><input type="checkbox" ${t.done?'checked':''} onchange="db.prep.bag[${i}].done=!db.prep.bag[${i}].done;saveSync();renderPrep();"> <span class="${t.done?'strikethrough':''}">${t.text}</span></div>`).join('');
        document.getElementById('check-list-content').innerHTML = h;
    }
    function addPrep() {
        db.prep[document.getElementById('prep-type').value].push({ text: document.getElementById('prep-val').value, done: false });
        renderPrep(); saveSync();
    }
    function renderOverview() {
        let h = "";
        for(let i=1; i<=6; i++) {
            h += `<div class="card"><b>Day ${i} (${DATES[i]})</b><br>`;
            h += db.plans[i].items.map(it => `<small>${it.start} ${it.name}</small>`).join('<br>') || "未排行程";
            h += `</div>`;
        }
        document.getElementById('overview-content').innerHTML = h;
    }
</script>
</body>
</html>

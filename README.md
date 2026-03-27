<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<title>🦖 恐龍蛋 POS (專業營運版)</title>
<style>
    :root { 
        --theme-yellow: #fde047; --theme-orange: #fed7aa; 
        --dark-text: #422006; --soft-bg: #fffcf0;
        --green: #22c55e; --red: #ef4444; --blue: #2563eb; 
        --slate: #64748b; --pink-disc: #fb7185;
        --line-green: #06c755; --px-blue: #3b82f6; --cash-gold: #fbbf24;
    }
    body { margin: 0; font-family: 'PingFang TC', sans-serif; background: var(--soft-bg); color: var(--dark-text); overflow: hidden; height: 100vh; }
    .main-wrapper { display: flex; height: 75vh; }
    .left-panel { width: 35%; border-right: 3px solid #eab308; display: flex; flex-direction: column; background: #fff; }
    .left-panel header { background: var(--green); color: white; padding: 12px; font-weight: bold; text-align: center; font-size: 22px; }
    #kdsArea { flex-grow: 1; overflow-y: auto; padding: 12px; }
    .right-panel { width: 65%; display: flex; flex-direction: column; overflow: hidden; }
    .right-panel header { background: var(--theme-yellow); text-align: center; padding: 10px; font-size: 14px; font-weight: bold; }
    .items-container { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; padding: 8px; overflow-y: auto; flex-grow: 1; }
    .item-card { border-radius: 12px; padding: 8px; text-align: center; background: var(--theme-orange); border: 1px solid #fb923c; min-height: 85px; display: flex; flex-direction: column; justify-content: center; }
    .item-name { font-size: 26px; font-weight: 900; display: block; }
    .btn-qty { width: 34px; height: 34px; font-size: 20px; border-radius: 8px; border: none; background: #fff; color: #ea580c; font-weight: bold; }
    .cart-box { background: #fff; margin: 0 10px; padding: 10px; border-radius: 15px; border: 3px solid var(--theme-yellow); height: 100px; overflow-y: auto; }
    #cartList { font-size: 18px; font-weight: bold; line-height: 1.4; }
    .total-text { font-size: 32px; font-weight: bold; text-align: right; color: #854d0e; padding: 5px 15px; }
    .pay-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; padding: 0 10px 10px 10px; }
    .pay-grid button { padding: 15px 2px; border: none; border-radius: 12px; font-weight: bold; color: #fff; font-size: 15px; cursor: pointer; }
    .kds-card { background: #fefce8; padding: 12px; border-radius: 15px; margin-bottom: 12px; border: 2px solid #fde047; box-shadow: 0 4px 0 #fde047; position: relative; }
    .kds-amount { position: absolute; right: 12px; top: 12px; font-size: 18px; color: var(--blue); font-weight: 900; }
    .kds-items { font-size: 22px; font-weight: 900; color: #000; margin: 8px 0; line-height: 1.2; border-top: 2px dashed #eab308; padding-top: 8px; }
    .phone-tag { font-size: 28px; color: var(--red); font-weight: 900; cursor: pointer; text-decoration: underline dotted; }
    .overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.8); display: none; z-index: 1000; align-items: center; justify-content: center; }
    .overlay.active { display: flex; }
    .modal { background: #fff; width: 95%; max-width: 500px; padding: 25px; border-radius: 25px; box-sizing: border-box; max-height: 90vh; overflow-y: auto; }
    .num-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; }
    .num-grid button { padding: 20px 5px; font-size: 28px; font-weight: bold; border-radius: 15px; border: 1px solid #ddd; background: #fff; }
    table { width: 100%; border-collapse: collapse; margin-top: 10px; font-size: 14px; }
    th, td { border-bottom: 1px solid #ddd; padding: 10px 8px; text-align: left; }
    /* 縮小後的叫號按鈕 */
    .btn-done { width: 100%; padding: 10px; background: var(--green); color: white; border: none; border-radius: 8px; margin-top: 8px; font-weight: bold; font-size: 18px; cursor: pointer; box-shadow: 0 2px 0 #16a34a; }
</style>
</head>
<body>

<div class="main-wrapper">
    <div class="left-panel">
        <header>待出餐明細</header>
        <div id="kdsArea"></div>
    </div>
    <div class="right-panel">
        <header>🦖 恐龍蛋 POS 系統</header>
        <div id="menuArea" class="items-container"></div>
        <div class="cart-box"><div id="cartList">🛒 點餐內容...</div></div>
        <div style="display:flex; justify-content:space-between; align-items:center;">
            <button onclick="voidLastOrder()" style="margin-left:15px; background:var(--red); color:white; border:none; padding:8px 15px; border-radius:12px; font-weight:bold; font-size:14px;">🚨 作廢上一筆</button>
            <div class="total-text">總計 $<span id="finalTotal">0</span></div>
        </div>
        <div class="pay-grid">
            <button style="background:var(--cash-gold); color:var(--dark-text);" onclick="openPhoneInput('現金')">💰 現金結帳</button>
            <button style="background:var(--line-green);" onclick="openPhoneInput('LINE Pay')">LINE Pay</button>
            <button style="background:var(--px-blue);" onclick="openPhoneInput('全支付')">全支付</button>
            <button style="background:var(--pink-disc);" onclick="openDiscountModal()">✂️ 折扣</button>
            <button style="background:var(--slate); grid-column: span 2;" onclick="verifyAdmin()">📊 報表/同步雲端</button>
        </div>
    </div>
</div>

<div class="overlay" id="flavorModal"><div class="modal"><h3>🍡 選擇湯圓口味</h3><div style="display:grid; grid-template-columns:1fr 1fr; gap:12px;"><button onclick="selectFlavor('花生')" style="padding:20px; font-size:18px; font-weight:bold; border-radius:12px; border:2px solid orange;">🥜 花生</button><button onclick="selectFlavor('芝麻')" style="padding:20px; font-size:18px; font-weight:bold; border-radius:12px; border:2px solid orange;">⚫ 芝麻</button><button onclick="selectFlavor('花生3芝麻2')" style="padding:20px; font-size:18px; font-weight:bold; border-radius:12px; border:2px solid orange;">🌗 3花2芝</button><button onclick="selectFlavor('芝麻3花生2')" style="padding:20px; font-size:18px; font-weight:bold; border-radius:12px; border:2px solid orange;">🌓 3芝2花</button></div></div></div>
<div class="overlay" id="phoneModal"><div class="modal"><h3>📱 手機末三碼</h3><div id="phoneDisplay" style="font-size:50px; text-align:center; padding:15px; background:#f1f5f9; border-radius:15px; margin-bottom:15px; font-weight:bold; color:var(--blue);">---</div><div class="num-grid"><button onclick="pressPhone('1')">1</button><button onclick="pressPhone('2')">2</button><button onclick="pressPhone('3')">3</button><button onclick="pressPhone('4')">4</button><button onclick="pressPhone('5')">5</button><button onclick="pressPhone('6')">6</button><button onclick="pressPhone('7')">7</button><button onclick="pressPhone('8')">8</button><button onclick="pressPhone('9')">9</button><button onclick="clearPhone()" style="font-size:20px;">清空</button><button onclick="pressPhone('0')">0</button><button onclick="confirmPhone()" style="background:var(--green); color:white; font-size:20px;">確認</button></div></div></div>
<div class="overlay" id="cashModal"><div class="modal"><h3>💰 現金實收</h3><div id="cashDisplay" style="font-size:50px; text-align:center; padding:15px; background:#f1f5f9; border-radius:15px; margin-bottom:15px; font-weight:bold; color:var(--green);">0</div><div class="num-grid"><button onclick="quickCash(100)" style="background:var(--blue); color:white; font-size:18px;">+100</button><button onclick="quickCash(500)" style="background:var(--blue); color:white; font-size:18px;">+500</button><button onclick="quickCash(1000)" style="background:var(--blue); color:white; font-size:18px;">+1000</button><button onclick="pressCash('1')">1</button><button onclick="pressCash('2')">2</button><button onclick="pressCash('3')">3</button><button onclick="pressCash('4')">4</button><button onclick="pressCash('5')">5</button><button onclick="pressCash('6')">6</button><button onclick="pressCash('7')">7</button><button onclick="pressCash('8')">8</button><button onclick="pressCash('9')">9</button><button onclick="clearCash()" style="font-size:20px;">清除</button><button onclick="pressCash('0')">0</button><button onclick="submitCash()" style="background:var(--green); color:white; font-size:20px;">結帳</button></div></div></div>
<div class="overlay" id="adminModal"><div class="modal" style="max-width:600px;"><div id="reportContent"></div><button onclick="closeOverlay('adminModal')" style="width:100%; padding:15px; background:#333; color:white; border:none; border-radius:12px; margin-top:10px;">關閉報表</button></div></div>
<div class="overlay" id="discountModal"><div class="modal"><h3>✂️ 折扣金額</h3><div id="discDisplay" style="font-size:50px; text-align:center; padding:15px; background:#f1f5f9; border-radius:15px; margin-bottom:15px; font-weight:bold; color:var(--red);">0</div><div class="num-grid"><button onclick="pressDisc('1')">1</button><button onclick="pressDisc('2')">2</button><button onclick="pressDisc('3')">3</button><button onclick="pressDisc('4')">4</button><button onclick="pressDisc('5')">5</button><button onclick="pressDisc('6')">6</button><button onclick="pressDisc('7')">7</button><button onclick="pressDisc('8')">8</button><button onclick="pressDisc('9')">9</button><button onclick="clearDisc()" style="font-size:20px;">清空</button><button onclick="pressDisc('0')">0</button><button onclick="submitDisc()" style="background:var(--green); color:white; font-size:20px;">確認</button></div></div></div>
<div class="overlay" id="changeModal"><div class="modal" style="text-align:center;"><h2>應找零</h2><div id="changeVal" style="font-size:80px; color:var(--red); font-weight:bold;">$0</div><button onclick="closeOverlay('changeModal')" style="width:100%; padding:20px; background:var(--green); color:#fff; border:none; border-radius:15px; font-size:24px;">完成！</button></div></div>

<script>
const ADMIN_PIN = "771130";
// 已為您填入測試成功的 GAS 網址
const GAS_URL = "https://script.google.com/macros/s/AKfycbyxxX5Ej3vF1716rKku8TYnk2he0ywGaPT6_vX0WjPyENcplnZqm0ilu7L-DONRU_aJXw/exec";

const products = [
    { name: "原味", price: 55 }, { name: "Oreo", price: 65 },
    { name: "卡士達", price: 65 }, { name: "起司", price: 70 },
    { name: "芋泥", price: 70 }, { name: "巧克力卡士達", price: 70 },
    { name: "黑糖麻糬", price: 70 },
    { name: "桂冠湯圓", price: 85, hasFlavor: true },
    { name: "限定口味60", price: 60 }, { name: "限定口味65", price: 65 },
    { name: "限定口味70", price: 70 }, { name: "限定口味80", price: 80 },
];

let cart = [], salesData = JSON.parse(localStorage.getItem('stall_sales')) || [];
let kdsOrders = JSON.parse(localStorage.getItem('stall_kds')) || [];
let orderCounter = parseInt(localStorage.getItem('order_counter')) || 1;
let lastOrder = null, currentType = "", phoneTyped = "", cashTyped = "", discTyped = "", discountAmount = 0, editingKdsId = null;

function renderMenu() {
    let h = "";
    products.forEach(p => {
        let count = cart.filter(x => x.name === p.name).length;
        h += `<div class="item-card"><span class="item-name">${p.name}</span><span style="font-size:13px; color:#ea580c; font-weight:bold;">$${p.price}</span><div style="margin-top:5px; display:flex; justify-content:center; align-items:center; gap:8px;"><button class="btn-qty" onclick="removeFromCart('${p.name}')">-</button><b style="font-size:18px;">${count}</b><button class="btn-qty" onclick="addToCart('${p.name}')">+</button></div></div>`;
    });
    document.getElementById('menuArea').innerHTML = h;
}

function addToCart(name) {
    const p = products.find(x => x.name === name);
    if (p.hasFlavor) { openOverlay('flavorModal'); } 
    else { cart.push({ ...p, id: Date.now() }); updateCartUI(); }
}

function selectFlavor(f) {
    cart.push({ name: "桂冠湯圓", price: 90, note: f, id: Date.now() });
    updateCartUI(); closeOverlay('flavorModal');
}

function removeFromCart(name) {
    const idx = cart.map(x => x.name).lastIndexOf(name);
    if (idx > -1) cart.splice(idx, 1);
    updateCartUI();
}

function updateCartUI() {
    let s = cart.reduce((acc, curr) => acc + curr.price, 0);
    let h = cart.map(x => `<div>✅ ${x.name}${x.note ? '<small style="color:blue">('+x.note+')</small>' : ''}</div>`).join("");
    document.getElementById('finalTotal').innerText = Math.max(0, s - discountAmount);
    document.getElementById('cartList').innerHTML = h || "🛒 尚未點餐...";
    renderMenu();
}

function finishOrder(type, phone) {
    const now = new Date();
    const orderItems = {};
    cart.forEach(c => {
        let key = c.name + (c.note ? `(${c.note})` : "");
        orderItems[key] = (orderItems[key] || 0) + 1;
    });
    const o = {
        id: Date.now(), 
        orderNo: orderCounter++,
        date: now.toLocaleDateString(),
        hour: now.getHours(),
        time: now.toLocaleTimeString([], {hour:'2-digit', minute:'2-digit', hour12:false}),
        type: type, 
        amount: parseInt(document.getElementById('finalTotal').innerText),
        items: orderItems, 
        rawItems: cart.map(c => ({...c})),
        phone: phone || "---"
    };
    lastOrder = o; salesData.push(o); kdsOrders.push(o);
    persist(); cart = []; discountAmount = 0; updateCartUI(); renderKDS();
}

function renderKDS() {
    let h = "";
    kdsOrders.forEach(o => {
        let pColor = o.type === '現金' ? 'var(--cash-gold)' : (o.type === 'LINE Pay' ? 'var(--line-green)' : 'var(--px-blue)');
        h += `<div class="kds-card">
            <div class="kds-amount">$${o.amount}</div>
            <div style="display:flex; gap:10px; font-size:14px; font-weight:bold;"><span>NO.${o.orderNo}</span><span style="background:${pColor}; padding:2px 8px; border-radius:6px; color:${o.type==='現金'?'black':'white'}">${o.type}</span></div>
            <div style="margin-top:5px;"><span class="phone-tag" onclick="startEditPhone(${o.id})">📞 ${o.phone}</span></div>
            <div class="kds-items">${Object.entries(o.items).map(([n,q])=>`• ${n} <span style="font-size:28px;">x${q}</span>`).join("<br>")}</div>
            <button onclick="doneKDS(${o.id})" class="btn-done">叫號取餐</button>
        </div>`;
    });
    document.getElementById('kdsArea').innerHTML = h || "<p style='text-align:center; color:#999;'>尚無待出餐</p>";
}

function startEditPhone(id) {
    editingKdsId = id; currentType = "EDIT_PHONE"; phoneTyped = ""; document.getElementById('phoneDisplay').innerText = "---"; openOverlay('phoneModal');
}

function generateReport() {
    const today = new Date().toLocaleDateString();
    const todayData = salesData.filter(s => s.date === today);
    let total = 0, totalQty = 0, payStats = { "現金":0, "LINE Pay":0, "全支付":0 };
    let productStats = {}, hourStats = {};

    todayData.forEach(s => {
        total += s.amount;
        payStats[s.type] += s.amount;
        if(!hourStats[s.hour]) hourStats[s.hour] = { money: 0, count: 0 };
        hourStats[s.hour].money += s.amount;
        hourStats[s.hour].count += 1;
        for(let key in s.items) {
            productStats[key] = (productStats[key] || 0) + s.items[key];
            totalQty += s.items[key];
        }
    });

    let h = `<h2>📊 今日營運數據</h2>`;
    h += `<div style="background:var(--theme-yellow); padding:15px; border-radius:15px; text-align:center; margin-bottom:10px;">
            <div style="font-size:14px; color:#854d0e;">總營業額</div>
            <div style="font-size:32px; font-weight:bold;">$${total}</div>
          </div>`;
    
    h += `<div style="display:grid; grid-template-columns:1fr 1fr 1fr; gap:5px; margin-bottom:15px; text-align:center; font-size:12px;">
            <div style="background:var(--cash-gold);padding:8px;border-radius:8px;">現金<br><b>$${payStats["現金"]}</b></div>
            <div style="background:var(--line-green);padding:8px;border-radius:8px;color:white;">LINE<br><b>$${payStats["LINE Pay"]}</b></div>
            <div style="background:var(--px-blue);padding:8px;border-radius:8px;color:white;">全支付<br><b>$${payStats["全支付"]}</b></div>
          </div>`;

    h += `<div style="background:#f8fafc; padding:12px; border-radius:12px; border:1px solid #e2e8f0; margin-bottom:15px;">
            <h3 style="margin-top:0; color:var(--blue);">🏆 銷售數量統計</h3>
            <table>
                <tr style="color:var(--red); font-weight:bold;"><td>🔥 全品項總計</td><td>${totalQty} 份</td></tr>`;
    Object.entries(productStats).sort((a,b) => b[1] - a[1]).forEach(([name, qty]) => {
        h += `<tr><td>${name}</td><td>${qty} 份</td></tr>`;
    });
    h += `</table></div>`;

    h += `<h3>🕒 時段分析 (金額/筆數)</h3><table><tr><th>時段</th><th>金額</th><th>筆數</th></tr>`;
    Object.keys(hourStats).sort((a,b)=>a-b).forEach(hr => {
        h += `<tr><td>${hr}:00</td><td><b>$${hourStats[hr].money}</b></td><td>${hourStats[hr].count} 筆</td></tr>`;
    });
    h += `</table>`;

    h += `<h3>📜 消費流水</h3><div style="max-height:300px; overflow-y:auto; border:1px solid #ddd; padding:5px; border-radius:8px;">`;
    todayData.slice().reverse().forEach(s => {
        let orderDetail = Object.entries(s.items).map(([name, qty]) => `${name} x${qty}`).join(", ");
        let typeColor = s.type === '現金' ? 'var(--cash-gold)' : (s.type === 'LINE Pay' ? 'var(--line-green)' : 'var(--px-blue)');
        let textCol = (s.type === '現金') ? 'black' : 'white';
        
        h += `<div style="border-bottom:1px solid #eee; padding:12px 8px; display:flex; justify-content:space-between; align-items:center;">
                <div style="flex:1;">
                    <span style="color:var(--blue); font-size:22px; font-weight:bold;">#${s.orderNo}</span> 
                    <span style="color:var(--red); font-size:18px; font-weight:bold; margin-left:5px;">[📞 ${s.phone}]</span><br>
                    <span style="color:#666; font-size:14px; font-weight:bold;">${s.time}</span>
                    <span style="font-size:13px; color:#999; margin-left:10px;">$${s.amount}</span><br>
                    <span style="font-size:13px; color:#444;">${orderDetail}</span>
                </div>
                <div style="display:flex; align-items:center; gap:8px;">
                    <span style="background:${typeColor}; color:${textCol}; padding:4px 8px; border-radius:6px; font-size:11px; font-weight:bold;">${s.type}</span>
                    <button onclick="voidSpecificOrder(${s.id})" style="background:var(--red); color:white; border:none; border-radius:8px; padding:10px 12px; font-size:12px; font-weight:bold;">退單</button>
                </div>
              </div>`;
    });
    h += `</div>`;
    h += `<button onclick="syncToCloud()" id="btnSync" style="width:100%; padding:18px; background:var(--green); color:white; border:none; border-radius:12px; font-size:18px; font-weight:bold; margin-top:20px; box-shadow: 0 4px 0 #16a34a;">☁️ 結束營業並同步雲端</button>`;
    document.getElementById('reportContent').innerHTML = h;
}

function voidSpecificOrder(id) {
    const o = salesData.find(x => x.id === id);
    if (!o || !confirm(`確定要作廢單號 #${o.orderNo} 嗎？`)) return;
    salesData = salesData.filter(x => x.id !== id);
    kdsOrders = kdsOrders.filter(x => x.id !== id);
    if (confirm("是否將品項抓回購物車？")) { cart = [...o.rawItems]; updateCartUI(); }
    persist(); renderKDS();
    if(document.getElementById('adminModal').classList.contains('active')) generateReport();
}

async function syncToCloud() {
    const btn = document.getElementById('btnSync');
    const today = new Date().toLocaleDateString();
    const todayData = salesData.filter(s => s.date === today);
    let total = 0, totalQty = 0, productStats = {}, payStats = { "現金": 0, "LINE Pay": 0, "全支付": 0 };
    todayData.forEach(s => {
        total += s.amount;
        if (payStats.hasOwnProperty(s.type)) payStats[s.type] += s.amount;
        for(let key in s.items) {
            productStats[key] = (productStats[key] || 0) + s.items[key];
            totalQty += s.items[key];
        }
    });
    if(!confirm(`確認同步：營收 $${total}，售出 ${totalQty} 份？\n同步後將重置單號。`)) return;
    btn.innerText = "⏳ 同步中..."; btn.disabled = true;
    try {
        await fetch(GAS_URL, { method: 'POST', mode: 'no-cors', body: JSON.stringify({ date: today, totalRevenue: total, totalQty: totalQty, payStats: payStats, details: productStats }) });
        alert("🎉 雲端同步成功！數據已存入試算表。"); localStorage.clear(); location.reload();
    } catch (e) { alert("同步失敗，請檢查網路"); btn.innerText = "☁️ 重新同步"; btn.disabled = false; }
}

function voidLastOrder() { if (lastOrder) voidSpecificOrder(lastOrder.id); }
function openOverlay(id) { document.getElementById(id).classList.add('active'); }
function closeOverlay(id) { document.getElementById(id).classList.remove('active'); }
function persist() { localStorage.setItem('stall_sales', JSON.stringify(salesData)); localStorage.setItem('stall_kds', JSON.stringify(kdsOrders)); localStorage.setItem('order_counter', orderCounter); }
function doneKDS(id) { kdsOrders = kdsOrders.filter(x => x.id !== id); persist(); renderKDS(); }
function verifyAdmin() { if (prompt("請輸入管理員密碼") === ADMIN_PIN) { generateReport(); openOverlay('adminModal'); } }
function openPhoneInput(type) { if(cart.length === 0) return; currentType = type; phoneTyped = ""; document.getElementById('phoneDisplay').innerText = "---"; openOverlay('phoneModal'); }
function pressPhone(n) { if(phoneTyped.length < 3) phoneTyped += n; document.getElementById('phoneDisplay').innerText = phoneTyped; }
function clearPhone() { phoneTyped = ""; document.getElementById('phoneDisplay').innerText = "---"; }

function confirmPhone() { 
    if (currentType === "EDIT_PHONE") {
        const order = kdsOrders.find(o => o.id === editingKdsId);
        if (order) {
            order.phone = phoneTyped || "---";
            const sale = salesData.find(s => s.id === editingKdsId);
            if (sale) sale.phone = order.phone;
            persist(); renderKDS();
        }
        closeOverlay('phoneModal'); editingKdsId = null; return;
    }
    closeOverlay('phoneModal');
    if(currentType === '現金') { cashTyped = ""; document.getElementById('cashDisplay').innerText = "0"; openOverlay('cashModal'); }
    else { finishOrder(currentType, phoneTyped); }
}

function pressCash(n) { cashTyped += n; document.getElementById('cashDisplay').innerText = parseInt(cashTyped) || 0; }
function quickCash(v) { let cur = parseInt(document.getElementById('cashDisplay').innerText) || 0; cashTyped = (cur + v).toString(); document.getElementById('cashDisplay').innerText = cashTyped; }
function clearCash() { cashTyped = ""; document.getElementById('cashDisplay').innerText = "0"; }
function submitCash() {
    const target = parseInt(document.getElementById('finalTotal').innerText);
    if ((parseInt(cashTyped) || 0) < target) return alert("實收金額不足");
    document.getElementById('changeVal').innerText = "$" + (parseInt(cashTyped) - target);
    closeOverlay('changeModal'); openOverlay('changeModal'); finishOrder("現金", phoneTyped);
}
function openDiscountModal() { discTyped = ""; document.getElementById('discDisplay').innerText = "0"; openOverlay('discountModal'); }
function pressDisc(n) { discTyped += n; document.getElementById('discDisplay').innerText = parseInt(discTyped) || 0; }
function clearDisc() { discTyped = ""; document.getElementById('discDisplay').innerText = "0"; }
function submitDisc() { discountAmount = parseInt(discTyped) || 0; updateCartUI(); closeOverlay('discountModal'); }

renderMenu(); renderKDS();
</script>
</body>
</html>

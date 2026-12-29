<!doctype html>
<html lang="hi">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#0b3472"><title>Ramlekh Motor Winding</title>
<style>
:root{--navy:#0b3472;--blue:#1455a0;--yellow:#ffd329;--bg:#f3f6fb;--ink:#17243a}
*{box-sizing:border-box}body{margin:0;font-family:Arial,"Noto Sans Devanagari",sans-serif;background:var(--bg);color:var(--ink)}
header{background:linear-gradient(120deg,#082b60,#1761a9);color:white;padding:18px 16px 14px;border-bottom:5px solid var(--yellow)}
header h1{font-size:21px;margin:0 0 5px}header p{margin:0;font-size:13px}
nav{display:flex;overflow:auto;background:white;position:sticky;top:0;z-index:2;box-shadow:0 2px 8px #0001}
nav button{border:0;background:white;padding:13px 14px;white-space:nowrap;color:var(--navy);font-weight:bold}
nav button.active{background:var(--navy);color:white}
main{max-width:900px;margin:auto;padding:14px}.panel{display:none}.panel.active{display:block}
.card{background:white;border-radius:14px;padding:15px;margin:0 0 14px;box-shadow:0 2px 10px #14294a12}
h2{font-size:19px;margin:0 0 13px;color:var(--navy)}h3{margin:8px 0}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
.stat{background:#eef4ff;padding:13px;border-radius:12px}.stat b{display:block;font-size:22px;color:var(--navy);margin-top:5px}
label{display:block;font-size:13px;font-weight:bold;margin:9px 0 5px}
input,select,textarea{width:100%;padding:11px;border:1px solid #cbd5e1;border-radius:9px;font:inherit;background:white}
.row{display:grid;grid-template-columns:1fr 1fr;gap:9px}
button.primary,.action{border:0;background:var(--navy);color:white;padding:12px 15px;border-radius:9px;font-weight:bold;margin-top:12px}
button.secondary{border:1px solid var(--navy);background:white;color:var(--navy);padding:10px;border-radius:9px;font-weight:bold}
button.danger{background:#b42318;color:white;border:0;padding:8px 10px;border-radius:8px}
table{width:100%;border-collapse:collapse;font-size:13px;margin-top:10px}th,td{border:1px solid #d7dfeb;padding:8px;text-align:left}th{background:#eaf1fc;color:var(--navy)}
.tablewrap{overflow:auto}.muted{color:#667085;font-size:12px}.right{text-align:right}.actions{display:flex;gap:8px;flex-wrap:wrap}
.itemline{display:grid;grid-template-columns:2fr .7fr .9fr auto;gap:6px;align-items:end;margin:8px 0}
.itemline button{padding:9px;border:0;border-radius:8px;background:#fee4e2;color:#b42318}
#billPreview{display:none}
@media(max-width:520px){.grid{grid-template-columns:1fr 1fr}.row{grid-template-columns:1fr}.itemline{grid-template-columns:1fr 1fr}.itemline input:first-child{grid-column:span 2}}
@media print{header,nav,.no-print{display:none!important}body{background:white}main{padding:0}.panel{display:none!important}#billPreview{display:block!important}.card{box-shadow:none;border:0}}
</style></head>
<body>
<header><h1>⚙ Ramlekh Motor Winding</h1><p>रामलेख मीणा · Mob. 6376096376</p><p>मोटर वाइंडिंग • रिपेयरिंग • पार्ट्स</p></header>
<nav class="no-print">
<button class="active" data-tab="home">होम</button><button data-tab="bill">नया बिल</button><button data-tab="customers">ग्राहक</button><button data-tab="stock">स्टॉक</button><button data-tab="reports">रिपोर्ट</button><button data-tab="backup">बैकअप</button>
</nav>
<main>
<section id="home" class="panel active">
<div class="card"><h2>दुकान का हिसाब</h2><div class="grid">
<div class="stat">आज के बिल<b id="todayBills">0</b></div><div class="stat">आज की बिक्री<b id="todaySales">₹0</b></div>
<div class="stat">कुल ग्राहक<b id="customerCount">0</b></div><div class="stat">स्टॉक आइटम<b id="stockCount">0</b></div></div></div>
<div class="card"><h2>जल्दी शुरू करें</h2><div class="actions"><button class="primary" onclick="tab('bill')">＋ नया बिल</button><button class="secondary" onclick="tab('stock')">स्टॉक जोड़ें</button><button class="secondary" onclick="tab('customers')">ग्राहक जोड़ें</button></div></div>
<div class="card muted">यह शुरुआती ऑफलाइन संस्करण है। डेटा इसी मोबाइल/ब्राउज़र में सेव होगा। मोबाइल बदलने से पहले बैकअप डाउनलोड करें।</div>
</section>
<section id="bill" class="panel">
<div class="card no-print"><h2>नया बिल बनाएं</h2>
<div class="row"><div><label>बिल नंबर</label><input id="billNo" readonly></div><div><label>तारीख</label><input id="billDate" type="date"></div></div>
<label>ग्राहक का नाम *</label><input id="billCustomer" placeholder="ग्राहक का नाम">
<div class="row"><div><label>मोबाइल नंबर</label><input id="billPhone" inputmode="numeric" placeholder="मोबाइल नंबर"></div><div><label>GST (%) (यदि लागू हो)</label><input id="gst" type="number" min="0" value="0"></div></div>
<h3>सामान / काम</h3><div id="lines"></div><button class="secondary" onclick="addLine()">＋ एक और लाइन</button>
<div class="right"><h3>कुल: ₹<span id="total">0.00</span></h3></div>
<label>नोट</label><textarea id="billNote" rows="2" placeholder="काम / वारंटी / अन्य नोट"></textarea>
<div class="actions"><button class="primary" onclick="saveBill()">बिल सेव करें</button><button class="secondary" onclick="printBill()">प्रिंट / PDF</button></div></div>
<div id="billPreview" class="card"></div>
</section>
<section id="customers" class="panel"><div class="card"><h2>ग्राहक जोड़ें</h2><label>नाम</label><input id="custName"><label>मोबाइल</label><input id="custPhone" inputmode="numeric"><label>पता</label><input id="custAddress"><button class="primary" onclick="addCustomer()">ग्राहक सेव करें</button></div><div class="card"><h2>ग्राहक सूची</h2><div id="customerList"></div></div></section>
<section id="stock" class="panel"><div class="card"><h2>स्टॉक में सामान जोड़ें</h2><label>सामान का नाम</label><input id="stockName" placeholder="जैसे Bearing, Capacitor, Copper Wire"><div class="row"><div><label>मात्रा</label><input id="stockQty" type="number" min="0" value="1"></div><div><label>खरीद / प्रति यूनिट कीमत (₹)</label><input id="stockPrice" type="number" min="0" value="0"></div></div><button class="primary" onclick="addStock()">स्टॉक सेव करें</button></div><div class="card"><h2>स्टॉक सूची</h2><div id="stockList"></div></div></section>
<section id="reports" class="panel"><div class="card"><h2>बिक्री रिपोर्ट</h2><div class="grid"><div class="stat">कुल बिल<b id="allBills">0</b></div><div class="stat">कुल बिक्री<b id="allSales">₹0</b></div></div><div id="billList"></div></div></section>
<section id="backup" class="panel"><div class="card"><h2>डेटा बैकअप</h2><p>अपने बिल, ग्राहक और स्टॉक का बैकअप डाउनलोड करें। दूसरे मोबाइल में JSON बैकअप इम्पोर्ट कर सकते हैं।</p><div class="actions"><button class="primary" onclick="downloadBackup()">बैकअप डाउनलोड</button><label class="secondary" style="display:inline-block">बैकअप इम्पोर्ट<input type="file" accept=".json,application/json" onchange="restoreBackup(event)" style="display:none"></label></div><p class="muted">Online sync अभी चालू नहीं है। इसके लिए सुरक्षित cloud database और account setup अलग से जोड़ना होगा।</p></div></section>
</main>
<script>
const KEY='ramlekh_motor_v1';let db=JSON.parse(localStorage.getItem(KEY)||'{"bills":[],"customers":[],"stock":[]}');
function persist(){localStorage.setItem(KEY,JSON.stringify(db));render()}
function tab(id){document.querySelectorAll('.panel').forEach(x=>x.classList.toggle('active',x.id===id));document.querySelectorAll('nav button').forEach(x=>x.classList.toggle('active',x.dataset.tab===id));if(id==='bill'&&!document.getElementById('lines').children.length)addLine()}
document.querySelectorAll('nav button').forEach(b=>b.onclick=()=>tab(b.dataset.tab));
function money(n){return '₹'+Number(n||0).toLocaleString('en-IN',{minimumFractionDigits:2,maximumFractionDigits:2})}
function addLine(name='',qty=1,rate=0){let d=document.createElement('div');d.className='itemline';d.innerHTML=`<div><label>विवरण</label><input class="desc" placeholder="मोटर वाइंडिंग / पार्ट्स" value="${name}"></div><div><label>मात्रा</label><input class="qty" type="number" min="0" value="${qty}" oninput="calc()"></div><div><label>दर ₹</label><input class="rate" type="number" min="0" value="${rate}" oninput="calc()"></div><button onclick="this.parentElement.remove();calc()">हटाएं</button>`;document.getElementById('lines').appendChild(d);calc()}
function getLines(){return [...document.querySelectorAll('.itemline')].map(x=>({description:x.querySelector('.desc').value,qty:+x.querySelector('.qty').value,rate:+x.querySelector('.rate').value,amount:+x.querySelector('.qty').value*+x.querySelector('.rate').value})).filter(x=>x.description)}
function calc(){let s=getLines().reduce((a,x)=>a+x.amount,0);let g=s*(+document.getElementById('gst').value||0)/100;document.getElementById('total').textContent=(s+g).toFixed(2)}
function nextNo(){return 'RMW-'+String(db.bills.length+1).padStart(4,'0')}
function initBill(){document.getElementById('billNo').value=nextNo();document.getElementById('billDate').value=new Date().toISOString().slice(0,10)}
function saveBill(){let name=document.getElementById('billCustomer').value.trim(),items=getLines();if(!name||!items.length){alert('ग्राहक का नाम और कम से कम एक काम/सामान भरें।');return}let subtotal=items.reduce((a,x)=>a+x.amount,0),gst=subtotal*(+document.getElementById('gst').value||0)/100;let b={no:document.getElementById('billNo').value,date:document.getElementById('billDate').value,name,phone:document.getElementById('billPhone').value,items,gstRate:+document.getElementById('gst').value||0,subtotal,total:subtotal+gst,note:document.getElementById('billNote').value};db.bills.push(b);let c=db.customers.find(x=>x.phone&&x.phone===b.phone);if(!c)db.customers.push({name,phone:b.phone,address:''});persist();alert('बिल सेव हो गया।');showBill(b);initBill()}
function showBill(b){let rows=b.items.map((x,i)=>`<tr><td>${i+1}</td><td>${esc(x.description)}</td><td>${x.qty}</td><td>${money(x.rate)}</td><td>${money(x.amount)}</td></tr>`).join('');document.getElementById('billPreview').innerHTML=`<h2 style="text-align:center">रामलेख मीणा</h2><h3 style="text-align:center">मोटर वाइंडिंग & रिपेयरिंग</h3><p style="text-align:center">Mob. 6376096376</p><hr><p>बिल: ${b.no}　तारीख: ${b.date}</p><p>ग्राहक: ${esc(b.name)}　मोबाइल: ${esc(b.phone||'-')}</p><table><tr><th>क्र.</th><th>विवरण</th><th>मात्रा</th><th>दर</th><th>राशि</th></tr>${rows}</table><p class="right">कुल: ${money(b.subtotal)}<br>GST: ${money(b.total-b.subtotal)}<br><b>देय राशि: ${money(b.total)}</b></p><p>नोट: ${esc(b.note||'-')}</p><p style="text-align:right;margin-top:50px">हस्ताक्षर __________</p>`}
function printBill(){let b=db.bills[db.bills.length-1];if(!b){alert('पहले बिल सेव करें।');return}showBill(b);window.print()}
function addCustomer(){let name=custName.value.trim();if(!name){alert('नाम भरें');return}db.customers.push({name,phone:custPhone.value,address:custAddress.value});custName.value=custPhone.value=custAddress.value='';persist()}
function addStock(){let name=stockName.value.trim();if(!name){alert('सामान का नाम भरें');return}db.stock.push({name,qty:+stockQty.value||0,price:+stockPrice.value||0});stockName.value='';persist()}
function esc(s){return String(s||'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function render(){let today=new Date().toISOString().slice(0,10),tb=db.bills.filter(x=>x.date===today);todayBills.textContent=tb.length;todaySales.textContent=money(tb.reduce((a,x)=>a+x.total,0));customerCount.textContent=db.customers.length;stockCount.textContent=db.stock.length;allBills.textContent=db.bills.length;allSales.textContent=money(db.bills.reduce((a,x)=>a+x.total,0));customerList.innerHTML=db.customers.length?`<div class="tablewrap"><table><tr><th>नाम</th><th>मोबाइल</th><th>पता</th></tr>${db.customers.map(x=>`<tr><td>${esc(x.name)}</td><td>${esc(x.phone)}</td><td>${esc(x.address)}</td></tr>`).join('')}</table></div>`:'अभी ग्राहक नहीं हैं';stockList.innerHTML=db.stock.length?`<div class="tablewrap"><table><tr><th>सामान</th><th>मात्रा</th><th>रेट</th></tr>${db.stock.map(x=>`<tr><td>${esc(x.name)}</td><td>${x.qty}</td><td>${money(x.price)}</td></tr>`).join('')}</table></div>`:'अभी स्टॉक नहीं है';billList.innerHTML=db.bills.length?`<div class="tablewrap"><table><tr><th>बिल</th><th>तारीख</th><th>ग्राहक</th><th>राशि</th></tr>${db.bills.slice().reverse().map(x=>`<tr><td>${x.no}</td><td>${x.date}</td><td>${esc(x.name)}</td><td>${money(x.total)}</td></tr>`).join('')}</table></div>`:'अभी कोई बिल नहीं'}
function downloadBackup(){let blob=new Blob([JSON.stringify(db,null,2)],{type:'application/json'}),a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='Ramlekh-Motor-Winding-backup.json';a.click();URL.revokeObjectURL(a.href)}
function restoreBackup(e){let f=e.target.files[0];if(!f)return;let r=new FileReader();r.onload=()=>{try{let x=JSON.parse(r.result);if(!Array.isArray(x.bills)||!Array.isArray(x.customers)||!Array.isArray(x.stock))throw 0;db=x;persist();alert('बैकअप इम्पोर्ट हो गया।')}catch{alert('यह बैकअप फाइल सही नहीं है।')}};r.readAsText(f)}
initBill();addLine();render();
</script></body></html

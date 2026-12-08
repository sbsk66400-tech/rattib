
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101827">
<title>رَتّب — مساحتك اليومية</title>
<style>
:root {
--bg:#0b1220;
--panel:#131e30;
--line:#26364d;
--text:#f4f7fb;
--muted:#9aabc1;
--mint:#8be0c1;
}
* {box-sizing:border-box}
body {
margin:0;
background:radial-gradient(circle at 85% 0%,#1a3450,transparent 34%),var(--bg);
color:var(--text);
font-family:Arial,Tahoma,sans-serif;
min-height:100vh;
}
.app {
max-width:520px;
margin:auto;
padding:20px 18px 100px;
}
header {
display:flex;
justify-content:space-between;
align-items:center;
padding:20px 2px;
}
.brand {font-size:25px;font-weight:900}
.brand span {color:var(--mint)}
.date {font-size:12px;color:var(--muted);margin-top:5px}
.avatar {
width:43px;height:43px;border-radius:15px;
background:linear-gradient(145deg,#8be0c1,#6f9de9);
display:grid;place-items:center;color:#102033;font-weight:bold
}
.hero {
background:linear-gradient(135deg,#203a50,#17263b,#25364a);
border:1px solid #344b60;
border-radius:25px;padding:22px;
}
.eyebrow {font-size:12px;color:var(--mint)}
.hero h1 {font-size:25px;line-height:1.5}
.hero p {color:#b9c8d8;font-size:13px}
.progress-row {
display:flex;justify-content:space-between;
font-size:12px;margin:20px 0 9px
}
.track {height:8px;background:#ffffff20;border-radius:20px;overflow:hidden}
.fill {height:100%;width:0;background:var(--mint);transition:.3s}
.stats {
display:grid;grid-template-columns:repeat(3,1fr);
gap:10px;margin:15px 0 23px
}
.stat {
background:var(--panel);border:1px solid var(--line);
border-radius:17px;padding:14px 10px
}
.stat b {display:block;font-size:22px}
.stat small {font-size:11px;color:var(--muted)}
.section-head {
display:flex;justify-content:space-between;
align-items:center;margin:22px 2px 12px
}
.section-head button {
border:0;background:none;color:var(--mint);font-size:12px
}
.filters {display:flex;gap:8px}
.filter {
border:1px solid var(--line);background:var(--panel);
color:var(--muted);padding:9px 14px;
border-radius:30px;font-size:12px
}
.filter.active {background:var(--mint);color:#102033}
.tasks {display:grid;gap:9px;margin-top:12px}
.task {
display:flex;align-items:center;gap:11px;
padding:14px;background:var(--panel);
border:1px solid var(--line);border-radius:16px
}
.check {
width:25px;height:25px;border-radius:8px;
border:1px solid #62758d;background:transparent;color:#102033
}
.task.done .check {background:var(--mint)}
.task-main {flex:1;min-width:0}
.task-title {font-size:14px;font-weight:bold}
.task.done .task-title {
text-decoration:line-through;color:#8192a7
}
.task-meta {font-size:11px;color:var(--muted);margin-top:5px}
.delete {border:0;background:none;color:#8192a7;font-size:20px}
.empty {
text-align:center;padding:28px;
color:var(--muted);background:var(--panel);
border-radius:16px
}
.addbar {
position:fixed;bottom:0;left:0;right:0;
padding:12px 18px 25px;background:#0b1220
}
.addbtn {
width:100%;max-width:484px;display:block;margin:auto;
border:0;border-radius:17px;padding:16px;
background:var(--mint);color:#102033;
font-weight:bold;font-size:15px
}
.modal {
position:fixed;inset:0;background:#050a12c9;
display:none;align-items:flex-end;justify-content:center;
padding:15px
}
.modal.show {display:flex}
.sheet {
width:100%;max-width:490px;background:#172438;
border-radius:24px;padding:21px
}
.field {
width:100%;border:1px solid var(--line);
border-radius:13px;background:#0e1929;
color:white;padding:14px;font-size:15px;margin-bottom:10px
}
.actions {display:flex;gap:9px}
.actions button {
flex:1;padding:13px;border-radius:13px;
border:0;font-weight:bold
}
.save {background:var(--mint);color:#102033}
.cancel {background:#26364d;color:white}
</style>
</head>
<body>
<div class="app">
<header>
<div>
<div class="brand">رَتّب<span>.</span></div>
<div class="date" id="today"></div>
</div>
<div class="avatar">ر</div>
</header>

<section class="hero">
<div class="eyebrow">مساحتك · يومك · إنجازك</div>
<h1>كل إنجاز كبير<br>يبدأ بخطوة صغيرة.</h1>
<p>رتّب يومك بهدوء، وخلّ تركيزك على اللي يهم.</p>
<div class="progress-row">
<span>إنجاز اليوم</span>
<strong id="progressText">0%</strong>
</div>
<div class="track">
<div class="fill" id="progressFill"></div>
</div>
</section>

<section class="stats">
<div class="stat"><b id="totalCount">0</b><small>كل المهام</small></div>
<div class="stat"><b id="doneCount">0</b><small>مكتملة</small></div>
<div class="stat"><b id="leftCount">0</b><small>متبقية</small></div>
</section>

<div class="section-head">
<h2>مهامك</h2>
<button id="clearDone">حذف المكتمل</button>
</div>

<div class="filters">
<button class="filter active" data-filter="all">الكل</button>
<button class="filter" data-filter="active">قيد التنفيذ</button>
<button class="filter" data-filter="done">مكتملة</button>
</div>

<div class="tasks" id="tasks"></div>
</div>

<div class="addbar">
<button class="addbtn" id="openModal">＋ أضف مهمة جديدة</button>
</div>

<div class="modal" id="modal">
<div class="sheet">
<h3>مهمة جديدة</h3>
<input class="field" id="taskInput" maxlength="90" placeholder="وش حاب تنجز اليوم؟">
<select class="field" id="category">
<option value="شخصي">شخصي</option>
<option value="دراسة">دراسة</option>
<option value="عمل">عمل</option>
<option value="أخرى">أخرى</option>
</select>
<div class="actions">
<button class="cancel" id="cancel">إلغاء</button>
<button class="save" id="save">إضافة المهمة</button>
</div>
</div>
</div>

<script>
const KEY='rattib_tasks_v1';
let tasks=JSON.parse(localStorage.getItem(KEY)||'[]');
let filter='all';
const $=id=>document.getElementById(id);

$('today').textContent=new Intl.DateTimeFormat('ar-SA',{
weekday:'long',day:'numeric',month:'long'
}).format(new Date());

function persist(){
localStorage.setItem(KEY,JSON.stringify(tasks));
render();
}

function render(){
const done=tasks.filter(t=>t.done).length;
const total=tasks.length;
const left=total-done;
const pct=total?Math.round(done/total*100):0;

$('totalCount').textContent=total;
$('doneCount').textContent=done;
$('leftCount').textContent=left;
$('progressText').textContent=pct+'%';
$('progressFill').style.width=pct+'%';

const shown=tasks.filter(t=>
filter==='all'||(filter==='done'?t.done:!t.done)
);

$('tasks').innerHTML='';
if(!shown.length){
$('tasks').innerHTML='<div class="empty">ما عندك مهام هنا حالياً ✨<br>أضف مهمة وابدأ إنجازك.</div>';
}

shown.forEach(t=>{
const el=document.createElement('div');
el.className='task'+(t.done?' done':'');
el.innerHTML=`
<button class="check">${t.done?'✓':''}</button>
<div class="task-main">
<div class="task-title"></div>
<div class="task-meta"></div>
</div>
<button class="delete">×</button>
`;
el.querySelector('.task-title').textContent=t.title;
el.querySelector('.task-meta').textContent=t.category+' · '+t.date;

el.querySelector('.check').onclick=()=>{
t.done=!t.done;
persist();
};

el.querySelector('.delete').onclick=()=>{
tasks=tasks.filter(x=>x.id!==t.id);
persist();
};

$('tasks').appendChild(el);
});

document.querySelectorAll('.filter').forEach(b=>{
b.classList.toggle('active',b.dataset.filter===filter);
});
}

function close(){
$('modal').classList.remove('show');
}

$('openModal').onclick=()=>{
$('modal').classList.add('show');
$('taskInput').focus();
};

$('cancel').onclick=close;

$('modal').onclick=e=>{
if(e.target===$('modal'))close();
};

$('save').onclick=()=>{
const title=$('taskInput').value.trim();
if(!title){
$('taskInput').focus();
return;
}

tasks.unshift({
id:Date.now(),
title,
category:$('category').value,
date:new Intl.DateTimeFormat('ar-SA',{
day:'numeric',month:'short'
}).format(new Date()),
done:false
});

$('taskInput').value='';
close();
persist();
};

$('taskInput').addEventListener('keydown',e=>{
if(e.key==='Enter')$('save').click();
});

document.querySelectorAll('.filter').forEach(b=>{
b.onclick=()=>{
filter=b.dataset.filter;
render();
};
});

$('clearDone').onclick=()=>{
tasks=tasks.filter(t=>!t.done);
persist();
};

render();
</script>
</body>
</html>


<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>نابغه 2.0</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#101827;color:white;
 font-family:Tahoma,Arial,sans-serif
}
header{
 background:#172b45;padding:18px;text-align:center;
 border-bottom:2px solid #20c997
}
header h2{color:#20c997;margin:5px}
main{max-width:650px;margin:auto;padding:14px}
.status{
 background:#193b38;padding:12px;border-radius:10px;
 text-align:center;color:#64e6bd;margin-bottom:12px
}
#chat{
 height:48vh;min-height:250px;overflow-y:auto;
 background:#172337;padding:12px;border-radius:12px
}
.msg{
 padding:12px;margin:9px 0;border-radius:12px;
 line-height:1.9;white-space:pre-wrap
}
.user{background:#245b79;margin-right:25px}
.bot{background:#263b50;margin-left:25px}
input{
 width:100%;padding:13px;margin-top:9px;
 border-radius:9px;border:1px solid #456;
 background:#1b2a40;color:white;font-size:15px
}
button{
 padding:12px;border:0;border-radius:9px;
 background:#20a982;color:white;font-size:14px;
 cursor:pointer
}
.controls,.extra{
 display:flex;gap:7px;flex-wrap:wrap;margin-top:9px
}
.controls input{flex:1;min-width:100px}
.extra button{background:#304963;flex:1}
.small{font-size:12px;color:#bbb;text-align:center}
</style>
</head>
<body>

<header>
<h2>🧠 نابغه ۲.۰</h2>
<p>دستیار هوشمند شما</p>
</header>

<main>
<div class="status" id="status">
نابغه آماده است | حافظه آفلاین
</div>

<div id="chat"></div>

<div class="controls">
<input id="message" placeholder="پیام خود را بنویسید...">
<button onclick="sendMessage()">ارسال</button>
</div>

<div class="extra">
<button onclick="startVoice()">🎤 صحبت</button>
<button onclick="speakLast()">🔊 صدا</button>
<button onclick="showHistory()">🧠 حافظه</button>
<button onclick="searchMemory()">🔎 جست‌وجو</button>
<button onclick="clearChat()">🗑 پاک‌کردن صفحه</button>
</div>

<input id="search" placeholder="برای جست‌وجو در گفتگوهای قبلی بنویسید..." style="display:none">

<div class="small">
نابغه ۲.۰ | ذخیره خودکار گفتگوها در گوشی
</div>
</main>

<script>
const chat=document.getElementById("chat");
const input=document.getElementById("message");
const statusBox=document.getElementById("status");
const searchBox=document.getElementById("search");

let lastReply="سلام! من نابغه هستم.";
let history=[];

try{
 history=JSON.parse(localStorage.getItem("nabeghe_history")||"[]");
 if(!Array.isArray(history))history=[];
}catch(e){history=[];}

function saveHistory(){
 try{
  localStorage.setItem("nabeghe_history",JSON.stringify(history));
  statusBox.textContent="حافظه ذخیره شد | آفلاین";
 }catch(e){
  statusBox.textContent="فضای ذخیره‌سازی کافی نیست";
 }
}

function addMessage(text,type){
 const div=document.createElement("div");
 div.className="msg "+type;
 div.textContent=text;
 chat.appendChild(div);
 chat.scrollTop=chat.scrollHeight;
}

function showWelcome(){
 if(history.length===0){
  addMessage("سلام! من نابغه ۲.۰ هستم. 🌹\nگفتگوها را در حافظه گوشی ذخیره می‌کنم.", "bot");
 }else{
  addMessage("سلام دوباره! گفتگوهای قبلی شما در حافظه موجود است. ❤️","bot");
 }
}

function normalize(text){
 return text.toLowerCase().trim().replace(/[؟?!.,،]/g,"").replace(/\s+/g," ");
}

function answer(text){
 const q=normalize(text);

 // جست‌وجو در پرسش‌های قبلی
 for(let i=history.length-1;i>=0;i--){
  if(history[i].question && normalize(history[i].question)===q){
   return "این پرسش را قبلاً ذخیره کرده‌ام:\n"+history[i].answer;
  }
 }

 let reply="این پرسش را هنوز نمی‌دانم. اگر پاسخ آن را یاد بگیرم، می‌توانم برای استفاده‌های بعدی ذخیره کنم.";

 if(q.includes("سلام")) reply="سلام دوست عزیز! ❤️ من نابغه ۲.۰ هستم. خوش آمدی.";
 else if(q.includes("نام")) reply="نام من نابغه است؛ دستیار هوشمند شما.";
 else if(q.includes("خوبی")) reply="ممنون! آماده کمک به شما هستم.";
 else if(q.includes("وقت")||q.includes("ساعت")) reply="ساعت گوشی شما: "+new Date().toLocaleTimeString("fa-IR");
 else if(q.includes("تاریخ")) reply="تاریخ گوشی شما: "+new Date().toLocaleDateString("fa-IR");
 else if(q.includes("قرآن")) reply="قرآن کریم کتاب هدایت است. می‌توانیم آیه‌ها را کم‌کم تمرین کنیم.";
 else if(q.includes("کمک")) reply="پیام بنویس، صحبت کن یا از دکمه حافظه برای دیدن گفتگوهای قبلی استفاده کن.";
 else if(q.includes("خداحافظ")) reply="خدانگهدار دوست عزیز! هر وقت خواستی من آماده هستم.";
 else if(q.includes("آفلاین")) reply="من فرمان‌های ساده و اطلاعات ذخیره‌شده را بدون اینترنت پاسخ می‌دهم.";
 else if(q.includes("نسخه")) reply="من نابغه نسخه ۲.۰ هستم.";

 return reply;
}

function sendMessage(){
 const text=input.value.trim();
 if(!text)return;

 addMessage(text,"user");
 input.value="";

 const reply=answer(text);
 lastReply=reply;
 addMessage(reply,"bot");

 history.push({
  question:text,
  answer:reply,
  time:new Date().toISOString()
 });

 saveHistory();
}

input.addEventListener("keydown",e=>{
 if(e.key==="Enter")sendMessage();
});

function showHistory(){
 if(history.length===0){
  addMessage("هنوز گفتگوی ذخیره‌شده‌ای ندارم.","bot");
  return;
 }
 addMessage("🧠 حافظه نابغه:\nتعداد گفتگوهای ذخیره‌شده: "+history.length,"bot");
 history.slice(-10).forEach(item=>{
  addMessage("شما: "+item.question+"\nنابغه: "+item.answer,"bot");
 });
}

function searchMemory(){
 searchBox.style.display="block";
 searchBox.focus();
 searchBox.onkeydown=function(e){
  if(e.key==="Enter"){
   const term=normalize(searchBox.value);
   const found=history.filter(item=>
    normalize(item.question).includes(term)||
    normalize(item.answer).includes(term)
   );
   addMessage("نتیجه جست‌وجو: "+found.length+" مورد","bot");
   found.slice(-10).forEach(item=>{
    addMessage("شما: "+item.question+"\nنابغه: "+item.answer,"bot");
   });
  }
 };
}

function clearChat(){
 if(confirm("فقط صفحه گفتگو پاک شود؟ حافظه ذخیره‌شده باقی می‌ماند.")){
  chat.innerHTML="";
 }
}

function speakLast(){
 if(!("speechSynthesis" in window)){
  alert("صدای گوشی پشتیبانی نمی‌شود.");
  return;
 }
 speechSynthesis.cancel();
 const u=new SpeechSynthesisUtterance(lastReply);
 u.lang="fa-IR";
 u.rate=0.9;
 speechSynthesis.speak(u);
}

function startVoice(){
 const SR=window.SpeechRecognition||window.webkitSpeechRecognition;
 if(!SR){
  alert("تشخیص گفتار در این مرورگر پشتیبانی نمی‌شود.");
  return;
 }
 const r=new SR();
 r.lang="fa-IR";
 r.onstart=()=>statusBox.textContent="🎤 گوش می‌دهم...";
 r.onresult=e=>{
  input.value=e.results[0][0].transcript;
  statusBox.textContent="پیام دریافت شد";
  sendMessage();
 };
 r.onerror=()=>statusBox.textContent="خطا در میکروفون یا تشخیص صدا";
 r.onend=()=>statusBox.textContent="نابغه آماده است | حافظه آفلاین";
 r.start();
}

showWelcome();
</script>
</body>
</html>
# Nabeghe-AI
دستیار هوش مصنوعی نابغه با قابلیت گفت‌وگوی صوتی و نوشتاری، چندزبانه و حالت آنلاین و آفلاین.

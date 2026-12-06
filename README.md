
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#123b35">
<title>وصال | WESAL</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f2f6f4;color:#172c26;font-family:Tahoma,Arial,sans-serif}
header{background:#123b35;color:white;padding:17px;position:sticky;top:0;z-index:5}
.head{max-width:700px;margin:auto;display:flex;align-items:center;justify-content:space-between}
.logo{font-size:25px;font-weight:bold}
.logo small{display:block;font-size:10px;color:#c4ddd4}
.search{background:#ffffff20;border-radius:22px;padding:10px 15px;font-size:12px}
main{max-width:680px;margin:18px auto;padding:0 12px 85px}
.welcome{padding:20px;background:linear-gradient(125deg,#123b35,#25836a);border-radius:17px;color:white;margin-bottom:15px}
.welcome h2{margin:0 0 8px;font-size:20px}
.welcome p{font-size:13px;line-height:1.8;margin:0}
.card{background:white;border:1px solid #e5ece8;border-radius:15px;padding:15px;margin-bottom:14px;box-shadow:0 3px 14px #173b3210}
.stories{display:flex;gap:15px;overflow-x:auto;text-align:center;font-size:11px;color:#52665e}
.story{min-width:65px}
.circle{width:53px;height:53px;margin:0 auto 7px;border-radius:50%;background:#e2f2eb;border:3px solid #b1d9c8;display:grid;place-items:center;font-size:21px}
.avatar{width:42px;height:42px;border-radius:50%;background:#dceee6;color:#123b35;display:grid;place-items:center;font-weight:bold}
.composer-head{display:flex;align-items:center;gap:10px;margin-bottom:12px}
textarea{width:100%;min-height:85px;padding:13px;border:0;border-radius:11px;background:#f3f7f5;font:14px Tahoma;resize:vertical;outline:none}
button{cursor:pointer;font-family:Tahoma}
.publish{background:#176b58;color:white;border:0;border-radius:9px;padding:11px 19px;font-weight:bold}
.bottom{display:flex;align-items:center;justify-content:space-between;margin-top:12px}
.tools{font-size:11px;color:#718078}
.posthead{display:flex;align-items:center;gap:10px}
.posthead strong{font-size:13px}
.date{display:block;color:#89958f;font-size:10px;margin-top:5px}
.posttext{font-size:14px;line-height:1.9;white-space:pre-wrap;margin:15px 0}
.stats{font-size:11px;color:#77857e;border-bottom:1px solid #edf0ee;padding:10px 0}
.actions{display:flex;gap:5px;padding-top:9px}
.actions button{flex:1;border:0;background:white;color:#53685e;padding:10px 3px;border-radius:9px}
.actions button:hover,.actions button.liked{background:#e6f3ed;color:#176b58}
.commentbox{display:flex;gap:7px;margin-top:9px}
.commentbox input{min-width:0;flex:1;border:1px solid #e5ece8;border-radius:20px;padding:10px;font-size:11px}
.commentbox button{background:#176b58;color:white;border:0;border-radius:18px;padding:8px 13px}
.comments{font-size:12px;color:#52665e;line-height:2;margin-top:8px}
nav{position:fixed;bottom:0;left:0;right:0;background:white;border-top:1px solid #e5ece8;display:flex;justify-content:space-around;padding:11px 3px;z-index:10}
nav button{background:none;border:0;color:#52665e;font-size:11px}
nav b{display:block;font-size:19px;margin-bottom:4px;color:#176b58}
@media(min-width:700px){main{padding-left:18px;padding-right:18px}}
</style>
</head>
<body>
<header><div class="head">
<div class="logo">وصال<small>W E S A L · تواصل يجمعنا</small></div>
<div class="search">⌕ بحث في وصال</div>
</div></header>
<main>
<section class="welcome">
<h2>أهلاً بك في وصال 🌿</h2>
<p>منصة تجمعنا وتقرّب المسافات. شارك أفكارك ولحظاتك وتواصل مع مجتمعك.</p>
</section>

<section class="card stories">
<div class="story"><div class="circle">＋</div>قصتك</div>
<div class="story"><div class="circle">🌿</div>لحظات</div>
<div class="story"><div class="circle">☀</div>يوم جديد</div>
<div class="story"><div class="circle">✨</div>ذكريات</div>
<div class="story"><div class="circle">💬</div>الأصدقاء</div>
</section>

<section class="card">
<div class="composer-head"><div class="avatar">و</div><strong>إنشاء منشور جديد</strong></div>
<textarea id="postText" placeholder="بماذا تفكر؟ شارك مجتمع وصال..."></textarea>
<div class="bottom">
<span class="tools">▧ صورة　 ▶ فيديو　 ☺ شعور</span>
<button class="publish" onclick="addPost()">نشر الآن</button>
</div>
</section>

<section id="feed"></section>
</main>

<nav>
<button><b>⌂</b>الرئيسية</button>
<button><b>♙</b>الأصدقاء</button>
<button onclick="document.getElementById('postText').focus()"><b>＋</b>إنشاء</button>
<button><b>✉</b>الرسائل</button>
<button><b>●</b>حسابي</button>
</nav>

<script>
let posts=[];
try{posts=JSON.parse(localStorage.getItem("wesal_posts")||"[]")}catch(e){posts=[]}
function save(){localStorage.setItem("wesal_posts",JSON.stringify(posts))}
function render(){
const feed=document.getElementById("feed");
feed.innerHTML="";
if(posts.length===0){
const empty=document.createElement("div");
empty.className="card";
empty.style.textAlign="center";
empty.textContent="لا توجد منشورات حتى الآن. كن أول من ينشر في وصال!";
feed.appendChild(empty);
return;
}
posts.forEach((p,i)=>{
const card=document.createElement("article");
card.className="card";
const head=document.createElement("div");
head.className="posthead";
const avatar=document.createElement("div");
avatar.className="avatar";
avatar.textContent="و";
const info=document.createElement("div");
const name=document.createElement("strong");
name.textContent="عضو في وصال";
const date=document.createElement("small");
date.className="date";
date.textContent=p.date;
info.append(name,date);
head.append(avatar,info);
const body=document.createElement("p");
body.className="posttext";
body.textContent=p.text;
const stats=document.createElement("div");
stats.className="stats";
stats.textContent="👍 "+p.likes+" إعجاب · "+p.comments.length+" تعليق";
const actions=document.createElement("div");
actions.className="actions";
const like=document.createElement("button");
like.className=p.liked?"liked":"";
like.textContent=p.liked?"♥ أعجبك":"♡ إعجاب";
like.onclick=()=>{
posts[i].liked=!posts[i].liked;
posts[i].likes+=posts[i].liked?1:-1;
save();render();
};
const comment=document.createElement("button");
comment.textContent="◯ تعليق";
comment.onclick=()=>card.querySelector("input").focus();
const share=document.createElement("button");
share.textContent="↗ مشاركة";
share.onclick=()=>{
if(navigator.share)navigator.share({text:p.text}).catch(()=>{});
else alert("يمكنك نسخ المنشور ومشاركته");
};
actions.append(like,comment,share);
const box=document.createElement("div");
box.className="commentbox";
const input=document.createElement("input");
input.placeholder="اكتب تعليقاً...";
const send=document.createElement("button");
send.textContent="إرسال";
send.onclick=()=>{
let value=input.value.trim();
if(!value)return;
posts[i].comments.push(value);
save();render();
};
input.onkeydown=e=>{if(e.key==="Enter")send.click()};
box.append(input,send);
card.append(head,body,stats,actions,box);
if(p.comments.length){
const comments=document.createElement("div");
comments.className="comments";
comments.textContent=p.comments.map(x=>"💬 "+x).join("　");
card.appendChild(comments);
}
feed.appendChild(card);
});
}
function addPost(){
const field=document.getElementById("postText");
const value=field.value.trim();
if(!value){alert("اكتب منشورك أولاً");return}
posts.unshift({
text:value,
date:new Date().toLocaleString("ar-EG"),
likes:0,
liked:false,
comments:[]
});
save();
field.value="";
render();
}
render();
</script>
</body>
</html>
# WESAL
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#123b35">
  <title>وصال | WESAL</title>
  <style>
    *{box-sizing:border-box}
    body{margin:0;background:#f0f2f5;font-family:Arial,sans-serif;color:#172b27}
    header{background:#123b35;color:white;padding:18px;text-align:center}
    header h1{margin:0;font-size:27px}
    header p{margin:6px 0 0;color:#d6e8e2}
    main{max-width:650px;margin:18px auto;padding:0 12px}
    .card{background:white;border-radius:13px;padding:16px;margin-bottom:14px;box-shadow:0 2px 8px #0000000d}
    textarea{width:100%;min-height:90px;border:1px solid #ddd;border-radius:9px;padding:12px;font-size:16px;resize:vertical}
    button{border:0;border-radius:9px;padding:11px 17px;background:#176b58;color:white;font-size:15px;cursor:pointer}
    .post{line-height:1.7}
    .post-head{font-weight:bold;margin-bottom:8px}
    .actions{display:flex;gap:10px;margin-top:12px}
    .actions button{background:#edf5f2;color:#176b58}
    nav{position:sticky;bottom:0;background:white;display:flex;justify-content:space-around;padding:13px 4px;box-shadow:0 -2px 10px #0001}
    nav span{font-size:13px;color:#176b58}
    .muted{color:#777;font-size:13px}
  </style>
</head>
<body>
  <header>
    <h1>وصال | WESAL</h1>
    <p>عالم يجمعنا.. وتواصل يقربنا</p>
  </header>

  <main>
    <section class="card">
      <h3>بماذا تفكر؟</h3>
      <textarea id="postText" placeholder="اكتب منشورك هنا..."></textarea>
      <br><br>
      <button onclick="addPost()">نشر المنشور</button>
    </section>

    <section id="posts"></section>
  </main>

  <nav>
    <span>🏠 الرئيسية</span>
    <span>👥 الأصدقاء</span>
    <span>➕ إنشاء</span>
    <span>💬 الرسائل</span>
    <span>👤 حسابي</span>
  </nav>

  <script>
    let posts = JSON.parse(localStorage.getItem("wesal_posts") || "[]");

    function savePosts(){
      localStorage.setItem("wesal_posts", JSON.stringify(posts));
    }

    function renderPosts(){
      const area = document.getElementById("posts");
      area.innerHTML = "";

      posts.forEach((post,index)=>{
        const card = document.createElement("article");
        card.className = "card post";

        const head = document.createElement("div");
        head.className = "post-head";
        head.textContent = "عضو في وصال";

        const body = document.createElement("p");
        body.textContent = post.text;

        const date = document.createElement("div");
        date.className = "muted";
        date.textContent = post.date;

        const actions = document.createElement("div");
        actions.className = "actions";

        const like = document.createElement("button");
        like.textContent = "👍 إعجاب " + post.likes;
        like.onclick = ()=>{
          posts[index].likes++;
          savePosts();
          renderPosts();
        };

        actions.appendChild(like);
        card.append(head,body,date,actions);
        area.appendChild(card);
      });
    }

    function addPost(){
      const field = document.getElementById("postText");
      const text = field.value.trim();

      if(!text){
        alert("اكتب شيئًا قبل النشر");
        return;
      }

      posts.unshift({
        text:text,
        likes:0,
        date:new Date().toLocaleString("ar-EG")
      });

      savePosts();
      field.value = "";
      renderPosts();
    }

    renderPosts();
  </script>
</body>
</html>

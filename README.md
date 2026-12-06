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

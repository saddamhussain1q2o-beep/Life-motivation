# Life-motivation
Best
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Life Motivation & Shayari</title>
  <style>
    body{font-family:Arial, sans-serif;background:#0f172a;color:#f8fafc;margin:0;padding:20px}
    h1{text-align:center;color:#38bdf8}
    .category-btns{display:flex;gap:10px;flex-wrap:wrap;justify-content:center;margin:15px 0}
    button{background:#1e293b;color:#f8fafc;padding:10px 16px;border:none;border-radius:8px;cursor:pointer}
    button:hover{background:#334155}
    .card{background:#1e293b;border-radius:10px;padding:16px;margin-top:15px;box-shadow:0 4px 10px rgba(0,0,0,.5);text-align:center;font-size:18px;line-height:1.6}
  </style>
</head>
<body>
  <h1>✨ Life Motivation & Shayari App ✨</h1>

  <div class="category-btns">
    <button onclick="showRandom('motivation')">Motivation</button>
    <button onclick="showRandom('success')">Success</button>
    <button onclick="showRandom('urdu')">Urdu Shayari</button>
    <button onclick="showRandom('english')">English Shayari</button>
    <button onclick="showRandom('all')">Mix</button>
  </div>

  <div id="output" class="card">👇 Button dabao aur shuru karo 👇</div>

  <script>
    const data = {
      motivation: [
        "Har subah ek nayi umeed ke sath uthna, zindagi ki asli jeet hai.",
        "Himmat wo roshni hai jo andheron me bhi raasta dikhati hai.",
        "Dream big, start small, but start today."
      ],
      success: [
        "Mehnat se zyada koi jadugar nahi hota.",
        "Success unhi ko milti hai jo kabhi rukte nahi.",
        "Failure is not opposite of success, it’s part of success."
      ],
      urdu: [
        "Zindagi ki raah me jazbaat hi asal daulat hain.",
        "Meri khamoshi meri taqat hai, meri soch meri pehchaan.",
        "Woh waqt hi kya jo tarsaye na, woh jazba hi kya jo jalaye na."
      ],
      english: [
        "Your only limit is your mind.",
        "Work hard in silence, let success make the noise.",
        "Stars can’t shine without darkness."
      ]
    };

    function showRandom(type){
      let list = [];
      if(type==="all"){
        list = [...data.motivation, ...data.success, ...data.urdu, ...data.english];
      } else {
        list = data[type];
      }
      const random = list[Math.floor(Math.random() * list.length)];
      document.getElementById('output').textContent = random;
    }
  </script>
</body>
</html>

---
layout: posts
title: "Random stuff"
desc: Idk
mainColor: "#205a9c"
textColor: "#d5c57b"
accentColor: "#203962"
button: "#E5EDF5"
fontTitoli: 
fontTesto:
image:
favicon:
titImage: /images/kghostface.gif
pet: /images/nav/pets/gengar.gif
tags: [Markdown,R]
---
<html>
<head>
  <meta charset="UTF-8">
  <title>Calcola</title>
  <style>
    :root { --paper: #205a9c; }
    .contatti {
      display: flex;
      flex-direction: column;
      gap: 0.8rem;
      max-width: 300px;
    }
    .contatti input {
      font: inherit;
      padding: 0.6rem 0.8rem;
      border: 2px solid #2494f5bd;
      border-radius: 0.3rem;
    }
    .contatti button {
      align-self: center;
      font: inherit;
      font-weight: 700;
      background: #00e909;
      color: var(--text-color);
      border: none;
      padding: 0.6rem 1.4rem;
      border-radius: 5px;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <h1 style="text-align: center;  padding: 20px 20px 20px 20px">Cose a caso che mi va di fare</h1>

  <div class="card" style="padding: 16px 25px 30px 50px; border-radius: 25px;"> 
    <img src"{{ '/images/Terra_macchinina.gif' | relative_url }}">
    <form class="contatti" onsubmit="Calcola(event)">
      <input type="number" id="number" name="number" required>
      <button type="submit">Send</button>
    </form>
    <p id="res"></p>
  </div>



  <script>
    function Calcola(e) {
      e.preventDefault();
      const n = Number(document.getElementById("number").value);
      document.getElementById("res").textContent = n * 10;
    }
  </script>
</body>
</html>

---
layout: posts
title: "Random stuff"
desc: Idk
mainColor: "#b7130b"
textColor: "#ff6232"
accentColor: "#560000"
button: "#b7130b"
fontTitoli: 
fontTesto:
image:
favicon:
titImage: /images/kghostface.gif
pet: /images/nav/pets/gengar.gif
tags: [Markdown,R]
---

<body>
  <h1> Heyy</h1>

  <form method="POST">
        <label for="email">From:</label>
        <input type="number" id="number" name="number" required>
        <input type="text" name="_gotcha" style="display:none" tabindex="-1" autocomplete="off">
        <button  onclick="Calcola(number)">Send</button>
      </form>

      <p id="res"></p>
</body>

<script>
  function Calcola(number){
    return number*10;
  }
  document.getElementById("res").innerHTML = Calcola(number);
</script>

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
<style>
  :root { --paper: #630000; }
  .hero h1 {
    background-position: center 20% !important;
  }
</style>
<body>
  <h1> Heyy</h1>
<input type="number" id="number" name="number" required>
        <button  onclick="Calcola(document.getElementById('number').value)">Send</button>
      <p id="res"></p>
</body>

<script>
  function Calcola(n){
    document.getElementById("res").innerHTML = n*10;
  }

</script>

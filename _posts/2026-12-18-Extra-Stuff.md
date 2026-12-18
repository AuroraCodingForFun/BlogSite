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
  :root { --paper: #208b94; }
  .hero h1 {
    background-position: center 20% !important;
  }
  .contatti input,
.contatti textarea {
  font: inherit;
  padding: 0.6rem 0.8rem;
  border: 2px solid #2494f5bd;
  border-radius: 0.3rem;
}

.contatti button {
  align-self: flex-center;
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

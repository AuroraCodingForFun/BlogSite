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
  <style>
:root { --paper: #205a9c; }
.giri-card {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  max-width: 520px;
  padding: 0 1.5rem 0 0;
  background: #d9d9d9;
  border-radius: 25px;
}
.giri-img {
  flex-shrink: 0;
  width: 200px;
  height: 200px;
  background: #fff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}
.giri-img img {
  width: 100%;
  height: auto;
  display: block;
}
.giri-form {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 0.6rem;
}
.giri-form label {
  font-size: 1.05rem;
  line-height: 1.3;
}
.giri-form input {
  font: inherit;
  width: 100%;
  padding: 0.5rem 1rem;
  text-align: center;
  background: #fff;
  border: 2px solid #2494f5;
  border-radius: 999px;
}
.giri-form input:focus {
  outline: none;
  box-shadow: 0 0 0 3px #2494f540;
}
.giri-form #res {
  margin: 0;
  font-weight: 700;
  min-height: 1.3em;
}
@media (max-width: 520px) {
  .giri-card { flex-direction: column; padding: 0 1.2rem 1.5rem; }
  .giri-img { margin-top: -0.5rem; }
}
.giri-form button {
  font: inherit;
  font-weight: 700;
  background: #2494f5;
  color: #fff;
  border: none;
  padding: 0.45rem 1.4rem;
  border-radius: 999px;
  cursor: pointer;
}
.giri-form button:hover {
  background: #1a7fd6;
}
</style>
</head>
<body>
  <h1 style="text-align: center;  padding: 20px 20px 20px 20px">Cose a caso che mi va di fare</h1>

<div class="giri-card">
  <div class="giri-img">
    <img src="{{ '/images/Terra_macchinina.gif' | relative_url }}" alt="La Terra con una macchinina gialla che gira attorno all'equatore">
  </div>

  <form class="giri-form" onsubmit="Calcola(event)">
    <label for="km">Quanti giri attorno all'equatore ha fatto la tua macchina?</label>
    <input type="number" id="km" name="km" min="0" step="any"
           placeholder="Chilometri della tua macchina" required>
      <button type="submit">Send</button>
    <p id="res" aria-live="polite"></p>
  </form>
</div>

<script>
  function Calcola(e) {
    e.preventDefault();
    const km = Number(document.getElementById("km").value);
    const giri = km / 40075;
    document.getElementById("res").textContent =
      `Hai fatto ${giri.toLocaleString("it-IT", { maximumFractionDigits: 2 })} giri dell'equatore!`;
  }
</script>
</body>
</html>

---
layout: posts
title: "Studying Java (Object Oriented Exham)"
desc: Esercizi in preparazione dell'esame di Programmazione ad Oggetti
mainColor: "#100b08"
textColor: "#823d01"
accentColor: "#fc7907"
button: "#fc7907"
fontTitoli: "VT323"
fontTesto: "Genos"
image: /images/Java.jpg
favicon: /images/favicons/java-logo.png
titImage: /images/header/white cat.jpg
pet: /images/nav/pets/dragonite.gif
tags: [Markdown, Java]
---
<style>
:root { --paper: #100b08; }
</style>

  <div style="font-size:16px;">
    <h1 style="text-align: center;  padding: 20px 20px 20px 20px">Objected Oriented Programming Exham</h1>
  </div>
  <div class="center" style="margin-bottom:20px">
    <a class="button" href="https://github.com/AuroraCodingForFun/OOP-Exercises">Click here to check it out!</a>
  </div>
<div>
  <div class="card" style="padding: 16px 25px 30px 50px; border-radius: 25px;">
    <div class="indice">
      <div id="contenuto">Caricamento...</div>
    </div>
  </div>
  <br>
</div>

<script src="https://cdn.jsdelivr.net/npm/marked@12.0.2/marked.min.js"></script>
<script>
  (function () {
    const url = "https://raw.githubusercontent.com/AuroraCodingForFun/SocialNetworkAnalysis/refs/heads/main/README.md";
    const el = document.getElementById("contenuto");
    fetch(url)
      .then(r => {
        if (!r.ok) throw new Error(r.status);
        return r.text();
      })
      .then(md => { el.innerHTML = marked.parse(md); })
      .catch(err => { el.textContent = "Errore: " + err; });
  })();
</script>

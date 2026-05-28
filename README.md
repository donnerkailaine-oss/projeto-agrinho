# 1Conexão do Campo e a Cidade
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Agrinho 2026</title>
  <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
  <h1>Do Campo à Cidade</h1>
  <p>Uma conexão que alimenta o Brasil</p>
</header>

<nav>
  <a href="#campo">Campo</a>
  <a href="#tecnologia">Tecnologia</a>
  <a href="#sustentabilidade">Sustentabilidade</a>
  <a href="#quiz">Quiz</a>
</nav>

<section id="campo" class="card">
  <h2>O Campo Produz</h2>
  <p>Os agricultores trabalham diariamente para produzir alimentos.</p>
</section>

<section id="tecnologia" class="card">
  <h2>Tecnologia no Campo</h2>
  <p>Drones e máquinas modernas ajudam na produção agrícola.</p>

  <button onclick="curiosidade()">
    Ver Curiosidade
  </button>
</section>

<section id="sustentabilidade" class="card">
  <h2>Sustentabilidade</h2>
  <p>Preservar a natureza é garantir alimento para o futuro.</p>
</section>

<section id="quiz" class="card">
  <h2>Quiz Agrinho</h2>

  <p>Qual tecnologia ajuda os agricultores?</p>

  <button onclick="respostaCorreta()">
    Drones
  </button>

  <button onclick="respostaErrada()">
    Poluição
  </button>
</section>

<script src="script.js"></script>

</body>
</html>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: #e8f5e9;
}

header {
  background: #2e7d32;
  color: white;
  text-align: center;
  padding: 30px;
}

nav {
  background: #388e3c;
  padding: 15px;
  text-align: center;
}

nav a {
  color: white;
  margin: 10px;
  text-decoration: none;
  font-weight: bold;
}

.card {
  background: white;
  width: 85%;
  margin: 30px auto;
  padding: 25px;
  border-radius: 15px;
  box-shadow: 0 5px 10px rgba(0,0,0,0.2);
}

button {
  background: #ff9800;
  color: white;
  border: none;
  padding: 12px 20px;
  border-radius: 10px;
  cursor: pointer;
  margin-top: 10px;
}

button:hover {
  background: #f57c00;
}
function curiosidade() {
  alert("Os drones ajudam a monitorar plantações!");
}

function respostaCorreta() {
  alert("Parabéns! Resposta correta.");
}

function respostaErrada() {
  alert("Tente novamente.");
}

# REVENDAS-BARATAS
Vendas baratas site
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Achadinhos Baratos</title>

<style>
body {
  margin: 0;
  background: #0a0a0a;
  color: white;
  font-family: Arial;
}

/* HEADER */
header {
  display: flex;
  justify-content: center;
  gap: 30px;
  padding: 15px;
  border-bottom: 2px solid #a020f0;
}

header span {
  color: #a020f0;
  font-weight: bold;
  cursor: pointer;
}

/* TITULO */
h1 {
  text-align: center;
  color: #a020f0;
}

/* PRODUTOS */
.container {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
}

.card {
  background: #111;
  border: 2px solid #a020f0;
  border-radius: 15px;
  margin: 15px;
  width: 220px;
  padding: 15px;
  text-align: center;
  box-shadow: 0 0 10px #a020f0;
  transition: 0.3s;
}

.card:hover {
  transform: scale(1.05);
}

.card img {
  width: 100%;
  border-radius: 10px;
}

.price {
  color: #00ff99;
  font-weight: bold;
}

button {
  margin-top: 10px;
  padding: 10px;
  width: 100%;
  border: none;
  background: #a020f0;
  color: black;
  font-weight: bold;
  cursor: pointer;
}

button:hover {
  background: #d080ff;
}

/* MODAIS */
.modal {
  display: none;
  position: fixed;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.8);
  top: 0;
  left: 0;
  justify-content: center;
  align-items: center;
}

.box {
  background: #111;
  padding: 20px;
  border-radius: 10px;
  border: 2px solid #a020f0;
  text-align: center;
}

.box input {
  display: block;
  margin: 10px auto;
  padding: 10px;
  background: black;
  border: 2px solid #a020f0;
  color: white;
}
</style>

</head>
<body>

<header>
  <span onclick="mostrarLoja()">🛒 Comprar</span>
  <span onclick="abrirLogin()">🔐 Administrador</span>
</header>

<h1>💸 Achadinhos Baratos 💸</h1>

<div id="loja" class="container"></div>

<!-- LOGIN -->
<div id="login" class="modal">
  <div class="box">
    <h2>Área ADM</h2>
    <input type="password" id="senha" placeholder="Senha">
    <button onclick="entrar()">Entrar</button>
  </div>
</div>

<!-- ADM -->
<div id="admin" class="modal">
  <div class="box">
    <h2>Painel ADM</h2>

    <input id="nome" placeholder="Nome do produto">
    <input id="valor" placeholder="Valor">
    <input id="link" placeholder="Link afiliado">
    <input id="img" placeholder="URL da imagem">

    <button onclick="add()">Adicionar Produto</button>
  </div>
</div>

<script>
let produtos = JSON.parse(localStorage.getItem("produtos")) || [];

function render() {
  let loja = document.getElementById("loja");
  loja.innerHTML = "";

  produtos.forEach(p => {
    loja.innerHTML += `
      <div class="card">
        <img src="${p.img}">
        <h3>${p.nome}</h3>
        <p class="price">R$ ${p.valor}</p>
        <button onclick="window.open('${p.link}')">Comprar</button>
      </div>
    `;
  });
}

function add() {
  let nome = document.getElementById("nome").value;
  let valor = document.getElementById("valor").value;
  let link = document.getElementById("link").value;
  let img = document.getElementById("img").value;

  produtos.push({ nome, valor, link, img });
  localStorage.setItem("produtos", JSON.stringify(produtos));

  fechar();
  render();
}

function abrirLogin() {
  document.getElementById("login").style.display = "flex";
}

function entrar() {
  let senha = document.getElementById("senha").value;

  if (senha === "0407-2817") {
    document.getElementById("login").style.display = "none";
    document.getElementById("admin").style.display = "flex";
  } else {
    alert("Senha errada!");
  }
}

function mostrarLoja() {
  fechar();
}

function fechar() {
  document.getElementById("login").style.display = "none";
  document.getElementById("admin").style.display = "none";
}

render();
</script>

</body>
</html>

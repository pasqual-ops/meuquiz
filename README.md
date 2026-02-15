<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Quiz</title>

  <style>
    body{
      font-family: Arial, sans-serif;
      background:#111;
      color:white;
      display:flex;
      justify-content:center;
      align-items:center;
      min-height:100vh;
      margin:0;
    }

    .box{
      width: 90%;
      max-width: 520px;
      background:#1c1c1c;
      padding:25px;
      border-radius:18px;
      box-shadow: 0 0 15px rgba(0,0,0,0.4);
    }

    h1{
      margin-top:0;
      font-size:26px;
    }

    .placar{
      font-size:14px;
      opacity: 0.8;
      margin-top: -8px;
      margin-bottom: 12px;
    }

    .pergunta{
      font-size:18px;
      margin: 18px 0;
    }

    button{
      width:100%;
      margin-top:10px;
      padding:12px;
      border:none;
      border-radius:12px;
      font-size:16px;
      cursor:pointer;
      transition: 0.2s;
    }

    .opcao{
      background:#2b2b2b;
      color:white;
    }

    .opcao:hover{
      background:#3a3a3a;
    }

    .btn{
      background:#00b894;
      color:black;
      font-weight:bold;
    }

    .resultado{
      margin-top:15px;
      font-size:18px;
      font-weight:bold;
    }
  </style>
</head>

<body>
  <div class="box">
    <h1>Quiz 😄</h1>

    <div class="placar" id="placar"></div>

    <div class="pergunta" id="pergunta"></div>

    <div id="opcoes"></div>

    <button class="btn" id="btnProxima" onclick="proximaPergunta()" disabled>
      Próxima
    </button>

    <button class="btn" onclick="reiniciar()">Reiniciar</button>

    <div class="resultado" id="resultado"></div>
  </div>

  <script>
    const perguntas = [
      {
        pergunta: "1) Quanto é 2 + 2?",
        opcoes: ["3", "4", "5", "22"],
        certa: 1
      },
      {
        pergunta: "2) Qual é a capital do Brasil?",
        opcoes: ["São Paulo", "Rio de Janeiro", "Brasília", "Salvador"],
        certa: 2
      },
      {
        pergunta: "3) Qual desses é um sistema operacional?",
        opcoes: ["Windows", "Google", "YouTube", "TikTok"],
        certa: 0
      },
      {
        pergunta: "4) Qual desses é a luta que o desenvolvedor(a) mais gosta?",
        opcoes: ["capoeira", "boxe", "muay thai", "judô"],
        certa: 0
      },
      {
        pergunta: "5) Qual é o nome do desenvolvedor(a)?",
        opcoes: ["carlos", "josé", "maria", "jorge"],
        certa: 3
      },
      {
        pergunta: "6) Qual é a cor do céu em um dia normal?",
        opcoes: ["Verde", "Azul", "Rosa", "Preto"],
        certa: 1
      }
    ];

    let indice = 0;
    let pontos = 0;
    let respondeu = false;

    function atualizarPlacar() {
      document.getElementById("placar").innerText =
        "Pergunta " + (indice + 1) + " de " + perguntas.length;
    }

    function mostrarPergunta() {
      document.getElementById("resultado").innerText = "";
      document.getElementById("btnProxima").disabled = true;
      respondeu = false;

      atualizarPlacar();

      const p = perguntas[indice];
      document.getElementById("pergunta").innerText = p.pergunta;

      const divOpcoes = document.getElementById("opcoes");
      divOpcoes.innerHTML = "";

      for (let i = 0; i < p.opcoes.length; i++) {
        const botao = document.createElement("button");
        botao.className = "opcao";
        botao.innerText = p.opcoes[i];

        botao.onclick = function () {
          responder(i);
        };

        divOpcoes.appendChild(botao);
      }
    }

    function travarOpcoes() {
      const botoes = document.querySelectorAll("#opcoes button");
      botoes.forEach(btn => {
        btn.disabled = true;
        btn.style.cursor = "default";
      });
    }

    function pintarRespostas(opcaoEscolhida) {
      const botoes = document.querySelectorAll("#opcoes button");

      // pinta a certa de verde
      botoes[perguntas[indice].certa].style.background = "#2ecc71";
      botoes[perguntas[indice].certa].style.color = "black";
      botoes[perguntas[indice].certa].style.fontWeight = "bold";

      // se errou, pinta a escolhida de vermelho
      if (opcaoEscolhida !== perguntas[indice].certa) {
        botoes[opcaoEscolhida].style.background = "#e74c3c";
        botoes[opcaoEscolhida].style.color = "white";
        botoes[opcaoEscolhida].style.fontWeight = "bold";
      }
    }

    function responder(opcaoEscolhida) {
      if (respondeu) return;
      respondeu = true;

      const p = perguntas[indice];

      if (opcaoEscolhida === p.certa) {
        pontos++;
        document.getElementById("resultado").innerText = "Acertou 😄";
      } else {
        const respostaCerta = p.opcoes[p.certa];
        document.getElementById("resultado").innerText =
          "Errou 😅 A resposta certa era: " + respostaCerta;
      }

      pintarRespostas(opcaoEscolhida);
      travarOpcoes();

      document.getElementById("btnProxima").disabled = false;
    }

    function proximaPergunta() {
      indice++;

      if (indice < perguntas.length) {
        mostrarPergunta();
      } else {
        mostrarResultadoFinal();
      }
    }

    function mostrarResultadoFinal() {
      document.getElementById("placar").innerText = "";
      document.getElementById("pergunta").innerText = "Fim do quiz!";
      document.getElementById("opcoes").innerHTML = "";

      document.getElementById("btnProxima").style.display = "none";

      document.getElementById("resultado").innerText =
        "Você acertou " + pontos + " de " + perguntas.length + " perguntas.";
    }

    function reiniciar() {
      indice = 0;
      pontos = 0;

      document.getElementById("btnProxima").style.display = "block";

      mostrarPergunta();
    }

    mostrarPergunta();
  </script>
</body>
</html>

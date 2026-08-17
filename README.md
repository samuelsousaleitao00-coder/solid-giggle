# solid-giggle
Desenho de carro á lápis 
<!DOCTYPE html>
<html lang="pt-PT">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Samuel & Lucas Car Art</title>

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, sans-serif;
      background: #f4f1eb;
      color: #171717;
      line-height: 1.6;
    }

    /* CABEÇALHO */
    header {
      min-height: 75vh;
      display: flex;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 40px 20px;
      background: linear-gradient(135deg, #111, #333);
      color: white;
    }

    .hero {
      max-width: 850px;
    }

    .badge {
      display: inline-block;
      padding: 8px 15px;
      border: 1px solid #777;
      border-radius: 30px;
      font-size: 13px;
      letter-spacing: 2px;
      margin-bottom: 20px;
    }

    h1 {
      font-size: clamp(45px, 9vw, 80px);
      line-height: 1.05;
      margin-bottom: 20px;
    }

    .hero p {
      font-size: 20px;
      color: #ddd;
      margin-bottom: 25px;
    }

    .botao {
      display: inline-block;
      padding: 14px 25px;
      background: white;
      color: #111;
      text-decoration: none;
      border-radius: 10px;
      font-weight: bold;
      transition: 0.3s;
    }

    .botao:hover {
      transform: scale(1.05);
    }

    /* SECÇÕES */
    section {
      max-width: 1050px;
      margin: auto;
      padding: 65px 20px;
    }

    h2 {
      font-size: 35px;
      margin-bottom: 25px;
    }

    .texto {
      max-width: 800px;
      font-size: 18px;
    }

    /* PORTFÓLIO */
    .galeria {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 25px;
    }

    .desenho {
      background: white;
      padding: 15px;
      border-radius: 18px;
      box-shadow: 0 8px 25px rgba(0,0,0,0.08);
    }

    .desenho img {
      width: 100%;
      display: block;
      border-radius: 12px;
    }

    .desenho h3 {
      margin-top: 15px;
      font-size: 20px;
    }

    /* PREÇOS */
    .precos {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }

    .preco {
      background: white;
      padding: 25px;
      border-radius: 16px;
      box-shadow: 0 8px 25px rgba(0,0,0,0.06);
    }

    .preco h3 {
      margin-bottom: 10px;
    }

    .valor {
      font-size: 28px;
      font-weight: bold;
      margin-top: 15px;
    }

    /* SERVIÇOS */
    .servicos {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }

    .servico {
      background: white;
      padding: 25px;
      border-radius: 16px;
    }

    .servico h3 {
      margin-bottom: 10px;
    }

    /* CONTACTO */
    .contacto {
      background: #171717;
      color: white;
      border-radius: 22px;
      padding: 40px 25px;
      text-align: center;
    }

    .contacto p {
      color: #ddd;
      margin-bottom: 15px;
    }

    .whatsapp {
      display: inline-block;
      margin-top: 15px;
      padding: 15px 25px;
      background: #25D366;
      color: white;
      text-decoration: none;
      border-radius: 10px;
      font-weight: bold;
    }

    /* RODAPÉ */
    footer {
      text-align: center;
      padding: 30px 20px;
      color: #666;
      font-size: 14px;
    }

    /* TELEMÓVEL */
    @media (max-width: 600px) {

      h1 {
        font-size: 48px;
      }

      .hero p {
        font-size: 17px;
      }

      section {
        padding: 45px 18px;
      }

      h2 {
        font-size: 30px;
      }
    }
  </style>
</head>

<body>

  <!-- CABEÇALHO -->
  <header>

    <div class="hero">

      <div class="badge">
        CAR ART • PORTFÓLIO
      </div>

      <h1>
        Samuel & Lucas<br>
        Car Art
      </h1>

      <p>
        Desenhos de carros feitos à mão,
        com criatividade, detalhes e personalidade.
      </p>

      <a href="#portfolio" class="botao">
        Ver os desenhos
      </a>

    </div>

  </header>


  <!-- SOBRE -->
  <section>

    <h2>Sobre nós</h2>

    <p class="texto">
      Somos Samuel e Lucas, dois jovens apaixonados por carros
      e pelo desenho. Criamos desenhos de automóveis à mão,
      desde carros reais até ideias e designs personalizados.
    </p>

  </section>


  <!-- PORTFÓLIO -->
  <section id="portfolio">

    <h2>🎨 O nosso portfólio</h2>

    <div class="galeria">

      <!-- PRIMEIRO DESENHO -->
      <div class="desenho">

        <img
          src="desenho1.jpg"
          alt="Desenho de carro"
        >

        <h3>Desenho de carro</h3>

        <p>
          Desenho feito à mão com lápis.
        </p>

      </div>


      <!-- SEGUNDO DESENHO -->
      <div class="desenho">

        <img
          src="desenho2.jpg"
          alt="Coleção de desenhos de carros"
        >

        <h3>Coleção de carros</h3>

        <p>
          Alguns dos nossos trabalhos.
        </p>

      </div>


      <!-- NOVO DESENHO -->
      <div class="desenho">

        <img
          src="desenho3.jpg"
          alt="Novo desenho de carro"
        >

        <h3>Novo trabalho</h3>

        <p>
          Mais um projeto do nosso portfólio.
        </p>

      </div>

    </div>

  </section>


  <!-- PREÇOS -->
  <section>

    <h2>💶 Preços</h2>

    <div class="precos">

      <div class="preco">

        <h3>✏️ Desenho simples</h3>

        <p>
          Desenho de um carro em papel.
        </p>

        <div class="valor">
          €5
        </div>

      </div>


      <div class="preco">

        <h3>🚗 Desenho detalhado</h3>

        <p>
          Mais detalhes, sombras e acabamento.
        </p>

        <div class="valor">
          €10
        </div>

      </div>


      <div class="preco">

        <h3>🏎️ Personalizado</h3>

        <p>
          Carro escolhido pelo cliente,
          com detalhes personalizados.
        </p>

        <div class="valor">
          A partir de €15
        </div>

      </div>

    </div>

    <p style="margin-top:20px;">
      Os preços podem variar dependendo do tamanho
      e do nível de detalhe do desenho.
    </p>

  </section>


  <!-- SERVIÇOS -->
  <section>

    <h2>🚗 O que fazemos</h2>

    <div class="servicos">

      <div class="servico">

        <h3>Carros personalizados</h3>

        <p>
          Criamos desenhos baseados no carro
          escolhido pelo cliente.
        </p>

      </div>


      <div class="servico">

        <h3>Desenhos a lápis</h3>

        <p>
          Desenhos feitos à mão com sombras,
          detalhes e acabamento.
        </p>

      </div>


      <div class="servico">

        <h3>Carros de sonho</h3>

        <p>
          Podemos transformar uma ideia
          num conceito de carro.
        </p>

      </div>

    </div>

  </section>


  <!-- CONTACTO -->
  <section>

    <div class="contacto">

      <h2>📩 Fazer uma encomenda</h2>

      <p>
        Para encomendas, preços e informações,
        fala com o nosso responsável.
      </p>

      <p>
        <strong>Responsável:</strong>
        Contacto através do WhatsApp
      </p>

      <!-- WHATSAPP -->
      <a
        href="https://wa.me/351936801689"
        target="_blank"
        class="whatsapp"
      >
        💬 Falar pelo WhatsApp
      </a>

    </div>

  </section>


  <!-- RODAPÉ -->
  <footer>

    © 2026 Samuel & Lucas Car Art

  </footer>

</body>
</html>


samuel-car-art/
├── index.html
├── desenho1.jpg
└── desenho2.jpg

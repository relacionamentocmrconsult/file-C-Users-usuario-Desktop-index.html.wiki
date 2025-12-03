<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <title>CMR Mentoria Empresarial</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: Arial, sans-serif; background: #050912; color: #f5f5f5; line-height: 1.6; }
    header { position: sticky; top: 0; z-index: 100; background: rgba(5,9,18,0.95); }
    .container { width: 90%; max-width: 1100px; margin: 0 auto; }
    .nav { display: flex; align-items: center; justify-content: space-between; padding: 15px 0; }
    .logo { display: flex; align-items: center; gap: 10px; }
    .logo-title { font-weight: bold; letter-spacing: 1px; }
    .nav-links { display: flex; gap: 20px; font-size: 0.9rem; }
    .nav-links a { color: #f5f5f5; text-decoration: none; }
    .nav-links a:hover { color: #f4c66a; }
    .instagram-icon a { color: #f5f5f5; text-decoration: none; font-size: 1.1rem; }
    .instagram-icon a:hover { color: #f4c66a; }

    .hero { padding: 80px 0 60px; text-align: center; background: radial-gradient(circle at top, #1c2840, #050912); }
    .hero h1 { font-size: 2.4rem; margin-bottom: 10px; }
    .hero h2 { font-size: 1.2rem; color: #f4c66a; margin-bottom: 15px; }
    .hero p { max-width: 700px; margin: 0 auto 30px; color: #d0d4df; }
    .hero-buttons { display: flex; justify-content: center; gap: 15px; flex-wrap: wrap; }
    .btn { padding: 12px 22px; border-radius: 25px; border: none; cursor: pointer; font-size: 0.95rem; }
    .btn-primary { background: #f4c66a; color: #050912; font-weight: bold; }
    .btn-outline { background: transparent; border: 1px solid #f4c66a; color: #f4c66a; }

    section { padding: 60px 0; }
    section:nth-child(even) { background: #0a0f1c; }

    h3.section-title { font-size: 1.8rem; text-align: center; margin-bottom: 10px; }
    p.section-subtitle { text-align: center; color: #b4b8c4; margin-bottom: 35px; }

    .cards { display: grid; grid-template-columns: repeat(auto-fit,minmax(230px,1fr)); gap: 25px; }
    .card { background: #111725; border-radius: 12px; padding: 20px; border: 1px solid #1f2a3f; }
    .card h4 { margin-bottom: 5px; font-size: 1.1rem; }
    .price { color: #f4c66a; font-weight: bold; margin-bottom: 10px; }
    .card ul { margin-left: 18px; margin-bottom: 15px; }
    .card ul li { margin-bottom: 5px; font-size: 0.9rem; color: #d0d4df; }
    .card .btn { width: 100%; text-align: center; }

    .two-columns { display: grid; grid-template-columns: minmax(0,1.2fr) minmax(0,1fr); gap: 30px; align-items: center; }
    @media(max-width: 800px) {
      .two-columns { grid-template-columns: 1fr; }
      .nav-links { display:none; }
    }

    .footer { text-align: center; padding: 25px 0; font-size: 0.8rem; color: #a0a4b0; }
  </style>
</head>
<body>

<header>
  <div class="container nav">
    <div class="logo">
      <!-- Você pode substituir por uma imagem do seu logo -->
      <div style="width:32px;height:32px;border-radius:50%;border:2px solid #f4c66a;display:flex;align-items:center;justify-content:center;color:#f4c66a;font-weight:bold;">+</div>
      <div class="logo-title">CMR Mentoria Empresarial</div>
    </div>
    <nav class="nav-links">
      <a href="#produtos">Produtos</a>
      <a href="#sobre">Sobre</a>
      <a href="#missao">Missão & Visão</a>
      <a href="#gestao-risco">Gestão de Risco</a>
      <a href="#quem-somos">Quem Somos</a>
      <a href="#contato">Contato</a>
    </nav>
    <div class="instagram-icon">
      <!-- Troque o link pelo seu Instagram -->
      <a href="https://instagram.com/seuusuario" target="_blank">Instagram</a>
    </div>
  </div>
</header>

<section class="hero">
  <div class="container">
    <h1>CMR Mentoria Empresarial</h1>
    <h2>Prosperidade que vem de Deus aplicada ao seu negócio</h2>
    <p>
      Mentorias e cursos empresariais para empresários que desejam crescer em faturamento, lucro e equilíbrio de vida,
      alinhando gestão, estratégia e princípios cristãos.
    </p>
    <div class="hero-buttons">
      <button class="btn btn-primary" onclick="document.getElementById('produtos').scrollIntoView({behavior:'smooth'});">
        Escolher meu nível de mentoria
      </button>
      <a href="https://wa.me/55SEUNUMERO?text=Quero+informacoes+da+CMR+Mentoria+Empresarial" target="_blank">
        <button class="btn btn-outline">Falar com a equipe</button>
      </a>
    </div>
  </div>
</section>

<section id="produtos">
  <div class="container">
    <h3 class="section-title">Produtos – Cursos e Mentorías</h3>
    <p class="section-subtitle">Escolha o nível que mais faz sentido para o momento do seu negócio.</p>

    <div class="cards">
      <!-- Nível 1 -->
      <div class="card">
        <h4>Nível 1 – Mentoria Essencial</h4>
        <div class="price">R$ 2.980,00</div>
        <p>Para empresários que precisam organizar a casa e ganhar clareza dos números.</p>
        <ul>
          <li>Diagnóstico inicial do negócio (online)</li>
          <li>4 encontros online em grupo</li>
          <li>Planilha de controle financeiro básica personalizada</li>
          <li>Metas de faturamento e lucro para 90 dias</li>
          <li>Checklist de indicadores mínimos para falar com bancos</li>
          <li>Acesso às gravações por 90 dias</li>
          <li>Comunidade exclusiva de alunos</li>
        </ul>
        <!-- Trocar # pelo link de pagamento -->
        <a href="#" target="_blank"><button class="btn btn-primary">Quero o Nível 1</button></a>
      </div>

      <!-- Nível 2 -->
      <div class="card">
        <h4>Nível 2 – Mentoria Avançada de Crescimento</h4>
        <div class="price">R$ 5.480,00</div>
        <p>Para empresas que querem crescer com segurança, melhorando resultado e gestão.</p>
        <ul>
          <li>Tudo do Nível 1</li>
          <li>+ 6 encontros online em grupo (total 10)</li>
          <li>Análise detalhada de fluxo de caixa e endividamento</li>
          <li>Estratégias para aumento de ticket médio e recorrência</li>
          <li>Plano de crescimento para 6–12 meses</li>
          <li>Orientação sobre linhas de crédito e relacionamento bancário</li>
          <li>Suporte via grupo exclusivo durante a mentoria</li>
        </ul>
        <a href="#" target="_blank"><button class="btn btn-primary">Quero o Nível 2</button></a>
      </div>

      <!-- Nível 3 -->
      <div class="card">
        <h4>Nível 3 – Mentoria Estratégica de Alta Performance</h4>
        <div class="price">R$ 14.980,00</div>
        <p>Para empresas que querem profissionalizar a gestão e se preparar para grandes oportunidades.</p>
        <ul>
          <li>Tudo dos Níveis 1 e 2</li>
          <li>+ 8 encontros online exclusivos</li>
          <li>Planejamento estratégico 12–24 meses</li>
          <li>Estruturação de indicadores de desempenho (KPI’s)</li>
          <li>Apoio em documentação financeira para créditos e projetos</li>
          <li>Mentoria em estratégia comercial e posicionamento</li>
          <li>Relatório executivo final com plano de ação</li>
        </ul>
        <a href="#" target="_blank"><button class="btn btn-primary">Quero o Nível 3</button></a>
      </div>

      <!-- Diamond -->
      <div class="card">
        <h4>Mentoria Diamond – Imersão Total</h4>
        <div class="price">R$ 24.980,00</div>
        <p>Para quem quer acompanhamento próximo, visão 360° e encontros presenciais mensais.</p>
        <ul>
          <li>Tudo do Nível 3</li>
          <li>Encontro presencial mensal durante 6 meses</li>
          <li>Reuniões online complementares</li>
          <li>Acompanhamento de resultados e ajustes contínuos</li>
          <li>Apoio direto em defesas de crédito e projetos de investimento</li>
          <li>Acesso prioritário à agenda e materiais exclusivos</li>
          <li>Certificado Mentoria Diamond CMR Mentoria Empresarial</li>
        </ul>
        <a href="#" target="_blank"><button class="btn btn-primary">Quero a Mentoria Diamond</button></a>
      </div>
    </div>
  </div>
</section>

<section id="sobre">
  <div class="container two-columns">
    <div>
      <h3 class="section-title" style="text-align:left;">Sobre a CMR Mentoria Empresarial</h3>
      <p style="margin-top:15px;">
        A CMR Mentoria Empresarial nasce da união entre gestão profissional, mercado financeiro e fé em Deus.
        Depois de anos atuando como gestor financeiro, consultor de empresas e estruturando operações de crédito
        e projetos de inovação, construí um método para ajudar empresários a organizarem suas finanças,
        crescerem com segurança e viverem a prosperidade que vem de Deus – em todas as áreas da vida.
      </p>
      <p style="margin-top:10px;">
        Aqui, não falamos apenas de números. Falamos de propósito, valores, família, legado e crescimento real,
        com responsabilidade e temor a Deus.
      </p>
    </div>
    <div>
      <!-- Aqui você pode colocar sua foto -->
      <div style="width:100%;height:260px;border-radius:12px;background:#1c2840;display:flex;align-items:center;justify-content:center;color:#f4c66a;font-size:0.9rem;text-align:center;padding:15px;">
        Espaço para foto profissional do mentor ou imagem de evento de mentoria.
      </div>
    </div>
  </div>
</section>

<section id="missao">
  <div class="container">
    <h3 class="section-title">Missão, Visão e Valores</h3>
    <p class="section-subtitle">O fundamento que sustenta tudo o que fazemos.</p>

    <div class="cards">
      <div class="card">
        <h4>Missão</h4>
        <p style="margin-top:10px;">
          Ajudar empresários a estruturarem seus negócios com excelência financeira, estratégica e espiritual,
          para que vivam prosperidade sustentável e deixem legado.
        </p>
      </div>
      <div class="card">
        <h4>Visão</h4>
        <p style="margin-top:10px;">
          Ser referência nacional em mentoria empresarial com propósito cristão, impactando milhares de empresas e famílias,
          mostrando que é possível crescer em faturamento, lucro e fé ao mesmo tempo.
        </p>
      </div>
      <div class="card">
        <h4>Valores</h4>
        <ul style="margin-top:10px;">
          <li>Fé em Deus como fundamento</li>
          <li>Integridade e transparência</li>
          <li>Responsabilidade com dinheiro e pessoas</li>
          <li>Compromisso com resultado e execução</li>
          <li>Respeito à família, tempo e propósito</li>
          <li>Simplicidade para explicar o complexo</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<section id="gestao-risco">
  <div class="container">
    <h3 class="section-title">Gestão de Risco</h3>
    <p class="section-subtitle">Segurança para crescer sem colocar sua empresa e sua família em risco.</p>

    <div class="two-columns">
      <div>
        <p>
          Crescer sem gestão de risco é como acelerar um carro sem freio. Nas mentorias da CMR Mentoria Empresarial,
          trabalhamos análise profunda da sua situação financeira para que o crescimento seja sólido.
        </p>
        <ul style="margin-top:15px;margin-left:18px;">
          <li>Análise de endividamento e capacidade de pagamento</li>
          <li>Identificação de riscos financeiros, comerciais e operacionais</li>
          <li>Construção de reservas e proteção de caixa</li>
          <li>Avaliação estratégica de linhas de crédito e investimentos</li>
          <li>Orientações para proteção patrimonial</li>
          <li>Plano de ação para reduzir riscos e fortalecer a base do negócio</li>
        </ul>
      </div>
      <div>
        <div style="width:100%;height:220px;border-radius:12px;background:#111725;display:flex;align-items:center;justify-content:center;color:#f4c66a;font-size:0.9rem;text-align:center;padding:15px;">
          Espaço para imagem de gráficos, análise financeira ou evento de negócios.
        </div>
      </div>
    </div>
  </div>
</section>

<section id="quem-somos">
  <div class="container">
    <h3 class="section-title">Quem Somos</h3>
    <p class="section-subtitle">Conheça quem está por trás da CMR Mentoria Empresarial.</p>

    <div class="two-columns">
      <div>
        <p>
          Meu nome é <strong>Rafael Semenzin Fonseca</strong>. Sou administrador, especialista em Gestão Empresarial (USP/ESALQ),
          consultor, gestor financeiro e mentor de empresários. Atuo há anos estruturando empresas, projetos de investimento,
          operações de crédito e inovação em diversos segmentos.
        </p>
        <p style="margin-top:10px;">
          Mais do que números, carrego uma história marcada por desafios, perdas e recomeços que me aproximaram ainda mais de Deus
          e me fizeram entender que prosperidade verdadeira é viver alinhado ao propósito.
        </p>
        <p style="margin-top:10px;">
          Hoje, ajudo empresários a organizarem suas finanças, crescerem com consistência, recuperarem o controle do negócio
          e viverem uma nova realidade – com fé, responsabilidade e resultado.
        </p>
      </div>
      <div>
        <div style="width:100%;height:260px;border-radius:12px;background:#1c2840;display:flex;align-items:center;justify-content:center;color:#f4c66a;font-size:0.9rem;text-align:center;padding:15px;">
          Espaço para sua foto em alta resolução (terno, ambiente corporativo ou palco).
        </div>
      </div>
    </div>
  </div>
</section>

<section id="contato">
  <div class="container">
    <h3 class="section-title">Pronto para subir o nível do seu negócio?</h3>
    <p class="section-subtitle">
      Clique no nível de mentoria desejado ou fale com nossa equipe para entender qual caminho faz mais sentido para você.
    </p>
    <div class="hero-buttons" style="margin-top:15px;">
      <a href="#"><button class="btn btn-primary">Nível 1</button></a>
      <a href="#"><button class="btn btn-primary">Nível 2</button></a>
      <a href="#"><button class="btn btn-primary">Nível 3</button></a>
      <a href="#"><button class="btn btn-primary">Mentoria Diamond</button></a>
      <a href="https://wa.me/55SEUNUMERO?text=Quero+informacoes+da+CMR+Mentoria+Empresarial" target="_blank">
        <button class="btn btn-outline">Falar com a equipe no WhatsApp</button>
      </a>
    </div>
  </div>
</section>

<footer class="footer">
  CMR Mentoria Empresarial – Consultoria com propósito, prosperidade que vem de Deus.
</footer>

</body>
</html>

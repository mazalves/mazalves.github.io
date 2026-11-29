---
title: "Pesquisa"
description: "Pesquisa em arquitetura de computadores, computação de alto desempenho e sistemas de memória."
aliases: ["/projects/"]
---


Minha pesquisa explora como projetar arquiteturas e sistemas computacionais mais eficientes, combinando arquitetura de computadores, computação de alto desempenho e sistemas de memória. Investigo formas de aproximar processamento e dados, melhorar o desempenho e a eficiência de sistemas paralelos e desenvolver ferramentas para compreender e avaliar arquiteturas emergentes.

## Em palavras

{{< nuvem >}}

## Linhas de pesquisa

<div class="research-grid">

<div class="research-card">
<h3>Arquitetura de Computadores</h3>
<p>Projeto, avaliação e otimização de arquiteturas de computadores, incluindo processadores, interconexões e organização de sistemas.</p>
</div>

<div class="research-card">
<h3>Computação de Alto Desempenho</h3>
<p>Programação paralela, organização e posicionamento de dados e threads, sistemas heterogêneos e eficiência de aplicações em plataformas de alto desempenho.</p>
</div>

<div class="research-card">
<h3>Sistemas de Memória</h3>
<p>Estudo de caches, controladores de memória, DRAM, novas tecnologias de memória e mecanismos que afetam desempenho, capacidade e eficiência.</p>
</div>

<div class="research-card">
<h3>Processamento em Memória</h3>
<p>Exploração de arquiteturas que aproximam ou incorporam operações computacionais ao subsistema de memória, reduzindo movimentação de dados e buscando maior eficiência.</p>
</div>

<div class="research-card">
<h3>Simulação Microarquitetural</h3>
<p>Modelagem e avaliação de arquiteturas por meio de simuladores, incluindo simulação detalhada e abordagens que conciliam precisão e velocidade.</p>
</div>

<div class="research-card">
<h3>Arquiteturas e Sistemas Eficientes</h3>
<p>Investigação de soluções para melhorar eficiência, escalabilidade e utilização de recursos em sistemas computacionais contemporâneos.</p>
</div>

</div>

## Software e repositórios

Código aberto do grupo e meu, no [GitHub pessoal](https://github.com/mazalves) e no [GitHub do HiPES](https://github.com/hipes-ufpr).

{{< software >}}

## HiPES — High Performance and Efficient Systems

<style>
.hipes-feature {
  display:grid;
  grid-template-columns: minmax(180px, 260px) 1fr;
  gap:2rem;
  align-items:center;
  margin:1.5rem 0 2.5rem;
  padding:1.8rem;
  border:1px solid var(--border-color, #ddd);
  border-radius:12px;
  background:var(--card-background, transparent);
}
.hipes-feature-logo {
  display:flex;
  justify-content:center;
  align-items:center;
  padding:1rem;
}
.hipes-feature-logo img {
  display:block;
  width:100%;
  max-width:240px;
  height:auto;
}
.hipes-feature-content h3 {
  margin-top:0;
  margin-bottom:.8rem;
}
.hipes-feature-content p {
  margin:.65rem 0;
}
.hipes-feature-link {
  display:inline-block;
  margin-top:.5rem;
  font-weight:600;
}
@media (max-width:650px) {
  .hipes-feature {
    grid-template-columns:1fr;
    gap:1rem;
    padding:1.2rem;
  }
  .hipes-feature-logo img {
    max-width:200px;
  }
}
</style>

<div class="hipes-feature">
  <div class="hipes-feature-logo">
    <a href="https://web.inf.ufpr.br/hipes/" target="_blank" rel="noopener">
      <img src="/img/hipes.png" alt="HiPES — High Performance and Efficient Systems" />
    </a>
  </div>
  <div class="hipes-feature-content">
    <h3>HiPES — High Performance and Efficient Systems</h3>
    <p>Grupo de pesquisa da Universidade Federal do Paraná coordenado por mim, dedicado à investigação, desenvolvimento e avaliação de arquiteturas e sistemas computacionais eficientes.</p>
    <p>O grupo explora temas relacionados a arquitetura de computadores, computação de alto desempenho, sistemas de memória, processamento em memória, simulação microarquitetural e sistemas paralelos e heterogêneos.</p>
    <a class="hipes-feature-link" href="https://web.inf.ufpr.br/hipes/" target="_blank" rel="noopener">Conheça o site oficial do HiPES →</a>
  </div>
</div>

## Abordagem de pesquisa

Minha pesquisa combina análise de arquitetura, desenvolvimento de soluções, experimentação e avaliação sistemática. Utilizo diferentes metodologias — desde simulação e modelagem até implementação e experimentos em plataformas reais — para investigar limitações, explorar alternativas de projeto e compreender os compromissos entre desempenho, eficiência e complexidade.

## Publicações

Conheça minha produção científica, incluindo artigos, trabalhos em conferências e outras contribuições, na página de [Publicações](/publications/).

## Palestras

Veja as [palestras e seminários]({{< relref "talks" >}}) sobre processamento em memória e arquitetura de computadores.

## Projetos

Projetos de pesquisa com financiamento ou integração institucional (fonte: Lattes). Para incluir um projeto novo, edite `data/projetos.json`.

{{< projetos >}}

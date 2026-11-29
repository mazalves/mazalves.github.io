---
title: "Research"
description: "Research in computer architecture, high-performance computing and memory systems."
aliases: ["/en/projects/"]
---


My research investigates how to design more efficient computing architectures and systems, combining computer architecture, high-performance computing and memory systems. I explore ways to bring computation closer to data, improve the performance and efficiency of parallel systems, and develop tools to understand and evaluate emerging architectures.

## In words

{{< nuvem >}}

## Research areas

<div class="research-grid">

<div class="research-card">
<h3>Computer Architecture</h3>
<p>Design, evaluation and optimization of computer architectures, including processors, interconnects and system organization.</p>
</div>

<div class="research-card">
<h3>High-Performance Computing</h3>
<p>Parallel programming, data and thread placement, heterogeneous systems, and application efficiency on high-performance platforms.</p>
</div>

<div class="research-card">
<h3>Memory Systems</h3>
<p>Research on caches, memory controllers, DRAM, emerging memory technologies and mechanisms that affect performance, capacity and efficiency.</p>
</div>

<div class="research-card">
<h3>In-Memory Processing</h3>
<p>Exploration of architectures that bring or integrate computational operations into the memory subsystem, reducing data movement and aiming for improved efficiency.</p>
</div>

<div class="research-card">
<h3>Microarchitectural Simulation</h3>
<p>Modeling and evaluation of architectures through simulators, including detailed simulation and approaches balancing accuracy and speed.</p>
</div>

<div class="research-card">
<h3>Efficient Architectures and Systems</h3>
<p>Investigation of solutions to improve efficiency, scalability and resource utilization in contemporary computing systems.</p>
</div>

</div>

## Software and repositories

Open-source code from the group and myself, on my [personal GitHub](https://github.com/mazalves) and the [HiPES GitHub](https://github.com/hipes-ufpr).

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
    <p>A research group at the Federal University of Paraná, coordinated by me, dedicated to the investigation, development and evaluation of efficient computing architectures and systems.</p>
    <p>The group explores topics related to computer architecture, high-performance computing, memory systems, in-memory processing, microarchitectural simulation, and parallel and heterogeneous systems.</p>
    <a class="hipes-feature-link" href="https://web.inf.ufpr.br/hipes/" target="_blank" rel="noopener">Visit the official HiPES website →</a>
  </div>
</div>

## Research approach

My research combines architectural analysis, solution development, experimentation and systematic evaluation. I use different methodologies — from simulation and modeling to implementation and experiments on real platforms — to investigate limitations, explore design alternatives and understand trade-offs among performance, efficiency and complexity.

## Publications

Explore my scientific output, including journal articles, conference papers and other contributions, on the [Publications](/publications/) page.

## Talks

See the [talks and seminars]({{< relref "talks" >}}) on processing in memory and computer architecture.

## Projects

Funded or institutional research projects (source: Lattes). To add a project, edit `data/projetos.json`.

{{< projetos >}}

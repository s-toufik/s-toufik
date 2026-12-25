<div align="center">

<img src="cards/hero.svg" width="100%" alt="Terminal: Toufik Saouchi, software engineer. About me, then the status of each project." />

</div>

## Activity

<div align="center">
  <img src="cards/streak.svg" width="49%" alt="Contributions in the last 12 months and current streak" />
  <img src="cards/languages.svg" width="49%" alt="Most used languages across my repositories" />
  <br /><br />
  <img src="cards/achievements.svg" width="100%" alt="Achievements earned on GitHub" />
  <br /><br />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/s-toufik/s-toufik/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/s-toufik/s-toufik/output/github-snake.svg" />
    <img src="https://raw.githubusercontent.com/s-toufik/s-toufik/output/github-snake-dark.svg" alt="A snake eating the contribution graph" />
  </picture>
</div>

## The homelab

**[homelab-infra](https://github.com/s-toufik/homelab-infra)** runs the whole platform on two servers in one k3s cluster, reachable only over Tailscale. Argo CD deploys its newest release tag: sign-in with Keycloak for every app and every platform UI, secrets in OpenBao, PostgreSQL, Kafka, Prometheus, Loki and Tempo, a chat with the agents in Open WebUI, and every model, hosted or local, behind one LLM gateway. Every app is built on the chart from **[kube-charts](https://github.com/s-toufik/kube-charts)** and released by the shared workflows of **[ci-workflows](https://github.com/s-toufik/ci-workflows)**: a tag on main builds, scans, signs and deploys it.

The map below is read every day from homelab-infra's `gitops/values.yaml`, one Argo CD application per chip. The numbered ones light up in turn to follow one question, from the browser to the model, and then its trace lands in Tempo.

<div align="center">
  <a href="https://github.com/s-toufik/homelab-infra"><img src="cards/cluster.svg" width="100%" alt="Every Argo CD application of the homelab k3s cluster, grouped by namespace, with the path of one question through the cluster" /></a>
</div>

## Nexus, my knowledge hub

**[nexus](https://github.com/s-toufik/nexus)** is where I write down everything I build, why it's built that way, and the ideas behind it, so it can be learned from. It's an Obsidian vault: one note per idea, linked rather than repeated, with decisions that keep their reasons. The graph below is drawn from the vault every day: one dot per note, linked the way the notes link each other.

<div align="center">
  <a href="https://github.com/s-toufik/nexus"><img src="cards/nexus.svg" width="100%" alt="Nexus: the folders of my knowledge hub with their note counts, and a graph of every note and its links" /></a>
</div>

## Repositories

**Agents**
- [agent-runtime](https://github.com/s-toufik/agent-runtime): planning, execution, reflection and decision-making workflows that produce reliable answers; a supervisor delegates to specialist agents over A2A
- [agent-toolbox](https://github.com/s-toufik/agent-toolbox): the MCP tool server the agent calls
- [agent-llm](https://github.com/s-toufik/agent-llm): the LLM gateway on LiteLLM: one address for every model, fallbacks, thinking on demand per provider, a key per client
- [chat-bridge](https://github.com/s-toufik/chat-bridge): the agents as an OpenAI-compatible chat API, so Open WebUI talks to them with the person's own token

**Homelab**
- [homelab-ui](https://github.com/s-toufik/homelab-ui): the portal (Center, Today, Platform, Map) and the Tasker and Kitchen apps
- [homelab-infra](https://github.com/s-toufik/homelab-infra): the whole platform on two servers in one k3s cluster, deployed by Argo CD
- [kube-charts](https://github.com/s-toufik/kube-charts): the app chart every homelab app is built on
- [ci-workflows](https://github.com/s-toufik/ci-workflows): the shared checks and the signed, scanned releases that deploy themselves
- [kitchen-atelier](https://github.com/s-toufik/kitchen-atelier): the backend behind the homelab's recipe and nutrition studio
- [tasker-service](https://github.com/s-toufik/tasker-service): runs the portal's Tasker workflows on the server, on a schedule or on demand
- [notification-service](https://github.com/s-toufik/notification-service): delivers notifications to Slack and email, asked for over Kafka
- [portal-service](https://github.com/s-toufik/portal-service): the portal's own data: preferences

**Knowledge**
- [nexus](https://github.com/s-toufik/nexus): my knowledge hub, an Obsidian vault of projects, ideas, learning paths and sources

**Libraries and templates**
- [pycraftcore](https://github.com/s-toufik/pycraftcore): reusable infrastructure and adapters for Python applications
- [archetype](https://github.com/s-toufik/archetype): a pragmatic hexagonal architecture template for Python, Rust and C++

**pricelab**
- [pricelab-core](https://github.com/s-toufik/pricelab-core): core library of the pricing platform
- [pricelab-retriever](https://github.com/s-toufik/pricelab-retriever): retrieves data from various sources
- [pricelabcpp-core](https://github.com/s-toufik/pricelabcpp-core): the pricelab core in C++
- [pricelabr-core](https://github.com/s-toufik/pricelabr-core): the shared core of the pricelab microservices in Rust (experimental)

**Experiments**
- [web_framework_benchmark](https://github.com/s-toufik/web_framework_benchmark): every web framework under the same load, compared
- [blender](https://github.com/s-toufik/blender): Blender experiments

**Retired**
- [Orion](https://github.com/s-toufik/Orion): a Python API for post-processing large-scale data, now decommissioned

## Stack

**Languages**
<br />
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Rust" />
<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
<img src="https://img.shields.io/badge/Shell-121011?style=for-the-badge&logo=gnubash&logoColor=white" alt="Shell" />

**AI & backend**
<br />
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph" />
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
<img src="https://img.shields.io/badge/MCP-0F172A?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
<img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic" />
<img src="https://img.shields.io/badge/llama.cpp-1D4ED8?style=for-the-badge" alt="llama.cpp" />

**Frontend**
<br />
<img src="https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white" alt="Angular" />
<img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" alt="Vitest" />

**Data & infrastructure**
<br />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes" />
<img src="https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white" alt="Helm" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" alt="Kafka" />
<img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana" />
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus" />
<img src="https://img.shields.io/badge/OpenTelemetry-425CC7?style=for-the-badge&logo=opentelemetry&logoColor=white" alt="OpenTelemetry" />
<img src="https://img.shields.io/badge/Tailscale-242424?style=for-the-badge&logo=tailscale&logoColor=white" alt="Tailscale" />
<img src="https://img.shields.io/badge/k3s-FFC61C?style=for-the-badge&logo=k3s&logoColor=black" alt="k3s" />
<img src="https://img.shields.io/badge/Argo%20CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white" alt="Argo CD" />
<img src="https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white" alt="Ansible" />
<img src="https://img.shields.io/badge/OpenBao-2E3440?style=for-the-badge" alt="OpenBao" />
<img src="https://img.shields.io/badge/Keycloak-4D4D4D?style=for-the-badge&logo=keycloak&logoColor=white" alt="Keycloak" />

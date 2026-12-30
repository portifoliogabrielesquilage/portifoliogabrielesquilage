# Gabriel Esquilage

### Quality Assurance | Software Engineering | Test Automation

[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github)](https://github.com/portifoliogabrielesquilage)
[![QAOrchestrator](https://img.shields.io/badge/Featured_Project-QAOrchestrator-2563EB?style=for-the-badge&logo=github)](https://github.com/portifoliogabrielesquilage/qaorchestrator)

---

## 👋 About Me | Sobre mim

🇧🇷 **Português**

Tenho interesse em Quality Assurance, Engenharia de Software e automação de processos de qualidade.

Meu objetivo é desenvolver soluções que contribuam para tornar o processo de desenvolvimento de software mais confiável, estruturado e eficiente.

Acredito que Quality Assurance vai além da identificação de defeitos: envolve compreender sistemas, analisar riscos, estruturar estratégias de validação e construir mecanismos que ajudem a garantir a qualidade do software.

Atualmente, meu principal projeto é o **QAOrchestrator**, um ecossistema local de agentes especializados em Quality Assurance, desenvolvido para explorar novas possibilidades de automação e orquestração de atividades de QA.

🇺🇸 **English**

I'm interested in Quality Assurance, Software Engineering, and quality process automation.

My goal is to develop solutions that contribute to making software development more reliable, structured, and efficient.

I believe Quality Assurance goes beyond identifying defects: it involves understanding systems, analyzing risks, structuring validation strategies, and building mechanisms that help ensure software quality.

My main project is currently **QAOrchestrator**, a local ecosystem of specialized Quality Assurance agents designed to explore new possibilities in QA automation and orchestration.

---

# ⭐ Featured Project | Projeto em Destaque

# QAOrchestrator

### Multi-Agent Quality Assurance Ecosystem | Ecossistema Multiagente de Quality Assurance

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square)
![Qwen3](https://img.shields.io/badge/Qwen3-7C3AED?style=flat-square)
![Local AI](https://img.shields.io/badge/Local_AI-2563EB?style=flat-square)

### 🇧🇷 Português

O **QAOrchestrator** é um ecossistema local multiagente desenvolvido para apoiar e automatizar diferentes atividades do ciclo de vida de Quality Assurance.

O projeto explora como agentes de Inteligência Artificial especializados podem trabalhar em conjunto para analisar repositórios de software, projetar casos de teste, propor testes automatizados, investigar defeitos, avaliar resultados e apoiar decisões relacionadas à qualidade.

Em vez de depender de um único agente generalista, sua arquitetura distribui responsabilidades entre componentes especializados, coordenados por uma camada de orquestração construída com LangGraph.

Um dos principais pilares do projeto é a governança da execução: nenhuma execução de comandos ocorre sem aprovação humana, as evidências são rastreáveis e os vereditos de qualidade são determinados por regras, não por decisões arbitrárias do modelo.

O ecossistema utiliza modelos locais por meio do Ollama, mantendo o processamento na própria máquina.

### 🇺🇸 English

**QAOrchestrator** is a local multi-agent ecosystem designed to support and automate different activities throughout the Quality Assurance lifecycle.

The project explores how specialized Artificial Intelligence agents can collaborate to analyze software repositories, design test cases, propose automated tests, investigate defects, evaluate results, and support quality-related decisions.

Rather than relying on a single general-purpose agent, its architecture distributes responsibilities across specialized components coordinated through a LangGraph orchestration layer.

One of the project's main principles is execution governance: no command is executed without human approval, evidence remains traceable, and quality verdicts are determined by rules rather than arbitrary model decisions.

The ecosystem uses local models through Ollama, keeping processing on the user's own machine.

---

## ⚙️ Core Capabilities | Funcionalidades Principais

### 🇧🇷 Português

- **Análise de Repositórios:** Inspeção somente leitura de projetos, com acesso restrito a diretórios autorizados e proteção de informações sensíveis.
- **Orquestração Multiagente:** Coordenação de agentes especializados em diferentes etapas do processo de QA.
- **Planejamento de Verificação:** Organização de estratégias e planos de verificação com base na análise do projeto.
- **Design de Testes:** Geração estruturada de casos de teste, com identificação de cobertura e lacunas.
- **Automação de Testes:** Propostas de testes automatizados com validação estática e entrega por meio de diffs revisáveis.
- **Execução Controlada:** Aprovação humana, tokens de autorização de uso único e execução em ambientes isolados.
- **Gestão de Evidências:** Registro estruturado de resultados com identificadores rastreáveis `EV-*`.
- **Quality Gate Determinístico:** Avaliação de qualidade com resultados `PASS`, `FAIL` ou `INCONCLUSIVE`, calculados por regras.
- **Investigação de Defeitos:** Análise de falhas, localização de possíveis causas e apresentação de hipóteses fundamentadas.
- **Análise de Segurança:** Inspeção estática, identificação de riscos e proposição de testes de segurança.
- **Revisão de QA:** Revisão de testes, análises e investigações com avaliação por item.
- **Processamento Assíncrono:** Execução de jobs em segundo plano, acompanhamento de progresso e comunicação por Server-Sent Events (SSE).
- **CLI/TUI:** Interface de terminal para interagir com sessões de QA, aprovações, jobs e relatórios.

### 🇺🇸 English

- **Repository Analysis:** Read-only project inspection, restricted to authorized directories with sensitive information protection.
- **Multi-Agent Orchestration:** Coordination of specialized agents across different QA activities.
- **Verification Planning:** Organization of verification strategies and plans based on project analysis.
- **Test Design:** Structured test case generation, including coverage and gap identification.
- **Test Automation:** Automated test proposals with static validation, delivered as reviewable diffs.
- **Controlled Execution:** Human approval, single-use authorization tokens, and isolated execution environments.
- **Evidence Management:** Structured result records with traceable `EV-*` identifiers.
- **Deterministic Quality Gate:** Quality evaluation with `PASS`, `FAIL`, or `INCONCLUSIVE` outcomes calculated through explicit rules.
- **Defect Investigation:** Failure analysis, potential root cause identification, and evidence-based hypotheses.
- **Security Analysis:** Static inspection, risk identification, and security test proposals.
- **QA Review:** Review of tests, analyses, and investigations with item-level assessments.
- **Asynchronous Processing:** Background jobs, progress tracking, and Server-Sent Events (SSE) communication.
- **CLI/TUI:** Terminal interface for interacting with QA sessions, approvals, jobs, and reports.

---

## 🤖 Specialized Agents | Agentes Especializados

| Agent / Agente | Responsibility / Responsabilidade |
|---|---|
| **QA Analyst** | Análise de qualidade, identificação de riscos e lacunas / Quality analysis, risk identification, and gap assessment |
| **QA Orchestrator** | Coordenação de fluxos completos de QA / Coordination of complete QA workflows |
| **Project Analyst** | Análise estrutural do projeto e auditoria de suítes de testes / Project structure analysis and test suite auditing |
| **Test Designer** | Criação estruturada de casos de teste / Structured test case design |
| **Automation Engineer** | Proposição e validação de testes automatizados / Automated test proposal and validation |
| **Bug Investigator** | Investigação de falhas e hipóteses de causa raiz / Failure investigation and root cause hypotheses |
| **QA Reviewer** | Revisão técnica de testes, análises e investigações / Technical review of tests, analyses, and investigations |
| **Security Tester** | Análise estática e proposição de testes de segurança / Static analysis and security test proposals |

---

## 🏗️ Architecture & Technologies | Arquitetura e Tecnologias

| Technology / Tecnologia | Application / Aplicação |
|---|---|
| **Python** | Linguagem principal / Main programming language |
| **FastAPI** | Camada de API e comunicação / API and communication layer |
| **LangGraph** | Orquestração e coordenação multiagente / Multi-agent orchestration and coordination |
| **Ollama** | Execução de modelos locais / Local model execution |
| **Qwen3** | Modelo de linguagem padrão / Default language model |
| **Textual** | Interface CLI/TUI / Terminal interface |
| **SQLite** | Persistência de dados e evidências / Data and evidence persistence |
| **Server-Sent Events** | Atualização de progresso de jobs / Job progress updates |
| **Pytest** | Testes automatizados do projeto / Project automated testing |
| **Podman** | Suporte à execução isolada em containers / Support for isolated container execution |

---

## 🔐 Engineering, Governance & Quality | Engenharia, Governança e Qualidade

### 🇧🇷 Português

O projeto foi desenvolvido com foco em segurança, rastreabilidade e confiabilidade:

- **Human-in-the-Loop:** Operações sensíveis dependem de aprovação humana explícita.
- **Execução Isolada:** Comandos aprovados são executados em ambientes controlados, com limites de recursos.
- **Autorização de Uso Único:** Tokens específicos controlam a autorização de execução.
- **Evidências Rastreáveis:** Resultados de execução são associados a identificadores únicos.
- **Vereditos Determinísticos:** O Quality Gate utiliza regras explícitas para determinar seus resultados.
- **Proteção de Dados:** Arquivos sensíveis são ignorados e credenciais são mascaradas.
- **Código como Proposta:** Testes gerados são apresentados como diffs para revisão, não aplicados automaticamente.
- **Testes Automatizados:** Suíte de testes para validar o comportamento dos componentes do ecossistema.

### 🇺🇸 English

The project was developed with a focus on security, traceability, and reliability:

- **Human-in-the-Loop:** Sensitive operations require explicit human approval.
- **Isolated Execution:** Approved commands run in controlled environments with resource limits.
- **Single-Use Authorization:** Dedicated tokens control execution authorization.
- **Traceable Evidence:** Execution results are associated with unique identifiers.
- **Deterministic Verdicts:** The Quality Gate uses explicit rules to determine its outcomes.
- **Data Protection:** Sensitive files are ignored and credentials are masked.
- **Code as a Proposal:** Generated tests are delivered as diffs for review rather than automatically applied.
- **Automated Testing:** Test suite designed to validate the behavior of ecosystem components.

**Automated test suite / Suíte de testes automatizados:** 306 tests reported in the project documentation.

---

## 📈 Project Progress | Evolução do Projeto

### 🇧🇷 Português

O desenvolvimento foi organizado em fases incrementais, evoluindo de uma API inicial e inspeção segura de repositórios para um ecossistema multiagente com governança de execução, automação, investigação, análise de segurança, revisão de QA, jobs assíncronos e interface de terminal.

As fases 1 a 10 estão concluídas, incluindo a integração dos agentes e a orquestração com LangGraph.

Entre as evoluções planejadas estão memória semântica, integrações com GitHub e CI/CD, suporte a outros provedores de modelos e uma interface web.

### 🇺🇸 English

Development has been organized into incremental phases, evolving from an initial API and secure repository inspection into a multi-agent ecosystem with execution governance, automation, investigation, security analysis, QA review, asynchronous jobs, and a terminal interface.

Phases 1 through 10 have been completed, including agent integration and LangGraph orchestration.

Planned improvements include semantic memory, GitHub and CI/CD integrations, support for additional model providers, and a web interface.

---

## 🔗 Repository | Repositório

Explore the source code, technical documentation, architecture, and development history.

Explore o código-fonte, a documentação técnica, a arquitetura e o histórico de desenvolvimento.

[![Explore QAOrchestrator](https://img.shields.io/badge/Explore_QAOrchestrator-181717?style=for-the-badge&logo=github)](https://github.com/portifoliogabrielesquilage/qaorchestrator)

---

## 🧰 Technical Interests | Interesses Técnicos

- Quality Assurance
- Software Testing
- Test Automation
- API Testing
- Software Architecture
- Multi-Agent Systems
- AI-assisted Development
- Security Testing
- Software Quality Engineering

---

## 📊 GitHub

![GitHub Statistics](https://github-readme-stats.vercel.app/api?username=portifoliogabrielesquilage&show_icons=true&theme=github_dark&hide_border=true)

---

*Building software with quality, structure, and reliability in mind.*

*Desenvolvendo software com foco em qualidade, estrutura e confiabilidade.*

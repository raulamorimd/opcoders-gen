# opcoders-gen

Framework multiagente de código aberto para geração, resolução e validação automatizada de questões de programação em Python para a plataforma **opCoders Judge** (disciplina BCC701 - Programação de Computadores 1).

> **Projeto de Iniciação Científica (PIBIC/CNPq)**  
> **Instituição:** Departamento de Computação (DECOM) — Universidade Federal de Ouro Preto (UFOP)  
> **Orientador:** Prof. Reinaldo Silva Fortes  

---

## Arquitetura do Pipeline Agêntico

O sistema utiliza decomposição de tarefas com modelos de linguagem (Llama 3) e validação estruturada (Pydantic) dividida em três fases:

1. **Agente Semântico (`src/agents/`):** Gera o contexto, a situação-problema e o enunciado da questão a partir de tópicos interdisciplinares.
2. **Agente Técnico (`src/agents/`):** Desenvolve o algoritmo de referência em Python e define as restrições técnicas do problema.
3. **Agente Revisor (`src/agents/`):** Cruza enunciado e código, gera casos de teste (incluindo casos de borda) e empacota a saída no esquema JSON exigido pelo opCoders Judge (`src/schemas/`).

---

## Estrutura do Repositório

```text
opcoders-gen/
├── .github/workflows/   # Automações de Integração Contínua (CI)
├── src/
│   ├── agents/          # Lógica dos agentes Semântico, Técnico e Revisor
│   ├── schemas/         # Modelos Pydantic de validação do JSON opCoders
│   └── ui/              # Interface web em Streamlit para curadoria docente
├── data/
│   ├── inputs/          # Tópicos e metadados de entrada
│   └── outputs/         # Pacotes de questões geradas e validadas
├── tests/               # Testes unitários automatizados (pytest)
├── requirements.txt     # Dependências Python do projeto
└── README.md            # Documentação principal
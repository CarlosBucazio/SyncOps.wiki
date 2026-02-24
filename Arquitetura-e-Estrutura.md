# ☁️ Estrutura do SyncOps

O **SyncOps** é um Dashboard de Checklist Inteligente focado em reduzir falhas humanas em processos operacionais (deploys, formatações, etc) através de persistência local.

## 📂 Organização de Arquivos

A estrutura de diretórios foi pensada para manter a separação de responsabilidades, facilitando a manutenção e a escalabilidade do código.

```text
syncops/
│
├── .github/
│   └── workflows/          # Workflows do GitHub Actions (CI/CD)
│       └── main.yml        # Automação de Build e Deploy
│
├── .gitignore              # Configurações de arquivos ignorados pelo Git
├── Dockerfile              # Receita da imagem Docker do projeto
├── docker-compose.yml      # Orquestração para ambiente local
├── LICENSE                 # Termos de licença do software
├── README.md               # Documentação rápida de entrada
├── SECURITY.md               # Documentação sobre regra de segurança
│
├── index.html              # Dashboard principal (Visão Geral)
├── manage.html             # Interface para Criar / Editar deploys
├── checklist.html          # Tela de execução técnica do checklist
│
└── assets/
    ├── css/
    │   ├── base.css        # Variáveis globais, reset e tipografia
    │   ├── layout.css      # Estrutura (header, containers, grid)
    │   ├── components.css  # Botões, cards, progress bar, tabs
    │   └── utilities.css   # Classes auxiliares (helpers)
    │
    ├── js/
    │   ├── storage.js      # Camada de persistência (localStorage)
    │   ├── deploy.js       # Regras de negócio e lógica de deploy
    │   ├── checklist.js    # Controle de etapas e cálculo de progresso
    │   └── ui.js           # Manipulação de DOM e renderização visual
    │
    ├── icons/              # Ícones em formato SVG
    └── images/             # Ativos e imagens estáticas
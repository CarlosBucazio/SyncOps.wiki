# ☁️ Estrutura do SyncOps

O **SyncOps** é um Dashboard de Checklist Inteligente focado em reduzir falhas humanas em processos operacionais (deploys, formatações, etc) através de persistência local.

## 📂 Organização de Arquivos

A estrutura de diretórios foi pensada para manter a separação de responsabilidades, facilitando a manutenção e a escalabilidade do código.

```text
syncops/
│
├── .github/                # CI/CD (Azure cria auto)
├── docs/                   # Documentação
├── .gitignore
├── README.md
├── LICENSE
├── Dockerfile              # (Mantemos para mostrar que você sabe, mesmo usando SWA)
│
└── src/                    # <--- AQUI MORA O SITE (Limpo e Protegido)
    │
    ├── index.html          # Dashboard
    ├── manage.html         # Criar Deploys
    ├── checklist.html      # Execução
    │
    └── assets/
        ├── css/
        │   ├── base.css
        │   ├── layout.css
        │   ├── components.css
        │   └── utilities.css
        │
        ├── js/
        │   ├── storage.js
        │   ├── deploy.js
        │   ├── checklist.js
        │   └── ui.js
        │
        ├── icons/
        └── images/
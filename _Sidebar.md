# 🌱 Fluxo de Trabalho e Padrões de Git

Para garantir a integridade do código e facilitar a colaboração, o **SyncOps** segue regras estritas de versionamento e nomenclatura.

## 🌳 Estrutura de Branches

Utilizamos uma adaptação do *Git Flow* para organizar o desenvolvimento:

| Branch | Função | Regra de Uso |
| :--- | :--- | :--- |
| **`main`** | **Produção** | Código estável e testado. Só recebe *merges* via Pull Request vindos da `develop`. **Nunca commitar diretamente aqui.** |
| **`develop`** | **Integração** | Branch principal de desenvolvimento. Todas as novas *features* são integradas aqui para testes antes de ir para produção. |
| **`feature/*`** | **Funcionalidades** | Branches temporárias criadas a partir da `develop` para desenvolver uma tarefa específica. Ex: `feature/criar-checklist`. |

### 🔄 Ciclo de Vida da Feature
1. **Criar Branch**: `git checkout -b feature/nome-da-tarefa/código-do-issue` (a partir da `develop`).
2. **Desenvolver**: Codificar e realizar commits locais.
3. **Pull Request**: Abrir PR para a `develop`.
4. **Revisão**: Code Review e aprovação.
5. **Merge**: Integração na `develop`.

---

## 📝 Padrões de Commit (Conventional Commits)

Nossas mensagens de commit devem ser semânticas para facilitar a geração de *changelogs* automáticos.

**Formato Obrigatório:**
`tipo(escopo): descrição curta no imperativo`

### Tipos Permitidos
* **`feat`**: Nova funcionalidade para o usuário.
* **`fix`**: Correção de um bug.
* **`refactor`**: Melhoria de código que não altera funcionalidade ou corrige bugs.
* **`style`**: Alterações de formatação (espaços, ponto e vírgula) que não afetam a lógica.
* **`docs`**: Alterações apenas na documentação.
* **`chore`**: Atualizações de tarefas de build, configurações (ex: Docker, .gitignore) ou pacotes.

**Exemplos Reais:**
* `feat(deploy): implement progress calculation`
* `fix(task): prevent duplicate completion`
* `refactor(ui): simplify task card structure`
* `chore(docker): update node base image`

---

## 🏷️ Convenções de Nomenclatura

Para manter o repositório organizado, seguimos estes padrões de nomes:

* **Branches**: `kebab-case` (tudo minúsculo separado por hífen).
    * *Certo*: `feature/nova-tela-login`
    * *Errado*: `feature/NovaTela`, `feature/nova_tela`
* **Arquivos JS**: `camelCase`. Ex: `deployController.js`
* **Arquivos CSS**: `kebab-case`. Ex: `main-style.css`
* **Pastas**: `lowercase`. Ex: `assets/images`

---
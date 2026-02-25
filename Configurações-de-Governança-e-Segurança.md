# 🛡️ Configurações do Repositório (Governança & Segurança)

Este documento detalha as configurações aplicadas ao repositório **SyncOps** para garantir um fluxo de trabalho DevOps profissional, seguro e escalável. O objetivo é simular um ambiente corporativo real, priorizando a integridade do código (Code Integrity) e a segurança da automação (DevSecOps).

---

## 1. Proteção de Branch (Rulesets)
Para garantir a estabilidade do código em produção, a branch `main` foi blindada contra alterações diretas e acidentais.

**Configuração Aplicada:** `Main Protection Ruleset`
* **Alvo:** `refs/heads/main`
* **Restrict Deletions:** ✅ Ativado. (Impede a exclusão acidental da branch principal).
* **Block Force Pushes:** ✅ Ativado. (Impede reescrita de histórico que possa quebrar o trabalho da equipe).
* **Require a Pull Request before merging:** ✅ Ativado.
    * *Objetivo:* Obriga que toda alteração passe por um processo de Review (PR). Ninguém commita direto na `main`.

---

## 2. Ambientes de Deploy (Environments)
Foi configurada uma estratégia de ambientes para rastreabilidade de deploys e segregação de segredos.

**Ambiente Criado:** `Production`
* **Função:** Representa o ambiente produtivo (Live) hospedado na Azure.
* **Benefício:** Permite visualizar o histórico de deploys (versões) na página inicial do repositório e habilita travas de aprovação (Approval Gates) futuras.

---

## 3. Gestão de Segredos (Secrets Management)
Para viabilizar o CI/CD sem expor credenciais sensíveis no código fonte, utilizamos o cofre criptografado do GitHub Actions.

**Secret Configurada:**
* **Nome:** `AZURE_CREDENTIALS`
* **Escopo:** Repository Secrets / Actions.
* **Conteúdo:** JSON de Autenticação da Service Principal (Azure AD).
* **Objetivo:** Permitir que o GitHub Actions se autentique na nuvem Azure para realizar o deploy, sem que nenhum desenvolvedor tenha acesso direto à senha em texto plano.

---

## 4. Segurança Automatizada (DevSecOps)
Ativamos ferramentas nativas para monitoramento contínuo de vulnerabilidades nas dependências do projeto.

**Ferramenta:** `Dependabot`
* **Dependabot Security Updates:** ✅ Enabled.
* **Funcionamento:** O robô escaneia automaticamente as bibliotecas do projeto. Caso encontre uma falha de segurança (CVE), ele abre um Pull Request automático sugerindo a atualização para a versão corrigida.

---

> **Nota:** Esta configuração garante que o projeto siga os pilares de **Confidencialidade** (Secrets), **Integridade** (Branch Rules) e **Disponibilidade** (Environments/CI-CD).
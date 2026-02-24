## 🔄 Ordem de Processamento (JS)

Para garantir a integridade dos dados e a persistência via `localStorage`, o fluxo segue a seguinte hierarquia:

1. O usuário clica em salvar.
2. `ui.js` captura o evento.
3. `ui.js` chama `deploy.save()`.
4. `deploy.js` valida os dados.
5. `deploy.js` chama `storage.save()`.
6. `storage.js` grava permanentemente no **localStorage**.

## ⚙️ Infraestrutura e Automação

* **Docker & Compose**: Padronização do ambiente para garantir que o sistema rode da mesma forma em qualquer máquina.
* **GitHub Actions**: Pipeline configurado para monitorar branches e automatizar o ciclo de entrega.

---
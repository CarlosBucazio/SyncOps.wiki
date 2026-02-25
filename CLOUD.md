# ☁️ Arquitetura de Nuvem: Decisão Técnica

## Escolha: Azure Static Web Apps (SWA)
Optamos pelo **SWA** em vez do App Service por ser a solução nativa para hospedagem de Front-end Estático (HTML/CSS/JS).

**Motivos Técnicos (O "Pulo do Gato"):**
1.  **Zero Latência:** Diferente do App Service (Tier Gratuito) que entra em modo de suspensão ("cold start"), o SWA mantém o site sempre disponível via CDN Global.
2.  **Custo Zero Real:** O plano gratuito é perpétuo e inclui SSL (HTTPS) automático, reduzindo a complexidade operacional (NoOps).
3.  **Modern Stack:** Segue o padrão de mercado para desacoplamento de Front-end.
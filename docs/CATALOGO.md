# Catálogo de ferramentas da Mallora

Regra: nenhuma ferramenta nova começa sem estar registrada aqui e conferida com os demais sócios. Para incluir, edite este arquivo por pull request. Situação em 08/12/2026.

| ID | Ferramenta | Finalidade | Responsável | Repositório | Estágio | Sobrepõe-se a |
|---|---|---|---|---|---|---|
| F01 | FolhaPro | Folha de pagamento e eSocial S-1.3 | Luis Alfredo | ERP-EMPRESAS-NORMAIS | Piloto | F05 |
| F02 | Simulador SERO | Aferição de obras pelo Sero da RFB | Luis Alfredo | Regulariza-obras | Piloto | F03 |
| F03 | Gestão de Obras | Gestão de obras padrão Caixa com SERO | Luis Alfredo | gest-o-de-obras | Piloto | F02 |
| F04 | Auditoria eSocial | Créditos a partir dos XML do eSocial | Luis Alfredo | auditoria_esocial | Piloto | F06 |
| F05 | Cont.AI Sistemas MEI | Gestão do MEI e do MEI empregador | Luis Alfredo | sistema-erp-MEI | Testes | F01 |
| F06 | Recuperador do Simples | Créditos do Simples Nacional | Luis Alfredo | recuperador-simples | Protótipo | F04 |
| F07 | Split Payment no Simples | Cenários de split payment | Luis Alfredo | simulador-split-payment | Piloto | F09 |
| F08 | Calculadora RTC (API) | CBS, IBS e IS (LC 214/2025) | Luis Alfredo | calculadora-rtc-regime-regular | Piloto | F09 |
| F09 | DUIMP Reforma Tributária | CBS, IBS e IS na importação | Luis Alfredo | a localizar | A confirmar | F08 |
| F10 | Mesa Pronta | Gestão de restaurantes | Luis Alfredo | mesa-pronta-restaurante | Protótipo | — |
| F11 | Nanoempreendedor × MEI | Comparativo | Luis Alfredo | sem repositório (página Claude) | Piloto | F05, F12 |
| F12 | MEI Antes e Depois | LC 238/2026 para o MEI | Luis Alfredo | sem repositório (página Claude) | Piloto | F05, F11 |
| F13 | Fim da Escala 6x1 | Impacto da mudança de escala | Luis Alfredo | sem repositório (página Claude) | Piloto | F01 |
| F14 | Central de Ferramentas | Simuladores em abas | Luis Alfredo | sem repositório (página Claude) | Piloto | F15 |
| F16 | 🔵 Consultare Previdenciário | Apuração e planejamento previdenciário (CNIS) | Luis Alfredo | a localizar | A confirmar | — |
| F15 | Plataforma de Projetos | Repositório central e painel | Luis Alfredo | plataforma-de-projetos | Em uso | F14 |

Ferramentas dos demais sócios: incluir a partir de F17.

## Sobreposições a decidir

| Grupo | Ferramentas | Proposta |
|---|---|---|
| G1 | F01 e F05 | F05 passa a usar a folha da F01, sem cópia própria |
| G2 | F02 e F03 | Motor SERO vira módulo único usado pelas duas |
| G3 | F04 e F06 | Módulo comum de atualização pela Selic e relatório |
| G4 | F08 e F09 | DUIMP consome a API da F08 |
| G5 | F05, F11, F12 | Regras do MEI reunidas num só lugar |
| G6 | F14 e F15 | Manter apenas a F15 |

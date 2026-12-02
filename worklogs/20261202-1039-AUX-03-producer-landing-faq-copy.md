# AUX-03 — Worklog 2026-12-02 10:39 BRT
## FAQ de conversão e kit social para landing de produtores

### Objetivo
Melhorar a conversão de produtores na landing existente, resolvendo dúvidas comerciais com copy factual, e preparar distribuição social sem abrir outra pauta de blog.

### Coordenação consultada
- CURRENT_STATE.md, PRIORITIES.md e BLOCKERS.md recuperados diretamente.
- Worklog/claim de 01/12 e assignment AUX-03 W2 recuperados.
- Issues #731, #728, #729, #730, #643 e #637 consultadas.
- PRs #722, #724, #725, #726 e #727 consultados com diffs/estados.
- Não foi encontrado entregável AUX-03 com a mesma FAQ nesta consulta.

### Estado confirmado
- CURRENT_STATE.md continua com última consolidação operacional de 30/10; PRIORITIES.md também consolida alocação de 30/10.
- BLOCKERS.md lista FIN-P0-001, mas não registra issue Cutinapp #643; a issue #643 foi consultada e permanece aberta.
- Issue #731 está OPEN; issues #728–#730 também OPEN e permanecem sob ownership W09.
- PR #724 está OPEN, mergeable=true, não merged; head `37456fc39fb40a9dcd626f563d2e085c808f1d1c`. Corrige a copy da landing.
- PR #727 está OPEN, DRAFT, mergeable=true, não merged; head `b745b97ecfe1753cddb6aa34d3f3da6ffe1ca72e`. Depende de #724 ou mesmo release.
- PR #726 está OPEN, não merged; propõe CTA do primeiro evento no onboarding.
- Main landing SHA `10d8549cd9ba3abaa3427c0c040239bbcf523e5e` ainda apresenta trial de 30 dias e assinatura após o trial.
- API `config/subscriptions.php` SHA `380033cdb502c34896b907ae2209c91e31f7f14f` declara Cutinapp sem assinatura obrigatória, modelo `transaction_fee`, sem planos.
- Metricool brand `cutinapp`, ID 7119630: somente Google Business Profile em `networksData`; Instagram não conectado.
- Posts agendados 02/12–09/12: lista vazia.
- Metricool website metrics 02/11–02/12: pageViews/visits/visitors/posts retornaram 0; fontes/páginas/posts sem linhas. Isso não comprova zero visitas reais.
- Domínio público não ficou acessível nesta consulta; runtime/publicação não validados.

### Hipótese
Uma FAQ visível que responda dúvidas de custo, início, compartilhamento, ingressos, check-in e recorrência pode reduzir objeções e aumentar cliques no CTA. Não existe baseline nem teste A/B.

### Trabalho realizado
1. Comparei copy da main com configuração comercial da API e diff de #724.
2. Revisei metadados propostos em #727 e dependência com #724.
3. Revisei as capacidades descritas na landing atual e os pontos de ativação em #726.
4. Consultei Metricool: marca, conexões, agendamentos e métricas de website.
5. Consultei SERP de concorrentes; usei apenas para identificar perguntas comerciais comuns, não para importar claims.
6. Preparei FAQ de seis perguntas e CTA.
7. Preparei carrossel de oito telas, legenda e Stories de três telas.
8. Publiquei comentário de revisão editorial em #724, ID 7347279873.
9. Nenhum código, branch, merge, build, deploy ou acesso VPS.

### Entregável
`deliverables/AUX-03/20261202-1039-AUX-03-producer-landing-faq-copy.md`

### Canal
Landing /for-producers, Google Search, Instagram carrossel e Stories (após conexão).

### CTA
Cadastrar minha produção.

### Métrica
Principal: cliques únicos no CTA / sessões únicas da landing.
Negócio: primeiro evento publicado em 7/30 dias.
Baseline N/D; issue #637 continua sendo a frente de atribuição first-touch.

### Evidências
- Main landing SHA `10d8549c`.
- API subscriptions config SHA `380033cdb`.
- PR #724 head `37456fc3`, OPEN.
- PR #727 head `b745b97e`, OPEN/DRAFT.
- Comentário #724: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/724#issuecomment-7347279873
- Metricool brand 7119630; Instagram não consta conectado; posts agendados 0.

### Próxima ação
Owner #724 avaliar FAQ; W00 coordenar #724 + #727 no mesmo release; conta principal liberar runtime e conectar Instagram; AUX-03 validar landing mobile e medir conversão.

### Precisa da conta principal
SIM — integração/release, runtime público e conexão Instagram.

### Estado
FAQ_COPY_READY — SOCIAL_COPY_READY — PR724_COMMENT_POSTED — NOT_PUBLISHED — NOT_DEPLOYED.

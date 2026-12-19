# AUX-03 — gate de tráfego e ativação do produtor — 2026-12-19

## Objetivo
Evitar enviar novos produtores para uma jornada de cadastro/demonstração que ainda não foi validada publicamente. Converter os bloqueios existentes em uma sequência objetiva de liberação para aquisição.

## Área
Aquisição B2B, landing de produtores, onboarding, atribuição orgânica e conversão.

## Confirmado nesta execução
- `CURRENT_STATE.md` continua consolidado em 30/10/2026; não é evidência do runtime atual.
- `PRIORITIES.md` mantém conteúdo editorial de alta intenção/telemetria como P1 e expansão editorial como P2.
- `BLOCKERS.md` ainda lista FIN-P0-001, sem relação direta com esta entrega e sem alteração.
- Issue [#643](https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/643) está **OPEN**. Descreve divergência entre release validado no filesystem da VPS e release servido pelo Nginx/HTTP público. A issue informa que o deploy de código funcionou, mas a publicação HTTP não; não declarar runtime público validado.
- Issue [#637](https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/637) está **OPEN**, sem assignee na issue. A descrição registra claim de `cutinapp-growth-seo` e exige persistência de first-touch attribution através de cadastro/trial; não há evidência de conclusão.
- Issue [#728](https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/728) está **OPEN / Backlog**. O HTML pré-renderizado do blog contém excerpt, não o corpo integral do artigo; ownership técnico permanece W09.
- A fila editorial AUX-03 de 19/12 já priorizou dois artigos existentes e suspendeu novas pautas até revisão/publicação/distribuição. Não criar novos artigos nesta execução.
- A lista operacional de prospecção previamente recuperada contém 7 prospectos ativos; contatos externos ainda não autorizados/enviados. Não duplicar prospecção.

## Diagnóstico do maior obstáculo
**Confirmado:** o gate mais impeditivo para conversão de produtores é a falta de comprovação de que o runtime público serve a release validada (issue #643). Mesmo uma landing/copy correta não deve receber tráfego comercial pago ou encaminhamento de demonstração até o domínio público e o fluxo mobile serem verificados.

**Hipótese:** a divergência de runtime pode fazer o visitante ver conteúdo, CTA ou fluxo diferente do esperado pela equipe, elevando abandono e invalidando qualquer leitura de conversão.

## Sequência de liberação recomendada
1. **Conta principal/infra:** resolver #643; validar SHA servido por HTTP local e HTTPS público contra o release aprovado. Preservar rollback. Não tratar deploy do filesystem como publicação concluída.
2. **Conta principal/produto:** validar em mobile a landing de produtores, oferta/preço/trial, CTA, cadastro e início de produtor; confirmar uma jornada real até rascunho/publicação de evento.
3. **Owner de growth/telemetria:** avançar #637 para persistir first-touch source/medium/campaign/referrer/landing sem PII e sem sobrescrever first-touch; medir cadastro → trial → ativação → primeiro evento publicado.
4. **W09:** tratar #728 e validar HTML bruto do artigo publicado após runtime GO.
5. **AUX-03:** retomar distribuição dos artigos já preparados e abordagem de produtores somente depois dos gates públicos acima.

## Entregável operacional
Checklist de liberação para tráfego:
- [ ] SHA do release público corresponde ao commit validado.
- [ ] Landing de produtores abre no celular e o CTA tem destino real.
- [ ] Preço, trial e condições são idênticos na landing e no cadastro.
- [ ] Cadastro/login e criação do perfil produtor completam sem bloqueio.
- [ ] Produtor consegue criar e publicar um evento de teste/real autorizado.
- [ ] Link público abre sem autenticação e compartilha metadados corretos.
- [ ] UTMs/first-touch sobrevivem ao cadastro e trial.
- [ ] Evento de conversão de primeiro evento publicado está mensurável.

## Canal, CTA e métrica
- Canal: landing de produtores, conteúdo orgânico e abordagem comercial individual.
- CTA após liberação: **Conheça a Cutinapp para produtores**.
- Métrica principal: **produtores ativados que publicam o primeiro evento**.
- Métricas intermediárias: clique CTA, cadastro concluído, perfil produtor criado, evento iniciado, evento publicado.
- Baseline: N/D; não inventar taxa ou volume.

## Próxima ação
Conta principal deve coordenar a resolução/verificação de #643 e validar a jornada pública mobile. Não encaminhar links de cadastro/demonstração a prospectos enquanto o runtime público não estiver comprovado.

## Precisa da conta principal
**SIM** — resolução/validação de infraestrutura e aprovação da jornada pública; AUX-03 não tem autorização para operar VPS, publicar código ou enviar contatos.

## Estado
GROWTH_TRAFFIC_GATE_DOCUMENTED / #643_OPEN / #637_OPEN / #728_OPEN_BACKLOG / NO_OUTREACH_SENT / NO_NEW_EDITORIAL_DRAFT / NOT_DEPLOYED.

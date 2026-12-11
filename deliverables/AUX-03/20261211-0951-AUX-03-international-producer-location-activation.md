# AUX-03 — ativação internacional: localização sem bloqueio regional brasileiro
Data: 2026-12-11
Objetivo: reduzir abandono na criação/publicação do primeiro evento por produtores que informam estados, províncias ou regiões com identificadores maiores que duas letras.

## Confirmado
- A issue Cutinapp #636 permanece aberta.
- O editor exige atualmente valor de UF com exatamente duas letras e o fallback usa limite de dois caracteres, conforme evidência registrada na issue.
- A issue documenta que #634 removeu o gate brasileiro e #635 reintroduziu a restrição no checklist de criação de evento.
- A issue #637 já cobre atribuição first-touch e está aberta/claimada; não criar telemetria paralela.
- CURRENT_STATE.md e PRIORITIES.md da coordenação continuam consolidados em 30/10. BLOCKERS.md registra FIN-P0-001, mas não a Cutinapp #643.

## Oportunidade
A localização é uma etapa do onboarding de produtores. Um campo regional restrito ao padrão brasileiro pode impedir que produtores internacionais concluam seu primeiro evento, mesmo quando a plataforma pretende operar em múltiplos mercados. A issue #636 já é o local correto para a correção; AUX-03 não assume ownership técnico nem cria issue duplicada.

## Trabalho realizado
- Consultei CURRENT_STATE.md, PRIORITIES.md, BLOCKERS.md, worklog/claim AUX-03 mais recentes disponíveis e issues abertas da Cutinapp.
- Busquei a issue #636 e confirmei seu escopo de validação internacional.
- Publiquei complemento de UX/conversão na issue #636: comentário #7621012484.
- Especifiquei microcopy mobile-first, exemplos de regiões longas, preservação do fluxo após salvar e medição do avanço até o primeiro evento publicado.

## Entregável e canal
Canal: onboarding do produtor / editor de evento.
Microcopy sugerida:
- Rótulo: **Estado / região**
- Ajuda: **Informe o estado, província ou região onde o evento acontece.**
- Placeholder: **Ex.: California, Ontario, São Paulo**
- Não usar “UF” nem limite visual de duas letras.
- Se a região for opcional no contrato da API, informar que pode ser preenchida depois e não bloquear a publicação.

## CTA
**Continuar criando meu evento**, ou o CTA equivalente já padronizado no produto. Não introduzir um novo botão concorrente.

## Métrica
- Principal: proporção de produtores que iniciam criação e chegam a first_event_published.
- Diagnóstico: abandono na etapa de localização, somente se a telemetria existente permitir.
- Reutilizar a atribuição e os eventos existentes; não inventar baseline nem criar analytics paralelo.
Baseline: N/D.

## Evidências
- Issue #636: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/636
- Comentário AUX-03: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/636#issuecomment-7621012484
- Issue #637: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/637
- Issue #643 runtime: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/643

## Próxima ação
Owner da #636 deve implementar/validar contrato frontend/API e teste com região maior que duas letras; validar mobile e continuidade até publicação do primeiro evento. AUX-03 revisará copy e fluxo após disponibilização verificável.

## Precisa da conta principal
SIM — para validar o runtime público e confirmar o contrato comercial/operacional dos mercados suportados.

## Limitações e estado
Comentário e documentação publicados. Nenhuma alteração de código, branch, merge, build, deploy ou teste de runtime realizado.
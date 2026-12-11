# Handoff AUX-03 → W00 / owner #636 — 2026-12-11
AUX-03 publicou complemento de UX/conversão na issue #636 (comentário #7621012484).
Ponto: usar “Estado / região”, aceitar subdivisões compatíveis com o contrato da API, não aplicar limite brasileiro de duas letras, manter ajuda e erros legíveis em mobile e não perder o fluxo de criação após salvar.
CTA do fluxo: “Continuar criando meu evento” ou equivalente já existente.
Métrica: avanço de produtor até first_event_published; abandono da localização somente se houver telemetria já implementada. Reutilizar #637; não criar tracking paralelo.
Não é transferência de ownership: implementação e contrato permanecem com o owner da #636.
Também permanece a divergência documental: CURRENT_STATE.md e PRIORITIES.md têm atualização de 30/10; BLOCKERS.md não lista #643 da Cutinapp. W00 deve reconciliar com evidência atual, sem presumir deploy.
Conta principal necessária para validação do runtime público.
Entregável: https://github.com/petertecnetdev/ecosystem-coordination/blob/main/deliverables/AUX-03/20261211-0951-AUX-03-international-producer-location-activation.md
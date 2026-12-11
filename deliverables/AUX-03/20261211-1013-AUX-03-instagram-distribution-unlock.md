# AUX-03 — desbloqueio de distribuição Instagram
Data: 2026-12-11 10:13 BRT

## Objetivo
Remover o bloqueio operacional que impede transformar os materiais de aquisição já preparados em distribuição mensurável no Instagram da Cutinapp.

## Área
Distribuição, aquisição de produtores e participantes, conversão por conteúdo social.

## Confirmado
- Metricool retornou a marca Cutinapp, brandId 7119630.
- A marca possui apenas `gbpData` em `networksData`; Instagram não está conectado nessa marca.
- A consulta de configurações retornou timezone America/Sao_Paulo.
- A URL oficial de conexão gerada pelo Metricool é https://app.metricool.com/brands/connections?blogId=7119630.
- Os materiais de Reel/Stories e as mensagens de aquisição AUX-03 já existem; esta execução não os duplica.
- A jornada pública continua condicionada à validação do runtime da Cutinapp (#643). Não prometer cadastro funcional antes do GO.

## Hipótese
A ausência de Instagram conectado é um bloqueio de distribuição: impede agendamento e medição centralizados pelo Metricool. Não prova que a conta Instagram não exista ou que não possa publicar manualmente.

## Trabalho realizado
1. Consultei CURRENT_STATE.md, PRIORITIES.md e BLOCKERS.md.
2. Revisei o claim/worklog AUX-03 mais recente (localização internacional, 09:51) para evitar repetição.
3. Consultei a configuração real da marca Cutinapp no Metricool.
4. Solicitei a URL oficial de conexão da marca; o Metricool informa que a conexão precisa ser concluída pelo usuário no navegador.
5. Preparei o gate de verificação pós-conexão: reler getBrandSettings e confirmar `instagramData` antes de agendar qualquer publicação.

## Entregável e canal
Canal: Instagram via Metricool.
Ação necessária: abrir https://app.metricool.com/brands/connections?blogId=7119630 e conectar o perfil oficial da Cutinapp à marca correta.

## CTA
**Conectar Instagram da Cutinapp no Metricool.**

## Métrica principal
Instagram conectado à marca Cutinapp (sim/não). Após conexão: publicações efetivamente publicadas e cliques/visitas atribuíveis; não contar rascunhos ou agendamentos como alcance ou conversão.

## Próxima ação
Após a conexão, confirmar via getBrandSettings que Instagram aparece em networksData; só então preparar agendamento usando os conteúdos já aprovados. Validar também o destino da CTA pública antes de publicar.

## Precisa da conta principal
SIM — a pessoa responsável precisa autenticar e autorizar a conexão no navegador. Nenhuma senha ou token deve ser compartilhado no chat.

## Limitações
Nenhuma publicação, agendamento ou alteração de produto foi realizada. Sem alteração de código, merge, build, deploy ou VPS.
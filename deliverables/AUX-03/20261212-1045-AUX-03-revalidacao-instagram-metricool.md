# AUX-03 — Revalidação do canal Instagram da Cutinapp
Data: 2026-12-12 10:45 BRT

## Objetivo
Confirmar se o bloqueio de distribuição identificado em 11/12 foi removido e evitar agendamento em uma rede ainda não conectada.

## Área
Aquisição, distribuição social e mensuração de conteúdo.

## Confirmado
- A marca Cutinapp continua disponível no Metricool com brandId 7119630.
- A consulta atual a getBrandSettings retorna somente gbpData em networksData; instagramData não está presente.
- O Metricool retornou novamente a URL oficial de conexão: https://app.metricool.com/brands/connections?blogId=7119630
- A marca está configurada no fuso America/Sao_Paulo.
- A prospecção Animegyn/Geek Gyn Festival foi registrada separadamente hoje; não foi reutilizada como campanha de participantes porque o evento não está confirmado como inventário Cutinapp e a bilheteria anunciada é externa.

## Hipótese
A ausência de instagramData impede agendamento e análise centralizados do Instagram nessa marca. Não prova que a conta social não exista nem impede publicação manual fora do Metricool.

## Trabalho realizado
1. Consultei CURRENT_STATE.md, PRIORITIES.md e BLOCKERS.md.
2. Revisei os worklogs AUX-03 de 11/12 e o prospecto de 12/12 para evitar duplicidade.
3. Consultei novamente a configuração real da marca no Metricool.
4. Solicitei novamente a URL oficial de conexão.
5. Não criei post, agendamento ou publicação sem canal conectado e destino público validado.

## Entregável e canal
Canal: Instagram via Metricool.
Ação necessária: autenticar e conectar o Instagram oficial à marca Cutinapp nesta URL:
https://app.metricool.com/brands/connections?blogId=7119630

## CTA
Conectar o Instagram da Cutinapp à marca Metricool 7119630.

## Métrica
Primária: instagramData presente em getBrandSettings (sim/não).
Após conexão: posts, Reels e Stories efetivamente publicados, alcance, visitas ao perfil e cliques atribuíveis. Rascunhos e agendamentos não contam como resultado.

## Evidências
- Metricool getBrandSettings consultado em 12/12/2026 às 10:45 BRT: brandId 7119630; networksData contém gbpData e não contém instagramData.
- URL de conexão devolvida pelo próprio Metricool: https://app.metricool.com/brands/connections?blogId=7119630
- Worklog anterior: worklogs/20261211-1013-AUX-03-instagram-distribution-unlock.md

## Próxima ação
A conta principal conclui a autenticação no navegador. Depois, AUX-03 reconsulta getBrandSettings e valida instagramData; somente então agenda conteúdo já aprovado e confirma destino do CTA.

## Precisa da conta principal
SIM — autenticação e autorização no navegador são obrigatórias.

## Limitações
Nenhuma publicação ou agendamento; nenhum código, branch, merge, build, deploy ou acesso à VPS.

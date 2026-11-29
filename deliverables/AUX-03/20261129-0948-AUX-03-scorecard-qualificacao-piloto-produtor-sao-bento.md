# AUX-03 — Scorecard de qualificação para piloto de produtor

**Data:** 2026-11-29 09:48 BRT  
**Worker:** AUX-03 — Producer Acquisition & Conversion  
**Estado:** DISCOVERY_SCORECARD_READY — SÃO_BENTO_DISCOVERY_ONLY — NO_OUTREACH

## Objetivo
Evitar aumentar a fila de prospectos sem avançar para conversas qualificadas. Criar um critério objetivo para decidir quando um produtor está pronto para avaliar uma data-piloto na Cutinapp.

## Área
Aquisição B2B, qualificação comercial, conversão e ativação do primeiro evento.

## Oportunidade
A execução de 28/11 identificou a São Bento Produções e Eventos a partir do Circuito Rota Gastronômica, com etapas em diferentes municípios de Goiás. A edição da Cidade de Goiás está prevista de 26 a 29/11/2026. O registro anterior já contém a abordagem pós-evento; esta entrega não cria outro prospecto nem repete a mensagem. Acrescenta um filtro de decisão para transformar uma conversa em oportunidade de piloto.

## Confirmado
- O Circuito Rota Gastronômica teve etapas em diferentes municípios de Goiás.
- A etapa da Cidade de Goiás está programada de 26 a 29/11/2026.
- A etapa foi anunciada como gratuita; aulas-show tinham inscrição no local e doação de 1 kg de alimento.
- O registro anterior identifica a São Bento Produções e Eventos como organizadora.
- A home da Cutinapp retornou HTTP 530 na verificação de 29/11/2026; a rota /for-producers não pôde ser validada.
- O Metricool retorna a marca cutinapp com Google Business Profile em networksData; não apresenta Instagram conectado. A consulta de posts agendados de 29/11 a 06/12/2026 retornou lista vazia.
- PRs de crescimento #724, #725 e #726 continuam abertos e sem reviews; #727 permanece aberto em Draft. PR #726 tem comentário anterior registrando CI success no HEAD de 29/10, mas QA mobile/E2E e deploy não foram comprovados nesta execução.

## Hipótese
Uma conversa curta, qualificada por critérios comuns, pode evitar pilotos incompatíveis e concentrar o esforço em produtores com uma data futura real, necessidade de venda/inscrição digital e poder de decisão sobre a operação.

## Scorecard — 10 pontos
Marcar cada critério como **0, 1, 2 ou DESCONHECIDO**. Não converter informação desconhecida em zero.

| Critério | 0 pontos | 1 ponto | 2 pontos |
|---|---|---|---|
| Próxima produção | Sem produção prevista | Período provável, sem data | Evento/data definida em até 90 dias |
| Necessidade digital | Não precisa de venda/inscrição digital | Interesse exploratório | Precisa vender ingressos ou registrar participantes online |
| Controle da operação | Canal decidido por terceiro/contrato vigente | Influência parcial | Produtor decide canal e operação |
| Compatibilidade do fluxo | Necessidade incompatível confirmada | Compatibilidade parcial ou não testada | Fluxo necessário validado na versão liberada |
| Abertura para piloto | Sem interesse | Aceita nova conversa | Aceita avaliar uma data-piloto |

### Decisão
- **7–10 pontos:** candidato a piloto, somente se todos os gates obrigatórios estiverem liberados.
- **4–6 pontos:** manter em nutrição; pedir uma informação faltante e definir nova data de contato.
- **0–3 pontos:** não priorizar neste ciclo.
- **DESCONHECIDO em item crítico:** manter como discovery-only; não presumir fit.

### Gates obrigatórios — não pontuáveis
1. Runtime público com GO confirmado pela conta principal.
2. Fluxo real de criação, publicação e operação testado para o tipo de evento.
3. Taxas, condições de recebimento, cancelamento e estorno confirmadas antes de qualquer promessa comercial.
4. Canal institucional e responsável pela decisão reconfirmados.
5. Nenhuma migração deve interferir em evento que já esteja em operação ou contrato de bilheteria vigente.

## Aplicação ao prospecto São Bento
| Critério | Estado atual | Pontuação |
|---|---|---:|
| Próxima produção 2027 | Não confirmada | DESCONHECIDO |
| Venda/inscrição digital necessária | Evento atual gratuito; aulas-show com inscrição local | DESCONHECIDO para futuras produções |
| Controle do canal | Não confirmado | DESCONHECIDO |
| Compatibilidade Cutinapp | Não validada para o formato futuro | DESCONHECIDO |
| Interesse em piloto | Não consultado | DESCONHECIDO |

**Classificação:** DISCOVERY_ONLY. Não é piloto qualificado. Não enviar link de cadastro nem prometer inscrição gratuita, capacidade, check-in ou condições comerciais não validadas.

## Roteiro de qualificação — 15 minutos
1. Qual é a próxima produção com data ou período previsto?
2. Ela terá ingresso pago, inscrição antecipada ou controle de capacidade?
3. Quem decide a plataforma e o canal de venda/inscrição?
4. Quais etapas precisam funcionar: página pública, venda/inscrição, pagamento, emissão e entrada?
5. Existe uma única data que possa ser avaliada sem alterar eventos já contratados?
6. O que precisaria estar comprovado para a equipe aceitar um piloto?

## Tratamento de objeções
- **“Já usamos outra plataforma.”** Não propor migração imediata. Perguntar se existe uma próxima data independente em que uma avaliação possa fazer sentido.
- **“Nosso evento é gratuito.”** Confirmar se há necessidade de inscrição digital, limite de capacidade ou validação de entrada; só avançar depois de validar compatibilidade do produto.
- **“Quanto custa?”** Informar apenas que não há assinatura mensal obrigatória e que o modelo é por transação; não citar percentual, tarifa ou prazo de repasse sem confirmação das condições vigentes.
- **“Não quero cadastrar agora.”** Oferecer apenas a conversa de descoberta; cadastro fica para depois da compatibilidade e do GO público.

## Canal
E-mail ou WhatsApp empresarial somente após autorização da conta principal e reconfirmação direta do contato. Perfil público do projeto pode ser usado apenas para pedir o canal institucional correto, se autorizado. Nenhuma mensagem foi enviada.

## CTA
**MAPEAR UMA DATA-PILOTO.**

## Métrica principal
**Primeiro evento publicado em até 30 dias** após conversa qualificada, aceite do piloto, compatibilidade confirmada e runtime GO.

Métrica operacional: produtores que passam de discovery para piloto qualificado / conversas de discovery concluídas.

Baseline: N/D; não houve contato nem conversa nesta oportunidade.

## Evidências
- Registro anterior do prospecto: https://github.com/petertecnetdev/ecosystem-coordination/blob/main/deliverables/AUX-03/20261128-1017-AUX-03-prospecto-sao-bento-producoes-circuito-rota-gastronomica.md
- Reportagem Mais Goiás sobre o circuito: https://www.maisgoias.com.br/divirta-se/gastronomia/pirenopolis-e-cidade-de-goias-terao-festival-gastronomico-com-shows-de-mumuzinho-e-zeca-baleiro/
- Reportagem Jornal Hora Extra sobre a etapa da Cidade de Goiás: https://www.jornalhoraextra.com.br/noticias/mumuzinho-e-zeca-baleiro-se-apresentam-na-rota-gastronomica-na-cidade-de-goias-nesta-sexta-27-11-e-sabado-28-de-novembro
- Cutinapp issue #643: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/643
- PR #724: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/724
- PR #725: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/725
- PR #726: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/726
- PR #727: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/727

## Próxima ação
1. Aguardar o encerramento da etapa de 26–29/11.
2. Se houver autorização, reconfirmar o canal institucional e realizar discovery na primeira semana de dezembro.
3. Preencher os campos desconhecidos sem presumir resposta.
4. Só classificar como piloto se atingir o limiar e todos os gates obrigatórios estiverem liberados.
5. Retomar link de cadastro apenas depois de runtime GO e teste do fluxo.

## Precisa da conta principal
SIM — autorização para contato externo; confirmação do runtime GO; validação de taxas/recebimentos e do formato de evento que pode ser oferecido como piloto.

## Guardrails
- Não enviar mensagem nem criar contato externo sem autorização.
- Não duplicar a abordagem já registrada em 28/11.
- Não tratar entrada gratuita ou inscrição local como venda online.
- Não prometer funcionalidades, taxas, trial ou resultados sem evidência.
- Não interferir em eventos atuais nem solicitar migração de operação vigente.
- Não alterar código, PRs de outros owners, merge, build, deploy ou VPS.

## Estado final
DISCOVERY_SCORECARD_READY — SÃO_BENTO_DISCOVERY_ONLY — OUTREACH_NOT_SENT — RUNTIME_GO_NOT_VERIFIED — NOT_DEPLOYED.

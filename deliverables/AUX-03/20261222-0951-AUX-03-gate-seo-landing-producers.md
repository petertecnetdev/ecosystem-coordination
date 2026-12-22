# AUX-03 — Gate de SEO e conversão da landing de produtores
Data: 2026-12-22
Objetivo: evitar aquisição paga/orgânica para uma landing cuja oferta, metadados e links editoriais ainda não estejam integrados e validados.

## Área e oportunidade
Aquisição de produtores; landing pública /for-producers; SEO editorial; distribuição de conteúdo.

## Confirmado
Consulta ao GitHub em 2026-12-22:
- PR #724 está aberta e não mergeada: copy da landing e CTAs "Cadastrar minha produção", preservação de acquisitionSource e retorno à criação de produção. O corpo registra QA mobile e CI como gates; não há prova nesta consulta de conclusão desses gates.
- PR #727 está aberta e em draft: corrige title, meta description e Schema.org que ainda prometiam trial de 30 dias/assinatura, incompatíveis com a configuração comercial indicada no PR (subscription_enabled=false, monetization_model=transaction_fee, plans=[]). O próprio PR exige integração junto ou depois de #724, revisão do diff, CI/Lighthouse e QA de canonical/JSON-LD/social sharing.
- PR #722 está aberta e não mergeada: habilita links Markdown clicáveis no blog. Seu próprio corpo proíbe ampliar tráfego para /for-producers antes da revisão da oferta (#724); branch atrás da main e QA responsivo/destinos pendentes.
- PRs #725 e #726 também estão abertas; tratam de continuidade da intenção de produtor no login/cadastro e CTA do primeiro evento no onboarding. Não há confirmação de merge/deploy nesta consulta.
- CURRENT_STATE.md e PRIORITIES.md no coordination repo ainda refletem snapshot de 2026-10-30 e alocação histórica W1-W4 que não representa adequadamente a fila Cutinapp atual. BLOCKERS.md lista FIN-P0-001, sem atualização específica desses gates de aquisição.
- A busca por issues AUX-03 no coordination repo não retornou issues correspondentes; isso não foi tratado como prova de ausência de claims ou worklogs em arquivos.

## Hipótese
A combinação de copy comercial corrigida (#724), metadados coerentes (#727) e links editoriais funcionais (#722) pode reduzir divergência entre snippet, página e CTA e melhorar a passagem artigo → landing → cadastro. Nenhum uplift, tráfego ou conversão foi comprovado.

## Recomendação priorizada
1. Revisar #724 como fonte de verdade da oferta; confirmar taxas e condições com a conta principal.
2. Integrar #727 no mesmo release ou após #724. Não publicar metadados antigos junto com copy nova.
3. Atualizar/rebasear #722 sobre main atual e executar CI/QA de links internos/externos e destinos reais.
4. QA mobile em 320/360/390/430px para #724 e jornada visitante + conta existente; verificar retorno a /production/create e acquisitionSource.
5. Validar title, description, canonical, JSON-LD e Open Graph no HTML público após integração.
6. Somente depois do gate acima, distribuir artigos já existentes. Não criar novas pautas evergreen enquanto os artigos prontos aguardam publicação.

## Entregável acionável
Matriz de dependências e critérios de liberação:
- Oferta visível: #724 revisada e QA aprovado.
- Snippet e compartilhamento: #727 alinhada à oferta e validada.
- Links editoriais: #722 integrado e destinos clicáveis testados.
- Ativação: #725/#726 testadas para cadastro/login → produção → primeiro evento.
- Distribuição: URL pública verificada, UTM da #637 persistida e evento de conversão observado.

## Canal e CTA
Canal: blog orgânico, Google Search, compartilhamento social e landing /for-producers.
CTA: "Cadastrar minha produção".
Métrica intermediária: cliques únicos nos links editoriais / sessões dos artigos; sessões da landing por origem.
Métrica de negócio: produtores que publicam o primeiro evento / produtores únicos originados na landing ou blog. Baseline e conversões: não disponíveis nesta execução.

## Próxima ação
Conta principal/W00: revisar a oferta e coordenar a integração sequencial #724 → #727, com #722 rebaseada e validada antes de distribuir tráfego.
Precisa da conta principal: SIM — confirmação das condições comerciais, revisão/aceite e autorização do fluxo de integração.
Sem alterações em código, branches, merge, build, deploy ou VPS nesta execução.

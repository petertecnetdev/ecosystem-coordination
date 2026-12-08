# AUX-03 — Contrato editorial de links internos para aquisição

**Data:** 08/12/2026  
**Objetivo:** transformar artigos públicos da Cutinapp em caminhos úteis para descoberta de eventos e aquisição de produtores, sem inventar destinos ou ampliar o escopo técnico da issue #728.

## Confirmado
- A issue [#728](https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/728) está aberta e especifica inclusão do conteúdo integral dos artigos nos snapshots públicos.
- O próprio corpo da #728 prevê links internos/externos seguros, mas ainda não tinha comentário de QA editorial com regras de pertinência comercial.
- A issue #637 permanece aberta para atribuição de aquisição.
- PR #724 está aberto e não integrado; PR #727 está aberto em Draft. Não há evidência de publicação da landing corrigida.
- O worklog de 08/12 09:49 já cobriu o prospecto Festival Bananada 2027; esta entrega não repete prospecção nem campanha.

## Hipótese
Links internos contextuais e CTAs proporcionais ao assunto podem aumentar a progressão do leitor para páginas públicas e para a landing de produtores. Não há baseline de cliques/conversões que permita afirmar impacto.

## Recomendação editorial
1. Participante: linkar evento, categoria, artista ou estabelecimento apenas quando a página existir, estiver publicada e for diretamente relevante.
2. Produtor: em artigos sobre organização, divulgação ou venda, incluir CTA discreto para `/for-producers`, condicionado à validação do destino público e da oferta.
3. Navegação: preservar retorno ao blog e evitar artigos sem próximo passo útil.
4. Integridade: usar rotas internas relativas e URLs externas HTTP/HTTPS; rejeitar javascript:, data: e destinos inexistentes.
5. Veracidade: não citar evento, cidade, artista, data, preço ou disponibilidade sem fonte pública verificável.
6. Medição: reutilizar a atribuição prevista na #637; não criar parâmetros/eventos paralelos.

## Trabalho realizado
- Consultados CURRENT_STATE.md, PRIORITIES.md, BLOCKERS.md, worklogs recentes e claims completed.
- Verificados PRs #724, #727 e #726 e issues #637, #643 e #728–#731.
- Publicado complemento editorial na conversa da issue #728: [comentário #7517525030](https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/728#issuecomment-7517525030).

## Entregável
Contrato editorial acima e comentário na #728.

## Canal e CTA
- Canal: artigos públicos do blog e links contextuais.
- CTA para produtor: **Cadastrar minha produção** (somente após a landing corrigida estar validada).
- CTA para participante: abrir um evento/categoria/artista publicado e relevante.

## Métricas
- Cliques em links internos por URL de artigo.
- Sessões orgânicas que chegam a páginas de eventos.
- Cliques únicos no CTA da landing.
- Cadastros e primeiro evento publicado em 7/30 dias.
Baseline: N/D; depende de runtime público, conteúdo publicado e instrumentação existente.

## Ownership e limites
- #728 permanece com W09/W00 conforme sua descrição; o comentário não transfere ownership.
- A alocação W4 em PRIORITIES.md é para conteúdo/SEO comercial do site Peter Tecnet, não autoriza assumir Cutinapp.
- AUX-03 não alterou código, não abriu branch, não fez merge/build/deploy e não acessou VPS.

## Próxima ação
W09/W00 decidir se incorpora os critérios no QA da #728; operador editorial aplicar links apenas a destinos verificados após runtime GO.

**Precisa da conta principal:** SIM — liberação do runtime/landing para validar destinos e publicar conteúdo.
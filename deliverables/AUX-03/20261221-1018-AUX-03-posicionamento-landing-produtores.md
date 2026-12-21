# AUX-03 — Posicionamento comercial para aquisição de produtores — 2026-12-21

## Objetivo
Melhorar a mensagem da landing de produtores da Cutinapp com base na linguagem observável de plataformas concorrentes, sem copiar promessas, métricas ou funcionalidades não verificadas.

## Área e oportunidade
Aquisição de produtores / landing / copy / conversão.

A comunicação do setor tende a enfatizar criação/publicação de eventos, venda de ingressos, gestão e divulgação. A Cutinapp precisa explicar em linguagem simples o valor para o produtor e separar esse caminho do CTA destinado ao participante.

## Confirmado
- A PR #724 da landing de produtores consta como aberta no registro de coordenação de 20/12; não foi possível confirmar neste trabalho que tenha sido mergeada.
- A issue #637 de atribuição orgânica continua aberta.
- Referências públicas consultadas:
  - Sympla para produtores: https://produtores.sympla.com.br/ — comunica criação e gerenciamento de eventos e venda de ingressos.
  - Leventum: https://produtores.leventum.com.br/ — comunica operação de eventos, ingressos, check-in e gestão.
  - AppTicket: https://appticket.com.br/vender-ingressos-inscricoes-online/ — posicionamento para produtores e venda de ingressos.
- Essas referências são exemplos de linguagem e categoria; números, garantias e recursos anunciados por concorrentes não devem ser transplantados para a Cutinapp.

## Hipótese
Uma proposta de valor curta, orientada ao resultado do produtor e acompanhada de um único CTA principal pode reduzir a ambiguidade da landing. Isso ainda precisa ser validado por comportamento real.

## Recomendação — copy pronta para teste

### Hero
**Sua próxima produção merece chegar ao público certo.**

Apresente sua produção na Cutinapp, organize a divulgação do evento e ofereça ao público um lugar para conhecer os detalhes e acompanhar as opções de participação.

**CTA principal: Cadastrar minha produção**

Microcopy: Comece apresentando sua produção. Consulte as condições e etapas diretamente na plataforma.

### Bloco de valor
**Da produção à descoberta pelo público**

- Apresente sua produção e seus eventos.
- Reúna as informações importantes em uma página pública.
- Facilite o compartilhamento da página com seu público.
- Ajude participantes a descobrir eventos e consultar os detalhes publicados.

### Bloco de confiança
**Informações claras antes da publicação**

Explique o que o produtor precisa ter em mãos, quais etapas serão solicitadas e quando o evento ficará público. Não prometer aprovação instantânea, vendas garantidas, alcance garantido, trial ou ausência de taxas sem confirmação comercial vigente.

### FAQ sugerido
1. Quem pode cadastrar uma produção?
2. Posso apresentar mais de um evento?
3. Quando a página do evento fica pública?
4. Como os participantes encontram os eventos?
5. Quais são as condições para vender ingressos e receber valores?

As respostas devem ser preenchidas pelo owner com regras vigentes; não inventar preços, prazos, elegibilidade ou condições de pagamento.

## Direção de SEO e compartilhamento
- H1: Cadastre sua produção na Cutinapp
- Title: Plataforma para produtores de eventos | Cutinapp
- Meta description: Apresente sua produção na Cutinapp e disponibilize as informações do seu evento para o público. Conheça a plataforma e cadastre sua produção.
- URL sugerida: manter a URL canônica existente da landing; não criar URL concorrente sem necessidade.
- Um H1; H2 para valor, funcionamento, dúvidas e CTA.
- Canonical absoluto para a URL pública definitiva.
- Open Graph: título orientado ao produtor, descrição equivalente e imagem oficial da Cutinapp; validar preview real antes de distribuir.
- Schema.org: Organization/WebSite conforme aplicável; não marcar a landing como Event nem inserir avaliações ou números não comprovados.
- Links internos: a partir do blog de produtores e das páginas institucionais; links de eventos devem apontar para páginas reais.
- Mobile-first: CTA visível no primeiro viewport, texto curto, formulário sem campos desnecessários e sem CTA concorrente de participante no hero.

## Canal, CTA e métrica
Canal: Google Search, links sociais, compartilhamento e blog de produtores.
CTA: Cadastrar minha produção.
Métrica primária: taxa de visitantes da landing que iniciam cadastro.
Métrica de qualidade: produtores que concluem cadastro e publicam o primeiro evento.
Atribuição: reutilizar a issue #637; não criar tracking paralelo.

## Evidências e limitações
- PR #724: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/724
- Issue #637: https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/issues/637
- Fontes competitivas listadas acima.
- Não foi possível confirmar neste run a landing pública atual, o estado atualizado da PR #724, métricas de tráfego ou disponibilidade real dos recursos citados. A copy é proposta de teste, não afirmação de implementação.

## Próxima ação
Conta principal/owner da PR #724 deve comparar esta copy com o conteúdo e as regras reais da landing, aplicar apenas trechos verdadeiros e validar em mobile. W09 deve manter ownership do código/SEO técnico. Depois da publicação, medir clique no CTA, cadastro concluído e primeiro evento publicado.

## Precisa da conta principal
SIM — confirmar regras comerciais, aprovar copy e validar landing/PR #724.

## Execução
Nenhum código de produto, CMS, agendamento, publicação, merge, build, deploy ou VPS foi alterado/acessado.

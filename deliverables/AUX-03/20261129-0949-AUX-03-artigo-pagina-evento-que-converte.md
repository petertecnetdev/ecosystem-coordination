# AUX-03 — 29/11/2026
## Artigo SEO e kit social: como criar uma página de evento que ajuda o público a decidir

**Status:** conteúdo editorial pronto; CMS, publicação e distribuição pendentes de runtime GO e aprovação editorial.

## Objetivo
Atrair produtores que procuram melhorar a apresentação e a conversão dos seus eventos. Entregar um checklist prático que ajude a reduzir dúvidas antes do clique em comprar/participar, sem prometer aumento de vendas nem atribuir à Cutinapp recursos que não foram validados em produção.

## Área
SEO editorial, conteúdo para produtores, páginas públicas de eventos, compartilhamento, conversão e distribuição social.

## Oportunidade
O artigo de 28/11 sobre o Decreto nº 13.108/2026 trata de direitos e transparência na compra de ingressos. Esta pauta é diferente: orienta o produtor sobre a qualidade da página pública do evento e as informações que precisam estar claras antes da divulgação.

## Confirmado
- A documentação do Google para Event structured data recomenda uma URL única por evento, com página dedicada a um único evento.
- O nome, a data e a localização precisam descrever o evento com precisão.
- Para elegibilidade à experiência de eventos do Google, a marcação exige localização como Place e endereço detalhado; datas e horários devem refletir os dados reais e o fuso correto.
- O Google não garante exibição de rich results mesmo quando os dados estruturados estão corretos.
- Na consulta pública desta execução, a pesquisa por páginas de eventos da Cutinapp não retornou URLs do domínio. A abertura direta de https://cutinapp.petertecnet.com.br retornou erro HTTP 530.
- Não foi encontrado evento público da Cutinapp que pudesse ser usado como exemplo verificável; nenhum evento de terceiros foi apresentado como se fosse da plataforma.
- PR #724 (copy da landing de produtores), #726 (CTA de primeiro evento) e #727 (metadados da landing) continuam abertos; #727 permanece Draft.
- Issue #643 continua aberta e descreve divergência entre o release no filesystem e o conteúdo servido pelo Nginx. Portanto, runtime público sem GO comprovado.
- Metricool: marca cutinapp, ID 7119630; timezone America/Sao_Paulo; networksData apresenta Google Business Profile, sem conexão Instagram apresentada.
- A consulta de posts agendados de 29/11 a 06/12/2026 retornou lista vazia.

## Hipótese
Uma página de evento mais completa, legível e objetiva pode reduzir dúvidas e aumentar a proporção de visitantes que avançam para detalhes, intenção de compra ou inscrição. Não há baseline de conversão nem teste A/B que comprove esse efeito na Cutinapp.

---

# Artigo pronto para CMS

**SEO title:** Como criar uma página de evento que converte | Cutinapp

**Slug proposto:** como-criar-pagina-de-evento

**Meta description:** Veja o que uma página de evento precisa ter: data, local, atrações, descrição, ingressos, regras e informações claras para o público.

**Palavra-chave principal:** como criar uma página de evento

**Palavras-chave secundárias:** página de evento; informações para divulgar um evento; página para vender ingressos; como apresentar um evento; divulgação de eventos.

**Intenção de busca:** informacional com consideração comercial — produtor organizando ou divulgando um evento.

# Como criar uma página de evento que ajuda o público a decidir

Uma pessoa encontra o anúncio de um evento, se interessa e toca no link. Nesse momento, a página precisa responder às perguntas que surgem antes de qualquer decisão: o que vai acontecer, quando, onde, quem participa, quanto custa e quais são as condições?

Se essas informações estão incompletas, escondidas ou difíceis de encontrar no celular, o visitante precisa procurar respostas em outros lugares. Isso cria atrito justamente no momento em que a divulgação deveria facilitar a participação.

Uma boa página de evento não depende apenas de um flyer bonito. Ela reúne informações consistentes, organiza os detalhes em uma ordem lógica e deixa claro qual é o próximo passo.

Veja o checklist para revisar a página antes de começar a divulgá-la.

## 1. Dê um nome claro ao evento

O título deve permitir que a pessoa identifique rapidamente o que está sendo anunciado.

Evite nomes genéricos que só fazem sentido para quem já conhece a produção. Se o nome oficial tiver uma identidade criativa, use uma descrição complementar para explicar o tipo de experiência.

**Revise:**
- Nome oficial escrito corretamente.
- Edição ou ano, quando fizer parte da identidade do evento.
- Tipo de experiência, quando necessário para contextualizar.
- Consistência entre título, flyer, redes sociais e página pública.

## 2. Informe data, horário e duração

A data precisa estar visível sem exigir que o visitante procure a informação no flyer.

Informe início e término quando forem conhecidos. Se houver programação em vários dias, deixe claro quais atividades acontecem em cada data.

**Revise:**
- Dia, mês e ano.
- Horário de abertura e início da programação, quando forem diferentes.
- Horário de encerramento, se confirmado.
- Fuso horário quando a experiência envolver participantes de regiões diferentes.
- Alterações de data ou horário atualizadas em todos os canais.

Não transforme um horário desconhecido em meia-noite ou em uma estimativa. Informação ausente deve continuar ausente até ser confirmada.

## 3. Explique onde o evento acontece

O público precisa saber se o evento é presencial, híbrido ou tem outro formato, além de entender onde deve chegar.

Para eventos presenciais, apresente o nome do estabelecimento ou espaço e o endereço completo. Quando necessário, acrescente referências de acesso, estacionamento, transporte e orientações de entrada.

**Revise:**
- Nome do local.
- Rua, número, bairro e cidade.
- Estado e país quando forem relevantes para identificar o destino.
- Instruções de acesso e entrada.
- Informações de acessibilidade que tenham sido confirmadas.

Para eventos com etapas em locais diferentes, identifique o endereço correspondente a cada etapa.

## 4. Conte o que a pessoa vai encontrar

A descrição deve explicar a proposta do evento, não apenas repetir o nome ou frases promocionais.

Responda:
- Qual é a experiência oferecida?
- Para quem ela foi pensada?
- O que está previsto na programação?
- Quais atividades ou atrações estão confirmadas?
- Existe alguma orientação importante antes da participação?

Prefira parágrafos curtos, subtítulos e listas. No celular, blocos extensos de texto dificultam encontrar informações práticas.

## 5. Identifique atrações, artistas e participantes

Se houver artistas, palestrantes, DJs, bandas ou outros participantes confirmados, apresente seus nomes corretamente.

Não publique atrações ainda não confirmadas como se fossem oficiais. Se houver perfis públicos, conecte a página do evento aos perfis correspondentes, desde que os links estejam corretos e autorizados.

Essa relação também ajuda o público a descobrir outros trabalhos e eventos relacionados.

## 6. Organize ingressos, lotes e valores

A pessoa precisa entender quais opções estão realmente disponíveis e quanto pagará no total.

Quando houver venda de ingressos, revise:
- Nome e tipo de cada ingresso.
- Lote e período de validade, quando aplicável.
- Quantidade ou disponibilidade somente quando o dado for real.
- Preço e taxas antes da conclusão da compra.
- Restrições, benefícios e condições de uso.
- Regras de meia-entrada, quando aplicáveis.
- Condições de cancelamento, transferência e reembolso.

Não use mensagens como “últimos ingressos”, “lote encerrando” ou “esgotado” sem confirmação operacional. Urgência artificial prejudica a confiança.

## 7. Deixe as regras importantes acessíveis

Classificação etária, documentos necessários, acessibilidade, itens permitidos, política de entrada e condições de participação precisam estar disponíveis quando forem aplicáveis.

Se uma regra depender de confirmação do local ou da produção, não invente uma resposta. Indique apenas o que estiver definido e mantenha os canais de atendimento atualizados.

## 8. Use imagens que ajudem a reconhecer o evento

O flyer é importante para a identidade visual e para o compartilhamento, mas não deve ser a única fonte de informação.

A página precisa apresentar texto legível e informações que possam ser compreendidas sem ampliar uma imagem.

**Revise:**
- Imagem oficial e atualizada.
- Boa leitura em telas pequenas.
- Proporção adequada para a página e para a prévia social.
- Texto alternativo descritivo quando a imagem for informativa.
- Coerência entre a imagem, o nome e a data do evento.

Não reutilize uma arte antiga com data ou atrações desatualizadas.

## 9. Facilite a próxima ação no celular

A página deve deixar claro o que a pessoa pode fazer: consultar detalhes, reservar, comprar ou realizar uma inscrição — conforme a oferta realmente disponível.

**Revise no celular:**
- O título e a data aparecem sem esforço?
- O local é fácil de encontrar?
- O botão principal está visível e tem rótulo objetivo?
- O botão leva à ação correta?
- O visitante consegue voltar aos detalhes sem perder o contexto?
- Não existe rolagem horizontal ou texto cortado?

O CTA deve corresponder ao estado real do evento. Não apresente “Comprar ingresso” quando não existe uma oferta ativa.

## 10. Revise a página antes de compartilhar

Faça uma última conferência abrindo o link em uma janela privada e em um celular.

Confira se a página pública corresponde à arte divulgada, se os links funcionam e se os dados não mudaram.

Quando houver acesso ao código e à indexação, cada evento deve ter uma URL própria e dados estruturados coerentes com o conteúdo visível. O Google recomenda uma página dedicada a um único evento e exige que os dados descrevam com precisão nome, data e localização. A marcação estruturada ajuda os mecanismos a interpretar a página, mas não garante um resultado enriquecido.

## Checklist rápido para o produtor

- [ ] Nome oficial revisado.
- [ ] Data e horários confirmados.
- [ ] Local e endereço completos.
- [ ] Descrição clara da experiência.
- [ ] Atrações confirmadas e identificadas.
- [ ] Ingressos, valores e taxas revisados.
- [ ] Regras e condições acessíveis.
- [ ] Imagem atualizada e legível no celular.
- [ ] CTA correspondente à disponibilidade real.
- [ ] Link aberto e testado antes da divulgação.

## Perguntas frequentes

### O flyer sozinho é suficiente para divulgar um evento?
Não. Ele ajuda a chamar atenção, mas a página precisa apresentar as informações em texto, de forma organizada e acessível.

### Preciso colocar o endereço completo?
Para eventos presenciais, informe o local e o endereço com o nível de detalhe necessário para a pessoa chegar corretamente. O Google também recomenda endereço detalhado na marcação de eventos.

### Posso divulgar atrações que ainda estão em negociação?
Não apresente negociações como confirmações. Atualize a página quando a participação estiver oficialmente confirmada.

### A marcação Event garante destaque no Google?
Não. Os dados estruturados ajudam o Google a interpretar a página e podem tornar o conteúdo elegível a experiências específicas, mas a exibição não é garantida.

### Quando devo revisar a página?
Antes da primeira divulgação e sempre que houver mudança de data, local, atrações, ingressos, preços ou condições de participação.

## Sua próxima produção começa com informações claras

Uma página de evento bem organizada facilita a decisão de quem está interessado e reduz perguntas repetidas para a equipe de produção.

Conheça a Cutinapp para produtores e prepare a divulgação da sua próxima experiência.

**CTA proposto:** Cadastrar minha produção.

**Destino pretendido:** https://cutinapp.petertecnet.com.br/for-producers — publicar o link somente depois de runtime GO e validação mobile da landing.

---

# Kit social pronto para produção

## Carrossel — 8 telas

**Tela 1 — Capa**
Sua página de evento está pronta para receber visitantes?

**Tela 2**
1. Nome e proposta
O público precisa entender rapidamente qual é a experiência.

**Tela 3**
2. Data e local
Data, horário e endereço não podem ficar escondidos no flyer.

**Tela 4**
3. Programação e atrações
Mostre somente nomes e atividades confirmados.

**Tela 5**
4. Ingressos e valores
Explique opções, taxas e condições com transparência.

**Tela 6**
5. Regras de participação
Classificação, acessibilidade e orientações importantes.

**Tela 7**
6. Experiência no celular
Texto legível, informações organizadas e CTA fácil de encontrar.

**Tela 8 — CTA**
Antes de divulgar, revise sua página.
Salve este checklist para a próxima produção.

## Legenda

Um evento pode chamar atenção nas redes sociais, mas a página precisa responder às dúvidas que aparecem antes da decisão.

Data, local, atrações, ingressos, valores e regras precisam estar organizados. E tudo deve funcionar bem no celular.

Antes de compartilhar o próximo link, faça uma revisão completa da página.

Salve este checklist e envie para alguém que trabalha com produção de eventos.

**Cutinapp — descubra eventos, compre ingressos e viva experiências.**

## Stories — sequência de 3

**Story 1 — Enquete**
O que mais falta nas páginas de eventos que você encontra?

Opções:
- Data e local claros
- Informações sobre ingressos

**Story 2 — Checklist**
Uma boa página precisa responder:
- O que vai acontecer?
- Quando e onde?
- Quem participa?
- Quanto custa?
- Como participar?

**Story 3 — CTA**
Você trabalha com produção?
Revise sua próxima página antes de divulgar.
**Conheça a Cutinapp para produtores.**

Link para /for-producers somente após runtime GO.

## Reel — roteiro de 20 segundos

**0–3s:** mostrar uma página de evento genérica, sem dados reais ou marca de terceiros.
Texto: “Seu evento recebe cliques, mas a página responde às dúvidas?”

**3–8s:** cortes rápidos de títulos, data e local.
Locução: “Comece pelo básico: nome, data, horário e endereço.”

**8–13s:** destacar programação, atrações e ingressos.
Locução: “Depois, organize atrações confirmadas, valores e regras.”

**13–17s:** simulação de navegação em celular.
Locução: “Revise tudo no celular e deixe a próxima ação clara.”

**17–20s:** tela final com identidade oficial da Cutinapp.
Texto: “Sua próxima produção começa com uma boa página.”
CTA: “Conheça a Cutinapp para produtores.”

**Nota de produção:** usar identidade oficial e assets autorizados da Cutinapp; não simular telas ou funcionalidades como se fossem produção real.

## Distribuição proposta

1. Dia 1: carrossel no Instagram.
2. Dia 2: Stories com enquete e checklist.
3. Dia 3: Reel com demonstração editorial.
4. Reaproveitar o artigo em newsletter e links de apoio a produtores, após publicação do CMS.

**UTM sugerida para o carrossel:**
`utm_source=instagram&utm_medium=social&utm_campaign=aux03_event_page_checklist_202611&utm_content=carousel`

Não adicionar UTMs a links internos. A atribuição first-touch permanece no escopo da issue #637.

---

# SEO e publicação

## Estrutura sugerida
- H1 único: Como criar uma página de evento que ajuda o público a decidir
- H2: dez seções práticas, checklist e FAQ
- Title único, coerente com o H1.
- Description descritiva, sem promessas de vendas.
- Slug curto e estável.
- Canonical autorreferente na URL publicada.
- BlogPosting + BreadcrumbList para o artigo, após validação do CMS.
- Open Graph com imagem editorial autorizada.
- Links internos para páginas públicas de eventos e artistas somente quando URLs reais estiverem acessíveis.
- Link para a landing de produtores somente após runtime GO.

## Referência oficial
Google Search Central — Event structured data:
https://developers.google.com/search/docs/appearance/structured-data/event

Pontos aplicados:
- URL única por evento, com página dedicada a um evento.
- Nome, data e local precisos.
- Localização como Place com endereço detalhado.
- Datas e horários coerentes com o fuso.
- Offers somente quando houver oferta real.
- Rich results não são garantidos.

## Guardrail editorial
O conteúdo é um guia geral para produtores. Não declara que a Cutinapp já implementa todas as recomendações, não promete ranking, rich results ou aumento de vendas e não substitui orientação jurídica.

## Canal, CTA e métricas
**Canal:** Google Search → artigo → landing de produtores; Instagram carrossel/Reel/Stories após conexão e aprovação.

**CTA principal:** Cadastrar minha produção (somente após a landing correspondente ser validada e publicada).

**Métrica principal:** produtores que publicam o primeiro evento em até 7 dias após chegar à landing, por origem observável.

**Métricas intermediárias:**
- Impressões, cliques e CTR orgânicos do artigo.
- Sessões orgânicas na URL.
- Cliques artigo → landing.
- Salvamentos, compartilhamentos e visitas ao perfil no Instagram.
- Cliques no link da bio e cadastros originados da campanha.

**Baseline:** N/D.

## Próxima ação
1. W00 designar operador editorial autorizado e obter runtime GO.
2. Operador cadastrar o artigo como rascunho e validar URL, canonical, OG, BlogPosting, BreadcrumbList e links.
3. Responsável pela marca aprovar arte final.
4. Conta principal conectar Instagram ao Metricool.
5. Após publicação, AUX-03 verificar mobile, indexação, links e métricas.

## Limites desta execução
- Nenhum código de produto alterado.
- Nenhuma branch de produto criada.
- Nenhum post publicado ou agendado.
- Nenhum merge, build, deploy ou acesso à VPS.

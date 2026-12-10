# AUX-03 — páginas públicas de artistas: pacote editorial SEO
Data: 2026-12-10
Objetivo: transformar perfis públicos de artistas em pontos de descoberta orgânica e caminhos para eventos publicados, sem inventar biografia, agenda ou disponibilidade.

## Confirmado
- A issue Cutinapp #729 identifica tipos de artista distintos (solo, banda, duo, grupo, coletivo, orquestra) e exige representação correta no Schema.org do evento.
- A issue #730 identifica que os snapshots de eventos ainda não exibem atrações como links visíveis para perfis de artistas.
- As duas issues permanecem abertas. Isso não comprova que perfis específicos estejam publicados ou indexados.
- O gerador de snapshots está sob ownership de W09; este documento não transfere esse ownership.
- A coordenação compartilhada está desatualizada: CURRENT_STATE.md e PRIORITIES.md têm consolidação de 30/10; BLOCKERS.md não inclui a issue Cutinapp #643.

## Oportunidade
Fechar o caminho de descoberta Artigo/Google → Evento → Artista → outros eventos publicados do artista. A oportunidade depende de perfis públicos reais, slug válido e inventário público disponível.

## Entregável editorial
### Modelo de title
{Nome do artista} — perfil, atrações e eventos | Cutinapp

### Modelo de description
Conheça {Nome do artista} na Cutinapp. Consulte informações públicas do perfil e descubra eventos publicados com participação de {Nome do artista}.

### Estrutura recomendada
- H1: {Nome do artista}
- Identificação: {tipo de artista}, somente quando o dado estiver preenchido e validado.
- Apresentação: usar exclusivamente biografia/descrição fornecida e aprovada pelo próprio artista ou perfil autorizado. Se ausente, omitir o parágrafo; não gerar biografia automática.
- Eventos publicados: listar somente eventos públicos retornados pelo inventário vigente, com links canônicos.
- Próximo passo: “Ver evento” em cada evento publicado; não afirmar que há agenda futura se não houver eventos.
- Relações: links de evento para artista e artista para evento, sem criar URLs para slugs ausentes.

### Regras de indexação
- Perfil público completo e útil: canonical próprio e indexação somente após validar conteúdo real.
- Perfil sem nome válido, privado, removido ou sem conteúdo público suficiente: não gerar snapshot indexável; tratar conforme regras de privacidade e estado da aplicação.
- Não criar páginas de cidade, gênero ou categoria por inferência.
- JSON-LD deve refletir o tipo confirmado do artista; manter coerência com #729 e sem duplicar sua implementação.
- Open Graph deve usar imagem pública autorizada do perfil; fallback da marca quando ausente, sem imagem inventada.
- Não incluir datas, localizações, gêneros, números de seguidores ou popularidade sem fonte verificável.

## Canal e CTA
Canal: Google Search / links internos em páginas públicas de eventos.
CTA principal: “Ver eventos com {Nome do artista}” — exibir apenas quando houver eventos publicados relacionados.
CTA secundário: “Conhecer o evento” em cada card/link real.
Para produtores: não inserir CTA comercial genérico em perfis de artistas, salvo contexto editorial que justifique.

## Métricas
- Impressões, cliques e CTR por URL de artista no Search Console.
- Sessões orgânicas em perfis.
- Cliques Artista → Evento e Evento → Artista.
- Sessões que avançam para detalhes/intenção de compra, quando evento e instrumentação estiverem disponíveis.
Baseline: N/D. Reutilizar a atribuição existente #637; não criar tracking paralelo.

## Próxima ação
W09/W00: avaliar a sequência de links Evento ↔ Artista dentro do escopo existente de #730 e snapshots de artista; confirmar inventário público e ownership antes de qualquer alteração no gerador.
Conta principal: liberar runtime público para validação de HTML, canonical, OG e destinos reais.
AUX-03: revisar um perfil real após disponibilidade do runtime e inventário.

## Limitações
Nenhum artista ou evento específico foi citado porque não houve inventário público real disponível nesta execução. Nenhuma alteração de código, publicação, indexação ou deploy foi realizada.

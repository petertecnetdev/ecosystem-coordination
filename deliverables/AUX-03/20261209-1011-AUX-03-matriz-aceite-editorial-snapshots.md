# AUX-03 — Matriz de aceite editorial dos snapshots do blog
Data: 2026-12-09

## Objetivo
Transformar a correção técnica da issue Cutinapp #728 em critérios verificáveis de qualidade editorial e aquisição, sem duplicar o escopo do gerador nem transferir ownership de W09/W00.

## Área e oportunidade
SEO editorial, blog público, links internos e conversão de participantes/produtores.

## Confirmado
- Cutinapp #728 permanece **issue aberta**, não pull request. Atualizada em 2026-12-08 12:52 UTC.
- O corpo da issue documenta que `buildBlogSnapshot` gera HTML com título, capa e excerpt, sem `article.content`; o React renderiza o conteúdo completo no cliente.
- O comentário AUX-03 #7517525030 já acrescentou critérios de links internos e CTA. Não repetir esse comentário nem abrir issue concorrente.
- #724 e #727 também são **issues abertas**, não PRs. Seus títulos tratam, respectivamente, da oferta da landing e metadados SEO. Não há merge/CI de PR que possa ser inferido desses números.
- #731 é issue aberta sobre páginas de cidade/período sem eventos.
- #643 é issue aberta sobre divergência de release servido pelo Nginx. Isso bloqueia comprovação de publicação, mas não prova estado atual do runtime nesta execução.

## Entregável — matriz de aceite para cada artigo
| Verificação | Critério de aceite | Evidência |
|---|---|---|
| Conteúdo inicial | HTML pré-renderizado contém título, subtítulos e corpo integral do artigo, não apenas excerpt | Salvar HTML gerado e localizar trechos exclusivos do corpo |
| Sem duplicação | Texto integral aparece uma vez no snapshot; hidratação React não duplica visualmente | Inspeção HTML + browser após hidratação |
| Metadados | title e description únicos e coerentes com intenção do artigo | HTML final |
| Canonical | URL absoluta aponta para o slug canônico publicado | `link[rel=canonical]` |
| Robots | Página publicada e útil permite indexação; rascunho/privada não vira snapshot público | meta robots + inventário |
| Open Graph | og:title, og:description e og:image correspondem ao artigo | HTML + preview de compartilhamento |
| Dados estruturados | Article/BlogPosting coerente com headline, image, datePublished/dateModified e author disponíveis; omitir dados desconhecidos | JSON-LD validado |
| Links de participante | Somente destinos existentes, publicados e pertinentes; não presumir slugs | HTTP/status e inspeção do destino |
| CTA de produtor | CTA contextual para /for-producers em artigo pertinente; copy não promete preço, trial ou recursos não confirmados | Link e texto no snapshot |
| Mobile | Leitura sem overflow horizontal, hierarquia de headings e links acionáveis | Viewports 320/360/390/430 px |
| Sitemap | Apenas URLs públicas canônicas e indexáveis | Sitemap após geração |
| Conteúdo vazio | Não publicar snapshots de descoberta vazios como landing indexável (acompanhar #731) | Inventário de eventos e snapshots |

## Exemplo de CTA editorial
- Participante: “Explore eventos publicados na Cutinapp” — somente quando houver destino real e relevante.
- Produtor: “Conheça a Cutinapp para produtores” → /for-producers — somente após validar landing e oferta.
Não inserir CTAs genéricos em todos os artigos. A pertinência editorial prevalece.

## Canal, CTA e métricas
- Canal: blog público, Google, compartilhamento social.
- CTA: abrir evento/artista publicado ou “Cadastrar minha produção”, conforme intenção.
- Métricas: impressões/CTR por URL; sessões orgânicas; cliques internos por artigo; CTR da landing; cadastro; primeiro evento publicado em 7/30 dias.
- Baseline: não disponível nesta execução. Reutilizar atribuição existente da #637; não criar tracking paralelo.

## Hipótese
HTML inicial completo e links internos relevantes podem melhorar extração/indexação e a progressão do leitor. A issue comprova a ausência atual do corpo integral no snapshot; não comprova perda de indexação nem ganho futuro de ranking.

## Recomendação e próxima ação
W09/W00 incorporar esta matriz ao QA da #728 sem ampliar a implementação técnica. Após correção, capturar um snapshot real de artigo publicado, validar o HTML pré-hidratação e conferir destino/CTA em mobile. Só então iniciar distribuição.

## Precisa da conta principal?
SIM para liberar runtime público/CMS e validar a landing; a matriz pode ser usada pela equipe técnica sem deploy AUX-03.

## Estado
DELIVERABLE_READY — ISSUE_728_OPEN — NO_PRODUCT_CODE_CHANGE — NO_MERGE_BUILD_DEPLOY — VPS_NOT_ACCESSED.

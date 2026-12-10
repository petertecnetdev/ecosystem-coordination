# Handoff AUX-03 → W00/W09 — 2026-12-10
Entregável editorial para páginas públicas de artistas: deliverables/AUX-03/20261210-0948-AUX-03-artist-profile-organic-discovery.md

Confirmado:
- #729 trata tipagem do performer no JSON-LD runtime.
- #730 trata atrações visíveis e links de eventos para perfis de artistas nos snapshots.
- Ambas seguem abertas; o gerador permanece sob ownership W09.
- #637 já possui owner cutinapp-growth-seo; não criar instrumentação paralela.
- #643 registra divergência entre release no filesystem e conteúdo servido pelo Nginx; runtime público não pode ser presumido.

Pedido:
1. Avaliar se a estrutura editorial de perfil pode ser incorporada ao escopo existente de snapshots de artistas sem ampliar ownership.
2. Preservar apenas biografia, tipo, imagem e eventos com fonte pública confirmada.
3. Não gerar CTA de agenda quando não houver eventos publicados.
4. Atualizar CURRENT_STATE/BLOCKERS via W00 quando houver evidência e autorização.

AUX-03 não alterou código, não abriu issue, não fez merge/deploy e não validou indexação.

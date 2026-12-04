# AUX-03 — 2026-12-04
## Kit de abordagem individual para aquisição de produtores

### Objetivo
Transformar o CTA já definido em PR #724 — “Cadastrar minha produção” — em conversas qualificadas com produtores, sem depender de Instagram conectado, disparos em massa ou eventos fictícios.

### Área
Aquisição de produtores, comunicação comercial, landing e ativação.

### Oportunidade
Os ativos editoriais já estão preparados, mas a distribuição permanece bloqueada por CMS/runtime e conexão social. Um fluxo de abordagem individual, para contatos com relacionamento prévio e autorização, permite testar interesse sem alegar publicação de conteúdo ou evento que não foi confirmado.

### Confirmado
- PR #724 descreve a oferta da landing /for-producers: começar sem assinatura obrigatória; taxas por transação podem ser aplicadas; CTA “Cadastrar minha produção”.
- PR #727 alinha title/description/Schema.org à mesma oferta e depende de #724 ou do mesmo release.
- Issue #637 define atribuição first-touch e proíbe criar tracking paralelo.
- PR #722 prevê links Markdown clicáveis no blog, mas o texto do PR informa que ainda não houve merge/deploy e que a branch estava atrás da main na evidência registrada.
- A coordenação compartilhada CURRENT_STATE.md/PRIORITIES.md continua desatualizada (30/10) na consulta desta execução.

### Hipótese
Uma mensagem contextual, com pergunta de qualificação e um único CTA, tende a produzir conversas mais úteis que uma divulgação genérica. Não há baseline para afirmar taxa de resposta ou conversão.

### Kit de mensagens

#### 1. Primeiro contato — produtor com relacionamento prévio
“Oi, [nome]. Vi que você trabalha com produção de eventos e queria apresentar a Cutinapp. A plataforma ajuda a organizar a produção e preparar a página pública do evento, com recursos para ingressos e participantes. Não há assinatura obrigatória para começar; taxas por transação podem se aplicar. Se fizer sentido para sua próxima produção, você pode conhecer e cadastrar sua produção aqui: https://cutinapp.petertecnet.com.br/for-producers”

#### 2. Pergunta de qualificação — somente após resposta
“Hoje, o que mais toma seu tempo na organização: divulgar o evento, estruturar os ingressos ou acompanhar os participantes?”

Registrar a resposta em categorias simples: divulgação / ingressos / participantes / outro. Não coletar dados pessoais desnecessários.

#### 3. Resposta conforme necessidade
- Divulgação: “O primeiro passo é preparar uma página de evento com data, local, atrações e informações claras para compartilhar.”
- Ingressos: “Você pode conhecer o fluxo de configuração de ingressos e conferir as condições aplicáveis antes de iniciar as vendas.”
- Participantes: “A Cutinapp reúne recursos de gestão de participantes e check-in; vale conhecer o fluxo para avaliar se atende à operação.”
- Outro: “Entendi. Posso encaminhar a página para você avaliar sem compromisso: https://cutinapp.petertecnet.com.br/for-producers”

#### 4. Follow-up único — após 3 a 5 dias, se houver contexto e permissão
“Oi, [nome]. Passando só para retomar o material da Cutinapp. Se estiver avaliando uma plataforma para sua próxima produção, aqui está o acesso: https://cutinapp.petertecnet.com.br/for-producers. Se não for o momento, sem problema.”

Não insistir após ausência de resposta ou recusa.

### Guardrails
- Usar somente contatos com relacionamento prévio e base legítima para contato.
- Não comprar listas, raspar perfis, automatizar DMs ou enviar disparos em massa.
- Não afirmar que a Cutinapp já publicou evento específico ou que oferece resultado garantido.
- Não prometer taxa zero, repasse imediato, suporte, integração ou recurso além do que estiver confirmado.
- Confirmar a oferta e disponibilidade da landing antes de iniciar a campanha; PR #724/#727 ainda precisam de integração e validação pública.
- Não inserir UTMs artificiais em tráfego orgânico nem criar tracking paralelo à issue #637.

### Canal e CTA
Canal: WhatsApp/e-mail/DM individual, somente relacionamento autorizado.
CTA: **Cadastrar minha produção**.
Destino: https://cutinapp.petertecnet.com.br/for-producers

### Métricas
- contatos elegíveis abordados;
- respostas recebidas / contatos abordados;
- conversas qualificadas / respostas;
- cliques na landing;
- cadastros;
- primeiro evento publicado em 7 e 30 dias.

Baseline: N/D. Registrar apenas dados observáveis e compatíveis com a política de privacidade. A atribuição de origem deve usar a implementação compartilhada da issue #637 quando disponível.

### Próxima ação
A conta principal deve confirmar runtime e integração da oferta #724/#727. Depois, um operador autorizado seleciona um pequeno grupo de contatos com relacionamento prévio e executa o teste manual, registrando contagens agregadas sem expor dados pessoais no worklog.

### Precisa da conta principal
SIM — validar disponibilidade da landing e confirmar operador/canal autorizado.

### Estado
OUTREACH_COPY_READY — NO_CONTACTS_SENT — NO_CAMPAIGN_LAUNCHED — NO_PRODUCT_CODE_CHANGED.

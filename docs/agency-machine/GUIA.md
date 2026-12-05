# Agency Machine: análise e guia para montar a sua versão

> Pesquisa feita em 05/12/2026 a partir das páginas oficiais: checkout na Hubla, listagem na Hotmart e página da Turbo Black (turboblack.online). Não comprei o produto, então a estrutura interna (prompts e arquivos) é reconstruída a partir do que a página de vendas descreve.

---

## Parte 1: o que é o produto

### Ficha técnica

| Item | O que encontrei |
|---|---|
| Nome | AGENCY MACHINE |
| Autor/marca | Matheus Borges (Hotmart e Turbo Black) |
| Recebedor no checkout Hubla | João Paulo Serakides (o nome que aparece na cobrança) |
| Modelo de cobrança | **Assinatura anual com renovação automática** ("autoriza … a cobrar futuros pagamentos"). Pode ser cancelada a qualquer momento. |
| Preço | **US$ 68,61 por ano** quando acessado de fora do Brasil. O código da oferta indica cobrança anual em reais de cerca de **R$ 390,64**, coerente com o valor em dólar. Parcelável em até 12x, com juros pagos pelo comprador. Aceita Pix, cartão, Apple Pay e Google Pay. |
| Depois da compra | Redireciona para agencymachine.com.br/proximo-passo |
| Hotmart | Versão 1.1, 8 avaliações. Suporte por e-mail e WhatsApp. |
| Também vem como bônus | Dentro da Turbo Black, o pacote de cursos do autor, vendido como acesso vitalício |
| Promessa | "Você instala uma única tecnologia no seu Claude. E uma agência inteira nasce no seu computador." |

> Correção da pesquisa anterior: o valor de R$ 79,90 veio de um site que revende cursos (provavelmente pirata) e não é o preço oficial.

**14 ou 15 agentes?** São os dois números, e não se contradizem: 14 especialistas mais o Arquiteto, que é o estrategista, totalizam 15.

### Como funciona (segundo a página oficial)

1. **Você pede** do seu jeito, sem precisar saber qual agente chamar.
2. **O Arquiteto organiza:** faz no máximo 3 perguntas, monta o plano e distribui as partes.
3. **A equipe entrega:** os agentes executam, o Revisor confere e você aprova antes de qualquer coisa ir ao ar.
4. **Regra de segurança:** "A equipe só publica ou gasta depois da sua aprovação."

### A equipe completa

| Área | Agente | Função declarada |
|---|---|---|
| Comando | **Arquiteto** | Estrategista com quem você conversa. Planeja e delega. |
| Estratégia e dados | **Espião de Mercado** | Pesquisa público, concorrentes, funis e anúncios rodando |
| Estratégia e dados | **Oráculo** | Cruza números de tráfego, conteúdo e vendas e interpreta |
| Copy | **Copy de Oferta** | Promessa, oferta, VSL, página, anúncios e e-mails |
| Copy | **Copy de Conteúdo** | Pautas, roteiros de Reels, carrosséis e legendas |
| Copy | **Copy de Conversa** | Scripts de WhatsApp e Direct, do atendimento à recuperação de vendas |
| Criação | **Marca** | Identidade, tom de voz e visual |
| Criação | **Imagem** | Capas, thumbnails, logos, carrosséis e anúncios estáticos |
| Criação | **Vídeo** | Edita anúncios, Reels, VSLs e aulas a partir da sua gravação |
| Criação | **Página** | Páginas rápidas, no ar e com pixel instalado |
| Operação | **Gestor de Tráfego** | Opera campanhas de vendas, captação e distribuição |
| Operação | **Social Media** | Calendário, postagens e relatório de cada post |
| Operação | **Dev** | Automações, integrações, dashboards, checkout e funil |
| Qualidade | **Revisor** | Confere cada entrega antes de chegar a você |
| Qualidade | **Mestre de Skills** | Mantém as ferramentas da equipe atualizadas e funcionando |

### O que isso é por dentro, tecnicamente

"Instalar uma tecnologia no Claude" com um orquestrador e especialistas corresponde, quase certamente, a um **pacote de configuração do Claude Code / Claude Cowork**:

- um arquivo de instruções principal (o Arquiteto);
- 14 **subagentes**, cada um com seu prompt de sistema e suas ferramentas;
- **skills**, que são manuais de procedimento (frameworks de copy, checklists, roteiros);
- possivelmente **conectores (MCP)** para Meta Ads, Instagram etc.

Nada disso é exclusivo. São recursos nativos do Claude, que você pode configurar por conta própria. O valor do produto está na **qualidade dos prompts e dos procedimentos** e nas atualizações.

### Pontos de atenção antes de comprar

- **É assinatura, não compra única:** renova todo ano sozinha. Anote a data para cancelar, se for o caso.
- **O Claude é pago à parte:** subagentes, skills e conectores exigem plano pago (Pro ou Max). Com 15 agentes trabalhando, o limite de uso do Pro acaba rápido; uso pesado tende a pedir o Max.
- **Imagem e vídeo têm limites reais:** o Claude **não gera fotos nem edita vídeo nativamente**. Esses agentes precisam de ferramentas externas (veja abaixo). A página promete "edita anúncios, Reels, VSLs", então confira o que de fato é entregue.
- **Tráfego e postagem precisam de acesso às suas contas:** tokens da Meta, do Google Ads e do Instagram. Isso é configuração sua; o produto não dá esse acesso sozinho.
- **Promessas de faturamento:** a página da Turbo Black fala em "primeiros R$100 mil" e "R$100 milhões faturados". São alegações do vendedor, sem verificação independente.
- **Direito de arrependimento:** compra online tem 7 dias de arrependimento pelo CDC (art. 49).

---

## Parte 2: como montar a sua própria "Agency Machine"

### 2.1 Onde montar

| Opção | Serve para | Limitação |
|---|---|---|
| **Claude Code ou Claude Cowork (recomendado)** | Subagentes de verdade, skills, conectores, arquivos no computador, scripts (ffmpeg, Python) | Exige plano pago; tem uma curva de aprendizado inicial |
| Claude.ai com Projects | Um "Projeto" por agente com instruções e arquivos | Sem orquestração automática: você mesmo faz o papel de Arquiteto e copia as saídas entre projetos |

O resto do guia usa a opção recomendada.

### 2.2 Estrutura de pastas

```
minha-agencia/
├── CLAUDE.md                    ← o Arquiteto (instruções principais)
├── .claude/
│   ├── agents/                  ← os 14 especialistas
│   │   ├── espiao-de-mercado.md
│   │   ├── oraculo.md
│   │   ├── copy-oferta.md
│   │   ├── copy-conteudo.md
│   │   ├── copy-conversa.md
│   │   ├── marca.md
│   │   ├── imagem.md
│   │   ├── video.md
│   │   ├── pagina.md
│   │   ├── gestor-trafego.md
│   │   ├── social-media.md
│   │   ├── dev.md
│   │   ├── revisor.md
│   │   └── mestre-de-skills.md
│   └── skills/                  ← procedimentos reutilizáveis
│       ├── framework-oferta/SKILL.md
│       ├── roteiro-reels/SKILL.md
│       ├── checklist-revisao/SKILL.md
│       └── ...
├── negocio/                     ← A BASE DE TUDO: o contexto do seu negócio
│   ├── empresa.md               (quem você é, o que vende, preços, diferenciais)
│   ├── publico.md               (avatar, dores, desejos, objeções, linguagem)
│   ├── oferta.md                (produto, bônus, garantia, preço, prazos)
│   ├── provas.md                (depoimentos, números, cases, prints)
│   ├── marca.md                 (tom de voz, cores, fontes; preenchido pelo agente Marca)
│   └── proibido.md              (promessas que você NÃO pode fazer, palavras vetadas)
├── dados/                       ← exportações de Meta Ads, vendas, Instagram (CSV)
└── entregas/                    ← tudo o que a equipe produz, por data/projeto
    └── 2026-12-campanha-x/
```

> **O passo mais importante não é escrever agentes, é preencher a pasta `negocio/`.** A qualidade de tudo depende disso. É o que um produto pronto não tem como saber sobre você.

### 2.3 Modelo de arquivo de subagente

Todo agente em `.claude/agents/` segue este formato:

```markdown
---
name: copy-oferta
description: Escreve copy de venda (promessa, oferta, VSL, página, anúncios, e-mails). Use quando a tarefa for persuadir alguém a comprar ou se cadastrar.
tools: Read, Write, Glob, Grep, WebSearch
model: sonnet
---

Você é o Copy de Oferta da agência. [papel e personalidade]

## Antes de escrever
1. Leia negocio/empresa.md, publico.md, oferta.md, provas.md e proibido.md.
2. Se faltar informação essencial, devolva a lista do que falta. Não invente.

## Como trabalhar
[frameworks, passos, tamanho, formatos]

## Entrega
Salve em entregas/<projeto>/copy/ no formato [...]. Termine com
"PRONTO PARA REVISÃO" e a lista de premissas que você assumiu.

## Nunca
- prometer resultado financeiro garantido
- inventar depoimento, número ou prova
```

Dicas:
- O campo `description` é o que o Arquiteto lê para decidir quem chamar. Escreva **quando usar**, não só o que o agente é.
- `tools` limita o que o agente pode fazer. **Dê o mínimo necessário.** Um copywriter não precisa rodar comandos nem gastar dinheiro.
- `model`: use o modelo mais forte para o Arquiteto, o Revisor e a copy de oferta, e um mais leve para tarefas mecânicas.

---

## Parte 3: agente por agente

Para cada agente: **o que ele faz**, **o que você precisa preparar**, **ferramentas/acessos**, **o que entrega**, **regras** e **dificuldade**.

---

### 0. Arquiteto (o orquestrador)

**Onde vive:** no `CLAUDE.md` da raiz, porque é a sessão principal com quem você conversa.

**O que você precisa escrever:**
1. **Missão:** "Você é o estrategista-chefe da agência. Você não executa; você planeja, delega e integra."
2. **Mapa da equipe:** tabela com os 14 agentes e quando chamar cada um.
3. **Protocolo de atendimento:**
   - entender o pedido; se faltar algo, fazer **no máximo 3 perguntas** de uma vez;
   - montar um plano numerado (etapa → agente → entrega esperada) e mostrar a você;
   - delegar cada etapa ao subagente certo, em paralelo quando as etapas forem independentes (ex.: Copy e Imagem);
   - mandar tudo para o **Revisor** antes de apresentar;
   - apresentar o resultado consolidado.
4. **Portão de aprovação:** "Nada é publicado, enviado ou gera gasto sem eu (o dono) escrever APROVADO." Reforce isso também nas permissões do Claude Code (2.4).
5. **Fluxos prontos ("receitas"):** lançamento, campanha de captação, calendário do mês, recuperação de carrinho etc., com a ordem dos agentes.

**Ferramentas:** todas, porque ele precisa chamar os subagentes.
**Dificuldade:** média. É o arquivo que mais vale a pena refinar com o uso.

---

### 1. Espião de Mercado

**Faz:** pesquisa de público, concorrentes, funis e anúncios ativos.

**Você prepara:**
- `negocio/concorrentes.md` com 5 a 10 concorrentes (site, Instagram, página de vendas);
- as perguntas que quer responder (ex.: "que promessas os concorrentes usam?").

**Ferramentas/acessos:**
- `WebSearch` e `WebFetch` (nativos);
- **Biblioteca de Anúncios da Meta:** consulta pública pelo navegador; pela API exige token de desenvolvedor da Meta;
- opcional: navegador automatizado (Claude in Chrome ou Playwright) para páginas que só carregam com JavaScript.

**Entrega:** dossiê em `entregas/<projeto>/pesquisa.md` com promessas, ofertas, preços, ângulos de anúncio, objeções comuns e lacunas que você pode explorar. Sempre com links das fontes.

**Regras:** citar a fonte de cada afirmação; separar fato de interpretação; não acessar áreas logadas de terceiros.
**Dificuldade:** fácil.

---

### 2. Oráculo (análise de dados)

**Faz:** cruza tráfego, conteúdo e vendas e diz o que os números indicam.

**Você prepara:**
- exportações periódicas em `dados/`: Gerenciador de Anúncios (CSV), vendas da Hotmart/Hubla (CSV), Insights do Instagram;
- `dados/metas.md` com CPA aceitável, ROAS mínimo, ticket e margem.

**Ferramentas/acessos:**
- `Read` e `Bash` (Python/pandas para os cálculos). Exija que ele **calcule com código, não de cabeça**;
- em um nível avançado, conectores ou APIs: Meta Marketing API, Google Analytics e webhooks de vendas, para dados automáticos em vez de CSV.

**Entrega:** relatório com 3 a 5 conclusões, cada uma com o número que a sustenta e uma ação recomendada, além de gráficos.

**Regras:** nunca inventar dado ausente; informar o período e a fonte; distinguir correlação de causa.
**Dificuldade:** média (fácil com CSV, mais difícil com APIs).

---

### 3. Copy de Oferta

**Faz:** promessa, oferta, VSL, página de vendas, anúncios e sequências de e-mail.

**Você prepara (é aqui que a qualidade nasce):**
- `negocio/publico.md` com dores, desejos e objeções **nas palavras do cliente** (copie comentários, DMs e respostas de pesquisa);
- `negocio/oferta.md` e `negocio/provas.md`;
- `negocio/proibido.md` com promessas vetadas pelas políticas da Meta e do CDC;
- 3 a 5 copies que você considera excelentes, como referência de estilo.

**Skills recomendadas:** `framework-oferta` (estrutura da grande promessa, mecanismo, prova, oferta, garantia, escassez real e CTA), `roteiro-vsl`, `sequencia-emails`, `anuncio-meta` (variações de gancho).

**Ferramentas:** `Read`, `Write`, `WebSearch`. Nada que publique.

**Entrega:** textos em arquivos separados por peça, com **variações** (ex.: 5 ganchos de anúncio) e a premissa de cada uma.

**Regras:** nada de prova inventada; nada de promessa de ganho garantido; escassez só se for real.
**Dificuldade:** fácil de montar, difícil de deixar excelente. Exige iterar com exemplos.

---

### 4. Copy de Conteúdo

**Faz:** pautas, roteiros de Reels, carrosséis e legendas.

**Você prepara:**
- pilares de conteúdo (3 a 5 temas) e objetivo de cada um (atrair, nutrir, vender);
- seus 10 posts de melhor desempenho, como exemplo do que funciona com o seu público;
- seu jeito de falar: transcrições de vídeos seus ajudam muito.

**Skills:** `roteiro-reels` (gancho em 3 segundos, desenvolvimento, CTA, indicação de corte), `carrossel` (slide a slide), `banco-de-pautas`.

**Ferramentas:** `Read`, `Write`, `WebSearch` (tendências).

**Entrega:** calendário de pautas mais roteiros e legendas prontos, em formato que o Social Media consiga agendar.
**Dificuldade:** fácil.

---

### 5. Copy de Conversa

**Faz:** scripts de WhatsApp e Direct: atendimento, qualificação, objeções e recuperação de vendas.

**Você prepara:**
- conversas reais (anonimizadas) que viraram venda e que não viraram;
- perguntas frequentes com as respostas oficiais;
- política de preço, desconto, parcelamento e reembolso;
- o momento em que um humano deve assumir.

**Ferramentas/acessos:**
- básico: `Read` e `Write`, gerando os scripts para você ou sua equipe usarem;
- avançado: integração com o Instagram (o conector de Instagram que já existe nesta conta lê DMs e rascunha respostas) e WhatsApp Business API, por exemplo via n8n, montada pelo Dev.

**Entrega:** árvore de mensagens (situação → mensagem → próximas respostas possíveis) e sequências de recuperação (carrinho abandonado, boleto ou Pix não pago).

**Regras:** **nunca enviar mensagem automaticamente sem a sua aprovação**; respeitar opt-out; seguir as regras do WhatsApp contra spam.
**Dificuldade:** fácil (scripts) a difícil (automação real).

---

### 6. Marca

**Faz:** identidade, tom de voz e diretrizes visuais.

**Você prepara:** referências de marcas que admira, o que você **não** quer parecer, e logo ou cores existentes, se houver.

**Ferramentas:** `Read`, `Write`, `WebSearch`. Para o visual, o Claude gera **SVG/HTML** (logo vetorial simples, paleta, tipografia) e um "brand book" em página HTML.

**Limitação:** logos ilustrados ou fotográficos exigem um gerador de imagens externo ou um designer. O agente pode escrever o briefing e os prompts para essas ferramentas.

**Entrega:** `negocio/marca.md` (tom de voz com exemplos de "fala assim / não fala assim", paleta com códigos hex, fontes, regras de uso), que todos os outros agentes passam a ler.
**Dificuldade:** fácil a média.

---

### 7. Imagem

**Faz:** capas, thumbnails, logos, carrosséis e anúncios estáticos.

**Ponto crítico:** o Claude **não gera imagens fotográficas sozinho**. Há duas formas de resolver:

| Caminho | Como funciona | Bom para |
|---|---|---|
| **A. Design com código (sem custo extra)** | O agente monta a arte em HTML/CSS seguindo `marca.md` e exporta em PNG com um script (Playwright, já disponível no Claude Code) | Carrosséis de texto, anúncios tipográficos, capas com foto sua, thumbnails |
| **B. Gerador de imagens via API** | O agente escreve o prompt e chama uma API de geração de imagem (exige conta e chave dessa API) | Fotos, ilustrações, cenas |

**Você prepara:** fotos suas e do produto em `negocio/fotos/`, logo em PNG/SVG, fontes da marca e tamanhos padrão (1080×1350 feed, 1080×1920 stories/Reels, 1280×720 thumbnail).

**Skill recomendada:** `gerar-arte`, com templates HTML para cada formato e o script de exportação. Isso torna o resultado consistente.

**Entrega:** PNGs em `entregas/<projeto>/imagens/`, nos tamanhos certos.
**Dificuldade:** média. Vale montar 5 a 10 templates bons uma vez e reutilizar.

---

### 8. Vídeo

**Faz (segundo a promessa):** edita anúncios, Reels, VSLs e aulas a partir da sua gravação.

**Ponto crítico:** o Claude **não assiste nem edita vídeo como um editor humano**. O que dá para fazer por script:
- **transcrever** a gravação (Whisper, roda localmente);
- **cortar silêncios e erros** a partir da transcrição (ffmpeg, auto-editor);
- **legendar** automaticamente com arquivo SRT queimado no vídeo;
- **recortar para vertical** 9:16 e gerar versões de 15, 30 e 60 segundos;
- escolher os melhores trechos para Reels a partir do texto;
- inserir **vinheta, logo e trilha**;
- vídeos com animação de texto via código (Remotion ou HTML).

**Você prepara:** gravações em boa qualidade (áudio limpo é o mais importante), logo, trilha livre de direitos e um exemplo de edição que você gosta.

**Ferramentas:** `Bash` com **ffmpeg**, **Whisper** e, opcionalmente, auto-editor ou Remotion instalados no seu computador.

**Entrega:** MP4 cortado e legendado em versões por formato, mais um relatório dos cortes com minutagem, para você conferir.

**Limitações:** cortes criativos (ritmo, b-roll, zoom dinâmico) ficam abaixo de um editor humano. Para isso, o agente pode gerar o **roteiro de edição** para um editor executar.
**Dificuldade:** **alta**. É o agente mais técnico da equipe.

---

### 9. Página

**Faz:** monta páginas profissionais e rápidas, publica e instala o pixel.

**Você prepara:**
- a copy aprovada (do Copy de Oferta) e as imagens (do Imagem);
- uma conta de hospedagem: Vercel, Netlify ou Cloudflare Pages (há planos gratuitos) e seu domínio;
- o **ID do Pixel da Meta**, a tag do Google e o link do checkout (Hubla/Hotmart).

**Ferramentas:** `Read`, `Write`, `Bash` (para publicar pela linha de comando da hospedagem). Para publicar, o agente precisa de um token da hospedagem.

**Skill recomendada:** `pagina-vendas`, com template HTML base, seções padrão, checklist de velocidade (imagens leves, sem bibliotecas pesadas), mobile primeiro e eventos do pixel (PageView, ViewContent, InitiateCheckout).

**Entrega:** página no ar, link de prévia, print no celular e no desktop e confirmação de que o pixel dispara.

**Regras:** publicar primeiro em **ambiente de prévia**; produção só com APROVADO; incluir política de privacidade e termos.
**Dificuldade:** média.

---

### 10. Gestor de Tráfego

**Faz:** opera campanhas de vendas, captação e distribuição de conteúdo.

**Você prepara:**
- **acessos:** Business Manager da Meta, conta de anúncios, app de desenvolvedor com **token da Marketing API** (com permissão `ads_management`); se usar Google, a Google Ads API (pede aprovação de developer token);
- regras de verba: orçamento diário máximo, CPA alvo e quando pausar;
- públicos: listas de clientes, interesses e lookalikes.

**Ferramentas/acessos:** conector MCP de Meta Ads (se existir um confiável) ou scripts próprios com a API, montados pelo Dev.

**Modo seguro de começar (recomendado):** o agente **não mexe na conta**. Ele monta a estrutura (campanha → conjuntos → anúncios, públicos, orçamento, nomes) em uma planilha ou documento, e você sobe manualmente. Depois, lê os relatórios exportados e recomenda pausar, escalar ou trocar criativos.

**Modo avançado:** cria campanhas **pausadas** pela API. Você revisa e ativa.

**Regras (não negociáveis):**
- **nunca ativar campanha nem aumentar orçamento sem APROVADO;**
- teto de gasto escrito no prompt **e** configurado na própria conta de anúncios (limite de gastos da conta);
- registrar cada alteração em `entregas/trafego/log.md`.

**Dificuldade:** **alta**, pelos acessos à API e pelo risco financeiro.

---

### 11. Social Media

**Faz:** calendário, postagens e relatório de cada post.

**Você prepara:**
- conta do Instagram **profissional** ligada a uma Página do Facebook (exigência da API de publicação);
- token da Instagram Graph API (permissões de publicação e insights) **ou** uma ferramenta de agendamento (Meta Business Suite, mLabs etc.), na qual você agenda manualmente o que o agente preparou;
- frequência desejada e melhores horários.

**Ferramentas/acessos:** `Read` e `Write` para o calendário; o conector de Instagram desta conta ou a Graph API para publicar e ler métricas.

**Entrega:** calendário mensal (data, formato, pauta, arquivo, legenda, hashtags, status) e relatório por post (alcance, salvamentos, compartilhamentos, comentários, seguidores ganhos), que alimenta o Oráculo.

**Regras:** publicar somente itens marcados como aprovados no calendário.
**Dificuldade:** fácil (calendário) a média (publicação automática).

---

### 12. Dev

**Faz:** automações, integrações, dashboards, checkout e funil.

**Exemplos de tarefa:**
- webhook da Hubla/Hotmart → planilha ou CRM → mensagem de boas-vindas;
- carrinho abandonado → sequência de recuperação (com os textos do Copy de Conversa);
- dashboard (HTML ou Looker Studio) com vendas, gasto e CPA;
- scripts usados pelos outros agentes (exportar PNG, cortar vídeo, chamar APIs).

**Você prepara:** contas nas ferramentas de automação (n8n, que pode ser auto-hospedado, ou Make/Zapier), acessos de webhook das plataformas de venda e um lugar para guardar chaves com segurança (variáveis de ambiente, **nunca** dentro dos prompts).

**Ferramentas:** `Read`, `Write`, `Edit`, `Bash`, `WebFetch`.

**Regras:** testar em ambiente de teste; documentar cada automação em `docs/automacoes.md`; nunca expor chaves em arquivos versionados.
**Dificuldade:** média a alta, dependendo das integrações.

---

### 13. Revisor

**Faz:** confere cada entrega antes de chegar a você.

**Você prepara:** a skill `checklist-revisao`, com uma lista por tipo de entrega:
- **Copy:** bate com `oferta.md` (preço, bônus, garantia)? Tem promessa proibida? Erros de português? Está no tom de `marca.md`? CTA claro?
- **Anúncio:** respeita as políticas da Meta (sem "você" acusatório sobre características pessoais, sem antes e depois proibido, sem promessa de renda)?
- **Imagem:** tamanho certo? Texto legível no celular? Cores da marca?
- **Página:** links funcionam? Pixel instalado? Mobile ok? Política de privacidade?
- **Vídeo:** legenda sincronizada? Áudio ok? Duração certa?
- **Geral:** alguma afirmação sem fonte ou prova?

**Ferramentas:** **somente leitura** (`Read`, `Glob`, `Grep`, `WebFetch`). Ele aponta problemas, não reescreve, para que o erro volte ao agente responsável e a equipe aprenda.

**Entrega:** parecer APROVADO ou REPROVADO com a lista objetiva do que corrigir.

**Dica:** use um modelo forte aqui. É a sua última linha de defesa.
**Dificuldade:** fácil de montar e muito valioso.

---

### 14. Mestre de Skills

**Faz:** mantém as ferramentas da equipe atualizadas e funcionando.

**Na prática:**
- quando você corrige algo ("não use a palavra X", "carrossel tem que ter 7 slides"), ele **grava a regra** no agente ou skill certo, para que o erro não se repita;
- revisa periodicamente os prompts e skills, remove contradições e mantém versões;
- testa: roda uma tarefa padrão em cada agente e compara com o resultado esperado;
- cria novas skills quando um processo se repete.

**Você prepara:** use **Git** na pasta da agência (este repositório serve), para cada mudança de prompt ficar registrada e poder ser desfeita, e um `CHANGELOG.md`.

**Ferramentas:** `Read`, `Write`, `Edit`, `Glob`, `Grep`, `Bash` (git).

**Regras:** nunca altera um agente sem mostrar a diferença e receber APROVADO.
**Dificuldade:** fácil a média. É o que faz o sistema melhorar com o tempo.

---

## Parte 4: ordem de construção

Não monte os 15 de uma vez. Uma sequência que entrega valor rápido:

| Fase | O que montar | Resultado |
|---|---|---|
| **1. Fundação** (1–2 dias) | Pasta `negocio/` completa, mais Marca | Todo o resto passa a ter contexto |
| **2. Núcleo de texto** (2–3 dias) | Arquiteto, Copy de Oferta, Copy de Conteúdo, Revisor | Já produz campanhas e conteúdo revisado |
| **3. Inteligência** | Espião de Mercado, Oráculo | Decisões baseadas em pesquisa e dados |
| **4. Criação visual** | Imagem (caminho A), Página | Peças e páginas prontas |
| **5. Relacionamento** | Copy de Conversa, Social Media (sem publicação automática) | Atendimento e calendário |
| **6. Operação com acesso a contas** | Gestor de Tráfego (modo seguro), Dev | Integrações e automações |
| **7. Avançado** | Vídeo, publicação automática, tráfego via API | Equipe completa |
| **Sempre** | Mestre de Skills | Melhoria contínua |

### 2.4 Segurança (vale para tudo)

- **Permissões:** no Claude Code, configure para que comandos de publicação, envio ou gasto **sempre peçam a sua confirmação**.
- **Chaves e tokens:** em variáveis de ambiente ou no gerenciador de segredos, nunca dentro dos `.md`.
- **Tetos de gasto na própria plataforma** (Meta/Google), não só no prompt.
- **Dados de clientes:** anonimize conversas e planilhas usadas como exemplo (LGPD).

---

## Resumo: comprar ou montar?

| | Comprar o Agency Machine | Montar a sua versão |
|---|---|---|
| Custo | ~R$ 390/ano mais a assinatura do Claude | Só a assinatura do Claude (e APIs opcionais) |
| Tempo até usar | Imediato | 1–2 semanas para o núcleo, mais para o avançado |
| Qualidade inicial | Depende dos prompts do autor (não verificável sem comprar) | Depende de você iterar |
| Ajuste ao seu negócio | Genérico; você ainda precisa preencher o contexto | Feito sob medida desde o início |
| Atualizações | Incluídas enquanto pagar | Por sua conta (Mestre de Skills) |
| Imagem, vídeo e tráfego | Mesmos limites técnicos do Claude | Mesmos limites técnicos do Claude |

Se quiser testar o produto, use os 7 dias de arrependimento para avaliar se a qualidade justifica a assinatura, e lembre de cancelar a renovação automática se não for manter.

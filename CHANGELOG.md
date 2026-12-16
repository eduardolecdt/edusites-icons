# Changelog

Todas as mudanças relevantes deste projeto são documentadas aqui.
O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/)
e o projeto adere ao [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## [1.13.0] - 2026-12-16

### Adicionado
- **Conjunto `pagzero2` com 145 ícones `pz2-`** (identidade PagZero 2.0): ícones de traço
  (`stroke="currentColor"`, 1.75), cantos arredondados, para colorir com `color`. Cobre
  interface, navegação, finanças, vendas, área de membros, conteúdo e atendimento.
- `pz2-x-circulo` (erro) junto de `pz2-check-circulo`, `pz2-atencao` e `pz2-atualizar`
  para os alertas de status.

## [1.12.0] - 2026-10-18

### Corrigido
- **O navegador baixava o arquivo de 2,4 MB com todos os ícones.** O resolvedor testava
  `typeof import.meta.glob === 'function'` antes de usar o glob; o Vite troca a chamada
  `import.meta.glob(...)` pelo mapa dos ícones, mas não o `typeof`, então no navegador o teste dava
  sempre falso e o cliente caía no monolítico na primeira navegação interna. Agora a chamada é direta
  (fora do Vite ela lança e o fallback segue igual): o cliente baixa só o _chunk_ de cada ícone.
  Vale para todo projeto Vite/Nuxt, sem configurar nada.

### Adicionado
- **Módulo Nuxt `@edusites/icons/nuxt-module`.** Uma linha no `nuxt.config` registra `<SvgIcone>`
  no app (sem plugin próprio) e liga o plugin Vite abaixo. Opção `incluir` (via `edusitesIcons` no
  `nuxt.config` ou inline) para nomes montados em tempo de execução.
- **Plugin Vite `@edusites/icons/vite`.** No build, varre o código do projeto (vue, js, ts, json,
  md...) atrás de nomes de ícone entre aspas e deixa no bundle só esses; no bundle do navegador, tira o
  monolítico. Num site Nuxt com 3 ícones: de 1.661 arquivos em `_nuxt/` (maior com 2,8 MB) para 21
  (maior com 73 KB). O `dev` não muda.

## [1.11.0] - 2026-09-29

### Adicionado
- **Conjunto novo `encarafit` (prefixo `ef-`), com 145 ícones** da
  iconografia do app Encarafit: navegação e interface (49, incluindo
  `ef-menos`, `ef-pausa`, `ef-qr-code`, `ef-upload`, `ef-email`,
  `ef-arrastar`, `ef-ordenar` e `ef-desligar`), treino e
  equipamentos (26: `ef-halter`, `ef-anilha`, `ef-kettlebell`, `ef-drop-set`,
  `ef-esforco-rpe`...), corpo e músculos (12: `ef-peito`, `ef-biceps`,
  `ef-gluteos`...), voz e IA (8), saúde, hábitos e nutrição (16), personal e
  negócio (22) e social e marketing (12). Desenho de **traço**: grade 24×24,
  espessura 2.5, pontas e junções redondas, sem preenchimento (só os pontos
  pequenos são cheios), setas/check/alvo/halter a 45° e respiro diagonal no
  canto de círculos e caixas. Cada ícone com descrição visual no `meta.js`.
- **Suporte a ícones de traço no render.** Um ícone cuja tag raiz declara
  `stroke` sai com `fill="none"`, `stroke="currentColor"` e os atributos de
  traço do arquivo (`stroke-width`, `stroke-linecap`, `stroke-linejoin`); os
  `fill` internos são mantidos e a cor pedida vai para `color`, pintando linha
  e pontos juntos. Os ícones sólidos e em camadas renderizam exatamente como na
  1.10.0.

- **59 ícones de imóveis, obra e interface no conjunto `encarafit`**, desenhados
  no mesmo traço para o Trade Imobiliário (o conjunto passa a ter 204):
  imóveis (`ef-predio`, `ef-terreno`, `ef-loja`, `ef-planta-baixa`,
  `ef-placa-venda`, `ef-casa-dinheiro`, `ef-casa-estrela`, `ef-chave`), obra e
  serviços (`ef-capacete`, `ef-martelo`, `ef-serra`, `ef-escavadeira`,
  `ef-ferramenta`, `ef-caixa-ferramentas`, `ef-rolo-pintura`, `ef-esquadro`,
  `ef-torneira`, `ef-chuveiro`, `ef-tomada`, `ef-inseto`...), casa e móveis
  (`ef-sofa`, `ef-sofa-tres`, `ef-poltrona`, `ef-janela`, `ef-porta`,
  `ef-piso`, `ef-rodape`, `ef-telhado`...) e interface (`ef-calendario`,
  `ef-pasta`, `ef-kanban`, `ef-vis-cards`, `ef-vis-lista`, `ef-externo`,
  `ef-mais-opcoes`, `ef-opcoes`, `ef-imprimir`, `ef-imagem`, `ef-wifi`, `ef-livro`, `ef-justica`...).

### Corrigido
- README: contagem do conjunto `gestao-dev` (124) e descrição do desenho em
  camadas na tabela de conjuntos.

## [1.10.0] - 2026-09-26

### Adicionado
- **2 ícones novos no conjunto `edusites`:** `es-templates` (janela com
  cabeçalho e coluna lateral, com outra janela em L atrás) e `es-jogo-print`
  (quadro de imagem com um cursor invadindo o canto, para o Jogo do Print).
  Mesmo traço de 9px arredondado convertido em contorno do resto do `es-`.

## [1.9.1] - 2026-09-24

### Corrigido
- **Ícones em camadas (`gd-*`) perdiam o gradiente ao serem redesenhados no
  cliente de apps com SSR.** Na hidratação, o resolvedor reaproveita os SVGs
  que o servidor já escreveu na página, mas eles chegam com os ids trocados
  (`esi12-face`) e sem o marcador `__ID__`. Aí o `montar()` tratava o ícone
  como sólido e removia os `fill` internos, e ele ficava chapado em qualquer
  novo render (troca de lista, modal, `svgIcone()` para download). Agora o
  marcador é restaurado antes de o SVG entrar no cache.

## [1.9.0] - 2026-09-22

### Alterado
- **Conjunto `gestao-dev` redesenhado em camadas (estilo "vidro 3D").** Os 109
  ícones `gd-*` deixaram de ser traço e viraram objetos sólidos de uma cor só,
  com gradiente vertical de transparência, detalhes recortados por máscara e uma
  placa de base deslocada que dá espessura (referência: ícones do CleanMyMac).
  Continuam herdando a cor (`currentColor`), agora com o volume dado pela
  transparência. `viewBox` novo: `0 0 64 67`. As descrições no `meta.js`
  foram reescritas para o desenho novo.

### Adicionado
- **14 ícones novos no `gestao-dev`:** `gd-whatsapp`, `gd-aba`, `gd-arquivos`,
  `gd-caixa-selecao`, `gd-chave`, `gd-coluna`, `gd-estrela`, `gd-expandir`,
  `gd-menu-curto`, `gd-modelo`, `gd-modo`, `gd-porcentagem`,
  `gd-tabela-dados` e `gd-tag` — equivalentes em camadas de ícones do `base`.
- **Suporte a ícones em camadas no render.** Ícones com o marcador `__ID__`
  mantêm os `fill` internos (gradientes e máscara), recebem a cor também em
  `color` e ganham ids únicos a cada uso (dois ícones iguais na página não
  disputam o mesmo gradiente). Ícones sólidos comuns renderizam exatamente
  como antes.

## [1.8.0] - 2026-09-17

### Adicionado
- **Conjunto `pagzero` (122 ícones, prefixo `pz-`).** A família da plataforma
  PagZero, em estilo **preenchido (filled)** com cantos arredondados, numa
  moldura fixa de 100×100 — diferente dos `gd-*` e `es-*`, que são de traço
  convertido em contorno.

  Cobre o fluxo de pagamento de ponta a ponta: meios e operações financeiras
  (`pz-pix`, `pz-boleto`, `pz-cartao`, `pz-maquininha-cartao`, `pz-carteira`,
  `pz-dinheiro`, `pz-simbolo-real`, `pz-banco`, `pz-transferencias`,
  `pz-assinaturas`, `pz-porcentagem`), comércio e vendas (`pz-venda`,
  `pz-carrinho`, `pz-produtos`, `pz-caixa`, `pz-cupom`, `pz-tag`,
  `pz-ingresso`, `pz-presente`), relatórios (`pz-dashboard`, `pz-grafico`,
  `pz-grafico-crescimento`, `pz-grafico-declinio`, `pz-grafico-dinheiro`,
  `pz-grafico-medidor`, `pz-tabela-dados`, `pz-arquivo-pdf`,
  `pz-arquivo-excel`), pessoas (`pz-usuario`, `pz-clientes`, `pz-colaborador`,
  `pz-pessoas-grupo`, `pz-aperto-maos`), segurança (`pz-cadeado`,
  `pz-escudo-check`, `pz-escudo-alerta`, `pz-bloquear`, `pz-senha`) e a
  interface do painel (setas, `pz-lupa`, `pz-filtro`, `pz-sino`,
  `pz-engrenagem`, `pz-editar`, `pz-lixeira`, `pz-copiar`, `pz-detalhes`…).

  Como no `gestao-dev` e no `edusites`, o prefixo evita colisão com os nomes do
  `base`: `<SvgIcone nome="cartao" />` continua no desenho antigo e
  `<SvgIcone nome="pz-cartao" />` usa o novo.

  `pz-pix`, `pz-boleto` e `pz-whatsapp` são logotipos/símbolos de marca e vêm
  com `marca: true` nos metadados.

## [1.7.0] - 2026-09-14

### Adicionado
- **Conjunto `edusites` (107 ícones, prefixo `es-`).** A família da plataforma
  EduSites: traço de 9px com pontas e junções arredondadas, desenhado numa
  grade de 100×100 e convertido em contorno na exportação, como o `gestao-dev`.

  Cobre o que a plataforma usa de ponta a ponta: navegação (`es-inicio`,
  `es-workshops`, `es-ranking`, `es-ofensiva`, `es-mentoria`, `es-favoritos`,
  `es-quizzes`, `es-perfil`, `es-chat`), interface (`es-buscar`, `es-sino`,
  `es-ajustes`, setas, `es-cadeado`, `es-atencao`, `es-info`…), player de vídeo
  (`es-play`, `es-pause`, `es-avancar-10`, `es-voltar-10`, `es-som`, `es-mudo`,
  `es-legendas`, `es-pip`, `es-tela-cheia`, `es-velocidade`, `es-qualidade`),
  conteúdo (`es-livro`, `es-video`, `es-documento`, `es-anotacoes`,
  `es-transcricao`, `es-anexo`…) e gamificação (`es-foguete`, `es-medalha`,
  `es-coroa`, `es-xp`, `es-graficos`, `es-ingresso`).

  Como no `gestao-dev`, o prefixo evita colisão com os nomes do `base`:
  `<SvgIcone nome="check" />` continua no desenho antigo e
  `<SvgIcone nome="es-check" />` usa o novo.

## [1.6.2] - 2026-09-06

### Corrigido
- **Ícone sumia ao voltar para uma tela já visitada, em app com SSR.** Medido
  numa central de ajuda: a home abria com 8 ícones e 0 vazios; ao entrar num
  artigo e voltar, 7 dos 8 sumiam — e só um F5 recuperava. O mesmo mecanismo
  deixava sem ícone qualquer bloco que só monta após interação (um aviso dentro
  de `v-if`), enquanto o MESMO ícone aparecia normal noutro ponto da página.

  Eram duas causas somadas:

  1. `resolverBrutoSync` entrava no ramo do monolítico **no cliente**. Em app
     com SSR o `icones.js` é aliasado para um stub vazio no build do cliente
     (para não arrastar 2,4 MB de SVG ao bundle), e `{}` é *truthy*: o bloco
     rodava no navegador, fazia `{}[nome] || null` e seguia com `null`. Agora
     exige `ehServidor()`.

  2. Os dois resolvedores **cacheavam a falha**. Como ambos começam com
     `if (CACHE_BRUTO.has(nome)) return CACHE_BRUTO.get(nome)`, um `null`
     gravado era devolvido em toda tentativa seguinte: o ícone morria para o
     resto da sessão, e nem remontar o componente recuperava.

- **Ausência confirmada continua sendo cacheada.** A correção acima distingue
  *"este ícone não existe"* de *"não consegui carregar agora"* — a mesma
  separação que o Iconify faz entre `null` e `undefined`. Um nome que a lib
  realmente não tem é lembrado (não custa uma tentativa a cada render); uma
  falha de carregamento deixa o caminho aberto para a próxima chamada.

### Notas
- Sem breaking change: a API pública não muda.
- Quem já estava na 1.6.1 ganha a correção sem tocar em código de aplicação.
- Não é preciso manter listas de "ícones para precarregar" na aplicação: esse
  workaround existia justamente para contornar o cache envenenado.

## [1.6.1] - 2026-08-10

### Corrigido
- **Hidratação deixa de baixar o monolítico de 2,4 MB.** Em app com SSR, o
  servidor já resolvia os ícones e escrevia o `<svg>` inteiro no HTML, mas o
  cliente hidratava com o cache vazio e ia buscar tudo de novo — na prática
  puxando `icones.js` inteiro (763 KB comprimidos) para desenhar ícones que já
  estavam na tela. Agora o resolvedor recupera do próprio DOM o que o SSR
  renderizou (`semearDoDom`), então o cache nasce quente e o primeiro paint não
  custa nenhuma requisição de ícone.
- `<SvgIcone>` passou a emitir `data-icone="<nome>"` no wrapper. É esse atributo
  que permite a recuperação acima, e de quebra mostra no inspetor qual ícone é
  qual.

### Notas
- Sem breaking change: a API pública (`svgIcone`, `svgIconeAsync`, `precarregar`,
  `semear`) não mudou. Quem não usa SSR segue pelo caminho de sempre.
- Ícone que só aparece depois (modal, aba trocada) continua carregando sob
  demanda pelo chunk individual, como antes.

## [1.6.0] - 2026-08-06

### Adicionado
- **Conjunto `gestao-dev`** — 109 ícones de UI desenhados sob a mesma grade
  (viewBox `0 0 100 100`, área útil 16–84, traço já convertido em contorno),
  todos com o prefixo `gd-`: `gd-check`, `gd-lixeira`, `gd-calendario`… O prefixo
  existe porque 95 desses nomes já pertenciam ao conjunto `base`; com ele os
  desenhos antigos continuam valendo e nenhum projeto muda de visual ao atualizar.
- **API de conjuntos** — um conjunto é a família de origem do ícone: ícones do
  mesmo conjunto foram desenhados juntos, sob as mesmas regras, e combinam entre
  si na mesma tela. Enquanto `categoria` responde "sobre o que é?", `conjunto`
  responde "com quais outros ele combina?".
  - `conjuntoDoIcone(nome)` — o conjunto do ícone (`'base'` por padrão)
  - `listarConjuntos()` — `['base', 'gestao-dev']`
  - `iconesPorConjunto()` — os nomes agrupados por conjunto
  - `mesmoConjunto(...nomes)` — `true` se todos combinam visualmente
  - `CONJUNTO_PADRAO` — `'base'`, o conjunto dos ícones anteriores a este campo
- A busca passa a considerar o conjunto: `buscarIcones('gestao-dev')` traz a
  família inteira.

### Alterado
- **1197 ícones** no total (antes: 1088).
- Os ícones `gd-*` têm o `viewBox` recortado no desenho real, e não no frame
  100×100 que o Figma exporta. Aquele frame trazia ~30% de padding transparente
  embutido — e em quantidade desigual (`gd-x` ocupava 48 de 100, `gd-pix` 76),
  então dois ícones do mesmo `font-size` saíam com pesos visuais diferentes.
  Agora o eixo maior encosta nas bordas: **1,39× maior em média**, até 2× no
  `gd-x`. O desenho não mudou — o viewBox é um quadrado centrado no bounding
  box, então a proporção é preservada e ícones estreitos (`gd-menos`,
  `gd-pausa`) não esticam.

## [1.5.1] - 2026-07-01

### Corrigido
- **SSR**: o componente `<SvgIcone>` renderizava um espaço vazio no HTML do
  servidor (o SVG só aparecia após a hidratação), prejudicando SEO e causando um
  breve _flash_. Agora o ícone é resolvido de forma síncrona no SSR e já sai no
  HTML inicial, sem perder o _tree-shaking_ no cliente.

## [1.5.0] - 2026-07-01

### Adicionado
- **1088 ícones** no total (antes: 570). Novos: 40 setas e gráficos, 194 ícones
  gerais (clima, comida, esporte, saúde, natureza, dev, móveis, emojis, e-commerce),
  e 166 logos de marcas (bancos, big techs, cartões, delivery e as marcas mais
  valiosas do mundo). Veja **Marcas e trademark** no README.
- **Tree-shaking / carregamento sob demanda**: cada ícone virou um módulo
  individual (`src/icones/<nome>.js`). Apps agora baixam **apenas os ícones que
  usam**, em vez da biblioteca inteira. No SSR os ícones são resolvidos de forma
  síncrona e entram no HTML.
- Função `svgIconeAsync()` — versão assíncrona de `svgIcone()`, recomendada em
  ambientes com bundler (resolve o ícone sob demanda).
- Funções de versão: `versaoDoIcone()`, `iconesPorVersao()`, `listarVersoes()`.
- `precarregar(nomes)` — pré-carrega ícones (warm-up do cache).
- Campo `versao` em cada ícone (metadados) — indica em que versão o ícone entrou.
- **Descrições visuais para IA** em todos os 1088 ícones: cada ícone tem uma
  descrição detalhada do desenho (forma, contorno/preenchido, elementos, o que
  representa), pensada para que agentes de IA escolham o ícone certo. Alimenta a
  busca (`buscarIcones('telhado')` acha todas as casas).

### Corrigido
- Ícones que usavam `stroke` com cor fixa ou fundo semi-transparente (`proibido`,
  `check-circulo`, `coracao-circulo`, `usuario-circulo`, `arroba`, entre outros)
  foram refeitos como silhuetas 100% sólidas, herdando a cor corretamente.
- `LICENSE` reescrita no texto MIT oficial (reconhecida pelo GitHub).

### Compatibilidade
- `svgIcone()` síncrono continua funcionando (resolve via SSR). Nenhuma mudança
  na forma de importar ou usar `<SvgIcone>`. Atualização segura.

## [1.3.0] - 2026

### Adicionado
- Logos de tecnologias (categoria Tecnologias).

## [1.2.0] - 2026

### Corrigido
- Plugin Nuxt.
### Adicionado
- Herança de cor e tamanho (`currentColor` / `1em`).

## [1.1.0] - 2026

### Adicionado
- Ícones `github` e `npm` (categoria Tecnologias).

## [1.0.0] - 2026

### Adicionado
- Versão inicial da biblioteca `@edusites/icons`.

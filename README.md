<p align="center"><img src="docs/img/banner.svg" alt="Eneven Agenda: estudo de caso da landing page" width="100%"></p>

# Eneven Agenda: estudo de caso da landing page

> **Este repositório é uma apresentação, não o código.** Aqui estão o problema, as decisões técnicas, os números que medi e prints de um fluxo. O código que roda em produção está em um **repositório privado** (`eneven-agenda-landing`), e é ele que está no ar. Não publiquei o código porque o histórico dele tem dados pessoais; preferi escrever com calma o que ele faz e por quê.

A página no ar: **https://agendamento.eneven.com.br**

Projeto e implementação: **Ricardo Santos** ([@RicardovSantos](https://github.com/RicardovSantos)).

## Em 30 segundos

O **Eneven Agenda** é um sistema de agendamento online para negócios que trabalham com hora marcada: salões, estética, clínicas, manicure, sobrancelha, barbearia e estúdios de piercing. O dono monta uma página própria, a cliente agenda sozinha e o sistema manda o lembrete no WhatsApp.

Esta landing page tem um trabalho só: **fazer um dono de salão entender, em poucos segundos no celular, qual dor o produto resolve, e começar um teste grátis de 30 dias** (sem cartão). Tudo nela foi decidido em função disso: texto, peso da página, acessibilidade e medição do funil.

## As dores que identifiquei

Quatro situações que se repetem no dia de quem atende cliente e também administra a própria agenda. A página abre com elas, nas palavras de quem vive isso:

| Dor | Como aparece no dia a dia | O que o produto faz |
|---|---|---|
| **"Tem horário amanhã?"** | O profissional para a coloração, tira a luva e responde mensagem. Dez vezes por dia. | Página pública de agendamento no link da bio do Instagram, WhatsApp e Google. A cliente vê só horários livres de verdade, já descontando duração e intervalo. |
| **A cliente confirma e não aparece** | O horário fica vazio e ninguém mais pôde marcar nele. | Lembrete automático no WhatsApp na véspera, com botões Confirmar, Remarcar e Cancelar. O de 2 horas antes existe nos planos maiores. |
| **Caderno, print e memória** | Remarcar por mensagem e torcer para não colocar duas pessoas no mesmo horário. | Agenda única (dia, mês, por profissional), com confirmar, remarcar, atendido, falta e bloqueio de horário. |
| **Lembrar uma por uma** | À noite, depois do expediente, mandando mensagem para a agenda de amanhã. | O lembrete sai sozinho. Cada tipo de mensagem tem um interruptor, e o dono escolhe o que enviar. |

Depois da dor, a página mostra o caminho em três passos (montar a página, colocar o link onde as clientes já estão, deixar o sistema lembrar) e os indicadores que o dono passa a ver: faturamento do mês, ticket médio, previsão de 30 dias e taxa de faltas.

## A solução em prints

O fluxo do ponto de vista de quem usa, com um estabelecimento de exemplo ("Studio Aurora") e dados inventados:

![Fluxo do produto: cliente escolhe o serviço, dono vê a agenda, lembretes automáticos e indicadores do mês](docs/img/fluxo-produto.webp)

No computador, a agenda do dono fica assim:

![Agenda do dia no computador, com calendário do mês e lista de agendamentos](docs/img/produto-desktop-agenda.webp)

## A landing, por dentro: decisões técnicas

### 1. Site estático, com uma fonte única de verdade

A página é um site **estático feito com Astro** (TypeScript, sem framework de interface no navegador). Todo o conteúdo editável (dores, passos, recursos, planos, preços, FAQ) vive em **um arquivo de dados tipado**, e dele saem quatro coisas no build:

- o HTML da página;
- os **dados estruturados** (JSON-LD: `Organization`, `WebSite`, `SoftwareApplication` com os três planos como `Offer`, e `FAQPage`);
- o `llms.txt`, um resumo em texto pensado para assistentes de IA;
- o `sitemap.xml`.

Por que isso importa: o preço que a pessoa lê, o preço que o buscador lê e o que o assistente de IA resume **não têm como divergir**, porque nascem do mesmo dado. Mudar um plano é editar um lugar. Foi uma decisão que tomei depois de pensar no custo de manter texto, SEO e preço sincronizados à mão.

![Do dado único à página no ar](docs/img/fluxo-build.svg)

### 2. Performance, com número medido

Para um público que chega pelo celular, vindo de anúncio ou do Instagram, cada kilobyte conta. Decisões:

- **Texto do hero visível desde a primeira pintura** (foco no LCP). A animação de entrada usa só `transform` em CSS e nunca esconde o texto principal esperando JavaScript. Dois commits da história do projeto tratam exatamente disso: texto do hero e celular visíveis desde o primeiro quadro.
- **Imagens em AVIF e WebP** geradas no build (`astro:assets` + `sharp`), com vários tamanhos por imagem. Um print de 323 kB virou 56 kB em AVIF.
- **Fontes variáveis hospedadas no próprio site** (Outfit e Figtree), sem pedir nada ao Google Fonts. Isso corta uma conexão externa e evita enviar o IP do visitante a um terceiro.
- **Animação com a API nativa do navegador** (`motion/mini`, que usa Web Animations), e não com uma biblioteca de animação completa.
- **Nada de framework de UI no cliente**: um único script de interação (cerca de 8 kB em gzip) mais um módulo compartilhado de cerca de 3 kB.

O que medi na página inicial, em um build local (Astro 7.4.2), carregada no Chromium, **primeira visita, cache vazio**:

| | Celular (390 px, 2x) | Computador (1440 px) |
|---|---|---|
| Requisições | 10 | 12 |
| HTML (gzip) | 12,7 kB | 12,7 kB |
| CSS (gzip) | 8,0 kB | 8,0 kB |
| **JavaScript (gzip)** | **11,1 kB** | **11,1 kB** |
| Fontes | 52,4 kB | 52,4 kB |
| Imagens (AVIF/WebP) | 82,1 kB | 71,5 kB |
| **Total transferido** | **cerca de 166 kB** | **cerca de 156 kB** |

Como medi, para não enganar ninguém: servidor estático local, sem rede real; HTML, CSS e JS contados com `gzip -9`, fontes e imagens pelo tamanho do arquivo; fiz a medição com o rastreador do Meta bloqueado (ele é carregado de fora e não entra na conta, veja o item 6). **Não rodei Lighthouse nem medi LCP em rede real**, então não afirmo nota nem tempo. Os números acima são de peso, que é o que dá para afirmar com segurança.

### 3. Funciona sem JavaScript e respeita quem prefere menos movimento

Verifiquei em navegador, com JavaScript desligado e também com `prefers-reduced-motion: reduce`: os 9 títulos de seção ficam visíveis e os 11 links de cadastro continuam presentes. A animação é um acréscimo (classe adicionada por JavaScript, com plano B por temporizador), nunca um requisito para ler a página.

### 4. Acessibilidade onde há interação

Os recursos do produto aparecem em **abas**, implementadas conforme o padrão WAI-ARIA (`role="tab"`, `aria-selected`): setas navegam entre as abas, `Home` e `End` vão para a primeira e a última. Testei com teclado: da primeira aba, `→` vai para a seguinte e `End` vai para a última. O idioma do documento é `pt-BR`.

### 5. SEO e legibilidade para máquinas

- Marcação estruturada gerada do dado único (item 1).
- `robots.txt` que libera de propósito buscadores e assistentes de IA, e `llms.txt` com o resumo do produto e dos planos.
- As duas variações visuais da página (`/v2` e `/premium`) têm `noindex`, para não competir com a principal nem duplicar conteúdo.

### 6. Medição do funil: o que está feito e o que eu mudaria

Todo link de cadastro leva **UTM por botão** (`utm_source`, `utm_medium`, `utm_campaign` e um `utm_content` que diz de qual botão veio o clique). Assim dá para saber se quem converte vem do topo, do preço ou do fim da página. Cada clique em cadastro também dispara um evento `Lead` no pixel da Meta, para otimizar anúncios.

O pixel segue um modelo **de exclusão (opt-out)**: ele carrega por padrão, há um aviso de cookies com "Entendi" e "Recusar", e quem recusa tem o consentimento revogado e os cookies `_fbp` e `_fbc` removidos. **O passo seguinte que eu daria é inverter para opt-in** (só carregar depois do aceite), que é o desenho mais conservador para a LGPD. Deixo isso explícito porque é uma melhoria pendente, não um problema escondido.

### 7. Entrega

- **Contêiner em duas etapas**: build em `node:24-alpine`, imagem final em `nginx:1.27-alpine`, com `HEALTHCHECK`. A imagem final não leva Node, nem código-fonte, nem dependências: só os arquivos estáticos.
- **nginx** com gzip, cache de um ano e `immutable` para os arquivos com hash em `/_astro/` (nome muda quando o conteúdo muda), cache de uma semana para ícones e `must-revalidate` no HTML.
- **Cabeçalhos de segurança**: `X-Content-Type-Options`, `Referrer-Policy`, `X-Frame-Options`, `Permissions-Policy` e HSTS. Um detalhe do nginx que importa: um `add_header` dentro de um `location` anula os do nível superior, então os cabeçalhos são repetidos onde precisam valer.
- **Deploy automático** a cada push na `main`.
- **Dependências mínimas**: quatro pacotes de produção (Astro, `motion` e as duas fontes), todos com versão fixa, e `sharp` só no build.

### 8. Três direções visuais no mesmo build

Além da página principal, o projeto tem uma versão escura com efeitos (`/v2`) e uma versão enxuta (`/premium`), para comparar direções de design sem montar três projetos. As duas ficam fora do índice dos buscadores.

## A landing em prints

Fluxo no celular, da abertura à decisão de compra:

![Landing no celular: abertura, dor, como funciona, WhatsApp e preços](docs/img/landing-mobile.webp)

Abertura no computador:

![Abertura da landing no computador](docs/img/landing-desktop-hero.webp)

## O que já verifiquei e o que a página apenas promete

A landing fala também do produto por trás. Separo o que **conferi** do que **a página afirma e eu não testei neste estudo**:

**Conferi (medi ou testei em navegador):** o peso e as requisições da página inicial; o funcionamento sem JavaScript e com movimento reduzido; a navegação por teclado nas abas; a presença do `noindex` nas variações; os cabeçalhos e o cache descritos no `nginx.conf`.

**A página afirma, e o código da landing não permite verificar:** isolamento de dados entre estabelecimentos, trava no banco contra horário duplo, backup diário fora do servidor, controle de acesso por papel (o profissional vê a própria agenda e não o faturamento) e termos de LGPD. Essas são características do **aplicativo**, que é um projeto separado; não as testei aqui e por isso não as apresento como comprovadas neste repositório.

## Limites e o que eu faria depois

1. **Opt-in no pixel**, como descrito no item 6.
2. **Sem CI nem teste automatizado na landing.** Hoje a qualidade da página depende de build e conferência manual. Eu adicionaria um orçamento de peso (falhar o build se o JavaScript passar de um limite) e um teste de acessibilidade automatizado.
3. **Sem medição em rede real.** Os números são de peso. Faltam Lighthouse e dados de campo (Core Web Vitals reais).
4. **Uma imagem sem texto alternativo** na verificação que fiz (de 12 imagens na página inicial); a conferir se é decorativa.
5. **Três variações de página** aumentam a superfície de manutenção; se uma não for escolhida, o certo é remover.

## Stack em resumo

Astro 7 · TypeScript · CSS próprio (sem framework de CSS) · `motion/mini` (Web Animations) · `sharp` (AVIF/WebP) · fontes variáveis locais · Docker multi-stage · nginx 1.27.

## Sobre os dados e as imagens

As telas do produto mostram um estabelecimento fictício, o "Studio Aurora", com clientes e valores inventados. Os endereços, telefones e e-mails de contato do projeto real **não** estão neste repositório, e alguns campos de exemplo foram cobertos nas imagens.

## Licença e uso

Textos e imagens deste repositório: © Ricardo Santos, todos os direitos reservados. A marca Eneven e as telas do produto não podem ser reutilizadas sem autorização. Você pode citar e compartilhar o link deste estudo de caso.

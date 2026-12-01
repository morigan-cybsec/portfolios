# lunefrois.osmio.tech

![Crachá holográfico da Lune Frois sobre o fundo em dither](img/cracha.webp)

Site de portfólio da **Lune Frois**, diretora de arte, designer e fotógrafa. Mostra direção de arte, branding, motion, social media, fotografia, edição de vídeo, embalagem e ilustração.

A estética junta três coisas:
- **Windows 95**;
- **dither em pontos**;
- **a identidade visual dela**: estrela-assinatura, arabescos, azul `#5f87c2`, títulos desenhados à mão e fontes serifadas.

No ar em **https://lunefrois.osmio.tech**. A Lune publica tudo sozinha, por um painel com login.

## Telas

| | |
|---|---|
| ![Abertura: "Portfolio" sobre o fundo em dither](img/abertura.webp) | ![Work: coleções em mini-janelas do Windows 95](img/work.webp) |
| ![Galeria circular de cases](img/galeria.webp) | ![About: janela de carregamento no estilo Win95](img/about.webp) |

1. **Abertura:**
   - "Portfolio" em Aquiline, com a assinatura dela e um carregamento no estilo Win95.
   - O fundo é um shader de dither em WebGL que reage ao mouse e ao toque.
2. **Crachá:**
   - Cartão de identificação holográfico que se inclina com o mouse ou o dedo e vira no clique.
   - No verso, "What I do".
   - Os cantos da tela têm arabescos desenhados em pontos.
3. **Work:**
   - Cada coleção é uma mini-janela do Windows 95 (`design.bmp - Imaging`).
   - A imagem fica em dither de 4 tons e revela as cores perto do cursor. No celular, revela quando a janela para no meio da tela.
   - No clique, o dither se espalha e abre uma galeria circular de cases.
   - Dentro do case, o fundo muda de cor suavemente conforme a prancheta.
4. **Photography:** parede de fotos em colunas que deslizam. Cada foto aparece uma vez.
5. **About:** depois de um carregamento Win95, uma borboleta em dither clica em "Open" e abre uma cascata de janelas.
6. **Contact:** estrelas que viram ícones de contato. O clique no e-mail copia o endereço.
7. **Navegação:**
   - Botões Menu e Back no estilo Win95.
   - O menu é uma árvore do Windows Explorer que acompanha a tela aberta.
   - Os nomes dos arquivos vêm do que a Lune escreve no painel.
8. **Celular:** layouts próprios. Os títulos deitam na horizontal e o arraste no crachá inclina o cartão em vez de rolar a página.

## Como navegar

- **Rolar** passa pelas partes em ordem: abertura → crachá → Work → About → Contact.
- **Crachá:** mexer o mouse (ou arrastar o dedo) inclina o cartão; **click me** vira e mostra o "What I do".
- **Work:** passar o cursor numa janela revela as cores da imagem; o clique abre a coleção numa galeria circular, e o clique num card abre o case.
- **Photography:** a parede de fotos desliza sozinha; o clique amplia a foto.
- **Menu**, no canto de cima à direita, abre a árvore do Windows Explorer com todas as coleções, cases e partes do site.
- **‹ Back**, no canto de cima à esquerda, volta um nível.
- **Contact:** clique na estrela do e-mail para copiar o endereço; Instagram e LinkedIn abrem o perfil dela.
- **Readme**, no fim da página, abre um terminal com os créditos do site.
- **Celular:** os mesmos caminhos, com toque. Na Work, a janela revela as cores quando fica parada no meio da tela.

## Como é feito

**Front:** um único `index.html` (~740 KB) com CSS, JavaScript puro e fontes WOFF2 dentro. Não usa framework nem tem etapa de build no servidor. O conteúdo vem de um `projects.json`, lido no carregamento.

**Efeitos:**
- **Shader de dither (WebGL):**
  - ruído Perlin fbm, matriz Bayer 8×8 e 4 tons;
  - rastro do mouse, onda no clique e entrada animada;
  - revelação radial com borda ruidosa, usada na transição para as coleções.
- **`EstrelaDither` (canvas 2D):**
  - transforma qualquer imagem num véu de pontos recortado por uma máscara (estrela, janela, título ou arabesco);
  - os pontos "queimam" perto do ponteiro e revelam a imagem real;
  - a mesma classe desenha os títulos, os cantos e as estrelas.
- **Holo Card:**
  - o shader do [React Bits](https://reactbits.dev) rodando em WebGL2 puro, sem React;
  - a física de mola da inclinação, da luz e do giro foi reescrita à mão.
- **Galeria circular** (inspirada no CircularGallery do React Bits) e **parede de fotos** com distribuição por coluna, sem repetir foto.
- **Movimento reduzido:** opção configurável. A preferência do sistema operacional congelava o WebGL inteiro.

**Painel de conteúdo:**
- **Prévia ao vivo:** o site roda num iframe e recebe as edições antes de publicar.
- **O que dá para editar:**
  - coleções, com estrela de capa e enquadramento;
  - cases, com capa e cores;
  - pranchetas, com o nome que aparece no menu e as cores de cada uma;
  - as artes de título.
- **Imagens:** largura e altura são medidas ao salvar, para nada pular enquanto a página carrega.
- **Proteções:**
  - avisa o que ainda não foi publicado;
  - pergunta antes de fechar a aba;
  - não grava por cima de uma versão mais nova publicada por outra aba.

**Servidor:**
- VPS com nginx na frente e HTTPS.
- O painel roda como serviço systemd, num usuário sem shell e sem sudo.
- O nginx só lê a pasta pública.

## Deploy

Cada mudança é um instalador numerado (`instalar_s0032.py` … `instalar_s0040.py`): um script Python com os arquivos embutidos e conferidos por md5. Todo instalador segue a mesma ordem:

1. confere o ponto de partida (sudo e site no ar);
2. guarda cópia de tudo que vai trocar;
3. aplica a mudança;
4. confere de fora, como um visitante: páginas, imagens, `projects.json` e o painel;
5. faz o commit no git do site, só se a conferência passou. Se algo falhar, desfaz sozinho.

Rodar de novo não faz nada, e `desfazer` recoloca tudo como estava.

Antes de cada entrega, tudo é testado:
- num servidor simulado, com o painel real e login de teste;
- num Chromium headless (Playwright + SwiftShader para o WebGL), no PC e no celular (390 px).

## Problemas resolvidos

- **Fotos "sumidas":**
  - **Causa:** o painel gravava o arquivo no envio, mas a prancheta só passava a existir depois de publicar.
  - **Diagnóstico:** um instalador cruzou `public/img` com o `projects.json` e achou 10 fotos órfãs.
  - **Correção:** o painel ganhou o aviso "não publicado" e a proteção contra a aba velha que grava por cima.
- **Parede de fotos repetindo:** cada coluna começava 3 fotos adiante da anterior. A distribuição foi refeita por coluna, e agora todas as fotos aparecem.
- **Cor de fundo piscando:** uma prancheta sem cor própria voltava o fundo para a cor do case. Agora a cor continua da prancheta anterior.
- **Imagens pulando ao carregar:** largura e altura vão para o JSON, e a página usa `aspect-ratio` com fade-in.
- **Arte vinda de mockups:**
  - recortes por canal alfa, máscaras e composição para separar o crachá, o clipe e as estrelas;
  - as letras de "Work" foram extraídas de um mock de baixa resolução.

## Linha do tempo

| Instalador | O que fez |
|---|---|
| s0025–s0031 | Correções do site antigo: ícone, prévia de link e ajustes |
| s0032 | Site novo publicado em `/novo/`, ao lado do antigo, e campos novos no painel |
| s0034 | Prévia do painel com o site novo e editor de enquadramento da capa |
| s0035 | Parede de fotos com todas as fotos e variante com dither em tudo, arabescos e Work em janelas |
| s0036 | Fotos órfãs de volta e aviso de "não publicado" no painel |
| s0037 | A variante com dither vira a página principal |
| s0039 | Ícone novo na aba e na miniatura do WhatsApp |
| s0040 | Versões de teste saem do ar e o site novo é o padrão |

## Stack

JavaScript · WebGL / WebGL2 (GLSL) · Canvas 2D · HTML · CSS · Python · nginx · systemd · Linux · certbot · Playwright · Git

## Créditos

- **Arte, logos, arabescos, títulos e fotos:** © Lune Frois. Imagens usadas aqui com autorização.
- **React Bits** ([reactbits.dev](https://reactbits.dev), MIT + Commons Clause): Dither (base do shader), Holo Card (shader portado) e CircularGallery (referência).
- **Fontes:** Aquifer (domínio público) e Aquiline Two.
- **Código:** Morigan Ventrici, com o Claude (Anthropic) como par de desenvolvimento.

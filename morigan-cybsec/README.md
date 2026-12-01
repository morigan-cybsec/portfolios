# morigan-cybsec.osmio.tech

![Red Team: caveira 3D passada pelo filtro de caracteres, ao lado do resumo do time](img/red-team.webp)

Portfólio pessoal de Morigan Ventrici: segurança cibernética, desenvolvimento e IA. O site é um monitor de tubo antigo com canais (Cyber Security e Code em terminal Linux, Cloud e IA num Windows 95), e cada canal mostra os projetos, CTFs, ferramentas e certificados ligados ao que aparece na tela.

No ar em **https://morigan-cybsec.osmio.tech**.

## Telas

| | |
|---|---|
| ![Monitor de tubo com o nome e o corvo em ASCII](img/monitor.webp) | ![Terminal das ferramentas de segurança](img/ferramentas.webp) |
| ![Code: explorador de skills com os projetos de cada uma](img/code.webp) | ![Terminal de projetos em carrossel](img/projetos.webp) |

No celular:

<p>
  <img src="img/celular-monitor.webp" width="30%" alt="Abertura no celular">
  <img src="img/celular-red-team.webp" width="30%" alt="Red Team no celular">
  <img src="img/celular-projetos.webp" width="30%" alt="Projetos no celular">
</p>

## Como navegar

O site é uma tela de monitor antigo. Você pode só rolar a página, do começo ao fim, ou pular direto para a parte que interessa.

**No computador**

1. **Rolar** passa de uma parte para a próxima: abertura → Cyber Security (Red, Purple e Blue Team) → ferramentas → desafios → Code → projetos, CTFs, certificados e about.
2. **`[ menu ]`**, no canto de baixo à esquerda, abre a lista de todas as partes. Um clique leva direto para qualquer uma.
3. **Rodapé:** nas ferramentas, no Code e no terminal final aparecem os botões **anterior / próxima** e o atalho **"ir para projetos e certificados"**, para quem quer ir direto ao resultado.
4. **Terminal final:** o **avanço rápido**, à esquerda (01 projetos … 05 saída), troca de parte sem rolar. Os projetos ficam em carrossel (‹ ›).
5. **Página de um projeto, CTF ou certificado:** abre por **"abrir projeto completo"** e fecha com **voltar** ou **Esc**. Ela mostra cada habilidade usada, como foi usada e em que outros projetos aparece.
6. **Windows 95 (Cloud, IA, projetos e certificados):** fica "bloqueado" no menu. Abrir roda uma invasão encenada e depois libera as áreas de trabalho, com explorador de arquivos e o cartão 3D dos certificados.
7. **Tema:** no terminal final, o botão **tema** troca as cores do terminal.

**No celular**

- A navegação é por botões, não por rolagem longa: **"seguir: <próxima parte>"** leva adiante.
- No Code, no Windows e no terminal final, **☰ seções** abre uma gaveta com a lista.
- Nas ferramentas, a lista abre o detalhe, e voltar retorna à lista.

**Links diretos**

- `#p/<id>` abre um projeto ou CTF. Exemplos: [`#p/algory`](https://morigan-cybsec.osmio.tech/#p/algory) e [`#p/lune`](https://morigan-cybsec.osmio.tech/#p/lune).
- `#c/<id>` abre um certificado.

**Easter egg:** o gan, o bichinho vermelho que aparece pelo site, guarda tokens, e dá para tirar alguns dele. No final, o README conta quantos você pegou, e a reação dele muda conforme o número.

## O que tem no site

| Canal | O que mostra |
|---|---|
| Cyber Security | Red, Purple e Blue Team, com modelo 3D de cada time (caveira, cadeado, corvo); terminal das 16 ferramentas de segurança, com o ano da grade da FIAP em que cada uma entra e onde foi usada; desafios (write-ups dos CTFs, sem flags) |
| Code | Terminal em formato de explorador de arquivos: linguagens, front, back e testes, cada skill com os projetos em que entrou |
| Windows (Cloud, IA, Projetos e certificados) | Áreas de trabalho de um Windows 95 refeito: infraestrutura, agentes de IA, todos os projetos e os certificados com o cartão 3D |
| Projetos, CTFs e certificados | Terminal com carrossel de projetos, write-ups dos CTFs, certificados e README |

Links diretos: `#p/<projeto>` abre a página de um projeto ou CTF (ex.: `#p/algory`, `#p/ctf6`) e `#c/<certificado>` abre um certificado.

## Como é feito

- **Front:** React com componentes do ReactBits e three.js. Os modelos 3D são desenhados numa única tela WebGL e passam por um filtro de caracteres; o efeito de tubo (linhas, chiado, vinheta) é CSS.
- **Build:** esbuild gera um `index.html` único (1,4 MB, 0,4 MB comprimido). Os modelos 3D ficam em arquivos `.glb` separados, baixados só quando a tela deles chega perto.
- **Conteúdo:** fica num repositório privado, um arquivo por item (projetos, CTFs, skills, ferramentas, certificados). Um montador valida as ligações (skill → projeto, ferramenta → CTF, certificado → projeto) e gera o `conteudo.js` que o site lê.
- **Painel de admin:** em subdomínio próprio, com senha (PBKDF2, bloqueio após 5 tentativas, cookie HttpOnly/Secure/SameSite=Strict). Busca o conteúdo do GitHub, mostra o que mudou, aceita ou recusa itens e publica.
- **Servidor:** VPS com nginx na frente e HTTPS (certbot), com HSTS, Content-Security-Policy, Permissions-Policy e COOP. O site roda num container nginx sem root, com o sistema de arquivos só de leitura e sem capacidades. Atualizações saem por instaladores numerados (`sm0001`…), que conferem o md5, guardam cópia, trocam o arquivo, testam o site como visitante e desfazem sozinhos se algo falhar.

## Celular

O site funciona no celular com navegação própria: listas que abrem o detalhe, gavetas laterais no Code e no Windows, botões de "seguir" com o nome da próxima parte e alvos de toque de 44 px ou mais. A experiência completa, com rolagem e 3D, é a do computador.

## Acessibilidade

Foco visível no teclado, contraste AA no texto pequeno, sem bloqueio de zoom e, com "reduzir movimento" ligado no sistema, as entradas animadas são puladas e os efeitos em loop param.

## Stack

React · React Bits · Three.js · WebGL · JavaScript · HTML · CSS · esbuild · Python · nginx · Docker · Linux · certbot · Playwright · Git

## Contato

- GitHub: [morigan-cybsec](https://github.com/morigan-cybsec)
- LinkedIn: [morigan-ventrici](https://www.linkedin.com/in/morigan-ventrici)

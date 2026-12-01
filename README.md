# Portfólios

Sites de portfólio que eu projetei, construí e mantenho no ar. Os dois rodam na minha VPS, com nginx na frente, HTTPS e um painel de conteúdo próprio.

Este repositório guarda a documentação e os prints de cada site. O código não é público, porque são sites no ar.

| | Para quem | Estética | No ar |
|---|---|---|---|
| **[morigan-cybsec](morigan-cybsec/)** | Meu portfólio de cibersegurança, desenvolvimento e IA | Monitor de tubo, terminal Linux, ASCII e um Windows 95 | [morigan-cybsec.osmio.tech](https://morigan-cybsec.osmio.tech) |
| **[lune-frois](lune-frois/)** | Lune Frois, diretora de arte, designer e fotógrafa | Windows 95, dither em pontos e a identidade visual dela | [lunefrois.osmio.tech](https://lunefrois.osmio.tech) |

<p>
  <a href="morigan-cybsec/"><img src="morigan-cybsec/img/red-team.webp" width="49%" alt="Portfólio morigan-cybsec: tela do Red Team"></a>
  <a href="lune-frois/"><img src="lune-frois/img/cracha.webp" width="49%" alt="Portfólio Lune Frois: crachá holográfico"></a>
</p>

## Como navegar

Cada pasta tem um guia de navegação do site:
- [morigan-cybsec → Como navegar](morigan-cybsec/README.md#como-navegar): rolagem, menu, atalhos do rodapé, Windows 95, celular e links diretos;
- [lune-frois → Como navegar](lune-frois/README.md#como-navegar): crachá, janelas da Work, galeria, menu em árvore e contato.

## O que os dois têm em comum

- **Um HTML só**, com o CSS, o JavaScript e as fontes dentro. O conteúdo fica num arquivo separado, que o painel publica.
- **Painel de conteúdo** em Python. Quem é dono do site publica sem mexer em código.
- **Deploy por instalador numerado.** Cada mudança é um script Python que:
  1. confere se o servidor está como esperado;
  2. guarda uma cópia do que vai trocar;
  3. aplica a mudança;
  4. confere o site como um visitante;
  5. desfaz sozinho se algo falhar.
- **Teste antes de subir**, num navegador headless (Playwright), no computador e no celular.
- **Feito com o Claude** (Anthropic) como par de desenvolvimento, da ideia ao deploy.

## Contato

[LinkedIn](https://www.linkedin.com/in/morigan-ventrici/) · [GitHub](https://github.com/morigan-cybsec)

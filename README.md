# Controle de estoque

![Tela do projeto](docs/screenshot.svg)

Sistema web de cadastro e controle de estoque, de José Idelfonso Xavier Firmino — motorista de ônibus em transição para tecnologia. Permite cadastrar produtos, acompanhar quantidades e registrar saídas por venda, com os dados guardados no Cloud Firestore.

## Demonstração

**[Abrir a demonstração](https://josefirmino6637-bit.github.io/Controle-de-estoque/)** — publicada via GitHub Pages. A tela inicial pede login de operador (Firebase Authentication); as credenciais de acesso não são públicas.

## Tecnologias

HTML5 · CSS3 · JavaScript (módulos) · Firebase Authentication · Cloud Firestore

Arquivos do projeto: `index.html` (página e estilos) e `config.js` (configuração do Firebase usada pela página).

## Funcionalidades

- Login e logout de operador com Firebase Authentication.
- Cadastro de produtos com nome, categoria, custo, preço de venda e quantidade.
- Listagem dos produtos cadastrados.
- Totais de custo e de venda calculados a partir do estoque.
- Botão de venda que reduz 1 unidade do produto no Firestore.

## Como abrir

O projeto usa um projeto Firebase próprio: a configuração fica em `config.js` e o login precisa estar habilitado no Firebase Authentication. Com isso em mãos, sirva a pasta com um servidor local (por exemplo, a extensão Live Server do VS Code) ou publique a página como site estático e acesse pelo navegador. Não há etapa de build.

> Não compartilhe credenciais reais neste repositório; use apenas a configuração pública do seu projeto Firebase.

## Autor

José Idelfonso Xavier Firmino — motorista de ônibus em transição para tecnologia.

- Portfólio: https://josefirmino6637-bit.github.io/meu-primeiro-projeto-web/
- LinkedIn: https://www.linkedin.com/in/jose-firmino-157981337

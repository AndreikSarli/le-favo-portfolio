# Le Favo — Gestão e Catálogo Digital

Dois produtos autorais concebidos a partir da rotina de uma confeitaria real.

[Catálogo publicado](#le-favo-catálogo-digital) · [Gestão em desenvolvimento](#le-favo-gestão)

## Le Favo Catálogo Digital

![Le Favo Catálogo](https://raw.githubusercontent.com/AndreikSarli/AndreikSarli/ed50ec19b29a53960c877c678f9497d5f2cb2d41/assets/Le-Favo-Catalogo-v3.png)

*Da descoberta dos sabores à realização do pedido.*

Aplicação comercial publicada, voltada à experiência de compra dos clientes da confeitaria. Desenvolvida com HTML, CSS e JavaScript, hospedada no Cloudflare Pages. A disponibilidade pode ser controlada pela Gestão por meio de API; as aplicações têm implantações separadas.

**[Acessar catálogo](https://le-favo-catalogo.pages.dev/) · [Instalar aplicativo PWA](https://le-favo-catalogo.pages.dev/instalar)**

- Interface responsiva com prioridade para dispositivos móveis.
- Cardápio digital, categorias, sugestões e campanhas sazonais.
- Detalhes dos produtos, disponibilidade e carrinho.
- Finalização de pedidos via WhatsApp.
- Instalação como aplicativo PWA.

## Galeria — Le Favo Catálogo Digital

### Experiência mobile em destaque

<p><img src="le-favo-catalogo.pages.dev_%28iPhone%2016%29.png" width="300" alt="Catálogo no iPhone 16"> <img src="le-favo-catalogo.pages.dev_%28iPhone%2016%29%20%281%29.png" width="300" alt="Experiência mobile do catálogo"></p>

<details>
<summary>Galeria completa do catálogo</summary>

### Desktop

<img src="desktop-carrinho.png" alt="desktop carrinho" width="800">
<img src="desktop-catalogo.png" alt="desktop catalogo" width="800">
<img src="desktop-home.png" alt="desktop home" width="800">
<img src="desktop-produto-opcoes.png" alt="desktop produto opcoes" width="800">
<img src="desktop-produto.png" alt="desktop produto" width="800">

### Mobile

<img src="mobile-agendamento.png" alt="mobile agendamento" width="240">
<img src="mobile-cardapio-natal.png" alt="mobile cardapio natal" width="240">
<img src="mobile-carrinho.png" alt="mobile carrinho" width="240">
<img src="mobile-cuidados-transporte.png" alt="mobile cuidados transporte" width="240">
<img src="mobile-destaques.png" alt="mobile destaques" width="240">
<img src="mobile-entrega.png" alt="mobile entrega" width="240">
<img src="mobile-feedback-adicao.png" alt="mobile feedback adicao" width="240">
<img src="mobile-filtros.png" alt="mobile filtros" width="240">
<img src="mobile-informacoes-loja.png" alt="mobile informacoes loja" width="240">
<img src="mobile-instalacao-pwa.png" alt="mobile instalacao pwa" width="240">
<img src="mobile-pagamento.png" alt="mobile pagamento" width="240">
<img src="mobile-produto-opcoes.png" alt="mobile produto opcoes" width="240">
<img src="mobile-produto.png" alt="mobile produto" width="240">

</details>

## Le Favo Gestão

![Le Favo Gestão](https://raw.githubusercontent.com/AndreikSarli/AndreikSarli/ed50ec19b29a53960c877c678f9497d5f2cb2d41/assets/Le-Favo-Gestao-v6.png)

*Gestão que acompanha a rotina de quem transforma ingredientes em negócios.*

Uma aplicação de gestão para apoiar a rotina de uma confeitaria, reunindo compras, estoque, receitas, vendas e acompanhamento financeiro em uma experiência adaptada a computador e celular.

Criei a Le Favo Gestão a partir das necessidades da confeitaria da minha esposa. Queria reunir em um só lugar o que comprar, o que preparar, os produtos disponíveis e os resultados das movimentações. Neste portfólio apresento o sistema com documentação e imagens de dados fictícios. O código-fonte é privado.

![Home no desktop, tema Claro](imagens/home-desktop-claro.png)

## Concepção e desenvolvimento

Defini as funcionalidades e os fluxos a partir da rotina da confeitaria. Trabalhei na prototipação, nas decisões de interface e no direcionamento técnico. Fui refinando as telas conforme testava a experiência no desktop e no celular.

## Le Favo Gestão — funcionalidades

- **Home operacional** com faturamento, meta, ranking, próximos compromissos, alertas de estoque, mural e disponibilidade do catálogo.
- **Compras** com lançamentos, itens agrupados, valores estimados e pagos, filtros e detalhes.
- **Receitas e produtos** com composição, rendimento, custos e apoio à precificação.
- **Estoque e produção** para consultar insumos e produtos, acompanhar saldos e lotes e registrar movimentos.
- **Financeiro** com vendas, despesas e relatórios, além de agenda e histórico de alterações.
- **Favi**, mascote e assistente contextual com ferramentas como timer, calculadora, busca e orientações sobre a área em uso.

## Tecnologias

Angular com componentes standalone, TypeScript, HTML e CSS no frontend. Cloudflare Workers e Durable Objects no backend, Better Auth e login Google para acesso, e Google Sheets como parte do armazenamento dos dados comerciais. A aplicação também possui recursos de PWA e service worker.

## Telas

| Desktop Claro | Mobile Chocolate |
| --- | --- |
| ![Home desktop](imagens/home-desktop-claro.png) | ![Home mobile](imagens/home-mobile-chocolate.png) |

| Compras | Receitas |
| --- | --- |
| ![Compras desktop](imagens/compras-desktop-claro.png) | ![Receitas mobile](imagens/receitas-mobile-claro.png) |

O diretório [imagens](imagens/) também traz as duas telas nos dois temas e as capturas do catálogo dentro da Gestão. Veja [arquitetura, decisões e limites](docs/ARQUITETURA.md).

## Favi — assistente interativo

O Favi combina animações, orientações contextuais e ferramentas de apoio à operação. As demonstrações abaixo foram gravadas na aplicação real, com dados fictícios, em navegador automatizado.

| Demonstração | Evidência |
| --- | --- |
| Movimentação e arraste no desktop | [Vídeo WebM](demonstracoes/desktop-arrastar.webm) |
| Dicas contextuais em Compras | [Vídeo WebM](demonstracoes/desktop-dicas-compras.webm) |
| Acesso a Meu dia no mobile | [Vídeo WebM](demonstracoes/mobile-meu-dia.webm) |

[Contexto e limites das gravações](demonstracoes/README.md). Nesta versão, o Favi funciona com orientações contextuais e ferramentas de apoio, sem IA autônoma.

## Qualidade e privacidade

O projeto usa testes automatizados com dados fictícios e validação visual com Playwright. A aplicação controla acesso no servidor e registra operações de escrita. Os exemplos desta vitrine não contêm credenciais nem dados comerciais reais.

Na revisão usada para as capturas, passaram 650 testes automatizados (113 da interface e 537 do servidor). A verificação do pacote conferiu os hashes de 294 recursos. Esses resultados são da validação local com dados fictícios.


## Estado e autoria

Catálogo publicado; Gestão em desenvolvimento. Andreik Costa dos Santos El Sarli — concepção e desenvolvimento. Os códigos-fonte permanecem privados.

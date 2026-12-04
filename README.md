# Le Favo Gestão

**Angular · TypeScript · PWA · Cloudflare | Produto comercial em evolução**

Uma aplicação de gestão para apoiar a rotina de uma confeitaria, reunindo compras, estoque, receitas, vendas e acompanhamento financeiro em uma experiência adaptada a computador e celular.

A Le Favo nasceu da necessidade de enxergar a operação em um só lugar: o que comprar, o que preparar, quais produtos estão disponíveis e como as movimentações afetam os resultados. Este repositório apresenta o projeto por meio de documentação e imagens com dados fictícios. O código da aplicação é privado.

![Home no desktop, tema Claro](imagens/home-desktop-claro.png)

## Minha participação

Sou responsável pela idealização do produto e por orientar sua evolução a partir das necessidades da confeitaria. Participei da definição dos fluxos, da prototipação, das decisões de interface e do direcionamento técnico. Revisei as telas em desktop e mobile, acompanhei testes e indiquei correções e refinamentos.

O desenvolvimento foi realizado com assistência de IA. Trabalhei de forma iterativa, descrevendo problemas, avaliando alternativas, validando resultados e ajustando o direcionamento. As tecnologias apresentadas abaixo descrevem a solução construída e os assuntos com os quais tive contato no projeto.

## O que o sistema oferece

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

[Contexto e limites das gravações](demonstracoes/README.md). O Favi apresentado aqui é um assistente contextual; não se afirma que possua inteligência artificial autônoma.

## Qualidade e privacidade

O projeto usa testes automatizados com dados fictícios e validação visual com Playwright. A aplicação controla acesso no servidor e registra operações de escrita. Os exemplos desta vitrine não contêm credenciais nem dados comerciais reais.

Na validação local relatada para a revisão das capturas, passaram 650 testes (113 da interface e 537 do servidor), e o teste do pacote verificou hashes de 294 recursos. Não se trata de nova execução ou auditoria de segurança nesta vitrine.

## Estado e autoria

A aplicação continua em desenvolvimento. Algumas telas e formulários ainda passam por refinamento. Esta vitrine não distribui a implementação original nem representa uma licença de software livre. O projeto permanece privado.

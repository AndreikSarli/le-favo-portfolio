# Arquitetura e decisões

## Organização

A interface Angular standalone apresenta as telas e encaminha ações para o servidor. Um Worker Cloudflare atende a aplicação e as rotas protegidas. Better Auth integra o login Google. A camada de negócio conversa com Google Sheets e um Durable Object com SQLite coordena gravações e guarda dados como compromissos, metas e recados.

O diagrama de responsabilidades descrito aqui corresponde à base integrada. O código e as configurações privadas não fazem parte deste portfólio.

## Desafios e soluções

- **Adaptação por dispositivo:** a Home usa composições próprias no desktop e no celular. Navegação, calendário e área de toque mudam conforme o espaço disponível.
- **Consistência visual:** Home e Compras orientam o acabamento, cores e hierarquia do sistema, com variantes Claro e Chocolate.
- **Concorrência e repetição:** o coordenador de escrita e os recibos ajudam a lidar com operações repetidas ou concorrentes. Os testes do projeto cobrem esses cenários com armazenamento fictício.
- **Dados financeiros e de estoque:** a interface diferencia valores estimados e pagos, quantidades e unidades. A lógica comercial permanece no domínio do servidor.
- **Experiência do Favi:** o mascote em SVG/CSS combina apoio contextual, movimento e ferramentas. Os fluxos consideram o espaço disponível, arraste e preferência de movimento reduzido.
- **Atualizações da PWA:** o build mantém recursos de gerações anteriores quando preparado com o inventário de compatibilidade, protegendo sessões e versões em cache durante a transição.

## Validação

A base contém testes da interface e do servidor, testes de build com recursos fictícios e ferramentas de captura com Playwright e comparação visual. Na validação local da revisão utilizada para as imagens, passaram 113 testes da interface e 537 do servidor. O teste do pacote conferiu os hashes de 294 recursos e fluxos simulados de sessão e gravação. Essas verificações não substituem testes em aparelhos físicos ou de integração com serviços reais.

As imagens desta vitrine foram capturadas da aplicação Angular real em uma fixture local com dados fictícios. A pasta de catálogo mostra o painel de disponibilidade dentro da Gestão.

## Limites e evolução

Continuo refinando as telas que ainda utilizam a identidade visual anterior à Home e evoluindo o Design System. Lembretes push programados para data e hora de compromissos não estão implementados. A personalização de atalhos é local ao navegador e não sincroniza entre dispositivos.

O laboratório de propostas é reservado à exploração de novas interfaces. A disponibilidade do catálogo e o fluxo comercial completo dependem de dados e serviços autorizados.

## Participação

Defini as prioridades do sistema a partir das necessidades da confeitaria. Trabalhei na prototipação e no acabamento, acompanhei decisões técnicas e validei alterações nas prévias. Utilizei IA para apoiar a implementação e a investigação de erros. Continuo aprofundando meus conhecimentos sobre as tecnologias do projeto.

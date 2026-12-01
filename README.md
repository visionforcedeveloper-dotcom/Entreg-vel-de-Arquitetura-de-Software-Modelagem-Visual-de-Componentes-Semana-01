# Diagrama de Componentes — iFood (fluxo de pedido de comida)

A gente escolheu o iFood porque todo mundo do grupo usa e porque o fluxo de pedir comida é fácil de visualizar de cabeça. Decidimos deixar o escopo bem fechado: só o caminho do pedido, desde o clique em "Fazer Pedido" até a entrega na porta do cliente. Coisas como cadastro de restaurantes, cupons e o iFood Shop ficaram de fora, senão o diagrama viraria uma bagunça.

O diagrama está em duas versões aqui no repositório: a imagem exportada (`diagrama-componentes.svg`) e o arquivo do draw.io (`diagrama-componentes.drawio`), caso alguém queira abrir e mexer.

## Como dividimos o sistema

Quando começamos a listar as partes, percebemos que dava pra separar em três grupos: as telas que as pessoas usam, os serviços do lado do servidor e os bancos.

Do lado das telas, temos o App Cliente (onde o consumidor navega, monta o carrinho e acompanha o pedido), o Painel do Restaurante (onde o parceiro recebe e confirma os pedidos) e o App Entregador (que aceita as entregas e atualiza onde está). Nenhuma dessas telas fala direto com os serviços internos — tudo passa pelo API Gateway, que é quem roteia as chamadas REST e valida o token JWT.

Nos serviços internos, o coração é o Serviço de Pedidos: ele cria o pedido, aplica as regras (taxa de entrega, tempo estimado, status) e vai chamando os outros conforme o fluxo avança. O Serviço de Pagamentos é responsável por validar o cartão ou PIX com o adquirente e por capturar ou estornar o valor. O Serviço de Catálogo guarda restaurantes e menus e responde às buscas do cliente. E o Serviço de Notificação só faz uma coisa, mas faz pra todo mundo: manda push, SMS e e-mail pro cliente, pro restaurante e pro entregador a cada mudança de status.

Pra fechar, cada coisa tem seu banco — os pedidos num banco relacional, o catálogo em outro. Discussão do grupo: a gente chegou a pensar em juntar tudo num banco só, mas aí os serviços ficariam grudados no mesmo lugar, o que anula um pouco a ideia de separar responsabilidades.

## As setas (e por que elas apontam pra onde apontam)

Levamos um tempinho pra acertar isso, porque a direção da seta importa: ela sai de quem chama e chega em quem atende. Então o App Cliente aponta pro Load Balancer, que aponta pro Gateway, que aponta pros três serviços (Pedidos, Pagamentos e Catálogo). O Serviço de Pedidos chama o de Pagamentos por HTTP. Entre Pedidos e Notificação a gente desenhou uma seta tracejada com a etiqueta "eventos (fila)" — o pedido não espera a notificação sair, ele só publica o evento e segue a vida. As notificações chegam nos três apps por push, e os bancos só recebem setas de SQL vindas dos seus próprios serviços.

## O desafio: Load Balancer, Cache e a réplica do banco

A parte de infraestrutura a gente resolveu com duas adições. Um Load Balancer na frente do API Gateway, porque o iFood tem pico de acesso em horários muito definidos (almoço e jantar) e distribuir a carga entre as instâncias segura o sistema nessa hora. E um Redis, que o Serviço de Catálogo consulta antes de ir pro banco: menu de restaurante muda pouco e é lido o tempo todo, então é o caso clássico de cache — a resposta chega mais rápida e o banco respira.

O bônus (ponto único de falha) acabou sendo o mais interessante de discutir. Identificamos que o Banco de Pedidos é o gargalo: se ele cai, nenhum pedido é criado nem atualizado, mesmo com todos os serviços funcionando. Todo o fluxo depende daquela caixa. A solução que desenhamos foi uma réplica de leitura (o cilindro tracejado no diagrama), sincronizada por replicação contínua — consultas de status e histórico vão pra réplica, escritas ficam no mestre, e se o mestre cair a réplica é promovida. O Redis ajuda nisso também, já que absorve boa parte das leituras.

## O caminho de um pedido, do clique até a entrega

O usuário clica em "Fazer Pedido". O App Cliente dispara uma requisição HTTP com o carrinho pro Load Balancer, que encaminha pro API Gateway. O Gateway valida o token e roteia pro Serviço de Pedidos, que grava o pedido no banco. Daí o Serviço de Pedidos chama o Serviço de Pagamentos, que valida o cartão com o adquirente e confirma a captura. Pagamento aprovado, o Serviço de Pedidos publica um evento na fila; o Serviço de Notificação consome esse evento e manda um push pro Painel do Restaurante (pedido novo) e pro App Cliente (pedido confirmado). O restaurante prepara e marca "pronto", a notificação avisa o App Entregador, que aceita a entrega. Cada mudança de status vira um registro no banco e um push pro cliente, até chegar o "pedido entregue".

## Por que desenhar a arquitetura antes de codar?

Porque arquitetura de software é a planta da casa: ninguém levanta parede sem saber onde vão os cômodos e o encanamento, e no software é igual. Desenhar antes força a equipe a decidir cedo como o sistema se divide, quem conversa com quem e por qual contrato. Problema de escala e de acoplamento custa barato de resolver no papel e caríssimo de resolver com o sistema no ar — o SPOF que encontramos aqui é um exemplo: uma hora de discussão no diagrama contra uma madrugada de migração de banco depois.

E a comunicação melhora dos dois lados. Na equipe técnica, o diagrama vira uma linguagem comum: um dev novo entende em minutos onde sua tarefa se encaixa e o que ela pode quebrar, e as discussões passam a acontecer apontando pra caixas e setas em vez de perder tempo descrevendo tudo por palavras. Com gerente e investidor é o mesmo desenho, só que na altura certa: eles não precisam (nem vão) ler código, mas conseguem olhar aquelas caixas e perguntar se o dinheiro está cobrindo as partes críticas. Quando todo mundo discute o mesmo papel, o entendimento alinha antes de a primeira linha de código existir — e a documentação nasce pronta, em vez de ser escrita depois, já velha.

---
*Semana 01 — Arquitetura de Software, modelagem visual de componentes.*

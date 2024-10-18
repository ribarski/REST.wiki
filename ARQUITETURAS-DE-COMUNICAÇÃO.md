1 INTRODUÇÃO

Na discussão sobre os desafios no desenvolvimento de aplicações web, uma das dificuldades é a comunicação entre sistemas. A busca pela 
padronização traz uma enorme complexidade, mesmo com a existência de protocolos padronizados como o HTTP. Com embasamento nos princípios da arquitetura REST, ou REpresentational State Transfer, esse artigo explorará as práticas e suas soluções para estes desafios.

2 REST

Nos últimos anos, a utilização da arquitetura REST se tornou evidente. Sua popularidade contribui para sua fundamentação, mas é essencial compreender o que é REST e em qual contexto deve ser aplicada, como afirma (KINJO, 2017), "REST não é um padrão
que precisa ser seguido, e sim um guia para auxiliar a projetar serviços".

2.1 Cliente/Servidor

Escalabilidade e flexibilidade são essenciais nesse pilar. Ao separar as responsabilidades da interface do armazenamento de dados, possibilitamos que os componentes evoluam em sintonia com os avanços da internet.(Fielding, 2000, p. 78). Essa abordagem não apenas otimiza a performance, mas também facilita a adaptação a novas tecnologias, garantindo que o sistema permaneça relevante e eficiente ao longo do tempo.

2.2 Stateless

Define-se 3 pontos, "visibility", visibilidade para identificar a requisição através de um único dado, "reliability", confiabilidade em recuperar falhas parciais e "scalability", escalabilidade, pois o servidor não precisa mais gerenciar o uso de recurso, simplificando e liberando outras requisições (Fielding, 2000, p. 79). Neste caso, uma requisição HTTP indefere outra distribuindo a carga de trabalho na aplicação.
 
2.3 Cache

Nesse ponto temos vantagens e desvantagens como cita Fielding (2000, p. 81), a vantagem de armazenar a requisição HTTP em cache é ter uma aplicação mais rápida pois reduz o tempo de resposta da aplicação, em contraponto, o nível de confiabilidade é menor pelo fato das solicitações não terem sidas enviadas diretamente ao servidor, por isso é indispensável comunicar ao cliente quando uma requisição pode ser cacheada.

2.4 Interface Uniforme

Ao definir um grupo de regras para a criação de interfaces de comunicação entre sistemas, tem-se, de acordo com Telles (2023), simplicidade e consistência na comunicação com as APIs. A abordagem "Resource-Based", que segue as restrições de interfaces uniformes, tem recursos identificados e manipulados com métodos HTTP específicos claros.

2.5 Sistema de Camadas

Organizando o sistema em camadas diferentes e particulares e padronizando a comunicação entre elas (além da colaboração das interfaces uniformes), organiza-se e simplifica-se sistemas que antes, por serem robustos, eram muito complexos. Como cita Telles (2023), isto promove a modularidade, escalabilidade e flexibilidade, alcançando uma arquitetura eficaz e de fácil manutenção.

2.6 Código sob-demanda

Este princípio permite que aplicações carreguem código no cliente assincronamente, quando ele executar alguma funcionalidade (por isso é sob-demanda). Como argumenta Telles (2023), em vez de carregar todo o código de uma funcionalidade no carregamento inicial, é possível usar o código sob-demanda e carregar apenas quando necessário. De forma eficiente, economiza-se largura de banda e acelera-se o carregamento inicial da página.

3 CONCLUSÃO

É evidente que, para desenvolver-se uma fundação sólida para um software sério, é preciso também de uma arquitetura sólida e amplamente praticada pelo mercado. A arquitetura REST destaca-se das demais nisso, principalmente na comunicação entre sistemas. Analisando os princípios fundamentais anteriores, como a separação de cliente e servidor, o statelessness, o uso de cache, a interface uniforme, a estrutura em camadas e o código sob-demanda - evidencia não apenas a simplicidade e a flexibilidade da abordagem, mas também sua capacidade de escalar conforme as necessidades do ambiente digital evoluem. Quando as aplicações modernas ficam cada vez mais complexas, exigentes e abrangentes, adotar a arquitetura REST garante performance, eficiência, agilidade, responsividade e manutenibilidade - um modelo não apenas para o desenvolvimento e avaliação de novas funcionalidades, mas também para a identificação e compreensão de funcionalidades quebradas.

4 REFERÊNCIAS BIBLIOGRÁFICAS

FIELDING, Roy Thomas. Architectural Styles and the Design of Network-based Software Architectures. 2000. Disponível em: https://ics.uci.edu/~fielding/pubs/dissertation/fielding_dissertation.pdf. Acesso em: 17 out. 2024.

KINJO, Paulo Renato. Serviço web para múltiplos clientes: projetando aplicações baseadas na arquitetura REST. 2017. Disponível em:https://www.academia.edu/33258655/SERVI%C3%87O_WEB_PARA_M%C3%9ALTIPLOS_CLIENTES_PROJETANDO_APLICA%C3%87%C3%95ES_BASEADAS_NA_ARQUITETURA_REST_1. Acesso em: 17 out. 2024.

LIMA, Guilherme. REST: Conceito e fundamentos. 2020. Disponível em: https://www.alura.com.br/artigos/rest-conceito-e-fundamentos. Acesso em: 17 out. 2024.

TELLES, Diego. Princípios de uma API REST. 2023. Disponível em: https://unicorncoder.medium.com/princ%C3%ADpios-de-uma-api-rest-c8e08c2ba331. Acesso em: 17 out. 2024.
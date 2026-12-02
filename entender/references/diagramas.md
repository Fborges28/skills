# Diagramas por tipo de pergunta

Toda resposta de fluxo ou camada inclui um diagrama em Mermaid (formato de diagrama escrito em texto, renderizado por GitHub, VS Code e outras ferramentas). O tipo de diagrama depende da pergunta.

## Tabela de escolha

| Tipo de pergunta | Diagrama padrão | Mermaid | Por que este diagrama |
|------------------|-----------------|---------|-----------------------|
| Fluxo de negócio ("como funciona o checkout?") | Fluxograma | `flowchart TD` | Mostra etapas, decisões e caminhos alternativos. |
| Integrações e chamadas ("como a API fala com o gateway?") | Diagrama de sequência | `sequenceDiagram` | Mostra a ordem das chamadas entre participantes ao longo do tempo. |
| Arquitetura geral ("como o sistema está organizado?") | C4 nível 1 e nível 2 | `C4Context` e `C4Container` | Nível 1 (contexto) mostra o sistema, usuários e sistemas externos; nível 2 (containers) mostra aplicações, bancos e filas que compõem o sistema. |
| Banco de dados ("como as tabelas se relacionam?") | Diagrama entidade-relacionamento | `erDiagram` | Mostra entidades, campos principais e cardinalidade (quantos registros se relacionam com quantos). |
| Ciclo de vida de uma entidade ("quais status um pedido pode ter?") | Diagrama de estados | `stateDiagram-v2` | Mostra estados possíveis e o evento que causa cada transição. |
| Organização do back-end ("como as camadas se conectam?") | Fluxograma de camadas | `flowchart LR` com `subgraph` | Mostra a direção das dependências entre camadas (ex.: controller → service → repository). |
| Modelo de domínio ("quais são as classes principais?") | Diagrama de classes | `classDiagram` | Mostra classes, atributos principais e relações. |
| Navegação no front-end ("por quais telas o usuário passa?") | Fluxograma de telas | `flowchart LR` | Mostra telas e as ações que levam de uma a outra. |
| Quick setup, dependências e instalação | Nenhum | n/a | Comandos em sequência são mais claros como lista numerada. |

Se a pergunta combinar dois tipos, use o diagrama do tipo principal e ofereça o segundo no seletor de encerramento.

## Regras de construção

- **Somente o que foi lido.** Cada elemento do diagrama corresponde a um arquivo, função, tabela ou serviço efetivamente encontrado. Nunca invente componentes.
- **Inferências marcadas.** Elementos deduzidos de configuração, sem confirmação no código, recebem o sufixo `(inferido)`.
- **Tamanho máximo.** Até 15 nós, participantes ou entidades. Se o fluxo for maior, agrupe etapas e ofereça aprofundar um trecho.
- **Rótulos no idioma escolhido** no seletor inicial, curtos, com o nome técnico entre parênteses quando ajudar a localizar no código. Exemplo: `Valida pedido (OrderValidator)`.
- **Aspas em rótulos.** Em `flowchart`, rótulos com parênteses, acentos, dois-pontos ou barras ficam entre aspas duplas (ex.: `A["Valida pedido (OrderValidator)"]`). Sem aspas, o Mermaid falha ao renderizar.
- **Legenda.** Antes do diagrama, escreva uma frase dizendo o tipo e como lê-lo. Exemplo: "Diagrama de sequência: cada seta é uma chamada, lida de cima para baixo na ordem em que ocorre."
- **Diagrama trivial.** Com menos de 3 elementos, omita o diagrama e informe que o fluxo é linear.

## C4: cuidados específicos

- **Nível 1 (contexto):** pessoas que usam o sistema, o sistema como uma caixa única e os sistemas externos com que ele se comunica. As fontes são `README`, variáveis de ambiente de integrações e clientes HTTP.
- **Nível 2 (containers):** cada unidade executável ou armazenamento (aplicação web, API, worker, banco, fila, cache) e a tecnologia de cada uma. As fontes são `docker-compose*.yml`, `Dockerfile`, manifestos de deploy e configuração de conexões.
- Não gere nível 3 (componentes) nem 4 (código) por padrão. Ofereça o nível 3 de um container específico no seletor de encerramento.
- Suporte limitado: a sintaxe C4 do Mermaid é experimental e alguns visualizadores não a exibem. Informe isso em uma frase e ofereça a versão em `flowchart` com `subgraph` como alternativa.

## Exemplos mínimos

### Fluxograma

```mermaid
flowchart TD
    A["Recebe pedido (OrderController)"] --> B{Estoque disponível?}
    B -- Sim --> C["Reserva itens (StockService)"]
    B -- Não --> D[Retorna erro 409]
    C --> E["Cria cobrança (PaymentService)"]
```

### Diagrama de sequência

```mermaid
sequenceDiagram
    participant API as API (OrderController)
    participant PS as PaymentService
    participant GW as Gateway externo
    API->>PS: criarCobranca(pedido)
    PS->>GW: POST /charges
    GW-->>PS: 201 charge_id
    PS-->>API: cobrança criada
```

### C4 nível 2

```mermaid
C4Container
    Person(cliente, "Cliente")
    System_Boundary(loja, "Loja") {
        Container(web, "Web", "Next.js")
        Container(api, "API", "Spring Boot")
        ContainerDb(db, "Banco", "PostgreSQL")
    }
    System_Ext(gw, "Gateway de pagamento")
    Rel(cliente, web, "Usa")
    Rel(web, api, "HTTP/JSON")
    Rel(api, db, "JDBC")
    Rel(api, gw, "HTTPS")
```

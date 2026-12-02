# entender

Skill para entender um projeto de software existente **sem alterar nada** e **sem ler o código-fonte inteiro**.

Ela foi pensada para quem está começando em um projeto ou voltando a ele depois de muito tempo. Para construir ou alterar código, use a skill irmã [`rodadas`](../rodadas/README.md).

## O que ela faz

| Você quer | O que a skill faz |
|-----------|-------------------|
| Subir a aplicação | Lê apenas arquivos de configuração e setup (`package.json`, `docker-compose.yml`, `.env.example`, `Makefile`...) e devolve um quick setup enxuto: contexto, pré-requisitos, instalação, variáveis de ambiente, execução e testes. |
| Entender um fluxo de negócio | Pergunta qual fluxo e segue apenas os arquivos no caminho dele, do ponto de entrada ao resultado. |
| Entender uma camada técnica | Pergunta qual camada (banco de dados, back-end, integrações, dependências) e restringe a leitura a ela. |

## Por que leitura mínima

Ler um repositório inteiro custa muitos tokens, demora e gera respostas genéricas. A skill faz perguntas delimitadas antes de ler qualquer código e se limita a cerca de 10 arquivos por resposta.

Toda resposta lista os arquivos que foram lidos e o que ficou de fora. Assim você sabe exatamente o alcance da explicação.

## Como usar

Instale a pasta `entender/` no diretório de skills do seu agente (no Claude Code: `~/.claude/skills/entender`) e peça algo como:

```
/entender Estou começando neste projeto. Como subo a aplicação?
/entender Quero entender o fluxo de criação de pedidos.
/entender Como esta aplicação se integra com o gateway de pagamento?
```

## O que ela entrega

- **Quick setup:** o mesmo formato enxuto do README que a skill `rodadas` gera, com uma seção final de lacunas (o que não foi possível descobrir pelos arquivos). Você escolhe se quer salvar em `docs/quick-setup.md`, atualizar o README ou não salvar.
- **Fluxo ou camada:** um resumo curto, o passo a passo com links para arquivo e linha, os termos técnicos explicados, os arquivos lidos e o que ficou de fora. Você pode salvar em `docs/entendimento/<tema>.md`.

Logo no início, junto com a pergunta sobre o que você quer entender, a skill pergunta o idioma do resultado: português ou inglês. Se o projeto tiver README, ela recomenda o idioma dele. Nomes de arquivos, classes e métodos citados nunca são traduzidos.

Toda resposta termina com a pergunta "Deseja salvar este resultado em arquivo?", sem exceção. O arquivo salvo registra a data, a pergunta original e os arquivos lidos, para você saber depois se a explicação ficou desatualizada.

## Diagramas

Toda explicação de fluxo ou camada vem com um diagrama em Mermaid, escolhido pelo tipo da pergunta:

| Pergunta sobre | Diagrama |
|----------------|----------|
| Fluxo de negócio | Fluxograma |
| Integrações e chamadas entre serviços | Diagrama de sequência |
| Arquitetura geral | C4 nível 1 (contexto) e nível 2 (containers) |
| Banco de dados | Entidade-relacionamento |
| Status e ciclo de vida de uma entidade | Diagrama de estados |
| Camadas do back-end | Fluxograma de camadas |

O diagrama só mostra o que foi de fato encontrado nos arquivos lidos. Elementos deduzidos aparecem marcados como `(inferido)`. No final você pode pedir o mesmo assunto em outro tipo de diagrama.

## Estrutura

```
entender/
├── SKILL.md                        # instruções para o agente
├── README.md                       # este arquivo
└── references/
    ├── diagramas.md                # tipo de diagrama por tipo de pergunta
    └── modelo-quick-setup.md       # formato do quick setup
```

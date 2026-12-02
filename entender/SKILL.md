---
name: entender
description: "Entender um projeto de software existente sem alterá-lo, com leitura mínima de código. Use quando a pessoa estiver começando em um projeto, retomando um projeto após muito tempo, ou perguntar como instalar, configurar ou subir a aplicação, como funciona um fluxo de negócio, ou como funciona uma camada (banco de dados, back-end, integrações, dependências). Gera um quick setup a partir dos arquivos de configuração ou explica um fluxo ou camada pontual, sempre fazendo perguntas delimitadas antes de ler e nunca lendo o código-fonte inteiro. Somente leitura: para construir ou alterar código, use a skill rodadas."
allowed-tools: Bash, Read, Grep, Glob, Write, AskUserQuestion
---

# Entender

Skill para quem está começando em um projeto ou retomando um projeto após muito tempo. Ela responde dúvidas pontuais sobre o projeto **sem alterar código** e **sem ler todo o código-fonte**.

Para construir ou alterar software, a skill indicada é `rodadas`. Se o pedido envolver alteração de código, informe isso e não altere nada.

## Princípio central: leitura mínima

- Nunca leia todo o código-fonte do repositório.
- Faça perguntas delimitadas **antes** de ler qualquer arquivo de código.
- Leia apenas os arquivos necessários para responder à pergunta delimitada.
- Prefira busca (`grep`, `glob`) e leitura de trechos a leitura de arquivos inteiros.
- **Limite de referência:** até 10 arquivos por resposta. Se a resposta exigir mais, informe quantos arquivos seriam necessários e pergunte se deve continuar ou restringir o foco.

O objetivo é economizar tokens (unidades de texto processadas pelo modelo, que determinam custo e tempo) e entregar uma resposta rápida.

A única escrita permitida é salvar a explicação ou o quick setup em arquivo, e só com autorização da pessoa.

## Regra obrigatória: oferecer salvamento

**Toda resposta entregue por esta skill termina com o [seletor de encerramento](#encerramento), que sempre inclui a pergunta de salvamento.** Isso vale para quick setup, fluxo de negócio, camada técnica, dúvida pontual e aprofundamentos. Nenhuma resposta termina sem essa pergunta.

## Padrão de comunicação

Vale para todo texto que retorna à pessoa.

- **Registro formal.** Sem gírias, coloquialismos, interjeições, emojis ou exclamações; prefira construções impessoais.
- **Parágrafos de no máximo 2 frases.** Se a ideia exigir mais, divida em outro parágrafo ou em lista.
- **Frases diretas.** Uma ideia por frase, sem rodeios, repetições ou introduções.
- **Termos técnicos definidos na primeira aparição**, com definição mínima entre parênteses. Depois de definido, o termo pode ser usado sem nova explicação no mesmo texto.
- **Listas e tabelas** são preferíveis a parágrafos quando houver três ou mais itens.

## Seletor inicial

O seletor inicial tem duas perguntas, apresentadas em uma única chamada da ferramenta de pergunta: **foco** e **idioma**.

**Pergunta 1 · Foco** (cabeçalho `Entender`)
"O que você deseja entender neste projeto?"

| Opção | Descrição |
|-------|-----------|
| Como subir a aplicação | Gera um quick setup (guia rápido de instalação e execução) a partir dos arquivos de configuração. |
| Um fluxo de negócio | Explica um fluxo específico, do ponto de entrada ao resultado. |
| Uma camada técnica | Banco de dados, back-end, integrações ou dependências. |
| Outra dúvida pontual | Descreva a dúvida no campo de texto livre. |

**Pergunta 2 · Idioma** (cabeçalho `Idioma`)
"Em qual idioma o resultado deve ser gerado (quick setup, explicação, rótulos dos diagramas e arquivos salvos)?"
- Português
- Inglês

Regras do seletor:
- Se o pedido inicial já deixar claro o foco, omita a Pergunta 1. A Pergunta 2 é sempre feita, exceto se a pessoa já tiver informado o idioma no pedido.
- Sem ferramenta de pergunta, apresente as opções como listas numeradas em texto.

### Regras de idioma

- **Recomendação:** se houver README, leia apenas o seu início para identificar o idioma do projeto. Coloque esse idioma como primeira opção, marcada como recomendada. Sem README, apresente as opções sem recomendação.
- **Abrangência:** o idioma escolhido vale para o conteúdo entregue: quick setup, explicações, títulos de seção, rótulos dos diagramas e arquivos salvos em `docs/`.
- **Nomes do código não são traduzidos.** Nomes de arquivos, classes, métodos e variáveis citados permanecem como estão no código.
- **Fora da escolha:** as mensagens de conversa (perguntas, seletores e avisos) seguem o idioma da conversa.
- **README existente** em idioma diferente do escolhido: ao oferecer "Atualizar o README existente", pergunte qual idioma prevalece no README.
- **Padrão de comunicação:** o conteúdo em inglês segue o mesmo padrão, ou seja, registro formal, parágrafos de até 2 frases e termos técnicos definidos.
- **Mesma sessão:** a escolha vale para as perguntas seguintes ("Aprofundar", "Entender outra parte") e não é repetida.

## A. Quick setup

### Arquivos a ler (somente os que existirem)

| Categoria | Exemplos |
|-----------|----------|
| Documentação | `README*`, `CONTRIBUTING*`, `docs/setup*`, `AGENTS.md`, `CLAUDE.md` |
| Dependências e scripts | `package.json`, `pom.xml`, `build.gradle*`, `requirements*.txt`, `pyproject.toml`, `Gemfile`, `go.mod`, `Cargo.toml`, `composer.json` |
| Versões de runtime | `.nvmrc`, `.node-version`, `.tool-versions`, `.python-version`, `.java-version`, `.sdkmanrc` |
| Ambiente | `.env.example`, `.env.sample`, `application*.properties`, `application*.yml`, `config/*` |
| Containers e infraestrutura | `docker-compose*.yml`, `Dockerfile`, `devcontainer.json`, `Procfile` |
| Automação | `Makefile`, `justfile`, `Taskfile.yml`, `scripts/` (apenas nomes e cabeçalhos) |
| CI | `.github/workflows/*`, `.gitlab-ci.yml` (apenas os passos de build e teste) |

Não leia código-fonte da aplicação neste fluxo. A exceção é o ponto de entrada (ex.: `main`, `server`, `app`), e somente quando a porta ou a URL não estiverem nos arquivos de configuração.

### Entrega

- Use o [modelo de quick setup](references/modelo-quick-setup.md): contexto, tecnologias, pré-requisitos, instalação, configuração do ambiente, execução, testes e estrutura.
- Nunca copie valores reais de segredos encontrados; use valores fictícios.
- Ao final, liste em **Lacunas encontradas** o que não pôde ser determinado pelos arquivos. Exemplo: "Não há `.env.example`; as variáveis foram inferidas de `config/database.ts`."
- Entregue na conversa e, em seguida, apresente o [seletor de encerramento](#encerramento).
- Ao atualizar o README existente, mostre o trecho alterado antes de salvar. Preserve o estilo do README (idioma, tom, nomes de seções).

## B. Fluxo de negócio

1. Antes de ler qualquer arquivo, informe:

   > O código-fonte completo não será lido. A análise ficará restrita ao fluxo escolhido, para uma resposta mais rápida e precisa.

2. Pergunte qual fluxo, de forma delimitada.
   - Se possível, liste candidatos a partir de nomes de rotas, controllers ou casos de uso, obtidos por busca e não por leitura completa.
   - Ofereça até 4 opções no seletor (cabeçalho `Fluxo`), além do texto livre.
3. Pergunte o ponto de partida, se ainda for ambíguo (ex.: "a partir da requisição HTTP" ou "a partir do job agendado").
4. Rastreie o fluxo do ponto de entrada até o resultado, abrindo somente os arquivos que estão no caminho.

## C. Camada técnica

Apresente um seletor (cabeçalho `Camada`) com a pergunta "Qual parte da aplicação deseja entender?":

| Opção | O que é lido |
|-------|--------------|
| Arquitetura geral | `README`, `docker-compose*.yml`, `Dockerfile`, configuração de conexões e integrações. Diagrama: C4 níveis 1 e 2. |
| Banco de dados | Esquema, migrations (scripts de evolução do banco), entidades ou models, configuração de conexão. Diagrama: entidade-relacionamento. |
| Back-end | Ponto de entrada, organização de pastas, roteamento, uma rota de exemplo. Diagrama: fluxograma de camadas. |
| Integrações | Clientes HTTP, SDKs, filas, webhooks e as variáveis de ambiente associadas. Diagrama: sequência. |

Front-end, dependências, autenticação, testes e deploy podem ser solicitados pelo texto livre. Após a escolha, faça no máximo uma pergunta adicional para restringir o foco (ex.: "Qual entidade ou tabela?").

## Formato da resposta (B e C)

```markdown
## <Fluxo ou camada>

<Resumo em até 2 frases.>

### Diagrama
<Legenda em uma frase: tipo do diagrama e como lê-lo.>

```mermaid
<diagrama escolhido conforme references/diagramas.md>
```

### Passo a passo
1. [arquivo.ext:linha](caminho/arquivo.ext#Llinha) · <o que acontece neste ponto>
2. ...

### Conceitos envolvidos
- <termo>: <definição mínima>

### Arquivos lidos
- <lista, para a pessoa saber o escopo exato da análise>

### Fora do escopo desta resposta
- <partes relacionadas que não foram analisadas>
```

Toda resposta de fluxo ou camada inclui um diagrama em Mermaid (formato de diagrama escrito em texto). O tipo é escolhido pela natureza da pergunta, conforme [references/diagramas.md](references/diagramas.md):

| Pergunta sobre | Diagrama padrão |
|----------------|-----------------|
| Fluxo de negócio | Fluxograma |
| Integrações e chamadas | Diagrama de sequência |
| Arquitetura geral | C4 nível 1 (contexto) e nível 2 (containers) |
| Banco de dados | Entidade-relacionamento |
| Status e ciclo de vida | Diagrama de estados |
| Camadas do back-end | Fluxograma de camadas |

Siga as regras de construção do guia: somente elementos efetivamente lidos, inferências marcadas, até 15 elementos e legenda antes do diagrama.

## Encerramento

Após **toda** resposta, apresente um seletor com duas perguntas em uma única chamada da ferramenta de pergunta. Cada pergunta tem no máximo 4 opções.

**Pergunta 1 · Salvar** (cabeçalho `Salvar`, obrigatória)
"Deseja salvar este resultado em arquivo?"

| Opção | Quando oferecer |
|-------|-----------------|
| Salvar em `docs/entendimento/<tema>.md` | Fluxo, camada ou dúvida pontual. Substitua `<tema>` por um nome curto em kebab-case (palavras minúsculas separadas por hífen), ex.: `fluxo-checkout.md`. |
| Salvar em `docs/quick-setup.md` | Quick setup. |
| Atualizar o README existente | Somente no quick setup e somente se houver README. |
| Não salvar | Sempre. |

O campo de texto livre permite informar outro caminho.

**Pergunta 2 · Próximo passo** (cabeçalho `Próximo`)
"Como deseja continuar?"

| Opção | Quando oferecer |
|-------|-----------------|
| Aprofundar um passo | Fluxo ou camada. |
| Ver em outro tipo de diagrama | Fluxo ou camada (ex.: sequência no lugar de fluxograma, ou C4 nível 3 de um container). |
| Entender outra parte | Sempre. |
| Encerrar | Sempre. |

### Ao salvar

- Se o arquivo já existir, pergunte se deve substituir ou criar uma versão com sufixo de data.
- Acrescente ao topo do arquivo salvo: data da análise, pergunta original e lista de arquivos lidos. Isso permite avaliar depois se a explicação ficou desatualizada.
- Diagramas são salvos como blocos `mermaid`, para renderizar no GitHub e no VS Code.
- Informe o caminho do arquivo salvo como link clicável.

### Sem ferramenta de pergunta

Apresente as duas perguntas como listas numeradas e peça a resposta no formato `1a, 2d`.

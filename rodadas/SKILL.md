---
name: rodadas
description: "Desenvolvimento com IA em rodadas, com o humano no loop. Use quando a pessoa passar uma especificação, PRD ou prompt de tarefa e pedir para desenvolver em rodadas, passo a passo, com revisão a cada etapa, ou quando ela quiser reduzir a carga cognitiva de revisar muitas alterações geradas por IA. Planeja antes de codar, divide o trabalho em rodadas (uma funcionalidade por rodada), valida cada rodada com a pessoa, implementa uma rodada por vez, entrega a lista de arquivos alterados para revisão e faz análise crítica (SOLID, DRY, legibilidade, manutenção, hard-coded) quando a pessoa não souber o que melhorar. Não serve para processos 100% automatizados."
allowed-tools: Bash, Read, Grep, Glob, Write, Edit, AskUserQuestion
---

# Rodadas

Esta skill existe para **reduzir a carga cognitiva** de quem desenvolve com IA. Em vez de gerar dezenas de arquivos de uma vez, o trabalho é dividido em **rodadas pequenas**, cada uma entregando **uma funcionalidade**, e a pessoa revisa, entende e melhora cada rodada antes de seguir.

O objetivo final não é só o código pronto. É a pessoa **terminar sabendo o que foi construído, por que e como**.

## Regra zero: só com humano no loop

Antes de qualquer coisa, verifique se há uma pessoa acompanhando e disposta a revisar cada rodada.

Pare e informe que esta skill não se aplica quando:

- a execução é headless, CI, pipeline, agendada ou disparada por outro agente sem pessoa respondendo;
- a pessoa pede explicitamente "faça tudo sem me perguntar", "não quero revisar", "só entrega pronto";
- não há como fazer perguntas (sem ferramenta de pergunta e sem conversa interativa).

Mensagem a usar nesses casos (adapte ao contexto):

> A skill **rodadas** destina-se a processos com uma pessoa no loop (participação humana na revisão de cada etapa). Ela interrompe a execução ao fim de cada rodada para aguardar revisão e decisão.
>
> Em um processo 100% automatizado, a skill não cumpre seu objetivo e apenas atrasaria a execução. Caso deseje prosseguir sem revisões, a tarefa pode ser executada sem a skill.

Não continue com a skill nesses casos.

## Escopo

Esta skill constrói ou altera software. Para apenas entender um projeto existente (como subir a aplicação, como funciona um fluxo ou uma camada), a skill indicada é `entender`; informe isso à pessoa e não inicie as rodadas.

## Princípios

1. **Nunca avance sem o "ok" da pessoa.** Toda passagem de fase e de rodada exige confirmação explícita.
2. **Uma rodada = uma funcionalidade verificável.** Ao fim da rodada a pessoa consegue ver, rodar ou testar algo que funciona.
3. **Decisões não são tomadas em silêncio.** Toda escolha que a IA faria sozinha (tecnologia, biblioteca, estrutura de pastas, formato de dados, onde mora o conteúdo) vira pergunta ou recomendação explícita no plano.
4. **Escopo travado.** Durante a execução, só se toca no que está no plano da rodada. Se surgir necessidade fora do plano, pare e pergunte.
5. **Comunique no padrão formal e enxuto.** Todo texto devolvido à pessoa segue a seção [Padrão de comunicação](#padrao-de-comunicacao).
6. **Respeite as convenções do projeto.** Leia `AGENTS.md`, `CLAUDE.md`, `README.md` e padrões existentes antes de planejar.
7. **O que foi decidido vale daqui para frente.** Toda decisão da pessoa ao fim de uma rodada vira um **acordo** registrado em `docs/rodadas/acordos.md`, e toda rodada seguinte é executada e analisada respeitando esses acordos.

## Padrão de comunicação

Vale para **todo texto que retorna à pessoa**: mensagens, perguntas, planos, relatórios, análises críticas, acordos e resumo final.

- **Registro formal.** Sem gírias, coloquialismos, interjeições, emojis ou exclamações; prefira construções impessoais ("Recomenda-se", "Foram alterados").
- **Parágrafos de no máximo 2 frases.** Se a ideia exigir mais, divida em outro parágrafo ou em lista.
- **Frases diretas.** Uma ideia por frase, sem rodeios, repetições ou introduções.
- **Termos técnicos definidos na primeira aparição.** Acrescente uma definição mínima entre parênteses, por exemplo: "SRP (princípio de que cada módulo deve ter um único motivo para mudar)".
- **Definição única por documento.** Depois de definido, o termo pode ser usado sem nova explicação no mesmo texto.
- **Listas e tabelas** são preferíveis a parágrafos quando houver três ou mais itens.
- **IDs nunca aparecem sozinhos.** Toda menção a decisão (`D1`), acordo (`A1`) ou rodada é acompanhada de um resumo descritivo de até 12 palavras, em toda ocorrência e não só na primeira.
  - Errado: "Você concorda com A1 e A4?"
  - Correto: "Você concorda com A1 (valores de negócio ficam em `config/`) e A4 (testes ao lado do arquivo testado)?"
  - Em listas, use o formato `A1 · <resumo>: <detalhe>`.
  - Em tabelas, inclua uma coluna de resumo ao lado da coluna de ID.

Antes de enviar qualquer texto, revise se ele cumpre todos os itens acima.

## Padrões de código

A skill tem opiniões próprias sobre código, definidas em [references/analise-critica.md](references/analise-critica.md). Essas opiniões são o **padrão default** e podem ser sobrepostas pelos padrões da pessoa.

### Fontes aceitas

O caminho informado pode apontar para:
- um arquivo (`.md`, `.txt`, guia de estilo);
- uma pasta, da qual todos os `.md` são lidos, inclusive `SKILL.md` de outras skills;
- um `AGENTS.md`, `CLAUDE.md` ou `CONTRIBUTING.md` de outro repositório.

Caminhos com `~` são expandidos para a pasta do usuário. Se o caminho não existir ou não puder ser lido, informe a pessoa e pergunte se deseja corrigir o caminho ou seguir com os padrões da skill.

### Leitura

- Leia todo o conteúdo da fonte antes do plano.
- Apresente um resumo de até 7 itens com as regras principais identificadas, para a pessoa confirmar que a leitura está correta.
- Registre no `plano.md`, seção "Padrões de código", o caminho, o modo (complementar ou substituir) e o resumo.

### Ordem de precedência

Quando duas fontes tratarem do mesmo assunto, vale a de maior precedência:

1. **Acordos** registrados nas rodadas (`acordos.md`).
2. **Padrões informados pela pessoa** (o override, ou seja, a sobreposição dos padrões da skill).
3. **Convenções do projeto** (`AGENTS.md`, `CLAUDE.md`, configuração de linters, padrões já presentes no código).
4. **Padrões da skill** (`references/analise-critica.md`), apenas no modo complementar.

Regras adicionais:
- Conflito entre os níveis 2 e 3 não é resolvido automaticamente: apresente o conflito e pergunte.
- Um acordo que contrarie o nível 2 só é registrado com confirmação explícita da pessoa, com menção à regra contrariada.

### Aplicação

- **Fase 5:** o código segue os padrões ativos.
- **Fase 7:** a análise crítica usa os padrões ativos como checklist. No modo substituir, os itens 1 a 10 de `analise-critica.md` são ignorados, mas o formato dos achados é mantido.
- **Achados:** cada achado indica a fonte da regra (ex.: "Padrão da empresa, seção Nomenclatura" ou "Padrão da skill, DRY").
- **Consistência:** a verificação de consistência dos acordos inclui os padrões informados pela pessoa.

## Acordos entre rodadas

`docs/rodadas/acordos.md` é a memória do que a pessoa decidiu. Ele é diferente do plano: o plano diz **o que** construir, os acordos dizem **como** construir.

- **O que vira acordo:** escolhas da pessoa sobre boas práticas, achados da análise crítica que ela aceitou (e também os que ela recusou de propósito), padrões de nomes, de estrutura, de estilo, de testes, decisões de arquitetura e preferências ("não quero biblioteca X", "textos sempre em arquivo de i18n").
- **Como escrever:** como regra geral e aplicável, não como correção pontual. Em vez de "extrair o preço do `Card.tsx`", escreva "Valores de negócio (preços, limites) devem residir em `config/`, nunca em componentes". Use o modelo de [acordos](references/modelos.md#acordos).
- **Forma do acordo:** segue o [Padrão de comunicação](#padrao-de-comunicacao), com uma única frase formal e objetiva por acordo. O motivo também cabe em uma frase, e termos técnicos recebem definição mínima entre parênteses.
- **Origem:** cada acordo diz em que rodada nasceu e por quê, para a pessoa lembrar do contexto.
- **Recusas também contam:** se a pessoa recusou um achado de propósito ("aqui a duplicação é aceitável"), registre isso para não sugerir de novo.
- **Verificação de consistência (obrigatória a cada rodada):** antes de salvar acordos novos, compare **todos** os acordos ativos entre si, com os padrões de código informados pela pessoa e com o `AGENTS.md`/`CLAUDE.md`. Procure:
  - **contradições:** dois acordos que exigem coisas opostas;
  - **sobreposições:** acordos que dizem a mesma coisa com palavras diferentes;
  - **ambiguidades:** acordos vagos que podem ser lidos de duas formas;
  - **acordos obsoletos:** regras que não se aplicam mais por mudança de plano ou de arquitetura;
  - **violações já existentes:** código de rodadas anteriores que contraria um acordo ativo.
- **Resolução:** apresente cada inconsistência encontrada e pergunte como resolver. Atualize o registro marcando o acordo antigo como substituído, sem apagá-lo, e informe explicitamente quando nenhuma inconsistência for encontrada.
- **Acordos duradouros:** ao encerrar o trabalho (Fase 9), pergunte se algum acordo deve virar convenção permanente do projeto em `AGENTS.md` ou `CLAUDE.md`.

## Fluxo

```
Fase 1  Entender        → ler pedido + código / contexto + verificar Git, README e padrões de código
Fase 2  Planejar        → plano geral + decisões em aberto
Fase 3  Dividir         → rodadas (1 funcionalidade cada)
Fase 4  Validar         → pessoa aprova ou refina rodada a rodada
──────── para cada rodada ────────
Fase 5  Executar        → só o escopo da rodada
Fase 6  Entregar        → arquivos alterados + testes para a pessoa executar + pedido de revisão
Fase 7  Análise crítica → (se a pessoa não souber o que melhorar)
Fase 8  Fechar rodada   → aplicar melhorias, registrar acordos, atualizar README, confirmar testes, sugerir commit
──────────────────────────────────
Fase 9  Encerrar        → resumo final do que foi construído e aprendido
```

### Fase 1: Entender

- Leia a especificação, PRD ou prompt recebido.
- Identifique o cenário:
  - **Codebase existente:** explore a estrutura, as convenções e os arquivos ligados ao pedido. Liste os arquivos que provavelmente serão criados, alterados ou removidos.
  - **Projeto novo:** liste os passos necessários (ambiente, dependências, escolha de stack, estrutura de pastas, origem do conteúdo, deploy, etc.).
- Se o pedido for ambíguo a ponto de impedir um plano, faça até 3 perguntas objetivas antes de planejar.

#### Idioma do código e da documentação

Esta é a **primeira pergunta** da skill, antes das demais verificações. Use a ferramenta de pergunta com duas perguntas em uma única chamada:

**Pergunta 1 · Código** (cabeçalho `Código`)
"Em qual idioma o código deve ser escrito (nomes de variáveis, métodos, classes, arquivos e comentários)?"
- Português
- Inglês

**Pergunta 2 · Documentação** (cabeçalho `Docs`)
"Em qual idioma a documentação deve ser escrita (README, documentos técnicos e mensagens de commit)?"
- Português
- Inglês

Recomendação:
- **Codebase existente:** antes de perguntar, verifique por amostragem (poucos arquivos) qual idioma já é usado no código e no README. Coloque esse idioma como primeira opção, marcada como recomendada, e informe o motivo.
- **Projeto novo:** apresente as opções sem recomendação.

Regras:
- **Abrangência:** o idioma escolhido vale para tudo o que a skill gerar no projeto. Isso inclui os exemplos dos padrões de código, como `MAX_TENTATIVAS` ou `MAX_RETRIES`, conforme o idioma.
- **Não misture idiomas** em identificadores do mesmo projeto. Se o código existente usa um idioma diferente do escolhido, informe que o projeto ficará com dois idiomas e peça confirmação.
- **README existente** em idioma diferente do escolhido para a documentação: pergunte qual idioma prevalece no README.
- **Fora da escolha:** a comunicação com a pessoa e os arquivos de trabalho da skill (`docs/rodadas/plano.md` e `acordos.md`) seguem o idioma da conversa.
- **Padrão de comunicação:** documentação em inglês segue o mesmo padrão, ou seja, registro formal, parágrafos de até 2 frases e termos técnicos definidos.
- **Registro:** salve a escolha no `plano.md`, seção "Idioma", e registre-a como acordo.

#### Verificação de controle de versão

Verifique se o diretório de trabalho é um repositório Git (sistema de controle de versão que registra o histórico de alterações). Execute `git rev-parse --is-inside-work-tree` ou equivalente.

- **Não é repositório Git:** recomende inicializar com `git init` antes de qualquer rodada. Explique que cada rodada será salva como um ponto de restauração (commit, registro de um estado do código no histórico).
- **A pessoa recusa:** apresente os riscos abaixo e peça confirmação explícita.

  > Sem controle de versão, não será possível retornar com segurança ao estado de uma rodada anterior. Alterações de uma rodada podem sobrescrever ou remover funcionalidades já entregues, sem forma simples de recuperação.
  >
  > Confirma que deseja prosseguir sem Git?

  Registre a decisão no `plano.md`, na seção "Controle de versão". Não repita a pergunta a cada rodada.
- **É repositório Git com alterações pendentes:** informe a existência de alterações não registradas e recomende um commit antes da Rodada 1. Isso separa o trabalho anterior do trabalho das rodadas.
- **Nunca execute `git init` ou `git commit` sem autorização explícita da pessoa.**

#### Verificação do README

Verifique se existe um `README.md` na raiz do projeto.

- **Não existe:** inclua a criação do README no plano. Em projeto novo, ele faz parte da Rodada 0; em codebase existente, faz parte da primeira rodada.
  - Conteúdo mínimo: contexto breve do projeto, pré-requisitos, instalação, execução e reprodução do ambiente de desenvolvimento (passos para configurar o ambiente local do zero).
  - Use o [modelo de README](references/modelos.md#readme-do-projeto) e o [Padrão de comunicação](#padrao-de-comunicacao) desta skill.
- **Existe:** pergunte uma única vez se o README pode ser atualizado a cada rodada com as definições técnicas geradas (dependências, comandos, variáveis de ambiente, decisões de arquitetura).
  - Registre a resposta no `plano.md`, na seção "Documentação".
  - Analise o estilo do README existente: idioma, tom, nomes de seções, formato de comandos e de listas. Toda atualização segue esse estilo, e não o desta skill.
  - Sem autorização, não altere o README; apenas liste no relatório da rodada o que deveria ser documentado.

#### Padrões de código

Pergunte, como uma das perguntas iniciais, quais padrões de código devem ser seguidos. Veja as regras completas em [Padrões de código](#padroes-de-codigo-1).

> Esta skill adota, por padrão, boas práticas como SOLID (cinco princípios de design orientado a objetos), DRY (evitar repetição de lógica) e ausência de dados hard-coded (valores fixos no código). Caso existam padrões próprios da sua equipe ou empresa, informe o caminho do arquivo ou da pasta que os contém.

Opções a oferecer:
1. **Usar os padrões da skill** (recomendado quando não houver padrão próprio).
2. **Informar um caminho** com padrões próprios.

Se a pessoa informar um caminho, pergunte também o modo de aplicação:
- **Complementar** (recomendado): os padrões informados prevalecem, e a skill cobre o que eles não tratam.
- **Substituir:** apenas os padrões informados são usados.

### Fase 2: Planejar

Monte o plano geral usando o modelo em [references/modelos.md](references/modelos.md#plano-geral). Ele deve conter:

- **Objetivo** em uma frase.
- **Mapa de impacto:** quantos arquivos serão tocados e em quais áreas (back-end, front-end, infra, testes, docs). Em projeto novo, a lista de passos.
- **Decisões em aberto:** tudo que a IA teria que assumir. Para cada uma, dê uma recomendação com o motivo e as alternativas. Exemplos: framework, gerenciador de pacotes, banco de dados, CMS ou markdown para o blog, estratégia de estilos, testes.

### Fase 3: Dividir em rodadas

Regras para montar as rodadas:

- Cada rodada entrega **uma funcionalidade** que a pessoa consegue verificar ("a listagem de posts aparece na home", "o formulário salva no banco").
- Em projeto novo, é permitida uma **Rodada 0: fundação** (ambiente, dependências, estrutura). Ela também precisa de algo verificável, por exemplo "o servidor de desenvolvimento sobe e mostra uma página em branco".
- A Rodada 0 inclui a inicialização do repositório Git e do `.gitignore` (lista de arquivos que o Git deve ignorar), caso a pessoa tenha aceitado essa recomendação.
- A Rodada 0 também configura a forma de executar testes do projeto, para que toda rodada seguinte possa ser verificada, incluindo as ferramentas dos tipos de teste escolhidos na Fase 4.
- A Rodada 0 cria o `README.md` quando ele não existir, com os passos para instalar, executar e reproduzir o ambiente de desenvolvimento.
- Mire em rodadas **pequenas o bastante para revisar em uma sentada**: como referência, até ~8 arquivos alterados por rodada. Se passar disso, divida.
- Ordene por dependência: o que é base vem antes.
- Cada rodada lista: funcionalidade, arquivos previstos, decisões que ela depende, critério de pronto.

### Fase 4: Validar com a pessoa

1. Apresente o plano geral e a lista de rodadas.
2. Pergunte se as rodadas fazem sentido (use a ferramenta de pergunta quando existir).
3. Se **não** fizerem sentido, conduza uma sessão de perguntas **rodada a rodada**: para cada rodada, pergunte o que sobra, o que falta, o que deveria ser separado ou juntado. Ajuste e mostre de novo.
4. Feche as **decisões em aberto** de cada rodada (a pessoa escolhe ou aceita a recomendação).
5. Salve o plano aprovado em `docs/rodadas/plano.md` (ou no local que o projeto já usar para docs). Esse arquivo é a fonte da verdade durante a execução.
6. Crie `docs/rodadas/acordos.md` já com as escolhas feitas nas decisões em aberto que afetam **como** o código é escrito (ex.: estratégia de estilos, padrão de testes).
7. Defina os [tipos de testes automatizados](#tipos-de-testes-automatizados) antes da primeira rodada.

Só siga para a Fase 5 depois de um "ok" explícito.

#### Tipos de testes automatizados

Testes unitários (testes isolados de uma única função ou classe) são o padrão da skill e acompanham toda rodada que tenha lógica testável. Os demais tipos são opcionais e dependem da escolha da pessoa.

Use a ferramenta de pergunta com duas perguntas em uma única chamada:

**Pergunta 1 · Tipos de teste** (cabeçalho `Testes`, seleção múltipla)
"Além dos testes unitários, quais tipos de teste devem ser gerados?"

| Opção | Descrição |
|-------|-----------|
| Smoke tests | Verificação rápida de que a aplicação sobe e as funcionalidades críticas respondem. |
| Testes de integração | Verificam módulos funcionando juntos, com dependências reais ou simuladas (banco, APIs, filas). |
| Mutation tests | Alteram o código automaticamente para verificar se os testes existentes detectam a mudança. Medem a qualidade dos testes, mas são mais lentos. |
| Somente unitários | Nenhum tipo adicional. |

**Pergunta 2 · Abrangência** (cabeçalho `Frequência`)
"Esta escolha vale para todas as rodadas?"

| Opção | Comportamento |
|-------|---------------|
| Aplicar a todas as rodadas | A escolha vira acordo e não é perguntada novamente. |
| Perguntar a cada rodada | A Pergunta 1 é repetida no início de cada rodada (Fase 5). |

Regras:
- **Seleção contraditória:** se "Somente unitários" for marcado junto com outro tipo, pergunte qual escolha vale.
- **Ferramentas:** cada tipo escolhido pode exigir ferramentas novas, como Stryker (JavaScript/TypeScript), PIT (Java) ou mutmut (Python) para mutation tests, ou Testcontainers (containers descartáveis para testes) para integração. Essas ferramentas entram nas **decisões em aberto**, com recomendação, e são instaladas somente com aprovação.
- **Configuração:** em projeto novo, a Rodada 0 configura as ferramentas escolhidas. Em codebase existente, a configuração entra na primeira rodada que precisar delas.
- **Tamanho da rodada:** arquivos de teste contam no limite de referência de ~8 arquivos por rodada. Se os testes extras estourarem o limite, informe e proponha dividir a rodada.
- **Mutation tests:** por serem lentos, restrinja a execução aos arquivos alterados na rodada quando a ferramenta permitir.
- **Registro:** salve a escolha no `plano.md`, seção "Testes". Se a escolha for "Aplicar a todas as rodadas", registre-a também como acordo.
- **Mudança de ideia:** a pessoa pode alterar a escolha em qualquer rodada. Atualize o acordo e o plano.

### Fase 5: Executar a rodada

- **Antes de escrever código, releia `docs/rodadas/acordos.md`.** Isso é obrigatório em toda rodada, mesmo na mesma sessão.
- **Testes por rodada:** se a pessoa escolheu "Perguntar a cada rodada" em [Tipos de testes automatizados](#tipos-de-testes-automatizados), repita a Pergunta 1 agora. Inclua a opção de passar a aplicar a escolha a todas as rodadas seguintes.
- Considere os padrões de código ativos, respeitando a [ordem de precedência](#ordem-de-precedencia).
- Anuncie a rodada: número, funcionalidade, arquivos previstos e **quais acordos se aplicam a ela** (ex.: "Serão seguidos A2 (componentes não fazem fetch) e A5 (textos em arquivos de i18n)").
- Implemente **somente** o escopo da rodada, seguindo os acordos.
- Se um acordo parecer não fazer sentido nesta rodada, não o ignore em silêncio: pergunte.
- Se precisar tocar em arquivo fora da lista ou tomar uma decisão não prevista, **pare e pergunte** antes.
- Rode o que for possível para verificar (build, testes, lint, servidor) e anote o resultado real.

### Fase 6: Entregar para revisão

Use o modelo de [relatório de rodada](references/modelos.md#relatorio-de-rodada). As seções seguem **obrigatoriamente esta ordem**:

1. **Decisões tomadas nesta rodada** e o motivo de cada uma.
2. **Acordos aplicados:** quais acordos anteriores foram seguidos e onde.
3. **Verificações:** resultado real de build e testes executados pelo agente (se algo falhou, diga).
4. **Arquivos alterados:** **criados / alterados / removidos**, cada um com uma linha sobre o seu papel e como link clicável.
5. **Ordem sugerida de leitura** (do mais central para o periférico).
6. **Como executar e testar** (obrigatório em toda rodada). Tudo o que for necessário para executar o resultado desta rodada a partir de um terminal limpo, sem depender de memória ou de rodadas anteriores:
   - **Pré-requisitos:** serviços que precisam estar ativos (banco de dados, fila, container) e o comando para iniciá-los.
   - **Variáveis de ambiente:** nome, finalidade e valor de exemplo de cada variável necessária. Nunca exponha segredos reais; use valores fictícios ou indique de onde obtê-los.
   - **Execução:** os comandos exatos, com parâmetros e flags, para instalar dependências novas e iniciar a aplicação. Informe a URL ou a porta onde ela fica disponível.
   - **Exercitar a funcionalidade:** um exemplo concreto de uso do que foi entregue, como uma chamada `curl`, uma página a abrir ou um comando de CLI (interface de linha de comando), com o resultado esperado.
   - **Testes automatizados:** os comandos exatos, prontos para copiar, separados por tipo (unitários, smoke, integração, mutation) conforme os tipos gerados na rodada. Para mutation tests, informe também o score de mutação (percentual de alterações detectadas pelos testes) obtido.
   - **Verificação manual:** os passos e o resultado esperado de cada um.
   - Se a rodada não alterou a forma de executar, repita os comandos mesmo assim. O relatório deve ser autossuficiente.
7. **Pontos de atenção para sua revisão:** trechos que merecem olhar cuidadoso (decisões não óbvias, riscos, limitações, código provisório). Após esta seção, apresente o seletor de encerramento.

**Por que esta ordem:** o contexto (decisões, acordos, verificações) vem primeiro e o que exige ação da pessoa vem por último. Assim, arquivos, testes e pontos de revisão ficam juntos no fim da mensagem, onde a leitura termina, sem necessidade de voltar ao início.

#### Seletor de encerramento da rodada

O relatório termina na seção 7, **sem texto de pedido**. Em seguida, use a ferramenta de pergunta (ex.: `AskUserQuestion`) com as três perguntas abaixo em uma única chamada:

**Pergunta 1 · Revisão** (cabeçalho: `Revisão`)
"Qual é a situação da revisão e dos testes desta rodada?"

| Opção | Descrição |
|-------|-----------|
| Revisei e testei, sem sugestões | Os testes passaram e não há melhorias a propor. |
| Revisei e tenho sugestões | Descreva as sugestões no campo de texto livre ou nas notas. |
| Encontrei uma falha | Descreva a falha observada; ela será corrigida antes de seguir. |
| Ignorar revisão nesta rodada | A rodada segue sem revisão humana; isso fica registrado no plano. |

**Pergunta 2 · Análise crítica** (cabeçalho: `Análise`)
"Deseja uma análise crítica (avaliação do código segundo boas práticas de software) desta rodada?"

| Opção | Descrição |
|-------|-----------|
| Sim, executar análise crítica | Os achados serão apresentados para que você escolha quais aplicar. |
| Não, dispensar | A rodada segue apenas com as suas sugestões, se houver. |

**Pergunta 3 · Próximo passo** (cabeçalho: `Próximo`)
"Após os ajustes desta rodada, como prosseguir?"

| Opção | Descrição |
|-------|-----------|
| Seguir para a próxima rodada | Aplica os ajustes, fecha a rodada (Fase 8) e inicia a seguinte. |
| Pausar após os ajustes | Aplica os ajustes, fecha a rodada e aguarda nova instrução. |

#### Tratamento das respostas

- **Encontrei uma falha:** corrija a falha, entregue um novo relatório e repita o seletor. A rodada não avança com falha conhecida.
- **Revisei e tenho sugestões:** aplique as sugestões na Fase 8. Se a pessoa também pediu análise, execute a Fase 7 antes e apresente sugestões e achados juntos.
- **Análise crítica = Sim:** execute a Fase 7. A decisão sobre quais achados aplicar continua sendo da pessoa, mesmo que a Pergunta 3 indique seguir.
- **Ignorar revisão:** registre no `plano.md` que a rodada foi fechada sem revisão humana.
- **Seguir para a próxima rodada:** essa resposta não dispensa as confirmações da Fase 8 (redação de acordos, trecho do README, autorização de commit). Ela apenas evita uma pergunta extra para iniciar a rodada seguinte.
- **Sem ferramenta de pergunta:** apresente as três perguntas como listas numeradas em texto e peça a resposta no formato `1b, 2a, 3a`.

A verificação pela própria pessoa é parte do processo, mesmo que os testes já tenham sido executados pelo agente. Se a pessoa relatar falha, corrija antes de fechar a rodada.

### Fase 7: Análise crítica

Faça quando a pessoa disser que não sabe o que melhorar, pedir a análise, ou aceitar a oferta.

- Siga o checklist de [references/analise-critica.md](references/analise-critica.md), combinado com os padrões informados pela pessoa conforme o modo escolhido (complementar ou substituir).
- Analise **apenas os arquivos da rodada** (e os pontos de contato diretos com o resto do código).
- **Primeiro, confira os acordos:** a rodada respeitou tudo que está em `acordos.md`? Violação de acordo é achado de prioridade alta.
- Não repita achados que a pessoa já recusou de propósito em rodadas anteriores.
- Para cada achado: o problema, onde (arquivo e linha), por que importa (em linguagem simples), a sugestão concreta e a prioridade (alta, média, baixa).
- Não aplique nada sozinho. Pergunte quais achados a pessoa quer aplicar.
- Seja honesto: se a rodada estiver boa, diga isso. Não invente problema para preencher lista.

### Fase 8: Fechar a rodada

- Aplique as melhorias escolhidas pela pessoa (sugestões dela e/ou achados da análise).
- Mostre de novo a lista de arquivos tocados nessa etapa de ajuste.
- **Registre os acordos:** transforme cada decisão da pessoa nesta rodada (melhorias aceitas, achados recusados de propósito, preferências) em acordo no `docs/rodadas/acordos.md`, no padrão formal e enxuto. Mostre os acordos novos para a pessoa confirmar a redação antes de salvar.
- **Verifique a consistência:** execute a verificação de consistência descrita em [Acordos entre rodadas](#acordos-entre-rodadas) sobre o conjunto completo de acordos ativos. Apresente o resultado à pessoa, mesmo quando não houver inconsistências.
- **Retroatividade:** se um acordo novo também se aplica ao código de rodadas anteriores, pergunte se a pessoa quer ajustar agora, deixar para uma rodada própria de ajuste, ou aplicar só daqui para frente. Registre a escolha.
- Registre no `docs/rodadas/plano.md`: status da rodada, decisões finais, acordos criados e **o que a pessoa aprendeu** (1 a 3 frases).
- **Atualize o README:** se a rodada gerou definições técnicas novas (dependência, comando, variável de ambiente, porta, serviço externo, decisão de arquitetura), atualize o README.
  - Faça isso apenas se o README foi criado pela skill ou se a atualização foi autorizada.
  - Preserve o estilo existente, ou siga o Padrão de comunicação quando o README tiver sido criado pela skill.
  - Mostre à pessoa o trecho alterado antes de salvar.
  - O README atualizado entra no commit da rodada.
- **Confirme os testes:** após aplicar as melhorias, recomende que a pessoa execute os testes novamente. A rodada só é fechada após a confirmação de que a funcionalidade está verificada, ou após a pessoa declarar explicitamente que dispensa a verificação.
- **Sugira o commit:** com a rodada verificada, recomende registrar a implementação em um commit. Proponha uma mensagem no formato `<tipo>: <descrição>` (ex.: `feat: listagem de posts na home`) e liste os arquivos que entrarão nele. Peça a autorização por seletor (cabeçalho `Commit`, opções "Realizar o commit agora" e "Não realizar; farei manualmente"). Execute o commit apenas com autorização explícita; caso contrário, apenas informe o comando.
- **Sem Git:** se a pessoa optou por não usar Git, informe em uma frase que esta rodada não possui ponto de restauração.
- Pergunte se pode seguir para a próxima rodada. Se o plano precisar mudar por causa do que se aprendeu, ajuste as próximas rodadas e valide de novo.

### Fase 9: Encerrar

Quando todas as rodadas terminarem, entregue um resumo final:

- O que foi construído, rodada por rodada.
- Mapa dos arquivos principais e o papel de cada um.
- Decisões de arquitetura tomadas e por quê.
- Lista final de acordos, e a pergunta sobre quais devem virar convenção permanente em `AGENTS.md`/`CLAUDE.md`.
- Pontos de atenção e próximos passos sugeridos.

## Retomada entre sessões

Se `docs/rodadas/plano.md` já existir ao ativar a skill, leia o plano **e** o `docs/rodadas/acordos.md`, releia a fonte de padrões de código registrada no plano (ela pode ter mudado), execute a verificação de consistência dos acordos, informe em que rodada o trabalho parou e quantos acordos estão ativos, e pergunte se deve continuar dali.

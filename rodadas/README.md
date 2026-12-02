# rodadas

Skill para desenvolver software com IA generativa **em rodadas pequenas, com uma pessoa revisando cada etapa**.

> [!IMPORTANT]
> **Esta skill é só para processos com humano no loop.**
>
> Ela foi feita para quem quer acompanhar, revisar e entender o que a IA está produzindo. Ela pausa ao fim de cada rodada e espera a sua revisão.
>
> **Não use em processos 100% automatizados** (CI, pipelines, execuções headless, agentes rodando sem supervisão, "faça tudo sem me perguntar"). Nesses casos ela não cumpre o objetivo dela, e a própria skill vai avisar e se recusar a seguir.

## O problema

Uma sessão com IA pode alterar dezenas de arquivos em várias frentes (back-end, front-end, infra) de uma só vez. Revisar tudo isso custa muita energia, e muitas decisões (stack, bibliotecas, estrutura, onde mora o conteúdo) acabam sendo tomadas pela IA sem que ninguém perceba, principalmente quando a especificação é vaga ou a pessoa tem pouca experiência.

## A proposta

Dividir o trabalho em **rodadas**. Cada rodada entrega **uma funcionalidade** que dá para ver ou testar. Entre uma rodada e outra, a pessoa revisa, sugere melhorias e aprende.

```
Entender → Planejar → Dividir em rodadas → Validar com você
   └─▶ para cada rodada:
         Ler acordos → Executar → Entregar arquivos e testes → (Análise crítica) → Registrar acordos → Confirmar testes → Sugerir commit
   └─▶ Resumo final
```

## Padrões de código

### Conjunto mínimo da skill

A skill traz um conjunto mínimo de padrões de código, usado para escrever o código e na análise crítica de cada rodada. Ele está em [references/analise-critica.md](references/analise-critica.md) e cobre:

| Padrão | O que verifica |
|--------|----------------|
| Separação de responsabilidades | Cada arquivo ou módulo tem um único motivo para mudar. |
| Funções enxutas | Cada método resolve uma única tarefa e é fácil de testar de forma unitária, sem fragmentar o código em métodos triviais. |
| Guard clauses e early returns | Verificações no início da função com retorno antecipado, em vez de `if/else` aninhados. |
| SOLID | Os cinco princípios de design orientado a objetos, aplicados com bom senso. |
| Baixo acoplamento | Módulos dependem pouco uns dos outros e, quando dependem, por meio de interfaces. |
| DRY | Lógica, validações e constantes não se repetem. |
| Nomes semânticos | Nomes ligados ao problema resolvido e nenhuma variável de uma única letra. |
| Comentários objetivos | Apenas uso do método, parâmetros e exemplos de retorno, em blocos de até 10 linhas. |
| Dados fixos e magic numbers | Valores fixos em configuração, enums ou constantes nomeadas, nunca números ou textos soltos no código. |
| Algoritmos adequados | Percurso de árvores com o algoritmo certo, para reduzir a complexidade ciclomática. |
| Manutenção e boas práticas gerais | Testes, tratamento de erros, segurança básica, acessibilidade, performance óbvia e dependências desnecessárias. |

Esse conjunto é propositalmente mínimo. Ele serve como base para quem não tem padrões próprios, e não substitui o guia de estilo de uma equipe.

### Padrão externo junto com a skill

Se a sua equipe ou empresa já tem padrões de desenvolvimento, eles podem ser usados junto com a skill. Informe o caminho na pergunta inicial ou já no pedido:

```
/rodadas Implementar a spec em docs/specs/checkout.md. Padrões de código em ~/empresa/padroes/
```

O caminho pode apontar para:
- um arquivo (`.md`, `.txt`, guia de estilo);
- uma pasta de `.md`, inclusive uma pasta com outras skills de padrões de código;
- o `AGENTS.md`, `CLAUDE.md` ou `CONTRIBUTING.md` de outro repositório.

A skill lê o padrão externo antes do plano e mostra um resumo das regras principais para você confirmar. A partir daí, o padrão externo vale na escrita do código, na análise crítica e na verificação dos acordos, e cada problema apontado indica de qual padrão veio a regra.

Há dois modos de uso:

| Modo | Comportamento |
|------|---------------|
| Complementar (recomendado) | O padrão externo prevalece, e o conjunto mínimo da skill cobre o que ele não trata. |
| Substituir | Somente o padrão externo é usado. |

Quando duas regras tratam do mesmo assunto, vale esta ordem:

1. acordos das rodadas;
2. padrão externo;
3. convenções do projeto (`AGENTS.md`, linters);
4. conjunto mínimo da skill.

Se o padrão externo entrar em conflito com as convenções do projeto, a skill não escolhe sozinha: ela pergunta qual vale.

## Etapas da Skill

1. **Plano primeiro.** A skill lê o pedido (spec, PRD ou prompt), mapeia quantos arquivos serão tocados (codebase existente) ou quais passos são necessários (projeto novo) e lista as **decisões em aberto** com uma recomendação para cada.
2. **Rodadas.** O plano é dividido em rodadas, uma funcionalidade por rodada, pequenas o bastante para revisar de uma vez.
3. **Validação.** Você aprova as rodadas. Se algo não fizer sentido, a skill conduz perguntas rodada a rodada até fechar.
4. **Execução controlada.** Só o escopo da rodada é implementado. Qualquer desvio vira pergunta.
5. **Revisão.** Ao fim da rodada você recebe a lista de arquivos criados, alterados e removidos, a ordem sugerida de leitura e como testar.
6. **Análise crítica.** Se você não souber o que melhorar, a skill analisa a rodada considerando separação de responsabilidades, SOLID, repetição de código, legibilidade, facilidade de manutenção, dados hard-coded e boas práticas gerais. Você escolhe o que aplicar.
7. **Acordos acumulados.** Tudo que você decide ao fim de uma rodada (melhorias aceitas, sugestões recusadas de propósito, preferências) vira um **acordo** em `docs/rodadas/acordos.md`. Toda rodada seguinte relê esses acordos antes de escrever código, diz quais está aplicando, e a análise crítica confere se foram respeitados. Assim o que você ensinou na rodada 1 já vale na rodada 2.
8. **Consistência dos acordos.** A cada rodada, todos os acordos ativos são comparados entre si e com o `AGENTS.md`/`CLAUDE.md`, em busca de contradições, sobreposições, ambiguidades e regras obsoletas. O resultado é sempre apresentado, mesmo quando não há inconsistências.
9. **Comunicação formal e enxuta.** Todo texto devolvido ao usuário, inclusive os acordos, usa registro formal e parágrafos de no máximo 2 frases. Termos técnicos recebem uma definição mínima na primeira aparição.
10. **Idioma definido logo no início.** A primeira pergunta da skill é em qual idioma escrever o código (nomes e comentários) e a documentação (README, docs, commits): português ou inglês. Em projetos existentes, ela recomenda o idioma que o projeto já usa.
11. **Git desde o início.** Antes da primeira rodada, a skill verifica se o diretório é um repositório Git e recomenda inicializá-lo se não for. Se você recusar, ela explica os riscos (não poder voltar a uma rodada anterior, perder funcionalidades) e pede confirmação.
12. **Tipos de teste à sua escolha.** Além dos testes unitários, a skill pergunta se você quer smoke tests, testes de integração ou mutation tests, e se essa escolha vale para todas as rodadas ou deve ser perguntada a cada rodada.
13. **Testes e commit a cada rodada.** Toda rodada termina com os comandos de teste para você executar e verificar a funcionalidade. Depois da verificação, a skill sugere um commit com mensagem proposta e só o executa com a sua autorização.
14. **README do projeto.** Se o projeto não tiver README, a skill cria um README curto com contexto, instalação, execução e preparação do ambiente de desenvolvimento. Se já existir, ela pede uma vez a sua autorização para atualizá-lo a cada rodada, seguindo o estilo que já existe nele.
15. **Aprendizado registrado.** Plano, decisões e aprendizados ficam em `docs/rodadas/plano.md`, o que também permite retomar o trabalho em outra sessão.

## Como usar

Instale a pasta `rodadas/` no diretório de skills do seu agente (no Claude Code: `~/.claude/skills/rodadas` ou `.claude/skills/rodadas` no projeto) e peça algo como:

```
/rodadas Quero uma landing page com uma seção de blog. Segue o PRD: ...
```

ou

```
Use a skill rodadas para implementar a spec em docs/specs/checkout.md
```

## Skill irmã: entender

Para apenas entender um projeto existente, sem alterar código, use a skill [`entender`](../entender/README.md). Ela gera um quick setup (como instalar e subir a aplicação) ou explica um fluxo ou camada específica com leitura mínima de código.

## Estrutura

```
rodadas/
├── SKILL.md                     # instruções para o agente
├── README.md                    # este arquivo
└── references/
    ├── analise-critica.md       # checklist da análise crítica
    └── modelos.md               # modelos do plano e do relatório de rodada
```

## Quando não usar

- Execução automatizada, sem pessoa respondendo.
- Correções triviais de uma linha (o processo de rodadas seria mais pesado que a tarefa).
- Quando você quer explicitamente receber tudo pronto de uma vez.

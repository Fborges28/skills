# Skills

Skills para desenvolver software com IA generativa **mantendo uma pessoa no loop**: quem usa entende, revisa e decide sobre o que a IA produz.

## O problema

Uma sessão com IA pode alterar dezenas de arquivos de uma só vez, em várias frentes (back-end, front-end, infraestrutura). Revisar esse volume gera uma carga cognitiva alta, e muitas decisões acabam sendo tomadas pela IA sem que ninguém perceba.

O mesmo vale para entender um projeto existente. Ler o repositório inteiro é lento e caro, e a resposta costuma ser genérica demais para ajudar.

Estas skills dividem o trabalho em partes pequenas, fazem perguntas antes de agir e explicam o que foi feito.

## Skills

| Skill | Para quê | Altera código? |
|-------|----------|----------------|
| [`rodadas`](rodadas/README.md) | Construir ou alterar software em rodadas: uma funcionalidade por vez, com revisão, análise crítica e commit ao fim de cada rodada. | Sim |
| [`entender`](entender/README.md) | Entender um projeto existente: guia rápido para subir a aplicação, ou explicação de um fluxo ou camada com diagrama. | Não |

### rodadas

```
/rodadas Quero uma landing page com uma seção de blog. Segue o PRD: ...
```

- Planeja antes de codar e lista as decisões que a IA tomaria sozinha.
- Divide o trabalho em rodadas, cada uma entregando uma funcionalidade verificável.
- Ao fim de cada rodada, entrega:
  - os arquivos alterados;
  - como executar e testar;
  - os pontos de atenção para a sua revisão.
- Registra as suas decisões como **acordos**, que passam a valer nas rodadas seguintes.
- Aceita padrões de código próprios da sua equipe no lugar dos padrões da skill (SOLID, DRY, sem dados hard-coded).

### entender

```
/entender Estou começando neste projeto. Como subo a aplicação?
/entender Como funciona o fluxo de criação de pedidos?
```

- Faz perguntas delimitadas antes de ler e nunca lê o código-fonte inteiro.
- Escolhe o diagrama pelo tipo da pergunta: fluxograma, sequência, C4, entidade-relacionamento ou estados.
- Sempre oferece salvar o resultado em `docs/`.

## Só para processos com humano no loop

Estas skills pausam para perguntar e esperam a sua revisão. **Não servem para pipelines 100% automatizados**, como CI, execuções headless ou agentes sem supervisão. Nesses casos, a skill `rodadas` informa que não se aplica e não prossegue.

## Instalação

As skills seguem o formato Agent Skills (uma pasta com um `SKILL.md`) e podem ser instaladas pela CLI [`skills`](https://skills.sh/), sem clonar o repositório.

```bash
# Ver as skills disponíveis neste repositório
npx skills add Fborges28/skills --list

# Instalar
npx skills add Fborges28/skills
```

Para ver todas as opções de instalação, como escolher uma skill específica ou o agente de destino, use `npx skills add --help`.

### Atualizar

```bash
npx skills check    # verifica se há atualizações
npx skills update   # atualiza as skills instaladas
```

### Para quem desenvolve as skills

Se você vai editar as skills, clone o repositório e use links simbólicos. Assim, cada alteração vale imediatamente, sem reinstalar. O exemplo abaixo é para o Claude Code.

```bash
git clone https://github.com/Fborges28/skills.git
cd skills

ln -s "$PWD/rodadas"  ~/.claude/skills/rodadas
ln -s "$PWD/entender" ~/.claude/skills/entender
```

Para instalar em um projeto específico, use `.claude/skills/` dentro do projeto em vez de `~/.claude/skills/`.

Não combine os dois métodos para a mesma skill. Links manuais com o mesmo nome entram em conflito com a instalação pela CLI.

## Uso com outros agentes

As skills seguem o padrão aberto Agent Skills e funcionam também no **Gemini CLI** (Google) e no **Codex** (OpenAI). Os dois leem a pasta `.agents/skills/`, um diretório compartilhado entre agentes.

### Instalação pela CLI

Use a opção `-a` (ou `--agent`) para escolher o agente de destino:

```bash
npx skills add Fborges28/skills -a gemini-cli
npx skills add Fborges28/skills -a codex

# Mais de um agente de uma vez
npx skills add Fborges28/skills -a claude-code -a gemini-cli -a codex
```

### Instalação manual

| Agente | Pasta do usuário (todas as sessões) | Pasta do projeto |
|--------|-------------------------------------|------------------|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Gemini CLI | `~/.gemini/skills/` ou `~/.agents/skills/` | `.gemini/skills/` ou `.agents/skills/` |
| Codex | `~/.agents/skills/` | `.agents/skills/` |

Para usar o mesmo clone no Gemini CLI e no Codex, crie os links em `~/.agents/skills/`:

```bash
mkdir -p ~/.agents/skills
ln -s "$PWD/rodadas"  ~/.agents/skills/rodadas
ln -s "$PWD/entender" ~/.agents/skills/entender
```

No Gemini CLI, também é possível usar `gemini skills link "$PWD"` para criar os links automaticamente.

### Como acionar

| Agente | Verificar se a skill foi encontrada | Acionar |
|--------|-------------------------------------|---------|
| Claude Code | `/skills` | `/rodadas <pedido>` ou `/entender <pedido>` |
| Gemini CLI | `/skills list` | Peça pelo nome: "Use a skill rodadas para implementar este PRD". |
| Codex | `/skills` | Peça pelo nome: "Use a skill entender para explicar o fluxo de pedidos". |

Os três agentes também acionam a skill automaticamente quando o pedido corresponde à descrição dela, por exemplo "estou começando neste projeto, como subo a aplicação?".

### Diferenças de comportamento

- **Seletores de opções:** as skills usam a ferramenta de perguntas do agente quando ela existe. Sem essa ferramenta, as mesmas perguntas aparecem como listas numeradas, e você responde no formato `1a, 2b`.
- **`allowed-tools`:** o campo do `SKILL.md` que limita as ferramentas é específico do Claude Code. Os outros agentes o ignoram e seguem as próprias regras de permissão.
- **Diagramas:** os diagramas Mermaid da skill `entender` são texto e funcionam em qualquer agente. A visualização depende do editor ou do GitHub.

Os caminhos e comandos de outros agentes mudam com frequência. Em caso de divergência, consulte a documentação oficial do [Gemini CLI](https://geminicli.com/docs/cli/skills/) e do [Codex](https://developers.openai.com/codex/skills).

## Estrutura

```
skills/
├── rodadas/
│   ├── SKILL.md                  # instruções para o agente
│   ├── README.md                 # documentação da skill
│   └── references/
│       ├── analise-critica.md    # checklist de boas práticas
│       └── modelos.md            # modelos de plano, acordos e relatórios
└── entender/
    ├── SKILL.md
    ├── README.md
    └── references/
        ├── diagramas.md          # diagrama por tipo de pergunta
        └── modelo-quick-setup.md # formato do guia rápido
```

## Idioma

As skills e os textos que elas produzem estão em português, em registro formal e com parágrafos curtos.

## Licença

[GPL-3.0](LICENSE)

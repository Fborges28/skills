# Modelos

## Plano geral

Salvo em `docs/rodadas/plano.md`.

```markdown
# Plano: <nome da tarefa>

Origem: <PRD, spec, prompt, link>
Cenário: <codebase existente | projeto novo>
Iniciado em: <data>

## Objetivo
<uma frase>

## Idioma
- Código (identificadores e comentários): <português | inglês>
- Documentação (README, docs técnicos, commits): <português | inglês>
- Observação: <ex.: código existente já estava em inglês>

## Testes
- Unitários: sempre que houver lógica testável
- Tipos adicionais: <smoke | integração | mutation | nenhum>
- Frequência: <aplicar a todas as rodadas | perguntar a cada rodada>
- Ferramentas: <ex.: Vitest, Testcontainers, Stryker>

## Controle de versão
- Repositório Git: <sim | inicializado na Rodada 0 | não, por decisão da pessoa em <data>>
- Riscos aceitos (se sem Git): impossibilidade de retornar a rodadas anteriores e risco de perda de funcionalidades.

## Padrões de código
- Fonte: <padrões da skill | caminho informado, ex.: ~/empresa/padroes/>
- Modo: <complementar | substituir | n/a>
- Regras principais identificadas:
  1. <regra>
  2. <regra>
- Conflitos com convenções do projeto: <nenhum | lista e resolução>

## Documentação
- README: <criado pela skill na Rodada <n> | existente, atualização autorizada | existente, atualização não autorizada>
- Estilo a seguir: <padrão da skill | estilo do README existente: idioma, tom, nomes de seções>


## Mapa de impacto
| Área       | Arquivos estimados | Observação |
|------------|--------------------|------------|
| Front-end  | 6                  | ...        |
| Back-end   | 4                  | ...        |
| Testes     | 3                  | ...        |
| Total      | 13                 |            |

(Em projeto novo: lista numerada de passos.)

## Decisões em aberto
| # | Decisão | Recomendação | Motivo | Alternativas | Escolha |
|---|---------|--------------|--------|--------------|---------|
| D1 | Onde fica o conteúdo do blog | Arquivos Markdown no repo | Simples, sem servidor extra | CMS headless, banco | (pendente) |

## Rodadas
| # | Funcionalidade | Arquivos previstos | Depende de | Critério de pronto | Status |
|---|----------------|--------------------|------------|--------------------|--------|
| 0 | Fundação do projeto | ~5 | D2 (framework), D3 (gerenciador de pacotes) | `npm run dev` abre página em branco | pendente |
| 1 | Home com hero | ~4 | 0 | Hero aparece com texto e CTA | pendente |

## Registro das rodadas

### Rodada <n>: <funcionalidade>
- Status: concluída
- Arquivos: <lista>
- Decisões: <lista>
- Melhorias aplicadas: <lista>
- Acordos criados: <A4 · resumo>, <A5 · resumo>
- Aprendizados: <1 a 3 frases>
```

## Acordos

Salvo em `docs/rodadas/acordos.md`. Lido antes de toda execução e toda análise crítica.

```markdown
# Acordos

Regras decididas ao longo das rodadas. Aplicam-se a todas as rodadas seguintes.

## Ativos

| # | Resumo | Acordo | Tipo | Origem | Motivo | Retroativo |
|---|--------|--------|------|--------|--------|------------|
| A1 | Valores de negócio em `config/` | Valores de negócio (preços, limites) devem residir em `config/`, nunca em componentes. | hard-coded | Rodada 1, análise crítica | Permite alterar valores sem modificar a interface. | Aplicado na rodada 1 |
| A2 | Componentes não fazem fetch | Componentes não realizam fetch (requisição de dados à rede); os dados são fornecidos por `services/`. | responsabilidade | Rodada 2, sugestão da pessoa | Permite testar a interface sem acesso à rede. | Somente rodadas futuras |
| A3 | Duplicação entre cards aceita | A duplicação entre `PostCard` e `ProjectCard` é aceita. | recusa | Rodada 2, análise crítica | Os componentes tendem a divergir. | n/a |

Regras de redação:
- Uma frase por acordo e uma frase por motivo, em registro formal.
- O resumo tem até 12 palavras e é o texto usado sempre que o acordo for citado por ID.
- Termos técnicos com definição mínima entre parênteses na primeira aparição no arquivo.

Tipos sugeridos: arquitetura, responsabilidade, hard-coded, nomes, estilo, testes, dependências, recusa.

## Substituídos

| # | Acordo antigo | Substituído por | Quando | Motivo |
|---|---------------|-----------------|--------|--------|

## Última verificação de consistência

- Rodada: <n>
- Resultado: <nenhuma inconsistência | lista de inconsistências e resolução adotada>
```

## Relatório de rodada

Mensagem entregue à pessoa ao fim da Fase 5. A ordem das seções é obrigatória: contexto primeiro, ações da pessoa por último.

O relatório termina na seção 7, sem texto de pedido. Logo após, é apresentado o seletor de encerramento da rodada descrito na Fase 6 do `SKILL.md` (revisão, análise crítica, próximo passo).

````markdown
## Rodada <n> concluída: <funcionalidade>

### 1. Decisões tomadas nesta rodada
- D3 · <resumo da decisão>: <o que foi escolhido e motivo>
- <decisão sem ID>: <motivo>

### 2. Acordos aplicados
- A1 · <resumo do acordo>: <onde foi seguido>

### 3. Verificações
- Build: <ok | falhou: detalhe>
- Testes: <ok | falhou: detalhe | não há>

### 4. Arquivos alterados
**Criados**
- [caminho/arquivo.ext](caminho/arquivo.ext): papel em uma linha

**Alterados**
- [caminho/arquivo.ext](caminho/arquivo.ext): o que mudou

**Removidos**
- caminho/arquivo.ext: por quê

### 5. Ordem sugerida de leitura
1. <arquivo central>
2. ...

### 6. Como executar e testar
**Pré-requisitos**
```bash
<comando para iniciar serviços necessários, ex.: docker compose up -d postgres>
```

**Variáveis de ambiente**
| Variável | Finalidade | Valor de exemplo |
|----------|------------|------------------|
| <DATABASE_URL> | <conexão com o banco> | <postgres://user:pass@localhost:5432/app> |

**Execução**
```bash
<instalação de dependências novas, ex.: npm install>
<comando de inicialização com parâmetros, ex.: PORT=3000 npm run dev>
```
Disponível em: <http://localhost:3000>

**Exercitar a funcionalidade**
```bash
<exemplo concreto, ex.: curl -X POST http://localhost:3000/tasks -H "Content-Type: application/json" -d '{"title":"Exemplo"}'>
```
Resultado esperado: <ex.: status 201 e o JSON da tarefa criada>

**Testes automatizados** (inclua apenas os tipos gerados nesta rodada)
```bash
<unitários, ex.: npm test>
<smoke, ex.: npm run test:smoke>
<integração, ex.: npm run test:integration>
<mutation, ex.: npx stryker run --mutate "src/services/task.service.ts">
```
Score de mutação: <percentual, se houver mutation tests>

**Verificação manual**
1. <passo>: <resultado esperado>
2. <passo>: <resultado esperado>

### 7. Pontos de atenção para sua revisão
- [caminho/arquivo.ext:linha](caminho/arquivo.ext#Llinha): <o que observar e por quê>
````

## Fechamento de rodada

Mensagem entregue à pessoa ao fim da Fase 8.

````markdown
## Rodada <n> pronta para fechamento

### Verificação
- Testes executados pela pessoa: <confirmado | dispensado explicitamente>

### README
- <seções atualizadas | sem alterações nesta rodada | atualização não autorizada: itens que deveriam ser documentados>

### Commit sugerido
Recomenda-se registrar esta rodada em um commit (ponto de restauração no histórico do Git).

Mensagem proposta: `feat: <descrição da funcionalidade>`

Arquivos incluídos:
- <arquivo>

```bash
git add <arquivos>
git commit -m "feat: <descrição>"
```

(Seletor `Commit`: "Realizar o commit agora" | "Não realizar; farei manualmente")

(Sem Git: "Esta rodada não possui ponto de restauração, conforme decisão registrada no plano.")
````

Todo o relatório segue o padrão de comunicação da skill: registro formal, parágrafos de no máximo 2 frases e termos técnicos definidos na primeira aparição.

## Verificação de consistência dos acordos

Mensagem entregue à pessoa na Fase 8, antes de salvar os acordos novos.

```markdown
### Verificação de consistência dos acordos

Foram comparados <n> acordos ativos entre si e com o `AGENTS.md`/`CLAUDE.md`.

| Tipo | Acordos envolvidos | Descrição | Resolução proposta |
|------|--------------------|-----------|--------------------|
| Contradição | A2 (componentes não fazem fetch), A6 (páginas podem buscar dados) | A6 permite fetch em componentes de página, o que contraria A2. | Restringir A6 a páginas de servidor ou substituir A2. |

(Se não houver inconsistências: "Nenhuma inconsistência foi encontrada entre os acordos ativos.")
```

## README do projeto

Usado apenas quando o projeto não possui README. Segue o padrão de comunicação da skill: registro formal, parágrafos de no máximo 2 frases e termos técnicos definidos na primeira aparição.

````markdown
# <Nome do projeto>

<O que o projeto é e para quem serve, em até 2 frases.>

## Tecnologias
- <linguagem/framework e versão>
- <banco de dados, serviços externos>

## Pré-requisitos
- <ferramenta> <versão mínima>

## Instalação
```bash
git clone <url>
cd <pasta>
<comando de instalação de dependências>
```

## Configuração do ambiente
1. Copie `.env.example` para `.env` (arquivo de variáveis de ambiente, configurações que variam por máquina).
2. Preencha as variáveis:

| Variável | Descrição | Exemplo |
|----------|-----------|---------|
| <NOME> | <para que serve> | <valor> |

## Execução
```bash
<comando para iniciar em modo de desenvolvimento>
```
Acesse <url local>.

## Testes
```bash
<comando de testes>
```

## Estrutura
| Pasta | Conteúdo |
|-------|----------|
| <pasta/> | <papel> |
````

Seções sem conteúdo real são omitidas. Cada rodada acrescenta apenas o que mudou: novas dependências, variáveis, comandos ou pastas.

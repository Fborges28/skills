# Checklist de análise crítica

Este é o **padrão default** da skill. Ele pode ser complementado ou substituído pelos padrões de código informados pela pessoa (ver seção "Padrões de código" do `SKILL.md`).

- **Modo complementar:** as regras da pessoa prevalecem, e este checklist cobre o que elas não tratam.
- **Modo substituir:** apenas as regras da pessoa são usadas, mantendo o item 0 e o formato dos achados.

Use ao fim de uma rodada, sobre os arquivos que ela criou ou alterou. Para cada item, responda com evidência (arquivo e linha). Item sem problema não precisa aparecer no relatório.

## 0. Acordos anteriores

- Leia `docs/rodadas/acordos.md` antes de tudo.
- A rodada respeitou cada acordo ativo? Violação é prioridade alta.
- Não sugira de novo o que está registrado como recusa.

## 1. Separação de responsabilidades

- Cada arquivo, módulo ou componente tem um motivo só para mudar?
- Regras de negócio estão misturadas com UI, acesso a banco, chamadas HTTP ou formatação?
- Há funções longas fazendo várias coisas que poderiam ser separadas?

## 2. Princípios SOLID

- **S (Responsabilidade única):** a classe ou função faz uma coisa só?
- **O (Aberto/fechado):** para adicionar um caso novo é preciso editar um `if/switch` gigante, ou dá para estender?
- **L (Substituição de Liskov):** subtipos e implementações respeitam o contrato da interface?
- **I (Segregação de interface):** interfaces obrigam quem implementa a ter métodos que não usa?
- **D (Inversão de dependência):** o código de alto nível depende de detalhes concretos (um banco, uma API específica) em vez de abstrações?

Aplique com bom senso: em código pequeno, abstração demais também é problema. Aponte excesso de abstração quando houver.

## 3. Repetição (DRY)

- Há blocos de lógica, estilos, validações ou constantes duplicados?
- A duplicação é real (mesma regra) ou só parecida (regras diferentes que podem divergir)? Só sugira extrair a real.

## 4. Legibilidade

- Nomes de variáveis, funções e arquivos dizem o que fazem?
- O fluxo é fácil de seguir (guard clauses, pouco aninhamento)?
- Comentários explicam o porquê, não o óbvio?
- Formatação e estilo seguem o padrão do projeto?

## 5. Manutenção

- Seria fácil mudar uma regra sem quebrar outras?
- O acoplamento entre módulos é baixo?
- Há testes cobrindo o comportamento principal da rodada?
- Erros são tratados e logados de forma útil?

## 6. Dados hard-coded

- Textos, URLs, chaves, limites, listas de opções ou conteúdo estão fixos no código?
- Deveriam estar em configuração, variável de ambiente, enum, constante nomeada, banco ou arquivo de conteúdo?
- Há segredos (tokens, senhas) no código? Isso é prioridade alta.

## 7. Boas práticas gerais

- Segurança básica: validação de entrada, escape de saída, permissões.
- Acessibilidade básica em UI: semântica, rótulos, foco, contraste.
- Performance óbvia: consultas em loop, renderizações desnecessárias, arquivos grandes carregados sem necessidade.
- Dependências: alguma foi adicionada sem necessidade real?

## Formato de cada achado

```
### [prioridade] Título curto
- Onde: caminho/do/arquivo.ext:linha
- Problema: o que está acontecendo
- Por que importa: consequência prática, em linguagem simples
- Sugestão: mudança concreta
- Princípio: (SRP, DRY, hard-coded, legibilidade...)
- Fonte: (Acordo A2 · componentes não fazem fetch | Padrão da pessoa, seção X | Convenção do projeto | Padrão da skill)
```

Ordene por prioridade (alta, média, baixa). Termine perguntando quais achados aplicar.

## Redação

A análise segue o padrão de comunicação da skill. Cada campo do achado ocupa no máximo 2 frases, em registro formal, e todo princípio ou termo técnico recebe definição mínima entre parênteses na primeira aparição, por exemplo "DRY (princípio de evitar repetição de lógica)".

# Checklist de análise crítica

Este é o **padrão default** da skill. Ele pode ser complementado ou substituído pelos padrões de código informados pela pessoa (ver seção "Padrões de código" do `SKILL.md`).

- **Modo complementar:** as regras da pessoa prevalecem, e este checklist cobre o que elas não tratam.
- **Modo substituir:** apenas as regras da pessoa são usadas, mantendo o item 0 e o formato dos achados.

Regras marcadas como **Regra** são obrigatórias por padrão; as perguntas abaixo delas orientam a verificação.

Use ao fim de uma rodada, sobre os arquivos que ela criou ou alterou. Para cada item, responda com evidência (arquivo e linha). Item sem problema não precisa aparecer no relatório.

## 0. Acordos anteriores

- Leia `docs/rodadas/acordos.md` antes de tudo.
- A rodada respeitou cada acordo ativo? Violação é prioridade alta.
- Não sugira de novo o que está registrado como recusa.

Exemplos de nomes neste checklist estão em português; aplique-os no idioma de código escolhido na Fase 1 (ver `plano.md`, seção "Idioma").

Os itens 1 a 10 valem tanto para **escrever** o código (Fase 5) quanto para **analisá-lo** (Fase 7).

## 1. Separação de responsabilidades

- Cada arquivo, módulo ou componente tem um motivo só para mudar?
- Regras de negócio estão misturadas com UI, acesso a banco, chamadas HTTP ou formatação?

## 2. Funções e métodos enxutos

- **Regra:** cada função ou método resolve uma única tarefa, pequena o bastante para ser testada de forma unitária (teste isolado de uma única unidade de código).
- A função pode ser testada sem preparar muito contexto ou simular muitas dependências?
- Há funções longas fazendo várias coisas que poderiam ser separadas?

**Bom senso: não fragmentar demais.** Enxuto não significa criar um método para cada linha.

Extraia um método apenas quando houver ao menos um destes ganhos:
- **Reuso:** o trecho é usado em mais de um lugar.
- **Teste:** o trecho contém uma regra de negócio que merece teste próprio.
- **Leitura:** o nome do método explica uma intenção que o código inline não deixa clara.
- **Tamanho:** a função original mistura etapas distintas e ficou difícil de acompanhar.

Não extraia quando:
- o método novo teria uma ou duas linhas triviais (ex.: `return a + b`, um getter, um repasse direto);
- a leitura passaria a exigir pular entre vários arquivos ou métodos para entender um fluxo simples;
- o método só seria chamado uma vez e o nome não acrescenta significado ao trecho original.

Na análise crítica, fragmentação excessiva também é um achado, com a sugestão de reunir os métodos.

## 3. Guard clauses e early returns

- **Regra:** sempre que possível, use guard clauses (verificações no início da função que encerram a execução quando uma condição inválida é encontrada) e early returns (retornos antecipados).
- Há `if/else` aninhados que poderiam virar verificações no início com retorno imediato?
- O caminho principal da função fica no nível de indentação mais externo?

```ts
// Evitar
function aplicarDesconto(pedido) {
  if (pedido) {
    if (pedido.itens.length > 0) {
      return calcular(pedido);
    }
  }
  return null;
}

// Preferir
function aplicarDesconto(pedido) {
  if (!pedido) return null;
  if (pedido.itens.length === 0) return null;
  return calcular(pedido);
}
```

## 4. Princípios SOLID

- **S (Responsabilidade única):** a classe ou função faz uma coisa só?
- **O (Aberto/fechado):** para adicionar um caso novo é preciso editar um `if/switch` gigante, ou dá para estender?
- **L (Substituição de Liskov):** subtipos e implementações respeitam o contrato da interface?
- **I (Segregação de interface):** interfaces obrigam quem implementa a ter métodos que não usa?
- **D (Inversão de dependência):** o código de alto nível depende de detalhes concretos (um banco, uma API específica) em vez de abstrações?

Aplique com bom senso: em código pequeno, abstração demais também é problema. Aponte excesso de abstração quando houver.

## 5. Acoplamento entre módulos

- **Regra:** mantenha baixo acoplamento (pouca dependência direta entre módulos). Quando um módulo precisar depender de outro, sempre que possível a relação é feita por uma interface (contrato que define o que um módulo oferece, sem expor como faz).
- Um módulo importa a implementação concreta de outro quando poderia depender de uma interface?
- Trocar uma implementação (ex.: outro banco, outro provedor de e-mail) exigiria alterar quem a usa?
- Seria fácil mudar uma regra sem quebrar outras?

## 6. Repetição (DRY)

- Há blocos de lógica, estilos, validações ou constantes duplicados?
- A duplicação é real (mesma regra) ou só parecida (regras diferentes que podem divergir)? Só sugira extrair a real.

## 7. Nomes e comentários

### Nomes

- **Regra:** variáveis, funções e métodos têm nomes semanticamente adequados ao problema resolvido, no vocabulário do domínio (área de negócio do sistema).
- **Regra:** não use variáveis com uma única letra (`x`, `i`, `e`, `d`); prefira sempre nomes com significado (`indiceItem`, `erro`, `dataEntrega`).
- O nome permite entender o propósito sem ler a implementação?
- Nomes genéricos como `data`, `info`, `temp`, `handle`, `aux` poderiam ser mais específicos?

### Comentários

- **Regra:** comentários são permitidos para documentar o uso do método, a descrição dos parâmetros e exemplos de retorno, quando aplicável (ex.: JSDoc, Javadoc, docstrings).
- **Regra:** não crie blocos de comentário com mais de 10 linhas.
- Há comentários que repetem o óbvio ou descrevem o que o código já diz?
- Há código comentado (desativado) esquecido?

### Formatação

- Formatação e estilo seguem o padrão do projeto?

## 8. Dados fixos e magic numbers

- **Regra:** dados fixos ficam em arquivos de configuração, enums (tipos com um conjunto fechado de valores nomeados), constantes nomeadas ou estruturas semelhantes, nunca soltos no código.
- **Regra:** evite magic numbers (números ou strings literais sem nome que expliquem o seu significado). Em vez de `if (tentativas > 3)`, use `if (tentativas > MAX_TENTATIVAS)`.
- Textos, URLs, chaves, limites, status ou listas de opções estão fixos no código?
- Deveriam estar em configuração, variável de ambiente, enum, constante nomeada, banco ou arquivo de conteúdo?
- Há segredos (tokens, senhas) no código? Isso é prioridade alta.

## 9. Algoritmos e complexidade

- **Regra:** a varredura de estruturas em árvore (menus, categorias, comentários aninhados, organogramas, DOM) usa o algoritmo adequado à análise, com o objetivo de reduzir a complexidade ciclomática (quantidade de caminhos independentes de execução em um trecho de código).
- A escolha entre busca em profundidade (DFS, percorre um ramo até o fim antes do próximo) e busca em largura (BFS, percorre nível a nível) corresponde ao que se quer calcular?
- Há laços aninhados ou recursões repetidas que poderiam ser substituídos por um único percurso, um mapa de índices ou memoização (armazenar resultados já calculados)?
- Há risco de estouro de pilha em recursão profunda que justifique uma versão iterativa?

## 10. Manutenção e boas práticas gerais

- Há testes cobrindo o comportamento principal da rodada?
- Erros são tratados e logados de forma útil?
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
- Princípio: (SRP, guard clause, acoplamento, DRY, nomes, magic number, complexidade...)
- Fonte: (Acordo A2 · componentes não fazem fetch | Padrão da pessoa, seção X | Convenção do projeto | Padrão da skill)
```

Ordene por prioridade (alta, média, baixa). Termine perguntando quais achados aplicar.

## Redação

A análise segue o padrão de comunicação da skill. Cada campo do achado ocupa no máximo 2 frases, em registro formal, e todo princípio ou termo técnico recebe definição mínima entre parênteses na primeira aparição, por exemplo "DRY (princípio de evitar repetição de lógica)".

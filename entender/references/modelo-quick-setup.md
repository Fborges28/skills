# Modelo de quick setup

Formato da entrega do quick setup. Segue o Padrão de comunicação do `SKILL.md`.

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

Seções sem conteúdo real são omitidas. Ao final, acrescente a seção **Lacunas encontradas** com o que não pôde ser determinado pelos arquivos.

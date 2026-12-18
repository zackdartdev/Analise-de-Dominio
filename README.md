# Análise de domínio

Este repositório começa com um exercício de modelagem. O objetivo é definir o significado de uma operação antes de escrever o contrato de uma API. A versão atual contém apenas documentação.

## No terminal

Na raiz do repositório, execute os comandos abaixo.

```sh
git ls-files
# Veja como as regras mudaram entre revisões
git log -p -- README.md
```

## Notas de desenvolvimento

### Exercício proposto · importação de pedidos

Um cliente enviou o mesmo pedido duas vezes. Houve duas compras ou uma tentativa de recuperar a resposta perdida?

| Entrada | Comportamento proposto | Evidência para o suporte |
| --- | --- | --- |
| Identificador externo novo para a empresa | Criar pedido | ID interno e origem |
| Mesmo ID e conteúdo equivalente | Retornar o pedido existente | ID original e horário da repetição |
| Mesmo ID e quantidade diferente | Sinalizar conflito | Campos divergentes |

Antes de implementar, valide com a operação se o identificador é único por empresa, por loja ou por canal. A resposta define a chave de deduplicação.

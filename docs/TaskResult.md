# PayzuCell::TaskResult

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **position** | **Integer** | Posição do item na lista enviada, a partir de 0. | [optional] |
| **status** | **String** | pending antes do processamento, applied quando a alteração valeu, failed quando não valeu, interrupted quando a tarefa parou antes dele. | [optional] |
| **line** | [**TaskResultLine**](TaskResultLine.md) | Linha da troca de centro de custo; nula quando a linha não é da empresa. | [optional] |
| **error_code** | **String** | Código PZCnnn do motivo da falha; nulo fora de failed. | [optional] |
| **error_message** | **String** | Motivo da falha em português; nulo fora de failed. | [optional] |
| **processed_at** | **String** | Quando o item foi processado em UTC; nulo enquanto pendente. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::TaskResult.new(
  position: null,
  status: null,
  line: null,
  error_code: null,
  error_message: null,
  processed_at: null
)
```

